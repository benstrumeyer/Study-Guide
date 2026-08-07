# The Client Boundary: ViewModels, MVVM's Real Home, and Islands

> Design per-view presentation models deliberately, place MVVM honestly as a client-side .NET pattern that does not transfer to server rendering, and add JS or Razor-component islands with explicit contracts and known limits.

**Tier:** Expert
**Lesson handle:** L09-viewmodels-mvvm-and-client-islands

## Intuition

Imagine you run a restaurant with an open kitchen and a dining room, and every night a customer asks the same question: "why don't you just bring me the pot the soup was cooked in?" The pot has everything — the soup, the bone, the trimmings, the extra salt you added and then regretted, the ladle marks. It is the single source of truth about what happened in the kitchen. And you would never, ever put it on the table. What goes to the table is a bowl: exactly the soup, portioned for one person, garnished the way this dish is supposed to look, with none of the kitchen's internal mess visible. The bowl is not a smaller pot. It is a different kind of object, built for a different audience, and somebody in the kitchen made deliberate decisions about what goes in it and what stays behind.

That bowl is a view model. The pot is your domain entity — the `Order` with its `Customer` navigation property, its `LineItems` collection, its `InternalNotes` field that a warehouse worker wrote and a customer should never see. A view model is what you plate up for one specific page: exactly the fields that page needs, already formatted the way that page wants to show them, with nothing extra riding along by accident. You met a version of this idea back in L03, where binding straight to an entity let someone overpost an `IsAdmin` field nobody meant to expose. This rung asks the harder, more constructive question that overposting protection is the negative-space shadow of: not just "what must I keep users from writing," but "what should I deliberately choose to show, and how much effort do I spend transforming it?"

Here is the second, trickier thing this rung has to untangle, and the guide's own title practically dares you to get it wrong. There is a real, well-established, widely-taught pattern called **MVVM** — Model-View-ViewModel — and it has a real acronym-mate in this very sentence: "ViewModel." Surely, you might think, a Razor Pages or MVC app that uses "ViewModels" is doing MVVM on the server. It is not. MVVM is a specific mechanism — a view and a view-model object that stay synchronized *continuously*, for as long as the screen is open, through two-way data binding and change notifications — and that mechanism was built to solve a problem that a stateless HTTP request simply does not have. Think of it like this: MVVM is a marriage, with both partners checking in constantly and adjusting to each other in real time. A server-rendered "ViewModel" is a single letter, written once, sent once, and never checked again. Same word in the class name. Completely different relationship. Getting this distinction cleanly in your head is most of what this lesson is for.

The third idea follows naturally from the first two. Sometimes a page really does need that marriage — a live-updating chart, a drag-and-drop list, a form field that reacts to another field without a round trip. Bringing that in doesn't mean abandoning everything you've built through L01–L08. It means carving out one clearly bounded region of the page — an **island** — handing it a well-defined packet of data, and letting it do its interactive thing while the rest of the page stays exactly what it has always been: HTML rendered once by the server and forgotten. An island in a lake is still surrounded by the lake. You don't drain the lake to build one.

## What's actually happening

### View models: a deliberate translation layer, not a formality

A view model in server-rendered ASP.NET Core is an ordinary C# class — no base class required, no interface to implement, nothing framework-specific about its shape — whose job is to hold exactly what one view needs to render, in the shape that view wants it. You have already been building these without necessarily naming them: the input model from L03 that you introduced specifically to defeat overposting *was* a view model in the "input" direction. This rung asks you to be equally deliberate about the "output" direction — what you hand *to* a view to render, not just what you accept *from* a form.

The case for the extra class, stated plainly: an entity models what the database (or the domain) needs to be internally consistent — foreign keys, audit columns, nullable fields that make sense to a schema but not to a screen, a `Status` enum where the page wants a colored badge and a human sentence. A view often needs a computed value the entity doesn't have (a formatted currency string, an "is this overdue" boolean derived from two dates), needs to *combine* several entities into one screen's worth of content (an order summary page that draws from `Order`, `Customer`, and `ShippingAddress` all at once), and needs to *withhold* fields the entity carries but the screen has no business displaying. Passing the entity straight through either forces the Razor markup to do that computation and combination inline — scattering business-shaped logic into `.cshtml` files, which are a bad place for it to live and a worse place to unit test it — or it leaks fields nobody meant to expose, the rendering-side mirror image of the overposting problem.

