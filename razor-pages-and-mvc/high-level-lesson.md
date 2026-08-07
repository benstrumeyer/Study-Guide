# Razor Pages, MVC & MVVM in ASP.NET Core — The Whole Ladder

> A single standalone walk from raw Razor syntax to architectural judgment: one framework, two front doors, one shared substrate underneath both.

**Tier:** Beginner → Master (all ten rungs)
**Lesson handle:** high-level-lesson

## Intuition

Before any of the ten parts, one picture worth holding in your head for the whole guide.

Imagine a restaurant with two dining rooms — a casual counter-service room and a formal sit-down room — but exactly one kitchen behind both. The two rooms have different front doors, different menus laid out on the wall versus handed to you by a waiter, different ways of taking your order. But the food comes out of the same kitchen, cooked by the same staff, using the same ingredients, plated on the same style of plate. If you learn to cook in that kitchen, it doesn't matter which dining room the plate ends up in.

Razor Pages and MVC are the two dining rooms. Model binding, validation, the Razor view engine, tag helpers, filters — that's the kitchen. This guide teaches the kitchen first (rungs 1, 3, 4, 5, 7, 8) and only spends two rungs (2 and 6) on the two dining rooms themselves, because once you can cook, learning to plate for a different room is a small, cheap step. Reference platform throughout: **.NET 10 / ASP.NET Core 10.0 (LTS)**.

```mermaid
flowchart TD
    REQ["HTTP request"] --> MW["Middleware pipeline<br/>(routing, auth, antiforgery)"]
    MW --> EP{"Endpoint kind?"}
    EP -->|"MapRazorPages()"| RP["Razor Page<br/>@page + PageModel handler"]
    EP -->|"MapControllerRoute()"| MVC["Controller action"]
    RP --> SHARED
    MVC --> SHARED
    subgraph SHARED["Shared substrate - identical for both"]
        BIND["Model binding"] --> VAL["Validation (ModelState)"]
        VAL --> FILT["Filter pipeline"]
        FILT --> RAZOR["Razor view engine<br/>layouts, sections, partials,<br/>view components, tag helpers"]
    end
    SHARED --> HTML["One HTML string"]
    HTML --> BROWSER["Browser - no framework state to reconcile"]
```

The one framing fact that makes everything downstream make sense: **the server produces one complete HTML string, then forgets everything about the request.** There is no component tree sitting in memory, no client store to keep in sync, no reconciliation pass. Every request starts from zero. That single constraint is why PRG exists (rung 7), why TempData exists (rung 7), why "islands" are a deliberate, bounded decision rather than a default (rung 9), and why MVVM — a pattern built for long-lived object graphs — doesn't transfer here (also rung 9). Keep that sentence in your back pocket; you'll cash it in six separate times below.

## What's actually happening

### Part 1 — Razor Syntax and the Server-Render Model [Beginner]

Picture a mail-merge letter template: a paragraph of English with blanks — `Dear ____, your balance of $____ is due on ____` — and a spreadsheet of rows. A program walks the spreadsheet, drops values into the blanks, and prints one finished letter per row. The reader never sees the template or the spreadsheet, just a finished page.

Razor is that mail-merge engine for HTML, and C# fills in the blanks. A `.cshtml` file is mostly literal HTML with pockets of C# dropped in. The `@` character is the single toggle: outside `@`, the parser is in HTML mode and prints everything literally; the instant it sees `@`, it switches to C# mode and stays there until the C# construct it's parsing naturally ends — a semicolon, a closing brace, or (for a bare expression) the end of a dotted identifier chain. Then it drops back to HTML mode automatically. You never explicitly close an `@`; the grammar of the C# tells the parser where to stop.

That one rule produces every syntax form you'll use:

- **Implicit expressions** — `@user.Name` prints a value in place. Razor's implicit parsing is conservative: it consumes a dotted chain but stops at things like arithmetic, because that would be ambiguous with surrounding text.
- **Explicit expressions** — `@(item.Price * item.Quantity)` — the parentheses say "everything inside is the C# expression, however complex; evaluate the whole thing and print the result." Reach for this any time plain text after `@` would confuse the parser about where the C# ends.
- **Code blocks** — `@{ ... }` — for statements that don't print anything, like declaring a local variable.
- **Control flow** — `@if`, `@foreach`, `@switch` — read exactly like C#, just prefixed with `@` at the top level.
- **Directives** — `@model` declares the CLR type the view is strongly typed against; `@using` imports a namespace; `@inject` pulls a service straight from DI into the view; `@functions` declares members on the generated view class.

Two facts to internalize now rather than discover painfully later, because both are load-bearing for the rest of the guide:

**First, output is HTML-encoded by default.** If a string contains `<script>`, Razor prints it as literal encoded text — `&lt;script&gt;` — not as a live tag. That default is a security control against reflected and stored XSS, and there is an escape hatch (`Html.Raw`, or returning `IHtmlContent`) for the rare case where you deliberately want raw markup emitted. Reaching for that escape hatch should feel like disabling a seatbelt: occasionally justified, never casual.

**Second, Razor views are compiled at build time.** There used to be a runtime-compilation option; as of .NET 10 it is obsolete, emits a compiler warning, and a build with warnings-as-errors will simply fail on it. The supported development loop is build-time compilation plus **.NET Hot Reload** — and runtime compilation actively disables Hot Reload, so the old habit costs you the better tool for no benefit.

The deliverable for this rung: take a page of static HTML, convert it to a Razor view driven by a typed model with a loop and a conditional, then deliberately try to render `<script>` text and watch it come out escaped. Explain out loud what would have to change for it to render unescaped — that explanation is the whole security lesson in miniature.

