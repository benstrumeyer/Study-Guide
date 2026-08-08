Content Management Systems. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/high-level-lesson.md)
5. [Content Code And The Tree](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L01-content-code-and-the-tree.md)
6. [Content Types As Code](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L02-content-types-as-code.md)
7. [Blocks Composition And The Editing Surface](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L03-blocks-composition-and-the-editing-surface.md)
8. [The Content Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L04-the-content-lifecycle.md)
9. [Content Modelling As Data Modelling](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L05-content-modelling-as-data-modelling.md)
10. [Headless And The Delivery Contract](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L06-headless-and-the-delivery-contract.md)
11. [Localisation Media And Assets](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L07-localisation-media-and-assets.md)
12. [Delivery Caching And Invalidation](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L08-delivery-caching-and-invalidation.md)
13. [Extending Without Fighting The Platform](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L09-extending-without-fighting-the-platform.md)
14. [Choosing And Living With The Choice](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/lessons/L10-choosing-and-living-with-the-choice.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/content-management-systems/dictionary.md)


Part 1. Index.

Content Management Systems.
How content management systems are built, chosen and lived with.

The ladder.
Content, Code, and the Tree, What a CMS is for, who it serves, and the page tree as filing cabinet, URL structure and permission boundary all at once.
Content Types as Code, The coupled.NET CMS model: a content type is a C class whose properties are simultaneously the storage schema, the template contract, and the editor UI.
Blocks, Composition, and the Editing Surface, Moving from fixed page forms to editor assembled components: blocks, content areas, the shared versus local decision, and the editing surface as a deliverable.
The Content Lifecycle, Content as a state machine: drafts, versions, approval workflow, scheduling, expiry, and preview as a security boundary rather than a feature.
Content Modelling as Data Modelling, Modelling things rather than layouts: escaping the page shaped model, reference versus embed, and field ergonomics as correctness.
Headless and the Delivery Contract, What decoupling actually buys and what it hands back, with the defining idea of Contentful, Strapi, Sanity, Payload, Umbraco and Optimizely Graph.
Localisation, Media, and the Assets Nobody Budgets For, The two subsystems that eat project timelines: language variants, tree strategy and fallback semantics; and assets as metadata plus derivatives plus rights.
Delivery, Caching, and Invalidation, Fast without stale: the invalidation chain a publish must traverse, cache keys that match real variance, and where personalisation breaks the cache deal.
Extending the Platform Without Fighting It, Supported seams versus off seam debt, and the upgrade treadmill made concrete through the Optimizely CMS 13 breaking change set.
Choosing, and Living With the Choice, The platform decision defended over years: coupled versus headless honestly, MACH as contested position, migration as a content problem, and true cost of ownership.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Content Management Systems, Rubric.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on a real CMS project, with real editors filing real complaints, and a launch date, not by which vendors you can name. A CMS is unusual among the systems you build on: its primary users are not engineers, its data model is edited daily by people who will never read your code, and the platform ships opinions you cannot refactor away. So this ladder is less about features than about the shape of the constraint: what the product gives you, what it takes from you, and what you are still on the hook for.

The dominant failure in this field is admiring a CMS instead of building on one. Demos optimise for the first week. You are optimising for year three, when there are forty content types, six locales, a half finished migration, and an upgrade that requires a runtime bump. Score yourself against year three.

Cross cutting material lives elsewhere and is not re taught here: see./data modeling/ index.md for the modelling discipline this guide applies./caching/ index.md for invalidation mechanics, and./i18n l10n/ index.md for translation fundamentals.

Honest signals you are stuck between levels.

Being between rungs is the normal state. These are the tells.

Stuck between 1 and 2, You can operate the editing UI but every content change still needs a developer. You add a field by editing a template and hardcoding a default. You are not sure whether the CMS or your code owns the URL. Fix: build one content type end to end, from C class to rendered page, and change it twice.

Stuck between 2 and 3, You have thirty page types and no blocks. Every new marketing request becomes a new page type with 80% overlap. Editors ask for "just one more variant" weekly. Fix: take three near identical page types and refactor them into one type plus composable blocks.

Stuck between 3 and 4, Your components render beautifully and your editors are afraid to touch them. Preview doesn't match production. Someone published at the wrong time and nobody can say which version is live. You don't know whether a given block is shared or local until something breaks in two places at once. Fix: draw the state machine for one content item and make preview provably identical to delivery.

Stuck between 4 and 5, You can run the lifecycle but your model is still page shaped. Structured facts live inside rich text. A change to a product's name requires editing it in nine places. When a second channel (an app, an email, a partner feed) asks for the content, it can't consume it. Fix: pick one entity and remodel it as a thing rather than a layout.

Stuck between 5 and 6, You model well in one system and assume the other paradigm is the same thing with a different UI. You underestimate what headless removes: your first decoupled build ships without working preview, or with routing invented twice. Alternatively you dismiss coupled CMSs as legacy without being able to name what they actually do for editors. Fix: build the same small model in both and list what you had to write yourself.

Stuck between 6 and 7, The site works in one locale with placeholder images. Localisation is "we'll add languages later" and media is "we'll put them in a folder." You cannot answer what happens when a translation is missing, or who owns image cropping. Fix: add a second locale and a real asset workflow before launch, not after.

Stuck between 7 and 8, The site is correct and slow, or fast and stale. Editors publish and then ask why the page hasn't changed, and your answer involves someone clearing something manually. Personalisation was bolted on and the cache hit rate collapsed. Fix: trace one publish end to end and write down every cache layer it must invalidate.

Stuck between 8 and 9, You can build features but every upgrade is a crisis. You have custom code hanging off APIs the vendor never intended you to use, and nobody knows which. Package updates are deferred indefinitely because the last attempt broke the build. Fix: inventory your extension points, classify each as supported seam or off seam, and cost the off seam ones.

Stuck between 9 and 10, You are technically excellent inside one platform and evaluate all others through its assumptions. Your recommendations are architecture first and cannot survive contact with editorial workflow, licence cost, or the hiring market. You can describe headless but not defend choosing coupled, or the reverse. Fix: write the strongest honest case against the platform you know best, and make someone who disagrees with you sign off on it.


Part 3. Concepts.

Content Management Systems, Concepts.

A guided ladder from first principles to architect level judgment. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking rather than read about it. Work them in order; every rung assumes the vocabulary of the ones below it.

The through line: a CMS is the only major system you build where the primary users are not engineers and the schema is edited daily by people who will never read your code. Everything hard about this field falls out of that. The order below moves from what the platform gives you (rungs 1, 4), through what you must model and own (rungs 5, 8), to what it costs you over years (rungs 9, 10).

Companion file./rubric.md. Cross cutting material is deliberately not re taught here, see./data modeling/ index.md./caching/ index.md, and./i18n l10n/ index.md.

Rung 1, Beginner Content, Code, and the Tree.

Cluster: the separation that justifies the whole category

Handle: In an editing UI of any CMS, create a page, publish it, and view it live. Then write half a page naming every actor in that loop and what each one owns.

A CMS exists to decouple two release cadences. Developers ship templates, components and behaviour on an engineering cycle measured in sprints. Editors ship words, images and pages on a cycle measured in hours. Without a CMS those cadences are welded together and every copy change becomes a deployment. That is the entire value proposition, and every architectural argument later in this guide is really an argument about how much of that decoupling you keep.

The first structural idea is the page tree. Content in a traditional CMS is hierarchical: a root, sections, pages beneath them, and often media and blocks in their own trees. The hierarchy is doing at least three jobs at once, it is the editors' mental filing cabinet, it frequently defines the URL structure, and it is usually where permissions are applied. That triple duty is why the tree becomes contentious: a structure that is good for navigation may be bad for URLs, and a structure that is good for permissions may be bad for editors. Recognising that these are three separate concerns wearing one costume is a rung 1 insight that pays off at rung 5.

The second idea is that content is not its presentation. A content item is data; a template is the code that renders it. When copy lives inside a Razor view or a React component, it has left the CMS and rejoined the engineering cadence, you have reintroduced the exact coupling you bought the system to remove. Learning to feel that as a bug, not a shortcut, is the beginning of judgment here.

The third idea is that there are always at least two environments in the logical sense: an authoring surface where unpublished work is visible, and a delivery surface that serves only published content to the public. Whether these are one application (coupled) or two systems talking over an API (headless) is the choice you will spend rung 10 arguing about.

Start here because the vocabulary, content item, content type, template, tree, publish, is load bearing for everything else, and because the actor model (who ships what, on what cadence) is the frame that makes later tradeoffs legible.

Rung 2, Beginner Content Types as Code.

Cluster: the schema is a C class, and the class is the editor UI

Handle: In a coupled.NET CMS, define a page type as a class with at least five differently typed properties, attach a template, render it, then add a sixth property and observe what happens to existing content.

This rung is the heart of the traditional coupled.NET CMS, and it is where most enterprise.NET shops actually live. Take Optimizely (formerly Episerver) as the reference implementation, with Sitecore as its peer: you define a content type as a C class. Properties on that class become fields in the editor. Attributes on those properties control the editing experience, display name, help text, grouping, ordering, whether the field is required, which editor widget appears. Compile and start the site, and the model synchronises: the editor UI you see is a direct projection of your code.

That is a genuinely different mental model from a database schema. The class is simultaneously:
the storage schema,
the API contract your templates consume,
and the user interface a non engineer will use every day.

Because it is all three, property kind matters more than property name. A string, a rich text/XHTML field, a content reference, a content area, a media reference, a date, and a selection list are not interchangeable, each constrains what an editor can put there, and therefore constrains what your renderer can rely on. Choosing rich text where you needed structure is the single most common modelling mistake in this field, and it is unrecoverable without a migration, because you have chosen "anything at all" as your type.

Two consequences to internalise now. First, adding a property does not backfill it: existing content simply has no value, so every renderer must tolerate absence. Second, removing or renaming a property is destructive in a way that adding is not, the same expand/contract discipline you would apply to a relational schema applies here, and for the same reason.

This rung comes second because you cannot reason about composition, lifecycle or modelling quality until you can express a type at all. It also anchors the guide in the coupled.NET world before headless is introduced, so that headless reads as a variation rather than a default.

Rung 3, Novice Blocks, Composition, and the Editing Surface.

Cluster: from pages to components an editor can assemble

Handle: Take three near identical page types and refactor them into one page type plus three composable blocks. Write down, for each block, whether it should be shared or local and what breaks if you choose wrong.

Rung 2 produces a fixed form: the developer decides the page has a hero, then two columns, then a call to action, and the editor fills the boxes. That works until marketing wants the call to action above the columns, and then you are shipping code for a layout change, the coupling is back.

The fix is composition. A block is a reusable content unit with its own type, its own properties and its own lifecycle; a content area is a property that holds an ordered list of blocks. Now the page type says "a hero, then whatever the editor assembles," and layout becomes editorial. This is the moment a CMS build stops being a website with a database and starts being a component system with a governance model.

The judgment at this rung is shared versus local. A block dropped into a content area may be a reference to one shared instance, edit it once, it changes everywhere, which is exactly right for a global promo banner and exactly wrong for page specific copy, or an instance owned by that page, which is right for one off content and wrong when the same offer must be updated across forty pages. Every CMS answers this slightly differently, and every CMS project generates support tickets from editors who did not know which one they created. Making the distinction visible in the editing UI is a real design task, not a nicety.

The editing surface itself is now part of your architecture. In Optimizely CMS 13, Visual Builder is the default editing experience, covering pages, blocks, experiences and media; classic on page editing is off by default and available as a configurable option, now powered by Visual Builder for decoupled implementations. The practical implication: what your components look like inside the editor is a deliverable. A block that renders correctly on the live site but collapses into an unclickable sliver in the builder is a broken block.

This rung sits third because composition is what makes a content model reusable, and reuse is the precondition for rung 5's modelling discipline.

Rung 4, Novice The Content Lifecycle.

Cluster: content as a state machine, not a row

Handle: Draw the full state machine for one content item in your CMS, including scheduling and approval. Then make preview provably identical to delivery for one non trivial page.

Content is never simply "there." It is drafted, revised, reviewed, approved, scheduled, published, superseded, and eventually expired or archived, and at any instant, multiple versions of the same item exist. "Publish" is not a save; it is the promotion of one version to be the one the delivery surface serves.

Three things follow from that diagram.

Preview is a security boundary, not a feature. An editor must see unpublished content rendered exactly as it will appear, but the public delivery path must never be able to fetch it. In a coupled CMS this is mostly handled for you: the same application renders both, switching on the authenticated editor's context. In a decoupled front end you must build it: an authenticated draft fetching path, a preview mode session, and a rendering path that is byte identical to production except for which version it fetched. "Preview is different from production" is one of the most expensive bugs in this field, because editors stop trusting the system and start publishing to check.

Workflow is a cost, not a virtue. Every approval gate is a place content stops moving. Approval chains are sometimes legally required and sometimes purely political; the architect's job is to know which, because a three stage approval on a typo fix converts your hours cadence back into a days cadence.

Scheduling collides with caching. A page scheduled to publish at 09:00 will not appear at 09:00 if a cached copy of the old version has a longer TTL and nothing invalidates it. That collision is rung 8's problem, but notice it here: the lifecycle only means something if the delivery path honours it.

This is rung 4 because the lifecycle is the first place the platform's opinions become non negotiable, and because everything from rung 6 onward has to reproduce or respect it.

Rung 5, Intermediate Content Modelling as Data Modelling.

Cluster: modelling things, not layouts

Handle: Pick one entity in your site that currently exists as a page type and remodel it as a thing: a type describing the entity, with structured fields, rendered by multiple layouts and consumable by a second channel. List every field you pulled out of rich text.

Here is the rung where most CMS projects are won or lost, and it is a data modelling problem wearing CMS clothes. The discipline itself is taught in./data modeling/ index.md, entities, relationships, cardinality, reference versus embed, normalisation and the deliberate denormalisation trade. What is specific to content modelling is the objective function. A transactional schema is optimised for integrity under concurrent writes. A content model is optimised for editorial reuse and multi channel consumption, with far weaker consistency requirements and far stronger usability requirements.

The signature failure is the page shaped model: a content type per marketing layout, a dozen types that differ by two fields, and structured facts (price, date, speaker name, product spec) buried inside a rich text blob because a designer's comp showed them as prose. Rich text is the of content modelling, it accepts anything, so it asserts nothing, and no second consumer can ever use it. The moment an app, an email system or a partner feed asks for that content, the model's dishonesty surfaces.

The corrective is to model things, a Product, an Event, a Person, an Article, and treat layouts as renderings of those things. Then one entity feeds many pages, many channels, and many components.

Two modelling decisions carry disproportionate weight. Reference versus embed is the same call as in any data model, a referenced Author is edited once and reused; an embedded author name is duplicated into every article and drifts, except that here the cost of a reference is editorial friction (another screen to navigate) and the cost of embedding is a content audit nobody will run. Field ergonomics are correctness: a field that editors consistently misuse is a field modelled wrong, no matter how defensible it looks in the class definition. You cannot fix a bad model with training, because the editors turn over and the model does not.

Rung 5 sits at the midpoint deliberately. Below it, you are learning what the platform does. From here up, you are responsible for decisions the platform cannot make for you.

Rung 6, Intermediate Headless and the Delivery Contract.

Cluster: what you gain, and precisely what you take back

Handle: Model the same small content model (one entity, one block, one locale) in a coupled CMS and in a headless one, build a minimal front end for each, and list every capability you had to write yourself on the headless side.

A coupled CMS renders. The editing application and the delivery application are the same application: it holds the content, resolves the route, picks the template, and returns HTML, which is why preview, on page editing, personalisation and link resolution come free. A headless CMS stores and serves content over an API and renders nothing; your front end owns everything downstream of the fetch.

Know each system by its defining idea rather than its feature list:
Sanity stores content as structured documents in the Content Lake and queries them with GROQ (Graph Relational Object Queries). Sanity Studio is an open source React application you configure and extend; an App SDK exists for building custom live/multiplayer apps against the Content Lake, and GROQ powered webhooks are the change notification mechanism.
Strapi 5 deprecated the Entity Service API in favour of the Document Service API. Records are addressed by documentId, not id; findMany always returns an array even for single types. The v4 becomes v5 codemod rewrites call sites and converts publicationState to status, but it cannot turn an entityId into a documentId, that part is manual, and it is the part that bites.
Payload is TypeScript native: you declare the content model in a TS config and it generates the admin panel, the REST API, the GraphQL API and a Local API, running inside your Next.js app as a single deployable unit. The Payload team was acquired by Figma (announced June 2025); Payload 3 remains open source and self hostable, and Payload Cloud has paused new signups while existing customers continue.
Contentful is the API first SaaS reference point. Its Compose app is being retired, no longer installable from the Marketplace, with the deprecation period extended to the end of 2026, and its functionality, including whole page publishing, moved into Live Preview and Contentful Studio. Its CDA and GraphQL Content API added locale based publishing.
Umbraco is the.NET open source option: Umbraco 17 LTS (December 2025) and Umbraco 18 (June 2026) both run on.NET 10, with 18 as a short term support major whose headline feature is Elements, a Library section with reference tracking, scheduled publishing, rollback, permissions, audit logs and a recycle bin, plus opt in typed OpenAPI schemas for the Delivery API per Document, Element or Media Type.

Crucially, coupled systems also expose delivery APIs, so "headless" is a spectrum, not a binary. Optimizely Graph (renamed from "Content Graph" on 10 May 2023) is a GraphQL content query and delivery service; a sync package pushes CMS content into the cloud service on publish or on a schedule, and it depends on the Content Delivery API as its minimum configuration. In CMS 12 it is an add on; in CMS 13 it is included in the licence and effectively required, Optimizely's own FAQ frames the requirement as a sales/licensing one, noting the CMS can technically run without it with significantly limited functionality. CMS 13 also introduces a breaking Graph schema change: a CMS 12 site and a CMS 13 site cannot share one Graph instance, which matters enormously during a phased migration. CMS 13 adds zero downtime Graph upgrades, computed fields, type safe field mapping configuration, blue green index rebuilds and a typed JavaScript/TypeScript SDK.

Sitecore's decoupled story has moved too: Sitecore JSS is being replaced by the Sitecore Content SDK, with JSS 22.x reaching end of support in June 2026 and JSS 23.x not supporting SitecoreAI at all. Content SDK 2.0 (March 2026) requires Next.js 16 minimum.

The honest summary of this rung: headless gives you front end freedom, multi channel reuse and independent deployment. It hands back routing, layout composition, preview, link resolution, error and empty states, and every integration seam, permanently, as your code. That is not an argument against it. It is the bill, and rung 10 is where you decide whether it is worth paying.

Rung 7, Advanced Localisation, Media, and the Assets Nobody Budgets For.

Cluster: the two subsystems that eat the timeline

Handle: Add a real second locale and a real asset workflow to an existing model before launch. Document fallback behaviour when a variant is missing, who translates and when, and where image derivatives are generated and cached.

Localisation and media are almost always deferred, and almost always more expensive than the feature work they were deferred behind.

Localisation in a CMS is two problems, not one. The first is translating content: a content item has language variants, and you must decide whether variants share one tree (one node, many language versions) or whether each locale gets its own tree (independent structures, independently editable, harder to keep in sync). Shared trees keep structure consistent and make "what's missing in German?" answerable; separate trees let markets diverge, which is sometimes a requirement and sometimes chaos. The second problem is localising the site: URLs, formats, right to left layout, market specific navigation, legal text, and whether locales publish independently, Contentful's CDA and GraphQL Content API added locale based publishing precisely because "publish everything at once" is often wrong.

Fallback semantics differ per vendor and must be verified rather than assumed. When the German variant is absent, does the system serve English, serve nothing, 404, or serve a partially fallen back item where some fields are German and some are English? That last case is the one that ships an embarrassing mixed language page, and it is the one you must ask about explicitly.

Media is a data modelling problem people treat as a file problem. An asset is not a JPEG; it is a binary plus metadata (alt text, caption, credit, rights expiry, focal point, tags) plus a set of derivatives (crops, sizes, formats) plus a rights and approval story. Ask: where does the binary live, who generates derivatives and when, are derivatives cached and by whom, who owns alt text, and what happens when a licence expires on an image that is live in forty pages. A media folder answers none of those; a DAM exists to answer them, and it earns its cost exactly when the asset volume, the rights exposure, or the number of consuming channels is high enough that the metadata matters more than the file. Note the deployment constraint on Optimizely's embedded DAM: it depends on Opti ID, and Opti ID and Opal are only available in SaaS/DXP environments, not on premises.

The fundamentals of translation workflow and internationalisation live in./i18n l10n/ index.md, and file handling in./file uploads and media/ index.md; this rung is about the CMS specific shape those take.

This is rung 7 because you cannot design either subsystem well until you can model content (rung 5) and understand where delivery happens (rung 6), and because both are the difference between a demo and a product.

Rung 8, Advanced Delivery, Caching, and Invalidation.

Cluster: fast without stale, and where personalisation breaks the deal

Handle: Trace one publish end to end. Write down every cache layer between the editor's click and the byte a user receives, and for each layer: what invalidates it, who triggers that, and what happens if that trigger silently fails.

CMS traffic is overwhelmingly read heavy and highly cacheable, which is why CMS backed sites are usually fast, right up until the moment an editor publishes and nothing changes. The mechanics of caching belong to./caching/ index.md; this rung is about the invalidation chain a publish must traverse, and the fact that it is a chain, so it is only as reliable as its weakest link.

Three ideas do the work at this rung.

Cache keys must match real variance. A page varies by URL, but also by locale, by device class, by authentication state, and by personalisation segment. Every dimension you fail to include in the key serves the wrong person the wrong page; every dimension you add multiplies the cache population and dilutes the hit rate. Getting this wrong in the permissive direction is a privacy incident, not a performance bug.

Dependency aware invalidation is the hard part. Publishing a shared block should invalidate every page that composes it. Publishing an author should invalidate every article that references them. Naive per URL purging cannot express this; you need either a dependency graph, a tagging/surrogate key mechanism, or a short TTL that hides the problem at the cost of load. Vendor purge and tagging capabilities vary and must be verified against current documentation rather than assumed, do not design around a surrogate key mechanism you have not confirmed exists.

Personalisation and experimentation are anti cache by construction. A page whose content depends on the viewer cannot be a single cached artefact. You have three broad placements for that variance: cache the full page and hydrate the personalised region client side (best hit rate, worst first paint fidelity, possible layout shift); compute variants at the edge keyed on segment (good fidelity, cache population multiplied by segment count); or bypass the cache for personalised routes (perfect fidelity, origin load). Experimentation adds a fourth consideration: variant assignment must be stable per user and must be part of the key, or your experiment measures cache behaviour instead of user behaviour. Choosing where the variance lives is the actual architecture decision, not which personalisation product you buy.

Rung 9, Expert Extending the Platform Without Fighting It.

Cluster: the supported seams, the off seam debt, and the upgrade treadmill

Handle: Inventory every extension point in a real CMS codebase. Classify each as supported seam or off seam. Then cost a major version upgrade using that inventory as the estimate.

Every CMS ships a set of seams, intended extension points, and a much larger surface you can reach but were never meant to depend on. A senior developer's real skill on a platform is knowing the difference, because it is the entire difference between a routine upgrade and a rewrite.

On a coupled.NET CMS the seams are recognisable: service registration at startup (dependency injection), content events (publishing, published, moved, deleted) for driving side effects, scheduled jobs for recurring work, custom property types and editor UI, custom routing and URL segment handling, and search integration. Content events deserve a specific warning: a publishing handler runs inside the publish and can cancel or mutate it, while a published handler runs after and cannot, putting slow I/O in the former is how you make editors hate the CMS.

Then comes the treadmill, and this is where off seam code sends its invoice. Optimizely's CMS 13 (GA 31 March 2026; latest EPiServer.CMS.Core 13.1.1, released 30 July 2026) is a useful worked example of what a major version actually demands:
CMS 13 requires.NET 10. Projects move net8.0 becomes net10.0 in the, which also breaks Docker base images and CI/CD pipeline configuration. CMS 12 also fully supports.NET 10 as of May 2026 and Optimizely directs CMS 12 customers to target it for new projects, so.NET 10 is the right target on both lines. This is not optional hygiene.NET 8 and.NET 9 both reach end of support on 10 November 2026, while.NET 10 is LTS (released 11 November 2025, supported to 14 November 2028).
NuGet was restructured so each package represents a single assembly, with EPiServer.CMS.Core becoming an umbrella metapackage. EPiServer.Cms.HealthCheck was removed and merged into EPiServer.Data; EPiServer.Data.Cache was folded into the main data assembly. EPiServer.Logging, EPiServer.Blobs and EPiServer.Cache split into separate packages requiring explicit references plus AddCmsBlobs and AddCmsCache.
Service registration extension methods moved from Microsoft.Extensions.DependencyInjection to the EPiServer.DependencyInjection namespace.
Newtonsoft.Json was replaced by System.Text.Json (add Newtonsoft explicitly if you still need it), and the Castle.Windsor dependency was removed. Serialization constructors are gone, some argument validation now throws ArgumentException instead of ArgumentNullException, and public API spellings were fixed (Decendents becomes Descendants).
Features were removed outright: Dynamic Properties, content mirroring, and the legacy plugin system, along with many previously obsolete APIs. If your site leans on any of them, that is not an upgrade task, it is a redesign task.
SiteDefinition is superseded by the "Application" concept, with IApplicationResolver and IApplicationRepository replacing the old site services, a direct hit on any multi site code.
Optimizely Search & Navigation (formerly Optimizely Find) is not supported in CMS 13. Search must be reimplemented on Optimizely Graph or a third party provider; a.NET SDK aligned with the Find API exists to ease the migration. (Optimizely states no formal end of life date for the product itself, so this is a CMS 13 constraint, not a claim that it is dead everywhere.)

Two more platform realities belong here. Brand and namespace drift is partial: module URL segments now use Optimizely rather than EPiServer, and DAM packages were renamespaced, but core NuGet packages and namespaces remain, so do not plan a global find and replace. And deployment model constrains capability: CMS 13 is a PaaS product available in Optimizely DXP and on premises, while Opti ID and Opal are SaaS/DXP only; separately, Optimizely CMS (SaaS) is a distinct, versionless, fully managed, headless/API first product sharing the same content modelling capabilities and UI, and both offer Visual Builder. Optimizely states it "doesn't formally end of life versions" and no CMS 12 EOL date has been announced, so plan the upgrade on runtime lifecycle and feature grounds, not on a deadline nobody has published.

This is rung 9 because it requires everything below it, you cannot judge whether a piece of custom code is off seam until you know what the platform was offering to do for you.

Rung 10, Master Choosing, and Living With the Choice.

Cluster: the decision, the honest tradeoffs, and the years after

Handle: Write the strongest honest case against the CMS you know best, in a form a skeptical principal engineer would sign. Then write the platform decision for a real project, including migration plan and five year cost, and defend it to someone who prefers the other answer.

The final rung is not a feature comparison. It is the ability to make a decision you will still defend in year three.

The coupled versus headless trade, stated honestly. A coupled CMS gives editors integrated preview, in context composition, personalisation and link resolution without you building them, and gives the business one vendor to call. The price is that your rendering, your runtime version and your deployment cadence are bound to the vendor, as rung 9 showed, a major version can force a runtime bump, a search rewrite and the removal of features you depended on. A headless CMS gives you front end freedom, genuine multi channel reuse and independent deployment. The price is that preview, routing, composition, link resolution and every integration seam become permanent code you own and maintain, and the "we'll just use any front end" freedom is only real if you have a team that can exercise it. Neither is the advanced choice; picking the wrong one for your organisation is the only mistake available.

MACH and composable are contested, not consensus, in 2026. The MACH Alliance overhauled its leadership model in 2025, and industry commentary now documents "composable regret," vendor MACH washing, and a recognised "MACH monolith" failure mode in which orchestration overhead reintroduces exactly the coupling the architecture promised to remove. Standalone orchestration layers were largely rejected in favour of platforms that integrate orchestration directly. A 2025 MACH Alliance survey projected 61% of enterprise stacks would be MACH based in 2026, attribute that as vendor consortium self reporting if you cite it at all. The architect's move is to count seams: every additional independently versioned vendor is an integration you own, a failure mode you must handle, and a contract renewal you must survive.

Migration between systems is a content problem before it is a tooling problem. The mapping between old and new content models is the hard part, and it is where the old model's sins come due, every fact buried in rich text must be extracted by hand or by a parser you write. Then: stable identity across the move, URL redirects at scale, media and their metadata, version history (usually sacrificed, which should be a decision rather than a discovery), editorial retraining, and the cutover strategy. Phased migrations carry their own traps: a CMS 12 site and a CMS 13 site cannot share one Optimizely Graph instance, which constrains how you run old and new side by side. Treat migration tooling claims skeptically and verify capabilities against current vendor documentation before you plan around them.

Price the whole life, not the licence. Licence and hosting model; upgrade cadence and who pays for it; runtime lifecycle (a CMS pinned to an out of support.NET is a security problem with a delivery date); the talent pool for the platform in your hiring market; and vendor direction. That last item is doing real work right now: Sitecore retired the XM Cloud brand at Symposium on 4 November 2025 and rebranded the platform SitecoreAI, XM Cloud persists as a component inside a bundle spanning CMS, DAM, Search, Personalize, CDP and Stream, and existing customers were not required to migrate, while Sitecore XP/XM 10.4 has mainstream support to 31 December 2027 and extended support to 31 December 2030, receiving maintenance rather than new feature development, with forward investment going to SitecoreAI. A platform that still works but is no longer where the vendor invests is a slow, entirely predictable cost.

Finally, the skill that actually distinguishes this rung: you can walk a skeptical principal engineer and a skeptical marketing director through the same decision, in each one's language, and hold both rooms. Engineers reject CMS decisions made without them; editors reject architectures that make their daily work worse. A choice only one of those groups endorses is not a decision, it is a future replatform with a longer fuse.


Part 4. High Level Lesson.

Content Management Systems, The Whole Ladder.
How content management systems are built, chosen and lived with, all ten rungs, one file, in order.

This is the entire guide compressed into a single sitting. It follows the same ten rungs as the full ladder, each one building vocabulary and judgment the next rung assumes. The through line to keep in your head throughout: a CMS is the only major system you build where the primary users are not engineers, and the schema is edited daily by people who will never read your code. Everything hard about this field falls out of that one sentence. Rungs 1, 4 cover what the platform gives you. Rungs 5, 8 cover what you must model and own yourself. Rungs 9, 10 cover what it costs you over years.

Part 1, Content, Code, and the Tree.

Tier: Beginner
Lesson handle: content management systems/L01 content code and the tree

Intuition.

Picture a magazine. One team designs the layout grid, the typefaces, the template every "Q&A" column follows, slow work, maybe once a year. Another team writes this month's actual articles and slots them into that grid by Thursday's deadline, fast work, every week. If those jobs were welded together, the magazine would publish four times a year instead of fifty two. A CMS is that same separation, applied to a website: developers ship the container on an engineering cycle measured in sprints, editors fill it on a cycle measured in hours.

What's actually happening.

A CMS pulls "text and media that change often, edited by non engineers" out of the deploy pipeline entirely and gives it its own storage, its own editing interface, and its own release mechanism, a publish button instead of a deploy. That produces two actors on two clocks: developers ship templates, components and integrations through code review and CI; editors ship pages and copy through drafts and a publish click. The two lanes should barely touch, a developer ships a template once, dozens of editors reuse it hundreds of times without asking for anything else.

The first idea to protect is that content is not its presentation. A content item is data; a template is code that renders data. The moment a headline lives inside a Razor view or a React component instead of a content field, you've quietly re welded the two cadences, an editor now needs a developer, a review and a deploy to change a sentence, which is exactly the coupling the CMS existed to remove.

