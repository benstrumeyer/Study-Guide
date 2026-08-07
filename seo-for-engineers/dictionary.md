# Dictionary

> Every term you'll meet across this guide, defined plainly, in one place.

**Tier:** Reference
**Lesson handle:** dictionary

Definitions here are deliberately short — one or two sentences each. If a term needs the full story, the lesson it belongs to will tell it; this page just gets you unstuck fast when you hit an unfamiliar word mid-lesson. Terms are grouped by topic and alphabetical within each group.

## The crawl → render → index pipeline

**AI Mode** — Google's conversational search experience. It draws on the same Search index as regular results and is reached by the same Googlebot crawling and rendering pipeline — there's no separate crawler or separate opt-in for it.

**AI Overviews** — The AI-generated summary block that can appear above regular Search results. Like AI Mode, it's served from the regular Search index via Googlebot; there's no dedicated "AI Overviews crawler."

**crawl budget** — The rough ceiling on how many URLs on your site Google is willing to crawl in a given period, shaped by your server's capacity and how valuable Google judges your content. Spend it on pages you want indexed, not on infinite parameter combinations and redirect chains.

**crawl rate** — How fast Googlebot is currently requesting pages from your server. Google throttles this down automatically when your server starts returning errors or slow responses (429s, 5xx), and eases it back up as your server proves healthy.

**crawling** — The first pipeline stage: Googlebot fetches a URL and parses the raw HTML response, primarily to extract links to other URLs. This happens whether or not the page needs JavaScript to show its real content.

**discovery** — How Google learns a URL exists in the first place — via links, sitemaps, or redirects — as distinct from crawling (fetching it) or indexing (storing it as eligible to rank).

**evergreen Chromium** — The browser engine version that powers the Web Rendering Service. "Evergreen" means it's kept continuously updated rather than pinned to an old release, so it renders modern JavaScript features close to what a current real browser would. Google does not publish which specific Chromium build is running at any moment.

**Googlebot** — Google's crawler: the software that requests your URLs, respects (or ignores) robots.txt rules, and hands fetched content into the rendering and indexing stages. It's the single crawler behind organic Search results, AI Overviews, and AI Mode alike.

**indexing** — The stage after rendering where Google decides whether a page's final content gets stored in the Search index and becomes eligible to appear in results. Being crawled or even rendered doesn't guarantee indexing.

**mobile-first indexing** — Since July 2024, Google indexes and ranks pages universally using the mobile version of your content, not the desktop version. If your mobile page hides content or links the desktop page has, Google mostly can't see what it's missing.

**rendering** — The stage between crawling and indexing where the Web Rendering Service actually executes a page's JavaScript, the way a browser would, to see the final DOM — the content that exists only after JS has run.

**render queue** — The waiting line a page sits in between being crawled and being rendered by the WRS. Wait times vary and Google does not publish a number or formula for how long that wait is.

**Web Rendering Service (WRS)** — The Google system that loads a page in evergreen Chromium and executes its JavaScript to produce the rendered DOM, which is what actually gets indexed for JS-dependent content. It caches aggressively — sometimes ignoring your cache headers — which is why fingerprinted asset filenames matter (see **content fingerprinting**).

## Tools you'll actually open

**CrUX (Chrome User Experience Report)** — The dataset of real-user performance measurements from actual Chrome users, aggregated over a rolling 28-day window. This is where the "field data" that affects ranking comes from — not a lab test.

**field data** — Performance measurements taken from real users actually loading your page in their own browsers and conditions. CrUX is the field-data source Google uses for ranking-relevant Core Web Vitals.

**lab data** — Performance measurements from a single simulated run in a controlled environment (Lighthouse is the classic example), useful for debugging but not what determines your ranking-relevant Core Web Vitals score.

**Lighthouse** — An auditing tool that scores a page across categories including Performance, Accessibility, SEO, and Best Practices, using lab (simulated) data. Its Performance category has moved to "insight audits"; the Accessibility, SEO, and Best Practices categories were not affected by that change.

**PageSpeed Insights (pagespeed.web.dev)** — A tool that shows both field data (from CrUX, if your URL has enough traffic to qualify) and lab data (a live Lighthouse run) for a given page, side by side.

