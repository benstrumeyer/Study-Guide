# Headless and the Delivery Contract

> Decoupling the CMS from the front end doesn't remove work — it relocates it, and names it precisely, from "the platform's problem" to "an API contract you now own."

**Tier:** Intermediate  ·  **Lesson handle:** Model the same small content model (one entity, one block, one locale) in a coupled CMS and in a headless one, build a minimal front end for each, and list every capability you had to write yourself on the headless side.

---

## Intuition

Think about two ways to get bread onto a dinner table.

The first way is a full-service restaurant. It has its own bakery in the back, its own dining room out front, and one staff that runs both. When you order the bread basket, the same organization baked the loaf, decided how it's plated, and carries it to your table. You never see a seam. If the restaurant wants to change how bread is presented — a different basket, a butter dish instead of oil — it just changes it, tonight, because the kitchen and the dining room are the same business talking to itself.

The second way is a wholesale bakery. It bakes excellent bread, and it will sell that bread to any restaurant, any food truck, any grocery store that wants to build a menu around it. The bakery does not know or care how you plate it, whether you serve it warm, or whether you're a five-star dining room or a sandwich cart. That's real freedom — you can build eleven different food experiences on top of the same loaves — but notice what the bakery stopped doing for you. It doesn't own your dining room anymore. It doesn't decide your presentation. It doesn't know if the loaf it shipped you this morning ever reached a customer's plate, or sat in your walk-in going stale. All of that is now yours.

A **coupled CMS** is the full-service restaurant: one application holds the content, decides the page, renders the HTML, and hands a finished plate to the browser. A **headless CMS** is the wholesale bakery: it stores content, exposes it over an API, and stops. Nothing renders. Nothing routes. Nothing decides what a page looks like. Your front end is the restaurant now, and you are the entire kitchen and dining-room staff.

This lesson is not "headless is modern and coupled is legacy," and it's not the reverse either. It's about naming, with total honesty, everything that used to be free and now has your name on it. The **delivery contract** — the API shape the CMS promises to hand you, and everything you must assume or verify about it — is the seam where that ownership actually lives. Get sloppy about the contract and you don't find out until a field is missing in production and a page renders blank.

---

## What's actually happening

### Two systems that used to be one

In a coupled CMS, "fetch the content" and "render the page" are two steps inside a single process. The CMS resolves the incoming URL against its own page tree, looks up the content type for that node, picks the matching template, and produces HTML. Because it's one system, it gets a long list of things for free: the editor's live preview is just the same rendering path run against a draft instead of a published version; in-context editing works because the editing UI and the rendering surface are the same surface; personalization can swap content mid-render because the render step has direct access to the visitor's session; and link resolution — turning "this page references that page" into a working URL — is trivial, because the CMS already knows every URL in its own tree.

A headless CMS deletes all of that by design. It stores structured content and answers queries over an API — typically REST or GraphQL — and that's the entire scope of what it does. It has no opinion about routing, no rendering path, and often no idea which of your front ends (web, mobile app, kiosk, partner feed) is asking. That is the entire value proposition: one content store can feed many channels, your front-end team can ship independently of the CMS vendor's release cycle, and you are free to build the presentation layer in whatever stack fits your team. But every one of those "for free" items from the coupled world becomes a thing your front end must build, and build correctly, because nothing downstream is checking your work.

### The delivery contract is the actual object you're designing

The **delivery contract** is not the API documentation. It's the set of promises the CMS makes about the shape of the data it hands back, and — just as important — the set of things it does *not* promise, which your front end must handle defensively anyway. A contract has at least these dimensions, and skipping any one of them is how a lesson-five modelling mistake becomes a lesson-six production incident:

- **Required versus optional fields.** Rung 2 already taught you that adding a field to a content type does not backfill existing content. In a coupled CMS, a template with a null-check catches that quietly. Over an API, a missing field is either absent from the JSON, present as `null`, or present as an empty string — and which one happens depends on the vendor, the field type, and sometimes the specific query. Your front end has to decide, per field, what "not there" means and render something sane, or the page breaks silently for every item saved before that field existed.
- **Reference resolution depth.** Rung 5's Article references an Author and a hero Asset. Over an API, does fetching the Article give you the Author's `id` only, or the Author's full record inline, or nothing until you make a second request? This is usually configurable per query, and if you don't set it deliberately you get either a chatty front end making a cascade of follow-up requests, or a bloated response carrying data you didn't need.
- **Locale shape.** Does one API call return the fields for the locale you asked for, or does it return every locale and make you pick? Rung 7 goes deep on locale fallback semantics; here, notice that the *shape of the response* already commits you to an approach before you've thought about fallback at all.
- **Ordering and pagination guarantees.** If you ask for a content area's list of blocks, is the order in the response the editorial order the editor arranged, or an implementation detail that happens to look stable in testing and silently reshuffles later? Don't assume; verify.
- **Draft versus published separation.** The public delivery path and the authoring/preview path are, at minimum, logically separate queries — sometimes literally separate API endpoints or separate auth scopes. Rung 4 called preview a security boundary rather than a feature; over an API that boundary is not automatic, it's a decision you make explicitly about which token, which endpoint, or which query parameter is allowed to see unpublished content.

None of this is a criticism of headless platforms — every vendor documents its own answers to these questions. The point of this rung is that in a coupled system you can afford to *not know* the answers, because the coupling absorbs the ambiguity for you. In a headless system, not knowing the answer is a bug waiting for the first piece of content that violates your unstated assumption.

### The diagram: same request, two very different amounts of work

```mermaid
flowchart LR
    subgraph Coupled["Coupled: one system does both jobs"]
        direction TB
        A1["Browser requests /products/kayak"] --> A2["CMS resolves the route<br/>against its own page tree"]
        A2 --> A3["CMS picks the template<br/>for that content type"]
        A3 --> A4["CMS renders HTML<br/>preview and editing built in"]
        A4 --> A5["Response"]
    end
    subgraph Headless["Headless: two systems, one contract between them"]
        direction TB
        B1["Browser requests /products/kayak"] --> B2["Your app resolves the route<br/>you own this mapping"]
        B2 --> B3["Your app fetches the Product<br/>over the content API"]
        B3 --> B4{"Contract question:<br/>is heroImage required?<br/>is category one item or many?"}
        B4 --> B5["Your app renders HTML<br/>you built preview separately"]
        B5 --> B6["Response"]
    end
```

Every box on the coupled side is the vendor's problem. Every box on the headless side, including the diamond, is yours — you wrote the route table, you wrote the fetch, you decided what happens when the contract question has no clean answer, and you wrote the render path twice (once for published, once for preview) because nothing forces those two paths to agree unless you make them agree.

### Preview is where the contract gets tested hardest

Rung 4 established that preview is a security boundary: an authenticated editor must see unpublished content rendered exactly as it will appear live, while the public path must never be able to reach that same unpublished content. In a coupled CMS this mostly falls out of the architecture — one render path, gated by who's asking. In a headless setup you build two things that must behave identically except for which version of the content they fetch, and you build the gate yourself.

```mermaid
sequenceDiagram
    participant Ed as Editor
    participant CMS as Headless CMS
    participant FE as Front end app
    participant Pub as Public visitor
    Ed->>CMS: Save draft, no publish
    Ed->>FE: Open preview link with a preview token
    FE->>CMS: Fetch draft content, using the preview token
    CMS-->>FE: Draft JSON, includes unpublished fields
    FE-->>Ed: Render draft, must match production styling exactly
    Note over FE,Pub: The public fetch path must never accept<br/>a preview token or draft content leaks
    Pub->>FE: Request the same URL, no token
    FE->>CMS: Fetch published content only
    CMS-->>FE: Published JSON
    FE-->>Pub: Render published page
```

Two things to notice in that sequence. First, the preview token is not decoration — it's the entire security boundary, and it lives in your front end's code, not the CMS's. If your public route handler ever reads that token from a query string it forgot to strip, you have a draft-content leak. Second, "must match production styling exactly" is doing a lot of work in that diagram. If the preview render path and the published render path are two different code paths — which they often are, because preview needs draft-aware fetching — they will drift apart the moment someone fixes a bug in one and forgets the other. The fix that avoids this is to make the *only* difference between the two paths be which query runs; everything downstream of the fetch — layout, components, styling — should be one shared render path, not two.

### Coupled systems aren't actually "not headless"

