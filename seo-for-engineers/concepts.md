---
title: "SEO for Engineers: CONCEPTS Ladder"
tags: [seo, crawling, indexing, rendering, canonicalisation, structured-data, hreflang, study-guide, concepts]
---

# SEO for Engineers — Concepts

This guide is about the half of search optimisation that is actually a systems problem. A front-end engineer told to "make it SEO-friendly" is usually being handed a bundle of unrelated concerns: some genuinely theirs (can the page be fetched, does it render without JavaScript, does it return the right status code, does it collapse into a duplicate, will the replatform delete a year of rankings), and some that are not theirs at all (is anyone searching for this, is the writing good, does anyone link to us). The ladder below teaches the first set and gives you the vocabulary to hand back the second set without sounding obstructive.

The order is not arbitrary. You cannot reason about rendering strategy until you know the crawl-render-index pipeline has three separate stages with three separate failure modes. You cannot fix duplicate content until you understand that a redirect outranks a canonical tag. You cannot use `noindex` safely until you know that `Disallow` hides it. And the judgment rung at the top — which requests deserve engineering time, how to migrate without loss, which of your beliefs have expired — only means anything once you can actually operate every mechanism beneath it.

Each rung names its concept cluster, explains it, and ends with a **handle**: a concrete artifact you produce that proves you own the rung rather than recognise it. Every specific directive, threshold and product name below is a pointer to verify against Google's current documentation. This field deprecates things quietly, and Rung 10 is mostly about that.

---

## Rung 1 — [Beginner] What a Search Engine Actually Does

**Cluster: Discovery, crawling, rendering, indexing, ranking as five distinct stages; mobile-first indexing; the boundary between engineering levers and content/marketing levers.**

Search is not a black box that likes or dislikes your site. It is a pipeline, and each stage can fail independently. A URL must first be **discovered** (found in a link, a sitemap, a redirect). It must then be **crawled** — actually fetched over HTTP, which is where robots.txt and status codes live. If it depends on JavaScript it must be **rendered**, which happens later and separately. It must be **indexed**: stored, deduplicated against similar URLs, and understood. Only then can it be **ranked** against a query. The single most useful reflex you can build is asking *which stage failed* before proposing a fix, because "Google cannot fetch this" and "we rank ninth for this" are not the same problem and share no remedies.

The second thing to internalise at the ground floor is the ownership boundary, because it will save you months of misdirected work. Engineers own fetchability, status codes and redirects, URL design, what appears in the initial HTML, rendering strategy, markup and structured data, site graph shape, and migration safety. Content and marketing own topic selection, search intent, writing quality, freshness, and the external links and brand recognition that dominate ranking outcomes. Being indexed is a *precondition* for ranking, never a *cause* of it — a perfectly engineered page about something nobody searches for ranks for nothing, and that is not a bug you can fix in code. One structural fact colours everything: Google has indexed **mobile-first universally since July 2024**, so the mobile rendering of your page simply *is* the page as far as indexing is concerned. Content hidden on mobile is content Google may not have.

```mermaid
flowchart TD
    A["URL discovered<br/>(link, sitemap, redirect)"] --> B{"robots.txt<br/>allows fetch?"}
    B -->|no| B1["Not crawled.<br/>Directives on the page<br/>are never seen."]
    B -->|yes| C["Crawl: HTTP fetch"]
    C --> D{"Status code?"}
    D -->|"3xx"| D1["Follow redirect<br/>(up to 10 hops)"]
    D1 --> C
    D -->|"4xx / 410"| D2["Dropped from index,<br/>crawl frequency falls"]
    D -->|"429 / 5xx"| D3["Crawl rate cut, URL kept —<br/>eventually dropped if persistent"]
    D -->|"200"| E["Parse initial HTML:<br/>links, metadata, directives"]
    E --> F["Render queue"]
    F --> G["Render: headless<br/>evergreen Chromium"]
    G --> H["Index: dedupe, canonicalise,<br/>understand"]
    H --> I["Eligible for ranking"]
    E -.->|"links found here<br/>are crawled sooner"| A
```