**Search Console** — Google's free webmaster tool for inspecting how your site is crawled, rendered, and indexed: URL Inspection, sitemap submission, Core Web Vitals and HTTPS reports, and (as of a June 2026 addition) a report on impressions in AI Overviews and AI Mode. The dedicated Page Experience report has been removed; the Mobile-Friendly Test tool was retired entirely in 2023–24.

**URL Inspection** — The Search Console feature that shows you Google's-eye view of a specific URL: whether it's indexed, the rendered mobile screenshot, and any errors encountered. It replaced the retired Mobile-Friendly Test as the way to check mobile rendering.

## Status codes, redirects, and chains

**301 permanent redirect** — An HTTP status telling both browsers and Google "this URL has permanently moved to a new one." It's a strong canonicalisation signal — Google generally consolidates ranking signals onto the target.

**302 temporary redirect** — An HTTP status meaning "this has moved for now, but check back here later." It's a weak canonicalisation signal — Google is far less willing to treat the target as the definitive URL than with a 301/308.

**307 temporary redirect** — The HTTP/1.1-correct temporary redirect, guaranteed to preserve the request method (unlike 302 historically). SEO-wise it behaves like 302: a weak canonicalisation signal.

**308 permanent redirect** — The HTTP/1.1-correct permanent redirect, guaranteed to preserve the request method. SEO-wise it behaves like 301: a strong canonicalisation signal.

**410 Gone** — An HTTP status meaning the resource used to exist and is now deliberately, permanently removed. It causes the URL to be dropped from the index; more emphatic to crawlers than a plain 404.

**429 Too Many Requests** — An HTTP status meaning the server is rate-limiting the requester. Google responds by temporarily backing off its crawl rate, not by removing the URL from the index.

**redirect chain** — A sequence of redirects where one redirect lands on a URL that is itself another redirect, and so on. Google will follow up to 10 hops before giving up; every extra hop is pure downside (slower, weaker signal, more failure points), so collapse chains to a single hop.

**soft 404** — A page that returns a normal 200 OK status but whose content is effectively an error page ("nothing found", empty search results, etc). Google tries to detect these and treat them like real 404s for indexing purposes, even though the server claims success.

## Canonicalisation and duplicate URLs

**canonicalisation** — The process of telling Google which single URL, among several equivalent or near-duplicate ones, should represent that content in the index. Google decides this from multiple weighted signals, not just your `rel="canonical"` tag.

**cross-domain canonical** — A `rel="canonical"` pointing from a URL on one domain to a URL on a different domain. This is supported by Google as long as the target uses an absolute URL.

**duplicate URL variant** — Any additional URL that serves the same or substantially the same content as another URL — think `?utm_source=` tracking parameters, `www` vs. non-`www`, trailing slash vs. none, or session IDs in the path.

**faceted navigation** — Filter/sort UI (category, price range, color, etc.) that generates a large number of URL variants for essentially the same underlying product set. Left unmanaged, this multiplies duplicate URLs and burns crawl budget fast.

**Link: HTTP header (RFC 5988)** — A way to declare relationships like canonical or hreflang in the HTTP response headers rather than in the HTML `<head>`. It's the only mechanism available for non-HTML resources such as PDFs, since they have no `<head>` to put a `<link>` tag in.

**rel="canonical"** — An HTML `<link>` tag (or equivalent HTTP header) that names the URL you consider the master version of a page's content. Google treats it as a strong hint, not a binding directive — it can and does pick a different canonical if other signals disagree.

**self-referencing canonical** — A `rel="canonical"` tag on a page that points to itself. This is standard good practice on every indexable page — it removes ambiguity about whether the page is itself the canonical or a duplicate of something else.

**URL parameter handling** — The general problem of managing query-string variants (`?sort=`, `?ref=`, `?sessionid=`) so they don't get treated as separate duplicate pages. The durable tools for this are canonical tags, consistent internal linking, and simply not generating needless parameterised URLs — not a parameter-configuration dashboard.

## robots.txt and the access-control layer

**Allow** — A robots.txt field that explicitly permits crawling of a path, most commonly used to carve out an exception inside a broader `Disallow`.

**Disallow** — A robots.txt field that blocks a crawler from fetching a given path. Critically, a `Disallow` blocks the crawl entirely — Google never even sees whatever `noindex` tag, canonical, or links live on that page, because it never fetches it.

