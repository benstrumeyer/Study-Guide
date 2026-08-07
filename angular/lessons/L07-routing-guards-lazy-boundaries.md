# Routing, Guards, and Lazy Boundaries

> Treat a route as both a URL boundary and an injector boundary: provideRouter, lazy loading, functional guards returning UrlTree, resolvers, route-scoped providers.

**Tier:** Intermediate
**Lesson handle:** L07-routing-guards-lazy-boundaries

## Intuition

Think about a building with a front desk and a set of departments. Most people picture routing as just the front desk: you say a word ("billing"), someone points you down a hallway, and you walk there. That's the URL part of routing, and it's the part everyone learns first.

But a route in Angular is doing a second job at the same time, and it's the job that trips people up later: every route is also a *department*, with its own supply closet. When you walk into the billing department, you don't get handed supplies from the mailroom's closet — billing has its own stapler, its own printer, its own binder of forms, and when you leave billing, those things stay behind. That's what a route's `providers` array does. It doesn't just decide what template renders — it decides what services exist, who can see them, and when they get thrown away.

Guards and resolvers are the front desk's two very different jobs, and conflating them is like asking the security guard to also fill out your paperwork before you're allowed in. Security's job is binary: are you allowed past this door, yes or no, and if no, where do you go instead? Paperwork's job is preparatory: gather the folder you'll need once you're inside, so you're not standing there empty-handed. Angular gives you two separate mechanisms — guards and resolvers — precisely because "can you enter" and "what do you need once you're in" are different questions with different failure modes, and the framework wants you to answer them in different places.

Lazy loading, meanwhile, is the building deciding not to build the west wing until someone actually asks to go there. The blueprint exists (`loadChildren`), but the concrete isn't poured, the walls aren't up, and no services are running in that wing, until a navigation actually targets it. That's not just a bundle-size trick — it's the same idea as the injector boundary: an unvisited lazy route isn't just "code not downloaded yet," it's "an injector subtree that doesn't exist yet."

## What's actually happening

### Configuring the router

Angular's router is provided the same way everything else in a standalone application is provided: as a function you hand to your application bootstrap, alongside other feature providers. `provideRouter([...])` takes an array of route definitions and, optionally, a set of router *features* (functions like the ones for guards, preloading strategies, and the experimental features covered below) that configure router-wide behavior. This is consistent with the rest of the standalone-provider story — routing isn't special-cased magic, it's a provider function like any other, which is also why route-level `providers` composing into the injector tree (below) feels natural rather than bolted-on.

A route definition is a plain object: a `path`, and then either a `component` (or `loadComponent` for lazy loading) to render, or `children`/`loadChildren` to nest further routes underneath it.

### Lazy loading: `loadComponent` and `loadChildren`

Two mechanisms, same idea — defer fetching and evaluating code until the route is actually visited:

- **`loadComponent`** lazily loads a single standalone component for one route:

```ts
{
  path: 'billing',
  loadComponent: () => import('./billing/billing.component').then(m => m.BillingComponent)
}
```

- **`loadChildren`** lazily loads an entire sub-tree of routes — a feature area with its own nested paths:

```ts
{
  path: 'billing',
  loadChildren: () => import('./billing/billing.routes')
}
```

Notice the difference in shape from `loadComponent`: there's no `.then(m => m.something)` on that `loadChildren` example. That's not an oversight — it's a documented shorthand. When the imported module's *default export* is the routes array, the router accepts the dynamic `import()` promise directly, because a promise that resolves to a module whose default export is the thing you want is exactly what the router needs; it unwraps the default export for you. Contrast that with the `loadComponent` example above, where you *do* need `.then(m => m.BillingComponent)`, because `BillingComponent` is a *named* export, not the default — the router has no way to guess which named export you meant, so you tell it explicitly. So the pattern is: default export of a routes array → point the arrow function straight at `import()`; anything else (a named export, or picking one class out of a module with several) → chain `.then()` to pull out exactly what you need.

