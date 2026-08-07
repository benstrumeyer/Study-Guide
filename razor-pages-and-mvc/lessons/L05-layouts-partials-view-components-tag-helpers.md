# Composition: Layouts, Sections, Partials, View Components, Tag Helpers

> Build UI out of the right primitive: layouts and sections, hierarchical _ViewStart/_ViewImports, the modern partial tag helper, view components for fragments with their own dependencies, and custom tag helpers.

**Tier:** Intermediate
**Lesson handle:** L05-layouts-partials-view-components-tag-helpers

## Intuition

Picture a restaurant that prints a fresh menu insert every day. The paper stock, the border, the logo at the top, the "Ask your server about specials" line at the bottom — none of that changes. What changes is the middle: today's soup, today's fish, today's price. Nobody reprints the whole menu from scratch every morning. Someone designed the border once, and every day's insert just drops new content into the same frame.

That's a layout. `_Layout.cshtml` is the border — the `<html>`, the `<head>`, the nav bar, the footer, the script tags — and every page that uses it is the daily insert, dropped into the frame at the one spot marked "content goes here." You write the border once. You write a hundred pages that never think about the border again.

Now extend the metaphor. Some days the insert needs an extra line the border doesn't normally have — "Closed Thursday for a private event." The border wasn't designed with a fixed slot for that, but it was designed with an *optional* slot: a section the border will render *if* today's insert supplies one, and silently skip if it doesn't. That's `@section` and `@RenderSection(name, required: false)` — an escape hatch in the shared frame for the occasional page that needs to inject something extra, usually a page-specific `<script>` block at the bottom, without forcing every other page to also carry an unused slot.

Now picture something different: a "recommended for you" widget that shows up on the homepage, the product page, and the cart page. It isn't a border — it's a fragment, and it's a fragment that has its own opinion about what to show. It doesn't just format data the caller already has; it has to go ask a recommendation service for data no caller was going to fetch anyway. That's the distinction this lesson spends the most time on: a fragment that only needs markup and data you already have is a **partial** — a stencil. A fragment that needs to reach into its own dependencies and decide its own data is a **view component** — a small, self-contained unit with its own brain, not just its own stencil.

And last: sometimes what you're repeating isn't a block of markup at all, but a *behavior* stapled onto an ordinary HTML element — turn every `<span asp-highlight="...">` in the app into something that renders with a particular CSS class based on a condition, say. That's not a fragment of markup you'd extract into a partial; it's an attribute that changes how an element renders. That's a custom tag helper.

Four primitives, four different jobs. The rest of this lesson is about learning to tell them apart on sight, because picking the wrong one is how a codebase ends up with a "partial" that silently expects its caller to have already fetched three unrelated things.

## What's actually happening

**Layouts: the shared frame.** `_Layout.cshtml` is an ordinary `.cshtml` file with one job-defining call in it: `@RenderBody()`. Wherever that call sits in the layout's markup is where the content of whatever page is using this layout gets dropped in. A page opts into a layout by setting `Layout = "_Layout";` — normally not written per-page at all, but supplied once for a whole folder tree via `_ViewStart.cshtml` (more on that below). The layout owns everything the page's markup doesn't: `<html>`, `<head>`, top nav, footer, the `<link>` tags for site-wide CSS. The page's own `.cshtml` file, by contrast, typically contains *only* the content that's unique to that page — no `<html>`, no `<head>`, none of the chrome. It's pure insert, no border.

**Sections: named, optional overflow slots.** A layout can declare more than the one guaranteed `@RenderBody()` slot. `@RenderSection("Scripts", required: false)` says: "if the page that's using me defines a section named `Scripts`, render its contents right here; if it doesn't, render nothing and don't complain." A page opts in with:

```
@section Scripts {
    <script src="~/js/page-specific.js"></script>
}
```

The `required: false` argument matters. Leave it off (or set it `true`) and every page using that layout is now *obligated* to define that section, or the layout throws at render time. Since the overwhelmingly common case is "most pages don't need extra scripts, a few do," `required: false` is what lets the layout stay silent for the pages that have nothing to add. Sections are almost always used for exactly this — page-specific `<script>` blocks that need to load after the shared scripts the layout already put at the bottom of `<body>` — because script order matters and a section is how a page-specific script gets to run *after* the shared ones without the layout needing to know in advance what any given page will want to add.

**`_ViewStart.cshtml` and `_ViewImports.cshtml`: shared setup that applies by folder position, not by explicit per-file wiring.** You met both of these briefly in L02; this is where they matter in full. Two conventionally-named files, and the convention itself is the whole mechanism:

- `_ViewStart.cshtml` runs a snippet of code *before* every view in its folder and below renders. In practice this is almost always exactly one line: `Layout = "_Layout";` — set once, inherited by every page in scope, instead of every single `.cshtml` file assigning its own layout.
- `_ViewImports.cshtml` doesn't run code; it declares directives that apply to every view in its folder and below — most commonly `@using` statements so you don't need a fully-qualified namespace on every model reference, and `@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers`, without which none of the `asp-*` attributes (`asp-for`, `asp-page-handler`, `asp-validation-for`, all of them) would be recognized as anything other than inert HTML attributes.

The mechanism that makes both of these worth having: they apply **hierarchically**. A copy at the root of `Pages/` (or `Views/`) affects everything underneath it. A second copy placed deeper — say, `Pages/Admin/_ViewImports.cshtml` — layers *on top of* the root one for just that subtree, letting one feature area add an extra `@using` or swap in a different admin layout without touching, or being touched by, the rest of the app. Nobody has to opt a page in explicitly; a page simply inherits whatever `_ViewStart` and `_ViewImports` exist at or above the folder it lives in. That's also exactly why moving a `.cshtml` file to a different folder can silently change its layout or its available tag helpers — the inheritance is positional, not declared per-file.

**Layout and partial lookup: the same folder-walk, twice.** When the engine goes looking for a layout name like `"_Layout"`, or a partial name like `"_ItemCard"`, it doesn't just check the current folder. It walks upward — current folder, then parent, then parent's parent — checking a conventional shared location (`Pages/Shared/`, or `Views/Shared/` in MVC) at each level, until it finds a match or runs out of folders. This is *why* a single `Pages/Shared/_Layout.cshtml` can serve every page in the whole app without every page specifying a path to it: the by-name lookup finds it via the walk. It's also why a folder-local override works — drop a same-named partial or layout one level down and the walk finds the closer one first.

**Partials: the modern form vs. the legacy form.** A partial view is markup only — no code-behind, no injected services, nothing beyond what its caller hands it. The modern way to render one is the `<partial>` tag helper:

```
<partial name="_ItemCard" model="item" />
```

You'll also encounter the older forms in existing code: `@await Html.PartialAsync("_ItemCard", item)` and `Html.RenderPartialAsync(...)`. They still work, but `<partial>` has been the recommended form since 2.1 — if you're reaching for `Html.PartialAsync` in new code, you're writing markup the way it was written years ago rather than the way the framework currently expects it. The concepts note for this rung puts it plainly: writing `Html.PartialAsync` today is writing 2017.

The one rule that governs whether something *should* be a partial at all: **a partial cannot fetch its own data.** It renders whatever model you pass it and nothing else. If the fragment needs data the caller doesn't already have on hand — its own database query, its own call to an injected service — a partial is the wrong tool, full stop, no matter how tempting it is to reach for one because "it's just a fragment of markup." Forcing that data-fetching responsibility onto every caller is the failure mode the next primitive exists to prevent.

**View components: a fragment with its own dependencies.** A view component is a small, self-contained, invokable class-plus-view pair. It has its own `InvokeAsync` method, which means it can take constructor-injected services — a database context, an HTTP client, whatever the fragment genuinely needs — and decide for itself what data to render, independent of whatever the calling page already has loaded. You invoke one from markup either as a tag:

```
<vc:priority-list max-priority="999" is-done="false"></vc:priority-list>
```

or via the helper call form, `@await Component.InvokeAsync("PriorityList", new { maxPriority = 999, isDone = false })`. The tag form (`<vc:...>`) is the more common modern style and reads naturally alongside other tag helpers on the page; note the parameter names shift from PascalCase in C# to kebab-case as tag attributes, the same convention you already know from other tag helpers.

The test for "does this need to be a view component" is simple and worth internalizing as a habit: does the fragment need to query, inject, or otherwise reach outside the model the caller already has? If yes, view component. If the caller already has everything the fragment needs and is just handing it off, partial.

**Custom tag helpers: behavior riding on an existing element, not a fragment of markup.** A tag helper is a C# class that participates in how an HTML element renders — it can add attributes, wrap content, or transform the element entirely, all while looking like ordinary HTML in the `.cshtml` source. The built-in ones (`asp-for`, `asp-validation-for`, `<partial>`, `<vc:...>` itself) are all tag helpers; a custom one is the same mechanism aimed at your own repeated markup pattern. The signal that you want a tag helper rather than a partial: what's repeating isn't a block of markup that needs its own template, it's a *behavior* — a class, an attribute, a small transformation — that you want to be able to sprinkle onto elements you're already writing, the way `asp-for` sprinkles model-binding behavior onto an `<input>` you were writing anyway. `@addTagHelper *, {AssemblyName}` in `_ViewImports.cshtml` is what makes a custom tag helper (built in your own assembly) visible to the Razor files in scope, the same mechanism that makes the built-in `Microsoft.AspNetCore.Mvc.TagHelpers` ones visible.

