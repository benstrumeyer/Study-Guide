# Content Modelling as Data Modelling

> Modelling things rather than layouts: escaping the page-shaped model, reference versus embed, and field ergonomics as correctness.

**Tier:** Intermediate
**Lesson handle:** content-management-systems/L05-content-modelling-as-data-modelling

## Intuition

Picture two ways of organizing a hardware store's inventory.

The first way: every time a new *kind of sale* happens, you build a new shelf shaped exactly like that sale. A "spring sale" shelf, with the hammers and the seed packets and the sale sign all screwed into one fixed wooden frame. A "clearance" shelf, built the same way, with different items screwed into the same style of frame. A "new arrivals" shelf, another custom frame. Every shelf is bespoke carpentry. It looks great in the showroom. Then a customer asks the register clerk, "how many hammers do we have across the whole store?" — and there is no answer, because "hammer" was never a thing in your system. Hammers only existed as planks nailed onto whichever shelf they happened to be displayed on. You'd have to walk every shelf, eyeball every plank, and count.

The second way: you keep an actual inventory. A "hammer" is a real record — SKU, price, weight, supplier — that exists once, independent of any shelf. Shelves still exist, and they still get built for spring sales and clearance events, but a shelf is just a *display* that points at inventory records. Ask "how many hammers do we have" and the answer is a lookup, not an expedition. Put the hammer on sale and every shelf displaying it reflects the new price, because they were never holding a hammer — they were holding a pointer to one.

That difference — bespoke shelves that fuse the item with its display, versus real inventory that display shelves merely point at — is the entire difference between a **page-shaped content model** and a **thing-shaped content model**. Rung 2 taught you that a content type is a C# class with fields an editor fills in. Rung 3 taught you that those types can be composed into blocks an editor assembles. Neither rung told you *what the class should actually describe*. This rung does. And the uncomfortable truth is that most CMS projects get this wrong the first time, because the input they're given — a set of page designs from a designer — looks exactly like a set of pages, and it takes discipline to see the *entities* hiding underneath the *layouts*.

This is a data-modelling lesson wearing a CMS costume. Everything about entities, relationships, cardinality, and normalization that you'd apply to a database schema applies here too — the discipline itself lives in [../../data-modeling/_index.md](../../data-modeling/_index.md), and if the words "entity," "join table," or "surrogate key" are unfamiliar, that guide is the place to build them before continuing. What's specific to a CMS is *why* the same discipline gets abandoned so easily here, and what it costs when it is.

## What's actually happening

### The page-shaped model, and why it's so tempting

A designer hands you a comp for a Product Detail Page: hero image, name, price, a paragraph of marketing copy, a spec table, three related-product cards, and a call-to-action button. The path of least resistance — and rung 2 made this path easy — is to open the CMS and declare a content type called `ProductDetailPage`: an image field, a string, a number, a rich-text field for the copy, another rich-text field for the specs because "it's just a table, I'll let the editor format it," a content area for the related cards, a button block. Compile. It works. The editor fills it in. It renders exactly like the comp. Ship it.

Now marketing wants a Product Comparison Page, showing three products side by side with just name, price, and one spec. There's no `ProductDetailPage` type that fits — it's shaped like a full page, not like the one fact you need three times over. So you build a second type, `ProductComparisonPage`, with its own name field, its own price field, its own rich-text specs. Now the price of a given product exists in two unrelated places that a human has to keep in sync by hand, forever, and nothing in the system knows they're the same product. Then the mobile app team asks for a products feed. There is no products feed. There are only pages, and a page is not an API-shaped thing — it's a document meant to be read by a human eyeball, not queried by a second consumer.

This is the **page-shaped model**: a content type per layout, with the facts an editor actually cares about (price, spec, name) buried as loose fields or, worse, as prose inside a rich-text blob because that's how the comp drew them. It is not a failure of skill. It is the *natural* output of designing from a visual comp instead of from a domain, and it is why rung 5 sits exactly where it does — you now know how to build types (rung 2) and compose them (rung 3), so you're capable of building the wrong thing fluently.

### Rich text is the `varchar(max)` of content modelling

Every experienced database engineer knows the smell of a `notes` column that accepts anything: it's the column where structure goes to die, because it's easier to jam a new fact into free text than to alter the schema. A rich-text field in a CMS is that column, wearing an editor toolbar.

