# SEO for Engineers: The Complete Mini-Course

> Everything a software engineer needs to reason correctly about how Google crawls, renders, indexes, and ranks a site — ten rungs, one file, no fluff.

**Tier:** High-level / mini-course
**Lesson handle:** seo-for-engineers/high-level-lesson

## Intuition

Think of Google as running a warehouse-and-catalog operation at planetary scale. A fleet of trucks (crawlers) drives around picking up boxes (URLs). Before a box goes on a shelf, someone has to open it and check what's actually inside — but opening boxes is expensive, so there's a fast triage step (read the label, i.e. the raw HTML) and a slower, more expensive step (actually unpack and inspect the contents, i.e. render the JavaScript) that not every box gets promptly. Once a box's contents are known, a cataloger decides which shelf it belongs on, whether it's a duplicate of a box already shelved, and what tags to put on it so shoppers (searchers) can find it.

Almost every "SEO mystery" an engineer runs into is one of these warehouse steps going wrong: the label lied about what's in the box (JS-injected `noindex` that the fast triage never saw), two boxes look identical and only one made the shelf (duplicate/canonical confusion), the warehouse door was chained shut for that whole aisle (robots.txt blocking the very page you wanted crawled), or the box got returned to sender because the address was bad (4xx/5xx status codes). None of this is mysterious once you know the pipeline. It's an ops problem with a spec, and the spec is publicly documented by Google in enough detail that you don't need to guess.

This course treats SEO the way you'd treat any other distributed system you don't control: define the actors, define the protocol, define the failure modes, and build a mental model precise enough to predict behavior instead of cargo-culting folklore. Wherever a claim below is genuinely undocumented or contested, it's flagged as such rather than asserted — the corpus of SEO advice online is full of confident numbers nobody can source, and that habit produces bad engineering decisions.

The reason this matters specifically for engineers, as opposed to marketers, is that engineers are the ones who actually control the inputs to the pipeline: the status codes the server returns, whether content exists in the raw HTML or only after client-side JS runs, whether robots.txt or a meta tag blocks a page, whether redirects are permanent or temporary, whether structured data validates. Marketing can write great copy and pick great keywords, but if the underlying plumbing tells Google's crawler the wrong thing, none of that copy ever gets read. That's the gap this course exists to close — not "how to write for search," but "how to not accidentally sabotage the pipeline with an engineering decision nobody flagged as SEO-relevant at the time it was made."

## What's actually happening

At the center of everything is a three-stage pipeline: **crawl → render → index**. Every one of the ten rungs in this course is really just zooming into one stage of this pipeline, or into one of the signals that stage consumes.

```mermaid
flowchart TD
    A["Googlebot requests a URL"] --> B{"HTTP status?"}
    B -- "200" --> C["Parse raw HTML<br/>(fast, no JS)"]
    B -- "3xx" --> D["Follow redirect<br/>(max 10 hops)"]
    B -- "4xx / 403 / 400" --> E["Drop / remove from index"]
    B -- "429 / 5xx" --> F["Back off, retry later<br/>indexed URL preserved short-term"]
    C --> G["Extract links for<br/>next crawl round"]
    C --> H{"Queued for rendering?"}
    H -- "yes, eventually" --> I["Headless evergreen Chromium<br/>(Web Rendering Service)"]
    I --> J["Rendered DOM"]
    C --> K["Indexing decision uses<br/>raw HTML + rendered DOM"]
    J --> K
    K --> L["Canonicalization:<br/>pick one URL to represent<br/>the deduped content"]
    L --> M["Index entry created/updated"]
```

Two things about this diagram matter more than anything else in the whole course. First, **crawling and rendering are separate stages with separate timing** — the fast pass reads raw HTML for links and any signals present there; the slow pass (rendering) executes JavaScript on a wait-your-turn queue, and Google does not publish how long that wait is. Second, **directives Google finds in the raw HTML can short-circuit the rest of the pipeline** — most importantly, a `noindex` seen in the initial HTML can cause Google to skip rendering that page altogether, because there's no reason to spend rendering budget on a page it already knows to exclude.

## The workflow (copy this)

This is the ladder. Each part below is a rung — read them in order the first time; after that, treat this file as a reference to jump into by heading.

### Part 1 — What a search engine actually does

A search engine is three systems wearing a trenchcoat: a **crawler** that discovers and fetches URLs, an **indexer** that decides what a page is "about" and whether it deserves a slot in the catalog, and a **ranker** that, at query time, picks and orders results from that catalog. Engineers conflate these constantly. "My page isn't ranking" could mean it was never crawled, was crawled but never indexed, or was indexed but loses every relevance contest for its target queries — three completely different diagnoses requiring three completely different fixes.

Crawling is bounded by budget: Google allocates crawl attention per site based on server responsiveness, perceived site value, and change frequency, and it reallocates that budget away from sites that respond slowly, error out, or serve junk. This is why an origin that returns 5xx under load doesn't just lose one page — sustained 5xx responses cause Google to reduce crawl rate for the whole site and, if the errors persist, indexed URLs are eventually dropped from the index entirely.

