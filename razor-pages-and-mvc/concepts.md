# Razor Pages, MVC & MVVM in ASP.NET Core — Concepts

The route up. One section per rung: a **Cluster** (the ideas that belong together at that level) and a **Handle** (the concrete thing you build to prove you own them), plus why that rung sits where it does.

The organizing claim of this ladder: **server-rendered ASP.NET Core is one framework with two front doors.** Razor Pages and MVC are not competing products or successive generations — they ship together, they are both fully supported, they sit on the *same* model binding, validation, tag helper, filter, and action-result machinery, and they mix inside a single application. So the ladder teaches the shared substrate first, in the order a request actually traverses it, and only then teaches the two organizational shapes, the security layer, the client boundary, and finally the judgment.

Reference platform: **.NET 10 / ASP.NET Core 10.0** (LTS). ASP.NET Core versions track .NET exactly — 10.0 *is* .NET 10. .NET 11 is in preview and nothing here assumes it. Language and runtime companion: [../csharp-dotnet/_index.md](../csharp-dotnet/_index.md). Self-assessment: [./rubric.md](./rubric.md).

---

## The shape of the whole thing

Before the rungs, the mental map. Everything below the dashed line is shared by both front doors — which is why the ladder spends rungs 1, 3, 4, 5, 7 and 8 there and only two rungs on the doors themselves.

```mermaid
flowchart TD
    REQ["HTTP request"] --> MW["Middleware pipeline<br/>(routing, auth, antiforgery)"]
    MW --> EP{"Endpoint kind?"}
    EP -->|"MapRazorPages()"| RP["Razor Page<br/>@page + PageModel handler"]
    EP -->|"MapControllerRoute()"| MVC["Controller action"]
    RP --> SHARED
    MVC --> SHARED
    subgraph SHARED["Shared substrate — identical for both"]
        BIND["Model binding"] --> VAL["Validation (ModelState)"]
        VAL --> FILT["Filter pipeline"]
        FILT --> RAZOR["Razor view engine<br/>layouts, sections, partials,<br/>view components, tag helpers"]
    end
    SHARED --> HTML["One HTML string"]
    HTML --> BROWSER["Browser — no framework state to reconcile"]
```

Read that diagram as the syllabus. The choice at `EP` is rung 6; almost everything else is rungs 1–8.

---

## Rung 1 — [Beginner] Razor Syntax and the Server-Render Model

**Cluster:** The `@` transition character; implicit and explicit expressions; `@{ }` code blocks; control flow (`@if`, `@foreach`, `@switch`); `@model`, `@using`, `@inject`, `@functions`; automatic HTML encoding and the `Html.Raw` / `IHtmlContent` escape hatch; comments; build-time view compilation; .NET Hot Reload as the dev loop.

**Handle:** Take a page of static HTML and convert it to a Razor view driven by a typed model — a loop, a conditional, a formatted value — then deliberately try to render a string containing `<script>` and observe that it comes out escaped. Explain what would have to be true for you to un-escape it.

**Why first:** Razor is the only thing in this guide you cannot route around. Both front doors render through it, layouts and partials and view components are all Razor, and tag helpers are syntax sugar on top of it. Starting here also plants the single most important framing difference from SPA work: the server produces **one complete HTML string** and then forgets everything. There is no component tree, no reconciliation, no client store. Every later rung — why PRG exists, why TempData exists, why an "island" is a discrete decision — follows from that.

Two facts to internalize now rather than discover painfully later. First, **output is HTML-encoded by default**; that default is a security control, and reaching for `Html.Raw` should feel like disabling a seatbelt. Second, **Razor views are compiled at build time.** Razor *runtime* compilation (`Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation` / `AddRazorRuntimeCompilation()`) is **obsolete as of .NET 10** and emits compiler warning `ASPDEPR003` — a build with `TreatWarningsAsErrors` will simply fail. Microsoft's guidance is build-time compilation for production and **.NET Hot Reload** for development; runtime compilation actively *disables* Hot Reload, so the old habit costs you the better tool.

