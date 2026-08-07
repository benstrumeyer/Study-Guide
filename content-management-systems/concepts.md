# Content Management Systems — Concepts

A guided ladder from first principles to architect-level judgment. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking rather than read about it. Work them in order; every rung assumes the vocabulary of the ones below it.

The through-line: a CMS is the only major system you build where the primary users are not engineers and the schema is edited daily by people who will never read your code. Everything hard about this field falls out of that. The order below moves from *what the platform gives you* (rungs 1–4), through *what you must model and own* (rungs 5–8), to *what it costs you over years* (rungs 9–10).

Companion file: [./rubric.md](./rubric.md). Cross-cutting material is deliberately not re-taught here — see [../data-modeling/_index.md](../data-modeling/_index.md), [../caching/_index.md](../caching/_index.md), and [../i18n-l10n/_index.md](../i18n-l10n/_index.md).

---

## Rung 1 — [Beginner] Content, Code, and the Tree

**Cluster: the separation that justifies the whole category**

**Handle:** In an editing UI of any CMS, create a page, publish it, and view it live. Then write half a page naming every actor in that loop and what each one owns.

A CMS exists to decouple two release cadences. Developers ship templates, components and behaviour on an engineering cycle measured in sprints. Editors ship words, images and pages on a cycle measured in hours. Without a CMS those cadences are welded together and every copy change becomes a deployment. That is the entire value proposition, and every architectural argument later in this guide is really an argument about how much of that decoupling you keep.

The first structural idea is the **page tree**. Content in a traditional CMS is hierarchical: a root, sections, pages beneath them, and often media and blocks in their own trees. The hierarchy is doing at least three jobs at once — it is the editors' mental filing cabinet, it frequently defines the URL structure, and it is usually where permissions are applied. That triple duty is why the tree becomes contentious: a structure that is good for navigation may be bad for URLs, and a structure that is good for permissions may be bad for editors. Recognising that these are three separate concerns wearing one costume is a rung-1 insight that pays off at rung 5.

The second idea is that **content is not its presentation**. A content item is data; a template is the code that renders it. When copy lives inside a Razor view or a React component, it has left the CMS and rejoined the engineering cadence — you have reintroduced the exact coupling you bought the system to remove. Learning to feel that as a bug, not a shortcut, is the beginning of judgment here.

The third idea is that there are always at least **two environments in the logical sense**: an authoring surface where unpublished work is visible, and a delivery surface that serves only published content to the public. Whether these are one application (coupled) or two systems talking over an API (headless) is the choice you will spend rung 10 arguing about.

Start here because the vocabulary — content item, content type, template, tree, publish — is load-bearing for everything else, and because the actor model (who ships what, on what cadence) is the frame that makes later tradeoffs legible.

---

## Rung 2 — [Beginner] Content Types as Code

**Cluster: the schema is a C# class, and the class is the editor UI**

**Handle:** In a coupled .NET CMS, define a page type as a class with at least five differently-typed properties, attach a template, render it, then add a sixth property and observe what happens to existing content.

This rung is the heart of the traditional coupled .NET CMS, and it is where most enterprise .NET shops actually live. Take Optimizely (formerly Episerver) as the reference implementation, with Sitecore as its peer: you define a **content type as a C# class**. Properties on that class become fields in the editor. Attributes on those properties control the editing experience — display name, help text, grouping, ordering, whether the field is required, which editor widget appears. Compile and start the site, and the model synchronises: the editor UI you see is a direct projection of your code.

That is a genuinely different mental model from a database schema. The class is simultaneously:

- the storage schema,
- the API contract your templates consume,
- and the user interface a non-engineer will use every day.

Because it is all three, **property kind matters more than property name**. A string, a rich-text/XHTML field, a content reference, a content area, a media reference, a date, and a selection list are not interchangeable — each constrains what an editor can put there, and therefore constrains what your renderer can rely on. Choosing rich text where you needed structure is the single most common modelling mistake in this field, and it is unrecoverable without a migration, because you have chosen "anything at all" as your type.

Two consequences to internalise now. First, **adding a property does not backfill it**: existing content simply has no value, so every renderer must tolerate absence. Second, **removing or renaming a property is destructive** in a way that adding is not — the same expand/contract discipline you would apply to a relational schema applies here, and for the same reason.

