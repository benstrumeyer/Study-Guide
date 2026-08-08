# Rung 3 — Render-Blocking and the Critical Path

> **The browser has one rule it will not break**: it will not show you a page that looks broken, so it waits for every ingredient the recipe demands before it plates a single dish.

**Tier:** Novice  ·  **Lesson handle:** A written critical-path plan for a real page that lists every render-blocking resource, prescribes inline/defer/async per resource with corrected script attributes, and flattens one request chain — each change paired with its expected effect on first paint.

---

## Intuition

Picture a restaurant kitchen on a Friday night. Every table has ordered, and the cooks are running. But one cook — the one responsible for the signature dish — refuses to plate anything until every ingredient listed on the critical recipe card is physically on the counter in front of them. Not in the walk-in. Not on the way from the supplier. On the counter. Only then do they pick up the plate and start.

The browser's rendering engine is that cook, and the critical recipe card is your page's CSS. The browser knows, from bitter experience, what happens when it plates a dish before the styling ingredients arrive: the user sees a flash of raw, unstyled content — text exploding to full size before snapping into a layout, colors missing, columns collapsing. It looks like a bug. Users notice. So the browser made a decision: it will not paint its first frame until every stylesheet that might apply to the current page has been downloaded, parsed, and merged into the CSSOM.

That wait is the render-blocking cost. While the kitchen stalls, the dining room is dark. The user stares at white.

Now add a second constraint. One of the sous chefs — the JavaScript parser — is working through the recipe card (your HTML) step by step, building the DOM as they go. When they hit a line that says "run this script right now" (a synchronous `<script>` tag with no attribute), they stop what they're doing, wait for the script to arrive, run it completely, then resume. Why? Because the script might rewrite the recipe mid-read via `document.write`. The parser cannot know in advance whether it will, so it must assume the worst.

The combination of these two behaviors — CSS holding up the first paint, sync scripts halting the parser — is what performance engineers mean when they talk about the **critical rendering path**. This lesson teaches you to see it, measure it, and systematically cut it down.

---

## What's actually happening

### The browser's two blocking commitments

When the browser receives your HTML and begins building the page, it makes two commitments that drive almost all render-blocking behavior:

**Commitment one — no paint without styles.** The browser builds the DOM (from HTML) and the CSSOM (from CSS) in parallel when it can. The render tree — the combined structure that drives layout — cannot exist without both. A missing CSSOM means a missing render tree means no layout, no paint. So every stylesheet the browser discovers in the `<head>` that has no `media` attribute (or a `media` attribute matching the current device) is treated as render-blocking. The page goes dark until that stylesheet finishes loading.

This is not a bug or a conservative browser quirk. It is the correct trade-off: a momentary blank page is better than a flash of unstyled chaos that then re-renders. The cost is that every kilobyte of CSS added to the critical path is a direct tax on first paint. A stylesheet fetched from a third-party origin with a slow handshake can easily add hundreds of milliseconds to the blank-page period.

One important escape hatch: the `media` attribute on a `<link>` tag lets you mark CSS as conditionally blocking. `<link rel="stylesheet" href="print.css" media="print">` is not render-blocking for screen users, because the browser knows it only applies during printing. Similarly, `<link rel="stylesheet" href="wide.css" media="(min-width: 900px)">` is not render-blocking on a 375px mobile screen. The browser still downloads these stylesheets — it just does not hold up rendering for them when it can determine they don't apply right now. This is a real and underused optimization for large CSS split by breakpoint.

**Commitment two — no parsing past a sync script.** When the HTML parser encounters a `<script>` tag without an `async` or `defer` attribute, it stops. Completely. It will not process another byte of HTML until the script has been fetched over the network and executed to completion. The reason is `document.write`: a synchronous script is allowed to insert new HTML into the stream mid-parse. That means the parser cannot know what the DOM looks like after the script runs without actually running it.

Crucially, a sync script placed in the `<head>` also has a CSS interaction: it must wait for all preceding stylesheets to finish loading before it can run. Why? Because the script might query computed styles (`getComputedStyle`, offsetWidth, etc.), and the CSSOM must be complete for those to be accurate. So the block is additive: a stylesheet in the head delays the CSSOM, the CSSOM delays the sync script, the sync script delays the parser, the parser delay delays the DOM, and the DOM delay delays the render tree.

A single `<script src="app.js">` in the head can thus serialize: CSS download → CSS parse → script download → script execution → HTML parse resumes → DOM complete → render tree → layout → paint. Each arrow is a dependency that cannot be overlapped.

