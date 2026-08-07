# Razor Syntax and the Server-Render Model

> Read and write Razor: the @ transition, expressions, code blocks, control flow, @model/@using/@inject, HTML encoding by default, and the build-time compilation model with Hot Reload as the dev loop.

**Tier:** Beginner
**Lesson handle:** L01-razor-syntax-and-the-render-model

## Intuition

Picture a mail-merge letter template. You have a paragraph of English text with a few blanks in it — `Dear ____, your balance of $____ is due on ____` — and a spreadsheet of names, amounts, and dates. A program walks the spreadsheet, drops the right values into the blanks, and prints one finished letter per row. The person reading the letter never sees the template or the spreadsheet. They just get a sheet of paper with real words on it.

Razor is that mail-merge engine for HTML, and C# is the language that fills in the blanks. A `.cshtml` file is mostly HTML — literal text you'd write by hand — with little pockets of C# dropped in wherever you need something computed: a value from a database, a loop over a list of orders, an `if` that decides whether to show a "sale" badge. The `@` character is the signal that says "stop reading this as HTML, start reading this as C#." When the page runs, the engine walks through the file top to bottom, executes every pocket of C#, substitutes the results into the surrounding HTML, and hands back one finished document — like the letter, not the template.

That's the whole idea. Everything else in this lesson is vocabulary for how you mark where the blanks are and what kind of C# goes in them.

## What's actually happening

### The @ transition character

Razor's one core trick is a single symbol, `@`, that toggles the parser between "HTML mode" and "C# mode." Outside of an `@`, everything is literal markup, printed exactly as written. The instant the parser sees `@`, it switches into C# parsing and stays there until the C# construct it's parsing naturally ends — a semicolon, a closing brace, or (for a bare expression) the end of an identifier chain. Then it drops back into HTML mode automatically. You never explicitly "close" an `@`; the grammar of the C# you wrote tells the parser where to stop.

That single rule produces every syntax form in this lesson. Learn to read `@` as "the following token(s) are C#, and Razor is smart enough to know where that C# ends," and the rest is just cataloguing which C# constructs commonly show up after it.

### Implicit expressions

The simplest form is an implicit expression: `@` followed directly by a C# expression.

```
<p>Hello, @user.Name!</p>
<p>Item total: @(item.Price * item.Quantity)</p>
```

`@user.Name` evaluates the expression, converts the result to a string, and writes it into the output in place. Razor's implicit-expression parsing is intentionally conservative — it consumes a dotted identifier chain (`user.Name`, `order.Customer.Address.City`) but stops at things like a bare parenthesized sub-expression with operators inside it, because that would be ambiguous with plain text. That's why the second example wraps the expression in parentheses: `@(item.Price * item.Quantity)`. The parentheses are explicit expression syntax — they tell Razor "everything inside here, however complex, is the C# expression; evaluate the whole thing and print the result." You'll reach for explicit expressions any time you have arithmetic, string concatenation, or a ternary that would otherwise confuse the parser about where the C# stops and the HTML resumes.

### Code blocks

Sometimes you don't want to print a value — you want to run a statement, like declaring a local variable, that doesn't itself produce output. That's a code block: `@{ ... }`.

```
@{
    var greeting = "Welcome back";
    var itemCount = Model.Cart.Items.Count;
}
<p>@greeting, you have @itemCount item(s) in your cart.</p>
```

Inside `@{ }`, you're writing ordinary C# statements — full lines with semicolons, not something Razor evaluates and prints. Nothing inside the block is emitted to the page unless you separately write an `@expression` or drop back into literal HTML. Think of a code block as a scratch pad: it's where you stage values, call helper methods, or compute a flag you'll test in an `@if` a few lines down.

### Control flow: @if, @foreach, @switch

Because Razor pockets contain real C#, ordinary control-flow statements work the same way they do in a method body — you just prefix the keyword with `@` when you're transitioning from HTML into it, and any HTML nested inside the block is parsed back into HTML mode automatically.

```
@if (Model.Orders.Count == 0)
{
    <p>You have no past orders.</p>
}
else
{
    <ul>
        @foreach (var order in Model.Orders)
        {
            <li>Order #@order.Id — @order.Total.ToString("C")</li>
        }
    </ul>
}
```