The second idea is the page tree. Nearly every CMS organizes content hierarchically, a root, sections, pages beneath those. That tree is usually doing three unrelated jobs at once: it's the editors' filing cabinet (how humans navigate anything with more than a handful of items), it very often is the URL structure (a page's position in the tree becomes its address), and it's frequently the permission boundary (grant a role access to a branch, everything under it inherits the grant). Those three jobs pulling on one structure is the source of most tree related friction on a real project, moving a page for navigational reasons can silently break inbound links and silently regrant or revoke editing permissions.

The third idea: there are always at least two environments in a logical sense, even inside one deployed application, an authoring surface where drafts and unpublished work are visible, and a delivery surface that serves only published content to the public. Whether that split lives inside one app (coupled) or across two systems talking over an API (headless) is the whole subject of Part 6 and the deciding question of Part 10.

The workflow (copy this).
In any CMS's editing UI, create a page and notice the form's fields are pre defined, not freeform, that's a content type projecting itself, met properly in Part 2.
Notice where the new page lands in the tree, did you choose the position, or was it automatic?
Save as a draft, then try to load its URL anonymously (incognito window). It should not resolve, that gap is the authoring/delivery split, made concrete.
Publish it, reload the same anonymous URL. It should now resolve.
Write a paragraph naming every actor in that loop and what each one owned: who defined the fields, who decided tree position and whether that was a navigation, URL or permissions decision, and what separated "I can see this" from "the public can see this."

Produce the artifact.

A published page plus half a page of prose naming every actor in the create publish view loop, and at least one place where the tree was doing more than one job at once, even hypothetically.

Pitfalls.
Treating a tree move as purely cosmetic, it can silently change URLs and permissions at the same time.
Hardcoding user facing copy into a template "just this once." It always metastasizes because the next developer copies the pattern.
Assuming "looks like a draft in the UI" means "unreachable", verify from an anonymous, unauthenticated vantage point.
Assuming one CMS's tree behavior (tree = URL = permissions) generalizes to every CMS. Some decouple these deliberately; verify, don't assume.

Terms used.
Content management system (CMS), decouples the editorial cadence (publishing content) from the engineering cadence (deploying code).
Content item, a single managed page, article, media asset or other discrete published thing.
Content type, the definition of what fields a kind of content item has.
Template, the code that renders a content item's data.
Page tree, the hierarchy most CMSs use to organize content; frequently doubles as URL structure and permission boundary.
Draft / Publish, an unpublished working version, and the act of promoting a version to be the one served publicly.
Authoring surface / Delivery surface, where editors work with drafts, versus what the public receives.
Coupled / Headless CMS, one application does both authoring and delivery, versus content served over an API to a separate rendering app.

Going deeper.

Full depth./lessons/L01 content code and the tree.md. Full ladder map./ index.md and./concepts.md.

Part 2, Content Types as Code.

Tier: Beginner
Lesson handle: content management systems/L02 content types as code

Intuition.

In most CMS platforms you don't design a database table and a form separately, you write one class, and the platform derives both from it. Think of it like a single blueprint that is simultaneously the architect's drawing, the building inspector's checklist, and the furniture placement guide the tenant follows. Change the blueprint, all three views change together, instantly.

What's actually happening.

In a coupled.NET CMS you define a content type as a class: properties on the class become fields in the editor, and attributes on those properties control the editing experience, display name, help text, grouping, whether it's required, which editor widget appears. Compile and start the site, and the model synchronises: the editor UI is a direct projection of your code. The class is simultaneously the storage schema, the API contract your templates consume, and the interface a non engineer uses daily.

Because it's all three at once, property kind matters more than property name. A plain string, a rich text field, a content reference, a content area, a media reference, a date and a selection list are not interchangeable, each constrains what an editor can put there, and therefore what your renderer can rely on. Choosing rich text where you needed structure is the single most common modelling mistake in this field, and it's unrecoverable without a migration, because you've chosen "anything at all" as your type. This is a small preview of Part 5's whole subject.

Two consequences to internalise now. Adding a property does not backfill it, existing content simply has no value there, so every renderer must tolerate absence. Removing or renaming a property is destructive in a way adding is not, the same expand/contract discipline you'd apply to a relational schema migration applies here, for the same reason: content that already exists doesn't retroactively know about a rename.

The workflow (copy this).
Define a page type as a class with at least five differently typed properties (a string, a rich text field, a reference, a date, a selection list, etc).
Attach a template and render it, confirm the editor UI reflects exactly the properties and attributes you wrote.
Add a sixth property and republish. Look at existing content items: the new field is present but empty, never backfilled.
Write down what would happen if you renamed or deleted one of the original five properties instead.

Produce the artifact.

A rendered page type with five plus typed properties, one added afterward with an explicit note on what existing content shows for it, and a short paragraph on why property kind (not name) is the real design decision.

Pitfalls.
Reaching for rich text as a default "safe" field type, it accepts anything, so it asserts nothing, and no second consumer can ever rely on it.
Assuming adding a property retroactively fills existing content, it never does; every template must tolerate absence.
Renaming or deleting a property without an expand/contract migration plan.
Designing the class around what looks clean in code rather than what an editor can actually use correctly.

Terms used.
Content type (as class), a class whose properties are simultaneously storage schema, template contract and editor UI.
Property kind, the data type of a field (string, rich text, reference, content area, media, date, selection), the load bearing design decision.
Content reference, a typed pointer from one content item to another.
Expand/contract, the safe migration discipline of adding new fields before removing old ones, so nothing breaks mid transition.

Going deeper.

Full depth./lessons/L02 content types as code.md.

Part 3, Blocks, Composition, and the Editing Surface.

Tier: Novice
Lesson handle: content management systems/L03 blocks composition and the editing surface

Intuition.

A fixed page type is like a form with three boxes bolted to the page in a fixed order, hero, then two columns, then a call to action. It works until marketing wants the call to action above the columns, and now a layout change requires a code change. Composition turns those bolted boxes into building blocks an editor can pick up and rearrange, like LEGO bricks instead of a poured concrete slab.

What's actually happening.

A block is a reusable content unit with its own type, its own properties and its own lifecycle. A content area is a property that holds an ordered list of blocks. Once a page type says "a hero, then whatever the editor assembles," layout becomes editorial rather than engineering work, this is the moment a CMS build stops being a website with a database and starts being a component system with a governance model.

The real judgment call at this rung is shared versus local. A block dropped into a content area can be a reference to one shared instance, edit it once, it changes everywhere, exactly right for a global promo banner and exactly wrong for page specific copy, or an instance owned by that page, right for one off content and wrong when the same offer needs updating across forty pages. Every CMS answers this slightly differently, and every real project generates support tickets from editors who didn't know which one they'd created. Making the distinction visible in the editing UI, not just correct under the hood, is a genuine design task.

The editing surface itself is now architecture, not an afterthought. What a block looks like inside the editor, not just on the live page, is a deliverable. A block that renders beautifully live but collapses into an unclickable sliver inside the visual builder is a broken block, full stop, editors can't assemble what they can't see or click.

The workflow (copy this).
Take three near identical page types (say, three landing page variants that differ mostly in section order).
Refactor them into one page type plus three composable blocks that can be assembled in any order inside a content area.
For each block, write down: shared or local, and what breaks if you chose wrong (a global banner edited per page drifts across pages; a page specific block made shared leaks one page's copy onto another).

Produce the artifact.

One page type plus a set of composable blocks replacing the three originals, with a shared vs local decision and failure mode documented for each block.

Pitfalls.
Making everything shared "to be safe", page specific copy edited through a shared instance leaks onto every other page using it.
Making everything local "to be safe", a global promo now has to be updated by hand across every page that uses it, and drifts.
Treating the visual builder rendering of a block as an afterthought, a block that's unusable inside the editor is broken even if it renders perfectly live.
Over decomposing into blocks so granular that assembling a normal page takes twenty drag operations instead of five.

Terms used.
Block, a reusable content unit with its own type, properties and lifecycle, placeable inside a content area.
Content area, a property holding an ordered, editor assembled list of blocks.
Shared instance, one block edited once, reflected everywhere it's referenced.
Local instance, a block owned by one page, edited independently of any other usage.
Visual/editing surface, the in editor rendering of blocks and pages an editor assembles content against; part of the deliverable, not just the live template.

Going deeper.

Full depth./lessons/L03 blocks composition and the editing surface.md.

Part 4, The Content Lifecycle.

Tier: Novice
Lesson handle: content management systems/L04 the content lifecycle

Intuition.

Content is never simply "there." It's more like a manuscript moving through a publishing house, drafted, revised, sent to an editor, approved, scheduled for a release date, printed, and eventually pulled from shelves, and at any instant several drafts of the same manuscript can coexist. "Publish" isn't a save; it's the moment one specific version gets promoted to be the one the public receives.

What's actually happening.

Three things follow directly from that diagram. Preview is a security boundary, not a feature. An editor must see unpublished content rendered exactly as it will appear live, but the public delivery path must never be able to fetch it. In a coupled CMS this is mostly handled for you, the same application renders both, switching on the authenticated editor's context. In a decoupled front end you must build it yourself: an authenticated draft fetching path, a preview mode session, and a rendering path byte identical to production except for which version it fetched. "Preview looks different from production" is one of the most expensive bugs in this field, because editors stop trusting the system and start publishing to check, which defeats the entire point of having a draft state.

Workflow is a cost, not a virtue. Every approval gate is a place content stops moving. Approval chains are sometimes legally required and sometimes purely political; knowing which is which matters, because a three stage approval process applied to a typo fix converts your hours cadence back into a days cadence, quietly undoing the whole reason a CMS exists.

Scheduling collides with caching. A page scheduled to go live at 9am will not actually appear at 9am if a cached copy of the old version has a longer TTL and nothing invalidates it. That's Part 8's problem, but it's worth seeing the seam here: the lifecycle only means something if the delivery path honours it end to end.

The workflow (copy this).
Draw the full state machine for one content item in a real CMS you have access to, including scheduling and approval states.
Pick one non trivial page and make its preview provably identical to its live rendering, same markup, same data, differing only in which version (draft vs published) was fetched.
Note, in writing, where scheduling and caching could collide for that page.

Produce the artifact.

A state diagram for a real content item's lifecycle, plus a page whose preview and delivery renderings you've proven byte identical apart from version.

Pitfalls.
Treating "preview" as a nice to have UI feature instead of a security boundary, a leaky preview path exposes unpublished content to the public.
Letting preview and delivery diverge in rendering logic, editors lose trust in preview and start publishing to verify, defeating the draft state.
Stacking approval gates onto every content type uniformly regardless of whether the gate is legally required or just political comfort.
Forgetting that a scheduled publish is only honest if the cache layer invalidates on the same clock.

Terms used.
Draft, an unpublished, editable version of a content item.
Version, one snapshot of a content item's state; multiple can exist simultaneously.
Publish, promoting one version to be the one the delivery path serves.
Preview, an authenticated rendering path showing unpublished content, which must be provably unreachable by the public.
Scheduling, publishing a version at a future timestamp rather than immediately.
Expiry, automatic unpublishing of a version after a set date.

Going deeper.

Full depth./lessons/L04 the content lifecycle.md.

Part 5, Content Modelling as Data Modelling.

Tier: Intermediate
Lesson handle: content management systems/L05 content modelling as data modelling

Intuition.

Imagine describing a car by writing one long paragraph of prose ("it's red, has a V6, seats five.") versus filling out a structured spec sheet with a make, model, engine size and seat count as separate fields. The paragraph reads fine to a human, but nothing else can use it, no comparison tool, no search filter, no second application. The spec sheet is boring to write and is exactly what makes the data reusable. Content modelling is the discipline of resisting the paragraph.

What's actually happening.

Content modelling is a data modelling problem wearing CMS clothes, general data modelling discipline (entities, cardinality, reference vs embed, normalisation) lives outside this guide's scope. What's specific to content modelling is the objective function: a transactional schema optimises for integrity under concurrent writes; a content model optimises for editorial reuse and multi channel consumption, with weaker consistency requirements and much stronger usability requirements.

The signature failure is the page shaped model: a content type per marketing layout, a dozen types that differ by two fields, and structured facts, price, date, speaker name, product spec, buried inside a rich text blob because a designer's comp showed them as prose. Rich text is the "anything goes" field of content modelling: it accepts everything, so it asserts nothing, and no second consumer can ever use it. The moment an app, an email system or a partner feed asks for that content, the model's dishonesty surfaces immediately and expensively.

The corrective is to model things, a Product, an Event, a Person, an Article, and treat layouts as renderings of those things. One entity then feeds many pages, many channels, many components.

Two decisions carry disproportionate weight. Reference versus embed, a referenced Author is edited once and reused; an embedded author name is duplicated into every article and drifts, except here the cost of a reference is editorial friction (another screen to navigate) and the cost of embedding is a content audit nobody will ever actually run. Field ergonomics are correctness, a field editors consistently misuse is a field modelled wrong, no matter how defensible it looks in the type definition. You cannot fix a bad model with training, because editors turn over and the model doesn't.

The workflow (copy this).
Pick one entity currently modelled as a page type, a Product, an Event, a Speaker.
Remodel it as a thing: a type describing the entity, with structured fields, renderable by multiple layouts and consumable by a second channel (an app, a feed, an email).
List every fact you pulled out of a rich text field to make it a real field.

Produce the artifact.

A remodelled entity type with structured fields, at least two independent renderings of it, and a list of every fact extracted from rich text.

Pitfalls.
Modelling by layout ("HomepageHero type," "LandingPageV2 type") instead of by entity, you get a dozen near duplicate types instead of one honest model.
Burying structured facts (price, date, spec) inside rich text because that's how the design comp showed them.
Embedding data that should be referenced, producing drift the moment the source fact changes.
Designing fields for what looks clean in the schema rather than what editors will actually fill in correctly.

Terms used.
Page shaped model, the failure mode of modelling content types after layouts instead of after real world entities.
Reference, a pointer to another content item, edited once and reused everywhere it's linked.
Embed, a copy of data duplicated into the referencing item, which can drift from its source.
Field ergonomics, how easy and unambiguous a field is for an editor to fill in correctly; treated as a correctness property, not a UX nicety.

Going deeper.

Full depth./lessons/L05 content modelling as data modelling.md. Underlying discipline./data modeling/ index.md.

Part 6, Headless and the Delivery Contract.

Tier: Intermediate
Lesson handle: content management systems/L06 headless and the delivery contract

Intuition.

A coupled CMS is a full service restaurant: order at the table, the kitchen cooks it, a server brings the plate, one integrated experience. A headless CMS is a butcher counter: you get expertly prepared raw ingredients over the glass, but you're doing the actual cooking, plating and serving yourself, in your own kitchen, however you like. Neither is wrong, it depends on whether you want a full service meal or full control of the kitchen.

What's actually happening.

A coupled CMS renders. The editing application and the delivery application are the same application: it holds the content, resolves the route, picks the template, and returns HTML, which is why preview, in page editing, personalisation and link resolution all come free. A headless CMS stores and serves content over an API and renders nothing; your front end owns everything downstream of the fetch.

Every major system in this space is best known by its defining idea rather than its feature list. Sanity style platforms centre on a structured document store queried with a purpose built query language, with an extensible open source studio as the editor. Strapi style platforms went through a real breaking migration in recent major versions, the addressing scheme for records changed shape, and old identifiers don't automatically convert into new ones; that conversion has to be done deliberately, not assumed automatic. Payload style platforms are code native: you declare the content model in application code and the platform generates the admin panel and APIs from it, running inside your own application as a single deployable unit. Contentful style SaaS platforms are the API first reference point, with locale based publishing as a defining capability. Umbraco represents the.NET open source option, still following the coupled model but exposing a delivery API alongside it.

Crucially, coupled systems also expose delivery APIs, so "headless" is a spectrum, not a binary, a coupled CMS can add a GraphQL or REST delivery layer on top of its rendering, and a headless CMS can be paired with a front end so tightly integrated it feels coupled again. What actually distinguishes the two is not which product you bought, but who owns rendering.

The honest summary of this rung: headless gives you front end freedom, multi channel reuse and independent deployment. It hands back routing, layout composition, preview, link resolution, error and empty states, and every integration seam, permanently, as your code. That's not an argument against it. It's the bill, and Part 10 is where you decide whether it's worth paying.

The workflow (copy this).
Model the same small content model, one entity, one block, one locale, in a coupled CMS and in a headless one.
Build a minimal front end for each.
List every capability you had to write yourself on the headless side that came free on the coupled side (routing, preview, link resolution, error states).

Produce the artifact.

Two working minimal front ends for the same content model, one coupled, one headless, with an explicit list of capabilities you had to build by hand on the headless side.

Pitfalls.
Treating "headless" as strictly superior because it sounds more modern, it trades built in capability for permanent ownership of that capability.
Underestimating preview: on headless, an authenticated draft fetching path and byte identical rendering has to be built, not assumed.
Assuming coupled systems can't have a decoupled front end, many expose delivery APIs precisely so they can.
Comparing vendors by feature checklist instead of by which side owns rendering, which is the decision that actually matters.

Terms used.
Coupled CMS, one application owns both authoring and rendering; preview, editing and personalisation come built in.
Headless CMS, content is stored and served over an API; the consuming application owns all rendering.
Delivery contract, the shape of the API (and its guarantees) your front end relies on to fetch content.
Link resolution, turning a content reference into a real, working URL, trivial in a coupled system, your responsibility in a headless one.

Going deeper.

Full depth./lessons/L06 headless and the delivery contract.md.

Part 7, Localisation, Media, and the Assets Nobody Budgets For.

Tier: Advanced
Lesson handle: content management systems/L07 localisation media and assets

Intuition.

Localisation and media are the plumbing and electrical of a CMS project, invisible when they work, catastrophically expensive to retrofit once the walls are up. Nobody budgets extra time for pipes; everyone budgets extra time for the kitchen island. The kitchen island ships on time and the pipes leak in production.

What's actually happening.

Localisation is two problems, not one. The first is translating content: a content item has language variants, and you must decide whether variants share one tree (one node, many language versions, keeps structure consistent, makes "what's missing in German?" answerable) or whether each locale gets its own tree (markets can diverge independently, which is sometimes a requirement and sometimes chaos). The second problem is localising the site: URLs, formats, right to left layout, market specific navigation, legal text, and whether locales publish independently rather than all at once.

Fallback semantics differ per vendor and must be verified, never assumed. When the German variant is absent, does the system serve English, serve nothing, 404, or serve a partially fallen back item where some fields are German and some are English? That last case is the one that ships an embarrassingly mixed language page in production, and it's the one to ask about explicitly before launch, not discover after.

Media is a data modelling problem that people treat as a file storage problem. An asset is not a JPEG; it's a binary plus metadata (alt text, caption, credit, rights expiry, focal point, tags) plus a set of derivatives (crops, sizes, formats) plus a rights and approval story. Ask, for any real project: where does the binary live, who generates derivatives and when, are derivatives cached and by whom, who owns alt text, and what happens when a licence expires on an image that's live across forty pages. A media folder answers none of those questions; a proper digital asset management layer exists specifically to answer them, and earns its cost exactly when asset volume, rights exposure, or the number of consuming channels is high enough that the metadata matters more than the file itself.

The workflow (copy this).
Add a real second locale to an existing content model before launch, not after.
Document fallback behaviour explicitly: what happens when a variant is missing for a given locale.
Add a real asset workflow: who uploads, who tags rights and alt text, where derivatives are generated and cached.

Produce the artifact.

A model with a working second locale and documented fallback rule, plus a documented asset workflow naming who owns each step from upload to rights expiry.

Pitfalls.
Deferring localisation until "after launch", retrofitting a locale agnostic model is far more expensive than designing it in from the start.
Assuming a sensible default fallback (like "falls back to English") without verifying it against the actual platform behaviour.
Treating an image upload field as the entire media story, alt text, rights and derivatives are the real work, and the file is the easy part.
Letting a licence expire on a live asset with no process to catch it, because "who owns alt text and rights" was never assigned to anyone.

Terms used.
Locale variant, a translated version of a content item for a specific language/region.
Shared tree vs separate tree, one hierarchy with per locale content versions, versus an independent hierarchy per locale.
Fallback, what's served when a requested locale's content is missing; behaviour varies by vendor and must be verified.
Digital asset management (DAM), a system that tracks an asset's binary, metadata, derivatives and rights as one managed record, not just a file.
Derivative, a generated variant of a media asset (a crop, resize or format conversion) produced from a source binary.

Going deeper.

Full depth./lessons/L07 localisation media and assets.md. Underlying disciplines./i18n l10n/ index.md and./file uploads and media/ index.md.

Part 8, Delivery, Caching, and Invalidation.

Tier: Advanced
Lesson handle: content management systems/L08 delivery caching and invalidation

Intuition.

Publishing without reliable cache invalidation is like updating a store's price tags in the back office and assuming the shelf tags update themselves. The customer at the shelf sees yesterday's price no matter how confidently the back office believes today's price is live. Every cache layer between the editor's click and the visitor's screen is another shelf tag that has to be walked over to and physically changed.

What's actually happening.

CMS traffic is overwhelmingly read heavy and highly cacheable, which is why CMS backed sites are usually fast, right up until an editor publishes and nothing visibly changes. The mechanics of caching itself live outside this guide; what belongs here is the invalidation chain a publish must traverse, and the fact that it's a chain, so it's only as reliable as its weakest link.

Three ideas do the actual work at this rung. Cache keys must match real variance. A page varies by URL, but also by locale, device class, authentication state and personalisation segment. Every dimension you fail to include in the key serves the wrong person the wrong page; every dimension you add multiplies the cache population and dilutes the hit rate. Getting this wrong in the permissive direction, serving one user's personalised cache entry to another user, is a privacy incident, not a performance bug.

Dependency aware invalidation is the hard part. Publishing a shared block should invalidate every page that composes it. Publishing an author should invalidate every article that references them. Naive per URL purging can't express either relationship; you need a dependency graph, a tagging mechanism, or a short TTL that hides the problem at the cost of extra origin load. Vendor purge and tagging capabilities vary, verify against current documentation for the specific platform rather than assuming a capability exists.

Personalisation and experimentation are anti cache by construction. A page whose content depends on the viewer can't be a single cached artefact. There are three broad placements for that variance: cache the full page and hydrate the personalised region client side (best hit rate, worst first paint fidelity); compute variants at the edge keyed on segment (good fidelity, cache population multiplied by segment count); or bypass the cache entirely for personalised routes (perfect fidelity, full origin load). Choosing where the variance lives is the real architecture decision, not which personalisation product you buy.

The workflow (copy this).
Trace one publish end to end through a real system.
Write down every cache layer between the editor's click and the byte a user receives.
For each layer, note what invalidates it, who or what triggers that, and what happens if the trigger silently fails.

Produce the artifact.

A written trace of one publish's full invalidation chain, naming every layer, its trigger, and its silent failure mode.

Pitfalls.
Leaving authentication state or personalisation segment out of the cache key, serves the wrong content to the wrong person.
Relying on per URL purging alone when a shared block or referenced entity changed, every dependent page stays stale.
Assuming a vendor supports tag based invalidation without confirming it against current documentation.
Caching a fully personalised page as one artefact, it will only ever be correct for the one viewer who happened to populate it.

Terms used.
Cache key variance, every dimension (URL, locale, device, auth state, segment) that must distinguish one cached entry from another.
Invalidation chain, the sequence of systems that must each successfully evict or purge a stale entry after a publish.
Dependency aware invalidation, purging every page that depends on a changed shared entity, not just the entity's own URL.
Edge computation, generating a personalised variant at the CDN edge, keyed on segment, rather than at origin or client.

Going deeper.

Full depth./lessons/L08 delivery caching and invalidation.md. Underlying discipline./caching/ index.md.

Part 9, Extending the Platform Without Fighting It.

Tier: Expert
Lesson handle: content management systems/L09 extending without fighting the platform

Intuition.

Every platform has doors and every platform has walls you can climb over anyway. A door is designed to be used, it has a frame, a hinge, a handle, and the builder maintains it. Climbing the wall gets you to the same room today, but the builder owes you nothing when they repaint that wall next year and your handhold disappears. Knowing which is which, before you commit to a path, is the entire skill.

What's actually happening.

Every CMS ships a set of seams, intended extension points, and a much larger surface you can technically reach but were never meant to depend on. A senior developer's real skill on a platform is knowing the difference, because it's the entire difference between a routine upgrade and a rewrite.

On a coupled.NET CMS the seams are recognisable: service registration at startup, content events (publishing, published, moved, deleted) for driving side effects, scheduled jobs for recurring work, custom property types and editor UI, custom routing and URL segment handling, and search integration. Content events deserve a specific warning: a publishing handler runs inside the publish transaction and can cancel or mutate it, while a published handler runs after and cannot, putting slow I/O in the former is how you make editors sit and wait, and how you make them start hating the CMS.

Then comes the upgrade treadmill, and this is where off seam code sends its invoice. A major version bump on a mature coupled CMS routinely demands: a runtime version bump across every project and every CI pipeline; restructured packaging that changes which assemblies exist and what you must reference explicitly; extension methods and namespaces that moved; a serialization library swap; features removed outright (if your site leans on a removed feature, that's not an upgrade task, it's a redesign task); core concepts renamed or replaced (a site identity concept superseded by a different abstraction, hitting every piece of multi site code); and a first party search product dropped from support, forcing a reimplementation on whatever replaces it.

None of that is unique to any one vendor, it's the generic shape every mature platform's major version takes, and the cost is always proportional to how much off seam code you accumulated in the years since the last major version. Off seam code that worked flawlessly for years can become a full redesign task overnight, purely because it depended on surface the platform never promised to keep.

The workflow (copy this).
Inventory every extension point in a real CMS codebase you have access to.
Classify each one as supported seam (documented extension point) or off seam (reachable but undocumented, or relying on internal behaviour).
Cost a hypothetical major version upgrade using that inventory: seams are cheap to carry forward, off seam code is a redesign line item.

Produce the artifact.

A classified inventory of every extension point in a real codebase, plus a rough cost estimate for a major upgrade broken into "seam, low cost" versus "off seam, redesign required."

Pitfalls.
Putting slow I/O (external API calls, heavy computation) into a pre publish handler that can cancel the transaction, editors experience this as the CMS hanging.
Reaching for an undocumented internal API because it's convenient today, without flagging it as off seam debt anywhere.
Assuming a platform's major version changes are purely additive, treat every major bump as a potential breaking change audit, not a routine.
Leaning on a first party feature (search, a legacy plugin system) without a contingency plan for it being deprecated or removed.

Terms used.
Seam, a documented, supported extension point the platform maintains compatibility for across versions.
Off seam, code that reaches platform internals or undocumented behaviour never promised to remain stable.
Content event, a hook fired around a lifecycle transition (publishing, published, moved, deleted) that custom code can subscribe to.
Breaking change set, the full list of incompatibilities a major version introduces, which off seam code is disproportionately exposed to.

Going deeper.

Full depth./lessons/L09 extending without fighting the platform.md.

Part 10, Choosing, and Living With the Choice.

Tier: Master
Lesson handle: content management systems/L10 choosing and living with the choice

Intuition.

Choosing a CMS is like choosing to rent a furnished apartment versus buying a house and fitting it out yourself. The furnished apartment gets you living comfortably fast, with someone else on the hook for the boiler, but you're bound to their lease terms and their choice of furniture forever. Buying gets you exactly the kitchen you want, and you're now the one who fixes the boiler at 2am, for the rest of your time in that house. Neither is the sophisticated choice. Picking the wrong one for how you actually live is the only mistake available.

What's actually happening.

The coupled versus headless trade, stated honestly. A coupled CMS gives editors integrated preview, in context composition, personalisation and link resolution without you building them, and gives the business one vendor to call. The price is that your rendering, runtime version and deployment cadence are bound to the vendor, as Part 9 showed, a major version can force a runtime bump, a search rewrite and the loss of features you depended on. A headless CMS gives you front end freedom, genuine multi channel reuse and independent deployment. The price is that preview, routing, composition, link resolution and every integration seam become permanent code you own and maintain, and the "we'll just use any front end" freedom is only real if you have a team that can actually exercise it. Neither is the advanced choice; picking the wrong one for your organisation is the only mistake available.

Composable architectures are a contested position, not an industry consensus. Best of breed, independently versioned vendor stacks promise flexibility, but industry experience has also documented a recognised failure mode where the orchestration overhead of stitching many vendors together reintroduces exactly the coupling the architecture promised to remove. The architect's real move is to count seams: every additional independently versioned vendor is an integration you own, a failure mode you must handle, and a contract renewal you must survive. More vendors is not automatically more flexibility; past a point it's more fragility with better marketing.

Migration between systems is a content problem before it's a tooling problem. The mapping between an old content model and a new one is the hard part, and it's where the old model's sins come due, every fact buried in rich text has to be extracted by hand or by a parser you write specifically for that purpose. Then: stable identity across the move, URL redirects at scale, media and their metadata, version history (usually sacrificed, which should be a deliberate decision rather than a surprise discovery), editorial retraining, and the cutover strategy itself. Treat any migration tooling claim skeptically and verify actual capabilities against current vendor documentation before planning a timeline around it.

Price the whole life, not the licence. Licence and hosting cost; upgrade cadence and who pays the engineering time for it; runtime lifecycle (a CMS pinned to an out of support runtime is a security problem with a delivery date); the talent pool for the platform in your actual hiring market; and vendor direction, a platform that still technically works but is no longer where the vendor invests its own engineering is a slow, entirely predictable cost, even when nothing breaks this quarter.

The skill that actually distinguishes this rung: you can walk a skeptical principal engineer and a skeptical marketing director through the same decision, in each one's own language, and hold both rooms. Engineers reject CMS decisions made without them; editors reject architectures that make their daily work worse. A choice only one of those groups endorses is not a decision, it's a future replatform with a longer fuse.

The workflow (copy this).
Write the strongest honest case against the CMS you know best, in a form a skeptical principal engineer would sign off on.
Write the platform decision for a real project, including a migration plan and an honest five year cost estimate.
Defend that decision to someone who genuinely prefers the other answer, in language that would land with a non technical stakeholder too.

Produce the artifact.

A written case against your default CMS choice, a full platform decision with migration plan and five year cost, and a defense of it that would satisfy both a skeptical engineer and a skeptical editor.

Pitfalls.
Treating MACH or composable architecture as automatically superior, count the seams before crediting the flexibility.
Pricing a platform decision by licence cost alone, ignoring upgrade labour, runtime lifecycle risk and talent pool availability.
Planning a migration around a vendor's tooling claims without verifying them against current documentation.
Making a platform decision that only satisfies engineers, or only satisfies editors, a decision only one side endorses is a future replatform.

Terms used.
Coupled vs headless trade, the tradeoff between built in editorial capability and permanent front end ownership.
MACH / composable, an architectural stance favoring many independently versioned, best of breed vendors over one integrated platform; contested rather than consensus.
Orchestration overhead, the integration cost of stitching many independent vendors together, which can reintroduce the coupling a composable stack was meant to remove.
Total cost of ownership, licence plus hosting plus upgrade labour plus runtime lifecycle risk plus talent pool cost, priced over years rather than at signing.

Going deeper.

Full depth./lessons/L10 choosing and living with the choice.md. Rate yourself against the whole ladder./rubric.md. Full vocabulary./dictionary.md.


Part 5. Content Code And The Tree.

Content, Code, and the Tree.
What a CMS is for, who it serves, and the page tree as filing cabinet, URL structure and permission boundary all at once.

Tier: Beginner
Lesson handle: content management systems/L01 content code and the tree

Intuition.

Picture a magazine. Two very different kinds of work go into every issue. Someone designs the layout grid, the typefaces, the way a feature article wraps around its photos, the template that every "Q&A" column will follow from now on. That work happens on a slow cycle, a redesign might happen once a year. And someone else writes this month's actual articles, picks this month's actual photos, and slots them into that grid by Thursday's deadline. That work happens every week, sometimes every day.

If those two jobs were welded together, if writing an article meant redesigning the page it sits on, the magazine would publish four times a year instead of fifty two. It doesn't, because the layout system and the content are separate things that snap together. The designer builds a container once. The writer fills a fresh one every week without touching the container at all.

A CMS exists to be that separation, for a website instead of a magazine. Developers build templates, components and behavior, the container, on an engineering cycle measured in sprints. Editors write copy, upload images and assemble pages, the content, on a cycle measured in hours. A CMS is the machine that lets both of those happen without either team waiting on the other. That's the entire value proposition. Every argument you'll have later in your career about headless versus coupled, about content modelling, about caching strategy, is really a downstream argument about how well a given system protects that separation.

The second piece of intuition is about filing. Imagine you've just been handed a filing cabinet and told to organize every document your company will ever produce. You'd probably build folders and subfolders, a hierarchy. "Products" contains "Shoes" contains "Running Shoes." That hierarchy does more than help you find things later. If your company mails physical addresses that mirror the folder path (like a library call number), the hierarchy is your addressing scheme. And if only the Shoes team is allowed to open the Shoes folder, the hierarchy is your access control. One filing cabinet, three unrelated jobs, because the folder structure was the closest thing at hand for all three. That's exactly the situation a CMS's page tree is in, and noticing that it's secretly doing three unrelated jobs at once is the single most useful insight in this entire rung.

What's actually happening.

Two teams, two cadences, one seam.

Before there was a CMS, there was a codebase. If your homepage's headline text lived inside an HTML file, or inside a component's source code, changing that headline meant: someone edits a file, someone reviews the change, a build runs, a deploy happens, the new version goes live. That's a completely reasonable process for a bug fix. It is a completely unreasonable process for "swap out this week's promotional banner."

A CMS's whole job is to pull that piece of the problem, "text and media that change often, edited by people who aren't writing code", out of the deploy pipeline entirely, and give it its own storage, its own editing interface, and its own much faster release mechanism: a publish button instead of a deploy.

That gives you (at minimum) two kinds of actor in the system, each shipping something different, on a different clock:
Developers ship templates, components, business logic and integrations. Their release unit is a deployment. Their change lives in source control, gets reviewed as a diff, and reaches production through a build pipeline.
Editors ship content, pages, copy, images, structured entries. Their release unit is a publish. Their change lives in the content store, and reaches production the moment someone with permission clicks the button.

Notice the shape of that diagram: the two lanes barely touch. A developer ships a template once; from then on, dozens of editors reuse it hundreds of times without ever asking a developer for anything. That's the payoff. The moment those two lanes start touching more often than "developer publishes a template, editor reuses it," something has gone wrong, usually because content has crept into code, which is the next idea.

Content is not its presentation.

Here's a trap that every beginner (and plenty of experienced engineers) falls into: it is technically possible to hardcode a headline directly into a template, write the string right there in the component. It'll work. It'll even look identical to the CMS driven version on day one.

It is also a quiet betrayal of the entire reason you brought a CMS into the project. The moment that headline lives in a source file, changing it again requires a code change, a review, a build, a deploy, exactly the slow path a CMS exists to avoid. You've re welded the two cadences back together, one string at a time, and you often won't notice you've done it until an editor asks "why can't I just change this myself?" and the honest answer is "because a developer typed it into a template instead of putting it in the content store."

The rule to internalize: a content item is data. A template is code that renders data. They are stored differently, owned by different people, and change at different speeds, and that difference has to be preserved all the way down. A field editors can genuinely edit belongs in the content model. A decision about how that field gets laid out, styled and composed with other fields belongs in the template. When you catch yourself typing user facing words directly into a, a React component, or any other template file, that's the smell, stop and ask whether that string should have been a content property instead.

This matters because it's the test you'll apply for the rest of this guide. Rung 2 formalizes how content gets modelled as typed properties. Rung 5 formalizes what happens when you get the boundary wrong, content that's technically stored in the CMS but modelled so loosely (dumped into one giant rich text field) that it might as well be hardcoded, because no second consumer can use it. Both of those problems are variations on this same rung 1 idea: keep the line between data and presentation real, or the CMS stops earning its keep.

The page tree, doing three jobs at once.

Nearly every traditional CMS organizes content as a tree: a root node, sections beneath it, pages beneath those, sometimes media and reusable blocks living in trees of their own. Before asking whether that's a good idea, it's worth being honest about why it's there, because the tree is quietly wearing three different hats, and most of the friction editors and developers feel around it comes from those three hats not fitting the same head.

Hat one: the editors' filing cabinet. A tree is how humans navigate anything with more than a handful of items, nobody wants a flat list of four thousand pages in one screen. "Products becomes Footwear becomes Running Shoes becomes Trail Runners" is a mental map an editor can hold in their head and use to find things, move things, and reason about what belongs near what.

Hat two: the URL structure. In a lot of CMS setups, a page's position in the tree directly determines its address, the page living under Products becomes Footwear becomes Running Shoes ends up served at a path that mirrors that route. Convenient, because you get free, predictable, human readable URLs with zero extra configuration. Also dangerous, because now a purely organizational decision (should Trail Runners live under Running Shoes, or be its own top level section?) has SEO and broken link consequences the moment someone reorganizes.

Hat three: the permission boundary. Access control is very often applied at the tree level too, "the Marketing team can edit anything under /Products, the Legal team can edit anything under /Compliance." That's administratively convenient: grant a permission once on a folder, and everything under it inherits the rule, the same way file system permissions cascade down a directory tree.

Once you see the tree as three jobs stacked on one structure, a lot of otherwise confusing project friction resolves instantly. Marketing wants Trail Runners to live under a flashy new top level "Adventure" section for navigation reasons, but moving it there would also change its URL (breaking every inbound link and every search engine ranking it earned) and might also change who's allowed to edit it (because permissions were granted on the old branch, not the new one). Three legitimate, independent goals, good navigation, stable URLs, sane permissions, are all pulling on the same lever, and the lever can only be in one position at a time. That's not a bug in any particular CMS; it's an inherent tension in using one hierarchy to answer three different questions. Recognizing that these are three separable concerns wearing one costume, rather than treating tree reorganization as a purely cosmetic, low stakes move, is the rung 1 insight that keeps paying off; rung 5 revisits it once you're modelling data properly instead of just pages.

Two environments, in the logical sense.

The last idea at this rung is easy to miss because in a lot of small CMS setups it's invisible: there are always at least two environments, in a logical sense, even when there's only one deployed application.

One is the authoring surface, where an editor logs in, sees drafts, sees unpublished work, sees content that isn't ready for the public yet. The other is the delivery surface, what an anonymous visitor gets when they type your URL into a browser, which must never include anything unpublished. Even a CMS that runs as a single deployed web application, with editors and visitors hitting the exact same server, is still logically drawing that line every request, checking "is this the editor, authenticated, allowed to see drafts? Or is this the public, who may only ever see what's published?"

Whether that logical split stays inside one application (what later rungs call coupled) or gets pulled apart into two separate systems talking over an API (headless) is a real architectural decision, and it's the entire subject of rung 6 and the deciding question of rung 10. At this rung, the only thing to internalize is that the split exists regardless of which way you build it, every CMS, on some level, is answering "who is asking, and how much of the content store are they allowed to see", and that question doesn't go away just because you haven't drawn a second box on the architecture diagram yet.

The workflow (copy this).

This is the loop you're about to run by hand, and it's worth walking through once in prose before you touch a keyboard, because each step maps onto one of the ideas above.
Open the editing UI of any CMS you have access to (or spin up a free trial/local instance of one, this rung doesn't require a specific vendor). Find wherever it lets you create a new page or content item.
Create a page. Notice what you're offered: a form with fields (title, maybe a body, maybe an image slot). That form is a rendering of a content type, you're about to meet that idea properly at rung 2, but for now just notice that the fields are pre defined, not freeform.
Look at where the page landed. Most editing UIs show you a tree or a hierarchical list. Find your new page in it. Ask: did you get to choose its position, or was it placed automatically under wherever you were standing when you clicked "new"?
Save it as a draft, without publishing. If the CMS gives you a preview option, use it. Notice: you (the logged in editor) can see it. Now, in a private/incognito browser window, try to load the same URL as an anonymous visitor. It should not be there. That gap is the authoring/delivery split from the section above, made concrete.
Publish it. Then load that same incognito URL again. It should now resolve.
View it live, and specifically look at its URL. Does the path mirror the tree position you noticed in step 3? Many systems will say yes.
Now write half a page, a handful of paragraphs is plenty, naming every actor you just watched operate in that loop, and what each one owned:
Who defined the fields on the form you filled in, and when (before you ever opened the editor, presumably a developer, on the engineering cadence)?
Who decided where your page belongs in the tree, and was that a navigation decision, a URL decision, a permissions decision, or (be honest) all three tangled together?
What separated "I can see this" from "the public can see this," and where in the system do you think that check actually happens?
If you had changed the template instead of the content, say, wanted the headline to render in a different font, would that have been possible from inside the editing UI at all? If not, why not, and what does that tell you about which cadence owns that decision?

Produce the artifact.

The deliverable for this rung is exactly what step 7 above asked for: a published page, and half a page of prose naming every actor in the create publish view loop and what each one owns.

A strong artifact does two things a weak one won't. First, it names actors precisely, not "the CMS did it," but "the delivery path's route resolver mapped the tree position to a URL" or "the authoring surface's session check gated draft visibility." Vague actor names usually mean you watched the behavior but didn't yet form a mental model of why it happened. Second, it explicitly calls out at least one place where the tree was doing more than one job, even if in your particular test CMS the tension didn't visibly bite, you should be able to say "if I moved this page, it would also have changed its URL, and possibly its permissions, and here's why."

If you can also answer "what would happen to this page if I removed the CMS and hardcoded it into a template instead", even hypothetically, you've internalized the core argument of this whole rung, and you're ready for rung 2, where the content type itself (not just the tree position) becomes the thing you design.

Pitfalls.

Treating the tree as "just navigation." The most common beginner mistake is assuming a tree reorganization is a cosmetic, editorial only decision, "let's just move this page, it'll look nicer in the menu." In many systems that move silently changes the URL (breaking bookmarks, inbound links and search rankings) and can change who is allowed to edit the page (if permissions were granted per branch). Always ask, before moving anything in a real project: does this tree also define URLs here? Does it also define permissions here? The answer varies by system and even by configuration within a system, never assume.

Putting user facing copy into a template "just this once." It always starts as a one off, a hardcoded label, a hardcoded price, a hardcoded disclaimer, and it always metastasizes, because the next developer copies the pattern they see. Every hardcoded string is a small, silent reintroduction of the coupling the CMS exists to remove, and it's invisible until an editor asks to change it and discovers they can't.

Confusing "draft" with "private" in the wrong direction. A genuinely common and expensive real world bug: assuming that because a page looks unpublished in the editing UI, it's actually unreachable. Depending on the system and its configuration, unpublished content can sometimes be reachable by a guessed or leaked URL if the delivery path's authorization check isn't as strict as you assumed. Don't take "the button says Draft" as proof of unreachability, verify it the way step 4 above does, from an anonymous, unauthenticated vantage point.

Assuming one CMS's tree behavior generalizes to all CMSs. Some systems tie URL and permissions to the tree tightly; others deliberately decouple them (a page's tree position is purely organizational, and URL and permissions are configured independently). Neither design is "the" correct one, they're different answers to the same three jobs tension described above. Don't walk away from one vendor's defaults assuming they're universal law; verify against whichever system you're actually building on.

Skipping straight to "which CMS should I use." It's tempting, this early, to jump to comparing products. Resist it. Every product level argument later in this guide (rung 6 onward) is downstream of the actor model and the tree tensions covered here. A vendor comparison made without this foundation tends to compare feature checklists instead of understanding what the features are actually for.

Terms used.
Content management system (CMS), a system that decouples the editorial release cadence (publishing content) from the engineering release cadence (deploying code), so that people who aren't engineers can change words, images and page composition without a code deployment.
Content item, a single piece of managed content: a page, an article, a media asset, or any other discrete thing an editor creates and publishes.
Content type, the definition of what fields a kind of content item has. Introduced properly at rung 2; at this rung, just notice that the editing form you filled in was shaped by one.
Template, the code that takes a content item's data and renders it as a page, a component, or any other output. Owned and changed on the engineering cadence.
Page tree, the hierarchical structure most CMSs use to organize content: a root, sections beneath it, pages beneath those. Frequently doubles as URL structure and as the boundary permissions are applied against.
Draft, a saved but unpublished version of a content item, visible to authorized editors and not to the public.
Publish, the act of making a specific version of a content item the one the public delivery path serves.
Authoring surface, the logical (and sometimes physical) part of the system where editors work with drafts and unpublished content.
Delivery surface, the logical (and sometimes physical) part of the system that serves published content to the public.
Coupled CMS, an architecture where the authoring surface and the delivery surface are the same application. Covered in depth at rung 6.
Headless CMS, an architecture where content is stored and served over an API, and a separate application owns rendering. Covered in depth at rung 6.

Going deeper.

This rung set up the vocabulary, content item, content type, template, tree, publish, and the actor model (who ships what, on what cadence) that every later rung leans on. From here, the ladder moves in two directions at once: first what the platform gives you by default, then what you're responsible for modelling and owning yourself.
Content Types as Code takes the content type you only glimpsed here (the shape behind the editing form) and makes it the central object: a class whose properties are simultaneously the storage schema, the template contract, and the editor UI.
Blocks, Composition, and the Editing Surface revisits the fixed form problem, what happens once a single page type stops being flexible enough, and introduces composition as the fix.
Content Modelling as Data Modelling is where the tree's "three jobs at once" tension gets its real resolution: modelling things instead of pages.
Headless and the Delivery Contract is where the "two environments in the logical sense" idea from this rung becomes an explicit, consequential architectural choice, coupled versus headless, with a defining idea for each major product in the space.
For the guide's full route and how these ten rungs fit together, see./ index.md and./concepts.md.


Part 6. Content Types As Code.

Rung 2, Content Types as Code.
In a coupled.NET CMS, the content type is not a description of a schema, it is the schema, the API your templates consume, and the form the editor fills out, all generated from one C class.

Tier: Beginner Lesson handle: In a coupled.NET CMS, define a page type as a class with at least five differently typed properties, attach a template, render it, then add a sixth property and observe what happens to existing content.

Intuition.

Picture an ordinary paper form, the kind a government office hands you. Someone designed that form once: they decided there would be a box for your name, a box for your date of birth, a checkbox for marital status, a larger box for "reason for visit." That design decision produced three things simultaneously, even though it doesn't feel like it: it produced the filing system (every completed form gets stored in a folder with the same shape, so any clerk can find the date of birth box on any form), it produced the contract (whoever processes the form knows exactly what data will be there and in what format), and it produced the user interface (the citizen filling it out sees boxes, labels and instructions, not a blank sheet of paper).

Now imagine that instead of a print shop designing that form once and everyone living with it, the form redraws itself the instant someone edits its blueprint. Add a box, and every clerk's blank form now has that box. Change a label, and the citizen sees the new label tomorrow morning. That is unusual for paper, but it is exactly how a coupled.NET CMS treats a content type. You do not draw a form and separately write code that reads the form's answers. You write one artifact, a plain C class with properties, and the editing form, the storage shape, and the data your template receives all fall out of that single class automatically.

This is the rung where the phrase "content type" stops being CMS jargon and becomes something you can point at in an IDE. A content type is a class. Its properties are fields. The attributes decorating those properties are the difference between a field that renders as a single line text box and one that renders as a rich text editor with a formatting toolbar. When you compile your project and start the site, the CMS inspects your classes, this process is often called model synchronization, and produces (or updates) the editing experience to match. There is no separate schema file to keep in sync by hand, and that absence is either the best thing about this model or the thing that bites you later, depending entirely on the discipline you bring to it.

The core discomfort worth sitting with now: in a normal application, your database schema, your API contract and your UI are three separate artifacts that you deliberately keep loosely coupled, because each one is allowed to evolve on its own terms. Here, they are one artifact by design. That is not a bug you work around, it is the entire value proposition of this style of CMS, and everything that feels awkward about it later (why can't I just rename this field, why does deleting a property feel so dangerous) traces straight back to this rung.

What's actually happening.

The class is doing three jobs at once.

Take the simplest possible example: a page that needs a headline, a body, and a hero image. In a coupled.NET CMS you express that as a class, call it an "article page" type, with a string property for the headline, a rich text (sometimes called XHTML) property for the body, and a content reference or media reference property for the hero image. Attributes on each property carry the editing metadata: a display name ("Headline" instead of the raw property name), a help/description string the editor sees under the field, a group name that controls which tab of the editing form the field appears on, an order number that controls where in that tab it appears, and a flag for whether the field is required before the editor can publish.

Compile that class, start the site, and three things exist that did not exist a moment before:
A storage schema. The CMS's content store now has a slot for a headline, a slot for a body, a slot for a hero image reference, scoped to this content type.
A template contract. Your Razor view (or component) for this page type can now assume a strongly typed model with a Headline property, a Body property, and a HeroImage property. The compiler enforces that contract, if you typo the property name in your view, the build fails, not a production 500 six weeks later.
An editor UI. A content editor logging into the CMS and creating a new page of this type sees a form with a headline box, a rich text body editor, and a media picker for the hero image, laid out according to your group and order attributes, labeled with your display names, validated by your required flags.

You wrote one thing. You got three things, all guaranteed to agree with each other, because they are literally reflections of the same class rather than three artifacts a human has to keep in sync by convention.

Compare that to the traditional three artifact world: a database migration written by hand, an API DTO written by hand, and a UI form written by hand, with a human responsible for noticing when one of the three drifts from the other two. That drift is a constant, low grade source of bugs in ordinary web development, the field the front end expects but the API stopped sending, the column the migration added that the DTO never picked up. The coupled CMS content type eliminates that entire category of bug by construction, at the cost of the class now controlling more than a typical domain class controls. You are not just modeling data; you are authoring a user interface, whether you meant to or not.

Why property kind is the real decision, not property name.

It is tempting to think of picking a property's type the way you'd pick a database column type, a formality, mostly about storage size. It is not that here. The property kind is a promise about what the editor is allowed to put in that box, and every promise you make (or fail to make) becomes a constraint your template either can rely on or must defensively guard against.

Consider the difference between these choices for "the price of a product":
A plain string property. The editor can type "19.99", "$19.99", "nineteen ninety nine", or leave it completely empty and type "call for pricing" instead. Your template gets a string and has to guess what it means. Sorting by price, filtering by price range, and feeding price to a second channel (an app, a partner feed) are all now either impossible or built on parsing folklore.
A rich text / XHTML property. Now the editor can bold the price, put it in a bulleted list, or embed a whole promotional paragraph where the price used to be. This is the worst choice for structured data and the single most common modelling mistake in this field, because rich text is deliberately unconstrained, it is built to hold anything, which means it structurally asserts nothing.
A numeric property with a defined format. Now the editor can only enter a number. Your template can sort by it, format it consistently, feed it to an API, run a "under $20" filter, because the type itself has ruled out every ambiguous case.

The lesson generalizes: a string field, a rich text field, a content reference, a content area, a media reference, a date field and a selection list are not interchangeable flavors of "a box to put stuff in." Each one draws a different boundary around what the editor can do, and your renderer's job gets easier or harder in direct proportion to how honestly that boundary was drawn. Choosing the loosest type available, rich text, mainly, because it feels safest ("it can hold anything, so I won't have to change it later") is exactly backwards. It can hold anything, which is precisely why nothing downstream of it can trust anything about what's inside.

Two consequences that fall straight out of "class equals schema".

Because the class is the schema, two ordinary schema evolution rules from relational databases apply here too, but with sharper teeth, because the "schema change" is a code change reviewed the same way as any other commit, which makes it easy to forget it is also a data migration event.

Adding a property does not backfill it. The moment you add a new property to a content type and deploy, every content item created before that deploy simply has no value for that property, not a default, not an empty string necessarily, but the absence of a value, whatever "absence" means for that property's type (often null, or a type's own notion of unset). Your template, from that day forward, must tolerate absence for that property, forever, because there will always be older items that predate the property's existence, and even the assumption "editors will go back and fill it in" is a hope, not a guarantee. A template that assumes every property always has a value is one content type change away from a null reference exception on a page that has been live for a year.

Removing or renaming a property is destructive, in the same way is destructive to a relational table, and for the identical reason: the data that lived in that slot on every existing content item has nowhere to go. Renaming is functionally a delete then add from the platform's point of view unless the CMS gives you an explicit rename/migration path, the old property's stored values do not follow the new property name automatically just because a human can see they're "the same field." This is why teams that work seriously in this model borrow the expand/contract discipline straight from relational schema migration: add the new property alongside the old one, write to both (or backfill the new one from the old), cut the templates over to the new property, confirm nothing still reads the old one, and only then remove the old property. Skipping straight to a rename in place is how you lose a content field's history on a Friday afternoon and discover it on a Monday morning.

The class is also, quietly, a UI spec.

Because attributes control display name, grouping, ordering, help text and required ness, writing a content type is partly a user experience task performed by whoever writes the class, usually a developer who has never done UX work and may not think of themselves as doing any now. A property named Hdln with no display name attribute shows up in the editor as literally "Hdln" unless you override it. A property with no help text leaves the editor guessing what "Summary" is supposed to summarize, or how long is too long. A property marked required that an editor genuinely cannot fill in yet (a hero image that hasn't been shot) blocks publishing on something outside their control. None of this is exotic, it is the ordinary discipline of naming things clearly and writing a one line hint, but it is easy to skip because it doesn't look like "real" engineering. It is real engineering. The editor experiencing your class every day is a user of a system you shipped, exactly as much as a visitor hitting the rendered page is.

Why this rung comes before composition, lifecycle, or modelling depth.

You cannot meaningfully talk about composing blocks into a page (Rung 3), or about a content item moving through draft becomes review becomes publish (Rung 4), or about modelling a thing rather than a page shape (Rung 5), until you can express "here is a type with fields" at all. This rung is the alphabet the rest of the guide is written in. It is also deliberately anchored in the coupled.NET world, Optimizely (formerly Episerver) as the reference implementation, with Sitecore as its closest peer, precisely so that headless CMSs, when they show up at Rung 6, read as a variation on this idea (the schema still gets defined somewhere, just outside your application process, over an API) rather than as the default the guide assumes everywhere.

The workflow (copy this).

A repeatable sequence for defining, evolving, and safely retiring a content type property in a coupled.NET CMS.
Name the thing, not the layout. Before writing a property, ask what real world fact it represents, a headline, a publish date, a product's SKU, rather than what box it will occupy on a comp a designer handed you. A property named after a fact is reusable; a property named after a layout slot ("RightColumnText") is not.
Choose the tightest type that is still honest. Pick the most constrained property kind that can actually hold every legitimate value an editor will need. Reach for a structured type (string, number, date, reference, selection list) before reaching for rich text. Ask explicitly: "will any second consumer, another template, another channel, a search index, ever need to read this value programmatically?" If yes, rich text is disqualified immediately.
Decorate with the editor in mind. Add a clear display name, a one line help/description string that answers the question an editor will actually have ("what goes here?"), a sensible group and order so related fields sit together, and a required flag only where publishing without a value is genuinely wrong, not merely untidy.
Compile, sync, and look at the form as an editor would. Start the site and open the editing experience for the type. Read it as someone with no engineering context would read it. If a label or hint confuses you, it will confuse them more.
Build the template against the typed model, and assume absence. Write the view or component that consumes the strongly typed model your class produced. For every property, explicitly decide what happens when the value is absent, a placeholder, a skipped block, a fallback, rather than letting an unhandled absence become a runtime failure.
When a property must change, expand before you contract. Never rename or repurpose an existing property in place. Add the new property alongside the old one, migrate or backfill values, cut every template reference over to the new property, confirm nothing in the codebase still reads the old one, and only then remove the old property in a later, separate step.
When a property is genuinely obsolete, retire it deliberately. Confirm no template renders it and no editor workflow depends on it, communicate the removal to whoever owns editorial content (a property vanishing from the form is a surprise to the person who used to fill it in), then remove it, understanding that removal discards whatever values existing items were still holding in that slot.

Produce the artifact.

The handle for this rung, worked through step by step:

Part one, define and render. In a coupled.NET CMS, define a page content type as a class with at least five differently typed properties. Aim for real variety rather than five strings, for example: a plain string (headline), a rich text/XHTML field (body), a date (publish date), a content reference or media reference (hero image), and a selection list or boolean (a category or a "featured" flag). Attach display names and at least one help text string. Attach a template to the type, compile, start the site, create one item of this type through the editor UI, fill in every field, and render it on the front end. Confirm the rendered page reflects every value you entered.

Part two, observe evolution. With that item still published, add a sixth property to the class, something plausible, like a subtitle or an author reference. Redeploy and reopen the existing item you already created. Write down exactly what you observe:
Does the new field appear in the editor form for the pre existing item?
What value does it show, truly empty, a type specific default, or something else?
Does the front end render of that existing item break, silently omit the new field, or continue to work exactly as before? If your template references the new property without guarding for absence, does it throw?
Now create a second, brand new item of the same type. Compare its default state for the sixth property against the first item's. Are they actually the same, or does "new item" behave subtly differently from "old item that gained a field"?

The artifact is a short written record (half a page is enough) of those observations, plus the final class definition and template. The point of the exercise is not the six properties, it is watching, with your own eyes, that adding a property does not retroactively give old content a value, and internalizing what that means for every template you will ever write against a content type that might grow.

Pitfalls.

Pitfall 1: Reaching for rich text as the default "safe" choice.

The tell: a property that represents a clearly structured fact, a price, a date, a person's name, a product SKU, is modeled as rich text "just in case we need more flexibility later." The tell shows up months later when someone tries to sort, filter, or export that field and discovers it is actually free form prose with the real value buried somewhere inside it.

Fix: default to the most structured type that can honestly hold the value. Reserve rich text for content that is genuinely prose, a body copy field, an explanatory paragraph, never for a value that has a real underlying shape (a number, a date, a fixed set of options).

Pitfall 2: Renaming a property and assuming the data follows.

The tell: a developer renames Subheading to Subtitle directly in the class because "it's the same field, just a better name," redeploys, and existing content shows the field as empty in the editor. The old values are still in the content store under the old property's storage key, they did not move, and nothing in the class change told them to.

Fix: treat every property rename as expand/contract, not as a rename. Add the new property, migrate the values (by code if there are many items, by hand if there are few), switch templates over, verify, then remove the old one.

Pitfall 3: Writing a template that assumes every property is populated.

The tell: a template dereferences a content reference property or calls a method on a rich text property without checking whether it has a value, and it works flawlessly in every test because every test item was created after the property existed and was filled in diligently. It throws in production the first time it renders an older item, or an item an editor genuinely left blank.

Fix: write every template as if the current property set includes at least one property added after the oldest live content item was created, because in any CMS more than a few months old, that is simply true. Guard every property read, and decide deliberately what "absent" should render as.

Pitfall 4: Treating attribute metadata (display name, help text) as optional polish.

The tell: a developer ships a content type where every property uses its raw C name as the label and no field has help text, reasoning that "the editors will figure it out." Support tickets accumulate asking what a field is for, or editors put the wrong kind of content in a field because its purpose wasn't legible from the form.

Fix: treat the attributes as you would treat naming a public API, because that is exactly what they are, aimed at a non engineer audience. A clear display name and a one line hint cost a few minutes and prevent a slow trickle of confusion that otherwise never stops.

Pitfall 5: Marking a property required because it feels important, not because publishing without it is actually wrong.

The tell: an editor cannot publish a time sensitive update because a "required" hero image field hasn't been shot yet, even though the page would render perfectly well with a fallback image or no image at all. Required flags accumulate over time as developers mark "important feeling" fields required by habit, and the editing team starts treating "required" as noise because it fires too often for things that were never truly blocking.

Fix: reserve required for fields whose absence would make the rendered page genuinely broken or misleading, not merely incomplete. When in doubt, make it optional and give the template a sensible fallback.

Terms used.
Content type, A definition of a kind of content (a page type, a block type) expressed as a class. Its properties define the fields an item of that type has.
Content item, A single instance of a content type, one actual page, one actual block, holding real values in the properties the type defines.
Property, A single field on a content type: a piece of data an editor fills in and a template reads. Defined as a property on the C class.
Attribute (on a property), Metadata attached to a property that controls its editing experience: display name, help/description text, grouping, ordering, and whether it is required. Does not change what the property stores, only how it is presented and validated.
Model synchronization, The process, run when the CMS starts (typically after a build), by which the platform inspects your content type classes and updates the underlying storage schema and editor UI to match.
Template, The code (a Razor view or equivalent) that renders a content item of a given type. Consumes the strongly typed model the content type produces.
Rich text / XHTML field, A property kind that accepts formatted, free form text and embedded markup. Deliberately unconstrained, which makes it a poor choice for any value a second consumer needs to read programmatically.
Content reference, A property kind that points to another content item (for example, a page pointing at a shared image or another page) rather than embedding a copy of that content's data.
Media reference, A property kind that points specifically to a media asset (image, document, video) managed elsewhere in the content store.
Selection list, A property kind constrained to a fixed set of options, presented to the editor as a dropdown, radio group, or similar control.
Backfill, Populating a value for a newly added property on content items that existed before the property was added. Never happens automatically; must be done deliberately, by code or by hand.
Expand/contract, A schema evolution discipline: add the new shape alongside the old one, migrate consumers over one at a time, confirm nothing depends on the old shape, then remove it. Prevents destructive renames and in place repurposing of a property.

Going deeper.

Read:
Whatever content type modelling documentation your specific coupled.NET CMS publishes for its current major version, the exact attribute names, the exact set of built in property kinds, and the exact model synchronization behavior are platform and version specific, and worth confirming directly against current docs rather than assuming from an older project.
Any general treatment of "expand and contract" database schema migration, the discipline is identical whether the underlying store is a relational table or a coupled CMS's content store, because the failure mode (destroying data that had nowhere to go on a rename) is identical.

Practice:
Take an existing content type in a codebase you have access to and audit every property for type honesty: for each rich text field, ask whether it is holding genuinely unstructured prose or a structured fact wearing a rich text costume. List every field you would change if you could.
Deliberately break the "absence" assumption: pick a template, comment out its handling for one property, and feed it the oldest content item you can find that predates that property. See what actually happens, rather than assuming.
Write the display name and help text for five properties in a content type you did not name, as if you were handing the form to someone who has never seen your codebase. Notice how many of your own assumptions about "obviously what this field is for" turn out not to be obvious at all.

Bridge to Rung 3:
This rung gives you a single content type with a fixed set of fields, a form the developer designed once, that an editor fills in but cannot rearrange. Rung 3 breaks that rigidity open: instead of a developer deciding in code that a page has a hero, then two columns, then a call to action, the page type instead offers a content area, a slot into which the editor assembles an ordered list of reusable blocks, each with its own content type built exactly the way this rung teaches. Composition is what turns a content type from a fixed form into a building block, and you cannot compose what you do not yet know how to define.


Part 7. Blocks Composition And The Editing Surface.

Blocks, Composition, and the Editing Surface.
Moving from fixed page forms to editor assembled components: blocks, content areas, the shared versus local decision, and the editing surface as a deliverable.

Tier: Novice
Lesson handle: content management systems/L03 blocks composition and the editing surface

Intuition.

Picture two ways of building a bedroom. The first way, a contractor pours the layout in concrete: bed goes here, dresser goes there, window seat bolted to that wall. It looks great in the show home. Then the homeowner moves in, decides the bed should face the other way, and discovers that "moving the bed" now means hiring the contractor back, because the floor itself was shaped around this one arrangement. The second way, the contractor gives the homeowner a set of well built, self contained pieces, a bed frame, a dresser, a bookshelf, each one finished on every visible side, each one capable of standing anywhere in the room. The homeowner rearranges the furniture whenever they like. Nobody calls the contractor to swap the dresser and the bookshelf.

Rung 2 built the concrete floor plan. A content type with five typed properties, hero image here, body copy there, call to action fixed at the bottom, is a page shape that a developer decided once, in code, and an editor fills in forever after. It works exactly as long as the page's shape never needs to change. The moment marketing wants the call to action above the two columns instead of below them, or wants three testimonials on this page and none on that one, the fixed form breaks, and the fix is a code change and a deployment, which is precisely the coupling the whole category of CMS exists to remove (rung 1's entire thesis).

This lesson is about giving the editor furniture instead of a floor plan. A block is a self contained, reusable content unit, its own type, its own fields, its own preview, finished on every visible side. A content area is a property that holds an ordered list of blocks, the "room" the editor arranges furniture in. The page type stops declaring "a hero, then two columns, then a CTA" and starts declaring "a hero, then whatever the editor assembles here." Layout, within the bounds the developer designed for, becomes an editorial decision instead of an engineering one.

There is a second, quieter idea buried in that shift, and it is the one that actually separates a working component system from a support ticket generator: some furniture should be the same piece wherever it appears, and some furniture should be a different piece that merely looks the same. A dresser you buy once and move between rooms is one object, repaint it, and every room sees the new color. A dresser you buy new for each room is many objects that happen to look identical today, repaint one, and only that room changes, and the other three still have the old color until someone remembers to repaint them too. Neither choice is wrong. Confusing which one you have is what generates the 2pm Slack message: "I changed the promo banner and it updated everywhere, that wasn't supposed to happen", or its mirror image, "I changed the promo banner and nothing updated, why do I have to do this forty times."

What's actually happening.

From fixed form to assembled surface.

Rung 2 left you with a content type shaped like this, conceptually, a class with typed properties, each one a fixed slot:

That is one specific arrangement of furniture, bolted to the floor. Suppose the business has three landing page types that are all "near identical" the way the concepts handle for this rung describes: a product launch page, an event page, and a partner page, each hand built with its own fixed set of properties because each was commissioned as a separate project. They share perhaps 80% of their shape, a hero, some body content, a call to action, and differ in the last 20%: the event page needs a date and location, the partner page needs a logo grid. Because each was modeled as its own rigid content type, that 80% overlap was implemented three separate times, and a change to "how heroes work" is now three separate changes, made by three separate people, at three separate times, guaranteed eventually to drift.

The composition move collapses this into one page type plus a set of blocks:

Now the product launch page, the event page, and the partner page are the same page type. Each editor assembles a different sequence of blocks into the content area: launch page gets Hero, RichText, CallToAction; event page gets Hero, EventDetails, RichText, CallToAction; partner page gets Hero, LogoGrid, CallToAction. The 80% that was shared is now shared in one place, one HeroBlock definition, one CallToActionBlock definition, and the 20% that differs is expressed by which blocks are present, not by three separately maintained content types.

Notice what this diagram is not claiming: it is not claiming layout freedom is unlimited. A content area still has a shape a developer designed, which block types are allowed in it, how many, in what rendering context. The editor is arranging furniture inside a room the contractor built; they are not moving load bearing walls. That boundary is itself a design decision you make on purpose (more on this in Pitfalls), and it is what keeps "editors can assemble pages" from sliding into "editors can build anything, including things that break."

The shared versus local decision.

Once blocks exist as reusable units, a new question appears that fixed form content types never had to answer: when an editor drops a block into a content area, are they placing a reference to one shared instance, or creating a new instance owned by that page?

This is not a small implementation detail, it is the single most consequential judgment call at this rung, because the two choices behave identically at the moment of creation and completely differently at the moment of the next edit.

A shared block exists once, independent of any page, and content areas hold pointers to it. Edit the shared block, and every page that references it updates simultaneously, because there was only ever one object. This is exactly right for things that are conceptually singular even though they appear in many places: a site wide promo banner, a legal disclaimer, a "we're hiring" callout that should say the same thing everywhere it shows up. It is exactly wrong for things that merely started out looking similar: page specific testimonial copy, a hero image tailored to one campaign. If forty product pages each got a "buy now" block by copying a shared instance, and one editor tweaks the shared block's price to fix this product, all forty pages just changed price, including the thirty nine where that was catastrophically wrong.

A local (owned) block is created fresh, scoped to the page that holds it. It has no life outside that page; editing it touches nothing else. This is exactly right for the one off case, this page's particular headline, this page's particular CTA copy, and exactly wrong when the same offer or the same disclaimer needs to be updated consistently across many pages, because now the "update" is actually forty separate manual edits, made by forty separate acts of remembering, with the near certainty that at least one page gets missed and now silently disagrees with the other thirty nine.

The reason every CMS project generates support tickets from this exact confusion is that, visually, in the editing UI, a shared block and a local block can look almost identical, a box with the same fields, sitting in the same content area, rendering the same way. The difference is invisible until the second edit, by which point the wrong choice was made weeks ago and is now propagated across however many pages picked it up in between. A CMS that does not make "this is shared" visually distinct from "this is yours alone", a badge, an icon, a different border, a warning on the edit form, is handing editors a loaded footgun with the safety filed off. Making that distinction legible in the UI is real design work, not a nicety, and it belongs on the same checklist as the content model itself.

The editing surface is a deliverable.

Here is the idea this rung adds that rung 2 did not need: once content is assembled rather than filled into a fixed form, how the assembly experience feels becomes part of what you are building, not an afterthought the platform handles for free.

In a fixed form world, the editor's job is narrow: open the form, type into labeled boxes, save. There is not much surface area for the experience to go wrong. In a composed world, the editor's job is closer to a small design task: pick a block, drop it into the content area, decide where it goes relative to the other blocks, see roughly how it will look, possibly move it, possibly nest it inside a layout block that itself holds other blocks. That is a genuinely different cognitive load, and the tooling around it, drag and drop ordering, in context preview, clear affordances for "this block is shared, editing it here changes it everywhere", is not a UI skin painted over the content model. It is part of the content model's contract with its users, in the same way that a well designed form field (rung 2's "field ergonomics are correctness") is part of the model's contract.

Concretely: a block that renders perfectly on the published site but shows up as an unlabeled gray rectangle inside the assembly tool, indistinguishable from every other unlabeled gray rectangle, is a broken block, even though nothing is technically wrong with its output. An editor who cannot tell a hero block from a testimonial block while assembling the page cannot do their job, regardless of how correct the eventual HTML is. Coupled CMS platforms in this space generally ship a visual, in context assembly surface as the primary experience for exactly this reason, because once you've handed editors furniture instead of a floor plan, they need to be able to see the room while they're arranging it, not just fill out a form and hope. What that surface is named, and exactly which platform features power it, varies by vendor and by version; the durable lesson is the responsibility, not any one product's screen: the assembly experience is something you design and test, the same way you design and test the rendered page. A block preview that is illegible, an ordering interaction that is fiddly, a "shared vs. local" distinction that is invisible, these are defects with the same weight as a template bug, because they produce the same outcome: content that is wrong, shipped by an editor who could not tell.

The workflow (copy this).

Use this sequence whenever you are extracting blocks out of existing rigid content types, or designing a content area from scratch.
Collect the candidates. Take the near identical content types you have (or the single fixed form type you're breaking apart) and lay their properties side by side in a table: one column per type, one row per property. Anything that appears in more than one type, doing the same job, is a block candidate.
Name each block by what it is, not by where it currently sits. HeroBlock, not TopOfLaunchPageBlock. A block named after its current location will feel wrong the first time someone reuses it somewhere else, and if it never gets reused, it probably didn't need to be a block.
For every block candidate, ask the shared versus local question explicitly, and write the answer down. Not "we'll figure it out later", an actual decision, per block, recorded somewhere an editor or a future developer can find it. The test question: if I edit this instance right now, do I want every page holding a copy of "the same" content to change, or only this one? If you genuinely don't know, default to local, an accidental local block costs you forty manual edits later; an accidental shared block costs you forty pages silently wrong right now. Local fails safe.
Decide the content area's shape before you build it. Which block types are allowed in this content area? Is there a maximum count? Are there rendering context constraints, a block designed for a full width area will not necessarily make sense dropped into a narrow sidebar area. This is the "floor plan" boundary from the Intuition section: you are choosing what furniture is allowed in this room, not whether the room has furniture at all.
Build each block so it is finished on every visible side. It should render correctly in isolation (some other page might reuse it in a context you didn't anticipate), it should have a sensible empty/default state, and it should be visually identifiable inside the assembly tool, a distinct preview, not a generic gray box.
Test the assembly experience itself, not just the rendered output. Open the editing surface. Drop each block into the content area. Reorder them. Confirm you can visually tell a shared block from a local one at a glance. If you can't, that is a defect, fix the affordance before you consider the block done.
Write down what breaks if the shared/local choice is wrong, for each block, as a one line note next to the decision from step 3. This forces you to actually reason about the failure mode instead of guessing, and it is the artifact for this rung.

Produce the artifact.

Take three near identical page types, real ones from a project you know, or the LaunchPage / EventPage / PartnerPage example above if you don't have real ones handy, and produce two things.

First, the refactor. Write out the "before" (three separate rigid types, listing every property of each) and the "after" (one page type with a single content area, plus the block types you extracted). Follow the workflow above: name each block by what it is, and make sure every property that appeared in more than one original type now lives in exactly one block definition.

A minimal worked example, in pseudocode, deliberately generic, because the point is the shape of the decision, not any one vendor's exact class attributes:

Second, the shared/local table. For every block you extracted, record the decision and its failure mode:

The table is the deliverable, not the code. The code proves you can do the refactor; the table proves you can reason about the consequence of the choice, which is the actual skill this rung is teaching.

Pitfalls.

Pitfall 1: Making everything shared "to be safe." It feels conservative, one canonical version, no duplication, but it silently couples every page that uses that block to every other page that uses it. The failure mode is delayed: nothing looks wrong until the second team edits the "shared" instance for their own purposes and every other page using it changes underneath them. The fix is the explicit per block question from the workflow, answered honestly, not defaulted.

Pitfall 2: Making everything local "to be safe" in the other direction. This avoids the coupling problem but reintroduces the exact duplication rung 2 and this rung both exist to eliminate: a legal disclaimer that must say the same thing everywhere now has to be edited in forty places by forty separate acts of remembering, and it will drift. If a content editor ever says "I have to update this in a bunch of places," that is the signal the block should have been shared from the start.

Pitfall 3: An unconstrained content area. "Editors can drop any block anywhere" sounds like maximum flexibility, but a content area with no rules about which block types belong, in what order, in what quantity, produces pages that are broken in ways only visible at render time, a full width hero block dropped into a narrow sidebar area, three call to action blocks stacked back to back, a layout block nested fifteen levels inside itself. The content area needs the same deliberate constraint design as any other part of the schema; "flexible" is not free.

Pitfall 4: Treating the editing surface as someone else's problem. A block that is correct in its data shape and correct in its rendered HTML can still be unusable if it is illegible inside the assembly tool, an unlabeled box, a preview that doesn't update, no visual cue distinguishing it from a dozen other blocks that look the same at a glance. Nobody files a bug against "the block doesn't preview well," but editors quietly stop using it correctly, and the resulting content quality problem gets misdiagnosed as a training issue instead of the tooling defect it actually is.

Pitfall 5: Forgetting that a block is a content type too. Rung 2's warnings about content types apply unchanged to blocks: adding a property to a block does not backfill existing instances (every renderer must tolerate absence), and removing or renaming a property is destructive in the same way. Blocks are not a separate, lighter weight category exempt from the discipline you already learned, they are content types that happen to live inside content areas instead of on their own page.

Pitfall 6: Confusing "reusable block type" with "shared block instance." These are two different axes and it's easy to conflate them. A block type (HeroBlock) being reusable just means the same definition can be dropped onto many pages, each getting its own instance, that's the normal, expected case, and it is not the same thing as a shared instance (one specific hero, referenced by many pages). Every block type is reusable by design; only some block instances should be shared. Mixing up these two ideas is exactly how "should this be shared or local" gets answered wrong, by reasoning about the type when the question is actually about the instance.

Terms used.
Block: A reusable, self contained content unit with its own type, its own fields, and its own rendering, designed to be composed into a page rather than filling a fixed slot on one specific page type.
Content area: A property on a content type that holds an ordered list of blocks, rather than a single fixed value. It is what turns a page from a filled in form into an assembled surface.
Composition: The practice of building pages (or other content) by assembling smaller, independently defined units, blocks, rather than by declaring every field a page might need directly on the page's own content type.
Shared block (block reference): A block that exists as one instance, independent of any single page; content areas that use it hold a pointer to that one instance. Editing it changes every page that references it, simultaneously.
Local block (owned block): A block instance created fresh and scoped to the one page that holds it. Editing it affects only that page; it has no existence independent of its owning page.
Editing surface: The tool an editor uses to assemble and preview content, placing blocks into content areas, reordering them, seeing an approximation of the rendered result. Treated as a deliverable in its own right, with its own correctness bar, not merely a byproduct of the content model.
Page shaped model (forward reference, developed fully at rung 5): The failure pattern of modeling every distinct layout as its own rigid content type instead of extracting the genuinely shared structure into reusable pieces, the exact problem this rung's refactor corrects for pages, generalized in rung 5 to content modeling as a whole.

Going deeper.

Read./data modeling/ index.md for the general discipline of extracting a shared structure out of near duplicate shapes, the same "collapse the overlap, name the difference" move you did here for page types is a data modeling move first and a CMS move second.

Practice: Take a real, live page from a site you use daily, a recipe site, a news homepage, a product page, and mentally decompose it into blocks the way you did in this lesson's artifact. For each block you identify, guess whether it's shared or local, and see if you can find evidence for your guess (does the same promo appear, verbatim, on multiple pages of the site right now? That's a strong signal it's shared).

Practice: Go back to the three near identical types example from the artifact and deliberately get the shared/local call wrong for one block, make CallToActionBlock shared everywhere. Then simulate the failure: "edit" it for one page's campaign and trace, on paper, every other page that would silently change. This is cheaper to do on paper now than to discover in production later.

Bridge to rung 4: Blocks and content areas give you an assembled page, but they don't yet say anything about when that assembly becomes visible to the public, or what happens to the previous arrangement when an editor changes it. That's the content lifecycle, see./L04 the content lifecycle.md, where you'll find that a shared block has its own lifecycle independent of any page that references it, which is one more reason the shared/local distinction from this lesson matters: publishing a page and publishing a shared block it references are two different events, and getting that sequencing wrong is its own class of bug.


Part 8. The Content Lifecycle.

The Content Lifecycle.
Content as a state machine: drafts, versions, approval workflow, scheduling, expiry, and preview as a security boundary rather than a feature.

Tier: Novice
Lesson handle: content management systems/L04 the content lifecycle

Intuition.

Think about a document that's actually alive, a legal contract in negotiation, not a note on your desk. It doesn't just have "the current text." It has a version that redline number 3 produced, a version that's out for signature, and a version everyone agreed was final six months ago that's still sitting in a filing cabinet because someone might need to reference what was promised back then. At any moment, several versions of the same contract exist simultaneously, and only one of them is the one currently binding. Signing a new version doesn't erase the old ones, it just changes which one counts.

That's what a piece of content in a CMS actually is. Not a row in a table that you overwrite when you edit it. A stack of versions, each one a complete snapshot, with a pointer that says "this one is the live one." Editing content doesn't mutate the live version, it creates a new draft next to it. Publishing doesn't create anything new, it moves the pointer.

Most people's mental model of a CMS starts wrong because word processors trained us wrong. In a word processor, there is one document, and you edit it in place, and undo is the only safety net. A CMS is closer to a version control system with a very opinionated deployment pipeline bolted onto it: content moves through states, some transitions require permission, and "what the public sees" is a deliberate, revocable decision, not just whatever the file currently contains.

What's actually happening.

Content as a state machine, not a row.

The states a piece of content moves through, roughly universal across CMSs even when the exact labels differ:
Draft, being written or edited. Not visible to anyone but the editor (and collaborators, if the system supports shared drafts).
In review, submitted for someone else's sign off. The author has said "I think this is done."
Approved, a reviewer has said yes. Not live yet, just cleared to go live.
Scheduled, approved, with a future publish time attached. Nothing has changed on the delivery side yet; a job somewhere is waiting for the clock.
Published, this version is now the one the public delivery path serves.
Superseded, a newer version has been published. The superseded version isn't deleted; it's history. You can look at it, diff against it, or roll back to it.
Expired, this piece of content had a scheduled unpublish time, and that time has passed. The content stops being served, automatically, without an editor doing anything at that exact moment.
Unpublished, an editor manually pulled it. Distinct from expired: this was a decision made now, not a decision made in advance.

The critical thing to internalize: multiple versions coexist. At any given moment there might be a published version being served, a newer version sitting in review, and a draft after that already being drafted by someone who didn't want to wait. None of these overwrite each other. "Publish" is not "save", it is the specific act of promoting one particular version to be the one the delivery path reads. Everything else stays right where it was, available for comparison, rollback, or audit.

And the loop matters as much as the states. Editing a published item doesn't touch the published version, it forks a new draft off it. That draft goes through the same states again: review, approval, maybe scheduling, then publish, at which point it becomes the new published version and the old published version becomes superseded. The cycle repeats indefinitely. A content item's full history is the trail of drafts that got promoted, in order, forever.

Notice the last transition: editing published content doesn't leave the Published state, it spawns a sibling draft. The diagram draws it as a transition for readability, but the honest mental model is a fork: the published version keeps serving traffic the entire time its child draft works its way back through review and approval.

Preview as a security boundary.

Here's where content lifecycle stops being an abstract diagram and starts being an actual engineering problem with actual attackers in the threat model.

An editor working on a draft needs to see it rendered, not as raw fields in a form, but as the actual page, with the actual layout, the actual images, the actual related content widgets, exactly as it will look once published. That's preview. It sounds like a UX nicety. It is not. It is a security boundary, because it requires deliberately building a path that lets an authenticated, authorized user fetch and render unpublished content, at the same time as you are building the guarantee that the public delivery path can never, under any circumstance, reach that same unpublished content.

Two paths, same content store, radically different trust requirements:

mermaid
sequenceDiagram
participant Editor
participant AuthN as Auth/Session Check
participant CMS as Content Store(all versions)
participant Renderer
participant Public as Anonymous Visitor
participant Delivery as Public Delivery API

Editor AuthN: Request preview of draft v7
AuthN AuthN: Verify session, role, edit permission
AuthN CMS: Fetch draft v7 (unpublished)
CMS AuthN: Draft content
AuthN Renderer: Render with preview flag set
Renderer Editor: Rendered page, byte identical to production template

Note over Public,Delivery: Separate path, no auth token, no draft access
Public Delivery: Request same URL
Delivery CMS: Fetch published version only
CMS Delivery: Published v6 (or 404 if never published)
Delivery Public: Rendered page

Note over CMS: Same store, two query filters:"give me the newest version"vs "give me the published version"


Part 9. Content Modelling As Data Modelling.

Content Modelling as Data Modelling.
Modelling things rather than layouts: escaping the page shaped model, reference versus embed, and field ergonomics as correctness.

Tier: Intermediate
Lesson handle: content management systems/L05 content modelling as data modelling

Intuition.

Picture two ways of organizing a hardware store's inventory.

The first way: every time a new kind of sale happens, you build a new shelf shaped exactly like that sale. A "spring sale" shelf, with the hammers and the seed packets and the sale sign all screwed into one fixed wooden frame. A "clearance" shelf, built the same way, with different items screwed into the same style of frame. A "new arrivals" shelf, another custom frame. Every shelf is bespoke carpentry. It looks great in the showroom. Then a customer asks the register clerk, "how many hammers do we have across the whole store?", and there is no answer, because "hammer" was never a thing in your system. Hammers only existed as planks nailed onto whichever shelf they happened to be displayed on. You'd have to walk every shelf, eyeball every plank, and count.

The second way: you keep an actual inventory. A "hammer" is a real record, SKU, price, weight, supplier, that exists once, independent of any shelf. Shelves still exist, and they still get built for spring sales and clearance events, but a shelf is just a display that points at inventory records. Ask "how many hammers do we have" and the answer is a lookup, not an expedition. Put the hammer on sale and every shelf displaying it reflects the new price, because they were never holding a hammer, they were holding a pointer to one.

That difference, bespoke shelves that fuse the item with its display, versus real inventory that display shelves merely point at, is the entire difference between a page shaped content model and a thing shaped content model. Rung 2 taught you that a content type is a C class with fields an editor fills in. Rung 3 taught you that those types can be composed into blocks an editor assembles. Neither rung told you what the class should actually describe. This rung does. And the uncomfortable truth is that most CMS projects get this wrong the first time, because the input they're given, a set of page designs from a designer, looks exactly like a set of pages, and it takes discipline to see the entities hiding underneath the layouts.

This is a data modelling lesson wearing a CMS costume. Everything about entities, relationships, cardinality, and normalization that you'd apply to a database schema applies here too, the discipline itself lives in././data modeling/ index.md, and if the words "entity," "join table," or "surrogate key" are unfamiliar, that guide is the place to build them before continuing. What's specific to a CMS is why the same discipline gets abandoned so easily here, and what it costs when it is.

What's actually happening.

The page shaped model, and why it's so tempting.

A designer hands you a comp for a Product Detail Page: hero image, name, price, a paragraph of marketing copy, a spec table, three related product cards, and a call to action button. The path of least resistance, and rung 2 made this path easy, is to open the CMS and declare a content type called ProductDetailPage: an image field, a string, a number, a rich text field for the copy, another rich text field for the specs because "it's just a table, I'll let the editor format it," a content area for the related cards, a button block. Compile. It works. The editor fills it in. It renders exactly like the comp. Ship it.

Now marketing wants a Product Comparison Page, showing three products side by side with just name, price, and one spec. There's no ProductDetailPage type that fits, it's shaped like a full page, not like the one fact you need three times over. So you build a second type, ProductComparisonPage, with its own name field, its own price field, its own rich text specs. Now the price of a given product exists in two unrelated places that a human has to keep in sync by hand, forever, and nothing in the system knows they're the same product. Then the mobile app team asks for a products feed. There is no products feed. There are only pages, and a page is not an API shaped thing, it's a document meant to be read by a human eyeball, not queried by a second consumer.

This is the page shaped model: a content type per layout, with the facts an editor actually cares about (price, spec, name) buried as loose fields or, worse, as prose inside a rich text blob because that's how the comp drew them. It is not a failure of skill. It is the natural output of designing from a visual comp instead of from a domain, and it is why rung 5 sits exactly where it does, you now know how to build types (rung 2) and compose them (rung 3), so you're capable of building the wrong thing fluently.

Rich text is the of content modelling.

Every experienced database engineer knows the smell of a notes column that accepts anything: it's the column where structure goes to die, because it's easier to jam a new fact into free text than to alter the schema. A rich text field in a CMS is that column, wearing an editor toolbar.

Rich text is not wrong, prose genuinely is prose, and an article body should be rich text. The failure is putting structured facts inside it: a spec table with rows that have a name and a value, a speaker's name and title before a quote, an event's date and venue, a product's price. Once a fact lives inside rich text, it has left the type system. Nothing can query it, filter by it, sort by it, or hand it to a second channel, because as far as the CMS is concerned that field contains one opaque string of HTML. The fact is visible to a human reading the rendered page, and invisible to every piece of software that isn't a human eyeball.

You can tell a rich text field is hiding structure by asking one question of every paragraph an editor writes into it: "if I asked for this fact by itself, could I get it?" If the answer is no, if getting "the price" means parsing a paragraph, the fact belongs in its own field, and the rich text field should shrink to cover only the genuinely unstructured prose around it.

Model the thing, not the page.

The corrective is straightforward to state and takes discipline to do: identify the entities in your domain, the nouns a business person would say out loud, independent of any one page, and give each one a content type of its own. A Product. An Event. A Person. An Article. Then treat every page, every card, every feed entry as a rendering of one of those entities, not as a container that happens to hold its data.

Once the Product exists once, the detail page, the comparison table, the email promo, and the mobile app's product feed are all just different lenses onto the same record. Change the price once; every lens is correct. This is the same argument as normalization in a relational schema, one fact, one place, applied to editorial content instead of transactional rows.

There is a real cost to this move, and naming it honestly matters: modelling entities separately from pages means an editor now navigates to two places to fully author a product page, the Product entity to set the facts, and the page (or the page's slot) to arrange how those facts are presented. That extra click is real editorial friction. It is also, almost always, worth it the moment a second consumer of the same fact shows up, and in practice a second consumer always shows up, because marketing always eventually wants the same product in an email, a feed, or a partner export.

Reference versus embed, and why the tradeoff is sharper here.

Data modelling gives you a standing choice whenever one entity relates to another: store a reference to the related entity (a pointer, resolved at read time) or embed a copy of its data directly. Both are legitimate; the choice is about what changes together and how often.

Inside a CMS, this choice appears constantly and its cost profile is different from a database's. In a database, embedding costs you a write time update to every duplicate when the source changes, and that update is a script you control. In a CMS, embedding costs you an editor somewhere failing to notice a change needed updating in five other places, because there is no migration to run, an editor just has to remember, and editors turn over, get busy, and forget. A referenced Author is edited once, on their own record, and every article referencing them picks up the change automatically. An embedded author name, typed directly into each article as a plain string, duplicates the fact into every article that uses it, and nothing will tell you when article number 340's copy of "Jane Okafor" drifts out of sync with her actual, updated byline after she changes her name.

The corrective isn't "always reference", that's its own trap, covered in Pitfalls below. It's to make the call the same way you would for a database schema: does this fact belong to the related entity and change independently of the thing pointing at it (reference it), or is it a snapshot that's supposed to be frozen at the moment of use (embed it, deliberately, and say so)?

Read that diagram the way you'd read any ER sketch: PRODUCT is the entity, one record per real product, editable once. PRODUCT SPEC is a genuine child entity (a spec row has a label, a value and an order, exactly the kind of structured fact that used to live buried in a rich text table). CATEGORY is referenced, not embedded, because a category's name changes independent of any one product and every product in it should see the rename immediately. PAGE SLOT is the deliberately thin join between "a page" and "the product it's displaying", the page owns how the product is arranged (layoutVariant), the product owns what is true about the product. That's the whole trick of this rung, drawn as boxes: keep truth in the entity, keep arrangement in the page.

Field ergonomics are correctness.

Here's the idea that separates a content model that merely compiles from one that survives contact with real editors: a field that editors consistently misuse is a field modelled wrong, no matter how defensible it looks in the class definition.

Imagine you model "event date and time" as a single free text string field because dates in different regions get written differently and you didn't want to fight with a date picker. Technically it renders. In practice, editors type "March 3rd," "3/3," "March 3, 2pm EST," and "TBD, check with Sarah" into that same field, in roughly equal measure, because nothing in the field itself told them what shape was expected. Now your renderer, your calendar feed, and your "upcoming this week" query all have to somehow parse arbitrary human text to find out if an event is upcoming. It cannot be done reliably, because the ambiguity is baked into stored data you can't retroactively fix, you'd have to open every event and manually reinterpret what the editor meant.

That failure did not happen because editors are careless. It happened because the field asked an unstructured question ("type the date, however you like") and got an unstructured answer. A structured date and time field, even one with clear inline guidance and a default timezone, would have made the wrong answer harder to type than the right one. This is the CMS specific twist on a general data modelling truth: the schema is the interface, and here the interface is used by a person, all day, under deadline pressure, without a code reviewer checking their work. A confusing field doesn't just produce bad UX, it produces bad data, silently, at scale, and you generally don't find out until a second consumer tries to read it.

The practical test: watch (or ask) how editors actually use a field, not how you intended it to be used. If they're routinely leaving it blank, stuffing something unexpected into it, or asking "wait, what goes here?" in Slack, the field is wrong, and no amount of training documentation fixes it, because the editors who received the training will eventually be replaced by editors who didn't.

Why this rung sits at the midpoint.

Everything below this rung was the platform doing something for you: giving you a class to editor UI projection (rung 2), a composition mechanism (rung 3), a lifecycle state machine (rung 4). Content modelling is the first rung where the platform hands you a blank canvas and steps back. It cannot tell you whether "Product" should be one entity or three, whether specs belong in a child collection or a rich text table, whether an author should be a reference or a name typed by hand. Those are judgment calls that live entirely with you, and they are the calls that determine whether the CMS still feels sane in year three or whether every editor has quietly built a personal cheat sheet of workarounds for a model that fights them daily.

The workflow (copy this).

Follow these steps whenever you're about to create a content type, especially one that started life as a page comp.

Step 1: List the nouns a business person would say, not the pages a designer drew.
Read the design comp or the request out loud and underline every noun that isn't purely about layout: product, event, author, location, offer. Ignore "hero section," "call to action," "related items grid" for now, those are layout words, not domain words.

Step 2: For each noun, ask "does this exist independent of any one page?"
If the same Product will appear on a detail page, a comparison table, a search result, and an email, yes, it's independent, and it needs its own content type. If the fact only ever exists in the context of exactly one page and never will elsewhere (a page's own SEO meta description, say), it can stay local to the page.

Step 3: Extract every structured fact out of rich text.
For every rich text field in your draft model, list the facts a second system might one day want out of it: a price, a date, a name, a quantity, a status. Any fact on that list gets its own typed field. What remains genuinely unstructured, actual prose, stays rich text, and should now be visibly smaller in scope.

Step 4: Decide reference vs. embed for every relationship, and write the reason down.
For each connection between two entities, ask: if the related entity changes, should every place that uses it see the change automatically (reference), or should this be a snapshot frozen at a point in time (embed, and say why, e.g., "we embed the price at time of order because historical orders must not retroactively change"). An undocumented choice here is a bug waiting for the day someone asks "why didn't this update?"

Step 5: Surface every many to many as its own type, exactly as in relational modelling.
"A product can be tagged with many categories, and a category groups many products" needs a real join, and if that join carries its own facts (display order, a curated blurb for why this product is in this category), it's a real content type, not just a list of references.

Step 6: Pilot the field with a real editor before you ship it.
Hand the draft type to someone who is not you and ask them to fill it in for one real example, with no explanation beyond what's visible in the editor UI. Watch where they hesitate. Every hesitation is a field ergonomics defect, and it is far cheaper to fix before a hundred items have been created against the flawed version.

Step 7: Name the type after the thing, not the page.
Product, not ProductDetailPage. Event, not EventLandingPage. If you can't name a type without the word "Page" in it, ask again whether you're modelling a thing or a layout, and if it genuinely is page local content with no other consumer, that's fine, just be honest that it's a page, not an entity, and don't force it into the entity ladder.

Produce the artifact.

Pick one entity in your site that currently exists as a page type, and remodel it as a thing. Use this template; fill in the blanks with your real domain.

The artifact is done when the "second consumer" line is real, not hypothetical. If you can't name an actual second renderer or channel for the entity today, remodelling it is still probably correct (you're removing duplication and rich text buried facts either way), but say so honestly rather than inventing a channel that doesn't exist yet.

Pitfalls.

Pitfall 1: Modelling everything as a reference, out of dogma.
Having just learned that embedding causes drift, it's tempting to reference everything. But a reference has a cost: every render now has to resolve it, which means an extra fetch or join, and, crucially, a reference to a mutable fact can retroactively change history you didn't want changed. An order that references a live Product record will show today's price on last year's receipt if the price changed, which is usually wrong. The fix is the same discipline as choosing surrogate vs. natural keys: name the actual requirement (should this reflect current truth, or freeze a moment?) instead of defaulting to either extreme.

Pitfall 2: Creating a content type per page instead of per thing, because the designer's comp made it easy.
The tell: your content type list reads like a sitemap, HomePage, AboutPage, ProductDetailPage, ProductComparisonPage, rather than like a domain glossary. Fix: for every type with "Page" baked into a fact bearing field name, ask whether that fact exists elsewhere too. If it does, extract the entity and make the page a renderer of it.

Pitfall 3: Leaving a structured looking fact in rich text because "it's just one table."
The tell: a spec table, an itinerary, a pricing tier list, all typed directly into a rich text editor because building three fields felt like overkill for "just one page." Fix: ask what happens the day someone wants that same spec table on a second page, or wants to sort products by one of those spec values. If the honest answer is "we'd have to re type it," it's a modelling debt, and it compounds with every item created against the wrong shape.

Pitfall 4: Confusing "this field is optional" with "this field can hold anything."
The tell: a field is left as a generic text box because not every item needs it, so the team decided not to bother giving it real structure. Optionality and typing are independent decisions, a nullable, structured date field is still a structured date field. Fix: model the type correctly and make it optional/nullable, exactly as you would in a relational schema; don't downgrade the type as a workaround for it sometimes being empty.

Pitfall 5: Skipping the editor pilot and shipping the model straight from the design comp.
The tell: the model was built, reviewed by engineers, and shipped without a single non engineer filling it in first. Fix: the field ergonomics failures in this rung are invisible to the person who built the field, because they already know what it's for. They are only visible when someone who doesn't have that context tries to use it. Budget the pilot; it's cheaper than a content audit six months in.

Pitfall 6: Treating the join table between two entities as "just a list of references" and forgetting it can carry facts.
The tell: "a product belongs to many categories, and a category has many products" gets modelled as a plain multi select reference field on each side, with no way to record, say, why a product is featured in a category, or in what order it should display there. Fix: the same rule from relational modelling applies, if you find yourself wanting to know something about the connection itself, the connection needs to become its own type, not just a pair of reference lists.

Terms used.
Page shaped model, a content model built as a content type per layout, where facts that belong to a real world entity are duplicated across the types that display it.
Thing shaped model, a content model built around real world entities (a Product, an Event, a Person), with pages and other renderers treated as views onto that entity rather than containers for it.
Reference, a pointer from one content item to another, resolved at read time; edits to the referenced item are seen everywhere it's used.
Embed, a copy of another entity's data stored directly inside the referencing item; stable and independent, but can silently drift out of sync with the source.
Field ergonomics, how naturally and unambiguously a real editor can fill a field correctly, without external documentation; treated in this rung as a correctness property, not a UX nicety.
Structured fact, a discrete, typed piece of information (a price, a date, a spec value) as opposed to prose; the thing that should never be left buried inside rich text.
Join / child entity, a content type that exists specifically to represent a relationship between two other entities, especially when that relationship carries its own facts (order, label, date of connection).
Second consumer, any renderer, app, feed or system other than the original page a content type was designed for; the practical test of whether an entity was modelled correctly.

Going deeper.

Read: Work through././data modeling/ index.md in full if you haven't already, specifically the material on normalization and update anomalies. Every symptom described there ("change one fact, discover it lived in three places, and nothing stopped the third from drifting") is the exact symptom a page shaped content model produces, just observed by an editor instead of a DBA.

Practice: Take the artifact you produced above and actually build it in a CMS you have access to, even a free tier of a headless product is enough. Create the new entity type, migrate one real page's content into it by hand, and rebuild that page as a renderer pulling from the entity. Then invent a second consumer for real: a second page, a JSON export, anything that reads the same entity a different way. Notice what became trivial because the fact existed once, and notice what got harder (the extra navigation to the entity record), both are real, and a mature answer to "was this worth it" names both.

Bridge to rung 6, Headless and the Delivery Contract:
This rung assumed the model itself is the hard part, and mostly stayed silent on how a second consumer actually gets the data out, whether that's a template in the same coupled application or an API call from an entirely separate front end. The next rung (./L06 headless and the delivery contract.md) takes the well modelled entity you just built and asks what it costs, in each architecture, to actually deliver it to a second channel, because a correctly modelled Product is necessary for multi channel reuse, but it is not sufficient; delivery is its own set of tradeoffs, and they compound directly on top of the modelling choices you just made here.


Part 10. Headless And The Delivery Contract.

Headless and the Delivery Contract.
Decoupling the CMS from the front end doesn't remove work, it relocates it, and names it precisely, from "the platform's problem" to "an API contract you now own."

Tier: Intermediate Lesson handle: Model the same small content model (one entity, one block, one locale) in a coupled CMS and in a headless one, build a minimal front end for each, and list every capability you had to write yourself on the headless side.

Intuition.

Think about two ways to get bread onto a dinner table.

The first way is a full service restaurant. It has its own bakery in the back, its own dining room out front, and one staff that runs both. When you order the bread basket, the same organization baked the loaf, decided how it's plated, and carries it to your table. You never see a seam. If the restaurant wants to change how bread is presented, a different basket, a butter dish instead of oil, it just changes it, tonight, because the kitchen and the dining room are the same business talking to itself.

The second way is a wholesale bakery. It bakes excellent bread, and it will sell that bread to any restaurant, any food truck, any grocery store that wants to build a menu around it. The bakery does not know or care how you plate it, whether you serve it warm, or whether you're a five star dining room or a sandwich cart. That's real freedom, you can build eleven different food experiences on top of the same loaves, but notice what the bakery stopped doing for you. It doesn't own your dining room anymore. It doesn't decide your presentation. It doesn't know if the loaf it shipped you this morning ever reached a customer's plate, or sat in your walk in going stale. All of that is now yours.

A coupled CMS is the full service restaurant: one application holds the content, decides the page, renders the HTML, and hands a finished plate to the browser. A headless CMS is the wholesale bakery: it stores content, exposes it over an API, and stops. Nothing renders. Nothing routes. Nothing decides what a page looks like. Your front end is the restaurant now, and you are the entire kitchen and dining room staff.

This lesson is not "headless is modern and coupled is legacy," and it's not the reverse either. It's about naming, with total honesty, everything that used to be free and now has your name on it. The delivery contract, the API shape the CMS promises to hand you, and everything you must assume or verify about it, is the seam where that ownership actually lives. Get sloppy about the contract and you don't find out until a field is missing in production and a page renders blank.

What's actually happening.

Two systems that used to be one.

In a coupled CMS, "fetch the content" and "render the page" are two steps inside a single process. The CMS resolves the incoming URL against its own page tree, looks up the content type for that node, picks the matching template, and produces HTML. Because it's one system, it gets a long list of things for free: the editor's live preview is just the same rendering path run against a draft instead of a published version; in context editing works because the editing UI and the rendering surface are the same surface; personalization can swap content mid render because the render step has direct access to the visitor's session; and link resolution, turning "this page references that page" into a working URL, is trivial, because the CMS already knows every URL in its own tree.

A headless CMS deletes all of that by design. It stores structured content and answers queries over an API, typically REST or GraphQL, and that's the entire scope of what it does. It has no opinion about routing, no rendering path, and often no idea which of your front ends (web, mobile app, kiosk, partner feed) is asking. That is the entire value proposition: one content store can feed many channels, your front end team can ship independently of the CMS vendor's release cycle, and you are free to build the presentation layer in whatever stack fits your team. But every one of those "for free" items from the coupled world becomes a thing your front end must build, and build correctly, because nothing downstream is checking your work.

The delivery contract is the actual object you're designing.

The delivery contract is not the API documentation. It's the set of promises the CMS makes about the shape of the data it hands back, and, just as important, the set of things it does not promise, which your front end must handle defensively anyway. A contract has at least these dimensions, and skipping any one of them is how a lesson five modelling mistake becomes a lesson six production incident:
Required versus optional fields. Rung 2 already taught you that adding a field to a content type does not backfill existing content. In a coupled CMS, a template with a null check catches that quietly. Over an API, a missing field is either absent from the JSON, present as null, or present as an empty string, and which one happens depends on the vendor, the field type, and sometimes the specific query. Your front end has to decide, per field, what "not there" means and render something sane, or the page breaks silently for every item saved before that field existed.
Reference resolution depth. Rung 5's Article references an Author and a hero Asset. Over an API, does fetching the Article give you the Author's id only, or the Author's full record inline, or nothing until you make a second request? This is usually configurable per query, and if you don't set it deliberately you get either a chatty front end making a cascade of follow up requests, or a bloated response carrying data you didn't need.
Locale shape. Does one API call return the fields for the locale you asked for, or does it return every locale and make you pick? Rung 7 goes deep on locale fallback semantics; here, notice that the shape of the response already commits you to an approach before you've thought about fallback at all.
Ordering and pagination guarantees. If you ask for a content area's list of blocks, is the order in the response the editorial order the editor arranged, or an implementation detail that happens to look stable in testing and silently reshuffles later? Don't assume; verify.
Draft versus published separation. The public delivery path and the authoring/preview path are, at minimum, logically separate queries, sometimes literally separate API endpoints or separate auth scopes. Rung 4 called preview a security boundary rather than a feature; over an API that boundary is not automatic, it's a decision you make explicitly about which token, which endpoint, or which query parameter is allowed to see unpublished content.

None of this is a criticism of headless platforms, every vendor documents its own answers to these questions. The point of this rung is that in a coupled system you can afford to not know the answers, because the coupling absorbs the ambiguity for you. In a headless system, not knowing the answer is a bug waiting for the first piece of content that violates your unstated assumption.

The diagram: same request, two very different amounts of work.

Every box on the coupled side is the vendor's problem. Every box on the headless side, including the diamond, is yours, you wrote the route table, you wrote the fetch, you decided what happens when the contract question has no clean answer, and you wrote the render path twice (once for published, once for preview) because nothing forces those two paths to agree unless you make them agree.

Preview is where the contract gets tested hardest.

Rung 4 established that preview is a security boundary: an authenticated editor must see unpublished content rendered exactly as it will appear live, while the public path must never be able to reach that same unpublished content. In a coupled CMS this mostly falls out of the architecture, one render path, gated by who's asking. In a headless setup you build two things that must behave identically except for which version of the content they fetch, and you build the gate yourself.

Two things to notice in that sequence. First, the preview token is not decoration, it's the entire security boundary, and it lives in your front end's code, not the CMS's. If your public route handler ever reads that token from a query string it forgot to strip, you have a draft content leak. Second, "must match production styling exactly" is doing a lot of work in that diagram. If the preview render path and the published render path are two different code paths, which they often are, because preview needs draft aware fetching, they will drift apart the moment someone fixes a bug in one and forgets the other. The fix that avoids this is to make the only difference between the two paths be which query runs; everything downstream of the fetch, layout, components, styling, should be one shared render path, not two.

Coupled systems aren't actually "not headless".

It's tempting to draw a hard line, coupled CMS on one side, headless CMS on the other, but that line doesn't hold up in 2026. Most serious coupled platforms also expose a delivery API alongside their rendering path, precisely so you can build a decoupled front end when you want one while keeping the authoring experience the coupled platform is good at. That means "headless" is really a spectrum of how much of the delivery contract the platform still owns for you, not a binary choice you make once per project. A team can run a coupled authoring experience and still consume that same content over an API for a mobile app, while the website itself keeps using the built in rendering path. The delivery contract discipline in this lesson applies the moment any consumer of your content goes through an API instead of through the platform's own render path, even if that platform also, elsewhere, renders HTML for you.

Know each platform by its defining idea, not its marketing page.

You don't need to memorize a feature matrix for every headless vendor. You need one sharp fact per platform that tells you what its architecture actually optimizes for, because that fact predicts where its delivery contract will be strong and where you'll have to do the work yourself.
A document store headless CMS built around a structured content repository and a purpose built query language optimizes for flexible, nested queries against arbitrary document shapes, powerful, but it means your contract questions (depth, shape, locale) get answered in that query language, and you need to actually learn it rather than treat it like generic REST.
A platform that recently changed how it addresses individual records (moving from a numeric ID to a different kind of stable identifier) is a reminder that even the identity of a content item is part of the contract, and it can change between major versions in ways a simple find and replace cannot fix, some of that migration work is unavoidably manual.
A platform that generates its admin UI, its API, and its query layer from one schema definition in your own codebase optimizes for keeping your model, your API and your front end types in lockstep, the tradeoff is that the CMS becomes part of your deployable application rather than an independent service you point multiple apps at.
An API first SaaS platform whose delivery API added the ability to publish independently per locale is telling you something concrete about its contract: publishing is not a single global on/off switch, and your front end needs to know that a page can be "published in English, still draft in German" as a real, expected state, not an edge case.
A platform that ships a typed schema for its delivery API, generated per content type, is handing you a contract you can check at compile time instead of discovering at runtime, worth treating as a meaningfully different, stronger guarantee than "here's some JSON, good luck."
A coupled platform's own delivery API product is a useful proof that the spectrum framing is real: the same vendor sells you the fully coupled experience and a bolt on (or bundled) API layer, and which one you're actually depending on for a given consumer is a decision, not a default.

The specifics of which vendor does which of these, version numbers, exact endpoint names, current pricing and licensing status, move fast enough that this lesson deliberately doesn't pin them down. Verify against current documentation before you build against any of it. What doesn't move is the underlying question each of those defining ideas answers: how much of the delivery contract has this platform already decided for me, and how much is still mine to write down?

The workflow (copy this).

Run this whenever you're deciding whether to go headless for a project, or whenever you're handed an existing headless setup and need to know what you actually own.

Step 1. Pick one real content model, small. One entity type (an Article, a Product, whatever rung 5 taught you to model as a thing, not a page), one reusable block from rung 3 (a call to action, a promo), and one locale. Resist the urge to model something bigger; the exercise only works if you can hold the whole model in your head.

Step 2. Build it in a coupled CMS and render one page. Note everything you got without writing it: routing, the editor's live preview, in context editing, link resolution between the Article and anything it references.

Step 3. Build the identical model in a headless CMS. Same fields, same block, same locale. Don't add anything the coupled version didn't have.

Step 4. Build a minimal front end against the headless API. At minimum: a route handler, a fetch against the content API, a render of the fields, and resolution of any reference (the block, any linked content) into working output. Do not skip preview, build a second path that fetches drafts and gate it behind something a public request can't supply.

Step 5. Write down the delivery contract you actually depended on. For every field you rendered, note: is it guaranteed present? What happens if it's missing? For every reference, note: how deep did you resolve it, and what would happen with one more level of nesting? For the locale, note: what happens if this content has no variant in that locale, you may not know yet (that's rung 7), but note that you don't know.

Step 6. Produce the artifact, the side by side capability list described below.

Produce the artifact.

The deliverable is a short, honest table: everything the coupled build got automatically, against what the headless build required you to write. Below is a worked example for the small model this lesson keeps using, one Article, one CallToAction block, one locale (English), to show the shape the real exercise should take. Fill in your own specifics; a copy of this table with the vendor names swapped is not the artifact, a table built from your own build is.

Read the last two rows carefully: the artifact isn't an argument that headless is strictly more work. It's evidence for the actual tradeoff, headless front loads work into things you build once (routing, preview, reference resolution) and then reuse across channels, while coupled defers that work by keeping you inside one system, at the cost of that system owning your rendering, your runtime and your release cadence. Your finished table should let you say, in one sentence per row, exactly which side is paying for which capability, because that's the sentence you'll need at rung 10 when you defend a platform choice.

Pitfalls.

Pitfall 1: Treating "it worked in my test content" as proof the contract is solid.
Test content is almost always complete, every field filled in, one locale, no legacy items from before a schema change. Production content is not. The contract failure that ships is always the field that's been optional since a migration eighteen months ago, tested against content created yesterday.
Fix: Deliberately test against an item missing every optional field, and against an item created before your most recent schema change, before calling the front end done.

Pitfall 2: Building preview as an afterthought, as a second render path that isn't actually the same code.
It's tempting to hack preview together late, a quick page that fetches the draft and reuses "most of" the production markup. "Most of" is exactly where the drift starts, and drift here means editors stop trusting preview and start publishing to check, which defeats the entire point of having a lifecycle (rung 4).
Fix: Design the fetch layer so the only code that differs between preview and production is which query you run, draft versus published. Every layout, component and style downstream of that fetch should be identical code, not a parallel copy.

Pitfall 3: Assuming reference resolution depth is free or automatic.
A response that includes an Author's full record inline feels convenient until the Author record grows a dozen fields you don't render, or until a circular reference (an Article referencing a Topic that lists its own top Articles) resolves infinitely and someone has to cap the depth.
Fix: Decide reference depth deliberately per query, verify it against the vendor's actual behavior rather than the first response you happened to get, and cap anything that could recurse.

Pitfall 4: Not versioning your assumptions about the contract.
A CMS vendor changes how a field is represented, or how an identifier is addressed, between major versions. If your front end was written against undocumented assumptions rather than the vendor's stated guarantees, that change breaks you silently, no compile error, just a page that renders wrong in production.
Fix: Where the platform offers typed schemas or a formal contract for its delivery API, use them, and treat any behavior you're relying on that isn't in that formal contract as a liability, not a convenience.

Pitfall 5: Forgetting the public fetch path can never accept preview credentials.
The most damaging headless bug in this category is a preview token or draft content flag that leaks into the public route, either because a query parameter wasn't stripped, or because a "just for testing" shortcut left a debug flag reachable in production.
Fix: Make the public path structurally incapable of requesting draft content, a different endpoint, a different auth scope, not a runtime if that a future change could flip. Rung 4's framing holds here exactly: preview is a security boundary, and boundaries should be enforced by structure, not convention.

Pitfall 6: Under estimating link resolution because it "just worked" in the demo.
In a coupled CMS, every reference between content items resolves to a working URL automatically, because the CMS owns the whole tree. In headless, resolving "this Article references that Author" into an actual is code you write, and it's easy to get right for one reference and quietly wrong the moment a reference points at content in a different locale, or content that's been unpublished.
Fix: Write the link resolution logic once, centrally, and explicitly decide what it does when the target is missing, unpublished, or in another locale, don't let each component that happens to render a link reinvent that decision differently.

Pitfall 7: Picking headless because it's the modern default, without a front end team that can absorb the bill.
Rung 6's honest summary is that headless hands back routing, layout, preview, link resolution and every integration seam as code you permanently own. A team without the front end capacity to build and maintain that is not getting freedom from the choice, it's getting a smaller, worse maintained version of what the coupled platform would have given them for free.
Fix: Before choosing headless, do the exercise this lesson's artifact demands, honestly, and read the "who owns this" column against your actual team's staffing, not against the vendor's marketing page.

Terms used.
Coupled CMS, A CMS where the authoring application and the delivery application are the same system: it resolves routes, renders HTML, and gives you preview, in context editing and link resolution as inherent behavior of that single system.
Headless CMS, A CMS that stores and serves content over an API and renders nothing. Routing, layout, preview and link resolution become the responsibility of whatever consumes the API.
Delivery contract, The set of promises a content API makes about the shape of its responses (which fields are guaranteed, how references resolve, how locale is represented, how draft and published content are separated) plus everything it doesn't promise that a consumer must handle defensively anyway.
Content API, The interface (commonly REST or GraphQL) through which a headless CMS exposes stored content to any consumer. The specific shape and query language differ by vendor; verify current documentation rather than assuming REST conventions apply universally.
Reference resolution depth, How far a query follows references between content items before stopping, whether a fetched item includes only the identifier of what it references, or the full referenced record inline, or something in between. An under specified depth produces either chatty follow up requests or bloated, over fetched responses.
Preview mode, The authenticated path that lets an editor fetch and render unpublished (draft) content. In a headless setup this is a separate, deliberately gated fetch path that must be kept behaviorally identical to the public render path except for which content version it retrieves.
Link resolution, Turning a reference between content items into a working URL. Automatic in a coupled CMS because the platform owns its own page tree; code you write yourself in a headless setup.
Draft versus published separation, The requirement that a public request can never retrieve unpublished content. In a headless system this is enforced by which endpoint, token or auth scope a request uses, not by a runtime check that could be bypassed.
Headless spectrum, The recognition that "headless" is not a strict binary: many coupled platforms also expose a delivery API, and many "headless" builds still lean on platform provided tooling. The real question per project is how much of the delivery contract the platform has already decided for you.

Going deeper.

Read: Pick one headless platform's current API reference and one coupled platform's current delivery API reference, and read only the sections describing field nullability, reference resolution and draft/preview access. That narrow slice tells you more about the real delivery contract than any feature comparison page will.

Practice: Take the artifact table from this lesson and extend it with a second locale and a broken reference (an Article whose Author was deleted). Watch what actually happens in both builds, the coupled build likely degrades gracefully because the platform has opinions about dangling references; the headless build's behavior is entirely a function of code you did or didn't write.

The connection to the next rung: This lesson assumed one locale and clean media references to keep the contract legible. Rung 7 (./L07 localisation media and assets.md) removes both simplifications at once, it's where the delivery contract you just designed has to answer "what do I return when the German variant doesn't exist" and "what exactly is an asset, structurally, once it's more than a file." Rung 8 (./L08 delivery caching and invalidation.md) then asks the question this lesson deliberately deferred: once your front end is fetching over an API instead of receiving rendered HTML, where does caching live, and what invalidates it when an editor publishes. Both rungs assume you can already state, precisely, what your delivery contract promises, which is exactly what this lesson's artifact forces you to write down. For the underlying data modelling judgment this lesson depends on, see rung 5 (./L05 content modelling as data modelling.md) and the full concepts route in./concepts.md.


Part 11. Localisation Media And Assets.

Localisation, Media, and the Assets Nobody Budgets For.
The two subsystems that eat project timelines: language variants, tree strategy and fallback semantics; and assets as metadata plus derivatives plus rights.

Tier: Advanced
Lesson handle: content management systems/L07 localisation media and assets

Intuition.

Picture a restaurant chain rolling out a new menu. Corporate designs it once, in English, with photography, prices and descriptions. Now it has to appear in forty stores across six countries. The naive plan is "translate the menu." But translating the words is the easy 20%. The hard 80% is: does the Tokyo store get its own menu that a local manager can rearrange, or does it get a locked copy of the corporate menu with only the words swapped? What happens on day one, in the gap between "corporate approved the new dessert" and "the Japanese translation is back from the translator", does the Tokyo menu show the dessert in English, hide it entirely, or show yesterday's dessert? And the photography, who resizes it for the physical menu board versus the app versus the printed flyer, who checks that the stock photo licence for that beautiful ramen shot didn't expire last March, and who notices when it does?

That is localisation and media, in miniature. Every CMS project budgets for the CMS. Almost none budget properly for "what happens when this exists in more than one language" or "what happens to the picture after someone uploads it." Both get treated as afterthoughts, a checkbox for "multi language support," a folder called, and both turn out to be entire subsystems with their own state machines, their own failure modes, and their own ways of embarrassing you in production. This lesson is about taking them as seriously as you took the content model in rung 5 and the delivery contract in rung 6, because structurally they are the same kind of problem: data that looks simple until a second consumer, a second market, or a second point in time needs something different from what you gave the first one.

What's actually happening.

Localisation is two problems wearing one word.

The word "localisation" gets used for one feature checkbox, but it is actually two separate engineering problems that happen to ship together.

Problem one: translating content. A content item, an article, a product description, a navigation label, needs to exist in more than one language. This is a content structure question: where does the German version of this article live, relative to the English one?

Problem two: localising the site. URL patterns, date and currency formats, right to left layout for Arabic or Hebrew, market specific navigation trees, legal disclaimers that differ by jurisdiction, and whether markets can publish on their own schedule or must wait for a synchronized global release. This is a system behaviour question: does the site itself act differently per locale, independent of what any single piece of content says?

Conflating the two is how localisation projects blow their estimates. Translating a paragraph is a translation workflow problem. Deciding that the French site needs an entirely different navigation because French retail law requires different disclosures is an information architecture problem, and it can double the size of the content model. Ask which one you are solving before you scope either.

Shared tree versus separate tree.

For problem one, translating content, the CMS gives you a structural choice that has almost nothing to do with language and everything to do with how the page tree (rung 1) behaves across locales.

Shared tree, many language versions. There is one node in the content tree per logical page. That node holds N language variants, one per locale, as siblings or facets of the same item. Moving the page, restructuring the tree, or adding a new section happens once, and every locale inherits the structural change automatically. The practical win: "what's missing in German?" is a query you can actually run, because German either has a variant on that node or it doesn't. The practical cost: markets cannot restructure independently. If the German market genuinely needs a different navigation order, they cannot have it without either fighting the shared structure or getting an exception mechanism bolted on.

Separate tree per locale. Each locale gets its own independent content tree, its own hierarchy, its own set of pages, editable and reorganizable without touching any other locale. The practical win: markets that are structurally different (different legal entities, different product catalogs, different navigation needs) can actually diverge. The practical cost: keeping locales in sync becomes a manual, auditable, frequently neglected process. Nothing stops the Japanese tree and the English tree from silently drifting apart until nobody can say with confidence what "the same page" even means across them anymore.

Neither is correct in the abstract. A global brand with tightly controlled messaging wants shared trees, because divergence is the failure mode it's trying to prevent. A multinational operating through semi autonomous regional teams wants separate trees, because forced convergence is the failure mode it's trying to prevent. The mistake is not picking wrong, it's not picking on purpose, and discovering the default two years in when a market needs to diverge and can't, or two markets have silently diverged and nobody noticed.

Fallback semantics: the question you must ask, not assume.

Here is the failure mode that ships an embarrassing page to real users: an editor publishes a new article in English. Nobody has translated it into German yet. A German visitor requests that page. What happens?

There isn't a universal answer, and every CMS vendor makes its own choice, sometimes configurably, sometimes not. The possibilities, roughly in order of how surprising they are to a team that never asked the question:
Serve nothing / 404. Honest, but it means a German visitor following a shared link sees an error instead of content that plainly exists in some language.
Serve the fallback language wholesale. The German visitor sees the whole page in English. Not ideal, but at least it's coherent, every field is in the same language.
Serve a partially fallen back item. Some fields (say, the title, which got machine translated automatically) are in German, and other fields (the body, which needs a human translator) are still in English. This is the dangerous one, because it looks like a bug even when it's the system working as designed, a page that's half German and half English reads as broken to the visitor and as "did we forget to finish this?" to a stakeholder who screenshots it.
Serve nothing for that field, leaving a visibly empty region on an otherwise rendered page. Worse than the above in a different way: a hero image with no caption, a product card with no description.

The rule that follows: verify fallback behaviour explicitly, per vendor, before launch, do not assume it. This is not a detail to leave to default configuration. Decide, on purpose, which of the above your business can tolerate, and confirm the platform actually does that (rather than what you assumed it does) by testing the specific case: publish in one language, deliberately leave a second language variant absent, and look at what a visitor in that locale actually receives.

Localising the site itself.

Separately from any single piece of content, the site as a system needs to behave per locale. URL structure is the first fork in the road, do all locales live under one domain with a language segment, do they get subdomains, or entirely separate domains per market? That decision touches SEO, cookie and session scoping, and CDN configuration, and it is expensive to reverse once search engines have indexed the old structure.

Formats need to differ, dates, currency, number separators, address formats, which is a solved problem in most application frameworks but still has to be wired through the CMS's rendering path consistently, not patched in ad hoc per template. Right to left layout for Arabic or Hebrew is not a CSS flip; it is a design and template concern that has to be planned for, not retrofitted, because mirroring an entire page layout touches every component that assumes left to right flow.

And markets frequently need to publish independently. A German market manager needs to be able to schedule and publish the German variant of a page without waiting on, or accidentally triggering, a publish of the English variant. This sounds obvious until you notice how many content models couple "publish this item" to "publish every language variant of this item" because it was the easier thing to build. Locale independent publishing is a real feature that has to be designed in, not a side effect you get for free from having multiple locales.

Media is a data modelling problem wearing a file upload costume.

The instinct when someone says "media library" is to think of a folder of JPEGs. That instinct is the whole mistake. An asset is not a file. An asset is:
a binary (the actual image, video or document bytes),
metadata describing it (alt text, caption, credit line, tags, focal point for smart cropping, rights expiry date),
a set of derivatives (the same source image resized, cropped and re encoded for a dozen different placements, hero banner, thumbnail, social share card, print),
and a rights and approval story (who licensed it, from whom, until when, and for which uses).

Treat it as "just a file" and you get a folder full of unlabelled JPEGs that nobody can search, that get reused past their licence expiry because nothing flagged it, and that ship differently cropped and inconsistently sized across every placement because each template generated its own ad hoc derivative with no shared source of truth.

Walk through the questions that "just a file" cannot answer, because they are the ones that actually cost a project time:

Where does the binary live, and who generates derivatives? Some platforms generate image derivatives on demand at request time and cache the result; others generate a fixed set at upload time. On demand is flexible, a new placement doesn't require reprocessing the whole library, but it means the first request for a new size pays a generation cost, and that has to be cached somewhere in the delivery chain (rung 8's problem, arriving early).

