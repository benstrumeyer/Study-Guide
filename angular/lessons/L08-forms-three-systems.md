# Forms: Three Systems, One Decision

> Work in reactive, template-driven and the now-stable Signal Forms, know the FormField rename hazard cold, and choose deliberately with compatForm as the bridge.

**Tier:** Advanced · **Lesson handle:** Given an existing reactive-forms feature and a greenfield signals-first feature in the same app, wire up both correctly — including one dynamic `FormArray` and one Signal Forms field with an async validator — and explain out loud, without hedging, why neither system is "the old one."

---

## Intuition

Imagine a construction firm that's been pouring foundations with the same reliable rebar-and-concrete method for twenty years. It works. Every inspector knows how to check it. Then the firm starts using a new pre-stressed concrete technique on greenfield sites — faster to pour, self-monitoring, cures with less waste. Nobody tells the old crews to rip out working foundations and redo them with the new method. You use the new technique where you're breaking new ground, and you keep using the proven technique on buildings that already stand on it. Two techniques, both current, chosen by the shape of the job — not by which one is "modern" and which is "legacy."

That is exactly the situation with Angular forms in v22, and it is worth saying plainly because a lot of what you'll read online gets this wrong: **there is no deprecated forms system in Angular.** There are three systems — template-driven, reactive, and Signal Forms — and angular.dev's own guidance is a *decision framework*, not a retirement notice. Reactive forms "remain a solid choice," the docs say, especially for existing applications that already have a working, tested reactive-forms layer. Signal Forms "work best in new applications built with signals" — greenfield work where the rest of the app is already thinking in signals and it would be strange to bolt an RxJS-based form system onto it.

The mistake most engineers make when a new API family ships is to treat the newest thing as strictly superior and start migrating everything toward it. Angular's own team is explicitly not asking you to do that here. Read that as permission to be boring: keep your reactive forms where they work, adopt Signal Forms where you're starting fresh, and understand template-driven forms well enough to recognize when a form is genuinely too simple to need either of the heavier systems.