Notice the nesting: the `@foreach` block is C#, but the `<li>` inside it is HTML again, and `@order.Id` inside that `<li>` transitions back to C# for just that expression. Razor is tracking a stack of "which mode am I in" as it descends through the braces and tags — that's what lets you freely interleave markup and logic without ever writing a print statement by hand. `@switch` works the same way for multi-branch logic:

```
@switch (Model.Status)
{
    case OrderStatus.Pending:
        <span class="badge badge-warning">Pending</span>
        break;
    case OrderStatus.Shipped:
        <span class="badge badge-success">Shipped</span>
        break;
    default:
        <span class="badge badge-secondary">Unknown</span>
        break;
}
```

### @model

`@model` (lowercase, at the top of the file) is a directive — a Razor-specific instruction, not a printed expression — that declares the strongly-typed shape of data this view expects to receive. Once declared, `Model` (capitalized, the property Razor generates for you) refers to whatever instance was actually passed in when the page was rendered.

```
@model CustomerOrderViewModel

<h1>@Model.CustomerName</h1>
```

The distinction matters: `@model Foo` is a compile-time declaration ("this file's `Model` property has type `Foo`"), and `Model.Property` is a run-time read of the actual object handed to this render. If you write `@model` and then try to read a property that doesn't exist on that type, that's a compile error, caught before the app ever ships — which is a big part of why the build-time compilation model (below) is worth caring about.

### @using and @inject

`@using` is the same thing you already know from the top of a `.cs` file — it brings a namespace into scope for the rest of the file (or, when placed in a shared `_ViewImports.cshtml`, for every view under that folder tree) so you can reference types without fully qualifying them.

`@inject` pulls a service out of dependency injection and exposes it as a typed property you can use directly in the view:

```
@inject IDateTimeProvider Clock

<p>Rendered at @Clock.Now.ToString("t")</p>
```

Reach for `@inject` sparingly — it's a legitimate escape hatch for view-only concerns like formatting helpers or feature-flag checks, not a way to smuggle business logic into a template. If you find a view injecting five services and making decisions with them, that's usually a sign the decision belongs in the page/controller class instead, one rung up the composition ladder covered later.

### @functions

`@functions { ... }` lets you define members — methods, local helper types — that become part of the generated class for this view, rather than statements that run inline during rendering.

```
@functions {
    private string FormatMoney(decimal amount) => amount.ToString("C");
}

<p>Total: @FormatMoney(Model.Total)</p>
```

The difference from a code block is intent: a `@{ }` block runs top-to-bottom as the page executes, like the body of a method. A `@functions` block declares things you can call from anywhere else in the file — closer to declaring a private method on a class, which is literally what's happening under the hood (more on that in the next section).

### Comments

Razor has its own comment syntax, `@* ... *@`, distinct from both HTML comments (`<!-- -->`) and C# comments (`//`, `/* */`). The distinction is not cosmetic:

```
@* This comment is stripped by Razor before rendering — never reaches the browser *@
<!-- This comment IS sent to the browser and visible in view-source -->
```

An HTML comment still gets evaluated for any `@` expressions inside it and ends up in the response the browser receives — anyone can view-source and read it. A Razor comment is removed during compilation and never appears in the output at all. If you're leaving a note for the next developer about *why* some markup looks the way it does, `@* *@` is usually what you want; you're not trying to ship that note to every client that loads the page.

### HTML encoding is the default, and that default is a security feature

Here is the detail that matters more than any of the syntax above: when you write `@expression` in a text position, Razor HTML-encodes the result before writing it out. Characters like `<`, `>`, and `&` get turned into their escaped entity forms (`&lt;`, `&gt;`, `&amp;`) automatically, every single time, with no extra code from you.

Concretely: if `Model.Comment` is `<script>alert('hi')</script>`, then `@Model.Comment` in your view does not inject a live `<script>` tag into the page. It prints the literal, inert text `<script>alert('hi')</script>` on screen — the tag characters have been escaped so the browser treats them as text, not markup. This is what stands between "user typed something into a form" and "that user's browser-executable script runs on every other visitor's screen" — a class of vulnerability called cross-site scripting (XSS). Automatic encoding means the *safe* behavior is also the *default, zero-effort* behavior: you have to actively opt out to get unsafe behavior, rather than actively opt in to get safe behavior. That inversion is deliberate and it is the single most important fact in this lesson.