Rich text is not wrong — prose genuinely is prose, and an article body should be rich text. The failure is putting *structured facts* inside it: a spec table with rows that have a name and a value, a speaker's name and title before a quote, an event's date and venue, a product's price. Once a fact lives inside rich text, it has left the type system. Nothing can query it, filter by it, sort by it, or hand it to a second channel, because as far as the CMS is concerned that field contains one opaque string of HTML. The fact is *visible* to a human reading the rendered page, and *invisible* to every piece of software that isn't a human eyeball.

You can tell a rich-text field is hiding structure by asking one question of every paragraph an editor writes into it: **"if I asked for this fact by itself, could I get it?"** If the answer is no — if getting "the price" means parsing a paragraph — the fact belongs in its own field, and the rich-text field should shrink to cover only the genuinely unstructured prose around it.

### Model the thing, not the page

The corrective is straightforward to state and takes discipline to do: identify the **entities** in your domain — the nouns a business person would say out loud, independent of any one page — and give each one a content type of its own. A Product. An Event. A Person. An Article. Then treat every page, every card, every feed entry as a *rendering* of one of those entities, not as a container that happens to hold its data.

```mermaid
flowchart LR
    subgraph Before["Page-shaped model"]
        P1["ProductDetailPage<br/>(name, price, specs-as-richtext)"]
        P2["ProductComparisonPage<br/>(name, price, specs-as-richtext)"]
        P3["ProductEmailPromo<br/>(name, price, specs-as-richtext)"]
    end
    subgraph After["Thing-shaped model"]
        E["Product entity<br/>(name, price, structured specs)"]
        R1["Detail page renderer"]
        R2["Comparison page renderer"]
        R3["Email promo renderer"]
        E --> R1
        E --> R2
        E --> R3
    end
    Before -. "same product,<br/>three unrelated copies,<br/>drifts silently" .-> After
```

Once the Product exists once, the detail page, the comparison table, the email promo, and the mobile app's product feed are all just different lenses onto the same record. Change the price once; every lens is correct. This is the same argument as normalization in a relational schema — one fact, one place — applied to editorial content instead of transactional rows.

