# Content Management Systems — Dictionary

> Every term a reader meets across the ten-lesson ladder, defined plainly in one or two sentences.

**Tier:** Reference
**Lesson handle:** content-management-systems/dictionary

## Intuition

A guide like this one accumulates vocabulary the way any specialist trade does — a "content area" means something precise here, not what it sounds like on first hearing, and "headless" is doing a lot of work in one word. This page is the pocket glossary: every term the ten lessons actually use, in plain English, in one place, so you can look a word up in five seconds instead of hunting back through a lesson to find where it was first defined.

## What's actually happening

Terms are grouped alphabetically under letter headings, the way a paper dictionary is. Each entry is deliberately short — one or two sentences — because the *teaching* of each concept, with its analogies and diagrams, already happened in the lesson where it belongs. This page exists to remind, not to re-teach. Where a term is specific to one vendor or one platform, that is called out in the definition itself, because this guide is careful never to let a platform-specific detail masquerade as how "a CMS" universally works.

## The workflow (copy this)

Use this page the way you'd use any reference: not front-to-back, but by lookup. A practical loop —

1. Hit an unfamiliar term while reading a lesson or working the handle for a rung.
2. Jump here, find it under its first letter, read the one or two sentences.
3. If the definition alone doesn't land, follow back to the lesson that actually teaches the concept — every term below traces to a specific rung, and the lesson is where the depth lives.
4. If you're studying for recall rather than looking something up mid-task, read one letter section at a time and self-test: cover the definition, say it back in your own words, check.

## Produce the artifact

Not applicable in the usual sense — this page has no hands-on handle of its own. Its "artifact" is upstream: it exists because every other rung in this guide produced one, and the vocabulary those handles required is what got collected here.

## Pitfalls

**Treating a definition here as the whole story.** A one-sentence gloss on "content area" or "cache key" is enough to unblock you mid-read, not enough to design one. If a term matters to the thing you're building, go read its lesson.

**Assuming a term means the same thing on every platform.** Several entries below are explicitly vendor-specific (a Strapi `documentId`, an Optimizely `SiteDefinition`) precisely because the same *concept* is named and shaped differently across systems. Don't carry a vendor's exact behavior into a different vendor's product without checking.

**Skipping the diagrams.** Several of these terms (the lifecycle state machine, the invalidation chain, the coupled-vs-headless flow) are genuinely easier to hold in your head as a picture than as a sentence. The dictionary strips that away for speed; go back to the lesson when speed stops being the point.

## Terms used

This page *is* the terms-used section for the whole guide — see below.

---

## A

**Approval workflow**
The set of review-and-sign-off gates a content item passes through between draft and publish — sometimes legally required, sometimes purely political. Every gate is a place content stops moving, so it's a cost to be justified, not a virtue to default into.

**Approved (state)**
A lifecycle state where a reviewer has signed off on a draft but it is not yet live — cleared to go, waiting on a publish action or a scheduled time.

**Asset**
Not just a file: a binary plus its metadata (alt text, caption, credit, rights expiry, focal point), a set of generated derivatives, and a rights-and-approval record. Treating it as "just a JPEG" is the mistake that produces an unsearchable, unaudited media folder.

**Authoring surface**
The logical (and sometimes physical) part of a CMS where editors work with drafts and unpublished content, gated by authentication and permission checks the public delivery path never sees.

## B

**Backfill**
Populating a value for a newly added content-type property on items that existed before the property was added. Never happens automatically — a new property leaves old content genuinely absent, not defaulted, until someone or something fills it in.

**Block**
A reusable content unit with its own type, its own properties and its own lifecycle, designed to be composed into a page rather than fixed to one. The building block that lets an editor assemble a layout instead of filling a form a developer pre-designed.

**Breaking-change set**
The full list of removed features, renamed APIs, and shifted conventions a platform's major version ships with. Costing an upgrade means costing this list against your codebase, not just reading the release notes' headline.

## C

**Cache key**
The identifier a cache uses to decide whether two requests can share one cached response. In a CMS, a page varies by more than URL — locale, device class, auth state and personalization segment all belong in the key, or the wrong dimension serves the wrong content to the wrong person.

**Coupled CMS**
An architecture where the authoring application and the delivery application are one and the same system — it holds content, resolves routes, and renders HTML. Preview, in-context editing and personalization tend to come built in, at the cost of your runtime and deployment cadence being bound to the vendor's.

**Content area**
A property on a content type that holds an ordered list of blocks an editor assembles, rather than a fixed set of developer-defined fields. The mechanism that turns "layout" from a code decision into an editorial one.

**Content Delivery API**
A vendor-provided API surface (present even on otherwise-coupled CMSs) that serves published content over HTTP for external consumption, distinct from the CMS's own rendering pipeline.