**Lesson:** [./lessons/L01-razor-syntax-and-the-render-model.md](./lessons/L01-razor-syntax-and-the-render-model.md)

---

## Rung 2 — [Beginner] Razor Pages: `@page`, PageModel, and Handlers

**Cluster:** `AddRazorPages()` + `MapRazorPages()`; the `@page` directive as the thing that *makes* a page; the `Pages` root and file-system routing; route templates on `@page` (`"{id:int?}"`, `"{handler?}"`, absolute and `~/` forms); the `PageModel` class and `@model`; the `On{Verb}[HandlerName][Async]` convention; named handlers via `asp-page-handler` / `?handler=`; `OnHead` falling back to `OnGet`; `Page()`, `RedirectToPage("./Index" / "../Index" / "/Index")`, areas via `new { area = "..." }`.

**Handle:** Build a three-page app — list, detail with a route parameter, and a form page with two named POST handlers — then move one page into a subfolder and fix every route and redirect that breaks. The breakage is the lesson.

**Why second:** Razor Pages is the smaller surface. It has one convention (file path → route), one class per page, and handler names that read like the HTTP verbs they answer. That makes it the cheapest place to learn the *request → handler → render* loop without also learning routing tables, action selection, and view discovery. MVC in rung 6 is then a re-organization of machinery you already understand rather than a second framework.

The one rule that trips everyone: **a `.cshtml` file is a Razor Page only if its first line is `@page`.** Without it, the same file is a view — not routable, only renderable by something else. That directive is the entire distinction, and it is also the hook that lets you override the derived route.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Routing
    participant P as PageModel
    participant V as Razor view
    B->>R: GET /Store/Contact
    R->>R: match Pages/Store/Contact.cshtml (starts with @page)
    R->>P: invoke OnGet()
    P->>V: Page() — render with this as @model
    V-->>B: HTML with a form (method=post)
    B->>R: POST /Store/Contact?handler=JoinList
    R->>P: invoke OnPostJoinListAsync()
    P-->>B: RedirectToPage("./Index")
    B->>R: GET /Store/Index
