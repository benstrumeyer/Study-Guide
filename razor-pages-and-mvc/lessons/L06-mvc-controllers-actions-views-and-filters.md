# MVC: Controllers, Actions, Views, and Filters

> The controller/action/view shape, routing and view discovery, areas, the filter pipeline, and the honest comparison: same framework, same primitives, freely mixable — the choice is code organization.

**Tier:** Intermediate
**Lesson handle:** L06-mvc-controllers-actions-views-and-filters

## Intuition

Picture two ways of running a small restaurant kitchen. In the first, every station is its own tiny booth: the pasta station has its own fryer, its own plating counter, its own ticket rail, all self-contained, and a customer's ticket goes straight to whichever booth makes that dish. That's a Razor Page — one file, one class, everything a request needs to be handled sits together in one place, addressed directly by the dish it makes.

In the second, the kitchen is organized by *role* instead of by dish. One line cook — call her "OrdersController" — handles every ticket that starts with "Orders": new order, view order, cancel order. She doesn't have one booth per dish; she has one station, and a rack of tickets tells her which of her several moves to make for this particular order. That's MVC. The station is the controller. Each move she knows how to make is an action. What she hands back to the pass — the finished plate — is a view.

Neither kitchen layout is more "advanced" than the other, and this is the point of the whole lesson: they use the exact same pans, the exact same walk-in, the exact same health inspector. Model binding fills in the ticket details the same way in both. Validation checks the ticket the same way in both. The plates come out of the same oven — the Razor view engine — whether OrdersController plated it or the standalone Orders booth did. What changes is purely how work is *organized on the floor*: one file per dish, or one cook per family of dishes. You already learned the shared kitchen equipment across rungs 1 through 5. This rung is entirely about the second layout, and about learning to look at a real kitchen and say, correctly, "some of this should be booths, some of this should be a line cook," without believing one layout is secretly a downgrade from the other.

There's a third piece to the analogy worth naming up front: the line cook can also delegate a whole class of concerns — "check ID before serving alcohol," "log every ticket that leaves this station," "if anything catches fire, page the manager before doing anything else" — to a supervisor who watches *every* ticket regardless of which move the cook makes. That supervisor is a filter. It's the one piece of machinery this rung introduces that genuinely doesn't have a rung-1-through-5 equivalent already in your hands, and it's the main reason a team reaches for controllers at all once a feature has more than a couple of related actions.

## What's actually happening

**Wiring it up.** Just as Razor Pages needs `AddRazorPages()` and `MapRazorPages()`, MVC needs its own two lines. `builder.Services.AddControllersWithViews();` registers the services MVC needs to discover controllers, bind models, run validation, and render views — the "WithViews" suffix matters, because it's specifically what enables the antiforgery and view-rendering support this rung and rung 8 depend on; a bare `AddControllers()` (no "WithViews") is aimed at API-only controllers that return JSON, not HTML, and does not wire up the same antiforgery support. `app.MapControllerRoute(name: "default", pattern: "{controller=Home}/{action=Index}/{id?}");` tells routing how to translate a URL into a controller name, an action name, and an optional `id` — the MVC equivalent of Razor Pages' file-system routing, except here the mapping is a *pattern*, not a folder walk.

**Controllers and actions.** A controller is a class — conventionally suffixed `Controller` and conventionally deriving from `Controller` (or the leaner `ControllerBase` if you never need view-rendering helpers) — living under a `Controllers/` folder. Each public method on it that can be reached by a request is an action. Where a Razor Page has exactly one file answering to one URL, a controller is one file answering to a whole family of URLs, one per action method: `OrdersController` might have `Index()`, `Details(int id)`, `Create()`, and `Cancel(int id)`, each one a distinct endpoint, and the class holds them all.