**Handle:** Take one real page that is missing from Google and write a one-paragraph diagnosis that names the *stage* it failed at and the evidence for that stage, before proposing any fix.

---

## Rung 2 — [Novice] URLs, Status Codes, and Redirects

**Cluster: The HTTP response as the crawler-facing API; indexing effects of 200/301/308/302/303/307/304/404/410/429/5xx; redirect chains and the 10-hop limit; soft 404s; URL design as a stability contract.**

Before any markup matters, the response line matters. Each status code has a documented indexing consequence and you should know them the way you know HTTP semantics generally, because here they are not advisory. **200** makes a URL eligible and queues it for rendering. **301** and **308** are permanent moves and the *strongest* consolidation signal you can send — stronger than any tag. **302**, **303** and **307** are temporary and weak; they tell Google to keep the old URL as the canonical, which is exactly wrong if you actually moved. **304** changes nothing about indexing beyond signal recalculation. **404**, **410**, **400** and **403** get the URL removed and reduce how often the crawler returns. **429** and **5xx** are read as "come back later": crawl rate drops, the indexed URL is preserved, but persistent 5xx eventually drops it anyway. Google will follow up to **10 redirect hops**, which sounds generous until a CDN rule, a locale redirect and a trailing-slash normaliser stack up on one request.

Two failure patterns deserve names. A **soft 404** is a 200 response whose body is an error or is empty — a client-rendered "page not found" screen is the canonical example, since the server happily returned 200 before the JavaScript decided otherwise. It is worse than an honest 404 because the crawler keeps coming back and may index the nothing. And a **redirect chain** is what happens when nobody owns the redirect map: each hop costs latency for users and budget for crawlers, and chains are the standard way a migration loses value even when every individual redirect is technically correct. Underneath both sits URL design, which is a stability contract: a URL is an identity, and changing it without a 301 is deletion. Keep them lowercase, hyphenated, hierarchical, free of session identifiers, and — most importantly — *stable*, because every redirect you avoid needing is a hop you never have to maintain.

**Handle:** Crawl a real site and produce a table of every non-200 response: the URL, the code, whether it is intentional, the chain length if it redirects, and the fix. Include at least one soft 404 you found by checking body content rather than status.

---

## Rung 3 — [Novice] What the Crawler Sees — Source vs Rendered DOM

**Cluster: Crawling, rendering and indexing as three stages; the Web Rendering Service; the render queue; CSR failure modes; WRS caching and asset fingerprinting; why JS-injected `noindex` fails; URL Inspection as the verification tool.**

This is the rung where front-end engineers stop guessing. Google processes JavaScript-dependent pages in **three distinct stages: crawling, then rendering, then indexing**. Googlebot fetches and parses the initial HTML first — that is where it harvests links to discover more URLs and where it reads directives. Pages returning 200 are then queued for rendering, where a **headless evergreen Chromium**, the Web Rendering Service, executes the JavaScript. Only after that does the rendered result reach indexing. Google publishes no figure for how long the queue takes and says only that wait times vary, so you should never quote one — but you must design as though rendering is *later and separate*, not simultaneous. The practical consequence is that anything present only in the initial HTML is fast and reliable, and anything that requires rendering is slower and more fragile.

The failure modes follow directly. Content that appears only after a client-side fetch, or only after an interaction, may be missed or delayed. Navigation built from `onClick` handlers or `<div>`s instead of real `<a href>` links removes the link graph from the parse stage entirely, so discovery stalls. Metadata injected after paint arrives late or not at all. Two specific gotchas are worth memorising because they bite hard. First, the **WRS caches aggressively and may ignore your caching headers** — the documented mitigation is content fingerprinting in asset filenames, so a new build is a new URL. Second, **`noindex` injected via JavaScript is unreliable**: if Google sees `noindex` in the initial HTML it may skip rendering and JS execution altogether, so "we remove it client-side" does not work. Verification is not optional here, and the tool is **URL Inspection** in Search Console, which shows the rendered HTML and a mobile screenshot; PageSpeed Insights covers the performance side. The Mobile-Friendly Test was retired in December 2023 and its URL removed in 2024, so any workflow still pointing at it is dead.

