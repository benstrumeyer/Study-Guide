# Loading Strategy — Lazy, Preload, Prefetch, Priority

> **The browser is a good air-traffic controller, but on the runways that decide the outcome, you need to direct the flights yourself**: mastering the resource-hint family and Fetch Priority turns a passable load into a deliberate one.

**Tier:** Intermediate  ·  **Lesson handle:** A documented loading strategy for one real page listing every resource hint to add (with `as` type and rationale), the one or two things to preload and why, anything currently over-preloaded, and one intent-driven prefetch with its trigger.

---

## Intuition

Imagine a busy international airport. Hundreds of flights are inbound at the same time: passenger jets, cargo planes, small propeller aircraft, medical helicopters. The tower's default radar sorts them by a reasonable heuristic — large jets get priority, small aircraft wait, cargo goes to the far terminal. Most of the time that algorithm produces a fine sequence. Flights land, everyone boards their connections, the system hums.

Now imagine one of those inbound flights is carrying a transplant organ. The default heuristic has no way to know that. It looks like an ordinary Cessna. Without a direct call from the ground crew saying "this one lands first, right now," the organ plane circles in the hold stack while a cargo 747 blocks the runway.

That is exactly what happens on a web page when your Largest Contentful Paint image is discovered inside a CSS file — the browser's scanner never sees it in the HTML, so it enters the queue at medium priority behind a stylesheet, two render-blocking fonts, and three first-party scripts. The page stalls. The "organ" — the single resource that determines whether the user thinks your page is fast — is circling.

The resource-hint family (`preload`, `prefetch`, `preconnect`, `dns-prefetch`, `modulepreload`) and the Fetch Priority API (`fetchpriority`) are your direct line to the tower. They do not change physics — bandwidth is finite, connection slots are finite — but they let you redirect that bandwidth and those slots toward the fetches that matter most.

The trap most teams fall into once they discover this control is using it too liberally. If you tell the tower to prioritize every single flight, you have accomplished nothing. Worse, you have bumped the genuinely critical flights out of their original good slots while loading up the pipe with your declared "priorities." Over-preloading is not a safety net. It is a regression dressed in optimistic markup.

This lesson is about operating with precision: identify the two or three resources that decide your LCP, use the right hint for each, leave everything else alone, and measure before and after.

---

## What's actually happening

### The browser's default priority model

Before you can override the browser, you need to understand what it does on its own — because it does quite a lot, and it gets most decisions right.

When the browser starts parsing HTML it fires up a lightweight lookahead called the **preload scanner**. The scanner races ahead of the main parser, reading raw bytes of HTML to find URLs it can start fetching early: `<link rel="stylesheet">`, `<script src>`, `<img src>`. The main parser lags behind because it must execute scripts and apply styles as it goes. The preload scanner's whole job is to fill the pipe during that lag.

The browser assigns a **priority** to every resource it discovers. The rough intuitions are: the HTML document itself is highest; CSS files that apply to the current page are high (they are render-blocking, so they rightly win the queue); fonts referenced in already-loaded CSS are high; images are medium-low by default; async scripts are low; prefetched resources from a previous page are lowest of all.

These heuristics reflect a reasonable page: the document comes first because nothing else can happen without it; the stylesheet comes next because paint is blocked until it arrives; then the main font; then images visible in the viewport; then images below the fold. For a textbook page this sequence is exactly right and you should leave it alone.

Where it breaks down:

**The LCP image hidden in CSS.** If your hero image is set as `background-image` in a stylesheet, the preload scanner sees only the CSS URL, not the image URL. The image URL is not discovered until the browser downloads the CSS, parses it, constructs the CSSOM, and queries it. That is potentially several hundred milliseconds of avoidable delay.

```mermaid
sequenceDiagram
    participant Parser as HTML Parser
    participant Scanner as Preload Scanner
    participant CSS as CSSOM Builder
    participant Net as Network

    Parser->>Scanner: Begin parsing HTML
    Scanner->>Net: Request stylesheet.css
    Net-->>Scanner: stylesheet.css bytes
    Scanner->>CSS: Parse CSS, build CSSOM
    CSS->>CSS: Discover background-image url
    CSS->>Net: Request hero.jpg, medium priority, late
    Note over Scanner,Net: The preload scanner never saw hero.jpg,<br/>only the CSS file that references it
```
*The LCP image doesn't enter the queue until the CSSOM is built, hundreds of milliseconds after HTML parsing starts.*

