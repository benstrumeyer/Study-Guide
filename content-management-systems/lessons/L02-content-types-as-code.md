# Rung 2 — Content Types as Code

> In a coupled .NET CMS, the content type is not a description of a schema — it *is* the schema, the API your templates consume, and the form the editor fills out, all generated from one C# class.

**Tier:** Beginner  ·  **Lesson handle:** In a coupled .NET CMS, define a page type as a class with at least five differently-typed properties, attach a template, render it, then add a sixth property and observe what happens to existing content.

---

## Intuition

Picture an ordinary paper form — the kind a government office hands you. Someone designed that form once: they decided there would be a box for your name, a box for your date of birth, a checkbox for marital status, a larger box for "reason for visit." That design decision produced three things simultaneously, even though it doesn't feel like it: it produced the *filing system* (every completed form gets stored in a folder with the same shape, so any clerk can find the date-of-birth box on any form), it produced the *contract* (whoever processes the form knows exactly what data will be there and in what format), and it produced the *user interface* (the citizen filling it out sees boxes, labels and instructions, not a blank sheet of paper).

Now imagine that instead of a print shop designing that form once and everyone living with it, the form redraws itself the instant someone edits its blueprint. Add a box, and every clerk's blank form now has that box. Change a label, and the citizen sees the new label tomorrow morning. That is unusual for paper, but it is exactly how a coupled .NET CMS treats a content type. You do not draw a form and separately write code that reads the form's answers. You write one artifact — a plain C# class with properties — and the editing form, the storage shape, and the data your template receives all fall out of that single class automatically.

This is the rung where the phrase "content type" stops being CMS jargon and becomes something you can point at in an IDE. A content type is a class. Its properties are fields. The attributes decorating those properties are the difference between a field that renders as a single-line text box and one that renders as a rich-text editor with a formatting toolbar. When you compile your project and start the site, the CMS inspects your classes — this process is often called *model synchronization* — and produces (or updates) the editing experience to match. There is no separate schema file to keep in sync by hand, and that absence is either the best thing about this model or the thing that bites you later, depending entirely on the discipline you bring to it.