```

Note that the POST ends in a redirect, not a render. That is the PRG loop, and rung 7 explains why it is not optional.

**Lesson:** [./lessons/L02-razor-pages-page-model-and-handlers.md](./lessons/L02-razor-pages-page-model-and-handlers.md)

---

## Rung 3 — [Novice] Model Binding and the Form Round-Trip

**Cluster:** Binding sources and precedence (form, route, query); binding by name into scalars, complex types, nested properties and collections; handler parameters vs `[BindProperty]`; `[BindProperty(SupportsGet = true)]`; `[BindNever]` / `[BindRequired]` / `[FromQuery]` / `[FromRoute]` / `[FromForm]`; the `asp-for` tag helper as the other half of the contract; overposting and why input models beat domain entities; .NET 10's `PipeReader`-based JSON deserialization.

**Handle:** Build a form that binds a nested object and a list of items, submit it, and inspect the generated `name` attributes to explain exactly why each value landed where it did. Then bind directly onto an entity with an `IsAdmin` property and demonstrate the overpost — before rewriting it with a purpose-built input model.

**Why here:** You now have a page that renders and a handler that runs. The next question is unavoidable: how does user input become C# objects? Model binding is the single most important shared mechanism in the framework — identical in Razor Pages and MVC — and it is convention-driven, which means it fails *silently* when the convention is broken. A null property is not an exception; it's just a null. Learning to read the `name` attribute as the contract is what converts "why is this null" from a mystery into a two-second diagnosis.

The rule with the most security weight: **`[BindProperty]` binds on non-GET verbs only by default.** GET binding requires the explicit `[BindProperty(SupportsGet = true)]`. Microsoft documents this opt-in as a deliberate **overposting** mitigation. Typing `SupportsGet = true` should always be an informed choice, and the deeper habit it points at is binding to a model whose properties are exactly the fields you meant to accept.

One .NET 10 change worth knowing before it bites: MVC and Minimal APIs both moved JSON deserialization to `PipeReader`. Custom `JsonConverter`s must now handle `Utf8JsonReader.HasValueSequence`; the AppContext switch `"Microsoft.AspNetCore.UseStreamBasedJsonParsing" = true` is a temporary escape hatch, not a fix.

**Lesson:** [./lessons/L03-model-binding-and-the-form-round-trip.md](./lessons/L03-model-binding-and-the-form-round-trip.md)

---

## Rung 4 — [Novice] Validation: ModelState, DataAnnotations, and the Client Layer

**Cluster:** DataAnnotations attributes; `ModelState` and the `if (!ModelState.IsValid) return Page()/View(model)` pattern; `ModelState.AddModelError` for cross-field and server-only rules; `asp-validation-for` and `asp-validation-summary`; `data-val-*` attributes and **jQuery Unobtrusive Validation**; `$.validator.unobtrusive.parse(form)` for injected forms; `IValidatableObject`, custom `ValidationAttribute`, and `[Remote]`; implicit required from non-nullable reference types; the knobs (`MaxModelValidationErrors` default 200, `MaxValidationDepth` default 32, `HtmlHelperOptions.ClientValidationEnabled`).

**Handle:** Add validation to the rung-3 form covering all four kinds of rule — an attribute, a cross-field `IValidatableObject` check, a custom attribute, and a `[Remote]` uniqueness check — then disable JavaScript in the browser and prove that every rule still holds. That last step is the whole point.

**Why here:** Binding without validation is just a faster way to write bad data. This rung sits immediately after binding because they are two halves of one operation: the binder populates the model *and* records failures into `ModelState`, and validation runs over the result. Splitting them in your head is what produces handlers that check nothing and views that render no errors.

The framing that matters: **client-side validation is a UX convenience; server-side is the boundary.** The tag helpers emit `data-val-*` attributes and jQuery Unobtrusive Validation reads them — a real and useful layer, but one that a `curl` command ignores entirely. Dynamically injected forms are the classic gotcha: they carry the attributes but were never parsed, so nothing validates client-side until you call `$.validator.unobtrusive.parse(form)`.

Two traps. With `<Nullable>enable</Nullable>`, a **non-nullable reference-type property is implicitly treated as `[Required(AllowEmptyStrings = true)]` server-side** while the client treats it as nullable — so an optional field silently becomes mandatory. Suppress with `options.SuppressImplicitRequiredAttributeForNonNullableReferenceTypes = true`, or make it `string?`. And do **not** reach for .NET 10's source-generated `AddValidation()` / `[ValidatableType]` here: that feature targets **Minimal APIs and Blazor forms**, which lacked this pipeline. MVC and Razor Pages already have it. (Note too that `[ApiController]`'s automatic 400 ProblemDetails on invalid ModelState is an API behavior — a Razor Page or MVC view gets no such freebie and must check explicitly.)

**Lesson:** [./lessons/L04-validation-modelstate-and-dataannotations.md](./lessons/L04-validation-modelstate-and-dataannotations.md)

---

## Rung 5 — [Intermediate] Composition: Layouts, Sections, Partials, View Components, Tag Helpers

**Cluster:** `_Layout.cshtml`, `@RenderBody()`, `@RenderSection(name, required: false)`, `@section`; `_ViewStart.cshtml` and `_ViewImports.cshtml` and their hierarchical application; layout and partial lookup walking up the folder tree; `<partial name="_Name" />` (the modern form) vs legacy `Html.PartialAsync`/`RenderPartialAsync`; view components (`<vc:priority-list max-priority="999" is-done="false">`, `Component.InvokeAsync`, `@addTagHelper *, {AssemblyName}`); built-in and custom tag helpers; `MapStaticAssets()` for the asset side.

**Handle:** Refactor a duplicated page chrome into a layout with an optional `scripts` section, extract a markup-only fragment into a partial, and convert one fragment that needs its own database query into a view component with an injected service. Then write a custom tag helper that replaces a bit of repeated markup, and articulate why each of the three was the right tool for its case.

**Why here:** You can now make a single page work end to end. Rung 5 is where you make the *second* page cheap. It comes before MVC deliberately: every one of these primitives works **identically in MVC and Razor Pages** — same `_ViewStart`, same `_ViewImports`, same partials, same view components, same tag helpers. Learning them as page-framework-agnostic composition is what stops you from believing they belong to one door.

The decision rule that resolves most arguments:

```mermaid
flowchart TD
    S["I have repeated UI"] --> Q1{"Is it whole-page chrome<br/>(header, nav, scripts)?"}
    Q1 -->|Yes| L["Layout + sections<br/>set via _ViewStart"]
    Q1 -->|No| Q2{"Does the fragment need<br/>its own data or services?"}
    Q2 -->|"No — caller already<br/>has the model"| P["Partial:<br/>&lt;partial name='_Name' /&gt;"]
    Q2 -->|"Yes — it must query<br/>or inject"| Q3{"Is it a full render unit<br/>with its own logic?"}
    Q3 -->|Yes| VC["View component<br/>&lt;vc:thing ... /&gt;"]
    Q3 -->|"No — it's an attribute<br/>on existing markup"| TH["Custom tag helper"]
