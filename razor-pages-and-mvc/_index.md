# Razor Pages, MVC & MVVM in ASP.NET Core

> Server-rendered ASP.

## The ladder

1. [Razor Syntax and the Server-Render Model](./lessons/L01-razor-syntax-and-the-render-model.md) — Read and write Razor: the @ transition, expressions, code blocks, control flow, @model/@using/@inject, HTML encoding by default, and the build-time compilation model with Hot Reload as the dev loop.
2. [Razor Pages: @page, PageModel, and Handlers](./lessons/L02-razor-pages-page-model-and-handlers.md) — Wire up Razor Pages, understand that @page is what makes a file a page, master file-system routing and route template overrides, and write On{Verb}[Handler][Async] handlers including named handlers and redirects.
3. [Model Binding and the Form Round-Trip](./lessons/L03-model-binding-and-the-form-round-trip.md) — Trace a value from an HTML input through model binding into C# and back into rendered HTML: binding sources and precedence, [BindProperty], the non-GET default and SupportsGet, asp-for, and overposting.
4. [Validation: ModelState, DataAnnotations, and the Client Layer](./lessons/L04-validation-modelstate-and-dataannotations.md) — The classic ModelState + DataAnnotations pipeline, the ModelState.IsValid check, validation tag helpers, jQuery Unobtrusive Validation as a UX layer only, and the three server-side extension points.
5. [Composition: Layouts, Sections, Partials, View Components, Tag Helpers](./lessons/L05-layouts-partials-view-components-tag-helpers.md) — Build UI out of the right primitive: layouts and sections, hierarchical _ViewStart/_ViewImports, the modern partial tag helper, view components for fragments with their own dependencies, and custom tag helpers.
6. [MVC: Controllers, Actions, Views, Filters, and the Pages-vs-MVC Choice](./lessons/L06-mvc-controllers-actions-views-and-filters.md) — The controller/action/view shape, routing and view discovery, areas, the filter pipeline, and the honest comparison: same framework, same primitives, freely mixable — the choice is code organization.
7. [State and the POST-Redirect-Get Loop](./lessons/L07-state-tempdata-and-post-redirect-get.md) — Why PRG exists, TempData's real cookie-based mechanics and size ceiling, Peek vs Keep, the session provider, and deciding where a given piece of state actually belongs.
8. [Security: Antiforgery and Auth Integration](./lessons/L08-antiforgery-and-auth-integration.md) — CSRF and how the framework defends against it by default, the three antiforgery filters and their distinct semantics, the AddControllers vs AddControllersWithViews difference, and cookie auth in a mixed pages-plus-API app.
9. [The Client Boundary: ViewModels, MVVM's Real Home, and Islands](./lessons/L09-viewmodels-mvvm-and-client-islands.md) — Design per-view presentation models deliberately, place MVVM honestly as a client-side .NET pattern that does not transfer to server rendering, and add JS or Razor-component islands with explicit contracts and known limits.
10. [Judgment: Architecture, Testing Strategy, and Evolution](./lessons/L10-architecture-testing-and-evolution.md) — Choose per-surface between Pages, MVC, islands and SPAs and write the rationale down; build a layered test strategy on plain-class unit tests plus WebApplicationFactory; and hold a deliberate posture toward ASPDEPR obsoletions and platform change.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
