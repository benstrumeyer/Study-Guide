# Model Binding and the Form Round-Trip

> Trace a value from an HTML input through model binding into C# and back into rendered HTML: binding sources and precedence, [BindProperty], the non-GET default and SupportsGet, asp-for, and overposting.

**Tier:** Novice
**Lesson handle:** L03-model-binding-and-the-form-round-trip

## Intuition

Picture a hotel mail sorter. Every piece of mail that arrives has a name written on it — "Room 214," "J. Ortiz," "Front Desk" — and the sorter's entire job is to read that name and drop the item in the matching slot. The sorter doesn't inspect the contents, doesn't second-guess the name, doesn't call the room to confirm someone is expecting mail. If the name matches a slot, the item goes in. If no slot matches, the item sits in an unclaimed pile and nobody is notified. That is model binding, almost exactly. Every `<input>`, every route segment, every query string parameter arrives at the server carrying a name — the `name` attribute on an HTML control, the token in a route template, the key in a query string. The model binder's job is to read those names and pour the matching values into the properties of a C# object whose property names line up. When a name matches, the value lands. When a name doesn't match — a typo, a renamed property, a nesting mismatch — the property is simply never touched. No exception. No red flag. Just a null, sitting there, silently unclaimed.

This is why model binding is the single most important convention you'll learn in this whole guide, and also the single most common source of "why is this null" debugging sessions. There is no compiler checking that your `<input name="Address.Street">` lines up with a C# property called `Address.Street`. There is no runtime warning when eleven of your twelve form fields bind correctly and the twelfth quietly doesn't. The binder is honest about exactly one thing: it does exactly what the names tell it to do, nothing more, nothing less. Learning to *read the name attribute as the contract* — to look at a rendered `<input>` tag and know, before you even submit the form, exactly which C# property will receive that value — is what turns "my form isn't working" from a mystery into a two-second diagnosis. That's the whole lesson, distilled: names are the wire protocol between HTML and C#, and `asp-for` is the tool that generates the right names so you don't have to hand-type them and get them wrong.

The second big idea is about *when* the binder is even willing to listen. Imagine that mail sorter has a rule bolted onto the front desk: on a quiet Tuesday when nobody dropped anything off, the sorter refuses to go rifling through your pockets for loose mail you happen to be carrying. It only processes what was deliberately placed in the drop box. That's the non-GET default for `[BindProperty]` — it binds on POST, PUT, PATCH, DELETE, but not GET, unless you explicitly say `SupportsGet = true`. This isn't an arbitrary restriction; it's a safety rail. GET requests can be triggered by anything — a link, an image tag, a crawler, a browser prefetch — and if simply *visiting a URL* could silently populate and act on a model bound from query string values, you'd have a much bigger attack surface than you intended. Making GET-binding opt-in is the framework's way of making sure you only wire that door open when you meant to.

## What's actually happening

**The three binding sources, and the order the binder checks them.** When a handler parameter or a `[BindProperty]`-marked property needs a value, the binder doesn't just grab whatever's lying around — it walks through candidate sources in a defined order until one of them has a value with a matching name. The practical order you'll see cited is: form values first (the POST body), then route values (segments matched by the route template, like `{id}`), then query string values. This ordering exists because it maps to intent — a value explicitly typed into a form field should win over a value that happened to be sitting in the URL, and a route segment (which is part of the URL's *identity*, like `/Products/7`) is treated as more authoritative than a loose query parameter (which is more like an optional flag, like `?sort=price`). You rarely need to fight this order in practice, because most values only appear in one source at a time — but when a property could plausibly come from more than one place, knowing the precedence is how you predict which one wins without running the code to find out.

You can also *override* the source explicitly, bypassing the convention-driven search entirely, with attributes like `[FromQuery]`, `[FromRoute]`, and `[FromForm]`. These say "don't guess — this parameter comes from exactly this source, full stop." That's useful when a name would otherwise be ambiguous, or when you want to document intent clearly rather than relying on a reader to know the default search order.

