Angular. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/high-level-lesson.md)
5. [Standalone Components And Templates](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L01-standalone-components-and-templates.md)
6. [Component Api Inputs Outputs Projection](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L02-component-api-inputs-outputs-projection.md)
7. [Signals Reactivity Shift](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L03-signals-reactivity-shift.md)
8. [Di And The Injector Tree](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L04-di-and-the-injector-tree.md)
9. [Rxjs Idiom And Signal Interop](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L05-rxjs-idiom-and-signal-interop.md)
10. [Http Interceptors And Jwt](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L06-http-interceptors-and-jwt.md)
11. [Routing Guards Lazy Boundaries](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L07-routing-guards-lazy-boundaries.md)
12. [Forms Three Systems](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L08-forms-three-systems.md)
13. [Change Detection Zoneless Performance](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L09-change-detection-zoneless-performance.md)
14. [Architecture Testing Migration Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/lessons/L10-architecture-testing-migration-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/angular/dictionary.md)


Part 1. Index.

Angular.
Angular (v17+ standalone components, signals, the modern control flow syntax).

The ladder.
Standalone Components and the Template Language, Read and write any modern Angular component file: standalone by default, the @Component decorator's load bearing parts, and the v17 control flow blocks.
Component API: Signal Inputs, Outputs, and Projection, Design a component's public surface with input, input.required, output, model, viewChild and content projection, and read the older decorator dialect too.
Signals: The Reactivity Shift, Relocate React/Vue reactivity instincts onto Angular's signal graph: signal, computed, effect, linkedSignal, and the rule 'derive with computed, don't sync with effect'.
Dependency Injection and the Injector Tree, Own DI as the substrate that makes functional guards, interceptors and toSignal cleanup possible, inject, the hierarchical injector, scoping, and injection tokens.
RxJS as the Ambient Idiom, and Signal Interop, Be fluent enough in observables to work in real Angular code, and use rxjs interop plus the now stable resource APIs to keep state in signals and streams in RxJS.
HttpClient, Functional Interceptors, and the JWT Story, Configure HttpClient the v22 way and build a production JWT interceptor with single flight refresh, on immutable requests.
Routing, Guards, and Lazy Boundaries, Treat a route as both a URL boundary and an injector boundary: provideRouter, lazy loading, functional guards returning UrlTree, resolvers, route scoped providers.
Forms: Three Systems, One Decision, Work in reactive, template driven and the now stable Signal Forms, know the FormField rename hazard cold, and choose deliberately with compatForm as the bridge.
Change Detection, Zoneless, and Rendering Performance, Answer 'what notified Angular that this component needs re rendering?' in one sentence, zoneless by default, OnPush by default, Default renamed to Eager.
Architecture, Testing Strategy, and Migration Judgment, The decisions with no documented right answer: feature boundaries, the honest NgModule position, state strategy, the Vitest era test pyramid, and sequencing a real upgrade.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Angular, Rubric.

Angular in 2026 is not the Angular most React and Vue engineers remember. Zone.js is gone by default, OnPush is the default, standalone components are the default, signals are a first class reactive primitive, and Signal Forms are stable. A large fraction of the blog posts and Stack Overflow answers you will hit are describing a framework that no longer behaves that way. The single most valuable skill on this ladder is knowing which era a piece of code is from.

Verified against Angular 22 (current stable major, released 2026 06 03; latest patch at research time 22.1.1). Support policy per angular.dev: 12 months active + 12 months LTS per major, so v21 and v20 are in LTS and v19 and earlier are EOL. Angular 22 requires TypeScript 6 and supports Node.js 26. Where exact API shape matters, check angular.dev, this document describes concepts and judgment, not copy paste syntax.

Companion documents: concepts.md, the route up, rung by rung.

Honest signals you are stuck between levels.

Stuck between 1 and 2, You can read a template but you copy component boilerplate from an existing file without knowing which parts are load bearing. You still write because a tutorial did. You use and in the same file without noticing.

Stuck between 2 and 3, You define inputs with decorators and signals elsewhere, and you cannot say what breaks if you mix them. You forget the parentheses when reading a signal in TypeScript and only find out because the template renders. or worse, renders nothing and you assume it's a change detection bug.

Stuck between 3 and 4, Your components are full of effect calls that write to other signals. You describe signals as "like useState" and stop there. When something updates a frame late, your instinct is to add another effect.

Stuck between 4 and 5, You inject everything at root because you're not sure what else is safe, and you've never intentionally scoped a service to a route. You treat DI as "how I get my service" rather than as the mechanism that makes functional guards and interceptors possible.

Stuck between 5 and 6, You subscribe manually and unsubscribe in ngOnDestroy because pipes and toSignal feel like magic. You cannot explain why switchMap fixes a race that mergeMap doesn't. You wrap every observable in toSignal immediately to avoid thinking in RxJS at all, including in the places where an operator would have been three lines.

Stuck between 6 and 7, Your interceptor attaches a token but every concurrent 401 fires its own refresh. You mutate req.headers and are confused it doesn't stick. Your guards inject Router and call navigate in a side effect instead of returning a UrlTree.

Stuck between 7 and 8, Your lazy boundaries follow folder structure rather than actual navigation and code size boundaries, so the initial bundle barely shrinks. You have a guard that does data loading and a resolver that does authorization.

Stuck between 8 and 9, You pick a forms system by which tutorial you found rather than by team, codebase age, and typing needs. You believe reactive forms are deprecated (they are not), or you believe Signal Forms are still experimental (they are stable in v22).

Stuck between 9 and 10, You can make a component update again, but only by trial and error: adding detectChanges, markForCheck, or setTimeout until the symptom disappears. You cannot state, in one sentence, what notified the framework that this component needed re rendering.

Stuck at 10, You have strong opinions about the modern APIs and no plan for the 3 year old code that pays the bills. You can list what changed in v20/v21/v22 but cannot say which of those changes your specific app should adopt first, or what you'd defer indefinitely.

Verify current API details against angular.dev. Angular ships an MCP server (introduced v21) that lets AI coding assistants read project structure, useful when auditing an unfamiliar codebase's actual version and idiom.


Part 3. Concepts.

Angular, Concepts.

You already know how to build UI. You know components, props, derived state, effects, routing, forms, and why a re render happened. None of that is what makes Angular hard to enter.

What makes it hard is that Angular is a framework in the strong sense, it owns dependency injection, HTTP, routing, forms, and the render scheduler, and it has opinions about all of them, and that the framework changed shape dramatically between v17 and v22. The idioms that a React or Vue engineer would naturally reach for (a hook shaped composable, a fetch wrapper, a context provider) all have Angular counterparts, but they live in framework machinery rather than in userland patterns. And the version you are reading about matters more than in almost any other ecosystem: half the Angular content on the internet describes a framework that no longer behaves that way.

This ladder is ordered to get a senior engineer productive fast, then honest, then dangerous. Rungs 1, 2 buy you the ability to read any file. Rung 3 relocates your reactivity instincts. Rung 4 is the rung people skip and regret, because DI is not "how I get my service", it is the substrate that makes guards, interceptors, and half the modern API surface possible. Rungs 5, 8 are the framework's owned domains, in the order you will actually hit them in a codebase. Rung 9 is the mental model that turns "the UI didn't update" from voodoo into a one sentence diagnosis. Rung 10 is judgment.

Verified against Angular 22 (stable, released 2026 06 03). Support is 12 months active + 12 months LTS per major, so v21 and v20 are LTS and v19 and earlier are EOL. Angular 22 requires TypeScript 6 and supports Node.js 26. Check angular.dev for exact API shapes.

Companion: rubric.md, where you actually are.

Rung 1, Beginner Standalone Components and the Template Language.

Cluster: The decorator and its selector / imports / template / styles; standalone as the default since v19 and what signals; interpolation, property binding, event binding; the built in control flow blocks / / / / / introduced in v17; track as a requirement, not a nicety; the deprecated NgIf / NgFor / NgSwitch directives and how to recognize them.

Start here because you cannot read anything, a service, a guard, a form, until templates stop being noise. Angular templates are a compiled language, not JSX: the compiler parses the template, resolves which directives and components apply from the imports array, and emits update instructions. That is why imports is load bearing and why a component silently rendering nothing usually means you forgot to import the thing you used.

The v17 control flow blocks are the current idiom, and this is not merely stylistic: NgIf, NgFor/NgForOf, and NgSwitch are officially deprecated in the API reference with the verbatim notice "Use the block instead. Intent to remove in a future major release." (No removal version has been announced, do not let anyone tell you one.) requires a track expression, which is Angular forcing the lesson React teaches with key warnings: identity across renders is your responsibility, and getting it wrong corrupts DOM state rather than merely slowing things down.

Standalone became the default in v19.0.0. You do not write; if you see, that component belongs to an NgModule and you are reading older code.

Handle: Scaffold a fresh app with the CLI and build a three component page with no NgModule anywhere, a list rendered with, an block, and a detail panel behind /. Then open a v16 era tutorial and mark every line that is now stale.

Rung 2, Beginner Component API: Signal Inputs, Outputs, and Projection.

Cluster: input and, output, model for two way binding, viewChild for template queries; content projection with and named slots; host bindings; which lifecycle hooks still matter once state is signal shaped.

This is rung 2 rather than rung 5 because a component's public surface is the first thing you must design, and because the modern surface is already signal based, meeting signals here, in their most concrete form, softens rung 3. input returns a signal you call. That parenthesis is the whole reactivity model leaking through, in the friendliest possible place. model is the two way case (Vue's defineModel, roughly), and output replaces the EventEmitter you'll see in older files.

Content projection is Angular's children. Named slots via selector are how you build a component whose header, body, and footer are all caller supplied without inventing configuration props.

Handle: Build a DataPanel with one required input, one optional input with a default, a model for expanded state that a parent two way binds, an output, and a projected header slot. Then rewrite it using the old / decorators so you can read both dialects fluently.

Rung 3, Novice Signals: The Reactivity Shift.

Cluster: signal, effect; the dependency graph as lazy, memoized, and pull based; why computed is the default tool and effect is the exception; debounced (v22).

Signals are the rung where your React instincts need relocating rather than translating. A signal is not useState, there is no render pass that produces a fresh snapshot. A signal is a node in a graph that holds a value and knows who reads it. computed is lazy and memoized: it recomputes only when something reads it after a dependency changed, and it discovers its dependencies by observing which signals you actually read while evaluating. That means a computed whose branch never reads a signal does not depend on it.

The discipline is the same one React eventually taught with "you might not need an effect," but with sharper consequences here: derive with computed, don't sync with effect. An effect that writes to another signal creates a graph edge Angular cannot see, so ordering becomes emergent and your UI lands a beat late. effect is for pushing out of the graph, logging, imperative DOM, third party widgets. linkedSignal covers the genuinely awkward case: a value that should reset when a source changes but remain locally writable in between (the selected row that resets when the filter changes).

Handle: Find (or write) a component that keeps three interdependent values in sync inside effect calls, and rewrite it so exactly one signal is writable, everything derived is computed, and the only surviving effect genuinely talks to something outside Angular.

Rung 4, Novice Dependency Injection and the Injector Tree.

Cluster: inject as the modern idiom; and v22's decorator; the hierarchical injector, element injectors, component providers, route level providers, the environment injector chain; InjectionToken for non class dependencies; injection context and why it has boundaries; injectAsync (v22) for lazily code split services.

This is the rung most React engineers skip, because "DI" sounds like a ceremonious way to import a module. It is not. In Angular, DI is the substrate: functional guards, functional interceptors, toSignal's auto cleanup, and takeUntilDestroyed all work because inject can reach an ambient injector. If you don't own this rung, every one of those APIs feels like magic and you will misuse all of them.

The tree is the actual content. A dependency resolves by walking up from the point of request: element/component injectors first, then the environment chain (route injectors, then the root environment injector). That is what "provided at the route level" means, a new environment injector created for a lazily loaded route, so its services live and die with the feature. is a tree shakable app wide singleton; v22's decorator is an ergonomic equivalent for exactly that root case. (Whether supports non root scopes with full option parity is not something to assert, check the docs.)

Handle: Place three services correctly, one app wide singleton, one per routed feature, one per component, and prove the scoping by logging instance identity as you navigate and as components mount. Then explain, without hand waving, why a functional guard can call inject at all.

Rung 5, Intermediate RxJS as the Ambient Idiom, and Signal Interop.

Cluster: Observables as the language Angular's own APIs speak (HTTP, router events, form value changes); the operators that carry real semantics, switchMap / mergeMap / concatMap / exhaustMap, catchError, shareReplay; cold vs hot; with and; resource, rxResource, and httpResource, stable in v22.

You cannot opt out of RxJS in Angular, because the framework's own surfaces return observables. But you also should not treat it as the app's state model anymore. The honest 2026 position: RxJS is the right tool for event streams with time semantics, cancellation, retry, debounce, backpressure, and signals are the right tool for state. The operators worth real fluency are the flattening four, because they differ exactly in what happens to an in flight inner subscription when a new outer value arrives: switchMap cancels (type ahead), concatMap queues (ordered writes), mergeMap runs concurrently (independent fire and forget), exhaustMap ignores while busy (double submit protection).

toSignal is the bridge, and its two behaviors matter: it subscribes immediately, and it unsubscribes when its injection context is destroyed, which is rung 4 paying for itself. httpResource and rxResource go further, expressing "async data that lives in the signal graph" directly, with status and reload built in; httpResource integrates with Transfer State in v22.

Do not assert a specific RxJS major or peer dependency range for Angular 22, that is not something to state from memory.

Handle: Build a type ahead search twice: once as a hand written RxJS pipeline with switchMap, once with rxResource/httpResource in the signal graph. Then write the two sentence rule your team would use to pick between them.

Rung 6, Intermediate HttpClient, Functional Interceptors, and the JWT Story.

Cluster; the functional interceptor signature; request immutability and; FetchBackend as the v22 default and withFetch being deprecated; reportDownloadProgress / reportUploadProgress replacing the deprecated reportProgress; error handling and retry.

Interceptors come right after DI and RxJS because they are DI plus RxJS: a plain function that calls inject for whatever it needs and returns an observable pipeline. That's the whole design, and it's why the class based HttpInterceptor you'll see in older code now looks like ceremony.

This is the natural home for auth. Attaching a JWT is four lines; the interesting engineering is the 401 path. A naive interceptor fires a refresh per failed request, so a page that loads six endpoints concurrently issues six refreshes, five of which race and some of which invalidate the token the others just got. The standard shape is single flight: one shared refresh observable, other 401s wait on it, everyone replays with the new token, one failure path to login.