### Part 2 — Razor Pages: @page, PageModel, and Handlers [Beginner]

Razor Pages is the smaller of the two front doors, and it's taught first because it has exactly one routing convention: file path maps to route. `AddRazorPages()` registers the services; `MapRazorPages()` wires the endpoint. Files live under a `Pages` root, and `Pages/Store/Contact.cshtml` is reachable at `/Store/Contact` with no routing table to configure. You can still override the derived route with a template on the `@page` directive itself — `@page "{id:int?}"` for an optional typed route parameter, `@page "{handler?}"` for a route-embedded handler name.

**The one rule that trips everyone: a `.cshtml` file is a Razor Page only if its first line is `@page`.** Without that directive, the exact same file is an ordinary view — not independently routable, only renderable by something else (a layout, a partial, a controller). That directive is the entire distinction between "this is a page" and "this is a fragment," and it's also the hook that lets you rewrite the route.

Behind `@page` sits a `PageModel` class, declared with `@model` the same way any typed view declares its model. Instead of one method per action, a PageModel has one method per HTTP verb it answers, following the convention `On{Verb}[HandlerName][Async]` — `OnGet`, `OnPostAsync`, `OnPostDeleteAsync`. A page with multiple POST buttons uses **named handlers**: `OnPostJoinListAsync` is invoked by `?handler=JoinList` or, more idiomatically, by an `asp-page-handler="JoinList"` attribute on the form or button. If a page has no `OnHead`, requests fall back to `OnGet`. Handlers return `Page()` to re-render the current page, or `RedirectToPage("./Index")` (relative), `RedirectToPage("../Index")` (up a folder), or `RedirectToPage("/Index")` (absolute from the Pages root) to send the browser elsewhere — with an `area` route value available on any of those forms if the target lives in an area.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Routing
    participant P as PageModel
    participant V as Razor view
    B->>R: GET /Store/Contact
    R->>R: match Pages/Store/Contact.cshtml (starts with @page)
    R->>P: invoke OnGet()
    P->>V: Page() - render with this as @model
    V-->>B: HTML with a form (method=post)
    B->>R: POST /Store/Contact?handler=JoinList
    R->>P: invoke OnPostJoinListAsync()
    P-->>B: RedirectToPage("./Index")
    B->>R: GET /Store/Index
