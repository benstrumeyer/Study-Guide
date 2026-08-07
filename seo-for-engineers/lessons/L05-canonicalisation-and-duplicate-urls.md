# Canonicalisation and Duplicate URLs

> Why one page becomes many URLs, Google's canonicalisation signal hierarchy, rel=canonical as a hint rather than a directive, and the classic self-inflicted anti-patterns.

**Tier:** Intermediate  ·  **Lesson handle:** Enumerate every URL variant your own routing actually serves a 200 for — protocol, host, case, trailing slash, and the top five parameters — and produce a table mapping each to its canonical plus the mechanism enforcing it.

---

## Intuition

Picture a warehouse that stores exactly one product — a single model of chair — but somehow has forty different SKUs for it in the inventory system. One SKU was created when the chair arrived from the supplier. Another was created when a clerk relisted it under a slightly different spelling. Another exists because the loading dock scans barcodes in uppercase and the sales floor scans them in lowercase, and nobody normalized the two systems. Another exists because a promotional flyer printed a tracking code onto the barcode and the warehouse software treated the tracked barcode as a new item. Forty SKUs, one chair, and now every system downstream — inventory counts, reorder logic, sales reporting — has to guess which of the forty rows is the "real" one, or worse, treats all forty as separate products and splits the sales credit forty ways.

This is the exact shape of the duplicate-URL problem, and it is worth sitting with the warehouse image because it corrects the instinct most engineers have, which is to think of a site as a collection of pages. A site does not have pages. A site has URLs, and a URL is just a string — a string that a router, a load balancer, a CDN rule, or a careless `Link` component can produce in more than one form for the exact same rendered content. Google does not see your site the way you see it in the browser tab. It sees a giant flat list of URLs it has crawled, and it has to figure out, string by string, which of those strings point at the same underlying thing. When it gets that wrong, or when you never told it clearly, the consequence is the same as the warehouse: the value that should have accrued to one canonical item gets diluted across many near-identical records, and none of them individually looks as strong as the single item would have.

Canonicalisation is the discipline of picking one SKU per chair, labeling it clearly, and making every other SKU point back at it. Everything in this lesson is elaboration on that single move.

---

## What's actually happening

### The URL is not the page — enumerating the generators of duplicates

Start by building an honest list of every way your own stack can produce more than one URL for content that is, to a human, exactly one thing. This list is longer than most engineers expect, and every entry on it is a real, observed pattern, not a hypothetical.

**Protocol: `http` vs `https`.** If your server still answers on plain HTTP instead of redirecting it to HTTPS, you have two URLs per page by default. Even with HTTPS enforced everywhere, a stray internal link, an old bookmark, or a partner's outdated integration can keep sending traffic — and crawl requests — to the insecure version.

**Host: `www` vs apex (bare domain).** `example.com` and `www.example.com` are, to a browser and to a crawler, different hostnames entirely, even though a human reads them as the same brand. Unless one is configured to redirect cleanly to the other, both can serve full 200 responses for the same content, and both can accumulate separate signals.

**Trailing slash.** `/products/chair` and `/products/chair/` are different strings. Many frameworks and static-site generators will happily serve both — sometimes one is the "real" route and the other is an artifact of directory-style URL resolution — and unless the server enforces one form consistently, you now have a silent duplicate on every route in the site.

**Case.** `/Products/Chair` and `/products/chair` are different strings to an HTTP server, and unless your routing layer lowercases and redirects, both can resolve. Case duplicates are sneaky because they usually arrive by accident — a marketing email with a capitalized URL, a CMS that title-cases slugs on save — rather than by deliberate design, which makes them easy to miss in code review.

**Tracking parameters.** Every campaign link, every internal analytics tag, every affiliate referral appends a query string: `?utm_source=`, `?ref=`, `?fbclid=`, `?gclid=`. None of these change the content of the page. All of them change the URL string. A single popular page can accumulate dozens of parameterized variants, each one a technically distinct URL that a crawler may fetch and consider on its own.

