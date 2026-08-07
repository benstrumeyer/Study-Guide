# L04 — Dependency Injection and the Injector Tree

> **DI is not "how I get my service" — it's the substrate underneath functional guards, functional interceptors, `takeUntilDestroyed()`, and `toSignal()`'s auto-cleanup**: all four exist because Angular ran your function inside an active injector, and none of them work if you call them from the wrong place.

**Tier:** Novice  ·  **Lesson handle:** Build a three-level provider setup (a root-scoped singleton, a route-scoped feature service, and a component-scoped instance), call `inject()` for each from a place where it's legal and a place where it isn't, and write down — for each failure — exactly which injector was missing and why.

---

## Intuition

Picture a building with a mailroom in the basement, a supply closet on the third floor, and a personal drawer in every office. When you need paper, you don't march straight to the basement every time — you check your own drawer first. Empty? Check the floor's supply closet. Still nothing? Now you go to the basement mailroom, which has everything, because it's the one place that's guaranteed to be stocked for the whole building.

That's dependency injection in Angular, and the building's floor plan is the **injector tree**. Every request for "give me a `Thing`" walks the same path: check the nearest injector, and if it doesn't have what you asked for, walk up to its parent, and keep walking up until either something answers or you run out of building. If you run out of building, you don't get a shrug — you get a loud, specific error telling you nobody, at any level, knows how to make that thing.

Now here's the part that trips people up coming from other frameworks: in Angular, the injector isn't just a lookup table you consult on purpose. It's *ambient*. When Angular constructs a component, runs a route guard, or fires an HTTP interceptor, it does so **inside** a specific injector — the way a phone call happens inside a specific building, on a specific floor, even if you never think about the floor. `inject()` is how you reach into whatever injector is "current" at that moment and ask it for something. That's why a functional guard can call `inject(AuthService)` with no constructor, no class, nothing — Angular already put it inside a live injector before running it. Take it out of that injector's reach — call it later, in a `setTimeout`, after the framework has moved on — and `inject()` has nothing to reach into. It throws.

This lesson is about drawing that building's floor plan precisely: which injector answers which request, what determines how long each floor's supplies last, and how to use `inject()` on purpose instead of by accident.

---

## What's actually happening

### The two chains: element injectors and environment injectors

Angular actually has two injector trees layered on top of each other, and conflating them is the single most common source of confusion.

The **element injector hierarchy** mirrors your component tree. Every component (and technically every DOM element that carries directives) can have its own element injector, populated by whatever it lists in its component-level `providers` array. A parent component's element injector is visible to its children's element injectors — a child that asks for something its own element injector doesn't have will check its parent component's element injector next, and so on up the component tree.

The **environment injector hierarchy** is separate and coarser-grained. This is the chain of `providedIn: 'root'` singletons, plus whatever a lazy-loaded route's own configuration contributes, plus the application's root providers (the ones registered when the app is bootstrapped, e.g. via `provideRouter(...)`, `provideHttpClient(...)`, and friends). Environment injectors don't mirror the component tree at all — they mirror how the *application* is structured: the whole app, and any lazily-loaded route boundary nested inside it.

When something asks for a dependency, Angular searches the element injector chain first (nearest component outward), and only once that chain is exhausted does it fall through to the environment injector chain (route-level environment injector, if one applies, then the root environment injector). If nothing anywhere provides the thing being asked for, you get a **`NullInjectorError`** — the framework's way of saying "I walked the entire building and nobody stocks this."

### Walking the resolution order, concretely

Say a component asks for `inject(SomeService)`. Here's the walk, with the lifetime that comes attached to each stop:

1. **This component's own element injector**, if the component lists `SomeService` in its own `providers` array. Lifetime: exactly as long as this component instance exists. Destroy the component (navigate away, `*ngIf` it out, whatever removes it from the tree) and this instance of `SomeService` is gone. A sibling component gets its own separate instance.
2. **Ancestor component element injectors**, walking up the component tree, if some parent listed `SomeService` in its `providers`. Lifetime: as long as that ancestor lives. Every descendant that resolves here shares the *same* instance, for as long as the ancestor stays mounted.
3. **The nearest environment injector** — for a component rendered inside a lazily-loaded route, this is that route's environment injector, if the route configuration provided `SomeService` there. Lifetime: as long as that lazy-loaded route boundary stays loaded. Angular doesn't guarantee a lazy feature's environment injector gets torn down the instant you navigate away from it in every version — treat "tied to the route boundary" as the mental model, not a guarantee about exact teardown timing.
4. **The root environment injector** — where `providedIn: 'root'` services live. Lifetime: the entire application, from bootstrap to page unload. One instance, shared everywhere, for the life of the app.
5. **Nothing answers.** `NullInjectorError: No provider for SomeService!` — and this is a real, actionable message: it means walk back through steps 1-4 and add a provider at whichever level should own this thing.

The load-bearing idea: **where you provide something determines who shares an instance and how long that instance lives.** That's not a side detail — it's the entire design decision you're making every time you write a `providers` array.

```mermaid
flowchart TD
    Start(["inject(SomeService) called"]) --> A{"Provided in this<br/>component's element injector?"}
    A -->|yes| A1["Resolved here<br/>Lifetime: this component instance"]
    A -->|no| B{"Provided in an<br/>ancestor component's<br/>element injector?"}
    B -->|yes| B1["Resolved here<br/>Lifetime: that ancestor's lifetime,<br/>shared by all its descendants"]
    B -->|no| C{"Provided in the current<br/>route's environment injector?<br/>(lazy-loaded feature)"}
    C -->|yes| C1["Resolved here<br/>Lifetime: tied to the<br/>lazy route boundary"]
    C -->|no| D{"Provided in the root<br/>environment injector?<br/>(providedIn: 'root')"}
    D -->|yes| D1["Resolved here<br/>Lifetime: the whole application"]
    D -->|no| E["NullInjectorError:<br/>No provider for SomeService"]

    style A1 fill:#dff0d8
    style B1 fill:#dff0d8
    style C1 fill:#dff0d8
    style D1 fill:#dff0d8
    style E fill:#f2dede
```

### `providedIn: 'root'` — the tree-shakable singleton

The most common way to register a service is `@Injectable({ providedIn: 'root' })`. This does two things at once, and it's worth separating them because they're easy to conflate:

- It makes the service a **singleton for the whole application** — one instance, created lazily the first time something injects it, living in the root environment injector.
- It makes the service **tree-shakable**. Because the provider is declared on the service itself, rather than listed in some central `providers` array, a bundler can see "nothing in this app ever injects `SomeUnusedService`" and delete it entirely from the shipped bundle. A service registered the old way — added to an array somewhere central — can't be proven unused by static analysis the same way, so it tends to survive tree-shaking whether it's used or not.

That combination — app-wide singleton, and gone from the bundle if nobody asks for it — is why `providedIn: 'root'` is the default recommendation for most services: you get the convenience of a global singleton without paying for services you don't use.

Angular 22 adds a **`@Service()` decorator** as an ergonomic equivalent for the root-singleton case — a shorter way to say "this class is a tree-shakable, root-provided singleton" without spelling out `@Injectable({ providedIn: 'root' })`. Only that root-provider use is confirmed here; whether `@Service()` covers non-root scopes with the same flexibility as `@Injectable`'s full options is not settled, so don't reach for it assuming full parity — for anything other than "singleton for the whole app," `@Injectable` with an explicit provider configuration is the safe default until you've confirmed otherwise.

### Injection context — what it is, and its boundaries

`inject()` doesn't take an injector as an argument. It relies on Angular having set an **active injector** for the duration of some operation — constructing a component, running a functional guard, running a functional interceptor, evaluating a field initializer during construction — and looks it up implicitly. That window is called the **injection context**.

This is exactly why a chain of features that look unrelated actually share one mechanism:

- A **functional guard** (`CanActivateFn`) can call `inject(AuthService)` with no class or constructor at all, because the router invokes guard functions inside an injection context tied to that navigation.
- A **functional interceptor** can call `inject(HttpClient)` or `inject(AuthTokenService)` for the same reason — `provideHttpClient(withInterceptors([...]))` runs each interceptor function inside an injection context.
- **`takeUntilDestroyed()`** doesn't need you to hand it a `DestroyRef` if you call it during construction, because it can call `inject(DestroyRef)` itself, inside the injection context that's active while your component/service is being constructed — that's the whole trick that lets it auto-unsubscribe when the component or service is destroyed, without you writing `ngOnDestroy` by hand.
- **`toSignal()`** works the same way: called during construction, it can `inject(DestroyRef)` to register its own cleanup, which is why it can promise "unsubscribes automatically" without asking you to manage the subscription's lifetime yourself.