The core discomfort worth sitting with now: in a normal application, your database schema, your API contract and your UI are three separate artifacts that you deliberately keep loosely coupled, because each one is allowed to evolve on its own terms. Here, they are one artifact by design. That is not a bug you work around — it is the entire value proposition of this style of CMS, and everything that feels awkward about it later (why can't I just rename this field, why does deleting a property feel so dangerous) traces straight back to this rung.

---

## What's actually happening

### The class is doing three jobs at once

Take the simplest possible example: a page that needs a headline, a body, and a hero image. In a coupled .NET CMS you express that as a class — call it an "article page" type — with a string property for the headline, a rich-text (sometimes called XHTML) property for the body, and a content-reference or media-reference property for the hero image. Attributes on each property carry the editing metadata: a display name ("Headline" instead of the raw property name), a help/description string the editor sees under the field, a group name that controls which tab of the editing form the field appears on, an order number that controls where in that tab it appears, and a flag for whether the field is required before the editor can publish.

Compile that class, start the site, and three things exist that did not exist a moment before:

1. **A storage schema.** The CMS's content store now has a slot for a headline, a slot for a body, a slot for a hero image reference, scoped to this content type.
2. **A template contract.** Your Razor view (or component) for this page type can now assume a strongly-typed model with a `Headline` property, a `Body` property, and a `HeroImage` property. The compiler enforces that contract — if you typo the property name in your view, the build fails, not a production 500 six weeks later.
3. **An editor UI.** A content editor logging into the CMS and creating a new page of this type sees a form with a headline box, a rich-text body editor, and a media picker for the hero image, laid out according to your group and order attributes, labeled with your display names, validated by your required flags.

You wrote one thing. You got three things, all guaranteed to agree with each other, because they are literally reflections of the same class rather than three artifacts a human has to keep in sync by convention.

```mermaid
flowchart TD
    A["C# class: ArticlePage<br/>(properties + attributes)"] --> B["Storage schema<br/>(what gets persisted per item)"]
    A --> C["Template contract<br/>(strongly-typed model your view consumes)"]
    A --> D["Editor UI<br/>(form fields, labels, groups, widgets)"]
    B -.->|"same source,<br/>always agree"| C
    C -.->|"same source,<br/>always agree"| D
```

Compare that to the traditional three-artifact world: a database migration written by hand, an API DTO written by hand, and a UI form written by hand, with a human responsible for noticing when one of the three drifts from the other two. That drift is a constant, low-grade source of bugs in ordinary web development — the field the front end expects but the API stopped sending, the column the migration added that the DTO never picked up. The coupled-CMS content type eliminates that entire category of bug by construction, at the cost of the class now controlling more than a typical domain class controls. You are not just modeling data; you are authoring a user interface, whether you meant to or not.

### Why property *kind* is the real decision, not property *name*

It is tempting to think of picking a property's type the way you'd pick a database column type — a formality, mostly about storage size. It is not that here. The property kind is a *promise about what the editor is allowed to put in that box*, and every promise you make (or fail to make) becomes a constraint your template either can rely on or must defensively guard against.

Consider the difference between these choices for "the price of a product":

- A **plain string** property. The editor can type "19.99", "$19.99", "nineteen ninety-nine", or leave it completely empty and type "call for pricing" instead. Your template gets a string and has to guess what it means. Sorting by price, filtering by price range, and feeding price to a second channel (an app, a partner feed) are all now either impossible or built on parsing folklore.
- A **rich-text / XHTML** property. Now the editor can bold the price, put it in a bulleted list, or embed a whole promotional paragraph where the price used to be. This is the worst choice for structured data and the single most common modelling mistake in this field, because rich text is deliberately unconstrained — it is built to hold *anything*, which means it structurally asserts *nothing*.
- A **numeric property with a defined format**. Now the editor can only enter a number. Your template can sort by it, format it consistently, feed it to an API, run a "under $20" filter — because the type itself has ruled out every ambiguous case.

The lesson generalizes: a string field, a rich-text field, a content reference, a content area, a media reference, a date field and a selection list are not interchangeable flavors of "a box to put stuff in." Each one draws a different boundary around what the editor can do, and your renderer's job gets easier or harder in direct proportion to how honestly that boundary was drawn. Choosing the loosest type available — rich text, mainly — because it feels safest ("it can hold anything, so I won't have to change it later") is exactly backwards. It *can* hold anything, which is precisely why nothing downstream of it can trust anything about what's inside.

```mermaid
flowchart LR
    subgraph Loose["Loose type choice"]
        L1["Rich-text field:<br/>&quot;$19.99 - on sale!&quot;"] --> L2["Template must regex-parse<br/>free text to find a number"]
        L2 --> L3["Sorting, filtering, second-channel<br/>consumption: unreliable or impossible"]
    end
    subgraph Strict["Honest type choice"]
        S1["Decimal field: 19.99<br/>Boolean field: onSale = true"] --> S2["Template reads<br/>two typed values directly"]
        S2 --> S3["Sorting, filtering, second-channel<br/>consumption: trivial"]
    end
```

### Two consequences that fall straight out of "class equals schema"

Because the class *is* the schema, two ordinary schema-evolution rules from relational databases apply here too, but with sharper teeth, because the "schema change" is a code change reviewed the same way as any other commit — which makes it easy to forget it is also a data-migration event.

**Adding a property does not backfill it.** The moment you add a new property to a content type and deploy, every content item created before that deploy simply has no value for that property — not a default, not an empty string necessarily, but the absence of a value, whatever "absence" means for that property's type (often `null`, or a type's own notion of unset). Your template, from that day forward, must tolerate absence for that property, forever, because there will always be older items that predate the property's existence, and even the assumption "editors will go back and fill it in" is a hope, not a guarantee. A template that assumes every property always has a value is one content-type change away from a null-reference exception on a page that has been live for a year.

