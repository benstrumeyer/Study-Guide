# L08 — Architecture: Internal Linking, Pagination, and International URL Clusters

> The site as a crawlable graph: click depth, orphans, pagination and faceted combinatorics, and hreflang clusters where a missing return link silently voids everything.

**Tier:** Expert  ·  **Lesson handle:** A one-page architecture audit — click-depth map from the home page and from your highest-traffic hub, a pagination decision table for one paginated collection, a faceted-navigation containment matrix for one filterable listing, and a complete hreflang cluster spec for one localized page family, verified for return links in both directions.

---

## Intuition

Picture a library where the only way to find a book is to walk the aisles and read the spines — there is no all-seeing catalog, no librarian who has already memorized where everything lives. If a book was reshelved into a locked room with no sign pointing to it, it does not matter that the book physically exists in the building. As far as anyone browsing the aisles is concerned, that book does not exist. The only way in is a trail of visible signs, aisle by aisle, from the front door.

This is close to a literal description of how Google discovers your pages. There is no side channel where you can hand Google a list of URLs and have them appear in the index by fiat (you will confirm from Rung 6 that the sitemap is a weak signal, and from Rung 9 that there is no general "index this now" API). The primary way new URLs enter Google's crawl frontier is by being **linked to, with a real `<a href>`, from a page Google has already crawled and parsed.** Crawling and rendering are two separate stages (Rung 4) — but the discovery of a link happens at the crawling stage, from the raw HTML, before any JavaScript has necessarily run. A link that only exists after client-side JavaScript executes is a link Google might see later, on a second pass, or might not see promptly at all, depending on render-queue timing that Google does not publish a number for.

Once you accept "discovery flows through real anchor tags in HTML, walked aisle by aisle" as the operating model, three separate problems in this lesson snap into focus as the same problem wearing different clothes:

- **Internal linking and click depth** is the question of *how many aisles deep* a given book is shelved. A page ten clicks from the front door gets visited rarely and late. A page linked directly from the front door gets visited constantly.
- **Pagination** is the question of *what happens when one shelf holds more books than fit on it* — do you provide a numbered sequence of shelf-cards the librarian can follow one at a time, or do you rely on a mechanism that only works if someone scrolls with a mouse, which the librarian's aisle-walking process cannot do?
- **Faceted navigation** is the question of *what happens when the same book can be reached through hundreds of different aisle combinations* — sorted-by-price, filtered-by-color, filtered-by-color-and-size — each combination generating what looks like a new shelf, when it is really the same handful of books rearranged.
- **hreflang** is a different problem sitting next to these: *you have translated the same book into six languages and shelved each translation in its own wing.* The catalog needs to know that these six books are the same work in different languages, and — critically — it needs to be told this from *every one of the six directions at once*, or the catalog treats them as six unrelated, possibly duplicate, books.

Every one of these is fundamentally an architecture decision, not a content decision. You will not fix any of them by writing better copy. You fix them by deciding how pages point at each other.

---

## What's actually happening

### Discovery as a graph walk, and why click depth is the practical lever

Model your site as a directed graph: pages are nodes, real `<a href>` links found in crawled, parsed HTML are edges. Google's crawler starts from a set of known entry points (previously crawled URLs, submitted sitemaps, external links pointing in) and walks the graph via edges. A page's **click depth** is the shortest path — the minimum number of link-hops — from a chosen starting point to that page.

Two starting points matter in practice, and they are not the same measurement:

1. **Click depth from the home page.** This is the classic metric, and it is still useful, but the home page is not actually where most of your crawl budget and internal-link equity originates in a large site. It is one entry point among several.
2. **Click depth from your highest-traffic hub pages.** A hub page — a category page, a well-linked cornerstone article, a popular landing page — accumulates its own crawl attention and its own internal-link authority. A page three clicks from a hub that Google visits constantly is, in practice, better positioned than a page two clicks from a home page Google visits rarely relative to that hub.

The practical consequence: click depth is not a vanity metric to compute once. It is **the lever you pull** when a page under-performs for reasons unrelated to its content quality. If an important page sits eight clicks deep — reachable only by clicking through a chain of category pages, sub-category pages, and a "load more" list — that depth is depressing its crawl frequency and its perceived importance independent of how good the content is. The fix is architectural: add a direct link from a shallower, higher-traffic page. Not "improve the content." Not "add more keywords." Add a link.