The honest cost, and it is a real cost, not a rhetorical concession: every view model is a mapping you have to write and maintain. Three entities feeding one page means three sets of properties to copy across, by hand or through a mapping tool, and every time the entity shape changes you have a second place that might need to change with it. That mapping cost is exactly why "just pass the entity" is tempting on a simple page and exactly why it stops being tempting the moment a page gets awkward — spans multiple entities, needs formatting decisions, or needs to hide something. The judgment call is not "always build a view model" or "never build a view model." It's recognizing which pages are simple enough that the entity *is* the view's shape (a raw read-only detail page can sometimes get away with it) and which pages have diverged enough that pretending otherwise just moves the mess into the markup.

A concrete example worth holding in mind: a `Booking` entity has a `Status` column that's really just an integer-backed enum — `0`, `1`, `2` — because that's an efficient, stable thing for a database column to be. A booking summary view model, by contrast, might expose a `StatusLabel` string ("Confirmed", "Awaiting Payment") and a `StatusBadgeCssClass` string ("badge-success", "badge-warning"), computed once, in one place, by a mapping method you can unit test without spinning up a database or rendering a page. The entity stays the entity. The view gets exactly what it needs to paint pixels and nothing it has to figure out for itself.

### What MVVM actually is, and where it actually lives

MVVM names a specific machine, not a vague good habit of "having a class called ViewModel." The machine has three moving parts:

- **`INotifyPropertyChanged`** — an interface a ViewModel implements so that when one of its properties changes, it can raise an event saying so. Something is watching for that event.
- **Two-way data binding** — the UI framework's own machinery that both reads a ViewModel property to paint the screen *and* writes back to it when the user interacts (types in a box, checks a checkbox), keeping the two in sync continuously, for the entire lifetime of that screen.
- **Commands** — objects (not bare method references) that a UI framework binds a button or gesture to, so "the button is disabled" and "the button, when clicked, does X" can both be expressed on the ViewModel side without the view reaching into code-behind to wire up click handlers by hand.

Put together, that machine exists to solve one specific problem: a long-lived UI object graph (windows, controls, a screen that stays open for minutes or hours) needs to stay synchronized with a long-lived state object graph, without the view and the state having to know the details of each other's internals, and without a programmer hand-wiring "when this text box changes, update that field" for every single control on every single screen. This is genuinely valuable machinery — and it is machinery built for **client-side .NET UI frameworks**: WPF, WinUI, .NET MAUI, and Uno. Microsoft's own library for it, `CommunityToolkit.Mvvm` (current stable release 8.4.2 as of this writing), is explicitly UI-framework-agnostic within that world and source-generator-based — you decorate a field with an attribute and the generator writes the `INotifyPropertyChanged` boilerplate for you, and it gives you `ObservableObject` as the base class and `RelayCommand` / `AsyncRelayCommand` as the command types. All of that tooling assumes a screen that stays open and a ViewModel object that stays alive in memory, being mutated and observed, for as long as the user is looking at it.

Server-rendered ASP.NET Core has none of the three ingredients, and not by an oversight — by design, and for a reason you learned all the way back in L01. The server builds **one complete HTML string** and then forgets everything about that request. There is no long-lived ViewModel object sitting in server memory watching for property changes, because there is nothing on the server watching *anything* between requests — the object that built the response has usually already been garbage collected before the browser finishes painting the page. There is no two-way binding, because there is no continuous channel between the browser DOM and a server-side object; a form field's value only reaches the server at all when a full HTTP request carries it there, at which point rung 3's model binding reconstructs a fresh object from scratch — it does not update a living one. And there are no commands in the MVVM sense, because a button in server-rendered HTML is, at most, a `<form>` submit or an `asp-page-handler` target — a one-shot instruction to make a new request, not a bound object with its own enable/disable state that a ViewModel is quietly managing in the background.