It's tempting to draw a hard line — coupled CMS on one side, headless CMS on the other — but that line doesn't hold up in 2026. Most serious coupled platforms also expose a delivery API alongside their rendering path, precisely so you can build a decoupled front end when you want one while keeping the authoring experience the coupled platform is good at. That means "headless" is really a spectrum of how much of the delivery contract the platform still owns for you, not a binary choice you make once per project. A team can run a coupled authoring experience and still consume that same content over an API for a mobile app, while the website itself keeps using the built-in rendering path. The delivery-contract discipline in this lesson applies the moment *any* consumer of your content goes through an API instead of through the platform's own render path — even if that platform also, elsewhere, renders HTML for you.

### Know each platform by its defining idea, not its marketing page

You don't need to memorize a feature matrix for every headless vendor. You need one sharp fact per platform that tells you what its architecture actually optimizes for — because that fact predicts where its delivery contract will be strong and where you'll have to do the work yourself.

- A document-store headless CMS built around a structured-content repository and a purpose-built query language optimizes for flexible, nested queries against arbitrary document shapes — powerful, but it means your contract questions (depth, shape, locale) get answered in that query language, and you need to actually learn it rather than treat it like generic REST.
- A platform that recently changed how it addresses individual records (moving from a numeric ID to a different kind of stable identifier) is a reminder that even the *identity* of a content item is part of the contract, and it can change between major versions in ways a simple find-and-replace cannot fix — some of that migration work is unavoidably manual.
- A platform that generates its admin UI, its API, and its query layer from one schema definition in your own codebase optimizes for keeping your model, your API and your front-end types in lockstep — the tradeoff is that the CMS becomes part of your deployable application rather than an independent service you point multiple apps at.
- An API-first SaaS platform whose delivery API added the ability to publish independently per locale is telling you something concrete about its contract: publishing is not a single global on/off switch, and your front end needs to know that a page can be "published in English, still draft in German" as a real, expected state — not an edge case.
- A platform that ships a typed schema for its delivery API, generated per content type, is handing you a contract you can check at compile time instead of discovering at runtime — worth treating as a meaningfully different, stronger guarantee than "here's some JSON, good luck."
- A coupled platform's own delivery-API product is a useful proof that the spectrum framing is real: the same vendor sells you the fully coupled experience and a bolt-on (or bundled) API layer, and which one you're actually depending on for a given consumer is a decision, not a default.

The specifics of which vendor does which of these — version numbers, exact endpoint names, current pricing and licensing status — move fast enough that this lesson deliberately doesn't pin them down. Verify against current documentation before you build against any of it. What doesn't move is the underlying question each of those defining ideas answers: *how much of the delivery contract has this platform already decided for me, and how much is still mine to write down?*

---

## The workflow (copy this)

Run this whenever you're deciding whether to go headless for a project, or whenever you're handed an existing headless setup and need to know what you actually own.

**Step 1. Pick one real content model, small.** One entity type (an Article, a Product — whatever rung 5 taught you to model as a thing, not a page), one reusable block from rung 3 (a call-to-action, a promo), and one locale. Resist the urge to model something bigger; the exercise only works if you can hold the whole model in your head.

**Step 2. Build it in a coupled CMS and render one page.** Note everything you got without writing it: routing, the editor's live preview, in-context editing, link resolution between the Article and anything it references.

**Step 3. Build the identical model in a headless CMS.** Same fields, same block, same locale. Don't add anything the coupled version didn't have.

**Step 4. Build a minimal front end against the headless API.** At minimum: a route handler, a fetch against the content API, a render of the fields, and resolution of any reference (the block, any linked content) into working output. Do not skip preview — build a second path that fetches drafts and gate it behind something a public request can't supply.

**Step 5. Write down the delivery contract you actually depended on.** For every field you rendered, note: is it guaranteed present? What happens if it's missing? For every reference, note: how deep did you resolve it, and what would happen with one more level of nesting? For the locale, note: what happens if this content has no variant in that locale — you may not know yet (that's rung 7), but note that you don't know.

**Step 6. Produce the artifact** — the side-by-side capability list described below.

---

## Produce the artifact

The deliverable is a short, honest table: everything the coupled build got automatically, against what the headless build required you to write. Below is a worked example for the small model this lesson keeps using — one Article, one CallToAction block, one locale (English) — to show the shape the real exercise should take. Fill in your own specifics; a copy of this table with the vendor names swapped is not the artifact, a table built from your own build is.