This rung comes second because you cannot reason about composition, lifecycle or modelling quality until you can express a type at all. It also anchors the guide in the coupled .NET world before headless is introduced, so that headless reads as a *variation* rather than a default.

---

## Rung 3 — [Novice] Blocks, Composition, and the Editing Surface

**Cluster: from pages to components an editor can assemble**

**Handle:** Take three near-identical page types and refactor them into one page type plus three composable blocks. Write down, for each block, whether it should be shared or local and what breaks if you choose wrong.

Rung 2 produces a fixed form: the developer decides the page has a hero, then two columns, then a call to action, and the editor fills the boxes. That works until marketing wants the call to action above the columns, and then you are shipping code for a layout change — the coupling is back.

The fix is **composition**. A **block** is a reusable content unit with its own type, its own properties and its own lifecycle; a **content area** is a property that holds an ordered list of blocks. Now the page type says "a hero, then whatever the editor assembles," and layout becomes editorial. This is the moment a CMS build stops being a website with a database and starts being a component system with a governance model.

The judgment at this rung is **shared versus local**. A block dropped into a content area may be a *reference* to one shared instance — edit it once, it changes everywhere, which is exactly right for a global promo banner and exactly wrong for page-specific copy — or an instance *owned by that page*, which is right for one-off content and wrong when the same offer must be updated across forty pages. Every CMS answers this slightly differently, and every CMS project generates support tickets from editors who did not know which one they created. Making the distinction visible in the editing UI is a real design task, not a nicety.

The editing surface itself is now part of your architecture. In **Optimizely CMS 13, Visual Builder is the default editing experience**, covering pages, blocks, experiences and media; classic on-page editing is **off by default** and available as a configurable option, now powered by Visual Builder for decoupled implementations. The practical implication: what your components look like *inside the editor* is a deliverable. A block that renders correctly on the live site but collapses into an unclickable sliver in the builder is a broken block.

This rung sits third because composition is what makes a content model reusable, and reuse is the precondition for rung 5's modelling discipline.

---

## Rung 4 — [Novice] The Content Lifecycle

**Cluster: content as a state machine, not a row**

**Handle:** Draw the full state machine for one content item in your CMS, including scheduling and approval. Then make preview provably identical to delivery for one non-trivial page.

Content is never simply "there." It is drafted, revised, reviewed, approved, scheduled, published, superseded, and eventually expired or archived — and at any instant, multiple versions of the same item exist. "Publish" is not a save; it is the promotion of one version to be the one the delivery surface serves.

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

Three things follow from that diagram.

**Preview is a security boundary, not a feature.** An editor must see unpublished content rendered exactly as it will appear — but the public delivery path must never be able to fetch it. In a coupled CMS this is mostly handled for you: the same application renders both, switching on the authenticated editor's context. In a decoupled front end you must build it: an authenticated draft-fetching path, a preview-mode session, and a rendering path that is byte-identical to production except for which version it fetched. "Preview is different from production" is one of the most expensive bugs in this field, because editors stop trusting the system and start publishing-to-check.

**Workflow is a cost, not a virtue.** Every approval gate is a place content stops moving. Approval chains are sometimes legally required and sometimes purely political; the architect's job is to know which, because a three-stage approval on a typo fix converts your hours-cadence back into a days-cadence.

**Scheduling collides with caching.** A page scheduled to publish at 09:00 will not appear at 09:00 if a cached copy of the old version has a longer TTL and nothing invalidates it. That collision is rung 8's problem, but notice it here: the lifecycle only means something if the delivery path honours it.

This is rung 4 because the lifecycle is the first place the platform's opinions become non-negotiable, and because everything from rung 6 onward has to reproduce or respect it.

---

## Rung 5 — [Intermediate] Content Modelling as Data Modelling

**Cluster: modelling things, not layouts**

**Handle:** Pick one entity in your site that currently exists as a page type and remodel it as a thing: a type describing the entity, with structured fields, rendered by multiple layouts and consumable by a second channel. List every field you pulled out of rich text.

