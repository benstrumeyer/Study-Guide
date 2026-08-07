# Validation: ModelState, DataAnnotations, and the Client Layer

> The classic ModelState + DataAnnotations pipeline, the ModelState.IsValid check, validation tag helpers, jQuery Unobtrusive Validation as a UX layer only, and the three server-side extension points.

**Tier:** Novice
**Lesson handle:** L04-validation-modelstate-and-dataannotations

## Intuition

Picture a passport control booth at an airport. Before you ever reach the human officer at the desk, there's a self-service kiosk that scans your documents and flashes a green or red light — did you fill out the customs form correctly, is your photo the right size, did you forget to sign it. That kiosk is fast, convenient, and catches most honest mistakes before you waste the officer's time. But the kiosk is not the border. It's advisory. The officer at the desk re-checks everything the kiosk claimed to have checked, because the kiosk is a machine sitting in a public hallway that anyone can walk up to, unplug, or route around entirely by walking straight to the desk. The actual decision about whether you get to cross the border is made by the officer, every single time, no exceptions.

That's the entire relationship between client-side and server-side validation in a Razor Pages or MVC app. jQuery Unobtrusive Validation is the kiosk — it reads a few data attributes rendered into your HTML and gives the user instant, in-browser feedback: red text under a field, a shake, a "this field is required" message before the network round-trip even happens. It's genuinely useful, and skipping it produces a worse product. But it's JavaScript running in a browser you don't control, and a `curl` command or a disabled-JS user walks straight past it without triggering a single check. The officer at the desk is `ModelState.IsValid`, checked in your handler or action, running C# code on your own server that nothing the client does can bypass. If you only build the kiosk, you haven't secured the border — you've just made it more pleasant to cross for the people who were never going to cause trouble anyway.

The second idea in this lesson is where the checks themselves come from. DataAnnotations attributes — `[Required]`, `[StringLength]`, `[Range]`, and their relatives — are declarations you hang directly on a model's properties, like a customs form that has the rules printed right on it next to each blank: "Name (required, max 100 characters)." The framework reads those declarations twice: once to generate the `data-val-*` hints that power the client-side kiosk, and once, independently and unconditionally, to run the real checks on the server when the model gets bound. Same rules, two enforcement points, only one of which you can actually trust.

## What's actually happening

**Where validation sits in the request.** Recall from L03 that model binding is the process that takes raw form values and turns them into a populated C# object. Validation is the very next step, and it's tightly coupled to binding — not a separate pass you opt into later. As the model binder sets each property, it also runs any validation rules attached to that property and records the outcome. By the time your handler or action method starts executing, binding *and* validation have both already happened; `ModelState` is a dictionary-like object, keyed by property name, holding every value that was submitted and every error that was found along the way. Your code doesn't trigger validation — it only gets to *read the results*.

**DataAnnotations: the rules live on the model.** The most common way to declare a rule is a `System.ComponentModel.DataAnnotations` attribute on a property:

```csharp
public class ContactInputModel
{
    [Required]
    [StringLength(100)]
    public string Name { get; set; } = string.Empty;

    [Required]
    [EmailAddress]
    public string Email { get; set; } = string.Empty;

    [Range(1, 5)]
    public int Rating { get; set; }
}
```

Each attribute is a small, self-contained rule that the framework's validation machinery discovers by reflection and evaluates against the bound value. This is the same DataAnnotations system whether the model is bound by a Razor Page handler or an MVC action — one more piece of the shared substrate this whole guide keeps returning to.

**The check you must write yourself: `ModelState.IsValid`.** Here is the fact that trips up more beginners than almost anything else in this ladder: **nothing stops execution automatically when validation fails.** Binding populates the model and records errors into `ModelState`; it does not throw an exception, it does not short-circuit your handler, it does not redirect anywhere on its own. Your handler keeps running whether the data was valid or not, and it is entirely your job to ask:

```csharp
public IActionResult OnPost()
{
    if (!ModelState.IsValid)
    {
        return Page();
    }

    // ...persist the valid model...
    return RedirectToPage("./Success");
}
```

`return Page()` (or, in MVC, `return View(model)`) re-renders the same form, and because the model you're rendering is the one the user just submitted — including its invalid values — the tag helpers in the markup can show the errors right next to the fields that caused them, with the user's other entries still filled in. Skip the `if` check and you'll happily save garbage: a blank required name, an out-of-range rating, whatever slipped through. This is worth saying plainly because it is genuinely easy to miss when a page "seems to work" in casual testing — a form that only ever gets typed into by a careful developer never exercises the failure path, and the missing check goes unnoticed until real users, or a `curl` script, submit something the form was never supposed to accept.