**Binding by name — scalars, complex types, nested properties, collections.** The simplest case is a scalar: an `<input name="Email">` binds directly to a `string Email` property, because the names match exactly. It gets more interesting — and more powerful — once you have a complex object. Given a C# class:

```csharp
public class ShippingAddress
{
    public string Street { get; set; }
    public string City { get; set; }
}
```

the binder will populate it from form fields named `ShippingAddress.Street` and `ShippingAddress.City` — the dot is the binder's notation for "this value belongs to a property, of a property." Nesting goes arbitrarily deep the same way: `Order.ShippingAddress.City` reaches a `City` property three levels down, as long as every hop in the chain is a real property with a matching name. Collections use index or bracket notation in the name, so a list of line items shows up as fields named `Items[0].ProductId`, `Items[0].Quantity`, `Items[1].ProductId`, and so on — the binder scans for a contiguous run of indices starting at 0 and builds the list from whatever it finds. This is exactly why the `name` attribute is the whole contract: everything the binder knows about *where* a value goes is encoded in that one string, dots and brackets included.

**Handler parameters vs. `[BindProperty]`.** There are two distinct places binding can target, and Razor Pages code tends to use both. A handler method can simply take parameters directly — `public IActionResult OnGet(int id)` binds `id` from the route or query string straight into the method's parameter list, no property needed. Alternatively, a property on the `PageModel` itself, marked with `[BindProperty]`, gets populated *before* any handler method runs, and stays populated for the rest of that request — meaning `OnPost` can read `[BindProperty] public ContactForm Input { get; set; }` and the framework has already filled it in by the time the method body executes. The practical difference is scope and lifetime: a handler parameter is local to one method signature; a `[BindProperty]` property is available to the whole PageModel instance, including the Razor markup that renders after the handler runs (handy when a POST fails validation and needs to redisplay the form with what the user typed still in it).