The boundary is simple to state and easy to trip over: **injection context exists only during specific synchronous windows** — while a class is being constructed, while a field initializer runs, inside a function Angular explicitly invokes with one set up (guards, interceptors, some lifecycle-adjacent callbacks). The moment you cross an asynchronous boundary — a `.then()`, a `setTimeout`, an event listener callback fired later, a `Promise` continuation — you are outside that window unless something re-establishes it for you. Call `inject()` from inside a `setTimeout` callback and you'll get an error telling you `inject()` was called outside an injection context, even though the surrounding function looked like ordinary component code.

```mermaid
sequenceDiagram
    participant Router
    participant Injector as Active injector for this navigation
    participant Guard as canActivateFn
    participant Service as AuthService (root singleton)

    Note over Router: User navigates to a protected route
    Router->>Injector: Set up injection context for this navigation
    Router->>Guard: Invoke guard function inside that context
    Guard->>Injector: inject(AuthService)
    Injector->>Injector: Walk chain, resolve from root environment injector
    Injector-->>Guard: Return the singleton instance
    Guard->>Service: isLoggedIn()
    Service-->>Guard: true or false
    Guard-->>Router: Return true, false, or a UrlTree
    Router->>Injector: Injection context for this navigation ends
    Note over Injector: If the guard had deferred inject()<br/>into a .then() callback here,<br/>it would run outside this context and throw
```


### `InjectionToken` — for the things that aren't classes

`@Injectable` and constructor-parameter-type injection work because Angular can use the **class itself** as the lookup key — `inject(AuthService)` works because `AuthService` the class is a unique, identifiable thing to search for.

That trick breaks down the moment what you want to inject isn't a class: a plain configuration object, a primitive string or number (an API base URL, a feature flag), or an interface (interfaces don't exist at runtime in compiled JavaScript, so there's nothing to look a provider up by). For all of these, Angular gives you **`InjectionToken`**: you create a unique token value, provide something against that token, and inject using the token instead of a type.

```ts
export const API_BASE_URL = new InjectionToken<string>('API_BASE_URL');

// registered somewhere with a value:
// { provide: API_BASE_URL, useValue: 'https://api.example.com' }

// consumed:
const baseUrl = inject(API_BASE_URL);
```

The token is the identity; the type parameter is just there for editor/compiler type-checking of what comes back. Reach for `InjectionToken` any time you catch yourself wanting to inject something that isn't a class — configuration values are the most common case.

### Choosing a provider scope

Every time you decide where to put a provider, you're really answering one question: **who should share this instance, and for how long should it live?**

- **App-wide singleton** — one shared instance for the entire app's lifetime. Use `providedIn: 'root'` (or `@Service()` for the ergonomic root-singleton case). Right for things like an auth session, an HTTP client wrapper, a logging service — anything where having two different instances disagreeing with each other would itself be a bug.
- **Per-routed-feature instance** — one shared instance for everyone inside a given lazy-loaded section of the app, torn down (or at least logically scoped) when you leave that section. Provide it at the route level. Right for state that's genuinely specific to one feature area and shouldn't leak into or persist for unrelated parts of the app — a shopping-cart-in-progress service scoped to a checkout flow, for instance.
- **Per-component instance** — a fresh instance every time the component is created, shared only by that component and its descendants, gone when the component is destroyed. Provide it in the component's own `providers` array. Right for state that's local to one usage of a component and would be actively wrong to share — think a form-wizard-step service where every open instance of the wizard needs its own independent state.