So when a Razor Pages or MVC codebase names a class `OrderSummaryViewModel`, it means exactly the per-view DTO described in the section above — a plain class, built once per request, handed to the Razor engine once, and never touched again after the response is sent. That's a real and valuable pattern. It is also, precisely, *not* MVVM. The shared word is a historical accident of naming, not evidence of a shared architecture, and importing MVVM's other furniture — an `ObservableObject` base class, commands, a "ViewModel layer" that's supposed to notify anything — onto a server-rendered class is solving a synchronization problem that literally cannot occur in a request/response model, because there is no second moment in time for anything to have gotten out of sync.

```mermaid
flowchart LR
    subgraph CLIENT["Client-side .NET UI — MVVM genuinely applies"]
        direction TB
        V1["View (XAML)"] <-->|"two-way binding,<br/>continuous, screen stays open"| VM1["ViewModel<br/>INotifyPropertyChanged"]
        VM1 --> M1["Model / app state"]
    end
    subgraph SERVER["Server-rendered ASP.NET Core — MVVM does not apply"]
        direction TB
        M2["Domain entities"] --> MAP["Mapping code<br/>(you write this)"]
        MAP --> VM2["ViewModel<br/>= per-view DTO, built once"]
        VM2 -->|"one-way, once,<br/>then the object is gone"| V2["Rendered HTML"]
        V2 -->|"new full HTTP request<br/>if anything changes"| M2
    end
```

Notice the right-hand box has no arrow running back from the rendered HTML into the ViewModel the way the left-hand box has a two-way arrow between View and ViewModel. That missing return arrow is not a simplification for the diagram — it is the entire argument. There is nothing on the server left alive to receive it.

### The comparison, stated once, plainly

| | Client-side MVVM (WPF / WinUI / MAUI / Uno) | Server-rendered "ViewModel" (Razor Pages / MVC) |
|---|---|---|
| Lifetime | Long-lived; the same ViewModel instance persists while the screen is open | One request; built, rendered, discarded |
| Sync mechanism | `INotifyPropertyChanged` + two-way binding, continuous | None — a fresh HTTP request is the only way anything changes |
| "ViewModel" means | A stateful object the view observes and writes back into | A plain, disposable DTO shaped for one render |
| Commands | First-class bound objects (`RelayCommand`) with their own state | `<form>` posts / `asp-page-handler` targets — one-shot requests |
| Typical library | `CommunityToolkit.Mvvm` | None needed — it's just a class |

If you take one sentence out of this lesson, take this one: **a server-rendered "ViewModel" is a noun borrowed from MVVM, not an instance of MVVM.**

### When the page genuinely needs to be alive: islands

Everything above assumes the page is fine being "rendered once and forgotten." Plenty of pages are not fine with that — a dashboard that needs a live chart, a multi-step wizard that reacts instantly to a choice without a page reload, a drag-and-drop reorder list. The discipline this rung teaches is not "never do that." It's "do that on purpose, in a fenced-off region, with a contract you could hand to another team and they'd know exactly what crosses the fence." That fenced-off region is an **island**: a bounded chunk of an otherwise server-rendered page where something client-side takes over, surrounded on all sides by ordinary server-rendered HTML that behaves exactly as it has for the whole rest of this guide.

Two supported shapes for building one.

**Shape one: a JS or front-end-framework mount point.** The server renders the page as usual, and somewhere in that HTML it also renders a data payload — commonly as JSON inside a `<script type="application/json">` block, or as a `data-*` attribute on the element that will host the component. Client-side JavaScript then finds that element, reads the payload, and mounts whatever interactive component owns that region from that point forward. The critical discipline here is treating that payload the same way you'd treat any API response you version and document: a named, stable shape, not "whatever properties happened to be on the server object that render." If the server-side model backing that payload changes shape, the island's JavaScript breaks in exactly the way a client calling a versioned API would break if the API silently changed its response shape — which is the correct mental model to hold, because that is functionally what's happening. The server is not "sharing an object" with the client; it is publishing a data contract once, at render time, and the client is reading it.