**Handle:** For one real route, produce a side-by-side diff of the view-source HTML and the rendered DOM, listing every piece of content, every link, and every meta tag that exists only post-render — then classify each as acceptable or a defect.

---

## Rung 4 — [Intermediate] Rendering Architecture Through an SEO Lens

**Cluster: CSR, SSR, SSG and incremental regeneration judged by what reaches the first response; staleness windows; the framework surfaces — Next.js 16 Metadata API, `sitemap.ts`/`robots.ts`, `cacheComponents` and `use cache`; Astro 7.x islands.**

Now that you know rendering is a separate, later stage, the architecture question becomes precise: **is the content in the first HTTP response, and if not, what breaks while we wait?** Pure client rendering returns a shell; content, links and metadata all depend on the render stage, so discovery is deferred and updates propagate slowly. It is important to be accurate rather than dramatic here — CSR is not automatically invisible to Google, it is fragile and slow to update, and the distinction matters when you are arguing for a rewrite. Static generation puts complete HTML in the first byte, is trivially cacheable, and removes the render stage from the critical path entirely; its costs are build-time coupling, staleness between builds, and build duration at scale. Server rendering gives fresh HTML per request at the cost of server time, TTFB risk, and a caching layer you now have to design. Incremental regeneration buys static economics with a bounded staleness window — and the SEO-relevant question is what a crawler sees *inside* that window.

The decision is per route, not per project. A marketing page, a product detail page, a search-results page and a logged-in dashboard have completely different answers, and the dashboard's answer is often "this should not be indexed at all." Concretely, in **Next.js 16** (16.3.0 is current stable as of August 2026) the surfaces you use are the Metadata API — `export const metadata` for static cases and async `generateMetadata()` for dynamic ones, receiving `params` and `searchParams` as Promises since 15 and a `parent: ResolvingMetadata` for merging — plus `alternates.canonical` and `alternates.languages`, and the `sitemap.ts` / `robots.ts` file conventions returning `MetadataRoute.Sitemap` and `MetadataRoute.Robots`. Caching in 16 is unified under **`cacheComponents`**, which folds in Partial Prerendering and enables the `use cache` directive with `cacheLife` and `cacheTag`; the old `experimental.ppr` and `experimental_ppr` flags were removed and `unstable_cache` is superseded. **Astro 7.x** is the islands-first alternative where the default is static HTML with JavaScript opted into per component. Learn the mechanism, treat the API names as version-pinned, and check them.

```mermaid
flowchart TD
    S["A route needs a<br/>rendering strategy"] --> Q1{"Should it be<br/>indexed at all?"}
    Q1 -->|no| N["Client-render freely.<br/>Add noindex, keep it<br/>out of the sitemap."]
    Q1 -->|yes| Q2{"Content changes<br/>how often?"}
    Q2 -->|"rarely, known at build"| SG["Static generation:<br/>full HTML at first byte"]
    Q2 -->|"often, but staleness<br/>of minutes is fine"| ISR["Incremental regeneration:<br/>bounded staleness window"]
    Q2 -->|"per request, or<br/>personalised"| Q3{"Is the indexable part<br/>the personalised part?"}
    Q3 -->|no| SG2["Static shell +<br/>client-side personalisation"]
    Q3 -->|yes| SSR["Server render.<br/>Watch TTFB, design<br/>the cache layer."]
    SG --> V["Verify with URL Inspection:<br/>is the content in the<br/>first response?"]
    ISR --> V
    SG2 --> V
    SSR --> V
```