The practical effect is that until a user actually navigates to `/billing`, none of that feature's JavaScript has been downloaded, parsed, or executed. The router fetches the chunk, waits for it, then instantiates whatever it finds — component or child routes — and continues the navigation.

### Functional guards: the exact shape

A guard answers one question: is this navigation allowed to proceed? The modern form is a plain function, not a class, and it's typed as:

```
CanActivateFn = (route: ActivatedRouteSnapshot, state: RouterStateSnapshot) => MaybeAsync<GuardResult>
```

Breaking that down:

- **`route: ActivatedRouteSnapshot`** — a snapshot of the route being activated: its params, its data, its matched path segments.
- **`state: RouterStateSnapshot`** — a snapshot of the *entire* router state this navigation would produce if it succeeds, including the URL.
- **`MaybeAsync<GuardResult>`** — the return value can be synchronous or asynchronous (a `Promise` or `Observable` resolving to the same set of possibilities), and `GuardResult` is one of: `true` (proceed), `false` (cancel the navigation, staying put), or a `UrlTree` (cancel this navigation and redirect to a different one).

Because it's a function, it uses `inject()` internally to reach services rather than receiving them through a constructor — which is the same functional-DI pattern that shows up in interceptors and resolvers. A minimal guard:

```ts
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) {
    return true;
  }
  return router.parseUrl('/login');
};
```

That last line is the detail worth sitting with.

### Why `UrlTree` beats `router.navigate()`

It would also "work" to write:

```ts
// don't do this
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (!auth.isLoggedIn()) {
    router.navigate(['/login']); // side effect, fired from inside the guard
    return false;
  }
  return true;
};
```

This looks equivalent, and it will often *appear* to work in casual testing. But it's structurally different, and the difference matters under load. `return false` tells the router "cancel this navigation, and do nothing else — stay on the current URL." Then, separately, on your own initiative, you kick off a *second, independent navigation* to `/login` via `router.navigate()`. The router doesn't know these two things are related. It just sees: navigation A got cancelled, and — coincidentally, moments later — navigation B was requested by something.

That gap between "A got cancelled" and "B got requested" is where races live. If the router is mid-cancellation, or another guard on the same route is also making a decision, or a second navigation was already in flight from something else in the app, you can end up with the login redirect losing, winning against something it shouldn't, or firing twice. You've turned a routing decision into an imperative side effect that has to compete with the rest of the app's timing.

Returning a `UrlTree` avoids this entirely, because it doesn't route around the navigation lifecycle — it *is* the navigation lifecycle. When a guard returns a `UrlTree`, the router treats it as: "cancel the navigation you asked for, and substitute this one instead," as a single atomic decision inside the same navigation transaction. There's no window where the app is in an ambiguous state between "old navigation cancelled" and "new navigation started." `router.parseUrl('/login')` is how you build that `UrlTree` — it turns a URL string into the structured object the router needs, without actually triggering a navigation the way `navigate()` does. You're handing the router a *destination*, not commanding an *action*.