**A critical web font.** Fonts loaded via `@font-face` in an external stylesheet are not discovered until the CSSOM is built. Even a font that is immediately needed for above-the-fold text is invisible to the preload scanner until late, meaning the first contentful text may flash through FOUT or FOIT.

**The LCP `<img>` competing with lower-priority resources.** An `<img>` is assigned medium-low priority. If you have three analytics tags and two non-critical scripts executing before the browser gets to the LCP image, those scripts (even deferred ones) and their dependent fetches can crowd out your hero.

These are the three cases where manual intervention pays. Every other case — unless you have profiling data showing otherwise — is best left to the browser.

### preload: fetch now, from a source the parser cannot see in time

`<link rel="preload" href="..." as="..." crossorigin>` tells the browser: "I know this resource is critical. Start fetching it now, at the priority appropriate for its type. Do not wait to discover it through normal parsing."

The `as` attribute is not optional decoration. It is load-critical. The browser uses `as` to:

1. Assign the correct priority (a resource with `as="font"` gets a different slot than `as="script"`).
2. Set the correct `Accept` header so the server responds with the right content type.
3. Match the preload against later fetch requests — if `as` does not match the resource's eventual use, the browser may issue a **second fetch** on top of the first, wasting bandwidth and connection slots.

A preload for a font with `as="font"` also requires `crossorigin` even when the font is on your own origin. Fonts are always fetched in CORS mode; if the preload does not declare `crossorigin`, the eventual font request goes out as a non-CORS request, the browser treats them as separate cache entries, and you get the duplicate fetch.

The most impactful preload targets:

- **The LCP image defined in a CSS `background-image`** — this is the canonical "late-discovered critical resource" the hint was designed for.
- **A critical web font** — particularly when font-display is `swap` and you want to minimize the period before the real font arrives to prevent a jarring swap.
- **A critical JS chunk** — in a code-split app, the route-entry module for the current page may not be requested until the main bundle executes. Preloading it closes the gap between bundle parse and route chunk fetch.

What preload does not help: resources the preload scanner already finds in the raw HTML (`<img src>`, `<link rel="stylesheet">`). Preloading those is redundant at best and can subtly alter priority scheduling at worst.

### prefetch: fetch now, at lowest priority, for the next page

`<link rel="prefetch" href="...">` says: "The user will probably navigate here next. Please fetch this resource when you have truly spare capacity — idle bandwidth, after the current page is fully loaded — and cache it so the next page loads instantly."

The key phrase is "truly spare capacity." Prefetch sits at the lowest priority level the browser offers. In theory it will not compete with resources the current page needs. In practice, on a constrained mobile connection where bandwidth is tiny and every byte sent is a byte taken from the current page's cache budget, over-eager prefetching can indirectly hurt the experience.

Prefetch is for **navigation-level assets**: the HTML document for the next page, its critical JS chunk, perhaps its hero image. It is not for speculatively downloading your entire site "in case." A targeted prefetch — "90% of users who land on the product listing page click into a product detail page; prefetch the product detail bundle" — is a genuine user experience win. Prefetching every route in your app on first load is waste.

### preconnect: warm the handshake before the real request

`<link rel="preconnect" href="https://fonts.gstatic.com">` initiates DNS lookup, TCP connection establishment, and TLS negotiation with a third-party origin before the browser has a real request to send there. When the actual resource request arrives — say, a Google Font — the connection is already warm and the request goes out immediately rather than waiting through a cold handshake that can easily take 200–500ms on a mobile network.

Targets worth preconnecting:

- **Font CDNs** — Google Fonts makes two origins: `fonts.googleapis.com` (the CSS) and `fonts.gstatic.com` (the actual font files). A preconnect on `fonts.gstatic.com` is often more valuable than one on the CSS origin because the font file is the large, late-discovered resource.
- **Analytics or tag manager origins** — their scripts execute early and phone home; a warm connection shaves latency off that call without changing any script behavior.
- **Payment iframe origins** — a Stripe or Braintree iframe starts connecting to its own origin once inserted; preconnecting gets ahead of that.
- **Your own API origin** — if your page immediately makes an authenticated XHR to a different subdomain, a preconnect on that subdomain pays off.

The failure mode is preconnecting to too many origins. Each preconnect allocates OS-level sockets and TLS handshake work. A typical limit is around six preconnects before the cost of maintaining unused warm connections starts to exceed the benefit. Treat it as a tool for your top two or three third-party origins, not a wholesale solution for every `<script>` tag on the page.

Preconnect hints also expire. The browser will close an idle warm connection after a few seconds if no request uses it. This means a preconnect for a font that is not loaded until well after page load may waste its warmth.

### dns-prefetch: the cheaper alternative

`<link rel="dns-prefetch" href="https://www.google-analytics.com">` does only DNS resolution, not TCP or TLS. It is much cheaper — DNS lookups cost almost nothing to maintain — and therefore appropriate for origins you are less confident about.

Use `dns-prefetch` when:

- You cannot afford the socket cost of `preconnect` for a given origin.
- You are not sure whether the user's journey will actually hit the origin on this page.
- The origin is a low-priority third party that just needs slightly warmer DNS.

A practical pattern is to `preconnect` your top two origins (fonts, main analytics) and `dns-prefetch` everything else on your third-party inventory. This keeps the socket budget under control while still shaving DNS latency off every origin.

```mermaid
flowchart TD
    A["Third-party origin on the page"] --> B{"Top 2-3 highest-confidence origins?<br/>(font CDN, main analytics)"}
    B -->|"Yes"| C["preconnect<br/>DNS + TCP + TLS warmed"]
    B -->|"No, unsure or low priority"| D{"Will this page definitely use it?"}
    D -->|"Uncertain"| E["dns-prefetch<br/>DNS only, cheap"]
    D -->|"Rarely or never"| F["Leave it alone"]
```
*Preconnect spends real socket and TLS budget, so it's reserved for the two or three origins you're sure about.*

### modulepreload: early-fetch for ES module graphs

`<link rel="modulepreload" href="/js/critical-module.js">` is preload for ES modules, with an important bonus: it fetches the module **and** recursively fetches and parses its static import graph. A regular preload on a JS file fetches the bytes but does not execute static imports. A `modulepreload` fetches the module and starts fetching every module it statically imports, so the entire graph is ready for execution without serial round trips.

This matters most when you have a critical ES module graph — a route entry file that imports several shared utilities — that is not visible to the preload scanner because it is dynamically requested or referenced from a script block that runs late.

### The Fetch Priority API: nudging the ranking directly

`fetchpriority="high"` and `fetchpriority="low"` are attributes you add directly to `<img>`, `<link>`, `<script>`, and `fetch()` calls to push a resource up or down in the browser's priority queue without changing when or how it is fetched.

The canonical use case is the LCP `<img>`. An `<img>` in the viewport gets medium-low priority by default. If it is your LCP element — the one resource whose load time determines your most important metric — you almost certainly want to tell the browser explicitly:

```html
<img
  src="/hero.jpg"
  alt="Hero"
  width="1200"
  height="600"
  fetchpriority="high"
>
```

This single attribute can measurably move LCP on pages where the hero image competes with other requests.

The downside side of `fetchpriority="high"` is that it promotes the target resource and implicitly demotes everything else — because bandwidth is finite. Apply it to one, maybe two resources per page. If you apply it to ten images, the browser gives every one of them the same "high" slot and the entire benefit cancels.

`fetchpriority="low"` is useful for below-the-fold carousels, decorative images, or third-party widgets that should not compete with on-screen content. It is gentler than `loading="lazy"` because it still fetches immediately, just at a lower priority.

### The zero-sum truth: over-preloading is a regression

This is the most important principle in this entire lesson and the one most routinely violated.

