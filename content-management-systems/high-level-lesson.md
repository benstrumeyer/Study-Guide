# Content Management Systems — The Whole Ladder

> How content management systems are built, chosen and lived with — all ten rungs, one file, in order.

This is the entire guide compressed into a single sitting. It follows the same ten rungs as the full ladder, each one building vocabulary and judgment the next rung assumes. The through-line to keep in your head throughout: **a CMS is the only major system you build where the primary users are not engineers, and the schema is edited daily by people who will never read your code.** Everything hard about this field falls out of that one sentence. Rungs 1–4 cover what the platform gives you. Rungs 5–8 cover what you must model and own yourself. Rungs 9–10 cover what it costs you over years.

---

## Part 1 — Content, Code, and the Tree

**Tier:** Beginner
**Lesson handle:** content-management-systems/L01-content-code-and-the-tree

### Intuition

Picture a magazine. One team designs the layout grid, the typefaces, the template every "Q&A" column follows — slow work, maybe once a year. Another team writes this month's actual articles and slots them into that grid by Thursday's deadline — fast work, every week. If those jobs were welded together, the magazine would publish four times a year instead of fifty-two. A CMS is that same separation, applied to a website: developers ship the container on an engineering cycle measured in sprints, editors fill it on a cycle measured in hours.

### What's actually happening

A CMS pulls "text and media that change often, edited by non-engineers" out of the deploy pipeline entirely and gives it its own storage, its own editing interface, and its own release mechanism — a publish button instead of a deploy. That produces two actors on two clocks: developers ship templates, components and integrations through code review and CI; editors ship pages and copy through drafts and a publish click. The two lanes should barely touch — a developer ships a template once, dozens of editors reuse it hundreds of times without asking for anything else.

The first idea to protect is that **content is not its presentation**. A content item is data; a template is code that renders data. The moment a headline lives inside a Razor view or a React component instead of a content field, you've quietly re-welded the two cadences — an editor now needs a developer, a review and a deploy to change a sentence, which is exactly the coupling the CMS existed to remove.