```mermaid
flowchart TD
    A[CSS download] --> B["CSS parse<br/>(CSSOM built)"]
    B --> C[Sync script download]
    C --> D[Script execution]
    D --> E[HTML parse resumes]
    E --> F[DOM complete]
    F --> G[Render tree]
    G --> H[Layout]
    H --> I[Paint]
```
*Nothing overlaps: each step waits for the one before it to fully finish.*

### The preload scanner — and its blind spot

Browsers are not naive about this. The spec includes a **preload scanner**: a lightweight second pass that races ahead of the main parser, looking for `src` and `href` attributes on `<link>`, `<script>`, and `<img>` tags, and kicks off their network fetches before the main parser arrives at those lines. This is why even a page full of sync scripts often loads faster than a naive analysis would predict: the network fetches of those scripts overlap with the execution of earlier ones.

But the preload scanner has one significant blind spot: resources injected by JavaScript. If your script does `const s = document.createElement('script'); s.src = '/analytics.js'; document.head.appendChild(s);`, that URL is invisible to the preload scanner. It will not be fetched until the script that creates the element actually runs. This matters especially for the LCP image: if your framework renders the image via a JavaScript template rather than a plain `<img>` tag in the initial HTML, the preload scanner will not discover it, and the LCP element will start loading later than it should. The fix is either to put the `<img>` in the server-rendered HTML, or to add a `<link rel="preload" as="image">` tag in the `<head>` where the preload scanner can see it.

### async vs defer — the two release valves

The solution to parser-blocking scripts is to tell the browser you don't need it to stop. Two attributes do this:

**`defer`** says: download this script in parallel with HTML parsing, but do not execute it until parsing is fully complete. Multiple deferred scripts execute in source order, after the DOM is ready but before the `DOMContentLoaded` event fires. This is the right choice for almost every application script: your bundle, your framework, your router. They need the DOM to be ready before they run, and they depend on each other executing in order.

**`async`** says: download this script in parallel, and execute it the moment it arrives — regardless of where parsing is, regardless of what other scripts have or haven't loaded. Async scripts do not preserve order. If `async-a.js` arrives before `async-b.js`, it runs first even if it appeared second in the HTML. This makes async correct only for scripts that are truly independent: analytics tags, A/B testing pixels, third-party chat widgets — things that do not depend on your application code or on each other.

```mermaid
sequenceDiagram
    participant Parser as HTML Parser
    participant A as async script
    participant D as defer script
    Parser->>A: start fetch (parallel)
    Parser->>D: start fetch (parallel)
    Note over Parser: parsing continues normally
    A-->>Parser: arrives first, executes immediately
    Note over Parser: parsing pauses briefly for async exec
    Note over Parser: parsing continues, then finishes
    D-->>Parser: arrives, waits for parse to finish
    Parser->>D: execute now, in source order
    Note over Parser: DOMContentLoaded fires
```
*Async runs the instant it arrives, out of order; defer waits its turn, in order.*

The mental model:

| Attribute | Network fetch | Execution timing | Order preserved | Good for |
|-----------|--------------|------------------|-----------------|----------|
| (none) | Blocks parser | Immediately, inline | Yes (serial) | Almost nothing |
| `defer` | Parallel | After parse, before DOMContentLoaded | Yes | App scripts, frameworks |
| `async` | Parallel | On arrival | No | Independent third-party tags |

A common mistake is using `async` on your main application bundle because "it sounds faster." If your app has multiple script tags that depend on each other, async will introduce intermittent race-condition failures as load order varies by network conditions. Use `defer`.

### The critical rendering path defined

The **critical rendering path** is the minimal chain of resources that must arrive and be processed before the browser can paint a meaningful first frame. It is not every resource on the page — images below the fold, lazy-loaded bundles, deferred scripts — none of those are on the critical path. The critical path is the small, mandatory set that the render tree depends on before it can produce a single pixel.

In a typical page it consists of: the HTML document itself (because the DOM comes from it), plus every render-blocking stylesheet (because the CSSOM comes from them), plus every sync script in the head (because they halt parsing). Each of these is a **link** in a chain. The total time to first paint is roughly the time to the slowest link in this chain plus any cascading serialization.

Shortening the critical rendering path means two things: reducing the number of blocking resources, and reducing the size of the resources that remain blocking.

### Shortening move one — inline critical CSS