Here is the rung where most CMS projects are won or lost, and it is a **data-modelling** problem wearing CMS clothes. The discipline itself is taught in [../data-modeling/_index.md](../data-modeling/_index.md) — entities, relationships, cardinality, reference versus embed, normalisation and the deliberate denormalisation trade. What is *specific* to content modelling is the objective function. A transactional schema is optimised for integrity under concurrent writes. A content model is optimised for **editorial reuse and multi-channel consumption**, with far weaker consistency requirements and far stronger usability requirements.

The signature failure is the **page-shaped model**: a content type per marketing layout, a dozen types that differ by two fields, and structured facts (price, date, speaker name, product spec) buried inside a rich-text blob because a designer's comp showed them as prose. Rich text is the `varchar(max)` of content modelling — it accepts anything, so it asserts nothing, and no second consumer can ever use it. The moment an app, an email system or a partner feed asks for that content, the model's dishonesty surfaces.

The corrective is to model **things** — a Product, an Event, a Person, an Article — and treat layouts as *renderings* of those things. Then one entity feeds many pages, many channels, and many components.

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

Two modelling decisions carry disproportionate weight. **Reference versus embed** is the same call as in any data model — a referenced Author is edited once and reused; an embedded author name is duplicated into every article and drifts — except that here the cost of a reference is editorial friction (another screen to navigate) and the cost of embedding is a content audit nobody will run. **Field ergonomics are correctness**: a field that editors consistently misuse is a field modelled wrong, no matter how defensible it looks in the class definition. You cannot fix a bad model with training, because the editors turn over and the model does not.

Rung 5 sits at the midpoint deliberately. Below it, you are learning what the platform does. From here up, you are responsible for decisions the platform cannot make for you.

---

## Rung 6 — [Intermediate] Headless and the Delivery Contract

**Cluster: what you gain, and precisely what you take back**

**Handle:** Model the same small content model (one entity, one block, one locale) in a coupled CMS and in a headless one, build a minimal front end for each, and list every capability you had to write yourself on the headless side.

A **coupled** CMS renders. The editing application and the delivery application are the same application: it holds the content, resolves the route, picks the template, and returns HTML — which is why preview, on-page editing, personalisation and link resolution come free. A **headless** CMS stores and serves content over an API and renders nothing; your front end owns everything downstream of the fetch.

```mermaid
flowchart TD
    subgraph Coupled["Coupled CMS (Optimizely / Sitecore / Umbraco)"]
        C1["Browser request"] --> C2["CMS app: route resolution<br/>against the page tree"]
        C2 --> C3["Content type &rarr; template"]
        C3 --> C4["Render HTML<br/>(preview + OPE built in)"]
        C4 --> C5["Output cache / CDN"]
    end
    subgraph Headless["Headless CMS (Contentful / Strapi / Sanity / Payload)"]
        H1["Browser request"] --> H2["Your front end owns routing"]
        H2 --> H3["Fetch over REST or GraphQL"]
        H3 --> H4["Content API"]
        H4 --> H5["Your code: layout, link resolution,<br/>preview mode, error states"]
        H5 --> H6["Render, then CDN"]
    end
```

Know each system by its defining idea rather than its feature list:

- **Sanity** stores content as structured documents in the **Content Lake** and queries them with **GROQ** (Graph-Relational Object Queries). **Sanity Studio** is an open-source React application you configure and extend; an App SDK exists for building custom live/multiplayer apps against the Content Lake, and GROQ-powered webhooks are the change-notification mechanism.
- **Strapi 5** deprecated the Entity Service API in favour of the **Document Service API**. Records are addressed by **`documentId`, not `id`**; `findMany()` always returns an array even for single types. The v4→v5 codemod rewrites call sites and converts `publicationState` to `status`, but it **cannot turn an `entityId` into a `documentId`** — that part is manual, and it is the part that bites.
- **Payload** is TypeScript-native: you declare the content model in a TS config and it generates the admin panel, the REST API, the GraphQL API and a Local API, running inside your Next.js app as a single deployable unit. The Payload team was acquired by Figma (announced June 2025); Payload 3 remains open source and self-hostable, and Payload Cloud has paused new signups while existing customers continue.
- **Contentful** is the API-first SaaS reference point. Its **Compose app is being retired** — no longer installable from the Marketplace, with the deprecation period extended to the end of 2026 — and its functionality, including whole-page publishing, moved into Live Preview and Contentful Studio. Its CDA and GraphQL Content API added **locale-based publishing**.
- **Umbraco** is the .NET open-source option: **Umbraco 17 LTS** (December 2025) and **Umbraco 18** (June 2026) both run on **.NET 10**, with 18 as a short-term-support major whose headline feature is **Elements** — a Library section with reference tracking, scheduled publishing, rollback, permissions, audit logs and a recycle bin — plus opt-in **typed OpenAPI schemas for the Delivery API** per Document, Element or Media Type.