**One asymmetry worth knowing:** an API controller decorated with `[ApiController]` gets automatic 400-with-`ProblemDetails` behavior when `ModelState` is invalid — the framework short-circuits for you before your action code even runs. That convenience is specific to `[ApiController]`. A Razor Page and a plain MVC view-returning action get **no such freebie**. If you don't write the `if (!ModelState.IsValid)` check yourself, nothing else is going to write it for you.

**Cross-field and server-only rules: `ModelState.AddModelError`.** Not every rule fits neatly on a single property. "End date must be after start date," "this username is already taken," "you can't book more seats than are available" — these need to look at more than one property, or at data the model doesn't even contain (a database lookup, for instance). For those, you add the error by hand, in your handler, after binding has happened but before you decide whether to proceed:

```csharp
if (input.EndDate <= input.StartDate)
{
    ModelState.AddModelError(nameof(input.EndDate), "End date must be after start date.");
}

if (!ModelState.IsValid)
{
    return Page();
}
```

The first argument is the key — usually a property name, so the validation summary and the field-specific `asp-validation-for` tag helper can both find it — and the second is the message shown to the user. Because this runs in your own handler code, it can consult anything your handler has access to: other properties on the model, a database query, the current user's identity, whatever the rule genuinely needs.

**The client layer: tag helpers plus jQuery Unobtrusive Validation.** Two `asp-*` tag helpers connect your validation rules to the rendered HTML:

- `asp-validation-for="Email"` on a `<span>` renders an empty placeholder that JavaScript fills with the error message for that specific property if validation fails.
- `asp-validation-summary="ModelOnly"` (or `All`) renders a list of every current validation error in one place — useful for cross-field errors added via `AddModelError` that don't belong to any single field.

Separately, the tag helpers that render your input elements — `asp-for="Email"` and its relatives — inspect the model's DataAnnotations attributes and emit `data-val-*` attributes on the generated `<input>` tag: `data-val="true"`, `data-val-required="..."`, `data-val-length="..."`, and so on, each pair encoding one rule and its message. Those attributes are inert as far as HTML and the server are concerned — they're just data on an element. **jQuery Unobtrusive Validation** is the piece of client-side JavaScript, referenced as a script include in the page, that scans the DOM for `data-val-*` attributes and wires up live, in-browser checks against them: red error text, a blocked submit, whatever the styling calls for. It is a genuine convenience layer, and it's driven entirely by attributes the server already had to compute anyway from the same DataAnnotations rules — you did not write the validation logic twice, you wrote it once and it's being read by two different pieces of code.

**The gotcha: dynamically injected forms don't get parsed automatically.** Unobtrusive Validation does its DOM scan once, generally when the page first loads. A form that exists in the initial HTML gets scanned and wired up correctly. But a form injected into the page *afterward* — appended by your own JavaScript, loaded via an AJAX partial, revealed inside a modal that wasn't in the DOM at page-load time — carries all the same `data-val-*` attributes, because the server rendered them the same way regardless. What it does *not* carry is a completed scan; nothing ran the parser against that new chunk of DOM. The classic symptom: the form *looks* validated (the attributes are all there if you inspect the element), but nothing happens client-side when you submit it — no red text, no blocked submit, the whole client layer just silently doesn't fire. The fix is to call the parse function against the newly-inserted form element yourself once it's actually in the DOM — conventionally something like `$.validator.unobtrusive.parse(form)` — which tells the library "a new form just showed up, go scan it." Note what this gotcha does *not* affect: server-side validation runs unconditionally on every request regardless of whether the client ever parsed anything, which is exactly why it's the layer you can actually depend on.

**Beyond DataAnnotations: the three server-side extension points.** DataAnnotations attributes handle the common cases well, but three escape hatches exist for when a rule doesn't fit that shape:

1. **`IValidatableObject`** — implement this interface on your model and write a `Validate(ValidationContext)` method that can inspect the whole object at once, yielding `ValidationResult` instances for anything wrong. This is the natural home for cross-field rules you'd rather express once, on the model itself, than repeat in every handler that uses that model — the tradeoff against `ModelState.AddModelError` in a handler is *where* the rule lives, not what it can check.
2. **Custom `ValidationAttribute`** — subclass `ValidationAttribute` and override its validation logic to get a reusable, attribute-shaped rule of your own — `[FutureDate]`, `[NoProfanity]`, whatever your domain actually needs — that you can then hang on properties exactly like `[Required]` or `[Range]`. This is the right tool when the same custom rule shows up on more than one model and you'd rather write it once as an attribute than reimplement it property-by-property.
3. **`[Remote]`** — a DataAnnotations attribute that points the *client-side* validator at a server endpoint for checks that genuinely need a round trip, most classically a uniqueness check ("is this username already taken?"). The client calls the endpoint as the user types or on blur, and the endpoint's response drives the same in-browser error display as any other client-side rule. This is still just a UX convenience on the client side, though — the same uniqueness rule needs to be enforced again, unconditionally, at the point where the record is actually saved, because `[Remote]`'s check runs in the browser and a direct POST skips it entirely, the same as every other client-side rule in this lesson.

