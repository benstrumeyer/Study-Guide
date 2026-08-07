# Localisation, Media, and the Assets Nobody Budgets For

> The two subsystems that eat project timelines: language variants, tree strategy and fallback semantics; and assets as metadata plus derivatives plus rights.

**Tier:** Advanced
**Lesson handle:** content-management-systems/L07-localisation-media-and-assets

## Intuition

Picture a restaurant chain rolling out a new menu. Corporate designs it once, in English, with photography, prices and descriptions. Now it has to appear in forty stores across six countries. The naive plan is "translate the menu." But translating the words is the easy 20%. The hard 80% is: does the Tokyo store get its own menu that a local manager can rearrange, or does it get a locked copy of the corporate menu with only the words swapped? What happens on day one, in the gap between "corporate approved the new dessert" and "the Japanese translation is back from the translator" — does the Tokyo menu show the dessert in English, hide it entirely, or show yesterday's dessert? And the photography — who resizes it for the physical menu board versus the app versus the printed flyer, who checks that the stock-photo licence for that beautiful ramen shot didn't expire last March, and who notices when it does?

That is localisation and media, in miniature. Every CMS project budgets for the CMS. Almost none budget properly for "what happens when this exists in more than one language" or "what happens to the picture after someone uploads it." Both get treated as afterthoughts — a checkbox for "multi-language support," a folder called `/images` — and both turn out to be entire subsystems with their own state machines, their own failure modes, and their own ways of embarrassing you in production. This lesson is about taking them as seriously as you took the content model in rung 5 and the delivery contract in rung 6, because structurally they are the same kind of problem: data that looks simple until a second consumer, a second market, or a second point in time needs something different from what you gave the first one.

## What's actually happening

### Localisation is two problems wearing one word

The word "localisation" gets used for one feature checkbox, but it is actually two separate engineering problems that happen to ship together.

**Problem one: translating content.** A content item — an article, a product description, a navigation label — needs to exist in more than one language. This is a *content structure* question: where does the German version of this article live, relative to the English one?

**Problem two: localising the site.** URL patterns, date and currency formats, right-to-left layout for Arabic or Hebrew, market-specific navigation trees, legal disclaimers that differ by jurisdiction, and whether markets can publish on their own schedule or must wait for a synchronized global release. This is a *system behaviour* question: does the site itself act differently per locale, independent of what any single piece of content says?

Conflating the two is how localisation projects blow their estimates. Translating a paragraph is a translation-workflow problem. Deciding that the French site needs an entirely different navigation because French retail law requires different disclosures is an information-architecture problem, and it can double the size of the content model. Ask which one you are solving before you scope either.

### Shared tree versus separate tree

For problem one — translating content — the CMS gives you a structural choice that has almost nothing to do with language and everything to do with how the page tree (rung 1) behaves across locales.

**Shared tree, many language versions.** There is one node in the content tree per logical page. That node holds N language variants — one per locale — as siblings or facets of the same item. Moving the page, restructuring the tree, or adding a new section happens once, and every locale inherits the structural change automatically. The practical win: "what's missing in German?" is a query you can actually run, because German either has a variant on that node or it doesn't. The practical cost: markets cannot restructure independently. If the German market genuinely needs a different navigation order, they cannot have it without either fighting the shared structure or getting an exception mechanism bolted on.

**Separate tree per locale.** Each locale gets its own independent content tree — its own hierarchy, its own set of pages, editable and reorganizable without touching any other locale. The practical win: markets that are structurally different (different legal entities, different product catalogs, different navigation needs) can actually diverge. The practical cost: keeping locales in sync becomes a manual, auditable, frequently-neglected process. Nothing stops the Japanese tree and the English tree from silently drifting apart until nobody can say with confidence what "the same page" even means across them anymore.