Who owns alt text, and is it enforced? Alt text is accessibility critical and SEO relevant, and it is exactly the kind of field that gets skipped under deadline pressure unless the platform makes it required or at least visibly flagged as missing. A media library with a 40% alt text completion rate is not a media library with a minor gap, it's an accessibility liability with a number attached.

What happens when a licence expires on an image that's live in forty pages? This is the question that separates a folder from a system. If rights metadata exists and is enforced, the platform can flag or pull the asset automatically and tell you every page that needs a replacement. If rights live in someone's spreadsheet, the answer is "nothing happens until legal notices it," which is the expensive way to find out.

Is a derivative cached, and by whom? If derivatives are cached at the edge, replacing the source image doesn't retroactively fix already cached derivatives without an explicit purge, which means "I swapped the photo" and "the swap is live everywhere" can be separated by however long the cache TTL is, and nobody notices until someone screenshots the stale one.

The DAM threshold.

None of the above requires a dedicated Digital Asset Management system to answer, a CMS's built in media library can, in principle, model all of it. A DAM earns its keep specifically when the volume of assets, the rights exposure, or the number of consuming channels grows past what ad hoc tagging in a media folder can track. If marketing produces a handful of hero images a month for one website, a media folder is fine. If a company licenses stock photography at scale, publishes to a website, an app, a partner feed and a print catalog, and has a legal team that cares about licence violations, the metadata is now the product, and a media folder that treats metadata as an afterthought will eventually cost more in legal exposure or broken pages than the DAM would have cost in licensing fees.