**`MapStaticAssets()`: the asset half of this, briefly.** None of the four composition primitives above touch how `<link>` and `<script>` tags actually resolve their files on disk, but the concepts note flags it here because it's part of the same "build the second page cheaply" story. `MapStaticAssets()` (the current template default as of .NET 9) adds build-time compression, content-hash ETags, and fingerprinting for assets known at build time — the note gives a concrete before/after: a default Razor Pages template's payload fell from 331.1 KB to 65.5 KB after adopting it. It is not a replacement for `UseStaticFiles()` — that middleware is still required for anything served from disk, an embedded resource, or otherwise not knowable at build time. The two serve different asset populations, not competing versions of the same thing.

Here's the decision that resolves the four-way choice, worth internalizing as a habit rather than a lookup table:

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

And here's the render sequence for a single page that pulls together all four — a layout, a partial, a view component, and a custom tag helper — so you can see who calls whom and, critically, who's allowed to do their own data fetching versus who is handed data by someone else:

```mermaid
sequenceDiagram
    participant Browser
    participant Page as SomePage.cshtml
    participant Layout as _Layout.cshtml
    participant VC as PriorityListViewComponent
    participant DB as Injected service

    Browser->>Page: GET request routed here
    Page->>Page: OnGet populates PageModel<br/>with data the page itself needs
    Page->>Layout: render inside @RenderBody()
    Layout->>Layout: render nav, footer, shared chrome
    Page->>Page: <partial name="_ItemCard" model="item" /><br/>(uses data page already has, no fetch)
    Page->>VC: <vc:priority-list max-priority="999" />
    VC->>DB: InvokeAsync queries its own dependency
    DB-->>VC: data the page never touched
    VC-->>Page: rendered fragment HTML
    Page->>Page: <span asp-highlight="urgent">...</span><br/>(tag helper transforms this element)
    Page-->>Browser: one complete HTML response
```

## The workflow (copy this)

1. Find the duplicated UI and ask, first, whether it's whole-page chrome (nav, footer, `<head>`) — if so, that belongs in `_Layout.cshtml`, referenced via `Layout = "_Layout";` in a `_ViewStart.cshtml` positioned at or above every folder that should inherit it.
2. If a specific page needs to inject something extra into the layout — almost always a page-specific script — add a named `@RenderSection("Name", required: false)` call to the layout and a matching `@section Name { ... }` block on the page that needs it. Leave `required: false` unless you genuinely want every page using that layout to be forced to supply the section.
3. For markup-only fragments where the caller already holds the model, extract a partial view (a `.cshtml` file with no code-behind, conventionally prefixed `_`) and render it with `<partial name="_Name" model="theModel" />`. Do not reach for `Html.PartialAsync` in new code.
4. For a fragment that needs its own data — its own query, its own injected service — build a view component instead: a class with an `InvokeAsync` method and constructor-injected dependencies, plus its own small view. Invoke it as `<vc:kebab-case-name attr="value" />`.
5. For a repeated *behavior* riding on ordinary elements rather than a block of markup, write a custom tag helper and register its assembly with `@addTagHelper *, {AssemblyName}` in the relevant `_ViewImports.cshtml`.
6. Confirm `_ViewImports.cshtml` at or above the folder already carries `@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers` — without it, none of `<partial>`, `<vc:...>`, or `asp-for` render as anything but literal HTML attributes.
7. For each choice, say out loud why you picked it: "this is a partial because the caller already has the item," or "this is a view component because it has to look up its own recommendation data." If you can't say the reason in one sentence, you've probably picked the wrong primitive.

## Produce the artifact

Using a page you've already built (from an earlier rung, or a plausible one):

- Find the duplicated chrome across at least two pages and pull it into `_Layout.cshtml`, with `_ViewStart.cshtml` assigning it. Add one optional section — page-specific scripts is the natural choice — and use it from exactly one page, leaving other pages that don't need it untouched.
- Find a markup-only fragment (a card, a row, a summary block) that some page already has the data for, and extract it into a partial referenced with `<partial>`.
- Find — or invent — a fragment that needs its own data unrelated to what the hosting page already loaded (a "recently viewed" list, a notification count, anything that would otherwise require the page to fetch data purely to hand it down). Convert it into a view component with a constructor-injected dependency.
- Write one small custom tag helper that replaces a bit of markup you're repeating as an *attribute*, not a block — something like a conditional CSS class or a formatted timestamp — and use it on at least two elements.
- For each of the four, write one sentence stating why that primitive and not one of the other three. That sentence is the actual deliverable; the code is the proof you can back it up.

## Pitfalls