```mermaid
flowchart TD
    Q1{"Should every part of<br/>the app share one instance,<br/>for the app's whole lifetime?"}
    Q1 -->|yes| R1["App-wide singleton<br/>providedIn: 'root' (or @Service())"]
    Q1 -->|no| Q2{"Should it be shared by<br/>everything inside one<br/>lazy-loaded feature area,<br/>and reset outside it?"}
    Q2 -->|yes| R2["Per-routed-feature instance<br/>provide at the route level"]
    Q2 -->|no| Q3{"Does every instance of a<br/>component need its own<br/>independent copy?"}
    Q3 -->|yes| R3["Per-component instance<br/>provide in the component's<br/>own providers array"]
    Q3 -->|no| R4["Reconsider: you may not<br/>need a service here at all"]

    style R1 fill:#dff0d8
    style R2 fill:#d9edf7
    style R3 fill:#fcf8e3
```

### `injectAsync()` — lazily code-split services (v22)

Angular 22 adds **`injectAsync()`** for the case where you want a service's own code to be part of a lazy-loaded chunk, rather than pulled into whatever bundle first happens to import it. It's explicitly for services that are **auto-provided** — the note in the grounding for this lesson is specific: it requires the service to be provided via `providedIn: 'root'` or `@Service()`. That's a real constraint, not incidental: `injectAsync()` needs Angular to already know, from the class's own metadata, how to construct and register the service without you separately wiring it into a `providers` array somewhere — which is exactly what `providedIn: 'root'` and `@Service()` give you and an ordinary manually-registered provider doesn't.

Treat this as a targeted tool for a specific bundle-splitting problem — a heavy service you want out of the main chunk — not a replacement for `inject()` in the general case. Ordinary services, injected synchronously with `inject()`, remain the default.

---

## The workflow (copy this)

Use this any time you're deciding where a new service should live, or debugging a `NullInjectorError` / an "outside injection context" error.

**1. Name what you're building and ask: who needs to share an instance of it?**
Everyone in the whole app? One feature area? One component and its children? Write down the answer before writing any code — this answer *is* the scope decision.

**2. Pick the provider location that matches that answer.**
App-wide → `providedIn: 'root'` (or `@Service()`). Feature-wide → route-level provider. Component-and-descendants → the component's own `providers` array.

**3. If you hit `NullInjectorError`, walk the chain by hand.**
Start at the component that called `inject()`. Ask: is it provided here? In a parent component? At this route's environment injector? At root? Find the first "no" — that's where you're missing a provider, or where you provided it too narrowly for who's actually asking.

**4. If you hit "`inject()` called outside an injection context," find the async boundary.**
Look for the nearest `.then()`, `setTimeout`, subscription callback, or event handler between where you wanted to call `inject()` and the last point you know you were inside one (construction, a guard function body, an interceptor function body). Move the `inject()` call to before that boundary — call it during construction and store the result, rather than calling it lazily inside the callback.

**5. If you're writing a functional guard or interceptor, confirm you're calling `inject()` in the function body, not deferred.**
The function itself runs inside an injection context. Anything you schedule *from* that function to run later (a `.subscribe()` callback, a `setTimeout`) does not inherit that context automatically.

**6. If you're injecting something that isn't a class, reach for `InjectionToken` instead of trying to inject an interface or a primitive directly.**

---

## Produce the artifact

The lesson handle for L04 is: **build a three-level provider setup — a root-scoped singleton, a route-scoped feature service, and a component-scoped instance — call `inject()` for each from a legal place and an illegal place, and write down for each failure exactly which injector was missing and why.**

### Step 1 — the root-scoped singleton

```ts
@Injectable({ providedIn: 'root' })
export class SessionService {
  private readonly loggedInUserId = signal<string | null>(null);
  currentUser = this.loggedInUserId.asReadonly();
}
```

Anything, anywhere in the app, that calls `inject(SessionService)` gets the same instance. Confirm this by injecting it from two unrelated components and checking they see the same value after one of them mutates it.

### Step 2 — the route-scoped feature service

Provide a service at a specific route's configuration, rather than at root, so it's shared only among components that render under that route:

```ts
export class CheckoutFlowState {
  step = signal(1);
}

// in the route config for the checkout feature:
// { path: 'checkout', providers: [CheckoutFlowState], loadChildren: () => import('./checkout.routes') }
```

Every component rendered under `/checkout` and its children shares the same `CheckoutFlowState`. A component rendered elsewhere in the app that also calls `inject(CheckoutFlowState)` will fail with `NullInjectorError` — it's outside that route's environment injector and there's no root registration to fall back to. That failure is expected and correct: write down, in your artifact, that this is the injector chain refusing to hand out an instance to something that shouldn't share it.