**Removing or renaming a property is destructive**, in the same way `DROP COLUMN` is destructive to a relational table, and for the identical reason: the data that lived in that slot on every existing content item has nowhere to go. Renaming is functionally a delete-then-add from the platform's point of view unless the CMS gives you an explicit rename/migration path — the old property's stored values do not follow the new property name automatically just because a human can see they're "the same field." This is why teams that work seriously in this model borrow the **expand/contract** discipline straight from relational schema migration: add the new property alongside the old one, write to both (or backfill the new one from the old), cut the templates over to the new property, confirm nothing still reads the old one, and only then remove the old property. Skipping straight to a rename-in-place is how you lose a content field's history on a Friday afternoon and discover it on a Monday morning.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Cls as Content type class
    participant Sync as Model sync
    participant Old as Existing content items
    participant Ed as Editor
    Dev->>Cls: Add property "SubHeadline"
    Dev->>Sync: Deploy / start site
    Sync->>Cls: Inspect class
    Sync-->>Ed: New field appears in editor form
    Note over Old: Existing items have no value<br/>for SubHeadline (absence, not default)
    Ed->>Old: Opens an old item
    Ed-->>Ed: Sees SubHeadline empty,<br/>must fill in manually if desired
    Note over Dev,Old: Template must render correctly<br/>whether SubHeadline is present or absent
