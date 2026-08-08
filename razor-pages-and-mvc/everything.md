Razor Pages And Mvc. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/high-level-lesson.md)
5. [Razor Syntax And The Render Model](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L01-razor-syntax-and-the-render-model.md)
6. [Razor Pages Page Model And Handlers](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L02-razor-pages-page-model-and-handlers.md)
7. [Model Binding And The Form Round Trip](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L03-model-binding-and-the-form-round-trip.md)
8. [Validation Modelstate And Dataannotations](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L04-validation-modelstate-and-dataannotations.md)
9. [Layouts Partials View Components Tag Helpers](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L05-layouts-partials-view-components-tag-helpers.md)
10. [Mvc Controllers Actions Views And Filters](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L06-mvc-controllers-actions-views-and-filters.md)
11. [State Tempdata And Post Redirect Get](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L07-state-tempdata-and-post-redirect-get.md)
12. [Antiforgery And Auth Integration](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L08-antiforgery-and-auth-integration.md)
13. [Viewmodels Mvvm And Client Islands](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L09-viewmodels-mvvm-and-client-islands.md)
14. [Architecture Testing And Evolution](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/lessons/L10-architecture-testing-and-evolution.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/razor-pages-and-mvc/dictionary.md)


Part 1. Index.

Razor Pages, MVC & MVVM in ASP.NET Core.
Server rendered ASP.

The ladder.
Razor Syntax and the Server Render Model, Read and write Razor: the @ transition, expressions, code blocks, control flow, @model/@using/@inject, HTML encoding by default, and the build time compilation model with Hot Reload as the dev loop.
Razor Pages: @page, PageModel, and Handlers, Wire up Razor Pages, understand that @page is what makes a file a page, master file system routing and route template overrides, and write On Verb Handler Async handlers including named handlers and redirects.
Model Binding and the Form Round Trip, Trace a value from an HTML input through model binding into C and back into rendered HTML: binding sources and precedence, BindProperty, the non GET default and SupportsGet, asp for, and overposting.
Validation: ModelState, DataAnnotations, and the Client Layer, The classic ModelState + DataAnnotations pipeline, the ModelState.IsValid check, validation tag helpers, jQuery Unobtrusive Validation as a UX layer only, and the three server side extension points.
Composition: Layouts, Sections, Partials, View Components, Tag Helpers, Build UI out of the right primitive: layouts and sections, hierarchical ViewStart/ ViewImports, the modern partial tag helper, view components for fragments with their own dependencies, and custom tag helpers.
MVC: Controllers, Actions, Views, Filters, and the Pages vs MVC Choice, The controller/action/view shape, routing and view discovery, areas, the filter pipeline, and the honest comparison: same framework, same primitives, freely mixable, the choice is code organization.
State and the POST Redirect Get Loop, Why PRG exists, TempData's real cookie based mechanics and size ceiling, Peek vs Keep, the session provider, and deciding where a given piece of state actually belongs.
Security: Antiforgery and Auth Integration, CSRF and how the framework defends against it by default, the three antiforgery filters and their distinct semantics, the AddControllers vs AddControllersWithViews difference, and cookie auth in a mixed pages plus API app.
The Client Boundary: ViewModels, MVVM's Real Home, and Islands, Design per view presentation models deliberately, place MVVM honestly as a client side.NET pattern that does not transfer to server rendering, and add JS or Razor component islands with explicit contracts and known limits.
Judgment: Architecture, Testing Strategy, and Evolution, Choose per surface between Pages, MVC, islands and SPAs and write the rationale down; build a layered test strategy on plain class unit tests plus WebApplicationFactory; and hold a deliberate posture toward ASPDEPR obsoletions and platform change.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Razor Pages, MVC & MVVM in ASP.NET Core, Rubric.

This rubric measures your ability to build, secure, test, and evolve a server rendered ASP.NET Core application, one where HTML is produced on the server by Razor, not assembled in the browser by a SPA framework. It covers Razor syntax, Razor Pages, MVC, the shared primitives both sit on (model binding, validation, tag helpers, filters), and the honest placement of MVVM, which is a client side.NET pattern (WPF, WinUI.NET MAUI, Uno) rather than the server rendered one.

Baseline assumed: you already know ASP.NET Core basics, WebApplication.CreateBuilder, the middleware pipeline, DI lifetimes, configuration. If those are shaky, work./csharp dotnet/ index.md first; this guide is its server rendering companion.

Current platform reference point.NET 10 / ASP.NET Core 10.0 (LTS, released November 11, 2025; supported to November 14, 2028). ASP.NET Core version numbers track.NET exactly, there is no separate ASP.NET Core product line, and nothing here is deprecated or in maintenance mode.NET 11 is in preview at time of writing and its features are not assumed.

The levels are cumulative. Score honestly, the point is to find the next gap, not a high number.

Signals you are stuck between levels.

Being "between" rungs is the normal state. These are the specific tells.

Between 1 and 2, you can read Razor but not place it.
You can follow a file, but you're unsure why one file has and another doesn't, or you assume every under is routable. You edit a view, refresh, and are surprised nothing changed, because you're thinking in runtime compilation instead of build time + Hot Reload. You reach for Html.Raw to fix a display problem without asking whether the encoding was protecting you.

Between 2 and 3, handlers work, forms don't.
Your OnGet renders fine, but your POST arrives with null properties and you're adding by trial and error. You "fix" a GET bound filter by adding without knowing what it opted you out of. You bind straight onto an EF entity because it's fewer keystrokes, and you can't articulate what overposting is.

Between 3 and 4, validation is decorative.
You have DataAnnotations on the model but no check, or you have the check but return the wrong thing so errors never render. You believe the browser side validation is doing the protecting. Your dynamically injected form silently validates nothing and you don't know about. A nullable annotations flip turned every optional field into a required one and you suppressed the symptom instead of understanding it.

Between 4 and 5, everything is a partial.
Your UI works but repeats itself, or you've built one enormous partial that needs data its caller has to fetch and pass through three layers. You copy the same line into every page instead of using ViewStart. You still write. You've never used a view component and can't say what distinguishes it from a partial, so anything needing a service turns into a fat PageModel property.

Between 5 and 6, you know one shape and rationalize it.
You can build the feature in your framework of choice but genuinely cannot say when the other would be better, so you argue from taste. You think MVC is the "old" one, or Razor Pages the "simple" one. You've never mixed them in a single app and assume you can't. Your controllers are fine but you handle cross cutting concerns by repeating code in every action instead of using a filter.

Between 6 and 7, the double post problem.
Refreshing after a form submit resubmits, and your answer is client side JS rather than PRG. You put a large object in TempData and it vanishes intermittently, you're over the cookie chunk budget and don't know it. You use TempData where a query string parameter or a database row belonged, or you reach for session as a general purpose bag. You can't say what happens to your "flash message" when the user opens two tabs.

Between 7 and 8, security is by default, not by understanding.
Your forms work and you assume antiforgery is handled, until you post via fetch and get a 400 you can't explain. You added globally and broke GET endpoints. You can't articulate the difference between the three antiforgery filters. Your AddControllers based API and your Razor Pages disagree about antiforgery and you don't know why. Your JSON endpoint redirects an unauthenticated caller to and returns HTML to a client expecting 401.

Between 8 and 9, "ViewModel" is doing undefined work.
Your view models are just entities renamed, or a bag of ViewData keys. You've read about MVVM and are trying to introduce commands and observable properties into a PageModel, which has no binding loop to observe. Alternatively you've dismissed presentation models entirely and your files reach into navigation properties and format currency inline. When a page needs interactivity you either rewrite it as a SPA or bolt in ad hoc jQuery with no data contract.

Between 9 and 10, you can build it but not decide it.
You make good local calls but can't write the rationale that keeps six engineers consistent. Your tests are all one kind: either everything unit tested with heavy mocks, or everything driven through the browser and slow. You test a POST and it fails with a 400 and you don't immediately think "antiforgery token." You upgrade the TFM and firefight the resulting warnings reactively instead of having a posture on obsoletions. You quote performance differences between Razor Pages and MVC that you cannot source, the honest answer is that they are effectively identical and the decision is organizational.

Related guides./csharp dotnet/ index.md, the language and runtime companion: C, the hosting model, DI, EF Core./web auth/ index.md, authentication and session mechanics in depth./forms at scale/ index.md, form UX and validation patterns beyond one framework./integration e2e testing/ index.md, where WebApplicationFactory sits in a broader test strategy.


Part 3. Concepts.

Razor Pages, MVC & MVVM in ASP.NET Core, Concepts.

The route up. One section per rung: a Cluster (the ideas that belong together at that level) and a Handle (the concrete thing you build to prove you own them), plus why that rung sits where it does.

The organizing claim of this ladder: server rendered ASP.NET Core is one framework with two front doors. Razor Pages and MVC are not competing products or successive generations, they ship together, they are both fully supported, they sit on the same model binding, validation, tag helper, filter, and action result machinery, and they mix inside a single application. So the ladder teaches the shared substrate first, in the order a request actually traverses it, and only then teaches the two organizational shapes, the security layer, the client boundary, and finally the judgment.

Reference platform.NET 10 / ASP.NET Core 10.0 (LTS). ASP.NET Core versions track.NET exactly, 10.0 is.NET 10.NET 11 is in preview and nothing here assumes it. Language and runtime companion./csharp dotnet/ index.md. Self assessment./rubric.md.

The shape of the whole thing.

Before the rungs, the mental map. Everything below the dashed line is shared by both front doors, which is why the ladder spends rungs 1, 3, 4, 5, 7 and 8 there and only two rungs on the doors themselves.

Read that diagram as the syllabus. The choice at EP is rung 6; almost everything else is rungs 1, 8.

Rung 1, Beginner Razor Syntax and the Server Render Model.

Cluster: The transition character; implicit and explicit expressions; code blocks; control flow (, ); automatic HTML encoding and the Html.Raw / IHtmlContent escape hatch; comments; build time view compilation.NET Hot Reload as the dev loop.

Handle: Take a page of static HTML and convert it to a Razor view driven by a typed model, a loop, a conditional, a formatted value, then deliberately try to render a string containing and observe that it comes out escaped. Explain what would have to be true for you to un escape it.

Why first: Razor is the only thing in this guide you cannot route around. Both front doors render through it, layouts and partials and view components are all Razor, and tag helpers are syntax sugar on top of it. Starting here also plants the single most important framing difference from SPA work: the server produces one complete HTML string and then forgets everything. There is no component tree, no reconciliation, no client store. Every later rung, why PRG exists, why TempData exists, why an "island" is a discrete decision, follows from that.

Two facts to internalize now rather than discover painfully later. First, output is HTML encoded by default; that default is a security control, and reaching for Html.Raw should feel like disabling a seatbelt. Second, Razor views are compiled at build time. Razor runtime compilation ( / ) is obsolete as of.NET 10 and emits compiler warning ASPDEPR003, a build with TreatWarningsAsErrors will simply fail. Microsoft's guidance is build time compilation for production and.NET Hot Reload for development; runtime compilation actively disables Hot Reload, so the old habit costs you the better tool.

Lesson./lessons/L01 razor syntax and the render model.md

Rung 2, Beginner Razor Pages, PageModel, and Handlers.

Cluster: AddRazorPages + MapRazorPages; the directive as the thing that makes a page; the Pages root and file system routing; route templates on (, absolute and forms); the PageModel class and; the convention; named handlers via /; OnHead falling back to OnGet; Page, areas via.

Handle: Build a three page app, list, detail with a route parameter, and a form page with two named POST handlers, then move one page into a subfolder and fix every route and redirect that breaks. The breakage is the lesson.

Why second: Razor Pages is the smaller surface. It has one convention (file path becomes route), one class per page, and handler names that read like the HTTP verbs they answer. That makes it the cheapest place to learn the request becomes handler becomes render loop without also learning routing tables, action selection, and view discovery. MVC in rung 6 is then a re organization of machinery you already understand rather than a second framework.

The one rule that trips everyone: a file is a Razor Page only if its first line is. Without it, the same file is a view, not routable, only renderable by something else. That directive is the entire distinction, and it is also the hook that lets you override the derived route.

Note that the POST ends in a redirect, not a render. That is the PRG loop, and rung 7 explains why it is not optional.

Lesson./lessons/L02 razor pages page model and handlers.md

Rung 3, Novice Model Binding and the Form Round Trip.

Cluster: Binding sources and precedence (form, route, query); binding by name into scalars, complex types, nested properties and collections; handler parameters vs; / / / /; the tag helper as the other half of the contract; overposting and why input models beat domain entities.NET 10's PipeReader based JSON deserialization.

Handle: Build a form that binds a nested object and a list of items, submit it, and inspect the generated name attributes to explain exactly why each value landed where it did. Then bind directly onto an entity with an IsAdmin property and demonstrate the overpost, before rewriting it with a purpose built input model.

Why here: You now have a page that renders and a handler that runs. The next question is unavoidable: how does user input become C objects? Model binding is the single most important shared mechanism in the framework, identical in Razor Pages and MVC, and it is convention driven, which means it fails silently when the convention is broken. A null property is not an exception; it's just a null. Learning to read the name attribute as the contract is what converts "why is this null" from a mystery into a two second diagnosis.

The rule with the most security weight: binds on non GET verbs only by default. GET binding requires the explicit. Microsoft documents this opt in as a deliberate overposting mitigation. Typing should always be an informed choice, and the deeper habit it points at is binding to a model whose properties are exactly the fields you meant to accept.

One.NET 10 change worth knowing before it bites: MVC and Minimal APIs both moved JSON deserialization to PipeReader. Custom JsonConverters must now handle Utf8JsonReader.HasValueSequence; the AppContext switch is a temporary escape hatch, not a fix.

Lesson./lessons/L03 model binding and the form round trip.md

Rung 4, Novice Validation: ModelState, DataAnnotations, and the Client Layer.

Cluster: DataAnnotations attributes; ModelState and the pattern; ModelState.AddModelError for cross field and server only rules; and; attributes and jQuery Unobtrusive Validation; for injected forms; IValidatableObject, custom ValidationAttribute, and; implicit required from non nullable reference types; the knobs (MaxModelValidationErrors default 200, MaxValidationDepth default 32, ).

Handle: Add validation to the rung 3 form covering all four kinds of rule, an attribute, a cross field IValidatableObject check, a custom attribute, and a uniqueness check, then disable JavaScript in the browser and prove that every rule still holds. That last step is the whole point.

Why here: Binding without validation is just a faster way to write bad data. This rung sits immediately after binding because they are two halves of one operation: the binder populates the model and records failures into ModelState, and validation runs over the result. Splitting them in your head is what produces handlers that check nothing and views that render no errors.

The framing that matters: client side validation is a UX convenience; server side is the boundary. The tag helpers emit attributes and jQuery Unobtrusive Validation reads them, a real and useful layer, but one that a curl command ignores entirely. Dynamically injected forms are the classic gotcha: they carry the attributes but were never parsed, so nothing validates client side until you call.

Two traps. With, a non nullable reference type property is implicitly treated as server side while the client treats it as nullable, so an optional field silently becomes mandatory. Suppress with, or make it. And do not reach for.NET 10's source generated AddValidation / here: that feature targets Minimal APIs and Blazor forms, which lacked this pipeline. MVC and Razor Pages already have it. (Note too that 's automatic 400 ProblemDetails on invalid ModelState is an API behavior, a Razor Page or MVC view gets no such freebie and must check explicitly.)

Lesson./lessons/L04 validation modelstate and dataannotations.md

Rung 5, Intermediate Composition: Layouts, Sections, Partials, View Components, Tag Helpers.

Cluster: Layout.cshtml; ViewStart.cshtml and ViewImports.cshtml and their hierarchical application; layout and partial lookup walking up the folder tree; (the modern form) vs legacy Html.PartialAsync/RenderPartialAsync; view components (, Component.InvokeAsync, ); built in and custom tag helpers; MapStaticAssets for the asset side.

Handle: Refactor a duplicated page chrome into a layout with an optional scripts section, extract a markup only fragment into a partial, and convert one fragment that needs its own database query into a view component with an injected service. Then write a custom tag helper that replaces a bit of repeated markup, and articulate why each of the three was the right tool for its case.

Why here: You can now make a single page work end to end. Rung 5 is where you make the second page cheap. It comes before MVC deliberately: every one of these primitives works identically in MVC and Razor Pages, same ViewStart, same ViewImports, same partials, same view components, same tag helpers. Learning them as page framework agnostic composition is what stops you from believing they belong to one door.

The decision rule that resolves most arguments:

The failure mode this prevents: a partial that needs data its caller does not have, so the caller fetches it and passes it down, and now every page that renders the fragment carries knowledge of the fragment's dependencies. That is exactly the case a view component exists for.

has been the modern form since 2.1; if you are writing, you are writing 2017. On assets, note that MapStaticAssets (introduced in.NET 9) is the current template default, adding build time compression, content hash ETags, and fingerprinting, the default Razor Pages template payload fell from 331.1 KB to 65.5 KB. UseStaticFiles is not obsolete and is still required for assets served from disk, embedded resources, or anywhere else not known at build time.

Lesson./lessons/L05 layouts partials view components tag helpers.md

Rung 6, Intermediate MVC: Controllers, Actions, Views, Filters, Areas.

Cluster: + MapControllerRoute; conventional vs attribute routing; controllers, actions and action results; view discovery; ViewData/ViewBag vs a typed model; areas; the filter pipeline (authorization becomes resource becomes action becomes exception becomes result) and its Razor Pages counterpart, page filters; mixing MVC and Razor Pages in one app; the honest comparison.

Handle: Take one feature you already built as a Razor Page and rebuild it as an MVC controller + views in the same application, sharing the same layout, partials, view components and validation attributes. Then move a cross cutting concern (logging, or a permission check) out of the actions and into a filter that applies to both.

Why here: By now you know the substrate, so MVC is a re organization, not a new framework. That is the only honest way to teach the comparison, and the comparison is the point of the rung.

The facts, stated plainly because the internet is full of the opposite: both ship in the same framework; both are fully supported; both use the same model binding, validation, tag helpers, action results and filters; performance is effectively identical (do not quote benchmark figures, the defensible statement is "effectively identical"); and they can be mixed in one app. Neither is legacy, deprecated, in maintenance mode, or superseded by Blazor. The choice is code organization, not capability. Microsoft's framing: Razor Pages for page focused and CRUD scenarios, where the handler and the markup that uses it want to live together; MVC when many views share one controller, or when you need controller based APIs alongside your views.

The practical shape of that: a single app very often has for the page shaped surfaces and for the API surfaces and the genuinely multi view features. That is a normal, supported architecture, not a compromise.

Filters are the other half of this rung. They are where MVC's structure pays off, an authorization filter, an exception filter, or a result filter expresses a cross cutting concern once instead of in every action. The equivalent machinery exists for Razor Pages as page filters, which is a good reminder that the two doors really do share a house.

Lesson./lessons/L06 mvc controllers actions views and filters.md

Rung 7, Advanced State and the POST Redirect Get Loop.

Cluster: Why HTTP statelessness forces PRG; RedirectToPage/RedirectToAction after a successful POST; TempData and the attribute; CookieTempDataProvider internals (IDataProtector encryption, Base64Url, chunking, 4096 bytes per cookie, deliberately uncompressed for CRIME/BREACH); Peek vs Keep; session state and the fact that its cookie is not essential by default; choosing among URL, hidden field, TempData, session, cache and database.

Handle: Implement the full PRG loop with a flash message that survives exactly one redirect. Then deliberately overflow TempData with a large object and watch the message disappear, switch to the session provider, and finally re solve the same problem without TempData at all, proving you know when it is the wrong tool.

Why here: Only now do you have all the pieces of a real form flow: a rendered page, bound input, validated model, and a redirect. PRG is the pattern that ties them together, and it is the first place where the statelessness you learned about in rung 1 stops being philosophy and becomes a bug report, "refreshing the page submits my order twice."

TempData is where most teams get burned, because it looks like a dictionary and behaves like a cookie. Its default provider is cookie based: the payload is encrypted with IDataProtector, Base64Url encoded, and chunked across cookies with a practical ceiling around 4096 bytes each, and it is deliberately not compressed, compressing attacker influenced data alongside secrets is the CRIME/BREACH class of attack. So "my flash message works locally and vanishes in production" is usually a size problem. reads without marking for deletion; (or Keep) retains after a read. If the payload or the trust boundary argues for server side storage, is a one line switch, but session brings its own consideration: session cookies are not marked essential by default, so a GDPR consent gate can turn them off and take your state with them.

The rung's real skill is the placement decision. State that belongs in the URL should be in the URL, see./url as state/ index.md, because it is shareable, bookmarkable, and survives tabs. TempData is for one shot cross redirect messages. Session is for per user working state you accept losing. Anything that must survive is a database row.

Lesson./lessons/L07 state tempdata and post redirect get.md

Rung 8, Advanced Security: Antiforgery and Auth Integration.

Cluster: CSRF as an attack; antiforgery tokens and the RequestVerificationToken hidden field; FormTagHelper auto injection and; the three filters; vs AddControllers; auto registration; antiforgery options (FormFieldName, HeaderName, SuppressXFrameOptionsHeader, Cookie.SecurePolicy); cookie authentication with page/controller authorization conventions and policies.NET 10's IApiEndpointMetadata and the 401/403 vs redirect split; ASP.NET Core Identity, including its new WebAuthn/FIDO2 passkey support and auth/identity metrics.

Handle: Post a form from a fetch call and get the 400 you deserve, then fix it properly by sending the token via the configured header name. Separately, put a JSON endpoint and an HTML page behind the same cookie scheme and observe that an unauthenticated request to one redirects and to the other returns 401, then explain which piece of metadata caused that.

Why here: Security arrives after forms and state because it is a property of the flows you just built, not a separate subsystem. You cannot reason about CSRF until you understand what a cross site POST would do to a session your app trusts.

The default is generous and therefore easy to misunderstand: Razor Pages are antiforgery protected by default, because FormTagHelper injects into every. That is why forms "just work", and why hand rolled fetch posts suddenly don't.

The three filters differ in ways that matter:

Applying globally is a classic self inflicted outage: it validates GET too. Note also that enables antiforgery support and AddControllers does not, and that is auto registered by MapRazorPages, MapControllerRoute, AddMvc and AddRazorComponents, but must be added explicitly if you want Minimal API form binding.

On auth, the.NET 10 change to know is IApiEndpointMetadata. Cookie authentication historically redirected everything to the login page, which is nonsense for a JSON caller. Now cookie auth returns 401/403 for known API endpoints (, JSON bodied Minimal APIs, TypedResults, SignalR) while HTML page endpoints still redirect, with available to override. In a mixed Pages+API app, that is exactly the behavior you want, and knowing it exists saves a long debugging session. Deeper auth mechanics live in./web auth/ index.md.

Lesson./lessons/L08 antiforgery and auth integration.md

Rung 9, Expert The Client Boundary: ViewModels, MVVM's Real Home, and Islands.

Cluster: Per view presentation models as a deliberate layer; mapping cost and where to pay it; what MVVM actually is (INotifyPropertyChanged, two way binding, commands) and where it actually lives (WPF, WinUI.NET MAUI, Uno; CommunityToolkit.Mvvm 8.4.2, UI framework agnostic, source generator based, ObservableObject, RelayCommand, AsyncRelayCommand); why that pattern does not transfer to server rendering; designing a JS framework island with an explicit data contract; embedding Razor components in an existing MVC/Razor Pages app the documented way; the documented limits of that path.

Handle: Design a view model for a genuinely awkward page, one whose data spans three entities and needs formatting decisions, and defend every property against "why not just pass the entity?" Then add one interactive island to that page: mount a JS component against a JSON payload rendered into a attribute or, and separately embed a Razor component, and write down which you would ship and why.

Why here: This rung requires everything below it. You cannot judge where a presentation model belongs until you have felt binding, validation, and composition; you cannot scope an island until you understand what the server render already gives you for free.

Say the MVVM part out loud, because the guide's title invites confusion. MVVM is a client side.NET pattern. It exists because a long lived UI object graph needs to stay in sync with a long lived state object graph, and INotifyPropertyChanged plus two way binding is the mechanism. Microsoft's library for it is CommunityToolkit.Mvvm (current stable 8.4.2, March 2026), and it targets WPF, WinUI.NET MAUI and Uno. In server rendered ASP.NET Core there is no two way binding and no notification loop, the server renders once and forgets. So when a Razor Pages or MVC codebase says "ViewModel," it means a per view DTO / presentation model, and nothing more. That is a genuinely valuable thing, and the rung teaches it seriously. What it is not is MVVM. Do not import commands, observables, or a "ViewModel layer" architecture on the strength of a shared word.

The right hand box has no back arrow from view to ViewModel. That missing arrow is the argument.

When a page genuinely needs interactivity, you add an island deliberately: a bounded region with a stated data contract, not a creeping rewrite. Two supported shapes. A JS/framework mount point, render JSON into the page, mount the component against a known element, and treat the contract as an API you version. Or a Razor component, which in.NET 10 you embed into an existing MVC or Razor Pages app using the Blazor Server model: Imports.razor; the Component Tag Helper (using ); and in Layout.cshtml; and as the last, lowest priority route if you want routable components. In.NET 10+ the Blazor script is served automatically as a fingerprinted, compressed static web asset when the project contains at least one file (force it with ).

Know the documented limits before you commit: components cannot be dynamically rendered after app start, they cannot use view/page specific features such as partial views or sections, and rendering server components from a static HTML page is unsupported. That last constraint list is often what decides the JS island vs Razor component question for a page that leans heavily on sections and partials.

One thing to not assert either way: whether the newer / modes work inside in a non Blazor Web App project. Microsoft's.NET 10 integration article documents only the Component Tag Helper + MapBlazorHub path. If you need to know, prototype it in your own solution rather than trusting a blog.

Lesson./lessons/L09 viewmodels mvvm and client islands.md

Rung 10, Master Judgment: Architecture, Testing Strategy, and Evolution.

Cluster: Choosing per surface between Razor Pages, MVC, islands and a separate SPA, and writing the rationale down; organizing a large tree with areas and shared conventions; the layered test strategy, PageModels and controllers as plain unit testable classes, plus Microsoft.AspNetCore.Mvc.Testing and for integration; making Program reachable ( under top level statements) and consuming via; testing through antiforgery; an upgrade posture toward obsoletions; static asset and JSON pipeline changes; knowing what you cannot claim.

Handle: Write a two page decision record for a real (or realistic) codebase: which surfaces are Razor Pages, which are MVC, where islands are permitted and what contract they must publish, what the test pyramid looks like, and what the team does when a TreatWarningsAsErrors build starts failing on an ASPDEPR code. Then implement enough of the test layer to prove the strategy is executable, including one integration test that successfully posts a form with a valid antiforgery token.

Why last: Everything below is knowledge; this is calibration. The distinguishing skill is not knowing more features, it is knowing which decisions are organizational (and therefore should be made once, written down, and applied consistently) versus technical (and therefore have a defensible right answer).

The architecture call. The Pages vs MVC decision is organizational: same framework, same primitives, effectively identical performance, freely mixable. So decide it on team shape and code locality, not on a claimed capability gap, and resist quoting performance numbers, because the honest sourceable statement is "effectively identical." The genuinely technical calls are elsewhere: whether a surface needs client state at all, where the state lives (rung 7), where the trust boundary sits (rung 8), and how much client machinery a page earns (rung 9). A good decision record makes the organizational choices boring so the technical ones get the attention.

The test strategy. Two layers, both cheap. PageModel and controller classes are plain classes, construct them, hand them fakes, call OnPostAsync, assert on the returned IActionResult. Above that, boots the real app in memory with the real pipeline: real routing, real filters, real antiforgery, real DI. It requires Program to be reachable, which under top level statements means adding, and is typically consumed via. Microsoft's own documentation notes there is virtually no configuration difference between testing a Razor Pages app and an MVC app, another consequence of the shared substrate. The characteristic first failure is a 400 on a POST because your test client did not carry an antiforgery token; solving that properly (fetch the page, extract the token, post it back) rather than by disabling the protection is a good proxy for whether the team understands rung 8. Broader framing in./integration e2e testing/ index.md and./testing strategy/ index.md.

The evolution posture.NET 10 is LTS through November 14, 2028.NET 9 and.NET 8 both reach end of support on November 10, 2026. Upgrades will surface obsoletions, and the mature response is a posture rather than a scramble. Know the current set: ASPDEPR003 for Razor runtime compilation (move to build time compilation plus Hot Reload), ASPDEPR004 for WebHostBuilder/IWebHost/WebHost (move to WebApplicationBuilder; the Startup.cs + IWebHostBuilder shape is legacy), and ASPDEPR002 for WithOpenApi if you have API endpoints alongside your pages. No removal version has been announced for any of them, the docs say "a future release," and quoting a specific version is inventing a fact. Also plan for MapStaticAssets as the template default while keeping UseStaticFiles where assets are not build known, and audit custom JsonConverters for Utf8JsonReader.HasValueSequence given the PipeReader change.

Knowing what you cannot claim is part of this rung. Do not describe Razor Pages or MVC as legacy or superseded by Blazor, nothing supports it, and both are actively documented. Do not present.NET 11 behavior (including its automatic CSRF middleware) as available; it has not shipped. Do not quote template shipped jQuery versions or Pages vs MVC benchmarks. An architect who marks the edge of their own knowledge is more useful than one who fills it in confidently.

Lesson./lessons/L10 architecture testing and evolution.md

Where to go next./csharp dotnet/ index.md, the language, runtime, hosting model, DI and EF Core underneath all of this./web auth/ index.md, cookies, sessions, tokens and identity in depth./forms at scale/ index.md, form design and validation UX beyond a single framework./owasp top 10/ index.md, CSRF, XSS and the encoding defaults from rung 1 in their wider context./integration e2e testing/ index.md, where WebApplicationFactory fits in a full test strategy./rubric.md, score yourself and pick the next rung.


Part 4. High Level Lesson.

Razor Pages, MVC & MVVM in ASP.NET Core, The Whole Ladder.
A single standalone walk from raw Razor syntax to architectural judgment: one framework, two front doors, one shared substrate underneath both.

Tier: Beginner becomes Master (all ten rungs)
Lesson handle: high level lesson

Intuition.

Before any of the ten parts, one picture worth holding in your head for the whole guide.

Imagine a restaurant with two dining rooms, a casual counter service room and a formal sit down room, but exactly one kitchen behind both. The two rooms have different front doors, different menus laid out on the wall versus handed to you by a waiter, different ways of taking your order. But the food comes out of the same kitchen, cooked by the same staff, using the same ingredients, plated on the same style of plate. If you learn to cook in that kitchen, it doesn't matter which dining room the plate ends up in.

Razor Pages and MVC are the two dining rooms. Model binding, validation, the Razor view engine, tag helpers, filters, that's the kitchen. This guide teaches the kitchen first (rungs 1, 3, 4, 5, 7, 8) and only spends two rungs (2 and 6) on the two dining rooms themselves, because once you can cook, learning to plate for a different room is a small, cheap step. Reference platform throughout.NET 10 / ASP.NET Core 10.0 (LTS).

The one framing fact that makes everything downstream make sense: the server produces one complete HTML string, then forgets everything about the request. There is no component tree sitting in memory, no client store to keep in sync, no reconciliation pass. Every request starts from zero. That single constraint is why PRG exists (rung 7), why TempData exists (rung 7), why "islands" are a deliberate, bounded decision rather than a default (rung 9), and why MVVM, a pattern built for long lived object graphs, doesn't transfer here (also rung 9). Keep that sentence in your back pocket; you'll cash it in six separate times below.

What's actually happening.

Part 1, Razor Syntax and the Server Render Model Beginner.

Picture a mail merge letter template: a paragraph of English with blanks, and a spreadsheet of rows. A program walks the spreadsheet, drops values into the blanks, and prints one finished letter per row. The reader never sees the template or the spreadsheet, just a finished page.

Razor is that mail merge engine for HTML, and C fills in the blanks. A file is mostly literal HTML with pockets of C dropped in. The character is the single toggle: outside, the parser is in HTML mode and prints everything literally; the instant it sees, it switches to C mode and stays there until the C construct it's parsing naturally ends, a semicolon, a closing brace, or (for a bare expression) the end of a dotted identifier chain. Then it drops back to HTML mode automatically. You never explicitly close an; the grammar of the C tells the parser where to stop.

That one rule produces every syntax form you'll use:
Implicit expressions, prints a value in place. Razor's implicit parsing is conservative: it consumes a dotted chain but stops at things like arithmetic, because that would be ambiguous with surrounding text.
Explicit expressions, the parentheses say "everything inside is the C expression, however complex; evaluate the whole thing and print the result." Reach for this any time plain text after would confuse the parser about where the C ends.
Code blocks, for statements that don't print anything, like declaring a local variable.
Control flow, read exactly like C, just prefixed with at the top level.
Directives, declares the CLR type the view is strongly typed against; imports a namespace; pulls a service straight from DI into the view; declares members on the generated view class.

Two facts to internalize now rather than discover painfully later, because both are load bearing for the rest of the guide:

First, output is HTML encoded by default. If a string contains, Razor prints it as literal encoded text, not as a live tag. That default is a security control against reflected and stored XSS, and there is an escape hatch (Html.Raw, or returning IHtmlContent) for the rare case where you deliberately want raw markup emitted. Reaching for that escape hatch should feel like disabling a seatbelt: occasionally justified, never casual.

Second, Razor views are compiled at build time. There used to be a runtime compilation option; as of.NET 10 it is obsolete, emits a compiler warning, and a build with warnings as errors will simply fail on it. The supported development loop is build time compilation plus.NET Hot Reload, and runtime compilation actively disables Hot Reload, so the old habit costs you the better tool for no benefit.

The deliverable for this rung: take a page of static HTML, convert it to a Razor view driven by a typed model with a loop and a conditional, then deliberately try to render text and watch it come out escaped. Explain out loud what would have to change for it to render unescaped, that explanation is the whole security lesson in miniature.

Part 2, Razor Pages: @page, PageModel, and Handlers Beginner.

Razor Pages is the smaller of the two front doors, and it's taught first because it has exactly one routing convention: file path maps to route. AddRazorPages registers the services; MapRazorPages wires the endpoint. Files live under a Pages root, and is reachable at with no routing table to configure. You can still override the derived route with a template on the directive itself, for an optional typed route parameter, for a route embedded handler name.