```

Notice the POST ends in a redirect, not a render — that's the Post-Redirect-Get loop, and Part 7 explains why skipping it produces the classic "refresh resubmits my order" bug.

The deliverable: build a three-page app (list, detail with a route parameter, and a form with two named POST handlers), then move one page into a subfolder and fix every route and redirect that breaks as a result. The breakage itself is the lesson — it forces you to see which routes were implicit (derived from file path) and which were explicit strings that now point at the wrong place.

### Part 3 — Model Binding and the Form Round-Trip [Novice]

You now have a page that renders and a handler that runs. The next question is unavoidable: how does a browser's form submission become a populated C# object? That's **model binding**, and it is identical machinery in Razor Pages and MVC — learn it once, it works everywhere in this framework.

Model binding pulls values from several sources — form fields, route segments, the query string — and matches them **by name** onto parameters or properties. It works on scalars, on complex types by walking property names, and on collections and nested objects by following a dotted/indexed naming convention in the posted field names. This is why the generated `name` attribute on an `<input>` is not cosmetic — it is the entire contract between the HTML and the C#. Read the `name` attribute, and you can predict exactly where a value will land; get the name wrong (by hand-writing a form instead of using tag helpers), and the binder does nothing, silently.

You bind either through handler/action parameters directly, or by decorating a PageModel property with `[BindProperty]` so the whole object is populated before the handler body even runs. Other attributes narrow or redirect the source explicitly: `[BindNever]` excludes a property from binding entirely, `[BindRequired]` fails validation if a value is missing, and `[FromQuery]` / `[FromRoute]` / `[FromForm]` pin a parameter to one specific source when the default precedence would guess wrong. On the markup side, `asp-for="Model.Property"` is the tag helper that generates the correct `name`, `id`, and initial value from the model property, keeping the HTML and the C# in sync automatically instead of by hand-typed string matching.

**The rule with the most security weight: `[BindProperty]` binds on non-GET verbs only, by default.** GET binding requires the explicit opt-in `[BindProperty(SupportsGet = true)]`. This is documented as a deliberate mitigation against **overposting** — an attacker appending extra fields to a request (say, `IsAdmin=true`) that happen to match property names on your bound type, even though your form never rendered an input for them. If you bind directly onto a domain entity, every public settable property on that entity is fair game for the attacker to set, whether or not your form exposes it. The fix is not "be careful" — it's structural: bind onto a **purpose-built input model** that has only the fields you actually meant to accept, then map the validated input model onto the domain entity yourself, field by field. Typing `SupportsGet = true` should always be a conscious, deliberate choice, not a fix applied because a value "isn't binding."

One .NET 10 detail worth knowing before it surprises you: MVC and Minimal APIs both moved JSON deserialization onto a `PipeReader`-based path. If you've written a custom `JsonConverter`, it now needs to handle `Utf8JsonReader.HasValueSequence` correctly; there's a temporary `AppContext` switch to fall back to the old stream-based parsing, but treat that as a stopgap, not a real fix.

The deliverable: build a form binding a nested object and a list, submit it, and inspect the generated `name` attributes to explain precisely why each value landed where it did. Then bind directly onto an entity with an `IsAdmin` property, demonstrate the overpost by hand, and rewrite it with a dedicated input model that makes the attack impossible by construction.

### Part 4 — Validation: ModelState, DataAnnotations, and the Client Layer [Novice]

Binding without validation is just a faster way to get bad data into your system. This rung sits immediately after binding because the two are really one operation split in half: the binder populates the model **and** records any binding-time failures into `ModelState`; validation then runs DataAnnotations and any custom rules over the bound result and adds its own failures to that same `ModelState`. The classic pattern, and the one thing to never skip, is checking it before doing anything with the data:

```
if (!ModelState.IsValid)
{
    return Page(); // or View(model) in MVC
}
```

DataAnnotations attributes (`[Required]`, `[StringLength]`, `[Range]`, and friends) declare the easy, per-property rules directly on the model. For rules that span multiple fields or need server-only context, `ModelState.AddModelError("Key", "message")` lets you add a failure by hand from inside the handler. For rules too structural for a single attribute, `IValidatableObject.Validate` runs at the object level, and a custom `ValidationAttribute` subclass packages a reusable rule; `[Remote]` calls back to the server asynchronously (a uniqueness check against the database, for instance) while the user is still filling out the form.

On the client, `asp-validation-for` and `asp-validation-summary` render the per-field and summary error containers, and the same DataAnnotations that drove server validation also emit `data-val-*` attributes onto the generated inputs. **jQuery Unobtrusive Validation** is the library that reads those `data-val-*` attributes and wires up live client-side checking — a genuinely useful UX layer, but only a UX layer. A raw `curl` POST, or any client that isn't running that JavaScript, sees none of it; the server-side check is the only one that actually protects the data. The classic gotcha: a form injected into the DOM after page load carries the `data-val-*` attributes but was never scanned by the validator, so nothing validates client-side until you explicitly call `$.validator.unobtrusive.parse(form)` on it.

**The framing that matters, stated once so it sticks: client-side validation is a UX convenience; server-side is the boundary.** Everything else in this rung is detail on top of that sentence.

Two traps worth knowing by name. With nullable reference types enabled, a non-nullable `string` property is **implicitly treated as required server-side**, while the client-side generated markup may not reflect that same assumption — so a field you intended as optional silently becomes mandatory on submit. Fix it by making the property `string?`, or by suppressing the implicit-required behavior at the option level. And don't reach for .NET 10's newer source-generated validation feature here — it targets Minimal APIs and Blazor forms, which never had a ModelState-based pipeline in the first place. MVC and Razor Pages already have this machinery; adding the newer feature on top solves a problem you don't have. Also worth knowing: an `[ApiController]`'s automatic 400 response on invalid ModelState is specific to that attribute — a Razor Page or an MVC view gets no such freebie and must check `ModelState.IsValid` explicitly, every time.

The deliverable: add all four kinds of rule to the rung-3 form — an attribute, an `IValidatableObject` cross-field check, a custom attribute, and a `[Remote]` uniqueness check — then disable JavaScript entirely in the browser and prove every rule still holds server-side. That last step is the actual point of the exercise.

### Part 5 — Composition: Layouts, Sections, Partials, View Components, Tag Helpers [Intermediate]

You can now make one page work end to end. This rung is about making the *second* page cheap — and it's placed deliberately before MVC, because every primitive here works **identically in both front doors**: same layouts, same `_ViewImports`, same partials, same view components, same tag helpers. Learning them as page-framework-agnostic composition tools is what stops you from ever believing one of these belongs to only one door.

- **Layouts** (`_Layout.cshtml`) hold the page chrome that repeats everywhere — header, nav, footer. `@RenderBody()` marks where the page's own content drops in; `@RenderSection("scripts", required: false)` marks an optional named slot a page can fill with `@section scripts { ... }`.
- **`_ViewStart.cshtml`** sets shared defaults (like which layout to use) and applies hierarchically — a copy in a subfolder overrides the one above it for everything under that subfolder. **`_ViewImports.cshtml`** does the same for `@using`, `@inject`, and tag helper registrations, so you don't repeat them at the top of every view.
- **Partials** (`<partial name="_Name" />`) are the markup-only building block: a fragment that renders using the model the *caller* already has in hand. This is the modern form; if you're writing `@await Html.PartialAsync(...)`, that's the pre-2018 syntax for the same idea.
- **View components** are for a fragment that needs its **own** data or services — something the calling page doesn't already have and shouldn't have to fetch on the fragment's behalf. You invoke one as a tag, `<vc:priority-list max-priority="999" is-done="false">`, and its backing class can inject a database context or any other service and query independently.
- **Custom tag helpers** replace a bit of repeated markup pattern with an attribute-like syntax on existing HTML — the smallest, most surgical composition tool of the four.

The decision that resolves most "which one do I reach for" arguments:

```mermaid
flowchart TD
    S["I have repeated UI"] --> Q1{"Is it whole-page chrome<br/>(header, nav, scripts)?"}
    Q1 -->|Yes| L["Layout + sections<br/>set via _ViewStart"]
    Q1 -->|No| Q2{"Does the fragment need<br/>its own data or services?"}
    Q2 -->|"No - caller already<br/>has the model"| P["Partial:<br/>partial name equals _Name"]
    Q2 -->|"Yes - it must query<br/>or inject"| Q3{"Is it a full render unit<br/>with its own logic?"}
    Q3 -->|Yes| VC["View component<br/>vc:thing tag"]
    Q3 -->|"No - it's an attribute<br/>on existing markup"| TH["Custom tag helper"]