**Conventional vs. attribute routing.** The default pattern registered by `MapControllerRoute` — `{controller=Home}/{action=Index}/{id?}` — is *conventional* routing: a single template, defined once, that maps every action in every controller unless something more specific overrides it. `/Orders/Details/7` under that pattern resolves to `OrdersController.Details(7)` without either the controller or the action ever declaring a route explicitly — the URL segments are read positionally against the template. *Attribute* routing flips that: you put `[Route("orders/{id}")]` or verb-specific shortcuts like `[HttpGet("orders/{id}")]` directly on the action (or `[Route("orders")]` on the controller as a shared prefix, combined with per-action attributes underneath). Attribute routing wins when a URL needs to look nothing like `{controller}/{action}/{id}` — a versioned API path, a URL with multiple parameters in an unusual order, or a route that intentionally hides which controller or action name is serving it. Both styles can coexist in one app, and it is entirely normal for hand-built HTML-serving controllers to lean on conventional routing while API controllers on the same project lean on attribute routing.

**View discovery.** When an action returns `View()` with no arguments, the framework has to find the `.cshtml` file to render, and it does that by convention, the same way Razor Pages walks the `Pages` folder — except the convention here is a *two-place* search: first `Views/{ControllerName}/{ActionName}.cshtml`, and if nothing is found there, `Views/Shared/{ActionName}.cshtml`. `OrdersController.Details()` returning `View()` looks first for `Views/Orders/Details.cshtml`; if that action's view is meant to be reused across multiple controllers, it goes in `Views/Shared/` instead, and the same convention finds it there. `View("SomeOtherName")` or `View("~/Views/Somewhere/Else.cshtml")` override the convention exactly the way an explicit route template overrides file-system routing on `@page` — the default is cheap, and it stays cheap right up until the one case where you need to say "no, this specific one, over there."

**ViewData, ViewBag, and the typed model.** An action hands data to its view in one of three ways, and they are not equally good defaults. `ViewData` is a string-keyed dictionary (`ViewData["Title"] = "Orders"`), available from the controller straight through into the view. `ViewBag` is the same dictionary wearing a `dynamic` costume — `ViewBag.Title = "Orders"` — syntactic sugar over the identical storage, meaning `ViewData["Title"]` and `ViewBag.Title` genuinely refer to the same slot. Both are stringly-typed: nothing catches a typo in the key name, nothing catches a wrong type on the way out, and nothing shows up in autocomplete. The typed model — `return View(order);` paired with `@model Order` in the view — is the one the rest of this guide (and rung 3's binding, rung 4's validation) already assumes as the default. The honest guidance: reach for a strongly-typed model as the primary channel for anything the view actually renders as content, and treat `ViewData`/`ViewBag` as acceptable only for small, view-agnostic scraps — a page title a shared layout needs, say — that don't belong on the model itself.

**Action results.** An action's return type describes what happens next, and it's the same vocabulary of results Razor Pages handlers use, because both sit on the same `IActionResult` machinery: `View()` renders (the `Page()` you already know, under a different name), `RedirectToAction("Index")` sends the browser elsewhere (the sibling of `RedirectToPage`), and a controller additionally has easy access to results a page rarely needs to reach for directly — `NotFound()`, `BadRequest()`, `Json(data)`, `File(...)` — because a controller more often sits at the boundary between HTML-serving and API-serving concerns.

**Areas.** An area partitions a large app into self-contained feature sections, each with its own `Controllers/`, `Views/`, and (for pages) `Pages/` subtree, registered with a route value — `MapControllerRoute` gains an `{area:exists}` segment, or you tag a controller `[Area("Admin")]`. You met this term already in L02 as a target for `RedirectToPage`; here it's the same concept from the controller side, useful once a project has grown a genuinely separate section — an admin backend, say — that deserves its own routing namespace rather than living inside the main controller tree.

**Mixing MVC and Razor Pages in one app.** Nothing prevents `AddRazorPages()`, `AddControllersWithViews()`, `MapRazorPages()`, and `MapControllerRoute()` from all appearing in the same application's startup code, because they register into the same routing system and render through the same view engine. A completely ordinary, fully supported shape for a real app is `Pages/` holding the page-focused CRUD-shaped surfaces and `Controllers/` + `Views/` holding the surfaces that are either genuinely multi-view-per-controller or that double as JSON APIs. Nothing about choosing one for a given feature locks you out of the other for a different feature in the same solution.