**Handle:** Write a one-page rendering decision record for a real application that assigns every route group a strategy, states the staleness window each accepts, and names the crawler-visible consequence of each choice.

---

## Rung 5 — [Intermediate] Canonicalisation and Duplicate URLs

**Cluster: Why one page becomes many URLs; the signal hierarchy — redirects > `rel="canonical"` > sitemap inclusion, plus implicit signals; canonical as a hint not a directive; the `Link:` header; cross-domain canonicals; the classic anti-patterns.**

A site does not have pages, it has URLs, and duplicate URLs are the most common engineering-caused search defect there is. They arrive from everywhere: `http` versus `https`, `www` versus apex, with and without a trailing slash, uppercase variants your router happily accepts, tracking parameters appended by every campaign, faceted filters in arbitrary order, sort parameters, pagination overlaps, session identifiers, print views. Each variant splits signals and forces the index to guess which one is real. The fix is to make one URL canonical and say so consistently — and consistency is the operative word, because Google combines signals and the strongest one wins.

The hierarchy, in Google's own ordering, is: **redirects are the strongest canonicalisation signal, `rel="canonical"` is next, and sitemap inclusion is a weak signal** — and note that sitemap inclusion is still a signal and has *not* been deprecated. On top of those sit implicit signals: HTTPS is preferred over HTTP, and hreflang cluster membership participates too, which is why a broken language cluster surfaces as a duplicate-content report. The critical mental adjustment is that `rel="canonical"` is a **strong hint, not a directive**. Google may pick a different canonical, and Search Console will tell you when it did, comparing your declared canonical against the one it chose. Implement it properly: absolute URLs, self-referencing on the canonical page itself, in `<head>` for HTML or via the **`Link:` HTTP header (RFC 5988)** for PDFs and other non-HTML responses. Cross-domain canonicals are supported for genuine syndication cases. Then avoid the classics: a canonical pointing at a URL that redirects, at a `noindex` page, or at a URL blocked in robots.txt; every paginated page canonicalising to page one, which tells Google pages two onward do not exist; and mixed signals where the canonical says one thing and the sitemap, the internal links and a 302 all say something else.

**Handle:** Enumerate every URL variant your own routing actually serves a 200 for — protocol, host, case, trailing slash, and the top five parameters — and produce a table mapping each to its canonical plus the mechanism enforcing it.

---

## Rung 6 — [Advanced] The Access-Control Layer — robots.txt, Sitemaps, and Robots Directives

**Cluster: RFC 9309 robots.txt semantics, limits and failure behaviour; the `Disallow` vs `noindex` trap; sitemap limits and which fields Google actually uses; the robots meta / `X-Robots-Tag` directive set; Google-Extended as a token, not a crawler.**

These three mechanisms are constantly confused with each other, and the confusion produces the single most expensive class of SEO bug. **robots.txt controls fetching. Robots directives control indexing. Sitemaps suggest discovery.** Nothing else. Starting with robots.txt, now standardised as **RFC 9309**: Google enforces a **500 KiB** limit and ignores everything past it, caches the file for **up to 24 hours**, supports only the fields `user-agent`, `allow`, `disallow` and `sitemap`, supports `*` and `$` wildcards, and resolves conflicting rules by **longest matching path, with the least restrictive rule winning ties**. Its failure behaviour is worth memorising because it bites during incidents: a **4xx (except 429) is treated as "no robots.txt at all"**, meaning a broken deploy can suddenly open everything; a **5xx pauses crawling for roughly 12 hours** and then falls back to the cached copy for up to **30 days**. `noindex` in robots.txt is **not supported**, and `crawl-delay` is not in Google's supported field list.