**Shape two: a Razor component embedded via the Blazor Server model.** This lets you write the island's markup and logic in Razor-component syntax (`.razor` files) instead of JavaScript, running server-side, with the interactive updates streamed to the browser over a persistent connection rather than reloaded HTTP requests. Embedding one into an existing MVC or Razor Pages app follows a documented, specific path, not a guess: an `_Imports.razor` file for the component-scoped imports; `builder.Services.AddServerSideBlazor();` registered alongside your existing Razor Pages or MVC services; `app.MapBlazorHub();` mapped alongside your existing `MapRazorPages()` / `MapControllerRoute()`; and, inside the `.cshtml` markup where the island should appear, the **Component Tag Helper** — `<component type="typeof(SomeComponent)" render-mode="ServerPrerendered" />` — using the `RenderMode` enum from `Microsoft.AspNetCore.Mvc.Rendering`. If you want the interactive parts of the page shell itself (things like `<title>` updates a component wants to push) you also add `<component type="typeof(HeadOutlet)" ... />` and a `<base href="~/" />` tag in `_Layout.cshtml`. And if you want components to be independently routable rather than only embedded inside existing pages, `app.MapFallbackToPage("/_Host")` goes last, at the lowest routing priority, so it only catches what nothing else claimed. One .NET 10 convenience worth knowing: once a project contains at least one `.razor` file, the Blazor client script is served automatically as a fingerprinted, compressed static web asset — you don't hand-add a `<script>` tag for it — and you can force that behavior on with `<RequiresAspNetWebAssets>true</RequiresAspNetWebAssets>` in the project file if a project needs the asset without otherwise tripping the auto-detection.

```mermaid
sequenceDiagram
    participant Server as Razor Pages / MVC (server)
    participant HTML as Rendered page (browser)
    participant JS as Island (mounted component)

    Server->>Server: build view model as usual
    Server->>HTML: render page, plus one JSON payload<br/>for the island's data contract
    HTML->>JS: browser parses page, JS finds mount point
    JS->>JS: read payload, mount interactive component
    Note over HTML,JS: Rest of the page is ordinary,<br/>already-rendered HTML — no framework<br/>state anywhere outside the island
    JS-->>HTML: island updates itself in place,<br/>no full-page reload
    JS->>Server: (only if the island needs fresh data)<br/>a normal HTTP request, like any client
    Server-->>JS: JSON response, same contract discipline
```

### The documented limits — know these before you commit

Razor components embedded this way are not a free, unconstrained upgrade to your whole page. Microsoft documents real limits, and they are exactly the kind of thing that's expensive to discover after you've built around the assumption that they don't apply:

- Components **cannot be dynamically rendered after app start** the way you might dynamically swap a partial — the set of component types the host knows about is fixed when the app starts.
- Components **cannot use view/page-specific features such as partial views or sections** — the composition tools from L05 that you'd reach for inside an ordinary `.cshtml` file simply aren't available inside a `.razor` file's own markup.
- Rendering server components from a static HTML page (one with no server-rendering pipeline behind it at all) is **unsupported**.

That last constraint list is very often the deciding factor between the two island shapes for a real page. A page that leans heavily on your existing layout, sections, and partials — the composition machinery from L05 — is fighting the grain if you also try to make part of it a Razor component, because the component can't use that machinery once you're inside its boundary. A JS-framework mount point has no such restriction; it doesn't know or care that Razor sections exist, because it isn't Razor. So a page built heavily around L05's tools tends to point you toward the JS-island shape for its interactive region, while a smaller, more self-contained interactive widget — one that doesn't need to reach back into the surrounding page's sections and partials — is a more natural fit for a Razor component.

One more thing worth saying plainly because it's tempting to guess: whether the newer `@rendermode` / `RenderMode.InteractiveServer` / `InteractiveWebAssembly` / `InteractiveAuto` modes work inside a `.cshtml` file in a project that is not a full Blazor Web App is not something this lesson will assert either way. The documented .NET 10 integration path for embedding components into an existing MVC or Razor Pages app is the Component Tag Helper plus `MapBlazorHub()`, described above. If your project needs to know whether the newer render-mode attributes work in that same context, that's worth a small prototype in your own solution rather than trusting a blog post or a training-data guess — this is exactly the kind of narrow, version-sensitive claim that's cheap to verify and expensive to get wrong.

## The workflow (copy this)