Sometimes you genuinely have a string that already contains real HTML you want rendered as HTML — content from a trusted rich-text editor, for instance, that was already sanitized upstream. For that narrow case, Razor exposes an escape hatch: `Html.Raw(string)`, or returning something that implements `IHtmlContent` from a helper method, tells Razor "skip the encoding step, write these characters straight into the output as markup." This is not a shortcut to reach for because encoding is inconvenient — it is a deliberate, narrow override you use only when you have already established, through some other mechanism, that the content is safe to render unescaped. Every use of `Html.Raw` on a string that traces back to user input, unsanitized, is a potential XSS hole. Treat it the way you'd treat disabling a compiler warning: it should be rare, and each instance should be defensible on inspection.

### The server-render mental model

This is the frame the rest of the ladder builds on, so it's worth being explicit about what does and doesn't happen.

A request arrives at the server. The framework locates the compiled Razor page or view class that handles it, and runs its C# — your `@{ }` blocks, your `@if`s, your `@foreach`s, whatever calls out to a database or a service. That C# executes exactly once, top to bottom, for this one request. As it executes, the engine is building up a single HTML string, interleaving the literal markup you wrote with the encoded results of every `@expression` it evaluated along the way. When execution finishes, that complete string is sent back over the wire as the HTTP response body. The browser receives it, parses it, and paints it. There is no ongoing connection between "the C# objects that existed while rendering" and "the DOM the browser is now displaying" — once the response is sent, the server-side objects are gone. If something on the page needs to change, the standard path is a whole new request, which runs the C# again from scratch and produces a whole new HTML string.

Contrast this with the mental model of a single-page application (SPA) framework, where the browser holds a live, structured representation of the UI in memory — a virtual DOM, or an equivalent — and the framework's job on every data change is to *reconcile*: diff the new desired state against the old rendered state and patch just the parts of the real DOM that changed, without a full page reload. That reconciliation loop is powerful, but it requires the browser to keep running framework code and holding framework state indefinitely, and it requires the server (or an API layer) to communicate in data, not in ready-made HTML.

Razor's server-render model has no reconciliation step because there is nothing on the client to reconcile against. The browser isn't holding a virtual anything — it's holding whatever HTML it was last given, full stop. This is simpler to reason about (the entire state of the page, at any moment, is "whatever HTML string the server most recently sent"), but it also means that anything resembling a live, in-place UI update needs a different mechanism layered on top — that's a topic for later in the ladder, not this lesson. For now, the model to internalize is: **request in, C# runs once, HTML string out, browser holds no framework state to reconcile.**

### Compiled at build time — and why runtime compilation is now the wrong default

Under the hood, a `.cshtml` file isn't interpreted line-by-line at request time the way a script might be. It's compiled into an ordinary C# class as part of your project's build — the literal HTML becomes calls that write string fragments, and your `@` pockets become the surrounding C# statements and expressions in that generated class's render method. By the time your app is running in production, "rendering a view" means "invoking a compiled method," not "parsing and interpreting a text file."

Historically, ASP.NET Core also offered an opt-in runtime compilation package (referenced via `Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation`, enabled with a call like `AddRazorRuntimeCompilation()`) that would recompile `.cshtml` files on the fly whenever they changed on disk, without a full rebuild. As of .NET 10, that package is obsolete: using it now emits compiler warning `ASPDEPR003`, and if your project treats warnings as errors, a build using it will fail outright. Microsoft's current guidance is to use build-time compilation for production — which you get by default, no configuration needed — and to rely on .NET Hot Reload for the fast edit-and-see-it-update loop during development instead. The docs don't name a specific future release where runtime compilation will be removed entirely, only that it's on that path — so if you inherit an older project that still references it, read that as "this needs to be migrated," not "this is a supported alternative path."

The reason this isn't just a deprecation footnote is the second half of that guidance: runtime compilation and Hot Reload are not two options of equal standing — enabling runtime compilation actively **disables** Hot Reload. They solve overlapping problems (both exist to let you see `.cshtml` changes without restarting the app) but Hot Reload is the modern mechanism, integrated with your build and your IDE/CLI dev loop, while runtime compilation is the older mechanism it superseded. Reaching for the obsolete package doesn't just mean carrying a deprecation warning — it means giving up the newer, better tool to get a worse version of the same convenience.

## The workflow (copy this)