This is worth stating plainly because it cuts against instinct: engineers used to thinking about ranking as a content-quality problem often skip past architecture as the boring, solved part of the job. It is not solved. It is the part of the job most directly under your control, because it is code, not prose.

### Orphan pages are effectively nonexistent

A page with **zero incoming internal links** — reachable only via direct URL, or listed only in a sitemap with no HTML anchor pointing at it anywhere on the crawled site — is an **orphan page**. Recall from Rung 6 that a sitemap is a weak canonicalisation and discovery signal, not a guarantee. A URL that exists solely in a sitemap, with no real `<a href>` walking a crawler to it, may sit un-crawled indefinitely, or may be crawled once, rarely revisited, and effectively frozen out of the "walk the graph, find fresh content" loop that keeps a page's index entry current.

The mental model from the intuition section applies literally here: a book that exists on a shelf in a locked room, whose existence is recorded only in an index card nobody consults during normal browsing, is a book nobody finds by browsing. Orphan pages are common in three predictable places: pages generated by a CMS workflow that publishes content without adding it to any category or listing template; old pages that used to be linked from a navigation element that was later redesigned out; and paginated or faceted deep pages (covered below) where the only path in was a "page 47" link that a pagination redesign quietly removed.

The fix is not subtle: **audit for orphans by comparing your full URL list (sitemap, CMS export, or crawl) against your internal link graph, and add a real link from somewhere.** Where that link comes from matters — see hub pages, next.

### Breadcrumbs, hubs, and genuine cross-linking versus footer link farms

Three internal-linking patterns are worth distinguishing, because they look superficially similar (they are all "adding links") but serve entirely different jobs and can be diagnosed differently when something goes wrong.

**Breadcrumbs** are a linear trail showing a page's position in a hierarchy — Home → Category → Subcategory → This Page — usually rendered near the top of a page and often marked up with structured data (breadcrumb rich results are part of the current gallery, Rung 7). Their SEO function is narrow but real: they give every page in the hierarchy a link to its parent, and every parent a link back down, which shortens click depth for the pages one level below a category and reinforces the site's logical structure for a crawler walking the graph. Breadcrumbs do not substitute for a real navigation or hub strategy — they are a supplement that costs little and helps the crawl-depth problem incrementally.

**Hub pages** are pages whose deliberate job is to aggregate and link out to a cluster of related pages on a topic — a category page, a "guide to X" page, a tag or collection page. A well-built hub does two things at once: it gives the crawler a single shallow page from which many deeper pages become one click closer to the home page (directly addressing the click-depth lever above), and it gives human visitors a genuinely useful entry point into a topic, which is why hubs tend to accumulate external links and repeat visits — which in turn makes them exactly the kind of high-traffic page whose click-depth radius matters most.

**Genuine topical cross-linking** is the practice of linking from the body of one piece of content to another piece of content because the second page is *actually relevant to what the reader is doing at that point in the first page.* This is qualitatively different from a hub's structured aggregation — it is contextual, in-content, and editorially justified. A paragraph explaining canonicalisation linking out to the lesson on robots.txt at the exact sentence where robots.txt blocking is mentioned is genuine cross-linking. It serves the reader first, and its structural benefit (shortening click depth, distributing link equity to related pages) is a side effect of doing right by the reader.