1. **Before writing any view model, ask what this specific view needs** — not what the entity has. List the fields the markup will actually render, including anything computed (formatted currency, a derived boolean, a combined "full address" string) that doesn't exist on any single entity as-is.
2. **Decide whether one entity is enough or whether the view spans several.** If the page's data comes from more than one entity, or needs formatting/combination logic, build a dedicated view model class. If the page is a straightforward, read-only reflection of one entity with no formatting decisions, using the entity directly (or a thin read-only projection of it) is a legitimate, honest choice — don't add a class for its own sake.
3. **Write the mapping in one place** — a constructor, a static factory method, or a small mapping method — not scattered as `@{ }` code blocks inside the `.cshtml` file. Anything that deserves a unit test (a formatting rule, a status-to-label mapping, a combined field) belongs in C# you can call without rendering a page.
4. **Say the word "ViewModel" carefully.** If you or a teammate reaches for MVVM vocabulary — `ObservableObject`, a command, "the ViewModel needs to notify the view" — stop and ask whether you're actually inside a client-side .NET UI project (WPF/WinUI/MAUI/Uno) or inside a server-rendered page. In the latter, that vocabulary doesn't apply; the class is a DTO, not a stateful, observed object.
5. **When a page needs real interactivity, name the boundary before you build it.** Decide explicitly which region of the page becomes an island — not "the whole page goes reactive," a specific, bounded piece of it — and write down what data crosses into it.
6. **Choose the island's shape based on what the page already leans on.** If the page is built heavily around layouts, sections, and partials from L05, and the interactive region needs to reach into that structure, a JS mount point avoids fighting the documented Razor-component limits. If the interactive region is self-contained and you'd rather write it in C#/Razor syntax than JavaScript, a Blazor Server–embedded component is the documented path — `_Imports.razor`, `AddServerSideBlazor()`, `MapBlazorHub()`, the Component Tag Helper.
7. **Publish the data contract like an API, not like an implementation detail.** Whether it's a JSON payload for a JS mount point or the parameters passed into a Razor component, name and shape it deliberately, and treat a later change to that shape as a breaking change to communicate, not a routine refactor.
8. **Write down which shape you'd ship, and why**, in a sentence or two — this is the artifact for this lesson, and it's also the muscle L10 builds on when the same judgment call has to be made across a whole application rather than one page.

## Produce the artifact

Pick a genuinely awkward page — real, from something you're working on, or a plausible one if you're studying ahead. It should be awkward on purpose: its data should span at least two or three entities, and it should require at least one formatting or combination decision (a computed label, a merged address, a total derived from several line items).

1. **Design the view model.** Write out its properties. For each one, answer "why not just pass the entity and let the markup figure this out?" — if you can't answer that for a property, cut the property or reconsider whether it belongs on this view model at all.
2. **Write the mapping.** A constructor or factory method that builds the view model from the underlying entity or entities. This is the piece you should be able to unit test with plain objects and no database, no HTTP request, and no rendered page.
3. **Add one interactive island to that same page.** Pick something genuinely interactive — not "add a button," but something that needs to update without a full page reload. Mount a JS component against a JSON payload rendered into the page (either a `<script type="application/json">` block or a `data-` attribute), and separately, as a comparison exercise, sketch what embedding the same interactive region as a Razor component would require (the `_Imports.razor`, the service registration, the Component Tag Helper call).
4. **Write down which one you'd actually ship**, and the specific reason — citing the documented limits (no dynamic post-startup rendering, no partials/sections inside a component, no server components on a static page) or the shape of the surrounding page (how much it leans on L05's composition tools) as your evidence, not a general preference for one technology over another.

## Pitfalls