**longest matching rule** — Google's tie-breaking rule when multiple robots.txt lines could apply to the same URL: the rule with the longest matching path wins; if rules of equal length conflict, the least restrictive one wins.

**RFC 9309** — The IETF standard that formalizes the robots.txt protocol (the "Robots Exclusion Protocol"). Google's implementation supports only the fields `user-agent`, `allow`, `disallow`, and `sitemap`, plus `*` and `$` wildcards.

**robots.txt** — The plain-text file at your site's root that tells well-behaved crawlers which paths they may or may not fetch. Google caches it for up to 24 hours, enforces a 500 KiB size limit (content beyond that is ignored), and does not support a `noindex` field inside it — that belongs to the robots meta tag / X-Robots-Tag instead.

## Robots meta tag, X-Robots-Tag, and directives

**data-nosnippet** — An HTML attribute (valid on `span`, `div`, `section`) that marks part of a page's content as ineligible to be quoted in a snippet, without affecting indexing of the rest of the page.

**indexifembedded** — A robots directive letting a page marked `noindex` still be indexed when it's embedded (e.g. via iframe) inside another page that is itself indexable.

**max-image-preview** — A robots directive controlling the largest image preview size Google may show for a page in Search, with values `none`, `standard`, or `large`.

**max-snippet** — A robots directive setting the maximum character length of the text snippet Google may show for a page, as `max-snippet:[n]`.

**noarchive (retired)** — A once-supported robots directive that suppressed Google's cached-page link. It's no longer used by Google because the cached-page feature itself was removed.

**noindex** — A robots meta tag or X-Robots-Tag directive instructing Google not to include the page in the index. It must be visible to Google in the initial HTML response (or reliably added via server-side response headers) — a `noindex` injected only via client-side JavaScript is unreliable, since Google may act on the un-rendered HTML before JS ever runs, and any `noindex` seen upfront can cause Google to skip rendering the page at all.

**nofollow** — A robots meta tag, X-Robots-Tag, or link-level `rel` attribute telling Google not to pass ranking credit through a given link or set of links on the page.

**nosnippet** — A robots directive that blocks Google from showing any text or video snippet for the page in search results, while still allowing it to be indexed.

**robots meta tag** — An HTML `<meta name="robots">` tag in a page's `<head>` carrying indexing/crawling instructions such as `noindex`, `nofollow`, or snippet controls. It only works on HTML documents.

**unavailable_after** — A robots directive that tells Google to stop showing a page in Search results after a specified date/time, useful for time-limited content like event listings.

**X-Robots-Tag** — The HTTP-header equivalent of the robots meta tag, carrying the same directives (`noindex`, `nofollow`, etc.). It's the only option for non-HTML files (PDFs, images) since they have no `<head>` to hold a meta tag.

## Sitemaps and submission channels

**<changefreq> (ignored)** — An optional XML sitemap field meant to hint how often a URL changes. Google explicitly ignores it.

**<lastmod>** — An XML sitemap field giving the URL's last-modified date. Google uses this signal only when it's consistently and verifiably accurate — a `<lastmod>` that always says "today" regardless of real changes trains Google to distrust it.

**<loc>** — The XML sitemap field holding the actual URL being listed. This, along with a trustworthy `<lastmod>`, is what Google actually uses from a sitemap entry.

**<priority> (ignored)** — An optional XML sitemap field meant to rank a URL's relative importance on a 0.0–1.0 scale. Google explicitly ignores it.

**Indexing API** — A Google API that accepts URL-submission requests and returns 200 for essentially anything you send it, but is officially documented as acting only on `JobPosting` and `BroadcastEvent`-in-`VideoObject` content types. Submitting other page types through it does not get them indexed faster.

**IndexNow** — A protocol for pushing "this URL changed" pings directly to search engines instead of waiting to be recrawled. Google does not support it; it is supported by Bing, Yandex, Naver, Seznam, and Yep.

**llms.txt** — A proposed convention for describing a site to LLM-based tools. Google has stated it is not required for, and has no bearing on, Search visibility or ranking.

**Search Console API** — The programmatic interface to Search Console data and actions (sitemap submission, URL inspection, performance data), used as an alternative to the web UI for automation.