**The honest comparison.** Both ship in the same framework, in the same package, under active, non-deprecated support. Both sit on identical model binding, identical validation, identical tag helpers, identical action results, and — as of this rung — identical filter machinery under different names. Performance between them is, credibly, effectively identical; there is no defensible benchmark number to quote here, and if you find one on a blog, distrust it before you cite it. The choice between them is **code organization, not capability** — Razor Pages when a handler and the markup it drives want to live together as one deployable unit, MVC when several views genuinely share one controller's logic, or when you want controller-based APIs living alongside your HTML-serving views in one coherent class. Neither is legacy. Neither is a stepping stone toward the other. Neither has been superseded by anything else in the framework.

Here's the shape of a single request through MVC's version of the pipeline, alongside the same shared substrate from the map at the top of `concepts.md`:

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Routing
    participant C as OrdersController
    participant V as Orders/Details.cshtml

    B->>R: GET /Orders/Details/7
    R->>R: match {controller=Orders}/{action=Details}/{id?}
    R->>C: select action Details(int id)
    C->>C: model binding populates id = 7
    C->>V: return View(order) — order becomes @model
    V-->>B: HTML
```

**The filter pipeline.** This is the piece with no direct rung-1-through-5 equivalent, and it's the structural payoff of organizing actions under a shared controller. A filter is a piece of code that runs *around* one or more actions without living inside any of them — the "supervisor watching every ticket" from the intuition section. Filters run in an ordered pipeline, in this sequence, on the way in and (for the later two) on the way back out:

```mermaid
flowchart LR
    REQ["Request<br/>reaches an action"] --> AUTH["Authorization filters<br/>allowed to proceed?"]
    AUTH --> RES["Resource filters<br/>wrap everything below,<br/>including model binding"]
    RES --> ACT["Action filters<br/>run just before/after<br/>the action method itself"]
    ACT --> EXEC["Action executes"]
    EXEC --> EXC["Exception filters<br/>only if something threw"]
    EXC --> RSLT["Result filters<br/>wrap the writing of<br/>the action result to the response"]
    RSLT --> RESP["Response"]