Two version tells: v22 uses FetchBackend by default, so anyone telling you to add withFetch is reading pre v22 docs (it's deprecated as redundant), and requests are immutable, so mutating req.headers silently does nothing.

Handle: Ship a JWT interceptor with single flight refresh and prove it: fire five concurrent requests against an expired token and assert exactly one refresh call left the app.

Rung 7, Intermediate Routing, Guards, and Lazy Boundaries.

Cluster; loadComponent and (no for a default export); functional guards, returning true, false, or a UrlTree; resolvers; route level providers as injector boundaries; isActive returning a Signal in v22.

Routing lands here because a route is two things at once: a URL boundary and an injector boundary. That second half is what rung 4 unlocked, providers on a lazily loaded route creates an environment injector scoped to that feature, which is how you get per feature service lifetimes without a global registry.

Guards are the cleanest illustration of the functional turn. A CanActivateFn is a function that injects what it needs and returns a decision. Returning a UrlTree  rather than injecting Router and calling navigate matters: the redirect becomes part of the navigation the router is already processing instead of a side effect racing it. Guards authorize; resolvers pre load; conflating them produces a codebase where nobody can say why a page is blank.

Angular 22 also added router options worth knowing exist, for the browser Navigation API, withExperimentalAutoCleanupInjectors, destroyDetachedRouteHandle, and wildcard routes with trailing segments like. Treat the experimental ones as things to read about, not adopt on sight; the exact semantics of the auto cleanup option are not well documented yet.

Handle: Build a lazily loaded admin area behind a functional guard that redirects via UrlTree, preserves the attempted URL, and scopes an admin only service to the route injector, then verify in DevTools that the admin chunk really is a separate bundle.

Rung 8, Advanced Forms: Three Systems, One Decision.

Cluster: Reactive forms (FormGroup/FormControl, typed forms, sync/async validators, dynamic arrays); template driven forms; Signal Forms, stable as of v22, from the entry point, returning a FieldTree, bound with the FormField directive via; FieldState signals; compatForm as the bridge; the rename hazard.

Forms are rung 8 because doing them well requires everything before: signals (3), DI (4), async validation (5, 6), and route scoped state (7). Angular now has three form systems and, this is the part people get wrong, none of them is deprecated. angular.dev explicitly says reactive forms "remain a solid choice," especially for existing apps, while Signal Forms "work best in new applications built with signals." v22 added compatForm precisely so a codebase can hold both during migration.

The rename hazard is load bearing and worth memorizing because it dates any tutorial instantly: the binding directive was Control, then Field / in v21 pre releases, and is now FormField /, the old Field directive was removed. Likewise field became fieldTree on validation error interfaces and field contexts. Anything showing or is stale.

FieldState exposes value, valid, invalid, pending, dirty, touched, disabled, readonly, hidden, submitting, name, and disabledReasons. Note the deliberate asymmetry: valid is true only when there are no errors and no pending validators, while invalid is true on errors regardless of pending, so is not invalid, and a submit button wired to the wrong one will misbehave during async validation. v22 also added FormRoot, a submit helper, validateStandardSchema with dynamic schemas, a when property for disabled/readonly/hidden, and CSS class support via / NG STATUS CLASSES. Beyond required and email, don't write validator or schema signatures from memory, read the docs.

Handle: Implement one hard form twice, cross field validation, an async uniqueness check, a dynamic repeating section, in reactive forms and in Signal Forms. Then write the one page memo telling a specific team which to adopt and what they'd migrate first.

Rung 9, Advanced Change Detection, Zoneless, and Rendering Performance.

Cluster: What actually schedules a render; zoneless as stable since v20.2 and the default since v21, with zone.js no longer included by default; (only needed on v20 or to override) vs as the opt back in escape hatch; OnPush as the v22 default; ChangeDetectionStrategy.Default renamed to Eager; markForCheck; afterNextRender / afterEveryRender replacing NgZone.onStable; triggers; incremental hydration on by default via provideClientHydration in v22.

This is the rung that converts Angular's most infamous class of bug from voodoo into a sentence. Historically, zone.js monkey patched every async browser API so Angular could re check the whole component tree after literally anything. That is gone by default: zoneless is the default since v21, and OnPush is the default in v22, you no longer write, and produces it. Note carefully that Default was renamed to Eager in v22 (with Default deprecated), so anyone describing "Default strategy" as current is describing a framework two names behind.

The practical consequence is one question: what notified Angular that this component needs re rendering? In a zoneless, OnPush world the answers are a small, enumerable set, a signal read in the template changed, an async pipe emitted, a bound host/template event fired, or something called markForCheck. If you mutate an object in place and its identity never changes and no signal was touched, nothing notified anything, and the screen is stale. The correct fix is at the source (signals, immutable updates), not a sprinkled detectChanges.

Migration mechanics: remove zone.js from polyfills in angular.json, uninstall the package, and replace NgZone.onStable reliance with afterNextRender / afterEveryRender. Angular ships an onpush zoneless migration schematic that analyzes code and produces a migration plan, that is the one schematic name worth quoting; don't invent others.

Handle: Take a component that stops updating after a zoneless migration, name the missing notification in one sentence, fix it at the source, and explain the difference to whoever wrote it. Then add a block with a real trigger and measure what left the initial bundle.

Rung 10, Master Architecture, Testing Strategy, and Migration Judgment.

Cluster: Feature boundaries and route scoped injectors at scale; the honest NgModule position; state strategy across component signals, service held signals, httpResource, and third party stores; testing with Vitest as the default runner via the builder, TestBed as the core API, and signal bindings at creation; the deprecation of webpack support in v22; sequencing an upgrade.

The last rung is judgment, and judgment in Angular is mostly about what you deliberately do not do.

Structure. Standalone removed the ceremony of NgModules but not the need for boundaries. The boundary that carries real weight now is the lazily loaded route with its own providers: it bounds the bundle, it bounds service lifetime, and it gives you a place to say "this feature owns this state." A perfectly standalone app with one shared folder that everything imports is still a mud ball.

NgModules. Hold the honest line. is not marked deprecated in the v22 API reference and remains supported with an official guide. Many blog posts claim it was "officially deprecated" or "hard deprecated in v21"; that is not in the docs. The correct framing is legacy, not recommended for new code, still supported, which means migration is an economic decision, not a compliance one. There is no announced removal version, and inventing one to win an argument is how teams end up rewriting code that was fine.

State. The default should be boring: component signals for local state, a providedIn scoped service holding signals for shared state, httpResource/rxResource for server data. A third party store must justify itself against that baseline, not against a strawman of prop drilling.

Testing. Vitest is the default runner ( defaults to vitest; Karma is still selectable), TestBed remains the core API, and v22 lets you pass signal bindings at creation, which makes component tests read like usage instead of setup. Do not quote performance numbers for the runner switch; the widely repeated speedup figures are single source marketing claims.

Sequencing. The pattern that works: land the mechanical migrations first (control flow blocks, standalone, functional guards and interceptors), because they are schematic assisted and low risk; then the ones that change runtime behavior (zoneless, OnPush) behind the onpush zoneless migration schematic's analysis and a real risk assessment; then the build (webpack support is deprecated in v22, and, with the esbuild/Vite based application builder as the path forward); and leave forms migration for last, per form, using compatForm, because it touches product behavior most and buys the least.

And know what you don't know. Several much discussed items are not settled: selectorless components (sources directly contradict each other on whether it shipped or was deprioritized), the error boundary syntax (targeted for developer preview Q3 2026 per the official blog, possibly not shipped), TSGo (roadmap says prototyping). Angular does ship an MCP server (introduced v21) so AI assistants can read project structure, and is real and stable in v22, headless, unstyled accessible WAI ARIA pattern directives, positioned alongside Material (styled components) and the CDK (primitives). Being the person who states confidently which of these exist, and hedges on the rest, is most of what senior looks like in a fast moving framework.

Handle: Write the migration plan for a 200k line app three majors behind: order of operations, mechanical vs. judgment changes, what you deliberately never migrate, how the team keeps shipping throughout, and the evidence that would make you abandon the plan.

Verify all API details against angular.dev, this document is a map of the terrain and the decisions, not a syntax reference.


Part 4. High Level Lesson.

Angular, End to End: From Standalone Components to Zoneless Rendering.
A single sitting tour of modern Angular (v22, stable as of 2026 06 03), components, signals, DI, HTTP, routing, forms, change detection, and the architectural judgment to pull it together.

Tier: Foundational to Advanced Mini Course
Lesson handle: angular/high level lesson

Intuition.

Picture Angular as a small city that has been rebuilt three times on the same street grid. The streets, components, services, templates, are still where they were a decade ago. But the buildings on those streets have been torn down and rebuilt with completely different construction methods. The building that used to require a permit application, an inspector, and a module registration form (an NgModule) now just. exists, standalone, the moment you declare it. The traffic control system that used to watch every intersection in the city all the time, all day, whether or not anything was happening (zone.js driven change detection) has been replaced by a system that only turns the lights on when a car (a signal) actually approaches (zoneless, signal driven change detection). The forms department used to have exactly two ways to fill out paperwork, one with plain paper you filled out and dropped in a box (template driven), one with a pre printed carbon copy form the office kept a live copy of (reactive), and now there's a third way that is aware, at every keystroke, of exactly what changed and who's watching (signal forms).

If you learned Angular before roughly 2023 2024, most of what you knew is still recognizable in outline but different in default. The mental model you need isn't "forget everything," it's "the defaults moved." Standalone is now the default. OnPush style efficient rendering is now the default. Zoneless is now the default. Fetch based HTTP is now the default. Vitest is now the default test runner. Reading modern Angular code, or writing it, mostly means knowing which knob used to be off and is now on, and which knob (like NgModules, like zone.js availability, like reactive forms) is still there as a deliberate, supported choice rather than a relic.

This guide walks the whole ladder once, end to end, so you can hold the shape of the whole framework in your head, then go deep on any one rung.

What's actually happening.

Rung 1, Standalone components and the template language.

A component in modern Angular is just a class with a decorator, a template, and, since standalone became the default in v19.0.0, no NgModule wrapping required. You don't write anymore; that's implicit. If you do need a component to live inside a legacy NgModule (maintaining an older codebase, say), you write explicitly to opt out of the new default. itself is not deprecated in the API reference, it's a fully supported, documented pattern, just not the recommended one for new code. Treat it as "legacy but real," not "banned."

The other big shift on this rung is the template control flow syntax. The old structural directives, (aka NgForOf), are officially marked deprecated in the API docs, each with a notice pointing at the block based replacement, and each carrying "intent to remove in a future major release" (no version number attached, don't let anyone tell you it's "gone in v25" or similar, because that hasn't been announced). The replacements are the built in control flow blocks, and, which landed in v17 and are now the idiomatic way to write conditional and repeated markup directly in the template, no directive import needed. requires you to supply a track expression, Angular needs to know what identity to use for diffing the list across renders, the same conceptual job a key prop does in other component frameworks, and leaving it out isn't a style ding, it's a compile error waiting to become a runtime performance and identity bug.

v22 pushed the template language further: comments are now legal inside element tag definitions, you can use spread/rest syntax inside array and object literals and function calls in templates, arrow functions with implicit returns are usable, instanceof checks work, supports multiple values falling through to one block, and there's an exhaustiveness checking mechanism ( / a wrapper) so a over a closed set of values can tell you at compile time if you forgot a case. Also worth knowing: optional chaining  in templates now follows standard JavaScript semantics (short circuits the whole chain on null/undefined) rather than Angular's older, slightly different behavior, there's a $null wrapper available if you specifically need the old semantics for some legacy expression.

Rung 2, Component API: signal inputs, outputs, and projection.

The API surface a component exposes to its parent is now signal shaped: input for data flowing in, output for events flowing out, model for two way bindable state, and viewChild for reaching into the DOM/child component tree, all as functions that return signals (or signal like handles) rather than decorator annotated class fields. Content projection  still works the way it always did structurally, but querying what got projected is done through the signal based query functions rather than the older / decorator pattern that Angular carried for years.

Rung 3, Signals: the reactivity shift.

This is the conceptual center of gravity for the whole framework redesign. A signal is a container that (a) holds a value, and (b) knows who's reading it, so that when the value changes, exactly the things that depend on it, and nothing else, get notified. signal creates a writable one. derives a new signal from others, recalculating lazily only when read after a dependency changed. effect runs a side effect whenever its signal dependencies change. is a writable signal whose default value tracks another signal until you explicitly overwrite it. v22 also added debounced for debouncing a signal or a resource's updates.

Async data fetching has its own signal shaped primitive now too: resource (and its RxJS flavored sibling rxResource, and the HTTP flavored httpResource) went from experimental/developer preview status to fully stable in v22. These give you a signal that represents "the current state of an async operation", loading, value, error, without you hand rolling that state machine with subscriptions and manual flags.

For interop with the RxJS based code that still runs most Angular apps' data layers, exports to turn a stream into a signal (it subscribes immediately and cleans up automatically when its context is destroyed, you don't manage that subscription by hand), and toObservable for the reverse direction.

Rung 4, Dependency injection and the injector tree.

Angular's DI system is a tree of injectors mirroring (roughly) the component tree, and a request for a dependency walks up that tree looking for a provider. The modern way to ask for a dependency inside any injection context is the inject function, called at the top of a constructor, a field initializer, or inside a functional guard/interceptor (which is precisely what makes those functional, no class, no constructor injection ceremony required, just call inject where you need something).

v22 adds two DX conveniences worth knowing by name: a decorator that's an ergonomic shorthand for the common pattern, and injectAsync for lazily injecting a service that hasn't been loaded yet (code split services), that one requires the service actually be auto provided at the root (via or the new decorator) for the lazy resolution to have somewhere to land.

Rung 5, RxJS as the ambient idiom, and signal interop.

Even in a signals forward Angular app, RxJS hasn't gone away, it's still the substrate for the router's navigation events, HttpClient's observable returning methods, and any event stream that's naturally push based over time rather than a single current value. The practical skill here is knowing which tool fits which shape of problem: a signal is "the current value of something, and reactively derived values from it"; an Observable is "a stream of events over time, with operators for combining, filtering, and sequencing them." toSignal/toObservable are the bridge, and resource/rxResource are Angular's attempt to give you the ergonomics of a signal on top of async work that's naturally Observable shaped underneath.

Rung 6, HttpClient, functional interceptors, and the JWT story.

HttpClient in v22 uses the Fetch API under the hood by default (FetchBackend is the default backend), the old XMLHttpRequest based path and the withFetch flag you used to add to opt into fetch are both no longer something you reach for; withFetch is itself deprecated now because it's redundant with the new default.

The idiomatic place to attach an auth token, log requests, or handle errors uniformly is a functional interceptor: a plain function matching roughly, registered via. Inside it you can call inject to reach a token service, and because HttpRequest objects are immutable, you attach a header by cloning, then pass the clone to next. One more small but real v22 change: the old single reportProgress flag is deprecated, split into reportDownloadProgress and reportUploadProgress so you can opt into just the direction you actually need.

Rung 7, Routing, guards, and lazy boundaries.

Routing config is now assembled with, and route guards are plain functions rather than injectable classes: a CanActivateFn has the shape, and it returns true to allow navigation, false to block it, or a UrlTree (built with something like ) to redirect. Lazy loading a route's children is a one liner pointing at a dynamic import, and if that module's default export is the routes array, you don't even need the unwrapping step that older lazy loading examples show.

v22 added router refinements: isActive now returns a signal instead of a plain boolean, so "is this link currently active" can drive reactive UI directly; wildcard routes can match a trailing segment pattern like; and there are a couple of experimental flags ( for integrating with the browser's newer Navigation API, withExperimentalAutoCleanupInjectors) that are real but explicitly experimental, treat them as "worth knowing exist," not "reach for by default."

Rung 8, Forms: three systems, one decision.

Angular now genuinely has three form systems, and, this is the important framing, none of the older two is deprecated. Template driven forms (ngModel based, paper form style) and reactive forms (FormGroup/FormControl based, explicit and testable) both remain fully supported; the docs describe reactive forms as "a solid choice," especially for apps that already use them.

The new arrival is Signal Forms, which went from experimental in v21 to stable in v22. They live at the entry point (still inside the package, just a deeper import path). The core shape: returns a FieldTree, and you bind an individual field in the template with the FormField directive via. That directive name has a genuine, load bearing history of churn worth knowing if you're reading anything written during the v21 development cycle: it was called Control at one point, got renamed to Field/ in a v21 pre release, and was renamed again to FormField/ before stabilizing, the old Field directive was removed entirely, so any tutorial showing or is describing a version that no longer exists. A parallel rename happened on the validation side: what used to be exposed as field on error/validation contexts is now fieldTree.

Each field's live state comes through as signals on a FieldState shaped object: value, valid, invalid, pending, dirty, touched, disabled, readonly, hidden, submitting, plus name and disabledReasons. One subtlety worth internalizing rather than assuming: valid is only true when there are no errors and no validators still pending, but invalid is true the moment there's an error, regardless of what else is still pending. They are not simple opposites of each other during an in flight async validation.

v22 rounded Signal Forms out with a FormRoot directive, a submit helper, validateStandardSchema for dynamic schema driven validation, a when property to make disabled/readonly/hidden conditional, CSS class wiring via /NG STATUS CLASSES, and, notably, compatForm, a bridge that lets Signal Forms and Reactive Forms interoperate, which matters a lot for anyone migrating an existing reactive forms codebase incrementally rather than all at once.

Rung 9, Change detection, zoneless, and rendering performance.

This is where "the defaults moved" is most dramatic. Historically Angular used zone.js to monkey patch essentially every async browser API (timers, DOM events, fetch, promises) so it would know, globally, "something happened, go check the whole component tree for changes." That's a blunt instrument: it works, but it means Angular is potentially re checking components that couldn't possibly have changed, on every tick of async activity anywhere in the app.

Zoneless change detection has been stable since v20.2 and is the default since v21, as of v21, zone.js is no longer included in a new project by default at all. On v20 specifically you'd opt in with; on v21+ you don't need to opt in, and the escape hatch if you need the old zone based behavior back is. If you're migrating an older app, the practical steps are: remove zone.js from the polyfills entry in the build config, uninstall the package, and replace any code that relied on NgZone.onStable firing (a common pattern for "run this after Angular settles") with afterNextRender or afterEveryRender, which are the render lifecycle aware replacements. There's also an onpush zoneless migration schematic Angular ships specifically to analyze an existing codebase and produce a migration plan for this transition.

The companion default flip: ChangeDetectionStrategy.OnPush is now the default for every component, you used to write it explicitly to opt into the efficient mode; now you'd write something else to opt out. And the strategy that used to be called ChangeDetectionStrategy.Default was renamed to ChangeDetectionStrategy.Eager in v22, with Default deprecated as a name (not as a concept, the "check everything" strategy still exists, it just isn't called Default anymore, which matters if you're reading or writing code that references the enum by name).

On the rendering side, provideClientHydration now enables incremental hydration by default in v22, and route level render mode configuration (deciding per route whether you're doing server rendering, client rendering, prerendering, etc.) is considered production ready.

Rung 10, Architecture, testing strategy, and migration judgment.

Two closing pieces of the picture. First, testing: Vitest is now the default test runner, defaults to it via the builder, with Karma still selectable if you need it, but no longer the default choice for new projects. TestBed remains the core testing API regardless of which runner executes the tests underneath it; v22 added the ability to pass signal based bindings directly at component creation time in tests, which matters once your components are built around signal inputs/outputs rather than plain / decorators.

Second, the build pipeline itself moved: webpack based tooling  is deprecated in v22, in favor of the newer esbuild/Vite based application builder. If you inherit a project still on the webpack builder, that's a real, named migration to plan for, not a hypothetical.

And a genuinely new package worth knowing exists for accessibility work, stable as of v22, ships headless, unstyled directives implementing WAI ARIA interaction patterns (accordion, combobox, listbox, menu, tabs, toolbar, and others). The framework team's own positioning for the accessibility/component layer is a three way split: Material gives you fully styled, opinionated components; CDK gives you low level primitives you compose yourself; Aria gives you the behavioral/keyboard/ARIA attribute pattern without any visual opinion at all, for teams building a fully custom design system that still needs correct accessible interaction behavior.

A second pass through the same ten rungs, with the analogies pushed further.

It helps to have one extended analogy running underneath all ten rungs rather than ten disconnected ones, so here's the city again, walked a second time, slower.

Think of the whole app as a city where every building (component) used to need two separate documents before it could open: a building permit (the decorator with its template and styles) and a zoning registration filed with the city planning office (an NgModule declaring which buildings belong to which district, and which other districts' buildings it's allowed to import and use). Standalone components eliminated the zoning registration step. A building still needs its permit, decorator, template, everything the component actually is, but it no longer needs to be filed into a district before it can exist and be used. It imports what it needs directly, the way a shop might just put a sign on its own door pointing to the supplier it uses rather than being formally registered as "part of the hardware district." Old buildings that are still zoned the old way keep working; nobody is bulldozing the zoning office. New buildings just don't bother filing.

Inside each building, the way work gets described to whoever's watching has also changed. The old way of saying "loop over this list and put up a sign for each item" was a special stamp you put on a doorway, and it worked, but it read a little sideways, the instruction was attached to the element it applied to via an odd asterisk prefixed attribute rather than being its own clearly scoped block. The new way  is its own explicit block with its own braces, and it demands you say, up front, how to tell one item from another across updates, the track clause, the same way a shipping manifest demands a tracking number for every parcel, not just a description of what's inside, precisely so that if parcel number 4821 moves from shelf A to shelf C, the warehouse system updates one record instead of assuming a new parcel arrived and the old one vanished.

The signal system is best pictured as a building's utility meters rather than its full electrical grid. Under the old model (zone.js patching the platform), the whole city's power grid had a master dispatcher who, whenever any meter anywhere ticked, would send an inspector to walk through every building in the city and check whether anything had changed, just in case. That works, and for a small city it's not even that wasteful, but it doesn't scale, and it means "check everything, everywhere" is your baseline cost even for a change that only actually affects one room. A signal is a meter with its own dedicated wire to exactly the panel that reads it. When the meter ticks, only that panel gets a notification. Nothing else in the city is touched. computed is a second meter downstream of the first, automatically recalculating only when actually read after its upstream meter changed. effect is a standing instruction, "whenever this meter's reading changes, run this specific action", the equivalent of an automatic sprinkler tied to a specific smoke detector rather than a citywide alarm.

Dependency injection is the water and power utility hookup for each building: rather than every building drilling its own well and building its own generator, it asks the shared grid for what it needs, and the request travels up through however many intermediate substations (parent injectors) exist until something can supply it. inject is simply how a building phrases that request in the modern idiom, no separate utility hookup form (constructor parameter injection) required, just a direct ask made from wherever in the building's construction it's needed, including from a guard or interceptor, which is why those can be plain functions now instead of their own class of building.

HTTP and interceptors are the city's mail system. Every outgoing letter (HttpRequest) passes through a sorting facility before it leaves town, and that facility can stamp something on it, a customs form, a return address correction, without the sender needing to know that happens. Because letters, once sealed, can't be edited (HttpRequest is immutable), the sorting facility doesn't deface the original; it makes a corrected copy  and sends the copy onward. The FetchBackend default is simply which delivery carrier the mail system uses under the hood, a modern one now, by default, versus the older carrier a withFetch flag used to summon manually.

Routing and guards are the city's checkpoints between districts: a functional guard is a checkpoint attendant who looks at your papers (ActivatedRouteSnapshot, RouterStateSnapshot) and either waves you through (true), turns you away (false), or redirects you to a different gate entirely (a UrlTree). Lazy loaded route children are districts that don't get built and staffed until the first time someone actually tries to enter them, the map shows the district exists, but the buildings inside aren't constructed until that first visit triggers it.

Forms are the city's paperwork processing departments, and this is genuinely a three department city, not a one department city that replaced its old departments. The plain paper department (template driven forms) is fine for simple intake, a comment card, a single request, and nobody's shutting it down. The carbon copy department (reactive forms) keeps a live, structured, queryable copy of every field as you fill it out, which is why it's the department of choice for anything complex enough that you need to programmatically inspect or manipulate the form's own structure. The newest department (Signal Forms) is built entirely out of the city's signal meter infrastructure from rung 3, every field is a meter, wired directly into the same reactive network the rest of the modern city runs on, which is why it's the natural fit for a city that's already gone signals first everywhere else, and why compatForm exists as a translator window between the carbon copy department and the new meter based one, for a city migrating one department at a time rather than closing and reopening overnight.

And change detection, tying it back to rung 9, is really just "how often does the master dispatcher walk the city, and on what trigger." Zoneless plus OnPush by default means the dispatcher no longer patrols on a timer or on every conceivable async event; it only responds to an actual meter tick (a signal write) or an actual new delivery at a building's front desk (a new object reference on an style binding). If someone inside a building quietly rearranges furniture without ever pulling the meter lever, mutating a plain object's property in place instead of writing a new signal value, the dispatcher genuinely never finds out, and the building's public facing display window (the rendered view) goes stale. That's not a framework bug; that's the entire point of the design, and it's also exactly the sharp edge that catches people carrying over old zone based habits.

How the rungs depend on each other.

None of these ten rungs is really independent, signals (rung 3) are the substrate that rungs 2, 8, and 9 are all built on top of in different ways, and it's worth seeing that dependency explicitly rather than just as ten separate topics.

The workflow (copy this).

This is the practical decision sequence for starting or extending a modern Angular feature, rung by rung, in the order you'd actually hit these decisions building something real.

Produce the artifact.

The concrete "shape of a finished feature" this ladder should let you assemble, start to finish, roughly looks like this for a typical CRUD ish screen, a settings form backed by an API, guarded by auth, rendered zoneless with OnPush semantics everywhere by default:
A standalone component (SettingsPage) with no NgModule, using / in its template for conditional sections and a list of prior entries, input for anything passed from a parent route, and a viewChild if it needs to reach into a child component.
A signal based data layer: an httpResource (or rxResource wrapping an existing RxJS based service) representing the "current settings, loading, or errored" state, consumed directly in the template as a signal, no manual subscribe/unsubscribe bookkeeping.
A Signal Form  bound to the template via on each control, reading valid/dirty/submitting off the field state to drive the submit button and validation messages.
A functional interceptor already registered app wide via that attaches the auth header to the outbound save request without the component or service needing to know about tokens at all.
A functional route guard (CanActivateFn) protecting the route, returning a UrlTree redirect to a login route when unauthenticated, wired in through.
The whole page lazy loaded via from the app's top level route config, so it isn't in the initial bundle.
Zoneless, OnPush by default rendering the whole way through, meaning the mental discipline is "did I change a signal, or did I mutate a plain object in place and expect the view to notice", because under this model, only the former reliably triggers a re render.
A Vitest run test for the component using TestBed.createComponent with to set up signal inputs directly, rather than the older pattern of setting and manually triggering change detection.

That's the artifact: one small, real feature, but touching every rung of the ladder in the way it would actually get touched on a real team building something today.

Pitfalls.

Assuming NgModules are dead. They are not deprecated in the API reference and carry no removal date. The correct statement is "standalone is the default and recommended path for new code; NgModules remain supported for legacy code." Telling a teammate NgModules are "deprecated" or "banned" is asserting something the docs don't say, and it can lead you to burn time on an unnecessary, unrequested migration of code that works fine.

Writing out of habit. It's the default now; writing it is harmless but a tell that you're working from stale muscle memory. The thing you actually need to remember to write, when it applies, is, the opt out, not the opt in.

Forgetting track in. It's not optional stylistically the way a trackBy function was easy to skip in; requires a track expression to compile. If you're translating old code and don't supply one, you'll get a compile error, which is at least honest, but under time pressure it's easy to reach for a track expression that isn't actually a stable identity (like array index) and quietly reintroduce the exact class of list diffing bugs track exists to prevent.

Expecting ChangeDetectionStrategy.Default to still be the readable name. It's Eager now, with Default deprecated as an identifier. If you're reading a codebase or a training resource that references, treat that as either older code or content that predates the rename, not as the current canonical name.

Mutating instead of replacing under OnPush. Because OnPush is now the default everywhere, the old escape hatch of "well this component doesn't opt into OnPush so mutating an object in place and letting Angular's blanket zone triggered check catch it eventually" is gone by default. If a view isn't updating after what looks like a state change, the first thing to check is whether you mutated an object/array property in place versus writing a new signal value or a new object reference, under OnPush and signals, identity/notification is what triggers the check, not "the memory changed."

Assuming zone.js doesn't work at all anymore. Confirmed fact is narrower than that: it's simply no longer included by default since v21, and exists as a way to opt back into zone based detection. Don't assert that zone.js has been removed from the framework or is nonfunctional, that specific claim isn't backed.

Using or from a Signal Forms tutorial. Both names existed briefly during the v21 development cycle before the API stabilized on FormField/ in v22. If you're following a walkthrough written during that window, the binding syntax it shows will not compile against the stable v22 API.

Confusing valid and on a FieldState. They can disagree during in flight async validation: invalid flips true immediately on an error; valid stays false not just while there's an error but also while any validator is still pending, even one that hasn't reported an error yet. Code that gates a submit button on instead of valid can let a submission through while an async validator (uniqueness checks, say) hasn't finished.

Adding withFetch because an older guide says to. It's deprecated in v22 precisely because FetchBackend is now the default, the flag is redundant, and a guide instructing you to add it is describing an earlier default.

Naming a specific RxJS version Angular requires. This guide's grounding explicitly could not confirm a specific RxJS major version bundled or required by Angular 22, don't repeat a specific version number you've seen elsewhere without checking it against current release notes, since this is exactly the kind of pinned dependency detail that goes stale fast and is easy to state with false confidence.

Treating experimental router/DI flags as production defaults., withExperimentalAutoCleanupInjectors, and similar experimentally named APIs are real but explicitly marked experimental, reach for them deliberately, not as if they were the stable, unremarkable path.

Terms used.
Standalone component, a component that doesn't require an NgModule to be declared and used; the default since Angular v19.0.0.
NgModule, the older grouping/registration mechanism for components, directives, and pipes. Still supported, not deprecated, but no longer the default or recommended path for new code.
Control flow blocks (, ), the current template syntax for conditionals, loops, branching, and deferred/lazy rendering of template chunks, replacing the deprecated // structural directives.
track, the required expression in telling Angular how to identify each item across re renders, for efficient diffing.
Signal, a reactive value container (signal) that notifies exactly its dependents when it changes, underlying Angular's newer reactivity model.
computed / effect / linkedSignal, derived value, side effect, and source tracking writable signal primitives built on top of signal.
resource / rxResource / httpResource, signal shaped wrappers around asynchronous operations (general async, RxJS sourced, and HTTP sourced respectively), stable as of v22.
toSignal / toObservable, the interop functions  converting between Observables and signals.
inject, the function used inside an injection context (constructor, field initializer, functional guard/interceptor) to retrieve a dependency from the injector tree., a v22 decorator shorthand roughly equivalent to.
injectAsync, a v22 function for lazily injecting a service that may not yet be loaded, requiring the service be root provided.
Functional interceptor, an HttpClient request/response middleware function (not a class) registered via.
FetchBackend, the Fetch API based backend HttpClient uses by default in v22, replacing the older XMLHttpRequest based path.
CanActivateFn, the functional route guard signature, returning a boolean or a UrlTree redirect.
provideRouter, the function used to configure the router (routes, guards, lazy children) in a standalone bootstrap setup.
Signal Forms, the newest of Angular's three form systems, stable as of v22, built around form, FieldTree, and the directive.
FormField /, the current (v22, stable) directive/binding name for wiring a template control into a Signal Forms field; previously named Control, then Field/ during v21 pre releases.
compatForm, a v22 bridge letting Signal Forms and Reactive Forms interoperate.
FieldState, the object exposing a Signal Forms field's live signals: value, valid, invalid, pending, dirty, touched, disabled, readonly, hidden, submitting, and more.
Zoneless change detection, Angular's rendering model that doesn't rely on zone.js monkey patching async APIs to know when to re check the view; stable since v20.2, default since v21.
zone.js, the library Angular historically used to globally detect "something async happened, re check the tree"; no longer included by default since v21, but not confirmed removed or nonfunctional if manually reintroduced via.
OnPush, the change detection strategy that only re checks a component when its inputs change by reference, an event fires inside it, or a signal it reads changes; now the default strategy for all components.
ChangeDetectionStrategy.Eager, the v22 name for the "check everything, every time" strategy formerly named Default (now deprecated as a name).
afterNextRender / afterEveryRender, render lifecycle hooks used as the zoneless era replacement for logic that used to depend on NgZone.onStable.
Incremental hydration, a server rendering feature, on by default via provideClientHydration in v22, that hydrates parts of a page as needed rather than the whole tree at once., a stable (v22) package of headless, unstyled directives implementing accessible WAI ARIA interaction patterns, distinct from styled Material components and low level CDK primitives.
Application builder, the esbuild/Vite based build tooling  that is now the forward path, as webpack based tooling is deprecated in v22.
Vitest, the test runner that is now the default for (via the builder), with Karma still selectable but no longer default.
TestBed, the core Angular testing utility for constructing components and services under test, unchanged in its central role across the runner change.

Going deeper.

Two rungs deserve a slightly longer look because they're where most real migration pain concentrates: change detection, and forms.

On change detection, the practical mental shift from "zone based, always on watching" to "signal based, notify on write" is really a shift in where the burden of correctness lives. In the old model, correctness was mostly free, zone.js patched enough of the platform that almost any change you made eventually got noticed, at some performance cost. In the zoneless, OnPush by default model, correctness is not free: it depends on you actually writing new values into signals (or supplying a new object reference to an style binding) rather than mutating things in place. This is a real behavior change, not just a performance optimization, code that "worked" under the old defaults purely because zone.js was watching everything can silently stop updating the view under the new defaults if it relied on in place mutation. The onpush zoneless migration schematic exists specifically because this class of bug is common enough in an existing codebase to be worth automated analysis before a team flips the switch.

On forms, the three system reality is worth sitting with rather than resolving too fast into "just use the newest one." Signal Forms are stable, and they're a genuinely better fit for an app that's already signals first end to end, the field state composes naturally with everything else being a signal. But an existing, working reactive forms codebase is not something the docs tell you to rip out; compatForm existing at all is the framework team's own acknowledgment that most real codebases will run reactive forms and Signal Forms side by side for a long transitional period, not flip overnight. Template driven forms, similarly, remain a legitimate choice for genuinely simple forms where the ceremony of either of the other two systems isn't worth it. The decision isn't "which system is current," it's "which system fits this specific form, in this specific codebase's existing shape, today", and for a codebase already committed to reactive forms, migrating a working, tested form to Signal Forms purely because it's newer is exactly the kind of change this guide's own house judgment would push back on: state the tradeoff, don't default to the newest tool as though newness alone were the deciding factor.

Finally, on support timelines and how to reason about them without over claiming: Angular's own stated policy (per angular.dev, treat this as the source of truth over third party summaries) is 12 months of active support followed by 12 months of long term support per major version, 24 months total. With v22 released 2026 06 03, that puts it in active support until roughly mid 2027 and in LTS until roughly mid 2028; v21 (released 2025 11 19) and v20 (2025 05 28) are both currently in their LTS windows; anything v19 or earlier is past end of life. Majors ship on a roughly six month cadence, which is why the next major (v23) is expected around June 2027, "expected," not confirmed, since Angular hasn't shipped it yet as of this writing. If you see a competing claim about a "6 months active + 12 LTS" policy or an "18 month" total, that's describing an older policy Angular has since extended, angular.dev's current stated numbers are the ones to trust.


Part 5. Standalone Components And Templates.

L01, Standalone Components and the Template Language.
Read and write any modern Angular component file: standalone by default, the @Component decorator's load bearing parts, and the v17 control flow blocks.

Tier: Beginner Lesson handle: Open any file with an decorator and correctly explain what every field does, then write a template using, and instead of the old structural directives.

Intuition.

Picture a component file as a shipping manifest for a single crate. The crate itself, the actual HTML that ends up on the page, is the template. But a crate that just shows up at a warehouse with no manifest is useless: nobody knows what's inside, what tools you need to open it, or what other crates it depends on. The decorator is that manifest. It sits directly above the class and declares, in one place, everything the framework needs to know before it will even attempt to render this piece of UI: what custom tag name in the DOM should trigger it (selector), what other pieces of vocabulary the template inside is allowed to use (imports), what the actual markup looks like (template or a linked file), and how it should look (styles).

Here's the part that trips people up coming from a mental model of "just import stuff at the top of the file and use it anywhere." In most JavaScript flavored frameworks, if you import a component into a file, you can drop it into JSX or a template and it just works, the import statement itself is the permission slip. Angular's template is not plain HTML that gets interpreted loosely at runtime. It is compiled, turned into a set of highly optimized instructions ahead of time, the same way a script gets compiled before a play is performed. And a compiler needs to resolve every tag and attribute in that template to something real before the show starts. A regular TypeScript import at the top of the file tells the TypeScript compiler that a symbol exists so you can reference it in code, it says nothing to the Angular template compiler about what's allowed to appear inside. The imports array inside is a second, separate permission slip, written specifically for the template compiler. Forget it, and the template compiler doesn't error at you, it just doesn't recognize the tag or the structural block, and silently renders nothing in that slot. No crash. No red squiggle in some setups. Just an empty hole where your date picker or your block should have been.

Now, a second piece of intuition, this one about when you write the word "standalone" at all. Imagine a city that spent decades organizing every business into chartered guilds, you couldn't open a bakery without first being registered under the Bakers' Guild, and the Bakers' Guild itself had to be registered with the city. That guild system is the NgModule world: every component had to be declared inside an, and modules had to import each other to share components. Then the city passed a reform: starting from a certain year, any new business is independent by default, no guild required unless you explicitly ask to join one. That's what happened in Angular starting with version 19.0.0. Standalone became the default posture for every component, directive, and pipe. You don't write anymore, that would be like a new bakery hanging a sign that says "NOT part of a guild," when not being in a guild is now simply the assumed condition. The only time the word "standalone" shows up in a component's metadata today is when a component is old guild, still living inside an, in which case it explicitly writes to say "no, I actually am chartered under a guild, don't treat me as independent." Seeing in a file is your signal: this is legacy shaped code, written for (or migrated from) the NgModule era.

What's actually happening.

The decorator, field by field.

A minimal, real, standalone by default component looks like this:

Walking through each field:

selector, the custom HTML tag name that, when it appears anywhere in a parent's template, tells Angular "instantiate this component here." means somewhere else in the app, a template can write and this class takes over that spot in the DOM. Selectors can also target attributes or classes, but the tag name form is what you'll see constantly. Think of the selector as the component's public name tag, it's the only thing the outside world needs to know to summon it.

imports, the array of every other standalone component, directive, or pipe that this component's template is allowed to reference. This is not optional bookkeeping; it is the actual dependency list the template compiler consults. If UserBadgeComponent weren't in this array, writing inside would resolve to nothing, Angular would treat it as an unknown element and render an empty gap, not throw a compile error you'd immediately notice. The same is true for built in directives you might reach for out of muscle memory, a template that uses the legacy structural directives needs CommonModule (or the individual directive) present in imports, and a template that uses a custom pipe needs that pipe class present too. This is why imports is described as load bearing: remove one entry, and a specific, silent hole opens up in the rendered output. It's the single most common "why isn't anything happening" bug for anyone new to standalone components.

template (inline) or templateUrl (linked file), the actual markup. Inline template is a backtick string right inside the decorator, handy for tiny components. templateUrl points at a separate file, which is the more common choice once a template grows past a few lines, because your editor gets full HTML tooling (formatting, syntax highlighting) that a giant template literal usually doesn't.

styles (inline array/string) or styleUrl (single file) / styleUrls (multiple files), CSS scoped to this component. By default, Angular applies view encapsulation, meaning the selectors you write in this stylesheet won't leak out and accidentally restyle some unrelated component elsewhere in the app, and outside stylesheets won't leak in either. Each component effectively gets its own bubble.

There are other fields you'll meet in later lessons, changeDetection, providers, host, but selector, imports, template, and styles are the four that define "what is this thing, what can it use, what does it look like."

Why imports being wrong fails silently.

It's worth sitting with this failure mode a little longer, because it is genuinely unlike most errors you're used to. In a typical statically typed language, referencing an undefined symbol is a compile error, the build refuses to proceed. Angular's template compiler treats an unrecognized custom element differently: an element tag that isn't a known HTML element and isn't resolvable through imports is, from the compiler's point of view, ambiguous. It might be a genuinely unknown custom element (which some configurations allow deliberately, for interop with non Angular web components), so by default the compiler doesn't hard fail the build over it in every configuration, the practical result most people hit is: the tag is emitted as an inert, unstyled DOM element (or, for a structural block that failed to resolve for other reasons, nothing renders at all), no console scream, no obvious signal. You look at the page, the section is just missing, and you spend ten minutes checking your data before you think to check the imports array. The fix, once you know to look, is always the same: open the component that owns the template, find the imports array, confirm the thing you're using is actually listed there.

Interpolation and bindings.

Once a template can see what it's allowed to see, the next layer is getting data into and out of the DOM.

Interpolation, double curly braces, drops a computed value into text content:

Anything between and is a template expression evaluated against the component instance. It's read only from the template's side, you're displaying a value, not setting one.

Property binding, square brackets, sets a DOM property (or an on a child component) from the component:

The distinction that matters here: sets the property src, not the attribute src. For most practical purposes that distinction stays invisible, but it's why property binding can pass entire objects, arrays, or component instances, not just strings, where a plain HTML attribute could only ever hold text.

Event binding, parentheses, wires a DOM event (or a custom ) to a method call:

$event is the payload of whatever fired, the native DOM event object for a native element, or whatever value the child component emitted for a custom output.

The shape is consistent everywhere in Angular templates: for reading a value into text, for pushing a value into the DOM, for pulling an event out of the DOM. Once that pattern is internalized, most templates read themselves.

Built in control flow.

Since Angular 17, conditional and repeated rendering has a dedicated block syntax that lives directly in the template, rather than being expressed as an attribute on an element.

/

This reads top to bottom exactly like a chain of if//else in ordinary code, because that's exactly what it is, no wrapping, no separate /else template reference juggling.

and the mandatory track expression

requires a track expression, the template will not compile without one. This is not a style preference; it's enforced. The track expression tells Angular how to recognize "this is the same logical row as last time" across re renders, even if its position in the array shifted. says: match rows by their stable identifier. When the underlying array changes, an item is added, removed, or reordered, Angular diffs the new list against the old one by that identity, and only creates, destroys, or moves the DOM nodes that actually need it. A row whose identity survives keeps its DOM element, its component instance, its internal state (scroll position, focus, an open dropdown, an in progress CSS transition), all of it stays alive and simply gets moved or updated in place.

Track by something that isn't a stable identity, the classic mistake being, and you lose that. Position based tracking means Angular's diff sees "row 3 now holds different data" instead of "row 3's item moved to position 5." If your rows are more than plain text, an image that's mid load, an input the user is actively typing into, a component with local state, tracking by index makes Angular treat every shifted row as a brand new one: it tears down and rebuilds DOM nodes it didn't need to, discarding whatever state they were holding. is the block rendered when the iterable is empty, no separate conditional needed to handle the zero items case.

Straightforward multi branch matching on a single expression, with as the fallback.

The deprecation of, and NgSwitch, stated plainly.

NgIf, NgFor / NgForOf, and NgSwitch are officially marked deprecated in the Angular API reference. The documentation carries a verbatim notice on each of them: "Use the block instead" (and correspondingly, ), with the phrase "Intent to remove in a future major release." That phrasing is precise and worth reading carefully, it is a stated intent, not a scheduled removal. No version number has been announced for when these directives will actually be removed from the framework, and this guide will not name one, because doing so would be a fabrication. What can be said with confidence: for new code, reach for the block syntax. If you're reading or maintaining code that uses, or, recognize it as legacy shaped, it still works, it is not broken, but it is not where new template code should be written, and a template using it needs CommonModule (or the specific directive) present in imports for those directives to resolve at all, one more place the imports array quietly gates what a template can do.

The workflow (copy this).
Write the class first, decorator second. Sketch what the component needs to hold, inputs, state, methods, before worrying about markup.
Fill in selector. Pick a name that's specific enough not to collide with anything else in the app; a common convention is a short prefix (, or a feature prefix) followed by a descriptive name.
Decide template vs templateUrl. A handful of lines: inline is fine. Anything substantial: a linked file, for editor tooling.
Write the template using the control flow blocks, /, with track, not the legacy structural directives, unless you're deliberately matching the style of surrounding legacy code.
Before saving, walk the imports array against every custom tag in the template. For each non native element or block your template references, confirm it's listed. This is the step people skip and then lose ten minutes to later.
Wire data in with bindings, data out with bindings, and use only for text content, never for setting a DOM property or attribute.
Run it. If a section renders empty with no console error, the first suspect is imports, not your data.

Produce the artifact.

Build a small standalone component that exercises every piece of this lesson: a parent component rendering a list of items with a loading state, an empty state, and a status badge per item.

Verify it by breaking it on purpose, in order:
Remove StatusBadgeComponent from imports and reload. Confirm the badge slot goes silently empty while everything else keeps rendering, this is the exact failure mode described above, reproduced on your own screen so you recognize it instantly next time.
Restore the import, confirm the badge comes back.
Set, confirm the branch shows the loading text and the list disappears.
Set with loading false, confirm fires.
Change to, then reorder the items array (swap the two entries) without changing their identities. If your StatusBadgeComponent holds any local state (even something as simple as a console.log in its constructor), watch it re construct on reorder with index tracking versus stay alive with id tracking.

If all five checks behave as described, you've internalized both the imports contract and the track contract.

Pitfalls.

1. Forgetting an entry in imports and getting a silent gap instead of an error.
This is the headline pitfall of this whole lesson. A custom element or a pipe used in the template but missing from imports does not reliably fail loud.
Fix: Make it a reflex, every time you add a new tag to a template, immediately go add its component to imports in the same edit. Don't treat it as a separate step you'll "get to."

2. Writing out of habit, or being confused by its absence.
Since v19.0.0, standalone is the default, is simply not written anymore. If you see explicitly in newer code, it's redundant, not wrong. If you see, that's the real signal: this component is declared inside an and is intentionally not treated as independent.
Fix: Read the absence of the standalone field as "standalone, obviously." Read as "this one is different, go look for the that declares it."

3. Using / in new code out of muscle memory.
They still work, and they are not broken, but they are deprecated in the API reference, carry an "intent to remove" notice, and every tutorial and template you write from here forward should default to //.
Fix: If your editor autocompletes, delete it and reach for instead. Reserve the structural directives for reading/maintaining older code.

4. Writing without a track expression, or copy pasting without thinking about it.
The block won't even compile without some track expression, so you can't skip it entirely, but a lazy compiles fine while quietly discarding the entire benefit: on a reorder, insert, or delete in the middle of the list, index tracking treats every shifted row as new data for an existing (or a fresh) DOM node, tearing down and rebuilding state that had no reason to die.
Fix: Track by a stable, unique identity, usually an id field from your data. Reach for only when you're certain the list is never reordered, filtered, or spliced, and you understand you're giving up state preservation across renders if it ever is.

5. Assuming and are interchangeable.
Interpolation only ever produces text content. Trying to interpolate a whole object into an attribute position, or forgetting brackets and passing a literal string where a bound expression was intended, are both common early mistakes.
Fix: Ask "am I displaying text, or setting a property/attribute?" Text becomes. Anything else, including strings you want evaluated as an expression rather than taken literally becomes.

6. Expecting code to be an error or a sign of a broken/outdated project.
is not marked deprecated in the API reference and remains officially supported with its own guide. Plenty of real, current codebases still use it, particularly larger applications that haven't fully migrated.
Fix: Treat NgModule based code you encounter as legacy shaped, not broken. No official removal timeline has been announced for NgModules, don't repeat a claim you may see elsewhere that they're "deprecated" or scheduled for removal in some specific version; the source of truth doesn't say that.

Terms used.
decorator, metadata attached directly above a component class that declares its selector, template, styles, and (for standalone components) its template's dependency list.
selector, the custom HTML tag (or attribute/class) name a parent template uses to instantiate this component.
imports (component metadata), the list of standalone components, directives, and pipes that this component's own template is permitted to reference. Distinct from a TypeScript import statement, which only makes a symbol available to the file's code, not to the template compiler.
template / templateUrl, the component's markup, either inline or in a linked file.
styles / styleUrl / styleUrls, CSS scoped to the component via view encapsulation.
Standalone component/directive/pipe, one that does not require an enclosing; the default posture for everything since Angular 19.0.0., explicit metadata marking a component/directive/pipe as belonging to the older based declaration style., the pre v19 default way of grouping declarations, imports, and providers. Still supported and documented; not marked deprecated.
Interpolation, syntax that renders a computed value as text content.
Property binding, syntax that sets a DOM property (or a child component's input) from the component class.
Event binding, syntax that calls a method in response to a DOM event or a component output.
/ /, the built in conditional rendering control flow block, introduced in v17.
/ track /, the built in loop control flow block. track is a required expression identifying row identity across re renders; renders when the iterable has no items.
/ /, the built in multi branch control flow block., / NgForOf, NgSwitch, the legacy structural directives. Officially deprecated in the API reference with an "intent to remove in a future major release" notice and no announced removal version.
View encapsulation, Angular's default mechanism for scoping a component's CSS so it doesn't leak in or out of other components.

Going deeper.
Read one component file end to end and narrate it out loud, selector, then every entry in imports cross checked against every tag used in the template, then the bindings, then the control flow. Do this for a real file in any Angular project you can find, not just a toy example.
Deliberately break the imports array on a real project and observe exactly how the failure presents in your tooling, some editors and dev servers surface a warning, others don't. Knowing what it looks like in your specific setup will save you real debugging time later.
Convert a small block of / template code into / by hand, including choosing a sensible track expression, to build the translation reflex.
v22 added several template syntax capabilities worth knowing about even before you use them regularly: comments can now appear inside element definitions; spread and rest syntax work inside object literals, array literals, and calls in templates; arrow functions with implicit returns are usable in template expressions; instanceof is available as a template operator; supports multiple values falling through to the same block; and an exhaustiveness check exists via (or a form) for blocks that are meant to cover every possible case. Also as of v22, the optional chaining operator in templates follows standard JavaScript semantics, with a $null wrapper available for code that needs the older, non standard legacy behavior. These are recent additions, encountering them in unfamiliar code is a good moment to look up the current behavior rather than assume.
Build the same small "list with loading/empty states" component twice, once with /, once with / and CommonModule, to feel concretely why the block syntax is now the recommended default: no extra module import, no / juggling for the else branch, and a track expression the compiler forces you to think about.

Diagrams.

How a template compiles, and what happens when a tag isn't in imports.

Choosing @if vs @for vs @switch vs @defer.

A row's lifecycle across a re render: good track expression vs index like track.

You now know how to read the manifest on any modern Angular component, what its decorator promises, why imports is the quiet gatekeeper of every custom tag in its template, and how to write conditional and repeated markup with the current block syntax instead of the deprecated structural directives. Every lesson from here forward assumes you can look at a / pair and immediately see what's wired to what.

The next rung takes the static template you just built and asks: how does data actually get into this component from its parent, and how does it get information back out? That's L02, Component API: Signal Inputs, Outputs, and Projection, the mechanics of input, output, and content projection that turn an isolated component into one that composes with the rest of your app.


Part 6. Component Api Inputs Outputs Projection.

Component API: Signal Inputs, Outputs, and Projection.
Design a component's public surface with input, input.required, output, model, viewChild and content projection, and read the older decorator dialect too.

Tier: Beginner
Lesson handle: L02 component api inputs outputs projection

Intuition.

Think of a component the way you'd think of a vending machine. It has a front panel with clearly labeled slots: a coin slot (things you put in), a dispensing tray (things it hands back out), and maybe a glass window where you can see what's stocked inside (a place other things get displayed through it). Nobody opens the machine and rewires it to get a soda. They interact with the panel.

A component's "public surface" is that panel. In modern Angular, the panel is built out of a small vocabulary: input for things a parent hands in, output for events a component announces outward, model for a value that flows both ways like a shared dial two people can turn, viewChild for reaching into your own template to grab a handle on something you rendered, and content projection  for a window that lets the parent's own markup show through the middle of yours.

The single biggest beginner trap in this lesson is one habit from plain JavaScript that doesn't transfer: with the modern API, an input is not a plain property anymore, it is a signal, a small reactive container. You don't read this.title, you call it. Forget the parentheses and you don't get an error that screams at you; you get the signal function itself treated as a value, which prints as or silently breaks a comparison or an style condition. It's the equivalent of trying to drink from the vending machine's coin slot because it's shaped like a cup. It looks plausible. It is not what it looks like.

What's actually happening.

input and, the coin slot.

A component declares an input like this:

Both title and count are not values, they are signals. A signal is a reactive box: calling it with reads the current value and, crucially, tells anything reading it (a template expression, a computed, an effect) to re run automatically when the box's contents change. So in the template you write, and in TypeScript code inside the class you write. Every single read needs the parentheses. There is no such thing as reading a signal input "by property access", that idiom belongs to the older decorator dialect covered below, and mixing the two mental models on the same property is exactly how confusion starts (more on that in Pitfalls).

The difference between input and is not just "has a default vs. doesn't." It's contract strength. tells Angular's template type checker that any parent using this component must bind that input, or the parent's template fails to compile. input with a default is opt in: the parent can ignore it entirely and the component falls back gracefully. Choosing between them is a design decision about what your component can't function without versus what it merely accepts customization on.

output, the dispensing tray.

Where an input flows data into a component, an output flows an event out of it:

The component calls when something noteworthy happens, a click, a validation pass, a timer firing. The parent listens with the familiar template event binding syntax. Conceptually this replaces the older EventEmitter based you'll see in the decorator section below. The mental model is the same either way, a component doesn't reach up and call a method on its parent directly, it announces "this happened" and lets whoever's listening decide what to do about it, but output is the modern spelling of that announcement, expressed as a function call rather than a decorated class field.

Note the asymmetry with inputs: an output is not itself a signal you read. You don't do. You call on it. Inputs are things you read; outputs are things you fire.

model, the shared dial.

Some data doesn't cleanly belong to "parent owns it, child just displays it" or "child owns it, parent just reacts to it." A volume slider, a toggle, a text field inside a custom wrapper component, these are genuinely shared: the parent can set the value, and the child can change it, and both sides need to see the same current truth. That's what model is for:

A model input reads like a signal  but also gives you a way to write to it, and writing to it from inside the component automatically notifies the parent through Angular's two way binding syntax. Under the hood this is sugar over "a normal input, plus a matching output that fires when the value changes", but you don't have to wire that pairing by hand. This is Angular's modern answer to what older Angular did with the style banana in a box convention, generalized so any component can offer that same two way ergonomic on any property it chooses to expose that way, not just form controls.

The design question model answers is: "does the child ever need to change this value on its own initiative, in a way the parent should hear about?" If yes, that's a model. If the child only ever displays what it's given and never mutates it, that's a plain input, and if the child only ever announces things happening without owning shared state, that's an output.

viewChild, reaching into your own template.

Sometimes a component needs a handle on something it itself rendered, a canvas element it needs to draw on, a child component instance whose method it wants to call directly, a video element it needs to. That's not data flowing from a parent; it's the component reaching into its own template after Angular has built it:

paired with a template reference variable. Like inputs, viewChild returns a signal, so you read it with. Its value starts out undefined before the view has been created and becomes populated once Angular has rendered the template, which is part of why it's a signal rather than a plain property, reading it reactively lets code correctly notice the moment it becomes available instead of racing against Angular's render timing.

Content projection, the glass window.

Everything above is about primitive values and event announcements crossing the component boundary. Content projection is different: it lets the parent's own markup, arbitrary HTML, other components, whatever the parent writes between the opening and closing tags of yours, show up rendered inside your template, as if it were a window rather than a mail slot. This is Angular's answer to the "wrap arbitrary children" pattern you'd recognize from other component models as a children prop: a card component that doesn't know or care what's inside it, a modal shell that just provides the frame and lets the caller supply the content.

The basic form is a single unnamed slot:

Real components usually need more than one hole to plug things into, a header area, a body, a footer, and content projection supports that with named slots, selected by CSS selector:

Angular looks at each top level element the parent puts inside, checks it against each 's selector, and routes it to the matching slot. Anything left over falls into the plain with no select attribute, which acts as the catch all. This is a structural decision, made once when you design the component's template, not something a signal or a function call configures, it lives entirely in HTML.

Host bindings, the alternative to reaching outside yourself.

There's a temptation, especially coming from imperative DOM habits, to grab the component's own host element and start setting classes or attributes on it by hand, something like reaching for ElementRef and calling. Angular provides a declarative alternative for exactly this case: host bindings let a component declare, as part of its own metadata, that a class, attribute, or style on its own host element (the tag the component is placed on in the parent's template, like itself) should track a property or respond to an event on the component:

The point is the same discipline as everything else in this lesson: prefer telling Angular what should be true declaratively, and let the framework keep the DOM in sync, rather than writing to the DOM by hand and hoping you remembered every place that needs updating.

Lifecycle hooks that still matter.

Component classes can still implement the interfaces you're likely used to seeing, most importantly ngOnInit for one time setup once inputs have their initial values, and ngOnDestroy for cleanup when a component is torn down (unsubscribing from things that don't clean up after themselves, clearing timers). These are not replaced by signals; a signal shaped input doesn't need an ngOnChanges style hook to notice when its value changes, because anything reading the signal already reacts automatically, that's the whole point of it being a signal. But "when does this component get created" and "when does this component go away" are still real moments in an object's life that signals don't answer for you, so those two hooks remain the ones worth knowing well even once most of a component's internal state is signal shaped.

The workflow (copy this).
Decide what direction each piece of data moves, before writing any code. Ask: does the parent hand this in and the child only reads it? becomes input or. Does the child announce something happened, with no shared ongoing value? becomes output. Does the value need to be readable by the child and writable by the child in a way the parent should observe? becomes model. Does the component need a handle on something inside its own template? becomes viewChild. Does the parent need to inject its own arbitrary markup into the middle of this component's layout? becomes content projection.
Write the input/output/model declarations as class fields at the top of the component class, giving each an explicit type parameter when the value isn't obviously inferred from a default.
Read every signal based property with parentheses, everywhere, template interpolation, / conditions, method bodies. Make this a reflex before writing the rest of the logic.
Wire the template: bind inputs with square brackets, listen to outputs with parens, and bind a model both ways at once with the banana in a box syntax.
Add content projection slots in the child's template if the component needs to accept caller supplied markup, using a bare for a single catch all slot or for multiple named regions.
Reach for host bindings, not manual DOM writes on ElementRef, when the component needs to affect its own host element's classes, attributes, or styles based on internal state.
Only add ngOnInit/ngOnDestroy if there's genuine one time setup or teardown to do, don't reach for lifecycle hooks to react to a signal changing; that's what reading the signal in a template or a computed already does for you.

Produce the artifact.

A small DataPanel component that exercises every piece of the surface at once, a required input, an optional input, a model, an output, and a named content slot:

Used from a parent:

Walk through why each declaration is what it is: label is required because a panel with no label doesn't make sense, there's no reasonable default. expanded is optional because a panel that's collapsed by default is a perfectly fine starting state. value is a model because typing in the input changes it from inside the component, and the parent's bound count needs to see that change. refresh is an output, not a model, because a button click is a momentary event with no value to carry back and forth, there's nothing to keep in sync, just a "this happened, you decide what to do" signal. The named slot lets the parent supply arbitrary header markup instead of the panel hardcoding a plain string title.

The same component in the legacy decorator dialect.

You'll run into this style constantly in any codebase that predates the signal based API, so it's worth being able to read it fluently even if you write the modern form going forward:

Notice the shape of the differences, because they're the shape of what trips people up:
label is read as a plain property, this.label and, no parentheses, because it's not a signal, it's just a class field that Angular assigns to from outside.
The two way binding that model gives you for free has to be built by hand here: a plain paired with a separately declared whose name is the input's name plus the literal suffix Change. Angular's template syntax on the parent side recognizes that naming convention and wires the two together, but as the component author, you're the one responsible for keeping value and in sync by hand, in every place value changes.
is the direct ancestor of. The call site, is identical in both dialects, only the declaration differs.
returns undefined until the view initializes too, same as viewChild, but it's a plain property, not a signal, so nothing re runs automatically when it becomes populated, you typically read it inside ngAfterViewInit, a lifecycle hook that exists specifically because there was no other reliable way to know the view was ready.
is the decorator era equivalent of the metadata object, tying a class getter to a host element class.

Where mixing dialects goes wrong.

The rule that keeps this safe is: pick one dialect per property, and don't cross the streams on a single piece of state. The failure mode isn't usually "I wrote in one component and input in another", components with different authorship dates naturally differ, and that's fine, they interoperate through the same template binding syntax either way. The failure mode is reaching into a component built with and trying to read it as because you were just working in a signal based file and your fingers typed the parentheses out of habit, or the reverse, treating a genuine input signal as a plain property and being confused why comparisons against it always evaluate against a function reference instead of the value you expected. The dialect is a property of the declaration, and every read of that property has to match how it was declared. When you open an unfamiliar component file, the first thing worth checking is whether its inputs are declared with or, because that answers, once, how every read of that property needs to look for the rest of the file.

Pitfalls.
Reading a signal input without calling it. this.title is the signal itself (a function); is the current value. The former is truthy in a boolean check even when the "value" would have been falsy, and it prints as a function reference instead of your data. This is the single most common mistake for anyone new to the signal based API, precisely because it fails silently rather than throwing.
Treating model like a plain input. If you only ever read and never call from inside the component, you didn't need a model, a plain input would have been simpler and clearer about intent. Reach for model specifically when the child genuinely needs to write back.
Confusing output with a signal. You never call an output like. You call on it. It looks similar to a signal at the declaration site but behaves completely differently at the use site.
Forgetting a required input has no fallback. isn't a suggestion, a template that instantiates the component without binding it fails to compile. That's a feature (it catches the mistake early), but it means you can't sprinkle on things "just in case they're needed later" without breaking every existing usage that didn't provide them.
Mixing decorator and signal syntax on the same property. Illustrated above, pick the dialect the file already uses and stay consistent within that file's own components.
Assuming viewChild is populated immediately. It starts undefined and only resolves once the view has been created. Code that reads it needs to account for that, whether by checking for undefined, using an effect that reacts once it becomes available, or (in the decorator dialect) waiting for ngAfterViewInit.
Putting projected content in the wrong slot by accident. Content projection selectors match against the actual elements the parent writes. An element with no matching select attribute and no matching named slot silently falls through to the plain catch all, which can look like content "went missing" from a named slot when really it just wasn't tagged with the attribute the selector was looking for.
Reaching for ElementRef and manual DOM writes when a host binding would do. It works, but it bypasses the declarative model the rest of the component relies on, and it's easy to forget to update the DOM in every code path that changes the underlying state. A host binding only has to be declared once.

Terms used.
Signal, a reactive container holding a value; reading it (by calling it, mySignal) both returns the current value and registers that read so dependent computations re run automatically when the value changes.
input, declares an optional component input as a signal, with a default value provided in the call., declares a component input as a signal with no default; the template type checker requires callers to bind it.
output, declares an event a component can emit outward; called with.
model, declares a two way bindable signal: readable like an input, writable from inside the component, with writes automatically surfaced to a parent using syntax.
viewChild, a signal returning query for a single element or component instance inside the component's own template, located via a template reference variable.
Content projection, rendering markup supplied by the parent inside a child component's own template, via.
Named slot, a specific that only accepts parent supplied elements matching its CSS selector; unmatched elements fall to the unnamed catch all.
Host binding, a declarative binding (via metadata, or the decorator) between a component's own state and a class, attribute, or style on its own host element.
/, the legacy decorator based way of declaring plain property inputs and EventEmitter based outputs; still supported, still common in existing code, not signal based.
EventEmitter, the class the decorator era uses to emit events; the direct ancestor of what output gives you.
ngOnInit / ngOnDestroy, lifecycle hooks for one time setup once initial inputs are available, and cleanup when a component instance is destroyed; still relevant even when a component's state is otherwise signal shaped.
ngAfterViewInit, a lifecycle hook, mainly relevant to the decorator era, marking the point where the component's own view (and any queries into it) is guaranteed to be initialized.

Going deeper.

Reading further beyond this lesson: L01 covers standalone components and the template language these bindings live inside, and L03 goes deeper on signals themselves, computed, effect, and how the reactivity underneath input/model actually propagates changes. If you want to see how a component's inputs interact with dependency injection rather than parent bindings, that's L04.


Part 7. Signals Reactivity Shift.

Signals: The Reactivity Shift.
Relocate React/Vue reactivity instincts onto Angular's signal graph: signal, computed, effect, linkedSignal, and the rule "derive with computed, don't sync with effect."

Tier: Novice Lesson handle: Build a small cart total that uses signal for state, computed for a derived total, linkedSignal for a quantity field that resets when the product changes, and exactly one effect for a side effect that does not write back into the graph, then explain, out loud, why each choice belongs where it is.

Intuition.

If you have written React or Vue, you already have a mental model for reactive state, and that model is about to actively mislead you.

In React, useState gives you a snapshot. When state changes, React re runs your whole component function from top to bottom, produces a brand new snapshot of "what the UI should look like right now," and diffs it against the last one. Every render is a fresh photograph of the entire scene. The component function is a camera that takes the picture again, in full, every single time something might have changed.

Angular signals are not a camera. They are a spreadsheet.

Think about a spreadsheet with three cells: A1 holds a price, A2 holds a quantity, and A3 contains the formula. When you change A1, Excel does not immediately recompute A3. It marks A3 as "needs recalculation" and waits. The recalculation only actually happens the moment something asks to look at A3, when you scroll to that cell, or another formula that depends on it gets evaluated. Until then, A3 just sits there, flagged dirty, holding its stale but not yet discarded last value.

That is exactly how Angular's signal graph behaves:
A signal is a cell you can write into directly, like A1 or A2.
A computed is a formula cell, like A3. It does not run when its inputs change. It runs when someone reads it, and only if it's currently marked stale.
Nothing re runs "the whole component." There is no full re render sweep to reason about. There is a graph of cells, and a lazy, memoized recalculation rule.

This is a pull based system, not a push based one. When you write to a signal, nothing computes immediately, a notification ripples outward marking dependents as stale, but the actual work of recomputing is deferred until something pulls on that value by reading it. React's model pushes a full re render eagerly on every state change (with the diff as an optimization layered on top). Angular's signal graph does the opposite: writes are cheap notifications, and computation only happens lazily, on demand, at the exact moment of read.

Once this distinction is load bearing in your head, most of what looks unfamiliar about computed, effect, and linkedSignal becomes obvious, because they are just different roles in a spreadsheet: formula cells, an "export to printer" step, and a cell that resets when a different cell changes.

What's actually happening.

The graph, not the render.

A signal based Angular application is, structurally, a directed graph:
Writable roots, plain signal values. These are the only nodes anyone can write into directly.
Computed derivations, computed nodes. Each one is a pure function of whatever signals it reads. It cannot be written to directly; it has no.
Consumers, the places that actually read a signal's value and thereby pull work out of the graph: template bindings (via change detection) and effect.

The critical thing to internalize is that a computed is not "subscribed" to specific signals the way you might wire up an event listener. It has no predeclared dependency list. Angular discovers the dependencies of a computed by watching which signals get read during the one execution of its function body. Whatever reads actually happen during that run become edges in the graph. Nothing else does.

This has a sharp, useful consequence: an untaken branch creates no edge.

If useDiscount is false the first time finalPrice is evaluated, discountRate is never read during that execution, so finalPrice has no dependency edge to discountRate at all, right now. If you flip discountRate from to while useDiscount is still false, finalPrice will not be marked stale, because as far as the graph is concerned, finalPrice currently doesn't care about discountRate. The moment useDiscount flips to true and finalPrice is re evaluated, it reads discountRate, and now that edge exists, going forward, changes to discountRate will invalidate finalPrice again. The dependency graph is not static; it is rebuilt, precisely, on every recomputation, from exactly what was actually touched.

This is fundamentally different from a useMemo dependency array in React, where you hand write the list of things that should trigger recomputation, and it is on you to keep that list honest. Angular's tracking is automatic and exact, derived from real reads, not from a list you maintain by hand., a memoized, lazy formula cell.

Three properties define computed:
Lazy. The function body does not run when you declare the computed, and it does not run again just because a dependency changed. It runs on read.
Memoized. If nothing it depends on has changed since the last time it was read, reading it again returns the cached value without re running the function at all.
Pure. A computed function should only read signals and derive a value, no writes, no side effects, no reaching outside the graph. It exists purely to answer the question "given the current inputs, what should this value be?"

The parameter lets you customize equality checking, by default, Angular uses referential/value equality (via for primitives) to decide whether a recomputed value actually counts as "changed" for the purposes of notifying anything downstream. If your computed returns an object and you want structural comparison instead of reference comparison, you supply a custom equality function there. The exact shape of that options object is an implementation detail you'll encounter in the API docs rather than something worth memorizing here, the concept that matters is: equality checking is configurable, and it is what determines whether a "recompute" actually counts as a "change" that propagates further.

effect, the deliberate exit from the graph.

Everything so far, signal, computed, lives inside the graph. Nothing outside your application has been touched yet; you have just been describing relationships between values.

At some point, something has to actually happen in the world: a console.log, a write to localStorage, initializing a third party chart library, imperatively focusing a DOM element, syncing to a WebSocket. That is what effect is for. An effect is a function that runs (on creation, and then again whenever any signal it read during its last run changes), specifically to push a value out of the reactive graph and into some outside system.

Like computed, an effect's dependencies are tracked automatically by what it reads during execution, same rule, same "untaken branch creates no edge" behavior. The difference is what it's for. A computed answers "what is this value?" for consumption inside the graph. An effect says "when this value changes, go do something to the outside world." One stays inside the spreadsheet; the other is the fax machine bolted to the side of it that prints a page every time a cell changes.

The cardinal sin: writing a signal from inside an effect.

Here is the mistake this lesson exists to prevent. Suppose you want a "total with tax" value:

This looks like it works. It even runs. But you have just created an invisible edge in your dependency graph, one that lives outside the graph's own bookkeeping. totalWithTax is a plain writable signal from the graph's point of view; nothing marks it as "derived from subtotal and taxRate." The relationship exists only as a side effect of an effect's body, and effects run asynchronously relative to signal writes and change detection, not synchronously inside the same write.

The practical symptom is a UI that is late by one frame (or one microtask): you set subtotal, the template re renders using the old totalWithTax because the effect that would update it hasn't run yet, and then a moment later the effect fires, updates totalWithTax, and another change detection pass has to happen to catch the UI up. Instead of one clean update, you get a visible flicker, or state that's transiently inconsistent when read by anything else at the same instant.

Compare that to just deriving it properly:

Now totalWithTax is not a separate node with a mysterious update lag, it is the formula, evaluated lazily and synchronously (from the caller's point of view) the moment anything reads it. There is no gap where it can be wrong, because it has no independent existence to be wrong in. The rule is: if a value can be expressed as a pure function of other signals, it must be a computed, never a signal that an effect keeps in sync. Reach for effect only when you are leaving the graph entirely, logging, DOM imperatives, third party widgets, persistence, not when you are trying to keep two pieces of internal state consistent with each other., writable, but source tracking.

There is a real, common case that computed cannot handle and a plain signal handles badly: a value that is normally writable by the user, but that should reset whenever some other signal changes.

The canonical example: a product picker with a quantity field. The quantity should default to whenever the selected product changes, but the user should still be able to type a different quantity while that product stays selected.

A plain signal can't do this, it has no idea a "product changed" event should reset it; you'd have to wire that up by hand, probably with an effect that writes into it (the anti pattern above). A computed can't do this either, a computed is read only; the user can't type into it.

linkedSignal is built exactly for this shape:
source is the signal (or computed) to watch.
computation produces the value to reset to whenever source changes. It receives the new source value so the reset can depend on it if needed (for example, clamping quantity to a per product maximum).
quantity behaves like a normal writable signal the rest of the time, works fine, but the instant selectedProduct changes, quantity snaps back to whatever computation returns.
lets you customize the equality check used to decide whether the source has "really" changed, same idea as computed's equality option.
is a plain label attached for debugging tools, purely diagnostic, it has no effect on behavior.

The mental shortcut: computed is always derived, never writable. linkedSignal is writable, but has a reset relationship to some other signal. signal is writable with no relationship to anything else at all.

debounced (v22).

Angular v22 added debounced as a signal graph native way to debounce a signal or a resource, producing a derived value that only updates after the source has been stable for some interval, instead of on every write. It exists to cover a case that used to require reaching for RxJS's debounceTime and bridging it back into signals by hand. The exact call signature is newer and worth checking against the current API reference when you use it, but the concept fits squarely into the graph model already built here: it is another way of producing a value from a source, on a schedule other than "every write" or "every read."

Two exits, one graph.

Here is the shape of the whole system as a diagram. Writable roots feed computed derivations, which feed other computed derivations, and the graph has exactly two legitimate ways for a value to leave it: being read by a template (through change detection) and being read inside an effect. The dotted red line is the mistake, an effect writing back into a signal, which creates a cycle the graph's own bookkeeping doesn't see.

A computed's lifecycle: clean, stale, recomputed.

The second piece worth seeing as a diagram is the lifecycle of a single computed node over time, because "lazy and memoized" is easy to say and easy to misunderstand until you watch it as states rather than as a sentence.

The detail worth sitting with: moving from Stale to Recomputing only happens on a read. A computed can sit in the Stale state indefinitely, its dependencies can change five more times, and the function body will not run again until something actually asks for the value. That's the pull based, lazy part made concrete. And notice the loop back into Recomputing rebuilding "dependency edges from what was read", that's the untaken branch behavior from earlier, shown as part of the lifecycle rather than as a rule to memorize.

The workflow (copy this).

Use this decision procedure every time you're about to declare a new reactive value in an Angular component or service.
Ask: can this value be computed purely from other signals I already have? If yes, it's a computed. Full stop, do not reach for effect or a manually synced signal, even if computed feels like more setup for something "simple."
Ask: does this value need to be user writable, but reset whenever some other signal changes? If yes, it's a linkedSignal, with source pointing at the thing that should trigger the reset and computation producing the reset value.
Ask: is this genuinely new state, with no derivation relationship to anything else, the actual source of truth? If yes, it's a plain signal.
Ask: am I trying to make something happen outside the graph, a log line, a DOM mutation, initializing a non Angular widget, persisting to storage, telemetry? If yes, that's the one legitimate use of effect. If you find yourself calling on a signal from inside that effect, stop, go back to step 1, because you're almost certainly trying to derive a value and reaching for the wrong tool.
Before finalizing a computed, check what it reads. If it has conditional branches, make sure you're comfortable that a dependency read inside an untaken branch will not create an edge yet, and that this is actually what you want (usually it is; occasionally you need to read a signal unconditionally near the top of the function specifically to force the edge to always exist).
Name things for what they are, not for how they're stored. totalWithTax, not totalWithTaxSignal, the point of signals is that consumers mostly don't need to know or care whether something is a root, a computed, or a linkedSignal; they just read it.

This diagram is the same decision procedure, drawn as a tree:

Produce the artifact.

Build a small cart panel that exercises all four constructs. No HTTP, no routing, just the graph.

Verify your understanding by answering these, in order:
Type a quantity of, then switch the selected product. What does quantity become, and which construct is responsible?
total reads both selectedProduct and quantity. Is total a dependency edge of quantity, or is quantity a dependency edge of total? Which direction does the graph actually point?
Delete the effect entirely and the app still computes totals correctly on screen. Why does the template not need the effect to function? What is the effect actually contributing that the template alone would not?
Deliberately break the rule: move the console.log logic into a version that also does inside the effect. Predict, before running it, what symptom you'll see, then run it and see if you were right.
Add a discount toggle  and a discount computation inside total that only reads a discountRate signal when the toggle is on. Confirm, by logging inside the effect, that changing discountRate while the toggle is off does not trigger a recompute.

Pitfalls.
Treating signals like useState and expecting a render sweep.

There is no equivalent of React re invoking your component function top to bottom. Signals track fine grained read sites. Writing a signal marks its dependents stale; it does not "re render a component" in the React sense. Don't hunt for a re render lifecycle hook that doesn't exist here.
Writing to a signal inside an effect to "keep it in sync".

If you ever type inside an effect body and the value you're setting could instead be expressed as a function of the signals you just read, stop and convert it to a computed.
Assuming a computed's dependencies are fixed at declaration time.

Until showDetails is true at least once during a recomputation, label has no edge to details, changing details while showDetails is false will not invalidate label. This is correct and desired behavior, not a bug, but it surprises people who expect dependency tracking to work like a static analysis of the source code rather than a runtime record of what was actually read.
Using linkedSignal where a plain computed would do.

Reach for linkedSignal only when the value genuinely needs to be independently writable and reset on some other signal's change. If nothing ever calls on it, it isn't earning its keep over a plain computed.
Using signal where the value is actually derived.

Every extra writable signal that mirrors another value is a place where the two can drift out of sync. If a value's only reason to exist is "I need X's length/sum/formatted form," it should be a computed, not a second signal someone has to remember to update.
Putting expensive, non pure work inside a computed.

A computed can be re evaluated any time its dependencies change and something reads it, including, potentially, more than once if multiple readers pull on it before the memoized cache settles, depending on how your code structures reads. Treat the function body as something that should be cheap and free of side effects: no network calls, no mutation of external state, no console.log (that belongs in an effect). If a derivation is genuinely expensive, that's a signal you may need caching, debouncing, or to reconsider whether it should be computed on every read at all.

Terms used.

Signal graph, The set of signal, computed, and linkedSignal nodes in an application and the dependency edges between them, discovered automatically by tracking which signals are actually read during each node's evaluation.

Pull based / lazy evaluation, A model where writing a value does not immediately trigger recomputation of things that depend on it; recomputation happens only when something later reads the dependent value. Contrast with a push based model, where a write immediately propagates work outward (closer to React's render on setState behavior).

Memoization, Caching a computed result so that reading it again, when nothing it depends on has changed, returns the cached value instead of re running the derivation function., A writable reactive root. Read by calling it as a function (mySignal); written with or., A read only, lazily evaluated, memoized derivation. Its dependencies are whatever signals fn actually reads during execution, not a hand declared list. Has no., A function that re runs whenever a signal it read during its last run changes, intended for side effects that leave the reactive graph (logging, DOM work, persistence, third party integrations). Should not write to signals that could instead be expressed as a computed.

Write back anti pattern, Calling on a signal from inside an effect in order to keep it "in sync" with other signals, instead of expressing the relationship as a computed. Creates an edge invisible to the graph's own dependency tracking and produces UI that lags by a frame or microtask behind the source change., A writable signal that tracks a source signal and resets to the value produced by computation whenever source changes, while remaining independently writable (via ) in between resets. customizes change comparison; is a diagnostic only label.

Dependency edge, The link recorded between a reactive node (a computed or effect) and a signal it read during its most recent execution. Rebuilt fresh on every execution, reads inside untaken branches create no edge.

debounced (v22), A signal graph native helper for producing a value that updates only after its source has been stable for some interval, rather than on every write.

Going deeper.
Read the official Angular signals documentation for the exact, current API surface of signal, computed, and effect, options objects and equality semantics are worth confirming against the live docs rather than memorizing from any single lesson, since they are exactly the kind of detail that shifts release to release.
Read the linkedSignal documentation specifically for the difference between the simple source plus computation form and any richer form that also exposes the previous value to the computation function, that distinction matters once you need a reset that depends on both the new source and what the value used to be.
Look up debounced in the current API reference before using it in real code, it is new as of v22 and this lesson deliberately did not fabricate its call signature.

Bridge to Lesson 4 (Dependency Injection and the Injector Tree): Everything in this lesson lived inside a single component's reactive graph. The next lesson steps outward to how Angular actually gets instances of services to that component in the first place, inject, the injector tree, and how DI decisions interact with the signals you just learned to build with.


Part 8. Di And The Injector Tree.

L04, Dependency Injection and the Injector Tree.
DI is not "how I get my service", it's the substrate underneath functional guards, functional interceptors, takeUntilDestroyed, and toSignal's auto cleanup: all four exist because Angular ran your function inside an active injector, and none of them work if you call them from the wrong place.

Tier: Novice Lesson handle: Build a three level provider setup (a root scoped singleton, a route scoped feature service, and a component scoped instance), call inject for each from a place where it's legal and a place where it isn't, and write down, for each failure, exactly which injector was missing and why.

Intuition.

Picture a building with a mailroom in the basement, a supply closet on the third floor, and a personal drawer in every office. When you need paper, you don't march straight to the basement every time, you check your own drawer first. Empty? Check the floor's supply closet. Still nothing? Now you go to the basement mailroom, which has everything, because it's the one place that's guaranteed to be stocked for the whole building.

That's dependency injection in Angular, and the building's floor plan is the injector tree. Every request for "give me a Thing" walks the same path: check the nearest injector, and if it doesn't have what you asked for, walk up to its parent, and keep walking up until either something answers or you run out of building. If you run out of building, you don't get a shrug, you get a loud, specific error telling you nobody, at any level, knows how to make that thing.

Now here's the part that trips people up coming from other frameworks: in Angular, the injector isn't just a lookup table you consult on purpose. It's ambient. When Angular constructs a component, runs a route guard, or fires an HTTP interceptor, it does so inside a specific injector, the way a phone call happens inside a specific building, on a specific floor, even if you never think about the floor. inject is how you reach into whatever injector is "current" at that moment and ask it for something. That's why a functional guard can call with no constructor, no class, nothing, Angular already put it inside a live injector before running it. Take it out of that injector's reach, call it later, in a setTimeout, after the framework has moved on, and inject has nothing to reach into. It throws.

This lesson is about drawing that building's floor plan precisely: which injector answers which request, what determines how long each floor's supplies last, and how to use inject on purpose instead of by accident.

What's actually happening.

The two chains: element injectors and environment injectors.

Angular actually has two injector trees layered on top of each other, and conflating them is the single most common source of confusion.

The element injector hierarchy mirrors your component tree. Every component (and technically every DOM element that carries directives) can have its own element injector, populated by whatever it lists in its component level providers array. A parent component's element injector is visible to its children's element injectors, a child that asks for something its own element injector doesn't have will check its parent component's element injector next, and so on up the component tree.

The environment injector hierarchy is separate and coarser grained. This is the chain of singletons, plus whatever a lazy loaded route's own configuration contributes, plus the application's root providers (the ones registered when the app is bootstrapped, e.g. via, and friends). Environment injectors don't mirror the component tree at all, they mirror how the application is structured: the whole app, and any lazily loaded route boundary nested inside it.

When something asks for a dependency, Angular searches the element injector chain first (nearest component outward), and only once that chain is exhausted does it fall through to the environment injector chain (route level environment injector, if one applies, then the root environment injector). If nothing anywhere provides the thing being asked for, you get a NullInjectorError, the framework's way of saying "I walked the entire building and nobody stocks this."

Walking the resolution order, concretely.

Say a component asks for. Here's the walk, with the lifetime that comes attached to each stop:
This component's own element injector, if the component lists SomeService in its own providers array. Lifetime: exactly as long as this component instance exists. Destroy the component (navigate away, it out, whatever removes it from the tree) and this instance of SomeService is gone. A sibling component gets its own separate instance.
Ancestor component element injectors, walking up the component tree, if some parent listed SomeService in its providers. Lifetime: as long as that ancestor lives. Every descendant that resolves here shares the same instance, for as long as the ancestor stays mounted.
The nearest environment injector, for a component rendered inside a lazily loaded route, this is that route's environment injector, if the route configuration provided SomeService there. Lifetime: as long as that lazy loaded route boundary stays loaded. Angular doesn't guarantee a lazy feature's environment injector gets torn down the instant you navigate away from it in every version, treat "tied to the route boundary" as the mental model, not a guarantee about exact teardown timing.
The root environment injector, where services live. Lifetime: the entire application, from bootstrap to page unload. One instance, shared everywhere, for the life of the app.
Nothing answers., and this is a real, actionable message: it means walk back through steps 1 4 and add a provider at whichever level should own this thing.

The load bearing idea: where you provide something determines who shares an instance and how long that instance lives. That's not a side detail, it's the entire design decision you're making every time you write a providers array., the tree shakable singleton.

The most common way to register a service is. This does two things at once, and it's worth separating them because they're easy to conflate:
It makes the service a singleton for the whole application, one instance, created lazily the first time something injects it, living in the root environment injector.
It makes the service tree shakable. Because the provider is declared on the service itself, rather than listed in some central providers array, a bundler can see "nothing in this app ever injects SomeUnusedService" and delete it entirely from the shipped bundle. A service registered the old way, added to an array somewhere central, can't be proven unused by static analysis the same way, so it tends to survive tree shaking whether it's used or not.

That combination, app wide singleton, and gone from the bundle if nobody asks for it, is why is the default recommendation for most services: you get the convenience of a global singleton without paying for services you don't use.

Angular 22 adds a decorator as an ergonomic equivalent for the root singleton case, a shorter way to say "this class is a tree shakable, root provided singleton" without spelling out. Only that root provider use is confirmed here; whether covers non root scopes with the same flexibility as 's full options is not settled, so don't reach for it assuming full parity, for anything other than "singleton for the whole app," with an explicit provider configuration is the safe default until you've confirmed otherwise.

Injection context, what it is, and its boundaries.

inject doesn't take an injector as an argument. It relies on Angular having set an active injector for the duration of some operation, constructing a component, running a functional guard, running a functional interceptor, evaluating a field initializer during construction, and looks it up implicitly. That window is called the injection context.

This is exactly why a chain of features that look unrelated actually share one mechanism:
A functional guard (CanActivateFn) can call with no class or constructor at all, because the router invokes guard functions inside an injection context tied to that navigation.
A functional interceptor can call or for the same reason, runs each interceptor function inside an injection context.
takeUntilDestroyed doesn't need you to hand it a DestroyRef if you call it during construction, because it can call itself, inside the injection context that's active while your component/service is being constructed, that's the whole trick that lets it auto unsubscribe when the component or service is destroyed, without you writing ngOnDestroy by hand.
toSignal works the same way: called during construction, it can to register its own cleanup, which is why it can promise "unsubscribes automatically" without asking you to manage the subscription's lifetime yourself.

The boundary is simple to state and easy to trip over: injection context exists only during specific synchronous windows, while a class is being constructed, while a field initializer runs, inside a function Angular explicitly invokes with one set up (guards, interceptors, some lifecycle adjacent callbacks). The moment you cross an asynchronous boundary, a, a setTimeout, an event listener callback fired later, a Promise continuation, you are outside that window unless something re establishes it for you. Call inject from inside a setTimeout callback and you'll get an error telling you inject was called outside an injection context, even though the surrounding function looked like ordinary component code.

InjectionToken, for the things that aren't classes.

and constructor parameter type injection work because Angular can use the class itself as the lookup key, works because AuthService the class is a unique, identifiable thing to search for.

That trick breaks down the moment what you want to inject isn't a class: a plain configuration object, a primitive string or number (an API base URL, a feature flag), or an interface (interfaces don't exist at runtime in compiled JavaScript, so there's nothing to look a provider up by). For all of these, Angular gives you InjectionToken: you create a unique token value, provide something against that token, and inject using the token instead of a type.

The token is the identity; the type parameter is just there for editor/compiler type checking of what comes back. Reach for InjectionToken any time you catch yourself wanting to inject something that isn't a class, configuration values are the most common case.

Choosing a provider scope.

Every time you decide where to put a provider, you're really answering one question: who should share this instance, and for how long should it live?
App wide singleton, one shared instance for the entire app's lifetime. Use (or for the ergonomic root singleton case). Right for things like an auth session, an HTTP client wrapper, a logging service, anything where having two different instances disagreeing with each other would itself be a bug.
Per routed feature instance, one shared instance for everyone inside a given lazy loaded section of the app, torn down (or at least logically scoped) when you leave that section. Provide it at the route level. Right for state that's genuinely specific to one feature area and shouldn't leak into or persist for unrelated parts of the app, a shopping cart in progress service scoped to a checkout flow, for instance.
Per component instance, a fresh instance every time the component is created, shared only by that component and its descendants, gone when the component is destroyed. Provide it in the component's own providers array. Right for state that's local to one usage of a component and would be actively wrong to share, think a form wizard step service where every open instance of the wizard needs its own independent state.

injectAsync, lazily code split services (v22).

Angular 22 adds injectAsync for the case where you want a service's own code to be part of a lazy loaded chunk, rather than pulled into whatever bundle first happens to import it. It's explicitly for services that are auto provided, the note in the grounding for this lesson is specific: it requires the service to be provided via or. That's a real constraint, not incidental: injectAsync needs Angular to already know, from the class's own metadata, how to construct and register the service without you separately wiring it into a providers array somewhere, which is exactly what and give you and an ordinary manually registered provider doesn't.

Treat this as a targeted tool for a specific bundle splitting problem, a heavy service you want out of the main chunk, not a replacement for inject in the general case. Ordinary services, injected synchronously with inject, remain the default.

The workflow (copy this).

Use this any time you're deciding where a new service should live, or debugging a NullInjectorError / an "outside injection context" error.

1. Name what you're building and ask: who needs to share an instance of it?
Everyone in the whole app? One feature area? One component and its children? Write down the answer before writing any code, this answer is the scope decision.

2. Pick the provider location that matches that answer.
App wide becomes (or ). Feature wide becomes route level provider. Component and descendants becomes the component's own providers array.

3. If you hit NullInjectorError, walk the chain by hand.
Start at the component that called inject. Ask: is it provided here? In a parent component? At this route's environment injector? At root? Find the first "no", that's where you're missing a provider, or where you provided it too narrowly for who's actually asking.

4. If you hit "inject called outside an injection context," find the async boundary.
Look for the nearest, setTimeout, subscription callback, or event handler between where you wanted to call inject and the last point you know you were inside one (construction, a guard function body, an interceptor function body). Move the inject call to before that boundary, call it during construction and store the result, rather than calling it lazily inside the callback.

5. If you're writing a functional guard or interceptor, confirm you're calling inject in the function body, not deferred.
The function itself runs inside an injection context. Anything you schedule from that function to run later (a callback, a setTimeout) does not inherit that context automatically.

6. If you're injecting something that isn't a class, reach for InjectionToken instead of trying to inject an interface or a primitive directly.

Produce the artifact.

The lesson handle for L04 is: build a three level provider setup, a root scoped singleton, a route scoped feature service, and a component scoped instance, call inject for each from a legal place and an illegal place, and write down for each failure exactly which injector was missing and why.

Step 1, the root scoped singleton.

Anything, anywhere in the app, that calls gets the same instance. Confirm this by injecting it from two unrelated components and checking they see the same value after one of them mutates it.

Step 2, the route scoped feature service.

Provide a service at a specific route's configuration, rather than at root, so it's shared only among components that render under that route:

Every component rendered under and its children shares the same CheckoutFlowState. A component rendered elsewhere in the app that also calls will fail with NullInjectorError, it's outside that route's environment injector and there's no root registration to fall back to. That failure is expected and correct: write down, in your artifact, that this is the injector chain refusing to hand out an instance to something that shouldn't share it.

Step 3, the component scoped instance.

Render two elements side by side and confirm, by mutating one's state and checking the other is unaffected, that each got its own instance. This is the element injector hierarchy at work: each component instance creates its own child injector for anything in its providers array.

Step 4, one legal inject call and one illegal one.

Legal: call as a field initializer, or inside a functional guard's function body.

Illegal: defer the same call into an async callback.

Step 5, write the artifact.

For each of the four scenarios above (root singleton success, cross route boundary failure, per component isolation, injection context failure), write one sentence: which injector answered (or which one should have and didn't), and what its lifetime is. That set of four sentences is the deliverable, it's proof you can trace the resolution walk by hand instead of just trusting that DI "figures it out."

Pitfalls.

1. Assuming and "provided in the root NgModule's providers array" are the same thing.
They both end up giving you an application wide singleton, but only gives you tree shakability. A service registered the older way, in an array, can't be proven unused by static analysis in the same way and tends to ship even if nothing injects it.

Fix: default to for app wide services unless you have a specific reason to register the provider elsewhere.

2. Providing a service at the component level "just to be safe."
Every component instance gets its own copy, which silently breaks any assumption that state is shared. A common bug shape: two sibling components both display "the current user," one provides SessionService locally by accident (maybe copy pasted from a component that legitimately needed component scope), and now they show different values because they're not looking at the same instance.

Fix: only add a service to a component's own providers array when you specifically want a fresh instance per component. If you're not sure, that's a sign you want the app wide or route scoped version instead.

3. Calling inject inside a callback and being confused by the error.
The error message, "inject must be called from an injection context", is precise, but it's easy to misread the cause as "I'm not in a component" when the real cause is "I crossed an async boundary." You can be squarely inside a component's constructor and still get this error if you call inject from inside a chained off something you kicked off during construction.

Fix: call inject synchronously, early, and store the result in a variable or field. Never call inject lazily "when you need it" inside a callback.

4. Treating as a drop in replacement for every use.
Only the root provider use of is confirmed here. If you need anything beyond "tree shakable app wide singleton", a specific factory function, a specific token to provide against, non root scoping, don't assume supports it just because it looks like a shorthand for.

Fix: use for the plain root singleton case; fall back to with an explicit provider configuration for anything more specific, until you've confirmed covers it.

5. Forgetting that route level providers aren't guaranteed to tear down instantly on navigation.
It's tempting to treat a route scoped service as "definitely destroyed the moment the user navigates away," the way a component scoped service is destroyed when the component unmounts. Treat "tied to the route boundary" as the right mental model for scope (who shares it) without assuming precise teardown timing is identical to component destruction.

Fix: if a route scoped service holds something that must be cleaned up promptly (a subscription, a timer, an open connection), don't rely on injector teardown alone, clean it up explicitly, the same way you would in a component's own lifecycle hook.

6. Confusing "the function that ran inside an injection context" with "everything that function schedules."
A functional guard's body is inside an injection context. A callback fired later, in response to an HTTP response coming back, is not automatically inside that same context, because time has passed and the framework's bookkeeping for that navigation may have already moved on.

Fix: call inject at the top of the guard/interceptor function, before any asynchronous work starts, and close over the result.

Terms used.
Injector, the object responsible for looking up and constructing dependencies. Angular maintains many of them, arranged in a tree.
Injector tree, the overall hierarchical structure of injectors that Angular walks when resolving a dependency.
Element injector, an injector tied to a component (or directive bearing element), populated by that component's own providers array. Chains through the component tree, parent to child.
Environment injector, a coarser grained injector tied to the application's structure rather than the component tree: the root environment injector (app wide) and, for lazily loaded routes, a route level environment injector., a provider configuration on that registers a service as an app wide, tree shakable singleton in the root environment injector.
Tree shakable, capable of being removed entirely from the shipped bundle by a bundler, if static analysis can prove nothing ever uses it., a v22 decorator that provides an ergonomic shorthand for the root provider, tree shakable singleton case. Only that root use is confirmed; do not assume it has full parity with every option.
inject, the function used to request a dependency from whatever injector is active at the moment it's called. Must be called from within an injection context.
Injection context, the window during which inject is legal: while a class is being constructed, while a field initializer runs, or inside a function Angular explicitly invokes with a context already set up (a functional guard, a functional interceptor). Does not automatically persist across asynchronous boundaries.
NullInjectorError, the error Angular throws when a dependency is requested and no injector anywhere in the chain, up to and including root, has a provider for it.
InjectionToken, a unique token used as the lookup key for injecting something that isn't a class: configuration values, primitives, or interfaces that don't exist at runtime.
Functional guard (CanActivateFn), a plain function, run by the router inside an injection context tied to the current navigation, that can call inject to reach services and returns true, false, or a UrlTree to redirect.
Functional interceptor, a plain function registered via, run inside an injection context for each outgoing HTTP request, that can call inject to reach services like an auth token provider.
takeUntilDestroyed, an RxJS interop operator that, when called during construction, uses internally to automatically unsubscribe when the enclosing component or service is destroyed.
toSignal, converts an Observable to a signal; when called during construction it registers its own cleanup via the active injection context, so the underlying subscription is torn down automatically.
injectAsync, a v22 function for lazily code split services; requires the service be auto provided via or.
Provider scope, the decision of which injector a dependency is registered on, which determines both who shares the resulting instance and how long that instance lives.

Going deeper.

Before moving to L05.

Do the full three level exercise from "Produce the artifact" in a real (even throwaway) Angular project, not just on paper. Trigger the NullInjectorError on purpose by injecting the route scoped service from a component outside that route, and read the actual error message Angular gives you, get used to what it looks like so you recognize it instantly later. Then trigger the "outside injection context" error on purpose too, with the setTimeout example above, and read that message as well. Recognizing these two errors on sight, and immediately knowing which of the workflow's diagnostic steps to reach for, is most of what separates "DI is confusing" from "DI is a tool I use on purpose."

Bridging to L05.

Everything in this lesson has been about reaching a dependency once you know its scope. But a huge fraction of real services aren't just plain objects sitting in an injector, they're wrappers around asynchronous, push based data: HTTP responses, WebSocket messages, timers, user input streams. Angular's ambient idiom for that kind of data has, for most of its history, been RxJS: Observables, operators, subscriptions. L05 picks up where this lesson leaves off, you now know how to get a service via inject and how its lifetime is scoped; next you'll learn the reactive vocabulary those services typically speak in, and how to bridge that vocabulary into the signal based world from L03 without leaking subscriptions, using exactly the DestroyRef powered auto cleanup mechanism this lesson just explained the "why" of.


Part 9. Rxjs Idiom And Signal Interop.

RxJS as the Ambient Idiom, and Signal Interop.
You don't choose RxJS. Angular chose it for you, decades ago, and now hands you a bridge back out.

Tier: Intermediate Lesson handle: Build a type ahead search twice, once as a hand written RxJS pipeline with switchMap, once with rxResource/httpResource in the signal graph. Then write the two sentence rule your team would use to pick between them.

Intuition.

Imagine your apartment building has two utilities. Water arrives through pipes: it flows continuously, you can turn a tap on and off, and if you leave the tap running while you're not home, water goes down the drain whether you wanted it to or not. Electricity arrives through a meter that just reports a number: how much you've used, right now, as a single readable value. You don't "subscribe" to electricity, you read the meter, and if the number needs updating because a device switched on, that's the meter's problem, not yours.

Observables are the water pipes. Signals are the meter.

Angular's own plumbing, HttpClient, the router's navigation events, a form control's valueChanges, was built when water pipes were the only utility available, and it still speaks that language today. You cannot avoid touching a pipe in real Angular code: call and what comes back is an observable, not a promise, not a signal. Subscribe to router events and you get a stream. Watch a form control for changes and you get a stream. This is not legacy cruft waiting to be swept away, it is the ambient idiom, the water system the building was plumbed with.

But somewhere around v16, Angular also installed a meter. Signals became the way the framework tracks state, the values a template reads, the things that trigger a re render. And the honest, current position, as of 2026, is a division of labor rather than a replacement: RxJS is for event streams that have time semantics, cancellation, retry, debounce, backpressure, ordering, and signals are for state. A stream of keystrokes racing an API is a pipe problem. Whether the search results panel is currently showing is a meter problem.

This lesson is about getting fluent enough in the pipe language to read and write real Angular code, learning the small set of operators that actually carry meaning, and then learning the valve that lets water become a meter reading, and the tap that turns a meter reading back into a stream, for the rare case you need to leave the building through the pipes again.

What's actually happening.

Why you can't opt out.

Three surfaces in Angular hand you an observable whether you asked for one or not:
HttpClient, every method (get, post, put, delete.) returns, not a promise. This matters immediately: nothing happens until something subscribes. A call to that nobody subscribes to never fires the request at all. This trips up people coming from fetch, where the request fires the moment you call the function.
Router events, the router exposes a stream of navigation lifecycle events (start, end, cancel, error, and more granular resolution/activation events) as an observable. If you want to react to "navigation just finished," you are filtering an event stream, not registering a single callback.
Reactive form valueChanges, a FormControl or FormGroup exposes its value changes as an observable stream, not a signal, even in a codebase that has otherwise gone all in on signals for everything else. (Rung 8 covers how Signal Forms change this story for new forms; reactive forms still speak observables.)

Because these three surfaces are unavoidable in any nontrivial app, "I don't use RxJS" is not a real option in Angular the way it might be in a hookless React codebase that only ever awaits promises. You will read chains in code you didn't write, and you need to know what they do.

Cold vs hot: the single most load bearing distinction.

An observable is not "a value that changes over time" in the way a signal is. It is a recipe for producing values, and the recipe only runs when someone subscribes.

A cold observable runs its producing logic independently for every subscriber. is cold: if two different pieces of code each subscribe to the same Observable returned by, Angular's HttpClient fires the network request twice, once per subscription. This is the single most common RxJS related bug in Angular apps: subscribing to the same HTTP call in two places (say, once in a template's async pipe and once in a ngOnInit for logging) and being confused why the network tab shows two requests.

A hot observable is already running, broadcasting to whoever happens to be listening, indifferent to whether anyone is. Router events are effectively hot, navigations happen whether or not you're subscribed, and a late subscriber misses whatever already happened. UI events (clicks, keystrokes wrapped in an observable) behave the same way.

The operator that turns a cold, expensive to repeat observable into something subscribers can share is shareReplay. It multicasts the source to all subscribers and replays a buffered number of the most recent values to any subscriber that joins late. The classic use: an app config fetch that many components need but that should only ever hit the network once, cached and replayed to every late subscriber. Reach for it when you notice a network call firing more times than you have distinct triggers for it, that symptom is cold observable re subscription, and shareReplay (applied once, at the source) is the fix.

The four flattening operators, by what happens to the in flight request.

Angular code is full of a specific shape: an outer stream (say, a search box's keystrokes) needs to be turned, for each value, into an inner stream (an HTTP call for that search term), and then flattened back into a single stream the template can consume. The operator you pick decides one thing, and one thing only: what happens to the in flight inner observable when a new outer value arrives before the inner one finishes.
switchMap, cancels the in flight inner subscription and switches to the new one. This is the type ahead operator: if the user types "ang" then "angu" before the "ang" search returns, you don't want the stale "ang" results to ever reach the screen. switchMap unsubscribes from the old inner observable (which, for an HTTP call, cancels the request) and subscribes to the new one. Only the latest keystroke's results ever get delivered.
concatMap, queues. It waits for the current inner observable to complete before starting the next one, preserving strict order. This is the operator for a sequence of writes that must land in the order they were issued, save operation A must finish before save operation B starts, even if B was requested while A was still in flight. Using switchMap here would silently drop A's write.
mergeMap, runs every inner observable concurrently, delivering results as each one resolves, in whatever order they actually finish. This is the operator for independent fire and forget work where order and staleness don't matter, say, kicking off several unrelated analytics pings and not caring which one lands first.
exhaustMap, ignores new outer values entirely while an inner observable is still in flight. This is the double submit guard operator: a form's submit button emits a click stream, and you want the second click (fired by an impatient user before the first request returns) to be dropped on the floor, not queued and not cancelling the first request.

If you remember nothing else from this section, remember the question each operator answers: what should happen to the in flight request when a new one arrives? Cancel it becomes switchMap. Queue it becomes concatMap. Run both becomes mergeMap. Ignore the new one becomes exhaustMap.

Error handling with catchError.

Every one of these pipelines needs to survive an error, because an unhandled error in an RxJS stream completes the stream, permanently. If your type ahead pipeline's inner HTTP call throws and nothing catches it, the outer subscription dies, and the search box stops responding to any future keystroke, not just the one that failed.

catchError intercepts an error and lets you return a replacement observable, typically, so the outer stream survives. The placement matters: put catchError inside the flattening operator's inner pipeline (catching the inner HTTP call's error) so only that one request's failure is absorbed, not the whole outer stream. Put it outside, and one failed search kills type ahead for the rest of the session.

toSignal: subscribing so you don't have to.

is the bridge from pipes to the meter. Its central function is toSignal, and it does two things that matter enough to memorize:
It subscribes immediately, when you call it (not lazily, not on first read), because a signal needs a current value to return the moment something reads it, and there is no way to have a current value without having already started listening to the source.
It unsubscribes automatically when its injection context is destroyed.

That second behavior is rung 4, dependency injection and the injector tree, paying for itself. toSignal needs to know when to stop listening, and it finds that out by using the ambient injection context (the same mechanism that lets a functional guard or interceptor call inject) to hook into the destruction of whatever created it, typically a component. When the component is destroyed, toSignal's underlying subscription is torn down with it, with no ngOnDestroy boilerplate and no manually managed Subscription object to unsubscribe by hand.

The common call shape supplies an initial value for the signal to hold before the source emits anything. Without an initial value, the signal starts undefined until the first emission arrives, which is fine for some UIs and a null check headache for others, so supplying initialValue explicitly is usually the right default.

Once you've called toSignal on, say, a form's valueChanges or a router event stream, the result behaves like any other signal: read it in a template, feed it into a computed, and it just participates in the rest of the signal graph rung 3 already taught you to reason about. This is the seam where "the framework speaks observables" stops being your problem, you cross it once, at the boundary, and everything downstream is meter reading.

toObservable: the tap, for the rare trip back out.

toObservable runs the interop the other direction: given a signal, it returns an observable that emits the signal's current value and then a new value every time the signal changes. You reach for this only when something downstream genuinely needs pipe semantics that signals don't have on their own, feeding a signal derived value into an existing RxJS pipeline that does debouncing, retries, or combination with other streams via operators like combineLatest.

This should be the exception, not the default. If you find yourself converting a signal to an observable just to combineLatest it with another converted signal and then converting the result back with toSignal, that's usually a sign the logic belongs in a computed instead, signals already compose. Reach for toObservable when the destination is a genuine pipe (an existing RxJS based library, a stream that needs debounceTime or retry semantics), not as a habit.

resource, rxResource, and httpResource: the packaged path, stable in v22.

Wiring toSignal around every HTTP call by hand is exactly the kind of boilerplate a framework should absorb, and Angular now does. resource, rxResource, and httpResource are stable as of v22 (they were experimental/developer preview before). They express "asynchronous data that belongs in the signal graph" as a first class citizen: you get a resource whose status, value, and reload capability are all signals, without you writing the subscribe/unsubscribe plumbing yourself.

httpResource is the specific shape for HTTP data, it wraps an HTTP request as a resource driven by reactive parameters (change a signal the request depends on, and the resource refetches), so a search box's signal can drive a resource directly without you hand assembling a switchMap pipeline for the common case. httpResource integrates with Transfer State in v22, meaning data fetched during server side rendering can be handed to the client without an unnecessary duplicate fetch on hydration. rxResource is the more general form for when the underlying async source is an arbitrary RxJS observable rather than specifically an HTTP call.

The practical guidance this gives you: for the common case of "I need server data to live in the signal graph, with loading/error state, possibly refetched when some signal changes," reach for httpResource or rxResource first. Reach for a hand written switchMap pipeline plus toSignal when you need RxJS specific control that the resource APIs don't expose, genuinely custom cancellation semantics, combining several unrelated streams before the result lands in a signal, or debounce/retry logic more intricate than what the resource surface offers. Rung 5 is where you learn to write the manual pipeline; knowing when not to is part of the same competence.

The workflow (copy this).

1. Identify the shape of the problem before picking a tool. Ask: does this need to live in the signal graph as state (something a template reads, something derived values depend on), or is it fundamentally a stream with time semantics (cancellation, ordering, retry, debounce)? State goes in signals. Time semantics logic goes in RxJS, then crosses the bridge once at the end.

2. For "state that happens to arrive async," reach for httpResource/rxResource first. Wire the request directly against whatever signal parameters it depends on. Check whether the built in status/reload surface already gives you what the UI needs before writing anything by hand.

3. For "an event stream with real time semantics," write the RxJS pipeline and pick the flattening operator by asking the one question: what should happen to the in flight inner request when a new outer value arrives? Cancel (switchMap), queue (concatMap), run concurrently (mergeMap), or ignore the new one (exhaustMap).

4. Put catchError inside the inner pipeline, not around the whole outer stream, so one failed inner call doesn't permanently kill the entire outer subscription.

5. If the pipeline's cold source is expensive and multiple subscribers need it, add shareReplay once, at the source, don't let each subscriber trigger its own independent fetch.

6. Cross into the signal graph exactly once, at the boundary, with. Don't sprinkle toSignal calls throughout a component; call it near where the observable originates and pass the resulting signal down.

7. Only reach for toObservable when something downstream is a genuine pipe consumer, an existing RxJS based integration, or operators signals don't have. If you're about to convert back to a signal immediately after, look for a computed instead.

8. Verify the network tab, not just the code. For any cold observable (especially http.get), check that the number of actual requests matches the number of logical triggers you intended, a mismatch is almost always a missing shareReplay or an accidental double subscription.

Produce the artifact.

Build a type ahead search twice, against the same backend endpoint and the same input box:

Version A, hand written RxJS. Wire the input's keystrokes into an observable, switchMap into the HTTP call, catchError inside the inner pipeline with a fallback empty results value, and toSignal the result with an initialValue of an empty array so the template never has to null check. Confirm in the network tab that typing three fast keystrokes produces at most one completed, unstale response reaching the screen, earlier in flight requests should visibly cancel.

Version B, httpResource/rxResource in the signal graph. Drive the same request from a signal holding the search term, letting the resource's own request cancellation on param change behavior do what switchMap did by hand in Version A. Confirm the same network behavior.

The artifact is a short written comparison, not just working code: which version had less code, which one was easier to add a loading spinner to, and which one would be easier to hand to someone who has never seen RxJS. End with the two sentence rule your team would actually use, something like: "If it's server data that a signal driven UI needs to display, reach for httpResource/rxResource first. Drop to hand written RxJS only when you need cancellation, ordering, or combination logic the resource API doesn't expose."

Pitfalls.

Subscribing to the same cold observable twice and getting two network requests. This is the single most common RxJS mistake in Angular. is cold, every subscription re runs the request. If your template uses on an observable and your component code also subscribes to it (say, to log something), you've triggered the HTTP call twice. Fix: subscribe once, at the source, and share the result (shareReplay, or better, hold it as a signal via toSignal and read the signal everywhere).

Reaching for switchMap on a sequence of writes. switchMap cancels the in flight inner observable the moment a new outer value arrives. That's exactly correct for search as you type and exactly wrong for "save this record, then save the next edit", if the second edit fires before the first save's HTTP response returns, switchMap cancels the first save, and the first edit is silently lost. That's a concatMap job: preserve order, don't cancel.

Letting catchError swallow the outer stream instead of just the inner one. If catchError sits outside a switchMap/exhaustMap/etc. rather than inside the inner pipeline, one failed request permanently completes the whole outer subscription, meaning a single API hiccup stops a type ahead search from ever working again for the rest of that component's lifetime, with no error and no obvious symptom beyond "the search box just stopped responding."

Forgetting to supply initialValue to toSignal and then null checking everywhere downstream. Without it, the signal reads undefined until the source's first emission. If a computed or template assumes an array or object shape immediately, you get a runtime error on first render, not a graceful loading state. Supply initialValue explicitly, an empty array, an empty object, a small loading state sentinel, so the type is right from the first read.

Converting signals to observables and back for no reason. then again is a sign the logic never needed to leave the signal graph, it belongs in a computed. Reserve toObservable for genuine pipe consumers.

Not knowing toSignal's cleanup depends on injection context. If you call toSignal somewhere outside a valid injection context (say, inside a setTimeout callback or after an await, where the ambient context is no longer available), you either get an error or lose the automatic unsubscribe behavior, depending on how it's invoked. Call it during construction/field initialization time, in the normal places inject is legal, the same rule rung 4 taught for inject itself applies here, because toSignal uses the same mechanism.

Reaching for a hand written switchMap + toSignal pipeline out of habit when httpResource already does it. Since httpResource/rxResource are stable in v22, writing the manual version for a plain "signal driven parameter becomes HTTP data" case is now usually more code for the same behavior, not less risk. Reserve the manual pipeline for cases the resource API genuinely doesn't cover.

Asserting a specific RxJS version. Don't. This lesson deliberately never names one, and neither should you when writing about Angular 22, the exact bundled/peer version is not something to state from memory.

Terms used.

Observable, A lazy, push based stream that produces zero or more values over time to whoever subscribes. Nothing runs until a subscription exists.

Cold observable, An observable whose producing logic re runs independently for every subscriber. is cold: two subscriptions mean two network requests.

Hot observable, An observable that produces values on its own schedule regardless of whether anyone is subscribed; a late subscriber misses what already happened. Router events behave this way.

shareReplay, An operator that multicasts a source to all subscribers and replays buffered recent values to late subscribers, turning a cold, expensive to repeat source into something safely shared.

Flattening operator, Any of switchMap, concatMap, mergeMap, exhaustMap, operators that map each outer value to an inner observable and flatten the result into a single stream, differing in what happens to an in flight inner subscription when a new outer value arrives.

switchMap, Cancels the in flight inner observable and switches to the new one. The type ahead operator.

concatMap, Queues; waits for the current inner observable to complete before starting the next, preserving order. The ordered writes operator.

mergeMap, Runs every inner observable concurrently, delivering results as each resolves. The independent concurrent work operator.

exhaustMap, Ignores new outer values while an inner observable is still in flight. The double submit guard operator.

catchError, An operator that intercepts an error on a stream and returns a replacement observable, letting the stream survive instead of completing permanently on error., The package providing the bridge functions between observables and signals., Subscribes to an observable immediately and returns a signal reflecting its latest value; unsubscribes automatically when its injection context is destroyed. initialValue supplies the signal's value before the source's first emission., Returns an observable that emits a signal's current value and then a new value on every subsequent change; the interop bridge in the other direction.

resource, A stable (as of v22) API expressing asynchronous data as a first class part of the signal graph, with status/value/reload as signals.

rxResource, The resource variant driven by an arbitrary RxJS observable as its async source.

httpResource, The resource variant specialized for HTTP requests, driven by reactive parameters; integrates with Transfer State in v22.

Injection context, The ambient context in which inject style APIs are legal to call; toSignal uses it to know when to unsubscribe automatically (see rung 4).

Going deeper.

The line between "this belongs in RxJS" and "this belongs in signals" is not always crisp in practice, and reasonable engineers land in different places on the edge cases, a debounced search box's keystroke handling is unambiguously a stream, but whether the debounced term itself should then be a signal or stay in the pipe until the HTTP call resolves is a judgment call, and you'll see both done well in real codebases. Read a few older (pre signals) Angular codebases that manage all state through BehaviorSubjects and services, and notice how much boilerplate existed just to give a stream a "current value", that boilerplate is precisely what signals were built to remove, and seeing it in its native habitat makes the motivation for toSignal concrete rather than abstract.

Spend real time with combineLatest, forkJoin, and debounceTime even though they weren't drilled here, they show up constantly in router event handling and multi source form validation, and they compose with the flattening operators covered above rather than replacing them.

Once httpResource/rxResource feel natural for the common case, the next honest question is the one rung 6 will force: what does an interceptor do to a request that a resource API issues on your behalf, and how do you reason about auth headers and retry logic for requests you no longer write the call for by hand? That's where DI (rung 4), the interceptor chain, and this rung's resource APIs all meet.


Part 10. Http Interceptors And Jwt.

HttpClient, Functional Interceptors, and the JWT Story.
Configure HttpClient the v22 way and build a production JWT interceptor with single flight refresh, on immutable requests.

Tier: Intermediate Lesson handle: Write a functional interceptor that attaches a bearer token, then extend it into a real 401 refresh pipeline where ten concurrent failures trigger exactly one refresh call.

Intuition.

Picture airport security with a single ID check kiosk that every passenger has to pass through before reaching the gates. The kiosk doesn't touch your boarding pass, it can't, boarding passes are printed on paper that would tear if you tried to scribble on it mid line. Instead, the agent looks at your ID, takes a fresh photocopy of your boarding pass, staples a "verified" sticker to the copy, and sends the copy onward. Your original pass never changes. If your ID has expired, the agent doesn't just wave you through and hope, they pull you aside, send a runner to the passport office to get you a new one, and while that runner is out, every other expired ID passenger who shows up gets told "wait here, someone's already gone to fix this for the whole line" instead of each one sending their own runner. One trip to the passport office serves everyone who was stuck at that moment. If the runner comes back empty handed, the whole stalled line gets escorted to the exit rather than left standing at the kiosk forever.

That's the entire shape of this lesson. The kiosk is an interceptor, a checkpoint every outgoing request passes through. The photocopy not scribble rule is request immutability, you clone, you never mutate. The single runner serving the whole stalled line is single flight refresh, one shared token refresh call services every concurrent 401, not one refresh per failed request. And the escort to the exit is the redirect to login that fires exactly once when the runner comes back empty handed.

Everything else in HttpClient, the interceptor chain, the FetchBackend, the progress event split, is scaffolding around that one story. Get the JWT story right and the rest is straightforward configuration.

What's actually happening.

An interceptor is DI plus RxJS, nothing more.

In modern Angular, a functional interceptor is not a special framework concept bolted onto HTTP. It is a plain function with a specific signature that you register once at bootstrap. Strip away the ceremony and here's what it actually is:

Read that signature slowly, because it tells you everything about how interceptors compose, the request as it currently stands. Not yours to change in place; more on that below., a function you call to hand the request to whatever comes next in the chain (the next interceptor, or eventually the network). It returns an.
The return type, your interceptor itself must return an. Usually that's just or, but because it's RxJS, you can also pipe operators onto whatever next gives you, catchError, switchMap, tap, anything in the RxJS toolbox is fair game.

Nothing here is a decorator, a class, or a lifecycle hook. It's a function that happens to run inside Angular's dependency injection context, which means you can call inject at the top of it to reach services, an AuthService for the current token, a Router for redirecting, an HttpClient for making a separate refresh call. That's the whole trick: DI gives you access to services, RxJS gives you a pipeline to transform the request/response stream. An interceptor is where those two things meet.

You register interceptors through provideHttpClient:

The array order is the chain order, the first function in the array is the outermost wrapper, the one that sees the request first (on the way out) and the response last (on the way back in). Section three of this lesson makes that concrete with a diagram, because getting the order wrong is one of the most common interceptor bugs.

Immutability is not a style preference, it's enforced by the type.

HttpRequest instances are designed to be treated as immutable. There is no supported way to reach into a request object and flip a header in place and have that change propagate. If you try something like assigning directly onto a headers like property, you are, at best, mutating a value nobody downstream reads, and your "fix" silently does nothing, the request that actually goes over the wire is unaffected, and there's no error to tell you why your auth header never showed up on the server.

The correct move is always the same: call, pass it the fields you want changed, and use the result.

Two immutability layers are stacked here, and it's worth separating them:
produces a new HttpRequest with the given overrides merged in; the original req is untouched. You pass the clone onward, not.
itself returns a new HttpHeaders instance rather than mutating the existing headers collection. HttpHeaders is immutable the same way HttpRequest is, every mutating sounding method (append, set, delete) actually returns a fresh object.

Get in the habit of reading calls as "build a new request that is exactly like this one except for what I list here," never as "edit this request." That mental model is the single highest leverage fix for the most common interceptor bug there is: writing an interceptor that appears to run (breakpoints hit, logs print) but has zero observable effect on the actual outgoing request, because the mutation landed on a value that was thrown away.

The chain, in order, with a short circuit.

An interceptor chain is exactly what the airport kiosk analogy suggests: a sequence of checkpoints, each one wrapping the next, terminating at the actual network call. A typical production chain might be: attach the auth header, log the request, retry on transient failure, then finally hand off to the backend that actually talks to the network.

Two things to notice in that diagram. First, the request travels down the chain in array order (auth, then logging, then retry, then the backend) but the response travels back up in reverse order, the last interceptor to touch the outgoing request is the first to see the incoming response. Second, a 401 doesn't have to propagate all the way back to the component as a raw error, the auth interceptor is exactly the place positioned to intercept it, attempt a fix (refresh the token), and either replay the request transparently or short circuit the whole chain with a redirect. The component that originally called never needs to know a refresh happened at all, unless it fails.

The real JWT story: single flight refresh.

Here's the problem a naive 401 handler creates. Imagine a dashboard page fires off ten parallel requests on load, one for the user profile, one for notifications, one for each of eight widgets. If the access token expired one second before the page loaded, all ten requests come back at roughly the same instant. A naive interceptor that says "on 401, refresh the token, then retry" will fire ten separate refresh calls, racing each other, likely invalidating each other's refresh tokens or at minimum hammering the auth server for one logical event.

The fix is a single flight pattern: the first 401 to arrive starts the refresh and remembers that a refresh is in progress; every 401 that arrives while a refresh is already in flight waits on that same in progress call instead of starting its own. When the shared refresh resolves, every waiting request replays itself with the new token. If the shared refresh fails, every waiting request fails together and the app redirects to login exactly once, not once per stalled request.

And the failure branch, the runner comes back empty handed:

The mechanism that makes "queue Request B instead of starting a second refresh" possible is an RxJS shared observable for the in progress refresh call. The rough shape:

The load bearing detail is refreshInFlight$ living outside the function body, at module scope or on an injectable service, so that every concurrent invocation of authInterceptor for every stalled request reads and writes the same variable. That's what turns "ten 401s" into "one refresh call, ten replays." A refresh observable also needs to be reset (set back to null) once it settles, whether it succeeds or fails, so the next legitimate expiry starts a fresh refresh rather than replaying a stale, already resolved one. The comment about "a multicasting operator belongs here" is deliberately left as a pointer rather than a specific operator name, which RxJS operator best shares one in flight call across multiple late subscribers is exactly the kind of interop concern the RxJS lesson earlier in this ladder covers in depth, and naming the wrong one here would be worse than leaving it as an exercise.

The two version tells.

Two small facts separate a v22 accurate interceptor setup from one written for an older Angular and never updated:

FetchBackend is the default now, so don't add withFetch. Older guides tell you to opt into the Fetch API backend by adding withFetch to your call, because HttpClient used to default to XMLHttpRequest under the hood. As of v22, FetchBackend is the default, withFetch still exists but is deprecated precisely because it's now redundant. If you see it in a snippet you're copying, drop it.

reportProgress is deprecated, it split into two flags. The old single option on a request told HttpClient to emit progress events, conflating upload and download progress under one switch. In v22, that option is deprecated in favor of two separate flags, reportDownloadProgress and reportUploadProgress, so you can opt into tracking one direction without paying for events on the other. If a request only needs upload progress events (a file upload progress bar, say), the split flag lets you ask for exactly that instead of the old all or nothing switch.

Neither of these changes the interceptor story itself, they're configuration details on how requests are constructed and how the backend executes them, but they're the fastest way to tell whether a piece of HttpClient code in front of you (or that you're about to write) is current.

Contrast with the legacy class based interceptor.

Code written against older Angular versions uses a different shape entirely: a class implementing an HttpInterceptor interface, with an method, registered as a multi provider token in an NgModule. You'll meet this in existing codebases, so it's worth recognizing on sight even though it's not what you'd write today:

The differences that matter when you're reading old code: next is an object with a method rather than a plain function you call directly; the interceptor is a class you instantiate via DI and register with HTTP INTERCEPTORS as a multi provider, rather than a function passed into; and the class carries its dependencies as constructor injected fields rather than calling inject inline. The underlying request immutability rule, clone, never mutate, is identical in both eras, because it's a property of HttpRequest itself, not of which interceptor style is wrapping it.

The workflow (copy this).
Register HttpClient with the interceptor array, in the order you want the chain to run:

Put the auth interceptor first (outermost) if you want it to see every request before anything else touches it, and to see the final response last, closest to how the component receives it.
Write the interceptor as a plain function matching the exact signature. Call inject at the top for any services you need, never accept them as constructor parameters, there's no constructor.
Never touch req or req.headers directly. Every change goes through, and every header change goes through /, each producing a new value you thread through the clone.
Attach the token unconditionally on the way out. Don't try to special case which requests need auth inside the interceptor unless you have a real reason (a public endpoint, say), keep the happy path simple: if a token exists, attach it.
Catch 401 specifically, using catchError on what returns, and check before doing anything refresh related, other error codes should pass straight through.
Guard the refresh call with shared, module scoped (or service scoped) state. Before starting a new refresh call, check whether one is already in flight; if so, subscribe to that one instead of starting a second. This is the single flight guarantee, it is the difference between a correct interceptor and one that quietly DDoSes your own auth server on every token expiry.
Replay the original request with the new token once refresh resolves, using switchMap back into. Reset the shared in flight state so the next expiry starts fresh.
On refresh failure, redirect once and propagate the error. Clear the shared state, call exactly one time regardless of how many queued requests are failing simultaneously, and let each queued request's own subscriber see the error so calling code can respond (show a message, stop a spinner) rather than hanging forever.
Confirm the two version tells in your provider setup: no withFetch anywhere (it's redundant, FetchBackend is already the default), and any progress tracking request uses reportDownloadProgress / reportUploadProgress, not the deprecated combined reportProgress.

Produce the artifact.

Build a small interceptor module with three files:
auth.interceptor.ts, the functional interceptor from this lesson: attach token on the way out, catch 401, single flight refresh, replay, redirect once on failure. Use real inject calls against whatever minimal AuthService shape you sketch (an accessToken signal and a refreshToken method returning an is enough).
logging.interceptor.ts, a second interceptor that just logs method, URL, and status on the way through, placed after the auth interceptor in the array. This exists purely so you can prove chain ordering to yourself.
app.config.ts (or wherever you call provideHttpClient), wire both interceptors in via.

Then write a short scratch test, a fake backend or a mocked HttpTestingController style setup is fine conceptually even if you don't wire up full test infrastructure, that fires three simultaneous requests, has all three come back, and asserts (by counting calls, or just by console output) that exactly one call reached your mock refresh endpoint and all three original requests were replayed successfully afterward. That single assertion, one refresh call, not three, is the artifact that proves you actually built single flight refresh and not just "refresh on 401."

Pitfalls.

Pitfall 1: Mutating req.headers directly and wondering why auth never attaches.

Symptom: You write something like reaching into req.headers and calling a setter as if it mutates in place, the interceptor runs (you can confirm with a log or breakpoint), but the request that hits the network in DevTools has no Authorization header at all.

Fix: HttpHeaders methods return new instances; they don't mutate. Always capture the return value and feed it into, and always use the cloned request, never the original req, when calling.

Pitfall 2: Passing the original req to next after cloning.

Symptom: You correctly build, but then write instead of, an easy typo when the two variable names are similar. The clone was built for nothing; the original, unmodified request goes out.

Fix: Name the clone something distinctly different from req (authedReq, withAuthHeader, whatever reads clearly), and make it a habit to re read the line that calls specifically checking which variable it references.

Pitfall 3: Starting a new refresh call for every concurrent 401.

Symptom: A page that fires several requests in parallel, hitting an expired token, results in multiple simultaneous calls to your refresh endpoint, visible in the network tab as a burst of calls instead of one. In the worst case, refresh tokens that are single use get invalidated by the second call before the first one's response even lands, and every request in the burst fails.

Fix: Hold the in progress refresh Observable in module level or service level shared state, check it before starting a new refresh, and have every concurrent 401 subscribe to the same shared observable rather than calling the refresh endpoint itself.

Pitfall 4: Forgetting to clear the shared refresh state after it resolves.

Symptom: The first token expiry refreshes correctly, but every subsequent 401 for the rest of the session replays against the same, now stale refresh result instead of triggering a new refresh, because the shared "in flight" reference was never reset to null (or equivalent) once the call settled.

Fix: Reset the shared state in both the success and failure paths of the refresh call, not just on failure. Treat "a refresh happened and finished" as the trigger to clear the flag, regardless of which way it finished.

Pitfall 5: Redirecting to login once per queued request instead of once total.

Symptom: A failed refresh with several queued requests results in multiple calls firing in the same tick, which is at best redundant and at worst causes visible navigation flicker or duplicate side effects (analytics events, toasts) tied to the redirect.

Fix: Gate the redirect the same way you gated the refresh call itself, trigger it once, at the point where the shared refresh observable errors, not inside each individual queued request's own error handler. Each queued request should still propagate its own error to its own caller; only the navigation itself needs to be singular.

Pitfall 6: Copying withFetch from an older snippet.

Symptom: A call that looks correct and doesn't error, but carries a deprecated, redundant option that a v22 aware reviewer will flag immediately.

Fix: Drop withFetch. FetchBackend is the default in v22; the function that used to opt into it has nothing left to do.

Pitfall 7: Using the deprecated combined reportProgress flag.

Symptom: A file upload feature sets on a request expecting upload progress events, following a pattern from older documentation, and it technically still works but is flagged as deprecated in current tooling or docs.

Fix: Use reportUploadProgress (or reportDownloadProgress, for the download direction) instead of the combined flag, and only enable the direction you actually need events for.

Pitfall 8: Treating every non 2xx response as a 401 refresh trigger.

Symptom: The interceptor's catchError block runs refresh logic on any error at all, a 500, a network timeout, a validation 400, because the status check was written loosely or omitted, silently swallowing unrelated failures behind an irrelevant refresh attempt.

Fix: Explicitly check before doing anything refresh related, and re throw  for every other case so unrelated errors reach the calling code unmodified.

Terms used.

Functional interceptor
A plain function matching the signature, registered via. The current idiom, replacing the older class based HttpInterceptor pattern.

HttpHandlerFn
The type of the next parameter passed into a functional interceptor, a function you call with a request (original or cloned) to continue the chain, returning an.

Request immutability
The property that HttpRequest (and HttpHeaders) instances cannot be changed in place. Every apparent mutation, returns a new instance instead; the original is left untouched.

Single flight refresh
A concurrency pattern where multiple simultaneous triggers for the same operation (here, a token refresh) share one in progress call rather than each starting its own. Implemented by holding the in progress Observable in shared state and having later callers subscribe to it instead of re invoking the operation.

FetchBackend
The HttpClient backend implementation built on the browser Fetch API. Default as of v22, which is why the option that used to opt into it, withFetch, is now deprecated as redundant.

reportDownloadProgress / reportUploadProgress
The two request options that replaced the deprecated combined reportProgress flag in v22, letting a request opt into progress events for one direction (download or upload) independently of the other.

Legacy class based HttpInterceptor
The older interceptor pattern: a class implementing, registered via the HTTP INTERCEPTORS multi provider token in an NgModule. Still found in existing codebases; not the idiom to write new code in.

HttpErrorResponse
The error type an HTTP request's observable emits when the server responds with a non 2xx status (or the request fails outright). Carries a field, which is what a JWT interceptor checks for before attempting a refresh.

Going deeper.
Trace what happens if the refresh endpoint itself is protected by the same interceptor chain, would your authInterceptor try to attach an (expired) access token to its own refresh call, or intercept its own 401? Sketch how you'd exclude the refresh request from the auth attach step (a URL check, a custom request context, or a separate HttpClient instance configured without the interceptor) before writing any code, and think through which approach keeps the interceptor itself simplest.
The single flight pattern in this lesson is a general concurrency shape, not something specific to JWTs, the same "first caller starts it, everyone else rides along" structure shows up anywhere a shared resource needs de duplicated concurrent access. Notice the shape so you recognize it outside of auth code too.
This lesson deliberately left the exact RxJS operator for sharing one in flight observable across multiple subscribers unnamed, pointing back to the interop lesson earlier in the ladder. Go build the single flight refresh interceptor for real, choose an operator, and verify with a test (as in "Produce the artifact") that it actually produces one shared call rather than one call per subscriber, some operators that look like they'd share a call don't, if used incorrectly.
Compare this lesson's JWT flow against how a guard (an earlier lesson in this ladder) might independently check token validity before a route even loads. Where should "is this token still good" live, only in the interceptor reacting to a real 401, only in a guard checking proactively, or both? There's a real tradeoff between reacting to the server's authoritative answer versus guessing client side ahead of time, and it's worth having an opinion on before you build a production auth flow.

See also: concepts L04, Dependency Injection and the Injector Tree L05, RxJS as the Ambient Idiom, and Signal Interop L07, Routing, Guards, and Lazy Boundaries


Part 11. Routing Guards Lazy Boundaries.

Routing, Guards, and Lazy Boundaries.
Treat a route as both a URL boundary and an injector boundary: provideRouter, lazy loading, functional guards returning UrlTree, resolvers, route scoped providers.

Tier: Intermediate
Lesson handle: L07 routing guards lazy boundaries

Intuition.

Think about a building with a front desk and a set of departments. Most people picture routing as just the front desk: you say a word ("billing"), someone points you down a hallway, and you walk there. That's the URL part of routing, and it's the part everyone learns first.

But a route in Angular is doing a second job at the same time, and it's the job that trips people up later: every route is also a department, with its own supply closet. When you walk into the billing department, you don't get handed supplies from the mailroom's closet, billing has its own stapler, its own printer, its own binder of forms, and when you leave billing, those things stay behind. That's what a route's providers array does. It doesn't just decide what template renders, it decides what services exist, who can see them, and when they get thrown away.

Guards and resolvers are the front desk's two very different jobs, and conflating them is like asking the security guard to also fill out your paperwork before you're allowed in. Security's job is binary: are you allowed past this door, yes or no, and if no, where do you go instead? Paperwork's job is preparatory: gather the folder you'll need once you're inside, so you're not standing there empty handed. Angular gives you two separate mechanisms, guards and resolvers, precisely because "can you enter" and "what do you need once you're in" are different questions with different failure modes, and the framework wants you to answer them in different places.

Lazy loading, meanwhile, is the building deciding not to build the west wing until someone actually asks to go there. The blueprint exists (loadChildren), but the concrete isn't poured, the walls aren't up, and no services are running in that wing, until a navigation actually targets it. That's not just a bundle size trick, it's the same idea as the injector boundary: an unvisited lazy route isn't just "code not downloaded yet," it's "an injector subtree that doesn't exist yet."

What's actually happening.

Configuring the router.

Angular's router is provided the same way everything else in a standalone application is provided: as a function you hand to your application bootstrap, alongside other feature providers. takes an array of route definitions and, optionally, a set of router features (functions like the ones for guards, preloading strategies, and the experimental features covered below) that configure router wide behavior. This is consistent with the rest of the standalone provider story, routing isn't special cased magic, it's a provider function like any other, which is also why route level providers composing into the injector tree (below) feels natural rather than bolted on.

A route definition is a plain object: a path, and then either a component (or loadComponent for lazy loading) to render, or children/loadChildren to nest further routes underneath it.

Lazy loading: loadComponent and loadChildren.

Two mechanisms, same idea, defer fetching and evaluating code until the route is actually visited:
loadComponent lazily loads a single standalone component for one route:
loadChildren lazily loads an entire sub tree of routes, a feature area with its own nested paths:

Notice the difference in shape from loadComponent: there's no on that loadChildren example. That's not an oversight, it's a documented shorthand. When the imported module's default export is the routes array, the router accepts the dynamic import promise directly, because a promise that resolves to a module whose default export is the thing you want is exactly what the router needs; it unwraps the default export for you. Contrast that with the loadComponent example above, where you do need, because BillingComponent is a named export, not the default, the router has no way to guess which named export you meant, so you tell it explicitly. So the pattern is: default export of a routes array becomes point the arrow function straight at import; anything else (a named export, or picking one class out of a module with several) becomes chain to pull out exactly what you need.

The practical effect is that until a user actually navigates to, none of that feature's JavaScript has been downloaded, parsed, or executed. The router fetches the chunk, waits for it, then instantiates whatever it finds, component or child routes, and continues the navigation.

Functional guards: the exact shape.

A guard answers one question: is this navigation allowed to proceed? The modern form is a plain function, not a class, and it's typed as:

Breaking that down, a snapshot of the route being activated: its params, its data, its matched path segments., a snapshot of the entire router state this navigation would produce if it succeeds, including the URL., the return value can be synchronous or asynchronous (a Promise or Observable resolving to the same set of possibilities), and GuardResult is one of: true (proceed), false (cancel the navigation, staying put), or a UrlTree (cancel this navigation and redirect to a different one).

Because it's a function, it uses inject internally to reach services rather than receiving them through a constructor, which is the same functional DI pattern that shows up in interceptors and resolvers. A minimal guard:

That last line is the detail worth sitting with.

Why UrlTree beats.

It would also "work" to write:

This looks equivalent, and it will often appear to work in casual testing. But it's structurally different, and the difference matters under load. tells the router "cancel this navigation, and do nothing else, stay on the current URL." Then, separately, on your own initiative, you kick off a second, independent navigation to via. The router doesn't know these two things are related. It just sees: navigation A got cancelled, and, coincidentally, moments later, navigation B was requested by something.

That gap between "A got cancelled" and "B got requested" is where races live. If the router is mid cancellation, or another guard on the same route is also making a decision, or a second navigation was already in flight from something else in the app, you can end up with the login redirect losing, winning against something it shouldn't, or firing twice. You've turned a routing decision into an imperative side effect that has to compete with the rest of the app's timing.

Returning a UrlTree avoids this entirely, because it doesn't route around the navigation lifecycle, it is the navigation lifecycle. When a guard returns a UrlTree, the router treats it as: "cancel the navigation you asked for, and substitute this one instead," as a single atomic decision inside the same navigation transaction. There's no window where the app is in an ambiguous state between "old navigation cancelled" and "new navigation started." is how you build that UrlTree, it turns a URL string into the structured object the router needs, without actually triggering a navigation the way navigate does. You're handing the router a destination, not commanding an action.

The general lesson under this is one that shows up elsewhere in Angular too (you'll see it again with resolvers, and with signals versus manual subscription management): prefer returning a description of what should happen to the framework's own control flow, over reaching out and imperatively causing a side effect yourself. The framework can reason about, sequence, and cancel things you return to it. It can't reason about things you just went and did.

Here's the full sequence, end to end, for a navigation that gets redirected by a guard versus one that proceeds through a lazy chunk load into an activated component:

Notice the redirect branch never calls a second, independent navigate, the UrlTree becomes the target of the same navigation transaction, which is exactly the race avoidance property argued for below.

Guards vs. resolvers, don't conflate them.

A guard (CanActivateFn, and its relatives for deactivation, matching, and child activation) answers a yes/no/redirect question about whether navigation may proceed. It runs before the route is entered and can stop entry outright.

A resolver answers a different question: given that we are going to enter this route, what data does the component need before it renders, so it doesn't render first and then flicker/spinner its way to real content? A resolver fetches data and makes it available (commonly through route data) ahead of activation.

The failure mode of conflating them is concrete: say you write a "guard" that checks whether a resource exists by actually fetching it, then returns true if the fetch succeeds and a UrlTree redirect if it 404s. That's tempting because it "protects" the route. But now your authorization logic is coupled to your data fetching logic, and you've lost the separate lifecycle each mechanism gives you: if that fetch is slow, the entire navigation stalls on a yes/no decision, when what you actually wanted was "let the user in, and separately, load their data" (or, if the fetch failing really is disqualifying, that's a legitimate reason to gate on it, but that's a design choice, not something you back into because you only reached for one of the two tools). The reverse failure is just as real: a "resolver" that silently returns nothing and lets a component render half empty because the underlying fetch failed for a permissions reason that should have been a guard's false/UrlTree in the first place.

The clean split: guard asks "is this navigation allowed at all," resolver asks "what do I fetch on the way in." If your check has a redirect destination baked into its failure case, it's a guard. If your check has data as its success value, it's a resolver.

The route tree below grounds the injector boundary discussion in a concrete shape:

Two things this picture is trying to make unavoidable: first, BillingCacheService does not live in the same injector as AuthService and Router, it lives one level down, in a subtree that gets created and destroyed with navigation. Second, that subtree's own children (BillingDash, BillingInvoice) can still reach up into the root injector for things like AuthService, child injectors can always ask their parent, just not the other way around.

The injector boundary point.

This is the part of routing that's easy to miss because nothing about the syntax announces it: providers on a route entry doesn't just make a service available to that route's component tree, it creates a genuinely separate branch of the injector hierarchy, scoped to that route (and, for a lazy loaded route, scoped to that lazily loaded feature).

BillingCacheService here doesn't exist anywhere until someone navigates into. When they do, the router creates an environment injector for that route, instantiates the service inside it, and every component under resolves that injection token from this route scoped injector rather than the root one. Navigate away from entirely (not just to a sibling route within it, but out of the subtree), and that injector, and the service instance living in it, along with whatever state it was holding, is torn down. Navigate back in, and you get a fresh instance, not the one you left behind.

This is different from a service, which is a single instance for the lifetime of the whole application, created once and never torn down until the app itself shuts down. It's also different from a component level provider, which lives and dies with one component instance and is invisible to siblings. A route level provider sits in between: shared across everything under that route, but genuinely scoped, created when you enter the route's subtree, destroyed when you leave it.

Why this matters in practice: it's the mechanism that lets a feature area have its own private cache, its own scoped form state, its own draft editing service, without that state leaking into the rest of the app or persisting after the user has navigated away and might reasonably expect a clean slate on return. Get this wrong, put something at root that should have been route scoped, and you get state bleeding across features that shouldn't know about each other. Get it wrong the other way, scope something to a route that actually needed to survive navigation, and you get "why did my data disappear" bugs when the user simply moved to a sibling page and came back.

v22 router additions.

A handful of router capabilities are new as of Angular 22, worth knowing exist even if you don't reach for all of them immediately:
isActive now returns a Signal. Previously checking whether a link or route was currently active required either a method call recomputed on demand or template binding tied to change detection ticks. As a Signal, "is this the active route" becomes something you can read reactively, compose it into a computed, use it directly in a template, and it updates precisely when the active state actually changes, consistent with the signal first direction the rest of the framework is moving., a router feature integrating with the browser's newer Navigation API. This is explicitly experimental; the exact behavioral differences from the router's existing history based navigation aren't something to build load bearing assumptions on yet.
withExperimentalAutoCleanupInjectors, also experimental, in the spirit of the injector boundary discussion above: automatic cleanup behavior for route injectors. Treat the precise semantics (what triggers cleanup, how it interacts with route reuse) as unconfirmed until you've checked current docs against the version you're running.
destroyDetachedRouteHandle, related to route reuse strategies, where a route's component tree can be detached (kept alive off screen, e.g. for tab like UIs) rather than destroyed on navigation away. This gives a way to actually destroy a handle that was detached, rather than letting it leak.
Wildcard routes with trailing segments, like, a path pattern where the double wildcard segment can appear in the middle of a route rather than only trailing at the end, letting a route match an arbitrary depth segment sandwiched between two fixed segments.

Treat the experimental items in this list as "exists, direction is plausible, exact contract not yet load bearing", the kind of thing to reach for in a spike, not something to build a production auth flow around without re checking current docs first.

The workflow (copy this).
Define your route tree as plain objects, deciding per branch whether it's eager (component) or lazy (loadComponent / loadChildren).
Wire it up once, at the application root, via.
For any route that should only be reachable under a condition, write a CanActivateFn, a plain function, not a class, and return true, false, or a UrlTree built from. Never call from inside a guard as a substitute for returning a UrlTree.
For any route that needs data before its component renders, write a resolver, not a guard. Ask yourself: "does failure here have a redirect destination, or a fallback data value?" Redirect destination becomes guard. Fallback data value becomes resolver.
For any route (typically a lazy loaded feature) that needs its own scoped services, add a providers array to that route entry. Confirm mentally: this service should be created on entry to the subtree and destroyed on exit, if that's not true, it belongs at root or on a component instead.
Only reach for the experimental v22 router features (withExperimentalPlatformNavigation, withExperimentalAutoCleanupInjectors) after checking current documentation for their up to date contract, don't design production behavior around an unread experimental feature.

Produce the artifact.

A representative route configuration pulling the pieces above together:

Notice billing.routes.ts exports routes as a default export, that's exactly what makes the parent's valid without a.

Pitfalls.
Calling from inside a guard instead of returning a UrlTree. Covered in depth above, the short version is: this creates two independent navigations racing each other instead of one navigation that resolves to a redirect.
Putting a data fetch inside a guard because "it's protecting the route." If the fetch's failure case is "show different data" rather than "deny entry, redirect," it belongs in a resolver, not a guard. Conflating them couples authorization timing to data fetching timing, and slow data ends up stalling navigation decisions that should have been instant.
Forgetting loadChildren needs a default export (or a ). If your routes file exports the array as a named export ( with no ), then alone won't give the router what it needs, you'd need. Decide which export style you're using and match the loadChildren call to it; mixing them up produces a route that silently fails to load rather than a clear compile error, depending on tooling.
Assuming route scoped providers survive a navigation elsewhere in the app. If a service is on a lazy route's providers, it is torn down when the user leaves that route's subtree entirely, even if they're still logically "in the app." Don't put state there that needs to survive a trip to a sibling feature and back; that belongs at root, or needs an explicit persistence strategy.
Assuming and route level providers are interchangeable "ways to make a service available." They have different lifetimes. Root services are a single instance for the app's whole life. Route scoped services are created and destroyed with the route subtree. Picking the wrong one either leaks state across features it shouldn't, or loses state a feature actually needed to keep.
Treating the v22 experimental router features as stable contracts. and withExperimentalAutoCleanupInjectors are explicitly experimental as of this writing, their exact triggering conditions and edge case behavior aren't something to hard code assumptions about without checking current docs against the specific version in use.
Writing a guard that returns false when a redirect was really intended. false just cancels navigation and leaves the user wherever they already were, which might be nowhere useful (e.g., an initial deep link with no prior page). If there's a sensible place to send a rejected user, return a UrlTree, not false.

Terms used., the standalone application function that registers the router and its route configuration, alongside optional router features that configure things like guards' default behavior or preloading.
loadComponent, a route property taking a function returning a dynamic import, used to lazily load a single component for that route.
loadChildren, a route property taking a function returning a dynamic import, used to lazily load a nested sub tree of routes; accepts the bare import promise directly when the imported module's default export is the routes array.
CanActivateFn, the functional guard type, deciding whether a navigation may proceed.
ActivatedRouteSnapshot, a point in time snapshot of the route being activated: its path params, matched segments, and associated data.
RouterStateSnapshot, a point in time snapshot of the entire router state a navigation would produce if it succeeds, including the resulting URL., a return type meaning "synchronous or asynchronous," where GuardResult is true, false, or a UrlTree.
UrlTree, a structured, router native representation of a URL, built via; returning one from a guard makes a redirect part of the same navigation transaction rather than a separate, later triggered one.
Resolver, a function registered via a route's resolve property that fetches data ahead of a route's activation, making it available to the component without an initial empty/loading render.
Route scoped / environment injector, the branch of the dependency injection tree created for a route (and everything nested under it) when its providers array is non empty; created on entry to the subtree, destroyed on exit.
isActive (Signal), as of v22, a router API for checking whether a link/route is currently active, now returning a Signal rather than a plain value, so it composes into reactive contexts like computed., an experimental v22 router feature integrating with the browser's Navigation API; exact behavior relative to the router's existing navigation handling is not yet something to depend on.
withExperimentalAutoCleanupInjectors, an experimental v22 router feature related to automatic cleanup of route scoped injectors; precise triggering semantics not yet confirmed against current docs.
destroyDetachedRouteHandle, a router API for explicitly destroying a route handle that a route reuse strategy had previously detached (kept alive off screen) rather than destroyed.
Trailing segment wildcards, a v22 route path pattern allowing a double wildcard segment to appear between two fixed path segments, rather than only as a final catch all.

Going deeper.
Read the guard code you already have in an existing project (or any open source Angular codebase) and ask, for each one: is this actually authorization, or did data fetching sneak in? If you find a guard doing both, that's a live example of the conflation this lesson warns about, a good candidate to split into a guard plus a resolver.
Trace what happens to a route scoped service's constructor and any ngOnDestroy equivalent cleanup (or, in a signals first component, an effect's cleanup) across a navigate away and back cycle on a lazy route with providers. Confirming with your own eyes that the instance is genuinely different the second time in is worth more than trusting the explanation in this lesson.
Look at how your router configuration's providers arrays interact with services also provided at root, specifically, construct a case where a root provided service injects a route scoped one (or vice versa) and reason through, before running it, which injector actually resolves the dependency and why. Injector resolution direction (child asking parent, not parent asking child) is a common source of "why can't this service see that one" confusion once route level providers enter the picture.
When you're ready to touch the v22 experimental router features for real, check the current official router API reference for the version you're actually running before writing anything you intend to keep, "experimental" is a signal that behavior may still be moving.


Part 12. Forms Three Systems.

Forms: Three Systems, One Decision.
Work in reactive, template driven and the now stable Signal Forms, know the FormField rename hazard cold, and choose deliberately with compatForm as the bridge.

Tier: Advanced Lesson handle: Given an existing reactive forms feature and a greenfield signals first feature in the same app, wire up both correctly, including one dynamic FormArray and one Signal Forms field with an async validator, and explain out loud, without hedging, why neither system is "the old one."

Intuition.

Imagine a construction firm that's been pouring foundations with the same reliable rebar and concrete method for twenty years. It works. Every inspector knows how to check it. Then the firm starts using a new pre stressed concrete technique on greenfield sites, faster to pour, self monitoring, cures with less waste. Nobody tells the old crews to rip out working foundations and redo them with the new method. You use the new technique where you're breaking new ground, and you keep using the proven technique on buildings that already stand on it. Two techniques, both current, chosen by the shape of the job, not by which one is "modern" and which is "legacy."

That is exactly the situation with Angular forms in v22, and it is worth saying plainly because a lot of what you'll read online gets this wrong: there is no deprecated forms system in Angular. There are three systems, template driven, reactive, and Signal Forms, and angular.dev's own guidance is a decision framework, not a retirement notice. Reactive forms "remain a solid choice," the docs say, especially for existing applications that already have a working, tested reactive forms layer. Signal Forms "work best in new applications built with signals", greenfield work where the rest of the app is already thinking in signals and it would be strange to bolt an RxJS based form system onto it.

The mistake most engineers make when a new API family ships is to treat the newest thing as strictly superior and start migrating everything toward it. Angular's own team is explicitly not asking you to do that here. Read that as permission to be boring: keep your reactive forms where they work, adopt Signal Forms where you're starting fresh, and understand template driven forms well enough to recognize when a form is genuinely too simple to need either of the heavier systems.

This lesson teaches all three, with the bulk of the weight on reactive forms (because that's what you'll touch most in an existing codebase) and on Signal Forms (because it's new, it's stable, and its API has already been renamed twice, which is exactly the kind of thing that makes a codebase or a tutorial look instantly out of date if you don't know the history).

What's actually happening.

Here is the decision, laid out as a flow, including the bridge:

Template driven forms: the form lives in the template.

Template driven forms are the oldest and lightest weight of the three. You bind directly to a native and its controls using directives, and Angular derives the form model from the DOM structure and your bindings, you don't declare a FormGroup in your component class at all. Two way binding  ties an input's value to a component property, and Angular walks the template to build up the underlying control tree for you at runtime.

This is genuinely the right tool for small, self contained forms, a single search box, a two field login prompt, a settings toggle, where writing out an explicit reactive model in the component class would be more ceremony than the form deserves. The tradeoff is that the model lives implicitly in the template, which becomes hard to reason about, hard to unit test without rendering the DOM, and awkward to extend once you need dynamic fields, cross field validation, or complex conditional logic. Template driven forms are not deprecated, but they are the right choice for a narrower slice of forms than the other two.

Reactive forms: the workhorse of existing codebases.

Reactive forms invert that relationship: the form model is an explicit object graph you build in your component class, and the template's job is just to bind to it. The core building blocks are FormControl (a single value plus its validation state), FormGroup (a named collection of controls, itself validatable as a whole), and FormArray (an ordered, resizable list of controls, the tool for "add another phone number" style dynamic forms).

That snippet demonstrates the piece that matters most if you've only ever worked in loosely typed reactive forms from years ago: typed forms. FormControl, FormGroup, and FormArray are generic over the value type they hold, so this.profileForm.value.firstName is known to the compiler to be a string, not any. This is not a new API surface to learn, it's the same FormGroup/FormControl/FormArray classes you already know, now carrying type parameters that TypeScript infers from how you construct them. The option on a control means its value can never collapse to null (which older, untyped reactive forms would silently allow after a reset), which is usually what you want for form fields backed by strings and numbers.

Validation in reactive forms is a function (or array of functions) attached to a control: a sync validator returns a validation errors object (or null if valid) immediately, and an async validator returns an observable or promise that eventually emits the same shape, used for things like "check the server for whether this username is taken." A control's status reflects both: it sits in a PENDING state while an async validator is running, and only resolves to VALID or INVALID once every async validator on it has completed.

Dynamic arrays are where FormArray earns its keep. Because it's just an array of controls, you push and remove controls at runtime, "add another phone number" is, and the template renders each entry by iterating the array. This is the pattern reactive forms handles that template driven forms handle poorly: template driven forms can do repeated fields, but without an explicit array shaped model backing them, keeping the DOM and the data in sync as items are added and removed gets fragile fast.

None of this is legacy. If you land in an existing Angular codebase in 2026, the forms layer you inherit is overwhelmingly likely to be reactive forms, and the docs' own framing, "remain a solid choice. especially for existing applications", is telling you not to go looking for a migration project that nobody asked for.

Signal Forms: stable, new application shaped.

Signal Forms is the newest of the three systems, and as of v22 it has graduated from experimental (where it sat in v21) to stable. It lives at a nested entry point inside the forms package, which is your first tell that it's a separate, additive system rather than a replacement for what's already in.

The shape of the API is deliberately signal native. You start with a signal holding your model data, and you call form on it to get back a reactive structure that tracks validation and interaction state alongside the value:

form returns what the system calls a FieldTree, a tree shaped structure that mirrors your model's shape, where every leaf (and every intermediate object) is addressable as a field carrying its own reactive state. You don't hand wire individual controls the way you do with FormGroup; the tree is derived from the shape of the model signal itself, and an optional second argument, a schema, is where validation and other per field rules get attached.

In the template, you bind a native input to a node in that tree with the FormField directive, applied via the input:

That single line is doing the job that, in reactive forms, takes a formControlName plus a parent binding on the enclosing, Signal Forms binds each control directly to its node in the tree.

The rename hazard, drill this one, it's a dating tool.

Here is the thing that will burn you if you learn Signal Forms from the wrong search result: the binding directive has been renamed twice, and each name shift is a reliable timestamp for how old a piece of Signal Forms content is.

The lineage, oldest to current:
Control, an early working name for the binding directive.
Field, bound via, the name during v21 pre releases.
FormField, bound via, the current, stable name. The old Field directive was removed, not deprecated and kept, code written against will not compile against a current Signal Forms install.

The same shift happened to a piece of vocabulary one level down: field references inside validation error interfaces and field context objects were renamed from field to fieldTree.

Put plainly: if you find a tutorial, blog post, or Stack Overflow answer that shows or as the binding syntax, it is stale, written against a pre release build, and following it in a current project will fail. This isn't a minor cosmetic detail, it's the single most useful diagnostic for dating Signal Forms content you find in the wild, because the rename happened fast and a lot of early adopter writing never got updated. When in doubt, trust and fieldTree, and treat anything with or as archaeology.

FieldState: the signals every field exposes.

Every node in a FieldTree, every field, exposes its own state as a bundle of signals, conventionally referred to as its FieldState. The ones worth knowing cold:
value, the field's current value (itself a signal you can read or, depending on context, write).
valid, true only when the field has no validation errors and no validators still pending.
invalid, true when the field has one or more validation errors, regardless of whether other validators are still pending.
pending, true while an async validator on the field is still running.
dirty, true once the value has been changed from its initial value.
touched, true once the field has been interacted with and then lost focus (or the equivalent interaction signal).
disabled, readonly, hidden, the field's interaction/visibility state, which (as covered below) can be driven declaratively.
submitting, true while the enclosing form is mid submission.
name, the field's identifier within the tree.
disabledReasons, the reason(s) a disabled field is disabled, when that's been specified declaratively.

The asymmetry: is not the same claim as invalid.

This is the single most important piece of state machine reasoning in this lesson, and it's easy to get backwards if you assume valid and invalid are simple opposites the way they'd be in a boolean toggle.

They are not perfect opposites, because of the pending case. Picture a username field with an async validator that checks the server for availability:
The user types a username. The sync shape checks (non empty, length) pass instantly. The async "is this taken" check kicks off and is still in flight.
At this instant: no errors exist yet, so invalid is false. But a validator is still pending, so valid is also false, validity requires the absence of errors and the absence of pending validators, and the pending validator hasn't reported in.

So in that window, both valid and invalid report false simultaneously. The field is in a genuine third state, "don't know yet", and if you'd written your submit button logic as, that's correct (you shouldn't let someone submit while a check is in flight). But if you'd written it as, that's also correct and won't false flag the field as broken while it's merely waiting. The bug shows up when someone conflates the two and writes logic assuming means "something is wrong", it doesn't. It means "not yet confirmed clean," which includes both "actually wrong" and "still checking."

Here's that lifecycle as a state machine, showing exactly where valid and invalid diverge:

v22 additions worth knowing the names of.

A handful of Signal Forms features landed alongside stability in v22. Know what they're for; treat exact signatures as something to look up rather than something to write from memory:
FormRoot, a directive level concept for the top of a form tree, analogous to how anchors a reactive form at the element.
submit, a helper for handling form submission through the Signal Forms flow.
validateStandardSchema, validation support for schemas defined against a standard schema convention, including schemas that are constructed dynamically rather than fixed at compile time.
The when property, a declarative way to make disabled, readonly, and hidden conditional on other state in the form, rather than imperatively toggling them.
CSS status classes, Signal Forms can apply CSS classes reflecting a field's status (valid, invalid, pending, and so on) automatically, configured via and a class name mapping mechanism referred to as NG STATUS CLASSES.
compatForm, the bridge, covered next.

The pieces involved in a Signal Forms binding, and how they relate:

compatForm: the bridge, not a competition.

The existence of compatForm is itself the clearest evidence that the Angular team does not see this as reactive forms versus Signal Forms. It's explicitly a bridging mechanism between the two systems, a way to connect Signal Forms machinery to a reactive forms based form (or vice versa), which matters enormously for a large existing application that wants to introduce Signal Forms incrementally, feature by feature, rather than as an all or nothing rewrite.

Treat compatForm as your answer whenever someone frames this as a binary choice you have to make once for the whole app. You don't. A big reactive forms application can grow new signals first sections and bridge them where the two need to talk to each other.

The workflow (copy this).
Ask what kind of ground you're building on. Existing app with reactive forms already wired through the feature area you're touching? Stay in reactive forms, don't introduce a second forms paradigm into one form. Brand new app, or a genuinely new feature area in a signals first codebase? Reach for Signal Forms. A single trivial input with no cross field logic? Template driven is legitimate and often less code.
For a reactive form: declare the FormGroup/FormControl/FormArray shape explicitly in the component class, let TypeScript infer the typed forms value shape, attach sync validators inline and async validators where server round trips are required, and bind the template with / formControlName / formArrayName.
For a Signal Forms form: hold your model in a signal, call to get a FieldTree, bind each input with, and read per field state off the FieldState signals (valid, invalid, pending, etc.) rather than re deriving it yourself.
Reason about validity state with the asymmetry in mind. Before writing any logic that gates on valid or invalid, ask explicitly: does this need to be true only when we're sure the field is clean (valid), or true whenever we know something's wrong (invalid)? Don't write when you mean invalid.
If a form needs to cross the reactive/Signal Forms boundary, say, a signals first form needs to read from or write to a reactive forms backed service, reach for compatForm rather than duplicating form state in both systems.
Sanity check any Signal Forms code or tutorial you didn't write against the rename lineage: if you see or as a binding, or bare field on a validation error object where you'd expect fieldTree, treat the source as stale and verify the current API shape before trusting it.

Produce the artifact.

Build a small "add a team member" feature that exercises both systems side by side, so the contrast, and the rename hazard, are concrete in your own code rather than abstract.

Part A, reactive forms, dynamic array. A component with a FormGroup containing a teamName control and a members FormArray of FormGroups, each holding a name and email FormControl. Wire an "Add member" button that pushes a new FormGroup into the array, and a "Remove" button per row that removes it. Give email a sync Validators.email check and a stubbed async validator (an observable that resolves after a short delay to simulate a server round trip) checking for duplicate emails within the array. Render the array with the template iterating members.controls, and show the array's aggregate status somewhere on screen so you can watch it move through PENDING while the async check runs.

Part B, Signal Forms, same shape. Re implement the same "team name plus list of members" form using form over a model signal and bindings. Since Signal Forms' array/list ergonomics are less established in what's documented here, it's fine to keep this part to a fixed small number of member fields (skip the dynamic add/remove) and focus the exercise on getting a schema validated field working correctly with, plus a submit button whose disabled state is driven off the asymmetry: disabled when (covers both "has errors" and "still checking"), with a separate small "checking availability." indicator driven off pending specifically, and error text driven off invalid specifically, so the three signals are each doing a job the others can't.

Part C, the bridge, in prose. Write two or three sentences (a code comment is fine) describing where in a real application you'd reach for compatForm between these two forms if they needed to share state, for instance, if the reactive forms "team name" needed to also be reflected into a signals first dashboard elsewhere in the app.

When you're done, you should be able to point at Part A and say "this is what ninety percent of forms code in an existing app looks like," and point at Part B and say "this is what I'd start with on a new feature," without either statement sounding like a concession.

Pitfalls.
Treating Signal Forms as the deprecation of reactive forms. It isn't. Nothing in the official guidance retires reactive forms, and "remain a solid choice. especially for existing applications" is about as direct as framework docs get about not wanting a needless migration.
Copying or binding syntax from an older tutorial. The directive is FormField/ now; the earlier names were pre release and the Field directive was removed outright, not kept as a deprecated alias.
Writing field instead of fieldTree when working with validation error interfaces or field contexts, the same rename that hit the binding directive also hit this piece of the vocabulary.
Assuming means invalid. It doesn't, whenever an async validator is in flight: both can be false at once. Gate submit buttons on valid/, gate error styling on invalid, and don't conflate them.
Mixing reactive forms and Signal Forms machinery inside a single form without going through compatForm. If two forms genuinely need to talk to each other across the systems, that's what the bridge is for; hand rolling the sync yourself is exactly the kind of thing that quietly breaks the first time one side's update timing changes.
Reaching for a full FormGroup (or a full Signal Forms tree) for a two field form that would be simpler as template driven. Not every form needs a declared model in the component class.
Rebuilding FormArray style dynamic list behavior from scratch in Signal Forms based on guesswork. The array/list story for Signal Forms wasn't confirmed in enough depth here to teach a specific API, if you need it, check the current docs rather than assuming it mirrors FormArray exactly.
Writing out exact validator or schema/apply/validate call signatures from memory. The conceptual shape, a schema attached as form's second argument, describing validation for the tree, is solid; the precise function signatures beyond required and email are not something to guess at in code you ship.

Terms used.
Template driven forms, the forms system where the control tree is derived from the template and bindings, with no explicit model declared in the component class.
Reactive forms, the forms system where FormControl/FormGroup/FormArray are declared explicitly in the component class and the template binds to that model.
Typed forms, reactive forms' controls carrying a generic value type, so the compiler knows the shape of form.value instead of treating it as any.
FormArray, a reactive forms control representing an ordered, resizable list of controls, used for "add another item" style dynamic fields.
Sync validator, a validation function that returns an errors object (or null) immediately.
Async validator, a validation function returning an observable or promise, used for checks that require a round trip (e.g., server side uniqueness checks); a control sits in a pending status until all its async validators resolve.
Signal Forms, the signals native forms system, stable as of v22, at the entry point.
form, the Signal Forms entry function; takes a model signal (and an optional schema) and returns a FieldTree.
FieldTree, the reactive tree structure form returns, mirroring the model's shape, where each node carries its own field state.
FormField /, the current, stable directive and binding used to connect a template control to a node in a FieldTree. Formerly Field/ (v21 pre release), formerly Control before that; the Field directive was removed, not kept.
fieldTree, the current name for what validation error interfaces and field contexts call the field reference; formerly field.
FieldState, the bundle of signals a field in a FieldTree exposes: value, valid, invalid, pending, dirty, touched, disabled, readonly, hidden, submitting, name, disabledReasons.
valid / invalid asymmetry, valid requires no errors and no pending validators; invalid is true whenever there are errors, regardless of pending state. The two can both be false simultaneously.
FormRoot, a v22 Signal Forms concept anchoring the top of a form tree.
submit, a v22 Signal Forms helper for handling submission.
validateStandardSchema, v22 validation support for standard schema based validators, including dynamically constructed schemas.
when property, a v22 declarative mechanism for making disabled/readonly/hidden conditional on other form state.
/ NG STATUS CLASSES, v22 configuration for automatically applying CSS classes based on field status.
compatForm, the v22 bridge connecting Signal Forms and reactive forms, for applications that need both systems to interoperate rather than picking exactly one.

Going deeper.
Read angular.dev's own forms overview and its explicit comparison language between reactive forms and Signal Forms, this lesson's central claim (neither is deprecated) comes directly from that page, and it's worth reading in the framework's own words rather than secondhand.
Trace the Control becomes Field/ becomes FormField/ rename lineage yourself by looking at the dated release notes or changelog entries for v21 pre releases versus the v22 stable release, seeing the actual dates attached to each name reinforces the "can I date this content" instinct this lesson is trying to build.
Once comfortable with both, try porting one section of a real reactive forms feature to Signal Forms using compatForm as the seam, specifically to feel where the bridge is smooth and where it makes you think harder about which system owns a given piece of state.
For the FieldState asymmetry, deliberately write a small harness with a fake async validator on a settable delay, and log valid/invalid/pending on every tick, watching the three signals disagree in real time is a faster way to internalize the asymmetry than reading about it.


Part 13. Change Detection Zoneless Performance.

Change Detection, Zoneless, and Rendering Performance.
Answer "what notified Angular that this component needs re rendering?" in one sentence, zoneless by default, OnPush by default, Default renamed to Eager.

Tier: Advanced Lesson handle: Take a component that silently stops updating after an in place array mutation, diagnose why nothing re rendered using the notification checklist, fix it at the source, then wrap a slow subtree in and confirm hydration behavior.

Intuition.

For a long time, Angular's pitch was: mutate anything, anywhere, and the screen will catch up. Under the hood, a library called Zone.js monkey patched almost every async API in the browser, setTimeout, addEventListener, Promise.then, XHR callbacks, so that no matter how a value changed, Angular would find out something happened and re check the whole component tree for differences. It worked like a smoke detector wired into every room of a house: any heat source anywhere, however tiny, and every alarm in the building goes off so someone can go check every room.

That worked, but it was expensive and mysterious. Every keystroke, every resolved promise, every animation frame triggered a full sweep of the entire component tree, comparing old values to new ones, even in components nowhere near the change. And because the mechanism was implicit, the honest question "why did my UI update just now?" often had no better answer than "because some zone patched API fired somewhere."

Modern Angular replaces the smoke detector in every room model with something closer to a building with individually wired sensors: each component declares, through signals, template bindings, and events, exactly what it's watching. When one of those specific things changes, that component, and only the path down to it, gets marked for re render. Nothing else in the building even wakes up.

This lesson is about learning to read that wiring. Once you know the short, closed list of things that can mark a component dirty, "my UI didn't update" stops being a mystery and becomes a checklist.

What's actually happening.

The old world: Zone.js patches everything, checks everything.

Historically, every Angular app included zone.js as a polyfill. It monkey patched the browser's async primitives so that after literally any asynchronous callback ran, a click handler, a setTimeout, an HTTP response, a promise resolution, Angular's NgZone would emit an onMicrotaskEmpty / stability event, and Angular would respond by running change detection across the entire component tree, top to bottom, comparing every bound expression to its previous value. This is why old Angular tutorials never had to explain "how does the screen know to update", Zone.js made everything trigger everything, so it always looked like it just worked, at the cost of doing far more comparison work than any single change actually needed and being nearly impossible to reason about precisely.

The current world: zoneless is the default, no polyfill included.

As of Angular 21, zoneless change detection is the default, and zone.js is no longer included in a new project's polyfills at all. There is nothing patching global async APIs. Angular instead relies on an explicit scheduler that is notified directly by specific, known signals: a signal read in a template changed, an async pipe received a new emission, a bound host or template event fired, or code called markForCheck directly. Zoneless became stable back in v20.2, but on v20 itself you still had to opt in explicitly by calling in your bootstrap providers. From v21 onward you don't call anything to get zoneless, it's simply what you get. The provider that still exists, is now the opt back in escape hatch: you'd reach for it only if you have code that genuinely depends on Zone.js's ambient patching (some older third party libraries assume it), not as something a new app configures by default.

The practical shift: instead of Angular casting a wide net after every possible async event, it responds to a short, closed list of specific triggers, scoped to specific components. That is a categorically different debugging model, and a categorically better performance one, because there's no tree wide sweep happening dozens of times a second for changes that touch three components.

OnPush is the default; Default doesn't exist under that name anymore.

The old ChangeDetectionStrategy had two members: Default (check this component on every global change detection pass, unconditionally) and OnPush (only check this component when one of its references changes identity, an event originates inside it, or something explicitly marks it dirty). Historically you had to opt into the fast one by hand:

In Angular 22, OnPush is the default strategy for every component. You do not write, it's implied, and produces components with no changeDetection line at all because the default already gives you OnPush behavior. If you want the old always check everything behavior for a specific component, you now write it out, and the enum member for it has a new name: ChangeDetectionStrategy.Default has been renamed to ChangeDetectionStrategy.Eager, with Default itself marked deprecated. So the honest current statement is: the default strategy is OnPush, and the non default strategy you can still opt into is called Eager, not Default. Any material that calls Default the current default, or that shows you writing OnPush by hand as if it were a best practice you must remember, is describing an older version of the framework.

Zoneless and OnPush by default reinforce each other. Zoneless removes the ambient "check everything, often" mechanism; OnPush by default removes the fallback of a component being re checked just because some unrelated part of the tree changed. Together they mean a component is re rendered only because something it is explicitly watching told it to.

The short, closed list of things that mark a component dirty.

This is the list worth memorizing, because it is the entire debugging surface for "why didn't my UI update":
A signal read in the template changed. If a component's template reads count and the signal count was updated via or, the component is marked dirty.
An async pipe received a new emission. subscribes on your behalf and marks the component dirty on every new value from the observable.
A bound event fired inside the component (or one of its children). Click handlers, form input events, any binding, Angular knows a user interaction happened at that point in the tree and schedules a check there.
Something called markForCheck explicitly. This is the manual escape hatch for cases outside the first three, for example, a third party callback that isn't itself signal or observable based.

That's the whole list. Nothing else marks a component dirty. Not "an object somewhere changed." Not "a property on an object got reassigned." Not "time passed." If none of those four things happened, the component's view will not be re checked, no matter how correct the new data in memory is.

The trap: mutating in place touches none of them.

Here is the failure mode this lesson exists to prevent. Say a component holds a signal over an array:

And somewhere, code does this:

Walk that against the checklist. Did the items signal get a new value via or? No, its reference never changed; you reached through the signal's current value and mutated the object it points to. Did an async pipe emit? No observable is involved. Did a bound event fire in a way Angular can trace to this state? No, perhaps the mutation happened deep inside a callback, or during idle processing, disconnected from any template event. Was markForCheck called? No.

Every box on the checklist is empty. The Item object genuinely changed in memory, done really is true now, but Angular has no way of knowing, because nothing on its short list of triggers fired. The screen keeps showing the old, "clean" render, and it will keep showing it indefinitely, because there is no polling, no automatic diffing of arbitrary object graphs. This is the "stale" trap: state and screen have quietly diverged, and nothing will reconcile them on its own.

The instinctive fix, sprinkling detectChanges or markForCheck calls near wherever the bug happened to surface, treats the symptom, not the cause, and tends to metastasize: every future mutation in that area needs its own manual nudge, and the codebase slowly fills with defensive re render calls that mask the real problem (state is being mutated instead of replaced). The correct fix is at the source of the mutation: replace the array (and, if needed, the object inside it) rather than mutating in place, so the signal's / call itself produces the notification:

Now the signal genuinely changed value (a new array, a new object inside it), the template that reads items is on the dirty list through trigger number 1, and the fix lives exactly once, at the point where the data actually changes, not scattered as detectChanges calls wherever the staleness happened to be noticed.

Migrating an existing app off Zone.js.

If you're bringing an app from the zoned world into zoneless, the mechanical steps are:
Remove zone.js from polyfills in angular.json, and uninstall the zone.js package from your dependencies, so nothing is patching global async APIs anymore.
Replace reliance on NgZone.onStable (a common pattern for "run this after Angular has finished settling," often used around third party DOM libraries or measuring layout) with afterNextRender or afterEveryRender, which are the signal era equivalents: callbacks that run after Angular has rendered, without needing a Zone based stability signal to hook into.
Run the shipped onpush zoneless migration schematic, which analyzes your existing code and produces a migration plan, it is the one schematic name worth knowing by exact name here, since inventing others would be guessing.

The underlying theme is the same as the mutation trap above: anywhere your code was implicitly relying on Zone.js patching some async API to trigger a stray change detection pass, you now need an explicit trigger, a signal update, an async pipe, an event, or a direct render lifecycle hook.: deferring both the code and the render.

is a template block that splits part of a template into a separate, lazily loaded chunk, the component code inside it isn't even downloaded until its trigger condition is met, and it doesn't render until then either. Instead of manually wiring up a lazy loaded child component and a loading flag, you write:

The trigger inside the parentheses controls when the deferred content starts loading and rendering. Common triggers include things like the block entering the viewport, the user hovering or interacting near it, the browser reaching an idle moment, or a timer. Angular 22 adds an optional timeout argument to the idle trigger, written as, letting you say "load this when the browser is idle, but no later than this many milliseconds regardless," rather than leaving idle triggered content to wait indefinitely for a truly idle moment that might not come soon on a busy page.

matters directly to this lesson's subject because it's a second axis of "what causes work to happen": zoneless and OnPush control whether an already loaded component re renders when data changes; controls whether and when a component's code and initial render happen at all. Both are about doing only the work that's actually needed, at the moment it's actually needed.

Hydration: incremental by default.

For server rendered apps, hydration is the process of the client taking over server rendered HTML rather than throwing it away and re rendering everything from scratch, which used to cause a visible flash and duplicated work. In Angular 22, provideClientHydration enables incremental hydration by default, meaning the client can hydrate parts of the page (in particular, content inside blocks) progressively rather than all at once, further aligning with the theme of this lesson: do the minimum necessary work, exactly where and when it's needed, driven by explicit triggers rather than a blanket sweep.

The workflow (copy this).

When a screen doesn't reflect state you know is correct in memory, work this checklist in order rather than guessing:
Confirm the state actually changed. Log or inspect the signal, observable, or plain value at the point of mutation. If the underlying data itself is wrong, this isn't a change detection bug at all, fix the data first.
Ask: did a signal read in this component's template change reference/value? If the component reads count and you called or, this box is checked. If you instead mutated something inside the value a signal already held, pushed to an array, reassigned a property on an object, this box is not checked, even though the data changed.
Ask: did an async pipe in this template receive a new emission? If the data flows through an Observable bound with, confirm the observable actually emitted (not just that some upstream source object changed) and that the subscription is still alive.
Ask: did a bound event fire inside this component or a descendant? Angular can trace a click, input, or other bound back to the component tree automatically. A callback that fires from outside Angular's binding system, a raw DOM listener added manually, a third party library's callback, a setTimeout with no signal/async pipe/event involved, will not trip this trigger on its own.
Ask: was markForCheck called anywhere on the path? This is the deliberate manual override for cases outside the first three triggers.
If none of the four are true, that's the bug, and the fix belongs at the mutation site, not as a detectChanges patch near the symptom. Change the mutation to go through a signal update (/ with a new value), route the data through an observable/async pipe properly, or call markForCheck deliberately and once, at the point where the framework genuinely has no other way to know, not scattered wherever the staleness happened to surface.

Produce the artifact.

Reproduce the trap and its fix in a small, runnable slice, and diagnose it using the workflow above rather than by guessing:
Create a component whose template reads a signal holding an array of objects (e.g., a todo list rendering done state per item).
Add a button whose handler mutates an item in place  without calling or. Confirm, by actually clicking it, that the screen does not update, even though logging items shows the change took effect in memory.
Walk the workflow checklist against this exact case and write down, for each of the four triggers, why it did or didn't fire.
Fix it by rewriting the handler to produce a new array/object through, and confirm the screen now updates on click with no other change.
Wrap an unrelated, deliberately slow child component in with a, and confirm in the browser's network/dev tools that its code doesn't load until it scrolls into view.

Pitfalls.
Assuming "the data changed, therefore the screen will update." Angular only reacts to the four specific triggers, never to the fact of a value being different in memory. This is the single most common source of "randomly stale UI" bugs in signal based and OnPush code.
Patching staleness with scattered detectChanges calls. Each one masks a mutation that should have gone through a signal update instead, and the pattern tends to spread as more places hit the same symptom. Fix the mutation at its source.
Calling Default the current default strategy. In Angular 22, Default is the deprecated name for what is now Eager, and it is not the default, OnPush is. Writing explicitly in new v22 code isn't wrong, just redundant, since it's already the default.
Believing zone.js is required to make Angular work. It is no longer included by default from v21 onward. Code or examples that assume its ambient patching (for instance, relying on a raw setTimeout to eventually trigger a re render with no signal, async pipe, or event involved) will not behave the same way in a zoneless app.
Treating 's triggers as a change detection mechanism. governs whether and when a chunk of template loads and renders at all, it is orthogonal to whether an already rendered component re renders when its data changes.
Forgetting that is now the exception, not the norm. Reaching for it should be a deliberate compatibility decision (a library that needs Zone.js's ambient patching), not a default habit carried over from older projects.

Terms used.
Zone.js, the library that historically monkey patched browser async APIs (setTimeout, promises, event listeners, XHR) so Angular could detect that some asynchronous work happened, anywhere, and respond by running change detection across the whole component tree. No longer included by default from Angular 21 onward.
Zoneless change detection, Angular's current default mode, in which there is no ambient patching of async APIs; a dedicated scheduler is notified directly by specific triggers (signal reads, async pipe emissions, bound events, markForCheck) rather than inferring that something might have changed., the provider used on Angular v20 to opt into zoneless behavior before it became the default; not needed from v21 onward since it already is the default., the provider that opts an app back into Zone.js based change detection, for cases (typically compatibility with libraries that assume Zone.js's ambient patching) where the default zoneless behavior isn't wanted.
ChangeDetectionStrategy.OnPush, the change detection strategy that only re checks a component when one of the specific dirty marking triggers applies to it; the default strategy in Angular 22, no longer written by hand.
ChangeDetectionStrategy.Eager, the renamed successor to what used to be called Default: the strategy that checks a component unconditionally on every change detection pass, not just when a specific trigger applies. Default itself is deprecated as a name.
markForCheck, the manual call that marks a component (and its ancestors, so the check can reach it) dirty, for cases where none of the automatic triggers (signal read, async pipe emission, bound event) apply on their own.
afterNextRender / afterEveryRender, render lifecycle hooks used to run code after Angular has rendered, serving the role that NgZone.onStable served in the zoned world, without depending on Zone.js.
onpush zoneless migration, the schematic Angular ships to analyze an existing codebase and produce a plan for migrating it to zoneless, OnPush default patterns., a template block that lazily loads the code for, and defers the render of, the content inside it until a specified trigger condition is met (e.g., viewport entry, idle time, a timer).
Incremental hydration, the server rendered to client interactive handoff process happening progressively, part by part (in particular for gated content), rather than all at once across the whole page; enabled by default via provideClientHydration in Angular 22.

Going deeper.

The "stale" state is the trap this lesson centers on: it's reachable from "clean," it looks identical to "clean" from the outside (nothing crashes, no warning appears), and the only way out is a real trigger firing, not the passage of time, not another unrelated re render elsewhere in the tree.

Notice what's absent from that sequence: no global tree walk, no Zone.js patch intercepting the click handler to infer that "something async happened somewhere." The click bound the event; the event updated the signal; the signal notified the scheduler; the scheduler checked exactly the component that reads that signal. That's the entire chain, and it's the same chain, signal read, async pipe, bound event, or markForCheck, no matter how large or small the app gets.

Related: L03 signals reactivity shift covers how signals themselves work as the reactive primitive feeding trigger number 1 here; L01 standalone components and templates covers the // template block syntax this lesson assumes; L10 architecture testing migration judgment covers the broader judgment call of when and how to migrate an existing app's change detection model.


Part 14. Architecture Testing Migration Judgment.

Architecture, Testing Strategy, and Migration Judgment.
The framework stopped telling you where the walls go. Standalone components tore down NgModules as the mandatory boundary, and nothing forces a new one in, the discipline has to come from you.

Tier: Master Lesson handle: A written architecture memo naming the lazy route boundaries in a real or hypothetical app, a default state placement policy, and a staged migration plan for one Angular app moving from an older version to v22.

Intuition.

Picture an apartment building under construction. Years ago, the building code required load bearing walls between every unit, you couldn't avoid them, so every apartment had a clear boundary whether the architect thought hard about it or not. NgModules were that code: whether you liked it or not, your feature had to declare itself inside a module, and that module became a natural (if often clumsy) unit of "this stuff belongs together."

Standalone components repealed the building code. You can now build the whole structure as one enormous open plan loft, every component importing every other component directly, every service available everywhere, no walls at all. An open plan loft is genuinely nice for a studio apartment. It is a disaster for a forty unit building, because "open plan" at that scale just means noise travels everywhere, nobody owns their utility bill, and a fire in one unit reaches all forty.

The lesson of this rung is that removing the mandatory wall did not remove the need for walls, it just moved the decision from the building code to the architect. And the wall that actually holds weight in a standalone Angular app is not "which folder is this file in." It's the lazily loaded route with its own providers: the seam where the router decides to fetch a separate bundle, and where you decide which services live inside that boundary versus outside it. That seam bounds three things simultaneously, how much JavaScript ships to the browser before this feature is needed, how long a service instance lives, and which team can change that service without asking anyone's permission. A flat, fully standalone app with one shared folder that everything imports from is not more organized than an NgModule app, it's the same mud ball with the code enforced walls removed and no new ones built.

The rest of this lesson is about the judgment calls the framework now leaves to you: where state lives by default, how you test a codebase whose default runner just changed, and how you sequence an upgrade across a stack of interdependent changes without breaking the building while people are still living in it.

What's actually happening.

The boundary that carries real weight.

In the standalone era, three architectural facts remain true and none of them come from NgModules:

Bundling. loadComponent and loadChildren on a route are what actually split your JavaScript into separate chunks that download on demand. This was true before standalone (NgModules were the unit lazy loaded) and it's true after, the router's lazy boundary is what determines whether a feature's code ships on first paint or only when the user navigates to it. Nothing else in a standalone app creates this effect. You can organize files into as many folders as you like; if every component is eagerly imported from the root, none of it is lazy, and your initial bundle contains the whole app.

Service lifetime. A service provided at the root injector (, or in bootstrapApplication's providers) lives for the whole app session. A service provided in a route's own providers array is created fresh when that route boundary is entered and destroyed when the router leaves it (subject to route reuse strategy). This is the mechanism that makes "each feature module gets its own instance of a cache/draft/wizard state service" work, and it is exactly the behavior NgModule scoped providers used to give you, still available, just declared on the route config instead of on an.

Ownership. A lazy route boundary with its own providers is a place a team can point to and say "this is ours." The route's component tree, the services scoped to it, and the state those services hold form a unit that can be reasoned about, tested, and changed without a global search across the codebase. This is a social fact as much as a technical one, and it's the fact NgModules gave you almost by accident, because the module system forced you to declare a boundary, teams naturally organized around those boundaries. Standalone gives you the tools to draw the same boundary deliberately; it does not draw it for you.

The judgment call, then, is not "NgModules or standalone", that question is largely settled. The judgment call is: where do you put your lazy route boundaries, and what do you scope to each one? Get this wrong and you get one of two failure modes. Draw boundaries too finely (every component its own lazy chunk) and you pay in request overhead and lose any sense of feature cohesion. Draw no boundaries at all (one giant eagerly loaded standalone tree, one shared folder everyone reaches into) and you've rebuilt the mud ball, now without even the guardrail of a module system nudging people toward grouping.

A reasonable default: draw a lazy route boundary at each major feature or workflow a user would recognize as a distinct "section" of the app, not at every component, not only at the top level. Inside that boundary, provide the services that hold state specific to that feature at the route's own provider array so their lifetime matches the feature's lifetime. Anything genuinely cross cutting (auth state, a design system service, an app wide notification bus) lives at the root injector, deliberately, because it is deliberately shared, not because nobody bothered to scope it.

The honest NgModule position.

This deserves stating precisely, because it is a place where a guide can slide from fact into vibe, and the vibe currently circulating is wrong.

As of the current Angular API reference, is not marked deprecated. It has an official guide. It compiles, it works, and Angular has made no announcement of a removal version. Standalone became the default for new code starting at v19 (you now write to opt into NgModule membership, an inversion of the old default), but "no longer the default for new scaffolding" is a different fact than "removed" or "deprecated," and conflating them is a mistake worth catching in code review, not just in this lesson.

The correct framing, stated plainly: NgModules are legacy, not recommended for new code, and still supported. All three clauses matter and none of them can be dropped. "Legacy" because the ecosystem, the docs, and the tooling default have all moved to standalone, writing new NgModule based code today swims against the current for no offsetting benefit. "Not recommended for new code" because there's no longer a reason to reach for it when starting something new. "Still supported" because the API surface is present, documented, and un deprecated, and treating it as already gone will make you rip out working code on a schedule nobody at Angular has actually set.

If a teammate says NgModules are "hard deprecated" or cites a blog claiming a specific version killed them off, that claim is not backed by the API reference as it currently stands. It's worth pushing back on specifically because it changes the shape of a real decision: if NgModules were truly on a removal countdown, migrating an existing NgModule codebase would be forced, time boxed work. Since they are not, migrating an existing codebase off NgModules is an economic decision, you weigh the migration's cost (schematic assisted, but not zero cost, and every constructor injection edge case has to be checked) against the benefit (mainly: this file structure now matches new hires' first exposure to Angular, and template driven tooling assumptions align better). For a stable, working NgModule codebase with no other reason to touch those files, "not yet" is a legitimate, defensible answer, and an architect should be able to say so without sounding like they're behind on the framework.

A boring default state strategy.

State management debates tend to start from "which library" when the first question should be "what's the state actually for, and how long does it need to live." A useful ladder, cheapest option first, each rung only justified when the one below it demonstrably fails:

Component local signal. If a piece of state is read and written only within one component and its direct template, a form field's current value, whether a dropdown is open, the currently hovered row, it's a signal declared in that component. No injection, no lifetime question, it's created and destroyed with the component. This is the correct home for the overwhelming majority of UI state in any app, and reaching past it prematurely is the single most common over engineering move in state management.

Route or feature scoped, service held signal. If state needs to be shared across a handful of sibling components within one feature, a multi step wizard's current step and collected answers, a shared filter set across a list and its detail pane, it belongs in a service that exposes signals, provided in that feature's lazy route providers array. The service's lifetime now matches the feature's lifetime: enter the route, get a fresh instance; leave it, the state is gone (unless the route reuse strategy says otherwise, which is itself a decision to make deliberately, not by accident). This is the direct signal era descendant of the old "feature module with its own providers" pattern, and it is doing the same job.

httpResource / rxResource for anything that originates on a server. If the state in question is fetched data, a list of records, a user's profile, search results, the default is not "fetch it in ngOnInit and stuff it into a signal by hand." It's httpResource (or rxResource when the source is an RxJS stream you don't control), both stable as of v22. These give you loading/error/value states derived automatically from the request lifecycle, request/response typed together, and a signal shaped value your templates can read directly, all without hand rolling a loading boolean and an error field next to every fetched value. Prefer these over reaching for a store to hold "server cache", that's exactly the job they exist to do.

Root provided  service holding signals. If state genuinely needs to be visible app wide and outlives any single feature, the authenticated user, a theme preference, a global notification queue, a root scoped service holding signals is the plain Angular answer, and it is usually sufficient. This is not a downgrade from "real state management", it is state management, using the reactivity primitive the framework now ships natively.

A third party store. Only reach here when you have a specific, named problem the previous four rungs don't solve, time travel debugging across a large surface area, a requirement for a normalized entity cache with cross feature invalidation rules, a team convention already deeply invested in a particular library's devtools and testing patterns. The burden of proof is on the store, not on the signals, the question to ask before adding one is "what does root provided signals plus httpResource actually fail to do here," and if the honest answer is "nothing, I just wanted the familiar shape," that's a sign to stay on the boring path.

The point of stating it as a ladder is that it gives you a default to beat rather than an open debate to re litigate on every project. A third party store is not wrong, it's a real tool for real problems, but it should win the argument on its own merits against the boring default, not get reached for out of habit from a pre signals codebase.

Application architecture at scale.

The lazy route boundary is also the unit that lets an app stay comprehensible as it grows. A root shell holds the truly global concerns; each feature gets its own boundary with its own scoped providers; a shared kernel holds the small set of things every feature legitimately needs. The dependency arrows only point one way, outward from the kernel and shell, never the reverse:

The dotted lines mark the direction that must never happen: one feature reaching directly into another feature's internals. If Dashboard needs something Onboarding owns, that thing either belongs in the shared kernel (if it's genuinely reusable) or the features need to talk through a root provided service (if it's genuinely cross feature state), never a direct import from one feature folder into another. A flat, fully standalone app with no enforced direction on these arrows is the mud ball described in the intuition section, just with better import autocomplete.

Testing in the Vitest era.

The default unit test runner has changed. now defaults to Vitest, run through the builder, Karma is still selectable, but it is no longer what a fresh project gets. This is a build tooling change, not a testing philosophy change: TestBed remains the core API for constructing components and services under test, and everything you know about TestBed.configureTestingModule, fixture based assertions, and dependency overrides continues to apply.

One genuinely new capability worth knowing: v22 lets you pass signal based inputs and outputs directly at component creation, via bindings passed to TestBed.createComponent:

This matters because it lets you drive a signal input component's inputs the same way its real caller would, through a signal the test controls, rather than reaching into the component instance and setting a property by hand, which sidesteps the input's actual reactive contract.

What this rung will not do is hand you a specific performance number for how much faster Vitest is than Karma. Numbers like that circulate widely in blog posts and marketing copy, and they are exactly the kind of single source claim this guide's grounding explicitly refuses to assert. What can be said with confidence is structural: the runner changed, the core testing API did not, and the new binding API gives signal based components a cleaner test setup story than manually poking at instance properties.

On the shape of the test pyramid itself: nothing about the Vitest switch or the signals shift changes the underlying argument for a pyramid, many fast, narrow unit tests; fewer, slower integration tests through TestBed exercising real component/service wiring; a small number of true end to end tests through the browser. What has shifted is what counts as "integration" inside that pyramid. A component that used to need TestBed gymnastics to simulate zone driven change detection timing now, in a zoneless, signal based component, updates its view synchronously off signal writes, tests that used to need fakeAsync/tick scaffolding purely to force a digest cycle can, in many cases, assert directly after a signal write without that ceremony. That's a testability improvement worth knowing about, described structurally rather than as a benchmark.

Sequencing a real migration.

Migrating an existing Angular app forward is not one change, it's a stack of independent changes with different risk profiles, and the order you tackle them in determines whether you can roll back a bad step without also rolling back three good ones. A defensible sequence, moving from lowest risk to highest risk:

1. Mechanical, schematic assisted changes first. Anything Angular ships tooling to do automatically, converting NgModule declared components to standalone, updating control flow syntax from / to /, bumping TypeScript and Node versions to what the target major requires, goes first. These changes are largely mechanical: the compiler and the schematic can verify correctness far better than a human reviewing a diff, the blast radius per change is well understood, and if something goes wrong it's usually a straightforward revert of that one commit. Do this work with the app still on its current runtime semantics, don't combine "convert to standalone" with "also flip to zoneless" in the same commit. One variable at a time.

2. Runtime behavior changes next, behind analysis. Moving to zoneless change detection and to OnPush (or, since v22, accepting it as the new default) is not mechanical the way a syntax rewrite is, it changes when your app re renders, and any code relying on zone.js patching to trigger change detection implicitly (a callback that mutates state outside Angular's view of the world, a third party library assuming zone patching) can silently stop updating the view. Run the onpush zoneless migration schematic to get an analysis of the codebase before flipping the switch, treat its output as a checklist of places to inspect by hand, not as a green light on its own. This step deserves its own release cycle, separate from the mechanical pass, so that if something breaks, you know it's a change detection issue and not tangled up with a syntax migration that happened in the same deploy.

3. Build tooling. Webpack based tooling ('s webpack path, ) is deprecated as of v22, the esbuild/Vite based application builder is the supported path forward. Do this after the runtime behavior change, not before or bundled with it, because a build tool swap can itself introduce subtle differences (bundle splitting behavior, asset handling, dev server behavior) and you want that class of bug isolated from a change detection class of bug when something breaks in production.

4. Forms, last, and per form. If you're bringing Signal Forms into an app that currently uses reactive forms, this is not a whole app rewrite to schedule alongside the other three steps, it's a form by form decision, and compatForm exists specifically so you don't have to convert an entire app's forms in one push to get any benefit. Pick one form, convert it, ship it, watch it, then pick the next one. Forms carry validation logic, submission side effects, and often the highest density of business rules in a screen, they are the last place you want to be debugging "was this bug caused by the form migration or the build migration" simultaneously.

At each stage, build in an explicit decision point: does the app still work as expected after this step, measured by your actual test suite and a real staging deploy, before you start the next step? If a step fails and the fix isn't obvious within a reasonable window, the honest move is to roll back that one step and re plan it, not to push forward and try to debug it underneath the next stage's changes as well. A migration that hasn't defined its own abort points isn't a plan, it's a hope.

The workflow (copy this).

Step 1: Draw the lazy route boundaries.
List the major features/workflows in the app a user would recognize as distinct sections. For each, decide: does it get its own lazy route boundary? What services does it need that are scoped to only this boundary (own providers array on the route), versus services it needs from the root injector?

Step 2: Write the NgModule position, if the app has any.
If any part of the codebase is still NgModule based, write one paragraph stating plainly: what's still on NgModules, why it hasn't moved, and what would make it worth moving (economic terms, cost of migration vs. actual benefit realized). Do not write "it's deprecated so we have to", that's not the documented status.

Step 3: Apply the state placement ladder to three real pieces of state in the app.
Pick one piece of pure UI state, one piece of feature shared state, and one piece of server originated state. Name where each lives under the ladder above and why. If any of them reach for a third party store, write the specific problem that justifies it, not "the team likes it."

Step 4: Audit the test setup.
Confirm which runner the project uses  and whether TestBed usage is compatible with signal input components getting bindings at creation time. Note any tests relying on fakeAsync/tick purely to force change detection that could simplify once zoneless lands.

Step 5: Sequence the migration.
For an app moving to a newer major, write the four stage plan, mechanical, runtime behavior (gated by onpush zoneless migration analysis), build tooling, forms (per form via compatForm), with an explicit rollback/abort decision point after each stage.

Produce the artifact.

Pitfalls.

Pitfall 1: Treating "standalone by default" as "no architecture needed"
The tell: a codebase where every component imports every other component directly, there is one folder that half the app reaches into, and there is no lazy loading anywhere except possibly at the very top level. It compiles, it works in dev, and the initial bundle keeps growing.
Fix: Draw explicit lazy route boundaries at feature/workflow granularity and scope services to them. The absence of a mandatory module system is not the absence of a need for boundaries, it's a request for you to draw them on purpose.

Pitfall 2: Declaring NgModules "hard deprecated" without a source
The tell: a team decision, a PR comment, or an internal wiki page states that NgModules were deprecated or are scheduled for removal in a specific version, usually citing a blog post rather than the API reference.
Fix: Check the current API reference directly. As of now it carries no deprecation notice and no removal version. State the honest three part position, legacy, not recommended for new code, still supported, and treat any migration of working NgModule code as an economic decision with a named trigger, not a forced compliance deadline.

Pitfall 3: Reaching for a third party store as the first move
The tell: a new project's first architectural decision is "which state library do we install," made before any specific state sharing problem has actually appeared in the code.
Fix: Work the ladder, component signal, then route scoped service held signal, then httpResource/rxResource for server data, then root provided service, and only add a store when a concrete rung failure can be named. The boring default should lose the argument on its own merits before a store gets added, not by default.

Pitfall 4: Bundling zoneless migration with a syntax or build migration
The tell: one release both converts control flow syntax to / and flips to zoneless change detection and swaps the build tool, all in the same deploy. When something in production stops updating the view, nobody can tell which of the three changes caused it.
Fix: Sequence mechanical changes, runtime behavior changes (gated by onpush zoneless migration analysis), and build tooling changes as separate stages with separate release windows and separate rollback points.

Pitfall 5: Converting all forms to Signal Forms in one pass
The tell: a migration plan has a single line item, "migrate forms to Signal Forms," covering every form in the app, scheduled as one PR or one sprint.
Fix: Convert per form, using compatForm to bridge where reactive forms and Signal Forms coexist during the transition. Ship and observe one form before starting the next, forms concentrate business logic and validation rules, and a bad conversion is easier to isolate when it's the only form that changed.

Pitfall 6: Citing single source performance numbers as settled fact
The tell: a design doc or a team Slack message states a specific percentage improvement from switching to Vitest, or a specific LCP improvement from hydration, sourced from one blog post or one vendor claim, presented as an established benchmark for the reader's own app.
Fix: State the structural change honestly (the runner changed, the core testing API didn't; hydration is on by default) without quoting a number you haven't verified against your own app's measurements. If you need a number, measure it yourself.

Pitfall 7: Assuming a stable sounding feature has shipped because a blog says so
The tell: a plan references selectorless components, error boundaries, or TSGo as available, present day tooling, because a secondary source described them enthusiastically.
Fix: Treat selectorless as contradicted across sources (do not assert it is stable or shipped), as targeted for developer preview in a future quarter and not confirmed shipped, and TSGo as still in a prototyping phase. Distinguish these from genuinely confirmed v22 features like and the Angular MCP server, which are real and stable.

Terms used.
Lazy route boundary: a router level split point (loadComponent, loadChildren) where Angular fetches a separate JavaScript bundle on demand; the boundary that actually determines bundle size, and, when paired with route scoped providers, service lifetime and feature ownership.
Route scoped provider: a service declared in a route's own providers array rather than at the root injector; created when the route is entered and destroyed when it's left (subject to route reuse strategy), giving state a lifetime matched to the feature.
Root provided service: a service provided at the application's root injector (, or in bootstrapApplication providers); lives for the whole app session, the correct home for genuinely app wide state.
Economic decision (re: NgModule migration): framing a migration as a cost/benefit weighing (migration effort vs. realized benefit) rather than a compliance deadline, the correct framing for NgModule migration specifically, since no removal version has been announced.
State placement ladder: the ordered default policy, component local signal, then route/feature scoped service held signal, then httpResource/rxResource for server originated data, then root provided service, that a third party store must outperform on a named, specific problem before it's justified.
httpResource / rxResource: stable as of v22 primitives that derive loading/error/value state from an HTTP request or an RxJS source respectively, replacing hand rolled fetch plus loading boolean patterns.: the builder behind; defaults to running tests via Vitest, with Karma still selectable as an alternative runner.
Signal bindings at test creation: the v22 pattern for driving a signal input/output component's contract directly in a test, rather than setting instance properties by hand.
onpush zoneless migration: the schematic Angular ships to analyze a codebase ahead of adopting zoneless change detection and OnPush, surfacing places likely to need manual inspection rather than performing the change unattended.
compatForm: the v22 bridge that lets Signal Forms and reactive forms interoperate, enabling a form by form migration instead of an all at once rewrite.
Application builder: the esbuild/Vite based build pipeline  that is the supported path forward now that webpack based tooling ('s webpack path, ) is deprecated as of v22.: a real, stable as of v22 package of headless, unstyled, accessible WAI ARIA pattern directives, positioned alongside styled Material components and unstyled CDK primitives as the third point of that triangle.

Going deeper.

Read: The official NgModule guide and the standalone components guide on angular.dev, read side by side. Notice that the NgModule guide has not been pulled or marked deprecated, read it as evidence for the honest position this lesson argues for, not as an endorsement to write new NgModule code.

Read: The Angular guidance on route level code splitting and provider scoping. This is the material behind "the lazy route boundary carries real weight", read it specifically for how provider scope on a route interacts with route reuse strategy, since that interaction is where accidental state leakage across navigations tends to happen.

Practice: Take an app you know well (yours or a hypothetical one) and produce the full artifact above, every section, not a subset. Force yourself to write an actual trigger condition in Section 2 rather than "someday." The precision of the trigger is where honest architectural judgment becomes visible, the same way a vague migration plan reveals itself in the absence of named telemetry signals.

Practice: Pick one existing test in a real project that uses fakeAsync/tick for no reason other than forcing change detection to run. Rewrite it assuming a zoneless, signal driven component, and notice exactly what ceremony disappears, that difference is the concrete version of the abstract claim "zoneless changes testability," worth more than any cited benchmark.

Bridge to the rest of the guide: This rung is the capstone of the Angular guide. Every earlier rung handed you a mechanism, standalone components and the template language, signal based inputs and outputs, the reactivity model itself, dependency injection and the injector tree, RxJS interop, HTTP interceptors, routing and guards, the three forms systems, zoneless change detection. This rung is where those mechanisms stop being individually correct answers to "how do I do X" and start being pieces you have to weigh against each other under real constraints, team size, existing codebase, migration budget, the honest state of what's actually shipped versus what's still being described in a roadmap post. That weighing, not any single API, is what the Master tier is testing.


Part 15. Debug.

Angular: Debugging at Staff Level.
Most Angular bugs are not "it threw and I have a stack trace." Most Angular bugs are "the screen didn't update," "it updated too many times," or "it updated with the wrong value", and the stack trace, if there is one, points at the symptom's location, not its cause. Debugging this framework is the discipline of figuring out who was supposed to notify whom, and where that chain of notification broke.

Angular's whole job, underneath the templates and the decorators, is deciding when to re run a piece of view logic. Every hard Angular bug is a variant of that decision going wrong: something changed and nothing re rendered, or nothing changed and something re rendered anyway, or two things changed in an order the code silently assumed could never happen. Signals, zoneless change detection, OnPush, RxJS interop, and dependency injection are four different mechanisms that all answer "when does this re run," and a real bug usually lives at the seam between two of them. This playbook is how you find that seam.

How this layer fails.

The failures cluster into a small number of shapes. Learning to recognize the shape from the symptom is most of the diagnosis:
Silent staleness (the view didn't update). State changed underneath the template, but the screen still shows the old value. In an OnPush world, which is the default now, this is the single most common Angular bug a working developer hits: some write happened outside the graph Angular is watching, so nothing told the component to re render.
Re render storm (it updated far too many times). A computed or a template expression re runs on every tick instead of only when its real inputs change, usually because it reads something unstable, a new object literal, a, an unmemoized array, so its identity looks different every time even though its meaning didn't change.
Effect feedback loop (it updates itself forever). An effect writes to a signal that the same effect also reads, directly or through a chain, and change detection or the effect scheduler keeps re triggering it. Presents as a frozen tab, a runaway console log, or a "maximum call stack" style failure, but the actual bug is a data flow cycle, not a stack overflow in the traditional sense.
Async/signal seam mismatch (RxJS and signals disagree about "now"). toSignal subscribed at the wrong time, or an observable completed/errored in a way the consuming signal never expected, and the signal graph and the observable pipeline end up telling two different stories about the current value.
DI resolution surprise (the wrong instance answered). A service resolves to a different instance than the one you expected, a route scoped provider shadowed the root one, or a lazy loaded feature got its own copy of something meant to be a singleton, and state that "should" be shared silently isn't.
Interceptor/request order bug (auth, retries, or headers apply to the wrong request). A functional interceptor reads stale state, races a token refresh, or clones the request incorrectly, so some requests go out with the wrong headers or in the wrong order relative to a refresh.
Guard/navigation dead end (the route didn't do what the guard said). A functional guard returns something that isn't quite true, false, or a UrlTree, or resolves asynchronously in a way the router doesn't wait for correctly, and navigation either silently proceeds when it shouldn't or silently cancels with no visible error.
Forms desync (the model and the field disagree). A Signal Forms field, a reactive form control, and the DOM element it's bound to fall out of sync, usually because something wrote to one of the three directly instead of going through the binding, or a validator's pending state was never resolved.
Hydration mismatch (SSR and the client rendered different things). The server rendered HTML and the first client render disagree, different text, different attribute, different DOM shape, and hydration either silently reconciles it wrong or throws a mismatch error the user never sees but the console does.

The triage sequence.

The first several minutes have an order. Each step localizes the fault or eliminates a whole class of causes before you spend real attention on it.
Classify the symptom's shape before touching anything. Stale view, storm/loop, wrong instance, or nav/request misbehavior are close to disjoint causes. Thirty seconds spent naming the shape saves an hour spent instrumenting the wrong subsystem.
Reproduce with the smallest possible trigger. Isolate the one state change, one navigation, or one request that flips the behavior. Angular bugs are frequently timing dependent, this step alone often tells you whether you're looking at an ordering problem before you've read a line of code.
Check what changed recently. A migration to zoneless, a new OnPush default, a refactor from a decorator era field to a signal, a new interceptor, a new route guard. Reactivity bugs are disproportionately introduced by changes to how something is written to, not by changes to what value is written. Overlay the symptom's first appearance against recent diffs before reading any runtime state.
Read the instrument the symptom class points to. For staleness: is the offending state a signal, and is it actually read inside a template or a computed/effect, or only read imperatively somewhere that never triggers anything? For a storm: what does the computation actually depend on, versus what changes every run? For DI surprises: where in the injector tree was the provider actually registered? For guard/interceptor bugs: what did the guard or interceptor actually return, not what you assume it returned. You aim at the one gauge the symptom class implicates, not all of them.

The logic of the order is the same one that works everywhere: classify cheaply, shrink the reproduction, find the perturbation, then spend expensive attention on the specific instrument the symptom class names.

Localizing the fault: bisecting the reactive graph.

The reactive graph is a chain: a write happens somewhere becomes it may or may not touch a signal or observable becomes that signal or observable may or may not be read by something Angular is watching becomes Angular's scheduler may or may not decide to re render. Localizing a fault means cutting that chain, not reading it end to end.
Read vs write bisection. For a staleness bug, first confirm the write actually happened, log or inspect the underlying signal's value directly, outside the template. If the value is correct, the bug is downstream (nothing is consuming it correctly). If the value is wrong, the bug is upstream of where you thought you were looking, in whatever produced the write.
Graph membership bisection. For anything that isn't updating, ask: is this piece of state actually a signal (or wrapped by toSignal), or is it a plain field, a mutated array, or a value grabbed once from a signal and stored as a snapshot? A huge share of "why didn't this update" bugs are simply state that was never inside the graph Angular watches in the first place, mutating an array in place instead of writing a new one, or destructuring a signal's into a local variable at the wrong time.
Dependency identity bisection. For a storm, walk the computation's actual reads one at a time and ask "does this read return the same reference/value when nothing meaningfully changed?" The moment you find a read whose identity changes every time, a fresh object literal, a, a freshly mapped array, you've found the false dependency, because a graph node re runs whenever anything it reads reports a new value, whether or not that value is meaningfully different.
Injector path bisection. For a wrong instance bug, don't guess, trace the actual path the injector walked: which providers exist at the component level, the route level, and the root level, and which one the failing resolution actually hit. Angular's DI is hierarchical on purpose; a "singleton" that isn't behaving like one is almost always shadowed by a more specific provider somewhere between the component and the root.
Request timeline bisection. For an interceptor/auth race bug, lay out the actual wall clock order of the requests and any token refresh in between, rather than reasoning about the code in isolation. Interceptor bugs are ordering bugs; the fix is invisible until you can see the actual interleaving of "request went out" versus "refresh completed."
Server/client bisection for hydration. Diff the server rendered markup against the first client render directly, node by node if you have to. Where they diverge is where the mismatch lives, often something that reads wall clock time, random values, or environment specific state during render, producing different output on the server than on the client.

The meta principle is the same as elsewhere: the reactive graph is ordered and inspectable at each hop, write, graph membership, dependency read, injector resolution, request timeline, so you never have to hold the whole chain in your head. You cut it once and the faulty hop reveals itself.

The genuinely hard bugs.

These are the ones that eat a day, not five minutes. Each has a signature and a way to corner it.
The mutation that isn't a write. Code pushes into an array or sets a property on an object that a signal happens to hold, instead of writing a new value to the signal. The mutation is real, the underlying data changed, but nothing observing the signal was ever told, because as far as the graph is concerned no write occurred. The signature is that the value is provably correct when you inspect it directly, but the view never updates and no error appears anywhere. You corner it by grep style auditing every place that touches the mutated structure for whether it eventually calls back into a proper write, rather than assuming "the data changed" is the same claim as "the graph was notified." The fix is always the same shape: stop mutating, start replacing.
The effect that syncs state instead of deriving it. Someone reaches for effect to keep two signals in agreement, writing to B whenever A changes, instead of making B a computed of A. This works until a second effect (added later, by someone else) writes back to A from B, and now there's a cycle nobody designed on purpose. The signature is behavior that was stable for months and then starts oscillating or double firing the moment an unrelated feature touches either signal. You corner it by drawing the actual write graph of every effect that touches the signals in question, not the code, the graph, and finding the cycle visually; it's usually invisible in the code because the two effects live in different files. The durable fix is to replace the syncing effect with a computed, which cannot form a cycle because it has no independent write of its own.
The subscription that outlives its assumptions. A toSignal or a manual subscription was set up assuming a particular lifecycle, this component's, this request's, but the underlying observable actually lives longer, or completes at a different time than assumed, so a downstream signal keeps updating (or stops updating) after the code around it assumed it was done. The signature is a bug that only appears after navigating away and back, or only on the second time a component mounts, never the first. You corner it by tracing exactly which injection context each subscription was created in and asking, explicitly, "what tears this down, and when", not assuming symmetry between "when this was created" and "when this is cleaned up."
The DI resolution that depends on where you're standing. The same injectable token resolves to different instances depending on which component asked, because a route boundary or a lazy loaded feature introduced its own provider without anyone intending a second instance to exist. The signature is state that "leaks" between some parts of the app but not others, in a pattern that looks random until you draw the injector tree. You corner it by explicitly walking the tree from the failing component up to root and listing every provider registration along that specific path, the bug is almost always one extra registration that shouldn't be there, hiding at a boundary nobody thought to check.
The interceptor race during token refresh. Multiple requests go out concurrently while a token is expired; each one triggers its own refresh attempt because the interceptor wasn't built to coalesce them, and the requests complete with a mix of old and new tokens depending on exact timing. The signature is intermittent 401s that vanish under a debugger (because stepping through serializes what was actually concurrent) and that no single request test ever reproduces. You corner it by forcing concurrency deliberately, firing several requests at once against an already expired token in a test, rather than trying to catch it live in the app, because the bug is fundamentally about interleaving that a debugger destroys just by being attached.

False trails.

Some symptoms in this domain reliably send a confident developer toward the wrong cause. Knowing them in advance saves the wasted hour.
"It's a change detection bug, I need markForCheck/manual detection." Reaching for a manual detection trigger almost always means a write happened outside the graph, not that Angular's scheduling is broken. Forcing a re render papers over the symptom while leaving the actual non signal write in place, the next similar write will silently fail the same way. Find the untracked write before you reach for a manual trigger.
"The console has no errors, so the component logic is fine." Reactivity bugs are frequently silent by nature: a stale view, an unfired effect, or a shadowed provider produces no exception at all, because nothing crashed, something simply never ran. Absence of errors tells you nothing about whether notification happened.
"It works in isolation, so the component is correct." A component tested by itself, injected with a fresh instance of everything, can hide a DI scoping bug or a subscription lifecycle bug that only appears in the real injector tree with real navigation and real teardown timing. "Passes in isolation" rules out logic bugs in the component, not the seams it lives inside.
"It's slower now, so it must be a performance regression, not a bug." A re render storm and a genuine performance regression look identical from the outside, the UI is sluggish, but one is a scheduling correctness bug (something re runs when it shouldn't) and the other is legitimately more work being done. Check how many times something re runs before assuming the work per run is the problem; the two get fixed completely differently.
"I added effect and now it updates, so that's the fix." An effect that reacts to a signal will very often make a stale view symptom disappear, because now something is listening. That doesn't mean it was the right fix, if the correct relationship was a pure derivation, wrapping it in an effect instead of a computed trades a visible bug for an invisible feedback loop risk later. "It updates now" is not the same claim as "the data flow is correct."
"It only breaks after switching routes, so it's a router bug." Route boundary symptoms are very often DI scoping or subscription lifecycle bugs that merely reveal themselves at navigation, because navigation is when providers get created and torn down. The router triggered the symptom's visibility; it rarely caused it.

When to stop debugging.

Root causing is a luxury a broken production app can revoke. The judgment call is knowing when to stop understanding and start stabilizing, without destroying the evidence the postmortem will need.

Revert first when a recent change is implicated and users are affected now. If step 3 of triage pins the symptom's onset to a specific deploy, a migration to zoneless, a new interceptor, a signal forms rename, and the app is actively broken for users, revert that change and investigate the diff at leisure afterward. Nobody owes production a live root cause while people are staring at a frozen screen.

Stop chasing an intermittent timing bug live and reproduce it deterministically instead. Effect feedback loops, subscription races, and interceptor races are frequently heisenbugs: attaching a debugger changes the timing enough to make them vanish. The moment you notice a bug disappearing under observation, stop trying to catch it live, switch to constructing a minimal, deterministic reproduction (forced concurrency, an explicit signal write sequence) where you control the interleaving instead of hoping to witness it.

Capture the actual graph state before you "fix" it away. Before you reach for a manual re render trigger or wrap something in an extra effect to make the symptom stop, capture what you found: which write wasn't reaching the graph, which read had unstable identity, which provider was shadowing which. A patch that makes the symptom disappear without that record tends to reappear in a different component six months later, debugged from scratch by someone with none of your findings.

Escalate scope widening bugs immediately. A DI scoping bug that leaks state between users or tenants, or a hydration mismatch that renders one user's server side data into another user's client shell, is not merely an inconvenience, it's a data exposure shape wearing a rendering bug costume. Treat it with the same urgency as a security incident the moment you recognize the shape, not after you've fully explained the mechanism.

The through line: stabilize to end user impact, capture what you actually found so the fix is a real fix and not a mask, and reserve full root causing for the moment nobody is actively paying for your curiosity.

See also.
Concepts, the ten rungs whose failures these are
Rubric, rate yourself 1 10
L03: Signals, the reactivity shift
L04: Dependency injection and the injector tree
L05: RxJS as the ambient idiom, and signal interop
L06: HttpClient, functional interceptors, and the JWT story
L07: Routing, guards, and lazy boundaries
L08: Forms, three systems, one decision
L09: Change detection, zoneless, and rendering performance


Part 16. Tools.

Angular: Tools, The Instrument Panel.
Angular hides its runtime behind a compiler and a reactivity graph. These are the instruments that make the hidden machinery visible, what each one shows, the power move that separates fluent use from tutorial use, and the question it can never answer.

Angular is not just a template syntax bolted onto TypeScript, it is a compiler pipeline (templates become instructions), a change detection scheduler (something decides when to re render), and an injector tree (services are resolved by position in the app, not by import). None of that is visible from reading component source alone. The tools below are how you see the compiler's output, the signal graph's actual dependencies, the injector's actual resolution path, and the render scheduler's actual behavior, instead of guessing from the mental model in your head.

This is the instrument panel for the whole ladder: from a standalone component's template (L01) to a zoneless production app under load (L09).

The toolbox at a glance.

The panel is layered to match the ladder: the Language Service and TypeScript diagnostics live at L01, L02 (get the component right before it runs), DevTools' signal/injector views live at L03, L04 (see the graph, not just imagine it), RxJS and router tooling live at L05, L07, the Network tab lives at L06, and the DevTools Profiler is the main instrument for L09.

Core tools, deeply.

Angular DevTools, the component tree view.

What it is. A browser extension that attaches to a running Angular app and shows the actual component tree as Angular sees it, not the DOM tree, the component instance tree, with each node's inputs, and (depending on what you're inspecting) its signals.

The power move. Click a component in the tree and read its current input values live, without adding a single console.log. When a child is rendering wrong, the first question is always "what did it actually receive?", DevTools answers that in one click, for a tree that may be ten components deep, without you touching the source.

Its blind spot. It shows you the tree as currently mounted. A component that never mounted, because a guard blocked the route, or a structural directive's condition was false, or a block never triggered, simply isn't there, and DevTools gives you no error, no placeholder, nothing. Absence in the tree is not itself a diagnosis; you have to already suspect a mounting problem to go looking for it.

DevTools Profiler, the change detection recording.

What it is. A recording mode inside Angular DevTools that captures each change detection pass as a bar on a timeline, broken down by which components ran and how long each took.

The power move. Record a single user interaction, one click, one keystroke, and count the bars. In a healthy OnPush app (L09), one click should produce a small, explainable number of component checks: the components whose inputs actually changed, not the whole tree. If a single click lights up forty components, that is not a vague feeling of slowness, it is a specific, countable number you can drive to zero.

Its blind spot. It measures Angular's own change detection bookkeeping, not arbitrary JavaScript work. A slow synchronous computation buried inside a template expression, or a genuinely slow network call, will not show up as a change detection cost, it shows up as wall clock time the profiler attributes to whichever check happened to be running when it blocked. For pure computation cost, you want the browser's own JavaScript CPU profiler underneath this one, not instead of it.

DevTools signal and injector inspection.

What it is. Depending on what's selected, DevTools can show a component's current signal values, and can show where in the injector tree a given service instance was actually provided and resolved from (L04).

The power move. Use it to answer the single most common DI bug directly: "am I looking at one instance of this service, or two?" A service provided at both the root and a route/component level silently produces two separate instances with two separate states, code that reads fine and behaves impossibly. Walking the actual injector resolution in DevTools turns that mystery into a one glance answer instead of an hour of sprinkled through constructors.

Its blind spot. It shows you a snapshot of the graph's current shape and current values, it does not replay why a signal changed to that value, or show you the sequence of writes that produced it. For "what sequence of events led to this value," you're back to instrumenting the write sites yourself (a console.log inside an effect, for instance), because the graph itself doesn't keep a history.

The Angular CLI (ng).

What it is. The command line surface for the whole toolchain: scaffolding (generate), the dev server (serve), the production build, running the configured test runner, and running schematics, including migration schematics.

The power move. Trust the generated defaults as a signal of current idiom, not just a convenience. Because defaults match the framework's current recommended shape, standalone, OnPush implied, running the generator and diffing what it produces against an older hand written component is a fast, concrete way to see exactly what has shifted underneath you, file by file, rather than trying to hold the whole changelog in your head.

Its blind spot. The CLI configures and orchestrates; it does not understand your business logic. It will happily scaffold a component, wire a route, or run a schematic against code that is architecturally wrong for your app, a generated file compiles and passes lint with zero opinion about whether it belongs where you put it.

Migration schematics.

What it is. Automated codemods, shipped for specific structural migrations, for example, a schematic that analyzes a codebase and proposes a plan for the zoneless/OnPush transition (L09).

The power move. Run it in "plan" or dry run mode first and read the plan before applying anything. The value isn't only the automated edit, it's the inventory: every place the schematic identifies as needing attention is a map of everywhere your app currently depends on the behavior you're migrating away from, which is exactly the list you need whether or not you let the tool touch every line itself.

Its blind spot. A schematic can rewrite syntax; it cannot rewrite intent. Code that relied on zone.js's implicit re render after every async callback behavior for correctness, not just for convenience, will still be structurally correct after the migration and still silently wrong at runtime, because the schematic has no way to know your component was quietly depending on over eager change detection to paper over a missing signal update.

TypeScript diagnostics and template type checking.

What it is. The TypeScript compiler, extended to understand Angular templates, so a typo'd input binding, a mismatched signal type, or a wrong argument to a pipe is a compile time error, not a runtime surprise.

The power move. Treat a red squiggle in a template the same way you'd treat one in a file, as a bug caught for free, before you ever open a browser. The category of bug this eliminates (a component reading user.name when the input is actually typed to allow undefined) is exactly the category that used to require a bug report and a repro to find.

Its blind spot. It checks types, not values or timing. A signal correctly typed as string can still be logically wrong, the empty string when you meant "not loaded yet", and the compiler has nothing to say about that, nor about the order in which effects fire, nor about whether a guard actually runs before the component that depends on its result.

The Angular Language Service.

What it is. An editor integration that understands template syntax, resolves expressions against the component class, and gives you autocomplete, go to definition, and inline diagnostics while you're still typing the template.

The power move. Use go to definition from the template directly into the class member it binds to. On an unfamiliar component with a long template, this is the fastest way to answer "wait, where does this value actually come from", jumping straight from in the markup to the computed that defines it, without manually searching the class.

Its blind spot. It reasons about one template file's static structure. It has no idea what data will actually flow through at runtime, so it cannot tell you a signal will be undefined on first render because of an async timing gap, that's a dynamic behavior question, and this is a static analysis tool.

RxJS stream debugging (tap, marble thinking).

What it is. The practice of inserting a side effecting operator into an observable chain purely to observe what's flowing through it, every emission, in order, with its value, without changing the chain's behavior (L05).

The power move. When a chain's behavior doesn't match your mental model, instrument every operator boundary at once, not just the ends. RxJS bugs are almost always an ordering or timing surprise, a switchMap cancelling something you expected to complete, a debounceTime swallowing an emission you expected to see, and the fix is visible immediately once you can see the actual sequence of values crossing each boundary, rather than the sequence you assumed.

Its blind spot. It shows you what emitted, not what didn't. If an operator like switchMap silently cancelled an in flight inner observable, there is no emission to observe, the absence is the bug, and a debugging technique built around watching emissions has nothing to show you for an emission that never happened. You have to know to suspect cancellation and go looking for it structurally.

Router event/navigation tracing.

What it is. Visibility into the router's own lifecycle for a given navigation, which guards ran, in what order, whether a resolver blocked activation, whether a lazy chunk was requested, surfaced through the router's own events when navigation debugging is configured (L07).

The power move. When a navigation "does nothing", no error, no console output, the URL doesn't even change, this is the tool that turns silence into a sequence. A guard returning false (rather than a redirect UrlTree) produces exactly this kind of silent, undiagnosable by eye failure, and seeing the guard fire and return a falsy result in the navigation sequence is often the entire fix: change it to return a UrlTree so the failure is visible instead of silent.

Its blind spot. It traces the router's own state machine, not what your guard or resolver's own async logic did internally. If a guard calls out to a service and that service's observable never completes, the router trace shows you the navigation stalled at that guard, it does not show you why the service's observable never completed; that's back to instrumenting the service itself.

Browser Network tab.

What it is. The browser's own record of every request that actually left the page and every response that came back, headers, body, status, timing, independent of anything Angular claims happened.

The power move. For any interceptor bug, check the Network tab before trusting your interceptor's own logging. Because requests are immutable and every interceptor step is clone then return (L06), a common bug is mutating or discarding the cloned request so the real outgoing request never carries the header you added, your interceptor's log line can claim the header was set while the actual wire request never had it, and the Network tab is the one place that can't be fooled by that mistake.

Its blind spot. It shows you the request and response as bytes on the wire. It has no idea why your code produced that request, if the JWT is stale because the refresh logic raced, the Network tab shows you a 401 and nothing about the race that caused it. Wire level truth and application level explanation are different layers.

Choosing under pressure.

The wrong first instrument burns the minutes that matter. For situations that actually recur:
"This component isn't updating when I expect it to." DevTools Profiler first, record the interaction and check whether the component's change detection check ran at all. If it never ran, the question is an OnPush/signal dependency question (L03/L09). If it ran but showed a stale value, check the signal's actual value in DevTools before assuming the template is wrong.
"Some service isn't behaving the way I configured it." Injector inspection first, not the constructor. The fastest explanation for "my service has the wrong state" is that there are two instances of it, and walking the actual resolution path settles that in seconds instead of an hour of print debugging constructors (L04).
"An RxJS chain isn't emitting what I expect." Instrument every operator boundary at once with tap style logging before touching the operators themselves. Guessing which operator is "wrong" and rewriting it is slower than seeing the actual sequence once (L05).
"A route isn't activating / a guard seems to be ignored." Router event tracing first, to see whether the guard even ran and what it returned. A guard returning bare false produces silence indistinguishable from "nothing happened" without this instrument (L07).
"A header/token isn't reaching the server." Network tab, always, before trusting interceptor logs. Immutable request mistakes lie convincingly in application level logging and never lie on the wire (L06).
"The app feels slow but I don't know why." DevTools Profiler to count change detection checks per interaction first, that tells you if the problem is too much re rendering. Only if the checks themselves are few but individually slow do you drop down to a plain browser CPU profiler for raw computation cost.

The through line: ask whether the graph ran wrong, ran too much, or didn't run at all, in that order, before assuming your business logic is wrong. Angular's tooling is unusually good at answering "what did the framework actually do," and that question is worth asking before you start rewriting application code.

Setup that pays rent.

The staff level move is temporal: wire the instrument before you need it, because mid bug you cannot retroactively see a render that already happened. Configure these while the app is quiet:
Angular DevTools installed and used routinely, not just when something breaks. Get familiar with what a healthy component tree and a healthy single click profile look like on your app before you ever need to spot an unhealthy one. You cannot recognize "forty components re rendered on one click" as abnormal if you've never looked at what normal is.
Strict TypeScript settings left on, not loosened for convenience. Template type checking is only as strong as the compiler settings backing it; loosening strictness to silence an inconvenient error quietly turns off an entire category of free, compile time bug catching.
A consistent correlation/logging convention for interceptors, so a request's story is traceable end to end (L06). When a JWT refresh race happens once in production, you want a log line at every interceptor boundary already in place, not to be added after the fact to a bug you can no longer reproduce.
Router navigation tracing wired as an easy toggle, not something reconstructed from scratch under pressure. Guards and resolvers that fail silently are the router's characteristic failure mode; make turning on visibility into that pipeline a one line change you already know, before the day you need it in front of a confused user.
Migration schematics run in dry run/plan mode early and often, even between majors, as a health check. Treating a schematic as something you only run at major version time means you discover a large backlog of drift all at once; running it periodically keeps the gap small and the eventual real migration boring.
The Language Service actually enabled in your editor, for everyone on the team. It's free correctness feedback while typing; a teammate without it is debugging at runtime what everyone else caught at keystroke time.

Instrumentation here is the same bargain it is everywhere else: the quiet setup work is what makes the loud debugging hour short instead of long.

See also.
Concepts, the conceptual route these tools serve
Rubric, rate yourself 1 10
L03 Signals: The Reactivity Shift, the graph the DevTools signal inspector shows you
L04 Dependency Injection and the Injector Tree, the resolution path the injector inspector walks
L06 HttpClient, Functional Interceptors, and the JWT Story, the immutable request trap the Network tab catches
L09 Change Detection, Zoneless, and Rendering Performance, where the DevTools Profiler is the primary instrument


Part 17. Dictionary.

Dictionary.
Every term you'll meet in this guide, defined plainly. Alphabetical within groups.

Tier: Reference
Lesson handle: dictionary

This is not a lesson, it's the glossary you flip back to when a term goes by too fast in a lesson. Terms are grouped by the area of the framework they belong to, and alphabetical inside each group. If a term is uncertain or unshipped, that's called out explicitly rather than guessed at.

Components and templates.

@Component decorator, The decorator that turns a plain TypeScript class into an Angular component. It carries the template (inline or by file), the styles, and the selector the component is invoked by in other templates.

@defer, A template control flow block that lazy loads and lazy renders a chunk of template, splitting it into a separate JavaScript chunk that only downloads and renders when its trigger condition fires (e.g., the block scrolls into view, the browser goes idle, or a timer elapses). Used to keep initial bundles small by deferring rarely needed UI.

@empty, A sub block usable inside that renders when the iterated collection has zero items, replacing the old + separate empty state pairing with one block.

content projection, The mechanism by which a component declares a slot in its own template where content supplied by whatever uses the component gets inserted. marks the slot; the parent puts real markup between the component's opening and closing tags, and that markup lands where sits.

control flow blocks ( / / ), Built in template syntax (landed in Angular v17) for conditionals and loops, written directly in the template as. They replace the older structural directives (, ), which are now deprecated in favor of these blocks.

host binding, A way for a component or directive to bind properties, attributes, classes, or event listeners onto its own host element (the element the component/directive sits on in the DOM), rather than onto something inside its template.

NgModule, The older Angular organizational unit: a class decorated with that declares a group of components/directives/pipes and the other modules they depend on. Not deprecated in the API reference as of Angular 22 and still officially supported, but standalone components are the default and recommended path for new code, NgModules are best understood as legacy, not forbidden.

standalone component, A component that declares its own dependencies (other components, directives, pipes) directly, without belonging to an. This has been the default since Angular v19, you no longer write; instead you write if you specifically want the old NgModule based style.

track expression, The required expression on an block that tells Angular how to identify each item across re renders (analogous to a list "key" in other frameworks), e.g. tracking by an item's id. Without a correct track expression, Angular can't efficiently diff the list when it changes.

Component API: inputs, outputs, queries.

input, A function used inside a component class to declare a signal based input property: a piece of data the component receives from whatever template instantiates it, exposed to the component's own code as a signal.

input.required, A variant of input that makes the input mandatory, Angular enforces at compile time that any usage of the component supplies a value for it, with no default fallback.

model, A function that declares a two way bindable signal property: the component can both read the value passed in and write back out to update the parent, mirroring the pattern previously done manually with a paired /.

output, A function used inside a component class to declare an event a component can emit outward to whatever template is using it, replacing the older /EventEmitter pairing.

viewChild, A function that gives a component signal based access to an element or child component reference from within its own template, replacing the older decorator pattern.

Signals and reactivity.

computed, Creates a read only signal whose value is derived from other signals via a function; it automatically recalculates (and only recalculates) when a signal it reads from actually changes.

debounced, An Angular v22 addition for debouncing a signal or a resource, delaying how quickly downstream consumers see a rapidly changing value settle.

effect, Registers a function that re runs automatically whenever any signal it reads inside its body changes. Used for side effects that need to react to state changes (e.g. logging, syncing to a non Angular API), not for computing values to display in a template.

linkedSignal, Creates a writable signal whose value is derived from a source signal via a computation, but which can also be manually overwritten afterward, useful for state that normally tracks another value but sometimes needs to be user overridden.

signal, Creates a mutable, observable container for a single value. Reading it inside a reactive context (a template, computed, or effect) automatically registers that context as a dependent, so it updates when the signal's value changes.

signal graph, The informal name for the network of dependency relationships Angular tracks between signals, computed values, and effects, the structure that lets Angular know exactly what needs to re run when a given signal changes.

Dependency injection.

@Service decorator, An Angular v22 decorator that's an ergonomic shorthand equivalent to, it marks a class as injectable and automatically provided at the application root.

element injector, The injector associated with a specific component or directive instance in the DOM tree, as opposed to an application wide injector. Providers registered on a component apply to that component's element injector and its descendants.

environment injector, The injector tier associated with an application (or a lazily loaded part of one) rather than with a specific DOM element, this is where services live.

hierarchical injector, The general concept that Angular's dependency injection isn't a single flat container: injectors are arranged in a tree (environment injectors and element injectors nested inside each other), and a lookup for a dependency walks up that tree until it finds a provider.

inject, A function used inside an injection context to retrieve a dependency, replacing constructor parameter injection in many modern patterns. It's what makes functional guards and functional interceptors possible, since those are plain functions with no constructor to inject through.

injectAsync, An Angular v22 function for injecting a service lazily/asynchronously, intended for services that are part of a code split chunk. Requires the target service to be auto provided (via or ).

injection context, The runtime condition under which inject is legal to call, broadly, code running during construction of an injectable (a component, directive, service, guard, or interceptor) while Angular has an active injector in scope. Calling inject outside one throws.

InjectionToken, An object used as a unique, type safe key for registering and injecting a dependency that isn't a class, for example, a plain configuration value or interface, which can't be used as an injection key directly the way a class can.

providedIn: 'root', An option on that registers a service with the application's root environment injector automatically, so nothing else needs to explicitly list it as a provider, the standard way to create an app wide singleton service.

RxJS and signal interop.

concatMap, An RxJS flattening operator that maps each source value to an inner observable and subscribes to each inner observable strictly in order, only starting the next one after the previous one completes.

exhaustMap, An RxJS flattening operator that maps each source value to an inner observable but ignores new source values while a previous inner observable is still active, useful for cases like "ignore repeat submit clicks while the first request is in flight."

httpResource, A signal based helper (stable as of Angular v22) that wraps an HTTP request as a resource, exposing loading/value/error state as signals and reacting automatically when its input parameters (also signals) change. Integrates with Transfer State in v22.

mergeMap, An RxJS flattening operator that maps each source value to an inner observable and subscribes to all of them concurrently, merging their emissions as they arrive in whatever order they complete.

observable (cold vs hot), An observable is a stream of values delivered over time. "Cold" means the underlying work (e.g. an HTTP call) only starts when something subscribes, and each subscriber gets its own independent execution. "Hot" means the work is already happening independent of subscribers, and subscribers just tap into a shared, ongoing stream.

resource, A signal based primitive (stable as of Angular v22) for representing the result of an asynchronous operation (like a fetch) as a set of signals, value, loading state, error state, that update reactively as the underlying request's reactive inputs change.

rxResource, A variant of resource (stable as of Angular v22) whose asynchronous work is expressed as an RxJS observable rather than a plain Promise returning function.

shareReplay, An RxJS operator that turns a cold observable into a shared one: multiple subscribers share a single underlying execution, and late subscribers can replay a configured number of previously emitted values instead of missing them.

switchMap, An RxJS flattening operator that maps each source value to an inner observable, and, critically, cancels/unsubscribes from the previous inner observable whenever a new source value arrives, so only the latest inner observable's emissions get through. Common for "cancel the in flight request when the user types again" scenarios.

takeUntilDestroyed, An RxJS interop helper that automatically unsubscribes from an observable when the enclosing Angular context (e.g. a component) is destroyed, removing the need to manually manage a Subject and takeUntil for teardown.

toObservable, A function  that converts a signal into an RxJS observable, letting signal based state feed into RxJS pipelines.

toSignal, A function  that converts an RxJS observable into a signal. It subscribes immediately and unsubscribes automatically when its context is destroyed; typically given an initialValue option to define what the signal reads before the observable's first emission.

Transfer State, The mechanism by which data fetched during server side rendering is serialized and handed to the client side app on hydration, so the browser doesn't have to re fetch the same data the server already retrieved.

HTTP.

FetchBackend, The HTTP backend implementation that uses the browser's Fetch API under the hood, rather than XMLHttpRequest. This is the default backend as of Angular v22.

functional HTTP interceptor, The current idiom for HTTP interceptors: a plain function (not a class implementing an interface) that receives the outgoing request and a "call the next thing in the chain" function, and returns an observable of the eventual response. Registered via. This is the natural place to attach things like an auth token to outgoing requests.

HttpHandlerFn, The type of the "next" function passed into a functional HTTP interceptor, calling it forwards the (possibly modified) request further down the interceptor chain toward the actual network call.

provideHttpClient, The function used in application configuration to set up Angular's HttpClient and its supporting providers, replacing the older module based HttpClientModule import.

reportDownloadProgress / reportUploadProgress, Two separate options that request progress event reporting for downloads and uploads respectively. They are an Angular v22 split of a single older reportProgress option, which is now deprecated.

req.clone / request immutability, HTTP request objects in Angular are immutable, you cannot mutate one in place. To change something (like adding a header) inside an interceptor, you call on the request with the overrides you want, producing a new request object to pass along the chain.

single flight token refresh, A pattern (not a specific Angular API) for handling an expired auth token inside an interceptor: when a request fails due to an expired token, only one refresh request should be issued even if multiple requests fail around the same time, with the other failed requests waiting on and reusing that single in flight refresh rather than each triggering their own.

withFetch (deprecated), A previous way to opt HttpClient into using the Fetch API instead of XMLHttpRequest. Deprecated in Angular v22 because FetchBackend is now the default, making it redundant, new code should not add it.

withInterceptors, The function passed to provideHttpClient that registers a list of functional interceptors to run on outgoing HTTP requests.

Routing.

CanActivateFn, The type signature for a functional route guard: a function taking the route being activated and the router state, and returning (synchronously, as a Promise, or as an observable) either true/false or a UrlTree to redirect to instead.

GuardResult, The set of values a route guard is allowed to return: a boolean (allow/deny) or a UrlTree (redirect elsewhere).

isActive signal, A router API (Angular v22) that returns a Signal reflecting whether a given route/link is currently active, so templates can react to active route state reactively rather than through a separate directive/class binding mechanism alone.

loadChildren, A route configuration property that lazy loads a set of child routes via a dynamic import, splitting that part of the app into its own chunk that only downloads when a user navigates there.

loadComponent, A route configuration property that lazy loads a single standalone component via a dynamic import for a given route, rather than eagerly bundling it into the main chunk.

provideRouter, The function used in application configuration to set up Angular's router with a given list of routes and router features, replacing the older module based pattern.

resolver, A function tied to a route that pre fetches data before the route is activated, so the component for that route can render with data already available instead of showing a loading state after activation.

route level providers, Dependency injection providers scoped to a specific route (and its children), rather than to the whole application or to a single component, useful for services that should only exist while a particular section of the app is active.

UrlTree, Angular's internal representation of a parsed URL/route, used as the return value from a guard (or from a redirect) to tell the router "navigate here instead," and produced via the router's URL parsing API.

Forms.

@angular/forms/signals, The entry point (within the package) that exposes Signal Forms, the newer, signal based forms API, stable as of Angular v22.

compatForm, An Angular v22 addition that bridges Signal Forms and Reactive Forms, allowing the two systems to interoperate.

FieldState, The object describing a single field's current state within a Signal Forms FieldTree, exposing signals such as value, valid, invalid, pending, dirty, touched, disabled, readonly, hidden, submitting, plus name and disabledReasons. Note that valid is only true when there are no errors and no validators still pending, while invalid is true on any error regardless of pending state.

FieldTree, The structure returned by Signal Forms' form function, representing the whole form (and its nested fields) as a tree of field state.

form, The Signal Forms function that takes a data signal (and optionally a schema) and returns a FieldTree representing the form built around that data.

FormField directive / formField, The directive/binding used in a template to connect a form control element to a field in a Signal Forms FieldTree. Note: this API went through renames during development, it was called Control, then briefly Field/, before settling on FormField/, so older tutorials showing or are describing a pre release API that no longer exists.

FormRoot, A Signal Forms directive (Angular v22) representing the root of a form in the template.

provideSignalFormsConfig / NG STATUS CLASSES, Angular v22 additions for configuring Signal Forms' behavior, including support for applying CSS classes based on field status.

reactive forms, The pre existing forms system built around explicit FormControl/FormGroup objects constructed in component code, with the template binding to them. Not deprecated, angular.dev describes reactive forms as remaining a solid choice, particularly for existing applications.

Signal Forms, The newer forms system built on signals rather than RxJS backed control objects, stable as of Angular v22 (it was experimental in v21). Positioned as fitting best in new applications already built around signals.

template driven forms, The forms system where form structure and validation are declared mostly in the template itself (via directives like ngModel), with less explicit form object construction in component code. Not deprecated.

validateStandardSchema, A Signal Forms v22 addition for validating a field or form against a schema, including support for dynamic schemas.

Change detection and rendering.

afterNextRender / afterEveryRender, Lifecycle hooks that run code after Angular has finished rendering, once (afterNextRender) or on every render (afterEveryRender). Part of the replacement for patterns that used to rely on zone.js's "stability" notifications.

ChangeDetectionStrategy.Eager (formerly Default), The change detection mode where a component is checked on every change detection pass regardless of whether its inputs changed, as opposed to OnPush. In Angular v22 this mode was renamed from Default to Eager; Default is now deprecated. It is opt in, OnPush is the default in v22.

ChangeDetectionStrategy.OnPush, The change detection mode where a component is only re checked when one of its inputs changes by reference, a signal it reads changes, or an event originates from within it, rather than being checked on every pass. This is the default in Angular v22 (previously something you opted into explicitly with ).

incremental hydration, A server side rendering feature where, instead of hydrating the entire rendered page's interactivity all at once, parts of the page are hydrated incrementally (e.g. as they're needed), reducing the upfront work on the client. Enabled by default via provideClientHydration in Angular v22.

markForCheck, A method used to manually tell Angular that a component (typically one using OnPush) needs to be checked on the next change detection pass, for cases where a change happened outside the patterns Angular tracks automatically.

onpush zoneless migration schematic, An Angular provided schematic that analyzes existing code and produces a migration plan for moving toward OnPush change detection and a zoneless setup.

provideClientHydration, The function used in application configuration to enable client side hydration of server rendered content, restoring interactivity on top of server rendered HTML instead of re rendering it from scratch.

provideZonelessChangeDetection, A function used in application configuration to explicitly enable zoneless change detection. Only needed on Angular v20 (or to explicitly override a default), zoneless has been the default since v21.

provideZoneChangeDetection, The escape hatch function used to explicitly opt an application back into zone.js based change detection, now that zoneless is the default.

zone.js, The library Angular historically depended on to automatically detect when application state might have changed (by patching async browser APIs) and trigger change detection accordingly. It is no longer included by default as of Angular v21. Whether it still functions at all if manually reintroduced is not confirmed here, only that it is no longer the default.

zoneless change detection, A mode of change detection that does not rely on zone.js patching async APis to know when to check for changes; instead it relies on more explicit signals (like signal changes) to know what to re check. Stable since v20.2 and the default since v21.

Testing and tooling.

@angular/aria, A stable (as of Angular v22) package of headless, unstyled directives implementing accessible WAI ARIA interaction patterns (accordion, combobox, listbox, menu, tabs, toolbar, and others). Official positioning distinguishes it from Material (styled, opinionated components) and the CDK (low level primitives): Aria sits in between as headless accessible patterns with no imposed visual style.

@angular/build:unit test builder, The builder that runs unit tests using the newer application builder toolchain, supporting Vitest as the default runner (with Karma still selectable).

Angular CDK, The Component Dev Kit, a library of low level building blocks (overlays, drag and drop, accessibility helpers, and more) for constructing UI components, without imposing a particular visual style, as distinct from the styled Angular Material components built on top of it.

Angular MCP server, A server (introduced in Angular v21) that exposes information about an Angular project's structure to AI coding assistants over the Model Context Protocol.

application builder (esbuild/Vite), Angular's modern build tooling, using esbuild and Vite rather than Webpack, exposed as. This is the forward path now that Webpack based tooling  is deprecated as of v22.

inputBinding / outputBinding, Angular v22 test authoring helpers that let accept signal based input and output bindings directly at component creation time in tests.

LTS support window (12 + 12 months), Angular's support policy as documented on angular.dev: each major version gets 12 months of active support followed by 12 months of long term support (bug fixes only), for 24 months of support total per major.

TestBed, Angular's core testing utility for configuring a testing module, creating component instances, and driving change detection within tests. Remains the core testing API regardless of which test runner (Vitest or Karma) executes the tests.

Vitest runner, A test runner that is the default choice for as of Angular v22 (Karma remains selectable), run through the builder.

Going deeper.

This dictionary only defines terms, it doesn't explain when to reach for one thing over another, or how these pieces fit together end to end. For that, work through the lessons in order starting with L01, or jump to the lesson that covers the specific area you came here confused about. See./angular/ index.md for the full ladder and./concepts.md for the higher level mental model these terms slot into.