**Footer link farms** are the negative case: a block of dozens or hundreds of links — often keyword-stuffed anchor text, often unrelated to the page's actual content, repeated identically on every page of the site — stuffed into a global footer with the sole intent of manufacturing internal link volume. The tell is that the links have nothing to do with the page they sit on, and that every page on the site carries the identical block. This pattern does not achieve what an engineer might hope (spreading link equity everywhere) because it dilutes relevance signals and, at the extreme, can read as a manipulative pattern rather than a structural one. Google's *own* framing of manipulative link schemes (Rung 6's neighbor topic, robots directives, is adjacent territory) treats large blocks of low-relevance boilerplate links skeptically. The practical rule: **a link should exist because a specific page is relevant to a specific other page**, not because you wanted a bigger link count.

The distinction that actually matters for architecture work is this: breadcrumbs and hubs are *structural* — they shorten click depth deliberately and predictably. Genuine cross-linking is *editorial* — it happens where relevance is real. Footer link farms attempt to fake the effect of both without the substance of either, and the fix, when you inherit one, is not to add more careful footer links — it is to delete the farm and replace its function with real hubs and real in-content links.

---

### Pagination as its own problem

Pagination looks like a UX decision until you notice that it is actually a discovery-graph decision wearing a UX costume. A collection of 500 products, split six ways to fit a grid of 80-per-page, is a discovery problem: how does a crawler that only follows real `<a href>` links in parsed HTML reach product 481?

**Crawlable numbered links, not infinite scroll alone.** An infinite-scroll list that loads more items via JavaScript as the user scrolls does not, by itself, expose a set of real anchor-tag links a crawler can follow to reach deeper pages — a scroll event is not a link, and a crawler does not scroll. If your paginated collection is implemented as infinite scroll, it needs an accompanying mechanism that gives the crawler discrete, followable URLs anyway: a set of numbered page links (`?page=2`, `?page=3`, …) that exist in the HTML as real `<a href>` elements, even if the human-facing UI never shows them because scroll handles the human experience. Some implementations pair infinite scroll with a "load more" button whose underlying action is still just a link to a discrete paginated URL — that pattern is fine, because the URL and the anchor both exist; it is *pure* scroll-only loading with no parallel link structure that creates a graph the crawler cannot walk into.

**Each paginated page should be self-canonical, not pointing at page one.** This is a specific, commonly-made mistake worth calling out directly: engineers who understand canonicalisation (Rung 5) sometimes reach for `rel="canonical"` on every paginated page pointing back to page one, reasoning "they're all the same content series, so page one is the canonical version." This is wrong, and it is wrong in a way that actively damages the collection. If page 3 canonicalises to page 1, you are telling Google that the *content on page 3* — the specific set of items shown there — is a duplicate of page 1 and should be consolidated into it. Page 3's items then have no canonical URL of their own competing to be indexed; they are being told to disappear into page 1, which does not contain them. **Each paginated page should canonicalise to itself.** Page 2's canonical is page 2's own URL; page 3's canonical is page 3's own URL. This is the correct application of the canonicalisation model from Rung 5: canonical means "this is the authoritative URL for this specific content," and each paginated page's content is genuinely distinct from every other page's — different items, different URL, different canonical.

**Faceted navigation combinatorics need a deliberate, explicit containment decision.** A filterable listing — filter by color, filter by size, filter by price band, sort by newest — generates URLs combinatorially. Three filters with four options each is not twelve URLs; it is every *combination* of those filters, an order of magnitude larger, and it grows multiplicatively as filters are added. Left unconstrained, this produces an enormous number of near-duplicate URLs, most differing from each other only in item order or by a handful of items, none of them individually worth an index entry, all of them individually crawlable because each one is, mechanically, a real link with a real `<a href>` sitting on the previous page in the combination.

This is a genuine architecture decision, not a bug to patch after the fact. For every facet and every combination class, you (or whoever owns the information architecture) must decide, explicitly and in advance, one of:

- **Indexable.** This combination represents a genuinely distinct, valuable landing page — "red running shoes" might deserve its own indexed URL if it has real search demand and a stable, differentiated result set. Give it a real canonical (itself), let it be crawled and indexed normally.
- **Noindex, follow.** The combination is a legitimate page for a human to land on and browse from, but is not worth an index entry — too narrow, too similar to a parent listing. Serve `noindex` (via meta robots or `X-Robots-Tag`, Rung 6) so Google can still crawl through it to reach linked items, but will not index the combination page itself.
- **Canonical to the parent/unfiltered view.** The combination is functionally a re-sorted or re-ordered view of the same underlying item set as a broader page, with no independently distinct content. Point its canonical at the broader listing.
- **Blocked via robots.txt.** The combination is not worth crawling at all — typically true of parameter combinations that explode combinatorially with no ceiling (arbitrary sort-order plus arbitrary filter-order plus pagination all stacked) and provide no unique value even as a `noindex` page. Recall from Rung 6 that a robots.txt block prevents the crawler from ever seeing that page's `noindex` or canonical tag in the first place — so this option and the "noindex, follow" option are mutually exclusive tools for different jobs. Block only combinations you are certain you never want crawled at all, including for link-following purposes.

The mistake to avoid is treating this as a default rather than a decision. The default behavior of most e-commerce and listing platforms is "every facet combination gets a crawlable URL with no distinguishing directive," which produces the combinatorial explosion. The fix is not one universal rule — it is an explicit matrix, decided per facet type, of which combinations land in which of the four buckets above.

---

### hreflang: three equivalent, current methods, and the return-link trap

hreflang solves a narrower and more specific problem than pagination or faceting: you have the *same page*, translated or localized, at several different URLs, and you need to tell Google which localized version to show which searcher — without those versions being flagged as duplicate content against each other.

There are **three methods, and they are equivalent and all current** — none of them deprecated, no preference implied by which one you pick, beyond which is mechanically appropriate for the document type in front of you:

1. **`<link rel="alternate" hreflang="...">` in the `<head>`** of an HTML document. The standard method for HTML pages.
2. **The `Link:` HTTP response header**, carrying the same `rel="alternate" hreflang="..."` relation. This is the method for **non-HTML resources** — a PDF, for instance, has no `<head>` to put a `<link>` tag into, so the equivalent annotation travels as an HTTP header instead.
3. **`<xhtml:link>` inside an XML sitemap entry.** For sites managing large numbers of localized URLs, expressing the entire hreflang cluster inside the sitemap (one `<url>` block per language version, each carrying `<xhtml:link>` entries for every version) centralizes the annotation in one file rather than distributing it across every page's `<head>`.

Pick the method that fits the document and the maintenance workflow — an HTML site with a manageable number of pages usually reaches for the `<head>` tag; a PDF library reaches for the header; a large site with thousands of localized URL pairs often reaches for the sitemap method to avoid needing to regenerate every page's HTML whenever a new locale is added. The three are not additive tiers of correctness — using one correctly is sufficient.

**Every version must list itself plus all other versions.** A hreflang cluster of five locale versions of a page requires each of the five pages' annotations to enumerate all five URLs, including a self-referencing entry for the page the annotation lives on. This is not optional bookkeeping — self-reference is part of how Google validates the cluster is coherently declared from every direction.

**Return links are mandatory, and this is the single most consequential rule in this lesson.** If page A declares an hreflang annotation pointing to page B, but page B's own annotations do not point back to page A, **the annotation is ignored entirely** — not partially honored, not applied in one direction only. Google's documented behavior is that annotations require **confirmed bidirectional agreement**: A says B is its `de` version, and B must independently say A is its `en` version (or whatever the pairing is), or neither claim is trusted. This means a single broken link in a large cluster — one locale team updates their page's hreflang block during a redesign and drops one of the return entries — silently voids the annotation for the *entire pair*, not just the missing direction, and does so without any error, warning, or visible symptom in the rendered page. The failure surfaces later, indirectly, as duplicate-content signals: Google, no longer trusting the hreflang relationship, may evaluate the two (or more) locale pages as independent, possibly near-duplicate content competing against each other — precisely the canonicalisation-signal breakdown described in Rung 5, where hreflang cluster membership sits among Google's implicit canonicalisation signals. The debugging trail for "why are my `/de/` and `/en/` pages suddenly being treated as duplicates" often ends at a single missing return link discovered nowhere near where the symptom appeared.

**`x-default` is the reserved fallback for unmatched users.** In addition to language/region-specific entries, a cluster can include one `hreflang="x-default"` entry pointing to whichever version should serve a visitor whose language/region does not match any of the specific versions declared — commonly a language-selector page, or a default locale chosen as the safest fallback. `x-default` is not itself a language code; it is a reserved token recognized specifically for this fallback role.

**Codes come from three separate standards, and mixing them up is the most common hreflang bug after missing return links:**

- **Language** — **ISO 639-1**, two-letter lowercase codes (`en`, `de`, `fr`, `zh`).
- **Region** — **ISO 3166-1 Alpha-2**, two-letter codes, conventionally uppercase in the attribute value (`US`, `GB`, `DE`, `MX`), used to narrow a language to a specific country/region variant (`en-US` vs `en-GB`).
- **Script** — **ISO 15924**, a four-letter, title-case code, used when the same language is written in more than one script (`zh-Hant` for Traditional Chinese, `zh-Hans` for Simplified).

A frequent, specific error: writing `UK` as a region code. **`UK` is not a valid ISO 3166-1 Alpha-2 code — the correct code is `GB`.** The same class of error appears with `EU`, which is also not a valid region code under this standard (there is no single ISO 3166-1 code for the European Union as a political bloc) — a hreflang entry needs a real country or the `x-default` fallback, not a supranational grouping. An invalid region code does not necessarily produce a visible error; it may simply mean the annotation targeting that intended audience does not match any real region and quietly fails to apply where you meant it to.

### Where hreflang meets canonicalisation, and where locale modelling lives

Two connections are worth making explicit, because they show why this lesson sits at Rung 8 rather than being a standalone reference topic.

First, the link back to Rung 5: hreflang cluster membership is one of the implicit canonicalisation signals Google weighs, alongside HTTPS-over-HTTP preference and redirect chains. A well-formed, bidirectionally-confirmed hreflang cluster tells Google "these pages are intentionally parallel, not duplicates, do not consolidate them" — which is precisely the opposite instruction from what `rel="canonical"` says about genuinely duplicate URLs. A *broken* cluster removes that protective signal, and the pages fall back to being evaluated on ordinary duplicate-content grounds, which is why the symptom of a broken hreflang pair shows up as a duplicate-content report rather than as an hreflang-specific error — the system does not know the cluster was ever supposed to exist.

Second, hreflang is a *discovery and targeting* mechanism, not a *content strategy*. It tells Google which URL to serve which searcher once you have already decided how many locale versions exist, what URL structure they live at (subdirectories, subdomains, or separate ccTLDs), and how translation and regional content differences are actually modeled and maintained. Those upstream decisions — locale modelling, URL strategy, translation workflow, and how much content genuinely differs by region versus is a pure translation — belong to a different guide's territory; see [i18n-l10n](../../i18n-l10n/_index.md) for that material. This lesson assumes those decisions are made and focuses narrowly on the mechanical, crawlable expression of the resulting cluster.

---

## The workflow (copy this)

**Step 1 — Map click depth from two starting points.**
Pick your home page and your single highest-traffic hub page (by whatever analytics source you trust). For each important page (a target list you already care about — top landing pages, top revenue pages, or pages under-performing relative to content quality), compute the shortest real-`<a href>` path from each starting point. Flag any page deeper than three or four clicks from both.

**Step 2 — Audit for orphans.**
Compare your full URL inventory (sitemap plus CMS export plus crawl tool output) against your internal link graph. Any URL with zero incoming internal links from crawled HTML is an orphan. For each orphan, decide: does it deserve a real link from a hub or a cross-link, or should it be retired/redirected?

**Step 3 — Classify your internal links: breadcrumb, hub, editorial cross-link, or footer farm.**
Walk your templates. For every recurring link block, name which of the four categories it falls into. Any block that is identical across unrelated pages and exists purely to inflate internal link count is a candidate for deletion and replacement with real hub structure.

**Step 4 — For one paginated collection, verify the three pagination rules.**
Confirm: (a) numbered page links exist as real `<a href>` in the HTML, independent of any scroll-based loading; (b) each paginated page's canonical points to itself, not to page one; (c) decide and document what happens past your reasonable pagination depth (does page 40 of a 40-page series get the same treatment as page 2, or does deep pagination get `noindex`).

**Step 5 — For one faceted listing, build the containment matrix.**
List every facet and its options. For every combination class (not every literal combination — group by pattern, such as "single color filter," "color + size," "any sort order applied") assign one of: indexable / noindex-follow / canonical-to-parent / robots-blocked. Write the reasoning for each assignment in one sentence.

**Step 6 — For one localized page family, build and verify the hreflang cluster.**
List every locale version's URL. For each, list every annotation it should carry (including self-reference and, if used, `x-default`). Then **verify bidirectionality explicitly**: for every A→B annotation, confirm a B→A annotation exists. Validate every language, region, and script code against ISO 639-1, ISO 3166-1 Alpha-2, and ISO 15924 respectively — specifically check for `UK` or `EU` used where `GB` or a real country code belongs.

---

## Produce the artifact

The artifact is a one-page architecture audit combining all four sub-problems for one real section of a site you know.

```
## Architecture Audit: <collection/page-family name>
## Date: YYYY-MM-DD

### Click depth
| Page                     | Depth from home | Depth from top hub | Flag (>3-4)? |
|--------------------------|------------------|----------------------|--------------|
| <url>                    | N                | N                    | Y/N          |

### Orphan check
| URL                      | Incoming internal links (count) | Action                        |
|--------------------------|----------------------------------|--------------------------------|
| <url>                    | 0                                 | Add link from <hub> / Retire   |

### Internal link classification (sampled templates)
| Template/block           | Category (breadcrumb/hub/editorial/farm) | Notes                     |
|---------------------------|-------------------------------------------|----------------------------|
| <e.g. site footer>        | Farm                                       | Identical on all pages; replace |

### Pagination: <collection>
| Rule                                          | Status | Notes |
|------------------------------------------------|--------|-------|
| Numbered page links exist as real <a href>      |        |       |
| Each page canonicalises to itself, not page 1   |        |       |
| Deep-pagination handling decided and documented |        |       |

### Faceted navigation containment: <listing>
| Facet combination class     | Decision                          | Reasoning              |
|-------------------------------|-------------------------------------|--------------------------|
| Single filter (e.g. color)    | Indexable                           | Real search demand      |
| Two-filter combo               | Noindex, follow                     | Too narrow, no demand   |
| Any sort order applied         | Canonical to unsorted parent        | Same items, no distinct content |
| Filter + sort + pagination stacked | Robots-blocked                  | Unbounded combinatorics |

### hreflang cluster: <page family>
| URL          | hreflang codes it should declare (incl. self) | Return link confirmed (Y/N) | Code validity check |
|--------------|--------------------------------------------------|------------------------------|------------------------|
| /en-us/page  | en-US (self), en-GB, de-DE, x-default            |                               |                        |
| /en-gb/page  | en-US, en-GB (self), de-DE, x-default            |                               |                        |
| /de-de/page  | en-US, en-GB, de-DE (self), x-default            |                               |                        |
```

Fill every cell. A blank "return link confirmed" cell is a live bug, not an oversight to fix later — go verify it now.

---

## Pitfalls

**Pitfall 1: Treating the sitemap as a substitute for internal linking.**
The tell: a page shows up in the sitemap file, the team assumes it will therefore get crawled and indexed on a reasonable timeline, and nobody adds an actual link to it from anywhere on the crawled site.
Fix: sitemaps are a weak signal (Rung 6). The primary discovery mechanism is real `<a href>` links in crawled HTML. Every page that matters needs a real link from somewhere Google actually visits — a hub, a cross-link, a navigation element — regardless of sitemap inclusion.

**Pitfall 2: Canonicalising every paginated page to page one.**
The tell: someone who understands `rel="canonical"` correctly for true duplicates applies the same logic to a paginated series, reasoning that all pages are "part of the same thing."
Fix: each paginated page's content is genuinely distinct — different items. Each canonicalises to itself. Consolidating to page one tells Google the items on later pages are duplicates of page one's items, which is false and can suppress those items from ever surfacing.

**Pitfall 3: Relying on infinite scroll with no parallel link structure.**
The tell: a product listing loads more items only on scroll events, with no numbered page URLs and no `<a href>` anywhere leading deeper into the collection.
Fix: a crawler does not scroll. Add real, followable numbered-page links in the HTML alongside the scroll-based UI, even if human visitors never interact with them directly.

**Pitfall 4: Letting faceted navigation grow without an explicit containment decision.**
The tell: a filterable listing has no documented policy; every filter combination simply generates a crawlable URL by default, and the count of URLs the crawler could theoretically reach on that listing runs into the tens of thousands with no one having decided that on purpose.
Fix: build the containment matrix (Step 5). Every facet-combination class needs an explicit, deliberate decision — indexable, noindex-follow, canonical-to-parent, or robots-blocked — chosen in advance, not discovered after the crawl budget has already been spent on it.

**Pitfall 5: Confusing a robots.txt block with a noindex.**
The tell: a facet combination is blocked in robots.txt "to keep it out of the index," but the intent was actually to let Google crawl through it to reach linked items while just not indexing the combination page itself.
Fix: robots.txt blocking prevents the crawler from ever seeing the page's content at all — including any `noindex` tag sitting in its `<head>`, per Rung 6. If you want Google to crawl through a page (to follow its links) but not index the page itself, use `noindex` with a page that is *not* blocked by robots.txt. Reserve robots.txt blocking for combinations you want left entirely unvisited.

**Pitfall 6: Declaring an hreflang link in only one direction.**
The tell: a locale page is added or redesigned, its hreflang block is updated to reference all sibling versions, but one or more of those sibling versions' own hreflang blocks are not updated to reference the new or changed page back.
Fix: the annotation is ignored entirely for any pair that is not bidirectionally confirmed — not partially honored. Whenever you touch one page's hreflang cluster, you must touch every other page in that cluster's annotation set in the same change, or verify they already reference it correctly.

**Pitfall 7: Using `UK` or `EU` as an hreflang region code.**
The tell: an hreflang entry reads `en-UK` or targets `EU` as a region, usually because the business refers to those groupings colloquially and the code was written to match business language rather than the standard.
Fix: ISO 3166-1 Alpha-2 has no `UK` or `EU` code. The correct region code for the United Kingdom is `GB`. There is no single code for the European Union as a bloc; target real countries individually, or use `x-default` for a catch-all.

**Pitfall 8: Forgetting the self-reference entry.**
The tell: a page's hreflang block lists every sibling locale version but omits an entry pointing to itself.
Fix: every version in a cluster must list itself plus all others. Add the self-referencing entry to every page's annotation set, not just the sibling entries.

---

## Terms used

- **Click depth**: the shortest number of link-hops (real `<a href>` traversals) from a chosen starting page to a target page. Commonly measured from the home page; also worth measuring from high-traffic hub pages, which may better represent actual crawl attention.

- **Orphan page**: a page with zero incoming internal links from crawled HTML, reachable (if at all) only by direct URL or sitemap listing with no anchor tag pointing to it anywhere on the site.

- **Hub page**: a page whose deliberate purpose is to aggregate links to a cluster of related pages on a topic — category pages, tag pages, cornerstone guides — shortening click depth to the pages it links to.

- **Breadcrumb**: a linear navigational trail (Home → Category → Page) typically rendered near the top of a page, giving hierarchy pages links to parents and children; often marked up as breadcrumb structured data.

- **Footer link farm**: a large, repeated, low-relevance block of links present identically across unrelated pages, added to manufacture internal link volume rather than to serve a specific reader's context.

- **Faceted navigation**: a filterable/sortable listing interface (color, size, price, sort order) that generates a combinatorial explosion of near-duplicate URLs as filters are combined.

- **Containment matrix**: an explicit, documented set of decisions — one per facet-combination class — assigning each to indexable, noindex-follow, canonical-to-parent, or robots-blocked, made deliberately rather than left to platform defaults.

- **Self-canonical**: a page whose `rel="canonical"` points to its own URL, asserting that its specific content is the authoritative version of itself rather than a duplicate of some other page. The correct canonical target for every page in a paginated series.

- **hreflang**: an annotation system indicating that a set of URLs are locale-equivalent versions of the same content, expressed via `<link rel="alternate" hreflang>` in HTML `<head>`, the `Link:` HTTP header for non-HTML resources, or `<xhtml:link>` entries in an XML sitemap — three equivalent, current methods.

- **Return link**: the requirement that if page A's hreflang annotations reference page B, page B's annotations must independently reference page A back. Missing in either direction causes the entire pair's annotation to be ignored.

- **x-default**: a reserved hreflang value (not itself a language code) marking the fallback version to serve a visitor who does not match any of the cluster's specific language/region entries.

- **ISO 639-1**: the two-letter lowercase language code standard used for the language component of an hreflang value (`en`, `de`, `fr`).

- **ISO 3166-1 Alpha-2**: the two-letter region code standard used for the region component of an hreflang value (`US`, `GB`, `DE`). `UK` and `EU` are not valid codes under this standard.

- **ISO 15924**: the four-letter, title-case script code standard used when a language is written in more than one script (`zh-Hant`, `zh-Hans`), appended to the language code in an hreflang value.

---

## Going deeper

**Read:**
- Google's own documentation on consolidating duplicate URLs (the same document referenced in Rung 5) — re-read it specifically for the passage on implicit canonicalisation signals, including hreflang cluster membership, to see the exact language connecting this lesson back to Rung 5.
- Google's crawling/indexing documentation on internal linking best practices, for the framing of how link structure communicates page importance independent of content.
- The [i18n-l10n](../../i18n-l10n/_index.md) guide's lessons on locale modelling and URL strategy — this lesson deliberately stops at the mechanical hreflang layer and assumes those upstream decisions (subdirectory vs. subdomain vs. ccTLD, translation workflow) are already made.

**Practice:**
- Take a real site (yours, or one you have crawl access to) and compute click depth from both the home page and the single highest-traffic hub page for a list of twenty important URLs. Identify any page deep from both, and design the specific link addition that would fix it.
- Find one paginated collection on a real site and check, by view-source, whether each page beyond page one is self-canonical or canonicalises to page one. This is a five-minute check that surfaces the pagination pitfall directly.
- Build a containment matrix for a real (or realistic hypothetical) faceted listing with at least three independent filters, and count how many raw URL combinations the unconstrained default would generate versus how many your matrix leaves indexable.
- Build a three-locale hreflang cluster (even a toy one, three static HTML files) by hand, deliberately break one return link, and use Search Console's URL Inspection (or simply reason through the documented behavior) to confirm what "ignored entirely" means for that pair in practice.

**Bridge to Rung 9 — Measurement, and Core Web Vitals in Proportion:**
This lesson treated the site as a graph shaped by deliberate linking decisions — depth, hubs, pagination, facets, locale clusters. Rung 9 asks how you know whether any of it is working: which measurement surfaces (Search Console, CrUX field data, PageSpeed Insights) tell you the truth about discovery and performance, which numbers are lab artifacts rather than ranking-relevant field data, and how to keep Core Web Vitals in proportion against the deprecated "Page Experience" mythology that still circulates. Architecture without measurement is a bet made on faith; Rung 9 is where you find out if the bet paid off.

---

## Diagrams

### hreflang cluster: valid bidirectional vs. broken one-directional

```mermaid
flowchart LR
    subgraph Valid["Valid cluster — every pair confirms both directions"]
        direction LR
        EN1["/en-us/page<br/>declares: self, GB, DE"]
        GB1["/en-gb/page<br/>declares: US, self, DE"]
        DE1["/de-de/page<br/>declares: US, GB, self"]
        EN1 -->|"hreflang: en-GB"| GB1
        GB1 -->|"hreflang: en-US"| EN1
        GB1 -->|"hreflang: de-DE"| DE1
        DE1 -->|"hreflang: en-GB"| GB1
        EN1 -->|"hreflang: de-DE"| DE1
        DE1 -->|"hreflang: en-US"| EN1
    end

    subgraph Broken["Broken cluster — one direction missing"]
        direction LR
        EN2["/en-us/page<br/>declares: self, FR"]
        FR2["/fr-fr/page<br/>declares: self only<br/>(no reference back to en-US)"]
        EN2 -->|"hreflang: fr-FR"| FR2
        FR2 -.->|"missing return link"| EN2
    end

    Broken --> Result["Annotations ignored entirely<br/>for the en-US / fr-FR pair"]
    Result --> Duplicate["Surfaces later as a<br/>duplicate-content signal (Rung 5)"]

    classDef good fill:#d4edda,stroke:#28a745,color:#1a1a1a
    classDef bad fill:#f8d7da,stroke:#dc3545,color:#1a1a1a
    class EN1,GB1,DE1 good
    class EN2,FR2,Result,Duplicate bad
```

### Faceted navigation combinatorics and containment decisions

```mermaid
flowchart TD
    Base["/shoes/<br/>(base listing, indexable)"]
    Base --> Color["+ color filter<br/>(e.g. /shoes/?color=red)"]
    Base --> Sort["+ sort order<br/>(e.g. /shoes/?sort=price)"]
    Color --> ColorSize["+ color + size<br/>(e.g. /shoes/?color=red&size=10)"]
    Color --> Decision1{"Real search demand<br/>for this single filter?"}
    Decision1 -->|Yes| Indexable["Indexable<br/>self-canonical"]
    Decision1 -->|No| NoindexFollow["Noindex, follow<br/>crawlable but not indexed"]
    Sort --> Decision2{"Does sort change<br/>the item set, or just order?"}
    Decision2 -->|"Just order"| CanonicalParent["Canonical → unsorted base listing"]
    ColorSize --> Decision3{"Combinatorial depth<br/>bounded or unbounded?"}
    Decision3 -->|Bounded, some demand| NoindexFollow
    ColorSize --> StackedFacets["+ sort + pagination<br/>stacked on top"]
    StackedFacets --> Decision4{"Any realistic value<br/>in crawling this depth?"}
    Decision4 -->|No| RobotsBlocked["robots.txt blocked<br/>never crawled"]

    classDef indexable fill:#d4edda,stroke:#28a745,color:#1a1a1a
    classDef noindex fill:#fff3cd,stroke:#e0a800,color:#1a1a1a
    classDef canonical fill:#d1ecf1,stroke:#17a2b8,color:#1a1a1a
    classDef blocked fill:#f8d7da,stroke:#dc3545,color:#1a1a1a
    class Base,Indexable indexable
    class NoindexFollow noindex
    class CanonicalParent canonical
    class RobotsBlocked blocked
```

### Page, locale versions, and pagination — data model

```mermaid
erDiagram
    PAGE ||--o{ LOCALE_VERSION : "has hreflang alternates"
    PAGE ||--o{ PAGINATED_PAGE : "splits into"

    PAGE {
        string url
        int click_depth_from_home
        int click_depth_from_hub
        boolean is_orphan
    }
    LOCALE_VERSION {
        string url
        string hreflang_code "ISO 639-1 + ISO 3166-1 Alpha-2, e.g. en-US"
        boolean is_x_default
        boolean return_link_confirmed
    }
    PAGINATED_PAGE {
        string url
        int page_number
        boolean self_canonical
        boolean numbered_link_in_html
    }
```