1. Start every `.cshtml` file's data contract with `@model` if the view expects a specific type. Put it on the first line — the compiler needs it before anything else references `Model`.
2. Add `@using` (or rely on a shared `_ViewImports.cshtml`) for any namespace you reference by short name. Add `@inject` only for services the view itself needs to read from, not to smuggle in business logic.
3. Write your markup as plain HTML. Reach for `@` only at the exact point you need computed content or a control-flow decision — implicit expressions (`@value`) for simple reads, explicit expressions (`@(expr)`) for anything with operators, `@{ }` for staging statements, `@if`/`@foreach`/`@switch` for branching and iteration.
4. Default to letting `@expression` HTML-encode everything. Do not reach for `Html.Raw` or `IHtmlContent` unless you can point to specifically why this string is already safe to render unescaped — and say so in a comment when you do.
5. Use `@* *@` for notes you don't want shipped to the browser; use `<!-- -->` only for the rare case where you actually want the comment visible in view-source.
6. During development, edit and save — let Hot Reload push the change into the running app. Don't add runtime compilation to "make edits show up faster"; that trades away Hot Reload for an obsolete, warning-emitting package.
7. Before shipping, do a normal build. If it succeeds, your `.cshtml` files are now compiled C# classes sitting in your output assembly, not text files the server will re-parse per request.

## Produce the artifact

A minimal but complete Razor view exercising every construct in this lesson:

```
@model ProductViewModel
@using MyApp.Formatting
@inject IDateTimeProvider Clock

@* Page-level comment: this view assumes Model.Reviews is already sorted newest-first *@

@{
    var hasDiscount = Model.OriginalPrice > Model.Price;
}

<h1>@Model.Name</h1>

@if (hasDiscount)
{
    <p class="price">
        <s>@Model.OriginalPrice.ToString("C")</s>
        @Model.Price.ToString("C")
    </p>
}
else
{
    <p class="price">@Model.Price.ToString("C")</p>
}

<h2>Reviews</h2>
@switch (Model.Reviews.Count)
{
    case 0:
        <p>No reviews yet.</p>
        break;
    default:
        <ul>
            @foreach (var review in Model.Reviews)
            {
                <li>@review.Rating/5 — @review.Text</li>
            }
        </ul>
        break;
}

<footer>Page generated @Clock.Now.ToString("f")</footer>

@functions {
    // Reserved for view-local helpers only; keep real logic out of the view.
}
```

Read it top to bottom and narrate what each transition does: `@model` fixes the compile-time type; `@using`/`@inject` bring in a namespace and a service; the `@* *@` comment vanishes before it reaches the browser; the `@{ }` block computes `hasDiscount` without printing anything; `@if`/`else` picks which price markup to emit; `@switch` picks between "no reviews" and a rendered list, with a nested `@foreach` and an implicit expression per review; and every `@Model...` / `@review...` read is HTML-encoded automatically, with no manual escaping written anywhere in this file. That's the whole grammar.

## Pitfalls

**Reaching for `Html.Raw` out of convenience, not necessity.** The moment `@Model.Description` looks wrong because it's showing literal `&lt;b&gt;` instead of bold text, the tempting fix is to wrap it in `Html.Raw` and move on. Stop and ask where that description came from. If it's user-submitted, that fix just opened an XSS hole — a submitted description of `<img src=x onerror=alert(document.cookie)>` will now execute in every visitor's browser. The correct fix is almost always either: sanitize the content upstream and store it already-safe, or don't allow HTML in that field at all. `Html.Raw` should be a decision you make once, with a clear justification, on the small number of fields you've explicitly verified are safe — not a habit you reach for whenever encoding gets in the way.

**Confusing an HTML comment with a Razor comment.** `<!-- @Model.InternalNotes -->` still evaluates the expression and still ships the result to the browser inside an HTML comment — anyone reading view-source sees it. If a note (internal debugging info, a TODO, a reason some markup is weird) isn't meant for the client, it needs `@* *@`, not `<!-- -->`.

**Forgetting that `@` in implicit-expression form stops at the first ambiguous character.** Writing `@item.Price * item.Quantity` unparenthesized doesn't do what it looks like it does — Razor's implicit-expression parser reads `@item.Price` as the expression and then treats ` * item.Quantity` as literal HTML text, silently printing it verbatim next to the price. If output looks like `$19.99 * item.Quantity` on the page instead of the multiplied total, that's this bug. Wrap the whole thing in `@(...)`.