The second idea is the **page tree**. Nearly every CMS organizes content hierarchically — a root, sections, pages beneath those. That tree is usually doing three unrelated jobs at once: it's the editors' filing cabinet (how humans navigate anything with more than a handful of items), it very often *is* the URL structure (a page's position in the tree becomes its address), and it's frequently the permission boundary (grant a role access to a branch, everything under it inherits the grant). Those three jobs pulling on one structure is the source of most tree-related friction on a real project — moving a page for navigational reasons can silently break inbound links and silently regrant or revoke editing permissions.

```mermaid
flowchart TD
    Root["Root"] --> Products["Products"]
    Root --> Compliance["Compliance"]
    Products --> Footwear["Footwear"]
    Footwear --> Running["Running Shoes"]
    Compliance --> Privacy["Privacy Policy"]

    Running -. "1. Navigation" .-> Note1["Filing cabinet"]
    Running -. "2. Address:<br/>often /products/footwear/running-shoes" .-> Note2["URL structure"]
    Footwear -. "3. Access:<br/>role can edit everything under here" .-> Note3["Permission boundary"]

    classDef note fill:transparent,stroke-dasharray: 3 3
    class Note1,Note2,Note3 note
```

The third idea: there are always at least two environments in a *logical* sense, even inside one deployed application — an **authoring surface** where drafts and unpublished work are visible, and a **delivery surface** that serves only published content to the public. Whether that split lives inside one app (coupled) or across two systems talking over an API (headless) is the whole subject of Part 6 and the deciding question of Part 10.

### The workflow (copy this)

1. In any CMS's editing UI, create a page and notice the form's fields are pre-defined, not freeform — that's a content type projecting itself, met properly in Part 2.
2. Notice where the new page lands in the tree — did you choose the position, or was it automatic?
3. Save as a draft, then try to load its URL anonymously (incognito window). It should not resolve — that gap is the authoring/delivery split, made concrete.
4. Publish it, reload the same anonymous URL. It should now resolve.
5. Write a paragraph naming every actor in that loop and what each one owned: who defined the fields, who decided tree position and whether that was a navigation, URL or permissions decision, and what separated "I can see this" from "the public can see this."

### Produce the artifact

A published page plus half a page of prose naming every actor in the create-publish-view loop, and at least one place where the tree was doing more than one job at once — even hypothetically.

### Pitfalls

- Treating a tree move as purely cosmetic — it can silently change URLs and permissions at the same time.
- Hardcoding user-facing copy into a template "just this once." It always metastasizes because the next developer copies the pattern.
- Assuming "looks like a draft in the UI" means "unreachable" — verify from an anonymous, unauthenticated vantage point.
- Assuming one CMS's tree behavior (tree = URL = permissions) generalizes to every CMS. Some decouple these deliberately; verify, don't assume.

### Terms used

- **Content management system (CMS)** — decouples the editorial cadence (publishing content) from the engineering cadence (deploying code).
- **Content item** — a single managed page, article, media asset or other discrete published thing.
- **Content type** — the definition of what fields a kind of content item has.
- **Template** — the code that renders a content item's data.
- **Page tree** — the hierarchy most CMSs use to organize content; frequently doubles as URL structure and permission boundary.
- **Draft / Publish** — an unpublished working version, and the act of promoting a version to be the one served publicly.
- **Authoring surface / Delivery surface** — where editors work with drafts, versus what the public receives.
- **Coupled / Headless CMS** — one application does both authoring and delivery, versus content served over an API to a separate rendering app.

### Going deeper

Full depth: [./lessons/L01-content-code-and-the-tree.md](./lessons/L01-content-code-and-the-tree.md). Full ladder map: [./_index.md](./_index.md) and [./concepts.md](./concepts.md).

---

## Part 2 — Content Types as Code

**Tier:** Beginner
**Lesson handle:** content-management-systems/L02-content-types-as-code

### Intuition

In most CMS platforms you don't design a database table and a form separately — you write one class, and the platform derives both from it. Think of it like a single blueprint that is simultaneously the architect's drawing, the building inspector's checklist, and the furniture-placement guide the tenant follows. Change the blueprint, all three views change together, instantly.

### What's actually happening

In a coupled .NET CMS you define a **content type as a class**: properties on the class become fields in the editor, and attributes on those properties control the editing experience — display name, help text, grouping, whether it's required, which editor widget appears. Compile and start the site, and the model synchronises: the editor UI is a direct projection of your code. The class is simultaneously the storage schema, the API contract your templates consume, and the interface a non-engineer uses daily.

Because it's all three at once, **property kind matters more than property name**. A plain string, a rich-text field, a content reference, a content area, a media reference, a date and a selection list are not interchangeable — each constrains what an editor can put there, and therefore what your renderer can rely on. Choosing rich text where you needed structure is the single most common modelling mistake in this field, and it's unrecoverable without a migration, because you've chosen "anything at all" as your type. This is a small preview of Part 5's whole subject.

Two consequences to internalise now. **Adding a property does not backfill it** — existing content simply has no value there, so every renderer must tolerate absence. **Removing or renaming a property is destructive** in a way adding is not — the same expand/contract discipline you'd apply to a relational schema migration applies here, for the same reason: content that already exists doesn't retroactively know about a rename.

### The workflow (copy this)

1. Define a page type as a class with at least five differently-typed properties (a string, a rich-text field, a reference, a date, a selection list, etc).
2. Attach a template and render it — confirm the editor UI reflects exactly the properties and attributes you wrote.
3. Add a sixth property and republish. Look at existing content items: the new field is present but empty, never backfilled.
4. Write down what would happen if you renamed or deleted one of the original five properties instead.

### Produce the artifact

A rendered page type with five-plus typed properties, one added afterward with an explicit note on what existing content shows for it, and a short paragraph on why property *kind* (not name) is the real design decision.

### Pitfalls

- Reaching for rich text as a default "safe" field type — it accepts anything, so it asserts nothing, and no second consumer can ever rely on it.
- Assuming adding a property retroactively fills existing content — it never does; every template must tolerate absence.
- Renaming or deleting a property without an expand/contract migration plan.
- Designing the class around what looks clean in code rather than what an editor can actually use correctly.

### Terms used

- **Content type (as class)** — a class whose properties are simultaneously storage schema, template contract and editor UI.
- **Property kind** — the data type of a field (string, rich text, reference, content area, media, date, selection) — the load-bearing design decision.
- **Content reference** — a typed pointer from one content item to another.
- **Expand/contract** — the safe migration discipline of adding new fields before removing old ones, so nothing breaks mid-transition.

### Going deeper

Full depth: [./lessons/L02-content-types-as-code.md](./lessons/L02-content-types-as-code.md).

---

## Part 3 — Blocks, Composition, and the Editing Surface

**Tier:** Novice
**Lesson handle:** content-management-systems/L03-blocks-composition-and-the-editing-surface

### Intuition

A fixed page type is like a form with three boxes bolted to the page in a fixed order — hero, then two columns, then a call to action. It works until marketing wants the call to action *above* the columns, and now a layout change requires a code change. Composition turns those bolted boxes into building blocks an editor can pick up and rearrange, like LEGO bricks instead of a poured concrete slab.

### What's actually happening

A **block** is a reusable content unit with its own type, its own properties and its own lifecycle. A **content area** is a property that holds an ordered list of blocks. Once a page type says "a hero, then whatever the editor assembles," layout becomes editorial rather than engineering work — this is the moment a CMS build stops being a website with a database and starts being a component system with a governance model.

The real judgment call at this rung is **shared versus local**. A block dropped into a content area can be a *reference* to one shared instance — edit it once, it changes everywhere, exactly right for a global promo banner and exactly wrong for page-specific copy — or an instance *owned by that page*, right for one-off content and wrong when the same offer needs updating across forty pages. Every CMS answers this slightly differently, and every real project generates support tickets from editors who didn't know which one they'd created. Making the distinction visible in the editing UI — not just correct under the hood — is a genuine design task.

The editing surface itself is now architecture, not an afterthought. What a block looks like *inside the editor*, not just on the live page, is a deliverable. A block that renders beautifully live but collapses into an unclickable sliver inside the visual builder is a broken block, full stop — editors can't assemble what they can't see or click.

### The workflow (copy this)

1. Take three near-identical page types (say, three landing-page variants that differ mostly in section order).
2. Refactor them into one page type plus three composable blocks that can be assembled in any order inside a content area.
3. For each block, write down: shared or local, and what breaks if you chose wrong (a global banner edited per-page drifts across pages; a page-specific block made shared leaks one page's copy onto another).

### Produce the artifact

One page type plus a set of composable blocks replacing the three originals, with a shared-vs-local decision and failure mode documented for each block.

### Pitfalls

- Making everything shared "to be safe" — page-specific copy edited through a shared instance leaks onto every other page using it.
- Making everything local "to be safe" — a global promo now has to be updated by hand across every page that uses it, and drifts.
- Treating the visual-builder rendering of a block as an afterthought — a block that's unusable inside the editor is broken even if it renders perfectly live.
- Over-decomposing into blocks so granular that assembling a normal page takes twenty drag operations instead of five.

### Terms used

- **Block** — a reusable content unit with its own type, properties and lifecycle, placeable inside a content area.
- **Content area** — a property holding an ordered, editor-assembled list of blocks.
- **Shared instance** — one block edited once, reflected everywhere it's referenced.
- **Local instance** — a block owned by one page, edited independently of any other usage.
- **Visual/editing surface** — the in-editor rendering of blocks and pages an editor assembles content against; part of the deliverable, not just the live template.

### Going deeper

Full depth: [./lessons/L03-blocks-composition-and-the-editing-surface.md](./lessons/L03-blocks-composition-and-the-editing-surface.md).

---

## Part 4 — The Content Lifecycle

**Tier:** Novice
**Lesson handle:** content-management-systems/L04-the-content-lifecycle

### Intuition

Content is never simply "there." It's more like a manuscript moving through a publishing house — drafted, revised, sent to an editor, approved, scheduled for a release date, printed, and eventually pulled from shelves — and at any instant several drafts of the same manuscript can coexist. "Publish" isn't a save; it's the moment one specific version gets promoted to be the one the public receives.

### What's actually happening

```mermaid
stateDiagram-v2
    [*] --> Draft: editor creates
    Draft --> Draft: save (new version)
    Draft --> InReview: submit for approval
    InReview --> Draft: rejected, with comments
    InReview --> Approved: approved
    Approved --> Scheduled: publish at a future date
    Approved --> Published: publish now
    Scheduled --> Published: scheduler fires
    Published --> Draft: edit creates new draft<br/>(published version keeps serving)
    Published --> Expired: expiry date reached
    Published --> Unpublished: withdrawn
    Expired --> Published: republished
    Unpublished --> [*]
```

Three things follow directly from that diagram. **Preview is a security boundary, not a feature.** An editor must see unpublished content rendered exactly as it will appear live, but the public delivery path must never be able to fetch it. In a coupled CMS this is mostly handled for you — the same application renders both, switching on the authenticated editor's context. In a decoupled front end you must build it yourself: an authenticated draft-fetching path, a preview-mode session, and a rendering path byte-identical to production except for which version it fetched. "Preview looks different from production" is one of the most expensive bugs in this field, because editors stop trusting the system and start publishing-to-check — which defeats the entire point of having a draft state.

**Workflow is a cost, not a virtue.** Every approval gate is a place content stops moving. Approval chains are sometimes legally required and sometimes purely political; knowing which is which matters, because a three-stage approval process applied to a typo fix converts your hours-cadence back into a days-cadence — quietly undoing the whole reason a CMS exists.

**Scheduling collides with caching.** A page scheduled to go live at 9am will not actually appear at 9am if a cached copy of the old version has a longer TTL and nothing invalidates it. That's Part 8's problem, but it's worth seeing the seam here: the lifecycle only means something if the delivery path honours it end to end.

### The workflow (copy this)

1. Draw the full state machine for one content item in a real CMS you have access to, including scheduling and approval states.
2. Pick one non-trivial page and make its preview provably identical to its live rendering — same markup, same data, differing only in which version (draft vs published) was fetched.
3. Note, in writing, where scheduling and caching could collide for that page.

### Produce the artifact

A state diagram for a real content item's lifecycle, plus a page whose preview and delivery renderings you've proven byte-identical apart from version.

### Pitfalls

- Treating "preview" as a nice-to-have UI feature instead of a security boundary — a leaky preview path exposes unpublished content to the public.
- Letting preview and delivery diverge in rendering logic — editors lose trust in preview and start publishing to verify, defeating the draft state.
- Stacking approval gates onto every content type uniformly regardless of whether the gate is legally required or just political comfort.
- Forgetting that a scheduled publish is only honest if the cache layer invalidates on the same clock.

### Terms used

- **Draft** — an unpublished, editable version of a content item.
- **Version** — one snapshot of a content item's state; multiple can exist simultaneously.
- **Publish** — promoting one version to be the one the delivery path serves.
- **Preview** — an authenticated rendering path showing unpublished content, which must be provably unreachable by the public.
- **Scheduling** — publishing a version at a future timestamp rather than immediately.
- **Expiry** — automatic unpublishing of a version after a set date.

### Going deeper

Full depth: [./lessons/L04-the-content-lifecycle.md](./lessons/L04-the-content-lifecycle.md).

---

## Part 5 — Content Modelling as Data Modelling

**Tier:** Intermediate
**Lesson handle:** content-management-systems/L05-content-modelling-as-data-modelling

### Intuition

Imagine describing a car by writing one long paragraph of prose ("it's red, has a V6, seats five...") versus filling out a structured spec sheet with a make, model, engine size and seat count as separate fields. The paragraph reads fine to a human, but nothing else can use it — no comparison tool, no search filter, no second application. The spec sheet is boring to write and is exactly what makes the data reusable. Content modelling is the discipline of resisting the paragraph.

### What's actually happening

Content modelling is a data-modelling problem wearing CMS clothes — general data-modelling discipline (entities, cardinality, reference vs embed, normalisation) lives outside this guide's scope. What's specific to *content* modelling is the objective function: a transactional schema optimises for integrity under concurrent writes; a content model optimises for **editorial reuse and multi-channel consumption**, with weaker consistency requirements and much stronger usability requirements.

The signature failure is the **page-shaped model**: a content type per marketing layout, a dozen types that differ by two fields, and structured facts — price, date, speaker name, product spec — buried inside a rich-text blob because a designer's comp showed them as prose. Rich text is the "anything goes" field of content modelling: it accepts everything, so it asserts nothing, and no second consumer can ever use it. The moment an app, an email system or a partner feed asks for that content, the model's dishonesty surfaces immediately and expensively.

The corrective is to model **things** — a Product, an Event, a Person, an Article — and treat layouts as *renderings* of those things. One entity then feeds many pages, many channels, many components.

```mermaid
erDiagram
    ARTICLE ||--o{ ARTICLE_LOCALE : "has variants in"
    ARTICLE }o--|| AUTHOR : "written by"
    ARTICLE }o--o{ TOPIC : "tagged with"
    ARTICLE ||--o{ CONTENT_AREA_ITEM : "composed of"
    CONTENT_AREA_ITEM }o--|| BLOCK : "references"
    BLOCK ||--o{ ASSET : "uses"
    ARTICLE {
        guid id
        string slug
        date publishedAt
        ref heroAsset
    }
    ARTICLE_LOCALE {
        string locale
        string title
        richtext body
        bool published
    }
    AUTHOR {
        string name
        ref portrait
    }
    BLOCK {
        string type
        bool isShared
    }
    ASSET {
        string mimeType
        string altText
        string rightsExpiry
    }
```

Two decisions carry disproportionate weight. **Reference versus embed** — a referenced Author is edited once and reused; an embedded author name is duplicated into every article and drifts — except here the cost of a reference is editorial friction (another screen to navigate) and the cost of embedding is a content audit nobody will ever actually run. **Field ergonomics are correctness** — a field editors consistently misuse is a field modelled wrong, no matter how defensible it looks in the type definition. You cannot fix a bad model with training, because editors turn over and the model doesn't.

### The workflow (copy this)

1. Pick one entity currently modelled as a page type — a Product, an Event, a Speaker.
2. Remodel it as a thing: a type describing the entity, with structured fields, renderable by multiple layouts and consumable by a second channel (an app, a feed, an email).
3. List every fact you pulled out of a rich-text field to make it a real field.

### Produce the artifact

A remodelled entity type with structured fields, at least two independent renderings of it, and a list of every fact extracted from rich text.

### Pitfalls

- Modelling by layout ("HomepageHero type," "LandingPageV2 type") instead of by entity — you get a dozen near-duplicate types instead of one honest model.
- Burying structured facts (price, date, spec) inside rich text because that's how the design comp showed them.
- Embedding data that should be referenced, producing drift the moment the source fact changes.
- Designing fields for what looks clean in the schema rather than what editors will actually fill in correctly.

### Terms used

- **Page-shaped model** — the failure mode of modelling content types after layouts instead of after real-world entities.
- **Reference** — a pointer to another content item, edited once and reused everywhere it's linked.
- **Embed** — a copy of data duplicated into the referencing item, which can drift from its source.
- **Field ergonomics** — how easy and unambiguous a field is for an editor to fill in correctly; treated as a correctness property, not a UX nicety.

### Going deeper

Full depth: [./lessons/L05-content-modelling-as-data-modelling.md](./lessons/L05-content-modelling-as-data-modelling.md). Underlying discipline: [../data-modeling/_index.md](../data-modeling/_index.md).

---

## Part 6 — Headless and the Delivery Contract

**Tier:** Intermediate
**Lesson handle:** content-management-systems/L06-headless-and-the-delivery-contract

### Intuition

A coupled CMS is a full-service restaurant: order at the table, the kitchen cooks it, a server brings the plate — one integrated experience. A headless CMS is a butcher counter: you get expertly prepared raw ingredients over the glass, but you're doing the actual cooking, plating and serving yourself, in your own kitchen, however you like. Neither is wrong — it depends on whether you want a full-service meal or full control of the kitchen.

### What's actually happening

A **coupled** CMS renders. The editing application and the delivery application are the same application: it holds the content, resolves the route, picks the template, and returns HTML — which is why preview, in-page editing, personalisation and link resolution all come free. A **headless** CMS stores and serves content over an API and renders nothing; your front end owns everything downstream of the fetch.

```mermaid
flowchart TD
    subgraph Coupled["Coupled CMS"]
        C1["Browser request"] --> C2["CMS app: route resolution<br/>against the page tree"]
        C2 --> C3["Content type &rarr; template"]
        C3 --> C4["Render HTML<br/>(preview + on-page editing built in)"]
        C4 --> C5["Output cache / CDN"]
    end
    subgraph Headless["Headless CMS"]
        H1["Browser request"] --> H2["Your front end owns routing"]
        H2 --> H3["Fetch over an API"]
        H3 --> H4["Content API"]
        H4 --> H5["Your code: layout, link resolution,<br/>preview mode, error states"]
        H5 --> H6["Render, then CDN"]
    end
```

Every major system in this space is best known by its defining idea rather than its feature list. Sanity-style platforms centre on a structured document store queried with a purpose-built query language, with an extensible open-source studio as the editor. Strapi-style platforms went through a real breaking migration in recent major versions — the addressing scheme for records changed shape, and old identifiers don't automatically convert into new ones; that conversion has to be done deliberately, not assumed automatic. Payload-style platforms are code-native: you declare the content model in application code and the platform generates the admin panel and APIs from it, running inside your own application as a single deployable unit. Contentful-style SaaS platforms are the API-first reference point, with locale-based publishing as a defining capability. Umbraco represents the .NET open-source option, still following the coupled model but exposing a delivery API alongside it.

Crucially, **coupled systems also expose delivery APIs**, so "headless" is a spectrum, not a binary — a coupled CMS can add a GraphQL or REST delivery layer on top of its rendering, and a headless CMS can be paired with a front end so tightly integrated it *feels* coupled again. What actually distinguishes the two is not which product you bought, but who owns rendering.

The honest summary of this rung: headless gives you front-end freedom, multi-channel reuse and independent deployment. It hands back routing, layout composition, preview, link resolution, error and empty states, and every integration seam — permanently, as your code. That's not an argument against it. It's the bill, and Part 10 is where you decide whether it's worth paying.

### The workflow (copy this)

1. Model the same small content model — one entity, one block, one locale — in a coupled CMS and in a headless one.
2. Build a minimal front end for each.
3. List every capability you had to write yourself on the headless side that came free on the coupled side (routing, preview, link resolution, error states).

### Produce the artifact

Two working minimal front ends for the same content model, one coupled, one headless, with an explicit list of capabilities you had to build by hand on the headless side.

### Pitfalls

- Treating "headless" as strictly superior because it sounds more modern — it trades built-in capability for permanent ownership of that capability.
- Underestimating preview: on headless, an authenticated draft-fetching path and byte-identical rendering has to be built, not assumed.
- Assuming coupled systems can't have a decoupled front end — many expose delivery APIs precisely so they can.
- Comparing vendors by feature checklist instead of by which side owns rendering, which is the decision that actually matters.

### Terms used

- **Coupled CMS** — one application owns both authoring and rendering; preview, editing and personalisation come built in.
- **Headless CMS** — content is stored and served over an API; the consuming application owns all rendering.
- **Delivery contract** — the shape of the API (and its guarantees) your front end relies on to fetch content.
- **Link resolution** — turning a content reference into a real, working URL — trivial in a coupled system, your responsibility in a headless one.

### Going deeper

Full depth: [./lessons/L06-headless-and-the-delivery-contract.md](./lessons/L06-headless-and-the-delivery-contract.md).

---

## Part 7 — Localisation, Media, and the Assets Nobody Budgets For

**Tier:** Advanced
**Lesson handle:** content-management-systems/L07-localisation-media-and-assets

### Intuition

Localisation and media are the plumbing and electrical of a CMS project — invisible when they work, catastrophically expensive to retrofit once the walls are up. Nobody budgets extra time for pipes; everyone budgets extra time for the kitchen island. The kitchen island ships on time and the pipes leak in production.

### What's actually happening

**Localisation** is two problems, not one. The first is translating content: a content item has language variants, and you must decide whether variants share one tree (one node, many language versions — keeps structure consistent, makes "what's missing in German?" answerable) or whether each locale gets its own tree (markets can diverge independently, which is sometimes a requirement and sometimes chaos). The second problem is localising the *site*: URLs, formats, right-to-left layout, market-specific navigation, legal text, and whether locales publish independently rather than all at once.

**Fallback semantics differ per vendor and must be verified, never assumed.** When the German variant is absent, does the system serve English, serve nothing, 404, or serve a partially-fallen-back item where some fields are German and some are English? That last case is the one that ships an embarrassingly mixed-language page in production, and it's the one to ask about explicitly before launch, not discover after.

**Media** is a data-modelling problem that people treat as a file-storage problem. An asset is not a JPEG; it's a binary plus metadata (alt text, caption, credit, rights expiry, focal point, tags) plus a set of derivatives (crops, sizes, formats) plus a rights and approval story. Ask, for any real project: where does the binary live, who generates derivatives and when, are derivatives cached and by whom, who owns alt text, and what happens when a licence expires on an image that's live across forty pages. A media *folder* answers none of those questions; a proper digital asset management layer exists specifically to answer them, and earns its cost exactly when asset volume, rights exposure, or the number of consuming channels is high enough that the metadata matters more than the file itself.

### The workflow (copy this)

1. Add a real second locale to an existing content model before launch, not after.
2. Document fallback behaviour explicitly: what happens when a variant is missing for a given locale.
3. Add a real asset workflow: who uploads, who tags rights and alt text, where derivatives are generated and cached.

### Produce the artifact

A model with a working second locale and documented fallback rule, plus a documented asset workflow naming who owns each step from upload to rights expiry.

### Pitfalls

- Deferring localisation until "after launch" — retrofitting a locale-agnostic model is far more expensive than designing it in from the start.
- Assuming a sensible default fallback (like "falls back to English") without verifying it against the actual platform behaviour.
- Treating an image upload field as the entire media story — alt text, rights and derivatives are the real work, and the file is the easy part.
- Letting a licence expire on a live asset with no process to catch it, because "who owns alt text and rights" was never assigned to anyone.

### Terms used

- **Locale variant** — a translated version of a content item for a specific language/region.
- **Shared tree vs separate tree** — one hierarchy with per-locale content versions, versus an independent hierarchy per locale.
- **Fallback** — what's served when a requested locale's content is missing; behaviour varies by vendor and must be verified.
- **Digital asset management (DAM)** — a system that tracks an asset's binary, metadata, derivatives and rights as one managed record, not just a file.
- **Derivative** — a generated variant of a media asset (a crop, resize or format conversion) produced from a source binary.

### Going deeper

Full depth: [./lessons/L07-localisation-media-and-assets.md](./lessons/L07-localisation-media-and-assets.md). Underlying disciplines: [../i18n-l10n/_index.md](../i18n-l10n/_index.md) and [../file-uploads-and-media/_index.md](../file-uploads-and-media/_index.md).

---

## Part 8 — Delivery, Caching, and Invalidation

**Tier:** Advanced
**Lesson handle:** content-management-systems/L08-delivery-caching-and-invalidation

### Intuition

Publishing without reliable cache invalidation is like updating a store's price tags in the back office and assuming the shelf tags update themselves. The customer at the shelf sees yesterday's price no matter how confidently the back office believes today's price is live. Every cache layer between the editor's click and the visitor's screen is another shelf tag that has to be walked over to and physically changed.

### What's actually happening

CMS traffic is overwhelmingly read-heavy and highly cacheable, which is why CMS-backed sites are usually fast — right up until an editor publishes and nothing visibly changes. The mechanics of caching itself live outside this guide; what belongs here is the **invalidation chain a publish must traverse**, and the fact that it's a chain, so it's only as reliable as its weakest link.

```mermaid
sequenceDiagram
    participant E as Editor
    participant CMS as CMS (authoring)
    participant DB as Content store
    participant EV as Event / webhook bus
    participant IDX as Search index / sync
    participant APP as Delivery app cache
    participant CDN as CDN / edge
    participant U as End user
    E->>CMS: Publish page
    CMS->>DB: Promote version to published
    CMS->>EV: Raise published event
    EV->>IDX: Reindex or sync content
    EV->>APP: Evict cache entries
    EV->>CDN: Purge affected URLs or tags
    Note over EV,CDN: Every arrow here can fail silently,<br/>and a silent failure looks exactly like<br/>"the CMS didn't save my change"
    U->>CDN: Request page
    CDN->>APP: Miss, fetch origin
    APP->>DB: Read published version
    APP-->>U: Fresh HTML
```

Three ideas do the actual work at this rung. **Cache keys must match real variance.** A page varies by URL, but also by locale, device class, authentication state and personalisation segment. Every dimension you fail to include in the key serves the wrong person the wrong page; every dimension you add multiplies the cache population and dilutes the hit rate. Getting this wrong in the permissive direction — serving one user's personalised cache entry to another user — is a privacy incident, not a performance bug.

**Dependency-aware invalidation is the hard part.** Publishing a shared block should invalidate every page that composes it. Publishing an author should invalidate every article that references them. Naive per-URL purging can't express either relationship; you need a dependency graph, a tagging mechanism, or a short TTL that hides the problem at the cost of extra origin load. Vendor purge and tagging capabilities vary — verify against current documentation for the specific platform rather than assuming a capability exists.

**Personalisation and experimentation are anti-cache by construction.** A page whose content depends on the viewer can't be a single cached artefact. There are three broad placements for that variance: cache the full page and hydrate the personalised region client-side (best hit rate, worst first-paint fidelity); compute variants at the edge keyed on segment (good fidelity, cache population multiplied by segment count); or bypass the cache entirely for personalised routes (perfect fidelity, full origin load). Choosing where the variance lives is the real architecture decision — not which personalisation product you buy.

### The workflow (copy this)

1. Trace one publish end to end through a real system.
2. Write down every cache layer between the editor's click and the byte a user receives.
3. For each layer, note what invalidates it, who or what triggers that, and what happens if the trigger silently fails.

### Produce the artifact

A written trace of one publish's full invalidation chain, naming every layer, its trigger, and its silent-failure mode.

### Pitfalls

- Leaving authentication state or personalisation segment out of the cache key — serves the wrong content to the wrong person.
- Relying on per-URL purging alone when a shared block or referenced entity changed — every dependent page stays stale.
- Assuming a vendor supports tag-based invalidation without confirming it against current documentation.
- Caching a fully personalised page as one artefact — it will only ever be correct for the one viewer who happened to populate it.

### Terms used

- **Cache key variance** — every dimension (URL, locale, device, auth state, segment) that must distinguish one cached entry from another.
- **Invalidation chain** — the sequence of systems that must each successfully evict or purge a stale entry after a publish.
- **Dependency-aware invalidation** — purging every page that depends on a changed shared entity, not just the entity's own URL.
- **Edge computation** — generating a personalised variant at the CDN edge, keyed on segment, rather than at origin or client.

### Going deeper

Full depth: [./lessons/L08-delivery-caching-and-invalidation.md](./lessons/L08-delivery-caching-and-invalidation.md). Underlying discipline: [../caching/_index.md](../caching/_index.md).

---

## Part 9 — Extending the Platform Without Fighting It

**Tier:** Expert
**Lesson handle:** content-management-systems/L09-extending-without-fighting-the-platform

### Intuition

Every platform has doors and every platform has walls you can climb over anyway. A door is designed to be used — it has a frame, a hinge, a handle, and the builder maintains it. Climbing the wall gets you to the same room today, but the builder owes you nothing when they repaint that wall next year and your handhold disappears. Knowing which is which, before you commit to a path, is the entire skill.

### What's actually happening

Every CMS ships a set of **seams** — intended extension points — and a much larger surface you can technically reach but were never meant to depend on. A senior developer's real skill on a platform is knowing the difference, because it's the entire difference between a routine upgrade and a rewrite.

On a coupled .NET CMS the seams are recognisable: service registration at startup, **content events** (publishing, published, moved, deleted) for driving side effects, scheduled jobs for recurring work, custom property types and editor UI, custom routing and URL segment handling, and search integration. Content events deserve a specific warning: a *publishing* handler runs inside the publish transaction and can cancel or mutate it, while a *published* handler runs after and cannot — putting slow I/O in the former is how you make editors sit and wait, and how you make them start hating the CMS.

Then comes the upgrade treadmill, and this is where off-seam code sends its invoice. A major version bump on a mature coupled CMS routinely demands: a runtime version bump across every project and every CI pipeline; restructured packaging that changes which assemblies exist and what you must reference explicitly; extension methods and namespaces that moved; a serialization library swap; features removed outright (if your site leans on a removed feature, that's not an upgrade task, it's a redesign task); core concepts renamed or replaced (a site-identity concept superseded by a different abstraction, hitting every piece of multi-site code); and a first-party search product dropped from support, forcing a reimplementation on whatever replaces it.

None of that is unique to any one vendor — it's the generic shape every mature platform's major version takes, and the cost is always proportional to how much off-seam code you accumulated in the years since the last major version. Off-seam code that worked flawlessly for years can become a full redesign task overnight, purely because it depended on surface the platform never promised to keep.

### The workflow (copy this)

1. Inventory every extension point in a real CMS codebase you have access to.
2. Classify each one as *supported seam* (documented extension point) or *off-seam* (reachable but undocumented, or relying on internal behaviour).
3. Cost a hypothetical major-version upgrade using that inventory: seams are cheap to carry forward, off-seam code is a redesign line item.

### Produce the artifact

A classified inventory of every extension point in a real codebase, plus a rough cost estimate for a major upgrade broken into "seam, low cost" versus "off-seam, redesign required."

### Pitfalls

- Putting slow I/O (external API calls, heavy computation) into a pre-publish handler that can cancel the transaction — editors experience this as the CMS hanging.
- Reaching for an undocumented internal API because it's convenient today, without flagging it as off-seam debt anywhere.
- Assuming a platform's major-version changes are purely additive — treat every major bump as a potential breaking-change audit, not a routine `npm update`.
- Leaning on a first-party feature (search, a legacy plugin system) without a contingency plan for it being deprecated or removed.

### Terms used

- **Seam** — a documented, supported extension point the platform maintains compatibility for across versions.
- **Off-seam** — code that reaches platform internals or undocumented behaviour never promised to remain stable.
- **Content event** — a hook fired around a lifecycle transition (publishing, published, moved, deleted) that custom code can subscribe to.
- **Breaking-change set** — the full list of incompatibilities a major version introduces, which off-seam code is disproportionately exposed to.

### Going deeper

Full depth: [./lessons/L09-extending-without-fighting-the-platform.md](./lessons/L09-extending-without-fighting-the-platform.md).

---

## Part 10 — Choosing, and Living With the Choice

**Tier:** Master
**Lesson handle:** content-management-systems/L10-choosing-and-living-with-the-choice

### Intuition

Choosing a CMS is like choosing to rent a furnished apartment versus buying a house and fitting it out yourself. The furnished apartment gets you living comfortably fast, with someone else on the hook for the boiler — but you're bound to their lease terms and their choice of furniture forever. Buying gets you exactly the kitchen you want — and you're now the one who fixes the boiler at 2am, for the rest of your time in that house. Neither is the sophisticated choice. Picking the wrong one for how you actually live is the only mistake available.

### What's actually happening

```mermaid
flowchart TD
    A["New or replatform CMS decision"] --> B{"Do editors need to<br/>compose and preview<br/>layouts themselves?"}
    B -- "Yes, heavily" --> C{"Is the org already<br/>a coupled-CMS shop with<br/>enterprise governance?"}
    B -- "No, content feeds<br/>an app or many channels" --> D{"Is the front end<br/>owned by a strong<br/>front-end team?"}
    C -- Yes --> E["Coupled CMS<br/>Cost: runtime + vendor cadence binding"]
    C -- No --> F["Coupled CMS in the org's stack,<br/>or a hybrid: coupled authoring<br/>+ delivery API"]
    D -- Yes --> G["Headless CMS<br/>Cost: you own preview, routing,<br/>composition, link resolution"]
    D -- No --> H["Headless is a trap here.<br/>Reconsider coupled or<br/>a managed hybrid."]
    E --> I{"Personalisation and<br/>experimentation central<br/>to the business?"}
    G --> I
    F --> I
    I -- Yes --> J["Design cache variance placement<br/>FIRST (see Part 8),<br/>not after launch"]
    I -- No --> K["Cache aggressively,<br/>keep invalidation simple"]
    J --> L{"How many independent<br/>vendors in the stack?"}
    K --> L
    L -- "Few, integrated" --> M["Accept some coupling.<br/>Fewer seams to own."]
    L -- "Many, best-of-breed" --> N["Orchestration-overhead risk:<br/>too many seams can reintroduce<br/>the coupling you were avoiding"]
```

**The coupled-versus-headless trade, stated honestly.** A coupled CMS gives editors integrated preview, in-context composition, personalisation and link resolution *without you building them*, and gives the business one vendor to call. The price is that your rendering, runtime version and deployment cadence are bound to the vendor — as Part 9 showed, a major version can force a runtime bump, a search rewrite and the loss of features you depended on. A headless CMS gives you front-end freedom, genuine multi-channel reuse and independent deployment. The price is that preview, routing, composition, link resolution and every integration seam become permanent code you own and maintain — and the "we'll just use any front end" freedom is only real if you have a team that can actually exercise it. Neither is the advanced choice; picking the wrong one for your organisation is the only mistake available.

**Composable architectures are a contested position, not an industry consensus.** Best-of-breed, independently-versioned vendor stacks promise flexibility, but industry experience has also documented a recognised failure mode where the orchestration overhead of stitching many vendors together reintroduces exactly the coupling the architecture promised to remove. The architect's real move is to count seams: every additional independently-versioned vendor is an integration you own, a failure mode you must handle, and a contract renewal you must survive. More vendors is not automatically more flexibility; past a point it's more fragility with better marketing.

**Migration between systems is a content problem before it's a tooling problem.** The mapping between an old content model and a new one is the hard part, and it's where the old model's sins come due — every fact buried in rich text has to be extracted by hand or by a parser you write specifically for that purpose. Then: stable identity across the move, URL redirects at scale, media and their metadata, version history (usually sacrificed, which should be a deliberate decision rather than a surprise discovery), editorial retraining, and the cutover strategy itself. Treat any migration-tooling claim skeptically and verify actual capabilities against current vendor documentation before planning a timeline around it.

**Price the whole life, not the licence.** Licence and hosting cost; upgrade cadence and who pays the engineering time for it; runtime lifecycle (a CMS pinned to an out-of-support runtime is a security problem with a delivery date); the talent pool for the platform in your actual hiring market; and vendor direction — a platform that still technically works but is no longer where the vendor invests its own engineering is a slow, entirely predictable cost, even when nothing breaks this quarter.

The skill that actually distinguishes this rung: you can walk a skeptical principal engineer and a skeptical marketing director through the *same* decision, in each one's own language, and hold both rooms. Engineers reject CMS decisions made without them; editors reject architectures that make their daily work worse. A choice only one of those groups endorses is not a decision — it's a future replatform with a longer fuse.

### The workflow (copy this)

1. Write the strongest honest case *against* the CMS you know best, in a form a skeptical principal engineer would sign off on.
2. Write the platform decision for a real project, including a migration plan and an honest five-year cost estimate.
3. Defend that decision to someone who genuinely prefers the other answer, in language that would land with a non-technical stakeholder too.

### Produce the artifact

A written case against your default CMS choice, a full platform decision with migration plan and five-year cost, and a defense of it that would satisfy both a skeptical engineer and a skeptical editor.

### Pitfalls

- Treating MACH or composable architecture as automatically superior — count the seams before crediting the flexibility.
- Pricing a platform decision by licence cost alone, ignoring upgrade labour, runtime lifecycle risk and talent-pool availability.
- Planning a migration around a vendor's tooling claims without verifying them against current documentation.
- Making a platform decision that only satisfies engineers, or only satisfies editors — a decision only one side endorses is a future replatform.

### Terms used

- **Coupled vs headless trade** — the tradeoff between built-in editorial capability and permanent front-end ownership.
- **MACH / composable** — an architectural stance favoring many independently-versioned, best-of-breed vendors over one integrated platform; contested rather than consensus.
- **Orchestration overhead** — the integration cost of stitching many independent vendors together, which can reintroduce the coupling a composable stack was meant to remove.
- **Total cost of ownership** — licence plus hosting plus upgrade labour plus runtime-lifecycle risk plus talent-pool cost, priced over years rather than at signing.

### Going deeper

Full depth: [./lessons/L10-choosing-and-living-with-the-choice.md](./lessons/L10-choosing-and-living-with-the-choice.md). Rate yourself against the whole ladder: [./rubric.md](./rubric.md). Full vocabulary: [./dictionary.md](./dictionary.md).