One platform specific deployment fact worth knowing precisely because it constrains architecture, not because it's a general rule: an embedded DAM offering can depend on separate SaaS identity and AI services that are only available in SaaS or managed cloud deployments, not on premises. If your organisation runs on premises for compliance or contractual reasons, verify this dependency before assuming the vendor's DAM module is available to you at all, it is exactly the kind of constraint that surfaces during implementation, not during the sales conversation.

The workflow (copy this).

A repeatable sequence for adding a second locale and a real asset workflow to an existing model, in the order that actually surfaces the hard questions before launch rather than after.
Decide the tree strategy before you add a single translated word. Shared tree with language variants, or separate tree per locale? Write down the reason, tied to whether markets need to structurally diverge. This decision is expensive to reverse once content exists, so make it first.
Add the second locale to one real content type, not a throwaway test type. Translate every field, including ones easy to forget: image alt text, meta descriptions, URL slugs, call to action labels inside blocks.
Deliberately create the gap. Publish the primary locale version of a page. Do not create the second locale variant. Request that page as a visitor in the second locale and record exactly what comes back, 404, full fallback, partial fallback, empty fields. Do not guess this; test it.
Write down the fallback behaviour as a decision, not a discovery. If what you observed in step 3 is unacceptable, find the configuration that changes it, or plan editorial process (e.g., "nothing publishes in the primary locale until the second locale is at least placeholder translated") to prevent the gap from ever being visible.
Decide who translates and when in the actual editorial pipeline, professional translators, in house bilingual staff, machine translation as a first pass with human review, or a translation management vendor integrated via webhook. This is a workflow rung 4 problem wearing localisation clothes: it's another approval gate, and it has the same cost versus rigour tradeoff.
Model one asset properly, not as a bare file reference. Add fields for alt text, credit, and a rights expiry date even if your platform doesn't enforce them yet, the field existing is what makes the audit possible later.
Trace where a derivative gets generated and cached. Upload an image, request it in two different placements (e.g., thumbnail and hero), and find out whether that happened on demand or was pre generated, and where the result is cached. If you can't answer that from documentation, answer it by observing response headers and timing on first request versus second.
Simulate a rights expiry. Set the rights expiry date on a test asset to yesterday. Does anything happen, a flag, a report, an automatic unpublish, or does the asset keep serving silently? Know the answer before a real licence lapses on a real live asset.
Document who is notified of both, a missing translation and an expiring licence, and confirm that notification actually fires, rather than assuming a dashboard nobody checks counts as "we'll catch it."