The browser has finite bandwidth and a finite number of simultaneous connection slots (typically limited by HTTP/2 multiplexing limits and network conditions). Every resource hint you add competes for those slots. When you preload five resources, you are telling the browser: "fetch all five of these at high priority, right now." If only one of those five was actually critical, you have just created four phantom emergencies that crowd out the one real one.

Teams that discover resource hints often do this: they audit their network waterfall, see that many resources start late, and add preloads for all of them. The waterfall appears denser and more front-loaded. Metrics get worse. The LCP image that was previously at position four in the queue is now at position four among eight things all claiming to be critical, in a pipe that can move eight things no faster than it could move four.

The diagnostic is simple: if you add a preload for an LCP image and LCP does not improve — or worsens — you likely have over-preloading elsewhere pushing bandwidth away from the thing that matters. Audit your `<link rel="preload">` inventory and ask for each one: "If I remove this, does LCP get worse?" If not, remove it.

A useful mental model: resource hints are a budget, not a free tier. You have roughly two to three preloads worth of meaningful benefit before the returns invert.

### Intent-driven speculative loading

Standard prefetch says "the user will probably navigate here next." But you can make that signal more precise by tying the prefetch to actual behavioral evidence.

**Hover-triggered prefetch:** When a user moves their pointer over a link, there is a measurable dwell time — typically 100–200ms — before they click. That window is enough to initiate a prefetch for the target page. Libraries like instant.page have historically used this pattern. The upside is that prefetch only fires for links the user actually expressed intent toward, not speculatively for the whole app.

**Viewport-proximity prefetch:** As a link scrolls into the viewport, the probability that the user will click it increases. An IntersectionObserver watching navigation links can fire a prefetch the moment a link becomes visible.

**Route predictors:** Some applications use ML-based or heuristic-based route prediction. After observing that 80% of sessions that land on the cart page navigate to checkout, the app prefetches the checkout bundle when the cart page loads.

**The Speculation Rules API** is a browser-native direction toward expressing speculative loading declaratively via a JSON block in a `<script type="speculationrules">` tag. It supports prefetch and prerender rules at varying confidence levels. The API was in active development as of the knowledge cutoff for this guide; check the current spec and browser compatibility tables before relying on it in production.

The discipline with any speculative loading is specificity. One high-confidence prefetch is worth more than ten low-confidence ones. Every speculative fetch consumes bandwidth and contributes to the user's data usage on metered connections.

### Lazy-loading is not free

`loading="lazy"` on `<img>` tells the browser to skip fetching the image until it nears the viewport during scroll. This is excellent for long pages full of images — it prevents dozens of below-fold images from competing with on-screen content during the initial load.

The trap: lazy-loading converts an idle-time byte into a **round-trip the user waits on**. Without `loading="lazy"`, an image below the fold starts downloading in the background during idle time and arrives before the user ever scrolls to it. With `loading="lazy"`, the image starts downloading only when the user approaches it — meaning there is a window where the user can see a blank placeholder or a loading spinner where content should be.

This trade-off is correct for images deep enough in the page that the user is unlikely to reach them immediately. It is catastrophically wrong for the LCP element.

The most common single mistake in lazy-loading is adding `loading="lazy"` to the above-the-fold hero image — often by applying it to every `<img>` via a global rule — and watching LCP degrade sharply. The browser defaults to NOT lazy-loading, which means the right default is already correct for critical images. You only ever need to add `loading="lazy"` to images genuinely below the fold.

A good practical rule: the first two or three images on a page should have `loading="eager"` (or simply no `loading` attribute) and optionally `fetchpriority="high"` on the LCP candidate. Every image below the visible viewport should have `loading="lazy"`.

---

## The workflow (copy this)

Use this as a repeatable six-step process for any page you want to tune.

**Step 1: Identify the LCP element.**
Open Chrome DevTools, run a Lighthouse audit or load the page in the Performance panel, and identify which element is the LCP. It is almost always either the hero `<img>` or a large hero text block. If it is an image, note exactly how it is referenced — `<img src>` in HTML, or `background-image` in CSS.