Now the trap, which is the reason this rung exists: **a `Disallow` prevents Google from ever seeing the `noindex`, `nofollow` or canonical on that page.** Blocking is not de-indexing. Block a page you want removed and you can preserve it in the index indefinitely, because the crawler can no longer fetch the instruction to remove it. The correct sequence to remove a page is to *allow* crawling and serve `noindex`, wait for it to drop, and only then consider blocking. For **sitemaps**, the constraints are **50 MB uncompressed or 50,000 URLs** per file with a sitemap index above that; Google uses `<loc>` and `<lastmod>` — the latter only if it is consistently and verifiably accurate, so a build that stamps today's date on every URL is worse than omitting it — and **explicitly ignores `<priority>` and `<changefreq>`**. Submit via Search Console, the Search Console API, a `Sitemap:` line in robots.txt, or WebSub; the old ping endpoint was deprecated in 2023 and is not in the current docs, so never recommend it. For **robots meta and `X-Robots-Tag`** the currently supported set is `all`, `noindex`, `nofollow`, `none`, `nosnippet`, `notranslate`, `noimageindex`, `indexifembedded`, `unavailable_after:`, `max-snippet:[n]`, `max-image-preview:[none|standard|large]` and `max-video-preview:[n]`, plus the `data-nosnippet` HTML attribute valid on `span`, `div` and `section`; `noarchive`, `nocache` and `nositelinkssearchbox` are no longer used. Finally, one piece of 2026 vocabulary hygiene: **Google-Extended is a robots.txt control token, not a crawler** — nothing ever hits your server identifying as Google-Extended. It governs Gemini training and grounding. It does **not** control eligibility for **AI Overviews** or **AI Mode**, which are served from the regular Search index via Googlebot, so blocking Googlebot to stay out of AI surfaces also removes you from Search.

```mermaid
flowchart TD
    G["Goal: this URL should<br/>NOT appear in Google"] --> Q1{"Does the URL<br/>still exist?"}
    Q1 -->|"gone permanently"| R410["Return 410<br/>(or 404). Remove<br/>internal links."]
    Q1 -->|"exists, but should<br/>not be indexed"| Q2{"Is it currently<br/>blocked in robots.txt?"}
    Q2 -->|yes| U["Unblock it first —<br/>Google cannot see<br/>noindex on a blocked URL"]
    U --> N
    Q2 -->|no| N["Serve noindex via meta robots<br/>or X-Robots-Tag header"]
    N --> W["Wait for it to drop<br/>from the index"]
    W --> Q3{"Also want to save<br/>crawl budget?"}
    Q3 -->|yes| B["Only now add Disallow"]
    Q3 -->|no| D["Leave it crawlable.<br/>Done."]
    G --> X["Never: Disallow + noindex<br/>together as a first move"]
    X -.->|"the block hides<br/>the directive"| N
```

**Handle:** Audit a real site's robots.txt, sitemap and directive layer together, and produce a single table of every URL pattern with three columns — crawlable, indexable, in sitemap — flagging every row where those three disagree.

---

## Rung 7 — [Advanced] Metadata, Open Graph, and Structured Data

**Cluster: Title and description as engineering surfaces; Open Graph and social unfurls; JSON-LD and schema.org v30.0; the current rich-result gallery; what died — FAQ (2026) and HowTo (2023); validation workflow.**

This rung is the machine-readable description layer, and its main discipline is separating what works from what is cargo cult. The `<title>` is a genuine engineering surface: generated per route, unique across the site, front-loaded with the distinguishing information rather than the brand, and not templated into meaninglessness. The meta description is an input to the search snippet — Google may rewrite it — and you should describe it that way rather than selling it as a ranking lever. Open Graph tags drive social unfurls and are worth getting right for their own sake; `og:site_name` is among the sources Google considers when determining a site name. Be careful about confident claims here: card tag behaviour across platforms changes, and you should not assert that any tag family is deprecated or renamed without checking current documentation.