There is a real cost to this move, and naming it honestly matters: modelling entities separately from pages means an editor now navigates to *two* places to fully author a product page — the Product entity to set the facts, and the page (or the page's slot) to arrange how those facts are presented. That extra click is real editorial friction. It is also, almost always, worth it the moment a second consumer of the same fact shows up — and in practice a second consumer always shows up, because marketing always eventually wants the same product in an email, a feed, or a partner export.

### Reference versus embed, and why the tradeoff is sharper here

Data modelling gives you a standing choice whenever one entity relates to another: store a **reference** to the related entity (a pointer, resolved at read time) or **embed** a copy of its data directly. Both are legitimate; the choice is about what changes together and how often.

Inside a CMS, this choice appears constantly and its cost profile is different from a database's. In a database, embedding costs you a write-time update to every duplicate when the source changes, and that update is a script you control. In a CMS, embedding costs you an editor somewhere failing to notice a change needed updating in five other places, because there is no migration to run — an editor just has to *remember*, and editors turn over, get busy, and forget. A **referenced** Author is edited once, on their own record, and every article referencing them picks up the change automatically. An **embedded** author name — typed directly into each article as a plain string — duplicates the fact into every article that uses it, and nothing will tell you when article #340's copy of "Jane Okafor" drifts out of sync with her actual, updated byline after she changes her name.

The corrective isn't "always reference" — that's its own trap, covered in Pitfalls below. It's to make the call the same way you would for a database schema: does this fact belong to the related entity and change independently of the thing pointing at it (reference it), or is it a snapshot that's supposed to be frozen at the moment of use (embed it, deliberately, and say so)?

```mermaid
erDiagram
    PRODUCT ||--o{ PRODUCT_SPEC : "has"
    PRODUCT }o--|| CATEGORY : "belongs to"
    PRODUCT }o--o{ RELATED_PRODUCT : "cross-sells"
    PRODUCT ||--o{ PAGE_SLOT : "rendered by"
    PAGE_SLOT }o--|| PAGE : "arranged on"
    PRODUCT {
        guid id
        string sku
        string name
        decimal price
        ref heroAsset
        ref category
    }
    PRODUCT_SPEC {
        string label
        string value
        int sortOrder
    }
    CATEGORY {
        string name
        ref parentCategory
    }
    PAGE {
        string slug
        string template
    }
    PAGE_SLOT {
        ref product
        string layoutVariant
    }
```

Read that diagram the way you'd read any ER sketch: `PRODUCT` is the entity — one record per real product, editable once. `PRODUCT_SPEC` is a genuine child entity (a spec row has a label, a value and an order — exactly the kind of structured fact that used to live buried in a rich-text table). `CATEGORY` is referenced, not embedded, because a category's name changes independent of any one product and every product in it should see the rename immediately. `PAGE_SLOT` is the deliberately thin join between "a page" and "the product it's displaying" — the page owns *how* the product is arranged (`layoutVariant`), the product owns *what is true about the product*. That's the whole trick of this rung, drawn as boxes: keep truth in the entity, keep arrangement in the page.

### Field ergonomics are correctness

Here's the idea that separates a content model that merely compiles from one that survives contact with real editors: **a field that editors consistently misuse is a field modelled wrong, no matter how defensible it looks in the class definition.**

Imagine you model "event date and time" as a single free-text string field because dates in different regions get written differently and you didn't want to fight with a date picker. Technically it renders. In practice, editors type "March 3rd," "3/3," "March 3, 2pm EST," and "TBD — check with Sarah" into that same field, in roughly equal measure, because nothing in the field itself told them what shape was expected. Now your renderer, your calendar feed, and your "upcoming this week" query all have to somehow parse arbitrary human text to find out if an event is upcoming. It cannot be done reliably, because the ambiguity is baked into stored data you can't retroactively fix — you'd have to open every event and manually reinterpret what the editor meant.

That failure did not happen because editors are careless. It happened because the *field* asked an unstructured question ("type the date, however you like") and got an unstructured answer. A structured date-and-time field, even one with clear inline guidance and a default timezone, would have made the wrong answer harder to type than the right one. This is the CMS-specific twist on a general data-modelling truth: **the schema is the interface**, and here the interface is used by a person, all day, under deadline pressure, without a code reviewer checking their work. A confusing field doesn't just produce bad UX — it produces bad *data*, silently, at scale, and you generally don't find out until a second consumer tries to read it.

The practical test: watch (or ask) how editors actually use a field, not how you intended it to be used. If they're routinely leaving it blank, stuffing something unexpected into it, or asking "wait, what goes here?" in Slack, the field is wrong, and no amount of training documentation fixes it — because the editors who received the training will eventually be replaced by editors who didn't.

### Why this rung sits at the midpoint

Everything below this rung was the platform doing something *for* you: giving you a class-to-editor-UI projection (rung 2), a composition mechanism (rung 3), a lifecycle state machine (rung 4). Content modelling is the first rung where the platform hands you a blank canvas and steps back. It cannot tell you whether "Product" should be one entity or three, whether specs belong in a child collection or a rich-text table, whether an author should be a reference or a name typed by hand. Those are judgment calls that live entirely with you, and they are the calls that determine whether the CMS still feels sane in year three or whether every editor has quietly built a personal cheat-sheet of workarounds for a model that fights them daily.

## The workflow (copy this)

Follow these steps whenever you're about to create a content type, especially one that started life as a page comp.

**Step 1: List the nouns a business person would say, not the pages a designer drew.**
Read the design comp or the request out loud and underline every noun that isn't purely about layout: product, event, author, location, offer. Ignore "hero section," "call to action," "related items grid" for now — those are layout words, not domain words.

**Step 2: For each noun, ask "does this exist independent of any one page?"**
If the same Product will appear on a detail page, a comparison table, a search result, and an email — yes, it's independent, and it needs its own content type. If the fact only ever exists in the context of exactly one page and never will elsewhere (a page's own SEO meta description, say), it can stay local to the page.

**Step 3: Extract every structured fact out of rich text.**
For every rich-text field in your draft model, list the facts a second system might one day want out of it: a price, a date, a name, a quantity, a status. Any fact on that list gets its own typed field. What remains genuinely unstructured — actual prose — stays rich text, and should now be visibly smaller in scope.