```

Authorization filters run first and get first refusal — they decide whether the request is allowed to proceed at all, before anything else in the pipeline (including model binding, which lives inside the resource filter stage) has done any work. Resource filters wrap the broadest span, everything from just after authorization through the writing of the result, which makes them the right place for short-circuiting work that's expensive and doesn't need model binding to have happened first — caching a whole response, say. Action filters bracket the action method itself, seeing the bound and validated arguments going in and the action result coming out, which makes them the natural home for "log this call" or "adjust this argument" logic. Exception filters run only when something in the action (or an inner filter) threw, giving you one place to translate exceptions into a consistent error response instead of scattering `try`/`catch` across every action. Result filters bracket the actual writing of the response body, useful for anything that needs to touch or wrap the outgoing content — adding a response header to every result of a certain kind, for instance.

You apply a filter as an attribute on an action (narrowest scope), on a controller (every action in that controller), or globally in startup configuration (every action in the app) — the same attribute, just placed at a different altitude, the same way `[ValidateAntiForgeryToken]` from rung 8 can be scoped narrow or wide.

**Page filters — the Razor Pages counterpart.** Razor Pages has the identical concern and the identical need — "run something around every handler on this page, or every page in this folder, without repeating it in every `OnGet`/`OnPost`" — solved by page filters, which follow the same authorization-then-around-the-handler-then-around-the-result shape as MVC's filter pipeline, just addressed to pages and handlers instead of controllers and actions. The existence of page filters is worth knowing even if you never reach for one directly, because it's a clean, concrete instance of the guide's organizing claim: the two front doors really do share a house, right down to the machinery for cross-cutting concerns.

## The workflow (copy this)

1. Confirm wiring exists: `builder.Services.AddControllersWithViews();` and `app.MapControllerRoute(name: "default", pattern: "{controller=Home}/{action=Index}/{id?}");` in the application's startup code. (Add `[area]` handling to the pattern, or a separate `MapControllerRoute` call, only once you actually have an area.)
2. Create the controller class under `Controllers/`, named `{Feature}Controller`, deriving from `Controller` if it will render views, or `ControllerBase` if it is API-only.
3. Add one public method per action. Decide per-action whether the default conventional route (`{controller}/{action}/{id?}`) is good enough, or whether the action needs an explicit `[Route(...)]`/`[HttpGet(...)]`/`[HttpPost(...)]` attribute because the desired URL doesn't fit the convention.
4. Inside each action, bind input the same way you already know from rung 3 (parameters, `[FromRoute]`, `[FromQuery]`, `[FromForm]`, a bound complex model), and validate it the same way you already know from rung 4 (`ModelState.IsValid`).
5. Return `View(model)` with a typed model as the default; reach for `ViewData`/`ViewBag` only for small view-agnostic scraps, never as the primary data channel.
6. Create the view at `Views/{Controller}/{Action}.cshtml`, or `Views/Shared/{Action}.cshtml` if it's meant to be reused by more than one controller. It uses the exact same layouts, partials, view components, and tag helpers from rung 5 — nothing about being an MVC view changes any of that.
7. Identify any cross-cutting concern the feature needs — logging, a permission check, a consistent error shape — and implement it once as a filter, scoped as narrowly or as broadly (action, controller, global) as the concern actually warrants, rather than repeating the logic inside every action.
8. If the app also has Razor Pages, leave `AddRazorPages()`/`MapRazorPages()` in place alongside the MVC wiring — both can register in the same startup code, and a single project routinely has both a `Pages/` tree and a `Controllers/`+`Views/` tree serving different features.

## Produce the artifact

Take a Razor Page you already built in an earlier rung — the rung-2 handle, or anything similar — and rebuild it as an MVC controller and view *in the same application*, sharing the same `_Layout.cshtml`, the same partials, the same view components, and the same DataAnnotations-validated model you already wrote. Concretely, produce:

- The controller class with its action method(s), showing exactly which handler-per-action from the original PageModel became which action method.
- The view file at its conventional `Views/{Controller}/{Action}.cshtml` location, sharing the layout from rung 5 with no changes to that layout required.
- One cross-cutting concern from the feature — a log line on every action, or a permission check — pulled out of the action bodies and into a filter, applied at whichever scope (action/controller/global) actually fits it, with a one-sentence note on why you chose that scope.
- A short paragraph stating, honestly, which organization (Razor Page or MVC controller) you'd actually keep for this feature going forward, and why — grounded in code organization (how many views share this logic, whether it needs to double as an API), not in any claimed performance or capability difference, because there isn't one.

## Pitfalls

- **Treating MVC as "the more powerful one" or Razor Pages as "the beginner one" and reaching for MVC by default.** Neither claim survives contact with the documentation. The two sit on identical machinery; picking MVC for a page-shaped CRUD feature just because it feels more "real" produces a controller with one action group and a view folder with one view — exactly the shape a Razor Page already handles with less ceremony.
- **Confusing `AddControllers()` with `AddControllersWithViews()`.** The former is aimed at API-only controllers and does not bring in the same view-rendering and antiforgery support the latter does. Reaching for the wrong one and then being surprised that `View()` doesn't behave as expected, or that antiforgery validation isn't wired up the way rung 8 describes, traces back to this exact line.
- **Using `ViewBag`/`ViewData` as the primary way to get data into a view, then hitting a typo in a key name that fails silently at render time instead of at compile time.** `ViewBag.Titel` (misspelled) doesn't error — it just renders nothing where `@ViewBag.Title` was expected, because `ViewBag` is `dynamic`. A typed model catches the same mistake at compile time.
- **Assuming conventional routing and attribute routing merge automatically into one coherent picture without conflicts.** Mixing an attribute-routed action into a controller whose other actions rely on the conventional default can produce a controller where some URLs make sense at a glance and others require reading the attribute directly — worth a deliberate choice (attribute-route the whole controller, or none of it) rather than an accidental one.
- **Applying a filter globally when it should have been scoped to one controller, or vice versa.** A logging filter registered globally now fires on every controller in the app, including ones that never asked for it and may not tolerate the overhead or the side effect; a filter meant to protect an entire feature area but applied action-by-action leaves a gap the moment someone adds a new action and forgets to tag it.
- **Believing the filter pipeline runs before model binding for every filter type.** Only authorization filters run strictly before binding. Resource filters wrap binding (they can short-circuit before it happens, but by default binding happens inside their span), and action filters see the request only *after* binding and validation have already run — a permission check that needs to run before any binder touches the request body belongs in an authorization filter, not an action filter.
- **Quoting a specific performance number when explaining why you picked MVC over Razor Pages (or the reverse).** The defensible statement is "effectively identical." Anything more specific than that is not something this framework's own documentation will back you up on.

## Terms used

- **Controller** — a class, conventionally suffixed `Controller`, that groups a family of related action methods, functioning as MVC's organizational unit the way a single `.cshtml`+`PageModel` pair functions as a Razor Page's.
- **Action** — a public method on a controller that the routing system can select and invoke in response to a matching request, analogous to a Razor Pages handler method but named by convention rather than by the `On{Verb}[Handler]` pattern.
- **Conventional routing** — a single route template (typically `{controller=Home}/{action=Index}/{id?}`), registered once via `MapControllerRoute`, that maps most controller actions without any per-action routing declaration.
- **Attribute routing** — routing declared directly on a controller or action via attributes like `[Route(...)]`, `[HttpGet(...)]`, `[HttpPost(...)]`, used when a URL needs to deviate from the conventional pattern.
- **View discovery** — the two-place convention (`Views/{Controller}/{Action}.cshtml`, then `Views/Shared/{Action}.cshtml`) the framework uses to locate the `.cshtml` file for a `View()` result with no explicit view name.
- **`ViewData` / `ViewBag`** — a string-keyed dictionary of loosely-typed values passed from a controller (or PageModel) into a view; `ViewBag` is the same storage accessed through a `dynamic` wrapper. Contrast with a strongly-typed model passed via `View(model)`.
- **Area** — a way of partitioning an app into a self-contained `Controllers`/`Views`/`Pages` subtree with its own routing namespace, used for genuinely separate sections of a large app (introduced from the page-redirect side in L02; here from the controller/routing side).
- **Filter** — code that runs around one or more actions (or, for Razor Pages, handlers) without living inside any of them, applied at action, controller, or global scope; the mechanism for expressing a cross-cutting concern once instead of duplicating it per action.
- **Authorization filter** — the first stage of the filter pipeline; decides whether a request may proceed at all, running before model binding.
- **Resource filter** — wraps the broadest span of the pipeline (from just after authorization through result-writing), able to short-circuit before model binding occurs.
- **Action filter** — brackets the action method itself; sees the bound, validated arguments on entry and the action result on exit.
- **Exception filter** — runs only when the action (or an inner filter) throws; the central place to translate exceptions into a consistent response.
- **Result filter** — brackets the writing of the action result to the response body.
- **Page filter** — the Razor Pages equivalent of MVC's filter pipeline, addressed to page handlers instead of controller actions, following the same authorization/around-the-handler/around-the-result shape.

## Going deeper

- The action-result vocabulary introduced here (`View()`, `RedirectToAction`, `NotFound()`, and the rest) sits on the exact same underlying result machinery as `Page()` and `RedirectToPage` from L02 — reread that lesson's handler section if the parallel isn't clicking yet.
- Antiforgery's `[ValidateAntiForgeryToken]`, `[AutoValidateAntiforgeryToken]`, and `[IgnoreAntiforgeryToken]` are themselves filters, and the difference between `AddControllersWithViews()` and `AddControllers()` mentioned here becomes load-bearing there — see L08.
- Layouts, partials, view components, and tag helpers from L05 apply to MVC views with zero changes — nothing in this lesson introduces a second composition system.
- Choosing per-surface between Razor Pages, MVC, islands, and a separate SPA, and writing that rationale down as a real decision record, is the whole subject of L10.
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this lesson against the rest of the ladder.