Indexing is not a rubber stamp on every crawled page. A page can be fetched successfully and still not make the index — a classic case is **soft 404**: the server answers 200 OK but the page content reads like an error page ("nothing here", empty search results, etc.). Google treats that as an error condition despite the success status code, and it will not index it as legitimate content. This is a common trap for single-page apps that route unknown paths to a generic "not found" component without ever changing the HTTP status.

Ranking happens per query, not per page — a page can rank #1 for one query and be nowhere for a near-identical one, because ranking systems weigh relevance signals, not a single global "SEO score" the page carries around.

```mermaid
flowchart LR
    A["Discover URL<br/>(link, sitemap, redirect)"] --> B["Crawl:<br/>fetch it"]
    B --> C{"Worth indexing?"}
    C -- "yes" --> D["Index:<br/>store + tag"]
    C -- "no: soft 404, noindex,<br/>duplicate, thin content" --> E["Excluded from index"]
    D --> F["Rank:<br/>per-query relevance contest"]
```

### Part 2 — URLs, status codes, and redirects

Every URL your server returns a status for is a small contract with the crawler about what to do next. The categories that matter:

- **2xx (success):** the page is eligible for indexing. `200` is the baseline; a `200` with soft-404-shaped content is still excluded, as covered above.
- **3xx (redirect):** Google follows up to **10 redirect hops** before giving up. Within that family, **301 and 308 are strong signals** that the destination is now the canonical URL — Google will typically consolidate signals (like links pointing at the old URL) onto the new one. **302, 303, and 307 are weak signals** — they tell Google "this is temporary," so it's much more hesitant to swap the canonical, even if the redirect has been live for a long time. If you move a page permanently, use 301/308, not 302 — this is the single most common redirect mistake engineers make, usually because 302 is the framework's default.
- **304 (not modified):** has no indexing effect beyond letting Google recompute freshness/caching signals — it doesn't remove or add anything to the index by itself.
- **4xx / 400 / 403 / 410:** these tell Google the URL is gone or forbidden, and the page is removed from the index and crawled less often going forward. 410 (Gone) is a slightly stronger deletion signal than a bare 404, but both remove the URL.
- **429 / 5xx:** treated as *temporary* trouble — Google reduces crawl rate and preserves the currently indexed version of the URL for a while, but if the errors persist, the URL eventually gets dropped.

```mermaid
flowchart TD
    S["Server response status"] --> Q{"Which class?"}
    Q -- "2xx, real content" --> A["Eligible for index"]
    Q -- "2xx, but error-shaped content" --> B["Soft 404 → excluded"]
    Q -- "301 / 308" --> C["Strong signal:<br/>consolidate to destination"]
    Q -- "302 / 303 / 307" --> D["Weak signal:<br/>origin usually stays canonical"]
    Q -- "304" --> E["No indexing change,<br/>just freshness recalculated"]
    Q -- "404 / 410 / 400 / 403" --> F["Removed from index,<br/>crawl frequency drops"]
    Q -- "429 / 5xx" --> G["Crawl rate reduced,<br/>index entry kept short-term,<br/>dropped if it persists"]
```

The practical rule of thumb: pick the status code that honestly describes server-side reality, and don't use 200 as a universal "the request succeeded" code when what actually happened is "the request succeeded but there's nothing here." Google's stated position is explicit that Google publishes no fixed number of days before a persistent 302 gets treated as permanent — don't repeat a specific day count as fact, because none is documented.

A useful engineering mental model: status codes are the crawler's *only* fast-path signal about a URL's disposition, arriving before any expensive rendering work happens. That's exactly why Google leans on them so heavily for triage — a 4xx or 410 is cheap for Google to trust and act on immediately, while a 200 requires it to actually inspect content to decide anything (which is exactly how soft 404s slip through: the cheap signal says "fine," and only a deeper read of the content reveals otherwise). If you're building an API-driven front end where the server can't easily know in advance whether a given path will resolve to real content, resist the temptation to always return 200 "because the request itself succeeded" — separate "the server handled the request" from "the resource exists," and let the status code answer the second question, not the first.

Redirect chains deserve a specific callout: each hop in a chain (A→B→C→D) counts toward the 10-hop ceiling, and a chain that's slow to resolve isn't just a performance annoyance — if it exceeds the hop limit, Google stops following it, and neither status-code signal nor destination content ever gets evaluated. Collapsing chains to a single hop (A→D directly) is both a user-experience and a crawl-efficiency fix, not just a "nice to have."

### Part 3 — What the crawler sees: source vs. rendered DOM