**Structured data** is where the real engineering is. You emit JSON-LD describing entities using the **schema.org** vocabulary — currently at **v30.0 (2026-03-19)**, on a roughly monthly release cadence — and validate with the Rich Results Test and Search Console's per-type enhancement reports. The discipline is knowing which types actually earn a rich result *today*, because the gallery shrinks as well as grows. The current gallery includes Article, Breadcrumb, Carousel, Course list, Dataset, Discussion forum, Education Q&A, Employer aggregate rating, Event, Image metadata, Job posting, Local business, Math solver, Movie, Organization, Product, Profile page, Q&A, Recipe, Review snippet, Software app, Speakable, Subscription and paywalled content, Vacation rental, and Video. Two once-ubiquitous types are gone. **FAQ rich results are dead**: they stopped appearing in Search on **7 May 2026**, Google removed the FAQPage feature documentation on **15 June 2026**, the search-appearance filter, rich result report and Rich Results Test support were dropped through **June 2026**, and Search Console API support ends in **August 2026**. `FAQPage` remains a valid schema.org type and existing markup is harmless, but a guide written in 2026 must not present it as a rich-result play. **HowTo rich results were removed earlier, in 2023.** If a tutorial tells you to add FAQ markup for the SERP real estate, you have just dated the tutorial.

**Handle:** For one real template, ship valid JSON-LD for a type that is in the current gallery, prove it in the Rich Results Test, and separately write down every structured-data type currently on the site that no longer earns anything — with a recommendation to keep or remove and why.

---

## Rung 8 — [Expert] Architecture — Internal Linking, Pagination, and International URL Clusters

**Cluster: The site as a crawlable graph; click depth and orphan pages; pagination and faceted-navigation combinatorics; hreflang's three equivalent methods; mandatory return links; self-reference; `x-default`; ISO code discipline.**

At this rung you stop optimising pages and start shaping a graph. Discovery flows through real `<a href>` links present in the initial HTML, so the structure of that link graph determines what gets crawled, how often it gets re-crawled, and what is effectively invisible. Click depth from the home page and from high-traffic hub pages is the practical lever; a page that exists in your database but is linked from nowhere is an orphan and, to a crawler, does not exist. Breadcrumbs, hub and category pages, and genuine topical cross-links are the tools — as opposed to a footer stuffed with links, which fools nobody. **Pagination** is its own problem: provide crawlable numbered links rather than infinite scroll alone, make each paginated page self-canonical rather than pointing them all at page one, and constrain faceted navigation deliberately, because three filters with ten options each is a thousand near-duplicate URLs generated by a `for` loop nobody reviewed. Decide up front which parameter combinations are indexable at all, and enforce it with `noindex` plus canonicals rather than hoping.

**Internationalisation** is the same graph problem in another dimension, and it is where correctness is unforgiving. There are three **equivalent, all current** ways to declare hreflang: `<link rel="alternate" hreflang="…">` in `<head>`, the **`Link:` HTTP header** (the only option for non-HTML resources such as PDFs), and `<xhtml:link>` inside an XML sitemap. None is deprecated; pick one and be consistent. The rule that breaks most implementations is that **return links are mandatory** — if two pages do not both point at each other, the annotations are ignored entirely, silently. Each version must **list itself** in addition to all the others. **`x-default`** is the reserved value for the fallback served to users who match nothing. Codes are **ISO 639-1** for language, **ISO 3166-1 Alpha-2** for region and **ISO 15924** for script (`zh-Hant`), which means `UK` and `EU` are invalid and `GB` is correct — a mistake that silently voids a whole cluster. And because hreflang cluster membership is itself a canonicalisation signal, a broken cluster does not merely fail to help; it shows up downstream as a duplicate-content problem you will waste a week misdiagnosing at Rung 5. See [i18n & l10n](../i18n-l10n/_index.md) for the locale modelling and URL strategy that these annotations describe.