### Step 3 — the component-scoped instance

```ts
@Component({
  selector: 'app-wizard-step',
  providers: [WizardStepState],
  // ...
})
export class WizardStepComponent {
  state = inject(WizardStepState);
}
```

Render two `<app-wizard-step>` elements side by side and confirm — by mutating one's state and checking the other is unaffected — that each got its own instance. This is the element injector hierarchy at work: each component instance creates its own child injector for anything in its `providers` array.

### Step 4 — one legal `inject()` call and one illegal one

Legal: call `inject(SessionService)` as a field initializer, or inside a functional guard's function body.

```ts
export const requireSessionGuard: CanActivateFn = () => {
  const session = inject(SessionService);
  return session.currentUser() !== null;
};
```

Illegal: defer the same call into an async callback.

```ts
export const brokenGuard: CanActivateFn = () => {
  return new Promise<boolean>((resolve) => {
    setTimeout(() => {
      const session = inject(SessionService); // throws: outside injection context
      resolve(session.currentUser() !== null);
    }, 0);
  });
};
```

### Step 5 — write the artifact

For each of the four scenarios above (root singleton success, cross-route-boundary failure, per-component isolation, injection-context failure), write one sentence: which injector answered (or which one should have and didn't), and what its lifetime is. That set of four sentences is the deliverable — it's proof you can trace the resolution walk by hand instead of just trusting that DI "figures it out."

---

## Pitfalls

**1. Assuming `providedIn: 'root'` and "provided in the root `NgModule`'s `providers` array" are the same thing.**
They both end up giving you an application-wide singleton, but only `providedIn: 'root'` gives you tree-shakability. A service registered the older way, in an array, can't be proven unused by static analysis in the same way and tends to ship even if nothing injects it.

*Fix:* default to `providedIn: 'root'` for app-wide services unless you have a specific reason to register the provider elsewhere.

**2. Providing a service at the component level "just to be safe."**
Every component instance gets its own copy, which silently breaks any assumption that state is shared. A common bug shape: two sibling components both display "the current user," one provides `SessionService` locally by accident (maybe copy-pasted from a component that legitimately needed component scope), and now they show different values because they're not looking at the same instance.

*Fix:* only add a service to a component's own `providers` array when you specifically want a fresh instance per component. If you're not sure, that's a sign you want the app-wide or route-scoped version instead.

**3. Calling `inject()` inside a callback and being confused by the error.**
The error message — "`inject()` must be called from an injection context" — is precise, but it's easy to misread the *cause* as "I'm not in a component" when the real cause is "I crossed an async boundary." You can be squarely inside a component's constructor and still get this error if you call `inject()` from inside a `.then()` chained off something you kicked off during construction.

*Fix:* call `inject()` synchronously, early, and store the result in a variable or field. Never call `inject()` lazily "when you need it" inside a callback.

**4. Treating `@Service()` as a drop-in replacement for every `@Injectable` use.**
Only the root-provider use of `@Service()` is confirmed here. If you need anything beyond "tree-shakable app-wide singleton" — a specific factory function, a specific token to provide against, non-root scoping — don't assume `@Service()` supports it just because it looks like a shorthand for `@Injectable`.

*Fix:* use `@Service()` for the plain root-singleton case; fall back to `@Injectable` with an explicit provider configuration for anything more specific, until you've confirmed `@Service()` covers it.

**5. Forgetting that route-level providers aren't guaranteed to tear down instantly on navigation.**
It's tempting to treat a route-scoped service as "definitely destroyed the moment the user navigates away," the way a component-scoped service is destroyed when the component unmounts. Treat "tied to the route boundary" as the right mental model for *scope* (who shares it) without assuming precise teardown timing is identical to component destruction.

*Fix:* if a route-scoped service holds something that must be cleaned up promptly (a subscription, a timer, an open connection), don't rely on injector teardown alone — clean it up explicitly, the same way you would in a component's own lifecycle hook.

**6. Confusing "the function that ran inside an injection context" with "everything that function schedules."**
A functional guard's body is inside an injection context. A `.subscribe()` callback fired later, in response to an HTTP response coming back, is not automatically inside that same context, because time has passed and the framework's bookkeeping for that navigation may have already moved on.

*Fix:* call `inject()` at the top of the guard/interceptor function, before any asynchronous work starts, and close over the result.

---

## Terms used

- **Injector** — the object responsible for looking up and constructing dependencies. Angular maintains many of them, arranged in a tree.
- **Injector tree** — the overall hierarchical structure of injectors that Angular walks when resolving a dependency.
- **Element injector** — an injector tied to a component (or directive-bearing element), populated by that component's own `providers` array. Chains through the component tree, parent to child.
- **Environment injector** — a coarser-grained injector tied to the application's structure rather than the component tree: the root environment injector (app-wide) and, for lazily-loaded routes, a route-level environment injector.
- **`providedIn: 'root'`** — a provider configuration on `@Injectable` that registers a service as an app-wide, tree-shakable singleton in the root environment injector.
- **Tree-shakable** — capable of being removed entirely from the shipped bundle by a bundler, if static analysis can prove nothing ever uses it.
- **`@Service()`** — a v22 decorator that provides an ergonomic shorthand for the root-provider, tree-shakable-singleton case. Only that root use is confirmed; do not assume it has full parity with every `@Injectable` option.
- **`inject()`** — the function used to request a dependency from whatever injector is active at the moment it's called. Must be called from within an injection context.
- **Injection context** — the window during which `inject()` is legal: while a class is being constructed, while a field initializer runs, or inside a function Angular explicitly invokes with a context already set up (a functional guard, a functional interceptor). Does not automatically persist across asynchronous boundaries.
- **`NullInjectorError`** — the error Angular throws when a dependency is requested and no injector anywhere in the chain, up to and including root, has a provider for it.
- **`InjectionToken`** — a unique token used as the lookup key for injecting something that isn't a class: configuration values, primitives, or interfaces that don't exist at runtime.
- **Functional guard (`CanActivateFn`)** — a plain function, run by the router inside an injection context tied to the current navigation, that can call `inject()` to reach services and returns `true`, `false`, or a `UrlTree` to redirect.
- **Functional interceptor** — a plain function registered via `provideHttpClient(withInterceptors([...]))`, run inside an injection context for each outgoing HTTP request, that can call `inject()` to reach services like an auth token provider.
- **`takeUntilDestroyed()`** — an RxJS-interop operator that, when called during construction, uses `inject(DestroyRef)` internally to automatically unsubscribe when the enclosing component or service is destroyed.
- **`toSignal()`** — converts an Observable to a signal; when called during construction it registers its own cleanup via the active injection context, so the underlying subscription is torn down automatically.
- **`injectAsync()`** — a v22 function for lazily code-split services; requires the service be auto-provided via `providedIn: 'root'` or `@Service()`.
- **Provider scope** — the decision of which injector a dependency is registered on, which determines both who shares the resulting instance and how long that instance lives.

---

## Going deeper

### Before moving to L05

Do the full three-level exercise from "Produce the artifact" in a real (even throwaway) Angular project, not just on paper. Trigger the `NullInjectorError` on purpose by injecting the route-scoped service from a component outside that route, and read the actual error message Angular gives you — get used to what it looks like so you recognize it instantly later. Then trigger the "outside injection context" error on purpose too, with the `setTimeout` example above, and read that message as well. Recognizing these two errors on sight, and immediately knowing which of the workflow's diagnostic steps to reach for, is most of what separates "DI is confusing" from "DI is a tool I use on purpose."

### Bridging to L05

Everything in this lesson has been about *reaching* a dependency once you know its scope. But a huge fraction of real services aren't just plain objects sitting in an injector — they're wrappers around asynchronous, push-based data: HTTP responses, WebSocket messages, timers, user input streams. Angular's ambient idiom for that kind of data has, for most of its history, been RxJS: Observables, operators, subscriptions. L05 picks up where this lesson leaves off — you now know how to get a service via `inject()` and how its lifetime is scoped; next you'll learn the reactive vocabulary those services typically speak in, and how to bridge that vocabulary into the signal-based world from L03 without leaking subscriptions, using exactly the `DestroyRef`-powered auto-cleanup mechanism this lesson just explained the "why" of.