**Faceted filter permutations.** An e-commerce category page with filters for color, size, brand, and price range can generate URLs in combinatorial numbers — three filters with ten options each is not thirty URLs, it is potentially a thousand, one for every combination a `for` loop or a stateful filter UI is willing to construct and link to. Almost none of these combinations represent content worth indexing separately, but if every filter state is a crawlable, linkable URL, the crawler will find them.

**Sort orders.** `?sort=price-asc` versus `?sort=price-desc` versus no sort parameter at all often render the identical set of items in a different order. That is a duplicate in every sense that matters to a search index — same content, different string — even though it feels like a legitimate, useful feature to the person using the filter UI.

**Pagination overlap.** This one is subtler. Page 2 of a paginated list is not a duplicate of page 1 — it holds different items — but pagination interacts badly with sort and filter parameters, producing URLs like `/products?page=2&sort=default` and `/products?sort=default&page=2` that are the same page reachable through parameter-order variants, which is a duplicate in the purest sense: identical content, different string, purely because a query string was serialized in a different order somewhere in the stack.

**Session identifiers.** Older or poorly configured systems embed a session token directly in the URL path or query string — `/cart;jsessionid=ABC123` is the classic textbook example of the pattern. Every visitor, potentially every visit, gets their own unique URL for what is, structurally, the same page. This is one of the most severe versions of the problem because the duplicate count is unbounded — it grows with traffic instead of staying fixed.

**Print variants.** A dedicated `/print/` route or a `?print=true` parameter that serves a stripped-down, print-friendly version of a page is content-adjacent but URL-distinct — same information, different layout, different URL, and often forgotten in canonicalisation planning because it feels like a minor utility feature rather than a content duplicate.

Look at that list again: none of these require malice, and most don't even require a mistake. They are the ordinary byproducts of routing frameworks, marketing tooling, e-commerce filter UIs, and session management doing their jobs. Duplicate URLs are not something a site does wrong. They are something every sufficiently featured site does by default, unless someone deliberately closes the gaps.

### Google's own signal hierarchy

Once duplicates exist — and they always exist to some degree — the question becomes: how does Google decide which one is "the" URL for that content? Google looks at a bundle of signals and combines them, but the signals are not weighted equally. Google documents its own ordering directly, and it is worth memorizing in this exact order because it resolves nearly every "why did Google pick the wrong URL" investigation:

1. **Redirects are the strongest signal.** A 301 or 308 from URL A to URL B is close to an instruction: "B is the real one, A is not." This is the closest thing to a directive that exists in the whole system.
2. **`rel="canonical"` is next.** It is a strong hint that says "this page considers itself a copy of that other URL," but — and this is the detail engineers most often get wrong, covered in depth below — it is a hint, not a command.
3. **Sitemap inclusion is a weak signal.** Listing a URL in your sitemap is a mild vote that this is the version you consider canonical. It is weak specifically because sitemaps are easy to generate carelessly — a build script that dumps every route it can find, filters included — so Google discounts it relative to the deliberate, page-level signals above it.

On top of that explicit trio sit two **implicit** signals Google also factors in without you declaring anything: **HTTPS is preferred over HTTP** when both serve the same content, and **hreflang cluster membership** participates in canonicalisation — a URL that is part of a well-formed international cluster is treated differently than an orphaned duplicate, which is one of the ways a broken hreflang setup can surface, confusingly, as a duplicate-content problem rather than an obviously broken translation problem.

One clarification worth stating plainly because it gets casually asserted otherwise all the time: **sitemap inclusion as a canonicalisation signal has not been deprecated.** It is weak, and it should never be your only signal, but it is still read and still counted.