**Enabling `AddRazorRuntimeCompilation()` to solve a slow feedback loop.** This was the standard answer in older tutorials and Stack Overflow threads, and it's now the wrong one — it emits an obsolete-API warning (`ASPDEPR003`), breaks a `TreatWarningsAsErrors` build outright, and, worse, disables the Hot Reload dev-loop that already solves the problem it was meant for. If edits aren't showing up during development, check that Hot Reload is actually running rather than reaching for the old package.

**Mixing up `@model` and `Model`.** `@model Foo` (lowercase, directive, top of file, no `@Model` usage next to it) declares the type. `Model` (capitalized, used anywhere else in the file body, no leading `@` needed inside an already-C# context, or with the leading `@` when transitioning from HTML) is the actual instance at render time. Writing `@Model Foo` where you meant `@model Foo` is a compile error waiting to teach you the difference the hard way.

## Terms used

- **Transition character (`@`)** — the symbol that switches the Razor parser between literal-HTML mode and C#-expression/statement mode; where the C# construct that follows it naturally ends is where the parser automatically switches back.
- **Implicit expression** — `@` followed directly by a simple dotted C# expression (e.g. `@user.Name`), printed HTML-encoded in place.
- **Explicit expression** — `@(...)`, used when the expression contains operators or anything else that would confuse the simpler implicit-expression parsing.
- **Code block (`@{ }`)** — a region of ordinary C# statements that execute but do not themselves print anything, used for staging local variables or logic before you use them elsewhere in the file.
- **Directive** — a Razor-specific instruction like `@model`, `@using`, `@inject`, or `@functions` that configures the generated class rather than producing output at that point in the markup.
- **`@model`** — declares the compile-time type of the `Model` property for this view.
- **`Model`** — the generated property holding the actual object instance passed to this render at request time.
- **`@inject`** — pulls a service from dependency injection and exposes it as a typed property usable directly in the view.
- **`@functions`** — declares members (methods, helper types) that become part of the view's generated class, callable from anywhere in the file, as opposed to statements that run inline.
- **HTML encoding** — converting characters with special meaning in HTML (`<`, `>`, `&`, etc.) into escaped entity forms so a browser renders them as literal text rather than interpreting them as markup; Razor does this automatically for every `@expression` printed in a text position.
- **Cross-site scripting (XSS)** — a vulnerability class where unescaped user-controlled content is rendered as live markup/script and executes in another user's browser; automatic HTML encoding is the primary defense Razor provides by default.
- **`Html.Raw` / `IHtmlContent`** — the deliberate escape hatch that tells Razor to write a string into the output without HTML-encoding it; appropriate only for content already established as safe.
- **Reconciliation** — the SPA-framework concept of diffing a new desired UI state against previously rendered client-side state and patching only what changed; explicitly does not apply to Razor's server-render model, which has no persistent client-side framework state to diff against.
- **Build-time compilation** — the default and current model where `.cshtml` files are compiled into C# classes as part of the normal project build, before the app ever runs a request.
- **Razor runtime compilation** — an opt-in package (`Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation`, `AddRazorRuntimeCompilation()`) that recompiled views on the fly at request time; obsolete as of .NET 10 (`ASPDEPR003`), and known to disable Hot Reload while active.
- **.NET Hot Reload** — the current mechanism for seeing `.cshtml` (and C#) edits reflected in a running app during development, without a full manual rebuild-and-restart, and without giving up build-time compilation.

## Going deeper

The next lesson, [L02 — Razor Pages: @page, PageModel, and Handlers](./L02-razor-pages-page-model-and-handlers.md), builds directly on the render model established here: it takes the "request in, C# runs once, HTML out" cycle and shows how Razor Pages structures the C# side of that cycle into a `PageModel` class with named handler methods, rather than a single unstructured code block at the top of the file. Everything about `@model`/`Model` in this lesson carries over unchanged — Razor Pages just gives you a proper class to put that logic in.

For the composition primitives briefly gestured at here (breaking a big view into reusable pieces), see [L05 — Layouts, Sections, Partials, View Components, Tag Helpers](./L05-layouts-partials-view-components-tag-helpers.md). For the point where the server-render model in this lesson meets a client-side interactive island and the mental model genuinely does shift, see [L09 — ViewModels, MVVM's Real Home, and Client Islands](./L09-viewmodels-mvvm-and-client-islands.md).