| Capability | Coupled build | Headless build |
|---|---|---|
| Route `/articles/{slug}` to the right content | Built in — the CMS resolves against its page tree | You wrote the route table and the slug lookup |
| Pick a template for the Article type | Built in — type-to-template binding is native | You wrote the component that maps the fetched JSON to markup |
| Render the CallToAction block inside the article body | Built in — content-area rendering handles composed blocks natively | You wrote a switch/lookup from block `type` to a component, and handled an unrecognized block type gracefully |
| Resolve the Article's Author reference into a name and a link | Built in — the CMS knows its own tree and resolves links automatically | You decided how deep to resolve (inline vs a second fetch) and wrote the link-building logic yourself |
| Preview an unpublished draft, styled identically to production | Built in — same render path, gated by session | You built a second fetch path (draft-aware, token-gated) and had to actively keep it in sync with the published render path |
| Handle a field added after content already existed | Built in — template code already null-checks; editors see the new field immediately | You had to decide, per field, what "absent in the JSON" renders as, and verify the CMS's actual behavior for that field type rather than assume |
| Serve a second channel (say, a partner feed) from the same content | Requires exposing a bolt-on delivery API — extra work even in the coupled system | Free by construction — the API you already built for the web front end serves the second channel with no new plumbing |
| Ship a front-end change without touching the CMS at all | Not generally true — front end and CMS are one deployable | True by construction — front end and content store deploy independently |

Read the last two rows carefully: the artifact isn't an argument that headless is strictly more work. It's evidence for the actual tradeoff — headless *front-loads* work into things you build once (routing, preview, reference resolution) and then reuse across channels, while coupled *defers* that work by keeping you inside one system, at the cost of that system owning your rendering, your runtime and your release cadence. Your finished table should let you say, in one sentence per row, exactly which side is paying for which capability — because that's the sentence you'll need at rung 10 when you defend a platform choice.

---

## Pitfalls

**Pitfall 1: Treating "it worked in my test content" as proof the contract is solid.**
Test content is almost always complete — every field filled in, one locale, no legacy items from before a schema change. Production content is not. The contract failure that ships is always the field that's been optional since a migration eighteen months ago, tested against content created yesterday.
*Fix:* Deliberately test against an item missing every optional field, and against an item created before your most recent schema change, before calling the front end done.

**Pitfall 2: Building preview as an afterthought, as a second render path that isn't actually the same code.**
It's tempting to hack preview together late — a quick page that fetches the draft and reuses "most of" the production markup. "Most of" is exactly where the drift starts, and drift here means editors stop trusting preview and start publishing-to-check, which defeats the entire point of having a lifecycle (rung 4).
*Fix:* Design the fetch layer so the *only* code that differs between preview and production is which query you run — draft versus published. Every layout, component and style downstream of that fetch should be identical code, not a parallel copy.

**Pitfall 3: Assuming reference resolution depth is free or automatic.**
A response that includes an Author's full record inline feels convenient until the Author record grows a dozen fields you don't render, or until a circular reference (an Article referencing a Topic that lists its own top Articles) resolves infinitely and someone has to cap the depth.
*Fix:* Decide reference depth deliberately per query, verify it against the vendor's actual behavior rather than the first response you happened to get, and cap anything that could recurse.

**Pitfall 4: Not versioning your assumptions about the contract.**
A CMS vendor changes how a field is represented, or how an identifier is addressed, between major versions. If your front end was written against undocumented assumptions rather than the vendor's stated guarantees, that change breaks you silently — no compile error, just a page that renders wrong in production.
*Fix:* Where the platform offers typed schemas or a formal contract for its delivery API, use them, and treat any behavior you're relying on that isn't in that formal contract as a liability, not a convenience.

**Pitfall 5: Forgetting the public fetch path can never accept preview credentials.**
The most damaging headless bug in this category is a preview token or draft-content flag that leaks into the public route — either because a query parameter wasn't stripped, or because a "just for testing" shortcut left a debug flag reachable in production.
*Fix:* Make the public path structurally incapable of requesting draft content — a different endpoint, a different auth scope, not a runtime `if` that a future change could flip. Rung 4's framing holds here exactly: preview is a security boundary, and boundaries should be enforced by structure, not convention.