Produce the artifact.

Add a real second locale and a real asset workflow to an existing content model before launch, and produce a short document, half a page is enough, that states:
Tree strategy, and the one sentence of reasoning behind it (shared tree or separate tree, and why).
Fallback behaviour, observed by actually testing the gap (step 3 above), not assumed from a settings screen.
Who translates, and at what point in the lifecycle, before publish, after publish with a visible gap, or gated so nothing goes live in one locale until the others are at least placeholder covered.
Where image derivatives are generated (on upload or on demand) and where they're cached, along with what happens when the source image changes, does the old derivative keep serving until a cache expires or is purged?
What happens when a licence expires on a live asset, an actual observed behaviour, not a hope.

This mirrors the concepts.md handle for this rung directly: the point is not to read about these subsystems but to make the platform show you its actual behaviour, because both localisation and media are exactly the areas where documented behaviour and actual behaviour diverge most often.

Pitfalls.

Assuming fallback behaviour instead of testing it. This is the single most common and most embarrassing mistake in this rung. A stakeholder asks "what happens if a translation isn't ready," someone answers confidently based on how they assume the platform works, and the actual behaviour, discovered in production, is different and worse. Test it before launch, every time, on every locale aware platform, because the answer is vendor specific and sometimes configuration specific within one vendor.

Coupling publish across locales by accident. If "publish" on a shared tree item defaults to publishing every language variant at once because that was the path of least resistance during setup, a market that isn't ready gets pushed live anyway, or a market that IS ready gets blocked waiting on one that isn't. Confirm independent publishing works before you need it to, not when a market manager is asking why they can't ship without German being ready.

Treating alt text as optional metadata instead of a required field. It degrades silently, nothing breaks, no error appears, the page just becomes less accessible and worse for search, one asset at a time, until an accessibility audit or a legal complaint surfaces the accumulated debt.

Letting rights metadata live outside the CMS. A spreadsheet tracking licence expiry dates, maintained by a person who might leave the company, is not a rights management system, it's a countdown timer nobody's watching. If the platform has a field for it, use the field. If it doesn't, that gap is worth raising before the DAM versus folder decision, not after.

Confusing "translated" with "localised." Swapping the words without addressing date formats, currency, right to left layout or market specific navigation produces a site that reads correctly sentence by sentence and is subtly wrong as a whole, a US format date on a German page, a navigation order that makes sense for an American shopper and not a German one.

Assuming a cached derivative updates itself when the source image changes. Swapping a source image and confirming success by looking at the media library (which shows the new image) instead of the actual delivered page (which may still be serving a cached old derivative) is how a corrected photo appears to be live while the public is still seeing the mistake.

Sizing the DAM decision on features instead of volume and risk. A DAM's value is proportional to how much metadata and rights exposure exist to manage. Buying one for a five image marketing site is overhead with no payoff; running a high volume, multi channel, rights heavy media operation out of a bare media folder is the opposite mistake, discovered exactly when a licence violation or an unfindable asset costs real money.