```

The failure mode this prevents: a partial that needs data its caller does not have, so the caller fetches it and passes it down — and now every page that renders the fragment carries knowledge of the fragment's dependencies. That is exactly the case a view component exists for.

`<partial name="_Name" />` has been the modern form since 2.1; if you are writing `@await Html.PartialAsync`, you are writing 2017. On assets, note that `MapStaticAssets()` (introduced in .NET 9) is the current template default, adding build-time compression, content-hash ETags, and fingerprinting — the default Razor Pages template payload fell from 331.1 KB to 65.5 KB. `UseStaticFiles()` is **not** obsolete and is still required for assets served from disk, embedded resources, or anywhere else not known at build time.

**Lesson:** [./lessons/L05-layouts-partials-view-components-tag-helpers.md](./lessons/L05-layouts-partials-view-components-tag-helpers.md)

---

## Rung 6 — [Intermediate] MVC: Controllers, Actions, Views, Filters, Areas

**Cluster:** `AddControllersWithViews()` + `MapControllerRoute()`; conventional vs attribute routing; controllers, actions and action results; view discovery (`Views/{Controller}/{Action}.cshtml` and `Views/Shared`); `ViewData`/`ViewBag` vs a typed model; areas; the filter pipeline (authorization → resource → action → exception → result) and its Razor Pages counterpart, page filters; mixing MVC and Razor Pages in one app; the honest comparison.

**Handle:** Take one feature you already built as a Razor Page and rebuild it as an MVC controller + views in the *same* application, sharing the same layout, partials, view components and validation attributes. Then move a cross-cutting concern (logging, or a permission check) out of the actions and into a filter that applies to both.

**Why here:** By now you know the substrate, so MVC is a re-organization, not a new framework. That is the only honest way to teach the comparison — and the comparison is the point of the rung.

The facts, stated plainly because the internet is full of the opposite: both ship in the same framework; both are fully supported; both use the same model binding, validation, tag helpers, action results and filters; performance is effectively identical (do not quote benchmark figures — the defensible statement is "effectively identical"); and **they can be mixed in one app.** Neither is legacy, deprecated, in maintenance mode, or superseded by Blazor. The choice is **code organization, not capability.** Microsoft's framing: Razor Pages for page-focused and CRUD scenarios, where the handler and the markup that uses it want to live together; MVC when many views share one controller, or when you need controller-based APIs alongside your views.

The practical shape of that: a single app very often has `Pages/` for the page-shaped surfaces and `Controllers/` for the API surfaces and the genuinely multi-view features. That is a normal, supported architecture, not a compromise.

Filters are the other half of this rung. They are where MVC's structure pays off — an authorization filter, an exception filter, or a result filter expresses a cross-cutting concern once instead of in every action. The equivalent machinery exists for Razor Pages as page filters, which is a good reminder that the two doors really do share a house.

**Lesson:** [./lessons/L06-mvc-controllers-actions-views-and-filters.md](./lessons/L06-mvc-controllers-actions-views-and-filters.md)

---

## Rung 7 — [Advanced] State and the POST-Redirect-Get Loop

**Cluster:** Why HTTP statelessness forces PRG; `RedirectToPage`/`RedirectToAction` after a successful POST; `TempData` and the `[TempData]` attribute; `CookieTempDataProvider` internals (`IDataProtector` encryption, Base64Url, chunking, ~4096 bytes per cookie, deliberately uncompressed for CRIME/BREACH); `Peek` vs `Keep`; `.AddSessionStateTempDataProvider()`; session state and the fact that its cookie is **not essential by default**; choosing among URL, hidden field, TempData, session, cache and database.

**Handle:** Implement the full PRG loop with a flash message that survives exactly one redirect. Then deliberately overflow `TempData` with a large object and watch the message disappear, switch to the session provider, and finally re-solve the same problem without `TempData` at all — proving you know when it is the wrong tool.

**Why here:** Only now do you have all the pieces of a real form flow: a rendered page, bound input, validated model, and a redirect. PRG is the pattern that ties them together, and it is the first place where the *statelessness* you learned about in rung 1 stops being philosophy and becomes a bug report — "refreshing the page submits my order twice."

`TempData` is where most teams get burned, because it looks like a dictionary and behaves like a cookie. Its **default provider is cookie-based**: the payload is encrypted with `IDataProtector`, Base64Url-encoded, and chunked across cookies with a practical ceiling around **4096 bytes each**, and it is deliberately **not compressed** — compressing attacker-influenced data alongside secrets is the CRIME/BREACH class of attack. So "my flash message works locally and vanishes in production" is usually a size problem. `Peek(key)` reads without marking for deletion; `Keep(key)` (or `Keep()`) retains after a read. If the payload or the trust boundary argues for server-side storage, `.AddSessionStateTempDataProvider()` is a one-line switch — but session brings its own consideration: **session cookies are not marked essential by default**, so a GDPR consent gate can turn them off and take your state with them.

The rung's real skill is the placement decision. State that belongs in the URL should be in the URL — see [../url-as-state/_index.md](../url-as-state/_index.md) — because it is shareable, bookmarkable, and survives tabs. `TempData` is for one-shot cross-redirect messages. Session is for per-user working state you accept losing. Anything that must survive is a database row.

**Lesson:** [./lessons/L07-state-tempdata-and-post-redirect-get.md](./lessons/L07-state-tempdata-and-post-redirect-get.md)

---

## Rung 8 — [Advanced] Security: Antiforgery and Auth Integration

**Cluster:** CSRF as an attack; antiforgery tokens and the `__RequestVerificationToken` hidden field; `FormTagHelper` auto-injection and `asp-antiforgery="false"`; the three filters — `[ValidateAntiForgeryToken]`, `[AutoValidateAntiforgeryToken]`, `[IgnoreAntiforgeryToken]`; `AddControllersWithViews()` vs `AddControllers()`; `app.UseAntiforgery()` auto-registration; antiforgery options (`FormFieldName`, `HeaderName`, `SuppressXFrameOptionsHeader`, `Cookie.SecurePolicy`); cookie authentication with page/controller authorization conventions and policies; .NET 10's `IApiEndpointMetadata` and the 401/403-vs-redirect split; ASP.NET Core Identity, including its new WebAuthn/FIDO2 passkey support and auth/identity metrics.

**Handle:** Post a form from a `fetch` call and get the 400 you deserve, then fix it properly by sending the token via the configured header name. Separately, put a JSON endpoint and an HTML page behind the same cookie scheme and observe that an unauthenticated request to one redirects and to the other returns 401 — then explain which piece of metadata caused that.

**Why here:** Security arrives *after* forms and state because it is a property of the flows you just built, not a separate subsystem. You cannot reason about CSRF until you understand what a cross-site POST would do to a session your app trusts.

The default is generous and therefore easy to misunderstand: **Razor Pages are antiforgery-protected by default**, because `FormTagHelper` injects `<input name="__RequestVerificationToken" type="hidden">` into every `<form method="post">`. That is why forms "just work" — and why hand-rolled `fetch` posts suddenly don't.

The three filters differ in ways that matter:

| Filter | Validates | Use |
|---|---|---|
| `[ValidateAntiForgeryToken]` | **all** verbs, including GET | targeted, rarely the right global default |
| `[AutoValidateAntiforgeryToken]` | unsafe verbs only (POST/PUT/PATCH…); skips GET/HEAD/OPTIONS/TRACE | the recommended controller-wide or global default |
| `[IgnoreAntiforgeryToken]` | nothing — overrides either of the above | deliberate, narrow exceptions |

Applying `[ValidateAntiForgeryToken]` globally is a classic self-inflicted outage: it validates GET too. Note also that **`AddControllersWithViews()` enables antiforgery support and `AddControllers()` does not**, and that `app.UseAntiforgery()` is auto-registered by `MapRazorPages()`, `MapControllerRoute()`, `AddMvc()` and `AddRazorComponents()` — but must be added explicitly if you want Minimal-API form binding.

On auth, the .NET 10 change to know is `IApiEndpointMetadata`. Cookie authentication historically redirected *everything* to the login page, which is nonsense for a JSON caller. Now cookie auth returns **401/403 for known API endpoints** (`[ApiController]`, JSON-bodied Minimal APIs, `TypedResults`, SignalR) while **HTML page endpoints still redirect** — with `CookieAuthenticationOptions.Events.OnRedirectToLogin` available to override. In a mixed Pages+API app, that is exactly the behavior you want, and knowing it exists saves a long debugging session. Deeper auth mechanics live in [../web-auth/_index.md](../web-auth/_index.md).

**Lesson:** [./lessons/L08-antiforgery-and-auth-integration.md](./lessons/L08-antiforgery-and-auth-integration.md)

---

## Rung 9 — [Expert] The Client Boundary: ViewModels, MVVM's Real Home, and Islands

**Cluster:** Per-view presentation models as a deliberate layer; mapping cost and where to pay it; what MVVM actually is (`INotifyPropertyChanged`, two-way binding, commands) and where it actually lives (WPF, WinUI, .NET MAUI, Uno; `CommunityToolkit.Mvvm` 8.4.2, UI-framework-agnostic, source-generator-based — `ObservableObject`, `RelayCommand`, `AsyncRelayCommand`); why that pattern does **not** transfer to server rendering; designing a JS-framework island with an explicit data contract; embedding Razor components in an existing MVC/Razor Pages app the documented way; the documented limits of that path.

**Handle:** Design a view model for a genuinely awkward page — one whose data spans three entities and needs formatting decisions — and defend every property against "why not just pass the entity?" Then add one interactive island to that page: mount a JS component against a JSON payload rendered into a `data-` attribute or `<script type="application/json">`, and separately embed a Razor component, and write down which you would ship and why.

**Why here:** This rung requires everything below it. You cannot judge where a presentation model belongs until you have felt binding, validation, and composition; you cannot scope an island until you understand what the server render already gives you for free.

**Say the MVVM part out loud, because the guide's title invites confusion.** MVVM is a **client-side .NET pattern**. It exists because a long-lived UI object graph needs to stay in sync with a long-lived state object graph, and `INotifyPropertyChanged` plus two-way binding is the mechanism. Microsoft's library for it is `CommunityToolkit.Mvvm` (current stable 8.4.2, March 2026), and it targets WPF, WinUI, .NET MAUI and Uno. In server-rendered ASP.NET Core there is **no two-way binding and no notification loop** — the server renders once and forgets. So when a Razor Pages or MVC codebase says "ViewModel," it means a **per-view DTO / presentation model**, and nothing more. That is a genuinely valuable thing, and the rung teaches it seriously. What it is not is MVVM. Do not import commands, observables, or a "ViewModel layer" architecture on the strength of a shared word.

```mermaid
flowchart LR
    subgraph CLIENT["Client-side .NET — MVVM genuinely applies"]
        V1["View (XAML)"] <-->|"two-way binding"| VM1["ViewModel<br/>INotifyPropertyChanged"]
        VM1 --> M1["Model"]
    end
    subgraph SERVER["Server-rendered ASP.NET Core — MVVM does not"]
        M2["Domain / entities"] --> VM2["ViewModel<br/>= per-view DTO"]
        VM2 -->|"one-way, once"| V2["Razor view"]
        V2 -->|"new HTTP request"| M2
    end