Neither is correct in the abstract. A global brand with tightly controlled messaging wants shared trees, because divergence is the failure mode it's trying to prevent. A multinational operating through semi-autonomous regional teams wants separate trees, because forced convergence is the failure mode it's trying to prevent. The mistake is not picking wrong — it's not picking on purpose, and discovering the default two years in when a market needs to diverge and can't, or two markets have silently diverged and nobody noticed.

```mermaid
flowchart TD
    A["Localisation strategy decision"] --> B{"Do markets need to<br/>restructure content<br/>independently?"}
    B -- "No — one global structure,<br/>translated" --> C["Shared tree,<br/>many language variants per node"]
    B -- "Yes — markets diverge<br/>structurally" --> D["Separate tree per locale"]
    C --> E["Win: 'what's missing in German?'<br/>is a simple query.<br/>Cost: markets can't diverge."]
    D --> F["Win: markets can genuinely diverge.<br/>Cost: sync is manual,<br/>drift is silent."]
```

### Fallback semantics: the question you must ask, not assume

Here is the failure mode that ships an embarrassing page to real users: an editor publishes a new article in English. Nobody has translated it into German yet. A German visitor requests that page. What happens?

There isn't a universal answer, and every CMS vendor makes its own choice — sometimes configurably, sometimes not. The possibilities, roughly in order of how surprising they are to a team that never asked the question:

- **Serve nothing / 404.** Honest, but it means a German visitor following a shared link sees an error instead of content that plainly exists in some language.
- **Serve the fallback language wholesale.** The German visitor sees the whole page in English. Not ideal, but at least it's coherent — every field is in the same language.
- **Serve a partially-fallen-back item.** Some fields (say, the title, which got machine-translated automatically) are in German, and other fields (the body, which needs a human translator) are still in English. This is the dangerous one, because it looks like a bug even when it's the system working as designed — a page that's half German and half English reads as broken to the visitor and as "did we forget to finish this?" to a stakeholder who screenshots it.
- **Serve nothing for that field, leaving a visibly empty region on an otherwise-rendered page.** Worse than the above in a different way: a hero image with no caption, a product card with no description.

The rule that follows: **verify fallback behaviour explicitly, per vendor, before launch — do not assume it.** This is not a detail to leave to default configuration. Decide, on purpose, which of the above your business can tolerate, and confirm the platform actually does that (rather than what you assumed it does) by testing the specific case: publish in one language, deliberately leave a second language variant absent, and look at what a visitor in that locale actually receives.

```mermaid
sequenceDiagram
    participant V as Visitor (locale = de-DE)
    participant D as Delivery layer
    participant CMS as Content store
    V->>D: Request /artikel/some-page
    D->>CMS: Fetch de-DE variant
    CMS-->>D: No de-DE variant exists
    Note over D,CMS: This branch point is the one<br/>every team assumes rather than tests
    alt Configured: 404 on missing locale
        D-->>V: 404 Not Found
    else Configured: fall back to default locale
        D-->>V: Full page, rendered in en-US
    else Configured: field-level fallback
        D-->>V: Page with some fields de-DE,<br/>some fields en-US (the risky one)
    end
```

### Localising the site itself

Separately from any single piece of content, the site as a system needs to behave per locale. URL structure is the first fork in the road — do all locales live under one domain with a language segment (`/de/`, `/fr/`), do they get subdomains, or entirely separate domains per market? That decision touches SEO, cookie and session scoping, and CDN configuration, and it is expensive to reverse once search engines have indexed the old structure.

Formats need to differ — dates, currency, number separators, address formats — which is a solved problem in most application frameworks but still has to be wired through the CMS's rendering path consistently, not patched in ad hoc per template. Right-to-left layout for Arabic or Hebrew is not a CSS flip; it is a design and template concern that has to be planned for, not retrofitted, because mirroring an entire page layout touches every component that assumes left-to-right flow.

And markets frequently need to **publish independently**. A German market manager needs to be able to schedule and publish the German variant of a page without waiting on, or accidentally triggering, a publish of the English variant. This sounds obvious until you notice how many content models couple "publish this item" to "publish every language variant of this item" because it was the easier thing to build. Locale-independent publishing is a real feature that has to be designed in, not a side effect you get for free from having multiple locales.