Terms used.
Locale, a language and region pairing (e.g., de DE versus de AT) that a CMS can serve distinct content or formatting for; broader than just "language."
Language variant, a per locale version of a single logical content item, as distinct from a wholly separate content item.
Shared tree, one content hierarchy where each node carries multiple language variants as facets of the same item.
Separate tree per locale, an independent content hierarchy per locale, editable and structurable without affecting other locales.
Fallback, the behaviour the delivery layer exhibits when the requested locale's variant of a content item doesn't exist: 404, full fallback to a default locale, or field level partial fallback.
Right to left (RTL) layout, a page layout mirrored for languages like Arabic and Hebrew, which is a design and template concern, not a pure stylesheet flip.
Asset, the combination of a binary file, its metadata, its generated derivatives, and its rights record; not simply "the file."
Derivative, a resized, cropped or re encoded version of a source asset generated for a specific placement.
Focal point, a marked coordinate on a source image used to guide automated smart cropping so subjects aren't cut off in a derivative.
Rights / licence expiry, the date after which an asset's usage licence no longer permits it to be served, and the metadata field (when present) that tracks it.
DAM (Digital Asset Management), a dedicated system for managing assets and their metadata, rights and derivatives at a scale or risk level a plain media folder cannot track reliably.

Going deeper.

This rung deliberately does not re teach translation workflow, internationalisation fundamentals, or general file upload handling, those live in their own guides./i18n l10n/ index.md for the localisation fundamentals, and./file uploads and media/ index.md for file handling in general. What this lesson covers is the CMS specific shape those subsystems take: how they interact with the page tree, the content model, and the publishing lifecycle.

Read next./L08 delivery caching and invalidation.md, where the "cached derivative didn't update" pitfall above turns out to be a special case of a much bigger problem, the invalidation chain a publish has to traverse, and everywhere in that chain a stale copy can silently keep serving.

For the content modelling discipline that makes an asset's metadata fields the right ones in the first place, see./L05 content modelling as data modelling.md and the underlying data modelling guide at./data modeling/ index.md.


Part 12. Delivery Caching And Invalidation.

Delivery, Caching, and Invalidation.
Fast without stale: the invalidation chain a publish must traverse, cache keys that match real variance, and where personalisation breaks the cache deal.

Tier: Advanced
Lesson handle: content management systems/L08 delivery caching and invalidation

Intuition.

Picture a restaurant with a printed menu board out front, updated by hand each morning, and a kitchen that actually decides what's available. Most days the board and the kitchen agree, and the board is genuinely useful, customers glance at it instead of walking in and asking the chef directly, which would grind the kitchen to a halt if everyone did it for every order. The board is a cache: a cheap copy of an answer, held somewhere fast to reach, so the expensive source doesn't get hit for every single question.