**Step 4: Decide reference vs. embed for every relationship, and write the reason down.**
For each connection between two entities, ask: if the related entity changes, should every place that uses it see the change automatically (reference), or should this be a snapshot frozen at a point in time (embed, and say why — e.g., "we embed the price at time of order because historical orders must not retroactively change"). An undocumented choice here is a bug waiting for the day someone asks "why didn't this update?"

**Step 5: Surface every many-to-many as its own type, exactly as in relational modelling.**
"A product can be tagged with many categories, and a category groups many products" needs a real join, and if that join carries its own facts (display order, a curated blurb for why this product is in this category), it's a real content type, not just a list of references.

**Step 6: Pilot the field with a real editor before you ship it.**
Hand the draft type to someone who is not you and ask them to fill it in for one real example, with no explanation beyond what's visible in the editor UI. Watch where they hesitate. Every hesitation is a field ergonomics defect, and it is far cheaper to fix before a hundred items have been created against the flawed version.

**Step 7: Name the type after the thing, not the page.**
`Product`, not `ProductDetailPage`. `Event`, not `EventLandingPage`. If you can't name a type without the word "Page" in it, ask again whether you're modelling a thing or a layout — and if it genuinely is page-local content with no other consumer, that's fine, just be honest that it's a page, not an entity, and don't force it into the entity ladder.

## Produce the artifact

Pick one entity in your site that currently exists as a page type, and remodel it as a thing. Use this template; fill in the blanks with your real domain.

```
CURRENT STATE (page-shaped):
  Type name: <e.g. ProductDetailPage>
  Fields as currently modelled:
    - <field>            <current type, e.g. richtext>
    - <field>            <current type>
    ...
  Other page types that duplicate the same real-world facts:
    - <e.g. ProductComparisonPage — duplicates name, price>
    - <e.g. ProductEmailPromo — duplicates name, price, hero image>

FIELDS PULLED OUT OF RICH TEXT:
  - <fact, e.g. "spec: weight">        was buried in: <which rich-text field>
  - <fact, e.g. "spec: warranty">      was buried in: <which rich-text field>
  ...
  (list every fact a second consumer would have needed to parse out of prose)

NEW ENTITY:
  Type name: <e.g. Product>
  Fields:
    - <field>   <type>        [reference | embed | plain]
    - <field>   <type>
    ...
  Child / join entities surfaced:
    - <e.g. ProductSpec — label, value, sortOrder>

REFERENCE vs EMBED DECISIONS:
  - <related entity, e.g. Category>: [REFERENCE] because <reason>
  - <related entity, e.g. price-at-order-time>: [EMBED] because <reason>
  ...

RENDERERS / CONSUMERS (proof this entity now feeds more than one page):
  - <e.g. Product detail page>
  - <e.g. Product comparison table>
  - <e.g. Mobile app product feed (second channel)>

FIELD ERGONOMICS CHECK:
  For each field, one line on how a real editor is expected to fill it,
  and what stops them from filling it wrong:
  - <field>: <expected input> — guided by <picker/validation/help text/example>
```

The artifact is done when the "second consumer" line is real — not hypothetical. If you can't name an actual second renderer or channel for the entity today, remodelling it is still probably correct (you're removing duplication and rich-text-buried facts either way), but say so honestly rather than inventing a channel that doesn't exist yet.

## Pitfalls

**Pitfall 1: Modelling everything as a reference, out of dogma.**
Having just learned that embedding causes drift, it's tempting to reference everything. But a reference has a cost: every render now has to resolve it, which means an extra fetch or join, and — crucially — a reference to a *mutable* fact can retroactively change history you didn't want changed. An order that references a live Product record will show today's price on last year's receipt if the price changed, which is usually wrong. The fix is the same discipline as choosing surrogate vs. natural keys: name the actual requirement (should this reflect current truth, or freeze a moment?) instead of defaulting to either extreme.

**Pitfall 2: Creating a content type per page instead of per thing, because the designer's comp made it easy.**
The tell: your content type list reads like a sitemap — `HomePage`, `AboutPage`, `ProductDetailPage`, `ProductComparisonPage` — rather than like a domain glossary. Fix: for every type with "Page" baked into a fact-bearing field name, ask whether that fact exists elsewhere too. If it does, extract the entity and make the page a renderer of it.