```

The failure mode this diagram exists to prevent: a partial that secretly needs data its caller doesn't have, so the caller ends up fetching that data itself just to pass it down — and now every page that renders the fragment also has to know the fragment's internal dependencies. That coupling is exactly the problem a view component is designed to eliminate, by owning its own data access.

On the asset side: `MapStaticAssets()` — the current template default — adds build-time compression, content-hash ETags, and fingerprinting for anything known at build time, and cut the default template's payload dramatically in benchmarking terms. `UseStaticFiles()` is **not** obsolete; it's still required for anything served from disk, an embedded resource, or any other source not known at build time, so most real apps keep both.

The deliverable: pull duplicated page chrome into a layout with an optional `scripts` section, extract a markup-only fragment into a partial, convert a fragment that needs its own database query into a view component with an injected service, and write a custom tag helper replacing one bit of repeated markup. Then say out loud, for each of the four, why it was the correct tool for that specific case — not just that it worked.

### Part 6 — MVC: Controllers, Actions, Views, Filters, and the Pages-vs-MVC Choice [Intermediate]

By now you know the substrate underneath both doors, so MVC arrives as a re-organization of machinery you already understand, not a second framework to learn from scratch. `AddControllersWithViews()` registers the services; `MapControllerRoute()` wires conventional routing (a URL pattern like `{controller}/{action}/{id?}` that maps onto any matching controller and action), and attribute routing lets you place a route template directly above an action when a URL doesn't fit that generic pattern. Views are discovered by convention too — `Views/{Controller}/{Action}.cshtml`, falling back to `Views/Shared` for anything common across controllers. Where a PageModel property or a `@model` directive typically carries data into a Razor Page's view, an MVC action can pass a strongly typed model the same way, or fall back to the loosely typed `ViewData`/`ViewBag` dictionary — the typed model is almost always the better default, for the same reason a typed `@model` is better than reading loose dictionary keys in a page. **Areas** let you partition either door's routes and views into a self-contained folder structure — genuinely useful for a large app with distinct sub-applications (an admin area, say), and it's the same mechanism whether the area contains Pages or Controllers.

The facts worth stating plainly, because a lot of writing on the internet says the opposite: both front doors ship in the same framework, both are fully supported, both sit on the same model binding, validation, tag helpers, action results, and filters, performance between them is effectively identical (resist quoting specific benchmark numbers — "effectively identical" is the defensible claim), and **they can be mixed freely inside one application.** Neither is legacy, neither is deprecated, and neither has been superseded by Blazor. The actual decision is **code organization, not capability.** The commonly cited guidance: reach for Razor Pages when a page and the handler logic that serves it want to live together — page-focused, CRUD-shaped work. Reach for MVC when many views genuinely share one controller's logic, or when you need controller-based API endpoints living alongside your views. In practice, a single real app very often has a `Pages/` folder for the page-shaped surfaces and a `Controllers/` folder for API endpoints and the genuinely multi-view features — that's a normal, supported shape, not a compromise you're settling for.

**Filters** are the other half of this rung, and they're where MVC's structure earns its keep. A cross-cutting concern — logging every action, a permission check, translating a particular exception type into a specific response — expressed once as a filter applies everywhere instead of being copy-pasted into every action. The pipeline runs in a fixed order: authorization filters run first (can they even be here), then resource filters (wrapping the whole rest of the pipeline, useful for short-circuiting before model binding even happens), then action filters (around the action method itself), then exception filters (catching what went wrong), then result filters (around producing the final response). Razor Pages has the equivalent concept as **page filters** — proof that the two doors really do share the same house even at this layer.

The deliverable: take a feature you already built as a Razor Page and rebuild it as an MVC controller with views, inside the *same* application, sharing the same layout, partials, view components, and validation attributes you already wrote. Then pull one cross-cutting concern — logging or a permission check — out of individual actions and into a filter that applies to both surfaces, proving the shared substrate claim with working code instead of taking it on faith.

### Part 7 — State and the POST-Redirect-Get Loop [Advanced]

Only now do you have all the pieces of a real form flow assembled: a rendered page, bound input, a validated model, and somewhere to send a redirect. This is where the statelessness you absorbed as philosophy in Part 1 stops being an abstract fact and becomes a concrete bug report: "refreshing the page after checkout submits my order a second time."

The fix is the **Post-Redirect-Get (PRG)** pattern: a successful POST handler doesn't render a view directly — it redirects the browser to a fresh GET, via `RedirectToPage` or `RedirectToAction`. Because the browser's last action is now a GET, hitting refresh just re-runs that harmless GET, not the POST that created the order. This is why you saw `Page()` used for the *invalid* branch in Part 4 (re-render with errors so the user can fix them) but a redirect used for the *successful* branch — that split is PRG, not a style preference.

But a redirect throws away the in-memory model you just built — so how does a flash message ("Order placed!") survive the trip? That's **TempData**, either accessed as a dictionary or via the `[TempData]` attribute on a property. Its default provider is **cookie-based**: the payload is encrypted with the framework's data-protection machinery, Base64Url-encoded, and chunked across cookies with a practical ceiling around **4096 bytes per cookie**. It is deliberately **not compressed** — compressing attacker-influenced data together with secrets is exactly the shape of the CRIME/BREACH class of attack, so the framework accepts the larger payload rather than take that risk. This is why "my flash message works locally and silently vanishes in production" is almost always a size problem once you know to look for it. Reading TempData has two flavors: `Peek(key)` reads a value without marking it for deletion (so a second read, elsewhere in the same request or a later one, still sees it); `Keep(key)` (or a bare `Keep()`) re-marks an already-read value to survive past this request, for the case where you need it to live through more than one redirect. If cookie size or the trust boundary argues against putting the payload in a cookie at all, switching to the session-backed provider is a small configuration change — but session brings its own catch: **session cookies are not marked essential by default**, so a cookie-consent gate that blocks non-essential cookies can silently take your session state with it.

The rung's real skill isn't memorizing TempData's mechanics — it's the placement decision: which piece of state belongs where.

```mermaid
flowchart LR
    A["Where should this<br/>piece of state live?"] --> B{"Should it be<br/>shareable/bookmarkable?"}
    B -->|Yes| URL["The URL itself<br/>(route or query string)"]
    B -->|No| C{"Survives exactly<br/>one redirect?"}
    C -->|Yes| TD["TempData<br/>(cookie-backed, ~4KB/cookie)"]
    C -->|No| D{"Per-user, OK to lose<br/>on server restart?"}
    D -->|Yes| SESS["Session<br/>(server-side, not essential by default)"]
    D -->|No| DB["Database row<br/>(must actually survive)"]