**Implicit `[Required]` from non-nullable reference types, and the trap it sets.** If a project has `<Nullable>enable</Nullable>` turned on — the modern default for new ASP.NET Core projects — a property typed as a plain, non-nullable reference type (`string Name` rather than `string? Name`) is treated, on the **server**, as implicitly carrying `[Required(AllowEmptyStrings = true)]`. The framework reasons: you told the compiler this can never be null, so a submission where it *is* null (or missing) is invalid by your own stated contract. That's a reasonable inference, and it means you get a free required-check on every non-nullable property without writing `[Required]` anywhere.

The trap is that this inference happens **only server-side**. The client-side tag helper and generated `data-val-*` attributes don't perform the same nullable-reference-type analysis, so from the browser's point of view that property looks optional — no red asterisk, no "this field is required" message, nothing stops an empty submission client-side. The result is a field that silently becomes mandatory the moment it reaches the server, with a client layer that never warned the user it would be. Two ways out: mark the property genuinely optional with `string?` if that's the real intent, or set `options.SuppressImplicitRequiredAttributeForNonNullableReferenceTypes = true` in configuration if you want non-nullable reference types to stop being treated as an implicit required rule altogether. Either way, the fix is a deliberate choice, not a shrug — a mismatch between what the client shows as optional and what the server actually accepts is exactly the kind of bug that only shows up once real users hit it.

**Two knobs worth knowing exist, not memorizing the exact numbers of.** `MaxModelValidationErrors` caps how many validation errors get collected before the framework stops bothering to add more (default 200) — relevant mainly for pathologically large or repeated-field forms. `MaxValidationDepth` caps how deep the validator will recurse into nested object graphs (default 32) — relevant for deeply nested or self-referential model shapes. Neither is something you'll tune on a typical form; they exist as guardrails against degenerate input, and the useful thing to know is that the guardrails exist at all, not the precise default value, which you should verify in your own project's configuration if it ever actually matters.

**One more knob, `HtmlHelperOptions.ClientValidationEnabled`,** controls whether the tag helpers emit the `data-val-*` attributes at all. Turning it off doesn't touch server-side validation in any way — `ModelState.IsValid` keeps working exactly as before — it only stops the client-side hint attributes from being rendered, which in turn means jQuery Unobtrusive Validation has nothing to read even if the script is present on the page.

**Do not reach for source-generated `AddValidation()` / `[ValidatableType]` here.** .NET 10 introduced a source-generator-based validation feature for building validation without reflection at request time. It targets **Minimal APIs and Blazor forms** specifically, because those two surfaces never had a `ModelState`-based pipeline like the one this lesson teaches. Razor Pages and MVC already have a complete, working validation pipeline — the one this whole lesson is about — and reaching for the newer Minimal-API-oriented feature here would mean bolting on a second validation system next to the one you already have, for surfaces that don't need it.

Here's the full shape of a validated POST, from the moment the browser submits through the client check that might stop it, past the server check that always runs regardless, to the two outcomes:

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant JQ as jQuery Unobtrusive Validation
    participant Server as PageModel / Controller
    participant MS as ModelState

    User->>Browser: click Submit
    Browser->>JQ: check data-val-* attributes
    alt client-side rule fails
        JQ-->>Browser: show inline error, block submit
    else client-side passes (or JS disabled)
        Browser->>Server: POST form data
        Server->>MS: model binder populates model,<br/>records failures
        Server->>Server: OnPost/Action runs

        alt ModelState.IsValid is false
            Server-->>Browser: return Page()/View(model)<br/>with errors rendered
        else ModelState.IsValid is true
            Server->>Server: persist / process
            Server-->>Browser: RedirectToPage/Action (success)
        end
    end