Crucially, **coupled systems also expose delivery APIs**, so "headless" is a spectrum, not a binary. **Optimizely Graph** (renamed from "Content Graph" on 10 May 2023) is a GraphQL content query and delivery service; a sync package pushes CMS content into the cloud service on publish or on a schedule, and it **depends on the Content Delivery API** as its minimum configuration. In CMS 12 it is an add-on; **in CMS 13 it is included in the licence** and effectively required — Optimizely's own FAQ frames the requirement as a sales/licensing one, noting the CMS can technically run without it with significantly limited functionality. CMS 13 also introduces a breaking Graph schema change: **a CMS 12 site and a CMS 13 site cannot share one Graph instance**, which matters enormously during a phased migration. CMS 13 adds zero-downtime Graph upgrades, computed fields, type-safe field-mapping configuration, blue-green index rebuilds and a typed JavaScript/TypeScript SDK.

Sitecore's decoupled story has moved too: **Sitecore JSS is being replaced by the Sitecore Content SDK**, with JSS 22.x reaching end of support in June 2026 and JSS 23.x not supporting SitecoreAI at all. Content SDK 2.0 (March 2026) requires **Next.js 16 minimum**.

The honest summary of this rung: headless gives you front-end freedom, multi-channel reuse and independent deployment. It hands back routing, layout composition, preview, link resolution, error and empty states, and every integration seam — permanently, as your code. That is not an argument against it. It is the bill, and rung 10 is where you decide whether it is worth paying.

---

## Rung 7 — [Advanced] Localisation, Media, and the Assets Nobody Budgets For

**Cluster: the two subsystems that eat the timeline**

**Handle:** Add a real second locale and a real asset workflow to an existing model *before* launch. Document fallback behaviour when a variant is missing, who translates and when, and where image derivatives are generated and cached.

Localisation and media are almost always deferred, and almost always more expensive than the feature work they were deferred behind.

**Localisation** in a CMS is two problems, not one. The first is **translating content**: a content item has language variants, and you must decide whether variants share one tree (one node, many language versions) or whether each locale gets its own tree (independent structures, independently editable, harder to keep in sync). Shared trees keep structure consistent and make "what's missing in German?" answerable; separate trees let markets diverge, which is sometimes a requirement and sometimes chaos. The second problem is **localising the site**: URLs, formats, right-to-left layout, market-specific navigation, legal text, and whether locales publish independently — Contentful's CDA and GraphQL Content API added locale-based publishing precisely because "publish everything at once" is often wrong.

**Fallback semantics differ per vendor and must be verified rather than assumed.** When the German variant is absent, does the system serve English, serve nothing, 404, or serve a partially-fallen-back item where some fields are German and some are English? That last case is the one that ships an embarrassing mixed-language page, and it is the one you must ask about explicitly.

**Media** is a data-modelling problem people treat as a file problem. An asset is not a JPEG; it is a binary plus metadata (alt text, caption, credit, rights expiry, focal point, tags) plus a set of derivatives (crops, sizes, formats) plus a rights and approval story. Ask: where does the binary live, who generates derivatives and when, are derivatives cached and by whom, who owns alt text, and what happens when a licence expires on an image that is live in forty pages. A media *folder* answers none of those; a **DAM** exists to answer them, and it earns its cost exactly when the asset volume, the rights exposure, or the number of consuming channels is high enough that the metadata matters more than the file. Note the deployment constraint on Optimizely's embedded DAM: it depends on Opti ID, and **Opti ID and Opal are only available in SaaS/DXP environments, not on-premises**.

The fundamentals of translation workflow and internationalisation live in [../i18n-l10n/_index.md](../i18n-l10n/_index.md), and file handling in [../file-uploads-and-media/_index.md](../file-uploads-and-media/_index.md); this rung is about the *CMS-specific* shape those take.