```

The right-hand box has no back-arrow from view to ViewModel. That missing arrow *is* the argument.

When a page genuinely needs interactivity, you add an **island** deliberately: a bounded region with a stated data contract, not a creeping rewrite. Two supported shapes. A JS/framework mount point — render JSON into the page, mount the component against a known element, and treat the contract as an API you version. Or a **Razor component**, which in .NET 10 you embed into an existing MVC or Razor Pages app using the **Blazor Server** model: `_Imports.razor`; `builder.Services.AddServerSideBlazor();`; `app.MapBlazorHub();`; the **Component Tag Helper** `<component type="typeof(X)" render-mode="ServerPrerendered" />` (using `Microsoft.AspNetCore.Mvc.Rendering.RenderMode`); `<component type="typeof(HeadOutlet)" ... />` and `<base href="~/" />` in `_Layout.cshtml`; and `app.MapFallbackToPage("/_Host")` as the last, lowest-priority route if you want routable components. In .NET 10+ the Blazor script is served automatically as a fingerprinted, compressed static web asset when the project contains at least one `.razor` file (force it with `<RequiresAspNetWebAssets>true</RequiresAspNetWebAssets>`).

Know the documented limits before you commit: components **cannot be dynamically rendered after app start**, they **cannot use view/page-specific features such as partial views or sections**, and rendering server components from a static HTML page is unsupported. That last constraint list is often what decides the JS-island-vs-Razor-component question for a page that leans heavily on sections and partials.

One thing to *not* assert either way: whether the newer `@rendermode` / `RenderMode.InteractiveServer|InteractiveWebAssembly|InteractiveAuto` modes work inside `.cshtml` in a non-Blazor-Web-App project. Microsoft's .NET 10 integration article documents only the Component Tag Helper + `MapBlazorHub()` path. If you need to know, prototype it in your own solution rather than trusting a blog.

**Lesson:** [./lessons/L09-viewmodels-mvvm-and-client-islands.md](./lessons/L09-viewmodels-mvvm-and-client-islands.md)

---

## Rung 10 — [Master] Judgment: Architecture, Testing Strategy, and Evolution

**Cluster:** Choosing per-surface between Razor Pages, MVC, islands and a separate SPA, and writing the rationale down; organizing a large `Pages/` tree with areas and shared conventions; the layered test strategy — PageModels and controllers as plain unit-testable classes, plus `Microsoft.AspNetCore.Mvc.Testing` and `WebApplicationFactory<TEntryPoint>` for integration; making `Program` reachable (`public partial class Program { }` under top-level statements) and consuming via `IClassFixture<WebApplicationFactory<Program>>`; testing through antiforgery; an upgrade posture toward `ASPDEPR*` obsoletions; static-asset and JSON-pipeline changes; knowing what you cannot claim.

**Handle:** Write a two-page decision record for a real (or realistic) codebase: which surfaces are Razor Pages, which are MVC, where islands are permitted and what contract they must publish, what the test pyramid looks like, and what the team does when a `TreatWarningsAsErrors` build starts failing on an `ASPDEPR` code. Then implement enough of the test layer to prove the strategy is executable, including one integration test that successfully posts a form with a valid antiforgery token.

**Why last:** Everything below is knowledge; this is calibration. The distinguishing skill is not knowing more features — it is knowing which decisions are *organizational* (and therefore should be made once, written down, and applied consistently) versus *technical* (and therefore have a defensible right answer).

**The architecture call.** The Pages-vs-MVC decision is organizational: same framework, same primitives, effectively identical performance, freely mixable. So decide it on team shape and code locality, not on a claimed capability gap — and resist quoting performance numbers, because the honest sourceable statement is "effectively identical." The genuinely technical calls are elsewhere: whether a surface needs client state at all, where the state lives (rung 7), where the trust boundary sits (rung 8), and how much client machinery a page earns (rung 9). A good decision record makes the organizational choices boring so the technical ones get the attention.

**The test strategy.** Two layers, both cheap. PageModel and controller classes are plain classes — construct them, hand them fakes, call `OnPostAsync`, assert on the returned `IActionResult`. Above that, `WebApplicationFactory<Program>` boots the real app in-memory with the real pipeline: real routing, real filters, real antiforgery, real DI. It requires `Program` to be reachable, which under top-level statements means adding `public partial class Program { }`, and is typically consumed via `IClassFixture<WebApplicationFactory<Program>>`. Microsoft's own documentation notes there is **virtually no configuration difference between testing a Razor Pages app and an MVC app** — another consequence of the shared substrate. The characteristic first failure is a 400 on a POST because your test client did not carry an antiforgery token; solving that properly (fetch the page, extract the token, post it back) rather than by disabling the protection is a good proxy for whether the team understands rung 8. Broader framing in [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) and [../testing-strategy/_index.md](../testing-strategy/_index.md).

**The evolution posture.** .NET 10 is LTS through November 14, 2028; .NET 9 and .NET 8 both reach end of support on November 10, 2026. Upgrades will surface obsoletions, and the mature response is a posture rather than a scramble. Know the current set: `ASPDEPR003` for Razor runtime compilation (move to build-time compilation plus Hot Reload), `ASPDEPR004` for `WebHostBuilder`/`IWebHost`/`WebHost` (move to `WebApplicationBuilder`; the `Startup.cs` + `IWebHostBuilder` shape is legacy), and `ASPDEPR002` for `WithOpenApi()` if you have API endpoints alongside your pages. No removal version has been announced for any of them — the docs say "a future release," and quoting a specific version is inventing a fact. Also plan for `MapStaticAssets()` as the template default while keeping `UseStaticFiles()` where assets are not build-known, and audit custom `JsonConverter`s for `Utf8JsonReader.HasValueSequence` given the `PipeReader` change.

**Knowing what you cannot claim** is part of this rung. Do not describe Razor Pages or MVC as legacy or superseded by Blazor — nothing supports it, and both are actively documented. Do not present .NET 11 behavior (including its automatic CSRF middleware) as available; it has not shipped. Do not quote template-shipped jQuery versions or Pages-vs-MVC benchmarks. An architect who marks the edge of their own knowledge is more useful than one who fills it in confidently.

**Lesson:** [./lessons/L10-architecture-testing-and-evolution.md](./lessons/L10-architecture-testing-and-evolution.md)

---

## Where to go next

- [../csharp-dotnet/_index.md](../csharp-dotnet/_index.md) — the language, runtime, hosting model, DI and EF Core underneath all of this.
- [../web-auth/_index.md](../web-auth/_index.md) — cookies, sessions, tokens and identity in depth.
- [../forms-at-scale/_index.md](../forms-at-scale/_index.md) — form design and validation UX beyond a single framework.
- [../owasp-top-10/_index.md](../owasp-top-10/_index.md) — CSRF, XSS and the encoding defaults from rung 1 in their wider context.
- [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) — where `WebApplicationFactory` fits in a full test strategy.
- [./rubric.md](./rubric.md) — score yourself and pick the next rung.