```mermaid
flowchart TD
    A["Duplicate URLs exist<br/>for the same content"] --> B["Google gathers every<br/>canonicalisation signal it can find"]
    B --> C["Redirect (301/308)<br/>STRONGEST"]
    B --> D["rel=canonical<br/>(link tag or Link: header)<br/>STRONG HINT"]
    B --> E["Sitemap inclusion<br/>WEAK signal, not deprecated"]
    B --> F["Implicit signals:<br/>HTTPS preferred over HTTP,<br/>hreflang cluster membership"]
    C --> G["Google combines all signals"]
    D --> G
    E --> G
    F --> G
    G --> H{"Do the signals agree<br/>on one URL?"}
    H -->|"yes, consistently"| I["Google very likely<br/>indexes that URL"]
    H -->|"no, or mixed"| J["Google picks its own<br/>best guess anyway"]
    I --> K["Reality check:<br/>Google may still choose<br/>differently than you declared"]
    J --> K
```

### `rel="canonical"` is a hint, not a directive — and Search Console will tell you when it disagreed

This is the single most important behavioral correction in this lesson, so state it without hedging: adding `rel="canonical"` to a page does not force Google to treat that URL as the canonical. It is a strong signal, second only to a redirect, but Google reserves the right to override it if the other evidence it has gathered — content similarity, internal linking patterns, the sitemap, redirect history — points somewhere else. This surprises engineers who think of `rel="canonical"` the way they think of a redirect: an instruction the server issues and the client obeys. It is not that. It is a request.

The practical upshot is that you cannot "set and forget" canonical tags and assume compliance. Search Console reports two separate things for a given URL: the **declared canonical** — what your `rel="canonical"` tag or `Link` header actually says — and the **Google-selected canonical** — what Google actually decided to index and serve for queries. When these two disagree, that disagreement is itself diagnostic information. It usually means one of the anti-patterns below is present: the canonical target isn't actually equivalent content, the signals are mixed, or something structurally invalid is happening at the target URL. Treat a declared-vs-selected mismatch in Search Console as a bug report, not a quirk to shrug off.

### Correct implementation

Getting the mechanics right matters because a canonical tag that is technically present but malformed is often worse than no tag at all — it looks like you handled the problem, so nobody investigates further, while Google quietly ignores it or, worse, follows it somewhere broken.

**Use absolute URLs.** A canonical tag should point at `https://example.com/products/chair`, not `/products/chair` or `chair`. Relative paths depend on the crawler correctly resolving them against a base, and while resolution generally works, there is no reason to introduce that dependency when an absolute URL removes the ambiguity entirely.

**Make the canonical page self-referencing.** The URL you have declared as canonical should itself carry a `rel="canonical"` pointing at itself. This sounds redundant — why would a page need to declare itself as itself? — but it closes a real gap: without it, a crawler that reaches the canonical URL through a duplicate has no confirmation that *this* URL agrees it is the canonical one. Self-reference is the anchor that keeps the whole cluster consistent.

**Place it correctly for the content type.** For HTML documents, the tag lives in `<head>` as `<link rel="canonical" href="https://example.com/products/chair">`. For non-HTML resources — a PDF, an image, a downloadable spec sheet — there is no `<head>` to put a `<link>` tag in, so the mechanism is the **`Link:` HTTP response header**, standardized in **RFC 5988**, sent alongside the response: something like `Link: <https://example.com/products/chair.pdf>; rel="canonical"`. Both mechanisms are read by Google; the choice between them is dictated entirely by whether the response is HTML.

**Use cross-domain canonicals where genuinely appropriate.** A canonical tag does not have to point at a URL on the same domain. This is legitimate when content is deliberately syndicated — the same article published on a partner's domain and your own, for instance — and you want the syndicated copy to point its canonical back at the original. This is a narrow, deliberate use case. It is not a workaround for unrelated content that merely resembles another domain's page, and treating it as one will not produce the outcome you want, because Google is evaluating whether the pages are actually substantively the same content, not just trusting the tag blindly.