The one rule that trips everyone: a file is a Razor Page only if its first line is. Without that directive, the exact same file is an ordinary view, not independently routable, only renderable by something else (a layout, a partial, a controller). That directive is the entire distinction between "this is a page" and "this is a fragment," and it's also the hook that lets you rewrite the route.

Behind sits a PageModel class, declared with the same way any typed view declares its model. Instead of one method per action, a PageModel has one method per HTTP verb it answers, following the convention, OnGet, OnPostAsync, OnPostDeleteAsync. A page with multiple POST buttons uses named handlers: OnPostJoinListAsync is invoked by or, more idiomatically, by an attribute on the form or button. If a page has no OnHead, requests fall back to OnGet. Handlers return Page to re render the current page, or (relative), (up a folder), or (absolute from the Pages root) to send the browser elsewhere, with an area route value available on any of those forms if the target lives in an area.

Notice the POST ends in a redirect, not a render, that's the Post Redirect Get loop, and Part 7 explains why skipping it produces the classic "refresh resubmits my order" bug.

The deliverable: build a three page app (list, detail with a route parameter, and a form with two named POST handlers), then move one page into a subfolder and fix every route and redirect that breaks as a result. The breakage itself is the lesson, it forces you to see which routes were implicit (derived from file path) and which were explicit strings that now point at the wrong place.

Part 3, Model Binding and the Form Round Trip Novice.

You now have a page that renders and a handler that runs. The next question is unavoidable: how does a browser's form submission become a populated C object? That's model binding, and it is identical machinery in Razor Pages and MVC, learn it once, it works everywhere in this framework.

Model binding pulls values from several sources, form fields, route segments, the query string, and matches them by name onto parameters or properties. It works on scalars, on complex types by walking property names, and on collections and nested objects by following a dotted/indexed naming convention in the posted field names. This is why the generated name attribute on an is not cosmetic, it is the entire contract between the HTML and the C. Read the name attribute, and you can predict exactly where a value will land; get the name wrong (by hand writing a form instead of using tag helpers), and the binder does nothing, silently.

You bind either through handler/action parameters directly, or by decorating a PageModel property with so the whole object is populated before the handler body even runs. Other attributes narrow or redirect the source explicitly: excludes a property from binding entirely, fails validation if a value is missing, and / / pin a parameter to one specific source when the default precedence would guess wrong. On the markup side, is the tag helper that generates the correct name, id, and initial value from the model property, keeping the HTML and the C in sync automatically instead of by hand typed string matching.

The rule with the most security weight: binds on non GET verbs only, by default. GET binding requires the explicit opt in. This is documented as a deliberate mitigation against overposting, an attacker appending extra fields to a request (say, ) that happen to match property names on your bound type, even though your form never rendered an input for them. If you bind directly onto a domain entity, every public settable property on that entity is fair game for the attacker to set, whether or not your form exposes it. The fix is not "be careful", it's structural: bind onto a purpose built input model that has only the fields you actually meant to accept, then map the validated input model onto the domain entity yourself, field by field. Typing should always be a conscious, deliberate choice, not a fix applied because a value "isn't binding."

One.NET 10 detail worth knowing before it surprises you: MVC and Minimal APIs both moved JSON deserialization onto a PipeReader based path. If you've written a custom JsonConverter, it now needs to handle Utf8JsonReader.HasValueSequence correctly; there's a temporary AppContext switch to fall back to the old stream based parsing, but treat that as a stopgap, not a real fix.

The deliverable: build a form binding a nested object and a list, submit it, and inspect the generated name attributes to explain precisely why each value landed where it did. Then bind directly onto an entity with an IsAdmin property, demonstrate the overpost by hand, and rewrite it with a dedicated input model that makes the attack impossible by construction.

Part 4, Validation: ModelState, DataAnnotations, and the Client Layer Novice.

Binding without validation is just a faster way to get bad data into your system. This rung sits immediately after binding because the two are really one operation split in half: the binder populates the model and records any binding time failures into ModelState; validation then runs DataAnnotations and any custom rules over the bound result and adds its own failures to that same ModelState. The classic pattern, and the one thing to never skip, is checking it before doing anything with the data:

DataAnnotations attributes (, and friends) declare the easy, per property rules directly on the model. For rules that span multiple fields or need server only context, lets you add a failure by hand from inside the handler. For rules too structural for a single attribute, IValidatableObject.Validate runs at the object level, and a custom ValidationAttribute subclass packages a reusable rule; calls back to the server asynchronously (a uniqueness check against the database, for instance) while the user is still filling out the form.

On the client, and render the per field and summary error containers, and the same DataAnnotations that drove server validation also emit attributes onto the generated inputs. jQuery Unobtrusive Validation is the library that reads those attributes and wires up live client side checking, a genuinely useful UX layer, but only a UX layer. A raw curl POST, or any client that isn't running that JavaScript, sees none of it; the server side check is the only one that actually protects the data. The classic gotcha: a form injected into the DOM after page load carries the attributes but was never scanned by the validator, so nothing validates client side until you explicitly call on it.

The framing that matters, stated once so it sticks: client side validation is a UX convenience; server side is the boundary. Everything else in this rung is detail on top of that sentence.

Two traps worth knowing by name. With nullable reference types enabled, a non nullable string property is implicitly treated as required server side, while the client side generated markup may not reflect that same assumption, so a field you intended as optional silently becomes mandatory on submit. Fix it by making the property, or by suppressing the implicit required behavior at the option level. And don't reach for.NET 10's newer source generated validation feature here, it targets Minimal APIs and Blazor forms, which never had a ModelState based pipeline in the first place. MVC and Razor Pages already have this machinery; adding the newer feature on top solves a problem you don't have. Also worth knowing: an 's automatic 400 response on invalid ModelState is specific to that attribute, a Razor Page or an MVC view gets no such freebie and must check ModelState.IsValid explicitly, every time.

The deliverable: add all four kinds of rule to the rung 3 form, an attribute, an IValidatableObject cross field check, a custom attribute, and a uniqueness check, then disable JavaScript entirely in the browser and prove every rule still holds server side. That last step is the actual point of the exercise.

Part 5, Composition: Layouts, Sections, Partials, View Components, Tag Helpers Intermediate.

You can now make one page work end to end. This rung is about making the second page cheap, and it's placed deliberately before MVC, because every primitive here works identically in both front doors: same layouts, same ViewImports, same partials, same view components, same tag helpers. Learning them as page framework agnostic composition tools is what stops you from ever believing one of these belongs to only one door.
Layouts ( Layout.cshtml) hold the page chrome that repeats everywhere, header, nav, footer. marks where the page's own content drops in; marks an optional named slot a page can fill with.
ViewStart.cshtml sets shared defaults (like which layout to use) and applies hierarchically, a copy in a subfolder overrides the one above it for everything under that subfolder. ViewImports.cshtml does the same for, and tag helper registrations, so you don't repeat them at the top of every view.
Partials  are the markup only building block: a fragment that renders using the model the caller already has in hand. This is the modern form; if you're writing, that's the pre 2018 syntax for the same idea.
View components are for a fragment that needs its own data or services, something the calling page doesn't already have and shouldn't have to fetch on the fragment's behalf. You invoke one as a tag, and its backing class can inject a database context or any other service and query independently.
Custom tag helpers replace a bit of repeated markup pattern with an attribute like syntax on existing HTML, the smallest, most surgical composition tool of the four.

The decision that resolves most "which one do I reach for" arguments:

The failure mode this diagram exists to prevent: a partial that secretly needs data its caller doesn't have, so the caller ends up fetching that data itself just to pass it down, and now every page that renders the fragment also has to know the fragment's internal dependencies. That coupling is exactly the problem a view component is designed to eliminate, by owning its own data access.

On the asset side: MapStaticAssets, the current template default, adds build time compression, content hash ETags, and fingerprinting for anything known at build time, and cut the default template's payload dramatically in benchmarking terms. UseStaticFiles is not obsolete; it's still required for anything served from disk, an embedded resource, or any other source not known at build time, so most real apps keep both.

The deliverable: pull duplicated page chrome into a layout with an optional scripts section, extract a markup only fragment into a partial, convert a fragment that needs its own database query into a view component with an injected service, and write a custom tag helper replacing one bit of repeated markup. Then say out loud, for each of the four, why it was the correct tool for that specific case, not just that it worked.

Part 6, MVC: Controllers, Actions, Views, Filters, and the Pages vs MVC Choice Intermediate.

By now you know the substrate underneath both doors, so MVC arrives as a re organization of machinery you already understand, not a second framework to learn from scratch. registers the services; MapControllerRoute wires conventional routing (a URL pattern like that maps onto any matching controller and action), and attribute routing lets you place a route template directly above an action when a URL doesn't fit that generic pattern. Views are discovered by convention too, falling back to for anything common across controllers. Where a PageModel property or a directive typically carries data into a Razor Page's view, an MVC action can pass a strongly typed model the same way, or fall back to the loosely typed ViewData/ViewBag dictionary, the typed model is almost always the better default, for the same reason a typed is better than reading loose dictionary keys in a page. Areas let you partition either door's routes and views into a self contained folder structure, genuinely useful for a large app with distinct sub applications (an admin area, say), and it's the same mechanism whether the area contains Pages or Controllers.

The facts worth stating plainly, because a lot of writing on the internet says the opposite: both front doors ship in the same framework, both are fully supported, both sit on the same model binding, validation, tag helpers, action results, and filters, performance between them is effectively identical (resist quoting specific benchmark numbers, "effectively identical" is the defensible claim), and they can be mixed freely inside one application. Neither is legacy, neither is deprecated, and neither has been superseded by Blazor. The actual decision is code organization, not capability. The commonly cited guidance: reach for Razor Pages when a page and the handler logic that serves it want to live together, page focused, CRUD shaped work. Reach for MVC when many views genuinely share one controller's logic, or when you need controller based API endpoints living alongside your views. In practice, a single real app very often has a folder for the page shaped surfaces and a folder for API endpoints and the genuinely multi view features, that's a normal, supported shape, not a compromise you're settling for.

Filters are the other half of this rung, and they're where MVC's structure earns its keep. A cross cutting concern, logging every action, a permission check, translating a particular exception type into a specific response, expressed once as a filter applies everywhere instead of being copy pasted into every action. The pipeline runs in a fixed order: authorization filters run first (can they even be here), then resource filters (wrapping the whole rest of the pipeline, useful for short circuiting before model binding even happens), then action filters (around the action method itself), then exception filters (catching what went wrong), then result filters (around producing the final response). Razor Pages has the equivalent concept as page filters, proof that the two doors really do share the same house even at this layer.

The deliverable: take a feature you already built as a Razor Page and rebuild it as an MVC controller with views, inside the same application, sharing the same layout, partials, view components, and validation attributes you already wrote. Then pull one cross cutting concern, logging or a permission check, out of individual actions and into a filter that applies to both surfaces, proving the shared substrate claim with working code instead of taking it on faith.

Part 7, State and the POST Redirect Get Loop Advanced.

Only now do you have all the pieces of a real form flow assembled: a rendered page, bound input, a validated model, and somewhere to send a redirect. This is where the statelessness you absorbed as philosophy in Part 1 stops being an abstract fact and becomes a concrete bug report: "refreshing the page after checkout submits my order a second time."

The fix is the Post Redirect Get (PRG) pattern: a successful POST handler doesn't render a view directly, it redirects the browser to a fresh GET, via RedirectToPage or RedirectToAction. Because the browser's last action is now a GET, hitting refresh just re runs that harmless GET, not the POST that created the order. This is why you saw Page used for the invalid branch in Part 4 (re render with errors so the user can fix them) but a redirect used for the successful branch, that split is PRG, not a style preference.

But a redirect throws away the in memory model you just built, so how does a flash message ("Order placed!") survive the trip? That's TempData, either accessed as a dictionary or via the attribute on a property. Its default provider is cookie based: the payload is encrypted with the framework's data protection machinery, Base64Url encoded, and chunked across cookies with a practical ceiling around 4096 bytes per cookie. It is deliberately not compressed, compressing attacker influenced data together with secrets is exactly the shape of the CRIME/BREACH class of attack, so the framework accepts the larger payload rather than take that risk. This is why "my flash message works locally and silently vanishes in production" is almost always a size problem once you know to look for it. Reading TempData has two flavors: reads a value without marking it for deletion (so a second read, elsewhere in the same request or a later one, still sees it); (or a bare Keep) re marks an already read value to survive past this request, for the case where you need it to live through more than one redirect. If cookie size or the trust boundary argues against putting the payload in a cookie at all, switching to the session backed provider is a small configuration change, but session brings its own catch: session cookies are not marked essential by default, so a cookie consent gate that blocks non essential cookies can silently take your session state with it.

The rung's real skill isn't memorizing TempData's mechanics, it's the placement decision: which piece of state belongs where.

State that belongs in the URL should be in the URL, because it's shareable, bookmarkable, and survives multiple tabs, a search page's filters are the canonical example. TempData is for one shot cross redirect messages, nothing longer lived. Session is for per user working state you've genuinely accepted might disappear. Anything that must survive is a database row, full stop, no exceptions for convenience.

The deliverable: implement the full PRG loop with a flash message that survives exactly one redirect. Then deliberately overflow TempData with an oversized object and watch the message silently fail to appear, switch the same code to the session provider and watch it work, then re solve the original problem a third way with no TempData at all, proving you can recognize when it's the wrong tool, not just how to use it.

Part 8, Security: Antiforgery and Auth Integration Advanced.

Security arrives after forms and state, not before, because it's a property of the flows you already built, not a separate subsystem bolted on top. You cannot reason usefully about CSRF until you understand exactly what a forged cross site POST would do to a session your app already trusts.

CSRF works by exploiting the fact that a browser will happily attach a user's session cookie to any request to your domain, including one triggered by a malicious page the user has open in another tab. The defense is a second, unguessable token that a legitimate form carries alongside the cookie, one the attacker's page has no way to know, and the server rejects any state changing request missing a valid one. Razor Pages are antiforgery protected by default, because the FormTagHelper automatically injects a hidden RequestVerificationToken input into every it renders. That's the entire reason forms "just work" without you thinking about CSRF at all, and exactly why a hand rolled fetch POST that skips the rendered form suddenly gets rejected: it never carried that hidden field.

Three filters control validation, and they differ in ways that matter enough to memorize:

Applying globally is a classic self inflicted outage, because it validates GET requests too, and ordinary navigation breaks. Two more facts worth knowing cold: enables antiforgery support and plain AddControllers does not; and the antiforgery middleware is auto registered for you by MapRazorPages, MapControllerRoute, AddMvc, and AddRazorComponents, but has to be added explicitly if you're doing Minimal API form binding outside any of those.

On the authentication side: cookie authentication used to redirect every unauthenticated request to the login page, which makes no sense for a JSON API caller expecting a status code, not an HTML redirect. The framework now distinguishes: known API shaped endpoints get a proper 401/403, while HTML page endpoints still redirect to login, with an override point available on the cookie auth events if you need to customize that split for a specific endpoint. In a mixed Pages plus API app, that's exactly the behavior you want by default.

The deliverable: post a form via a raw fetch call and get the 400 you deserve for skipping the token, then fix it properly by reading the token and sending it via the configured header rather than by disabling the protection. Separately, put a JSON endpoint and an HTML page behind the same cookie auth scheme, hit both while unauthenticated, and explain which piece of endpoint metadata is responsible for one returning 401 while the other redirects.

Part 9, The Client Boundary: ViewModels, MVVM's Real Home, and Islands Expert.

Everything below this rung is a prerequisite for it. You can't judge where a presentation model belongs until you've felt binding, validation, and composition firsthand; you can't correctly scope an "island" of client interactivity until you understand exactly what a server render already gives you for free.

Start with the ViewModel, and be deliberate about it: a per view presentation model is a class whose only job is to carry exactly the data one specific view needs, shaped exactly how that view needs it, formatted dates, a flag computed from three underlying fields, a label chosen by business rule. It is not your domain entity, and passing the entity directly is the shortcut that always eventually costs you: the view ends up either missing computed data it needs or exposed to properties it should never have touched (which loops right back to the overposting risk from Part 3, now on the output side instead of the input side).

Say the MVVM part out loud, because the guide's own title invites the confusion. MVVM is a client side.NET pattern. It exists to solve one specific problem: a long lived UI object graph that must stay in sync with a long lived state object graph, using change notification (INotifyPropertyChanged) and two way data binding as the mechanism. It's the pattern behind WPF, WinUI.NET MAUI, and Uno apps, commonly implemented today with a source generator based toolkit providing base classes for observable objects and relay commands. In server rendered ASP.NET Core, there is no two way binding and no notification loop to maintain, remember the sentence from the top of this guide: the server renders once and forgets. So when a Razor Pages or MVC codebase uses the word "ViewModel," it means a per view DTO, a one way, one shot data carrier, and nothing more. That's a genuinely valuable, worth taking seriously pattern. It is simply not MVVM, and importing commands, observables, or a full "ViewModel layer" architecture on the strength of a shared word is a category error.

Look closely at the right hand box: there is no arrow running back from the view to the ViewModel. That missing arrow is the entire argument for why MVVM doesn't transfer, there's nothing to keep synchronized, because nothing stays alive long enough to need syncing.

When a page genuinely needs live interactivity beyond what a full page reload can offer, add an island: a small, bounded region of the page with an explicit, versioned data contract, not a creeping rewrite of the whole page into a client framework. Two supported shapes exist. First, a plain JS/framework mount point: render the data the component needs as JSON into the page (a attribute or an embedded block), mount the component against a known element, and treat that JSON shape as an API contract you version deliberately. Second, an embedded Razor component, brought into an existing MVC or Razor Pages app via server side interactive hosting, the Component Tag Helper renders a component's output into the page at a chosen render mode. This path has real, documented limits worth knowing before you commit to it: components embedded this way cannot be dynamically rendered after the app has started, they cannot use view/page specific features like sections or partials, and rendering them from a fully static HTML page (outside the hosted app) is unsupported. That constraint list is often exactly what decides the JS island versus Razor component question for a page that already leans heavily on sections and partials from Part 5, a page built that way is a poor fit for the embedded component path.

The deliverable: design a ViewModel for a genuinely awkward page, one whose data spans three entities and needs real formatting decisions, and defend every single property on it against "why not just pass the entity?" Then add one interactive island to that page two different ways (a JS mount point against a JSON payload, and a separately embedded Razor component), and write down which one you would actually ship, and why.

Part 10, Judgment: Architecture, Testing Strategy, and Evolution Master.