**Step 2: Trace when that element's resource enters the network waterfall.**
In the Network panel, filter to images (or all resources) and find the LCP image fetch. Check: does it start immediately? Or does it start only after one or more blocking resources (a stylesheet, a font)? If it starts late, note what finished just before it — that is the dependency chain you need to break.

**Step 3: Add exactly one preload for the LCP resource if and only if it is late-discovered.**
If the LCP image is a `background-image` in CSS, add:
```html
<link rel="preload" as="image" href="/hero.jpg" crossorigin>
```
If it is an `<img>` in the HTML that the preload scanner already sees, do not preload it — instead add `fetchpriority="high"` directly on the `<img>`.

```mermaid
flowchart TD
    A["LCP element identified"] --> B{"Is it referenced in raw HTML?<br/>(img src, not CSS or script)"}
    B -->|"No, discovered via CSS or script"| C["Add rel=preload<br/>with as= and crossorigin"]
    B -->|"Yes, scanner already sees it"| D["Do not preload<br/>add fetchpriority=high instead"]
```
*Preloading a resource the scanner already found just adds a redundant queue entry; the fix there is priority, not discovery.*

If there is a critical web font, add:
```html
<link rel="preload" as="font" href="/fonts/inter-var.woff2" type="font/woff2" crossorigin>
```

**Step 4: Audit existing preloads for waste.**
List every `<link rel="preload">` in your `<head>`. For each one, ask: does removing it make a measurable difference to LCP or any meaningful metric? If you cannot answer yes, remove it. Also check your bundler output — many build tools auto-generate preloads for every chunk, including ones the current page does not need.

**Step 5: Add at most two preconnects.**
Identify your top two third-party origins — typically your font CDN and your analytics provider. Add:
```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="preconnect" href="https://www.google-analytics.com">
```
For every other third-party origin on the page, consider `dns-prefetch` instead:
```html
<link rel="dns-prefetch" href="https://cdn.example-ads.com">
```

**Step 6: Add one intent-driven prefetch with a defined trigger.**
Pick the single highest-probability next navigation from the current page. This should be backed by analytics data (session recordings, funnel analysis) not guesswork. Add the prefetch either as a static `<link rel="prefetch">` for near-certain navigations, or wire it to a hover or viewport-intersection event for uncertain ones.

**Step 7: Verify.**
Run a before-and-after comparison using the same lab tool (Lighthouse, WebPageTest). LCP should move. If it does not, re-examine step 3 — the bottleneck is likely not the resource you preloaded but the connection or TTFB further upstream.

---

## Produce the artifact

Below is a template for the loading strategy document this lesson produces. Fill it out for one real page.

```markdown
# Loading Strategy — [Page Name]

## LCP Element
- **Element type:** [img / background-image / text]
- **Resource URL:** [url or n/a for text]
- **Discovered by preload scanner:** [yes / no — no = CSS background-image, or script-injected]
- **Current waterfall start time (lab):** [ms from navigation start]

## Preloads

| Resource | as= | crossorigin | Rationale |
|----------|-----|-------------|-----------|
| /fonts/inter-var.woff2 | font | yes | Critical font, late-discovered behind CSS |
| [LCP image URL] | image | [yes if cross-origin] | LCP image referenced in CSS, not in HTML |

## fetchpriority nudges

| Element | Attribute | Value | Rationale |
|---------|-----------|-------|-----------|
| <img id="hero"> | fetchpriority | high | LCP candidate, visible immediately, nudge above competing requests |
| <img class="carousel-slide"> | fetchpriority | low | Below fold, carousel; should not compete with on-screen content |

## Preconnects

| Origin | Hint type | Rationale |
|--------|-----------|-----------|
| https://fonts.gstatic.com | preconnect | Font file origin, critical path |
| https://www.google-analytics.com | preconnect | Analytics, fires early on every page |
| https://cdn.example-ads.com | dns-prefetch | Ads CDN, uncertain timing, DNS-only warm-up |

## Existing preloads to remove

| Resource | Reason to remove |
|----------|-----------------|
| /js/lazy-route-about.chunk.js | Not needed on this page; bundler auto-generated; wasting bandwidth |

## Intent-driven prefetch

- **Target page:** [e.g., /product-detail]
- **Target resource:** [e.g., /js/product-detail.chunk.js]
- **Trigger:** [hover on product card link / viewport-intersection of "View Product" CTA / static prefetch on cart page because 80% of cart sessions navigate to checkout]
- **Confidence basis:** [analytics funnel showing X% of sessions from this page navigate to target]

## Lazy-loading audit

- **Hero image loading attribute:** eager (no attribute) — intentional, LCP element
- **Images below first viewport:** loading="lazy" on all [N] images from [selector] downward
- **Any loading="lazy" on above-fold images that should be removed:** [list or "none"]
```