```mermaid
flowchart LR
    subgraph Valid["Valid cluster — every node lists itself and all others"]
        EN["/en-gb/page<br/>lists: en-gb, de-de,<br/>fr-fr, x-default"]
        DE["/de-de/seite<br/>lists: en-gb, de-de,<br/>fr-fr, x-default"]
        FR["/fr-fr/page<br/>lists: en-gb, de-de,<br/>fr-fr, x-default"]
        EN --> DE
        DE --> EN
        DE --> FR
        FR --> DE
        EN --> FR
        FR --> EN
    end
    subgraph Broken["Broken cluster — no return link"]
        EN2["/en-gb/page<br/>lists: de-de"]
        DE2["/de-de/seite<br/>lists: nothing"]
        EN2 --> DE2
    end
    Broken --> Result["Annotations ignored entirely.<br/>Often surfaces later as a<br/>duplicate-content report."]
```

**Handle:** Produce a crawl-derived map of a real site showing click depth for every indexable template plus a list of orphans, and validate one complete hreflang cluster end to end — confirming self-reference, bidirectional return links, `x-default`, and valid ISO codes.

---

## Rung 9 — [Expert] Measurement, and Core Web Vitals in Proportion

**Cluster: Search Console as the pipeline's source of truth; URL Inspection; the Search Generative AI performance reports; server logs; LCP/INP/CLS thresholds at p75; CrUX field data vs Lighthouse lab; why "Page Experience" stopped being a named system.**

Everything below this rung is mechanism; this rung is evidence. **Search Console** is the source of truth for the pipeline itself: which URLs are indexed, the specific reason each excluded URL was excluded, the canonical Google chose versus the one you declared, the rendered HTML and mobile screenshot from URL Inspection, sitemap processing results, and per-type structured-data enhancement reports. When Search Console is too coarse — you need to know *when* and *how often* the crawler hit a specific pattern — you read server logs. In 2026 there is a newer surface worth knowing: Search Console gained **Search Generative AI performance reports**, announced **3 June 2026**, covering impressions in **AI Overviews** and **AI Mode** plus generative AI features in Discover, reporting impressions, pages, countries, devices and dates with **no click data**. Two hygiene notes: use the product names AI Overviews and AI Mode rather than "SGE," which was the 2023–24 experiment name; and do not make claims about who can currently see the report, because rollout scope is not something you can verify from the outside.

On **Core Web Vitals**, know the numbers and then know the proportion. The three metrics are **LCP, INP and CLS**; good is **LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1** and poor is **LCP > 4 s, INP > 500 ms, CLS > 0.25**, assessed at the **75th percentile of real-user field data**. **INP fully replaced FID in March 2024**, so any document listing FID is out of date. The ranking-relevant data is **CrUX field data over a 28-day rolling window of real Chrome users**, not a Lighthouse lab score; PageSpeed Insights shows both, and conflating them is the most common measurement error in this space. Lighthouse has moved its Performance category to insight audits, while its Accessibility, SEO and Best Practices categories were unaffected. Now the proportion, which is the part most guides get wrong: **"Page Experience" is no longer a named Google ranking system** — it was removed from Google's ranking-systems guide in 2023 — and the Page Experience report was removed from Search Console, though the Core Web Vitals and HTTPS reports remain. Core Web Vitals do feed into ranking systems, and Google's own framing is that other page-experience aspects do not directly help you rank higher. So the honest engineering position is: performance is worth doing for users, it is a real but small ranking input, and the traffic-lift percentages circulating in vendor marketing are unverified. Do the work; do not oversell it. The mechanics live in [Web Performance](../web-performance/_index.md).

**Handle:** Build a one-page monitoring dashboard for a real property that pairs pipeline health (indexed count, exclusion reasons, canonical mismatches, sitemap errors) with CrUX field CWV at p75 — and write one paragraph stating what you would and would not attribute to a CWV change.

---

## Rung 10 — [Master] Migrations, Risk, and Knowing What Not to Do

**Cluster: Migration as a data problem; single-hop 301 maps; Change of Address across subdomains; rollback triggers; the ownership boundary in practice; the limits of the Indexing API, IndexNow and `llms.txt`; auditing your own expired beliefs.**