**sitemap index** — A sitemap file whose entries are themselves other sitemap files rather than page URLs, used to organize a site's URLs once a single sitemap would exceed the size/URL-count limit.

**WebSub** — A publish-subscribe protocol that lets a site push real-time update notifications to subscribers, listed by Google as one of the supported channels for sitemap-related submission alongside Search Console, the Search Console API, and a `Sitemap:` line in robots.txt.

**XML sitemap** — A structured file listing URLs you want crawled, each with optional metadata (`<lastmod>`). Google treats sitemap inclusion as a weak signal — for discovery and as a weak canonicalisation hint — not a guarantee of crawling or indexing. Limit per file: 50 MB uncompressed or 50,000 URLs; use a sitemap index above that.

## Structured data

**Article schema** — A schema.org type marking up news/blog content with fields like headline, author, and publish date, currently part of Google's rich-result gallery.

**BreadcrumbList** — A schema.org type describing a page's position in your site hierarchy (Home > Category > Page), which Google can render as breadcrumb links directly in the search result.

**FAQPage (no rich result)** — A schema.org type marking up question/answer content. It remains a valid schema.org vocabulary type and existing markup is harmless, but it stopped producing a rich result in Google Search as of May 7, 2026 — do not treat it as an active rich-result strategy.

**HowTo (no rich result)** — A schema.org type for step-by-step instructions. Its rich result was removed by Google earlier, in 2023, well before FAQPage's removal.

**JSON-LD** — The structured-data encoding format Google recommends: a `<script type="application/ld+json">` block in the page containing schema.org markup as JSON, kept separate from the visible HTML.

**Organization schema** — A schema.org type describing the entity behind a site (name, logo, social profiles), used among other things as a signal for how Google displays your site's name and brand identity in results.

**Product schema** — A schema.org type marking up product details (price, availability, reviews), currently part of Google's rich-result gallery.

**rich result** — An enhanced search-result presentation (stars, images, extra structured fields) that Google generates from valid structured data on a page, beyond the plain blue-link-and-snippet default.

**rich-result gallery** — Google's current, changing list of which structured-data types actually produce a rich result in Search. As of mid-2026 it includes Article, Breadcrumb, Carousel, Course list, Dataset, Discussion forum, Education Q&A, Employer aggregate rating, Event, Image metadata, Job posting, Local business, Math solver, Movie, Organization, Product, Profile page, Q&A, Recipe, Review snippet, Software app, Speakable, Subscription/paywalled content, Vacation rental, and Video — notably not FAQPage or HowTo.

**Rich Results Test** — Google's tool for previewing whether a page's structured data would qualify for a rich result. Its support for FAQPage-specific testing was dropped in June 2026 along with the rest of the FAQ rich-result feature.

**schema.org** — The shared vocabulary of types and properties (Article, Product, Event, etc.) that structured data on the web is built from, maintained on a roughly monthly release cadence — v30.0 shipped March 2026, following 29.4 and 29.3.

**structured data** — Machine-readable markup (typically JSON-LD using schema.org vocabulary) embedded in a page to describe its content explicitly, so a search engine doesn't have to infer facts like "this is a recipe with a 45-minute cook time" from prose alone.

## Titles, snippets, and social metadata

**meta description** — An HTML `<meta name="description">` tag summarizing a page's content. It functions as an input to what Google may show as a snippet, but no current Google documentation states it as a ranking factor — describe it as a snippet input, not a ranking lever.

**og:site_name** — An Open Graph property naming the site a page belongs to. It's one confirmed input Google considers among its signals for how it displays your site's name in results.

**Open Graph** — A metadata protocol (properties prefixed `og:`) originally for controlling how a URL previews when shared on social platforms — title, description, image. Its `og:site_name` property is the one piece Google has confirmed as a signal it uses; behavior of the rest for Search is not documented.

**search snippet** — The title, URL, and description text Google displays for a result. It's assembled from a mix of your title element, meta description, and page content — Google frequently rewrites the description text itself rather than using yours verbatim.

**title element** — The `<title>` tag in a page's `<head>`. It's the primary input to the blue clickable headline shown in a search result, and one of the strongest on-page signals for what a page is about.