---

## Pitfalls

**Pitfall 1: Preloading without a matching `as` attribute (or the wrong one)**
The tell: you add a preload for your LCP image but in the Network waterfall you see the image fetched twice — once labeled "preload" and once labeled "img." The browser issued two fetches because the `as` type did not match the resource's actual use and it could not deduplicate them.
Fix: always include `as="image"` for images, `as="font"` for fonts, `as="style"` for stylesheets, `as="script"` for scripts. Double-check by looking at the Network panel's "Initiator" column — a deduplicated preload shows the image fetch inheriting from the preload entry, not spawning a new one.

**Pitfall 2: Omitting `crossorigin` on a font preload**
The tell: you add `<link rel="preload" as="font" href="/fonts/inter-var.woff2">` and in the Network panel you still see two requests for that font file.
Fix: fonts are always fetched in CORS anonymous mode. The preload must declare `crossorigin` (equivalent to `crossorigin="anonymous"`) even for a self-hosted font on your own origin. Without it, the preload and the eventual `@font-face` fetch use different cache keys and the browser fetches twice. Add `type="font/woff2"` while you are there; it lets the browser skip downloading the hint if the format is not supported.

**Pitfall 3: Preconnecting to too many origins**
The tell: you look at your `<head>` and see `<link rel="preconnect">` for eight or ten origins. Your LCP has not improved or has worsened.
Fix: cap preconnect at two to three high-confidence origins. Each preconnect allocates real OS resources (sockets, TLS state). Beyond a small number the overhead exceeds the benefit. Demote uncertain origins to `dns-prefetch`. Revisit whether you actually need all those third-party origins on the critical path.

**Pitfall 4: Prefetching the whole application on first load**
The tell: your Network waterfall shows a wave of low-priority fetches starting after the page loads — ten or twenty route chunks downloading in the background on every page, regardless of where the user is in the app.
Fix: prefetch based on evidence. Use session analytics to identify the one or two most likely next navigations from each page and prefetch only those targets. "Prefetch everything" uses real bandwidth on metered connections, pollutes caches, and provides negligible user benefit for low-probability routes.

**Pitfall 5: Applying `fetchpriority="high"` to too many elements**
The tell: you mark six images on the page with `fetchpriority="high"` thinking it will make them all fast. LCP does not improve; if anything the waterfall looks more congested.
Fix: `fetchpriority="high"` is meaningful only relative to competing resources. When many resources are "high," none are actually elevated. Restrict `fetchpriority="high"` to the single LCP image (or at most two images if there is a clear above-the-fold pair). Use `fetchpriority="low"` generously on decorative and below-fold images to help the one that matters win.

**Pitfall 6: Adding `loading="lazy"` to the hero image**
The tell: after applying `loading="lazy"` to all page images (often via a global component property or a blanket rule), LCP degrades significantly. The Network waterfall shows the hero image fetch starting only after a scroll event or a delayed intersection, rather than immediately.
Fix: never apply `loading="lazy"` to the LCP element or any above-the-fold image. The browser's default behavior — no `loading` attribute — is already correct: it fetches immediately. Only add `loading="lazy"` to images that are genuinely below the fold and unlikely to be reached instantly. If you use a component library that adds `loading="lazy"` by default, override it explicitly for the first image on each page template.

---

## Terms used

