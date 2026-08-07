# Razor Pages: @page, PageModel, and Handlers

> Wire up Razor Pages, understand that @page is what makes a file a page, master file-system routing and route template overrides, and write On{Verb}[Handler][Async] handlers including named handlers and redirects.

**Tier:** Beginner
**Lesson handle:** L02-razor-pages-page-model-and-handlers

## Intuition

Picture two file cabinets in the same office. One cabinet holds forms — printed sheets with a stamp in the corner that says "THIS IS A FORM, PROCESS ME." The other holds reference sheets — the same kind of paper, same folders, same filing structure, but no stamp. A clerk walking past can't tell them apart by folder location, by filename, by content style, or by which drawer they're in. The *only* thing that separates a form from a reference sheet is that stamp.

That's the entire relationship between a Razor Page and an ordinary Razor view. Both are `.cshtml` files. Both can live in nested folders. Both can use the same syntax you learned in L01 — the `@` transitions, the C# blocks, the HTML mixed in. The stamp is one directive at the top of the file: `@page`. If it's there, the file is a self-contained, routable, directly-requestable page with its own handler class behind it. If it's not there, the file is a view — inert markup that only renders when something else (a controller action, or another page) asks for it. Same cabinet, same folders, same paper. One stamp changes everything about how the framework treats the file.

Once you've filed a form under `@page`, the building itself organizes your mail room for you. Drop a file at `Pages/Store/Contact.cshtml` and the framework doesn't make you write a route for it — the folder path *is* the route, `/Store/Contact`, for free. That's file-system routing, and it's the second big idea this lesson covers: a convention so strong that most of the time you never touch a route table at all. You only reach for an explicit route template on the `@page` directive when the convention doesn't say what you want — a numeric ID segment, an optional handler name, or an address that lives somewhere entirely different from where the file sits on disk.

And once a request lands on a page, something has to decide *what to do* — was this a browser just asking to see the page, or a form submission with data attached? Razor Pages answers that with another naming convention: methods named `OnGet`, `OnPost`, `OnPostDelete`, and so on, matched to the HTTP verb and, optionally, a handler name carried in the request. Learn the convention once and you can read the intent of any handler method just from its name, the same way you can read a form letter's purpose just from its subject line.

## What's actually happening

**Wiring it up.** A Razor Pages app needs two lines in the application's startup code before any of this works. `builder.Services.AddRazorPages();` registers the services Razor Pages needs — model binding, page discovery, the Razor rendering engine tied into the pages pipeline. `app.MapRazorPages();` tells the routing system to actually look at the `Pages` folder and turn `@page`-marked files into reachable endpoints. Without the first line, the services aren't there to be found. Without the second, the services exist but nothing routes to them. Both are required; neither substitutes for the other.

**The one rule that matters more than any other in this lesson.** A `.cshtml` file becomes a Razor Page if and only if its very first line is the `@page` directive. That's it. That's the whole distinction. There is no separate file extension for pages versus views, no special folder name that flips a switch, no attribute you apply somewhere else. `@page` must be the first directive in the file — before `@model`, before anything else meaningful. A `.cshtml` file *without* `@page` is a regular Razor view: something a controller renders, or something a page includes as a partial, but never something a browser can navigate to directly by URL and have it stand on its own the way a page does. Keep this front of mind every time you look at a `.cshtml` file in a Razor Pages project: check the top line first. That single line is the entire answer to "is this a page or a view."

**File-system routing.** Razor Pages derives a file's URL from its path underneath the `Pages` folder, which acts as the routing root. `Pages/Store/Contact.cshtml` becomes reachable at `/Store/Contact`. `Pages/Index.cshtml` becomes `/` (or `/Index`, which the framework treats as equivalent to the root for index files). There's no route table to maintain by hand for the common case — you create a folder, you create a file, the URL exists. This is the same convention-over-configuration instinct you may recognize from other frameworks that map folders to routes, except here it's baked into the ASP.NET Core routing system itself, not layered on by a third-party tool.

**Overriding the convention with a route template.** File-system routing is a default, not a cage. The `@page` directive accepts a route template string, and when you supply one, it appends to (or in some forms replaces) the file-derived route:

- `@page "{id:int?}"` — adds an optional integer route parameter after the file's own path segment. A page at `Pages/Store/Details.cshtml` with this directive becomes reachable at both `/Store/Details` and `/Store/Details/7`, with `7` available as a route value the handler can bind.
- `@page "{handler?}"` — adds an optional route segment that carries a handler name, letting the handler be selected from the URL path itself rather than a query string.
- `@page "/Some/Other/Path"` — a route starting with `/` is treated as relative to the app root and effectively relocates the page's address to wherever you specify, regardless of where the file sits inside `Pages`.
- `@page "~/..."` — the `~/` prefix is the app-root-relative form used elsewhere in ASP.NET Core (you'll see the same prefix on asset paths); on `@page` it anchors the route the same way the leading-slash form does.

The mental model: file location decides the *default* route, and the string on `@page` is where you go to say "no, put it somewhere else" or "add a parameter segment here."

**The PageModel and @model.** A Razor Page's logic doesn't have to live inline in the `.cshtml` file — and for anything beyond the trivial, it shouldn't. The common pattern is a code-behind class that derives from `PageModel`, conventionally named after the page with a `.cshtml.cs` extension (`Contact.cshtml.cs` behind `Contact.cshtml`). The `.cshtml` file connects to it with `@model` naming the PageModel type, giving the markup strongly-typed access to whatever properties and handler results that class exposes. This is the same `@model` directive you'd use in a plain MVC view to type it against a view model — the mechanism is identical, only the class it's pointing at (a `PageModel` subclass) is specific to pages.

**Handler methods: the `On{Verb}[HandlerName][Async]` convention.** Once a request is routed to a page, the framework has to pick which method on the PageModel actually runs. It does this by name, following a pattern:

- `OnGet` — runs for a GET request with no named handler.
- `OnPostAsync` — runs for a POST request with no named handler (the `Async` suffix is a convention for async methods; the framework recognizes and awaits it, and it's stripped when matching the verb/handler name).
- `OnPostJoinListAsync` — runs for a POST request that specifies the handler name `JoinList`.

That third one is where "named handlers" come in, and they exist because a single page frequently needs to handle more than one distinct action — a page with both a "Save Draft" button and a "Submit" button, say, each needing different logic, but both submitting to the same page. You invoke a named handler in one of two ways: from a form tag, `asp-page-handler="JoinList"` (a tag helper attribute that rewrites the form's action URL to include the handler), or directly in a URL as a query string, `?handler=JoinList`. Both roads lead to the same method, `OnPostJoinListAsync`, being selected instead of the plain `OnPostAsync`.

One more wrinkle worth knowing: `OnHead` falls back to `OnGet` when it isn't defined. A HEAD request is supposed to run the same logic as GET but return only headers, no body — and rather than making you write a duplicate handler for a verb you'll rarely think about, the framework quietly reuses your `OnGet` if you never wrote an `OnHead`.

**Producing a result: `Page()`.** Inside a handler, the most common return value is `Page()` — it tells the framework "render this page's own view using the current state of the PageModel." It's the Razor Pages equivalent of `View()` in MVC (which you'll meet properly in L06): both mean "render the markup that belongs to me, right now, with whatever I've got."

**Navigation: `RedirectToPage`.** When a handler's job is done and the next move is to send the browser somewhere else — the classic case being finishing a POST and redirecting to a fresh GET, which you'll dig into properly in L07 — the tool is `RedirectToPage`, and it accepts page references in several shapes:

- `RedirectToPage("./Index")` — relative to the *current folder*. The `./` means "a sibling of the page issuing this redirect."
- `RedirectToPage("../Index")` — relative but one folder up from the current page.
- `RedirectToPage("/Index")` — absolute, rooted at the `Pages` folder itself, regardless of where the redirecting page lives.
- `RedirectToPage("./Index", new { area = "..." })` — pass an `area` value in the route-values object to target a page inside an ASP.NET Core area (a way of partitioning an app into self-contained sections, each with its own `Pages`/`Views` subtree — worth knowing the term exists, not something you need to master here).

The relative forms (`./`, `../`) matter because Razor Pages projects tend to be organized into folders by feature (`Pages/Store/`, `Pages/Account/`), and writing "the Index page next to me" is more robust to reorganization than hard-coding an absolute path every time.

**`_ViewImports.cshtml` and `_ViewStart.cshtml`: hierarchical shared setup.** Two conventionally-named files let you avoid repeating boilerplate on every page:

- `_ViewImports.cshtml` typically declares a default namespace and brings in tag helpers with a line like `@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers` — without this, the `asp-*` attributes you'll use constantly (`asp-page-handler` among them) simply wouldn't be recognized as tag helpers by any page in scope.
- `_ViewStart.cshtml` typically sets `Layout = "_Layout"`, giving every page in scope a default layout without each one having to state it.

Both files apply *hierarchically*: one placed at the root of `Pages` affects every page underneath it, and a copy placed deeper in a subfolder layers on top of (or overrides) the root one for just that subtree. This lets a feature folder opt into a different layout or extra imports without disturbing the rest of the app. And — worth saying plainly, because it's easy to assume these are page-specific — both files work exactly the same way in an MVC project's `Views` folder. There's nothing Razor-Pages-specific about `_ViewImports.cshtml` or `_ViewStart.cshtml`; they're a Razor-view-engine convention that both approaches to server rendering share.

Here's the full round trip, from the first GET through a form POST to a named handler, followed by the redirect-and-refetch that closes the loop:

```mermaid
sequenceDiagram
    participant Browser
    participant Router
    participant Page as JoinPage.cshtml
    participant Model as JoinPageModel

    Browser->>Router: GET /Event/Join
    Router->>Page: match route to @page file
    Page->>Model: invoke OnGet
    Model-->>Page: return Page()
    Page-->>Browser: render HTML form

    Browser->>Router: POST /Event/Join?handler=JoinList
    Router->>Model: invoke OnPostJoinListAsync
    Model-->>Model: process submission
    Model-->>Browser: RedirectToPage("./Index")

    Browser->>Router: GET /Event/Index
    Router->>Page: match route to Index.cshtml
    Page-->>Browser: render confirmation
```

And here's how the folder tree under `Pages/` maps to routes by default, with the branch showing where an explicit route template on `@page` steps in and overrides the file-derived path:

```mermaid
flowchart TD
    Root["Pages/"] --> Index["Pages/Index.cshtml"]
    Root --> Store["Pages/Store/"]
    Store --> Contact["Pages/Store/Contact.cshtml"]
    Store --> Details["Pages/Store/Details.cshtml<br/>@page &quot;{id:int?}&quot;"]

    Index -->|"file-system default"| R1["/  (or /Index)"]
    Contact -->|"file-system default"| R2["/Store/Contact"]
    Details -->|"template appends {id:int?}"| R3["/Store/Details<br/>/Store/Details/7"]

    Details -.->|"if instead @page were<br/>&quot;/Some/Other/Path&quot;"| R4["/Some/Other/Path<br/>(overrides file location entirely)"]

    style R4 stroke-dasharray: 5 5
```

## The workflow (copy this)

1. Confirm wiring exists: `builder.Services.AddRazorPages();` and `app.MapRazorPages();` in the application's startup code.
2. Create the file under `Pages/`, in a folder structure that matches the URL you want by default (e.g. `Pages/Store/Contact.cshtml` for `/Store/Contact`).
3. Make the very first line `@page`. If you need routing beyond the file-system default, put a route template string right after it — `@page "{id:int?}"`, `@page "/Some/Other/Path"`, etc.
4. Add `@model YourNamespace.ContactModel` naming a `PageModel`-derived class, and create that class (conventionally `Contact.cshtml.cs`).
5. In the PageModel, write `OnGet` (and `OnPostAsync` if the page has a form) using the `On{Verb}[HandlerName][Async]` naming convention. Add named handlers like `OnPostJoinListAsync` for any action that needs to be distinguished from the default POST.
6. In the markup, wire a form's submit button to a named handler with `asp-page-handler="JoinList"` when needed; otherwise a plain `<form method="post">` targets the unnamed `OnPostAsync`.
7. Return `Page()` to redisplay the current page, or `RedirectToPage(...)` — using `./`, `../`, or `/`-rooted page names — to move to another page after a handler finishes.
8. Confirm `_ViewImports.cshtml` (with the tag helper import) and `_ViewStart.cshtml` (with a default `Layout`) exist at or above the folder, so tag helpers and layout apply without repeating them per page.

One more view of the same process, this time as the states a single request passes through inside the framework rather than the messages that cross the network:

```mermaid
stateDiagram-v2
    [*] --> Routed
    Routed --> HandlerSelected: match verb + handler name
    HandlerSelected --> HandlerExecuting: invoke On{Verb}[Handler]Async

    HandlerExecuting --> ResultRendering: returns Page()
    HandlerExecuting --> Redirecting: returns RedirectToPage(...)

    ResultRendering --> Completed
    Redirecting --> Completed: 302 sent, new GET begins elsewhere

    Completed --> [*]
```

## Produce the artifact

Sketch, on paper or in a scratch file, the following for one real page in a project you're working on (or a plausible one, if you're studying ahead of any real project):

- The file path under `Pages/` and the URL it produces by file-system routing alone.
- Whether that default URL is good enough, or whether you'd add a route template on `@page` — and if so, exactly what template string and why (an optional ID? a handler segment?).
- The full list of handler method names the page needs, written out in `On{Verb}[HandlerName][Async]` form, one per distinct action the page supports (plain GET, plain POST, and any named handlers for extra buttons/actions).
- For each POST handler, what it returns on success (a `RedirectToPage(...)` — write out the exact relative or absolute form you'd use) and what it returns on failure (almost always `Page()`).

Writing this out before touching code is the same discipline as sketching a form's fields before building the database table behind it — it forces you to notice, for instance, that "the delete button" and "the save button" on one page are going to collide unless you give them named handlers.

## Pitfalls

- **Forgetting `@page` and being baffled that a file 404s.** If a `.cshtml` file under `Pages/` doesn't start with `@page`, it is not a page — no route exists for it, no matter how it's named or where it sits. The framework will not error loudly about this; the URL you expect to work will simply not resolve. Check the first line first, always.
- **Putting `@page` after `@model` or other directives.** The directive needs to be the first line of the file. Order matters here in a way it doesn't for most Razor syntax.
- **Expecting `OnPost` (no verb-specific handler name) to fire for a named-handler POST.** If a form posts with `asp-page-handler="JoinList"` or `?handler=JoinList`, the framework looks for `OnPostJoinListAsync` (or `OnPostJoinList`) specifically. If that method doesn't exist, you won't silently fall back to the plain `OnPostAsync` — you'll get a routing failure, because the handler name is part of what's being matched.
- **Confusing relative and absolute `RedirectToPage` forms and landing on the wrong page after a folder reorganization.** `"./Index"` and `"../Index"` are resolved relative to the *page issuing the redirect*, not relative to the app root. Moving the redirecting page into a different folder silently changes what a relative redirect points at. If you want a target that never moves regardless of where the caller lives, use the `/`-rooted absolute form.
- **Assuming a route template on `@page` fully replaces file-system routing rather than extending it.** A relative template like `"{id:int?}"` appends to the file-derived route; it's the leading-slash and `~/` forms that relocate the route entirely. Test the actual resulting URL rather than assuming.
- **Skipping `_ViewImports.cshtml` and then wondering why `asp-*` tag helper attributes render as inert HTML attributes instead of doing anything.** Without the `@addTagHelper` import in scope, the Razor engine doesn't recognize `asp-page-handler`, `asp-for`, and similar attributes as tag helpers — they just get written out literally as attributes on the HTML element, with none of their intended behavior.
- **Forgetting that `OnHead` quietly falls back to `OnGet`, and being surprised that a HEAD request runs GET logic (including any side effects that logic has).** If an `OnGet` handler does anything beyond fetching data for display, a HEAD request will trigger that same logic. This is a real reason to keep `OnGet` handlers side-effect-free — a discipline worth having regardless of this fallback, but the fallback makes the cost of ignoring it concrete.

## Terms used

- **PageModel** — the base class a Razor Page's code-behind class derives from, hosting the page's handler methods and the properties the markup binds to. Introduced here; you'll see it interact with model binding in L03.
- **Handler method** — a method on a PageModel following the `On{Verb}[HandlerName][Async]` naming convention, selected by the framework based on the request's HTTP verb and, optionally, a handler name from the route or query string.
- **Named handler** — a handler distinguished from the default by a name (`JoinList` in `OnPostJoinListAsync`), invoked via `asp-page-handler="JoinList"` or `?handler=JoinList`, used when a single page needs to support more than one distinct POST action.
- **File-system routing** — the convention by which a Razor Page's default URL is derived directly from its path under the `Pages` folder, with no explicit route registration required.
- **Route template** — the string argument to `@page` (or to MVC route attributes, covered in L06) that customizes or overrides the routing pattern for a page or action.
- **Area** — a way of partitioning an ASP.NET Core app into self-contained sections, each with its own `Pages` (or `Views`) subtree; referenced here only as a route-value target for `RedirectToPage`, not covered in depth in this lesson.
- **`_ViewImports.cshtml`** — a conventionally-named file that applies shared directives (namespace declarations, tag helper imports) hierarchically to every Razor file in and beneath its folder; identical in behavior for MVC `Views/` and Razor Pages `Pages/`.
- **`_ViewStart.cshtml`** — a conventionally-named file that runs shared setup code (typically assigning `Layout`) hierarchically for every Razor file in and beneath its folder; identical in behavior for MVC and Razor Pages.

## Going deeper

- Model binding — how form data and route values actually populate the properties on a PageModel, and the `[BindProperty]` opt-in rules that govern it — is the whole subject of L03.
- The POST-Redirect-GET pattern that `RedirectToPage` is most often used for, and how `TempData` carries a message across that redirect, is covered in L07.
- Composition tools that work identically inside a page's markup or a controller's view — layouts, sections, partials, view components, and tag helpers beyond the ones mentioned here — are covered in L05.
- The MVC alternative to a PageModel — controllers and actions, and when to reach for MVC instead of a page — is covered in L06.
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this lesson against the rest of the ladder.