### Media is a data-modelling problem wearing a file-upload costume

The instinct when someone says "media library" is to think of a folder of JPEGs. That instinct is the whole mistake. An asset is not a file. An asset is:

- a **binary** (the actual image, video or document bytes),
- **metadata** describing it (alt text, caption, credit line, tags, focal point for smart cropping, rights expiry date),
- a set of **derivatives** (the same source image resized, cropped and re-encoded for a dozen different placements — hero banner, thumbnail, social share card, print),
- and a **rights and approval story** (who licensed it, from whom, until when, and for which uses).

Treat it as "just a file" and you get a folder full of unlabelled JPEGs that nobody can search, that get reused past their licence expiry because nothing flagged it, and that ship differently-cropped and inconsistently-sized across every placement because each template generated its own ad hoc derivative with no shared source of truth.

```mermaid
erDiagram
    ASSET ||--o{ DERIVATIVE : "generates"
    ASSET ||--|| RIGHTS : "governed by"
    ASSET ||--o{ USAGE : "referenced by"
    USAGE }o--|| CONTENT_ITEM : "appears on"
    ASSET {
        guid id
        string mimeType
        string altText
        string caption
        string credit
        point focalPoint
    }
    DERIVATIVE {
        string variant
        int width
        int height
        string format
        string cachedAt
    }
    RIGHTS {
        string licenseType
        date expiresOn
        string approvedFor
    }
    USAGE {
        ref contentItemId
        string fieldName
    }
```

Walk through the questions that "just a file" cannot answer, because they are the ones that actually cost a project time:

**Where does the binary live, and who generates derivatives?** Some platforms generate image derivatives on demand at request time and cache the result; others generate a fixed set at upload time. On-demand is flexible — a new placement doesn't require reprocessing the whole library — but it means the first request for a new size pays a generation cost, and that has to be cached somewhere in the delivery chain (rung 8's problem, arriving early).

**Who owns alt text, and is it enforced?** Alt text is accessibility-critical and SEO-relevant, and it is exactly the kind of field that gets skipped under deadline pressure unless the platform makes it required or at least visibly flagged as missing. A media library with a 40% alt-text completion rate is not a media library with a minor gap — it's an accessibility liability with a number attached.

**What happens when a licence expires on an image that's live in forty pages?** This is the question that separates a folder from a system. If rights metadata exists and is enforced, the platform can flag or pull the asset automatically and tell you every page that needs a replacement. If rights live in someone's spreadsheet, the answer is "nothing happens until legal notices it," which is the expensive way to find out.

**Is a derivative cached, and by whom?** If derivatives are cached at the edge, replacing the source image doesn't retroactively fix already-cached derivatives without an explicit purge — which means "I swapped the photo" and "the swap is live everywhere" can be separated by however long the cache TTL is, and nobody notices until someone screenshots the stale one.

### The DAM threshold

None of the above requires a dedicated Digital Asset Management system to answer — a CMS's built-in media library can, in principle, model all of it. A **DAM** earns its keep specifically when the volume of assets, the rights exposure, or the number of consuming channels grows past what ad hoc tagging in a media folder can track. If marketing produces a handful of hero images a month for one website, a media folder is fine. If a company licenses stock photography at scale, publishes to a website, an app, a partner feed and a print catalog, and has a legal team that cares about licence violations, the metadata is now the product, and a media folder that treats metadata as an afterthought will eventually cost more in legal exposure or broken pages than the DAM would have cost in licensing fees.

One platform-specific deployment fact worth knowing precisely because it constrains architecture, not because it's a general rule: an embedded DAM offering can depend on separate SaaS identity and AI services that are only available in SaaS or managed-cloud deployments, not on-premises. If your organisation runs on-premises for compliance or contractual reasons, verify this dependency before assuming the vendor's DAM module is available to you at all — it is exactly the kind of constraint that surfaces during implementation, not during the sales conversation.

