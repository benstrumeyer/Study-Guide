# Razor Pages, MVC & MVVM — Dictionary

Every term this guide uses, defined plainly. Entries are alphabetical by the term's first meaningful letter (leading `@`, `[`, `_`, and `.` are ignored for sorting). Kept brief — one or two sentences, with a code fragment inline only where it clarifies meaning.

---

## A

**Action** — A public method on a controller that the routing system can select and invoke in response to a matching request. It's MVC's equivalent of a Razor Pages handler method, except named by ordinary C# convention rather than the `On{Verb}[Handler]` pattern.

**Action filter** — A filter that brackets the action method itself: it sees the bound, validated arguments on the way in and the action result on the way out.

**[ApiController]** — A controller attribute that turns on API-oriented behaviors, including an automatic 400 response with a `ProblemDetails` body when `ModelState` is invalid. That automatic 400 is specific to `[ApiController]` endpoints — a plain Razor Page or MVC view controller gets no such freebie and must check `ModelState.IsValid` itself.

**AddControllers()** — The leaner DI registration for API-only controllers. It does not include the view-rendering or antiforgery-support machinery that `AddControllersWithViews()` adds.

**AddControllersWithViews()** — The DI registration for controllers that also need view rendering, tag helpers, and antiforgery support — the call an app reaches for when it renders HTML rather than serving pure JSON.

**AddRazorPages() / MapRazorPages()** — The pair of calls that turn on Razor Pages: `AddRazorPages()` registers the required services during startup, and `MapRazorPages()` wires the Razor Pages endpoints into the routing system.

**AddServerSideBlazor()** — The service registration that enables the Blazor Server hosting model, one of the two supported ways to embed a Razor component into an existing MVC or Razor Pages app.

**.AddSessionStateTempDataProvider()** — A one-line configuration call that swaps `TempData`'s storage from the default cookie-based provider to a session-based one, keeping the same dictionary-style API while moving the actual payload server-side.

**Antiforgery token** — A secret value, distinct from the session or auth cookie, that's delivered into a page's markup and must be sent back on unsafe requests. A cross-site attacker's page can trigger a request to your site but cannot read markup served from your origin, so it cannot supply this value — which is exactly what defeats CSRF.

**Area** — A way of partitioning an ASP.NET Core app into a self-contained `Controllers`/`Views`/`Pages` subtree with its own routing namespace, used for genuinely separate sections of a large application (an admin section, say).

**ASP.NET Core Identity** — The framework's built-in membership system for user accounts, password hashing, and login flows, including newer support for WebAuthn/FIDO2 passkeys as an alternative to password login.

**ASPDEPR codes** — The family of compiler warning codes ASP.NET Core emits when you use an obsoleted API — for example `ASPDEPR003` for Razor runtime compilation, or `ASPDEPR004` for the older `WebHostBuilder`/`Startup.cs` hosting shape. Each points at a documented replacement; none of them carry an announced removal version.

**asp-for** — The tag helper that generates a form control's `name`, `id`, input `type`, and validation attributes from a strongly-typed C# expression, keeping the rendered `name` in sync with the property the model binder will later parse it into.

**asp-validation-for** — The tag helper that renders a placeholder for one specific property's validation error message.

**asp-validation-summary** — The tag helper that renders a list of all current validation errors, commonly used for cross-field errors that don't belong to a single field.

**Attribute routing** — Routing declared directly on a controller or action with attributes such as `[Route(...)]`, `[HttpGet(...)]`, or `[HttpPost(...)]`, used when a URL needs to deviate from the conventional route pattern.

**AutoValidateAntiforgeryToken (`[AutoValidateAntiforgeryToken]`)** — A filter that validates the antiforgery token only on unsafe verbs (POST, PUT, PATCH, and similar), skipping GET/HEAD/OPTIONS/TRACE. This is the recommended default when you want antiforgery checking applied controller-wide or globally.

---

## B

**BindNever (`[BindNever]`)** — An attribute that excludes a property from model binding entirely, regardless of whether the request supplies a matching name. Used to hard-block a sensitive property even on a type that's otherwise bound directly.

**BindProperty (`[BindProperty]`)** — The attribute that marks a `PageModel` property to be populated by the model binder before any handler method runs. It binds on non-GET verbs only by default.