```

Notice the branch labeled "or JS disabled" — that path skips the entire jQuery box and goes straight to the server. The diagram is drawn that way deliberately: it's the same server path either way, which is the whole point of this lesson.

And here's where a rule actually comes from and where it ends up enforced, laid out as a decision you make once per rule:

```mermaid
flowchart TD
    R["I need to validate something"] --> Q1{"Does it depend on<br/>more than one property,<br/>or on outside data<br/>(DB lookup, current user)?"}
    Q1 -->|"No — single property,<br/>self-contained rule"| Q2{"Is this exact rule<br/>reusable across models?"}
    Q2 -->|"No — one-off"| DA["DataAnnotations attribute<br/>[Required] [StringLength] [Range] etc."]
    Q2 -->|"Yes — reusable shape"| CVA["Custom ValidationAttribute<br/>write once, apply like [Required]"]
    Q1 -->|"Yes — cross-field or<br/>needs outside data"| Q3{"Should the rule live<br/>on the model itself,<br/>or in the handler?"}
    Q3 -->|"On the model"| IVO["IValidatableObject.Validate(...)"]
    Q3 -->|"In the handler,<br/>e.g. a DB uniqueness check"| AME["ModelState.AddModelError(...)<br/>in OnPost/the action"]
    AME -.->|"want a live client-side<br/>hint for this too?"| REM["Add [Remote] for the<br/>client-side UX layer only —<br/>AddModelError still required server-side"]

    style REM stroke-dasharray: 5 5