## The workflow (copy this)

A repeatable sequence for adding a second locale and a real asset workflow to an existing model, in the order that actually surfaces the hard questions before launch rather than after.

1. **Decide the tree strategy before you add a single translated word.** Shared tree with language variants, or separate tree per locale? Write down the reason, tied to whether markets need to structurally diverge. This decision is expensive to reverse once content exists, so make it first.
2. **Add the second locale to one real content type**, not a throwaway test type. Translate every field, including ones easy to forget: image alt text, meta descriptions, URL slugs, call-to-action labels inside blocks.
3. **Deliberately create the gap.** Publish the primary-locale version of a page. Do *not* create the second-locale variant. Request that page as a visitor in the second locale and record exactly what comes back — 404, full fallback, partial fallback, empty fields. Do not guess this; test it.
4. **Write down the fallback behaviour as a decision, not a discovery.** If what you observed in step 3 is unacceptable, find the configuration that changes it, or plan editorial process (e.g., "nothing publishes in the primary locale until the second locale is at least placeholder-translated") to prevent the gap from ever being visible.
5. **Decide who translates and when** in the actual editorial pipeline — professional translators, in-house bilingual staff, machine translation as a first pass with human review, or a translation-management vendor integrated via webhook. This is a workflow rung-4 problem wearing localisation clothes: it's another approval gate, and it has the same cost-versus-rigour tradeoff.
6. **Model one asset properly**, not as a bare file reference. Add fields for alt text, credit, and a rights-expiry date even if your platform doesn't enforce them yet — the field existing is what makes the audit possible later.
7. **Trace where a derivative gets generated and cached.** Upload an image, request it in two different placements (e.g., thumbnail and hero), and find out whether that happened on demand or was pre-generated, and where the result is cached. If you can't answer that from documentation, answer it by observing response headers and timing on first request versus second.
8. **Simulate a rights expiry.** Set the rights-expiry date on a test asset to yesterday. Does anything happen — a flag, a report, an automatic unpublish — or does the asset keep serving silently? Know the answer before a real licence lapses on a real live asset.
9. **Document who is notified of both** — a missing translation and an expiring licence — and confirm that notification actually fires, rather than assuming a dashboard nobody checks counts as "we'll catch it."

## Produce the artifact

Add a real second locale and a real asset workflow to an existing content model before launch, and produce a short document — half a page is enough — that states:

- **Tree strategy**, and the one sentence of reasoning behind it (shared tree or separate tree, and why).
- **Fallback behaviour**, observed by actually testing the gap (step 3 above), not assumed from a settings screen.
- **Who translates, and at what point in the lifecycle** — before publish, after publish with a visible gap, or gated so nothing goes live in one locale until the others are at least placeholder-covered.
- **Where image derivatives are generated** (on upload or on demand) **and where they're cached**, along with what happens when the source image changes — does the old derivative keep serving until a cache expires or is purged?
- **What happens when a licence expires on a live asset** — an actual observed behaviour, not a hope.

This mirrors the concepts.md handle for this rung directly: the point is not to read about these subsystems but to make the platform show you its actual behaviour, because both localisation and media are exactly the areas where documented behaviour and actual behaviour diverge most often.

## Pitfalls

**Assuming fallback behaviour instead of testing it.** This is the single most common and most embarrassing mistake in this rung. A stakeholder asks "what happens if a translation isn't ready," someone answers confidently based on how they assume the platform works, and the actual behaviour — discovered in production — is different and worse. Test it before launch, every time, on every locale-aware platform, because the answer is vendor-specific and sometimes configuration-specific within one vendor.

**Coupling publish across locales by accident.** If "publish" on a shared-tree item defaults to publishing every language variant at once because that was the path of least resistance during setup, a market that isn't ready gets pushed live anyway, or a market that IS ready gets blocked waiting on one that isn't. Confirm independent publishing works before you need it to, not when a market manager is asking why they can't ship without German being ready.