This is rung 7 because you cannot design either subsystem well until you can model content (rung 5) and understand where delivery happens (rung 6) — and because both are the difference between a demo and a product.

---

## Rung 8 — [Advanced] Delivery, Caching, and Invalidation

**Cluster: fast without stale, and where personalisation breaks the deal**

**Handle:** Trace one publish end to end. Write down every cache layer between the editor's click and the byte a user receives, and for each layer: what invalidates it, who triggers that, and what happens if that trigger silently fails.

CMS traffic is overwhelmingly read-heavy and highly cacheable, which is why CMS-backed sites are usually fast — right up until the moment an editor publishes and nothing changes. The mechanics of caching belong to [../caching/_index.md](../caching/_index.md); this rung is about the **invalidation chain a publish must traverse**, and the fact that it is a chain, so it is only as reliable as its weakest link.

```mermaid
sequenceDiagram
    participant E as Editor
    participant CMS as CMS (authoring)
    participant DB as Content store
    participant EV as Event / webhook bus
    participant IDX as Search index / Graph sync
    participant APP as Delivery app cache
    participant CDN as CDN / edge
    participant U as End user
    E->>CMS: Publish page
    CMS->>DB: Promote version to published
    CMS->>EV: Raise published event
    EV->>IDX: Reindex or sync content
    EV->>APP: Evict object and output cache entries
    EV->>CDN: Purge affected URLs or tags
    Note over EV,CDN: Every arrow here can fail silently,<br/>and a silent failure looks exactly like<br/>"the CMS didn't save my change"
    U->>CDN: Request page
    CDN->>APP: Miss, fetch origin
    APP->>DB: Read published version
    APP-->>U: Fresh HTML
```

Three ideas do the work at this rung.

**Cache keys must match real variance.** A page varies by URL, but also by locale, by device class, by authentication state, and by personalisation segment. Every dimension you fail to include in the key serves the wrong person the wrong page; every dimension you add multiplies the cache population and dilutes the hit rate. Getting this wrong in the permissive direction is a privacy incident, not a performance bug.

**Dependency-aware invalidation is the hard part.** Publishing a shared block should invalidate every page that composes it. Publishing an author should invalidate every article that references them. Naive per-URL purging cannot express this; you need either a dependency graph, a tagging/surrogate-key mechanism, or a short TTL that hides the problem at the cost of load. **Vendor purge and tagging capabilities vary and must be verified against current documentation rather than assumed** — do not design around a surrogate-key mechanism you have not confirmed exists.

**Personalisation and experimentation are anti-cache by construction.** A page whose content depends on the viewer cannot be a single cached artefact. You have three broad placements for that variance: cache the full page and hydrate the personalised region client-side (best hit rate, worst first-paint fidelity, possible layout shift); compute variants at the edge keyed on segment (good fidelity, cache population multiplied by segment count); or bypass the cache for personalised routes (perfect fidelity, origin load). Experimentation adds a fourth consideration: variant assignment must be stable per user and must be part of the key, or your experiment measures cache behaviour instead of user behaviour. Choosing where the variance lives is the actual architecture decision — not which personalisation product you buy.

---

## Rung 9 — [Expert] Extending the Platform Without Fighting It

**Cluster: the supported seams, the off-seam debt, and the upgrade treadmill**

**Handle:** Inventory every extension point in a real CMS codebase. Classify each as *supported seam* or *off-seam*. Then cost a major-version upgrade using that inventory as the estimate.

Every CMS ships a set of **seams** — intended extension points — and a much larger surface you can reach but were never meant to depend on. A senior developer's real skill on a platform is knowing the difference, because it is the entire difference between a routine upgrade and a rewrite.

On a coupled .NET CMS the seams are recognisable: service registration at startup (dependency injection), **content events** (publishing, published, moved, deleted) for driving side effects, **scheduled jobs** for recurring work, custom **property types** and editor UI, custom **routing** and URL segment handling, and search integration. Content events deserve a specific warning: a `publishing` handler runs inside the publish and can cancel or mutate it, while a `published` handler runs after and cannot — putting slow I/O in the former is how you make editors hate the CMS.