- **Building a "partial" that quietly expects its caller to have already fetched three unrelated things.** This is the single most common misuse of the four primitives. A partial that renders a "related products" block but expects the caller to pass in a `List<Product>` it fetched *just for this* is not really a partial — it's a view component wearing a partial's clothes, and every future caller now has to remember to do that fetch, correctly, every time.
- **Reaching for a view component when a partial would do.** The opposite failure: wrapping a purely markup-only fragment in a full view component class because "that's what the other fragments in this codebase use," when the caller already had everything needed. This adds ceremony — a class, a folder convention, an `InvokeAsync` — for no benefit, and it's worth resisting the same way you'd resist any unnecessary abstraction.
- **Making a section `required: true` (or omitting `required: false`) on a layout most pages don't need to fill.** Every page using that layout is now forced to define the section or the render throws. Reserve `required: true` for the rare case where the section genuinely can't be optional; default to `required: false`.
- **Forgetting that `_ViewStart.cshtml` and `_ViewImports.cshtml` apply by folder position, not by explicit reference.** Moving a `.cshtml` file into a different folder can silently change which layout it inherits or which tag helpers are in scope, because nothing in the moved file itself declares that dependency — it was always implicit, coming from wherever the file happened to sit in the tree.
- **Writing `Html.PartialAsync` or `Html.RenderPartialAsync` in new code out of habit.** It still works, but it's the pre-2.1 form. Use the `<partial>` tag helper unless you have a specific reason (streaming render behavior, for instance) to reach for the older helper-method form.
- **Assuming `MapStaticAssets()` replaces `UseStaticFiles()`.** They serve different populations of files — build-time-known assets versus anything else, including disk-served files added after build and embedded resources. Dropping `UseStaticFiles()` because the app also calls `MapStaticAssets()` will quietly 404 assets that were never in the build-time-known set.
- **Treating a custom tag helper as the right tool for a block of repeated markup.** Tag helpers are for behavior on an element you're already writing. If what's repeating is a chunk of markup with its own structure — a card, a list item, a summary box — that's a partial or a view component, not a tag helper.

## Terms used

- **Layout** — the shared page frame (`_Layout.cshtml`), containing `@RenderBody()` as the slot where a using page's content is injected; assigned via `Layout = "_Layout";`, typically set once in `_ViewStart.cshtml` rather than per-page.
- **Section** — a named, optional slot in a layout, declared with `@RenderSection("Name", required: false)` and filled from a page with `@section Name { ... }`; used almost exclusively for page-specific script blocks that must load after shared scripts.
- **`_ViewStart.cshtml`** — a conventionally-named file that runs setup code (typically assigning `Layout`) for every Razor file in and beneath its folder, applied hierarchically; identical mechanism in MVC and Razor Pages.
- **`_ViewImports.cshtml`** — a conventionally-named file that applies shared directives (`@using`, `@addTagHelper`) for every Razor file in and beneath its folder, applied hierarchically; identical mechanism in MVC and Razor Pages.
- **Partial view** — a markup-only `.cshtml` fragment with no code-behind, rendered by its caller via `<partial name="_Name" model="..." />`; cannot fetch its own data, only render what it's handed.
- **View component** — a class-plus-view pair with its own `InvokeAsync` method and constructor-injected dependencies, able to fetch or compute its own data independent of the calling page; invoked as `<vc:kebab-case-name attr="value" />`.
- **Tag helper** — a C# class that participates in how an HTML element renders inside Razor markup, adding attributes, wrapping content, or transforming the element; `asp-for`, `<partial>`, and `<vc:...>` are all built-in examples, and a custom one is registered via `@addTagHelper *, {AssemblyName}`.
- **Layout/partial lookup walk** — the process by which the Razor engine resolves a layout or partial name, checking the current folder and then walking upward through a conventional shared location (`Pages/Shared/` or `Views/Shared/`) at each level until a match is found.
- **`MapStaticAssets()`** — the current template default for serving build-time-known static assets with compression, content-hash ETags, and fingerprinting; does not replace `UseStaticFiles()`, which remains required for assets not known at build time.

## Going deeper

- The `_ViewStart.cshtml` / `_ViewImports.cshtml` hierarchy and the `@page` mechanics that distinguish a page from a view were introduced in [./L02-razor-pages-page-model-and-handlers.md](./L02-razor-pages-page-model-and-handlers.md).
- Every primitive in this lesson works identically whether it's reached from a Razor Page or an MVC view — that shared-substrate point is made explicit when MVC's own view discovery (`Views/{Controller}/{Action}.cshtml`, `Views/Shared`) is covered in [./L06-mvc-controllers-actions-views-and-filters.md](./L06-mvc-controllers-actions-views-and-filters.md).
- View components and custom tag helpers both frequently need constructor-injected services and per-view data shaping — the discipline of designing that data deliberately, rather than passing entities straight through, is the subject of [./L09-viewmodels-mvvm-and-client-islands.md](./L09-viewmodels-mvvm-and-client-islands.md).
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this lesson against the rest of the ladder.