```

State that belongs in the URL should be in the URL, because it's shareable, bookmarkable, and survives multiple tabs — a search page's filters are the canonical example. TempData is for one-shot cross-redirect messages, nothing longer-lived. Session is for per-user working state you've genuinely accepted might disappear. Anything that must survive is a database row — full stop, no exceptions for convenience.

The deliverable: implement the full PRG loop with a flash message that survives exactly one redirect. Then deliberately overflow TempData with an oversized object and watch the message silently fail to appear, switch the same code to the session provider and watch it work, then re-solve the original problem a third way with no TempData at all — proving you can recognize when it's the wrong tool, not just how to use it.

### Part 8 — Security: Antiforgery and Auth Integration [Advanced]

Security arrives after forms and state, not before, because it's a property of the flows you already built — not a separate subsystem bolted on top. You cannot reason usefully about CSRF until you understand exactly what a forged cross-site POST would do to a session your app already trusts.

**CSRF** works by exploiting the fact that a browser will happily attach a user's session cookie to *any* request to your domain, including one triggered by a malicious page the user has open in another tab. The defense is a second, unguessable token that a legitimate form carries alongside the cookie — one the attacker's page has no way to know — and the server rejects any state-changing request missing a valid one. **Razor Pages are antiforgery-protected by default**, because the `FormTagHelper` automatically injects a hidden `__RequestVerificationToken` input into every `<form method="post">` it renders. That's the entire reason forms "just work" without you thinking about CSRF at all — and exactly why a hand-rolled `fetch()` POST that skips the rendered form suddenly gets rejected: it never carried that hidden field.

Three filters control validation, and they differ in ways that matter enough to memorize:

| Filter | Validates | Use |
|---|---|---|
| `[ValidateAntiForgeryToken]` | **all** verbs, including GET | targeted use, rarely the right global default |
| `[AutoValidateAntiforgeryToken]` | unsafe verbs only — POST/PUT/PATCH, skips GET/HEAD/OPTIONS/TRACE | the recommended controller-wide or global default |
| `[IgnoreAntiforgeryToken]` | nothing — overrides either of the above | deliberate, narrow exceptions |

Applying `[ValidateAntiForgeryToken]` globally is a classic self-inflicted outage, because it validates GET requests too — and ordinary navigation breaks. Two more facts worth knowing cold: `AddControllersWithViews()` enables antiforgery support and plain `AddControllers()` does not; and the antiforgery middleware is auto-registered for you by `MapRazorPages()`, `MapControllerRoute()`, `AddMvc()`, and `AddRazorComponents()` — but has to be added explicitly if you're doing Minimal-API form binding outside any of those.

```mermaid
flowchart TD
    REQ["Unauthenticated request<br/>arrives under cookie auth"] --> Q{"What kind of<br/>endpoint is this?"}
    Q -->|"Known API endpoint<br/>(ApiController, JSON Minimal API,<br/>TypedResults, SignalR)"| API["401 / 403 returned"]
    Q -->|"HTML page endpoint"| PAGE["302 redirect<br/>to the login page"]
```

On the authentication side: cookie authentication used to redirect *every* unauthenticated request to the login page, which makes no sense for a JSON API caller expecting a status code, not an HTML redirect. The framework now distinguishes: known API-shaped endpoints get a proper 401/403, while HTML page endpoints still redirect to login — with an override point available on the cookie auth events if you need to customize that split for a specific endpoint. In a mixed Pages-plus-API app, that's exactly the behavior you want by default.

The deliverable: post a form via a raw `fetch()` call and get the 400 you deserve for skipping the token, then fix it properly by reading the token and sending it via the configured header rather than by disabling the protection. Separately, put a JSON endpoint and an HTML page behind the same cookie auth scheme, hit both while unauthenticated, and explain which piece of endpoint metadata is responsible for one returning 401 while the other redirects.

### Part 9 — The Client Boundary: ViewModels, MVVM's Real Home, and Islands [Expert]

Everything below this rung is a prerequisite for it. You can't judge where a presentation model belongs until you've felt binding, validation, and composition firsthand; you can't correctly scope an "island" of client interactivity until you understand exactly what a server render already gives you for free.

Start with the **ViewModel**, and be deliberate about it: a per-view presentation model is a class whose only job is to carry exactly the data one specific view needs, shaped exactly how that view needs it — formatted dates, a flag computed from three underlying fields, a label chosen by business rule. It is not your domain entity, and passing the entity directly is the shortcut that always eventually costs you: the view ends up either missing computed data it needs or exposed to properties it should never have touched (which loops right back to the overposting risk from Part 3, now on the output side instead of the input side).

**Say the MVVM part out loud, because the guide's own title invites the confusion.** MVVM is a **client-side .NET pattern.** It exists to solve one specific problem: a long-lived UI object graph that must stay in sync with a long-lived state object graph, using change notification (`INotifyPropertyChanged`) and two-way data binding as the mechanism. It's the pattern behind WPF, WinUI, .NET MAUI, and Uno apps, commonly implemented today with a source-generator-based toolkit providing base classes for observable objects and relay commands. In server-rendered ASP.NET Core, **there is no two-way binding and no notification loop to maintain** — remember the sentence from the top of this guide: the server renders once and forgets. So when a Razor Pages or MVC codebase uses the word "ViewModel," it means a per-view **DTO** — a one-way, one-shot data carrier — and nothing more. That's a genuinely valuable, worth-taking-seriously pattern. It is simply not MVVM, and importing commands, observables, or a full "ViewModel layer" architecture on the strength of a shared word is a category error.

```mermaid
flowchart LR
    subgraph CLIENT["Client-side .NET - MVVM genuinely applies"]
        V1["View (XAML)"] <-->|"two-way binding"| VM1["ViewModel<br/>INotifyPropertyChanged"]
        VM1 --> M1["Model"]
    end
    subgraph SERVER["Server-rendered ASP.NET Core - MVVM does not"]
        M2["Domain / entities"] --> VM2["ViewModel<br/>= per-view DTO"]
        VM2 -->|"one-way, once"| V2["Razor view"]
        V2 -->|"new HTTP request"| M2
    end