Then comes the treadmill, and this is where off-seam code sends its invoice. Optimizely's CMS 13 (**GA 31 March 2026**; latest `EPiServer.CMS.Core` **13.1.1**, released 30 July 2026) is a useful worked example of what a major version actually demands:

- **CMS 13 requires .NET 10.** Projects move `net8.0` → `net10.0` in the `.csproj`, which also breaks Docker base images and CI/CD pipeline configuration. **CMS 12 also fully supports .NET 10** as of May 2026 and Optimizely directs CMS 12 customers to target it for new projects, so .NET 10 is the right target on both lines. This is not optional hygiene: **.NET 8 and .NET 9 both reach end of support on 10 November 2026**, while **.NET 10 is LTS** (released 11 November 2025, supported to 14 November 2028).
- **NuGet was restructured** so each package represents a single assembly, with `EPiServer.CMS.Core` becoming an umbrella metapackage. `EPiServer.Cms.HealthCheck` was removed and merged into `EPiServer.Data`; `EPiServer.Data.Cache` was folded into the main data assembly. `EPiServer.Logging`, `EPiServer.Blobs` and `EPiServer.Cache` split into separate packages requiring explicit references plus `AddCmsBlobs()` and `AddCmsCache()`.
- **Service-registration extension methods moved** from `Microsoft.Extensions.DependencyInjection` to the **`EPiServer.DependencyInjection`** namespace.
- **Newtonsoft.Json was replaced by System.Text.Json** (add Newtonsoft explicitly if you still need it), and the **Castle.Windsor dependency was removed**. Serialization constructors are gone, some argument validation now throws `ArgumentException` instead of `ArgumentNullException`, and public-API spellings were fixed (`Decendents` → `Descendants`).
- **Features were removed outright: Dynamic Properties, content mirroring, and the legacy plugin system**, along with many previously-obsolete APIs. If your site leans on any of them, that is not an upgrade task, it is a redesign task.
- **`SiteDefinition` is superseded by the "Application" concept**, with `IApplicationResolver` and `IApplicationRepository` replacing the old site services — a direct hit on any multi-site code.
- **Optimizely Search & Navigation (formerly Optimizely Find) is not supported in CMS 13.** Search must be reimplemented on Optimizely Graph or a third-party provider; a .NET SDK aligned with the Find API exists to ease the migration. (Optimizely states no formal end-of-life date for the product itself, so this is a *CMS 13* constraint, not a claim that it is dead everywhere.)

Two more platform realities belong here. **Brand and namespace drift is partial**: module URL segments now use `Optimizely` rather than `EPiServer`, and DAM packages were renamespaced — but **core NuGet packages and namespaces remain `EPiServer.*`**, so do not plan a global find-and-replace. And **deployment model constrains capability**: CMS 13 is a PaaS product available in Optimizely DXP and on-premises, while **Opti ID and Opal are SaaS/DXP-only**; separately, Optimizely CMS (SaaS) is a distinct, versionless, fully-managed, headless/API-first product sharing the same content-modelling capabilities and UI, and both offer Visual Builder. Optimizely states it "doesn't formally end-of-life versions" and no CMS 12 EOL date has been announced — so plan the upgrade on runtime-lifecycle and feature grounds, not on a deadline nobody has published.

This is rung 9 because it requires everything below it — you cannot judge whether a piece of custom code is off-seam until you know what the platform was offering to do for you.

---

## Rung 10 — [Master] Choosing, and Living With the Choice

**Cluster: the decision, the honest tradeoffs, and the years after**

**Handle:** Write the strongest honest case *against* the CMS you know best, in a form a skeptical principal engineer would sign. Then write the platform decision for a real project — including migration plan and five-year cost — and defend it to someone who prefers the other answer.

The final rung is not a feature comparison. It is the ability to make a decision you will still defend in year three.