## International URLs: hreflang

**ISO 15924** — The standard for script codes, used in hreflang tags when a language has more than one script — for example `zh-Hant` for Chinese written in Traditional script.

**ISO 3166-1 Alpha-2** — The standard two-letter country/region codes used in hreflang (e.g. `US`, `GB`, `FR`). `UK` and `EU` are not valid region codes under this standard — the correct code for the United Kingdom is `GB`.

**ISO 639-1** — The standard two-letter language codes used in hreflang (e.g. `en`, `fr`, `de`).

**hreflang** — An annotation system telling Google which language/region version of a page to show which searcher. It can be declared three equivalent ways: an HTML `<link rel="alternate" hreflang>` tag, an HTTP `Link:` header (for non-HTML files), or an `<xhtml:link>` entry in an XML sitemap.

**locale cluster** — The full set of language/region variants of one piece of content that all point to each other via hreflang — the unit hreflang is designed to manage as a group, not page by page.

**return link (hreflang)** — The requirement that if page A's hreflang annotations list page B, page B's annotations must list page A back. Without the return link, Google ignores the annotation entirely — a one-directional hreflang declaration does nothing.

**x-default** — The reserved hreflang value marking which version of a page to serve a searcher whose language/region doesn't match any of your declared alternates.

## Site architecture

**breadcrumb** — A row of links showing a page's position in the site hierarchy (Home > Category > Page). Beyond user navigation, it's also the input for the BreadcrumbList rich result.

**click depth** — The number of clicks needed to reach a page starting from the homepage, following only internal links. Pages buried many clicks deep are both harder for users to find and receive less crawl priority and internal link equity.

**hub page** — A page whose main job is organizing and linking out to a cluster of related pages, keeping click depth low and giving crawlers (and users) an efficient path into deep content.

**infinite scroll** — A UI pattern that loads more content as the user scrolls, without traditional numbered pagination links. Done carelessly, it can hide content from crawlers entirely, since there's no discrete URL or link for Googlebot to follow to "page 2."

**internal linking** — The web of links between pages on your own site. It's the primary mechanism by which Google discovers pages, understands their relative importance, and how link equity flows through a site.

**orphan page** — A page with no internal links pointing to it. Even if it's in your sitemap, it's structurally invisible to normal crawling and to users navigating the site.

**pagination** — Splitting a long list of content (search results, product listings) across multiple URLs (`/page/2`, `/page/3`) with discrete, crawlable links between them, as opposed to a single infinite-scroll page.

## Rendering architectures

**client-side rendering (CSR)** — An architecture where the server sends a mostly-empty HTML shell and JavaScript builds the actual content in the browser. This is exactly the pattern that pushes a page through the full crawl → render-queue → render pipeline before Google can see its real content.

**hydration** — The process by which client-side JavaScript "attaches" interactivity to server-rendered HTML that was already sent as markup, turning static markup into a fully interactive page without re-rendering the visible content from scratch.

**incremental regeneration (ISR)** — A hybrid rendering approach where pages are pre-built like static generation but can be regenerated in the background on a schedule or on-demand, without a full site rebuild.

**server-side rendering (SSR)** — An architecture where the server executes the page's rendering logic per-request and sends back fully-formed HTML, so a crawler sees real content on the very first fetch, with no dependency on the render queue.

**staleness window** — The period during which a statically generated or incrementally regenerated page might be showing content that's out of date relative to the underlying data, before the next regeneration cycle catches it up.

**static site generation (SSG)** — An architecture where pages are built to fully-formed HTML ahead of time (at build/deploy time), so every request — including a crawler's — gets pre-rendered content with zero render-queue dependency.

### Framework-specific (Next.js / Astro)

**Astro islands** — Astro's architecture where most of a page ships as static HTML and only specific interactive components ("islands") are hydrated with JavaScript, keeping most of the page's markup crawlable without JS execution.

**cacheComponents** — In Next.js 16, the feature area that folds in what was previously Partial Prerendering, and which also enables the `use cache` directive along with `cacheLife`/`cacheTag` controls. The older `experimental.ppr` / `experimental_ppr` flags were removed in Next.js 16.