**BindRequired (`[BindRequired]`)** — An attribute that causes model-state validation to record an error if no value was found for a property during binding, rather than silently leaving it at its default value.

**Binding source / precedence** — The ordered set of places the model binder looks for a value with a matching name — form values, then route values, then query string values — used when more than one source could supply the same name.

**Blazor Server** — The hosting model used, in .NET 10, to embed interactive Razor components into an existing MVC or Razor Pages app: the component's C# runs on the server, and updates are pushed to the browser over a persistent connection rather than shipped as a static HTML string.

**Build-time compilation** — The default and current model where `.cshtml` files are compiled into ordinary C# classes as part of the normal project build, before the app ever handles a request. By the time the app runs, "rendering a view" means invoking a compiled method, not parsing a text file.

---

## C

**Code block (`@{ }`)** — A region of ordinary C# statements inside a Razor file that execute but don't themselves print anything, used to stage local variables or run logic before you reference the result elsewhere in the file.

**Component Tag Helper** — The `<component type="typeof(X)" render-mode="..." />` markup used to embed a Razor component into an existing `.cshtml` page under the Blazor Server integration model.

**CommunityToolkit.Mvvm** — Microsoft's library implementing the MVVM machinery for client-side .NET UI frameworks (WPF, WinUI, .NET MAUI, Uno): source-generator-based, providing base types like `ObservableObject` and command types like `RelayCommand` / `AsyncRelayCommand`. It has no role in server-rendered ASP.NET Core.

**Conventional routing** — A single route template (typically something like `{controller=Home}/{action=Index}/{id?}`), registered once, that maps most controller actions to a URL without any per-action routing declaration.

**Controller** — A class, conventionally suffixed `Controller`, that groups a family of related action methods — MVC's organizational unit, playing the role that a single `.cshtml` + `PageModel` pair plays for a Razor Page.

**Cookie authentication** — The authentication scheme where a server-issued cookie identifies the caller on every subsequent request; the natural pairing for a forms-based, server-rendered app.

**Cookie.SecurePolicy** — An antiforgery (and cookie-in-general) configuration option controlling whether the cookie is only sent over HTTPS.

**CookieTempDataProvider** — The default storage mechanism for `TempData`: values are serialized, encrypted, Base64Url-encoded, and written into one or more cookies, chunked if needed, with a practical ceiling around 4096 bytes per cookie.

**CRIME/BREACH** — A class of attack that infers the content of a secret by observing how a response's compression ratio changes as an attacker varies bytes they control alongside it. It's the reason `TempData`'s cookie payload is deliberately left uncompressed.

**Cross-site scripting (XSS)** — A vulnerability class where unescaped, user-controlled content is rendered as live markup or script and executes in another user's browser. Automatic HTML encoding is Razor's primary defense against it.

**CSRF (Cross-Site Request Forgery)** — An attack where a malicious page causes a victim's browser to send a state-changing request to a site the victim is already authenticated to, relying on the browser attaching cookies automatically regardless of which page triggered the request.

**Custom ValidationAttribute** — A subclass of `ValidationAttribute` implementing a reusable, attribute-shaped validation rule of your own, applied to a property the same way you'd apply a built-in attribute like `[Required]`.

---

## D

**Data contract (for an island)** — The named, stable shape of the payload crossing from a server-rendered page into an interactive island's client-side code — treated with the same versioning discipline you'd give an API response, not as an incidental object shape that happens to work today.

**DataAnnotations** — The `System.ComponentModel.DataAnnotations` namespace of attributes (`[Required]`, `[StringLength]`, `[Range]`, `[EmailAddress]`, and others) used to declare validation rules directly on model properties.

**data-val-* attributes** — HTML attributes emitted by `asp-for` (and related tag helpers), derived from a property's DataAnnotations rules, that jQuery Unobtrusive Validation reads to know what to check on the client.

**Decision record** — A short, written document capturing an organizational choice — which surfaces use Razor Pages versus MVC, where interactive islands are permitted — along with its rationale, so the choice is made once and applied consistently instead of re-argued per feature.

**Directive** — A Razor-specific instruction — `@model`, `@using`, `@inject`, `@functions` — that configures the file's generated class rather than producing output at the point it appears in the markup.

---