- **Calling a server-rendered DTO a "ViewModel" and then importing MVVM's other furniture along with the name.** `ObservableObject`, `INotifyPropertyChanged`, `RelayCommand` — none of it does anything meaningful in a class that's built once per request and discarded. If you catch yourself reaching for those types outside a client-side .NET UI project, stop and ask what problem you actually think you're solving; it's very likely a problem that a stateless request/response cycle doesn't have.
- **Passing the raw entity to the view "for now" and never circling back.** The overposting problem from L03 was one half of this; the other half is a view quietly rendering a field nobody meant to show (an internal note, an audit column, a raw enum integer where a human-readable label belongs) because nobody built the translation layer that would have caught it.
- **Scattering the view model's mapping logic into `@{ }` blocks inside the `.cshtml` file** instead of a dedicated, testable method. It works, but it means the only way to verify a formatting rule is correct is to render the page and eyeball it — no unit test can reach code that lives inside markup.
- **Building a view model class for a page that didn't need one.** A single-entity, read-only, no-formatting page gains nothing from an extra mapping class except an extra file to keep in sync. The judgment call cuts both ways — the failure mode isn't only "too casual," it's also "reflexively adding ceremony a simple page didn't ask for."
- **Treating an island's data payload as "whatever the server object happens to have" instead of a stable, named contract.** If the underlying server-side model changes shape and the island's JavaScript (or the Razor component's expected parameters) wasn't updated deliberately alongside it, the failure shows up silently in the browser, not as a build error — because nothing in a JSON payload or a `data-*` attribute is checked by the compiler.
- **Reaching for a Razor component on a page that's built heavily around layouts, sections, and partials, then discovering mid-build that the component can't use any of them.** That limit is documented, not a bug you hit by bad luck — check it before you commit to the shape, not after.
- **Assuming newer `@rendermode` attributes work inside a `.cshtml` file in a non-Blazor-Web-App project because they work elsewhere in Blazor.** That specific claim isn't documented for this integration path; if it matters, prototype it rather than assume it.

## Terms used

- **View model (in this rung's sense)** — a plain C# class shaped for exactly one view's rendering needs: the fields it needs, already formatted, drawn from one or more entities. Not a base-class or interface requirement — just a deliberate class you write.
- **MVVM (Model-View-ViewModel)** — a client-side .NET UI pattern built on `INotifyPropertyChanged`, two-way data binding, and command objects, used to keep a long-lived view and a long-lived ViewModel object continuously synchronized. Lives in WPF, WinUI, .NET MAUI, and Uno; does not apply to server-rendered ASP.NET Core.
- **`INotifyPropertyChanged`** — the interface an MVVM ViewModel implements to announce that one of its properties changed, so a bound view can react. Part of the client-side machine described above.
- **`CommunityToolkit.Mvvm`** — Microsoft's library implementing the MVVM machine (current stable 8.4.2 as of this writing) — UI-framework-agnostic within client-side .NET, source-generator-based, providing `ObservableObject` and command types like `RelayCommand` / `AsyncRelayCommand`.
- **Island** — a deliberately bounded, interactive region of an otherwise server-rendered page, given an explicit data contract, surrounded by ordinary once-rendered HTML.
- **Component Tag Helper** — the `<component type="typeof(X)" render-mode="..." />` markup used to embed a Razor component into an existing `.cshtml` page under the Blazor Server integration model.
- **`RenderMode` (`Microsoft.AspNetCore.Mvc.Rendering`)** — the enum supplying values such as `ServerPrerendered` for the Component Tag Helper's `render-mode` attribute in this integration path.
- **`HeadOutlet`** — a special component you can embed with the Component Tag Helper to let embedded Razor components push updates (like a page title) into the surrounding page's `<head>`.
- **Data contract (for an island)** — the named, stable shape of the payload crossing from server-rendered page into an island's client-side code, treated with the same versioning discipline as an API response rather than as an incidental object shape.

## Going deeper

- The overposting problem this rung's "translation layer" argument mirrors from the input side is covered in [./L03-model-binding-and-the-form-round-trip.md](./L03-model-binding-and-the-form-round-trip.md).
- The composition primitives — layouts, sections, partials, view components, tag helpers — that a page's existing structure may or may not accommodate a Razor component are covered in [./L05-layouts-partials-view-components-tag-helpers.md](./L05-layouts-partials-view-components-tag-helpers.md).
- The judgment call between Razor Pages, MVC, islands, and a separate SPA for a whole application — not just one page — is the subject of the next rung, [./L10-architecture-testing-and-evolution.md](./L10-architecture-testing-and-evolution.md).
- The security posture around forms and antiforgery, which any island making its own HTTP requests back to the server still has to honor, is covered in [./L08-antiforgery-and-auth-integration.md](./L08-antiforgery-and-auth-integration.md).
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this rung against the rest of the ladder.