Now picture the day the kitchen runs out of the salmon. Someone has to walk outside and cross it off the board. If they forget, or if they cross it off the wrong board (there's one by the door and one on the sidewalk, and only the door one gets updated), a customer orders salmon, sits down, and waits for a dish that is never coming. The board isn't wrong because caching is a bad idea, it's wrong because updating the board is a separate, fallible step from updating the kitchen, and nobody built a reliable way to make the second thing always trigger the first.

That is caching and invalidation in one sentence: caching is easy, staying honest about staleness is the entire discipline. A CMS makes this sharper than almost any other system, because the thing that changes, content, changes at the hands of a person clicking "publish," not at the hands of a deploy pipeline you control end to end. The publish is the moment the kitchen changed. Everything after that is a chain of boards that need updating, and the chain is only as good as its worst maintained board.

The second piece of intuition is about who the board says the dish is for. A generic "today's specials" board can be one board for everyone. But if the restaurant has a loyalty program that shows different specials to gold members, one board can no longer answer the question, you need either a board per membership tier, or a board that says "specials, personalised at your table," which means someone has to do that work fresh for every table, which is the opposite of caching. That tension, one shared cheap answer versus many correct expensive answers, is where personalisation and caching go to war, and reconciling it is the real architecture decision at this rung, not which vendor's purge API you call.

What's actually happening.

Why CMS traffic is a caching dream, until it isn't.

Content managed sites have a traffic shape that makes caching look almost free: a handful of editors write, thousands or millions of anonymous visitors read, and the same page gets requested over and over with no per request variation for most of those visitors. That read heavy, low write, high repeat request pattern is exactly what caching is built for. It's why CMS backed sites are, by default, fast, you're rarely computing the same page twice for the same visitor population, you're computing it once and handing out copies.

The mechanics of how a cache works, TTLs, LRU eviction, cache aside versus write through, the general vocabulary, belong to caching as a subject on its own, not to CMS work specifically; see./caching/ index.md for that foundation. What's specific to a CMS is the shape of the invalidation problem, because a CMS doesn't invalidate on a schedule or on a TTL alone, it invalidates on an event: someone clicked publish, and every copy of the old truth downstream of that click is now wrong until something tells it so.

The invalidation chain, and why it's a chain.

A single publish click can touch several distinct caching layers before a byte reaches a browser, and each layer is a separate system with its own state, its own trigger mechanism, and its own failure mode.

Walk that diagram from left to right and notice what kind of thing each arrow is. is a database write, durable, transactional, the part everyone tests. Everything after is a notification fanning out to systems that were never in the same transaction as the publish. A search index has to be told to reindex. A delivery application's in memory or distributed object cache has to be told which keys are now stale. A CDN has to be told which URLs, or which tag, if the CDN supports tag based purging, no longer represent current content. None of those three downstream systems know the publish happened unless something tells them, on purpose, and that "something" is usually an event, a webhook, or a queue message that can be dropped, delayed, retried into duplication, or delivered to a listener that's temporarily down.

This is why the invalidation chain is worse than the sum of its parts. A cache with a five minute TTL and no explicit invalidation is honestly bad, but it's honest about being bad, you know staleness tops out at five minutes. A cache with explicit invalidation that silently fails one time in a thousand is worse in practice, because nobody is watching for it, editors have been told "publish updates the site immediately," and the one time in a thousand it doesn't, an editor spends an hour convinced the CMS ate their change, files a ticket, and the ticket says "CMS is broken" when the actual defect is three systems downstream in a purge call that timed out and nobody logged it.

Diagnostic instinct worth building now: when a publish "didn't take," the content store almost always has the right answer already, the promotion in the database succeeded. The bug lives in the chain of arrows after it. Trace the chain, don't re interrogate the editor about whether they really clicked publish.

Cache keys must match real variance.

A cache is a lookup table: some key maps to some stored response. The entire correctness of a cache rests on the key describing every dimension the response actually varies along. Get this wrong in either direction and you have a bug, just two very differently shaped bugs.

Under key it, say, cache by URL alone when the response also depends on locale, and you'll serve German copy to a French visitor the first time both requests land on the same cache entry. Under key it around authentication state or personalisation segment, and you serve one logged in user's personalised or entitled content to a completely different visitor. That second case isn't a performance bug, it's a privacy incident, and it's the single most consequential mistake to avoid at this rung: when in doubt about whether a dimension belongs in the key, put it in the key. A slightly diluted cache hit rate costs money. A cross user data leak costs trust, and sometimes costs a breach disclosure.

Over key it, and the failure is milder but still real: you add a dimension to the key that doesn't actually change the response, say, keying by a session ID that has no bearing on a public marketing page, and you've silently multiplied your cache population by however many distinct values that dimension takes. Your hit rate collapses, your origin load climbs back toward what caching was supposed to remove, and the cache becomes, in effect, decoration.

The practical discipline: before a page or endpoint goes behind a cache, list every input that can change its output, not every input you intend to vary it by, every input that actually can. Query parameters that toggle experiments, cookies that carry a segment, an header, a feature flag evaluated server side, each one either has to be in the key, stripped before the cache layer ever sees it, or deliberately and knowingly excluded because the response genuinely doesn't depend on it. "We didn't think about it" is how the leak happens, not "we made the wrong call after thinking about it."

Dependency aware invalidation is the hard part.

Purging by URL is the easy 80% of invalidation: a page publishes, you purge that page's URL, done. The hard 20%, which causes most of the real incidents, is that content in a CMS is rarely self contained. A shared block referenced by forty pages, an author record referenced by every article they've written, a navigation component rendered on every page of the site: publishing any one of these should invalidate everything that composes or references it, not just the item itself.

Naive per URL purging cannot express that relationship at all, because it only knows about the thing that was published, not the graph of things that depend on it. There are, broadly, three ways real systems handle this, and they trade off differently:
A dependency graph, tracked explicitly, that records "page A includes block B" and walks that graph on publish to compute the full purge set. Precise, but it's infrastructure you have to build and keep correct as the content model evolves, a missed edge in the graph is a silent stale page.
Tagging or surrogate keys, where every cached response is tagged with the identifiers of everything that went into rendering it, and a purge targets a tag rather than a URL, "purge everything tagged with block B's ID," and every page that used it falls out of cache regardless of URL. This is the closest thing to a real solution when the CDN or cache layer supports it, but support and exact semantics vary by vendor and by product tier, and must be verified against current documentation rather than assumed, do not design an invalidation strategy around a tagging mechanism you have not confirmed exists and works the way you think for your specific stack.
A short TTL, which sidesteps the problem by simply not trusting the cache for very long. It's honest, it's simple, and it costs you hit rate and origin load in direct proportion to how short you set it. It's a legitimate choice when the dependency graph is too costly to build, not a lesser choice dressed up as a compromise, sometimes it's the right engineering call.

Most real systems end up as a blend: aggressive caching with dependency aware purging for the content that's expensive to compute and widely shared (navigation, shared blocks, anything referenced from many places), and shorter TTLs as a safety net for whatever the purge logic didn't anticipate. The safety net matters because dependency graphs and tag sets are code, and code has bugs, a TTL is the thing that bounds how long a bug in your invalidation logic can serve stale content before it self corrects.

Where personalisation breaks the cache deal.

Everything above assumes a page has one correct rendered form that many visitors share. Personalisation and experimentation break that assumption on purpose, the entire point is that different visitors should see different things. A cache, at its core, is a bet that the same request will produce the same response often enough to be worth storing. Personalisation is a direct attack on that bet.

There isn't a universally correct answer here, because the right placement depends on how much personalisation actually varies and how much fidelity the business needs. There are three broad places the variance can live, and the choice of where is the actual architecture decision, not which personalisation vendor gets purchased.

Cache the shell, hydrate the personalised region client side. The page itself, everything but the personalised slot, stays a single cached artefact with an excellent hit rate. The personalised region is fetched separately, after the shell loads, usually by client side JavaScript calling an API that knows who the visitor is. This gets you the best cache economics by far, at the cost of a visible or layout shifting delay while the personalised piece fills in, and on a slow connection or with JavaScript disabled, that region may not fill in convincingly at all.

Compute variants at the edge, keyed on segment. Instead of one cached page, you cache one page per segment, gold members get one cached variant, everyone else gets another. Fidelity is much better than client side hydration (the whole page, personalised region included, arrives in the first response), but your cache population is now multiplied by the number of segments, and every new segment the marketing team invents is a new multiplier on cache storage and on how often each individual variant gets a cache hit at all.

Bypass the cache entirely for personalised routes. The honest option when personalisation is deep enough that variants would explode: don't cache, compute fresh every time. Perfect fidelity, and it puts the full weight of every request back on the origin, which is fine if personalised traffic is a small slice of total traffic, and a real capacity problem if it isn't.

Experimentation (A/B and multivariate testing) layers one more requirement on top of whichever placement you choose: variant assignment must be stable per visitor, and that assignment has to be part of whatever key or logic decides what gets served. If a returning visitor can get bucketed into a different experiment arm on their second visit because the cache (or the edge logic) didn't preserve their assignment, you are no longer measuring how each variant performs, you're measuring cache behaviour and calling it a controlled experiment. Sticky assignment, usually via a cookie or a deterministic hash of a stable visitor identifier, has to survive whichever caching layer sits between the visitor and the origin, or the experiment's data is not trustworthy no matter how sound its statistics look afterward.

Scheduling is where the lifecycle and the cache finally meet.

Rung 4 drew the content lifecycle as a state machine and noted, almost in passing, that scheduling collides with caching. Here is exactly how. A page scheduled to go live at 09:00 becomes Published in the content store the instant the scheduler fires, the database is correct at 09:00:00. But if a cached copy of the old version has a TTL that extends past 09:00, and nothing in the system explicitly triggers a purge at the scheduled time (as opposed to at the original publish click time, which already happened, possibly days earlier when the schedule was set), the public sees the old page until that TTL naturally expires. The lifecycle's promise, "this page will be live at 09:00", is a promise the delivery path has to actively honour, not something that falls out of the state machine automatically. A scheduled publish needs its own invalidation trigger, fired at the scheduled time, not just at the moment an editor clicked a button.

The workflow (copy this).
Pick one real page on a site you have access to, ideally one that includes at least one shared component (a nav bar, a shared block, a widget pulled from another content item).
Trace the full request path from the CDN backward to the content store. Identify every distinct caching layer in between: CDN/edge, any application level output cache, any object/data cache the delivery app uses to avoid re querying the content store, and the content store itself. Write each one down by name, even if the name is just "whatever Redis instance the app uses."
For each layer, answer three questions in writing: What invalidates it? Who or what triggers that invalidation, a webhook, a queue consumer, a scheduled job, a human? And what happens, concretely, if that trigger silently fails, does the layer eventually self correct via a TTL, or does it stay wrong indefinitely until someone notices and manually intervenes?
Publish a real change to that page, a copy change is enough, and time how long it takes to appear at each layer, if you can observe each layer independently (dev tools cache headers for the CDN, an admin panel or logs for the application cache).
Now trace the shared component specifically. If it's referenced by more than one page, publish a change to it rather than to the page, and check whether every page that includes it actually updates, or only the one you happened to test. This is where dependency aware invalidation either exists or doesn't, and you'll usually find out the hard way if nobody has verified it before.
Write down the cache key for the page, as best you can determine it (headers, cookies, query parameters that appear to be excluded via CDN configuration versus included). Ask explicitly: does this page vary by locale, device, auth state or personalisation segment, and if so, is that dimension actually in the key?

Produce the artifact.

Trace one publish end to end, in writing. For a specific page, produce a short document listing every cache layer between the editor's click and the byte a user receives, CDN, application cache, search/graph sync if one exists, anything else you found in step 2 above, and for each layer, record what invalidates it, who or what triggers that trigger, and what the failure mode looks like if that trigger silently fails.

A strong artifact does two things a weak one won't. First, it distinguishes the database write (the publish, which almost never fails) from the fan out (the notifications to downstream caches, which is where real incidents live), if your trace treats "the CMS" as one undifferentiated black box, go back and separate the layers. Second, it includes at least one honest answer to "what happens if this specific trigger fails silently" that isn't "it would get fixed eventually", name the actual blast radius: how long would a stale page persist, who would notice first, and would they know to look at this layer or would they file it as "the CMS is broken."

If you can also state, for the same page, whether its cache key correctly captures every dimension it actually varies by, and name one dimension you'd have missed if you hadn't been asked, you've internalized both halves of this rung: the invalidation chain, and the key.

Pitfalls.

Treating "the CMS didn't save my change" as a content store bug. The overwhelming majority of the time, the publish succeeded and the content store is correct; the bug is somewhere in the invalidation chain downstream, a webhook that didn't fire, a purge call that timed out, a search index that fell behind. Debugging time is wasted re checking the publish instead of tracing the chain.

Designing around a tagging or surrogate key mechanism you haven't confirmed exists. Purge and tagging capabilities vary by CDN, by product tier, and change over time. An invalidation strategy built on an assumed capability that turns out not to be available (or behaves differently than assumed) fails exactly when it matters most, at scale, in production, during an incident.

Leaving a personalisation or entitlement dimension out of the cache key "because it's rare." A dimension that only affects 1% of traffic still has to be in the key if it changes the response for that 1%, otherwise the other 99% occasionally gets served that 1%'s personalised or entitled content. Rare doesn't mean safe to omit; it means the bug is rare to notice, which is worse.

Assuming a shared block's invalidation "just works" without ever testing it. Publishing a page you're looking at and seeing it update proves the direct path works. It proves nothing about whether every other page that references the same shared block also gets invalidated, that's a different code path (or the total absence of one), and it's usually untested until an editor notices a promo banner is stale on some pages and not others.

Treating a short TTL as an inferior stopgap instead of a legitimate safety net. A short TTL alongside explicit invalidation isn't an admission of failure, it's the bound on how long a bug in the explicit invalidation logic can serve stale content before self correcting. Removing it because "we have proper invalidation now" removes the one thing that limits the blast radius when that proper invalidation has a bug, which it eventually will.

Forgetting that a scheduled publish needs its own invalidation trigger. The database promotion at the scheduled time is not the same event as the original publish click, and if only the click triggers a purge, a scheduled page can go live in the content store and stay invisible behind a stale cached copy until its TTL happens to expire.

Measuring an experiment without verifying assignment stickiness survives the cache. If variant assignment isn't part of what the caching or edge layer keys on, a visitor can flip between experiment arms across requests, and the resulting data describes cache behaviour, not user behaviour, a subtle bug that produces confident looking, wrong conclusions.

Terms used.
Cache, a stored copy of a response, kept somewhere faster or cheaper to reach than the original computation, on the bet that the same request will recur often enough to make storing the answer worthwhile.
Invalidation, the act of marking a cached entry as no longer trustworthy, so a subsequent request recomputes it instead of serving the stale copy.
Invalidation chain, the sequence of distinct caching layers a single publish must propagate through before every downstream copy of the content reflects the new version.
Cache key, the set of request dimensions (URL, locale, device class, auth state, segment, and so on) used to look up a stored response; must include every dimension the response actually varies by.
Purge, an explicit, on demand invalidation of specific cached entries, typically triggered by an event (a publish) rather than by a TTL expiring.
TTL (time to live), the maximum duration a cached entry is trusted before it's treated as stale regardless of whether anything explicitly invalidated it; acts as a safety net when explicit invalidation fails.
Surrogate key / cache tag, a label attached to a cached response identifying the content (or content dependencies) that went into rendering it, allowing a purge to target everything sharing that label rather than a single URL.
Dependency aware invalidation, invalidation logic that accounts for content composed of or referencing other content, so publishing a shared item invalidates everything that depends on it, not just the item itself.
Personalisation segment, a grouping of visitors (by behaviour, membership tier, declared preference, and so on) used to vary content; a segment that affects rendered output must be reflected in the cache strategy, one way or another.
Edge, the layer of infrastructure geographically or logically closest to the visitor, typically a CDN, where cached content is served from before a request ever reaches the origin application.
Origin, the application (and, behind it, the content store) that a cache falls back to when it has no valid cached copy of the requested response.

Going deeper.

This rung took the CMS specific shape of a general subject, the mechanics of caching itself belong to./caching/ index.md, and are worth studying on their own terms once the invalidation chain intuition here is solid. Two threads from earlier rungs converge here: rung 4's content lifecycle only means anything if the delivery path honours it, which is exactly what a broken invalidation chain fails to do; and rung 6's coupled versus headless choice determines how many independently owned systems sit in that chain, a coupled CMS often has fewer hops between publish and cache, while a headless setup routes the same event through more independently versioned systems, each a place the chain can break.
The Content Lifecycle is where the state machine this rung's scheduling section leans on gets its full treatment, revisit it if the publish versus scheduled time distinction wasn't already load bearing in your mental model.
Headless and the Delivery Contract is where the systems this rung's invalidation chain runs through, content API, front end, CDN, were first laid out as separately owned pieces.
Extending the Platform Without Fighting It picks up the seams a platform gives you for hooking into publish events, and the cost of building that plumbing off seam instead.
For the guide's full route and how these ten rungs fit together, see./ index.md and./concepts.md.


Part 13. Extending Without Fighting The Platform.

Extending the Platform Without Fighting It.
Supported seams versus off seam debt, and the upgrade treadmill made concrete through the Optimizely CMS 13 breaking change set.

Tier: Expert
Lesson handle: content management systems/L09 extending without fighting the platform

Intuition.

Think about a rented apartment with a landlord who explicitly allows certain modifications. You can hang pictures using the wall anchors the building supplies, because there are marked stud locations and the lease says picture hooks are fine. You can put up shelving on the track system bolted into the wall in the hallway closet, because that track exists precisely so tenants can add shelves without drilling into anything structural. Those are the sanctioned seams, places the building was designed to be extended, with a contractor standing behind the design.

Now imagine a different tenant who runs a wire through a gap behind the baseboard to power a second outlet, because the outlet placement was inconvenient and this worked. It works fine, until the building does a renovation, opens the wall for a code mandated upgrade, finds a wire nobody documented, and now the "simple" renovation is a rewiring job with an electrician who has to reverse engineer what that wire was even doing. The tenant didn't do anything malicious. They found a gap, and the building let them reach it, and it worked, right up until the day the building changed underneath them.

A CMS is that building. Every platform ships a deliberate, documented, supported set of extension points, the wall anchors and the shelving track, where the vendor has made a promise: build here, and we will carry your code forward across upgrades, or at minimum warn you clearly when we can't. Everything else is reachable but unsupported, internal classes you can subclass because nothing stops you, database tables you can query directly because the connection string is right there, private methods you can invoke via reflection because.NET doesn't actually enforce "private" against a determined caller. That code works. It works today, it may work for years. And then a major version arrives, the vendor renovates a wall they never promised not to touch, and every wire you ran through the gap becomes a debugging session with your name on it.

The skill this rung teaches is not "avoid customizing the platform." Customization is the entire point of buying an extensible system instead of a static site generator. The skill is telling the two kinds of extension apart before you write the code, because that judgment is the only thing standing between a routine minor version bump and a rewrite disguised as an upgrade.

What's actually happening.

The seam is a promise, not a capability.

It is tempting to define "supported extension point" as "anything the API lets me do." That definition is wrong, and it is wrong in a way that costs real money later. A platform's public API surface is much larger than its supported surface, because reflection, internal but not private members, undocumented service registrations, and raw database access are all technically reachable. What makes something a seam is not reachability, it's that the vendor documented it as an integration point, versions it deliberately, and treats breaking it as a breaking change they owe you a migration note for.

On a coupled.NET CMS, the recognizable seams tend to cluster around a handful of jobs the platform explicitly wants you to hook into:
Service registration at startup, dependency injection is how the platform expects you to swap or extend its internals. If there's a documented extension method for registering your own implementation of an interface the platform defines, that's a seam. If you're reaching into the built container after the fact to replace a registration nobody told you that you could replace, that's off seam, no matter how clean the code looks.
Content events, hooks that fire around the content lifecycle (something is about to publish, something was published, something moved, something was deleted). These exist specifically so you can drive side effects, search indexing, cache invalidation, notifications, without forking the publish pipeline itself.
Scheduled jobs, a documented mechanism for recurring background work, so you're not hand rolling a Timer against internal APIs nobody promised would stay stable.
Custom property types and editor UI, the platform expects third parties to add new field kinds and new editing widgets; that's how the ecosystem of plugins exists at all.
Custom routing and URL segment handling, a documented way to teach the platform's router about URL shapes it doesn't know natively.
Search integration, an interface the platform expects you to implement against a search provider of your choice, rather than a hardcoded assumption about which engine is in play.

Every one of those is a seam because the vendor built an interface, documented it, and, implicitly or explicitly, committed to versioning it deliberately rather than letting it drift as a side effect of some unrelated internal refactor.

Content events: the seam with a trap built into it.

Content events deserve their own warning, because they're a supported seam that still punishes the careless. Most content lifecycle systems distinguish between an event that fires during the publish (call it a "publishing" phase, before the transition commits) and one that fires after it (a "published" phase, after the transition is final). The first kind typically runs inside the transaction: it can inspect the content, sometimes mutate it, sometimes cancel the whole operation if something is wrong. The second kind runs after the fact: the publish already happened, and the handler is reacting to something that is now true, not gating whether it becomes true.

That distinction is a seam level design decision by the platform, and it is easy to get backwards. Put slow I/O, an outbound HTTP call to a third party search index, a synchronous email send, a call to a partner API, inside the during handler, and you have just made every editor's publish click block on that I/O. Do it enough times across enough handlers and publishing becomes a coffee break activity, and editors start avoiding it, which quietly defeats the entire cadence decoupling promise from rung 1. The fix isn't to avoid the seam, it's to know which phase you're in and put anything slow in the "after" phase, or better, hand it off to the scheduled job seam so it runs asynchronously.

Off seam code: not malicious, just uninsured.

Off seam code rarely looks reckless while you're writing it. It looks like the pragmatic move. A base class exposes a method that happens to be protected instead of private, so you override it to get behavior the documented extension points don't offer. A content type's underlying storage happens to be queryable directly, so you write a report against the raw tables instead of going through the platform's content API, because it's ten times faster to write and the platform's query API doesn't expose the join you need. A property on an internal class happens to be public because the original author didn't think about it, so you read it via reflection because the supported API doesn't surface that value.

None of that is wrong in the sense of "broken." It's wrong in the sense of "uninsured." The vendor has made you no promise about that surface. It can be renamed, sealed, deleted, or reorganized in any release, not just a major one, because from the vendor's side of the fence, nothing you can see was ever a contract. When it changes, there is no migration guide for it, because nobody on the vendor's side thought of it as a feature they shipped. You find out it broke when your CI fails after an upgrade, or worse, when it silently does the wrong thing in production because the shape changed but the type still compiled.

The third branch in that diagram is worth sitting with. Off seam by necessity happens when the platform genuinely doesn't expose what you need and you have no other path. Off seam by convenience happens when a seam exists, but the off seam route was faster to write, so you took it anyway. The second kind is the one worth catching in code review, because it's pure, avoidable, compounding debt, you paid nothing extra to do it right, and you're choosing not to.

The upgrade treadmill is where the invoice arrives.

Here is the part that makes the seam/off seam distinction more than a taste preference: a major version upgrade is exactly the moment the platform is allowed to renovate anything it never promised to preserve. A well worked example, because it is concrete rather than hypothetical, is Optimizely's move to CMS 13 (GA 31 March 2026; latest EPiServer.CMS.Core at 13.1.1, released 30 July 2026). None of what follows is exotic or edge case, it is the documented shape of what a real major upgrade demands, and every item on it is a place where off seam code gets caught out while seam based code mostly just needs a recompile and a read of the migration notes.
The runtime moved. CMS 13 requires.NET 10. That's not a nuget bump, it changes the target framework, and it cascades into Docker base images and CI/CD pipeline configuration that nobody thinks of as "CMS code" until it's the thing blocking the deploy. Notably, CMS 12 also fully supports.NET 10, and Optimizely directs CMS 12 customers to target it for new projects too, so the runtime move is not itself an argument for or against upgrading to 13, it's simply mandatory groundwork either way, made urgent by.NET 8 and.NET 9 both reaching end of support on 10 November 2026 while.NET 10 is the LTS release.
The package graph was restructured. Packages that used to be bundled were split apart, and packages that used to be separate were folded together, with EPiServer.CMS.Core becoming an umbrella metapackage over the pieces. If your build assumed a particular package brought in a particular assembly transitively, that assumption is exactly the kind of thing that isn't a documented contract, it's an implementation detail of how the packages happened to be organized, and reorganizing it is well within the vendor's rights on a major version.
Where you register services moved. The extension methods you call at startup to plug your own implementations into the container shifted namespace. This is a seam, it's the documented way to register services, so the fix is mechanical: update the using statement, recompile. Compare that to an off seam approach that reached into the container's internals directly; that code has no equivalent one line fix, because there was never a promise about what those internals looked like.
The serialization and DI underpinnings changed. A JSON library swap and a change to which container the platform builds on are the kind of foundational shift that off seam code notices immediately, because anything that depended on a specific serializer's quirks or a specific container's specific behavior around registration order stops behaving the same way, sometimes without throwing an exception, it just silently serializes differently.
Some features were removed outright, not deprecated with warning, not shimmed, gone. If a site built real functionality on top of one of those removed features, that isn't an upgrade task anymore. It's a redesign task, because there is no compatibility seam to lean on; the platform simply stopped offering the capability.
A core architectural concept was superseded. The old way of describing "which site is this request for" was replaced with a different concept entirely, with new interfaces standing in for the old services. Any multi site logic that assumed the old shape takes a direct hit, and, tellingly, this is presented as a documented migration, which is exactly what marks it as a seam that moved rather than a landmine that detonated. You get a map. You still have to walk the path, but you get a map.
A dependency the search feature relied on is no longer supported on this major version at all, and the documented path forward is to reimplement search against a different provider, with a migration SDK offered specifically to ease that transition. That is the platform being honest about a hard boundary rather than leaving you to discover it by trial and error, which is the entire difference this rung is trying to teach you to value.

Notice the pattern across every one of those bullets: the ones that hurt in a predictable, budgetable way are the ones the vendor documented as changing. The ones that hurt in an unpredictable, un budgetable way are the ones nobody promised anything about in the first place, which is precisely the off seam surface. A senior engineer reading a major version changelog isn't asking "how much changed." They're asking "how much of what changed was something I was relying on that I was never promised."

Two upgrade paths through the same changelog.

That diagram is the entire argument for this rung in one picture. Seam based code turns a major upgrade into a checklist you can execute against a document. Off seam code turns the same upgrade into an investigation with no starting point except "the site is broken somewhere."

Brand drift is not the same thing as breaking change.

One more distinction worth making explicit, because it's easy to conflate: cosmetic renaming and structural breaking change are not the same risk. A platform's public facing brand can drift, module URL segments, marketing names, documentation site names, independently of its actual code namespaces. Do not assume that because the brand changed, the code changed underneath it, and do not assume the reverse either. Verify each independently. A global find and replace based on a brand rename, applied to actual namespaces that never moved, is its own kind of self inflicted breakage, one this rung's discipline should also prevent, because it comes from the same root mistake: acting on an assumption about the platform's internals instead of checking what was actually documented as changing.

The workflow (copy this).

This is the audit you're going to run against a real codebase, your own, or one you have access to, before you can trust any estimate of what a major upgrade will cost.
Grep for the platform's extension surface. Search the codebase for every place it implements a platform interface, subclasses a platform base class, registers a service against the platform's DI container, subscribes to a content or lifecycle event, defines a scheduled job, defines a custom property type or editor, or hooks custom routing. Build a flat list, file, line, what kind of extension it is.
For each item, find out whether it's documented. Check the platform's own documentation (not a blog post, not a Stack Overflow answer) for the interface, base class, or event you're extending. If it appears there as an intended extension point, mark it seam. If you can't find it documented as something third parties are meant to build against, even if it technically compiles and runs, mark it off seam.
For every off seam item, write down why it exists. Was there genuinely no supported way to do what you needed (off seam by necessity), or was there a documented seam available and this route was just faster to write (off seam by convenience)? Be honest here, this is the single most useful column in the whole inventory, because it tells you which off seam items are worth the effort to migrate onto a real seam before the next major version forces the question.
Classify content event handlers specifically by phase. For every handler you found in step 1 that hooks a "before" versus "after" lifecycle moment, check what it actually does. Flag any "before" phase handler doing anything that isn't fast and synchronous safe, an outbound network call, a database write to something other than the content being published, anything that could block or fail unpredictably. Those are correctness risks today, independent of any future upgrade.
Pick a real or hypothetical major version upgrade for your platform and read its actual migration notes, end to end, not skimmed. For every seam item in your inventory, find the line in the migration notes that tells you what changed, if anything, and note the mechanical fix. For every off seam item, search the migration notes for any mention of the internal surface you depend on, you usually won't find one, and that absence is itself the data point: it means nobody on the vendor side is tracking whether that surface moved, so you have to test it directly rather than read about it.
Turn the inventory into a cost estimate. Seam items get a bounded estimate, read the note, apply the documented fix, recompile, retest. Off seam items get an unbounded estimate, budget time to run the site against the new version and discover what broke, because there is no document to consult. The ratio of seam to off seam items in your inventory is, in a very real sense, a leading indicator of how expensive your next major upgrade will be, months or years before that upgrade is announced.

Produce the artifact.

The deliverable is the inventory itself, and the estimate it produces: a table of every extension point in a real CMS codebase, classified as seam or off seam (with off seam split into necessity versus convenience), followed by a cost estimate for a named major version upgrade that is derived from that table rather than guessed.

A strong artifact does three things a weak one won't. First, every row cites where the seam/off seam judgment came from, a specific page or section of platform documentation for seam items, and an honest "could not find this documented as an extension point" for off seam items, not a gut feeling. Second, the off seam by convenience rows are called out separately from off seam by necessity rows, because those are different problems with different fixes: convenience items can often be migrated onto an existing seam today, at low cost, before any upgrade forces the issue; necessity items are the ones worth raising with the platform vendor or its community, because they reveal a genuine gap in the supported surface. Third, the cost estimate is visibly derived from counting rows, not asserted, "fourteen seam items, each a documented rename or namespace move, roughly a day; six off seam items, unknown, budget a week per item for investigation and rewrite" is a defensible estimate a project manager can plan against. "The upgrade will probably take two sprints" is not.

If you can also point to one off seam by convenience item in your own inventory and say, concretely, "here's the seam I should have used instead, and here's roughly what it would take to move onto it now, before the next major version makes me do it under deadline pressure", you've internalized the actual point of this rung: the judgment is worth having before the upgrade, not during it.

Pitfalls.

Treating "it compiles against the public API" as proof it's a seam. Public visibility in.NET (or any language) is a compiler enforced boundary, not a vendor promise. A class or method can be public purely because nobody thought to make it internal, with zero intention that third parties build on it. The only reliable signal is documentation: did the vendor describe this as something you're meant to extend? If the answer is "I don't know, I just found it and it worked," treat it as off seam until proven otherwise.

Assuming a minor version is automatically safe and a major version is automatically dangerous. Vendors do sometimes break undocumented surfaces in minor or even patch releases, precisely because those surfaces were never covered by their versioning promise in the first place, semantic versioning is a promise about the documented API, not about literally everything reachable from your code. Off seam code can break on any release. That's exactly why it's the riskier category, independent of which version number changed.

Putting slow work in a "before publish" event handler because it was the first hook you found. Covered above, but worth repeating as a standalone pitfall because it's so easy to fall into: the first event you find in the documentation that fires "when this happens" is not automatically the right one for background work. Check whether it runs inside the operation (blocking, can fail the transaction) or after it (non blocking, reactive) before you decide what belongs there.

Doing a global rename based on a marketing or brand change. When a vendor renames a product, a marketing site, or a URL segment, it is tempting to assume the underlying code namespaces followed along and to do a sweeping find and replace across your codebase to "match." Verify independently whether the actual namespaces, package names, and API surface changed, or only the brand facing name did. Acting on the assumption that they moved together, without checking, is how you introduce a real breaking change into your own codebase that the vendor never asked for.

Treating "no formal end of life has been announced for this version" as "no urgency." A platform vendor declining to announce a hard EOL date for an older major version does not mean the clock isn't running. The runtime underneath it might have its own, entirely separate, published end of support date, and a platform that still runs on an unsupported runtime is a security liability with a date attached, regardless of what the platform vendor itself has or hasn't said about the platform version.

Skipping the inventory because "we don't have that much custom code." The inventory step feels like overhead on a codebase you already know well, so it gets skipped, and the first time anyone actually enumerates the seams is mid upgrade, under deadline pressure, discovering off seam code by watching things fail. The entire value of the inventory is that it happens before the pressure, when you can still make calm decisions about which off seam items to migrate first.

Terms used.
Seam (supported extension point), an interface, base class, event, or hook the platform documents as intended for third party extension, and commits to versioning deliberately rather than letting change as a side effect of unrelated internal work.
Off seam code, code that depends on platform surface (internal types, reflection, raw storage access, undocumented behavior) that was never documented as an extension point, and therefore carries no vendor promise about staying stable across releases.
Off seam by necessity, off seam code written because no supported seam existed for the need at the time.
Off seam by convenience, off seam code written despite a supported seam existing, because the unsupported route was faster or easier to write.
Content events, hooks that fire around the content lifecycle (publishing, published, moved, deleted) so custom code can react to or, in some phases, influence those transitions without modifying the platform's own pipeline.
Before phase handler, a lifecycle event handler that runs during an operation, before it commits, and can typically inspect, mutate, or cancel it.
After phase handler, a lifecycle event handler that runs once an operation has already committed, purely reactive, unable to change what already happened.
Migration guide, vendor published documentation accompanying a version, especially a major version, that enumerates what changed on the documented (seam) surface and how to adapt to it.
Runtime lifecycle, the support timeline of the underlying language runtime or framework a platform runs on, tracked separately from the platform vendor's own version support policy.
Upgrade treadmill, the recurring, ongoing cost of keeping a platform dependent codebase current with the vendor's release cadence, distinct from the one time cost of any single upgrade.

Going deeper.

This rung turned "customizing the platform" from a binary (did it work or not) into a graded judgment call (was it ever promised to keep working), and used a real major version changelog to show what that judgment is worth in practice. The next and final rung is where that judgment feeds into the biggest decision of all, not how to extend a platform, but whether to choose it, and how to defend that choice years later.
Choosing, and Living With the Choice takes the seam/off seam discipline from this rung and applies it at the scale of the whole platform decision, because the cost of a platform, honestly priced, includes exactly this kind of upgrade treadmill, not just the licence fee.
Content Types as Code is where the platform's most heavily used seam, the content type itself, was introduced; the same judgment about what's a promise versus what's an implementation detail applies to how you extend a content type's behavior, not just its shape.
Delivery, Caching, and Invalidation is where content events showed up first, driving cache invalidation; this rung is the deeper treatment of what makes those handlers safe to write.
For the guide's full route and how these ten rungs fit together, see./ index.md and./concepts.md.


Part 14. Choosing And Living With The Choice.

Choosing, and Living With the Choice.
The platform decision defended over years: coupled versus headless honestly, MACH as contested position, migration as a content problem, and true cost of ownership.

Tier: Master
Lesson handle: content management systems/L10 choosing and living with the choice

Intuition.

Picking a CMS is not like picking a text editor. It's like picking which country you're going to become a citizen of. Today's decision is about today's tax rate and today's weather, how nice the editor UI feels in the demo, how fast you can stand up a proof of concept, whether the sales engineer answered your questions. But citizenship isn't a today decision. It's a decision about the legal system you'll be subject to for years, the exit visa process if you ever want to leave, and whether the country's five year plan still looks like a place you want to live when year three arrives and the government has changed. Nobody reads the exit visa rules before they move. Everybody wishes they had, the one time they needed to leave.

That's the posture this rung asks you to hold. Every other rung in this guide taught you how a CMS works, the tree, the content types, the composition model, the lifecycle, the delivery contract, the caching, the extension seams. This rung asks a different question: knowing all of that, would you sign the contract? Not "is this platform good", every platform in this guide is good at something, but "is this platform good for this organization, doing this work, for the next five years, and can I stand in front of a room of skeptics and defend having chosen it?"

Here's the second analogy, because the first one undersells how expensive changing your mind is. Choosing coupled versus headless is like choosing whether to buy a house with a fixed floor plan from a builder who also handles the plumbing, the electrical and the landscaping as one bundled service, or to buy a bare lot and hire your own architect, your own plumber, your own electrician, coordinating them yourself. The bundled builder is faster to move into and someone else owns the plumbing failures. The bare lot gives you a house that's exactly yours, in exchange for you now being the general contractor forever, including at 2 a.m. when a pipe bursts and there's no single number to call. Both are legitimate ways to end up with a house. The mistake is picking the bare lot because you liked the aesthetic photos, without asking yourself whether you actually want to be a general contractor. That's the mistake this rung exists to prevent.

What's actually happening.

The coupled versus headless trade, stated without a sales pitch.

Every vendor's marketing page will tell you their approach solves the other approach's problems. Ignore that framing entirely and look at what each one actually does with your money and your team's time.

A coupled CMS, Optimizely, Sitecore, Umbraco, in the.NET world this guide has focused on, is one application that both authors and delivers content. Because it's one application, a long list of hard problems come pre solved: preview is the same rendering path as production, so it can't drift. In context editing lets an editor click on the live page and change the paragraph they're looking at. Personalisation and link resolution are internal function calls, not integration work. Composition, rung 3's content areas and blocks, renders through the same template pipeline the editor is previewing. You are buying a finished house. The price is that your rendering, your runtime version and your release cadence are now tied to the vendor's release cadence. Rung 9 showed you exactly what that bill looks like when a major version lands: a forced.NET runtime bump, a restructured package graph, a search product that stops being supported, entire features removed outright. You didn't choose any of that work. It arrived because you're a tenant in someone else's building and they decided to renovate.

A headless CMS, Contentful, Strapi, Sanity, Payload, stores and serves content over an API and renders nothing. You are buying the lot and the architect's plans. Your front end owns routing, layout composition, link resolution, preview mode, error states, empty states, everything downstream of the fetch, forever, as your own code that your own team maintains. The payoff is real: genuine multi channel reuse (the same Article feeds a website, a mobile app and a partner feed without three copies of the content), independent deployment (front end and content store release on different clocks), and freedom from any single vendor's opinion about what a page looks like. But that freedom is only real if you have a front end team capable of exercising it. A headless CMS handed to a team with no bandwidth to build and maintain a rendering layer isn't freedom, it's an unfinished house with the plumbing exposed, and everyone living in it will notice.

Neither of these is the "senior" choice and neither is the "junior" choice. A principal engineer who reflexively reaches for headless because it sounds more modern has made the same category of mistake as one who reflexively reaches for coupled because it's what they know. The only mistake available at this rung is picking the wrong one for this organization's editorial needs, channel count, and front end staffing, and the tell that you've made that mistake is usually visible within a year: editors filing tickets asking why preview doesn't match production, or a front end team quietly rebuilding routing and link resolution from scratch because nobody budgeted for it up front.

MACH: a real acronym describing a contested position, not a settled consensus.

MACH stands for Microservices, API first, Cloud native, Headless, a composable architecture philosophy where you assemble best of breed products (a headless CMS, a separate search product, a separate personalisation product, a separate commerce engine) rather than buying one vendor's integrated suite. It was pitched, correctly, as an antidote to monolithic vendor lock in: no single company controls your entire stack, and you can swap any one piece without touching the others.

Treat that pitch as one side of a real argument, not as the final word, because the industry itself is now openly arguing the other side. There's a documented failure mode with an actual name, the MACH monolith, where the orchestration layer gluing all those best of breed products together becomes its own tangled, load bearing, hard to replace system, which is exactly the coupling MACH promised to remove. There's a documented pattern of MACH washing, where vendors relabel an existing product with MACH terminology without meaningfully changing its architecture. And there's a documented pattern of composable regret, teams that adopted a fully composable stack and found themselves maintaining more integration surface than the monolith they left ever required of them.

None of that means MACH is wrong for your project. It means the honest move is arithmetic, not vibes: count the seams. Every additional independently versioned vendor in your stack is an integration you own, a failure mode you must handle when that vendor has an outage or ships a breaking change on their own schedule, and a contract renewal you must survive on your own negotiating leverage. A stack with three well integrated best of breed products can be a genuine improvement over a bloated monolith. A stack with nine loosely coordinated products, each administered by a different vendor's support queue, is not composable, it's just distributed lock in with extra steps. Adoption survey numbers projecting how much of the industry "will be MACH based" belong to the vendor consortium promoting the term; cite them, if you cite them at all, as marketing, not as evidence about your specific decision.

Migration is a content problem wearing a tooling costume.

When people estimate a CMS migration, they estimate the tooling: write a script, hit the old API, hit the new API, done in a sprint. That estimate is wrong almost every time, and it's wrong for the same reason rung 5 warned you about: the hard part is the model, not the pipe.

Every fact that a previous team buried inside rich text, the price, the date, the spec sheet, the speaker's name, has to be extracted by hand or by a parser you write, because the source system never asserted that it was a price, a date, or a name. It asserted that it was a paragraph. You are doing archaeology on your own organization's past shortcuts, at scale, under a deadline. That's rung 5's sin coming due, exactly as promised.

Beyond the model mapping itself, a real migration has to solve, in roughly this order:
Stable identity across the move, does the same logical piece of content keep an identifier anyone can trace from old system to new, or does history quietly become unrecoverable the moment you cut over?
URL redirects at scale, every published URL the old system ever served, mapped to its new home, because a migration that breaks inbound links and search rankings is a migration that costs the business measurable traffic on day one.
Media and its metadata, not just the binaries, but the alt text, the rights expiry, the credit line rung 7 taught you to model as first class fields, none of which survives a naive file copy.
Version history, usually sacrificed, because carrying every draft and revision across a system boundary is expensive and rarely automated by either vendor. That should be a decision made out loud, with someone signing off on the loss, not a fact discovered three months later when legal asks for a revision that no longer exists.
Editorial retraining, the people who make this system valuable every day are about to have their daily tool replaced out from under them, and a technically flawless migration that leaves editors unable to do their jobs on day one is still a failed migration.
The cutover strategy, big bang (everything moves at once, on one date) versus phased (sections or content types move over time, with both systems live simultaneously). Phased is usually gentler on the organization and meaner on the engineering, because now you're running two systems' worth of publish, cache and search infrastructure at once, and you have to keep them from disagreeing about what's live. Rung 9's warning about a coupled platform's major version Graph incompatibility is exactly this trap in miniature: two versions of the same product that can't share one search/delivery index make "run them side by side for six months while we migrate section by section" a much harder promise to keep than it sounds on a slide.

Treat every migration tooling claim, "we auto migrate from any CMS," "our codemod handles the whole rewrite", the way rung 6 taught you to treat vendor feature claims generally: verify against current documentation before you plan a timeline around it, because the gap between "the tool rewrites 90% of call sites" and "the tool handles your migration" is exactly the 10% that eats the schedule.

True cost of ownership: price the whole life, not the licence.

The number on the vendor's pricing page is the least useful number you will use in this decision, because it prices the day you sign, not the five years you live with the choice. The real cost of ownership has at least five components, and most organizations only ever price the first one:
Licence and hosting. The number everyone starts with, and the smallest piece of the real total.
Upgrade cadence, and who pays for it. Rung 9 gave you a worked example: a major version can force a runtime bump, a restructured package graph, a rewritten search integration, and a redesign of any feature the vendor removed outright. That's not a one time migration cost, it recurs on the vendor's schedule, not yours, for as long as you run the platform.
Runtime lifecycle. A CMS pinned to a runtime that has reached end of support is not a hypothetical risk, it's a security problem with a delivery date already printed on a calendar somewhere. Track the runtime's support window as carefully as you track the CMS vendor's own roadmap, because the two clocks don't always tick together.
The talent pool for the platform in your hiring market. A platform with a thin local talent pool means every hire is a training investment and every departure is a knowledge loss event. This is invisible in a demo and decisive three years in.
Vendor direction. Where is the company actually investing? A platform that still technically works but is no longer where the vendor puts its engineering effort is a slow, entirely predictable cost, support tickets that used to get fixed now get triaged into a backlog, and the feature you need next never quite ships, because the roadmap moved to the vendor's new bundled product. A rebrand, a leadership change, an acquisition, a product renamed and folded into a bigger suite, none of these are neutral events for a five year old deployment. They're signals about which system will get the vendor's attention when something breaks, and which one won't.

Put a number, even a rough one, on all five, for a five year horizon, before you sign. The vendor's number is the entry fee. These five are the rent.

The workflow (copy this).
Inventory the editorial reality, not the wishlist. How often does non technical staff need to compose new layouts themselves, right now, this quarter? Not "might want to someday", actually need, today. This answers rung 10's first fork: heavy in context composition pulls you toward coupled; content that mainly feeds apps and channels pulls you toward headless.
Inventory the channels the content must reach. One website only, or website plus app plus partner feed plus email? More channels raise headless's value, because reuse is its whole argument.
Inventory the front end team's actual bandwidth, not its stated ambition. Headless's freedom is only real value if a team exists that will build and maintain routing, preview, link resolution and composition. If that team doesn't exist, headless is a trap dressed as an upgrade.
Count every independently versioned vendor the proposed stack requires. Write the number down. If it's five or more, name who owns the orchestration layer between them before you proceed, not "the platform team," a specific accountable group.
Price the five year total cost of ownership, using all five components above, not just the licence line. Put this number next to the vendor's quoted price and notice the gap.
Write the strongest honest case against the choice you're leaning toward. Not a strawman, the real objection a skeptical principal engineer would raise, in their words, with the actual weak points named.
Write the migration and exit plan before you sign, not after you regret it. If you can't sketch how you'd get content out of this system in three years, you don't understand what you're committing to.
Decide, and write the decision down with the reasoning attached, so that year three you, or your successor, can see why year one you chose this, instead of re litigating it from scratch under pressure.

Produce the artifact.

Two documents, both real, both defensible to a skeptical reader.

Document one: the case against. Pick the CMS you know best, the one you'd reach for by default. Write the strongest honest argument against using it for a new project, in a form a skeptical principal engineer would sign off on as fair. Not a token concession followed by a rebuttal, an argument that, if you read only this document, would talk someone out of the platform. Name the real cost: the upgrade treadmill if it's coupled, the integration debt if it's headless, the seam count if it's composable, the talent pool risk, the vendor direction risk. If you can't write a genuinely convincing case against your own default, you don't understand its tradeoffs well enough to have earned the default.

Document two: the decision. For a real project, a real client, a real product, or a stand in you can defend in specific detail, write the platform decision itself. It must include:
The editorial composition and channel count reasoning that drove the coupled versus headless call.
The seam count if any composable/MACH elements are involved, and who owns the orchestration.
A five year total cost of ownership estimate covering licence, upgrade cadence, runtime lifecycle, talent pool and vendor direction.
A migration and exit plan, how content, identity, URLs, media and history would move if this decision needs to be reversed in three years.
One paragraph, written as if speaking to a skeptical principal engineer, and one paragraph, written as if speaking to a skeptical marketing director, both defending the same decision in each reader's own terms.

Then actually defend it, out loud, to someone who prefers the other answer. If you can't hold both rooms, the engineers who reject decisions made without them, and the editors who reject architectures that make their daily work worse, the decision isn't finished. It's a future replatform with a longer fuse, and you'll be the one explaining it in year three.

Pitfalls.

Deciding on a feature checklist instead of an organizational fit. Every CMS in this guide can, technically, do almost everything the others can do, with enough custom code. The question was never "can it," it's "who builds and maintains the part it can't do out of the box, and do we have that team." A checklist hides that question behind a column of green checkmarks.

Pricing the licence and stopping there. The licence is the smallest number in the real total. Skipping the upgrade cadence, runtime lifecycle, talent pool and vendor direction components produces a total cost estimate that will be wrong by a wide margin, discovered piecemeal, over years, by whoever inherits the decision.

Treating a MACH adoption percentage survey as evidence about your project. A number describing what a vendor consortium says the industry will do next year says nothing about whether your organization has the team to run five independently versioned vendors without the orchestration layer becoming its own monolith.

Skipping the migration plan because "we're not migrating anytime soon." The plan you never wrote is the plan you're forced to improvise under pressure, mid outage or mid vendor crisis, three years from now, precisely when you have the least slack to design it carefully.

Letting only engineers, or only editors, make the call. A decision only one of those groups endorses isn't a decision. It's a future replatform, because the group that was excluded will eventually generate enough friction, support tickets, workarounds, quiet rebellion, to force a reconsideration.

Assuming a phased migration is automatically safer than a big bang one. Phased migrations are gentler on the organization but can be meaner on engineering, especially when the old and new systems can't cleanly coexist, rung 9's warning about incompatible search/delivery indexes across major versions is exactly this trap. "Phased" is a real strategy, not a free safety option; it has its own failure modes and its own cost.

Confusing "the vendor hasn't announced an end of life date" with "this platform has no clock running on it." Silence about a formal deprecation date is not the same as active investment. Watch where the vendor's engineering effort and forward roadmap are actually going, not just what they haven't officially killed yet.

Terms used.
Coupled CMS, a system where the authoring application and the delivery application are the same application; it renders the page it lets editors compose and preview.
Headless CMS, a system that stores and serves content over an API and renders nothing; the front end owns everything downstream of the fetch.
MACH, Microservices, API first, Cloud native, Headless: a composable architecture philosophy of assembling best of breed products rather than one integrated suite.
MACH monolith, the failure mode where the custom orchestration layer gluing a composable stack together becomes its own tangled, hard to replace system, reintroducing the coupling MACH was meant to remove.
MACH washing, relabeling an existing product with MACH terminology without meaningfully changing its architecture.
Composable regret, the documented pattern of teams adopting a fully composable stack and ending up maintaining more integration surface than the monolith they left.
Seam, an integration point where one vendor's product meets another, or where custom code meets a platform's supported extension point; every seam is something you own when it breaks.
Total cost of ownership (TCO), the full multi year cost of a platform decision: licence, hosting, upgrade cadence, runtime lifecycle, talent pool and vendor direction, not just the quoted price.
Vendor lock in, dependency on a specific vendor's product, release cadence or pricing such that switching away carries a real, often underestimated, cost.
Cutover strategy, the plan for how and when traffic and editorial work move from an old system to a new one: big bang (all at once) or phased (incrementally, with both systems live simultaneously).
Stable identity, a content item keeping a traceable identifier across a system migration, so history and references don't silently break at the boundary.

Going deeper.
Rung 9, Extending the Platform Without Fighting It, the seam versus off seam judgment and the upgrade treadmill example this rung's TCO argument builds on.
Rung 6, Headless and the Delivery Contract, the capability list you take back when you go headless, priced honestly here.
Rung 8, Delivery, Caching, and Invalidation, where personalisation and experimentation architecture decisions feed into the platform choice.
Concepts, the full ladder this lesson sits atop.
Rubric, self rate your judgment at this rung.
Dictionary, every term defined once, in one place.
Tools, the vendor landscape referenced throughout this rung.


Part 15. Debug.

Content Management Systems: Debugging at Staff Level.
A CMS bug is rarely a stack trace. It's an editor insisting they published, a page showing yesterday's copy, a field that renders as null on a page that has been live for a year, or a translation that quietly fell back to English. Debugging this layer means figuring out which of several disagreeing systems is lying, the content store, the cache, the search index, the editor's browser, and why they stopped agreeing.

Most debugging teaches you to find the broken line. In a CMS the line is usually correct, a template that renders a property exactly as told, a cache that expired exactly on schedule, a fallback rule that fired exactly as configured. The fault lives in the gap between systems that are each behaving individually and disagreeing collectively: the content store says one thing, the CDN says another, and the editor is staring at a third. This playbook is how you find which one is wrong, and how you stop guessing before you've even classified the symptom.

The instruments this playbook assumes, the content diff/version history view, the publish/event log, cache headers and purge tooling, and the delivery API's own response, are the ordinary tooling any CMS ships; this guide does not assume a specific vendor's console. If a symptom can't be reproduced because nobody can see version history or publish events, that gap in observability is itself the first finding.

How this layer fails.

CMS failures cluster into a small number of recognizable shapes, each tied to a rung of the concepts ladder:
Publish didn't reach delivery. The editor clicked publish, the version promoted in the content store, and the public site still shows the old copy. This is the single most common CMS support ticket, and it can be caused by almost anything downstream of the content lifecycle, a stale cache layer, a failed sync to a search or Graph index, or (rarer, worse) a publish that silently failed validation and never actually promoted.
Preview lies. What the editor sees while drafting does not match what delivery will eventually serve, a different template picked up the content, a personalization rule that only applies on the live path, or a preview boundary that is quietly fetching the published version instead of the draft. This is worse than it sounds, because once editors stop trusting preview they start "publishing to check," which turns every edit into a live incident.
Model drift. A content type changed, a property renamed, removed, or its kind changed, and templates or a second consumer (an app, a partner feed) now read a value that no longer exists, or exists under a different key. The symptom is a blank field, a rendering exception, or a second channel silently going stale, and it can lie dormant for months until someone opens the one old content item that never got backfilled.
Composition breakage. A shared block was edited or deleted, and every page referencing it changed or broke at once, or, the opposite failure, an editor expected "edit once, change everywhere" and instead got a page local copy that silently diverged. Either direction produces the same panicked ticket: "I changed one thing and forty pages moved" or "I changed one thing and nothing moved."
Cache/CDN disagreement with the content store. The invalidation chain a publish must traverse has a weak link, the app cache purged but the edge didn't, or a search index reindexed on a schedule that lags the publish by minutes. The content store is right and the world downstream of it is wrong, and nothing in the content store itself will tell you that.
Locale/fallback surprise. A localisation rule fires in a way nobody predicted, a mixed language page where some fields fell back to the default locale and others didn't, or a whole page 404ing in one market because a translator hasn't touched it yet. The fallback behavior is usually vendor specific and was "verified" once at project start and never revisited.
Headless contract mismatch. In a decoupled setup, the front end and the content API drifted, a field the front end expects is missing from the API response, a query shape changed, or the front end is silently rendering a default because a fetch failed and nobody surfaced the error. Nothing in the CMS itself is broken; the contract between two independently deployed systems is.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out an entire class before you spend real attention on it.

First: reproduce and pin down exactly what "wrong" means. Is content missing, stale, mixed language, or rendering an outright error? Is it wrong for one item or many, one locale or all, one user or everyone? "The page is broken" and "the page shows yesterday's headline" send you down completely different paths, and editors reporting a bug will describe the symptom they felt, not the failure shape, your first job is translating their words into one of the shapes above.

Second: check the content store's own truth. Open the item in the editing UI and look at its version history: is the version marked published the one you'd expect, with the content you'd expect? This single check splits the entire investigation in two. If the content store itself is wrong, the wrong version is marked published, or the edit never saved, the bug is upstream, in the authoring/lifecycle layer. If the content store is right and the public page is still wrong, the bug is downstream, somewhere in the delivery, cache, or index chain, and the content store is no longer a suspect.

Third: bypass every cache layer you can and hit the origin directly. If you have a way to fetch the delivery API or render path with caching disabled, a cache busting request, a direct to origin path, a preview/no cache mode, do it. If the correct content appears with caching bypassed, you've confirmed the content store and template are fine and localized the fault to a specific cache or index tier. If the wrong content still appears with caching bypassed, every cache layer is innocent and the bug is in the template, the model, or the content itself.

Why this order: pinning the symptom shape first stops you investigating the wrong failure family entirely; checking the content store's own truth splits authoring side bugs from delivery side bugs in one look; bypassing caches localizes a delivery side bug to a specific tier before you touch any dashboard. Skip step one and you chase staleness when the real bug is a broken fallback. Skip step two and you spend an hour debugging a CDN that was never wrong. Skip step three and you guess which of four cache layers to purge.

Localising the fault, cutting the search space in half.

A CMS delivery path is a chain: content store becomes publish event becomes cache/index sync becomes app or edge cache becomes CDN becomes browser. Bisect it; don't walk it end to end.

Bisect the delivery chain by vantage point. Fetch the same item from as many points in that chain as you can reach: the content store directly, the delivery API with cache disabled, the delivery API as normal, the CDN edge. The first point where the wrong answer appears is the layer holding the fault, everything upstream of it is innocent, everything downstream is now your suspect list.

Bisect by locale. If the bug is locale specific, check whether it reproduces in the default/fallback locale alone. A bug that only appears in a variant locale is almost always a fallback semantics or translation workflow issue; a bug that appears in the default locale too is a model or template problem wearing a localisation costume.

Bisect by content age. Reproduce against the item that just changed and, separately, against an item that has been untouched for a year. A model drift bug reliably shows up on old content and not new, the property in question didn't exist when the old item was created. A bug that hits new and old content equally is not a drift bug; look at the template or the delivery contract instead.

Bisect shared versus local for composition breakage. When "one edit changed forty pages" or "one edit changed nothing," the fastest cut is checking whether the block in question is a shared reference or a page owned instance. That single flag answers the whole question in one look, you do not need to diff forty pages to find the fault, you need to read one property.

Bisect the publish event itself. For "publish didn't reach delivery," check whether the publish event fired at all before assuming a downstream consumer dropped it. If the event log shows nothing for that publish, the fault is upstream (the publish itself, or a validation gate that silently blocked it) and every downstream cache or index is innocent. If the event fired and a downstream consumer never acted on it, you've now isolated which consumer.

The genuinely hard bugs.

These are the ones that eat days. Each has a signature and a way to corner it.

The stale item that published fine. An editor swears they published, the version history agrees a new version is marked published, and the live page still shows the old content, but only for this one item, not systematically. This is the classic invalidation gap: the publish event fired, most consumers acted on it, but one specific cache entry or index shard never got the memo, often because its key was computed differently (a query string variant, a locale qualified cache key that didn't match the purge's key) than the one the purge targeted. You corner it by comparing the exact cache key or purge target used against the exact key the request that's serving stale content is hitting, they are almost never identical once you look character by character, and that mismatch is the bug.

The mixed language page. Some fields on a page render in the default locale, some in the variant locale, and nobody can explain why the split falls where it does. This happens when field level fallback and page level fallback disagree, or when a translator partially completed a variant and the system's per field fallback rule (rather than an all or nothing rule) filled the gaps individually. It is a nightmare because it looks like data corruption but is actually every subsystem behaving exactly as configured, you corner it by finding the fallback rule's documentation for your specific platform and verifying it against this one item field by field, because assumed fallback behavior is wrong more often than it's right.

The property that vanished from old content only. A template throws, or silently renders blank, but only on content created before a specific date. This is model drift: a property was added, renamed, or had its kind changed, and content created before that change has no value, not a default, an absence. It's genuinely hard because the bug report rarely mentions "old content," it just says "this one page is broken," and the fix that works in every test (every test item was created after the property existed) fails in production the first time it hits an item that predates it. You corner it by deliberately opening the oldest live item of that content type and checking whether the property in question has a value at all.

The shared block that silently forked. An editor edited what they believed was the single shared instance of a promo block, expecting every page to update, and only one page changed. Somewhere along the way, that block was duplicated into a page owned copy (often by a "duplicate page" or "copy content" action that cloned the block instance instead of preserving the reference), and the editor has been editing a fork for weeks without knowing it. This is hard because both the shared original and the fork look identical in the editor UI, you corner it by checking the block's identity/reference, not its rendered content, on the page in question versus a page that's still correctly wired to the shared instance.

The headless contract that drifted without a deploy. A field the front end reads has been returning null for a week, but nobody deployed either the CMS or the front end in that window. The content model changed, a field was renamed or its structure changed inside the CMS's own model editor, no code deploy required, and the delivery API contract silently broke without a single commit on either side. This is the hardest one on this list because your usual first move, correlating the failure against a deploy, comes up empty. You corner it by checking the content type change history in the CMS itself, not your git log, the model editor has its own audit trail, and it is the one place this bug leaves a footprint.

False trails.

These symptoms reliably send people at the wrong cause. Knowing them in advance saves the wasted hour.
"The cache is stale, just purge it." Purging fixes almost any stale content symptom temporarily, regardless of the actual cause, including cases where the real bug is a publish that never fired an invalidation event in the first place. If the same item goes stale again on its own next edit, you treated the symptom; go find why the invalidation didn't fire.
"It's broken for everyone, so it can't be a locale issue." A default locale bug and an all locales bug look identical from a support ticket that doesn't mention locale at all. Always check the locale of the report before ruling localisation out, "broken for everyone I've checked" often means "broken for everyone on the one locale support happens to test in."
"The template is throwing, so the template is broken." A template dereferencing a property that's simply absent on old content throws exactly like a genuinely broken template. Before touching the template, check whether the item under test predates the property, the fix might be a null guard in the template, or it might be that the template is fine and every other old item is a ticking time bomb too.
"Nothing deployed, so nothing changed." Content type and model changes in a coupled or headless CMS ship without a code deploy. Treat a content model edit exactly like a deploy for timeline correlation purposes, check the CMS's own change history, not just your CI/CD log.
"The editor is wrong, they didn't actually publish." Sometimes true, often not. A publish that silently failed validation, or promoted a version other than the one the editor was looking at, produces exactly the behavior an editor reports as "I definitely published and it's still wrong." Check the version history before concluding the editor made a mistake, it costs a minute and preserves trust that's expensive to rebuild once lost.
"It works in staging, so it's an infra problem in prod." Staging usually has one locale populated, a handful of content items, no real cache tiers, and a search index rebuilt on every deploy. None of that reproduces staleness, fallback edge cases, or drift on genuinely old content. Staging passing tells you the code path is fine; it tells you very little about the content shaped bugs above.

When to stop debugging.

The staff level judgment here is knowing when the honest fix is not "keep root causing" but "mitigate, then decide this is a design problem, not a bug."

Mitigate first when content is visibly wrong to real users. A stale or wrong page live on the public site does not need to be understood before it's fixed, republish the item, force a purge at every layer you can reach, or roll the page back to its last known good version. Root cause the invalidation gap afterward, from logs and cache keys, once the public facing wrongness is gone.

Stop and check the platform's documented fallback/invalidation behavior before you keep guessing. A large share of "hard" CMS bugs are not bugs at all, they are the vendor's actual, documented behavior, encountered for the first time. Before spending another hour bisecting, verify what the platform is supposed to do here against its current documentation for your version. If it's doing exactly what it's documented to do, the fix is a design or configuration change, not further debugging.

Recognize model drift as a migration problem, not a debugging problem. If the root cause is a property that changed shape and old content never got backfilled, further debugging just finds the next old item with the same gap. The actual fix is a deliberate backfill or an expand/contract migration across every affected item, a one off template patch treats the symptom on this item and leaves the same landmine under every other one you haven't opened yet.

Escalate a headless contract drift to a process fix, not a code fix. If the CMS model and the front end drifted because nothing forces them to change together, patching this one field mismatch does not prevent the next one. The durable fix is a contract check, a schema validation step, a typed client generated from the current model, run before either side ships. Debugging the individual symptom without addressing that absence means you'll be back here on the next unrelated field rename.

Know when it's a permissions or workflow question, not a technical one. "The editor published and it's still wrong" sometimes resolves to "the editor doesn't have publish rights on this branch of the tree and doesn't know it" or "there's an approval gate they didn't realize existed." That's not a bug in any system, it's a mismatch between what the editor believes their access does and what it actually does, and the fix is communication and permissions review, not another hour in the trace.

See also.
Concepts, the ten rung ladder every failure family above maps back to
Rubric, rate yourself 1, 10
Dictionary, every term used here, defined
Tools, the instrument panel this playbook assumes
L04: The Content Lifecycle, draft, publish, preview as a security boundary
L06: Headless and the Delivery Contract, what the front end owns once the CMS stops rendering
L08: Delivery, Caching, and Invalidation, the invalidation chain a publish must traverse
Sibling guides: Caching, invalidation mechanics in full i18n & l10n, fallback semantics from first principles


Part 16. Tools.

Content Management Systems: Tools.
The instrument panel for CMS work, what each tool actually answers, the one move that makes it earn its keep, and the blind spot that bites you if it's the only instrument you own.

None of the tools below are optional extras. Every one of them is the concrete, hands on keyboard form of an idea from the concepts ladder, the content type editor is rung 2 made clickable, the preview session is rung 4's security boundary made real, the cache purge webhook is rung 8's invalidation chain made runnable. The recurring move throughout this page: a CMS problem that feels like "the platform is being weird" is almost always "I reached for the wrong instrument, or I never wired one in before I needed it."

The toolbox at a glance.

Read that diagram left to right and it's the whole lifecycle of one piece of content: a type is defined, it's placed somewhere in a tree, an editor drafts and previews it, publishing fires events, and those events are what actually push bytes to a cache and a delivery layer a front end can read. The migration tool sits off to the side because it isn't part of any single content item's journey, it's the thing that has to understand all of the above at once before you're allowed to change the ground they stand on.

Core tools, deeply.

The content type definition.

What it is. The single artifact that is simultaneously the storage schema, the API contract, and the editor's form. In a coupled.NET CMS this is a class with typed properties and attributes; in a headless system like Payload it's a TypeScript config; in Sanity it's a schema document. Whatever the syntax, the idea is identical: you declare a shape once, and three different audiences, the database, your templates, and a person who has never seen your code, all consume the same declaration.

How it's actually used. The mistake is treating type design as a one time form building exercise. It's closer to API design, because that's exactly what it is: every property you add is a promise your templates and any downstream consumer will lean on. A properly used type definition gets reviewed the way a public interface gets reviewed, is this field named for what it means or for where it appears on the page, is the property kind (structured reference vs. free text vs. rich text) the narrowest one that still lets an editor do their job, and does adding this property today leave a sane path for removing it in six months. That last question matters because a type definition, unlike most schemas, is edited constantly by people watching a live editor UI change shape under them in real time.

The power move. Treat the type definition as the place you prevent the page shaped model failure from rung 5, not the place you discover it later. Before adding a rich text field, ask out loud what structured facts are about to get buried inside it, a price, a date, a name, and pull each one out into its own typed property first. It is enormously cheaper to model a fact correctly the day the type is created than to extract it from thousands of rich text blobs after the fact, and the type definition is the only moment in the whole lifecycle where that choice is free.

The blind spot. The type definition can enforce shape, this property is a date, that one is a reference, but it cannot enforce that the shape is the right one for how editors actually work, and it has no idea what an editor will type into a field until they type it. A property that is technically well typed and practically unusable (a single free text field editors are supposed to format consistently by hand, with nothing enforcing the format) will pass every check the type system offers and still generate a support ticket a week after launch. And it says nothing at all about the tree, the lifecycle, or the delivery contract, a perfectly designed type can still be organised, published, or served badly.

The page tree / route resolver.

What it is. The hierarchical structure most CMSs use to organise content, plus the logic that turns a tree position into a URL and, often, into a permission boundary. It's the thing you're actually looking at every time you browse an editing UI's navigation panel.

How it's actually used. The productive habit is to ask, every time content gets moved or restructured, which of the tree's three jobs, navigation, URL, permissions, you're actually changing, because in most systems moving a node changes all three whether you meant to or not. A careful editor or developer treats a tree reorganisation with the same caution as a database migration: state which of the three concerns you intend to affect, verify the other two didn't move as an accidental side effect, and check inbound links and permission grants before, not after, the move ships.

The power move. Use the tree's structure as a diagnostic, not just an organisational tool. When a URL resolves unexpectedly, or an editor can suddenly (or can no longer) edit something, the fastest root cause step is almost always "where does this node actually sit in the tree right now," because a huge fraction of CMS bugs that look like permission bugs or routing bugs are actually tree position bugs wearing a costume. Checking tree position first, before touching permission configuration or route code, saves far more time than it costs.

Its blind spot. The tree answers "where does this live," not "what is this." It's an organisational device, not a data model, and using it as a substitute for one is exactly the page shaped model trap: a tree with a folder per marketing campaign tells you nothing about the entities inside those campaigns, and two pages that sit right next to each other in the tree can have completely unrelated content types. Don't let tree proximity stand in for a relationship that should be a typed reference, the tree cannot express "this article is by this author," only "this article happens to be filed near this author's bio page."

Content lifecycle events.

What it is. Hooks that fire as content moves through its state machine, most commonly a publishing event that runs inside the publish and can still cancel or alter it, and a published event that runs after, once the new version is already live. Moved, deleted and other transitions typically get their own events too. This is the seam almost every side effect in a CMS is built on: search indexing, cache invalidation, notifications, audit logging.

How it's actually used. The critical discipline is knowing which event you're in and what that implies about timing. A publishing handler is in the editor's critical path, whatever it does happens before the editor's screen tells them the publish succeeded, so slow work here (a synchronous call to a slow external service) is directly felt as "the CMS is slow to publish." A published handler runs after the fact and can't stop anything, but it also can't block the editor, which makes it the right place for anything that doesn't need to be perfectly synchronous with the publish itself, like kicking off a search reindex or firing a cache purge.

The power move. Route slow or unreliable work to published, not publishing, and route anything that must be able to reject or modify the publish to publishing. Getting this one placement decision right is the difference between "publishing occasionally feels sluggish" and "publishing sometimes fails because a downstream service hiccupped", the second failure mode is the one that trains editors to distrust the publish button.

Its blind spot. An event only fires for transitions the platform actually models as transitions. If content changes through a path that bypasses the normal publish flow, a bulk import, a direct data fix, a migration script, the events that everything else in the system depends on for cache invalidation and search sync simply never fire, and the delivery layer quietly goes stale with no error anywhere. Any tool that writes content outside the normal editorial path has to independently trigger, or account for the absence of, whatever the lifecycle events would otherwise have done.

Preview mode / the draft session.

What it is. The mechanism that lets an authenticated editor see unpublished content rendered exactly as it will appear live, while guaranteeing the anonymous public delivery path can never fetch that same draft. In a coupled CMS this is largely built in, one application, switching what it serves based on who's asking. In a decoupled front end, this is something you build: an authenticated draft fetching path, a session that marks "preview mode is on," and a render path that is byte identical to production except for which content version it read.

How it's actually used. The test that separates a preview mode that works from one that only looks like it works is fidelity: does the editor see the exact thing the public will see, or a close approximation that diverges on some component, some cache layer, or some personalisation rule. The moment an editor catches preview showing something different from what actually goes live, they stop trusting preview and start publishing content just to check it, which quietly deletes the entire value of having a draft state at all.

The power move. Build preview and production through the same rendering path, parameterised only by which content version and which authorization context it's given, never a separate "preview renderer" maintained alongside a "real" one. Two render paths drift from each other the moment either one changes, and the drift is invisible until an editor hits it live.

Its blind spot. Preview proves rendering fidelity; it says nothing about security by itself. A preview implementation that is fast and pixel perfect can still be leaking draft content to the public if the authorization check gating it is weak, checking for a session cookie's mere presence rather than validating it, or trusting a query string flag an anonymous request could set itself. Preview is a security boundary before it's a feature, and it has to be reviewed like one: assume an anonymous attacker will try the preview URL directly, and verify what they get.

The headless Delivery API / content query layer.

What it is. The interface an application that isn't the CMS itself uses to fetch content, a REST or GraphQL Content Delivery API, or a purpose built query language like GROQ. This is the entire surface a decoupled front end talks to, and in coupled systems that also expose one (a Delivery API, a Graph layer), it's an additional surface alongside the built in rendering path.

How it's actually used. The query layer is where multi channel reuse either becomes real or stays theoretical. A content model that's genuinely modelled as things rather than pages (rung 5) makes for queries that read like they're asking about a domain, "give me this product's price and this article's author", while a page shaped model forces queries (and the front ends built on them) to reach into rich text blobs and parse out what should have been structured data. The query layer doesn't create that problem, but it's where you feel it first and hardest, because it's the first consumer that isn't a human editor forgiving enough to read around the mess.

The power move. Design queries around what a consumer needs, not around how the content happens to be organised in the tree or the editing UI. A query layer that lets you ask for exactly the shape a given front end or channel needs, no more, no less, is what makes "add a second channel" a query change instead of a re architecture. Where the platform gives you a choice of shapes (fetch everything versus fetch a projection), default to the narrowest one that answers the question in front of you; broad, over fetching queries are the thing that turns a fast content API into a slow one as the model grows.

Its blind spot. The query layer answers "what does the content look like right now," and nothing more, it has no opinion on caching, on preview state, on link resolution between one content item and another, or on error and empty states when a query returns nothing. All of those become code you write on the consuming side; a headless query layer is precisely the part of rung 6's honest accounting where "you gained a query API" is matched, line for line, by "you now own everything downstream of the fetch."

Cache tags / surrogate keys + the purge webhook.

What it is. The mechanism that connects "this piece of content just changed" to "this specific set of cached responses is no longer valid." A cache key answers what varies a cached response (URL, locale, device class, personalisation segment); a tag or surrogate key answers what that response depends on, so that publishing one shared block can invalidate every page that composed it, not just the page whose URL matches.

How it's actually used. The instinct to reach for first is per URL purging, because it's the simplest mental model, "this page changed, evict this page." That instinct breaks the instant content is shared: a promo banner referenced on forty pages needs forty evictions from one publish, and no URL keyed purge can express that relationship. Using this tool well means tagging cached output with every content item it actually depends on at render time, not just the item whose route it happens to be served under, and treating "what does this response depend on" as a question the render path has to answer honestly, because the purge can only be as complete as the tags it was given.

The power move. Verify the vendor's actual tagging and purge granularity before designing around it, and treat that verification as a first class engineering task rather than an assumption. Purge capability varies enormously across CDNs and platforms, and designing an invalidation strategy around a mechanism you haven't confirmed exists is one of the more expensive mistakes to discover in production, because it surfaces as "content published successfully and the CMS shows it live, but visitors are seeing the old version", the single most confusing bug class in this field, because every layer except the cache genuinely did its job.

Its blind spot. A purge webhook can fail silently, and a silent failure here looks exactly like "the CMS didn't save my change" from the outside, even though the content store, the lifecycle event, and the publish all succeeded correctly. This tool has no built in way to prove a stale cache entry is stale, you have to instrument the chain (log every purge attempt, alert on failures, and periodically verify that a known published change actually reaches the edge) or you will find out about a broken purge from a confused editor instead of from a dashboard.

The DAM / asset pipeline.

What it is. The system that treats a media asset as more than a file: the binary, plus metadata (alt text, caption, credit, rights expiry, focal point, tags), plus a set of generated derivatives (crops, sizes, formats), plus whatever approval or rights tracking story the organisation needs. A media folder stores files; a DAM answers questions about them.

How it's actually used. The tool earns its keep exactly when someone needs an answer a plain file listing can't give, which assets are licensed for how long, which crop is the canonical one for a given placement, who's allowed to alter alt text, which images are actually in use anywhere right now versus quietly orphaned. Using it well means treating metadata entry as part of the upload workflow, not an optional afterthought bolted on later, because a DAM with unfilled metadata fields is functionally a very expensive file folder.

The power move. Generate derivatives once, at a well known point in the pipeline, and cache them the same way you'd cache any other delivery output, never regenerate a crop or resize on every request, and never let a template silently reach past the DAM's stored derivatives to do ad hoc resizing of its own. Treating image variants as a first class, cached delivery artifact rather than a runtime afterthought is the difference between a media pipeline that scales and one that quietly becomes the slowest part of every page.

Its blind spot. A DAM manages known assets well and has nothing to say about assets that never entered it, a file dropped straight into a template's source folder, a rights expired image nobody flagged because it was never logged with an expiry date in the first place. It's also not a substitute for a rights process: it can store an expiry date, but it can't stop a page from continuing to display an image past that date unless something actually checks the field and acts on it. A DAM answers questions about assets it was told about; it can't retroactively account for the ones that skipped the front door.

The content model migration / upgrade tooling.

What it is. Whatever a platform provides to move an existing content model or an existing codebase forward across a breaking change, codemods that rewrite call sites, schema diff tools, and the changelog of what a major version actually removed, renamed or restructured. This is the tool you reach for least often and need most badly when you do, because it's the one that stands between "routine upgrade" and "rewrite."

How it's actually used. The productive habit is inventorying what you actually depend on, every extension point, every property kind, every API surface, and classifying each one as a supported seam the platform explicitly promises to carry forward, or off seam usage that happens to work today. That inventory, done before a major version lands, is what turns an upgrade's changelog from a wall of unfamiliar text into a checklist: this item affects us, this one doesn't, this removed feature is one we actually use and needs a redesign, not a find and replace.

The power move. Run the platform's own codemod or migration tool first, on a branch, before manually touching anything, and then read what it couldn't do for you as the real scope of the upgrade. A migration tool that rewrites call sites mechanically but cannot, say, turn one kind of identifier into another because the mapping requires business knowledge it doesn't have, is telling you exactly where the human effort has to go. Treat what the tool leaves undone as the actual estimate, not the parts it handled automatically.

Its blind spot. Migration tooling only knows about the platform's own breaking changes, it has no visibility into off seam code that reached past the platform's supported surface, because from the tool's perspective that code was never using the platform's API in the first place. It also can't tell you whether a removed feature was load bearing for your project; a mechanical migration can complete cleanly and still leave a system with a hole where a now deleted feature used to be. Treat a clean migration tool run as necessary evidence, never as sufficient proof that the upgrade is actually done.

Choosing under pressure.

Five situations you'll actually be in, and the first instrument to grab:
"An editor published twenty minutes ago and the site still shows the old content." Reach for the cache tags / purge webhook chain first, not the content store. The content store and the lifecycle event almost certainly did their job, this symptom is the signature of a purge that silently failed somewhere between the publish and the edge. Trace the chain one hop at a time (did the event fire, did the purge webhook receive it, did the CDN actually evict) before you start doubting whether the publish itself succeeded.
"A page a developer swears they didn't touch looks different, or its URL changed." Go to the page tree before the template. Someone moved a node, and the tree's triple duty means a navigation motivated move can silently drag the URL or the permission boundary along with it. Check tree position and history before assuming a code change caused the symptom.
"An editor can see a change in the editing UI, but the front end that consumes the Delivery API still returns the old data." Split the investigation at the lifecycle event boundary. If the event fired and the query layer still returns stale data, the problem is downstream (a cache, a stale index), go to the cache tooling next. If the event never fired at all, look for a write path that bypassed the normal publish flow, like a bulk import or a direct data fix.
"Something that should be private is reachable by an anonymous user." This is a preview mode / authorization problem, treated with the urgency of a security incident, not a UX bug. Verify from a genuinely anonymous, unauthenticated vantage point exactly what the delivery path actually checks before serving a response, don't trust what the editing UI's draft indicator implies about reachability.
"We're staring down a major version upgrade and don't know how big it is." Reach for the migration tooling's inventory step before its rewrite step. Run whatever codemod or diff tool the platform offers on a branch first, and use what it can't fix automatically as the real scope estimate, not the line count it changed successfully.

Setup that pays rent.

The instrument you wish you had during an incident is never the one worth building during the incident. Wire these in early:
Cache tags applied at render time, from the first cached response. Retrofitting dependency aware invalidation onto a codebase that's been purging by URL for a year means auditing every render path to discover what it actually depends on. Doing it from the first cached page means the render path already knows, because you made it say so as you built it.
A publishing versus published discipline, decided before the first hook is written. Agree early on what belongs in the synchronous, publish blocking event versus the asynchronous, after the fact one. Retrofitting this after slow side effects have already trained editors to expect a sluggish publish button is a much harder sell than starting with the discipline.
One rendering path shared by preview and production, from the first template. Building a separate "preview renderer" because it was faster to stand up first is the kind of shortcut that looks free and isn't, the two paths drift, and the drift surfaces as an editor's loss of trust in preview, which is expensive to earn back.
A DAM metadata policy, required fields, who owns alt text, how expiry is tracked, decided before the first real asset volume lands. A media folder with a thousand untagged images is a project in its own right to fix later; requiring alt text and rights data at upload time from day one costs almost nothing per asset and everything to skip.
An inventory of supported seams versus off seam usage, kept current, not written once at launch. The moment a developer reaches past a documented extension point because it was faster, log it. That list is what turns a future major version changelog into a scoped estimate instead of a research project done under deadline pressure.
Purge and publish observability wired in before you need to debug a stale page in production. Log every lifecycle event fired, every purge attempted, and whether it succeeded. Without that trail, "the cache didn't invalidate" and "the publish silently failed" are indistinguishable from the outside, and you'll spend the first hour of any incident just figuring out which one you're looking at.

See also.
Tools, you're here.
Concepts, the 10 rung ladder these instruments serve.
Rubric, rate yourself 1 10.
Dictionary, every term used above, defined precisely.
Debug, the debugging playbook for when these tools disagree with each other.
The Content Lifecycle, the state machine the lifecycle events and preview mode are built on.
Delivery, Caching, and Invalidation, the full invalidation chain the cache tag tooling above is one link in.
Headless and the Delivery Contract, the honest accounting of what a headless query layer gives you and what it hands back./caching/ index.md, the general mechanics of cache keys and invalidation this page assumes./data modeling/ index.md, the modelling discipline the content type definition tool is applying to content.


Part 17. Dictionary.

Content Management Systems, Dictionary.
Every term a reader meets across the ten lesson ladder, defined plainly in one or two sentences.

Tier: Reference
Lesson handle: content management systems/dictionary

Intuition.

A guide like this one accumulates vocabulary the way any specialist trade does, a "content area" means something precise here, not what it sounds like on first hearing, and "headless" is doing a lot of work in one word. This page is the pocket glossary: every term the ten lessons actually use, in plain English, in one place, so you can look a word up in five seconds instead of hunting back through a lesson to find where it was first defined.

What's actually happening.

Terms are grouped alphabetically under letter headings, the way a paper dictionary is. Each entry is deliberately short, one or two sentences, because the teaching of each concept, with its analogies and diagrams, already happened in the lesson where it belongs. This page exists to remind, not to re teach. Where a term is specific to one vendor or one platform, that is called out in the definition itself, because this guide is careful never to let a platform specific detail masquerade as how "a CMS" universally works.

The workflow (copy this).

Use this page the way you'd use any reference: not front to back, but by lookup. A practical loop, Hit an unfamiliar term while reading a lesson or working the handle for a rung.
Jump here, find it under its first letter, read the one or two sentences.
If the definition alone doesn't land, follow back to the lesson that actually teaches the concept, every term below traces to a specific rung, and the lesson is where the depth lives.
If you're studying for recall rather than looking something up mid task, read one letter section at a time and self test: cover the definition, say it back in your own words, check.

Produce the artifact.

Not applicable in the usual sense, this page has no hands on handle of its own. Its "artifact" is upstream: it exists because every other rung in this guide produced one, and the vocabulary those handles required is what got collected here.

Pitfalls.

Treating a definition here as the whole story. A one sentence gloss on "content area" or "cache key" is enough to unblock you mid read, not enough to design one. If a term matters to the thing you're building, go read its lesson.

Assuming a term means the same thing on every platform. Several entries below are explicitly vendor specific (a Strapi documentId, an Optimizely SiteDefinition) precisely because the same concept is named and shaped differently across systems. Don't carry a vendor's exact behavior into a different vendor's product without checking.

Skipping the diagrams. Several of these terms (the lifecycle state machine, the invalidation chain, the coupled vs headless flow) are genuinely easier to hold in your head as a picture than as a sentence. The dictionary strips that away for speed; go back to the lesson when speed stops being the point.

Terms used.

This page is the terms used section for the whole guide, see below.

A.

Approval workflow
The set of review and sign off gates a content item passes through between draft and publish, sometimes legally required, sometimes purely political. Every gate is a place content stops moving, so it's a cost to be justified, not a virtue to default into.

Approved (state)
A lifecycle state where a reviewer has signed off on a draft but it is not yet live, cleared to go, waiting on a publish action or a scheduled time.

Asset
Not just a file: a binary plus its metadata (alt text, caption, credit, rights expiry, focal point), a set of generated derivatives, and a rights and approval record. Treating it as "just a JPEG" is the mistake that produces an unsearchable, unaudited media folder.

Authoring surface
The logical (and sometimes physical) part of a CMS where editors work with drafts and unpublished content, gated by authentication and permission checks the public delivery path never sees.

B.

Backfill
Populating a value for a newly added content type property on items that existed before the property was added. Never happens automatically, a new property leaves old content genuinely absent, not defaulted, until someone or something fills it in.

Block
A reusable content unit with its own type, its own properties and its own lifecycle, designed to be composed into a page rather than fixed to one. The building block that lets an editor assemble a layout instead of filling a form a developer pre designed.

Breaking change set
The full list of removed features, renamed APIs, and shifted conventions a platform's major version ships with. Costing an upgrade means costing this list against your codebase, not just reading the release notes' headline.

C.

Cache key
The identifier a cache uses to decide whether two requests can share one cached response. In a CMS, a page varies by more than URL, locale, device class, auth state and personalization segment all belong in the key, or the wrong dimension serves the wrong content to the wrong person.

Coupled CMS
An architecture where the authoring application and the delivery application are one and the same system, it holds content, resolves routes, and renders HTML. Preview, in context editing and personalization tend to come built in, at the cost of your runtime and deployment cadence being bound to the vendor's.

Content area
A property on a content type that holds an ordered list of blocks an editor assembles, rather than a fixed set of developer defined fields. The mechanism that turns "layout" from a code decision into an editorial one.

Content Delivery API
A vendor provided API surface (present even on otherwise coupled CMSs) that serves published content over HTTP for external consumption, distinct from the CMS's own rendering pipeline.

Content item
A single piece of managed content, a page, an article, a media asset, or any other discrete thing an editor creates and publishes. Never a single row overwritten in place; it exists as a stack of versions with a pointer to whichever one is currently live.

Content Lake
Sanity's name for its structured document content store, queried with GROQ.

Content type
The definition of what fields a kind of content item has, in a coupled.NET CMS, expressed directly as a class whose properties are simultaneously the storage schema, the template's data contract, and the editor's form.

Content type as class model
The pattern where a single C class definition produces three artifacts at once, storage schema, strongly typed template contract, and editor UI, because model synchronization derives all three from the same source rather than three hand kept files.

D.

DAM (Digital Asset Management)
A dedicated system for managing assets, their metadata, their rights, and their derivatives at a volume or risk level a plain media folder can't reliably track. Earns its cost when asset volume, rights exposure, or the number of consuming channels grows large enough that metadata matters more than the file.

Delivery surface
The logical (and sometimes physical) part of a CMS that serves only published content to the public, the half of the authoring/delivery split that must never be able to fetch a draft.

Dependency aware invalidation
Cache invalidation that follows the actual content graph, publishing a shared block invalidates every page that composes it, publishing an author invalidates every article referencing them, rather than purging a single URL and missing everything downstream of it.

Derivative
A resized, cropped, or re encoded version of a source asset generated for one specific placement (a thumbnail, a hero banner, a social card). Whether derivatives are generated on upload or on demand, and where they're cached, determines how fast a corrected source image actually reaches every placement.

documentId
Strapi 5's identifier for addressing records through its Document Service API, replacing the numeric id the deprecated Entity Service API used. The v4 becomes v5 codemod rewrites call sites but cannot convert an old entityId into a documentId, that conversion is manual.

Document Service API
The API Strapi 5 uses in place of the deprecated Entity Service API; findMany always returns an array, even for single types.

Draft
A saved but unpublished version of a content item, visible only to authorized editors. Editing a published item doesn't touch the published version in place, it forks a new draft alongside it, which then runs its own path back through review and approval.

E.

Editing surface
The environment an editor actually builds pages in, for example, a visual, drag and drop builder rather than a flat form. What components look like inside this surface is a real deliverable, not an afterthought to the live site render.

Embed (vs. reference)
Storing a copy of another entity's data directly inside a content item instead of pointing to it. Cheaper to read, but the copy drifts from its source the moment the source changes and nobody re syncs it.

Entity Service API
Strapi's older content access API, deprecated in Strapi 5 in favor of the Document Service API.

Expand/contract
A schema evolution discipline borrowed from relational migrations: add the new property alongside the old one, migrate every consumer over one at a time, confirm nothing still reads the old one, then remove it. The safe alternative to renaming a content type property in place, which silently orphans the old data.

Expired (state)
A lifecycle state a published item enters automatically once a pre set unpublish time passes, without any editor action at that moment.

F.

Fallback (locale)
The behavior the delivery layer exhibits when a requested locale's variant of a content item doesn't exist: serve nothing (404), fall back wholesale to a default locale, or serve a partially fallen back item mixing languages field by field. Vendor and configuration specific, must be tested, never assumed.

Field ergonomics
The idea that a content type field editors consistently misuse is a field modeled wrong, regardless of how defensible its type looks in the class definition. Training doesn't fix it, because the editors using the field will eventually turn over and the field won't.

Focal point
A marked coordinate on a source image that guides automated smart cropping, so a subject isn't cut off when a derivative crops the image to a different aspect ratio.

G.

GROQ
Sanity's query language (Graph Relational Object Queries) for retrieving structured documents from the Content Lake.

H.

Headless CMS
An architecture where content is stored and served over an API and rendering is owned entirely by a separate application. Buys front end freedom and multi channel reuse; hands back routing, layout composition, preview, link resolution and every integration seam as code you now own.

I.

In review (state)
A lifecycle state where a draft has been submitted by its author for someone else's sign off, but not yet approved or rejected.

L.

Language variant
A per locale version of a single logical content item, as distinct from a wholly separate, unrelated content item. Whether variants live as siblings on one tree node or as entries in entirely separate locale trees is a structural decision made once and expensive to reverse.

Live Preview
Contentful's mechanism (absorbing functionality from its now retired Compose app) for rendering unpublished content changes in context before publish.

Locale
A language and region pairing (e.g., de DE versus de AT) a CMS can serve distinct content or formatting for, broader than "language" alone.

Local API
Payload's server side API for querying and mutating content directly from within the same Node process, without an HTTP round trip.

M.

MACH
Microservices, API first, Cloud native, Headless, a composable architecture philosophy. Contested rather than consensus: industry commentary now documents a "MACH monolith" failure mode where orchestration overhead reintroduces the coupling the architecture was meant to remove.

Media reference
A content type property kind that points to a media asset (image, document, video) managed elsewhere in the content store, rather than embedding the asset's bytes or metadata directly on the item.

Model synchronization
The process, run when a coupled.NET CMS starts (typically after a build), by which the platform inspects content type classes and updates the underlying storage schema and editor UI to match, with no separate schema file kept in sync by hand.

O.

Off seam (extension)
Custom code that reaches into a platform's internals through a path the vendor never intended as an extension point, as opposed to a supported seam. Off seam code is the difference between a routine major version upgrade and a rewrite, because nothing obligates the vendor to keep an unsupported path stable.

Optimizely Graph
A GraphQL content query and delivery service for Optimizely CMS (renamed from "Content Graph"), which depends on the Content Delivery API as its minimum configuration and is included in the CMS 13 license.

P.

Page tree
The hierarchical structure most CMSs use to organize content, root, sections, pages beneath them. Frequently doing three jobs at once: editors' navigational filing cabinet, URL structure, and permission boundary, three separable concerns that happen to share one structure.

Page shaped model
The signature content modeling failure: a content type per marketing layout, near duplicate types differing by two fields, and structured facts buried in rich text because a design comp showed them as prose. The corrective is modeling the underlying thing (a Product, an Event) and treating layouts as renderings of it.

Personalization (vs. caching)
Serving content that depends on the viewer, which by construction can't be a single cached artifact for everyone. Reconciled by hydrating a personalized region client side, computing edge variants keyed by segment, or bypassing the cache entirely for personalized routes, each a different fidelity/cache population trade.

Preview
The path that lets an authenticated, authorized editor see unpublished content rendered exactly as it will appear live. A security boundary, not a UX nicety, the public delivery path must never be reachable through it.

Property
A single field on a content type: a piece of data an editor fills in and a template reads. Its kind (string, rich text, reference, date, selection list.) is a promise about what an editor can put there, and constrains what downstream code can safely assume.

Publish
The act of promoting one specific version of a content item to be the version the public delivery path serves. Not a save, the item's full edit history stays intact as superseded versions.

Published (state)
The lifecycle state in which a version of a content item is the one currently served to the public.

R.

Reference (content)
A content type property kind that points to another content item rather than duplicating its data. Edited once, reused everywhere it's referenced, the opposite trade from embedding.

Rich text / XHTML field
A property kind that accepts formatted, free form text and embedded markup. Deliberately unconstrained, which makes it the worst choice for any structured fact a second consumer needs to read programmatically, the single most common content modeling mistake.

Rights / license expiry
The date after which an asset's usage license no longer permits it to be served, plus the metadata field (when one exists) tracking that date. Living in a spreadsheet instead of the platform means nothing enforces it.

S.

Scheduled (state)
A lifecycle state where an approved item has a future publish time attached; nothing changes on the delivery side until a scheduler fires.

Selection list
A property kind constrained to a fixed set of options, presented to the editor as a dropdown or similar control, the structured alternative to a free text field for a value with a known, closed set of choices.

Separate tree per locale
A localization structure where each locale gets its own independent content hierarchy, editable without touching other locales. Lets markets genuinely diverge structurally, at the cost of manual, easily neglected sync between them.

Shared tree
A localization structure where one content tree node carries multiple language variants as facets of the same item. Keeps structure consistent across locales and makes "what's missing in German?" answerable, at the cost of markets being unable to diverge independently.

Superseded (state)
The lifecycle state a previously published version enters the moment a newer version is promoted to published. Not deleted, retained as history, available for diff or rollback.

Supported seam
An extension point a platform vendor explicitly intends developers to use, service registration, content events, custom property types, custom routing. Code built on a supported seam is far more likely to survive a major version upgrade than code that reaches past it.

T.

Template
The code that takes a content item's data and renders it, a page, a component, any other output. Owned and changed on the engineering cadence, and expected to tolerate absent property values on older content it didn't exist to render when that content was created.

Two cadence model
The founding observation of this whole field: developers ship templates and code on an engineering cadence measured in sprints; editors ship content on a cadence measured in hours. A CMS exists to let both happen without either team waiting on the other.

U.

Unpublished (state)
A lifecycle state an editor enters deliberately by manually pulling a live item, distinct from expired, which happens automatically on a schedule.

V.

Visual Builder
Optimizely CMS 13's default editing experience, covering pages, blocks, experiences and media; classic on page editing is off by default and, when enabled for decoupled implementations, is itself powered by Visual Builder.