The highest-stakes thing an engineer does in this domain is move a site, because a replatform, domain change or IA restructure can erase years of accumulated ranking in an afternoon and the damage is not visible for weeks. Treat it as a data problem, not a launch checklist. Before the cut, crawl and freeze the complete URL inventory with traffic and ranking value attached, so you know what you are protecting. Build an exhaustive old-to-new map with **single-hop 301s** — no chains, and no blanket redirect to the home page, which is functionally a mass 404 with extra steps. Update internal links to point at new targets directly rather than leaning on redirects forever. Carry canonical tags, hreflang clusters and structured data across intact, since these are the things that get rebuilt from scratch and quietly dropped. Stage behind authentication, and put the removal of the staging `Disallow` on the launch runbook as an explicit step, because shipping it to production is the most common catastrophic migration bug. On a domain move, use the **Change of Address tool for every subdomain variant** — Google's June 2026 guidance covers exactly this. Then monitor crawl rate, coverage states and impressions for weeks with a **defined rollback trigger** agreed in advance, not improvised during the panic. Watch for CDN or edge rules that silently downgrade your 301s to 302s.

The other half of mastery is refusal. You will be handed requests that are not engineering problems, and the senior move is to say so precisely and without contempt: rankings for a competitive term, "we need more content," authority and link acquisition — none of these are fixed by markup, and pretending otherwise burns your credibility when they do not improve. You should also know the limits of the shortcuts people will ask you to wire up. The **Indexing API is officially limited to `JobPosting` and `BroadcastEvent`-in-`VideoObject`**; it accepts arbitrary URLs and returns 200 while ignoring everything else, so it is not a general "index my page now" button and building a pipeline around it for ordinary pages is wasted work. **Google does not support IndexNow** — Bing, Yandex, Naver, Seznam and Yep do — so the decision to implement it is a decision about your non-Google traffic, made on that basis. **`llms.txt` is not required for Google Search visibility or ranking**, which Google stated in documentation on **15 June 2026**; you can decline it without ceremony. Finally, the discipline that makes all of this durable: keep a dated list of your own beliefs and re-verify it. FID, FAQ rich results, HowTo, the sitemap ping endpoint, `noarchive`, the Mobile-Friendly Test, "Page Experience" as a named system — every one of those was correct advice once. The mark of the top rung is not knowing more facts; it is knowing which of your facts have an expiry date and checking them before you spend someone's quarter on them.

```mermaid
sequenceDiagram
    participant E as Engineer
    participant O as Old site
    participant N as New site
    participant G as Googlebot
    participant SC as Search Console

    E->>O: Crawl and freeze full URL inventory
    O-->>E: URLs with traffic and ranking value
    E->>E: Build old to new map, single hop 301s only
    E->>N: Stage behind auth, port canonicals, hreflang, JSON-LD
    E->>N: Launch, remove staging Disallow as an explicit step
    G->>O: Requests an old URL
    O-->>G: 301 to the new URL, one hop
    G->>N: Requests the new URL
    N-->>G: 200 with complete HTML
    E->>SC: Submit new sitemaps, run Change of Address per subdomain
    loop Weeks after launch
        G->>N: Recrawls and reindexes
        SC-->>E: Coverage, canonical choices, impressions
        E->>E: Compare against the pre-agreed rollback trigger
    end
```

**Handle:** Write a complete migration runbook for a real system — inventory method, redirect map generation and verification, the signals carried across, the launch-day checklist including the staging-block removal, the monitoring window with named metrics, and the explicit rollback trigger — then separately list three things you currently believe about search that you have not verified this year.

---

## Where this connects

- [Rubric (rate yourself 1-10)](./rubric.md)
- [Web Performance](../web-performance/_index.md) — Core Web Vitals, the critical path, and the measurement loop behind Rung 9.
- [i18n & l10n](../i18n-l10n/_index.md) — locale modelling and URL strategy underneath Rung 8's hreflang clusters.