Round trips are expensive. Even on a fast connection, a network fetch costs latency for DNS lookup, TCP connection, TLS handshake, and request/response. For a small stylesheet — say, the 5–15 KB of CSS needed to style only what's visible in the initial viewport — that round trip can cost more than the CSS itself weighs.

The fix is to inline critical CSS directly into the `<style>` tag in the document's `<head>`. The browser parses it immediately as part of the HTML response, no additional round trip. The CSSOM for the initial view is ready before the render tree even needs to consult it. First paint happens sooner.

The tradeoff is real: inlined CSS cannot be cached separately. Each page load ships those bytes again in the HTML response. This is acceptable when the inlined portion is small (a few kilobytes) and the gain from eliminating the blocking round trip is large. It becomes a bad deal when you inline too much — say, the entire stylesheet — because now you've bloated the HTML, potentially pushed it past the initial TCP congestion window, and eliminated caching benefits for a large asset.

The practical pattern: use a tool to extract only the above-the-fold critical CSS, inline it, and then load the full stylesheet non-blockingly:

```html
<head>
  <!-- Critical CSS inlined — renders the initial viewport immediately -->
  <style>
    /* ... small slice of above-the-fold styles ... */
  </style>

  <!-- Full stylesheet loaded non-blockingly after first paint -->
  <link rel="preload" href="/styles/main.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="/styles/main.css"></noscript>
</head>
```