```

## The workflow (copy this)

1. Put DataAnnotations attributes on the input model's properties for every rule that's self-contained to one property — `[Required]`, `[StringLength]`, `[Range]`, `[EmailAddress]`, and the rest.
2. If a rule spans multiple properties or needs outside data (a DB lookup, the current user), decide where it lives: on the model via `IValidatableObject`, or in the handler via `ModelState.AddModelError(key, message)` after binding.
3. In the handler or action, immediately after binding, write `if (!ModelState.IsValid) { return Page(); }` (Razor Pages) or `return View(model);` (MVC) — before any persistence or side-effecting code runs.
4. In the markup, add `asp-validation-for="PropertyName"` next to each field and one `asp-validation-summary="ModelOnly"` (or `All`) somewhere on the form for cross-field errors.
5. Confirm the jQuery Unobtrusive Validation scripts are actually referenced on the page — the `data-val-*` attributes are inert without the script that reads them.
6. If any form is injected into the DOM after initial page load (AJAX partial, JS-built modal), call the unobtrusive-validation parse function against that form element once it's inserted.
7. Check every non-nullable reference-type property against your real intent: genuinely required (leave as-is, letting the implicit server-side `[Required]` stand), or actually optional (`string?`, or the `SuppressImplicitRequiredAttributeForNonNullableReferenceTypes` option).
8. Test the whole thing with JavaScript disabled in the browser. If every rule you care about still holds — the invalid submission still gets rejected, the errors still render — you've verified the layer that actually matters.

## Produce the artifact

Take the form you built for L03's rung-3 handle — the one with a nested object and a list of items — and add validation covering all four kinds of rule from this lesson:

- At least one DataAnnotations attribute (`[Required]`, `[StringLength]`, `[Range]`, or similar) on a property.
- One cross-field check implemented with `IValidatableObject` (for example, "start date must be before end date" if your form has dates, or an equivalent pair of related fields).
- One custom `ValidationAttribute` you write yourself, applied to at least one property.
- One `[Remote]`-driven uniqueness check against a server endpoint, backed by the same rule enforced again with `ModelState.AddModelError` at the point of actual save.

Then do the step that's the entire point of this lesson: **disable JavaScript in your browser and resubmit the form with invalid data in every one of those four categories.** Confirm the submission is rejected and the errors render, exactly as they would with JavaScript on. If any rule only "works" with JavaScript enabled, you've built a kiosk with no officer behind it, and this artifact isn't done until you fix that.

## Pitfalls

- **Never checking `ModelState.IsValid` at all.** This is the single most consequential mistake in this lesson. Binding and validation both run automatically; enforcing the result does not. A handler that skips the check happily persists invalid data every time, and casual manual testing (typing sensible values into your own form) will never surface the bug — only a hostile or careless submission will, usually in production.
- **Trusting `[Remote]` or client-side rules as the actual enforcement.** `[Remote]` calls a server endpoint, which makes it *feel* like server-side protection, but the call only happens from the browser's JavaScript. A direct POST — a `curl` script, a malicious client, a browser extension — skips it completely. Whatever `[Remote]` checks must be checked again, unconditionally, at the point where the record is actually persisted.
- **Assuming a dynamically-injected form is validated because it has the right `data-val-*` attributes.** The attributes come from the server render and are present regardless. What's missing is the DOM scan that wires them up, and that only happens automatically for markup present at initial page load. Call the parse function yourself for anything injected later.
- **Missing the implicit `[Required]` on non-nullable reference types, and being surprised an "optional" field is rejected.** With nullable reference types enabled, a plain `string` property is implicitly required server-side, with no corresponding hint on the client. If the field is genuinely optional, it needs to be `string?`, or you need to suppress the implicit-required behavior — not just add a comment and hope.
- **Copying the `[ApiController]` mental model onto a Razor Page or a view-returning MVC action.** `[ApiController]` gives you automatic 400-with-`ProblemDetails` on invalid `ModelState`, and it's easy to internalize that as "the framework handles this for me" and carry that assumption into a page or view action, where nothing of the sort happens — you get exactly the behavior you wrote, including no behavior at all if you wrote no check.
- **Reaching for .NET 10's source-generated validation (`AddValidation()` / `[ValidatableType]`) in a Razor Pages or MVC project.** That feature exists to give Minimal APIs and Blazor forms a validation pipeline they didn't already have. Bringing it into a project that already has the ModelState/DataAnnotations pipeline this lesson teaches means running two validation systems side by side for no benefit.
- **Writing a cross-field check with `AddModelError` in one handler and forgetting it lives nowhere else.** A rule added by hand in `OnPost` protects that one handler. If the same model is bound and validated from a second handler, or from an API endpoint, or from a background import job, the hand-written rule doesn't travel with it the way an `IValidatableObject` implementation or an attribute would — decide deliberately whether a rule belongs on the model or in one specific handler.

## Terms used

- **ModelState** — the dictionary-like object populated during model binding, holding every submitted value and every validation failure recorded against it, keyed by property name. Read via `ModelState.IsValid`; written to directly via `ModelState.AddModelError`.
- **DataAnnotations** — the `System.ComponentModel.DataAnnotations` namespace of attributes (`[Required]`, `[StringLength]`, `[Range]`, `[EmailAddress]`, and others) used to declare validation rules directly on model properties.
- **`IValidatableObject`** — an interface a model can implement to run custom validation logic, typically cross-field checks, via a `Validate(ValidationContext)` method evaluated alongside DataAnnotations rules.
- **Custom `ValidationAttribute`** — a subclass of `ValidationAttribute` implementing a reusable, attribute-shaped rule of your own, applied to properties the same way as a built-in attribute like `[Required]`.
- **`[Remote]`** — a DataAnnotations attribute that points the client-side validator at a server endpoint for checks needing a round trip (classically, uniqueness); a UX convenience only, not a substitute for server-side enforcement at save time.
- **jQuery Unobtrusive Validation** — the client-side JavaScript library that scans the DOM for `data-val-*` attributes and drives live, in-browser validation feedback based on them.
- **`data-val-*` attributes** — HTML attributes emitted by the `asp-for` (and related) tag helpers, derived from a property's DataAnnotations rules, that jQuery Unobtrusive Validation reads to know what to check client-side.
- **`asp-validation-for`** — the tag helper that renders a placeholder for a specific property's validation error message.
- **`asp-validation-summary`** — the tag helper that renders a list of all current validation errors, commonly used for cross-field errors that don't belong to one specific field.
- **Implicit required from non-nullable reference types** — the server-side behavior, active when `<Nullable>enable</Nullable>` is set, where a non-nullable reference-type property is treated as `[Required(AllowEmptyStrings = true)]` without the attribute being written explicitly, and without a matching client-side hint.

## Going deeper

- The model binding that happens immediately before validation — how the same request populates the object that `ModelState` then evaluates — is the subject of L03, and this lesson assumes it.
- `asp-validation-for` and `asp-validation-summary` are tag helpers, part of the same family covered more broadly in L05 alongside layouts, partials, and view components.
- The `[ApiController]` automatic-400 behavior mentioned here as a contrast belongs to controller-based Web APIs, discussed in L06 alongside the rest of the MVC controller/action shape.
- Antiforgery tokens are a separate, security-focused check that runs alongside model binding and validation on every unsafe-verb POST; that's covered in L08, and it's worth not conflating the two — a missing antiforgery token produces a 400 before your handler code, including your validation check, ever runs.
- Form design and validation UX beyond any one framework's specific mechanics is covered in [../forms-at-scale/_index.md](../../forms-at-scale/_index.md).
- ../concepts.md and ../rubric.md hold this guide's shared terminology and self-assessment checkpoints if you want to sanity-check your grasp of this lesson against the rest of the ladder.