**Treating alt text as optional metadata instead of a required field.** It degrades silently — nothing breaks, no error appears, the page just becomes less accessible and worse for search, one asset at a time, until an accessibility audit or a legal complaint surfaces the accumulated debt.

**Letting rights metadata live outside the CMS.** A spreadsheet tracking licence expiry dates, maintained by a person who might leave the company, is not a rights-management system — it's a countdown timer nobody's watching. If the platform has a field for it, use the field. If it doesn't, that gap is worth raising before the DAM-versus-folder decision, not after.

**Confusing "translated" with "localised."** Swapping the words without addressing date formats, currency, right-to-left layout or market-specific navigation produces a site that reads correctly sentence by sentence and is subtly wrong as a whole — a US-format date on a German page, a navigation order that makes sense for an American shopper and not a German one.

**Assuming a cached derivative updates itself when the source image changes.** Swapping a source image and confirming success by looking at the media library (which shows the new image) instead of the actual delivered page (which may still be serving a cached old derivative) is how a corrected photo appears to be live while the public is still seeing the mistake.

**Sizing the DAM decision on features instead of volume and risk.** A DAM's value is proportional to how much metadata and rights exposure exist to manage. Buying one for a five-image marketing site is overhead with no payoff; running a high-volume, multi-channel, rights-heavy media operation out of a bare media folder is the opposite mistake, discovered exactly when a licence violation or an unfindable asset costs real money.

## Terms used

- **Locale** — a language-and-region pairing (e.g., de-DE versus de-AT) that a CMS can serve distinct content or formatting for; broader than just "language."
- **Language variant** — a per-locale version of a single logical content item, as distinct from a wholly separate content item.
- **Shared tree** — one content hierarchy where each node carries multiple language variants as facets of the same item.
- **Separate tree per locale** — an independent content hierarchy per locale, editable and structurable without affecting other locales.
- **Fallback** — the behaviour the delivery layer exhibits when the requested locale's variant of a content item doesn't exist: 404, full fallback to a default locale, or field-level partial fallback.
- **Right-to-left (RTL) layout** — a page layout mirrored for languages like Arabic and Hebrew, which is a design and template concern, not a pure stylesheet flip.
- **Asset** — the combination of a binary file, its metadata, its generated derivatives, and its rights record; not simply "the file."
- **Derivative** — a resized, cropped or re-encoded version of a source asset generated for a specific placement.
- **Focal point** — a marked coordinate on a source image used to guide automated smart cropping so subjects aren't cut off in a derivative.
- **Rights / licence expiry** — the date after which an asset's usage licence no longer permits it to be served, and the metadata field (when present) that tracks it.
- **DAM (Digital Asset Management)** — a dedicated system for managing assets and their metadata, rights and derivatives at a scale or risk level a plain media folder cannot track reliably.

## Going deeper

This rung deliberately does not re-teach translation workflow, internationalisation fundamentals, or general file-upload handling — those live in their own guides: [../i18n-l10n/_index.md](../../i18n-l10n/_index.md) for the localisation fundamentals, and [../file-uploads-and-media/_index.md](../../file-uploads-and-media/_index.md) for file handling in general. What this lesson covers is the *CMS-specific* shape those subsystems take: how they interact with the page tree, the content model, and the publishing lifecycle.

Read next: [./L08-delivery-caching-and-invalidation.md](./L08-delivery-caching-and-invalidation.md), where the "cached derivative didn't update" pitfall above turns out to be a special case of a much bigger problem — the invalidation chain a publish has to traverse, and everywhere in that chain a stale copy can silently keep serving.

For the content-modelling discipline that makes an asset's metadata fields the right ones in the first place, see [./L05-content-modelling-as-data-modelling.md](./L05-content-modelling-as-data-modelling.md) and the underlying data-modelling guide at [../data-modeling/_index.md](../../data-modeling/_index.md).