The `preload`-then-swap pattern fetches the full CSS at high priority (so it's ready soon) but does not block rendering on it. The `noscript` fallback ensures non-JS environments still get the stylesheet as a normal render-blocking link.

### Shortening move two — defer or async everything else

Once you've handled the critical CSS, turn to scripts. Audit every `<script>` tag:

- Does this script need to run before the DOM is ready? Almost never.
- Does this script depend on other scripts? If yes, `defer`. If no, `async`.
- Is this script in the `<head>` with no attribute? That is a parser blocker. It should move to before `</body>` at minimum, but `defer` in the head is better because the preload scanner can discover and start fetching it early.

Moving all scripts to `defer` or `async` eliminates parser-blocking and typically shifts their execution to after the initial paint, which is where they belong. The user sees the page, and then the JavaScript activates it.

### Shortening move three — flatten request chains

A **request chain** is a serial dependency where each request can only start after the previous one has completed. CSS `@import` is the classic example:

```css
/* main.css */
@import url('/fonts/typography.css');
@import url('/components/buttons.css');
```

The browser cannot know about `typography.css` or `buttons.css` until it has fetched and parsed `main.css`. They are hidden behind it. The preload scanner cannot discover them because they are not in the HTML. The load sequence becomes serial: fetch `main.css` → parse it → discover and fetch `typography.css` → fetch `buttons.css` (possibly in parallel with typography if the browser is clever, but still a round trip behind). Each `@import` is an extra round trip added to the critical path before the CSSOM can be completed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET main.css
    S-->>B: main.css, contains @import rules
    B->>S: GET typography.css
    S-->>B: typography.css
    B->>S: GET buttons.css
    S-->>B: buttons.css
    Note over B: CSSOM complete only after 3 serial round trips
```
*Each `@import` is invisible to the preload scanner until the file ahead of it has already returned.*

The fix: flatten. Merge the CSS files at build time, or use `<link>` tags in the HTML for each stylesheet so the browser can discover and fetch them in parallel from the first HTML parse. The preload scanner sees all of them at once.

The same pattern appears in JavaScript: a script that fetches a configuration JSON, parses it, then dynamically loads the real application script. Or a module that imports a module that imports a module, creating a three-deep waterfall that the preload scanner cannot see into. Each link in that chain is a round trip the browser cannot overlap with anything.

Chain-flattening moves: use build tools to merge CSS rather than `@import` chains; avoid deep dynamic dependency fetches on the critical path; use `<link rel="modulepreload">` to tell the preload scanner about modules that would otherwise be invisible until execution.

### How to read this on a waterfall

A network waterfall is the tool for seeing the critical path. Look for:

1. **Stylesheets in the head** — are they thin or fat? Do they start early? Do they finish before the first paint marker?
2. **Scripts without async/defer** — they appear as bars that block the HTML parse bar from advancing. The HTML bar pauses, the script bar runs, the HTML bar resumes.
3. **Chains** — one resource bar ends, another begins. That staircase shape means serial dependency. Any staircase on the critical path is a flattening opportunity.
4. **Resources discovered late** — bars that start long after the HTML finished, despite being important. These are often injected by JS, invisible to the preload scanner.

The first-paint marker (usually shown as a vertical line) tells you where on the waterfall rendering was unblocked. Everything to the left of it that is on the critical path is what you're optimizing.

---

## The workflow (copy this)

Use this workflow whenever you're auditing a page's critical path.

**Step 1 — Load the page in DevTools with the Network tab open.**
Set throttling to match your target audience (Slow 3G for a mobile-first product, Fast 3G or cable for a desktop-first one). Load the page. Look for the DOMContentLoaded (blue line) and first-paint events.

**Step 2 — Identify every render-blocking stylesheet.**
In the waterfall, sort by start time. Find every `<link rel="stylesheet">` that started before the first-paint line. These are your blocking stylesheets. Note their sizes and load times.

**Step 3 — Identify every parser-blocking script.**
Look for `<script>` bars in the head that appear to serialize: the HTML parse bar pauses while they load and execute. Or inspect the HTML source for any `<script>` tag in the `<head>` without `async` or `defer`.

**Step 4 — Classify each blocking resource as critical or non-critical.**
Critical: the style or behavior is needed for the initial above-the-fold view. Non-critical: it affects below-the-fold content, analytics, third-party widgets, or routes the user hasn't navigated to yet.

**Step 5 — Assign a treatment per resource.**
- Critical CSS, small: inline it.
- Critical CSS, large: split out a small critical slice to inline, load the rest non-blockingly.
- Non-critical CSS: defer with the preload-then-swap pattern or a media query trick.
- App scripts: add `defer`.
- Independent third-party tags: add `async`.
- Sync scripts that must remain: move them before `</body>` at minimum.

**Step 6 — Find one request chain.**
Look for staircases in the waterfall on the critical path. Identify the first-link resource. Inspect it for `@import` rules or dynamic fetch dependencies. Plan to merge or replace with parallel `<link>` tags.

**Step 7 — Document your plan in the artifact format below, one row per resource.**
Pair each change with its expected effect on first paint: round trip saved, parse unblocked, chain step removed.

**Step 8 — Implement one change at a time and re-run the waterfall.**
Confirm each change moved the first-paint marker leftward before moving to the next. Compound improvements can interact unexpectedly, and isolating them keeps the audit honest.

---

## Produce the artifact

Copy this template and fill it out for your page. It is your critical-path plan.

```
CRITICAL-PATH PLAN
Page: [URL or route name]
Date: [today]
Tool: [DevTools waterfall / Lighthouse / WebPageTest]
Throttle: [e.g. Fast 3G, mobile CPU 4x slowdown]

--------------------------------------------------------------------
SECTION 1 — Blocking stylesheet audit
--------------------------------------------------------------------
| # | File / URL           | Size  | From origin | Critical? | Treatment                          | Expected effect            |
|---|----------------------|-------|-------------|-----------|-------------------------------------|----------------------------|
| 1 | /styles/main.css     | 48 KB | own         | Partial   | Inline 6 KB critical slice; preload rest non-blocking | Removes 1 blocking round trip, saves ~180 ms |
| 2 | https://fonts.googleapis.com/... | 4 KB | third-party | No | media="print" + onload swap OR move to self-hosted font-face | Removes 1 blocking third-party connection |
| 3 | /styles/dashboard.css | 22 KB | own        | No        | Move to route-level lazy import     | Not on critical path after split |

--------------------------------------------------------------------
SECTION 2 — Parser-blocking script audit
--------------------------------------------------------------------
| # | File / URL           | Size  | Attribute   | Depends on other scripts? | Treatment  | Expected effect           |
|---|----------------------|-------|-------------|---------------------------|------------|---------------------------|
| 1 | /js/vendor.js        | 180 KB| (none)      | Yes — app.js follows      | Add defer  | Unblocks parser, executes after parse in order |
| 2 | /js/app.js           | 95 KB | (none)      | Yes — needs vendor.js     | Add defer  | Preserves order with vendor.js |
| 3 | https://cdn.tag.io/pixel.js | 12 KB | (none) | No — independent         | Add async  | Independent tag, no order dependency |

--------------------------------------------------------------------
SECTION 3 — Request chain to flatten
--------------------------------------------------------------------
Chain identified: main.css @imports typography.css @imports icon-font.css
Serial round trips: 3
Fix: merge at build time into single main.css (or replace @imports with <link> tags in HTML)
Expected effect: 2 serial round trips removed from critical path; estimated saving ~240 ms on Fast 3G

--------------------------------------------------------------------
SECTION 4 — Resources hidden from preload scanner
--------------------------------------------------------------------
| # | Resource                  | Why hidden                        | Fix                                      |
|---|---------------------------|-----------------------------------|------------------------------------------|
| 1 | /images/hero.webp          | Rendered by JS template           | Add <link rel="preload" as="image"> in <head> |
| 2 | /fonts/brand-regular.woff2 | Loaded via @import inside CSS     | Add <link rel="preload" as="font" crossorigin> in HTML |

--------------------------------------------------------------------
SUMMARY OF EXPECTED FIRST PAINT IMPROVEMENT
--------------------------------------------------------------------
Current estimated first paint: [X ms at target throttle]
Changes: removed 2 blocking round trips, deferred 2 app scripts, flattened 1 CSS @import chain, preloaded LCP image
Expected first paint after changes: [Y ms — fill in after each isolated test]
```

---

## Pitfalls

**Pitfall 1: Deferring CSS the first view actually needs — the flash of unstyled content**
The tell: after applying the preload-then-swap pattern or loading CSS non-blockingly, users on slow connections see a flash of raw, unstyled HTML before the stylesheet arrives and the page snaps into its designed layout. This is a real FOUT for layout, not just fonts.
Fix: be precise about which CSS is truly non-critical. If a style affects any element visible on page load — headers, navigation, the hero section, body font size — it is critical. Only styles for below-the-fold content, print, or inactive states are safe to defer. Use the Coverage tool in DevTools to see which CSS rules are used on first load versus not.

**Pitfall 2: Giving async to ordered application scripts**
The tell: your application works in development and on fast connections but throws intermittent errors on slower connections — "X is not defined," "Cannot read property of undefined." The errors are not reproducible reliably. In the console, you see scripts appear to have executed in a different order than in the HTML.
Fix: `async` guarantees no order. If script B uses a function or variable defined by script A, and both are `async`, B might execute before A on a fast network response. Use `defer` for all scripts that have inter-dependencies. Reserve `async` only for genuinely standalone tags.

**Pitfall 3: Inlining too much CSS — bloated HTML, lost caching**
The tell: your HTML document is unusually large (well over 20–30 KB of CSS inlined), and you see in the Coverage tool that most of the inlined CSS is not used on the initial view. Repeat visitors experience no caching benefit on the CSS because it's fused into the uncached HTML.
Fix: critical CSS inlining pays off only for the slice genuinely needed above the fold — typically a few kilobytes. If the "critical" slice your tool generates is 40 KB, your above-the-fold styles are too broad. Either tighten the extraction or accept a small render-blocking stylesheet and optimize its size and delivery instead.

**Pitfall 4: Forgetting that the page does not need to wait for everything**
The tell: you've optimized but first paint is still late. Looking at the waterfall, you see resources that aren't strictly needed for first paint still sitting on the critical path because they were linked without the right attributes.
Fix: internalize the distinction. The browser does not wait for deferred scripts, async scripts, lazy-loaded images, prefetched resources, or media-query-excluded stylesheets. Anything not in that list that is linked in the head is potentially blocking. Question every `<link>` and `<script>` in the head: does first paint genuinely need this?

**Pitfall 5: Leaving a render-blocking font @import**
The tell: in your CSS, you have `@import url('https://fonts.googleapis.com/css2?family=...');` at the top of your main stylesheet. The waterfall shows the stylesheet loads, then triggers a third-party connection and another CSS fetch, adding a serial chain to the CSSOM build.
Fix: CSS `@import` for fonts is one of the most common accidental chain creators. Move the Google Fonts `<link>` into HTML so the preload scanner discovers it in parallel with your main stylesheet — or better, self-host the font files and use `<link rel="preload" as="font" crossorigin>` so the browser fetches the woff2 before it's even needed by the CSS.

**Pitfall 6: Fixing the blocking resource but creating a new chain via dynamic loading**
The tell: you removed a `<link>` stylesheet from the head and replaced it with JavaScript that dynamically injects it after a condition. The waterfall shows the script running, then the stylesheet fetch beginning — the chain is still there, just later.
Fix: dynamic injection hides resources from the preload scanner and often moves blocking cost rather than removing it. If the resource is needed before first paint, it must be in the HTML where the preload scanner can find it. If it is not needed before first paint, the preload-then-swap `<link rel="preload">` pattern is cleaner and scanner-visible.

---

## Terms used

- **Critical rendering path** — the minimal set of resources (HTML, render-blocking CSS, parser-blocking scripts) that must arrive and be processed before the browser can paint its first meaningful frame; shortening it is the primary load optimization.

- **Render-blocking resource** — a resource, chiefly CSS that applies to the current view, that the browser will not paint without. The CSSOM must be complete before the render tree can be formed.

- **Parser-blocking script** — a synchronous `<script>` with no `async` or `defer` attribute that halts HTML parsing while it downloads and executes, because the browser must allow it the chance to call `document.write`.

- **async** — a script attribute that downloads the script in parallel and executes it the instant it arrives, regardless of parse state or other scripts; suited to independent, orderless third-party tags.

- **defer** — a script attribute that downloads the script in parallel but delays execution until HTML parsing completes, preserving source order; the standard choice for application scripts.

- **Critical CSS** — the small slice of styles needed to render the initial above-the-fold view, typically inlined into the `<head>` to eliminate a blocking round trip.

- **Request chain** — a serial dependency where each network request can only start after the previous one has finished — CSS `@import`-ing CSS is the canonical example — serializing load time and lengthening the critical path.

- **Preload scanner** — a browser optimization that races ahead of the main HTML parser to discover `src`/`href` resource URLs and start fetches early; cannot see resources injected by JavaScript.

- **CSSOM (CSS Object Model)** — the parallel tree of computed styles the browser builds from stylesheets, combined with the DOM to form the render tree; must be complete before layout and paint can proceed.

- **DOM (Document Object Model)** — the tree of nodes the browser builds by parsing HTML; constructed incrementally as HTML streams in, but blocked at each synchronous script.

- **Render tree** — the combination of DOM and CSSOM containing only the nodes that will actually be displayed, used as input to layout.

- **Network waterfall** — a stacked chart with one bar per request, offset by start time and duration, used to see blocking, chains, and the relationship between resource fetches and paint events.

- **First Contentful Paint (FCP)** — the moment the first piece of content paints; an early signal of whether the critical path was short.

- **Largest Contentful Paint (LCP)** — the time until the largest image or text block in the viewport finishes rendering; directly harmed by a long critical path that delays the LCP element's fetch.

- **Flash of unstyled content (FOUT)** — visible raw, unstyled HTML appearing before CSS is applied; the user-facing harm the browser's render-blocking behavior is specifically designed to prevent for layout, though the term is most often used for fonts.

- **`media` attribute** — an attribute on `<link rel="stylesheet">` that marks a stylesheet as non-blocking when the media query does not match the current device or mode, allowing selective de-blocking of breakpoint-specific CSS.

- **preload** — a `<link rel="preload">` resource hint that fetches a critical resource now, ahead of parser discovery; visible to the preload scanner when placed in the HTML `<head>`.

- **Coverage tool** — the DevTools panel that quantifies unused CSS and JavaScript, used to distinguish truly critical styles from over-broad inlined CSS.

---

## Going deeper

**Read:**
- The "Render-Blocking Resources" opportunity in any Lighthouse report explains exactly which stylesheets and scripts it flagged and why. Read the specific URLs it lists, not just the summary.
- The Chrome DevTools Performance panel's "Network" lane, combined with the CPU flame chart, shows both the blocking relationships and the execution cost after unblocking.
- The HTML specification's description of the parsing algorithm explains why `document.write` makes sync scripts parser-blocking — understanding the rule from first principles makes the exceptions (like `type="module"` scripts, which are deferred by default) make intuitive sense.

**Practice:**
- Take any page you work on. Open DevTools Network, throttle to Fast 3G, and identify the first three render-blocking resources by their position relative to the first-paint marker. Write down their URLs and sizes.
- Run the page through Lighthouse and compare its "Render-Blocking Resources" list against what you found manually. Note any discrepancies.
- Make one change — add `defer` to one parser-blocking script or move one `@import` into a `<link>` — and measure the before/after waterfall. This builds calibration between theory and actual numbers.

**Bridge to rung 4:**
With the critical path cleared — blocking CSS inlined or deferred, scripts deferred or async, chains flattened — the remaining question is: what are the heaviest bytes left on the path? For most real pages after a critical-path audit, the answer is images and fonts. The LCP image is usually the last thing blocking first meaningful paint. Fonts add their own blocking and swap behavior. Rung 4 takes on both: modern image formats and correct sizing with `srcset/sizes`, reserving space to prevent CLS, lazy-loading versus `fetchpriority`, and the full `font-display` and preload repertoire that trades off invisible text against layout shift.