## E

**Endpoint** — In ASP.NET Core, a route-matched unit of work that handles an HTTP request. A Razor Page and a controller action are both, ultimately, endpoints — carrying metadata such as authorization policies that middleware reads before invoking them.

**Essential cookie** — A cookie an app has explicitly marked as required for baseline function, exempting it from being disabled by a non-essential-cookie consent opt-out. The session cookie is **not** essential by default, which means a declined cookie-consent prompt can take session-backed state with it.

**Exception filter** — A filter that runs only when the action (or an inner filter) throws; the central place to translate an exception into a consistent response.

**Explicit expression (`@(...)`)** — The parenthesized form of a Razor expression, used whenever the expression contains operators or anything else that would otherwise confuse the simpler implicit-expression parsing (`@item.Price * item.Quantity` prints the price and then the literal text `* item.Quantity`; `@(item.Price * item.Quantity)` evaluates the whole thing).

---

## F

**File-system routing** — The convention by which a Razor Page's default URL is derived directly from its file path under the `Pages` folder, with no explicit route registration required.

**Filter** — Code that runs around one or more actions (or, for Razor Pages, handlers) without living inside any of them, applicable at action, controller, or global scope — the mechanism for expressing a cross-cutting concern (logging, a permission check) once instead of duplicating it everywhere it's needed.

**FromQuery / FromRoute / FromForm (`[FromQuery]`, `[FromRoute]`, `[FromForm]`)** — Attributes that pin a parameter's model-binding source explicitly, bypassing the default form-then-route-then-query precedence search.

**@functions** — A Razor directive block (`@functions { ... }`) that declares members — methods, small helper types — which become part of the view's generated class, callable from anywhere in the file, as distinct from a code block that runs inline as the page renders.

---

## H

**Handler method** — A method on a `PageModel` following the `On{Verb}[HandlerName][Async]` naming convention, selected by the framework based on the request's HTTP verb and, optionally, a handler name supplied via the route or query string.

**HeadOutlet** — A special Razor component you can embed with the Component Tag Helper so embedded components can push updates — a page title, for instance — into the surrounding page's `<head>`.

**Hot Reload (.NET)** — The current, recommended mechanism for seeing `.cshtml` and C# edits reflected in a running app during development without a full manual rebuild-and-restart — and without giving up build-time compilation the way the older runtime-compilation package did.

**HTML encoding** — Converting characters with special meaning in HTML (`<`, `>`, `&`, and others) into escaped entity forms (`&lt;`, `&gt;`, `&amp;`) so a browser renders them as literal text instead of interpreting them as markup. Razor does this automatically for every `@expression` printed in a text position.

**Html.Raw / IHtmlContent** — The deliberate escape hatch that tells Razor to write a string into the output without HTML-encoding it. Appropriate only for content you've already established, through some other mechanism, is safe to render unescaped.

**HtmlHelperOptions.ClientValidationEnabled** — A configuration knob that turns off the emission of client-side `data-val-*` validation attributes globally, if you want validation enforced server-side only.

---

## I

**IApiEndpointMetadata** — Endpoint metadata that lets cookie authentication distinguish an API endpoint from an HTML page endpoint at the point of an unauthenticated request, choosing a 401/403 response for the former and a login redirect for the latter, inside one mixed application.

**IClassFixture<WebApplicationFactory<Program>>** — The common xUnit pattern for sharing a single in-memory `WebApplicationFactory` instance across every test in a test class, avoiding the cost of booting the whole app for each individual test.

**IDataProtector** — ASP.NET Core's built-in data-protection API, used by default to encrypt `TempData`'s cookie payload so it can't be read or tampered with on the client.

**IgnoreAntiforgeryToken (`[IgnoreAntiforgeryToken]`)** — A filter that disables antiforgery validation on the action it's applied to, overriding either of the other two antiforgery filters. Reserved for deliberate, narrow exceptions.

**Implicit expression** — `@` followed directly by a simple dotted C# expression (`@user.Name`), printed HTML-encoded in place. Razor's implicit-expression parsing is deliberately conservative — it consumes a dotted identifier chain and stops there, which is why anything with operators needs an explicit expression instead.