**Content item**
A single piece of managed content — a page, an article, a media asset, or any other discrete thing an editor creates and publishes. Never a single row overwritten in place; it exists as a stack of versions with a pointer to whichever one is currently live.

**Content Lake**
Sanity's name for its structured-document content store, queried with GROQ.

**Content type**
The definition of what fields a kind of content item has — in a coupled .NET CMS, expressed directly as a class whose properties are simultaneously the storage schema, the template's data contract, and the editor's form.

**Content-type-as-class model**
The pattern where a single C# class definition produces three artifacts at once — storage schema, strongly-typed template contract, and editor UI — because model synchronization derives all three from the same source rather than three hand-kept files.

## D

**DAM (Digital Asset Management)**
A dedicated system for managing assets, their metadata, their rights, and their derivatives at a volume or risk level a plain media folder can't reliably track. Earns its cost when asset volume, rights exposure, or the number of consuming channels grows large enough that metadata matters more than the file.

**Delivery surface**
The logical (and sometimes physical) part of a CMS that serves only published content to the public — the half of the authoring/delivery split that must never be able to fetch a draft.

**Dependency-aware invalidation**
Cache invalidation that follows the actual content graph — publishing a shared block invalidates every page that composes it, publishing an author invalidates every article referencing them — rather than purging a single URL and missing everything downstream of it.

**Derivative**
A resized, cropped, or re-encoded version of a source asset generated for one specific placement (a thumbnail, a hero banner, a social card). Whether derivatives are generated on upload or on demand — and where they're cached — determines how fast a corrected source image actually reaches every placement.

**`documentId`**
Strapi 5's identifier for addressing records through its Document Service API, replacing the numeric `id` the deprecated Entity Service API used. The v4→v5 codemod rewrites call sites but cannot convert an old `entityId` into a `documentId` — that conversion is manual.

**Document Service API**
The API Strapi 5 uses in place of the deprecated Entity Service API; `findMany()` always returns an array, even for single types.

**Draft**
A saved but unpublished version of a content item, visible only to authorized editors. Editing a published item doesn't touch the published version in place — it forks a new draft alongside it, which then runs its own path back through review and approval.

## E

**Editing surface**
The environment an editor actually builds pages in — for example, a visual, drag-and-drop builder rather than a flat form. What components look like *inside* this surface is a real deliverable, not an afterthought to the live-site render.

**Embed (vs. reference)**
Storing a copy of another entity's data directly inside a content item instead of pointing to it. Cheaper to read, but the copy drifts from its source the moment the source changes and nobody re-syncs it.

**Entity Service API**
Strapi's older content-access API, deprecated in Strapi 5 in favor of the Document Service API.

**Expand/contract**
A schema-evolution discipline borrowed from relational migrations: add the new property alongside the old one, migrate every consumer over one at a time, confirm nothing still reads the old one, then remove it. The safe alternative to renaming a content-type property in place, which silently orphans the old data.

**Expired (state)**
A lifecycle state a published item enters automatically once a pre-set unpublish time passes, without any editor action at that moment.

## F

**Fallback (locale)**
The behavior the delivery layer exhibits when a requested locale's variant of a content item doesn't exist: serve nothing (404), fall back wholesale to a default locale, or serve a partially-fallen-back item mixing languages field by field. Vendor- and configuration-specific — must be tested, never assumed.

**Field ergonomics**
The idea that a content-type field editors consistently misuse is a field modeled wrong, regardless of how defensible its type looks in the class definition. Training doesn't fix it, because the editors using the field will eventually turn over and the field won't.

**Focal point**
A marked coordinate on a source image that guides automated smart-cropping, so a subject isn't cut off when a derivative crops the image to a different aspect ratio.

## G

**GROQ**
Sanity's query language (Graph-Relational Object Queries) for retrieving structured documents from the Content Lake.

## H

**Headless CMS**
An architecture where content is stored and served over an API and rendering is owned entirely by a separate application. Buys front-end freedom and multi-channel reuse; hands back routing, layout composition, preview, link resolution and every integration seam as code you now own.

## I

**In review (state)**
A lifecycle state where a draft has been submitted by its author for someone else's sign-off, but not yet approved or rejected.

## L

**Language variant**
A per-locale version of a single logical content item, as distinct from a wholly separate, unrelated content item. Whether variants live as siblings on one tree node or as entries in entirely separate locale trees is a structural decision made once and expensive to reverse.

**Live Preview**
Contentful's mechanism (absorbing functionality from its now-retired Compose app) for rendering unpublished content changes in context before publish.

**Locale**
A language-and-region pairing (e.g., de-DE versus de-AT) a CMS can serve distinct content or formatting for — broader than "language" alone.

**Local API**
Payload's server-side API for querying and mutating content directly from within the same Node process, without an HTTP round trip.

## M