```

Look closely at the right-hand box: there is no arrow running back from the view to the ViewModel. That missing arrow is the entire argument for why MVVM doesn't transfer — there's nothing to keep synchronized, because nothing stays alive long enough to need syncing.

When a page genuinely needs live interactivity beyond what a full-page reload can offer, add an **island**: a small, bounded region of the page with an explicit, versioned data contract — not a creeping rewrite of the whole page into a client framework. Two supported shapes exist. First, a plain JS/framework mount point: render the data the component needs as JSON into the page (a `data-` attribute or an embedded `<script type="application/json">` block), mount the component against a known element, and treat that JSON shape as an API contract you version deliberately. Second, an embedded **Razor component**, brought into an existing MVC or Razor Pages app via server-side interactive hosting — the Component Tag Helper renders a `.razor` component's output into the page at a chosen render mode. This path has real, documented limits worth knowing before you commit to it: components embedded this way cannot be dynamically rendered after the app has started, they cannot use view/page-specific features like sections or partials, and rendering them from a fully static HTML page (outside the hosted app) is unsupported. That constraint list is often exactly what decides the JS-island-versus-Razor-component question for a page that already leans heavily on sections and partials from Part 5 — a page built that way is a poor fit for the embedded-component path.

The deliverable: design a ViewModel for a genuinely awkward page — one whose data spans three entities and needs real formatting decisions — and defend every single property on it against "why not just pass the entity?" Then add one interactive island to that page two different ways (a JS mount point against a JSON payload, and a separately embedded Razor component), and write down which one you would actually ship, and why.

### Part 10 — Judgment: Architecture, Testing Strategy, and Evolution [Master]

Everything below this rung was knowledge. This rung is calibration. The distinguishing skill at this level isn't knowing more individual features — it's correctly sorting decisions into **organizational** (make it once, write it down, apply it consistently) versus **technical** (there's a defensible right answer, go find it).

**The architecture call is organizational.** Pages-vs-MVC is the same framework, the same primitives, effectively identical performance, and freely mixable — so decide it on team shape and code locality (does the handler logic want to live next to its markup, or does one controller genuinely serve many views), not on an imagined capability gap, and resist quoting specific performance numbers in the decision record. The genuinely **technical** calls sit elsewhere in the ladder: whether a given surface needs client state at all, where that state should live if so (Part 7), where the trust boundary sits (Part 8), and how much client-side machinery a page has actually earned (Part 9). A good decision record makes the organizational choices boring and unambiguous, so the technical ones get the scrutiny they deserve.

**The test strategy is two cheap layers stacked on each other.**

```mermaid
flowchart TD
    U["Layer 1: Unit tests<br/>PageModel / controller as a plain class"] --> I["Layer 2: Integration tests<br/>real app booted in-memory"]
    U -.->|"construct directly,<br/>hand it fakes,<br/>call OnPostAsync,<br/>assert IActionResult"| U
    I -.->|"real routing, real filters,<br/>real antiforgery, real DI"| I