**Implicit required (from non-nullable reference types)** — Server-side behavior, active when nullable reference types are enabled project-wide, where a non-nullable reference-type property is treated as required without the `[Required]` attribute being written explicitly — and without a matching client-side hint, so the field can look optional in the browser while being mandatory on the server.

**@inject** — A Razor directive that pulls a service out of dependency injection and exposes it as a typed property usable directly in the view. Meant for view-only concerns like formatting or feature-flag checks, not for smuggling business logic into a template.

**Input model** — A type shaped to contain only the fields a given form is meant to accept, used as the model-binding target instead of a domain entity, so fields the entity has but the form shouldn't expose simply have no property for a value to bind into.

**INotifyPropertyChanged** — The interface an MVVM ViewModel implements to announce that one of its properties changed, so a two-way-bound view can react. Part of the client-side .NET UI machinery that has no counterpart in server rendering.

**Island** — A deliberately bounded, interactive region of an otherwise server-rendered page, given an explicit data contract and surrounded by ordinary, once-rendered HTML — added as a stated decision, not a creeping rewrite.

**IValidatableObject** — An interface a model can implement to run custom validation logic, typically a cross-field check, via a `Validate(ValidationContext)` method evaluated alongside DataAnnotations rules.

---

## J

**jQuery Unobtrusive Validation** — The client-side JavaScript library that scans the DOM for `data-val-*` attributes and drives live, in-browser validation feedback based on them. A real UX layer, but one a raw HTTP request (a `curl`, say) ignores entirely — it does not replace server-side validation.

---

## K

**Keep** — A `TempData` call that re-marks an already-read (or about-to-expire) value as retained, extending its lifetime by one more redirect. Callable for a single key, or with no arguments to retain everything currently loaded.

---

## L

**Layout** — The shared page frame (conventionally `_Layout.cshtml`) containing a render-body call — the slot where a using page's own content is injected. Typically assigned once, in `_ViewStart.cshtml`, rather than per page.

**Layout/partial lookup walk** — The process by which the Razor view engine resolves a layout or partial by name: checking the current folder, then walking upward through a conventional shared location at each level until it finds a match.

---

## M

**MapBlazorHub()** — The endpoint-mapping call that wires up the persistent connection Blazor Server components use to communicate with the server.

**MapFallbackToPage("/_Host")** — A low-priority fallback route registration used when you want Razor components to be independently routable, rather than only embeddable inside existing pages.

**MapStaticAssets()** — The current template default for serving build-time-known static assets, adding compression, content-hash ETags, and fingerprinting on top of what a plain static-file server provides. It does not replace `UseStaticFiles()`, which remains required for assets not known at build time.

**MaxModelValidationErrors / MaxValidationDepth** — Configuration limits on the model-validation pipeline: a ceiling on how many validation errors get recorded, and a ceiling on how deeply nested an object graph the validator will walk, both meant to bound pathological input.

**Middleware pipeline** — The ordered chain of request-processing components (routing, authentication, antiforgery, and more) that every request passes through before reaching a Razor Page handler or controller action, and that the response passes back through on the way out.

**Model** — The generated property on a Razor view or page holding the actual object instance passed to this particular render, as opposed to `@model`, which is the compile-time declaration of that property's type.

**@model** — A Razor directive, written at the top of a file, that declares the strongly-typed shape of data the view expects to receive. It's a compile-time declaration; reading a property that doesn't exist on the declared type is a build error, not a runtime surprise.

**Model binding** — The convention-driven process by which the framework populates C# handler parameters or bound properties from named values found in a request's form body, route values, or query string. Identical in Razor Pages and MVC.

**ModelState** — The dictionary-like object populated during model binding that holds every submitted value and every validation failure recorded against it, keyed by property name. Read via `ModelState.IsValid`; written to directly via `ModelState.AddModelError` for rules that don't map onto a single attribute.

**MVVM (Model-View-ViewModel)** — A client-side .NET UI pattern, built on `INotifyPropertyChanged`, two-way data binding, and command objects, used to keep a long-lived view and a long-lived ViewModel object continuously synchronized. It lives in WPF, WinUI, .NET MAUI, and Uno; server-rendered ASP.NET Core has no two-way binding loop for it to apply to, so the word "ViewModel" there means something narrower — a per-view DTO.

---

## N