- **Resource hint** — a `<link>` directive (`preload`, `prefetch`, `preconnect`, `dns-prefetch`, `modulepreload`) that tells the browser to fetch or warm a connection ahead of normal discovery.
- **preload** — a resource hint to fetch a critical resource now, before the parser naturally discovers it; requires a correct `as` type and `crossorigin` mode or the fetch is wasted or duplicated.
- **prefetch** — a low-priority resource hint to fetch a resource for a likely next navigation, consuming idle bandwidth so the next page feels instant.
- **preconnect** — a resource hint that warms DNS, TCP, and TLS to a third-party origin before the real request arrives, hiding the connection handshake cost.
- **dns-prefetch** — a cheaper resource hint that resolves only DNS for an origin ahead of time; less costly than preconnect, appropriate for origins you are less certain about.
- **modulepreload** — a resource hint that early-fetches an ES module and its full static dependency graph, enabling immediate execution without serial round trips.
- **fetchpriority** — the Fetch Priority API attribute (`high`, `low`, `auto`) that nudges a resource's rank in the browser's fetch queue; applies to `<img>`, `<link>`, `<script>`, and `fetch()`.
- **Browser priority model** — the heuristics by which the browser ranks resource fetches given finite bandwidth and connection slots; document and CSS are high, images medium-low, async scripts low.
- **Over-preloading** — the failure mode where preloading too many resources demotes the one that actually mattered, because priority and bandwidth are zero-sum.
- **Speculative loading** — fetching resources ahead of expressed user need, triggered by intent signals such as link hover, viewport proximity, or a route predictor.
- **Largest Contentful Paint (LCP)** — the loading vital: time until the largest image or text block in the viewport finishes rendering; the primary metric this lesson's optimizations target.
- **Preload scanner** — the browser's lookahead mechanism that reads raw HTML bytes ahead of the main parser to start fetching linked resources early; CSS background-images and dynamically inserted resources are invisible to it.
- **loading=lazy** — an attribute that defers an image fetch until it nears the viewport; correct for below-fold images, harmful on the LCP element.
- **Network waterfall** — a stacked chart of one bar per request, offset by start time and width representing duration; the primary tool for reading the shape of a page load.
- **Critical rendering path** — the minimal set of resources that must arrive and be processed before first meaningful paint; the target of preload and preconnect optimizations.
- **Flash of invisible text (FOIT)** — a font-loading harm where text stays blank until the web font arrives.
- **Flash of unstyled text (FOUT)** — a font-loading harm where fallback text shows and then swaps to the web font, causing a visible shift.
- **font-display** — a CSS descriptor controlling the trade-off between blank text and swapping text during font load.

---

## Going deeper

**Read:**
- The web.dev articles on Fetch Priority and the resource hint family cover implementation details and browser support nuances. Check them against the current spec, as support tables shift.
- The Chrome developers blog posts on the Speculation Rules API describe the direction for declarative speculative loading; read the current browser compatibility before using in production.
- Addy Osmani's writing on preload best practices (available on web.dev) provides concrete case studies showing measured before/after LCP changes from targeted preloads.

**Practice:**
- Take one page from a project you own or a publicly auditable site. Run a Lighthouse audit. Identify the LCP element and its waterfall start time. Add one targeted preload or `fetchpriority="high"` and re-run. Quantify the change.
- Use the Network panel's Priority column (right-click the column headers to enable it) to read the browser's default priority assignments for every resource on a page. Compare what you expected to what the browser chose.
- Audit the auto-generated `<link rel="preload">` tags your bundler emits. Remove any that are not for resources the current page's critical path needs. Measure before and after.

**Bridge to Rung 7:**
This lesson has focused entirely on the load phase: getting the right bytes to the browser in the right order so the page appears as fast as possible. With the loading strategy tuned, the next frontier is what happens after load — what the page does in response to user interaction.

Rung 7 covers the **runtime performance** of an already-loaded page: why the browser's single main thread becomes the bottleneck, how long tasks block input, how INP decomposes into input delay, processing time, and presentation delay, and how to read a flame chart to find the specific function responsible for a frozen UI. The concepts shift from network and fetch order to JavaScript execution and scheduler behavior, but the discipline is the same: identify the constraint, measure precisely, intervene surgically.