There are two different documents a page can be judged by: the **raw HTML** Googlebot receives on the first fetch (source/initial HTML — think "View Source," not DevTools' live Elements panel), and the **rendered DOM** produced after the Web Rendering Service executes JavaScript. These are not always the same document, and the gap between them is where most JS-framework SEO bugs live.

The consequential asymmetry: link discovery and the fast crawl pass happen against the raw HTML first. If your only path to a piece of content is a client-side fetch that populates the DOM after JS runs, that content exists for a *rendered* view of the page, but the crawler had to queue rendering to ever see it — and queuing means waiting, with no published guarantee of how long. If your only path to a *directive* (most importantly `noindex`) is JavaScript, that's actively dangerous: Google may act on what it sees in the raw HTML before it ever gets to rendering, so a `noindex` meta tag injected by client-side JS to "undo" a server-side default is unreliable — if the server ever sent `noindex` in the raw HTML for any reason (a bug, a staging leftover, a misconfigured environment flag), the JS removing it later may never get the chance to matter.

```mermaid
sequenceDiagram
    participant GB as Googlebot
    participant Origin as Your server
    participant WRS as Rendering service

    GB->>Origin: GET /page
    Origin-->>GB: raw HTML, links, any directives present
    GB->>GB: parse raw HTML, extract links, check for noindex
    Note over GB: if noindex is already present here,<br/>rendering may be skipped entirely
    GB->>WRS: queue for rendering, wait time varies
    WRS->>Origin: fetch JS, CSS, XHR/fetch calls
    Origin-->>WRS: assets and data
    WRS->>WRS: execute JS, build rendered DOM
    WRS-->>GB: rendered DOM used for indexing
```

One more caching wrinkle: the **rendering service caches aggressively and may ignore standard HTTP caching headers** on the assets it fetches (JS, CSS). That means bumping a deploy without changing filenames can leave WRS running against a stale cached script for longer than you'd expect from your `Cache-Control` headers alone. The documented mitigation is **content-fingerprinted filenames** — hash the content into the filename (e.g. as most modern bundlers already do by default) so a changed file is, by definition, a new URL, and there's nothing stale to serve from cache.

### Part 4 — Rendering architecture through an SEO lens

This rung is about the tradeoffs different rendering strategies create for the crawl→render→index pipeline, not about picking a framework in the abstract.

- **Server-side rendering (SSR)** and **static generation (SSG)** both hand Googlebot a fully-formed document on the very first fetch — no render-queue wait, no dependency on WRS successfully executing your JS. This is the safest default for anything that needs to be reliably and promptly indexed.
- **Pure client-side rendering** (an empty `<div id="root">` plus a JS bundle) pushes all content generation into the render stage. It isn't necessarily "unindexable" — WRS does execute JavaScript — but it adds a dependency on render-queue timing that SSR/SSG don't have, and any bug in that JS execution path (a failed fetch, a runtime error, a dependency on a browser API WRS doesn't support) silently removes your content from what gets indexed, with no error surfaced to you unless you go looking.
- **Incremental approaches** (regenerating static output on a schedule or on-demand, caching rendered fragments, mixing static shells with client-side hydration) exist specifically to get the "always-ready raw HTML" property of SSR/SSG without paying full server-render cost on every request. The framework-specific mechanics for this (in Next.js, for instance) changed meaningfully in recent releases — Next.js 16 folded partial prerendering into a broader caching primitive (`cacheComponents`, the `use cache` directive, `cacheLife`/`cacheTag`) and removed the earlier experimental prerendering flags. If you're evaluating a Next.js app's rendering strategy, check which caching primitives it's actually using rather than assuming an older mental model still applies.

```mermaid
flowchart TD
    A["Choose rendering strategy"] --> B{"Is full content present<br/>in the first HTTP response?"}
    B -- "yes: SSR / SSG /<br/>incremental regeneration" --> C["No render-queue dependency<br/>for indexing eligibility"]
    B -- "no: pure client-rendered" --> D["Content depends on WRS<br/>successfully executing JS<br/>on its own schedule"]
    D --> E{"Did rendering succeed?"}
    E -- "yes" --> F["Content indexed,<br/>but later than raw-HTML pages"]
    E -- "no: JS error, blocked resource,<br/>unsupported API" --> G["Content silently missing<br/>from the index"]
```

The engineering framing that holds up: treat "does this render without JavaScript" as a real acceptance criterion for anything you need indexed promptly and reliably, the same way you'd treat "does this work with a slow network" as an acceptance criterion for anything user-facing. It's not a purity test — it's removing a whole class of failure mode from the critical path.

### Part 5 — Canonicalization and duplicate URLs

Almost every real site accidentally produces duplicate content at the URL level: `example.com/shoes` and `example.com/shoes/`, `?utm_source=` tracking parameters, `http` vs `https`, `www` vs bare domain, session IDs baked into the path, faceted-navigation combinations that all render the same product grid. Google's job is to pick one **canonical** URL to represent each cluster and consolidate ranking signals onto it. Your job is to make that choice unambiguous instead of leaving it to a guess.

Google documents the signal strength explicitly, strongest to weakest:

```mermaid
flowchart TD
    A["Signals Google uses to pick a canonical"] --> B["Redirects<br/>(301/308) — strongest"]
    A --> C["rel=canonical<br/>(link tag or HTTP header) — strong hint"]
    A --> D["Implicit signals:<br/>HTTPS preferred over HTTP,<br/>hreflang cluster membership"]
    A --> E["Sitemap inclusion — weak signal"]
    B --> F["Google picks a canonical URL"]
    C --> F
    D --> F
    E --> F
    F --> G{"Does Google agree<br/>with your stated canonical?"}
    G -- "usually" --> H["Consolidated as expected"]
    G -- "sometimes not" --> I["Google chooses a different URL<br/>— it's a hint, not a directive"]
```

Practical mechanics: `rel="canonical"` can be declared as a `<link>` tag in `<head>`, or as a `Link:` HTTP header (useful for non-HTML resources like PDFs, where you can't inject a `<head>` tag). Cross-domain canonicals are supported — you can canonicalize a page on one domain to a page on a different domain — and absolute URLs are recommended over relative ones to avoid ambiguity. Sitemaps remain a real, if weak, canonicalization input; they were never deprecated for this purpose, they're just the least authoritative signal in the stack, easily overridden by a redirect or a conflicting `rel="canonical"`.

The failure mode worth internalizing: `rel="canonical"` is a **hint**, not a directive. If you point it at a URL that Google's other signals disagree with strongly enough (say, the "canonical" target itself redirects elsewhere, or internal links overwhelmingly point at a different URL), Google may pick a different URL than the one you declared. Consistency across signals — the redirect chain, the canonical tag, the sitemap, and your own internal linking — is what actually gets your intended choice honored.

### Part 6 — The access-control layer: robots.txt, sitemaps, and robots directives

Three separate mechanisms control what Google crawls and indexes, and engineers regularly confuse which one does which job.

**robots.txt** controls *crawling* — whether Googlebot is allowed to fetch a URL at all. It's standardized (RFC 9309), Google enforces a 500 KiB size limit past which content is ignored, and it's cached for up to 24 hours. It supports exactly four fields: `user-agent`, `allow`, `disallow`, `sitemap`, plus `*` and `$` wildcards in path patterns. When two rules conflict, Google resolves by the **longest matching path**, and on an exact tie, the **least restrictive rule wins**. Status-code handling on the robots.txt fetch itself matters: a 4xx response on robots.txt (other than 429) is treated as "no robots.txt exists," meaning everything is crawlable by default; a 5xx pauses crawling for roughly 12 hours, then Google falls back to the last known-good cached copy for up to 30 days before assuming full access. There is **no `noindex` field supported in robots.txt** — it was never a real directive there, despite it circulating as one.

**Robots meta tag / `X-Robots-Tag` header** control *indexing and serving behavior* for a page Google has already been allowed to crawl. This is where `noindex`, `nofollow`, `nosnippet`, `max-snippet`, `max-image-preview`, `unavailable_after`, and similar live. `noarchive`, `nocache`, and `nositelinkssearchbox` are no longer meaningful to Google — the features they controlled were removed — so including them today is inert, not harmful, but also not doing anything.

**Sitemaps** are a *discovery hint*, not an access-control mechanism — they suggest URLs worth crawling and, weakly, which one is canonical, but listing a URL in a sitemap doesn't force it to be crawled or indexed. Limits: 50,000 URLs or 50 MB uncompressed per sitemap file (use a sitemap index to go bigger). Google reads `<loc>` and, if it's kept consistently and verifiably accurate, `<lastmod>`; it explicitly ignores `<priority>` and `<changefreq>` — those two fields are legacy no-ops as far as Google is concerned. Submission paths: Search Console, the Search Console API, a `Sitemap:` line in robots.txt, or WebSub. There is no sitemap "ping" endpoint in current Google documentation — an older ping-URL pattern was deprecated and should not be recommended.

```mermaid
flowchart TD
    subgraph "robots.txt — crawl access"
        A["Disallow: /private/"] --> B["Googlebot never fetches<br/>anything under /private/"]
    end
    subgraph "robots meta / X-Robots-Tag — index/serve behavior"
        C["noindex on a fetched page"] --> D["Page can be crawled,<br/>excluded from the index"]
    end
    subgraph "sitemap — discovery hint"
        E["URL listed in sitemap.xml"] --> F["Suggests 'crawl this',<br/>weak canonical hint —<br/>not a guarantee"]
    end
    B -.->|"the classic trap"| G["A noindex tag on a<br/>Disallow'd page is NEVER SEEN —<br/>Google can't fetch the page<br/>to read the noindex at all"]
    D -.-> G
```

That trap deserves its own sentence because it's the single most common robots.txt mistake: **if robots.txt blocks a URL, Google cannot see a `noindex` tag, a `rel="canonical"`, or anything else on that page** — blocking prevents the fetch entirely, so none of the page-level signals ever get read. If a URL is already indexed and you want it *out*, blocking it in robots.txt is close to the worst way to do that, because it can freeze the page in its last-known indexed state rather than removing it — the removal-eligible signal (`noindex`) needs Google to be able to fetch the page to see it.

### Part 7 — Metadata, Open Graph, and structured data

This rung covers what you put in `<head>` (and adjacent markup) to describe a page beyond its raw content: title, meta description, Open Graph tags for social previews, and structured data (schema.org markup) for rich results.

Structured data is where the "don't fabricate" discipline matters most, because this space churns. As of mid-2026, **FAQ rich results are gone** — they stopped appearing in Search, Google removed the feature's documentation, and the related tooling (rich-result report filters, Rich Results Test support) has been withdrawn on a rolling schedule, with Search Console API support for it ending in August 2026. The `FAQPage` schema type itself still exists in the schema.org vocabulary and marking a page up with it isn't harmful, but it will not produce a rich result — don't recommend it as an SEO tactic anymore. `HowTo` rich results were removed earlier still (2023) and are also absent from the current gallery.

The rich-result types Google currently supports (worth checking against the live gallery before implementing, since this list moves): Article, Breadcrumb, Carousel, Course list, Dataset, Discussion forum, Education Q&A, Employer aggregate rating, Event, Image metadata, Job posting, Local business, Math solver, Movie, Organization, Product, Profile page, Q&A, Recipe, Review snippet, Software app, Speakable, Subscription/paywalled content, Vacation rental, and Video. If what you're marking up isn't in that list, you're adding data with no rich-result payoff — still potentially useful for other consumers of schema.org data, but not an SEO play in Google Search specifically.

The schema.org vocabulary itself is on a roughly monthly release cadence now (recent releases land every few months, most recently in the v29.x/v30.x range) — if you're pinning a specific version number in code or documentation, verify it against the live schema.org release notes rather than trusting a number from an older guide, because it will be stale quickly.

Two adjacent misconceptions worth heading off. First, Google's Indexing API is **not** a general "tell Google to index this now" API — it's officially scoped to `JobPosting` and `BroadcastEvent`-within-`VideoObject` content types. It will accept a request for any URL and return a 200, which misleads people into thinking it worked, but for other content types Google simply ignores the submission. Second, Google does **not** support IndexNow (the protocol is used by Bing, Yandex, Naver, Seznam, and Yep) — pinging IndexNow does not get a URL into Google's index any faster.

For social previews, Open Graph tags (`og:title`, `og:description`, `og:image`, and friends) control how a link unfurls on platforms that read OG data; the one Google-specific fact worth knowing is that `og:site_name` is among the signals Google considers when determining a site's displayed name in search results.

A general note on how to treat this whole rung going forward: structured data support and rich-result eligibility are among the fastest-moving parts of the entire SEO surface — types get added, deprecated, and re-scoped on a rolling basis, and the schema.org vocabulary itself ships new releases on a near-monthly cadence. Treat any specific list (including the one above) as a snapshot, not a permanent fact, and re-verify against the live rich-result gallery and current schema.org release notes before committing engineering time to a particular markup type. This is different from the rest of the pipeline (crawling, status codes, canonicalization), which is comparatively stable protocol-level behavior that doesn't churn nearly as fast.

### Part 8 — Architecture: internal linking, pagination, and international URL clusters (hreflang)

Internal linking is the crawler's road map. A page with no internal links pointing to it is an orphan — Google may still find it via a sitemap, but it gets far weaker signal about the page's importance and relevance than a page reachable through a sensible link structure from your site's higher-authority pages. Pagination (page 2, page 3, "load more") is where a lot of duplicate-content and crawl-budget waste happens if each page in a series doesn't clearly differentiate its content and get linked in a crawlable way (an actual `<a href>`, not a JS-only click handler with no underlying URL).

International/multilingual sites need **hreflang**, which tells Google "these URLs are equivalent content in different languages or regions" so it can serve the right variant to the right searcher. Three methods are equally valid and current: a `<link rel="alternate" hreflang="...">` tag in `<head>`, an equivalent `Link:` HTTP header (needed for non-HTML resources like PDFs where there's no `<head>` to edit), and an `<xhtml:link>` entry inside an XML sitemap. None of the three is deprecated in favor of another — pick based on what's practical for your stack.

The rule that trips people up constantly: **hreflang annotations must be reciprocal**. If the English page points to the French page via hreflang, the French page must point back to the English page (and to itself, and to every other variant in the cluster) — every page in the set lists itself plus all siblings. If the return link is missing, Google disregards the whole annotation as unreliable, silently, with no error reported to you.

```mermaid
sequenceDiagram
    participant EN as example.com/en/page
    participant FR as example.com/fr/page
    participant DE as example.com/de/page
    participant G as Google

    EN->>G: hreflang: self=en, alt=fr, alt=de, x-default=en
    FR->>G: hreflang: self=fr, alt=en, alt=de
    DE->>G: hreflang: self=de, alt=en, alt=fr
    Note over G: every page lists itself + all others.<br/>Return links present on all three → cluster is valid.
    G->>G: serve /fr/page to fr-FR searchers,<br/>/de/page to de-DE searchers,<br/>/en/page as x-default fallback
```

Codes: language uses ISO 639-1 (`en`, `fr`, `de`), region uses ISO 3166-1 Alpha-2 (`US`, `GB`, `CA`) — note `UK` is not a valid region code even though it's the common colloquial abbreviation; `GB` is correct. Script variants use ISO 15924 (`zh-Hant` for traditional Chinese). `x-default` is the reserved value for the fallback variant shown to a searcher whose language/region doesn't match any of your specific variants — it's not itself a language code, it's a catch-all marker.

### Part 9 — Measurement, and Core Web Vitals in proportion

Core Web Vitals are three specific, measured metrics — not a vague "site speed" vibe:

- **LCP** (Largest Contentful Paint): how long until the biggest visible element renders. Good: ≤ 2.5s. Poor: > 4s.
- **INP** (Interaction to Next Paint): responsiveness to user interaction across the page's lifetime. Good: ≤ 200ms. Poor: > 500ms. **INP replaced FID (First Input Delay) in March 2024** — any material still citing FID as a current Core Web Vital is out of date and should be treated skeptically.
- **CLS** (Cumulative Layout Shift): how much visible content unexpectedly shifts around. Good: ≤ 0.1. Poor: > 0.25.

The threshold that matters for ranking-relevant assessment is the **75th percentile of real-user field data**, not a single lab run. That distinction — field vs. lab — is the most misunderstood part of this rung.

```mermaid
flowchart TD
    A["Where does CWV data come from?"] --> B["Lab data:<br/>Lighthouse, single simulated run,<br/>useful for debugging"]
    A --> C["Field data:<br/>CrUX, real Chrome users,<br/>28-day rolling window"]
    C --> D["This is what feeds<br/>ranking-relevant assessment"]
    B --> E["This is NOT what Google<br/>uses to assess CWV for ranking"]
    F["PageSpeed Insights"] --> B
    F --> C
    G["Search Console<br/>Core Web Vitals report"] --> C
```

Two corrections to widely-repeated but retired concepts. The Mobile-Friendly Test tool was retired in December 2023 and its URL removed in 2024 — use URL Inspection in Search Console (which shows the actual rendered mobile screenshot Google used) or PageSpeed Insights instead. And "Page Experience" is no longer a named Google ranking system — it was deprecated from Google's own ranking-systems documentation, and the dedicated Page Experience report was removed from Search Console (the Core Web Vitals and HTTPS reports remain). Core Web Vitals do feed into ranking systems, but Google's own current framing is that the broader page-experience story "doesn't directly help you rank higher" beyond that — treat CWV's ranking weight as real but modest, and be suspicious of any material that presents it as a dominant ranking factor, especially anything citing a specific percentage traffic-lift number, since Google does not publish one.

On the "is my site even visible in AI answers" question: Search Console added a report covering impressions in AI Overviews and AI Mode (and generative Discover features), announced mid-2026. It's impressions-and-pages-and-countries-and-devices-and-dates only — there's no click data in it. Separately, a robots.txt token called **Google-Extended** exists, but it is not a crawler — nothing hits your server identifying itself that way. It's a control specifically for Gemini's training/grounding use of your content, and it has no bearing on whether your pages are eligible to appear in AI Overviews or AI Mode, both of which are served from the regular Search index via ordinary Googlebot access. Don't conflate the two.

It's worth being disciplined about what's *not* known here too. The exact rollout scope of that AI-performance report, and whether Search Console has shipped any kind of "opt out of AI Overviews" toggle, are both areas where secondary sources make confident-sounding claims that don't hold up against primary documentation — treat both as unsettled rather than repeating a specific scope or a specific toggle as shipped fact. Similarly, resist the urge to quote a specific percentage for how much CWV affects ranking, or a specific number of seconds/days for how long Google takes to render a queued page — Google doesn't publish either number, and the figures that circulate for them are unsourced folklore, not documented behavior. The discipline of engineering with SEO the way you'd engineer against any other undocumented internal system — trust what's specified, treat what isn't as unknown rather than filling the gap with a plausible-sounding number — is what keeps this whole area from turning into cargo-culting.

On tooling more broadly: Lighthouse (bundled into Chrome DevTools and available standalone) still reports on Accessibility, SEO, and Best Practices as distinct categories unaffected by the Performance category's move to "insight audits" — so Lighthouse remains a reasonable quick check for basic on-page SEO hygiene (title/meta presence, crawlable links, viewport meta tag, and similar), just not the source of truth for Core Web Vitals ranking assessment, which is field data as covered above.

### Part 10 — Migrations, risk, and knowing what not to do

Everything in the first nine rungs compounds during a migration (domain change, URL structure change, HTTP→HTTPS, platform replatform, merging sites). The single highest-leverage discipline here is **1:1 redirect mapping with 301/308**, because that's the strong canonicalization signal from Part 5 doing the actual work of telling Google "the old URL's signals now belong to the new URL." A migration that drops that discipline — bulk-redirecting everything to a homepage instead of the true 1:1 equivalent, or leaving old URLs as soft 404s — throws away the accumulated signal instead of transferring it.

For a site or subdomain move, Google's current guidance is to use the **Change of Address tool** in Search Console, and as of mid-2026 that guidance explicitly covers using it for subdomain variants, not just full domain changes — so check the current tool scope rather than assuming it's limited to apex-domain moves only, since that's changed.

The other big risk-reduction move is sequencing: don't change three things at once (URL structure, hosting platform, and content) if you can stage them, because when rankings move after a migration, having changed only one variable is the difference between a diagnosable regression and a guessing game across a stack of simultaneous changes.

```mermaid
stateDiagram-v2
    [*] --> PreMigration
    PreMigration --> Staged: build 1:1 URL map,<br/>301/308 every old→new pair
    Staged --> Verify: crawl old URLs,<br/>confirm each redirects correctly,<br/>confirm new URLs return 200
    Verify --> Launch: flip DNS/routing
    Launch --> Monitor: watch Search Console<br/>crawl stats + coverage + CWV
    Monitor --> Stable: signals consolidate<br/>onto new URLs over time
    Monitor --> Rollback: unexpected drop —<br/>check redirect map first
    Rollback --> Staged
```

Beyond migrations specifically, the discipline that generalizes across this whole course is: verify against current, primary-source documentation before asserting a mechanism exists, because SEO folklore accumulates fast and rarely gets corrected once it's in circulation. A few examples that are now stale even though they still circulate as advice: FAQ/HowTo rich results as a live tactic (removed), the Mobile-Friendly Test as a tool to use (retired), FID as a Core Web Vital (replaced by INP), a sitemap ping endpoint (deprecated), and `noarchive`/`nocache` as directives that still do something (inert now). One general fact worth knowing to close out this rung: Google has stated that `llms.txt` is not required for Search visibility or ranking — if you see it recommended as an SEO requirement, that's not accurate as of Google's current position.

## Produce the artifact

A concrete, reusable output from this course: a **crawl-render-index health checklist** you can run against any page or template before shipping.

1. **Status code sanity.** Does the URL return the status that honestly matches reality — 200 for real content, 301/308 for permanent moves, 404/410 for gone, never a 200 wrapping error-shaped content (soft 404)?
2. **Source-HTML check.** View the raw HTML (not DevTools' live DOM). Is the primary content there? Is any `noindex`/`nofollow`/canonical you *don't* want present in the raw HTML? A JS-only fix to an HTML-level directive is not reliable.
3. **robots.txt check.** Is the URL's path allowed? Confirm with the longest-matching-rule logic, not just eyeballing rules top to bottom. If a page must carry a `noindex`, robots.txt must NOT block it.
4. **Canonical consistency.** Does the `rel="canonical"` target agree with where redirects point, what the sitemap lists, and what internal links point to? Any disagreement is a coin flip Google might not resolve the way you want.
5. **Sitemap accuracy.** Is the URL in the sitemap only if it's genuinely canonical, indexable, and returns 200? `<lastmod>` only if it's actually accurate — an inaccurate `<lastmod>` gets discounted as a signal.
6. **Structured data relevance.** Does the schema type used actually correspond to a currently-supported rich result? (Check the live gallery — this list changes.)
7. **hreflang reciprocity** (if applicable). Does every variant in the cluster list itself and all siblings, with valid ISO codes?
8. **CWV field data.** Pull the 75th-percentile field numbers (PageSpeed Insights or Search Console), not just a single Lighthouse lab run, before calling a page "fast enough."
9. **Migration case only:** is there a verified 1:1 redirect map, and has the Change of Address tool been used where a domain or subdomain actually moved?

Running this checklist top to bottom on a template before launch catches the large majority of self-inflicted SEO bugs engineers introduce — nearly all of them are pipeline-stage mistakes, not "the algorithm doesn't like us" mysteries.

## Pitfalls

- **Injecting `noindex` removal via client-side JS**, assuming it overrides a server-rendered `noindex`. If Google reads `noindex` in the raw HTML, it may never render the page to see your JS change it back.
- **Blocking a URL in robots.txt to try to de-index it.** Blocking prevents the fetch — Google can't read a `noindex` tag on a page it's not allowed to fetch. This is the inverse of what people intend.
- **Defaulting to 302 for a permanent move** because it's the framework/CDN default, then wondering why the old URL keeps outranking the new one — 302 is a weak canonicalization signal on purpose.
- **Treating a client-rendered SPA route as "handled" for SEO** just because it works when a human clicks through it in a browser — a human's browser always executes JS; the crawl/render pipeline is a separate, budgeted, asynchronous process with no guarantee of prompt or successful execution.
- **Routing unknown paths to a generic "not found" UI while still returning HTTP 200** — this is a soft 404 and gets treated as an indexing-worthy error, not real content, regardless of how the page reads to a human.
- **Assuming meta description or meta keywords are ranking factors** — treat meta description strictly as a snippet-text input, not a ranking signal, since no current authoritative source stakes out either position clearly enough to assert it either way.
- **Recommending FAQ/HowTo schema as a rich-result tactic in 2026** — both have been removed from Search's rich-result feature set; the schema types are still valid markup, just without the payoff.
- **Conflating Google-Extended with a crawler or with AI Overviews/AI Mode eligibility** — it's a robots.txt token for Gemini training/grounding, unrelated to whether ordinary Googlebot can access your pages for AI Overviews/AI Mode, which run off the regular Search index.
- **Citing the Mobile-Friendly Test, FID, sitemap ping endpoints, or a specific Lighthouse version number** as current — all are retired, replaced, or genuinely unconfirmed; use URL Inspection/PageSpeed Insights, INP, direct sitemap submission via Search Console/robots.txt/WebSub, and no Lighthouse version number, respectively.
- **Skipping the reciprocal-link check on hreflang** and wondering why a whole cluster silently doesn't work — every variant must list itself plus every sibling, both ways.
- **Changing URL structure, hosting platform, and content simultaneously during a migration** — makes any post-launch ranking change undiagnosable, because there are three simultaneous candidate causes instead of one.

## Terms used

**Crawling** — Googlebot fetching a URL and parsing the response, primarily to extract links and any page-level directives present in the raw HTML.

**Rendering** — executing a page's JavaScript in Google's headless evergreen Chromium (the Web Rendering Service, WRS) to produce the rendered DOM, on a queue whose wait time isn't published.

**Indexing** — the decision to store a page (and what's extracted from it) in Google's index, making it eligible to be returned for queries. A page can be crawled and never indexed.

**Canonicalization** — choosing one URL to represent a cluster of URLs serving duplicate or near-duplicate content, and consolidating ranking signals onto it.

**Soft 404** — a response with a 2xx (success) status code whose content nonetheless reads like an error page; treated by Google as an error, not real content, despite the status code.

**robots.txt** — a file at a site's root, standardized under RFC 9309, that controls whether Googlebot is permitted to crawl (fetch) given URL paths. It does not control indexing.

**Robots meta tag / `X-Robots-Tag`** — a page-level (or header-level) directive controlling indexing/serving behavior — `noindex`, `nofollow`, `nosnippet`, etc. — for a page Google has already been allowed to crawl.

**Sitemap** — an XML (or text) file listing URLs a site wants crawled, optionally with `<lastmod>`; a weak discovery/canonicalization hint, not a crawl or index guarantee.

**hreflang** — an annotation (link tag, HTTP header, or sitemap entry) declaring that a set of URLs are language/region equivalents of each other, requiring reciprocal links across the whole set.

**Core Web Vitals (CWV)** — three measured user-experience metrics: LCP (load speed of the largest element), INP (interaction responsiveness), and CLS (visual layout stability), assessed via the 75th percentile of real-user field data.

**CrUX** — the Chrome User Experience Report, the real-user field-data source (28-day rolling window) that ranking-relevant CWV assessment draws from, as distinct from single-run Lighthouse lab data.

**Structured data** — machine-readable markup (typically schema.org vocabulary, in JSON-LD or other supported formats) describing a page's content, some subset of which is eligible for specific rich-result treatments in Search.

**Google-Extended** — a robots.txt token controlling Gemini's use of a site's content for training/grounding; not a crawler, and not a gate on AI Overviews/AI Mode eligibility.

**AI Overviews / AI Mode** — current Search features that draw on the regular Search index via ordinary Googlebot crawling, distinct from the retired "SGE" experimental branding.

## Going deeper

Each rung above has a full lesson with more worked examples, deeper mechanics, and its own artifact exercise:

- [L01 What a Search Engine Actually Does](./lessons/L01-what-a-search-engine-actually-does.md)
- [L02 URLs, Status Codes, and Redirects](./lessons/L02-urls-status-codes-and-redirects.md)
- [L03 What the Crawler Sees — Source vs Rendered DOM](./lessons/L03-what-the-crawler-sees.md)
- [L04 Rendering Architecture Through an SEO Lens](./lessons/L04-rendering-architecture-through-an-seo-lens.md)
- [L05 Canonicalisation and Duplicate URLs](./lessons/L05-canonicalisation-and-duplicate-urls.md)
- [L06 The Access-Control Layer — robots.txt, Sitemaps, and Robots Directives](./lessons/L06-robots-sitemaps-and-directives.md)
- [L07 Metadata, Open Graph, and Structured Data](./lessons/L07-metadata-open-graph-and-structured-data.md)
- [L08 Architecture — Internal Linking, Pagination, and International URL Clusters](./lessons/L08-architecture-linking-pagination-and-hreflang.md)
- [L09 Measurement, and Core Web Vitals in Proportion](./lessons/L09-measurement-and-core-web-vitals-in-proportion.md)
- [L10 Migrations, Risk, and Knowing What Not to Do](./lessons/L10-migrations-risk-and-knowing-what-not-to-do.md)

For primary sources rather than secondhand summaries, Google's own documentation is the ground truth throughout this course: the JavaScript SEO basics doc, the HTTP network errors doc, the consolidate-duplicate-URLs (canonicalization) doc, and the crawlers/robots.txt reference under `developers.google.com/search/docs/crawling-indexing/`. When something in this course reads like it might have changed since writing, that documentation — not a secondhand blog post — is where to check first.