**Named handler** — A handler distinguished from a page's default handler by a name (`JoinList` in `OnPostJoinListAsync`), invoked by naming it explicitly in the form or the URL. Used when a single page needs to support more than one distinct POST action.

---

## O

**OnRedirectToLogin** — A cookie-authentication event you can override to customize what happens when an unauthenticated request hits a page endpoint, instead of the default login-page redirect.

**Overposting** — The vulnerability where a POST body includes a field the rendered form never offered, and that field binds anyway because the bound type happens to have a matching settable property. Mitigated by binding onto a purpose-built input model rather than a domain entity directly.

---

## P

**@page** — The directive that makes a `.cshtml` file a routable Razor Page; without it as the file's first line, the same file is an ordinary view, renderable only by something else, not directly routable. It also accepts a route template argument to override the file-system-derived route.

**Page filter** — The Razor Pages equivalent of MVC's filter pipeline, addressed to page handlers instead of controller actions, following the same authorization / around-the-handler / around-the-result shape.

**PageModel** — The base class a Razor Page's code-behind class derives from, hosting the page's handler methods and the properties its markup binds to.

**Partial view** — A markup-only `.cshtml` fragment with no code-behind, rendered by its caller and handed whatever model it needs. It cannot fetch its own data — only render what it's given.

**Passkey (WebAuthn/FIDO2)** — A device-bound authenticator used as an alternative to password login, supported by ASP.NET Core Identity.

**Peek** — A `TempData` read that returns a value without marking it for deletion, letting you inspect it without spending its one-shot lifetime.

**PipeReader-based JSON deserialization** — The underlying mechanism MVC and Minimal APIs use for reading JSON request bodies as of .NET 10, replacing an older stream-based approach. Custom `JsonConverter` implementations may need updating to handle it correctly.

**POST-Redirect-GET (PRG)** — The pattern where a POST handler's success path ends by issuing a redirect to a GET endpoint rather than rendering a view directly, so that a browser refresh re-runs a safe GET instead of resubmitting the original POST.

**public partial class Program { }** — The one-line addition needed to make a top-level-statements entry point a reachable type, required for `WebApplicationFactory<Program>` to compile against and boot it in tests.

---

## R

**Razor runtime compilation** — An older, opt-in package that recompiled `.cshtml` views on the fly at request time instead of at build time. Obsolete as of .NET 10, and known to disable Hot Reload while active — the two solve overlapping problems, but Hot Reload is the current, supported mechanism.

**Reconciliation** — The single-page-application concept of diffing a new desired UI state against previously rendered client-side state and patching only what changed. It explicitly does not apply to Razor's server-render model, which holds no persistent client-side framework state to diff against — the server just renders a new HTML string from scratch.

**RedirectToAction** — MVC's navigation call for redirecting to an action, optionally on another controller — the MVC-side mechanism that closes the loop in POST-Redirect-GET.

**RedirectToPage** — Razor Pages' navigation call for redirecting to another page by its path — the Razor Pages-side mechanism that closes the loop in POST-Redirect-GET.

**Remote (`[Remote]`)** — A DataAnnotations attribute that points the client-side validator at a server endpoint for checks that need a round trip, classically a uniqueness check. A UX convenience only — it is not a substitute for enforcing the same rule server-side at save time.

**RenderMode** — An enum (from `Microsoft.AspNetCore.Mvc.Rendering`) supplying values such as `ServerPrerendered` for the Component Tag Helper's `render-mode` attribute when embedding a Razor component into a page.

**RequestVerificationToken (`__RequestVerificationToken`)** — The conventional hidden form field name the `FormTagHelper` uses to carry the antiforgery token on a rendered `<form method="post">`.

**RequiresAspNetWebAssets** — A project setting that forces the Blazor client script to be served even in a project layout where it wouldn't otherwise be detected automatically.

**Resource filter** — A filter that wraps the broadest span of the request pipeline, from just after authorization through result-writing, able to short-circuit a request before model binding even runs.

**Result filter** — A filter that brackets the writing of an action's result to the response body — useful for adding response headers or otherwise touching the outgoing response uniformly.

**Route template** — The string argument to `@page` (or to an MVC route attribute) that customizes or overrides the routing pattern the framework would otherwise derive by convention.

---

## S