The general lesson under this is one that shows up elsewhere in Angular too (you'll see it again with resolvers, and with signals versus manual subscription management): prefer returning a description of what should happen to the framework's own control flow, over reaching out and imperatively causing a side effect yourself. The framework can reason about, sequence, and cancel things you return to it. It can't reason about things you just went and did.

Here's the full sequence, end to end, for a navigation that gets redirected by a guard versus one that proceeds through a lazy chunk load into an activated component:

```mermaid
sequenceDiagram
    participant User
    participant Router
    participant Guard as authGuard
    participant Chunk as Lazy chunk loader
    participant Comp as Route component

    User->>Router: navigate to /billing
    Router->>Guard: evaluate CanActivateFn(route, state)
    alt not logged in
        Guard-->>Router: return UrlTree "/login"
        Router->>Router: substitute navigation target
        Router->>Chunk: load login chunk
        Chunk-->>Router: LoginComponent ready
        Router->>Comp: activate LoginComponent
        Comp-->>User: render login screen
    else logged in
        Guard-->>Router: return true
        Router->>Chunk: dynamic import billing.routes
        Chunk-->>Router: routes + providers resolved
        Router->>Router: create route-scoped injector
        Router->>Comp: activate BillingDashboardComponent
        Comp-->>User: render billing screen
    end
```

Notice the redirect branch never calls a second, independent `navigate()` — the `UrlTree` becomes the target of the *same* navigation transaction, which is exactly the race-avoidance property argued for below.

### Guards vs. resolvers — don't conflate them

A **guard** (`CanActivateFn`, and its relatives for deactivation, matching, and child activation) answers a yes/no/redirect question about whether navigation may proceed. It runs *before* the route is entered and can stop entry outright.

A **resolver** answers a different question: given that we *are* going to enter this route, what data does the component need before it renders, so it doesn't render first and then flicker/spinner its way to real content? A resolver fetches data and makes it available (commonly through route data) ahead of activation.

The failure mode of conflating them is concrete: say you write a "guard" that checks whether a resource exists by actually fetching it, then returns `true` if the fetch succeeds and a `UrlTree` redirect if it 404s. That's tempting because it "protects" the route. But now your authorization logic is coupled to your data-fetching logic, and you've lost the separate lifecycle each mechanism gives you: if that fetch is slow, the *entire navigation stalls* on a yes/no decision, when what you actually wanted was "let the user in, and separately, load their data" (or, if the fetch failing really is disqualifying, that's a legitimate reason to gate on it — but that's a *design choice*, not something you back into because you only reached for one of the two tools). The reverse failure is just as real: a "resolver" that silently returns nothing and lets a component render half-empty because the underlying fetch failed for a permissions reason that should have been a guard's `false`/`UrlTree` in the first place.

The clean split: guard asks "is this navigation allowed at all," resolver asks "what do I fetch on the way in." If your check has a *redirect destination* baked into its failure case, it's a guard. If your check has *data* as its success value, it's a resolver.

```mermaid
flowchart TD
    A["New check needed on a route"] --> B{"Does failure mean<br/>'deny entry, go elsewhere'?"}
    B -- yes --> C["This is authorization"]
    C --> D["Write a CanActivateFn<br/>return true / false / UrlTree"]
    B -- no --> E{"Does the component need<br/>data before it first renders?"}
    E -- yes --> F["This is pre-loading"]
    F --> G["Write a resolver<br/>attach via route 'resolve'"]
    E -- no --> H{"Is it neither -<br/>just component-local setup?"}
    H -- yes --> I["Do it in the component itself<br/>constructor, inject(), or an effect -<br/>not the router config"]
    H -- unsure --> J["Ask: if this fails, do I redirect<br/>or do I show a fallback value?<br/>Redirect = guard. Fallback value = resolver."]
```

The route tree below grounds the injector-boundary discussion in a concrete shape:

```mermaid
flowchart TD
    Root["Root route tree<br/>(provideRouter)"] --> Login["/login<br/>loadComponent (eager chunk)"]
    Root --> Billing["/billing<br/>loadChildren -> billing.routes<br/>providers: [BillingCacheService]"]
    Billing -.->|"lazy boundary -<br/>chunk fetched on first visit"| BillingRoot["billing.routes default export"]
    BillingRoot --> BillingDash["'' (dashboard)<br/>loadComponent, resolve: summary"]
    BillingRoot --> BillingInvoice["invoice/:id<br/>loadComponent"]

    subgraph RootInjector["Root injector - app lifetime"]
        AuthService
        Router
    end

    subgraph BillingInjector["Route-scoped injector - lives with /billing subtree"]
        BillingCacheService
    end

    Billing -. "creates on entry,<br/>destroys on exit" .-> BillingInjector
    BillingDash -. "resolves via child injector,<br/>falls back to root for AuthService" .-> BillingInjector
    BillingInjector -. "parent link" .-> RootInjector

    classDef lazy fill:#fff3cd,stroke:#b08c00,color:#000
    classDef scoped fill:#d4edda,stroke:#2f7a3d,color:#000
    class Billing,BillingRoot,BillingDash,BillingInvoice lazy
    class BillingCacheService,BillingInjector scoped
```

Two things this picture is trying to make unavoidable: first, `BillingCacheService` does not live in the same injector as `AuthService` and `Router` — it lives one level down, in a subtree that gets created and destroyed with navigation. Second, that subtree's own children (`BillingDash`, `BillingInvoice`) can still reach *up* into the root injector for things like `AuthService` — child injectors can always ask their parent, just not the other way around.

### The injector-boundary point

This is the part of routing that's easy to miss because nothing about the syntax announces it: `providers` on a route entry doesn't just make a service *available* to that route's component tree — it creates a genuinely separate branch of the injector hierarchy, scoped to that route (and, for a lazy-loaded route, scoped to that lazily-loaded feature).

```ts
{
  path: 'billing',
  loadChildren: () => import('./billing/billing.routes'),
  providers: [BillingCacheService]
}
```

`BillingCacheService` here doesn't exist anywhere until someone navigates into `/billing`. When they do, the router creates an environment injector for that route, instantiates the service inside it, and every component under `/billing` resolves that injection token from this route-scoped injector rather than the root one. Navigate away from `/billing` entirely (not just to a sibling route within it, but out of the subtree), and that injector — and the service instance living in it, along with whatever state it was holding — is torn down. Navigate back in, and you get a *fresh* instance, not the one you left behind.

This is different from a `providedIn: 'root'` service, which is a single instance for the lifetime of the whole application, created once and never torn down until the app itself shuts down. It's also different from a component-level provider, which lives and dies with one component instance and is invisible to siblings. A route-level provider sits in between: shared across everything under that route, but genuinely scoped — created when you enter the route's subtree, destroyed when you leave it.

Why this matters in practice: it's the mechanism that lets a feature area have its own private cache, its own scoped form state, its own draft-editing service, without that state leaking into the rest of the app or persisting after the user has navigated away and might reasonably expect a clean slate on return. Get this wrong — put something at root that should have been route-scoped — and you get state bleeding across features that shouldn't know about each other. Get it wrong the other way — scope something to a route that actually needed to survive navigation — and you get "why did my data disappear" bugs when the user simply moved to a sibling page and came back.

### v22 router additions

A handful of router capabilities are new as of Angular 22, worth knowing exist even if you don't reach for all of them immediately:

- **`isActive()` now returns a Signal.** Previously checking whether a link or route was currently active required either a method call recomputed on demand or template binding tied to change detection ticks. As a Signal, "is this the active route" becomes something you can read reactively — compose it into a `computed()`, use it directly in a template, and it updates precisely when the active state actually changes, consistent with the signal-first direction the rest of the framework is moving.
- **`withExperimentalPlatformNavigation()`** — a router feature integrating with the browser's newer Navigation API. This is explicitly experimental; the exact behavioral differences from the router's existing history-based navigation aren't something to build load-bearing assumptions on yet.
- **`withExperimentalAutoCleanupInjectors`** — also experimental, in the spirit of the injector-boundary discussion above: automatic cleanup behavior for route injectors. Treat the precise semantics (what triggers cleanup, how it interacts with route reuse) as unconfirmed until you've checked current docs against the version you're running.
- **`destroyDetachedRouteHandle`** — related to route reuse strategies, where a route's component tree can be *detached* (kept alive off-screen, e.g. for tab-like UIs) rather than destroyed on navigation away. This gives a way to actually destroy a handle that was detached, rather than letting it leak.
- **Wildcard routes with trailing segments**, like `'foo/**/bar'` — a `path` pattern where the double-wildcard segment can appear in the middle of a route rather than only trailing at the end, letting a route match an arbitrary-depth segment sandwiched between two fixed segments.

Treat the experimental items in this list as "exists, direction is plausible, exact contract not yet load-bearing" — the kind of thing to reach for in a spike, not something to build a production auth flow around without re-checking current docs first.

## The workflow (copy this)

1. Define your route tree as plain objects, deciding per-branch whether it's eager (`component`) or lazy (`loadComponent` / `loadChildren`).
2. Wire it up once, at the application root, via `provideRouter([...])`.
3. For any route that should only be reachable under a condition, write a `CanActivateFn` — a plain function, not a class — and return `true`, `false`, or a `UrlTree` built from `inject(Router).parseUrl(...)`. Never call `router.navigate()` from inside a guard as a substitute for returning a `UrlTree`.
4. For any route that needs data *before* its component renders, write a resolver, not a guard. Ask yourself: "does failure here have a redirect destination, or a fallback data value?" Redirect destination → guard. Fallback data value → resolver.
5. For any route (typically a lazy-loaded feature) that needs its own scoped services, add a `providers` array to that route entry. Confirm mentally: this service should be created on entry to the subtree and destroyed on exit — if that's not true, it belongs at root or on a component instead.
6. Only reach for the experimental v22 router features (`withExperimentalPlatformNavigation`, `withExperimentalAutoCleanupInjectors`) after checking current documentation for their up-to-date contract — don't design production behavior around an unread experimental feature.

## Produce the artifact

A representative route configuration pulling the pieces above together:

```ts
// app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './auth/auth.guard';

export const routes: Routes = [
  {
    path: 'login',
    loadComponent: () =>
      import('./auth/login.component').then(m => m.LoginComponent)
  },
  {
    path: 'billing',
    canActivate: [authGuard],
    loadChildren: () => import('./billing/billing.routes'),
    providers: [BillingCacheService]
  },
  {
    path: '',
    redirectTo: 'billing',
    pathMatch: 'full'
  }
];
```

```ts
// auth/auth.guard.ts
import { CanActivateFn } from '@angular/router';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) {
    return true;
  }
  return router.parseUrl('/login');
};
```

```ts
// billing/billing.routes.ts
import { Routes } from '@angular/router';
import { billingSummaryResolver } from './billing-summary.resolver';

const routes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./billing-dashboard.component').then(m => m.BillingDashboardComponent),
    resolve: { summary: billingSummaryResolver }
  }
];

export default routes;
```

Notice `billing.routes.ts` exports `routes` as a `default` export — that's exactly what makes the parent's `loadChildren: () => import('./billing/billing.routes')` valid without a `.then()`.

## Pitfalls

- **Calling `router.navigate()` from inside a guard instead of returning a `UrlTree`.** Covered in depth above — the short version is: this creates two independent navigations racing each other instead of one navigation that resolves to a redirect.
- **Putting a data fetch inside a guard because "it's protecting the route."** If the fetch's failure case is "show different data" rather than "deny entry, redirect," it belongs in a resolver, not a guard. Conflating them couples authorization timing to data-fetching timing, and slow data ends up stalling navigation decisions that should have been instant.
- **Forgetting `loadChildren` needs a default export (or a `.then()`).** If your routes file exports the array as a *named* export (`export const routes = [...]` with no `export default`), then `() => import('./x.routes')` alone won't give the router what it needs — you'd need `.then(m => m.routes)`. Decide which export style you're using and match the `loadChildren` call to it; mixing them up produces a route that silently fails to load rather than a clear compile error, depending on tooling.
- **Assuming route-scoped providers survive a navigation elsewhere in the app.** If a service is on a lazy route's `providers`, it is torn down when the user leaves that route's subtree entirely — even if they're still logically "in the app." Don't put state there that needs to survive a trip to a sibling feature and back; that belongs at root, or needs an explicit persistence strategy.
- **Assuming `providedIn: 'root'` and route-level `providers` are interchangeable "ways to make a service available."** They have different lifetimes. Root services are a single instance for the app's whole life. Route-scoped services are created and destroyed with the route subtree. Picking the wrong one either leaks state across features it shouldn't, or loses state a feature actually needed to keep.
- **Treating the v22 experimental router features as stable contracts.** `withExperimentalPlatformNavigation()` and `withExperimentalAutoCleanupInjectors` are explicitly experimental as of this writing — their exact triggering conditions and edge-case behavior aren't something to hard-code assumptions about without checking current docs against the specific version in use.
- **Writing a guard that returns `false` when a redirect was really intended.** `false` just cancels navigation and leaves the user wherever they already were — which might be nowhere useful (e.g., an initial deep link with no prior page). If there's a sensible place to send a rejected user, return a `UrlTree`, not `false`.

## Terms used

- **`provideRouter([...])`** — the standalone-application function that registers the router and its route configuration, alongside optional router *features* that configure things like guards' default behavior or preloading.
- **`loadComponent`** — a route property taking a function returning a dynamic `import()`, used to lazily load a single component for that route.
- **`loadChildren`** — a route property taking a function returning a dynamic `import()`, used to lazily load a nested sub-tree of routes; accepts the bare `import()` promise directly when the imported module's default export is the routes array.
- **`CanActivateFn`** — the functional guard type: `(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) => MaybeAsync<GuardResult>`, deciding whether a navigation may proceed.
- **`ActivatedRouteSnapshot`** — a point-in-time snapshot of the route being activated: its path params, matched segments, and associated data.
- **`RouterStateSnapshot`** — a point-in-time snapshot of the entire router state a navigation would produce if it succeeds, including the resulting URL.
- **`MaybeAsync<GuardResult>`** — a return type meaning "synchronous or asynchronous," where `GuardResult` is `true`, `false`, or a `UrlTree`.
- **`UrlTree`** — a structured, router-native representation of a URL, built via `router.parseUrl(...)`; returning one from a guard makes a redirect part of the same navigation transaction rather than a separate, later-triggered one.
- **Resolver** — a function registered via a route's `resolve` property that fetches data ahead of a route's activation, making it available to the component without an initial empty/loading render.
- **Route-scoped / environment injector** — the branch of the dependency-injection tree created for a route (and everything nested under it) when its `providers` array is non-empty; created on entry to the subtree, destroyed on exit.
- **`isActive()` (Signal)** — as of v22, a router API for checking whether a link/route is currently active, now returning a Signal rather than a plain value, so it composes into reactive contexts like `computed()`.
- **`withExperimentalPlatformNavigation()`** — an experimental v22 router feature integrating with the browser's Navigation API; exact behavior relative to the router's existing navigation handling is not yet something to depend on.
- **`withExperimentalAutoCleanupInjectors`** — an experimental v22 router feature related to automatic cleanup of route-scoped injectors; precise triggering semantics not yet confirmed against current docs.
- **`destroyDetachedRouteHandle`** — a router API for explicitly destroying a route handle that a route-reuse strategy had previously detached (kept alive off-screen) rather than destroyed.
- **Trailing-segment wildcards (`'foo/**/bar'`)** — a v22 route-path pattern allowing a double-wildcard segment to appear between two fixed path segments, rather than only as a final catch-all.

## Going deeper

- Read the guard code you already have in an existing project (or any open-source Angular codebase) and ask, for each one: is this actually authorization, or did data-fetching sneak in? If you find a guard doing both, that's a live example of the conflation this lesson warns about — a good candidate to split into a guard plus a resolver.
- Trace what happens to a route-scoped service's constructor and any `ngOnDestroy`-equivalent cleanup (or, in a signals-first component, an `effect`'s cleanup) across a navigate-away-and-back cycle on a lazy route with `providers`. Confirming with your own eyes that the instance is genuinely different the second time in is worth more than trusting the explanation in this lesson.
- Look at how your router configuration's `providers` arrays interact with services also provided at root — specifically, construct a case where a root-provided service *injects* a route-scoped one (or vice versa) and reason through, before running it, which injector actually resolves the dependency and why. Injector resolution direction (child asking parent, not parent asking child) is a common source of "why can't this service see that one" confusion once route-level providers enter the picture.
- When you're ready to touch the v22 experimental router features for real, check the current official router API reference for the version you're actually running before writing anything you intend to keep — "experimental" is a signal that behavior may still be moving.