```mermaid
erDiagram
    CANONICAL_URL ||--o{ VARIANT_URL : "has duplicates"
    CANONICAL_URL {
        string absolute_url "https, correct host, lowercase, no trailing slash"
        string rel_canonical "self-referencing"
    }
    VARIANT_URL {
        string protocol_variant "http instead of https"
        string host_variant "apex instead of www, or reverse"
        string case_variant "uppercase or mixed-case path segments"
        string trailing_slash_variant "with or without trailing slash"
        string parameter_variant "utm_, ref, sort, filter, session id"
        string enforcing_mechanism "301 redirect | rel=canonical | Link header"
    }
```

### The classic anti-patterns

Most canonicalisation failures are not exotic. They are a short list of self-inflicted patterns that repeat across almost every audit.

**Canonical pointing at a URL that itself redirects.** If page A canonicalises to page B, and page B then returns a 301 to page C, you have handed Google a chain to resolve instead of a clean answer. The fix is mechanical: canonical tags should always point directly at the final destination URL, never at an intermediate hop. Audit every canonical target for a redirect response and repoint it at the end of the chain.

**Canonical pointing at a `noindex` page.** This is a direct contradiction — you are telling Google "the real version of this content lives at that other URL" while separately telling Google "do not index that other URL." Google has no coherent instruction to follow here, and the practical result is usually that neither URL ends up indexed the way you intended. Fix it by choosing one: either the target should be indexable and the `noindex` removed, or the canonical shouldn't point there at all.

**Canonical pointing at a URL blocked in robots.txt.** This produces the same underlying failure as the trap covered in the robots.txt lesson: if the target is disallowed, Google cannot fetch it to confirm anything about it, including whether it actually exists, what it contains, or whether its own self-referencing canonical agrees. A canonical pointing into a blocked path is a pointer into a void. Unblock the target or stop pointing at it.

**Every paginated page canonicalising to page one.** This is common enough to deserve its own callout, because it is often applied as a blanket "fix" for pagination duplicate concerns by someone who read a rule about canonicalising thin content without understanding what it breaks. If page 2 of a paginated list canonicalises to page 1, you are telling Google that page 2's content — items 11 through 20, say — does not really exist as separate content; it is a duplicate of items 1 through 10. It is not. Each paginated page should be self-referencing, not chained back to page one, unless the pages are genuinely serving identical content (a sort-order duplicate, for instance, which is a different problem with a different fix).

**Mixed signals across canonical, sitemap, internal links, and a stray redirect.** This is the composite failure mode that audits find most often, because it accumulates gradually rather than being introduced in one bad decision. The canonical tag says the trailing-slash version is correct. The sitemap, generated by an older build script, lists the non-trailing-slash version. Internal links throughout the site point at a mix of both, inconsistently, because different components were written by different people at different times. And somewhere in the CDN configuration, a legacy rule 302-redirects one variant to the other — weakly, temporarily, contradicting the strong 301 canonicalisation you thought you had. No individual piece looks wrong in isolation. Together, they are exactly the kind of disagreement that produces an unpredictable Google-selected canonical, because you have not actually decided — you have several systems each declaring a different answer with different confidence.

```mermaid
flowchart TD
    A["Reviewing a canonical tag<br/>you found on a page"] --> B{"Does the target URL<br/>return a 200 directly,<br/>with no redirect?"}
    B -->|no, it redirects| B1["FIX: point the canonical<br/>at the final destination,<br/>not an intermediate hop"]
    B -->|yes| C{"Is the target page<br/>marked noindex?"}
    C -->|yes| C1["FIX: contradiction — either<br/>make the target indexable<br/>or stop canonicalising to it"]
    C -->|no| D{"Is the target URL<br/>blocked in robots.txt?"}
    D -->|yes| D1["FIX: unblock the target,<br/>Google cannot verify a<br/>blocked URL's content"]
    D -->|no| E{"Is this a paginated<br/>page beyond page one?"}
    E -->|"yes, and it canonicalises<br/>to page one"| E1["FIX: make it self-referencing<br/>unless the content is a true<br/>duplicate, not just a later page"]
    E -->|"no, or self-referencing<br/>correctly"| F{"Do sitemap, internal links,<br/>and any redirects all agree<br/>with this canonical?"}
    F -->|no| F1["FIX: mixed signals — align<br/>sitemap generation, internal<br/>link targets, and redirect<br/>rules to the same URL"]
    F -->|yes| G["Canonical is implemented<br/>correctly for this page"]
```