**generateMetadata()** — The async Next.js function (or the static `export const metadata` object) used to produce per-page `<head>` metadata — title, description, canonical, hreflang alternates — receiving `params`/`searchParams` as Promises and an optional `parent: ResolvingMetadata` for inheriting/extending a parent route's metadata.

**MetadataRoute.Robots** — The TypeScript return type for a Next.js `robots.ts` file convention, letting robots.txt be generated programmatically rather than as a static file.

**MetadataRoute.Sitemap** — The TypeScript return type for a Next.js `sitemap.ts` file convention, letting a sitemap be generated programmatically; entries can include `alternates.languages` for localized sitemap output.

**Next.js Metadata API** — The overall Next.js system (`generateMetadata`, `export const metadata`, `alternates.canonical`, `alternates.languages`, `sitemap.ts`, `robots.ts`) for controlling SEO-relevant `<head>` output and site-level files without hand-writing them.

**use cache directive** — The Next.js 16 directive for marking a function or component's output as cacheable, superseding the older `unstable_cache` API.

## Core Web Vitals and performance

**75th percentile** — The statistical point Google uses to assess Core Web Vitals: a page must have a good score for at least 75% of the real visits measured, not merely a good average — a handful of great loads can't offset a long tail of bad ones.

**content fingerprinting** — Baking a hash of a file's content into its filename (e.g. `app.a1b2c3.js`) so that any content change produces a new filename. This is the documented workaround for the WRS ignoring your cache headers — a changed filename forces a fresh fetch regardless of caching behavior.

**Core Web Vitals** — Google's three standardized, user-experience performance metrics: Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS), each assessed at the 75th percentile of real-user field data.

**Cumulative Layout Shift (CLS)** — A Core Web Vital measuring unexpected visual movement of page content as it loads. Good: ≤0.1. Poor: >0.25.

**First Input Delay (FID, retired)** — The Core Web Vital that measured responsiveness before being fully replaced by Interaction to Next Paint in March 2024. Any current guide still listing FID as an active metric is out of date.

**insight audits** — The category Lighthouse moved its Performance auditing into, as opposed to the older audit format; Accessibility, SEO, and Best Practices categories were not affected by this change.

**Interaction to Next Paint (INP)** — A Core Web Vital measuring how responsive a page is to user interactions across the whole visit, not just the first one. Good: ≤200ms. Poor: >500ms. It replaced First Input Delay in March 2024.

**Largest Contentful Paint (LCP)** — A Core Web Vital measuring how long the largest visible content element takes to render. Good: ≤2.5s. Poor: >4s.

**Page Experience (retired system)** — A named Google ranking system that bundled Core Web Vitals with other page-quality signals; Google removed it from its ranking-systems documentation in 2023, and the dedicated Page Experience report was removed from Search Console (the Core Web Vitals and HTTPS reports remain). Core Web Vitals still feed into ranking, but treat the overall page-experience ranking effect as real yet frequently overstated.

## Migrations and risk

**Change of Address tool** — The Search Console tool for telling Google a whole site has moved to a new domain, so ranking signals transfer over rather than starting from zero. Recent guidance (June 2026) extended its use to cover all subdomain variants during a move, not just the primary domain.

**redirect map** — The complete old-URL-to-new-URL mapping produced before a migration, covering every URL that needs to survive the move with a 1:1 (never many-to-one, "just redirect everything to the homepage") redirect.

**rollback trigger** — A predefined condition (e.g. indexed-page count drops by X%, organic traffic drops by Y% within Z days) decided on *before* a migration ships, that tells you when to revert rather than debugging live in production while rankings bleed out.

**site migration** — Any change that alters a large set of URLs at once — domain change, HTTPS move, URL structure change, platform replatform — carrying real risk of temporary or permanent ranking loss if redirects, canonicals, and sitemaps aren't handled carefully together.

**staging block** — Deliberately blocking a pre-launch staging/testing environment from being crawled and indexed (via robots.txt, authentication, or noindex), so Google never accidentally indexes throwaway URLs that later conflict with the real production site.

## Going deeper

For the full explanation behind any of these terms, follow the ladder from the start: [L01 What a Search Engine Actually Does](./lessons/L01-what-a-search-engine-actually-does.md). For the sourcing behind every claim in this dictionary, see [concepts.md](./concepts.md).