**Section** — A named, optional slot in a layout, filled from a page and rendered only where the layout requests it — used almost exclusively for page-specific script blocks that must load after shared scripts.

**Session state** — Server-side, per-user storage keyed by a session-identifier cookie, suitable for working state you're willing to lose on expiry, app restart, or a declined cookie-consent prompt.

**SupportsGet** — The opt-in flag on `[BindProperty(SupportsGet = true)]` that allows a property to bind from a GET request's route or query values. Documented as a deliberate overposting mitigation when left off, which is the default.

**SuppressXFrameOptionsHeader** — An antiforgery configuration option controlling whether the framework automatically adds an `X-Frame-Options` header alongside its antiforgery protections.

---

## T

**Tag helper** — A C# class that participates in how an HTML element renders inside Razor markup — adding attributes, wrapping content, or transforming the element outright. `asp-for` and the partial tag helper are built-in examples; custom ones are also possible.

**TempData** — A dictionary-shaped API for carrying a value across exactly one redirect, backed by default by an encrypted cookie, and read-once by design unless you explicitly `Keep` it.

**Top-level statements** — The C# program shape where a file's executable code runs directly without an explicit `Main` method or enclosing class, the modern default for an ASP.NET Core `Program.cs`. It's why making `Program` reachable for integration testing needs the explicit `public partial class Program { }` addition.

**TreatWarningsAsErrors** — An MSBuild setting that promotes compiler warnings — including `ASPDEPR` obsoletion warnings — to build failures, turning an ignorable warning into a forced, scheduled fix.

**Transition character (`@`)** — The single symbol that switches the Razor parser between literal-HTML mode and C#-expression/statement mode. The parser automatically switches back to HTML mode wherever the C# construct that follows naturally ends — you never explicitly "close" an `@`.

---

## U

**UseAntiforgery()** — The middleware registration that performs antiforgery validation. It's auto-registered by the calls that wire up Razor Pages, MVC controller routes, and Razor components, but must be added explicitly for form binding on Minimal APIs.

**UseStaticFiles()** — The middleware that serves static assets from disk, embedded resources, or any location not known at build time. Not obsolete — it remains required alongside `MapStaticAssets()` for anything the newer, build-time-aware asset pipeline can't cover.

---

## V

**ValidateAntiForgeryToken (`[ValidateAntiForgeryToken]`)** — A filter that validates the antiforgery token on every verb it's applied to, including GET. Rarely the right choice as a blanket default, because it will reject GET requests that never carried a token to begin with.

**View component** — A class-plus-view pair with its own invoke method and constructor-injected dependencies, able to fetch or compute its own data independent of the calling page. Reached for when a UI fragment needs data or services its caller doesn't already have.

**View discovery** — The convention MVC uses to locate the `.cshtml` file for a view result with no explicit view name: first the controller's own view folder, then a shared folder, in that order.

**View model (per-view sense)** — A plain C# class shaped for exactly one view's rendering needs — the fields it needs, already formatted, drawn from one or more entities. Not a base class or interface requirement, just a deliberately written class. This is what "ViewModel" means in a Razor Pages or MVC codebase, and it is a different thing from MVVM's ViewModel.

**ViewData / ViewBag** — A string-keyed dictionary of loosely-typed values passed from a controller (or PageModel) into a view; `ViewBag` is the same underlying storage accessed through a dynamic wrapper. Contrast with a strongly-typed model passed directly into the view.

**_ViewImports.cshtml** — A conventionally named file that applies shared directives — namespace declarations, tag helper imports — hierarchically to every Razor file in and beneath its folder. Behaves identically whether the folder is under `Pages/` or `Views/`.

**_ViewStart.cshtml** — A conventionally named file that runs shared setup code — typically assigning the layout — hierarchically for every Razor file in and beneath its folder. Behaves identically in MVC and Razor Pages.

---

## W

**WebApplicationFactory\<TEntryPoint\>** — The integration-testing type that boots a real ASP.NET Core application in memory, with the real routing, filter, model-binding, antiforgery, and dependency-injection pipeline intact — as opposed to a plain unit test that constructs a `PageModel` or controller by hand.

---

*This dictionary tracks the terms used across this guide's ten lessons. For the route-up narrative that ties them together, see [./concepts.md](./concepts.md).*