```mermaid
flowchart TD
    A["New or replatform CMS decision"] --> B{"Do editors need to<br/>compose and preview<br/>layouts themselves?"}
    B -- "Yes, heavily" --> C{"Is the org already<br/>a .NET shop with<br/>enterprise governance?"}
    B -- "No, content feeds<br/>an app or many channels" --> D{"Is the front end<br/>owned by a strong<br/>front-end team?"}
    C -- Yes --> E["Coupled .NET CMS<br/>(Optimizely, Sitecore, Umbraco)<br/>Cost: runtime + vendor cadence binding"]
    C -- No --> F["Coupled CMS in the org's stack,<br/>or hybrid: coupled authoring<br/>+ delivery API"]
    D -- Yes --> G["Headless<br/>(Contentful, Strapi, Sanity, Payload)<br/>Cost: you own preview, routing,<br/>composition, link resolution"]
    D -- No --> H["Headless is a trap here.<br/>Reconsider coupled or<br/>a managed hybrid."]
    E --> I{"Personalisation and<br/>experimentation central<br/>to the business?"}
    G --> I
    F --> I
    I -- Yes --> J["Design cache variance placement<br/>FIRST (see rung 8),<br/>not after launch"]
    I -- No --> K["Cache aggressively,<br/>keep invalidation simple"]
    J --> L{"How many independent<br/>vendors in the stack?"}
    K --> L
    L -- "Few, integrated" --> M["Accept some coupling.<br/>Fewer seams to own."]
    L -- "Many, best-of-breed" --> N["MACH monolith risk:<br/>orchestration overhead can<br/>reintroduce the coupling<br/>you were avoiding"]
```

**The coupled-versus-headless trade, stated honestly.** A coupled CMS gives editors integrated preview, in-context composition, personalisation and link resolution *without you building them*, and gives the business one vendor to call. The price is that your rendering, your runtime version and your deployment cadence are bound to the vendor — as rung 9 showed, a major version can force a runtime bump, a search rewrite and the removal of features you depended on. A headless CMS gives you front-end freedom, genuine multi-channel reuse and independent deployment. The price is that preview, routing, composition, link resolution and every integration seam become permanent code you own and maintain, and the "we'll just use any front end" freedom is only real if you have a team that can exercise it. Neither is the advanced choice; picking the wrong one for your organisation is the only mistake available.

**MACH and composable are contested, not consensus, in 2026.** The MACH Alliance overhauled its leadership model in 2025, and industry commentary now documents "composable regret," vendor **MACH-washing**, and a recognised **"MACH monolith"** failure mode in which orchestration overhead reintroduces exactly the coupling the architecture promised to remove. Standalone orchestration layers were largely rejected in favour of platforms that integrate orchestration directly. A 2025 MACH Alliance survey projected 61% of enterprise stacks would be MACH-based in 2026 — attribute that as vendor-consortium self-reporting if you cite it at all. The architect's move is to count seams: every additional independently-versioned vendor is an integration you own, a failure mode you must handle, and a contract renewal you must survive.

**Migration between systems is a content problem before it is a tooling problem.** The mapping between old and new content models is the hard part, and it is where the old model's sins come due — every fact buried in rich text must be extracted by hand or by a parser you write. Then: stable identity across the move, URL redirects at scale, media and their metadata, version history (usually sacrificed, which should be a decision rather than a discovery), editorial retraining, and the cutover strategy. Phased migrations carry their own traps: **a CMS 12 site and a CMS 13 site cannot share one Optimizely Graph instance**, which constrains how you run old and new side by side. Treat migration tooling claims skeptically and verify capabilities against current vendor documentation before you plan around them.

**Price the whole life, not the licence.** Licence and hosting model; upgrade cadence and who pays for it; runtime lifecycle (a CMS pinned to an out-of-support .NET is a security problem with a delivery date); the talent pool for the platform in your hiring market; and vendor direction. That last item is doing real work right now: **Sitecore retired the XM Cloud brand at Symposium on 4 November 2025 and rebranded the platform SitecoreAI** — XM Cloud persists as a component inside a bundle spanning CMS, DAM, Search, Personalize, CDP and Stream, and existing customers were not required to migrate — while **Sitecore XP/XM 10.4 has mainstream support to 31 December 2027 and extended support to 31 December 2030**, receiving maintenance rather than new feature development, with forward investment going to SitecoreAI. A platform that still works but is no longer where the vendor invests is a slow, entirely predictable cost.

Finally, the skill that actually distinguishes this rung: you can walk a skeptical principal engineer and a skeptical marketing director through the *same* decision, in each one's language, and hold both rooms. Engineers reject CMS decisions made without them; editors reject architectures that make their daily work worse. A choice only one of those groups endorses is not a decision — it is a future replatform with a longer fuse.