**Pitfall 3: Leaving a structured-looking fact in rich text because "it's just one table."**
The tell: a spec table, an itinerary, a pricing tier list, all typed directly into a rich-text editor because building three fields felt like overkill for "just one page." Fix: ask what happens the day someone wants that same spec table on a second page, or wants to sort products by one of those spec values. If the honest answer is "we'd have to re-type it," it's a modelling debt, and it compounds with every item created against the wrong shape.

**Pitfall 4: Confusing "this field is optional" with "this field can hold anything."**
The tell: a field is left as a generic text box because not every item needs it, so the team decided not to bother giving it real structure. Optionality and typing are independent decisions — a nullable, structured date field is still a structured date field. Fix: model the type correctly and make it optional/nullable, exactly as you would in a relational schema; don't downgrade the type as a workaround for it sometimes being empty.

**Pitfall 5: Skipping the editor pilot and shipping the model straight from the design comp.**
The tell: the model was built, reviewed by engineers, and shipped without a single non-engineer filling it in first. Fix: the field-ergonomics failures in this rung are invisible to the person who built the field, because they already know what it's for. They are only visible when someone who doesn't have that context tries to use it. Budget the pilot; it's cheaper than a content audit six months in.

**Pitfall 6: Treating the join table between two entities as "just a list of references" and forgetting it can carry facts.**
The tell: "a product belongs to many categories, and a category has many products" gets modelled as a plain multi-select reference field on each side, with no way to record, say, why a product is featured in a category, or in what order it should display there. Fix: the same rule from relational modelling applies — if you find yourself wanting to know something *about the connection itself*, the connection needs to become its own type, not just a pair of reference lists.

## Terms used

- **Page-shaped model** — a content model built as a content type per layout, where facts that belong to a real-world entity are duplicated across the types that display it.
- **Thing-shaped model** — a content model built around real-world entities (a Product, an Event, a Person), with pages and other renderers treated as views onto that entity rather than containers for it.
- **Reference** — a pointer from one content item to another, resolved at read time; edits to the referenced item are seen everywhere it's used.
- **Embed** — a copy of another entity's data stored directly inside the referencing item; stable and independent, but can silently drift out of sync with the source.
- **Field ergonomics** — how naturally and unambiguously a real editor can fill a field correctly, without external documentation; treated in this rung as a correctness property, not a UX nicety.
- **Structured fact** — a discrete, typed piece of information (a price, a date, a spec value) as opposed to prose; the thing that should never be left buried inside rich text.
- **Join / child entity** — a content type that exists specifically to represent a relationship between two other entities, especially when that relationship carries its own facts (order, label, date of connection).
- **Second consumer** — any renderer, app, feed or system other than the original page a content type was designed for; the practical test of whether an entity was modelled correctly.

## Going deeper

**Read:** Work through [../../data-modeling/_index.md](../../data-modeling/_index.md) in full if you haven't already — specifically the material on normalization and update anomalies. Every symptom described there ("change one fact, discover it lived in three places, and nothing stopped the third from drifting") is the exact symptom a page-shaped content model produces, just observed by an editor instead of a DBA.

**Practice:** Take the artifact you produced above and actually build it in a CMS you have access to — even a free tier of a headless product is enough. Create the new entity type, migrate one real page's content into it by hand, and rebuild that page as a renderer pulling from the entity. Then invent a second consumer for real: a second page, a JSON export, anything that reads the same entity a different way. Notice what became trivial because the fact existed once, and notice what got harder (the extra navigation to the entity record) — both are real, and a mature answer to "was this worth it" names both.

**Bridge to rung 6 — Headless and the Delivery Contract:**
This rung assumed the model itself is the hard part, and mostly stayed silent on *how* a second consumer actually gets the data out — whether that's a template in the same coupled application or an API call from an entirely separate front end. The next rung ([./L06-headless-and-the-delivery-contract.md](./L06-headless-and-the-delivery-contract.md)) takes the well-modelled entity you just built and asks what it costs, in each architecture, to actually deliver it to a second channel — because a correctly modelled Product is necessary for multi-channel reuse, but it is not sufficient; delivery is its own set of tradeoffs, and they compound directly on top of the modelling choices you just made here.