```

A PageModel or a controller is, underneath the framework attributes, just a plain class — construct it directly, hand it fake dependencies, call `OnPostAsync` (or the action method) yourself, and assert on the `IActionResult` it returns. No framework has to be running for that layer at all. Above it, a test-hosting harness boots the **real** application in-memory, with real routing, real filters, real antiforgery validation, and real dependency injection wired exactly as production would wire it — which requires `Program` to be a reachable type (a one-line `public partial class Program { }` addition, if the app uses top-level statements), and is typically consumed through a shared test fixture that boots the app once per test class. The characteristic first failure at this layer is a 400 on a POST, because the test client never carried an antiforgery token — solving that properly, by fetching the page first, extracting the real token, and posting it back, rather than by disabling antiforgery in the test app, is a good proxy for whether the team actually understands Part 8 or just worked around it.

**The evolution posture is a stance, not a scramble.** ASP.NET Core versions track .NET exactly, obsoletions get announced with a specific warning code well ahead of any removal, and the mature response to seeing one in a build log is to treat it as a scheduled migration, not an emergency. You already met the pattern in Part 1 — obsolete runtime compilation, move to build-time plus Hot Reload. The same shape recurs for other legacy hosting and configuration APIs as the platform evolves. No removal version gets announced ahead of time for most of these; the documentation says "a future release," and asserting a specific version in your own notes is inventing a fact you don't have.

**Knowing what you cannot claim is itself part of the skill at this rung.** Don't describe either front door as legacy or as superseded by Blazor — nothing in the documented platform supports that claim, and both remain actively maintained and documented. Don't present unreleased-version behavior as available today. Don't quote specific third-party library versions or head-to-head benchmark numbers as if they were framework guarantees rather than snapshots in time. An architect who clearly marks the edge of their own certainty is more useful to a team than one who fills every gap in with confident-sounding invention.

The deliverable: write a two-page decision record for a real or realistic codebase — which surfaces are Pages, which are MVC, where islands are permitted and what contract they must publish, what the test pyramid looks like layer by layer, and what the team's actual process is the day a build starts failing on a new obsoletion warning. Then implement enough of the test layer to prove the strategy is executable, including one integration test that successfully posts a form carrying a valid antiforgery token end to end.

## The workflow (copy this)

A repeatable order of operations for building any real page or feature in this framework, regardless of which front door you're using:

1. **Pick the door deliberately.** Page-focused, CRUD-shaped, handler-and-markup-belong-together → Razor Page. Many views sharing one controller, or an API surface alongside views → MVC controller. Write the reason down, don't default silently.
2. **Model the request, not the database.** Decide what data this specific view needs and what shape a form submission back will take — before writing a single line of markup.
3. **Write the Razor view against a typed `@model`.** Loops, conditionals, formatted values. Let the default HTML encoding stay on; never reach for `Html.Raw` without a specific, stated reason.
4. **Wire the handler or action.** `OnGet`/`OnPostAsync` or the equivalent controller action. Bind onto a purpose-built input model, never directly onto a domain entity, and never enable `SupportsGet` without a reason.
5. **Validate before you trust anything.** DataAnnotations for the easy per-field rules, `IValidatableObject` or a custom attribute for anything cross-field, and always check `ModelState.IsValid` explicitly before proceeding — there is no free 400 outside `[ApiController]`.
6. **On success, redirect — never render.** PRG, every time a POST changes state. Carry a flash message through TempData only if it's genuinely one-shot; put durable state in a database row.
7. **Pull repeated chrome into layouts, repeated markup into partials or view components, repeated attributes into tag helpers.** Decide which one with the Part 5 flowchart, don't guess.
8. **Confirm the antiforgery token survives the whole path**, especially the moment you introduce any `fetch()`/JS call that bypasses a rendered `<form>`.
9. **Add interactivity only as a scoped island**, with an explicit versioned data contract, only after the fully server-rendered version already works.
10. **Test the PageModel/controller as a plain class first**, then cover the real end-to-end path — including a real antiforgery token — with one integration test through the hosted app.

## Produce the artifact

A working, end-to-end demonstration that ties every rung together in one small app:

- A Razor Page **list** view and a Razor Page **detail** view with a route parameter (Part 2), sharing a layout with a `scripts` section (Part 5).
- A **create/edit form** page with `[BindProperty]` on a dedicated input model — not the domain entity — covering a nested object and a small collection (Part 3), with all four kinds of validation rule and a proof that they hold with JavaScript disabled (Part 4).
- The **same feature rebuilt as an MVC controller and views** inside the same app, sharing the layout, the partials, and the validation attributes already written, plus one filter (logging or a permission check) applied across both surfaces (Part 6).
- A successful POST that redirects rather than renders, carrying a one-shot flash message via TempData, with a second version of the same flow re-solved without TempData to prove the placement judgment (Part 7).
- A `fetch()`-based POST that fails the antiforgery check, then a fixed version that sends the token correctly via the configured header, alongside one JSON endpoint and one HTML page behind the same cookie scheme demonstrating the 401-vs-redirect split (Part 8).
- A dedicated ViewModel for the most awkward page in the app, defended property by property, plus one interactive island with a stated JSON contract (Part 9).
- A short written decision record covering which surfaces are Pages versus MVC and why, plus one PageModel unit test and one full integration test that posts a form with a real antiforgery token (Part 10).

Building all seven pieces in one small solution, in this order, is the fastest way to feel the "one kitchen, two dining rooms" claim as fact rather than as something you were told.

## Pitfalls

- **Forgetting `@page`.** The file is a plain view, not a page — silently unroutable, and the resulting 404 gives you almost no signal about why.
- **Binding directly onto a domain entity.** Every public settable property becomes an overposting target the moment you do this, whether or not your form ever rendered an input for it. Always bind onto a purpose-built input model instead.
- **Turning on `SupportsGet` out of habit** because "the value isn't binding," instead of diagnosing why the source or the name mismatch is actually happening.
- **Checking nothing after a bind.** A handler that never inspects `ModelState.IsValid` accepts bad data every single time, silently, with no error and no crash to notice.
- **Trusting client-side validation as the boundary.** It's a UX layer riding on `data-val-*` and jQuery Unobtrusive Validation; a `curl` request or a script kiddie's browser console ignores all of it. The server check is the only one that matters for correctness.
- **Rendering on the success path of a POST instead of redirecting.** Without PRG, hitting refresh resubmits the exact same POST — the "I ordered two of these by accident" bug, self-inflicted.
- **Overstuffing TempData** and being surprised when a flash message silently disappears in production once the encrypted, chunked cookie payload crosses its practical size ceiling.
- **Applying `[ValidateAntiForgeryToken]` globally** and taking down every GET request in the app, because that filter — unlike `[AutoValidateAntiforgeryToken]` — validates GET too.
- **Hand-rolling a `fetch()` POST and being confused by the resulting 400**, having forgotten that the framework's own rendered `<form>` was silently doing antiforgery token injection for you the whole time.
- **Importing MVVM vocabulary — commands, observables, a "ViewModel layer" — into a server-rendered app** on the strength of the shared word "ViewModel," when the server-rendered version is a one-way DTO with no notification loop to maintain.
- **Believing Razor Pages and MVC are in competition**, or that one is legacy relative to the other. They are one framework, two organizational shapes, fully supported, freely mixable — the choice is about code organization, not capability.
- **Asserting a specific unreleased-version behavior, a specific removal version for a deprecated API, or a specific third-party library version** as settled fact in a design document, when the honest answer is "not yet documented" or "check when you actually need it."

## Terms used

- **Razor** — the templating/view engine that compiles `.cshtml` markup with embedded C# into a renderable view, using `@` as the transition character between HTML mode and C# mode.
- **PageModel** — the code-behind class backing a Razor Page, holding one handler method per HTTP verb it answers.
- **Handler** — a method on a PageModel following the `On{Verb}[HandlerName][Async]` convention (`OnGet`, `OnPostAsync`, `OnPostDeleteAsync`).
- **Model binding** — the framework mechanism that matches incoming request values (form, route, query) onto C# parameters or properties by name.
- **Overposting** — a client submitting extra fields, beyond what a form intentionally exposed, that a naive bind-onto-entity setup accepts anyway.
- **ModelState** — the dictionary of binding and validation failures accumulated during a request, checked via `ModelState.IsValid`.
- **DataAnnotations** — the attribute-based validation rules (`[Required]`, `[StringLength]`, etc.) applied directly to model properties.
- **jQuery Unobtrusive Validation** — the client-side library that reads `data-val-*` attributes emitted from DataAnnotations and performs live in-browser validation as a UX convenience only.
- **Layout** — the shared page chrome (`_Layout.cshtml`) that wraps individual view content via `@RenderBody()` and named `@RenderSection` slots.
- **Partial** — a markup-only reusable fragment rendered with the caller's own model, via `<partial name="_Name" />`.
- **View component** — a reusable fragment with its own backing class that can inject services and fetch its own data independently of the calling page.
- **Tag helper** — server-side C# that runs against HTML-like markup in a `.cshtml` file, generating or transforming the rendered output (`asp-for`, `asp-validation-for`, custom ones you write).
- **Filter** — a pipeline stage (authorization, resource, action, exception, or result) that wraps controller actions (or, as a page filter, Razor Page handlers) to apply cross-cutting logic once instead of per-action.
- **Area** — a folder-based partitioning mechanism for grouping a self-contained set of routes and views (Pages or Controllers) under one application.
- **PRG (Post-Redirect-Get)** — the pattern where a successful POST handler redirects to a GET instead of rendering directly, so a browser refresh cannot resubmit the POST.
- **TempData** — cross-redirect, cookie-backed (by default) storage for one-shot data like a flash message, encrypted and chunked with a practical per-cookie size ceiling.
- **Session** — server-side, per-user working state tied to a session cookie that is not marked essential by default.
- **CSRF (Cross-Site Request Forgery)** — an attack exploiting a browser's automatic attachment of session cookies to any request to your domain, defended against with an antiforgery token a forged request cannot know.
- **Antiforgery token** — the `__RequestVerificationToken` value the framework auto-injects into rendered forms and validates on unsafe-verb requests.
- **ViewModel (in this framework's sense)** — a per-view presentation DTO shaped exactly for one view's needs; explicitly **not** the client-side MVVM pattern.
- **MVVM** — a client-side .NET pattern (WPF, WinUI, .NET MAUI, Uno) built on two-way data binding and change notification between a long-lived view and a long-lived ViewModel object graph.
- **Island** — a deliberately bounded region of client-side interactivity embedded in an otherwise server-rendered page, with an explicit, versioned data contract.
- **WebApplicationFactory-style integration testing** — booting the real application in-memory, with real routing, filters, antiforgery, and DI, for tests that exercise the full request pipeline rather than a single class in isolation.

## Going deeper

- [./rubric.md](./rubric.md) — score yourself 1–10 on each rung and find the next one to work on.
- [./concepts.md](./concepts.md) — the full route up, rung by rung, with the reasoning for the ordering.
- [./dictionary.md](./dictionary.md) — every term in the ladder, defined in one place.
- [./tools.md](./tools.md) — the instrument panel: what to run, inspect, and log while working through this material.
- [./debug.md](./debug.md) — the debugging playbook for when a page, a bind, or a redirect doesn't do what you expected.
- Per-rung depth: [./lessons/L01-razor-syntax-and-the-render-model.md](./lessons/L01-razor-syntax-and-the-render-model.md) through [./lessons/L10-architecture-testing-and-evolution.md](./lessons/L10-architecture-testing-and-evolution.md) — each lesson expands one part of this file into full depth with its own worked examples.
- [../csharp-dotnet/_index.md](../csharp-dotnet/_index.md) — the language, runtime, hosting model, dependency injection, and EF Core underneath everything in this guide.
- [../web-auth/_index.md](../web-auth/_index.md) — cookies, sessions, tokens, and identity in depth, beyond the antiforgery-and-cookie-auth integration covered here.
- [../forms-at-scale/_index.md](../forms-at-scale/_index.md) — form design and validation UX patterns beyond any single framework.
- [../owasp-top-10/_index.md](../owasp-top-10/_index.md) — CSRF, XSS, and the HTML-encoding defaults from Part 1, in their wider security context.
- [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) — where the hosted-integration-test layer from Part 10 fits inside a full test strategy.
- [../url-as-state/_index.md](../url-as-state/_index.md) — the deeper case for putting shareable, bookmarkable state in the URL, referenced in Part 7's placement decision.
