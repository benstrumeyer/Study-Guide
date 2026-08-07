# What the Crawler Sees — Source vs Rendered DOM

> Crawling, rendering and indexing are three distinct stages with a queue in between; if your content, links, or metadata only exist after JavaScript runs, you're betting on that queue.

**Tier:** Novice
**Lesson handle:** L03-what-the-crawler-sees

## Intuition

Picture a two-person editorial process. The first person is a fast, tireless clerk who walks into a building, photographs whatever's taped to the front door, and immediately runs off to the next building on their list. The second person is a slower, more thorough researcher who — sometime later, on their own schedule — actually goes inside, turns on the lights, opens the cabinets, and reads everything that's really in the room.

If the important documents are taped to the front door, the clerk sees them instantly and the building gets processed fast. If the important documents are locked in a cabinet that only opens once someone flips a switch, you're now dependent on the second researcher actually showing up, and you don't get to pick when that happens.

Googlebot is the clerk. The Web Rendering Service (WRS) is the researcher. The "front door" is your server's raw HTML response — what you'd see with view-source, before any JavaScript executes. The "cabinet that needs a switch flipped" is anything your JavaScript has to fetch, construct, or reveal after the page loads. This lesson is about learning to tell the difference between the two, because Google's pipeline treats them very differently, and the gap between them is where a huge fraction of real-world JS-driven SEO failures live.

## What's actually happening

Google's documentation is explicit that processing a JavaScript-dependent page happens in three distinct stages, and it helps to hold them apart mentally because each stage has different visibility into your page:

1. **Crawling.** Googlebot requests a URL and receives the raw HTTP response — status code, headers, and whatever HTML your server sent back *before any JavaScript runs*. At this stage Googlebot parses that initial HTML to extract links, because link discovery is how it finds the rest of your site. This is a fast, cheap pass. No JavaScript executes here.
2. **Queued for rendering.** If the response is a **200**, the URL is placed into a render queue. Google's own documentation says wait times for this queue vary — it does not publish a number, and neither does this lesson. Do not plan around any specific delay; plan around the fact that there *is* a delay, of unknown and variable length, between "Googlebot fetched this" and "the JS-rendered version of this was evaluated."
3. **Rendering.** Eventually, a headless, evergreen version of Chromium — the Web Rendering Service — loads the page and actually executes the JavaScript, the same way a real browser would: running scripts, firing load events, resolving fetches, letting client-side frameworks paint their content. "Evergreen" means it tracks current Chromium releases rather than being frozen at some old version; Google doesn't publish which exact build is in use at any moment, and you should never write or repeat a specific Chromium version number as if it were confirmed — it isn't something Google discloses, and it also isn't something you need to know.

The output of the render step — the fully executed DOM — is what actually gets indexed: the content, the links discovered post-render, and any metadata that's present in that final DOM. Indexing uses this rendered result, not just the original crawled HTML, for pages that make it through the render step.

Two things worth being precise about, because it's tempting to over-claim here. First, this lesson does not assert that every crawled page gets rendered, or that there's some fixed "two waves" model where indexing definitely happens twice. Google's public documentation doesn't spell out the prioritization logic for what gets rendered, when, or how rendering budget is allocated across the web — so don't repeat a specific model as fact. Second, "queued for rendering" is a real, documented stage; what's undocumented is its timing and its selection criteria, not its existence.

### The stages, and what's visible at each one

```mermaid
sequenceDiagram
    participant GB as Googlebot
    participant Q as Render queue
    participant WRS as WRS (headless Chromium)
    participant IDX as Index

    GB->>GB: Fetch URL, read raw HTTP response
    Note right of GB: Sees initial HTML only.<br/>No JS has run yet.
    GB->>GB: Parse initial HTML for links
    Note right of GB: Links only found here if they<br/>exist as real href attributes.

    alt Response is 200
        GB->>Q: Enqueue for rendering
        Note right of Q: Wait time varies, undocumented.<br/>Not immediate.
        Q->>WRS: Render pass runs later
        WRS->>WRS: Execute JS, build final DOM
        Note right of WRS: Client fetches resolve,<br/>fragments settle, late-injected<br/>meta tags appear here.
        WRS->>IDX: Rendered DOM handed to indexing
        IDX->>IDX: Content, links, metadata evaluated
    else Response is 4xx/5xx
        GB->>IDX: Not queued for rendering
        Note right of IDX: No JS-dependent content<br/>or links ever seen.
    end
```