---

## The workflow (copy this)

Use this six-step process whenever you are auditing canonicalisation on a real site, or setting it up on a new one.

**Step 1 — Enumerate the duplicate generators that apply to your stack.**
Go through the list from "What's actually happening" — protocol, host, trailing slash, case, tracking parameters, faceted filters, sort orders, pagination, session IDs, print variants — and mark which ones your routing, CDN, and application layer actually produce. Not every site has every generator; a static marketing site may only have protocol and trailing-slash duplicates, while an e-commerce catalog has all of them.

**Step 2 — For each generator, decide the one true canonical form.**
Lowercase or mixed case? `www` or apex? Trailing slash or not? Which parameters, if any, ever change content meaningfully enough to deserve their own indexable URL (rare — sort and filter usually don't, a genuinely different page of results does)? Write this down as a short URL style guide if one doesn't already exist.

**Step 3 — Enforce the decision with the strongest available mechanism first.**
Wherever you can, use a 301/308 redirect from every non-canonical variant to the canonical form — protocol, host, case, and trailing-slash normalization are all things a redirect or a routing-layer rule can enforce unconditionally. Reserve `rel="canonical"` for cases where you cannot redirect (both variants must remain independently reachable — the classic case is legitimate parameter-driven views you want live but not separately indexed).

**Step 4 — Implement canonical tags correctly on every remaining variant.**
Absolute URL, in `<head>` for HTML or the `Link:` header for non-HTML, with the canonical target itself self-referencing. Confirm the target actually returns 200, is not `noindex`, and is not blocked in robots.txt — the anti-pattern checklist above, applied proactively rather than as an audit afterthought.

**Step 5 — Align the sitemap, internal links, and redirect rules to the same answer.**
Check that your sitemap generator emits the canonical form, not whatever a stale build script happens to produce. Check that internal links across templates point at the canonical form consistently. Check for any CDN, load balancer, or legacy redirect rule that might be quietly sending traffic through a 302 to a non-canonical variant, since a weak signal there can undercut a strong one everywhere else.

**Step 6 — Verify against Search Console, not just against your own intent.**
For a sample of important URLs, check the declared-vs-selected canonical in Search Console's URL Inspection tool. Where they disagree, treat it as a bug to investigate using the anti-pattern checker above, not as an oddity to note and move past.

---

## Produce the artifact

Below is the template for this lesson's handle: an enumeration of every URL variant your routing actually serves a 200 for, mapped to its canonical and the mechanism enforcing it.

```
SITE: [domain]
CONTENT SAMPLED: [e.g. one product page, one category page, one article]

VARIANT INVENTORY (test each by actually requesting it and recording the status code):

  PROTOCOL
    http://example.com/products/chair       -> [200 / 301 / etc.]
    https://example.com/products/chair      -> [200 / 301 / etc.]
    CANONICAL FORM: [https]
    ENFORCING MECHANISM: [301 redirect from http to https]

  HOST
    example.com/products/chair              -> [200 / 301 / etc.]
    www.example.com/products/chair          -> [200 / 301 / etc.]
    CANONICAL FORM: [apex or www — pick one]
    ENFORCING MECHANISM: [301 redirect]

  CASE
    example.com/Products/Chair              -> [200 / 301 / 404 / etc.]
    example.com/products/chair              -> [200]
    CANONICAL FORM: [lowercase]
    ENFORCING MECHANISM: [301 redirect, or routing-layer normalization]

  TRAILING SLASH
    example.com/products/chair              -> [200]
    example.com/products/chair/             -> [200 / 301 / etc.]
    CANONICAL FORM: [no trailing slash — pick one]
    ENFORCING MECHANISM: [301 redirect]

  TOP 5 PARAMETERS OBSERVED IN THE WILD
    1. ?utm_source=...    -> content identical to base URL?  [yes/no]
       CANONICAL FORM: base URL without parameter
       ENFORCING MECHANISM: [rel=canonical, since the URL must stay
       reachable for the campaign link to work]
    2. ?ref=...            -> [same pattern]
    3. ?sort=...            -> content identical, only order differs
       CANONICAL FORM: [default sort URL]
       ENFORCING MECHANISM: [rel=canonical]
    4. ?page=2 (with varying parameter order) -> same items as page=2
       with parameters in a different order
       CANONICAL FORM: [one fixed parameter order]
       ENFORCING MECHANISM: [rel=canonical, self-referencing per page]
    5. [fifth parameter observed] -> ...

SUMMARY TABLE

  Variant                                  Canonical form            Mechanism
  ----------------------------------------------------------------------------
  http                                     https                     301 redirect
  apex (or www, whichever is non-canonical) www (or apex)             301 redirect
  uppercase path                           lowercase path            301 redirect
  trailing slash (or absence, whichever
    is non-canonical)                      no trailing slash          301 redirect
  ?utm_source=...                          base URL                  rel=canonical
  ?ref=...                                 base URL                  rel=canonical
  ?sort=...                                default-sort URL          rel=canonical
  ?page=N (any parameter order)            fixed parameter order      rel=canonical, self-ref

VERIFICATION
  Search Console declared vs selected canonical for [sample URL]:
    Declared:  [URL]
    Selected:  [URL]
    Match?     [yes/no — if no, investigate using the anti-pattern checklist]
```

---

## Pitfalls

**Pitfall 1: Treating `rel="canonical"` as a redirect that happens to not redirect**
The tell: an engineer adds a canonical tag and considers the duplicate-URL problem solved, the same way they'd consider it solved after adding a 301. Weeks later, Search Console shows Google indexing the "wrong" URL anyway.
Fix: remember the hierarchy. A redirect is close to a directive; a canonical tag is a strong hint that Google can and does override when other signals disagree. If you can redirect instead of merely hinting, redirect. Reserve canonical tags for cases where the non-canonical URL genuinely needs to stay reachable.

**Pitfall 2: Never checking the target of a canonical tag for its own status**
The tell: canonical tags are added mechanically, generated from a template, and nobody spot-checks whether the URLs they point at actually return 200, are indexable, and are not blocked. Months later an audit finds a chunk of canonical tags quietly pointing at redirects, `noindex` pages, or blocked paths.
Fix: canonical targets need the same scrutiny as the pages that declare them. Build the check in Step 6 of the workflow into a recurring audit, not a one-time setup task.

**Pitfall 3: Applying "canonicalise to page one" as a generic pagination fix**
The tell: someone read that thin, near-duplicate content should canonicalise to a stronger page, generalized that into "paginated pages should canonicalise to page one," and applied it site-wide without checking whether the paginated pages actually hold different content.
Fix: page 2 of a real list is not thin duplicate content — it is different items. Self-reference each paginated page. Canonicalising a genuinely different page to page one tells Google that content does not exist, which is the opposite of the intended effect.

**Pitfall 4: Fixing the canonical tag but leaving the sitemap and internal links pointing elsewhere**
The tell: a canonicalisation fix ships, the tag is verified correct on the page itself, but the sitemap generator and the site's own navigation components were never updated, so they continue emitting and linking to the old non-canonical form.
Fix: canonicalisation is a cross-cutting concern, not a single tag. Every source of signal — canonical tag, sitemap, internal links, and any redirect rules — needs to agree. Audit all four together, not the canonical tag in isolation.

**Pitfall 5: Assuming a relative canonical URL resolves the way you expect**
The tell: a canonical tag is written as a relative path, copied from a component that didn't have the full domain available, and it works fine in local testing against one base URL but behaves inconsistently once the same template is served from a staging subdomain or behind a CDN with URL rewriting.
Fix: always use absolute URLs in canonical tags, protocol and host included. It removes an entire class of environment-dependent bugs for the cost of a few extra characters.

**Pitfall 6: Believing sitemap inclusion alone will fix a canonicalisation problem**
The tell: an engineer, told that sitemap inclusion is a canonicalisation signal, adds the preferred URL to the sitemap and considers the duplicate problem addressed, without touching the canonical tags, redirects, or internal links that are still pointing at other variants.
Fix: sitemap inclusion is explicitly the weakest of the three declared signals. It can support a canonicalisation decision; it cannot carry one on its own, especially against a contradicting redirect or a contradicting canonical tag elsewhere.

---

## Terms used

- **Canonical URL**: The one URL a set of near-identical or identical-content URLs should consolidate to for indexing purposes. Not a special kind of URL technically — any regular URL can be declared canonical.

- **`rel="canonical"`**: An HTML `<link>` tag (or equivalent HTTP header) declaring which URL a page considers to be the canonical version of its content. A strong hint to Google, not a directive — Google may choose a different canonical based on other evidence.

- **`Link:` HTTP header (RFC 5988)**: The mechanism for declaring a canonical relationship on non-HTML resources, such as PDFs, that have no `<head>` element to hold a `<link>` tag.

- **Declared canonical vs selected canonical**: Two separate values Search Console reports for a URL — the one your `rel="canonical"` tag or header actually states (declared), and the one Google actually chose to index (selected). A mismatch is diagnostic evidence of a canonicalisation problem.

- **Self-referencing canonical**: A canonical tag on the canonical URL itself, pointing at itself. Closes the loop and confirms to the crawler that this URL agrees it is the canonical one.

- **Cross-domain canonical**: A canonical tag pointing at a URL on a different domain, used for legitimate content syndication where the same content is deliberately published in more than one place.

- **Faceted navigation**: Filter-driven navigation (color, size, brand, price range, and similar) that can generate a combinatorial number of URL variants, most of which are not distinct content worth indexing separately.

- **Soft duplicate**: Content that is not byte-identical but is functionally the same for search purposes — a sorted or filtered view of the same underlying item set, for instance — as distinct from a hard duplicate, which is the same bytes at two different URLs.

---

## Going deeper

**Read:**
- Google's own documentation on consolidating duplicate URLs lays out the signal hierarchy in its own words — redirects, then `rel="canonical"`, then sitemaps, plus the implicit signals — and is worth reading directly rather than through a summary, since the exact phrasing of "hint, not directive" is Google's own framing and it is precise for a reason.
- The RFC defining the `Link:` HTTP header (RFC 5988) is short and worth a skim if you have never implemented canonical headers for non-HTML resources — it clarifies that `rel="canonical"` in a header follows the same relation semantics as the HTML tag, just delivered differently.

**Practice:**
- Take a real site you have access to. Pick one popular page and, using a plain HTTP client rather than a browser (which will hide redirects and normalize case for you), request every variant from the "generators of duplicates" list: with and without `www`, with and without a trailing slash, with a tracking parameter appended, in mixed case. Record the actual status code for each. Most engineers are surprised by how many return a clean 200 instead of redirecting.
- For the same page, open Search Console's URL Inspection tool and compare the declared canonical against the Google-selected canonical. If they match, try to find a page on the same site where they don't, and use the anti-pattern checker from this lesson to work out why.
- Find a paginated listing on a real site and check whether page 2 and beyond are self-referencing or canonicalised back to page one. This single check catches one of the most common production mistakes in this lesson.

**Bridge to L06 — The Access-Control Layer:**
Canonicalisation assumes Google can actually reach and read the pages involved — the canonical tag on a blocked URL is one of the anti-patterns above precisely because a blocked page is invisible to the mechanism that would otherwise read its signals. L06 covers the layer that decides what Google can fetch and index in the first place: robots.txt, sitemaps, and the robots directive set, including the classic trap where a `Disallow` hides the very `noindex` or canonical tag you were relying on.