This lesson teaches all three, with the bulk of the weight on reactive forms (because that's what you'll touch most in an existing codebase) and on Signal Forms (because it's new, it's stable, and its API has already been renamed twice — which is exactly the kind of thing that makes a codebase or a tutorial look instantly out of date if you don't know the history).

---

## What's actually happening

Here is the decision, laid out as a flow — including the bridge:

```mermaid
flowchart TD
    A["New form to build"] --> B{"What app is this<br/>form landing in?"}
    B -->|"Existing app,<br/>already reactive-forms"| C["Reactive forms<br/>(FormGroup / FormControl / FormArray)"]
    B -->|"Greenfield app,<br/>or new signals-first feature"| D["Signal Forms<br/>(form + FieldTree + [formField])"]
    B -->|"Trivial, single-purpose,<br/>no cross-field logic"| E["Template-driven forms<br/>([(ngModel)])"]
    C --> F{"Does this form need to<br/>talk to a Signal Forms<br/>part of the app?"}
    D --> F
    F -->|"Yes"| G["Bridge with compatForm"]
    F -->|"No"| H["Stay in one system"]
```

### Template-driven forms: the form lives in the template

Template-driven forms are the oldest and lightest-weight of the three. You bind directly to a native `<form>` and its controls using directives, and Angular derives the form model from the DOM structure and your bindings — you don't declare a `FormGroup` in your component class at all. Two-way binding (`[(ngModel)]`) ties an input's value to a component property, and Angular walks the template to build up the underlying control tree for you at runtime.

This is genuinely the right tool for small, self-contained forms — a single search box, a two-field login prompt, a settings toggle — where writing out an explicit reactive model in the component class would be more ceremony than the form deserves. The tradeoff is that the model lives implicitly in the template, which becomes hard to reason about, hard to unit test without rendering the DOM, and awkward to extend once you need dynamic fields, cross-field validation, or complex conditional logic. Template-driven forms are not deprecated, but they are the right choice for a narrower slice of forms than the other two.

### Reactive forms: the workhorse of existing codebases

Reactive forms invert that relationship: the form model is an explicit object graph you build in your component class, and the template's job is just to bind to it. The core building blocks are `FormControl` (a single value plus its validation state), `FormGroup` (a named collection of controls, itself validatable as a whole), and `FormArray` (an ordered, resizable list of controls — the tool for "add another phone number" style dynamic forms).

```typescript
this.profileForm = new FormGroup({
  firstName: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
  email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
  phones: new FormArray([
    new FormControl('', { nonNullable: true }),
  ]),
});
```

That snippet demonstrates the piece that matters most if you've only ever worked in loosely-typed reactive forms from years ago: **typed forms.** `FormControl`, `FormGroup`, and `FormArray` are generic over the value type they hold, so `this.profileForm.value.firstName` is known to the compiler to be a `string`, not `any`. This is not a new API surface to learn — it's the same `FormGroup`/`FormControl`/`FormArray` classes you already know, now carrying type parameters that TypeScript infers from how you construct them. The `nonNullable: true` option on a control means its value can never collapse to `null` (which older, untyped reactive forms would silently allow after a `reset()`), which is usually what you want for form fields backed by strings and numbers.

Validation in reactive forms is a function (or array of functions) attached to a control: a **sync validator** returns a validation-errors object (or `null` if valid) immediately, and an **async validator** returns an observable or promise that eventually emits the same shape — used for things like "check the server for whether this username is taken." A control's `status` reflects both: it sits in a `PENDING` state while an async validator is running, and only resolves to `VALID` or `INVALID` once every async validator on it has completed.

Dynamic arrays are where `FormArray` earns its keep. Because it's just an array of controls, you push and remove controls at runtime — "add another phone number" is `phones.push(new FormControl(''))`, and the template renders each entry by iterating the array. This is the pattern reactive forms handles that template-driven forms handle poorly: template-driven forms can do repeated fields, but without an explicit array-shaped model backing them, keeping the DOM and the data in sync as items are added and removed gets fragile fast.

None of this is legacy. If you land in an existing Angular codebase in 2026, the forms layer you inherit is overwhelmingly likely to be reactive forms, and the docs' own framing — "remain a solid choice... especially for existing applications" — is telling you not to go looking for a migration project that nobody asked for.

### Signal Forms: stable, new-application-shaped

Signal Forms is the newest of the three systems, and as of v22 it has graduated from experimental (where it sat in v21) to **stable**. It lives at a nested entry point inside the forms package — `@angular/forms/signals` — which is your first tell that it's a separate, additive system rather than a replacement for what's already in `@angular/forms`.

The shape of the API is deliberately signal-native. You start with a signal holding your model data, and you call `form()` on it to get back a reactive structure that tracks validation and interaction state alongside the value:

```typescript
const model = signal({ firstName: '', email: '' });
const profileForm = form(model, /* optional schema */);
```

`form()` returns what the system calls a **`FieldTree`** — a tree-shaped structure that mirrors your model's shape, where every leaf (and every intermediate object) is addressable as a field carrying its own reactive state. You don't hand-wire individual controls the way you do with `FormGroup`; the tree is derived from the shape of the model signal itself, and an optional second argument — a schema — is where validation and other per-field rules get attached.

In the template, you bind a native input to a node in that tree with the **`FormField`** directive, applied via the `[formField]` input:

```html
<input [formField]="profileForm.firstName" />
```

That single line is doing the job that, in reactive forms, takes a `formControlName` plus a parent `[formGroup]` binding on the enclosing `<form>` — Signal Forms binds each control directly to its node in the tree.

### The rename hazard — drill this one, it's a dating tool

Here is the thing that will burn you if you learn Signal Forms from the wrong search result: **the binding directive has been renamed twice**, and each name shift is a reliable timestamp for how old a piece of Signal Forms content is.

The lineage, oldest to current:

1. **`Control`** — an early working name for the binding directive.
2. **`Field`, bound via `[field]`** — the name during v21 pre-releases.
3. **`FormField`, bound via `[formField]`** — the current, stable name. The old `Field` directive was **removed**, not deprecated-and-kept — code written against `[field]` will not compile against a current Signal Forms install.

The same shift happened to a piece of vocabulary one level down: field references inside validation-error interfaces and field-context objects were renamed from **`field`** to **`fieldTree`**.

Put plainly: **if you find a tutorial, blog post, or Stack Overflow answer that shows `[control]` or `[field]` as the binding syntax, it is stale**, written against a pre-release build, and following it in a current project will fail. This isn't a minor cosmetic detail — it's the single most useful diagnostic for dating Signal Forms content you find in the wild, because the rename happened fast and a lot of early-adopter writing never got updated. When in doubt, trust `[formField]` and `fieldTree`, and treat anything with `[control]` or `[field]` as archaeology.

### FieldState: the signals every field exposes

Every node in a `FieldTree` — every field — exposes its own state as a bundle of signals, conventionally referred to as its **`FieldState`**. The ones worth knowing cold:

- **`value`** — the field's current value (itself a signal you can read or, depending on context, write).
- **`valid()`** — true only when the field has no validation errors **and** no validators still pending.
- **`invalid()`** — true when the field has one or more validation errors, regardless of whether other validators are still pending.
- **`pending()`** — true while an async validator on the field is still running.
- **`dirty()`** — true once the value has been changed from its initial value.
- **`touched()`** — true once the field has been interacted with and then lost focus (or the equivalent interaction signal).
- **`disabled()`**, **`readonly()`**, **`hidden()`** — the field's interaction/visibility state, which (as covered below) can be driven declaratively.
- **`submitting()`** — true while the enclosing form is mid-submission.
- **`name`** — the field's identifier within the tree.
- **`disabledReasons()`** — the reason(s) a disabled field is disabled, when that's been specified declaratively.

### The asymmetry: `!valid()` is not the same claim as `invalid()`

This is the single most important piece of state-machine reasoning in this lesson, and it's easy to get backwards if you assume `valid` and `invalid` are simple opposites the way they'd be in a boolean toggle.

They are **not** perfect opposites, because of the pending case. Picture a username field with an async validator that checks the server for availability:

- The user types a username. The sync shape checks (non-empty, length) pass instantly. The async "is this taken" check kicks off and is still in flight.
- At this instant: no errors exist yet, so `invalid()` is `false`. But a validator is still pending, so `valid()` is *also* `false` — validity requires the absence of errors **and** the absence of pending validators, and the pending validator hasn't reported in.

So in that window, both `valid()` and `invalid()` report `false` simultaneously. The field is in a genuine third state — "don't know yet" — and if you'd written your submit-button logic as `disabled: !valid()`, that's correct (you shouldn't let someone submit while a check is in flight). But if you'd written it as `showErrorStyling: invalid()`, that's also correct and won't false-flag the field as broken while it's merely waiting. The bug shows up when someone conflates the two and writes logic assuming `!valid()` means "something is wrong" — it doesn't. It means "not yet confirmed clean," which includes both "actually wrong" and "still checking."

Here's that lifecycle as a state machine, showing exactly where `valid()` and `invalid()` diverge:

```mermaid
stateDiagram-v2
    [*] --> Pristine
    Pristine --> Touched: user focuses then blurs
    Pristine --> Dirty: user changes value
    Touched --> Dirty: user changes value
    Dirty --> Validating: sync checks pass,<br/>async validator starts
    Validating --> Valid: no errors AND<br/>no validators pending
    Validating --> Invalid: an error is reported<br/>(even if others still pending)
    Valid --> Dirty: value changes again
    Invalid --> Validating: value changes,<br/>revalidation starts
    Dirty --> Submitting: form submitted
    Validating --> Submitting: submit attempted<br/>while pending (blocked by !valid())
    Submitting --> [*]

    note right of Validating
        Here invalid() is false
        (no errors yet) AND
        valid() is also false
        (a validator is still pending).
        !valid() != invalid().
    end note
```

### v22 additions worth knowing the names of

A handful of Signal Forms features landed alongside stability in v22. Know what they're for; treat exact signatures as something to look up rather than something to write from memory:

- **`FormRoot`** — a directive-level concept for the top of a form tree, analogous to how `[formGroup]` anchors a reactive form at the `<form>` element.
- **`submit()`** — a helper for handling form submission through the Signal Forms flow.
- **`validateStandardSchema()`** — validation support for schemas defined against a standard schema convention, including schemas that are constructed dynamically rather than fixed at compile time.
- **The `when` property** — a declarative way to make `disabled`, `readonly`, and `hidden` conditional on other state in the form, rather than imperatively toggling them.
- **CSS status classes** — Signal Forms can apply CSS classes reflecting a field's status (valid, invalid, pending, and so on) automatically, configured via `provideSignalFormsConfig()` and a class-name-mapping mechanism referred to as `NG_STATUS_CLASSES`.
- **`compatForm`** — the bridge, covered next.

The pieces involved in a Signal Forms binding, and how they relate:

```mermaid
classDiagram
    class ModelSignal {
        signal of raw form data
    }
    class FieldTree {
        mirrors model shape
        one node per field
    }
    class FieldState {
        value
        valid()
        invalid()
        pending()
        dirty()
        touched()
        disabled()
        readonly()
        hidden()
        submitting()
        name
        disabledReasons()
    }
    class FormFieldDirective {
        [formField] input
        binds template control to a FieldTree node
    }
    class TemplateInput {
        native input element
    }

    ModelSignal --> FieldTree : "passed to form()"
    FieldTree "1" --> "many" FieldState : "each node exposes"
    TemplateInput --> FormFieldDirective : "[formField]=tree.someField"
    FormFieldDirective --> FieldState : "reads and writes"
```

### compatForm: the bridge, not a competition

The existence of `compatForm` is itself the clearest evidence that the Angular team does not see this as reactive-forms-versus-Signal-Forms. It's explicitly a bridging mechanism between the two systems — a way to connect Signal Forms machinery to a reactive-forms-based form (or vice versa), which matters enormously for a large existing application that wants to introduce Signal Forms incrementally, feature by feature, rather than as an all-or-nothing rewrite.

Treat `compatForm` as your answer whenever someone frames this as a binary choice you have to make once for the whole app. You don't. A big reactive-forms application can grow new signals-first sections and bridge them where the two need to talk to each other.

---

## The workflow (copy this)

1. **Ask what kind of ground you're building on.** Existing app with reactive forms already wired through the feature area you're touching? Stay in reactive forms — don't introduce a second forms paradigm into one form. Brand-new app, or a genuinely new feature area in a signals-first codebase? Reach for Signal Forms. A single trivial input with no cross-field logic? Template-driven is legitimate and often less code.
2. **For a reactive form:** declare the `FormGroup`/`FormControl`/`FormArray` shape explicitly in the component class, let TypeScript infer the typed-forms value shape, attach sync validators inline and async validators where server round-trips are required, and bind the template with `[formGroup]` / `formControlName` / `formArrayName`.
3. **For a Signal Forms form:** hold your model in a `signal()`, call `form(model, schema?)` to get a `FieldTree`, bind each input with `[formField]="tree.someField"`, and read per-field state off the `FieldState` signals (`valid()`, `invalid()`, `pending()`, etc.) rather than re-deriving it yourself.
4. **Reason about validity state with the asymmetry in mind.** Before writing any logic that gates on `valid()` or `invalid()`, ask explicitly: does this need to be true only when we're sure the field is clean (`valid()`), or true whenever we know something's wrong (`invalid()`)? Don't write `!valid()` when you mean `invalid()`.
5. **If a form needs to cross the reactive/Signal Forms boundary** — say, a signals-first form needs to read from or write to a reactive-forms-backed service — reach for `compatForm` rather than duplicating form state in both systems.
6. **Sanity-check any Signal Forms code or tutorial you didn't write against the rename lineage**: if you see `[control]` or `[field]` as a binding, or bare `field` on a validation-error object where you'd expect `fieldTree`, treat the source as stale and verify the current API shape before trusting it.

---

## Produce the artifact

Build a small "add a team member" feature that exercises both systems side by side, so the contrast — and the rename hazard — are concrete in your own code rather than abstract.

**Part A — reactive forms, dynamic array.** A component with a `FormGroup` containing a `teamName` control and a `members` `FormArray` of `FormGroup`s, each holding a `name` and `email` `FormControl`. Wire an "Add member" button that pushes a new `FormGroup` into the array, and a "Remove" button per row that removes it. Give `email` a sync `Validators.email` check and a stubbed async validator (an observable that resolves after a short delay to simulate a server round-trip) checking for duplicate emails within the array. Render the array with the template iterating `members.controls`, and show the array's aggregate `status` somewhere on screen so you can watch it move through `PENDING` while the async check runs.

**Part B — Signal Forms, same shape.** Re-implement the same "team name plus list of members" form using `form()` over a model signal and `[formField]` bindings. Since Signal Forms' array/list ergonomics are less established in what's documented here, it's fine to keep this part to a fixed small number of member fields (skip the dynamic add/remove) and focus the exercise on getting a schema-validated field working correctly with `[formField]`, plus a submit button whose `disabled` state is driven off the asymmetry: disabled when `!valid()` (covers both "has errors" and "still checking"), with a separate small "checking availability..." indicator driven off `pending()` specifically, and error text driven off `invalid()` specifically — so the three signals are each doing a job the others can't.

**Part C — the bridge, in prose.** Write two or three sentences (a code comment is fine) describing where in a real application you'd reach for `compatForm` between these two forms if they needed to share state — for instance, if the reactive-forms "team name" needed to also be reflected into a signals-first dashboard elsewhere in the app.

When you're done, you should be able to point at Part A and say "this is what ninety percent of forms code in an existing app looks like," and point at Part B and say "this is what I'd start with on a new feature," without either statement sounding like a concession.

---

## Pitfalls

- **Treating Signal Forms as the deprecation of reactive forms.** It isn't. Nothing in the official guidance retires reactive forms, and "remain a solid choice... especially for existing applications" is about as direct as framework docs get about *not* wanting a needless migration.
- **Copying `[control]` or `[field]` binding syntax from an older tutorial.** The directive is `FormField`/`[formField]` now; the earlier names were pre-release and the `Field` directive was removed outright, not kept as a deprecated alias.
- **Writing `field` instead of `fieldTree` when working with validation-error interfaces or field contexts** — the same rename that hit the binding directive also hit this piece of the vocabulary.
- **Assuming `!valid()` means `invalid()`.** It doesn't, whenever an async validator is in flight: both can be `false` at once. Gate submit buttons on `valid()`/`!valid()`, gate error-styling on `invalid()`, and don't conflate them.
- **Mixing reactive-forms and Signal Forms machinery inside a single form without going through `compatForm`.** If two forms genuinely need to talk to each other across the systems, that's what the bridge is for; hand-rolling the sync yourself is exactly the kind of thing that quietly breaks the first time one side's update timing changes.
- **Reaching for a full `FormGroup` (or a full Signal Forms tree) for a two-field form that would be simpler as template-driven.** Not every form needs a declared model in the component class.
- **Rebuilding `FormArray`-style dynamic-list behavior from scratch in Signal Forms based on guesswork.** The array/list story for Signal Forms wasn't confirmed in enough depth here to teach a specific API — if you need it, check the current docs rather than assuming it mirrors `FormArray` exactly.
- **Writing out exact validator or `schema()`/`apply()`/`validate()` call signatures from memory.** The conceptual shape — a schema attached as `form()`'s second argument, describing validation for the tree — is solid; the precise function signatures beyond `required` and `email` are not something to guess at in code you ship.

---

## Terms used

- **Template-driven forms** — the forms system where the control tree is derived from the template and `[(ngModel)]` bindings, with no explicit model declared in the component class.
- **Reactive forms** — the forms system where `FormControl`/`FormGroup`/`FormArray` are declared explicitly in the component class and the template binds to that model.
- **Typed forms** — reactive forms' controls carrying a generic value type, so the compiler knows the shape of `form.value` instead of treating it as `any`.
- **`FormArray`** — a reactive-forms control representing an ordered, resizable list of controls, used for "add another item" style dynamic fields.
- **Sync validator** — a validation function that returns an errors object (or `null`) immediately.
- **Async validator** — a validation function returning an observable or promise, used for checks that require a round trip (e.g., server-side uniqueness checks); a control sits in a pending status until all its async validators resolve.
- **Signal Forms** — the signals-native forms system, stable as of v22, at the `@angular/forms/signals` entry point.
- **`form()`** — the Signal Forms entry function; takes a model signal (and an optional schema) and returns a `FieldTree`.
- **`FieldTree`** — the reactive tree structure `form()` returns, mirroring the model's shape, where each node carries its own field state.
- **`FormField` / `[formField]`** — the current, stable directive and binding used to connect a template control to a node in a `FieldTree`. Formerly `Field`/`[field]` (v21 pre-release), formerly `Control` before that; the `Field` directive was removed, not kept.
- **`fieldTree`** — the current name for what validation-error interfaces and field contexts call the field reference; formerly `field`.
- **`FieldState`** — the bundle of signals a field in a `FieldTree` exposes: `value`, `valid()`, `invalid()`, `pending()`, `dirty()`, `touched()`, `disabled()`, `readonly()`, `hidden()`, `submitting()`, `name`, `disabledReasons()`.
- **`valid()` / `invalid()` asymmetry** — `valid()` requires no errors and no pending validators; `invalid()` is true whenever there are errors, regardless of pending state. The two can both be `false` simultaneously.
- **`FormRoot`** — a v22 Signal Forms concept anchoring the top of a form tree.
- **`submit()`** — a v22 Signal Forms helper for handling submission.
- **`validateStandardSchema()`** — v22 validation support for standard-schema-based validators, including dynamically constructed schemas.
- **`when` property** — a v22 declarative mechanism for making `disabled`/`readonly`/`hidden` conditional on other form state.
- **`provideSignalFormsConfig()` / `NG_STATUS_CLASSES`** — v22 configuration for automatically applying CSS classes based on field status.
- **`compatForm`** — the v22 bridge connecting Signal Forms and reactive forms, for applications that need both systems to interoperate rather than picking exactly one.

---

## Going deeper

- Read angular.dev's own forms overview and its explicit comparison language between reactive forms and Signal Forms — this lesson's central claim (neither is deprecated) comes directly from that page, and it's worth reading in the framework's own words rather than secondhand.
- Trace the `Control` → `Field`/`[field]` → `FormField`/`[formField]` rename lineage yourself by looking at the dated release notes or changelog entries for v21 pre-releases versus the v22 stable release — seeing the actual dates attached to each name reinforces the "can I date this content" instinct this lesson is trying to build.
- Once comfortable with both, try porting one section of a real reactive-forms feature to Signal Forms using `compatForm` as the seam, specifically to feel where the bridge is smooth and where it makes you think harder about which system owns a given piece of state.
- For the `FieldState` asymmetry, deliberately write a small harness with a fake async validator on a settable delay, and log `valid()`/`invalid()`/`pending()` on every tick — watching the three signals disagree in real time is a faster way to internalize the asymmetry than reading about it.