**The non-GET default, and `SupportsGet`.** `[BindProperty]` binds on non-GET HTTP verbs by default — it will not populate a property from a GET request's route or query values unless you add `SupportsGet = true` to the attribute: `[BindProperty(SupportsGet = true)] public string SearchTerm { get; set; }`. This default exists as a deliberate mitigation against a category of problem you'll meet properly in the next paragraph — overposting — because a state-changing action tied to a plain, cache-friendly, prefetch-friendly, bookmark-friendly GET request is a much easier thing to trigger by accident (or by an attacker's crafted link) than a POST. Typing `SupportsGet = true` should always be a deliberate, considered choice — a search box reading its term from the query string is a completely reasonable use of it; quietly relying on it to make a delete button work off a GET link is not.

**`asp-for`: the other half of the contract.** You've now seen how the binder reads names on the way *in*. `asp-for` is the tag helper that generates those names correctly on the way *out* — it's how you avoid hand-typing `name="Order.ShippingAddress.City"` and getting a dot or an index wrong. Given `<input asp-for="Input.ShippingAddress.City" />` inside a Razor Page whose PageModel exposes an `Input` property of the right shape, the tag helper inspects that expression at compile-render time and emits the fully-qualified `name` and `id` attributes, plus sensible defaults like the input `type` (a `DateTime` property gets a date-appropriate input, a `bool` gets a checkbox) and, as you'll see in L04, the `data-val-*` validation attributes. This is the loop closing: the same C# property path that the binder will later parse *out* of the name is the property path `asp-for` generates *into* the name in the first place. When the two sides agree — which they will, automatically, as long as you use `asp-for` instead of writing `name="..."` by hand — the round trip works. When someone hand-writes an input's `name` attribute and gets a segment wrong, the round trip silently breaks, because nothing checks it for you.

**Overposting, and why input models beat domain entities.** Here is the failure mode that makes all of the above matter for more than convenience. Suppose a PageModel binds directly onto your domain entity:

```csharp
[BindProperty]
public User Input { get; set; }
```

and that `User` entity happens to have an `IsAdmin` property, because somewhere in the system something legitimately needs to read or set it. The binder does not know, or care, that `IsAdmin` is supposed to be off-limits from a public edit-profile form. It only knows that if an incoming POST contains a field named `Input.IsAdmin=true`, and `User.Input.IsAdmin` is a public settable property, the value binds. Nobody put an `<input>` for it on your rendered form — but nothing stops a request from carrying that field anyway. A form only *offers* fields; it does not *restrict* which fields a POST body may contain. This is overposting: an attacker (or just a curious user with browser dev tools) adds a field your form never rendered, and because the binder works purely off property names on whatever type you handed it, that field binds right alongside the legitimate ones.

The fix is not "be careful" — the fix is structural: bind onto a purpose-built input model that contains *only* the fields the form is supposed to accept, then map the validated result onto the domain entity yourself, one property at a time (or via an explicit, reviewed mapping), touching `IsAdmin` nowhere in that path.

```csharp
public class EditProfileInput
{
    public string DisplayName { get; set; }
    public string Bio { get; set; }
    // No IsAdmin. It is not a field on this type, so no name
    // in any POST body can ever bind to it, no matter what's sent.
}
```

An input model is the mail sorter having only the slots you built — there is no slot for `IsAdmin` to fall into, no matter how the envelope is labeled. This is the deeper habit the whole lesson has been pointing at: model binding is a convention that trusts names completely, so the type you hand it *is* your security boundary, and shaping that type deliberately is not optional ceremony — it's the actual control.

**A .NET 10 change worth knowing before it bites you.** MVC and Minimal APIs both moved JSON deserialization onto a `PipeReader`-based path in .NET 10. If you've written a custom `JsonConverter`, it now needs to handle `Utf8JsonReader.HasValueSequence` correctly — a converter that assumed the whole payload was always available as one contiguous buffer can break under the new reader, which may hand it data across a value sequence instead. There is an `AppContext` switch, `"Microsoft.AspNetCore.UseStreamBasedJsonParsing" = true`, that reverts to the old behavior — but treat that as a temporary escape hatch to buy time, not as the fix. The actual fix is updating the converter to handle `HasValueSequence` properly.

Here's the whole round trip as one picture — an HTML value, through the wire, into a property, and back out again as rendered markup:

```mermaid
flowchart LR
    subgraph RENDER["Render (asp-for generates the name)"]
        PROP1["Input.ShippingAddress.City<br/>(C# property path)"] --> NAME["name=&quot;Input.ShippingAddress.City&quot;<br/>(HTML attribute)"]
    end
    NAME --> INPUT["&lt;input name=&quot;Input.ShippingAddress.City&quot;<br/>value=&quot;Denver&quot; /&gt;"]
    INPUT -->|"user submits form"| POST["POST body<br/>Input.ShippingAddress.City=Denver"]
    subgraph BIND["Bind (the binder parses the name)"]
        POST --> WALK["Walk the dotted path:<br/>Input -&gt; ShippingAddress -&gt; City"]
        WALK --> PROP2["Input.ShippingAddress.City = &quot;Denver&quot;<br/>(C# property, populated)"]
    end
    PROP2 -->|"handler runs, then Page()"| PROP1
```

And here's the precedence question — given a value with the same name available from more than one source, which one wins:

```mermaid
flowchart TD
    START["Binder needs a value for name X"] --> Q1{"Present in<br/>form body?"}
    Q1 -->|Yes| USE_FORM["Use form value"]
    Q1 -->|No| Q2{"Present in<br/>route values?"}
    Q2 -->|Yes| USE_ROUTE["Use route value"]
    Q2 -->|No| Q3{"Present in<br/>query string?"}
    Q3 -->|Yes| USE_QUERY["Use query value"]
    Q3 -->|No| UNBOUND["Property left at its<br/>default (often null) —<br/>no error is raised"]
```

## The workflow (copy this)

1. Design the input type first, deliberately, before writing any markup — decide exactly which fields the form is allowed to accept. If binding to an entity is tempting, stop and write a purpose-built input model instead (`EditProfileInput`, not `User`).
2. On the `PageModel`, expose that type as `[BindProperty] public EditProfileInput Input { get; set; }`. If any of the values legitimately need to come from a GET request (a search box, a filter), add `SupportsGet = true` explicitly and be able to say why.
3. In the markup, bind every control with `asp-for="Input.PropertyName"` — including nested properties (`asp-for="Input.ShippingAddress.City"`) and collection items (`asp-for="Input.Items[0].Quantity"`) — rather than hand-typing `name` attributes.
4. Render the page and inspect the actual HTML the browser receives. Confirm every `name` attribute is the dotted/bracketed path you expect. This step catches mismatches before you ever submit anything.
5. Submit the form and, in the handler, read straight off `Input` — no manual parsing of `Request.Form` should be necessary for anything `asp-for` rendered.
6. If a property doesn't have a value where you expected one, don't guess — go back to step 4 and re-check the rendered `name` attribute against the property path. A null is almost always a name mismatch, not a framework bug.
7. Before shipping any form that maps onto a domain entity, explicitly write out (or review) the mapping from the input model to the entity, one property at a time, and confirm no sensitive property (`IsAdmin`, `Role`, `Balance`, anything like it) is reachable through binding.

One more view of the same flow — the request lifecycle as a sequence, showing exactly where the binder acts relative to the handler and the render:

```mermaid
sequenceDiagram
    participant Browser
    participant Binder as Model binder
    participant Model as PageModel
    participant View as Razor view

    Browser->>Binder: POST /Profile/Edit<br/>Input.DisplayName=Alex, Input.Bio=Hi
    Binder->>Binder: match names to Input's properties
    Binder->>Model: populate [BindProperty] Input before handler runs
    Model->>Model: OnPostAsync executes, reads Input directly
    Model->>View: return Page() with Input still populated
    View->>View: asp-for regenerates the same names
    View-->>Browser: HTML with the submitted values redisplayed
```

## Produce the artifact

Build a Razor Page with a form that binds two things: a nested object (something like `Input.ShippingAddress.City`) and a list of items (`Input.Items[i].Quantity`). Submit it, then open the browser's dev tools or view-source on the rendered page and write down, for every input, the exact `name` attribute `asp-for` produced. For each one, trace by hand which C# property it will populate and why — which segment of the dotted path corresponds to which class, and which index in the bracket notation corresponds to which list element. This is the discipline the lesson keeps coming back to: read the name, know the destination, before you ever run the code to confirm it.

Then do the deliberate-mistake version. Bind a page directly onto an entity type that has an `IsAdmin` (or equivalent) property with a public setter. Using dev tools or a raw HTTP request, add a form field the rendered page never included — `Input.IsAdmin=true` — and submit it. Confirm it binds. Now rewrite the page to bind onto a purpose-built input model that simply doesn't declare `IsAdmin`, resubmit the same crafted field, and confirm it now has nowhere to land. Write one sentence explaining, in your own words, why the fix is "shrink the type," not "add a check."

## Pitfalls

- **A form field is silently null and nothing tells you why.** This is nearly always a name mismatch — a typo in a hand-written `name` attribute, a property that got renamed in C# but not in the markup, or a nesting level that doesn't line up. The binder does not throw for an unmatched name; it just leaves the property at its default. Always inspect the rendered `name` attribute first, before suspecting anything else.
- **Reaching for `SupportsGet = true` to "make a form work" without asking why it wasn't binding in the first place.** If a value should be coming from a POST body and isn't, the fix is almost never to widen binding to GET — it's to check that the form actually posts, that the field name is right, and that the handler is the one you think is running. `SupportsGet` should be a deliberate design decision for things like search and filter state, not a workaround reached for under debugging pressure.
- **Binding straight onto a domain entity because it's the fastest way to get a form working.** It is the fastest way, and it is also how overposting happens. Any settable property on the bound type is fair game for any POST body, regardless of what the rendered form actually offered. Purpose-built input models cost a small amount of mapping code and remove an entire class of vulnerability.
- **Hand-writing `name` attributes instead of using `asp-for`, "just this once," and getting the dotted path subtly wrong.** A missing segment, a wrong index, a typo in a nested property name — all of these compile fine, render fine, and fail silently at bind time. `asp-for` generates the path from the actual C# expression, which means a broken path is a compile error instead of a runtime mystery.
- **Assuming precedence order matters more often than it does, and missing the simpler bug.** Form vs. route vs. query precedence only matters when the *same name* is genuinely available from more than one source at once — which is uncommon. If a value isn't binding, check for a plain name mismatch before reaching for a precedence explanation; it's the far more common cause.
- **Forgetting that a custom `JsonConverter` may need updating for the `PipeReader`-based JSON path in .NET 10.** If API-shaped binding (JSON bodies) starts behaving differently after an upgrade and a custom converter is involved, check whether it handles `Utf8JsonReader.HasValueSequence` before reaching for the `UseStreamBasedJsonParsing` compatibility switch as a permanent fix.

## Terms used

- **Model binding** — the convention-driven process by which the framework populates C# handler parameters or `[BindProperty]`-marked properties from named values found in the form body, route values, or query string. Identical in Razor Pages and MVC.
- **Binding source / precedence** — the ordered set of places the binder looks for a value with a matching name: form values, then route values, then query string values, in that order, when more than one source could supply the same name.
- **`[BindProperty]`** — the attribute that marks a `PageModel` property to be populated by the binder before any handler method runs; binds on non-GET verbs by default.
- **`SupportsGet`** — the opt-in flag (`[BindProperty(SupportsGet = true)]`) that allows a property to bind from a GET request's route or query values; documented by Microsoft as a deliberate overposting mitigation when left off by default.
- **`[BindNever]`** — an attribute that excludes a property from binding entirely, regardless of any matching name in the request, used to hard-block a sensitive property even on a type that's otherwise bound directly.
- **`[BindRequired]`** — an attribute that causes model-state validation (covered in L04) to record an error if no value was found for a property during binding, rather than silently leaving it at its default.
- **`[FromQuery]` / `[FromRoute]` / `[FromForm]`** — attributes that pin a parameter's binding source explicitly, bypassing the default precedence search.
- **`asp-for`** — the tag helper that generates a control's `name`, `id`, input `type`, and (per L04) validation attributes from a strongly-typed C# expression, keeping the rendered name in sync with the property the binder will later parse it into.
- **Overposting** — the vulnerability where a POST body includes a field the rendered form never offered, and that field binds anyway because the bound type happens to have a matching settable property; mitigated by binding onto purpose-built input models rather than domain entities.
- **Input model** — a type shaped to contain only the fields a given form is meant to accept, used as the binding target instead of a domain entity, so that fields the entity has but the form shouldn't expose have no property to bind into.

## Going deeper

- What happens to a bound-but-invalid model — `ModelState`, DataAnnotations, and the client-side validation layer that reads the same `asp-for`-generated attributes — is the whole subject of L04.
- The `PageModel` class and the `On{Verb}[Handler][Async]` handlers that run after binding completes are covered in L02.
- Binding is identical in MVC controllers and actions; the organizational differences between the two front doors are covered in L06.
- The overposting-driven habit of shaping request-facing types deliberately connects to the client boundary and per-view presentation models discussed in L09.
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this lesson against the rest of the ladder.