The point of this diagram isn't the exact arrows — it's the gap in the middle. Between "Googlebot fetched the raw HTML" and "WRS executed the JavaScript" there is a real, variable-length wait. Anything that depends on JavaScript to exist is invisible to Google for that entire wait, and only becomes visible once (and if) the render pass happens.

## The workflow (copy this)

This is the mental checklist for auditing any page that has client-side behavior, run top to bottom:

1. **Get the raw response.** View-source the URL, or `curl` it, or use "View Page Source" in the browser — anything that shows you the HTTP response body *before* JavaScript runs. This is what the clerk (Googlebot's initial crawl) sees.
2. **Get the rendered DOM.** Open DevTools, let the page fully load and settle, then inspect the live DOM (not view-source — the *Elements* panel, which reflects post-JS state). This approximates what the researcher (WRS) sees after rendering completes.
3. **Compare the two for each of these, specifically:**
   - Is the primary content (the text a user came to read) present in the raw HTML, or does it only appear after a client-side fetch or a user interaction like a tab click?
   - Are internal links real `<a href="...">` elements in the raw HTML, or are they `onClick` handlers on a `<div>`/`<span>`/`<button>` with no `href` at all?
   - Does navigation depend on a URL fragment (the part after `#`) that a client router reads to decide what to show, rather than a real, distinct URL path?
   - Is metadata — `<title>`, meta description, canonical tag, robots directives — present in the raw HTML, or injected into `<head>` by JavaScript after paint?
4. **Classify each row as acceptable or a defect** using the table pattern below.
5. **Verify against Google's own view**, not just your local DevTools guess — use URL Inspection in Search Console, which is described in the next section. Your local browser rendering and Google's WRS rendering usually agree, but "usually" is exactly why you check.
6. **If something depends on JS and doesn't show up in Google's rendered HTML, fix the underlying mechanism** — don't just re-check later hoping the render queue caught up. See Pitfalls below for the specific failure patterns and their fixes.

### View-source vs rendered DOM audit

```mermaid
flowchart LR
    subgraph Source["View-source (raw HTML)"]
        S1["Body text present"]
        S2["Nav links as &lt;a href&gt;"]
        S3["Title/meta/canonical in head"]
        S4["No noindex in raw HTML"]
    end

    subgraph Rendered["Rendered DOM (after JS)"]
        R1["Body text present"]
        R2["Nav links as &lt;a href&gt;"]
        R3["Title/meta/canonical in head"]
        R4["No noindex anywhere"]
    end

    S1 -->|"matches"| R1
    S2 -->|"matches"| R2
    S3 -->|"matches"| R3
    S4 -->|"matches"| R4

    R1 --> OK1["Acceptable:<br/>content is crawl-visible immediately"]
    R2 --> OK2["Acceptable:<br/>links discoverable on first pass"]
    R3 --> OK3["Acceptable:<br/>metadata read without waiting on render"]
    R4 --> OK4["Acceptable:<br/>directive is unambiguous either way"]

    classDef ok fill:#d4edda,stroke:#28a745,color:#155724;
    class OK1,OK2,OK3,OK4 ok;
```

The variant to watch for is when the *rendered* side has something the *source* side doesn't — content that only appears after a fetch, links that only exist as post-JS `<a>` tags, metadata only injected by a script. Each of those is not automatically fatal (rendering does eventually happen), but each one is now dependent on the render queue's variable timing instead of being visible on the fast first pass. Treat that gap as a defect to justify, not a default.

## Produce the artifact

Do this against a real page you control or have access to — a JS-heavy page is the interesting case, but do it once against a plain server-rendered page too, so you have a baseline for what "no gap" looks like.

**Step 1 — Raw HTML capture.** Save the output of view-source (or `curl -A "Mozilla/5.0" <url>`) to a text file. Note whether the main content text appears, whether nav links are real `<a href>` elements, and what's in `<head>`.

**Step 2 — Rendered DOM capture.** Load the page in a real browser, wait for it to fully settle, open DevTools, and copy the outerHTML of `<html>` from the Elements panel. This is your rendered-DOM reference.

**Step 3 — Search Console URL Inspection.** For any URL you have Search Console access to (your own site, or a property you administer), run URL Inspection and look at the "View Crawled Page" / rendered HTML view and the rendered screenshot. This shows you what Google's actual WRS produced — not your local Chrome, Google's. It's the authoritative check, because your local browser and Google's evergreen Chromium can diverge in edge cases (different viewport, different script timing, different resource-loading behavior).

**Step 4 — PageSpeed Insights, as a second lens.** Run the same URL through PageSpeed Insights (pagespeed.web.dev). It gives you both lab data and field data, and it's a fast way to sanity-check that a page renders and responds reasonably without needing a Search Console property.

**Step 5 — Write down the diff.** For the page you audited, list every place where raw HTML and rendered DOM disagreed: content, links, metadata. For each disagreement, decide — using the pitfalls below — whether it's a real defect (something Google could plausibly index late, or miss, or misread) or a benign difference (e.g., a cosmetic class name toggling, which nobody indexes anyway).

A note on tooling: **the Mobile-Friendly Test was retired in December 2023, and its URL was removed in 2024.** If you find an old blog post, Stack Overflow answer, or bookmark pointing at it, it's dead — don't route anyone there. Use URL Inspection's mobile screenshot (Search Console) or PageSpeed Insights instead; both reflect Google's current mobile-first rendering, since mobile-first indexing has been universal since July 2024.

## Pitfalls

**Content behind a client-side fetch.** If your page's real content — the text, the product details, the article body — only appears after a `fetch()`/XHR call resolves client-side, that content simply does not exist in the raw HTML, and it only exists in the indexable DOM after a successful render pass completes. This isn't automatically fatal (render does eventually happen for many pages), but it means the content's visibility is now gated on a queue with undocumented, variable timing, instead of being visible on the fast initial crawl. If the content is central to the page's purpose, don't make its existence contingent on a render pass at all — that's the whole argument for server-side rendering or static generation, covered in the next lesson.

**Navigation via `onClick` or a `<div>` instead of a real `<a href>`.** Googlebot's *initial* link-discovery pass parses the raw HTML for links. A clickable `<div onClick="navigate(...)">` or a `<button>` that calls a JS router has no `href` for that first pass to find. Even after rendering, Google's link-following behavior is built around actual anchor elements with real `href` values — a synthetic click handler is not the same signal. The fix is mechanical: real internal links need to be real `<a href="/actual/path">` elements, full stop, regardless of what else handles the click for user interaction.

**Fragment-based routing.** A router that uses the part of the URL after `#` (e.g., `example.com/app#/products/42`) to decide what content to show is invisible to standard URL-based crawling and indexing in the way a distinct path (`example.com/app/products/42`) is not — the fragment is not sent to the server as part of the request and isn't treated as a separate crawlable, indexable URL the way a path segment is. If a distinct "page" needs its own listing in search results, it needs a real, distinct URL path, not a fragment.

**Metadata injected after paint.** A `<title>` tag, meta description, or canonical link that's set by JavaScript after the page has already painted is a race against the render pass, not a guarantee. If rendering happens, the JS-injected metadata is what ends up in the final DOM Google evaluates — but you're again trading the fast, certain initial-HTML read for a slower, less certain render-dependent one. Set head metadata server-side or during static generation whenever you can; that's the single biggest thing to fix if you find it.

**WRS caches aggressively and may ignore your caching headers.** This is documented, and it surprises a lot of engineers who assume standard HTTP caching semantics (`Cache-Control`, `ETag`, etc.) fully govern what WRS re-fetches and when. It doesn't reliably respect them. The practical mitigation Google's own documentation points to is **content fingerprinting in asset filenames** — i.e., when a JS or CSS bundle's content changes, its filename should change too (a hash in the filename, the standard pattern most modern build tools already produce). That way, even if WRS is holding onto a stale cached copy of the *old* filename, your new HTML references a *new* filename, and the stale cache simply doesn't apply to the new reference. Relying on cache-busting via headers alone, without changing the filename, is the pitfall to avoid here.

**JS-injected `noindex` is unreliable — and this is worth understanding causally, not just as a rule.** If Google sees a `noindex` directive in the *initial* HTML (raw crawl response), it may decide there's no reason to bother rendering the page's JavaScript at all — why spend render budget on a page you've already been told not to index? That means if your actual intent was "start with `noindex` in server HTML, then remove it via JavaScript once some condition is met, to allow indexing" — that plan can fail, because the JS that would remove the `noindex` may never get the chance to run. The dependency runs the wrong direction: rendering is gated partly on the *outcome* of the initial-HTML read, so you cannot reliably use rendering to undo something declared in the initial HTML. If you want a page NOT indexed, put `noindex` in the initial HTML — that works. If you want a page TO BE indexed, don't rely on JavaScript to remove a `noindex` that was there at crawl time — set the initial HTML's directive to what you actually want from the start.

### "Why did my noindex not work?"

```mermaid
flowchart TD
    A["Page is showing up indexed<br/>when it shouldn't be —<br/>or vice versa"] --> B{"Check raw HTML<br/>(view-source), not DevTools"}
    B -->|"noindex IS in raw HTML"| C{"Is a robots.txt rule<br/>blocking this URL path?"}
    C -->|"Yes, Disallow matches"| D["Defect: Google can't fetch<br/>the page at all, so it never<br/>sees the noindex tag either.<br/>Blocking prevents seeing directives<br/>— it doesn't remove the page."]
    D --> D2["Fix: remove the Disallow rule<br/>so Googlebot can fetch the page<br/>and read the noindex tag directly"]
    C -->|"No block"| E["Expected: noindex in initial HTML<br/>is read reliably, page should<br/>be excluded from the index"]

    B -->|"noindex NOT in raw HTML,<br/>only added later by JS"| F["Defect: rendering may be skipped<br/>entirely for pages with no noindex<br/>at crawl time, or may happen too late<br/>— the tag is unreliable here"]
    F --> F2["Fix: move the noindex decision<br/>server-side so it's present in the<br/>initial HTML response, not injected<br/>by client-side JavaScript"]

    E --> G["If it's still indexed,<br/>look at other signals: sitemap<br/>inclusion, internal links, or wait<br/>for re-crawl — not a noindex bug"]

    classDef defect fill:#f8d7da,stroke:#dc3545,color:#721c24;
    classDef ok fill:#d4edda,stroke:#28a745,color:#155724;
    class D,D2,F,F2 defect;
    class E,G ok;
```

The two failure branches converge on the same lesson: `noindex` is only as reliable as Google's ability to read it on the fast, certain path. A robots.txt block prevents Google from fetching the page at all, so it never sees the tag either way. A JS-injected tag depends on a render pass that might be skipped or delayed. The fix in both cases is the same shape: get the directive into the initial server response, and make sure nothing is blocking Google from fetching that response in the first place.

## Terms used

- **Googlebot** — Google's crawler; the part of the pipeline that fetches URLs and parses initial HTML for links.
- **Web Rendering Service (WRS)** — Google's headless, evergreen Chromium-based renderer that executes JavaScript on queued pages to produce the DOM used for indexing.
- **Render queue** — the holding stage between a successful (200) crawl and the actual rendering pass; wait time varies and is not published by Google.
- **Raw HTML / initial HTML** — the HTTP response body as sent by the server, before any JavaScript executes; what view-source and a plain `curl` show.
- **Rendered DOM** — the DOM as it exists after JavaScript has executed; what a browser's DevTools Elements panel shows after the page settles.
- **CSR (client-side rendering)** — an architecture where the initial HTML response is largely empty/minimal and content is built up in the browser via JavaScript after load.
- **Fragment-based routing** — client-side navigation driven by the part of a URL after `#`, which is not sent to the server as a distinct request and isn't treated as a separate crawlable URL the way a path is.
- **Content fingerprinting** — including a content-derived hash in an asset's filename so that a changed file produces a changed filename, working around aggressive/non-standard caching by WRS.
- **`noindex`** — a directive telling Google not to include a page in the index; reliable when present in the initial HTML, unreliable when only added later via JavaScript.
- **URL Inspection** — the Search Console tool that shows Google's own rendered HTML and a rendered mobile screenshot for a specific URL, the authoritative way to check what Google actually saw.
- **PageSpeed Insights** — a public tool (pagespeed.web.dev) showing both lab and field performance/rendering data for any URL, usable without Search Console access.
- **Mobile-Friendly Test** — a retired (December 2023) Google tool, with its URL removed in 2024; do not reference it as a current tool.

## Going deeper

The stage boundary drawn in this lesson — crawl now, render later, on a queue of unknown length — is the single fact that explains most JS-SEO folklore, both the true parts and the exaggerated parts. It's also exactly the setup for the next lesson: if rendering is a variable-delay dependency you'd rather not carry at all, the way out is architectural — deciding how much of your page gets built before it ever reaches the browser. That's the subject of L04, which looks at server-side rendering, static generation, and hybrid approaches specifically through the lens of what they do to this crawl/render gap. See [L04](./L04-rendering-architecture-through-an-seo-lens.md).

The `noindex`-in-robots.txt trap that shows up as one branch of the decision tree above — where a `Disallow` rule prevents Google from ever seeing a page's directives — is really about the access-control layer as a whole (robots.txt, sitemaps, and the full set of robots meta directives), which gets its own dedicated treatment in [L06](./L06-robots-sitemaps-and-directives.md).