```

### The class is also, quietly, a UI spec

Because attributes control display name, grouping, ordering, help text and required-ness, writing a content type is partly a user-experience task performed by whoever writes the class — usually a developer who has never done UX work and may not think of themselves as doing any now. A property named `Hdln` with no display-name attribute shows up in the editor as literally "Hdln" unless you override it. A property with no help text leaves the editor guessing what "Summary" is supposed to summarize, or how long is too long. A property marked required that an editor genuinely cannot fill in yet (a hero image that hasn't been shot) blocks publishing on something outside their control. None of this is exotic — it is the ordinary discipline of naming things clearly and writing a one-line hint — but it is easy to skip because it doesn't look like "real" engineering. It is real engineering. The editor experiencing your class every day is a user of a system you shipped, exactly as much as a visitor hitting the rendered page is.

### Why this rung comes before composition, lifecycle, or modelling depth

You cannot meaningfully talk about composing blocks into a page (Rung 3), or about a content item moving through draft → review → publish (Rung 4), or about modelling a *thing* rather than a page shape (Rung 5), until you can express "here is a type with fields" at all. This rung is the alphabet the rest of the guide is written in. It is also deliberately anchored in the coupled .NET world — Optimizely (formerly Episerver) as the reference implementation, with Sitecore as its closest peer — precisely so that headless CMSs, when they show up at Rung 6, read as a *variation* on this idea (the schema still gets defined somewhere, just outside your application process, over an API) rather than as the default the guide assumes everywhere.

---

## The workflow (copy this)

A repeatable sequence for defining, evolving, and safely retiring a content-type property in a coupled .NET CMS.

1. **Name the thing, not the layout.** Before writing a property, ask what real-world fact it represents — a headline, a publish date, a product's SKU — rather than what box it will occupy on a comp a designer handed you. A property named after a fact is reusable; a property named after a layout slot ("RightColumnText") is not.

2. **Choose the tightest type that is still honest.** Pick the most constrained property kind that can actually hold every legitimate value an editor will need. Reach for a structured type (string, number, date, reference, selection list) before reaching for rich text. Ask explicitly: "will any second consumer — another template, another channel, a search index — ever need to read this value programmatically?" If yes, rich text is disqualified immediately.

3. **Decorate with the editor in mind.** Add a clear display name, a one-line help/description string that answers the question an editor will actually have ("what goes here?"), a sensible group and order so related fields sit together, and a required flag only where publishing without a value is genuinely wrong, not merely untidy.

4. **Compile, sync, and look at the form as an editor would.** Start the site and open the editing experience for the type. Read it as someone with no engineering context would read it. If a label or hint confuses you, it will confuse them more.

5. **Build the template against the typed model, and assume absence.** Write the view or component that consumes the strongly-typed model your class produced. For every property, explicitly decide what happens when the value is absent — a placeholder, a skipped block, a fallback — rather than letting an unhandled absence become a runtime failure.

6. **When a property must change, expand before you contract.** Never rename or repurpose an existing property in place. Add the new property alongside the old one, migrate or backfill values, cut every template reference over to the new property, confirm nothing in the codebase still reads the old one, and only then remove the old property in a later, separate step.

7. **When a property is genuinely obsolete, retire it deliberately.** Confirm no template renders it and no editor workflow depends on it, communicate the removal to whoever owns editorial content (a property vanishing from the form is a surprise to the person who used to fill it in), then remove it — understanding that removal discards whatever values existing items were still holding in that slot.

---

## Produce the artifact

The handle for this rung, worked through step by step:

**Part one — define and render.** In a coupled .NET CMS, define a page content type as a class with at least five differently-typed properties. Aim for real variety rather than five strings — for example: a plain string (headline), a rich-text/XHTML field (body), a date (publish date), a content reference or media reference (hero image), and a selection list or boolean (a category or a "featured" flag). Attach display names and at least one help-text string. Attach a template to the type, compile, start the site, create one item of this type through the editor UI, fill in every field, and render it on the front end. Confirm the rendered page reflects every value you entered.

**Part two — observe evolution.** With that item still published, add a sixth property to the class — something plausible, like a subtitle or an author reference. Redeploy and reopen the *existing* item you already created. Write down exactly what you observe:

- Does the new field appear in the editor form for the pre-existing item?
- What value does it show — truly empty, a type-specific default, or something else?
- Does the front-end render of that existing item break, silently omit the new field, or continue to work exactly as before? If your template references the new property without guarding for absence, does it throw?
- Now create a *second*, brand-new item of the same type. Compare its default state for the sixth property against the first item's. Are they actually the same, or does "new item" behave subtly differently from "old item that gained a field"?

The artifact is a short written record (half a page is enough) of those observations, plus the final class definition and template. The point of the exercise is not the six properties — it is watching, with your own eyes, that adding a property does not retroactively give old content a value, and internalizing what that means for every template you will ever write against a content type that might grow.

---

## Pitfalls

**Pitfall 1: Reaching for rich text as the default "safe" choice.**

The tell: a property that represents a clearly structured fact — a price, a date, a person's name, a product SKU — is modeled as rich text "just in case we need more flexibility later." The tell shows up months later when someone tries to sort, filter, or export that field and discovers it is actually free-form prose with the real value buried somewhere inside it.

Fix: default to the most structured type that can honestly hold the value. Reserve rich text for content that is genuinely prose — a body copy field, an explanatory paragraph — never for a value that has a real underlying shape (a number, a date, a fixed set of options).

**Pitfall 2: Renaming a property and assuming the data follows.**

The tell: a developer renames `Subheading` to `Subtitle` directly in the class because "it's the same field, just a better name," redeploys, and existing content shows the field as empty in the editor. The old values are still in the content store under the old property's storage key — they did not move, and nothing in the class change told them to.

Fix: treat every property rename as expand/contract, not as a rename. Add the new property, migrate the values (by code if there are many items, by hand if there are few), switch templates over, verify, then remove the old one.

**Pitfall 3: Writing a template that assumes every property is populated.**

The tell: a template dereferences a content-reference property or calls a method on a rich-text property without checking whether it has a value, and it works flawlessly in every test because every test item was created *after* the property existed and was filled in diligently. It throws in production the first time it renders an older item, or an item an editor genuinely left blank.

Fix: write every template as if the current property set includes at least one property added after the oldest live content item was created — because in any CMS more than a few months old, that is simply true. Guard every property read, and decide deliberately what "absent" should render as.

**Pitfall 4: Treating attribute metadata (display name, help text) as optional polish.**

The tell: a developer ships a content type where every property uses its raw C# name as the label and no field has help text, reasoning that "the editors will figure it out." Support tickets accumulate asking what a field is for, or editors put the wrong kind of content in a field because its purpose wasn't legible from the form.

Fix: treat the attributes as you would treat naming a public API — because that is exactly what they are, aimed at a non-engineer audience. A clear display name and a one-line hint cost a few minutes and prevent a slow trickle of confusion that otherwise never stops.

**Pitfall 5: Marking a property required because it feels important, not because publishing without it is actually wrong.**

The tell: an editor cannot publish a time-sensitive update because a "required" hero-image field hasn't been shot yet, even though the page would render perfectly well with a fallback image or no image at all. Required flags accumulate over time as developers mark "important-feeling" fields required by habit, and the editing team starts treating "required" as noise because it fires too often for things that were never truly blocking.

Fix: reserve required for fields whose absence would make the rendered page genuinely broken or misleading, not merely incomplete. When in doubt, make it optional and give the template a sensible fallback.

---

## Terms used

- **Content type** — A definition of a kind of content (a page type, a block type) expressed as a class. Its properties define the fields an item of that type has.

- **Content item** — A single instance of a content type — one actual page, one actual block — holding real values in the properties the type defines.

- **Property** — A single field on a content type: a piece of data an editor fills in and a template reads. Defined as a property on the C# class.

- **Attribute (on a property)** — Metadata attached to a property that controls its editing experience: display name, help/description text, grouping, ordering, and whether it is required. Does not change what the property stores, only how it is presented and validated.

- **Model synchronization** — The process, run when the CMS starts (typically after a build), by which the platform inspects your content-type classes and updates the underlying storage schema and editor UI to match.

- **Template** — The code (a Razor view or equivalent) that renders a content item of a given type. Consumes the strongly-typed model the content type produces.

- **Rich-text / XHTML field** — A property kind that accepts formatted, free-form text and embedded markup. Deliberately unconstrained, which makes it a poor choice for any value a second consumer needs to read programmatically.

- **Content reference** — A property kind that points to another content item (for example, a page pointing at a shared image or another page) rather than embedding a copy of that content's data.

- **Media reference** — A property kind that points specifically to a media asset (image, document, video) managed elsewhere in the content store.

- **Selection list** — A property kind constrained to a fixed set of options, presented to the editor as a dropdown, radio group, or similar control.

- **Backfill** — Populating a value for a newly added property on content items that existed before the property was added. Never happens automatically; must be done deliberately, by code or by hand.

- **Expand/contract** — A schema-evolution discipline: add the new shape alongside the old one, migrate consumers over one at a time, confirm nothing depends on the old shape, then remove it. Prevents destructive renames and in-place repurposing of a property.

---

## Going deeper

**Read:**
- Whatever content-type modelling documentation your specific coupled .NET CMS publishes for its current major version — the exact attribute names, the exact set of built-in property kinds, and the exact model-synchronization behavior are platform- and version-specific, and worth confirming directly against current docs rather than assuming from an older project.
- Any general treatment of "expand and contract" database schema migration — the discipline is identical whether the underlying store is a relational table or a coupled CMS's content store, because the failure mode (destroying data that had nowhere to go on a rename) is identical.

**Practice:**
- Take an existing content type in a codebase you have access to and audit every property for type honesty: for each rich-text field, ask whether it is holding genuinely unstructured prose or a structured fact wearing a rich-text costume. List every field you would change if you could.
- Deliberately break the "absence" assumption: pick a template, comment out its handling for one property, and feed it the oldest content item you can find that predates that property. See what actually happens, rather than assuming.
- Write the display name and help text for five properties in a content type you did not name, as if you were handing the form to someone who has never seen your codebase. Notice how many of your own assumptions about "obviously what this field is for" turn out not to be obvious at all.

**Bridge to Rung 3:**
This rung gives you a single content type with a fixed set of fields — a form the developer designed once, that an editor fills in but cannot rearrange. Rung 3 breaks that rigidity open: instead of a developer deciding in code that a page has a hero, then two columns, then a call to action, the page type instead offers a content area — a slot into which the editor assembles an ordered list of reusable blocks, each with its own content type built exactly the way this rung teaches. Composition is what turns a content type from a fixed form into a building block, and you cannot compose what you do not yet know how to define.