**Pitfall 6: Under-estimating link resolution because it "just worked" in the demo.**
In a coupled CMS, every reference between content items resolves to a working URL automatically, because the CMS owns the whole tree. In headless, resolving "this Article references that Author" into an actual `<a href>` is code you write — and it's easy to get right for one reference and quietly wrong the moment a reference points at content in a different locale, or content that's been unpublished.
*Fix:* Write the link-resolution logic once, centrally, and explicitly decide what it does when the target is missing, unpublished, or in another locale — don't let each component that happens to render a link reinvent that decision differently.

**Pitfall 7: Picking headless because it's the modern default, without a front-end team that can absorb the bill.**
Rung 6's honest summary is that headless hands back routing, layout, preview, link resolution and every integration seam as code you permanently own. A team without the front-end capacity to build and maintain that is not getting freedom from the choice — it's getting a smaller, worse-maintained version of what the coupled platform would have given them for free.
*Fix:* Before choosing headless, do the exercise this lesson's artifact demands, honestly, and read the "who owns this" column against your actual team's staffing — not against the vendor's marketing page.

---

## Terms used

- **Coupled CMS** — A CMS where the authoring application and the delivery application are the same system: it resolves routes, renders HTML, and gives you preview, in-context editing and link resolution as inherent behavior of that single system.

- **Headless CMS** — A CMS that stores and serves content over an API and renders nothing. Routing, layout, preview and link resolution become the responsibility of whatever consumes the API.

- **Delivery contract** — The set of promises a content API makes about the shape of its responses (which fields are guaranteed, how references resolve, how locale is represented, how draft and published content are separated) plus everything it doesn't promise that a consumer must handle defensively anyway.

- **Content API** — The interface (commonly REST or GraphQL) through which a headless CMS exposes stored content to any consumer. The specific shape and query language differ by vendor; verify current documentation rather than assuming REST conventions apply universally.

- **Reference resolution depth** — How far a query follows references between content items before stopping — whether a fetched item includes only the identifier of what it references, or the full referenced record inline, or something in between. An under-specified depth produces either chatty follow-up requests or bloated, over-fetched responses.

- **Preview mode** — The authenticated path that lets an editor fetch and render unpublished (draft) content. In a headless setup this is a separate, deliberately gated fetch path that must be kept behaviorally identical to the public render path except for which content version it retrieves.

- **Link resolution** — Turning a reference between content items into a working URL. Automatic in a coupled CMS because the platform owns its own page tree; code you write yourself in a headless setup.

- **Draft versus published separation** — The requirement that a public request can never retrieve unpublished content. In a headless system this is enforced by which endpoint, token or auth scope a request uses — not by a runtime check that could be bypassed.

- **Headless spectrum** — The recognition that "headless" is not a strict binary: many coupled platforms also expose a delivery API, and many "headless" builds still lean on platform-provided tooling. The real question per project is how much of the delivery contract the platform has already decided for you.

---

## Going deeper

**Read:** Pick one headless platform's current API reference and one coupled platform's current delivery-API reference, and read only the sections describing field nullability, reference resolution and draft/preview access. That narrow slice tells you more about the real delivery contract than any feature comparison page will.

**Practice:** Take the artifact table from this lesson and extend it with a second locale and a broken reference (an Article whose Author was deleted). Watch what actually happens in both builds — the coupled build likely degrades gracefully because the platform has opinions about dangling references; the headless build's behavior is entirely a function of code you did or didn't write.

**The connection to the next rung:** This lesson assumed one locale and clean media references to keep the contract legible. Rung 7 ([./L07-localisation-media-and-assets.md](./L07-localisation-media-and-assets.md)) removes both simplifications at once — it's where the delivery contract you just designed has to answer "what do I return when the German variant doesn't exist" and "what exactly is an asset, structurally, once it's more than a file." Rung 8 ([./L08-delivery-caching-and-invalidation.md](./L08-delivery-caching-and-invalidation.md)) then asks the question this lesson deliberately deferred: once your front end is fetching over an API instead of receiving rendered HTML, where does caching live, and what invalidates it when an editor publishes. Both rungs assume you can already state, precisely, what your delivery contract promises — which is exactly what this lesson's artifact forces you to write down. For the underlying data-modelling judgment this lesson depends on, see rung 5 ([./L05-content-modelling-as-data-modelling.md](./L05-content-modelling-as-data-modelling.md)) and the full concepts route in [../concepts.md](../concepts.md).