**MACH**
Microservices, API-first, Cloud-native, Headless — a composable-architecture philosophy. Contested rather than consensus: industry commentary now documents a "MACH monolith" failure mode where orchestration overhead reintroduces the coupling the architecture was meant to remove.

**Media reference**
A content-type property kind that points to a media asset (image, document, video) managed elsewhere in the content store, rather than embedding the asset's bytes or metadata directly on the item.

**Model synchronization**
The process, run when a coupled .NET CMS starts (typically after a build), by which the platform inspects content-type classes and updates the underlying storage schema and editor UI to match — with no separate schema file kept in sync by hand.

## O

**Off-seam (extension)**
Custom code that reaches into a platform's internals through a path the vendor never intended as an extension point, as opposed to a *supported seam*. Off-seam code is the difference between a routine major-version upgrade and a rewrite, because nothing obligates the vendor to keep an unsupported path stable.

**Optimizely Graph**
A GraphQL content query and delivery service for Optimizely CMS (renamed from "Content Graph"), which depends on the Content Delivery API as its minimum configuration and is included in the CMS 13 license.

## P

**Page tree**
The hierarchical structure most CMSs use to organize content — root, sections, pages beneath them. Frequently doing three jobs at once: editors' navigational filing cabinet, URL structure, and permission boundary — three separable concerns that happen to share one structure.

**Page-shaped model**
The signature content-modeling failure: a content type per marketing layout, near-duplicate types differing by two fields, and structured facts buried in rich text because a design comp showed them as prose. The corrective is modeling the underlying thing (a Product, an Event) and treating layouts as renderings of it.

**Personalization (vs. caching)**
Serving content that depends on the viewer, which by construction can't be a single cached artifact for everyone. Reconciled by hydrating a personalized region client-side, computing edge variants keyed by segment, or bypassing the cache entirely for personalized routes — each a different fidelity/cache-population trade.

**Preview**
The path that lets an authenticated, authorized editor see unpublished content rendered exactly as it will appear live. A security boundary, not a UX nicety — the public delivery path must never be reachable through it.

**Property**
A single field on a content type: a piece of data an editor fills in and a template reads. Its *kind* (string, rich text, reference, date, selection list…) is a promise about what an editor can put there, and constrains what downstream code can safely assume.

**Publish**
The act of promoting one specific version of a content item to be the version the public delivery path serves. Not a save — the item's full edit history stays intact as superseded versions.

**Published (state)**
The lifecycle state in which a version of a content item is the one currently served to the public.

## R

**Reference (content)**
A content-type property kind that points to another content item rather than duplicating its data. Edited once, reused everywhere it's referenced — the opposite trade from embedding.

**Rich-text / XHTML field**
A property kind that accepts formatted, free-form text and embedded markup. Deliberately unconstrained, which makes it the worst choice for any structured fact a second consumer needs to read programmatically — the single most common content-modeling mistake.

**Rights / license expiry**
The date after which an asset's usage license no longer permits it to be served, plus the metadata field (when one exists) tracking that date. Living in a spreadsheet instead of the platform means nothing enforces it.

## S

**Scheduled (state)**
A lifecycle state where an approved item has a future publish time attached; nothing changes on the delivery side until a scheduler fires.

**Selection list**
A property kind constrained to a fixed set of options, presented to the editor as a dropdown or similar control — the structured alternative to a free-text field for a value with a known, closed set of choices.

**Separate tree per locale**
A localization structure where each locale gets its own independent content hierarchy, editable without touching other locales. Lets markets genuinely diverge structurally, at the cost of manual, easily-neglected sync between them.

**Shared tree**
A localization structure where one content-tree node carries multiple language variants as facets of the same item. Keeps structure consistent across locales and makes "what's missing in German?" answerable, at the cost of markets being unable to diverge independently.

**Superseded (state)**
The lifecycle state a previously-published version enters the moment a newer version is promoted to published. Not deleted — retained as history, available for diff or rollback.

**Supported seam**
An extension point a platform vendor explicitly intends developers to use — service registration, content events, custom property types, custom routing. Code built on a supported seam is far more likely to survive a major-version upgrade than code that reaches past it.

## T

**Template**
The code that takes a content item's data and renders it — a page, a component, any other output. Owned and changed on the engineering cadence, and expected to tolerate absent property values on older content it didn't exist to render when that content was created.

**Two-cadence model**
The founding observation of this whole field: developers ship templates and code on an engineering cadence measured in sprints; editors ship content on a cadence measured in hours. A CMS exists to let both happen without either team waiting on the other.

## U

**Unpublished (state)**
A lifecycle state an editor enters deliberately by manually pulling a live item — distinct from *expired*, which happens automatically on a schedule.

## V

**Visual Builder**
Optimizely CMS 13's default editing experience, covering pages, blocks, experiences and media; classic on-page editing is off by default and, when enabled for decoupled implementations, is itself powered by Visual Builder.