Everything below this rung was knowledge. This rung is calibration. The distinguishing skill at this level isn't knowing more individual features, it's correctly sorting decisions into organizational (make it once, write it down, apply it consistently) versus technical (there's a defensible right answer, go find it).

The architecture call is organizational. Pages vs MVC is the same framework, the same primitives, effectively identical performance, and freely mixable, so decide it on team shape and code locality (does the handler logic want to live next to its markup, or does one controller genuinely serve many views), not on an imagined capability gap, and resist quoting specific performance numbers in the decision record. The genuinely technical calls sit elsewhere in the ladder: whether a given surface needs client state at all, where that state should live if so (Part 7), where the trust boundary sits (Part 8), and how much client side machinery a page has actually earned (Part 9). A good decision record makes the organizational choices boring and unambiguous, so the technical ones get the scrutiny they deserve.

The test strategy is two cheap layers stacked on each other.

A PageModel or a controller is, underneath the framework attributes, just a plain class, construct it directly, hand it fake dependencies, call OnPostAsync (or the action method) yourself, and assert on the IActionResult it returns. No framework has to be running for that layer at all. Above it, a test hosting harness boots the real application in memory, with real routing, real filters, real antiforgery validation, and real dependency injection wired exactly as production would wire it, which requires Program to be a reachable type (a one line addition, if the app uses top level statements), and is typically consumed through a shared test fixture that boots the app once per test class. The characteristic first failure at this layer is a 400 on a POST, because the test client never carried an antiforgery token, solving that properly, by fetching the page first, extracting the real token, and posting it back, rather than by disabling antiforgery in the test app, is a good proxy for whether the team actually understands Part 8 or just worked around it.

The evolution posture is a stance, not a scramble. ASP.NET Core versions track.NET exactly, obsoletions get announced with a specific warning code well ahead of any removal, and the mature response to seeing one in a build log is to treat it as a scheduled migration, not an emergency. You already met the pattern in Part 1, obsolete runtime compilation, move to build time plus Hot Reload. The same shape recurs for other legacy hosting and configuration APIs as the platform evolves. No removal version gets announced ahead of time for most of these; the documentation says "a future release," and asserting a specific version in your own notes is inventing a fact you don't have.

Knowing what you cannot claim is itself part of the skill at this rung. Don't describe either front door as legacy or as superseded by Blazor, nothing in the documented platform supports that claim, and both remain actively maintained and documented. Don't present unreleased version behavior as available today. Don't quote specific third party library versions or head to head benchmark numbers as if they were framework guarantees rather than snapshots in time. An architect who clearly marks the edge of their own certainty is more useful to a team than one who fills every gap in with confident sounding invention.

The deliverable: write a two page decision record for a real or realistic codebase, which surfaces are Pages, which are MVC, where islands are permitted and what contract they must publish, what the test pyramid looks like layer by layer, and what the team's actual process is the day a build starts failing on a new obsoletion warning. Then implement enough of the test layer to prove the strategy is executable, including one integration test that successfully posts a form carrying a valid antiforgery token end to end.

The workflow (copy this).

A repeatable order of operations for building any real page or feature in this framework, regardless of which front door you're using:
Pick the door deliberately. Page focused, CRUD shaped, handler and markup belong together becomes Razor Page. Many views sharing one controller, or an API surface alongside views becomes MVC controller. Write the reason down, don't default silently.
Model the request, not the database. Decide what data this specific view needs and what shape a form submission back will take, before writing a single line of markup.
Write the Razor view against a typed. Loops, conditionals, formatted values. Let the default HTML encoding stay on; never reach for Html.Raw without a specific, stated reason.
Wire the handler or action. OnGet/OnPostAsync or the equivalent controller action. Bind onto a purpose built input model, never directly onto a domain entity, and never enable SupportsGet without a reason.
Validate before you trust anything. DataAnnotations for the easy per field rules, IValidatableObject or a custom attribute for anything cross field, and always check ModelState.IsValid explicitly before proceeding, there is no free 400 outside.
On success, redirect, never render. PRG, every time a POST changes state. Carry a flash message through TempData only if it's genuinely one shot; put durable state in a database row.
Pull repeated chrome into layouts, repeated markup into partials or view components, repeated attributes into tag helpers. Decide which one with the Part 5 flowchart, don't guess.
Confirm the antiforgery token survives the whole path, especially the moment you introduce any fetch/JS call that bypasses a rendered.
Add interactivity only as a scoped island, with an explicit versioned data contract, only after the fully server rendered version already works.
Test the PageModel/controller as a plain class first, then cover the real end to end path, including a real antiforgery token, with one integration test through the hosted app.

Produce the artifact.

A working, end to end demonstration that ties every rung together in one small app:
A Razor Page list view and a Razor Page detail view with a route parameter (Part 2), sharing a layout with a scripts section (Part 5).
A create/edit form page with on a dedicated input model, not the domain entity, covering a nested object and a small collection (Part 3), with all four kinds of validation rule and a proof that they hold with JavaScript disabled (Part 4).
The same feature rebuilt as an MVC controller and views inside the same app, sharing the layout, the partials, and the validation attributes already written, plus one filter (logging or a permission check) applied across both surfaces (Part 6).
A successful POST that redirects rather than renders, carrying a one shot flash message via TempData, with a second version of the same flow re solved without TempData to prove the placement judgment (Part 7).
A fetch based POST that fails the antiforgery check, then a fixed version that sends the token correctly via the configured header, alongside one JSON endpoint and one HTML page behind the same cookie scheme demonstrating the 401 vs redirect split (Part 8).
A dedicated ViewModel for the most awkward page in the app, defended property by property, plus one interactive island with a stated JSON contract (Part 9).
A short written decision record covering which surfaces are Pages versus MVC and why, plus one PageModel unit test and one full integration test that posts a form with a real antiforgery token (Part 10).

Building all seven pieces in one small solution, in this order, is the fastest way to feel the "one kitchen, two dining rooms" claim as fact rather than as something you were told.

Pitfalls.
Forgetting. The file is a plain view, not a page, silently unroutable, and the resulting 404 gives you almost no signal about why.
Binding directly onto a domain entity. Every public settable property becomes an overposting target the moment you do this, whether or not your form ever rendered an input for it. Always bind onto a purpose built input model instead.
Turning on SupportsGet out of habit because "the value isn't binding," instead of diagnosing why the source or the name mismatch is actually happening.
Checking nothing after a bind. A handler that never inspects ModelState.IsValid accepts bad data every single time, silently, with no error and no crash to notice.
Trusting client side validation as the boundary. It's a UX layer riding on and jQuery Unobtrusive Validation; a curl request or a script kiddie's browser console ignores all of it. The server check is the only one that matters for correctness.
Rendering on the success path of a POST instead of redirecting. Without PRG, hitting refresh resubmits the exact same POST, the "I ordered two of these by accident" bug, self inflicted.
Overstuffing TempData and being surprised when a flash message silently disappears in production once the encrypted, chunked cookie payload crosses its practical size ceiling.
Applying globally and taking down every GET request in the app, because that filter, unlike, validates GET too.
Hand rolling a fetch POST and being confused by the resulting 400, having forgotten that the framework's own rendered was silently doing antiforgery token injection for you the whole time.
Importing MVVM vocabulary, commands, observables, a "ViewModel layer", into a server rendered app on the strength of the shared word "ViewModel," when the server rendered version is a one way DTO with no notification loop to maintain.
Believing Razor Pages and MVC are in competition, or that one is legacy relative to the other. They are one framework, two organizational shapes, fully supported, freely mixable, the choice is about code organization, not capability.
Asserting a specific unreleased version behavior, a specific removal version for a deprecated API, or a specific third party library version as settled fact in a design document, when the honest answer is "not yet documented" or "check when you actually need it."

Terms used.
Razor, the templating/view engine that compiles markup with embedded C into a renderable view, using as the transition character between HTML mode and C mode.
PageModel, the code behind class backing a Razor Page, holding one handler method per HTTP verb it answers.
Handler, a method on a PageModel following the convention (OnGet, OnPostAsync, OnPostDeleteAsync).
Model binding, the framework mechanism that matches incoming request values (form, route, query) onto C parameters or properties by name.
Overposting, a client submitting extra fields, beyond what a form intentionally exposed, that a naive bind onto entity setup accepts anyway.
ModelState, the dictionary of binding and validation failures accumulated during a request, checked via ModelState.IsValid.
DataAnnotations, the attribute based validation rules (, etc.) applied directly to model properties.
jQuery Unobtrusive Validation, the client side library that reads attributes emitted from DataAnnotations and performs live in browser validation as a UX convenience only.
Layout, the shared page chrome ( Layout.cshtml) that wraps individual view content via and named slots.
Partial, a markup only reusable fragment rendered with the caller's own model, via.
View component, a reusable fragment with its own backing class that can inject services and fetch its own data independently of the calling page.
Tag helper, server side C that runs against HTML like markup in a file, generating or transforming the rendered output (, custom ones you write).
Filter, a pipeline stage (authorization, resource, action, exception, or result) that wraps controller actions (or, as a page filter, Razor Page handlers) to apply cross cutting logic once instead of per action.
Area, a folder based partitioning mechanism for grouping a self contained set of routes and views (Pages or Controllers) under one application.
PRG (Post Redirect Get), the pattern where a successful POST handler redirects to a GET instead of rendering directly, so a browser refresh cannot resubmit the POST.
TempData, cross redirect, cookie backed (by default) storage for one shot data like a flash message, encrypted and chunked with a practical per cookie size ceiling.
Session, server side, per user working state tied to a session cookie that is not marked essential by default.
CSRF (Cross Site Request Forgery), an attack exploiting a browser's automatic attachment of session cookies to any request to your domain, defended against with an antiforgery token a forged request cannot know.
Antiforgery token, the RequestVerificationToken value the framework auto injects into rendered forms and validates on unsafe verb requests.
ViewModel (in this framework's sense), a per view presentation DTO shaped exactly for one view's needs; explicitly not the client side MVVM pattern.
MVVM, a client side.NET pattern (WPF, WinUI.NET MAUI, Uno) built on two way data binding and change notification between a long lived view and a long lived ViewModel object graph.
Island, a deliberately bounded region of client side interactivity embedded in an otherwise server rendered page, with an explicit, versioned data contract.
WebApplicationFactory style integration testing, booting the real application in memory, with real routing, filters, antiforgery, and DI, for tests that exercise the full request pipeline rather than a single class in isolation.

Going deeper./rubric.md, score yourself 1, 10 on each rung and find the next one to work on./concepts.md, the full route up, rung by rung, with the reasoning for the ordering./dictionary.md, every term in the ladder, defined in one place./tools.md, the instrument panel: what to run, inspect, and log while working through this material./debug.md, the debugging playbook for when a page, a bind, or a redirect doesn't do what you expected.
Per rung depth./lessons/L01 razor syntax and the render model.md through./lessons/L10 architecture testing and evolution.md, each lesson expands one part of this file into full depth with its own worked examples./csharp dotnet/ index.md, the language, runtime, hosting model, dependency injection, and EF Core underneath everything in this guide./web auth/ index.md, cookies, sessions, tokens, and identity in depth, beyond the antiforgery and cookie auth integration covered here./forms at scale/ index.md, form design and validation UX patterns beyond any single framework./owasp top 10/ index.md, CSRF, XSS, and the HTML encoding defaults from Part 1, in their wider security context./integration e2e testing/ index.md, where the hosted integration test layer from Part 10 fits inside a full test strategy./url as state/ index.md, the deeper case for putting shareable, bookmarkable state in the URL, referenced in Part 7's placement decision.


Part 5. Razor Syntax And The Render Model.

Razor Syntax and the Server Render Model.
Read and write Razor: the @ transition, expressions, code blocks, control flow, @model/@using/@inject, HTML encoding by default, and the build time compilation model with Hot Reload as the dev loop.

Tier: Beginner
Lesson handle: L01 razor syntax and the render model

Intuition.

Picture a mail merge letter template. You have a paragraph of English text with a few blanks in it, and a spreadsheet of names, amounts, and dates. A program walks the spreadsheet, drops the right values into the blanks, and prints one finished letter per row. The person reading the letter never sees the template or the spreadsheet. They just get a sheet of paper with real words on it.

Razor is that mail merge engine for HTML, and C is the language that fills in the blanks. A file is mostly HTML, literal text you'd write by hand, with little pockets of C dropped in wherever you need something computed: a value from a database, a loop over a list of orders, an if that decides whether to show a "sale" badge. The character is the signal that says "stop reading this as HTML, start reading this as C." When the page runs, the engine walks through the file top to bottom, executes every pocket of C, substitutes the results into the surrounding HTML, and hands back one finished document, like the letter, not the template.

That's the whole idea. Everything else in this lesson is vocabulary for how you mark where the blanks are and what kind of C goes in them.

What's actually happening.

The @ transition character.

Razor's one core trick is a single symbol, that toggles the parser between "HTML mode" and "C mode." Outside of an, everything is literal markup, printed exactly as written. The instant the parser sees, it switches into C parsing and stays there until the C construct it's parsing naturally ends, a semicolon, a closing brace, or (for a bare expression) the end of an identifier chain. Then it drops back into HTML mode automatically. You never explicitly "close" an; the grammar of the C you wrote tells the parser where to stop.

That single rule produces every syntax form in this lesson. Learn to read as "the following token(s) are C, and Razor is smart enough to know where that C ends," and the rest is just cataloguing which C constructs commonly show up after it.

Implicit expressions.

The simplest form is an implicit expression: followed directly by a C expression.

evaluates the expression, converts the result to a string, and writes it into the output in place. Razor's implicit expression parsing is intentionally conservative, it consumes a dotted identifier chain (user.Name, order.Customer.Address.City) but stops at things like a bare parenthesized sub expression with operators inside it, because that would be ambiguous with plain text. That's why the second example wraps the expression in parentheses. The parentheses are explicit expression syntax, they tell Razor "everything inside here, however complex, is the C expression; evaluate the whole thing and print the result." You'll reach for explicit expressions any time you have arithmetic, string concatenation, or a ternary that would otherwise confuse the parser about where the C stops and the HTML resumes.

Code blocks.

Sometimes you don't want to print a value, you want to run a statement, like declaring a local variable, that doesn't itself produce output. That's a code block.

Inside, you're writing ordinary C statements, full lines with semicolons, not something Razor evaluates and prints. Nothing inside the block is emitted to the page unless you separately write an or drop back into literal HTML. Think of a code block as a scratch pad: it's where you stage values, call helper methods, or compute a flag you'll test in an a few lines down.

Control flow: @if, @foreach, @switch.

Because Razor pockets contain real C, ordinary control flow statements work the same way they do in a method body, you just prefix the keyword with when you're transitioning from HTML into it, and any HTML nested inside the block is parsed back into HTML mode automatically.

Notice the nesting: the block is C, but the inside it is HTML again, and inside that transitions back to C for just that expression. Razor is tracking a stack of "which mode am I in" as it descends through the braces and tags, that's what lets you freely interleave markup and logic without ever writing a print statement by hand. works the same way for multi branch logic:

@model.

(lowercase, at the top of the file) is a directive, a Razor specific instruction, not a printed expression, that declares the strongly typed shape of data this view expects to receive. Once declared, Model (capitalized, the property Razor generates for you) refers to whatever instance was actually passed in when the page was rendered.

The distinction matters: is a compile time declaration ("this file's Model property has type Foo"), and Model.Property is a run time read of the actual object handed to this render. If you write and then try to read a property that doesn't exist on that type, that's a compile error, caught before the app ever ships, which is a big part of why the build time compilation model (below) is worth caring about.

@using and @inject.

is the same thing you already know from the top of a file, it brings a namespace into scope for the rest of the file (or, when placed in a shared ViewImports.cshtml, for every view under that folder tree) so you can reference types without fully qualifying them.

pulls a service out of dependency injection and exposes it as a typed property you can use directly in the view:

Reach for sparingly, it's a legitimate escape hatch for view only concerns like formatting helpers or feature flag checks, not a way to smuggle business logic into a template. If you find a view injecting five services and making decisions with them, that's usually a sign the decision belongs in the page/controller class instead, one rung up the composition ladder covered later.

@functions.

lets you define members, methods, local helper types, that become part of the generated class for this view, rather than statements that run inline during rendering.

The difference from a code block is intent: a block runs top to bottom as the page executes, like the body of a method. A block declares things you can call from anywhere else in the file, closer to declaring a private method on a class, which is literally what's happening under the hood (more on that in the next section).

Comments.

Razor has its own comment syntax, distinct from both HTML comments  and C comments. The distinction is not cosmetic:

An HTML comment still gets evaluated for any expressions inside it and ends up in the response the browser receives, anyone can view source and read it. A Razor comment is removed during compilation and never appears in the output at all. If you're leaving a note for the next developer about why some markup looks the way it does, is usually what you want; you're not trying to ship that note to every client that loads the page.

HTML encoding is the default, and that default is a security feature.

Here is the detail that matters more than any of the syntax above: when you write in a text position, Razor HTML encodes the result before writing it out. Characters like, and get turned into their escaped entity forms (, ) automatically, every single time, with no extra code from you.

Concretely: if Model.Comment is, then in your view does not inject a live tag into the page. It prints the literal, inert text on screen, the tag characters have been escaped so the browser treats them as text, not markup. This is what stands between "user typed something into a form" and "that user's browser executable script runs on every other visitor's screen", a class of vulnerability called cross site scripting (XSS). Automatic encoding means the safe behavior is also the default, zero effort behavior: you have to actively opt out to get unsafe behavior, rather than actively opt in to get safe behavior. That inversion is deliberate and it is the single most important fact in this lesson.

Sometimes you genuinely have a string that already contains real HTML you want rendered as HTML, content from a trusted rich text editor, for instance, that was already sanitized upstream. For that narrow case, Razor exposes an escape hatch, or returning something that implements IHtmlContent from a helper method, tells Razor "skip the encoding step, write these characters straight into the output as markup." This is not a shortcut to reach for because encoding is inconvenient, it is a deliberate, narrow override you use only when you have already established, through some other mechanism, that the content is safe to render unescaped. Every use of Html.Raw on a string that traces back to user input, unsanitized, is a potential XSS hole. Treat it the way you'd treat disabling a compiler warning: it should be rare, and each instance should be defensible on inspection.

The server render mental model.

This is the frame the rest of the ladder builds on, so it's worth being explicit about what does and doesn't happen.

A request arrives at the server. The framework locates the compiled Razor page or view class that handles it, and runs its C, your blocks, your s, your s, whatever calls out to a database or a service. That C executes exactly once, top to bottom, for this one request. As it executes, the engine is building up a single HTML string, interleaving the literal markup you wrote with the encoded results of every it evaluated along the way. When execution finishes, that complete string is sent back over the wire as the HTTP response body. The browser receives it, parses it, and paints it. There is no ongoing connection between "the C objects that existed while rendering" and "the DOM the browser is now displaying", once the response is sent, the server side objects are gone. If something on the page needs to change, the standard path is a whole new request, which runs the C again from scratch and produces a whole new HTML string.

Contrast this with the mental model of a single page application (SPA) framework, where the browser holds a live, structured representation of the UI in memory, a virtual DOM, or an equivalent, and the framework's job on every data change is to reconcile: diff the new desired state against the old rendered state and patch just the parts of the real DOM that changed, without a full page reload. That reconciliation loop is powerful, but it requires the browser to keep running framework code and holding framework state indefinitely, and it requires the server (or an API layer) to communicate in data, not in ready made HTML.

Razor's server render model has no reconciliation step because there is nothing on the client to reconcile against. The browser isn't holding a virtual anything, it's holding whatever HTML it was last given, full stop. This is simpler to reason about (the entire state of the page, at any moment, is "whatever HTML string the server most recently sent"), but it also means that anything resembling a live, in place UI update needs a different mechanism layered on top, that's a topic for later in the ladder, not this lesson. For now, the model to internalize is: request in, C runs once, HTML string out, browser holds no framework state to reconcile.

Compiled at build time, and why runtime compilation is now the wrong default.

Under the hood, a file isn't interpreted line by line at request time the way a script might be. It's compiled into an ordinary C class as part of your project's build, the literal HTML becomes calls that write string fragments, and your pockets become the surrounding C statements and expressions in that generated class's render method. By the time your app is running in production, "rendering a view" means "invoking a compiled method," not "parsing and interpreting a text file."

Historically, ASP.NET Core also offered an opt in runtime compilation package (referenced via, enabled with a call like ) that would recompile files on the fly whenever they changed on disk, without a full rebuild. As of.NET 10, that package is obsolete: using it now emits compiler warning ASPDEPR003, and if your project treats warnings as errors, a build using it will fail outright. Microsoft's current guidance is to use build time compilation for production, which you get by default, no configuration needed, and to rely on.NET Hot Reload for the fast edit and see it update loop during development instead. The docs don't name a specific future release where runtime compilation will be removed entirely, only that it's on that path, so if you inherit an older project that still references it, read that as "this needs to be migrated," not "this is a supported alternative path."

The reason this isn't just a deprecation footnote is the second half of that guidance: runtime compilation and Hot Reload are not two options of equal standing, enabling runtime compilation actively disables Hot Reload. They solve overlapping problems (both exist to let you see changes without restarting the app) but Hot Reload is the modern mechanism, integrated with your build and your IDE/CLI dev loop, while runtime compilation is the older mechanism it superseded. Reaching for the obsolete package doesn't just mean carrying a deprecation warning, it means giving up the newer, better tool to get a worse version of the same convenience.

The workflow (copy this).
Start every file's data contract with if the view expects a specific type. Put it on the first line, the compiler needs it before anything else references Model.
Add (or rely on a shared ViewImports.cshtml) for any namespace you reference by short name. Add only for services the view itself needs to read from, not to smuggle in business logic.
Write your markup as plain HTML. Reach for only at the exact point you need computed content or a control flow decision, implicit expressions  for simple reads, explicit expressions  for anything with operators, for staging statements, // for branching and iteration.
Default to letting HTML encode everything. Do not reach for Html.Raw or IHtmlContent unless you can point to specifically why this string is already safe to render unescaped, and say so in a comment when you do.
Use for notes you don't want shipped to the browser; use only for the rare case where you actually want the comment visible in view source.
During development, edit and save, let Hot Reload push the change into the running app. Don't add runtime compilation to "make edits show up faster"; that trades away Hot Reload for an obsolete, warning emitting package.
Before shipping, do a normal build. If it succeeds, your files are now compiled C classes sitting in your output assembly, not text files the server will re parse per request.

Produce the artifact.

A minimal but complete Razor view exercising every construct in this lesson:

Read it top to bottom and narrate what each transition does: fixes the compile time type; / bring in a namespace and a service; the comment vanishes before it reaches the browser; the block computes hasDiscount without printing anything; /else picks which price markup to emit; picks between "no reviews" and a rendered list, with a nested and an implicit expression per review; and every / read is HTML encoded automatically, with no manual escaping written anywhere in this file. That's the whole grammar.

Pitfalls.

Reaching for Html.Raw out of convenience, not necessity. The moment looks wrong because it's showing literal instead of bold text, the tempting fix is to wrap it in Html.Raw and move on. Stop and ask where that description came from. If it's user submitted, that fix just opened an XSS hole, a submitted description of will now execute in every visitor's browser. The correct fix is almost always either: sanitize the content upstream and store it already safe, or don't allow HTML in that field at all. Html.Raw should be a decision you make once, with a clear justification, on the small number of fields you've explicitly verified are safe, not a habit you reach for whenever encoding gets in the way.

Confusing an HTML comment with a Razor comment. still evaluates the expression and still ships the result to the browser inside an HTML comment, anyone reading view source sees it. If a note (internal debugging info, a TODO, a reason some markup is weird) isn't meant for the client, it needs, not.

Forgetting that in implicit expression form stops at the first ambiguous character. Writing unparenthesized doesn't do what it looks like it does, Razor's implicit expression parser reads as the expression and then treats as literal HTML text, silently printing it verbatim next to the price. If output looks like on the page instead of the multiplied total, that's this bug. Wrap the whole thing in.

Enabling to solve a slow feedback loop. This was the standard answer in older tutorials and Stack Overflow threads, and it's now the wrong one, it emits an obsolete API warning (ASPDEPR003), breaks a TreatWarningsAsErrors build outright, and, worse, disables the Hot Reload dev loop that already solves the problem it was meant for. If edits aren't showing up during development, check that Hot Reload is actually running rather than reaching for the old package.

Mixing up and Model. (lowercase, directive, top of file, no usage next to it) declares the type. Model (capitalized, used anywhere else in the file body, no leading needed inside an already C context, or with the leading when transitioning from HTML) is the actual instance at render time. Writing where you meant is a compile error waiting to teach you the difference the hard way.

Terms used.
Transition character, the symbol that switches the Razor parser between literal HTML mode and C expression/statement mode; where the C construct that follows it naturally ends is where the parser automatically switches back.
Implicit expression, followed directly by a simple dotted C expression (e.g. ), printed HTML encoded in place.
Explicit expression, used when the expression contains operators or anything else that would confuse the simpler implicit expression parsing.
Code block, a region of ordinary C statements that execute but do not themselves print anything, used for staging local variables or logic before you use them elsewhere in the file.
Directive, a Razor specific instruction like, or that configures the generated class rather than producing output at that point in the markup., declares the compile time type of the Model property for this view.
Model, the generated property holding the actual object instance passed to this render at request time., pulls a service from dependency injection and exposes it as a typed property usable directly in the view., declares members (methods, helper types) that become part of the view's generated class, callable from anywhere in the file, as opposed to statements that run inline.
HTML encoding, converting characters with special meaning in HTML (, etc.) into escaped entity forms so a browser renders them as literal text rather than interpreting them as markup; Razor does this automatically for every printed in a text position.
Cross site scripting (XSS), a vulnerability class where unescaped user controlled content is rendered as live markup/script and executes in another user's browser; automatic HTML encoding is the primary defense Razor provides by default.
Html.Raw / IHtmlContent, the deliberate escape hatch that tells Razor to write a string into the output without HTML encoding it; appropriate only for content already established as safe.
Reconciliation, the SPA framework concept of diffing a new desired UI state against previously rendered client side state and patching only what changed; explicitly does not apply to Razor's server render model, which has no persistent client side framework state to diff against.
Build time compilation, the default and current model where files are compiled into C classes as part of the normal project build, before the app ever runs a request.
Razor runtime compilation, an opt in package  that recompiled views on the fly at request time; obsolete as of.NET 10 (ASPDEPR003), and known to disable Hot Reload while active.NET Hot Reload, the current mechanism for seeing (and C ) edits reflected in a running app during development, without a full manual rebuild and restart, and without giving up build time compilation.

Going deeper.

The next lesson, L02, Razor Pages: @page, PageModel, and Handlers, builds directly on the render model established here: it takes the "request in, C runs once, HTML out" cycle and shows how Razor Pages structures the C side of that cycle into a PageModel class with named handler methods, rather than a single unstructured code block at the top of the file. Everything about /Model in this lesson carries over unchanged, Razor Pages just gives you a proper class to put that logic in.

For the composition primitives briefly gestured at here (breaking a big view into reusable pieces), see L05, Layouts, Sections, Partials, View Components, Tag Helpers. For the point where the server render model in this lesson meets a client side interactive island and the mental model genuinely does shift, see L09, ViewModels, MVVM's Real Home, and Client Islands.


Part 6. Razor Pages Page Model And Handlers.

Razor Pages: @page, PageModel, and Handlers.
Wire up Razor Pages, understand that @page is what makes a file a page, master file system routing and route template overrides, and write On Verb Handler Async handlers including named handlers and redirects.

Tier: Beginner
Lesson handle: L02 razor pages page model and handlers

Intuition.

Picture two file cabinets in the same office. One cabinet holds forms, printed sheets with a stamp in the corner that says "THIS IS A FORM, PROCESS ME." The other holds reference sheets, the same kind of paper, same folders, same filing structure, but no stamp. A clerk walking past can't tell them apart by folder location, by filename, by content style, or by which drawer they're in. The only thing that separates a form from a reference sheet is that stamp.

That's the entire relationship between a Razor Page and an ordinary Razor view. Both are files. Both can live in nested folders. Both can use the same syntax you learned in L01, the transitions, the C blocks, the HTML mixed in. The stamp is one directive at the top of the file. If it's there, the file is a self contained, routable, directly requestable page with its own handler class behind it. If it's not there, the file is a view, inert markup that only renders when something else (a controller action, or another page) asks for it. Same cabinet, same folders, same paper. One stamp changes everything about how the framework treats the file.

Once you've filed a form under, the building itself organizes your mail room for you. Drop a file at and the framework doesn't make you write a route for it, the folder path is the route, for free. That's file system routing, and it's the second big idea this lesson covers: a convention so strong that most of the time you never touch a route table at all. You only reach for an explicit route template on the directive when the convention doesn't say what you want, a numeric ID segment, an optional handler name, or an address that lives somewhere entirely different from where the file sits on disk.

And once a request lands on a page, something has to decide what to do, was this a browser just asking to see the page, or a form submission with data attached? Razor Pages answers that with another naming convention: methods named OnGet, OnPost, OnPostDelete, and so on, matched to the HTTP verb and, optionally, a handler name carried in the request. Learn the convention once and you can read the intent of any handler method just from its name, the same way you can read a form letter's purpose just from its subject line.

What's actually happening.

Wiring it up. A Razor Pages app needs two lines in the application's startup code before any of this works. registers the services Razor Pages needs, model binding, page discovery, the Razor rendering engine tied into the pages pipeline. tells the routing system to actually look at the Pages folder and turn marked files into reachable endpoints. Without the first line, the services aren't there to be found. Without the second, the services exist but nothing routes to them. Both are required; neither substitutes for the other.

The one rule that matters more than any other in this lesson. A file becomes a Razor Page if and only if its very first line is the directive. That's it. That's the whole distinction. There is no separate file extension for pages versus views, no special folder name that flips a switch, no attribute you apply somewhere else. must be the first directive in the file, before, before anything else meaningful. A file without is a regular Razor view: something a controller renders, or something a page includes as a partial, but never something a browser can navigate to directly by URL and have it stand on its own the way a page does. Keep this front of mind every time you look at a file in a Razor Pages project: check the top line first. That single line is the entire answer to "is this a page or a view."

File system routing. Razor Pages derives a file's URL from its path underneath the Pages folder, which acts as the routing root. becomes reachable at. becomes (or, which the framework treats as equivalent to the root for index files). There's no route table to maintain by hand for the common case, you create a folder, you create a file, the URL exists. This is the same convention over configuration instinct you may recognize from other frameworks that map folders to routes, except here it's baked into the ASP.NET Core routing system itself, not layered on by a third party tool.

Overriding the convention with a route template. File system routing is a default, not a cage. The directive accepts a route template string, and when you supply one, it appends to (or in some forms replaces) the file derived route, adds an optional integer route parameter after the file's own path segment. A page at with this directive becomes reachable at both and, with available as a route value the handler can bind., adds an optional route segment that carries a handler name, letting the handler be selected from the URL path itself rather than a query string., a route starting with is treated as relative to the app root and effectively relocates the page's address to wherever you specify, regardless of where the file sits inside Pages., the prefix is the app root relative form used elsewhere in ASP.NET Core (you'll see the same prefix on asset paths); on it anchors the route the same way the leading slash form does.

The mental model: file location decides the default route, and the string on is where you go to say "no, put it somewhere else" or "add a parameter segment here."

The PageModel and @model. A Razor Page's logic doesn't have to live inline in the file, and for anything beyond the trivial, it shouldn't. The common pattern is a code behind class that derives from PageModel, conventionally named after the page with a extension (Contact.cshtml.cs behind Contact.cshtml). The file connects to it with naming the PageModel type, giving the markup strongly typed access to whatever properties and handler results that class exposes. This is the same directive you'd use in a plain MVC view to type it against a view model, the mechanism is identical, only the class it's pointing at (a PageModel subclass) is specific to pages.

Handler methods: the convention. Once a request is routed to a page, the framework has to pick which method on the PageModel actually runs. It does this by name, following a pattern:
OnGet, runs for a GET request with no named handler.
OnPostAsync, runs for a POST request with no named handler (the Async suffix is a convention for async methods; the framework recognizes and awaits it, and it's stripped when matching the verb/handler name).
OnPostJoinListAsync, runs for a POST request that specifies the handler name JoinList.

That third one is where "named handlers" come in, and they exist because a single page frequently needs to handle more than one distinct action, a page with both a "Save Draft" button and a "Submit" button, say, each needing different logic, but both submitting to the same page. You invoke a named handler in one of two ways: from a form tag, (a tag helper attribute that rewrites the form's action URL to include the handler), or directly in a URL as a query string. Both roads lead to the same method, OnPostJoinListAsync, being selected instead of the plain OnPostAsync.

One more wrinkle worth knowing: OnHead falls back to OnGet when it isn't defined. A HEAD request is supposed to run the same logic as GET but return only headers, no body, and rather than making you write a duplicate handler for a verb you'll rarely think about, the framework quietly reuses your OnGet if you never wrote an OnHead.

Producing a result: Page. Inside a handler, the most common return value is Page, it tells the framework "render this page's own view using the current state of the PageModel." It's the Razor Pages equivalent of View in MVC (which you'll meet properly in L06): both mean "render the markup that belongs to me, right now, with whatever I've got."

Navigation: RedirectToPage. When a handler's job is done and the next move is to send the browser somewhere else, the classic case being finishing a POST and redirecting to a fresh GET, which you'll dig into properly in L07, the tool is RedirectToPage, and it accepts page references in several shapes, relative to the current folder. The means "a sibling of the page issuing this redirect.", relative but one folder up from the current page., absolute, rooted at the Pages folder itself, regardless of where the redirecting page lives., pass an area value in the route values object to target a page inside an ASP.NET Core area (a way of partitioning an app into self contained sections, each with its own Pages/Views subtree, worth knowing the term exists, not something you need to master here).

The relative forms  matter because Razor Pages projects tend to be organized into folders by feature, and writing "the Index page next to me" is more robust to reorganization than hard coding an absolute path every time.

ViewImports.cshtml and ViewStart.cshtml: hierarchical shared setup. Two conventionally named files let you avoid repeating boilerplate on every page:
ViewImports.cshtml typically declares a default namespace and brings in tag helpers with a line like, without this, the attributes you'll use constantly ( among them) simply wouldn't be recognized as tag helpers by any page in scope.
ViewStart.cshtml typically sets, giving every page in scope a default layout without each one having to state it.

Both files apply hierarchically: one placed at the root of Pages affects every page underneath it, and a copy placed deeper in a subfolder layers on top of (or overrides) the root one for just that subtree. This lets a feature folder opt into a different layout or extra imports without disturbing the rest of the app. And, worth saying plainly, because it's easy to assume these are page specific, both files work exactly the same way in an MVC project's Views folder. There's nothing Razor Pages specific about ViewImports.cshtml or ViewStart.cshtml; they're a Razor view engine convention that both approaches to server rendering share.

Here's the full round trip, from the first GET through a form POST to a named handler, followed by the redirect and refetch that closes the loop:

And here's how the folder tree under maps to routes by default, with the branch showing where an explicit route template on steps in and overrides the file derived path:

The workflow (copy this).
Confirm wiring exists: and in the application's startup code.
Create the file under, in a folder structure that matches the URL you want by default (e.g. for ).
Make the very first line. If you need routing beyond the file system default, put a route template string right after it, etc.
Add naming a PageModel derived class, and create that class (conventionally Contact.cshtml.cs).
In the PageModel, write OnGet (and OnPostAsync if the page has a form) using the naming convention. Add named handlers like OnPostJoinListAsync for any action that needs to be distinguished from the default POST.
In the markup, wire a form's submit button to a named handler with when needed; otherwise a plain targets the unnamed OnPostAsync.
Return Page to redisplay the current page, or, using, or rooted page names, to move to another page after a handler finishes.
Confirm ViewImports.cshtml (with the tag helper import) and ViewStart.cshtml (with a default Layout) exist at or above the folder, so tag helpers and layout apply without repeating them per page.

One more view of the same process, this time as the states a single request passes through inside the framework rather than the messages that cross the network:

Produce the artifact.

Sketch, on paper or in a scratch file, the following for one real page in a project you're working on (or a plausible one, if you're studying ahead of any real project):
The file path under and the URL it produces by file system routing alone.
Whether that default URL is good enough, or whether you'd add a route template on, and if so, exactly what template string and why (an optional ID? a handler segment?).
The full list of handler method names the page needs, written out in form, one per distinct action the page supports (plain GET, plain POST, and any named handlers for extra buttons/actions).
For each POST handler, what it returns on success (a, write out the exact relative or absolute form you'd use) and what it returns on failure (almost always Page).

Writing this out before touching code is the same discipline as sketching a form's fields before building the database table behind it, it forces you to notice, for instance, that "the delete button" and "the save button" on one page are going to collide unless you give them named handlers.

Pitfalls.
Forgetting and being baffled that a file 404s. If a file under doesn't start with, it is not a page, no route exists for it, no matter how it's named or where it sits. The framework will not error loudly about this; the URL you expect to work will simply not resolve. Check the first line first, always.
Putting after or other directives. The directive needs to be the first line of the file. Order matters here in a way it doesn't for most Razor syntax.
Expecting OnPost (no verb specific handler name) to fire for a named handler POST. If a form posts with or, the framework looks for OnPostJoinListAsync (or OnPostJoinList) specifically. If that method doesn't exist, you won't silently fall back to the plain OnPostAsync, you'll get a routing failure, because the handler name is part of what's being matched.
Confusing relative and absolute RedirectToPage forms and landing on the wrong page after a folder reorganization. and are resolved relative to the page issuing the redirect, not relative to the app root. Moving the redirecting page into a different folder silently changes what a relative redirect points at. If you want a target that never moves regardless of where the caller lives, use the rooted absolute form.
Assuming a route template on fully replaces file system routing rather than extending it. A relative template like appends to the file derived route; it's the leading slash and forms that relocate the route entirely. Test the actual resulting URL rather than assuming.
Skipping ViewImports.cshtml and then wondering why tag helper attributes render as inert HTML attributes instead of doing anything. Without the import in scope, the Razor engine doesn't recognize, and similar attributes as tag helpers, they just get written out literally as attributes on the HTML element, with none of their intended behavior.
Forgetting that OnHead quietly falls back to OnGet, and being surprised that a HEAD request runs GET logic (including any side effects that logic has). If an OnGet handler does anything beyond fetching data for display, a HEAD request will trigger that same logic. This is a real reason to keep OnGet handlers side effect free, a discipline worth having regardless of this fallback, but the fallback makes the cost of ignoring it concrete.

Terms used.
PageModel, the base class a Razor Page's code behind class derives from, hosting the page's handler methods and the properties the markup binds to. Introduced here; you'll see it interact with model binding in L03.
Handler method, a method on a PageModel following the naming convention, selected by the framework based on the request's HTTP verb and, optionally, a handler name from the route or query string.
Named handler, a handler distinguished from the default by a name (JoinList in OnPostJoinListAsync), invoked via or, used when a single page needs to support more than one distinct POST action.
File system routing, the convention by which a Razor Page's default URL is derived directly from its path under the Pages folder, with no explicit route registration required.
Route template, the string argument to (or to MVC route attributes, covered in L06) that customizes or overrides the routing pattern for a page or action.
Area, a way of partitioning an ASP.NET Core app into self contained sections, each with its own Pages (or Views) subtree; referenced here only as a route value target for RedirectToPage, not covered in depth in this lesson.
ViewImports.cshtml, a conventionally named file that applies shared directives (namespace declarations, tag helper imports) hierarchically to every Razor file in and beneath its folder; identical in behavior for MVC and Razor Pages.
ViewStart.cshtml, a conventionally named file that runs shared setup code (typically assigning Layout) hierarchically for every Razor file in and beneath its folder; identical in behavior for MVC and Razor Pages.

Going deeper.
Model binding, how form data and route values actually populate the properties on a PageModel, and the opt in rules that govern it, is the whole subject of L03.
The POST Redirect GET pattern that RedirectToPage is most often used for, and how TempData carries a message across that redirect, is covered in L07.
Composition tools that work identically inside a page's markup or a controller's view, layouts, sections, partials, view components, and tag helpers beyond the ones mentioned here, are covered in L05.
The MVC alternative to a PageModel, controllers and actions, and when to reach for MVC instead of a page, is covered in L06./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this lesson against the rest of the ladder.


Part 7. Model Binding And The Form Round Trip.

Model Binding and the Form Round Trip.
Trace a value from an HTML input through model binding into C and back into rendered HTML: binding sources and precedence, BindProperty, the non GET default and SupportsGet, asp for, and overposting.

Tier: Novice
Lesson handle: L03 model binding and the form round trip

Intuition.

Picture a hotel mail sorter. Every piece of mail that arrives has a name written on it, "Room 214," "J. Ortiz," "Front Desk", and the sorter's entire job is to read that name and drop the item in the matching slot. The sorter doesn't inspect the contents, doesn't second guess the name, doesn't call the room to confirm someone is expecting mail. If the name matches a slot, the item goes in. If no slot matches, the item sits in an unclaimed pile and nobody is notified. That is model binding, almost exactly. Every, every route segment, every query string parameter arrives at the server carrying a name, the name attribute on an HTML control, the token in a route template, the key in a query string. The model binder's job is to read those names and pour the matching values into the properties of a C object whose property names line up. When a name matches, the value lands. When a name doesn't match, a typo, a renamed property, a nesting mismatch, the property is simply never touched. No exception. No red flag. Just a null, sitting there, silently unclaimed.

This is why model binding is the single most important convention you'll learn in this whole guide, and also the single most common source of "why is this null" debugging sessions. There is no compiler checking that your lines up with a C property called Address.Street. There is no runtime warning when eleven of your twelve form fields bind correctly and the twelfth quietly doesn't. The binder is honest about exactly one thing: it does exactly what the names tell it to do, nothing more, nothing less. Learning to read the name attribute as the contract, to look at a rendered tag and know, before you even submit the form, exactly which C property will receive that value, is what turns "my form isn't working" from a mystery into a two second diagnosis. That's the whole lesson, distilled: names are the wire protocol between HTML and C, and is the tool that generates the right names so you don't have to hand type them and get them wrong.

The second big idea is about when the binder is even willing to listen. Imagine that mail sorter has a rule bolted onto the front desk: on a quiet Tuesday when nobody dropped anything off, the sorter refuses to go rifling through your pockets for loose mail you happen to be carrying. It only processes what was deliberately placed in the drop box. That's the non GET default for, it binds on POST, PUT, PATCH, DELETE, but not GET, unless you explicitly say. This isn't an arbitrary restriction; it's a safety rail. GET requests can be triggered by anything, a link, an image tag, a crawler, a browser prefetch, and if simply visiting a URL could silently populate and act on a model bound from query string values, you'd have a much bigger attack surface than you intended. Making GET binding opt in is the framework's way of making sure you only wire that door open when you meant to.

What's actually happening.

The three binding sources, and the order the binder checks them. When a handler parameter or a marked property needs a value, the binder doesn't just grab whatever's lying around, it walks through candidate sources in a defined order until one of them has a value with a matching name. The practical order you'll see cited is: form values first (the POST body), then route values (segments matched by the route template, like ), then query string values. This ordering exists because it maps to intent, a value explicitly typed into a form field should win over a value that happened to be sitting in the URL, and a route segment (which is part of the URL's identity, like ) is treated as more authoritative than a loose query parameter (which is more like an optional flag, like ). You rarely need to fight this order in practice, because most values only appear in one source at a time, but when a property could plausibly come from more than one place, knowing the precedence is how you predict which one wins without running the code to find out.

You can also override the source explicitly, bypassing the convention driven search entirely, with attributes like, and. These say "don't guess, this parameter comes from exactly this source, full stop." That's useful when a name would otherwise be ambiguous, or when you want to document intent clearly rather than relying on a reader to know the default search order.

Binding by name, scalars, complex types, nested properties, collections. The simplest case is a scalar: an binds directly to a property, because the names match exactly. It gets more interesting, and more powerful, once you have a complex object. Given a C class:

the binder will populate it from form fields named ShippingAddress.Street and ShippingAddress.City, the dot is the binder's notation for "this value belongs to a property, of a property." Nesting goes arbitrarily deep the same way: Order.ShippingAddress.City reaches a City property three levels down, as long as every hop in the chain is a real property with a matching name. Collections use index or bracket notation in the name, so a list of line items shows up as fields named, and so on, the binder scans for a contiguous run of indices starting at 0 and builds the list from whatever it finds. This is exactly why the name attribute is the whole contract: everything the binder knows about where a value goes is encoded in that one string, dots and brackets included.

Handler parameters vs. There are two distinct places binding can target, and Razor Pages code tends to use both. A handler method can simply take parameters directly, binds id from the route or query string straight into the method's parameter list, no property needed. Alternatively, a property on the PageModel itself, marked with, gets populated before any handler method runs, and stays populated for the rest of that request, meaning OnPost can read and the framework has already filled it in by the time the method body executes. The practical difference is scope and lifetime: a handler parameter is local to one method signature; a property is available to the whole PageModel instance, including the Razor markup that renders after the handler runs (handy when a POST fails validation and needs to redisplay the form with what the user typed still in it).

The non GET default, and SupportsGet. binds on non GET HTTP verbs by default, it will not populate a property from a GET request's route or query values unless you add to the attribute. This default exists as a deliberate mitigation against a category of problem you'll meet properly in the next paragraph, overposting, because a state changing action tied to a plain, cache friendly, prefetch friendly, bookmark friendly GET request is a much easier thing to trigger by accident (or by an attacker's crafted link) than a POST. Typing should always be a deliberate, considered choice, a search box reading its term from the query string is a completely reasonable use of it; quietly relying on it to make a delete button work off a GET link is not.: the other half of the contract. You've now seen how the binder reads names on the way in. is the tag helper that generates those names correctly on the way out, it's how you avoid hand typing and getting a dot or an index wrong. Given inside a Razor Page whose PageModel exposes an Input property of the right shape, the tag helper inspects that expression at compile render time and emits the fully qualified name and id attributes, plus sensible defaults like the input type (a DateTime property gets a date appropriate input, a bool gets a checkbox) and, as you'll see in L04, the validation attributes. This is the loop closing: the same C property path that the binder will later parse out of the name is the property path generates into the name in the first place. When the two sides agree, which they will, automatically, as long as you use instead of writing by hand, the round trip works. When someone hand writes an input's name attribute and gets a segment wrong, the round trip silently breaks, because nothing checks it for you.

Overposting, and why input models beat domain entities. Here is the failure mode that makes all of the above matter for more than convenience. Suppose a PageModel binds directly onto your domain entity:

and that User entity happens to have an IsAdmin property, because somewhere in the system something legitimately needs to read or set it. The binder does not know, or care, that IsAdmin is supposed to be off limits from a public edit profile form. It only knows that if an incoming POST contains a field named, and User.Input.IsAdmin is a public settable property, the value binds. Nobody put an for it on your rendered form, but nothing stops a request from carrying that field anyway. A form only offers fields; it does not restrict which fields a POST body may contain. This is overposting: an attacker (or just a curious user with browser dev tools) adds a field your form never rendered, and because the binder works purely off property names on whatever type you handed it, that field binds right alongside the legitimate ones.

The fix is not "be careful", the fix is structural: bind onto a purpose built input model that contains only the fields the form is supposed to accept, then map the validated result onto the domain entity yourself, one property at a time (or via an explicit, reviewed mapping), touching IsAdmin nowhere in that path.

An input model is the mail sorter having only the slots you built, there is no slot for IsAdmin to fall into, no matter how the envelope is labeled. This is the deeper habit the whole lesson has been pointing at: model binding is a convention that trusts names completely, so the type you hand it is your security boundary, and shaping that type deliberately is not optional ceremony, it's the actual control.

A.NET 10 change worth knowing before it bites you. MVC and Minimal APIs both moved JSON deserialization onto a PipeReader based path in.NET 10. If you've written a custom JsonConverter, it now needs to handle Utf8JsonReader.HasValueSequence correctly, a converter that assumed the whole payload was always available as one contiguous buffer can break under the new reader, which may hand it data across a value sequence instead. There is an AppContext switch, that reverts to the old behavior, but treat that as a temporary escape hatch to buy time, not as the fix. The actual fix is updating the converter to handle HasValueSequence properly.

Here's the whole round trip as one picture, an HTML value, through the wire, into a property, and back out again as rendered markup:

And here's the precedence question, given a value with the same name available from more than one source, which one wins:

The workflow (copy this).
Design the input type first, deliberately, before writing any markup, decide exactly which fields the form is allowed to accept. If binding to an entity is tempting, stop and write a purpose built input model instead (EditProfileInput, not User).
On the PageModel, expose that type as. If any of the values legitimately need to come from a GET request (a search box, a filter), add explicitly and be able to say why.
In the markup, bind every control with, including nested properties  and collection items, rather than hand typing name attributes.
Render the page and inspect the actual HTML the browser receives. Confirm every name attribute is the dotted/bracketed path you expect. This step catches mismatches before you ever submit anything.
Submit the form and, in the handler, read straight off Input, no manual parsing of Request.Form should be necessary for anything rendered.
If a property doesn't have a value where you expected one, don't guess, go back to step 4 and re check the rendered name attribute against the property path. A null is almost always a name mismatch, not a framework bug.
Before shipping any form that maps onto a domain entity, explicitly write out (or review) the mapping from the input model to the entity, one property at a time, and confirm no sensitive property (IsAdmin, Role, Balance, anything like it) is reachable through binding.

One more view of the same flow, the request lifecycle as a sequence, showing exactly where the binder acts relative to the handler and the render:

Produce the artifact.

Build a Razor Page with a form that binds two things: a nested object (something like Input.ShippingAddress.City) and a list of items. Submit it, then open the browser's dev tools or view source on the rendered page and write down, for every input, the exact name attribute produced. For each one, trace by hand which C property it will populate and why, which segment of the dotted path corresponds to which class, and which index in the bracket notation corresponds to which list element. This is the discipline the lesson keeps coming back to: read the name, know the destination, before you ever run the code to confirm it.

Then do the deliberate mistake version. Bind a page directly onto an entity type that has an IsAdmin (or equivalent) property with a public setter. Using dev tools or a raw HTTP request, add a form field the rendered page never included, and submit it. Confirm it binds. Now rewrite the page to bind onto a purpose built input model that simply doesn't declare IsAdmin, resubmit the same crafted field, and confirm it now has nowhere to land. Write one sentence explaining, in your own words, why the fix is "shrink the type," not "add a check."

Pitfalls.
A form field is silently null and nothing tells you why. This is nearly always a name mismatch, a typo in a hand written name attribute, a property that got renamed in C but not in the markup, or a nesting level that doesn't line up. The binder does not throw for an unmatched name; it just leaves the property at its default. Always inspect the rendered name attribute first, before suspecting anything else.
Reaching for to "make a form work" without asking why it wasn't binding in the first place. If a value should be coming from a POST body and isn't, the fix is almost never to widen binding to GET, it's to check that the form actually posts, that the field name is right, and that the handler is the one you think is running. SupportsGet should be a deliberate design decision for things like search and filter state, not a workaround reached for under debugging pressure.
Binding straight onto a domain entity because it's the fastest way to get a form working. It is the fastest way, and it is also how overposting happens. Any settable property on the bound type is fair game for any POST body, regardless of what the rendered form actually offered. Purpose built input models cost a small amount of mapping code and remove an entire class of vulnerability.
Hand writing name attributes instead of using, "just this once," and getting the dotted path subtly wrong. A missing segment, a wrong index, a typo in a nested property name, all of these compile fine, render fine, and fail silently at bind time. generates the path from the actual C expression, which means a broken path is a compile error instead of a runtime mystery.
Assuming precedence order matters more often than it does, and missing the simpler bug. Form vs. route vs. query precedence only matters when the same name is genuinely available from more than one source at once, which is uncommon. If a value isn't binding, check for a plain name mismatch before reaching for a precedence explanation; it's the far more common cause.
Forgetting that a custom JsonConverter may need updating for the PipeReader based JSON path in.NET 10. If API shaped binding (JSON bodies) starts behaving differently after an upgrade and a custom converter is involved, check whether it handles Utf8JsonReader.HasValueSequence before reaching for the UseStreamBasedJsonParsing compatibility switch as a permanent fix.

Terms used.
Model binding, the convention driven process by which the framework populates C handler parameters or marked properties from named values found in the form body, route values, or query string. Identical in Razor Pages and MVC.
Binding source / precedence, the ordered set of places the binder looks for a value with a matching name: form values, then route values, then query string values, in that order, when more than one source could supply the same name., the attribute that marks a PageModel property to be populated by the binder before any handler method runs; binds on non GET verbs by default.
SupportsGet, the opt in flag  that allows a property to bind from a GET request's route or query values; documented by Microsoft as a deliberate overposting mitigation when left off by default., an attribute that excludes a property from binding entirely, regardless of any matching name in the request, used to hard block a sensitive property even on a type that's otherwise bound directly., an attribute that causes model state validation (covered in L04) to record an error if no value was found for a property during binding, rather than silently leaving it at its default.
/ /, attributes that pin a parameter's binding source explicitly, bypassing the default precedence search., the tag helper that generates a control's name, id, input type, and (per L04) validation attributes from a strongly typed C expression, keeping the rendered name in sync with the property the binder will later parse it into.
Overposting, the vulnerability where a POST body includes a field the rendered form never offered, and that field binds anyway because the bound type happens to have a matching settable property; mitigated by binding onto purpose built input models rather than domain entities.
Input model, a type shaped to contain only the fields a given form is meant to accept, used as the binding target instead of a domain entity, so that fields the entity has but the form shouldn't expose have no property to bind into.

Going deeper.
What happens to a bound but invalid model, ModelState, DataAnnotations, and the client side validation layer that reads the same generated attributes, is the whole subject of L04.
The PageModel class and the handlers that run after binding completes are covered in L02.
Binding is identical in MVC controllers and actions; the organizational differences between the two front doors are covered in L06.
The overposting driven habit of shaping request facing types deliberately connects to the client boundary and per view presentation models discussed in L09./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this lesson against the rest of the ladder.


Part 8. Validation Modelstate And Dataannotations.

Validation: ModelState, DataAnnotations, and the Client Layer.
The classic ModelState + DataAnnotations pipeline, the ModelState.IsValid check, validation tag helpers, jQuery Unobtrusive Validation as a UX layer only, and the three server side extension points.

Tier: Novice
Lesson handle: L04 validation modelstate and dataannotations

Intuition.

Picture a passport control booth at an airport. Before you ever reach the human officer at the desk, there's a self service kiosk that scans your documents and flashes a green or red light, did you fill out the customs form correctly, is your photo the right size, did you forget to sign it. That kiosk is fast, convenient, and catches most honest mistakes before you waste the officer's time. But the kiosk is not the border. It's advisory. The officer at the desk re checks everything the kiosk claimed to have checked, because the kiosk is a machine sitting in a public hallway that anyone can walk up to, unplug, or route around entirely by walking straight to the desk. The actual decision about whether you get to cross the border is made by the officer, every single time, no exceptions.

That's the entire relationship between client side and server side validation in a Razor Pages or MVC app. jQuery Unobtrusive Validation is the kiosk, it reads a few data attributes rendered into your HTML and gives the user instant, in browser feedback: red text under a field, a shake, a "this field is required" message before the network round trip even happens. It's genuinely useful, and skipping it produces a worse product. But it's JavaScript running in a browser you don't control, and a curl command or a disabled JS user walks straight past it without triggering a single check. The officer at the desk is ModelState.IsValid, checked in your handler or action, running C code on your own server that nothing the client does can bypass. If you only build the kiosk, you haven't secured the border, you've just made it more pleasant to cross for the people who were never going to cause trouble anyway.

The second idea in this lesson is where the checks themselves come from. DataAnnotations attributes, and their relatives, are declarations you hang directly on a model's properties, like a customs form that has the rules printed right on it next to each blank: "Name (required, max 100 characters)." The framework reads those declarations twice: once to generate the hints that power the client side kiosk, and once, independently and unconditionally, to run the real checks on the server when the model gets bound. Same rules, two enforcement points, only one of which you can actually trust.

What's actually happening.

Where validation sits in the request. Recall from L03 that model binding is the process that takes raw form values and turns them into a populated C object. Validation is the very next step, and it's tightly coupled to binding, not a separate pass you opt into later. As the model binder sets each property, it also runs any validation rules attached to that property and records the outcome. By the time your handler or action method starts executing, binding and validation have both already happened; ModelState is a dictionary like object, keyed by property name, holding every value that was submitted and every error that was found along the way. Your code doesn't trigger validation, it only gets to read the results.

DataAnnotations: the rules live on the model. The most common way to declare a rule is a System.ComponentModel.DataAnnotations attribute on a property:

Each attribute is a small, self contained rule that the framework's validation machinery discovers by reflection and evaluates against the bound value. This is the same DataAnnotations system whether the model is bound by a Razor Page handler or an MVC action, one more piece of the shared substrate this whole guide keeps returning to.

The check you must write yourself: ModelState.IsValid. Here is the fact that trips up more beginners than almost anything else in this ladder: nothing stops execution automatically when validation fails. Binding populates the model and records errors into ModelState; it does not throw an exception, it does not short circuit your handler, it does not redirect anywhere on its own. Your handler keeps running whether the data was valid or not, and it is entirely your job to ask:

(or, in MVC, ) re renders the same form, and because the model you're rendering is the one the user just submitted, including its invalid values, the tag helpers in the markup can show the errors right next to the fields that caused them, with the user's other entries still filled in. Skip the if check and you'll happily save garbage: a blank required name, an out of range rating, whatever slipped through. This is worth saying plainly because it is genuinely easy to miss when a page "seems to work" in casual testing, a form that only ever gets typed into by a careful developer never exercises the failure path, and the missing check goes unnoticed until real users, or a curl script, submit something the form was never supposed to accept.

One asymmetry worth knowing: an API controller decorated with gets automatic 400 with ProblemDetails behavior when ModelState is invalid, the framework short circuits for you before your action code even runs. That convenience is specific to. A Razor Page and a plain MVC view returning action get no such freebie. If you don't write the check yourself, nothing else is going to write it for you.

Cross field and server only rules: ModelState.AddModelError. Not every rule fits neatly on a single property. "End date must be after start date," "this username is already taken," "you can't book more seats than are available", these need to look at more than one property, or at data the model doesn't even contain (a database lookup, for instance). For those, you add the error by hand, in your handler, after binding has happened but before you decide whether to proceed:

The first argument is the key, usually a property name, so the validation summary and the field specific tag helper can both find it, and the second is the message shown to the user. Because this runs in your own handler code, it can consult anything your handler has access to: other properties on the model, a database query, the current user's identity, whatever the rule genuinely needs.

The client layer: tag helpers plus jQuery Unobtrusive Validation. Two tag helpers connect your validation rules to the rendered HTML:
on a renders an empty placeholder that JavaScript fills with the error message for that specific property if validation fails.
(or All) renders a list of every current validation error in one place, useful for cross field errors added via AddModelError that don't belong to any single field.

Separately, the tag helpers that render your input elements, and its relatives, inspect the model's DataAnnotations attributes and emit attributes on the generated tag, and so on, each pair encoding one rule and its message. Those attributes are inert as far as HTML and the server are concerned, they're just data on an element. jQuery Unobtrusive Validation is the piece of client side JavaScript, referenced as a script include in the page, that scans the DOM for attributes and wires up live, in browser checks against them: red error text, a blocked submit, whatever the styling calls for. It is a genuine convenience layer, and it's driven entirely by attributes the server already had to compute anyway from the same DataAnnotations rules, you did not write the validation logic twice, you wrote it once and it's being read by two different pieces of code.

The gotcha: dynamically injected forms don't get parsed automatically. Unobtrusive Validation does its DOM scan once, generally when the page first loads. A form that exists in the initial HTML gets scanned and wired up correctly. But a form injected into the page afterward, appended by your own JavaScript, loaded via an AJAX partial, revealed inside a modal that wasn't in the DOM at page load time, carries all the same attributes, because the server rendered them the same way regardless. What it does not carry is a completed scan; nothing ran the parser against that new chunk of DOM. The classic symptom: the form looks validated (the attributes are all there if you inspect the element), but nothing happens client side when you submit it, no red text, no blocked submit, the whole client layer just silently doesn't fire. The fix is to call the parse function against the newly inserted form element yourself once it's actually in the DOM, conventionally something like, which tells the library "a new form just showed up, go scan it." Note what this gotcha does not affect: server side validation runs unconditionally on every request regardless of whether the client ever parsed anything, which is exactly why it's the layer you can actually depend on.

Beyond DataAnnotations: the three server side extension points. DataAnnotations attributes handle the common cases well, but three escape hatches exist for when a rule doesn't fit that shape:
IValidatableObject, implement this interface on your model and write a method that can inspect the whole object at once, yielding ValidationResult instances for anything wrong. This is the natural home for cross field rules you'd rather express once, on the model itself, than repeat in every handler that uses that model, the tradeoff against ModelState.AddModelError in a handler is where the rule lives, not what it can check.
Custom ValidationAttribute, subclass ValidationAttribute and override its validation logic to get a reusable, attribute shaped rule of your own, whatever your domain actually needs, that you can then hang on properties exactly like or. This is the right tool when the same custom rule shows up on more than one model and you'd rather write it once as an attribute than reimplement it property by property., a DataAnnotations attribute that points the client side validator at a server endpoint for checks that genuinely need a round trip, most classically a uniqueness check ("is this username already taken?"). The client calls the endpoint as the user types or on blur, and the endpoint's response drives the same in browser error display as any other client side rule. This is still just a UX convenience on the client side, though, the same uniqueness rule needs to be enforced again, unconditionally, at the point where the record is actually saved, because 's check runs in the browser and a direct POST skips it entirely, the same as every other client side rule in this lesson.

Implicit from non nullable reference types, and the trap it sets. If a project has turned on, the modern default for new ASP.NET Core projects, a property typed as a plain, non nullable reference type ( rather than ) is treated, on the server, as implicitly carrying. The framework reasons: you told the compiler this can never be null, so a submission where it is null (or missing) is invalid by your own stated contract. That's a reasonable inference, and it means you get a free required check on every non nullable property without writing anywhere.

The trap is that this inference happens only server side. The client side tag helper and generated attributes don't perform the same nullable reference type analysis, so from the browser's point of view that property looks optional, no red asterisk, no "this field is required" message, nothing stops an empty submission client side. The result is a field that silently becomes mandatory the moment it reaches the server, with a client layer that never warned the user it would be. Two ways out: mark the property genuinely optional with if that's the real intent, or set in configuration if you want non nullable reference types to stop being treated as an implicit required rule altogether. Either way, the fix is a deliberate choice, not a shrug, a mismatch between what the client shows as optional and what the server actually accepts is exactly the kind of bug that only shows up once real users hit it.

Two knobs worth knowing exist, not memorizing the exact numbers of. MaxModelValidationErrors caps how many validation errors get collected before the framework stops bothering to add more (default 200), relevant mainly for pathologically large or repeated field forms. MaxValidationDepth caps how deep the validator will recurse into nested object graphs (default 32), relevant for deeply nested or self referential model shapes. Neither is something you'll tune on a typical form; they exist as guardrails against degenerate input, and the useful thing to know is that the guardrails exist at all, not the precise default value, which you should verify in your own project's configuration if it ever actually matters.

One more knob, controls whether the tag helpers emit the attributes at all. Turning it off doesn't touch server side validation in any way, ModelState.IsValid keeps working exactly as before, it only stops the client side hint attributes from being rendered, which in turn means jQuery Unobtrusive Validation has nothing to read even if the script is present on the page.

Do not reach for source generated AddValidation / here.NET 10 introduced a source generator based validation feature for building validation without reflection at request time. It targets Minimal APIs and Blazor forms specifically, because those two surfaces never had a ModelState based pipeline like the one this lesson teaches. Razor Pages and MVC already have a complete, working validation pipeline, the one this whole lesson is about, and reaching for the newer Minimal API oriented feature here would mean bolting on a second validation system next to the one you already have, for surfaces that don't need it.

Here's the full shape of a validated POST, from the moment the browser submits through the client check that might stop it, past the server check that always runs regardless, to the two outcomes:

Notice the branch labeled "or JS disabled", that path skips the entire jQuery box and goes straight to the server. The diagram is drawn that way deliberately: it's the same server path either way, which is the whole point of this lesson.

And here's where a rule actually comes from and where it ends up enforced, laid out as a decision you make once per rule:

The workflow (copy this).
Put DataAnnotations attributes on the input model's properties for every rule that's self contained to one property, and the rest.
If a rule spans multiple properties or needs outside data (a DB lookup, the current user), decide where it lives: on the model via IValidatableObject, or in the handler via after binding.
In the handler or action, immediately after binding, write (Razor Pages) or (MVC), before any persistence or side effecting code runs.
In the markup, add next to each field and one (or All) somewhere on the form for cross field errors.
Confirm the jQuery Unobtrusive Validation scripts are actually referenced on the page, the attributes are inert without the script that reads them.
If any form is injected into the DOM after initial page load (AJAX partial, JS built modal), call the unobtrusive validation parse function against that form element once it's inserted.
Check every non nullable reference type property against your real intent: genuinely required (leave as is, letting the implicit server side stand), or actually optional (, or the option).
Test the whole thing with JavaScript disabled in the browser. If every rule you care about still holds, the invalid submission still gets rejected, the errors still render, you've verified the layer that actually matters.

Produce the artifact.

Take the form you built for L03's rung 3 handle, the one with a nested object and a list of items, and add validation covering all four kinds of rule from this lesson:
At least one DataAnnotations attribute (, or similar) on a property.
One cross field check implemented with IValidatableObject (for example, "start date must be before end date" if your form has dates, or an equivalent pair of related fields).
One custom ValidationAttribute you write yourself, applied to at least one property.
One driven uniqueness check against a server endpoint, backed by the same rule enforced again with ModelState.AddModelError at the point of actual save.

Then do the step that's the entire point of this lesson: disable JavaScript in your browser and resubmit the form with invalid data in every one of those four categories. Confirm the submission is rejected and the errors render, exactly as they would with JavaScript on. If any rule only "works" with JavaScript enabled, you've built a kiosk with no officer behind it, and this artifact isn't done until you fix that.

Pitfalls.
Never checking ModelState.IsValid at all. This is the single most consequential mistake in this lesson. Binding and validation both run automatically; enforcing the result does not. A handler that skips the check happily persists invalid data every time, and casual manual testing (typing sensible values into your own form) will never surface the bug, only a hostile or careless submission will, usually in production.
Trusting or client side rules as the actual enforcement. calls a server endpoint, which makes it feel like server side protection, but the call only happens from the browser's JavaScript. A direct POST, a curl script, a malicious client, a browser extension, skips it completely. Whatever checks must be checked again, unconditionally, at the point where the record is actually persisted.
Assuming a dynamically injected form is validated because it has the right attributes. The attributes come from the server render and are present regardless. What's missing is the DOM scan that wires them up, and that only happens automatically for markup present at initial page load. Call the parse function yourself for anything injected later.
Missing the implicit on non nullable reference types, and being surprised an "optional" field is rejected. With nullable reference types enabled, a plain string property is implicitly required server side, with no corresponding hint on the client. If the field is genuinely optional, it needs to be, or you need to suppress the implicit required behavior, not just add a comment and hope.
Copying the mental model onto a Razor Page or a view returning MVC action. gives you automatic 400 with ProblemDetails on invalid ModelState, and it's easy to internalize that as "the framework handles this for me" and carry that assumption into a page or view action, where nothing of the sort happens, you get exactly the behavior you wrote, including no behavior at all if you wrote no check.
Reaching for.NET 10's source generated validation (AddValidation / ) in a Razor Pages or MVC project. That feature exists to give Minimal APIs and Blazor forms a validation pipeline they didn't already have. Bringing it into a project that already has the ModelState/DataAnnotations pipeline this lesson teaches means running two validation systems side by side for no benefit.
Writing a cross field check with AddModelError in one handler and forgetting it lives nowhere else. A rule added by hand in OnPost protects that one handler. If the same model is bound and validated from a second handler, or from an API endpoint, or from a background import job, the hand written rule doesn't travel with it the way an IValidatableObject implementation or an attribute would, decide deliberately whether a rule belongs on the model or in one specific handler.

Terms used.
ModelState, the dictionary like object populated during model binding, holding every submitted value and every validation failure recorded against it, keyed by property name. Read via ModelState.IsValid; written to directly via ModelState.AddModelError.
DataAnnotations, the System.ComponentModel.DataAnnotations namespace of attributes (, and others) used to declare validation rules directly on model properties.
IValidatableObject, an interface a model can implement to run custom validation logic, typically cross field checks, via a method evaluated alongside DataAnnotations rules.
Custom ValidationAttribute, a subclass of ValidationAttribute implementing a reusable, attribute shaped rule of your own, applied to properties the same way as a built in attribute like., a DataAnnotations attribute that points the client side validator at a server endpoint for checks needing a round trip (classically, uniqueness); a UX convenience only, not a substitute for server side enforcement at save time.
jQuery Unobtrusive Validation, the client side JavaScript library that scans the DOM for attributes and drives live, in browser validation feedback based on them.
attributes, HTML attributes emitted by the (and related) tag helpers, derived from a property's DataAnnotations rules, that jQuery Unobtrusive Validation reads to know what to check client side., the tag helper that renders a placeholder for a specific property's validation error message., the tag helper that renders a list of all current validation errors, commonly used for cross field errors that don't belong to one specific field.
Implicit required from non nullable reference types, the server side behavior, active when is set, where a non nullable reference type property is treated as without the attribute being written explicitly, and without a matching client side hint.

Going deeper.
The model binding that happens immediately before validation, how the same request populates the object that ModelState then evaluates, is the subject of L03, and this lesson assumes it.
and are tag helpers, part of the same family covered more broadly in L05 alongside layouts, partials, and view components.
The automatic 400 behavior mentioned here as a contrast belongs to controller based Web APIs, discussed in L06 alongside the rest of the MVC controller/action shape.
Antiforgery tokens are a separate, security focused check that runs alongside model binding and validation on every unsafe verb POST; that's covered in L08, and it's worth not conflating the two, a missing antiforgery token produces a 400 before your handler code, including your validation check, ever runs.
Form design and validation UX beyond any one framework's specific mechanics is covered in./forms at scale/ index.md./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this lesson against the rest of the ladder.


Part 9. Layouts Partials View Components Tag Helpers.

Composition: Layouts, Sections, Partials, View Components, Tag Helpers.
Build UI out of the right primitive: layouts and sections, hierarchical ViewStart/ ViewImports, the modern partial tag helper, view components for fragments with their own dependencies, and custom tag helpers.

Tier: Intermediate
Lesson handle: L05 layouts partials view components tag helpers

Intuition.

Picture a restaurant that prints a fresh menu insert every day. The paper stock, the border, the logo at the top, the "Ask your server about specials" line at the bottom, none of that changes. What changes is the middle: today's soup, today's fish, today's price. Nobody reprints the whole menu from scratch every morning. Someone designed the border once, and every day's insert just drops new content into the same frame.

That's a layout. Layout.cshtml is the border, the, the, the nav bar, the footer, the script tags, and every page that uses it is the daily insert, dropped into the frame at the one spot marked "content goes here." You write the border once. You write a hundred pages that never think about the border again.

Now extend the metaphor. Some days the insert needs an extra line the border doesn't normally have, "Closed Thursday for a private event." The border wasn't designed with a fixed slot for that, but it was designed with an optional slot: a section the border will render if today's insert supplies one, and silently skip if it doesn't. That's and, an escape hatch in the shared frame for the occasional page that needs to inject something extra, usually a page specific block at the bottom, without forcing every other page to also carry an unused slot.

Now picture something different: a "recommended for you" widget that shows up on the homepage, the product page, and the cart page. It isn't a border, it's a fragment, and it's a fragment that has its own opinion about what to show. It doesn't just format data the caller already has; it has to go ask a recommendation service for data no caller was going to fetch anyway. That's the distinction this lesson spends the most time on: a fragment that only needs markup and data you already have is a partial, a stencil. A fragment that needs to reach into its own dependencies and decide its own data is a view component, a small, self contained unit with its own brain, not just its own stencil.

And last: sometimes what you're repeating isn't a block of markup at all, but a behavior stapled onto an ordinary HTML element, turn every in the app into something that renders with a particular CSS class based on a condition, say. That's not a fragment of markup you'd extract into a partial; it's an attribute that changes how an element renders. That's a custom tag helper.

Four primitives, four different jobs. The rest of this lesson is about learning to tell them apart on sight, because picking the wrong one is how a codebase ends up with a "partial" that silently expects its caller to have already fetched three unrelated things.

What's actually happening.

Layouts: the shared frame. Layout.cshtml is an ordinary file with one job defining call in it. Wherever that call sits in the layout's markup is where the content of whatever page is using this layout gets dropped in. A page opts into a layout by setting, normally not written per page at all, but supplied once for a whole folder tree via ViewStart.cshtml (more on that below). The layout owns everything the page's markup doesn't, top nav, footer, the tags for site wide CSS. The page's own file, by contrast, typically contains only the content that's unique to that page, no, no, none of the chrome. It's pure insert, no border.

Sections: named, optional overflow slots. A layout can declare more than the one guaranteed slot. says: "if the page that's using me defines a section named Scripts, render its contents right here; if it doesn't, render nothing and don't complain." A page opts in with:

The argument matters. Leave it off (or set it true) and every page using that layout is now obligated to define that section, or the layout throws at render time. Since the overwhelmingly common case is "most pages don't need extra scripts, a few do," is what lets the layout stay silent for the pages that have nothing to add. Sections are almost always used for exactly this, page specific blocks that need to load after the shared scripts the layout already put at the bottom of, because script order matters and a section is how a page specific script gets to run after the shared ones without the layout needing to know in advance what any given page will want to add.

ViewStart.cshtml and ViewImports.cshtml: shared setup that applies by folder position, not by explicit per file wiring. You met both of these briefly in L02; this is where they matter in full. Two conventionally named files, and the convention itself is the whole mechanism:
ViewStart.cshtml runs a snippet of code before every view in its folder and below renders. In practice this is almost always exactly one line, set once, inherited by every page in scope, instead of every single file assigning its own layout.
ViewImports.cshtml doesn't run code; it declares directives that apply to every view in its folder and below, most commonly statements so you don't need a fully qualified namespace on every model reference, and, without which none of the attributes (, all of them) would be recognized as anything other than inert HTML attributes.

The mechanism that makes both of these worth having: they apply hierarchically. A copy at the root of (or ) affects everything underneath it. A second copy placed deeper, say, layers on top of the root one for just that subtree, letting one feature area add an extra or swap in a different admin layout without touching, or being touched by, the rest of the app. Nobody has to opt a page in explicitly; a page simply inherits whatever ViewStart and ViewImports exist at or above the folder it lives in. That's also exactly why moving a file to a different folder can silently change its layout or its available tag helpers, the inheritance is positional, not declared per file.

Layout and partial lookup: the same folder walk, twice. When the engine goes looking for a layout name like, or a partial name like, it doesn't just check the current folder. It walks upward, current folder, then parent, then parent's parent, checking a conventional shared location (, or in MVC) at each level, until it finds a match or runs out of folders. This is why a single can serve every page in the whole app without every page specifying a path to it: the by name lookup finds it via the walk. It's also why a folder local override works, drop a same named partial or layout one level down and the walk finds the closer one first.

Partials: the modern form vs. the legacy form. A partial view is markup only, no code behind, no injected services, nothing beyond what its caller hands it. The modern way to render one is the tag helper:

You'll also encounter the older forms in existing code: and. They still work, but has been the recommended form since 2.1, if you're reaching for Html.PartialAsync in new code, you're writing markup the way it was written years ago rather than the way the framework currently expects it. The concepts note for this rung puts it plainly: writing Html.PartialAsync today is writing 2017.

The one rule that governs whether something should be a partial at all: a partial cannot fetch its own data. It renders whatever model you pass it and nothing else. If the fragment needs data the caller doesn't already have on hand, its own database query, its own call to an injected service, a partial is the wrong tool, full stop, no matter how tempting it is to reach for one because "it's just a fragment of markup." Forcing that data fetching responsibility onto every caller is the failure mode the next primitive exists to prevent.

View components: a fragment with its own dependencies. A view component is a small, self contained, invokable class plus view pair. It has its own InvokeAsync method, which means it can take constructor injected services, a database context, an HTTP client, whatever the fragment genuinely needs, and decide for itself what data to render, independent of whatever the calling page already has loaded. You invoke one from markup either as a tag:

or via the helper call form. The tag form  is the more common modern style and reads naturally alongside other tag helpers on the page; note the parameter names shift from PascalCase in C to kebab case as tag attributes, the same convention you already know from other tag helpers.

The test for "does this need to be a view component" is simple and worth internalizing as a habit: does the fragment need to query, inject, or otherwise reach outside the model the caller already has? If yes, view component. If the caller already has everything the fragment needs and is just handing it off, partial.

Custom tag helpers: behavior riding on an existing element, not a fragment of markup. A tag helper is a C class that participates in how an HTML element renders, it can add attributes, wrap content, or transform the element entirely, all while looking like ordinary HTML in the source. The built in ones (, itself) are all tag helpers; a custom one is the same mechanism aimed at your own repeated markup pattern. The signal that you want a tag helper rather than a partial: what's repeating isn't a block of markup that needs its own template, it's a behavior, a class, an attribute, a small transformation, that you want to be able to sprinkle onto elements you're already writing, the way sprinkles model binding behavior onto an you were writing anyway. in ViewImports.cshtml is what makes a custom tag helper (built in your own assembly) visible to the Razor files in scope, the same mechanism that makes the built in Microsoft.AspNetCore.Mvc.TagHelpers ones visible.

MapStaticAssets: the asset half of this, briefly. None of the four composition primitives above touch how and tags actually resolve their files on disk, but the concepts note flags it here because it's part of the same "build the second page cheaply" story. MapStaticAssets (the current template default as of.NET 9) adds build time compression, content hash ETags, and fingerprinting for assets known at build time, the note gives a concrete before/after: a default Razor Pages template's payload fell from 331.1 KB to 65.5 KB after adopting it. It is not a replacement for UseStaticFiles, that middleware is still required for anything served from disk, an embedded resource, or otherwise not knowable at build time. The two serve different asset populations, not competing versions of the same thing.

Here's the decision that resolves the four way choice, worth internalizing as a habit rather than a lookup table:

And here's the render sequence for a single page that pulls together all four, a layout, a partial, a view component, and a custom tag helper, so you can see who calls whom and, critically, who's allowed to do their own data fetching versus who is handed data by someone else:

The workflow (copy this).
Find the duplicated UI and ask, first, whether it's whole page chrome (nav, footer, ), if so, that belongs in Layout.cshtml, referenced via in a ViewStart.cshtml positioned at or above every folder that should inherit it.
If a specific page needs to inject something extra into the layout, almost always a page specific script, add a named call to the layout and a matching block on the page that needs it. Leave unless you genuinely want every page using that layout to be forced to supply the section.
For markup only fragments where the caller already holds the model, extract a partial view (a file with no code behind, conventionally prefixed ) and render it with. Do not reach for Html.PartialAsync in new code.
For a fragment that needs its own data, its own query, its own injected service, build a view component instead: a class with an InvokeAsync method and constructor injected dependencies, plus its own small view. Invoke it as.
For a repeated behavior riding on ordinary elements rather than a block of markup, write a custom tag helper and register its assembly with in the relevant ViewImports.cshtml.
Confirm ViewImports.cshtml at or above the folder already carries, without it, none of, or render as anything but literal HTML attributes.
For each choice, say out loud why you picked it: "this is a partial because the caller already has the item," or "this is a view component because it has to look up its own recommendation data." If you can't say the reason in one sentence, you've probably picked the wrong primitive.

Produce the artifact.

Using a page you've already built (from an earlier rung, or a plausible one):
Find the duplicated chrome across at least two pages and pull it into Layout.cshtml, with ViewStart.cshtml assigning it. Add one optional section, page specific scripts is the natural choice, and use it from exactly one page, leaving other pages that don't need it untouched.
Find a markup only fragment (a card, a row, a summary block) that some page already has the data for, and extract it into a partial referenced with.
Find, or invent, a fragment that needs its own data unrelated to what the hosting page already loaded (a "recently viewed" list, a notification count, anything that would otherwise require the page to fetch data purely to hand it down). Convert it into a view component with a constructor injected dependency.
Write one small custom tag helper that replaces a bit of markup you're repeating as an attribute, not a block, something like a conditional CSS class or a formatted timestamp, and use it on at least two elements.
For each of the four, write one sentence stating why that primitive and not one of the other three. That sentence is the actual deliverable; the code is the proof you can back it up.

Pitfalls.
Building a "partial" that quietly expects its caller to have already fetched three unrelated things. This is the single most common misuse of the four primitives. A partial that renders a "related products" block but expects the caller to pass in a it fetched just for this is not really a partial, it's a view component wearing a partial's clothes, and every future caller now has to remember to do that fetch, correctly, every time.
Reaching for a view component when a partial would do. The opposite failure: wrapping a purely markup only fragment in a full view component class because "that's what the other fragments in this codebase use," when the caller already had everything needed. This adds ceremony, a class, a folder convention, an InvokeAsync, for no benefit, and it's worth resisting the same way you'd resist any unnecessary abstraction.
Making a section (or omitting ) on a layout most pages don't need to fill. Every page using that layout is now forced to define the section or the render throws. Reserve for the rare case where the section genuinely can't be optional; default to.
Forgetting that ViewStart.cshtml and ViewImports.cshtml apply by folder position, not by explicit reference. Moving a file into a different folder can silently change which layout it inherits or which tag helpers are in scope, because nothing in the moved file itself declares that dependency, it was always implicit, coming from wherever the file happened to sit in the tree.
Writing Html.PartialAsync or Html.RenderPartialAsync in new code out of habit. It still works, but it's the pre 2.1 form. Use the tag helper unless you have a specific reason (streaming render behavior, for instance) to reach for the older helper method form.
Assuming MapStaticAssets replaces UseStaticFiles. They serve different populations of files, build time known assets versus anything else, including disk served files added after build and embedded resources. Dropping UseStaticFiles because the app also calls MapStaticAssets will quietly 404 assets that were never in the build time known set.
Treating a custom tag helper as the right tool for a block of repeated markup. Tag helpers are for behavior on an element you're already writing. If what's repeating is a chunk of markup with its own structure, a card, a list item, a summary box, that's a partial or a view component, not a tag helper.

Terms used.
Layout, the shared page frame ( Layout.cshtml), containing as the slot where a using page's content is injected; assigned via, typically set once in ViewStart.cshtml rather than per page.
Section, a named, optional slot in a layout, declared with and filled from a page with; used almost exclusively for page specific script blocks that must load after shared scripts.
ViewStart.cshtml, a conventionally named file that runs setup code (typically assigning Layout) for every Razor file in and beneath its folder, applied hierarchically; identical mechanism in MVC and Razor Pages.
ViewImports.cshtml, a conventionally named file that applies shared directives  for every Razor file in and beneath its folder, applied hierarchically; identical mechanism in MVC and Razor Pages.
Partial view, a markup only fragment with no code behind, rendered by its caller via; cannot fetch its own data, only render what it's handed.
View component, a class plus view pair with its own InvokeAsync method and constructor injected dependencies, able to fetch or compute its own data independent of the calling page; invoked as.
Tag helper, a C class that participates in how an HTML element renders inside Razor markup, adding attributes, wrapping content, or transforming the element, and are all built in examples, and a custom one is registered via.
Layout/partial lookup walk, the process by which the Razor engine resolves a layout or partial name, checking the current folder and then walking upward through a conventional shared location ( or ) at each level until a match is found.
MapStaticAssets, the current template default for serving build time known static assets with compression, content hash ETags, and fingerprinting; does not replace UseStaticFiles, which remains required for assets not known at build time.

Going deeper.
The ViewStart.cshtml / ViewImports.cshtml hierarchy and the mechanics that distinguish a page from a view were introduced in./L02 razor pages page model and handlers.md.
Every primitive in this lesson works identically whether it's reached from a Razor Page or an MVC view, that shared substrate point is made explicit when MVC's own view discovery  is covered in./L06 mvc controllers actions views and filters.md.
View components and custom tag helpers both frequently need constructor injected services and per view data shaping, the discipline of designing that data deliberately, rather than passing entities straight through, is the subject of./L09 viewmodels mvvm and client islands.md./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this lesson against the rest of the ladder.


Part 10. Mvc Controllers Actions Views And Filters.

MVC: Controllers, Actions, Views, and Filters.
The controller/action/view shape, routing and view discovery, areas, the filter pipeline, and the honest comparison: same framework, same primitives, freely mixable, the choice is code organization.

Tier: Intermediate
Lesson handle: L06 mvc controllers actions views and filters

Intuition.

Picture two ways of running a small restaurant kitchen. In the first, every station is its own tiny booth: the pasta station has its own fryer, its own plating counter, its own ticket rail, all self contained, and a customer's ticket goes straight to whichever booth makes that dish. That's a Razor Page, one file, one class, everything a request needs to be handled sits together in one place, addressed directly by the dish it makes.

In the second, the kitchen is organized by role instead of by dish. One line cook, call her "OrdersController", handles every ticket that starts with "Orders": new order, view order, cancel order. She doesn't have one booth per dish; she has one station, and a rack of tickets tells her which of her several moves to make for this particular order. That's MVC. The station is the controller. Each move she knows how to make is an action. What she hands back to the pass, the finished plate, is a view.

Neither kitchen layout is more "advanced" than the other, and this is the point of the whole lesson: they use the exact same pans, the exact same walk in, the exact same health inspector. Model binding fills in the ticket details the same way in both. Validation checks the ticket the same way in both. The plates come out of the same oven, the Razor view engine, whether OrdersController plated it or the standalone Orders booth did. What changes is purely how work is organized on the floor: one file per dish, or one cook per family of dishes. You already learned the shared kitchen equipment across rungs 1 through 5. This rung is entirely about the second layout, and about learning to look at a real kitchen and say, correctly, "some of this should be booths, some of this should be a line cook," without believing one layout is secretly a downgrade from the other.

There's a third piece to the analogy worth naming up front: the line cook can also delegate a whole class of concerns, "check ID before serving alcohol," "log every ticket that leaves this station," "if anything catches fire, page the manager before doing anything else", to a supervisor who watches every ticket regardless of which move the cook makes. That supervisor is a filter. It's the one piece of machinery this rung introduces that genuinely doesn't have a rung 1 through 5 equivalent already in your hands, and it's the main reason a team reaches for controllers at all once a feature has more than a couple of related actions.

What's actually happening.

Wiring it up. Just as Razor Pages needs AddRazorPages and MapRazorPages, MVC needs its own two lines. registers the services MVC needs to discover controllers, bind models, run validation, and render views, the "WithViews" suffix matters, because it's specifically what enables the antiforgery and view rendering support this rung and rung 8 depend on; a bare AddControllers (no "WithViews") is aimed at API only controllers that return JSON, not HTML, and does not wire up the same antiforgery support. tells routing how to translate a URL into a controller name, an action name, and an optional id, the MVC equivalent of Razor Pages' file system routing, except here the mapping is a pattern, not a folder walk.

Controllers and actions. A controller is a class, conventionally suffixed Controller and conventionally deriving from Controller (or the leaner ControllerBase if you never need view rendering helpers), living under a folder. Each public method on it that can be reached by a request is an action. Where a Razor Page has exactly one file answering to one URL, a controller is one file answering to a whole family of URLs, one per action method: OrdersController might have Index, Create, and, each one a distinct endpoint, and the class holds them all.

Conventional vs. attribute routing. The default pattern registered by MapControllerRoute, is conventional routing: a single template, defined once, that maps every action in every controller unless something more specific overrides it. under that pattern resolves to without either the controller or the action ever declaring a route explicitly, the URL segments are read positionally against the template. Attribute routing flips that: you put or verb specific shortcuts like directly on the action (or on the controller as a shared prefix, combined with per action attributes underneath). Attribute routing wins when a URL needs to look nothing like, a versioned API path, a URL with multiple parameters in an unusual order, or a route that intentionally hides which controller or action name is serving it. Both styles can coexist in one app, and it is entirely normal for hand built HTML serving controllers to lean on conventional routing while API controllers on the same project lean on attribute routing.

View discovery. When an action returns View with no arguments, the framework has to find the file to render, and it does that by convention, the same way Razor Pages walks the Pages folder, except the convention here is a two place search: first, and if nothing is found there. returning View looks first for; if that action's view is meant to be reused across multiple controllers, it goes in instead, and the same convention finds it there. or override the convention exactly the way an explicit route template overrides file system routing on, the default is cheap, and it stays cheap right up until the one case where you need to say "no, this specific one, over there."

ViewData, ViewBag, and the typed model. An action hands data to its view in one of three ways, and they are not equally good defaults. ViewData is a string keyed dictionary, available from the controller straight through into the view. ViewBag is the same dictionary wearing a dynamic costume, syntactic sugar over the identical storage, meaning and ViewBag.Title genuinely refer to the same slot. Both are stringly typed: nothing catches a typo in the key name, nothing catches a wrong type on the way out, and nothing shows up in autocomplete. The typed model, paired with in the view, is the one the rest of this guide (and rung 3's binding, rung 4's validation) already assumes as the default. The honest guidance: reach for a strongly typed model as the primary channel for anything the view actually renders as content, and treat ViewData/ViewBag as acceptable only for small, view agnostic scraps, a page title a shared layout needs, say, that don't belong on the model itself.

Action results. An action's return type describes what happens next, and it's the same vocabulary of results Razor Pages handlers use, because both sit on the same IActionResult machinery: View renders (the Page you already know, under a different name), sends the browser elsewhere (the sibling of RedirectToPage), and a controller additionally has easy access to results a page rarely needs to reach for directly, NotFound, BadRequest, because a controller more often sits at the boundary between HTML serving and API serving concerns.

Areas. An area partitions a large app into self contained feature sections, each with its own, and (for pages) subtree, registered with a route value, MapControllerRoute gains an segment, or you tag a controller. You met this term already in L02 as a target for RedirectToPage; here it's the same concept from the controller side, useful once a project has grown a genuinely separate section, an admin backend, say, that deserves its own routing namespace rather than living inside the main controller tree.

Mixing MVC and Razor Pages in one app. Nothing prevents AddRazorPages, MapRazorPages, and MapControllerRoute from all appearing in the same application's startup code, because they register into the same routing system and render through the same view engine. A completely ordinary, fully supported shape for a real app is holding the page focused CRUD shaped surfaces and + holding the surfaces that are either genuinely multi view per controller or that double as JSON APIs. Nothing about choosing one for a given feature locks you out of the other for a different feature in the same solution.

The honest comparison. Both ship in the same framework, in the same package, under active, non deprecated support. Both sit on identical model binding, identical validation, identical tag helpers, identical action results, and, as of this rung, identical filter machinery under different names. Performance between them is, credibly, effectively identical; there is no defensible benchmark number to quote here, and if you find one on a blog, distrust it before you cite it. The choice between them is code organization, not capability, Razor Pages when a handler and the markup it drives want to live together as one deployable unit, MVC when several views genuinely share one controller's logic, or when you want controller based APIs living alongside your HTML serving views in one coherent class. Neither is legacy. Neither is a stepping stone toward the other. Neither has been superseded by anything else in the framework.

Here's the shape of a single request through MVC's version of the pipeline, alongside the same shared substrate from the map at the top of concepts.md:

The filter pipeline. This is the piece with no direct rung 1 through 5 equivalent, and it's the structural payoff of organizing actions under a shared controller. A filter is a piece of code that runs around one or more actions without living inside any of them, the "supervisor watching every ticket" from the intuition section. Filters run in an ordered pipeline, in this sequence, on the way in and (for the later two) on the way back out:

Authorization filters run first and get first refusal, they decide whether the request is allowed to proceed at all, before anything else in the pipeline (including model binding, which lives inside the resource filter stage) has done any work. Resource filters wrap the broadest span, everything from just after authorization through the writing of the result, which makes them the right place for short circuiting work that's expensive and doesn't need model binding to have happened first, caching a whole response, say. Action filters bracket the action method itself, seeing the bound and validated arguments going in and the action result coming out, which makes them the natural home for "log this call" or "adjust this argument" logic. Exception filters run only when something in the action (or an inner filter) threw, giving you one place to translate exceptions into a consistent error response instead of scattering try/catch across every action. Result filters bracket the actual writing of the response body, useful for anything that needs to touch or wrap the outgoing content, adding a response header to every result of a certain kind, for instance.

You apply a filter as an attribute on an action (narrowest scope), on a controller (every action in that controller), or globally in startup configuration (every action in the app), the same attribute, just placed at a different altitude, the same way from rung 8 can be scoped narrow or wide.

Page filters, the Razor Pages counterpart. Razor Pages has the identical concern and the identical need, "run something around every handler on this page, or every page in this folder, without repeating it in every OnGet/OnPost", solved by page filters, which follow the same authorization then around the handler then around the result shape as MVC's filter pipeline, just addressed to pages and handlers instead of controllers and actions. The existence of page filters is worth knowing even if you never reach for one directly, because it's a clean, concrete instance of the guide's organizing claim: the two front doors really do share a house, right down to the machinery for cross cutting concerns.

The workflow (copy this).
Confirm wiring exists: and in the application's startup code. (Add handling to the pattern, or a separate MapControllerRoute call, only once you actually have an area.)
Create the controller class under, named, deriving from Controller if it will render views, or ControllerBase if it is API only.
Add one public method per action. Decide per action whether the default conventional route  is good enough, or whether the action needs an explicit // attribute because the desired URL doesn't fit the convention.
Inside each action, bind input the same way you already know from rung 3 (parameters, a bound complex model), and validate it the same way you already know from rung 4 (ModelState.IsValid).
Return with a typed model as the default; reach for ViewData/ViewBag only for small view agnostic scraps, never as the primary data channel.
Create the view at, or if it's meant to be reused by more than one controller. It uses the exact same layouts, partials, view components, and tag helpers from rung 5, nothing about being an MVC view changes any of that.
Identify any cross cutting concern the feature needs, logging, a permission check, a consistent error shape, and implement it once as a filter, scoped as narrowly or as broadly (action, controller, global) as the concern actually warrants, rather than repeating the logic inside every action.
If the app also has Razor Pages, leave AddRazorPages/MapRazorPages in place alongside the MVC wiring, both can register in the same startup code, and a single project routinely has both a tree and a + tree serving different features.

Produce the artifact.

Take a Razor Page you already built in an earlier rung, the rung 2 handle, or anything similar, and rebuild it as an MVC controller and view in the same application, sharing the same Layout.cshtml, the same partials, the same view components, and the same DataAnnotations validated model you already wrote. Concretely, produce:
The controller class with its action method(s), showing exactly which handler per action from the original PageModel became which action method.
The view file at its conventional location, sharing the layout from rung 5 with no changes to that layout required.
One cross cutting concern from the feature, a log line on every action, or a permission check, pulled out of the action bodies and into a filter, applied at whichever scope (action/controller/global) actually fits it, with a one sentence note on why you chose that scope.
A short paragraph stating, honestly, which organization (Razor Page or MVC controller) you'd actually keep for this feature going forward, and why, grounded in code organization (how many views share this logic, whether it needs to double as an API), not in any claimed performance or capability difference, because there isn't one.

Pitfalls.
Treating MVC as "the more powerful one" or Razor Pages as "the beginner one" and reaching for MVC by default. Neither claim survives contact with the documentation. The two sit on identical machinery; picking MVC for a page shaped CRUD feature just because it feels more "real" produces a controller with one action group and a view folder with one view, exactly the shape a Razor Page already handles with less ceremony.
Confusing AddControllers with. The former is aimed at API only controllers and does not bring in the same view rendering and antiforgery support the latter does. Reaching for the wrong one and then being surprised that View doesn't behave as expected, or that antiforgery validation isn't wired up the way rung 8 describes, traces back to this exact line.
Using ViewBag/ViewData as the primary way to get data into a view, then hitting a typo in a key name that fails silently at render time instead of at compile time. ViewBag.Titel (misspelled) doesn't error, it just renders nothing where was expected, because ViewBag is dynamic. A typed model catches the same mistake at compile time.
Assuming conventional routing and attribute routing merge automatically into one coherent picture without conflicts. Mixing an attribute routed action into a controller whose other actions rely on the conventional default can produce a controller where some URLs make sense at a glance and others require reading the attribute directly, worth a deliberate choice (attribute route the whole controller, or none of it) rather than an accidental one.
Applying a filter globally when it should have been scoped to one controller, or vice versa. A logging filter registered globally now fires on every controller in the app, including ones that never asked for it and may not tolerate the overhead or the side effect; a filter meant to protect an entire feature area but applied action by action leaves a gap the moment someone adds a new action and forgets to tag it.
Believing the filter pipeline runs before model binding for every filter type. Only authorization filters run strictly before binding. Resource filters wrap binding (they can short circuit before it happens, but by default binding happens inside their span), and action filters see the request only after binding and validation have already run, a permission check that needs to run before any binder touches the request body belongs in an authorization filter, not an action filter.
Quoting a specific performance number when explaining why you picked MVC over Razor Pages (or the reverse). The defensible statement is "effectively identical." Anything more specific than that is not something this framework's own documentation will back you up on.

Terms used.
Controller, a class, conventionally suffixed Controller, that groups a family of related action methods, functioning as MVC's organizational unit the way a single +PageModel pair functions as a Razor Page's.
Action, a public method on a controller that the routing system can select and invoke in response to a matching request, analogous to a Razor Pages handler method but named by convention rather than by the pattern.
Conventional routing, a single route template (typically ), registered once via MapControllerRoute, that maps most controller actions without any per action routing declaration.
Attribute routing, routing declared directly on a controller or action via attributes like, used when a URL needs to deviate from the conventional pattern.
View discovery, the two place convention (, then ) the framework uses to locate the file for a View result with no explicit view name.
ViewData / ViewBag, a string keyed dictionary of loosely typed values passed from a controller (or PageModel) into a view; ViewBag is the same storage accessed through a dynamic wrapper. Contrast with a strongly typed model passed via.
Area, a way of partitioning an app into a self contained Controllers/Views/Pages subtree with its own routing namespace, used for genuinely separate sections of a large app (introduced from the page redirect side in L02; here from the controller/routing side).
Filter, code that runs around one or more actions (or, for Razor Pages, handlers) without living inside any of them, applied at action, controller, or global scope; the mechanism for expressing a cross cutting concern once instead of duplicating it per action.
Authorization filter, the first stage of the filter pipeline; decides whether a request may proceed at all, running before model binding.
Resource filter, wraps the broadest span of the pipeline (from just after authorization through result writing), able to short circuit before model binding occurs.
Action filter, brackets the action method itself; sees the bound, validated arguments on entry and the action result on exit.
Exception filter, runs only when the action (or an inner filter) throws; the central place to translate exceptions into a consistent response.
Result filter, brackets the writing of the action result to the response body.
Page filter, the Razor Pages equivalent of MVC's filter pipeline, addressed to page handlers instead of controller actions, following the same authorization/around the handler/around the result shape.

Going deeper.
The action result vocabulary introduced here (View, RedirectToAction, NotFound, and the rest) sits on the exact same underlying result machinery as Page and RedirectToPage from L02, reread that lesson's handler section if the parallel isn't clicking yet.
Antiforgery's, and are themselves filters, and the difference between and AddControllers mentioned here becomes load bearing there, see L08.
Layouts, partials, view components, and tag helpers from L05 apply to MVC views with zero changes, nothing in this lesson introduces a second composition system.
Choosing per surface between Razor Pages, MVC, islands, and a separate SPA, and writing that rationale down as a real decision record, is the whole subject of L10./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this lesson against the rest of the ladder.


Part 11. State Tempdata And Post Redirect Get.

State and the POST Redirect Get Loop.
Why PRG exists, TempData's real cookie based mechanics and size ceiling, Peek vs Keep, the session provider, and deciding where a given piece of state actually belongs.

Tier: Advanced
Lesson handle: L07 state tempdata and post redirect get

Intuition.

Imagine a diner where every order goes through a single order pad, and the waiter tears off the top sheet and hands it to the kitchen the instant it's written. There is no "current order" sitting on the table waiting to be modified, once the sheet is torn off, it's gone, and the table's next request starts a brand new blank sheet. That's HTTP. Every request is a fresh sheet of paper. The server that handled your POST five seconds ago remembers nothing about you when your next GET arrives; it has no notion of "the order I was just working on," only the request in front of it right now.

Now picture what happens if you don't respect that. A customer places an order, the waiter walks it to the kitchen, and, because the customer is impatient, they hit the little bell on the table again, expecting to see the same "order confirmed" screen the waiter showed them a moment ago. If the diner's process is "re run whatever the last button press was," ringing the bell twice submits the order twice. This is the browser refresh problem in miniature: if a POST request's response is the confirmation page itself, then hitting refresh doesn't reload a page, it resubmits the form. Your browser even warns you about this ("Confirm form resubmission") because it knows POST isn't safe to repeat blindly.

The fix diners actually use, and the fix this rung teaches, is to never let the confirmation screen be the direct output of the order. Instead: the waiter takes the order (POST), walks away and does the work, then comes back not with a "your order is confirmed" printout tied to that exact bell ring, but by pointing you to a numbered pickup counter (a redirect) where a completely separate, freely repeatable lookup (a GET) shows you the status. Ring the bell a hundred times after that and nothing new happens, you're not re submitting an order, you're re reading a receipt. That's POST Redirect GET: the POST never renders a page directly; it always ends by sending the browser to fetch a fresh GET, and a GET is safe to repeat forever.

But there's a wrinkle the diner analogy exposes if you push on it. How does the pickup counter know to say "Order number 482 confirmed, thank you!" instead of just "here's your receipt" with no acknowledgment at all? The counter didn't receive the order, the kitchen did, in a different conversation entirely. Somebody has to carry one message, one time, from the POST conversation to the very next GET conversation, and then let it evaporate. That single hop delivery service is what TempData is for, and understanding it means understanding that it is not a cache, not a cookie you control directly, and not a place to store things you actually care about keeping. It's a note passed exactly once, from one request to the request immediately following it, and then thrown away, unless you specifically ask to keep it a little longer.

What's actually happening.

Why statelessness forces the pattern, not just recommends it. HTTP requests carry no memory of each other by default. A Razor Page handler or an MVC action that returns rendered HTML directly in response to a POST is handing the browser a page whose existence is now tied to that specific POST having happened. The browser doesn't know that; all it knows is "the last thing that produced this screen was a POST to this URL with this body." Refresh, and it offers to repeat exactly that, same body, same side effects, potentially a duplicate order, a duplicate comment, a double charged card. The only way to make a page safely refreshable is to make sure the thing sitting in the address bar and in browser history is the result of a GET, because GET is defined (by convention, and by how browsers behave) as safe to repeat without consequence. So after a POST does its work, the handler's very last act should not be "render a view", it should be "send a redirect," which causes the browser to issue a brand new GET to some other URL. That GET is what gets rendered, and that is what refresh safely re runs.

The two navigation calls that make this real. In Razor Pages, that redirect is, you met its relative and absolute forms in L02. In MVC, the equivalent is, naming an action (and optionally a controller) rather than a page. Both do the identical job: end the POST handler by returning a redirect result instead of a rendered view, so the browser's next move is an independent GET.

The problem this creates, and the problem TempData solves. Once you commit to PRG, you've solved double submission, but you've created a new one: the handler that did the actual work (say, saving a new record) is not the handler that renders the page the user ends up looking at. If you want that landing page to say "Saved!", a one time flash message, where does that string live between the POST handler finishing and the GET handler starting? It can't be a local variable; that memory is gone the instant the POST request finishes. It needs to survive exactly one redirect and then, ideally, disappear so it doesn't reappear if the user refreshes that page too.

TempData is a dictionary shaped API ( in the POST handler, read back out in the GET handler) built specifically for that one hop lifetime. It reads and writes like an in memory dictionary, which is exactly what makes it dangerous to reason about carelessly, it doesn't feel like it's leaving the process, but it is.

How TempData actually gets from one request to the next. There is no shared memory between the POST request and the GET request that follows a redirect, they're two separate round trips to the browser and back, and in a real deployment they might not even land on the same server process. So the data has to travel somewhere the browser will hand it back on the very next request: a cookie. The default TempData provider is CookieTempDataProvider, and its mechanics matter because they explain every weird failure you'll eventually hit:
The dictionary's contents are serialized, then encrypted using IDataProtector, ASP.NET Core's built in data protection system, the same subsystem behind other framework issued cookies. This means the cookie's contents aren't just opaque to a casual reader; they're cryptographically protected against tampering and (depending on configuration) against being read at all outside your app.
The encrypted payload is Base64Url encoded, because cookie values need to be safe ASCII text, not arbitrary bytes.
The result is written into one or more cookies, chunked if the payload doesn't fit in one, because individual cookies have a practical size ceiling, commonly cited as roughly 4096 bytes. TempData respects that ceiling by splitting across multiple cookies when needed, but the ceiling is still real: there's a point past which the data plain does not fit, chunking or not, once you account for encryption and encoding overhead inflating the payload beyond the raw string length you typed.
Deliberately, the payload is not compressed. This looks like a missed optimization until you know why: compressing data that mixes attacker influenced content with secret content, then observing the compressed size, is exactly the mechanism behind the CRIME and BREACH class of attacks, an attacker can sometimes infer secret bytes by watching how compression ratio changes as they vary bytes they control. Skipping compression here isn't an oversight; it's a considered trade of a little extra cookie size for closing off a side channel.

Put together: doesn't put a string in server memory that outlives the request. It queues up a value that, when the response goes out, gets serialized, encrypted, Base64Url encoded, and shipped to the browser as a cookie (or several). The browser sends that cookie back automatically on its very next request. The framework reads it, decrypts it, and hands your GET handler back a dictionary that looks exactly like the one you wrote into, with none of that machinery visible from your code. It's genuinely a dictionary API sitting on top of genuinely a cookie mechanism, and both halves of that sentence are true at once.

Why "it works locally, vanishes in production" so often means "too big." A flash message string is tiny and never hits the ceiling. But TempData is sometimes reached for to carry more than a message, a whole object, a validation error collection, a partially filled form's worth of state, and that's where the 4096 byte per cookie ceiling starts to matter. Chunking buys you some headroom across multiple cookies, but there's still a limit, and past it the write silently fails to round trip the way you expect, or gets truncated in ways that are miserable to debug because nothing throws, the data is just gone or corrupted on the far side. If a flash message disappears intermittently and the only thing that changed is "I started stuffing more into TempData," suspect size before you suspect anything more exotic.

Peek vs Keep: reading without destroying, versus destroying then un destroying. TempData's whole contract is built on a "read once, then gone" lifecycle: by default, the moment a key is read during a request, it's marked for deletion at the end of that request. This is what makes it self cleaning, a flash message doesn't accumulate forever, it shows up once and vanishes. But two situations complicate "read once":
Sometimes you want to look at a value without consuming it, check whether a message exists to decide how to render something, without committing to deleting it. does exactly that: it reads the value but does not mark it for deletion.
Sometimes you read a value, display it, but the current request is itself going to redirect again (a GET that redirects further, or a page still mid flow) and you need the value to survive one more hop beyond the one it was about to survive. (or the parameterless to preserve everything currently loaded) re marks an already read value as "don't delete after all," effectively resetting its one hop clock.

The mental model: TempData is not "expires after N minutes," it's "expires after being read, unless you explicitly say otherwise." Peek avoids starting that clock. Keep stops a clock that already started.

When cookies aren't the right home: the session provider. Cookie based TempData is the default, but it's a poor fit once the data itself is large, sensitive in a way you don't want round tripping to the client twice per request cycle, or just conceptually "server side working state" rather than "one message." ASP.NET Core lets you swap the provider with, which stores the actual TempData payload server side (in whatever session store is configured) and leaves only a session identifier cookie on the client. Same API in your handlers, the read/write shape doesn't change, but the storage mechanics underneath do. This is a genuinely one line switch in how the app is wired up, which is worth knowing precisely because it means "TempData is a cookie" is a statement about the default, not an inherent limitation of the abstraction.

Switching providers, though, inherits a separate and easy to miss consideration: session's own cookie is not marked essential by default. ASP.NET Core's cookie system distinguishes cookies the app needs to function from cookies that are optional conveniences, and a GDPR style consent banner that lets a user opt out of "non essential" cookies can turn the session cookie off entirely. If it's off, session backed TempData has nowhere to persist between requests, and your flash messages (or whatever else you moved into session) quietly stop working for exactly the users who declined the consent prompt, which tends to be a subset you won't notice in casual testing.

The real skill: knowing where a given fact belongs before you write a single line of storage code. This rung's title mentions TempData, but the deeper lesson is the placement decision, because TempData is very frequently reached for by default when it's the wrong tool. A short checklist, in the order you should actually ask these questions:
Does this need to be shareable, bookmarkable, or survive being opened in a new tab? Then it belongs in the URL, a route value or query string parameter, not in TempData or session, both of which are tied to a single browser's cookie jar and vanish the moment someone copies a link to a colleague. This is covered in depth in./url as state/ index.md; the short version is that state a user would reasonably expect to reload, share, or navigate back to is state that belongs in the address bar.
Is this a one shot message meant to be seen exactly once, immediately after a redirect, and then forgotten? That's TempData's actual job, a "Saved!" banner, a "Your item was added to the cart" confirmation, an error summary carried across a redirect on failure. If you find yourself needing the same value on a third or fourth subsequent request, TempData is the wrong shape; you're describing something longer lived.
Is this per user working state you're genuinely fine losing, an in progress multi step wizard's answers so far, a shopping cart before checkout, a UI preference for this visit, where losing it on session expiry, server restart, or a declined cookie consent is an acceptable, recoverable annoyance rather than data loss? That's session state.
Does this need to survive indefinitely, across devices, regardless of cookies, sessions, or server restarts? Then it's not "state" in the sense this rung is about at all, it's data, and it belongs in a database row like everything else your app persists.

Getting this placement decision right the first time is what separates "we had a small caching bug" from "we lost every user's cart when we redeployed" or "a user shared a link and it opened to the wrong content because it depended on cookie based state that never traveled with the URL."

That last exchange in the diagram is the entire point of "read once": the first GET consumed the message, so the second GET, even though it's identical from the browser's point of view, a plain safe to repeat GET, no longer has anything to show. That's correct, intended behavior, not a bug, and it's the reason a flash message that "disappeared after I refreshed" is usually not a defect report at all.

The state placement decision, laid out as a single flow so you can walk a real piece of data through it before writing any storage code:

The workflow (copy this).
Identify the flow: a handler that does a write (create, update, delete) via POST. Confirm it currently returns a rendered view directly, if so, that's the double submission bug waiting to happen.
Change the success path to end with (Razor Pages) or (MVC) targeting a GET handler/action, rather than returning Page/View directly. Confirm the failure path (validation errors) still returns Page/, PRG applies to the success path; redisplaying a form with errors on the same POST is normal and correct, covered back in L04.
Before issuing the redirect, set the one shot value: (or a small, short lived payload, not an object graph you'll need again later).
In the GET handler/action the redirect targets, read it back: for a normal read once consume, or if you need to check it without spending it.
If the value needs to survive one more hop beyond the immediate landing page (say, that GET itself redirects again), call (or ) before that request ends, to prevent it being cleared.
Render the value in the view, typically an attributed property on the PageModel/controller, or a direct dictionary read, wrapped in a conditional so the UI only shows the banner when a message is actually present.
Stress test the size assumption: if the payload is anything beyond a short string, estimate its size after serialization and ask whether it's approaching the roughly 4096 byte per cookie ceiling. If it is, or if the data is sensitive enough that round tripping it through the client twice gives you pause, switch providers with instead of trying to shrink the payload further.
If you switched to the session provider, confirm the session cookie is actually available for the users you care about, check whether it's marked essential, and what happens to the feature if a user declines non essential cookies.
Run through the state placement checklist (URL becomes TempData becomes session becomes database) for every other piece of state on the page, not just the flash message, and write down which bucket each one landed in. This is the artifact below.

Produce the artifact.

Take a real (or realistic) form with a list flow, creating an item and landing on a page that lists it, which is close to the most common shape in any CRUD app. Implement the full loop and prove you understand its edges:
A POST handler that saves something, sets a one shot TempData message, and redirects to a GET.
The GET handler that reads the message back and renders it conditionally.
Deliberately overflow TempData: stuff something large into it (a big string, or a serialized object well past a few kilobytes) instead of the short message, and observe what actually happens, does it throw, truncate, or silently fail to round trip? Write down what you saw.
Switch that same flow to and confirm the large payload now behaves correctly, while noting that the API in your handler code  did not need to change.
Finally, re solve the original small message version of this flow without TempData at all, for instance, by carrying a query string through the redirect and reading it as a route/query value in the GET handler. Write one sentence on why this alternative is or isn't a good permanent replacement for TempData in this specific case (hint: think about what happens if the URL gets bookmarked or shared with the flag still in it).

That last step is the real test. If you can only solve the flash message problem with TempData, you've learned an API. If you can solve it three different ways and explain which one is right for which situation, you've learned the actual lesson this rung is teaching.

Pitfalls.
Rendering a view directly from a POST handler on the success path. This is the root cause PRG exists to eliminate. If a POST's success path ends in Page/View instead of a redirect, a refresh resubmits the form, and "I clicked Save once but got two records" is the bug report you'll eventually get.
Treating TempData like a general purpose session replacement. It's read once by design. Storing something you intend to read on more than one subsequent request in plain (without deliberate Keep calls at every hop) means it silently disappears exactly one request later than you expected, and the failure looks like a bug in whatever code reads it, not in where you decided to store it.
Stuffing large objects into TempData and being surprised when it fails quietly. The 4096 byte per cookie ceiling (with chunking helping only so much) means large payloads don't round trip reliably. There's rarely a loud exception pointing at the size, it just doesn't work, which sends people down debugging paths that have nothing to do with the actual cause.
Forgetting Keep when a value needs to survive more than one hop. If a GET handler reads a TempData value and then itself issues another redirect (a page that bounces further based on some condition), the value is marked for deletion the moment it was read, without an explicit Keep, it won't be there on the hop after that, even though nothing about your code looks wrong at a glance.
Confusing Peek and a normal read. A normal dictionary style read of a TempData key consumes it (marks for deletion). If you need to inspect a value's presence in more than one place during the same request without prematurely marking it gone, use Peek, or read it once into a local variable and reuse the variable, don't read the same key from TempData twice expecting both reads to see it.
Switching to the session provider without checking essential cookie configuration. Session's cookie is not essential by default, and a consent banner can disable it for users who decline non essential cookies. If you moved state into session assuming it always persists, verify that assumption against your app's actual cookie consent configuration, because the failure mode (state silently not persisting for opted out users) is easy to miss in your own testing if you've never declined the prompt yourself.
Reaching for TempData or session for state that should be in the URL. A filter, a page number, a selected tab, a sort order, these are things a user reasonably expects to survive a bookmark, a shared link, or opening the page in a second tab. Cookie backed state does none of that; it's tied to one browser's cookie jar, not to the URL the user is looking at. If sharing a link doesn't reproduce what the original user saw, that's usually a sign state that belonged in the URL ended up in TempData or session instead.
Assuming TempData is compressed like other cached data might be, and being confused by its relative size. It's deliberately not compressed, to avoid mixing secret and attacker influenced content under a compression oracle. A payload that "should" compress well and shrink won't, that's intentional, not a missed optimization to go fix.

Terms used.
POST Redirect GET (PRG), the pattern where a POST handler's success path ends by issuing a redirect to a GET endpoint rather than rendering a view directly, so that browser refresh re runs a safe GET instead of resubmitting the POST.
RedirectToPage, the Razor Pages navigation call (introduced in L02) that ends a handler by redirecting to another page, the mechanism that closes the loop in PRG for Razor Pages.
RedirectToAction, the MVC equivalent of RedirectToPage, redirecting to an action (optionally on another controller) rather than a page.
TempData, a dictionary shaped API for carrying a value across exactly one redirect, backed by default by an encrypted cookie and read once by design.
CookieTempDataProvider, the default TempData storage mechanism: values are serialized, encrypted via IDataProtector, Base64Url encoded, and written to one or more cookies, chunked if needed, with a practical ceiling around 4096 bytes per cookie.
IDataProtector, ASP.NET Core's built in data protection API, used here to encrypt the TempData cookie payload so it can't be read or tampered with by the client.
CRIME/BREACH, a class of attack that infers secret content by observing how compression ratio changes as an attacker varies bytes they control; the reason TempData's cookie payload is deliberately left uncompressed.
Peek, a TempData read that returns a value without marking it for deletion, letting you inspect it without spending its one shot lifetime.
Keep, a TempData call that re marks an already read (or about to expire) value as retained, extending its lifetime by one more hop; callable for a single key or with no arguments to retain everything currently loaded., the configuration call that swaps TempData's storage from cookie based to session based, keeping the same dictionary API while moving the actual payload server side.
Session state, server side per user storage keyed by a session identifier cookie, suitable for working state you're willing to lose on expiry, restart, or a declined cookie consent prompt.
Essential cookie, a cookie the app has marked as required for baseline function, exempting it from being disabled by a non essential cookie consent opt out; the session cookie is not essential by default.

Going deeper.
URL based state, when a value belongs in the address bar instead of TempData or session, and how to design routes and query strings around that, is covered in./url as state/ index.md.
The form and validation loop that most commonly leads into a PRG redirect, binding, ModelState.IsValid, and the failure path that stays on the same POST, is covered in L03 and L04.
The security layer sitting alongside this one, antiforgery tokens on the very forms that trigger these POSTs, is covered next, in L08.
Session and cookie mechanics in more depth, including authentication cookies that coexist with the TempData and session cookies discussed here, are covered in./web auth/ index.md.
The full architecture and judgment picture this rung feeds into, deciding, project wide, where state of each kind is allowed to live, is covered in L10./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this lesson against the rest of the ladder.


Part 12. Antiforgery And Auth Integration.

Security: Antiforgery and Auth Integration.
CSRF and how the framework defends against it by default, the three antiforgery filters and their distinct semantics, the AddControllers vs AddControllersWithViews difference, and cookie auth in a mixed pages plus API app.

Tier: Advanced
Lesson handle: L08 antiforgery and auth integration

Intuition.

Picture a bank teller window. You walk up, sign a withdrawal slip, and hand it over. The teller doesn't just check that the slip has your account number on it, anyone can copy an account number off a check lying on your desk. The teller checks for something that couldn't have been forged by a stranger: your signature matched against the specimen card on file, or a PIN only you could have typed at that counter, moments ago, in person. That second check is the whole point. The account number alone proves nothing about who is standing at the window; the signature proves you are.

A cookie is the account number. Once you log into a site, your browser carries a session cookie on every request to that site, automatically, silently, on every single request, whether you typed the URL yourself or a malicious page you never meant to visit made your browser send it for you. That's the attack: a page on evil.example can contain an invisible form that auto submits a POST to, and your browser will happily attach your yourbank.example cookie to that request, because that's just what cookies do, they ride along with every request to their domain, no matter which tab or which page triggered it. The bank's server sees a request with a valid session cookie and, if that's the only thing it checks, processes the transfer. You never clicked anything on the bank's site. You never even meant to visit it. This is Cross Site Request Forgery, CSRF, and it works precisely because cookies are automatic.

The fix is the signature on the slip trick. Alongside the cookie, the server also hands the browser a second, unpredictable value, a token, but critically, this one is not automatically attached to cross site requests the way a cookie is. It has to be read out of the page you're actually on and deliberately placed into the request, typically as a hidden form field or a request header. A form on evil.example has no way to read that token off a page it doesn't control, the browser's same origin policy prevents one site's script from reading another site's DOM. So the forged request can carry your cookie (automatic) but not your token (requires reading the real page). The server checks both: cookie says who claims to be asking, token proves the request actually originated from a page the server itself rendered. Miss the token, get rejected. That's antiforgery in one sentence: a second secret that can't hitch a free ride the way a cookie can.

The rest of this lesson is about where that check happens by default, how tightly it's applied, and what happens to a JSON API that never renders a form to carry a token in the first place, because you're about to send a fetch POST with a cookie and no token, and the framework is about to say no.

What's actually happening.

Why the token has to live outside the cookie. It's worth sitting with why a second cookie wouldn't solve this. If the antiforgery secret were delivered as its own cookie, it would suffer the exact same automatic attachment problem as the session cookie, the forged cross site request would carry it right along, and the whole defense would do nothing. The token has to be something the attacker's page cannot get its hands on without already having same origin access to your site, which a malicious third party page does not have. So the protection is really a pair: a copy of the secret sits in a cookie (so the server has something to compare against), and a second copy is embedded in the page markup itself, delivered only to someone who actually loaded that page from that origin. A forged request can supply the cookie half automatically. It cannot supply the markup half, because it never received the markup.

The default you already have without asking for it. Razor Pages forms are antiforgery protected out of the box, and this is easy to not notice precisely because it requires no action from you. FormTagHelper, the tag helper behind the tag whenever the tag helpers are in scope via ViewImports.cshtml, automatically injects a hidden input into every it renders:

You never wrote that input. You never asked for it. It's just there, every time, because emitting it is the tag helper's job whenever it sees a POST form. That's the "signature half" of the pair, baked into the page. The cookie half is set automatically too, the first time a page that needs one is rendered. When the form later posts back, the framework compares the token in the submitted form field against the secret in the cookie; if they don't match, or the field is simply missing, the request is rejected. This is why hand built Razor Pages forms "just work" for CSRF protection without anyone on the team ever having thought about CSRF: the tag helper is doing it for them, silently, on every form, every time.

You can opt a specific form out with on the tag. That's a deliberate escape hatch for the rare case where a form genuinely shouldn't carry the token, not something to reach for casually, since it's removing the exact protection this lesson is about.

The middleware that actually performs the check. Emitting the token is only half the machinery; something also has to validate it when a request arrives. That's in the middleware pipeline. You will very often never write this line yourself, because it's auto registered by the higher level calls that set up routing for you, MapRazorPages, MapControllerRoute, AddMvc, and AddRazorComponents all wire it in. Where this bites people is Minimal APIs: if you're binding form data in a Minimal API endpoint and want antiforgery validation applied there too, you have to add explicitly, because none of the Minimal API mapping calls register it for you the way the MVC/Pages calls do.

The three filters, and why conflating them causes outages. Emitting a token and running the middleware check covers the common form post case. But sometimes you want to state the requirement explicitly on a controller or action, and this is where most of the damage in this area actually happens, because the three available filters look similar and are not:

Read literally: it validates all verbs it's applied to, GET included. GET requests are supposed to be safe, they read, they don't change state, and by convention they never carry a form post style token because there's usually no form submitting them. Slap on a controller as a blanket global filter and every GET action under it now demands a token that was never sent, because nothing about a normal GET request generates one. Every link, every page load, every innocuous read starts failing. This is a specific, well known, entirely self inflicted way to take down a working app, the fix looks like "we added CSRF protection" and reads in the incident report as "we broke every GET request in the application."

is the filter that actually matches the mental model most people have of "protect my unsafe actions." It validates only the verbs that can change state, POST, PUT, PATCH, DELETE and friends, and quietly skips GET, HEAD, OPTIONS, and TRACE, which by HTTP convention aren't supposed to mutate anything anyway. Applied at the controller or global level, this is the filter that gives you blanket protection without the GET request self own. is the narrow escape hatch, a specific action that genuinely shouldn't be checked (a webhook endpoint that can't carry a browser rendered token, say), applied deliberately and sparingly, and it overrides whichever of the other two would otherwise apply.

versus AddControllers. These two calls register different slices of the MVC services, and the antiforgery relevant difference is real, which registers controllers plus views, tag helpers, and the rest of the Razor rendering machinery an HTML producing app needs, enables antiforgery support along with it. AddControllers registers just the API controller machinery, on the theory that a pure JSON API doesn't render HTML forms and so has no FormTagHelper to inject tokens into in the first place. If a project calls AddControllers and later someone tries to layer antiforgery filters onto an action expecting the same behavior as a Razor Pages form, they'll find the supporting services simply weren't registered for that path. The practical takeaway: which call an app uses is itself a signal about whether the app was built to render forms at all, and in a mixed app that does both, you reach for.

Sending the token yourself: the fetch case. A FormTagHelper rendered handles all of this invisibly. A hand written fetch POST does not, there's no tag helper involved, so nobody injected a hidden field, and nobody read it back out for you either. If you fetch POST to an antiforgery protected endpoint with just a cookie and a JSON body, you'll get rejected, a 400, because the required token simply isn't present in the request. Fixing this properly means reading the token value the server rendered, the same way you would if you were writing the hidden field markup yourself, and sending it back on the configured channel, most commonly a request header rather than a form field, since a fetch call built around a JSON body has no natural form field to put it in. The antiforgery options let you configure the exact channel names: FormFieldName for the field name a submitted form is expected to use, and HeaderName for the header name a script driven request can use instead. Other options worth knowing exist without needing to memorize their exact defaults here: SuppressXFrameOptionsHeader (antiforgery setup adds an header as a side effect by default; this suppresses it if you have your own framing policy) and Cookie.SecurePolicy (controls whether the antiforgery cookie itself requires HTTPS). The mechanism is symmetric with the form case, read a token, send it back on the channel the server is configured to check, the only thing that changes is that a script has to do by hand what a tag helper did automatically.

Where authentication fits into this same picture. Antiforgery answers "was this request forged by a third party page riding on a legitimate cookie." Authentication answers a different question, "who is this," and separately, "what happens when we don't know." Cookie authentication is the natural pairing with the forms based apps this whole guide has been building: the server sets an authentication cookie on successful login, and every subsequent request carries it, the same automatic way any cookie rides along. on a controller, an action, or a Razor Page (via the page authorization conventions configured at startup) gates access, and policies let you express more than a bare "must be logged in", role checks, claim checks, custom requirements.

The interesting judgment call arrives when an unauthenticated request hits a protected endpoint. Historically, cookie authentication had exactly one response to that: redirect to a login page. That's correct behavior for a browser navigating to a protected page, send it somewhere it can present a login form. It's nonsense for a JSON API call: a fetch call expecting a JSON error body does not want a 302 to an HTML login page; it wants a 401, so client code can detect "not authenticated" and act on it programmatically. Historically this meant every mixed app had to hand configure that split itself.NET 10 fixes this with IApiEndpointMetadata. Cookie authentication now inspects whether the endpoint that was hit is known to be an API endpoint, the marker shows up on attributed controllers, JSON bodied Minimal API endpoints, endpoints returning TypedResults, and SignalR endpoints. If the endpoint carries that metadata, an unauthenticated or unauthorized request gets the API appropriate response, 401 for "who are you," 403 for "we know who you are and the answer is no." If the endpoint is a plain HTML page endpoint with no such metadata, the historical redirect to login behavior still applies. One cookie scheme, two response shapes, selected automatically by what kind of endpoint got hit, which is exactly the behavior a mixed pages plus API app wants without anyone having to hand wire it. remains available if you need to override the decision for a specific case.

ASP.NET Core Identity, briefly. Everything above works with any cookie authentication setup, hand rolled or not. ASP.NET Core Identity is Microsoft's full membership system built on top of that, user storage, password hashing, external login providers, two factor flows, and the scaffolded UI that wires it all to cookie auth for you. Recent additions worth knowing exist, without needing depth here: WebAuthn/FIDO2 passkey support (an alternative to password based login using device bound authenticators, biometrics, security keys), and built in auth/identity metrics for observability into login success and failure rates. Deeper mechanics of cookies, sessions, tokens and Identity itself live outside this guide's scope, see./web auth/ index.md.

The workflow (copy this).
Default assumption for any Razor Pages form: it is already antiforgery protected. Verify by viewing source on a rendered and confirming RequestVerificationToken is present as a hidden input.
For a controller based app or a mixed app, decide the global filter posture. In almost every case that means applied broadly (controller level or via a global filter), not, which also checks GET and will break normal navigation.
Reserve for specific, deliberate exceptions, an endpoint that structurally cannot carry a browser rendered token, and apply it only to that action, not broadly.
Confirm the app's DI registration matches what it needs: if it renders forms anywhere (Razor Pages, MVC views, or both), AddControllers only if it's a pure API with no server rendered forms.
For any script driven POST (fetch, or any client side code hitting the same endpoints a form would), read the antiforgery token the same way a form would receive it and attach it on the configured channel, typically a header, per AntiforgeryOptions.HeaderName, rather than assuming the cookie alone is sufficient.
If the app mixes HTML pages and JSON endpoints behind one cookie scheme, confirm the JSON endpoints are recognizably "API" to the framework, a JSON typed Minimal API, or TypedResults, so an unauthenticated call there returns 401/403 instead of a browser redirect.
Layer (with policies where the check is more than "must be logged in") on the endpoints that need it, and separately verify the antiforgery filter posture on the same endpoints, the two are independent controls and neither substitutes for the other.

Produce the artifact.

Do this against a real or realistic mixed app, one HTML rendering surface and one JSON returning surface, both behind the same cookie scheme:
Post a form from a fetch call with only the cookie attached, no token. Observe and record the exact rejection (what status code, and what tells you it's the antiforgery check rather than something else). Then fix it: read the token the server rendered, attach it via the configured header, and confirm the same POST now succeeds.
Send an unauthenticated request to the HTML page endpoint and to the JSON endpoint in turn. Write down the two different responses (redirect vs. 401/403) and name the specific piece of metadata that causes the framework to pick one over the other for each.
Write, in one sentence each, what, and would each do if applied globally to your app's controllers, and which one you actually chose, and why.

Writing the rejection down verbatim before fixing it is the point: it's the difference between "I fixed a bug" and "I understand what check failed and why the fix addresses it."

Pitfalls.
Applying globally instead of. This validates GET too, and GET requests don't carry a token by convention, the result is every read in the application failing, which reads in production as an outage, not a security improvement.
Assuming a hand written fetch POST inherits form based protection. FormTagHelper injects the hidden token field only for tags it renders. A script that builds its own request body has to fetch and attach the token itself; there's no ambient mechanism that does it for a request the tag helper never touched.
Calling AddControllers in an app that also renders forms, then being confused when antiforgery behavior isn't what a Razor Pages project would give you. is the call that pulls in the view rendering and antiforgery support machinery together; AddControllers is deliberately the leaner, API only slice.
Forgetting on a Minimal API that binds form data. The higher level MapRazorPages / MapControllerRoute / AddMvc / AddRazorComponents calls register it for you; Minimal API form binding does not get it for free and needs the explicit call.
Treating a 401 on an HTML page as a bug instead of confirming it's actually the expected behavior for that endpoint's metadata. Since.NET 10, whether an unauthenticated request redirects or returns 401/403 depends on whether the endpoint is recognized as an API endpoint (IApiEndpointMetadata), a page that unexpectedly returns 401 instead of redirecting is worth checking for accidental style metadata, not assumed to be a framework bug.
Reaching for or to make an error go away rather than to solve a genuine structural case. Both are real, supported escape hatches for endpoints that legitimately cannot carry a token, not a shortcut past a validation failure you don't yet understand. Fix the missing token problem first; only bypass the check if the endpoint truly has no way to carry one.
Confusing antiforgery with authentication and assuming one covers the other. A request can carry a perfectly valid antiforgery token from an authenticated attacker's own session and still be something they shouldn't be allowed to do, antiforgery proves the request came from your rendered page, and policies prove the caller is allowed to do the thing. Both checks are usually needed together, and neither substitutes for the other.

Terms used.
CSRF (Cross Site Request Forgery), an attack where a malicious page causes a victim's browser to send a state changing request to a site the victim is authenticated to, relying on cookies being attached automatically regardless of which page triggered the request.
Antiforgery token, a second secret, distinct from the session cookie, delivered to the page's markup and required back on unsafe requests; because a cross site attacker's page cannot read markup from a different origin, it cannot supply this value even though it can trigger the request itself.
RequestVerificationToken, the conventional hidden form field name FormTagHelper uses to carry the antiforgery token on a rendered., a filter that validates the antiforgery token on every verb it's applied to, including GET; rarely the right choice as a blanket default., a filter that validates the antiforgery token only on unsafe verbs (POST/PUT/PATCH/DELETE and similar), skipping GET/HEAD/OPTIONS/TRACE; the recommended default for controller wide or global application., a filter that disables antiforgery validation on the action it's applied to, overriding either of the other two; for deliberate, narrow exceptions only., the middleware registration that performs antiforgery validation; auto registered by MapRazorPages, MapControllerRoute, AddMvc, and AddRazorComponents, but not by Minimal API mapping calls., the DI registration for controllers plus view rendering, tag helpers, and antiforgery support; the call for an app that renders HTML.
AddControllers, the leaner DI registration for API only controllers, without the view rendering and antiforgery support machinery includes.
IApiEndpointMetadata, the.NET 10 endpoint metadata that lets cookie authentication distinguish an API endpoint from an HTML page endpoint, choosing a 401/403 response for the former and a login redirect for the latter.
Cookie authentication, the authentication scheme where a server issued cookie identifies the caller on every subsequent request, the natural pairing for a forms based, server rendered app.
Passkey (WebAuthn/FIDO2), a device bound authenticator used as an alternative to password login, supported by ASP.NET Core Identity.

Going deeper.
CSRF, XSS, and the HTML encoding default introduced in L01, in their wider OWASP context././owasp top 10/ index.md.
Cookies, sessions, tokens, and Identity in depth, beyond what this lesson needed to name././web auth/ index.md.
The MVC filter pipeline that antiforgery and authorization filters both run inside, authorization, resource, action, exception, result, is covered in L06.
TempData's own cookie mechanics (encryption, chunking, size ceiling) sit right next to this lesson's concerns and are covered in L07.
Testing a POST that must carry a valid antiforgery token, fetching the page, extracting the token, and posting it back inside an integration test, is covered in L10.


Part 13. Viewmodels Mvvm And Client Islands.

The Client Boundary: ViewModels, MVVM's Real Home, and Islands.
Design per view presentation models deliberately, place MVVM honestly as a client side.NET pattern that does not transfer to server rendering, and add JS or Razor component islands with explicit contracts and known limits.

Tier: Expert
Lesson handle: L09 viewmodels mvvm and client islands

Intuition.

Imagine you run a restaurant with an open kitchen and a dining room, and every night a customer asks the same question: "why don't you just bring me the pot the soup was cooked in?" The pot has everything, the soup, the bone, the trimmings, the extra salt you added and then regretted, the ladle marks. It is the single source of truth about what happened in the kitchen. And you would never, ever put it on the table. What goes to the table is a bowl: exactly the soup, portioned for one person, garnished the way this dish is supposed to look, with none of the kitchen's internal mess visible. The bowl is not a smaller pot. It is a different kind of object, built for a different audience, and somebody in the kitchen made deliberate decisions about what goes in it and what stays behind.

That bowl is a view model. The pot is your domain entity, the Order with its Customer navigation property, its LineItems collection, its InternalNotes field that a warehouse worker wrote and a customer should never see. A view model is what you plate up for one specific page: exactly the fields that page needs, already formatted the way that page wants to show them, with nothing extra riding along by accident. You met a version of this idea back in L03, where binding straight to an entity let someone overpost an IsAdmin field nobody meant to expose. This rung asks the harder, more constructive question that overposting protection is the negative space shadow of: not just "what must I keep users from writing," but "what should I deliberately choose to show, and how much effort do I spend transforming it?"

Here is the second, trickier thing this rung has to untangle, and the guide's own title practically dares you to get it wrong. There is a real, well established, widely taught pattern called MVVM, Model View ViewModel, and it has a real acronym mate in this very sentence: "ViewModel." Surely, you might think, a Razor Pages or MVC app that uses "ViewModels" is doing MVVM on the server. It is not. MVVM is a specific mechanism, a view and a view model object that stay synchronized continuously, for as long as the screen is open, through two way data binding and change notifications, and that mechanism was built to solve a problem that a stateless HTTP request simply does not have. Think of it like this: MVVM is a marriage, with both partners checking in constantly and adjusting to each other in real time. A server rendered "ViewModel" is a single letter, written once, sent once, and never checked again. Same word in the class name. Completely different relationship. Getting this distinction cleanly in your head is most of what this lesson is for.

The third idea follows naturally from the first two. Sometimes a page really does need that marriage, a live updating chart, a drag and drop list, a form field that reacts to another field without a round trip. Bringing that in doesn't mean abandoning everything you've built through L01, L08. It means carving out one clearly bounded region of the page, an island, handing it a well defined packet of data, and letting it do its interactive thing while the rest of the page stays exactly what it has always been: HTML rendered once by the server and forgotten. An island in a lake is still surrounded by the lake. You don't drain the lake to build one.

What's actually happening.

View models: a deliberate translation layer, not a formality.

A view model in server rendered ASP.NET Core is an ordinary C class, no base class required, no interface to implement, nothing framework specific about its shape, whose job is to hold exactly what one view needs to render, in the shape that view wants it. You have already been building these without necessarily naming them: the input model from L03 that you introduced specifically to defeat overposting was a view model in the "input" direction. This rung asks you to be equally deliberate about the "output" direction, what you hand to a view to render, not just what you accept from a form.

The case for the extra class, stated plainly: an entity models what the database (or the domain) needs to be internally consistent, foreign keys, audit columns, nullable fields that make sense to a schema but not to a screen, a Status enum where the page wants a colored badge and a human sentence. A view often needs a computed value the entity doesn't have (a formatted currency string, an "is this overdue" boolean derived from two dates), needs to combine several entities into one screen's worth of content (an order summary page that draws from Order, Customer, and ShippingAddress all at once), and needs to withhold fields the entity carries but the screen has no business displaying. Passing the entity straight through either forces the Razor markup to do that computation and combination inline, scattering business shaped logic into files, which are a bad place for it to live and a worse place to unit test it, or it leaks fields nobody meant to expose, the rendering side mirror image of the overposting problem.

The honest cost, and it is a real cost, not a rhetorical concession: every view model is a mapping you have to write and maintain. Three entities feeding one page means three sets of properties to copy across, by hand or through a mapping tool, and every time the entity shape changes you have a second place that might need to change with it. That mapping cost is exactly why "just pass the entity" is tempting on a simple page and exactly why it stops being tempting the moment a page gets awkward, spans multiple entities, needs formatting decisions, or needs to hide something. The judgment call is not "always build a view model" or "never build a view model." It's recognizing which pages are simple enough that the entity is the view's shape (a raw read only detail page can sometimes get away with it) and which pages have diverged enough that pretending otherwise just moves the mess into the markup.

A concrete example worth holding in mind: a Booking entity has a Status column that's really just an integer backed enum, because that's an efficient, stable thing for a database column to be. A booking summary view model, by contrast, might expose a StatusLabel string ("Confirmed", "Awaiting Payment") and a StatusBadgeCssClass string ("badge success", "badge warning"), computed once, in one place, by a mapping method you can unit test without spinning up a database or rendering a page. The entity stays the entity. The view gets exactly what it needs to paint pixels and nothing it has to figure out for itself.

What MVVM actually is, and where it actually lives.

MVVM names a specific machine, not a vague good habit of "having a class called ViewModel." The machine has three moving parts:
INotifyPropertyChanged, an interface a ViewModel implements so that when one of its properties changes, it can raise an event saying so. Something is watching for that event.
Two way data binding, the UI framework's own machinery that both reads a ViewModel property to paint the screen and writes back to it when the user interacts (types in a box, checks a checkbox), keeping the two in sync continuously, for the entire lifetime of that screen.
Commands, objects (not bare method references) that a UI framework binds a button or gesture to, so "the button is disabled" and "the button, when clicked, does X" can both be expressed on the ViewModel side without the view reaching into code behind to wire up click handlers by hand.

Put together, that machine exists to solve one specific problem: a long lived UI object graph (windows, controls, a screen that stays open for minutes or hours) needs to stay synchronized with a long lived state object graph, without the view and the state having to know the details of each other's internals, and without a programmer hand wiring "when this text box changes, update that field" for every single control on every single screen. This is genuinely valuable machinery, and it is machinery built for client side.NET UI frameworks: WPF, WinUI.NET MAUI, and Uno. Microsoft's own library for it, CommunityToolkit.Mvvm (current stable release 8.4.2 as of this writing), is explicitly UI framework agnostic within that world and source generator based, you decorate a field with an attribute and the generator writes the INotifyPropertyChanged boilerplate for you, and it gives you ObservableObject as the base class and RelayCommand / AsyncRelayCommand as the command types. All of that tooling assumes a screen that stays open and a ViewModel object that stays alive in memory, being mutated and observed, for as long as the user is looking at it.

Server rendered ASP.NET Core has none of the three ingredients, and not by an oversight, by design, and for a reason you learned all the way back in L01. The server builds one complete HTML string and then forgets everything about that request. There is no long lived ViewModel object sitting in server memory watching for property changes, because there is nothing on the server watching anything between requests, the object that built the response has usually already been garbage collected before the browser finishes painting the page. There is no two way binding, because there is no continuous channel between the browser DOM and a server side object; a form field's value only reaches the server at all when a full HTTP request carries it there, at which point rung 3's model binding reconstructs a fresh object from scratch, it does not update a living one. And there are no commands in the MVVM sense, because a button in server rendered HTML is, at most, a submit or an target, a one shot instruction to make a new request, not a bound object with its own enable/disable state that a ViewModel is quietly managing in the background.

So when a Razor Pages or MVC codebase names a class OrderSummaryViewModel, it means exactly the per view DTO described in the section above, a plain class, built once per request, handed to the Razor engine once, and never touched again after the response is sent. That's a real and valuable pattern. It is also, precisely, not MVVM. The shared word is a historical accident of naming, not evidence of a shared architecture, and importing MVVM's other furniture, an ObservableObject base class, commands, a "ViewModel layer" that's supposed to notify anything, onto a server rendered class is solving a synchronization problem that literally cannot occur in a request/response model, because there is no second moment in time for anything to have gotten out of sync.

Notice the right hand box has no arrow running back from the rendered HTML into the ViewModel the way the left hand box has a two way arrow between View and ViewModel. That missing return arrow is not a simplification for the diagram, it is the entire argument. There is nothing on the server left alive to receive it.

The comparison, stated once, plainly.

If you take one sentence out of this lesson, take this one: a server rendered "ViewModel" is a noun borrowed from MVVM, not an instance of MVVM.

When the page genuinely needs to be alive: islands.

Everything above assumes the page is fine being "rendered once and forgotten." Plenty of pages are not fine with that, a dashboard that needs a live chart, a multi step wizard that reacts instantly to a choice without a page reload, a drag and drop reorder list. The discipline this rung teaches is not "never do that." It's "do that on purpose, in a fenced off region, with a contract you could hand to another team and they'd know exactly what crosses the fence." That fenced off region is an island: a bounded chunk of an otherwise server rendered page where something client side takes over, surrounded on all sides by ordinary server rendered HTML that behaves exactly as it has for the whole rest of this guide.

Two supported shapes for building one.

Shape one: a JS or front end framework mount point. The server renders the page as usual, and somewhere in that HTML it also renders a data payload, commonly as JSON inside a block, or as a attribute on the element that will host the component. Client side JavaScript then finds that element, reads the payload, and mounts whatever interactive component owns that region from that point forward. The critical discipline here is treating that payload the same way you'd treat any API response you version and document: a named, stable shape, not "whatever properties happened to be on the server object that render." If the server side model backing that payload changes shape, the island's JavaScript breaks in exactly the way a client calling a versioned API would break if the API silently changed its response shape, which is the correct mental model to hold, because that is functionally what's happening. The server is not "sharing an object" with the client; it is publishing a data contract once, at render time, and the client is reading it.

Shape two: a Razor component embedded via the Blazor Server model. This lets you write the island's markup and logic in Razor component syntax ( files) instead of JavaScript, running server side, with the interactive updates streamed to the browser over a persistent connection rather than reloaded HTTP requests. Embedding one into an existing MVC or Razor Pages app follows a documented, specific path, not a guess: an Imports.razor file for the component scoped imports; registered alongside your existing Razor Pages or MVC services; mapped alongside your existing MapRazorPages / MapControllerRoute; and, inside the markup where the island should appear, the Component Tag Helper, using the RenderMode enum from Microsoft.AspNetCore.Mvc.Rendering. If you want the interactive parts of the page shell itself (things like updates a component wants to push) you also add and a tag in Layout.cshtml. And if you want components to be independently routable rather than only embedded inside existing pages, goes last, at the lowest routing priority, so it only catches what nothing else claimed. One.NET 10 convenience worth knowing: once a project contains at least one file, the Blazor client script is served automatically as a fingerprinted, compressed static web asset, you don't hand add a tag for it, and you can force that behavior on with in the project file if a project needs the asset without otherwise tripping the auto detection.

The documented limits, know these before you commit.

Razor components embedded this way are not a free, unconstrained upgrade to your whole page. Microsoft documents real limits, and they are exactly the kind of thing that's expensive to discover after you've built around the assumption that they don't apply:
Components cannot be dynamically rendered after app start the way you might dynamically swap a partial, the set of component types the host knows about is fixed when the app starts.
Components cannot use view/page specific features such as partial views or sections, the composition tools from L05 that you'd reach for inside an ordinary file simply aren't available inside a file's own markup.
Rendering server components from a static HTML page (one with no server rendering pipeline behind it at all) is unsupported.

That last constraint list is very often the deciding factor between the two island shapes for a real page. A page that leans heavily on your existing layout, sections, and partials, the composition machinery from L05, is fighting the grain if you also try to make part of it a Razor component, because the component can't use that machinery once you're inside its boundary. A JS framework mount point has no such restriction; it doesn't know or care that Razor sections exist, because it isn't Razor. So a page built heavily around L05's tools tends to point you toward the JS island shape for its interactive region, while a smaller, more self contained interactive widget, one that doesn't need to reach back into the surrounding page's sections and partials, is a more natural fit for a Razor component.

One more thing worth saying plainly because it's tempting to guess: whether the newer / RenderMode.InteractiveServer / InteractiveWebAssembly / InteractiveAuto modes work inside a file in a project that is not a full Blazor Web App is not something this lesson will assert either way. The documented.NET 10 integration path for embedding components into an existing MVC or Razor Pages app is the Component Tag Helper plus MapBlazorHub, described above. If your project needs to know whether the newer render mode attributes work in that same context, that's worth a small prototype in your own solution rather than trusting a blog post or a training data guess, this is exactly the kind of narrow, version sensitive claim that's cheap to verify and expensive to get wrong.

The workflow (copy this).
Before writing any view model, ask what this specific view needs, not what the entity has. List the fields the markup will actually render, including anything computed (formatted currency, a derived boolean, a combined "full address" string) that doesn't exist on any single entity as is.
Decide whether one entity is enough or whether the view spans several. If the page's data comes from more than one entity, or needs formatting/combination logic, build a dedicated view model class. If the page is a straightforward, read only reflection of one entity with no formatting decisions, using the entity directly (or a thin read only projection of it) is a legitimate, honest choice, don't add a class for its own sake.
Write the mapping in one place, a constructor, a static factory method, or a small mapping method, not scattered as code blocks inside the file. Anything that deserves a unit test (a formatting rule, a status to label mapping, a combined field) belongs in C you can call without rendering a page.
Say the word "ViewModel" carefully. If you or a teammate reaches for MVVM vocabulary, ObservableObject, a command, "the ViewModel needs to notify the view", stop and ask whether you're actually inside a client side.NET UI project (WPF/WinUI/MAUI/Uno) or inside a server rendered page. In the latter, that vocabulary doesn't apply; the class is a DTO, not a stateful, observed object.
When a page needs real interactivity, name the boundary before you build it. Decide explicitly which region of the page becomes an island, not "the whole page goes reactive," a specific, bounded piece of it, and write down what data crosses into it.
Choose the island's shape based on what the page already leans on. If the page is built heavily around layouts, sections, and partials from L05, and the interactive region needs to reach into that structure, a JS mount point avoids fighting the documented Razor component limits. If the interactive region is self contained and you'd rather write it in C /Razor syntax than JavaScript, a Blazor Server, embedded component is the documented path, Imports.razor, AddServerSideBlazor, MapBlazorHub, the Component Tag Helper.
Publish the data contract like an API, not like an implementation detail. Whether it's a JSON payload for a JS mount point or the parameters passed into a Razor component, name and shape it deliberately, and treat a later change to that shape as a breaking change to communicate, not a routine refactor.
Write down which shape you'd ship, and why, in a sentence or two, this is the artifact for this lesson, and it's also the muscle L10 builds on when the same judgment call has to be made across a whole application rather than one page.

Produce the artifact.

Pick a genuinely awkward page, real, from something you're working on, or a plausible one if you're studying ahead. It should be awkward on purpose: its data should span at least two or three entities, and it should require at least one formatting or combination decision (a computed label, a merged address, a total derived from several line items).
Design the view model. Write out its properties. For each one, answer "why not just pass the entity and let the markup figure this out?", if you can't answer that for a property, cut the property or reconsider whether it belongs on this view model at all.
Write the mapping. A constructor or factory method that builds the view model from the underlying entity or entities. This is the piece you should be able to unit test with plain objects and no database, no HTTP request, and no rendered page.
Add one interactive island to that same page. Pick something genuinely interactive, not "add a button," but something that needs to update without a full page reload. Mount a JS component against a JSON payload rendered into the page (either a block or a attribute), and separately, as a comparison exercise, sketch what embedding the same interactive region as a Razor component would require (the Imports.razor, the service registration, the Component Tag Helper call).
Write down which one you'd actually ship, and the specific reason, citing the documented limits (no dynamic post startup rendering, no partials/sections inside a component, no server components on a static page) or the shape of the surrounding page (how much it leans on L05's composition tools) as your evidence, not a general preference for one technology over another.

Pitfalls.
Calling a server rendered DTO a "ViewModel" and then importing MVVM's other furniture along with the name. ObservableObject, INotifyPropertyChanged, RelayCommand, none of it does anything meaningful in a class that's built once per request and discarded. If you catch yourself reaching for those types outside a client side.NET UI project, stop and ask what problem you actually think you're solving; it's very likely a problem that a stateless request/response cycle doesn't have.
Passing the raw entity to the view "for now" and never circling back. The overposting problem from L03 was one half of this; the other half is a view quietly rendering a field nobody meant to show (an internal note, an audit column, a raw enum integer where a human readable label belongs) because nobody built the translation layer that would have caught it.
Scattering the view model's mapping logic into blocks inside the file instead of a dedicated, testable method. It works, but it means the only way to verify a formatting rule is correct is to render the page and eyeball it, no unit test can reach code that lives inside markup.
Building a view model class for a page that didn't need one. A single entity, read only, no formatting page gains nothing from an extra mapping class except an extra file to keep in sync. The judgment call cuts both ways, the failure mode isn't only "too casual," it's also "reflexively adding ceremony a simple page didn't ask for."
Treating an island's data payload as "whatever the server object happens to have" instead of a stable, named contract. If the underlying server side model changes shape and the island's JavaScript (or the Razor component's expected parameters) wasn't updated deliberately alongside it, the failure shows up silently in the browser, not as a build error, because nothing in a JSON payload or a attribute is checked by the compiler.
Reaching for a Razor component on a page that's built heavily around layouts, sections, and partials, then discovering mid build that the component can't use any of them. That limit is documented, not a bug you hit by bad luck, check it before you commit to the shape, not after.
Assuming newer attributes work inside a file in a non Blazor Web App project because they work elsewhere in Blazor. That specific claim isn't documented for this integration path; if it matters, prototype it rather than assume it.

Terms used.
View model (in this rung's sense), a plain C class shaped for exactly one view's rendering needs: the fields it needs, already formatted, drawn from one or more entities. Not a base class or interface requirement, just a deliberate class you write.
MVVM (Model View ViewModel), a client side.NET UI pattern built on INotifyPropertyChanged, two way data binding, and command objects, used to keep a long lived view and a long lived ViewModel object continuously synchronized. Lives in WPF, WinUI.NET MAUI, and Uno; does not apply to server rendered ASP.NET Core.
INotifyPropertyChanged, the interface an MVVM ViewModel implements to announce that one of its properties changed, so a bound view can react. Part of the client side machine described above.
CommunityToolkit.Mvvm, Microsoft's library implementing the MVVM machine (current stable 8.4.2 as of this writing), UI framework agnostic within client side.NET, source generator based, providing ObservableObject and command types like RelayCommand / AsyncRelayCommand.
Island, a deliberately bounded, interactive region of an otherwise server rendered page, given an explicit data contract, surrounded by ordinary once rendered HTML.
Component Tag Helper, the markup used to embed a Razor component into an existing page under the Blazor Server integration model.
RenderMode (Microsoft.AspNetCore.Mvc.Rendering), the enum supplying values such as ServerPrerendered for the Component Tag Helper's attribute in this integration path.
HeadOutlet, a special component you can embed with the Component Tag Helper to let embedded Razor components push updates (like a page title) into the surrounding page's.
Data contract (for an island), the named, stable shape of the payload crossing from server rendered page into an island's client side code, treated with the same versioning discipline as an API response rather than as an incidental object shape.

Going deeper.
The overposting problem this rung's "translation layer" argument mirrors from the input side is covered in./L03 model binding and the form round trip.md.
The composition primitives, layouts, sections, partials, view components, tag helpers, that a page's existing structure may or may not accommodate a Razor component are covered in./L05 layouts partials view components tag helpers.md.
The judgment call between Razor Pages, MVC, islands, and a separate SPA for a whole application, not just one page, is the subject of the next rung./L10 architecture testing and evolution.md.
The security posture around forms and antiforgery, which any island making its own HTTP requests back to the server still has to honor, is covered in./L08 antiforgery and auth integration.md./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints if you want to sanity check your grasp of this rung against the rest of the ladder.


Part 14. Architecture Testing And Evolution.

Judgment: Architecture, Testing Strategy, and Evolution.
Choose per surface between Pages, MVC, islands and SPAs and write the rationale down; build a layered test strategy on plain class unit tests plus WebApplicationFactory; and hold a deliberate posture toward ASPDEPR obsoletions and platform change.

Tier: Master
Lesson handle: L10 architecture testing and evolution

Intuition.

Picture a general contractor who has spent nine lessons, nine years, in the metaphor, learning every trade on the job site personally. They can frame a wall, run the wiring, hang drywall, pull a permit. That's rungs 1 through 9: the craft. This rung is the day they stop being the best framer on site and become the person who decides which crew builds which room, writes that decision on the blueprint so the next contractor doesn't have to re derive it, and signs off on an inspection plan that catches problems before the drywall goes up and hides them.

Nobody hands a general contractor a rulebook that says "always use 2x4s here, always use copper there." Some of those calls are genuinely technical, code violations have right answers. But most of the calls on a real job are organizational: which subcontractor is available, which trade the client's maintenance staff already knows, what pattern this building reuses from the last one. A good contractor doesn't relitigate those every morning. They decide once, write it in the project book, and the crew reads the book instead of guessing.

That's the whole shape of this lesson. Razor Pages vs. MVC vs. an island vs. a separate SPA is, again and again, an organizational call with no benchmark backed right answer, so the skill is not knowing a secret tiebreaker, it's writing the decision down so it's boring and repeatable. Testing strategy is the inspection plan: two cheap layers, applied consistently, that catch the two different classes of thing that go wrong. And the evolution posture is what the contractor does when the county updates the building code mid project, not panic, not ignore it, but a known procedure for absorbing the change on your own schedule.

The uncomfortable part of being the person who writes the blueprint is that you also have to know where your knowledge ends. A contractor who guesses at a code requirement instead of looking it up is more dangerous than one who says "I need to check on that." The last section of this lesson is about that discipline specifically: naming what you should not claim, because in an "expert" rung the wrong kind of confidence is the actual failure mode, not ignorance.

What's actually happening.

The architecture call is organizational, not technical, say that plainly and mean it. By rung 6 you already know the facts: Razor Pages and MVC ship in the same framework, are both fully supported, sit on identical model binding, validation, tag helper, filter, and action result machinery, and can be mixed in one application. Performance is effectively identical, that phrase, not a number, is the defensible claim, because quoting a specific benchmark figure is inventing a fact this guide has deliberately avoided at every rung. Given all of that, "which one do we use for this feature" cannot be answered by a capability gap, because there isn't one. It has to be answered by something else: team shape, code locality, and consistency with what the rest of the codebase already does.

Microsoft's own framing splits cleanly along one axis, is the logic for this URL naturally the property of one view, or does one controller naturally own several views? A page focused CRUD flow (view a record, edit a record, confirm a delete) usually wants the handler and the markup that uses it living in the same folder, next to each other, which is exactly what a Razor Page is. A feature where one concept has many views sharing cross cutting logic, or where you need controller based JSON endpoints sitting next to your HTML views, leans MVC, because a controller and its filter pipeline are built for exactly that shape. Neither of those is a technical constraint you're discovering; they're a fit you're recognizing.

The organizational discipline is writing the fit down before the first feature gets built on the wrong door, because the expensive version of this decision is discovering three sprints in that half your team defaulted to Pages and half defaulted to MVC for the same kind of feature, with no one able to say why. A decision record with two or three sentences per surface type ("list and detail CRUD becomes Razor Pages, Pages/ Feature /", "anything with a JSON API sibling becomes MVC, Controllers/ Feature ") turns a debate that could happen in every code review into something a new team member reads once.

Where islands and SPAs enter the same decision. Rung 9 taught you to add an island, a JS mount point or a Razor component, only with a stated data contract, never as a creeping rewrite. This rung asks you to fold that into the same written decision as Pages vs MVC, because it's the same kind of call at a different threshold. The question isn't "is this page complex" in some vague sense; it's a sequence of concrete questions, and writing the sequence down is what keeps the decision from being re litigated by whoever's mood is worst that day:

The honest failure case in that diagram is the bottom branch. An "island" that keeps needing one more piece of shared state, one more cross cutting concern with the rest of the page, is a signal, not a bug to fix by adding more plumbing, but evidence that the surface has actually outgrown server rendering and belongs to a genuinely separate client application talking to an API. Recognizing that early is cheaper than discovering it after six islands have quietly grown their own shadow state management layer.

Organizing a large tree. As a folder grows past a handful of features, the same convention over configuration instinct that gave you file system routing for free in rung 2 needs deliberate reinforcement, or it degrades into an unstructured pile. Areas, introduced in rung 6 as a route value target, are the built in tool for partitioning a large app into self contained sections, each with its own Pages/Views subtree, shared conventions ( ViewImports.cshtml, ViewStart.cshtml) applying per area rather than globally. The organizational habit worth adopting: decide the folder boundary once, at the area or feature level, matching however the team already talks about the product ("Billing," "Admin," "Storefront"), and keep individual pages inside that boundary rather than letting flat sprawl at the root become the norm. This is the same "write it down once" instinct as the Pages vs MVC call, just applied to physical layout instead of framework choice.

The test strategy has exactly two cheap layers, and the cheapness is the point. The first layer costs nothing extra to reach, because you already have it: a PageModel or a controller is a plain C class. Nothing about it requires a running server, a database, or an HTTP pipeline to exercise. You construct it directly, hand its constructor whatever fakes or mocks its dependencies need, call a handler method like OnPostAsync or an action method directly, and assert on the IActionResult (or IActionResult shaped Razor Pages result) it returns, did it return Page, a with the right target, a NotFoundResult? This is ordinary unit testing; nothing about Razor Pages or MVC makes it special, which is itself worth internalizing, because it means the bulk of your business logic coverage is exactly as cheap and as fast as unit testing anything else in.NET.

The second layer is where the framework actually gets exercised: Microsoft.AspNetCore.Mvc.Testing and its boot the real application, in memory, with the real pipeline, real routing, real filters, real model binding, real antiforgery, real dependency injection. This is what catches the class of bug a unit test structurally cannot see: a route that doesn't actually match the URL you think it does, a filter that runs in the wrong order, a piece of middleware that's missing from the pipeline, an antiforgery check that a hand constructed test client forgot to satisfy. needs a type to boot, conventionally Program, and under the top level statements Program.cs shape that's the default in modern templates, that type isn't public by default, so it needs one line. The common consumption shape is, which shares one in memory server instance across every test in a class rather than paying the boot cost per test.

Microsoft's own documentation makes an observation worth repeating because it's the same "shared substrate" theme running through this entire guide: there is virtually no configuration difference between testing a Razor Pages app and an MVC app with WebApplicationFactory. The factory boots the app; it doesn't care which front door your endpoints use.

Testing through antiforgery, deliberately, not by disabling it. The characteristic first failure anyone hits writing an integration test that posts a form is a 400, because the test client, unlike a browser, doesn't automatically read the hidden RequestVerificationToken field out of the page it just fetched and carry it forward on the next POST. There are two ways to make that 400 go away, and only one of them is a good idea. The bad one is disabling antiforgery for the test environment, or stripping / behind a test only flag, which means your test suite is no longer testing the thing that actually runs in production, and a real CSRF regression could ship straight through green tests. The good one, and the one worth treating as a template for the whole class of "the framework protects me and my test needs to cooperate with that protection" problems: GET the page first with the real client, parse the returned HTML for the hidden field value, then include that value in the form data of the following POST. It's a few more lines than skipping the check, and those few lines are exactly what proves your understanding of rung 8 rather than routing around it. A team's willingness to write that extra step, instead of reaching for a bypass, is a decent proxy for whether they actually understood why the antiforgery layer exists in the first place.

The evolution posture: a known procedure, not a scramble. Software doesn't stop moving once you ship it, and a platform on an LTS cadence has a predictable rhythm of things becoming obsolete before they're removed.NET 10 is LTS through November 14, 2028.NET 9 and.NET 8 both reach end of support on November 10, 2026, which means any app still targeting one of those has a forcing function coming, not a someday. The obsoletions you already met earlier in this guide are the concrete cases to keep a running list of:

The posture that matters more than memorizing that table: no removal version has been announced for any of these as of this guide. The documentation says "a future release." Treating "a future release" as ".NET 12" or any other specific number is inventing a fact, don't do it, and notice when someone else does it in a design doc you're reviewing. What you can plan around concretely is TreatWarningsAsErrors. A project with that flag set will fail its build the moment an ASPDEPR warning appears, which is a feature, not an accident, it forces the obsoletion into a ticket instead of a slowly accumulating pile of warnings nobody reads. The mature response to that failed build is not to suppress the warning code and move on; it's to treat it as a scheduled migration task with a known target (the "move" column above) and land it deliberately.

Two smaller platform change items worth keeping on the same watchlist, both mentioned earlier in this guide and both representative of the kind of thing to track rather than a complete list: MapStaticAssets is now the template default for static assets, adding build time compression and content hash fingerprinting, but UseStaticFiles remains required, not obsolete, for anything not known at build time (disk served files outside the build, embedded resources). And the PipeReader based JSON deserialization change means any custom JsonConverter in the codebase should be audited for Utf8JsonReader.HasValueSequence handling before an upgrade, because that's exactly the kind of thing that passes every existing test and then breaks silently on payloads that happen to straddle a buffer boundary in production.

Knowing what you cannot claim is itself part of the skill, and it belongs at this rung specifically. Every earlier rung in this guide has modeled the discipline of saying "effectively identical" instead of quoting a benchmark, or "a future release" instead of naming a version, and at the rung where you're the one writing decision records other people will trust, that discipline stops being a nice habit and becomes the actual deliverable. Concretely: Razor Pages and MVC are not legacy, are not deprecated, are not in some maintenance only holding pattern, and are not superseded by Blazor, nothing in the framework's own documentation supports any of those claims, and a design doc that asserts one is wrong regardless of how confidently it's written. Don't describe.NET 11 behavior, including anything you might have heard about automatic CSRF middleware, as available in an app targeting.NET 10; it hasn't shipped, and "coming soon" behavior is not a foundation to design against. Don't quote a specific jQuery version as what a fresh template ships, and don't quote a specific Pages vs MVC performance number in either direction, both are the kind of detail that drifts between template versions and between benchmarking methodologies, and citing a stale or cherry picked number is worse than saying "I'd want to check that before it goes in a doc actually making a decision." An architect, or, in a smaller team, whoever is filling that role for the moment, who marks the edge of their own knowledge clearly is measurably more useful than one who fills every gap in with confident sounding invention, because the first kind of gap gets caught and fixed and the second kind gets shipped.

The workflow (copy this).
For each surface (feature area, or a representative sample if the codebase is large), write one line answering: does this URL's logic belong to one view, or does one controller own several views plus a JSON sibling? That answer is Pages or MVC, write it down, don't relitigate it per pull request.
For any surface that needs client interactivity beyond a form submit, apply the island decision from rung 9: can the interactive region be scoped with a stated, versioned data contract? If yes, that's an island (JS mount point or Razor component) and the contract goes in the decision record too. If the scope keeps growing, that's the signal this surface actually wants a separate SPA, name that explicitly rather than letting the island quietly absorb more and more shared state.
Decide the folder/area boundary once, matching how the team already talks about the product, and keep ViewImports.cshtml/ ViewStart.cshtml conventions scoped to that boundary rather than letting the root sprawl flat.
Write the decision record: which surfaces are Pages, which are MVC, where islands are permitted and what contract each must publish, in two pages or fewer.
Build the unit test layer first: for each PageModel/controller with real logic, construct it directly with fakes, call the handler/action, assert on the returned result type and its arguments (redirect target, view name, error state).
Add if the entry point uses top level statements and isn't already reachable, then set up for the integration layer.
Write at least one integration test that GETs a form page, extracts the antiforgery token from the response HTML, and POSTs the form back with that token included, proving the test suite exercises the real protection instead of bypassing it.
Write down the team's ASPDEPR posture: what happens when TreatWarningsAsErrors starts failing on a new obsoletion code, who triages it, where it gets ticketed, what the target migration is (referencing the known codes and their documented replacements, never a guessed removal version).
Read the decision record and the test plan back and strike anything that names a specific benchmark number, a specific unreleased version behavior, or a specific removal version for an ASPDEPR code, replace each with the honest "effectively identical" / "not yet announced" phrasing.

Produce the artifact.

Write a two page decision record for a real (or realistic) codebase, covering:
Surface map. A short table or list: each major feature area, whether it's Razor Pages or MVC, and one sentence of why tied to the one view vs many views plus API question, not "MVC is more powerful" or any other capability claim, since that claim isn't true.
Island policy. Where islands are currently permitted, what data contract each one publishes (shape of the JSON payload, or the Razor component's parameters), and what would trigger promoting a surface to a full separate SPA instead of another island.
Folder/area boundaries. How (and / if MVC is in play) is partitioned, and where shared ViewImports.cshtml/ ViewStart.cshtml conventions live.
Test pyramid. What lives at the unit layer (list a few representative PageModel/controller classes and what's faked), what lives at the WebApplicationFactory integration layer, and which specific flow gets the antiforgery token through integration test.
Upgrade posture. What the team does the day a TreatWarningsAsErrors build fails on a new ASPDEPR code, who owns triage, where it's ticketed, and the current known codes with their documented replacements (not a guessed removal version).

Then implement enough of the test layer to prove the strategy is executable: at minimum, one unit test against a PageModel or controller action asserting on its returned result, and one integration test using that successfully posts a form carrying a valid antiforgery token extracted from a prior GET. A decision record that hasn't been proven executable against real code is a design document; running tests are what make it an actual strategy.

Pitfalls.
Treating the Pages vs MVC choice as a technical question and searching for a performance or capability tiebreaker that doesn't exist. Both share the same substrate and are, per Microsoft's own framing, effectively identical in performance. A design doc that justifies the choice with a benchmark number or a claimed capability gap is building on a false premise, the honest justification is code organization and team convention, and that's a perfectly sufficient reason on its own.
Letting an island quietly grow into an unscoped rewrite instead of naming the moment it outgrows the pattern. The whole point of an island is a bounded region with a stated contract. If every sprint adds "just one more" piece of shared state between the island and the rest of the page, that's not scope creep to patch, it's evidence the surface belongs to a genuinely separate client application, and the earlier that's said out loud, the cheaper the eventual migration.
Disabling antiforgery validation to make integration tests pass instead of testing through it. This is the single most common shortcut in this rung's test layer, and it silently deletes coverage of the exact protection rung 8 spent an entire lesson on. Extracting the real token from a real GET response and posting it back costs a handful of extra lines and keeps the test suite honest.
Skipping and being confused why won't compile. Under top level statements, the generated Program class isn't public by default, and needs a reachable type to boot against. This is a one line fix, but it's a confusing error message if you don't know to look for it.
Treating unit layer coverage of a PageModel/controller as sufficient on its own and skipping the integration layer entirely. A unit test that constructs the class directly and calls a handler method proves the logic is right; it cannot catch a route that doesn't actually match, a filter running out of order, or a piece of middleware missing from the real pipeline. Those are exactly the bugs that show up in production despite a green unit test suite, because nothing in a unit test ever asked the real router a question.
Suppressing an ASPDEPR warning instead of scheduling the migration it's pointing at. TreatWarningsAsErrors failing on a new obsoletion code is the platform doing you a favor, a clear, dated signal with a known replacement. Turning the warning off (or excluding the code) converts a scheduled, low stress migration into a surprise the day the underlying API is actually removed, on someone else's timeline instead of yours.
Inventing a version number, a benchmark figure, or an unreleased feature's behavior because a decision record "should sound authoritative." This is the failure mode this entire rung exists to prevent. A stated "I don't know, and here's how to find out" is more trustworthy, and more useful to the next person who reads the doc, than a specific sounding number that turns out to have been guessed.

Terms used.
Decision record, a short, written document capturing an organizational choice (which surface uses Pages vs. MVC, where islands are permitted) and its rationale, so the choice is made once and applied consistently rather than re argued per feature or per code review., the Microsoft.AspNetCore.Mvc.Testing type that boots a real ASP.NET Core application in memory for integration testing, with the real routing, filter, model binding, antiforgery, and DI pipeline intact., the one line addition needed to make the top level statements entry point a reachable type, required for to compile and boot against it., the common xUnit pattern for sharing one in memory WebApplicationFactory instance across every test in a test class, avoiding the cost of booting the app per test.
ASPDEPR codes, the family of compiler warning codes ASP.NET Core emits for obsoleted APIs (ASPDEPR003 for Razor runtime compilation, ASPDEPR004 for the WebHostBuilder/Startup.cs hosting shape, ASPDEPR002 for WithOpenApi), each pointing at a documented replacement with no announced removal version as of this guide.
TreatWarningsAsErrors, an MSBuild setting that promotes compiler warnings, including ASPDEPR obsoletion warnings, to build failures, the mechanism that forces an obsoletion into a scheduled ticket instead of an ignorable warning.
Island (recap from L09), a bounded, interactive client side region with an explicit, versioned data contract, embedded deliberately into an otherwise server rendered page; this rung's addition is the discipline of naming the point at which an island has outgrown its bound and should become a separate SPA instead.

Going deeper.
The Pages vs MVC substrate this rung's architecture call rests on, model binding, validation, filters, action results, is covered across./L03 model binding and the form round trip.md./L04 validation modelstate and dataannotations.md, and./L06 mvc controllers actions views and filters.md.
The antiforgery mechanics this rung's integration test exercises, the hidden field, the three validation filters, and why a hand rolled POST 400s without a token, are the whole subject of./L08 antiforgery and auth integration.md.
The island and Razor component embedding decision this rung folds into the architecture call is covered in depth in./L09 viewmodels mvvm and client islands.md.
A fuller treatment of test pyramids and where WebApplicationFactory sits inside one lives in./integration e2e testing/ index.md and./testing strategy/ index.md./concepts.md and./rubric.md hold this guide's shared terminology and self assessment checkpoints, this is the last rung, so the rubric is the natural place to check your grasp of the whole ladder at once.


Part 15. Debug.

Razor Pages & MVC: Debugging at Staff Level.
How server rendered ASP.NET Core breaks, a failure taxonomy organized around where in the request becomes render pipeline the fault sits, the triage order, the bisection moves that localize a fault fast, the genuinely hard bugs, the false trails, and when to stop root causing and stabilize.

Server rendered debugging has a distinctive shape that trips up people coming from SPA work. There is no client store to inspect, no component tree to diff, no "just look at React DevTools." There is exactly one HTML string, produced once, by a pipeline with a fixed number of stations, routing, model binding, validation, filters, the view engine, and then the server forgets everything. That's a gift and a trap at once. The gift: the search space is a straight line, not a graph, so you can walk it station by station. The trap: because the server forgets, most of the interesting bugs are about a value that should have crossed a boundary and silently didn't, a form field that didn't bind, a message that didn't survive a redirect, a token that didn't get echoed back. Nothing throws. The page just renders slightly wrong, and you're left staring at HTML wondering which of five invisible stations ate your data.

This page is the playbook for finding that station fast.

How this layer fails.

Almost every bug in this framework belongs to one of a small number of families, and each family has a distinct feel once you've seen it a few times. Naming the family before you open a file cuts the search space before you've read a line of code.
The silent non bind. A form posts, the handler runs, nothing throws, and a property is just null or or an empty list. Model binding is convention driven, it matches HTML name attributes to C property paths, and a convention violated produces no error, only a mismatch. See model binding.
The wrong verb bind. A value that should have bound didn't, because the property relies on and the request was a GET, which the framework deliberately does not bind by default, as an overposting mitigation. The fix  is one flag away, but until you know the default exists, this looks like a broken binder.
The route that resolves to the wrong file, or no file. File system routing in Razor Pages, and view discovery by convention in MVC, both walk a folder hierarchy looking for a best match. A page moved into a subfolder, a partial with a name collision one level up, or an area routed without its area route value, all produce a 404 or, worse, a different view than the one you meant, with no error at all.
The antiforgery 400. A form posted via fetch or a hand rolled AJAX call gets a flat 400 with no obvious cause, because FormTagHelper silently injects the antiforgery hidden field into every rendered and your JavaScript built request never carried it. See antiforgery.
The state that didn't survive the hop. TempData disappearing when it "should" be there, usually one of three causes: it was already read once and nobody called Keep; the payload was too large for the cookie ceiling; or the app is on the session backed provider and the session cookie was never marked essential, so a consent decline killed it. See PRG and TempData.
The validation that disagrees with itself. Client side validation says a form is fine; the server rejects it, or the reverse. Usually a rule that only runs client side, a non nullable reference type property that's implicitly server side but not client side, or a dynamically injected form whose attributes were never parsed by jQuery Unobtrusive Validation. See validation.
The composition fragment that can't see what it needs. A partial rendered with the wrong (or no) model because partials don't fetch their own data, they only render what's handed to them. A view component that silently renders empty because its injected dependency returned nothing and nobody checked. See composition.
The filter that ran on the wrong thing, or didn't run at all. A global that blocks every GET. A page filter that doesn't fire because the convention that should have applied it targets a folder the page isn't actually in. Cross cutting logic that lives in a filter is invisible at the call site, which is exactly what makes its absence or misfire hard to spot by reading the action.
The double life of Pages and Controllers in one app. A route that could be satisfied by either a Razor Page or a controller action, with one shadowing the other depending on registration order or route specificity, usually surfacing as "I changed the controller and nothing happened" when a page was actually answering the request.
The island contract break. A JS mounted component or an embedded Razor component whose data contract silently drifted from what the server actually renders into the page, a JSON payload shape that changed, a attribute that got renamed on one side only. Nothing in the C build catches this, because the contract crosses a language boundary with no shared compiler.

The triage sequence.

The first ten minutes have an order, and the order exists because each step eliminates a whole family above for close to zero cost.

First: read the actual HTTP round trip, not the rendered page. Open the network tab and look at the real request, method, URL, form body or headers, and the real response, status code, and if it's an error, the actual response body. A 400 versus a 200 with wrong content versus a 404 are three completely different families (antiforgery/model state, silent non bind, and routing, respectively), and you can tell which one you're in before reading a single line of server code. This step alone rules out two thirds of the taxonomy above.

Second: confirm which file actually handled the request. For Razor Pages, that means confirming which file matched the route (and that it actually starts with, see below). For MVC, confirm which controller and action matched, and which view was selected. This sounds trivial until you've spent twenty minutes editing a handler that was never being invoked, because a page one folder over with a more specific route template was answering first. Add a throwaway log line or a breakpoint at the very top of the suspected handler and confirm it fires before debugging anything inside it.

Third: read the model, not the markup. Once you know the right handler ran, inspect what it actually received, the bound parameters or values, ModelState.IsValid and its error dictionary, TempData's contents. This is the server rendered equivalent of "read the state before the pixels": if the model going into the view is already wrong, the bug is upstream (binding, validation, TempData) and the Razor markup is a faithful, boring mirror of a bad input. If the model is right and the rendered HTML is still wrong, the bug is in the view itself, a Razor conditional, a tag helper, a partial that isn't receiving what you think it is.

Fourth, only if the failure crosses a redirect: trace the two requests, not one. PRG bugs are two request bugs by definition, the POST and the GET that follows it, and looking at only the POST's response (a 302, uninformative on its own) or only the GET's rendered HTML (which doesn't tell you what didn't survive the hop) each show half the picture. Read both: what TempData held right before the redirect was sent, and what TempData held right when the GET handler ran.

The through line: HTTP level facts before code, code path identity before code behavior, model before markup, both sides of a redirect before either alone. Each step is chosen because it's the cheapest way to eliminate the largest remaining branch.

Localizing the fault.

The search space here is genuinely small and linear, request becomes routing becomes binding becomes validation becomes filters becomes handler body becomes view becomes response, which makes bisection unusually effective. Cut wherever is cheapest for the symptom in front of you.
Bisect on pipeline stage with a raw request. Strip the problem down to curl/Postman with a hand built body and no antiforgery token, no JavaScript, no browser quirks. If the server side behavior reproduces identically, the bug lives entirely server side (routing, binding, validation, view) and you can stop suspecting the client. If it doesn't reproduce, the difference between your raw request and the browser's request, a header, a hidden field, a cookie, is the bug, and you've just localized it to "something the browser was adding that you weren't."
Bisect a non bind with the rendered name attribute. For a property that came back null, view source the rendered form and read the actual attribute the browser is about to submit. Compare it character for character against the C property path. Model binding matches by name, not by intent, Address.City binding to a property path that's actually Address.CityName fails with zero fanfare. This one comparison resolves the majority of silent non binds without touching a debugger.
Bisect routing with the endpoint, not the URL. If a request seems to reach the "wrong" code, don't guess from the URL, ask the framework what it thinks matched (log or break at the top of every candidate handler, or inspect route diagnostics if available). File system routing and attribute routing can both produce a match you didn't expect, and the fix is always upstream of the handler body, which is why editing the handler body first wastes the most time here.
Bisect ModelState from the validation failure backward. If a POST bounces back with no visible reason, don't scan every property by eye, enumerate ModelState and read which key(s) hold errors, including keys for properties the view doesn't currently render an error for. A validation failure on a field the user can't see is the single most common invisible blocker, exactly as it is in client side form frameworks, the difference here is you're reading a server dictionary instead of a client store.
Bisect a TempData disappearance with the encrypted cookie itself. For "the flash message is gone," check whether the TempData cookie was present in the POST's response headers at all. Present in the response but absent or unreadable in the next request's cookie jar becomes a client side cookie problem (SameSite, secure flag over http, or a consent banner blocking non essential cookies if you're on the session provider). Never present in the response in the first place becomes the write never happened, or the payload silently exceeded the size ceiling before it ever left the server.
Bisect the render itself by shrinking the view. For "the page renders wrong" once you know the model is correct, comment out sections, partials, and view components one at a time (or render the raw model with style inspection in a scratch view) until the wrong output disappears. Composition bugs, a partial getting a stale model, a view component's own DI query failing, hide well inside nested Razor, and shrinking the view is faster than reading it top to bottom.

The genuinely hard bugs.

The property that's null for a reason nobody can see in the C file. A nested or collection bound property comes back empty, and every line of the handler and the model class looks correct. The bug is never in the C, it's in the rendered name attribute the tag helper generated, which encodes the exact binding path the framework will look for (, Address.City). A refactor that renamed a property, a hand written name attribute that doesn't match 's convention, or a loop variable that isn't actually driving the index in the generated names, any of these break binding while leaving the Razor and the C both looking individually correct. Corner it by reading the actual rendered HTML, not the source, because the tag helper's output is the real contract, and it can diverge from what the "looks like it says" in ways that are easy to eyeball past.

The antiforgery failure that only happens from one client. Forms rendered by the framework "just work" because FormTagHelper injects the token automatically. The nightmare version of this bug is a second client, a mobile app, a different SPA, a background job replaying a captured request, that posts to the same endpoint without ever having rendered that form, and gets an unexplained 400 that the primary web UI never reproduces. It's hard because the fix that "obviously" works (disable the filter for that endpoint) reopens the CSRF hole for the browser facing path too. Corner it by identifying the actual configured header name and field name for the antiforgery token, and by asking whether that caller even should be trusted the same way a same origin browser form is, often the honest answer is that the non browser client needs a different auth mechanism entirely, not a workaround on this one.

The message that vanishes in production but never locally. TempData behaves identically on your machine and in production for a small string, until someone starts putting more into it, or until production sits behind a load balancer where the request that reads TempData doesn't land on the same instance that wrote it (if the deployment relies on server affinity that staging doesn't need, or a data protection key ring that isn't shared across instances, decryption of the cookie can fail invisibly). It's a nightmare because "restart and it comes back" is exactly the kind of transient looking symptom that gets waved off as a fluke, twice, before someone finally checks payload size and the data protection key configuration across instances.

The view that renders, but it's the wrong view, and both are plausible. In an app that mixes Razor Pages and MVC, or that has areas, two files can independently satisfy "the view for this request", a and a under different routing setups, or a partial name that exists both in the caller's folder and up the hierarchy in Shared. The rendered page looks entirely reasonable, it's real HTML from a real file in your project, which is exactly why nobody suspects it's the wrong real file. This is corner able only by explicitly asking the framework which file it selected (log it, or temporarily put an obvious marker string in each candidate) rather than trusting that "the page looks about right" means the right file rendered it.

The validation pass/fail that flips between client and server for one specific input. Everything matches for ordinary inputs; one particular value, often something involving culture sensitive parsing (decimals, dates), or a non nullable reference type property under, passes client side and fails server side, or the reverse. It's hard because the two validation paths ( attributes read by jQuery, and DataAnnotations evaluated server side) are two independent implementations of "the same" rule, written in two different languages, and they only need to disagree on one edge case to produce a form the user swears "definitely passed" that the server rejects with no explanation the user can see. Corner it by testing the exact failing value against each side in isolation, submit it with JavaScript disabled to see the server's unfiltered verdict, and separately trigger just the client validator on that value, which tells you which of the two independent rule sets is the one that's wrong (or non nullable by default) without guessing.

False trails.

Symptoms here reliably point people at the wrong cause.
"The page didn't update" looks like a caching problem but is very often the wrong handler or wrong view being selected, routing or view discovery picked a different file than you're editing. Confirm which file actually ran before touching cache headers or output caching.
"My data is null" looks like a broken database query but is overwhelmingly a model binding naming mismatch on the way in, the property was never populated by the form post in the first place, so there was never valid data to query with. Check the rendered name attributes before you check the query.
"Validation isn't working" looks like a broken DataAnnotations attribute but is very often a dynamically injected form that was never handed to jQuery Unobtrusive Validation ( never called), or a rule that only ever ran client side and was assumed, wrongly, to also be enforced on the server. Disable JavaScript and resubmit; if the server rejects correctly, the rule is fine and the client wiring is what's actually broken.
"TempData isn't working" looks like a provider bug but is usually one of: it was already read once this request cycle without Keep, the payload silently exceeded the cookie size ceiling, or, if you're on the session provider, the session cookie isn't marked essential and a consent decline killed it. Check response headers for the actual before suspecting the API.
"The form submission is a 400 with no message" looks like a server bug in the handler but is almost always the antiforgery filter rejecting the request before the handler ever runs, which is exactly why adding logging inside the handler shows nothing: the handler was never reached. Check the response body and status first; a bare 400 that never touches your breakpoints is the antiforgery filter, not your code.
"Two pages don't share state" looks like a session configuration problem but is very often a state placement mistake, something that should have been a route/query value (shareable, bookmarkable) got put in TempData or session (single hop or single browser) instead, so of course it doesn't survive a shared link or a second tab. The fix is moving the value, not reconfiguring the store.
"The filter isn't running" looks like a registration bug but is often a convention (folder based page filter, area scoped route constraint) that simply doesn't apply to the specific file you're testing against, because the file lives one folder outside the convention's actual scope. Confirm the convention's real boundary before assuming the filter pipeline itself is broken.

When to stop debugging.

Root causing is a luxury a live app doesn't always afford, and the calibration here is the same one that applies everywhere else: know when the priority shifts from understanding to stopping the damage.

Mitigate first when the fault is a security control failing open. A missing or misconfigured antiforgery check, an authorization gap surfaced through a page or controller that forgot its, or a TempData/session leak that's exposing one user's data to another, these are actively wrong on every request while you investigate. Disable the affected endpoint, or roll back to the last known good deployment, before you spend the next hour understanding why. A security control failing open costs you more per minute than a root cause costs you in delay.

Roll back first when the blast radius is wide and the culprit isn't obvious within the first few minutes. A deployment that broke form submissions app wide, or that's silently dropping TempData for a meaningful share of users, is better reverted to the last known good build and reproduced calmly in a non production environment than chased live. The five minutes a rollback costs you buys back a debuggable, low stakes environment, which is worth far more than the head start of debugging in prod.

Capture the actual request/response pair before you touch anything. Both of the mitigations above destroy the evidence you'd want later, a rollback erases the exact deployed state that produced the bug, and disabling an endpoint stops the failing requests you needed to study. Before you act, save the raw request (method, headers, body) and raw response for at least one failing case, and note the exact timestamp. Antiforgery header names, the literal contents of a bound wrong name attribute, and the presence or absence of a header are exactly the kind of details that are trivial to check live and close to impossible to reconstruct from memory after the fact.

Stop chasing an intermittent state loss bug purely by staring at code, and reproduce it deliberately instead. TempData under load balancer and session consent banner bugs both share a shape: they're invisible on a single developer machine and real in production, which means "read the code harder" has a low ceiling. Once you've confirmed the request/response evidence, the productive move is building the adversarial condition on purpose, multiple instances without a shared key ring, a consent decline, a payload just over the size ceiling, rather than continuing to inspect a codebase that looks correct because, read in isolation, most of it is.

The staff move: contain what's actively wrong (security, data leakage, prod wide breakage), preserve the raw evidence before the containment step erases it, then reproduce deliberately rather than reading harder. Root cause comes after the bleeding stops, not instead of stopping it.

See also.
Concepts, the ten rungs whose failure modes this catalogs
Tools, the instruments this playbook puts to work
Dictionary, every term used above, defined once
Rubric, score yourself against the ladder this debugging maps to./owasp top 10/ index.md, CSRF and the encoding defaults behind the antiforgery and validation failure families./url as state/ index.md, the state placement failures behind "two pages don't share state"./web auth/ index.md, cookie, session, and auth mechanics underneath the TempData and consent banner bugs./integration e2e testing/ index.md, catching these families in WebApplicationFactory tests before they reach production


Part 16. Tools.

Razor Pages, MVC & MVVM: Tools.
The instrument panel for a framework that renders once and forgets, the instruments that tell you what actually left the server, what actually came back, and what the framework decided while you weren't watching.

Server rendered ASP.NET Core has a peculiar debugging shape. There is no component tree to inspect, no client store to log, no reconciliation to trace, the server builds one HTML string and hands it over. That sounds like it should make debugging easier, and in one sense it does: there is only one runtime, one place state can live, one request/response cycle to reason about. But it also means the framework's decisions, which handler ran, whether the model bound, whether a cookie got chunked, whether a filter short circuited, happen entirely on a machine you are not looking at, and the only evidence that survives is what shows up on the wire or in the DOM. The instruments on this page are how a working engineer makes those decisions visible instead of guessing at them from symptoms.

The toolbox at a glance.

Core tools, deeply.

The Network panel (the wire truth).

What it is. The browser devtools' request inspector, filtered to Doc (page navigations) and Fetch/XHR. For a server rendered app the "Doc" requests matter as much as XHR does, a form POST is a full page navigation, not an API call, so the request/response pair you need is often sitting under the filter people forget to check. Open a request and you see the exact form encoded body that left the browser, the response status, every response header, and, in the cookies sub tab, every the server sent back.

Power move. When a form "does nothing" on submit, open Network before you touch a single breakpoint and look at three things in order: did a request go out at all (if not, it's a client side wiring problem, not a server one); what status came back (a bare 400 with no body is almost always a missing or mismatched antiforgery token, see Rung 8); and did the response carry a for TempData or the auth cookie, confirming the server side half of the story actually ran. This one panel answers "is this a client bug or a server bug" faster than any log statement, because it shows you the contract exactly as both sides experienced it, no interpretation layer in between.

Blind spot. It shows you the request and response as bytes. It has no idea what your handler was thinking, why ModelState came back invalid, or which filter in the pipeline produced that redirect. A 400 tells you that the antiforgery check failed; it will not tell you which of the three antiforgery filters (Rung 8) is responsible, or that you applied one globally by mistake. For that you need the debugger or the source.

View Page Source (the rendered HTML honesty check).

What it is. Not the DOM inspector, the actual "View Page Source" (or equivalent) that shows the raw HTML text the server sent, before the browser parses and normalizes it into a live DOM. For a framework whose entire output is "one HTML string," this is the single most direct instrument available: it is literally what the render step produced.

Power move. Model binding fails silently, a null property is not an exception, it's just null, and the fastest way to explain a silent binding failure is to read the name attribute the tag helper actually generated and compare it to what the binder expects. should produce; if a form was built by hand, or a loop index got tangled, the generated name silently drifts from the binder's expectation and the value lands nowhere. Reading the source is also how you catch an encoding surprise the other direction: if a value you expected to render as markup shows up as literal text, that's the framework's default encoding working correctly, and if you ever see unescaped markup you didn't intend, that's Html.Raw (or an IHtmlContent) somewhere upstream, and View Source is where you'll actually see the raw tag sitting in the response instead of guessing at it from rendered behavior.

Blind spot. It shows you the output, not the decision. It can't tell you why a partial rendered empty, whether a view component's own query failed silently, or which layout section actually got filled, only what the combined result looks like as text. And because it captures a single response, it says nothing about a redirect chain: you get the source for the page you landed on, not the page that sent you there.

The cookie inspector (the state that looks like a dictionary but isn't).

What it is. The Application tab's cookie table, name, value, size, expiry, and flags (HttpOnly, Secure, SameSite) for every cookie the site has set.

Power move. TempData's default provider is cookie based, encrypted, Base64Url encoded, and chunked at a practical ceiling of a few thousand bytes per cookie (Rung 7). "My flash message works locally and disappears in production" is almost always a size problem, and the cookie inspector proves it in seconds: put a large object in TempData, redirect, and watch whether the cookie is present, how many chunks it split into, and whether it survived the round trip. The same table settles the session question from that same rung, session cookies are not marked essential by default, so if a consent banner is turned off in your test environment, look here first: no session cookie means no session state, and every "my session data vanished" report starts with this exact table.

Blind spot. It shows you that a cookie exists and roughly how big it is, it cannot decrypt the payload or tell you which key inside a chunked TempData value is missing. It's a presence and size check, not a content inspector; for content you still need to Peek or Keep the value in code and put it on a breakpoint.

Hot Reload and (the dev loop that keeps state).

What it is.NET's ability to apply most code and Razor markup edits into a running process without a full restart, driven either through an IDE or via the CLI command, which also handles the file watching and rebuild and relaunch cycle when a change can't be hot applied.

Power move. The instinct that costs the most time in this framework is restarting the app to see a markup tweak. Hot Reload exists specifically so you don't lose your place, the form you half filled, the page you navigated three clicks deep to reach, while iterating on a Razor block or a small method body. The disciplined habit is to leave it running and treat a full restart as a signal: if a change that should hot apply instead forces a restart, that's useful information about the boundary of what the tool can patch (structural changes, new members in some cases), not just friction to route around.

Blind spot. It is a development convenience with a real production cousin trap: Razor runtime compilation is a different, obsolete feature (flagged ASPDEPR003 as of.NET 10) that some older guidance confuses with Hot Reload, and reaching for it actively disables Hot Reload rather than complementing it. Hot Reload also cannot tell you anything about behavior under load, real request timing, or how the app behaves in the actual hosting environment, it is purely an inner loop speed tool.

The debugger with a watch on ModelState (the validation X ray).

What it is. A breakpoint inside the handler or action, with a watch expression over ModelState, specifically, iterating its entries for the keys that carry errors and what those errors say.

Power move. Validation bugs are almost always a mismatch between what you expect ran and what actually did, and ModelState is where that gets settled definitively. Break right after the model binds, before your check, and read the collection directly: which key is invalid, what error message is attached, and, critically, whether a key you never expected to see (because you thought a field was optional, or a non nullable reference type quietly became implicitly required) shows up at all. This is the fastest way to distinguish "the DataAnnotations attribute is wrong" from "the client side rule and the server side rule disagree" from "a cross field IValidatableObject check fired when it shouldn't have", three different bugs that look identical from the browser.

Blind spot. It only shows you the state at the breakpoint, for this one request. It won't tell you whether the client side jQuery Unobtrusive Validation would have caught the same problem, or whether a dynamically injected form even carries the attributes needed for that layer to run at all, those are DOM and source questions, not server state questions. And a breakpoint you forget to remove is a production incident waiting to happen; this instrument is strictly a local one.

The WebApplicationFactory test client (the pipeline, proven, not assumed).

What it is. An in memory host that boots the real application, real routing, real filters, real DI, real antiforgery, and hands you an HttpClient to drive it with, as covered at Rung 10.

Power move. The characteristic first failure with this tool is a 400 on a POST because the test client didn't carry an antiforgery token, and that failure is the point, not an annoyance to suppress. Solving it properly (GET the page, scrape the token out of the response body, POST it back) proves your test actually exercises the same trust boundary a real browser does, rather than testing a hollowed out version of your app that happens to compile. Once that pattern exists, it becomes the tool you reach for whenever you need to prove a whole flow, form load, bind, validate, redirect, land, survives a refactor, because it is exercising the actual pipeline instead of a stand in for it.

Blind spot. It runs in process, against an in memory server, it will not catch anything that only shows up over a real network (timeouts, header size limits, actual TLS behavior), and it will not catch client side JavaScript failures because there is no browser involved at all. It proves the server pipeline is correct; it says nothing about what a real browser does with the HTML that pipeline produced.

The "Disable JavaScript" toggle (the boundary check).

What it is. A one click devtools setting that stops the browser from executing any script on the page, no jQuery Unobtrusive Validation, no fetch calls, nothing.

Power move. This is less a debugging tool than a proof tool, and it is the cheapest way to settle the single most important framing claim in this whole guide: client side validation is a UX convenience, server side is the boundary. Flip it off, resubmit every form on the page, and watch what still holds. A form that silently accepts bad data with JS disabled means the server side check doesn't actually exist, it means the DataAnnotations or ModelState.AddModelError call you thought was there either isn't, or is gated behind something that only runs client side. The same toggle proves PRG is real: with JS off, does the POST still redirect and land on a fresh GET, or was the "smooth" experience secretly depending on a fetch call intercepting the navigation?

Blind spot. It's binary and blunt, it proves the floor (nothing works without JS still protects you) but says nothing about the degraded experience in between: a slow connection, a script that errors out halfway, a validation library that loaded but never got initialized on a dynamically injected form. Passing this check is necessary, not sufficient, for a form that behaves well under real world JS conditions.

Choosing under pressure.

"The form submitted but nothing happened." Network panel first, Doc filter included, confirm a request actually left, then read the status. A bare 400 is almost always antiforgery; anything else, move to View Source on the response.

"A property is null that shouldn't be." View Page Source before the debugger. Read the name attribute the tag helper actually emitted and compare it character for character to the property path. Model binding fails silently, the source is where the mismatch is visible, not the breakpoint.

"My flash message / session value disappeared." Cookie inspector before you touch code. Is the cookie there at all, and how big, TempData has a real per cookie ceiling, and session cookies aren't essential by default. This is a presence and size question the inspector answers directly.

"Validation passed when it shouldn't have (or the reverse)." Debugger with a watch on ModelState, breakpointed right after binding. Read exactly which keys carry errors before you touch the line, then flip off JavaScript and resubmit to find out whether the server check you're reading even exists independent of the client one.

"It worked in my manual test but broke after a refactor." This is what the WebApplicationFactory client is for, not a debugging session, write the test once, including a real antiforgery round trip, and let it catch the next regression before a person has to.

Setup that pays rent.

The instinct that saves the most time in this framework is refusing to let "just add a Console.WriteLine" become the default. Wire these before the fire:
Keep Hot Reload / running by default. The cost of a cold restart isn't just wall clock time, it's losing the exact form state or navigation depth that reproduced the bug in the first place.
Get comfortable with View Page Source as a reflex, not a last resort. For a framework whose whole output is one HTML string, reading that string is almost never the wrong first move for a rendering or binding question, and it's faster than attaching a debugger for most of them.
Write the antiforgery token scraping test helper once, early, for WebApplicationFactory. Every integration test after that gets a real POST through a real trust boundary for free, instead of every test author rediscovering the 400 independently.
Do the JavaScript disabled pass as a matter of course before calling a form done, not only when something's already suspected, it's the cheapest way to catch a validation rule that only exists on the client, and it never gets cheaper than "before it ships."
Check the cookie inspector's size column whenever TempData carries anything non trivial, before it ships, not after a support ticket about a vanishing flash message in production where local testing never approached the ceiling.
Treat a with no body as antiforgery until proven otherwise. It's a distinctive enough signature that naming it on sight, rather than rediscovering it fresh each time, is a genuine time save across a team.

Mount these before the incident and debugging becomes reading a small number of authoritative sources in the right order. Skip them, and every bug report starts with reconstructing information the framework already handed you on the wire.

See also.
Concepts (the route up), the 10 rungs these tools serve
Rubric, rate yourself, then decide which instrument to sharpen next
Dictionary, every term these tools surface, defined
Rung 8: Antiforgery and Auth Integration, the filter distinctions behind every 400 these tools catch
Rung 7: State, TempData, and PRG, the cookie mechanics the inspector is reading./owasp top 10/ index.md, the wider security context behind the antiforgery and encoding checks these tools perform


Part 17. Dictionary.

Razor Pages, MVC & MVVM, Dictionary.

Every term this guide uses, defined plainly. Entries are alphabetical by the term's first meaningful letter (leading, and are ignored for sorting). Kept brief, one or two sentences, with a code fragment inline only where it clarifies meaning.

A.

Action, A public method on a controller that the routing system can select and invoke in response to a matching request. It's MVC's equivalent of a Razor Pages handler method, except named by ordinary C convention rather than the pattern.

Action filter, A filter that brackets the action method itself: it sees the bound, validated arguments on the way in and the action result on the way out.

ApiController, A controller attribute that turns on API oriented behaviors, including an automatic 400 response with a ProblemDetails body when ModelState is invalid. That automatic 400 is specific to endpoints, a plain Razor Page or MVC view controller gets no such freebie and must check ModelState.IsValid itself.

AddControllers, The leaner DI registration for API only controllers. It does not include the view rendering or antiforgery support machinery that adds.

AddControllersWithViews, The DI registration for controllers that also need view rendering, tag helpers, and antiforgery support, the call an app reaches for when it renders HTML rather than serving pure JSON.

AddRazorPages / MapRazorPages, The pair of calls that turn on Razor Pages: AddRazorPages registers the required services during startup, and MapRazorPages wires the Razor Pages endpoints into the routing system.

AddServerSideBlazor, The service registration that enables the Blazor Server hosting model, one of the two supported ways to embed a Razor component into an existing MVC or Razor Pages app.AddSessionStateTempDataProvider, A one line configuration call that swaps TempData's storage from the default cookie based provider to a session based one, keeping the same dictionary style API while moving the actual payload server side.

Antiforgery token, A secret value, distinct from the session or auth cookie, that's delivered into a page's markup and must be sent back on unsafe requests. A cross site attacker's page can trigger a request to your site but cannot read markup served from your origin, so it cannot supply this value, which is exactly what defeats CSRF.

Area, A way of partitioning an ASP.NET Core app into a self contained Controllers/Views/Pages subtree with its own routing namespace, used for genuinely separate sections of a large application (an admin section, say).

ASP.NET Core Identity, The framework's built in membership system for user accounts, password hashing, and login flows, including newer support for WebAuthn/FIDO2 passkeys as an alternative to password login.

ASPDEPR codes, The family of compiler warning codes ASP.NET Core emits when you use an obsoleted API, for example ASPDEPR003 for Razor runtime compilation, or ASPDEPR004 for the older WebHostBuilder/Startup.cs hosting shape. Each points at a documented replacement; none of them carry an announced removal version.

asp for, The tag helper that generates a form control's name, id, input type, and validation attributes from a strongly typed C expression, keeping the rendered name in sync with the property the model binder will later parse it into.

asp validation for, The tag helper that renders a placeholder for one specific property's validation error message.

asp validation summary, The tag helper that renders a list of all current validation errors, commonly used for cross field errors that don't belong to a single field.

Attribute routing, Routing declared directly on a controller or action with attributes such as, or, used when a URL needs to deviate from the conventional route pattern.

AutoValidateAntiforgeryToken, A filter that validates the antiforgery token only on unsafe verbs (POST, PUT, PATCH, and similar), skipping GET/HEAD/OPTIONS/TRACE. This is the recommended default when you want antiforgery checking applied controller wide or globally.

B.

BindNever, An attribute that excludes a property from model binding entirely, regardless of whether the request supplies a matching name. Used to hard block a sensitive property even on a type that's otherwise bound directly.

BindProperty, The attribute that marks a PageModel property to be populated by the model binder before any handler method runs. It binds on non GET verbs only by default.

BindRequired, An attribute that causes model state validation to record an error if no value was found for a property during binding, rather than silently leaving it at its default value.

Binding source / precedence, The ordered set of places the model binder looks for a value with a matching name, form values, then route values, then query string values, used when more than one source could supply the same name.

Blazor Server, The hosting model used, in.NET 10, to embed interactive Razor components into an existing MVC or Razor Pages app: the component's C runs on the server, and updates are pushed to the browser over a persistent connection rather than shipped as a static HTML string.

Build time compilation, The default and current model where files are compiled into ordinary C classes as part of the normal project build, before the app ever handles a request. By the time the app runs, "rendering a view" means invoking a compiled method, not parsing a text file.

C.

Code block, A region of ordinary C statements inside a Razor file that execute but don't themselves print anything, used to stage local variables or run logic before you reference the result elsewhere in the file.

Component Tag Helper, The markup used to embed a Razor component into an existing page under the Blazor Server integration model.

CommunityToolkit.Mvvm, Microsoft's library implementing the MVVM machinery for client side.NET UI frameworks (WPF, WinUI.NET MAUI, Uno): source generator based, providing base types like ObservableObject and command types like RelayCommand / AsyncRelayCommand. It has no role in server rendered ASP.NET Core.

Conventional routing, A single route template (typically something like ), registered once, that maps most controller actions to a URL without any per action routing declaration.

Controller, A class, conventionally suffixed Controller, that groups a family of related action methods, MVC's organizational unit, playing the role that a single + PageModel pair plays for a Razor Page.

Cookie authentication, The authentication scheme where a server issued cookie identifies the caller on every subsequent request; the natural pairing for a forms based, server rendered app.

Cookie.SecurePolicy, An antiforgery (and cookie in general) configuration option controlling whether the cookie is only sent over HTTPS.

CookieTempDataProvider, The default storage mechanism for TempData: values are serialized, encrypted, Base64Url encoded, and written into one or more cookies, chunked if needed, with a practical ceiling around 4096 bytes per cookie.

CRIME/BREACH, A class of attack that infers the content of a secret by observing how a response's compression ratio changes as an attacker varies bytes they control alongside it. It's the reason TempData's cookie payload is deliberately left uncompressed.

Cross site scripting (XSS), A vulnerability class where unescaped, user controlled content is rendered as live markup or script and executes in another user's browser. Automatic HTML encoding is Razor's primary defense against it.

CSRF (Cross Site Request Forgery), An attack where a malicious page causes a victim's browser to send a state changing request to a site the victim is already authenticated to, relying on the browser attaching cookies automatically regardless of which page triggered the request.

Custom ValidationAttribute, A subclass of ValidationAttribute implementing a reusable, attribute shaped validation rule of your own, applied to a property the same way you'd apply a built in attribute like.

D.

Data contract (for an island), The named, stable shape of the payload crossing from a server rendered page into an interactive island's client side code, treated with the same versioning discipline you'd give an API response, not as an incidental object shape that happens to work today.

DataAnnotations, The System.ComponentModel.DataAnnotations namespace of attributes (, and others) used to declare validation rules directly on model properties.

data val attributes, HTML attributes emitted by (and related tag helpers), derived from a property's DataAnnotations rules, that jQuery Unobtrusive Validation reads to know what to check on the client.

Decision record, A short, written document capturing an organizational choice, which surfaces use Razor Pages versus MVC, where interactive islands are permitted, along with its rationale, so the choice is made once and applied consistently instead of re argued per feature.

Directive, A Razor specific instruction, that configures the file's generated class rather than producing output at the point it appears in the markup.

E.

Endpoint, In ASP.NET Core, a route matched unit of work that handles an HTTP request. A Razor Page and a controller action are both, ultimately, endpoints, carrying metadata such as authorization policies that middleware reads before invoking them.

Essential cookie, A cookie an app has explicitly marked as required for baseline function, exempting it from being disabled by a non essential cookie consent opt out. The session cookie is not essential by default, which means a declined cookie consent prompt can take session backed state with it.

Exception filter, A filter that runs only when the action (or an inner filter) throws; the central place to translate an exception into a consistent response.

Explicit expression, The parenthesized form of a Razor expression, used whenever the expression contains operators or anything else that would otherwise confuse the simpler implicit expression parsing ( prints the price and then the literal text; evaluates the whole thing).

F.

File system routing, The convention by which a Razor Page's default URL is derived directly from its file path under the Pages folder, with no explicit route registration required.

Filter, Code that runs around one or more actions (or, for Razor Pages, handlers) without living inside any of them, applicable at action, controller, or global scope, the mechanism for expressing a cross cutting concern (logging, a permission check) once instead of duplicating it everywhere it's needed.

FromQuery / FromRoute / FromForm (, ), Attributes that pin a parameter's model binding source explicitly, bypassing the default form then route then query precedence search.

@functions, A Razor directive block  that declares members, methods, small helper types, which become part of the view's generated class, callable from anywhere in the file, as distinct from a code block that runs inline as the page renders.

H.

Handler method, A method on a PageModel following the naming convention, selected by the framework based on the request's HTTP verb and, optionally, a handler name supplied via the route or query string.

HeadOutlet, A special Razor component you can embed with the Component Tag Helper so embedded components can push updates, a page title, for instance, into the surrounding page's.

Hot Reload (.NET), The current, recommended mechanism for seeing and C edits reflected in a running app during development without a full manual rebuild and restart, and without giving up build time compilation the way the older runtime compilation package did.

HTML encoding, Converting characters with special meaning in HTML (, and others) into escaped entity forms (, ) so a browser renders them as literal text instead of interpreting them as markup. Razor does this automatically for every printed in a text position.

Html.Raw / IHtmlContent, The deliberate escape hatch that tells Razor to write a string into the output without HTML encoding it. Appropriate only for content you've already established, through some other mechanism, is safe to render unescaped.

HtmlHelperOptions.ClientValidationEnabled, A configuration knob that turns off the emission of client side validation attributes globally, if you want validation enforced server side only.

I.

IApiEndpointMetadata, Endpoint metadata that lets cookie authentication distinguish an API endpoint from an HTML page endpoint at the point of an unauthenticated request, choosing a 401/403 response for the former and a login redirect for the latter, inside one mixed application.

IClassFixture, The common xUnit pattern for sharing a single in memory WebApplicationFactory instance across every test in a test class, avoiding the cost of booting the whole app for each individual test.

IDataProtector, ASP.NET Core's built in data protection API, used by default to encrypt TempData's cookie payload so it can't be read or tampered with on the client.

IgnoreAntiforgeryToken, A filter that disables antiforgery validation on the action it's applied to, overriding either of the other two antiforgery filters. Reserved for deliberate, narrow exceptions.

Implicit expression, followed directly by a simple dotted C expression, printed HTML encoded in place. Razor's implicit expression parsing is deliberately conservative, it consumes a dotted identifier chain and stops there, which is why anything with operators needs an explicit expression instead.

Implicit required (from non nullable reference types), Server side behavior, active when nullable reference types are enabled project wide, where a non nullable reference type property is treated as required without the attribute being written explicitly, and without a matching client side hint, so the field can look optional in the browser while being mandatory on the server.

@inject, A Razor directive that pulls a service out of dependency injection and exposes it as a typed property usable directly in the view. Meant for view only concerns like formatting or feature flag checks, not for smuggling business logic into a template.

Input model, A type shaped to contain only the fields a given form is meant to accept, used as the model binding target instead of a domain entity, so fields the entity has but the form shouldn't expose simply have no property for a value to bind into.

INotifyPropertyChanged, The interface an MVVM ViewModel implements to announce that one of its properties changed, so a two way bound view can react. Part of the client side.NET UI machinery that has no counterpart in server rendering.

Island, A deliberately bounded, interactive region of an otherwise server rendered page, given an explicit data contract and surrounded by ordinary, once rendered HTML, added as a stated decision, not a creeping rewrite.

IValidatableObject, An interface a model can implement to run custom validation logic, typically a cross field check, via a method evaluated alongside DataAnnotations rules.

J.

jQuery Unobtrusive Validation, The client side JavaScript library that scans the DOM for attributes and drives live, in browser validation feedback based on them. A real UX layer, but one a raw HTTP request (a curl, say) ignores entirely, it does not replace server side validation.

K.

Keep, A TempData call that re marks an already read (or about to expire) value as retained, extending its lifetime by one more redirect. Callable for a single key, or with no arguments to retain everything currently loaded.

L.

Layout, The shared page frame (conventionally Layout.cshtml) containing a render body call, the slot where a using page's own content is injected. Typically assigned once, in ViewStart.cshtml, rather than per page.

Layout/partial lookup walk, The process by which the Razor view engine resolves a layout or partial by name: checking the current folder, then walking upward through a conventional shared location at each level until it finds a match.

M.

MapBlazorHub, The endpoint mapping call that wires up the persistent connection Blazor Server components use to communicate with the server.

MapFallbackToPage("/ Host"), A low priority fallback route registration used when you want Razor components to be independently routable, rather than only embeddable inside existing pages.

MapStaticAssets, The current template default for serving build time known static assets, adding compression, content hash ETags, and fingerprinting on top of what a plain static file server provides. It does not replace UseStaticFiles, which remains required for assets not known at build time.

MaxModelValidationErrors / MaxValidationDepth, Configuration limits on the model validation pipeline: a ceiling on how many validation errors get recorded, and a ceiling on how deeply nested an object graph the validator will walk, both meant to bound pathological input.

Middleware pipeline, The ordered chain of request processing components (routing, authentication, antiforgery, and more) that every request passes through before reaching a Razor Page handler or controller action, and that the response passes back through on the way out.

Model, The generated property on a Razor view or page holding the actual object instance passed to this particular render, as opposed to, which is the compile time declaration of that property's type.

@model, A Razor directive, written at the top of a file, that declares the strongly typed shape of data the view expects to receive. It's a compile time declaration; reading a property that doesn't exist on the declared type is a build error, not a runtime surprise.

Model binding, The convention driven process by which the framework populates C handler parameters or bound properties from named values found in a request's form body, route values, or query string. Identical in Razor Pages and MVC.

ModelState, The dictionary like object populated during model binding that holds every submitted value and every validation failure recorded against it, keyed by property name. Read via ModelState.IsValid; written to directly via ModelState.AddModelError for rules that don't map onto a single attribute.

MVVM (Model View ViewModel), A client side.NET UI pattern, built on INotifyPropertyChanged, two way data binding, and command objects, used to keep a long lived view and a long lived ViewModel object continuously synchronized. It lives in WPF, WinUI.NET MAUI, and Uno; server rendered ASP.NET Core has no two way binding loop for it to apply to, so the word "ViewModel" there means something narrower, a per view DTO.

N.

Named handler, A handler distinguished from a page's default handler by a name (JoinList in OnPostJoinListAsync), invoked by naming it explicitly in the form or the URL. Used when a single page needs to support more than one distinct POST action.

O.

OnRedirectToLogin, A cookie authentication event you can override to customize what happens when an unauthenticated request hits a page endpoint, instead of the default login page redirect.

Overposting, The vulnerability where a POST body includes a field the rendered form never offered, and that field binds anyway because the bound type happens to have a matching settable property. Mitigated by binding onto a purpose built input model rather than a domain entity directly.

P.

@page, The directive that makes a file a routable Razor Page; without it as the file's first line, the same file is an ordinary view, renderable only by something else, not directly routable. It also accepts a route template argument to override the file system derived route.

Page filter, The Razor Pages equivalent of MVC's filter pipeline, addressed to page handlers instead of controller actions, following the same authorization / around the handler / around the result shape.

PageModel, The base class a Razor Page's code behind class derives from, hosting the page's handler methods and the properties its markup binds to.

Partial view, A markup only fragment with no code behind, rendered by its caller and handed whatever model it needs. It cannot fetch its own data, only render what it's given.

Passkey (WebAuthn/FIDO2), A device bound authenticator used as an alternative to password login, supported by ASP.NET Core Identity.

Peek, A TempData read that returns a value without marking it for deletion, letting you inspect it without spending its one shot lifetime.

PipeReader based JSON deserialization, The underlying mechanism MVC and Minimal APIs use for reading JSON request bodies as of.NET 10, replacing an older stream based approach. Custom JsonConverter implementations may need updating to handle it correctly.

POST Redirect GET (PRG), The pattern where a POST handler's success path ends by issuing a redirect to a GET endpoint rather than rendering a view directly, so that a browser refresh re runs a safe GET instead of resubmitting the original POST.

public partial class Program, The one line addition needed to make a top level statements entry point a reachable type, required for to compile against and boot it in tests.

R.

Razor runtime compilation, An older, opt in package that recompiled views on the fly at request time instead of at build time. Obsolete as of.NET 10, and known to disable Hot Reload while active, the two solve overlapping problems, but Hot Reload is the current, supported mechanism.

Reconciliation, The single page application concept of diffing a new desired UI state against previously rendered client side state and patching only what changed. It explicitly does not apply to Razor's server render model, which holds no persistent client side framework state to diff against, the server just renders a new HTML string from scratch.

RedirectToAction, MVC's navigation call for redirecting to an action, optionally on another controller, the MVC side mechanism that closes the loop in POST Redirect GET.

RedirectToPage, Razor Pages' navigation call for redirecting to another page by its path, the Razor Pages side mechanism that closes the loop in POST Redirect GET.

Remote, A DataAnnotations attribute that points the client side validator at a server endpoint for checks that need a round trip, classically a uniqueness check. A UX convenience only, it is not a substitute for enforcing the same rule server side at save time.

RenderMode, An enum (from Microsoft.AspNetCore.Mvc.Rendering) supplying values such as ServerPrerendered for the Component Tag Helper's attribute when embedding a Razor component into a page.

RequestVerificationToken ( RequestVerificationToken), The conventional hidden form field name the FormTagHelper uses to carry the antiforgery token on a rendered.

RequiresAspNetWebAssets, A project setting that forces the Blazor client script to be served even in a project layout where it wouldn't otherwise be detected automatically.

Resource filter, A filter that wraps the broadest span of the request pipeline, from just after authorization through result writing, able to short circuit a request before model binding even runs.

Result filter, A filter that brackets the writing of an action's result to the response body, useful for adding response headers or otherwise touching the outgoing response uniformly.

Route template, The string argument to (or to an MVC route attribute) that customizes or overrides the routing pattern the framework would otherwise derive by convention.

S.

Section, A named, optional slot in a layout, filled from a page and rendered only where the layout requests it, used almost exclusively for page specific script blocks that must load after shared scripts.

Session state, Server side, per user storage keyed by a session identifier cookie, suitable for working state you're willing to lose on expiry, app restart, or a declined cookie consent prompt.

SupportsGet, The opt in flag on that allows a property to bind from a GET request's route or query values. Documented as a deliberate overposting mitigation when left off, which is the default.

SuppressXFrameOptionsHeader, An antiforgery configuration option controlling whether the framework automatically adds an header alongside its antiforgery protections.

T.

Tag helper, A C class that participates in how an HTML element renders inside Razor markup, adding attributes, wrapping content, or transforming the element outright. and the partial tag helper are built in examples; custom ones are also possible.

TempData, A dictionary shaped API for carrying a value across exactly one redirect, backed by default by an encrypted cookie, and read once by design unless you explicitly Keep it.

Top level statements, The C program shape where a file's executable code runs directly without an explicit Main method or enclosing class, the modern default for an ASP.NET Core Program.cs. It's why making Program reachable for integration testing needs the explicit addition.

TreatWarningsAsErrors, An MSBuild setting that promotes compiler warnings, including ASPDEPR obsoletion warnings, to build failures, turning an ignorable warning into a forced, scheduled fix.

Transition character, The single symbol that switches the Razor parser between literal HTML mode and C expression/statement mode. The parser automatically switches back to HTML mode wherever the C construct that follows naturally ends, you never explicitly "close" an.

U.

UseAntiforgery, The middleware registration that performs antiforgery validation. It's auto registered by the calls that wire up Razor Pages, MVC controller routes, and Razor components, but must be added explicitly for form binding on Minimal APIs.

UseStaticFiles, The middleware that serves static assets from disk, embedded resources, or any location not known at build time. Not obsolete, it remains required alongside MapStaticAssets for anything the newer, build time aware asset pipeline can't cover.

V.

ValidateAntiForgeryToken, A filter that validates the antiforgery token on every verb it's applied to, including GET. Rarely the right choice as a blanket default, because it will reject GET requests that never carried a token to begin with.

View component, A class plus view pair with its own invoke method and constructor injected dependencies, able to fetch or compute its own data independent of the calling page. Reached for when a UI fragment needs data or services its caller doesn't already have.

View discovery, The convention MVC uses to locate the file for a view result with no explicit view name: first the controller's own view folder, then a shared folder, in that order.

View model (per view sense), A plain C class shaped for exactly one view's rendering needs, the fields it needs, already formatted, drawn from one or more entities. Not a base class or interface requirement, just a deliberately written class. This is what "ViewModel" means in a Razor Pages or MVC codebase, and it is a different thing from MVVM's ViewModel.

ViewData / ViewBag, A string keyed dictionary of loosely typed values passed from a controller (or PageModel) into a view; ViewBag is the same underlying storage accessed through a dynamic wrapper. Contrast with a strongly typed model passed directly into the view.

ViewImports.cshtml, A conventionally named file that applies shared directives, namespace declarations, tag helper imports, hierarchically to every Razor file in and beneath its folder. Behaves identically whether the folder is under or.

ViewStart.cshtml, A conventionally named file that runs shared setup code, typically assigning the layout, hierarchically for every Razor file in and beneath its folder. Behaves identically in MVC and Razor Pages.

W.

WebApplicationFactory, The integration testing type that boots a real ASP.NET Core application in memory, with the real routing, filter, model binding, antiforgery, and dependency injection pipeline intact, as opposed to a plain unit test that constructs a PageModel or controller by hand.

This dictionary tracks the terms used across this guide's ten lessons. For the route up narrative that ties them together, see./concepts.md.
