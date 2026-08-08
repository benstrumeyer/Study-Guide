# The Page Load Story

> **Every millisecond of load time has a cause**: the browser assembles a page in a strict sequence — request, receive, parse, style, layout, paint — and a network waterfall is the receipt that shows exactly where each millisecond went.

**Tier:** Beginner  ·  **Lesson handle:** An annotated network-waterfall screenshot of a real page labeling the HTML document, render-blocking CSS, each script, and the LCP image, with the TTFB-to-parse boundary marked.

---

## Intuition

Picture a flat-pack bookshelf arriving at your door in four boxes. Box one is the side panels — without them you cannot stand anything up. Box two is the shelves themselves. Box three is the back panel. Box four is the hardware bag. The instruction sheet (which arrived instantly as an email attachment) tells you exactly what to do in what order, but it cannot tell you when each box will ring your doorbell.

Now imagine a fifth rule: you are not allowed to start assembling anything until box one is in your hands. You can *read* the instruction sheet before any box arrives, and you can *open* boxes two through four the moment they show up — you just cannot begin the structural work until those side panels exist.

A web page loads almost exactly like this. The HTML document is the instruction sheet; it arrives first and the browser starts reading it immediately. The CSS is box one — the side panels — and the browser will not put a single pixel on screen until it has the styles that tell it what color, size, and position everything should be. JavaScript, images, and fonts are the other boxes: they arrive whenever they arrive, and depending on how they are declared in the HTML, they either interrupt assembly or get slotted in as the work progresses.

This lesson traces that entire sequence — from the moment you press Enter in the address bar to the first painted pixels — and then shows you how a network waterfall is the literal receipt of every step in that delivery chain.

---

## What's actually happening

### The journey starts before any HTML arrives: TTFB

The very first thing the browser does is not parse HTML. It sends an HTTP request to a server and waits. That wait is measured as **Time to First Byte (TTFB)** — the gap between the browser sending the request and the first byte of the response body arriving.

Inside that gap, several things happen that are entirely outside the browser's control:

1. **DNS resolution** — translating the domain name to an IP address. If this origin has never been visited, the operating system issues a query up the DNS chain. A warm DNS cache makes this near-zero. A cold query can add tens or hundreds of milliseconds.
2. **TCP handshake** — the browser and server exchange SYN/SYN-ACK/ACK packets to establish a connection. Each round trip takes at least one network round-trip time (RTT).
3. **TLS handshake** — for HTTPS (which is everything modern), the browser and server negotiate encryption, typically adding another one or two round trips.
4. **Server processing time** — the server receives the request, does whatever it needs to do (database queries, template rendering, cache lookups), and sends back a response.

All four of these contribute to TTFB. When you see a long flat gap at the very beginning of a waterfall before *anything* loads, the culprit is almost always TTFB — and the cause is almost always the server or the network, not anything in your frontend code. This is an important distinction: a slow TTFB is a backend or infrastructure problem, not a JavaScript or CSS problem. No amount of bundle optimization fixes a server that takes 800ms to respond.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: DNS lookup, resolve domain to IP
    S-->>B: IP address
    B->>S: TCP SYN
    S-->>B: SYN-ACK
    B->>S: ACK, connection established
    B->>S: TLS ClientHello
    S-->>B: TLS handshake complete
    B->>S: HTTP request
    Note over S: Server processing, DB, templates, cache
    S-->>B: First byte of response
    Note over B,S: TTFB is this entire gap
```
*Everything inside the TTFB gap is DNS, TCP, TLS, and server think time, none of it frontend code.*

Once the first byte arrives, the browser is off and running. Everything downstream starts from this moment.

### HTML is a stream, not a file

A common mental model mistake is to think of HTML the way you think of a downloaded file — something that arrives completely and then gets processed. The reality is the opposite. HTML is a stream. The browser's HTML parser begins working the moment the first bytes arrive and continues as more bytes trickle in. It does not wait for the document to finish downloading.

This is called **streaming**, and it matters for two reasons. First, content at the top of the page can begin parsing and displaying before the bottom of the page has even left the server. Second, the browser can discover resources early — `<link>` tags, `<script>` tags, `<img>` tags — and start fetching them while the rest of the HTML is still arriving.

The parser works top to bottom through the byte stream, building the **DOM** — the Document Object Model — as it goes. Each HTML element becomes a node in a tree. A `<header>` becomes a parent node; the `<nav>` inside it becomes a child node; the `<a>` links inside that become leaf nodes. This tree is what JavaScript sees when it calls `document.querySelector()`.

### The preload scanner: the browser's eager assistant

The browser has a trick for finding resources before the parser even reaches them: the **preload scanner**. This is a secondary, lightweight parser that races ahead of the main HTML parser looking for resource references — `<link rel="stylesheet">`, `<script src="...">`, `<img>`, `<link rel="preload">` — and kicks off the fetches for those resources before the main parser catches up.

The preload scanner is why images near the bottom of a long HTML document often start downloading before the main parser reaches them. It is also why resources injected by JavaScript — via `document.createElement('script')` or similar — are *not* discovered early: the preload scanner reads raw HTML bytes, not the results of script execution. This is an important asymmetism: resources that live in the HTML are visible to the preload scanner; resources that are created dynamically by JavaScript are not.

### CSS builds a parallel tree: the CSSOM

While the HTML parser is constructing the DOM, any `<link rel="stylesheet">` tags it encounters trigger stylesheet downloads. Each stylesheet builds the **CSSOM** — the CSS Object Model — a separate tree of computed styles. The CSSOM is organized hierarchically like the DOM but contains style rules rather than content nodes.

Here is the critical constraint: **the browser cannot combine the DOM and CSSOM into a render tree until all stylesheets have been downloaded and parsed**. This is why CSS is called a render-blocking resource. The browser is essentially saying: "I refuse to show you *anything* until I know what everything is supposed to look like." This makes intuitive sense — you would rather see nothing for a moment than watch a page load naked (unstyled) and then suddenly re-render with styles.

The consequence is that if your stylesheets are slow to arrive — large files, slow servers, long redirect chains — the user stares at a blank page for exactly that long.

### The render tree: DOM meets CSSOM

Once the browser has both the DOM and the CSSOM (or at least enough of both to render a viewport's worth of content), it builds the **render tree** by combining them. The render tree is not a one-to-one copy of the DOM. It contains only the nodes that will actually be visible on screen.

Elements with `display: none` are omitted entirely. Elements with `visibility: hidden` are included (they take up space). Pseudo-elements like `::before` and `::after` are added, since they do render. The render tree is the data structure the browser will actually use to figure out where to put things.

```mermaid
flowchart TD
    A["HTML bytes arrive"] --> B["HTML parser builds DOM"]
    A --> C["Stylesheet link found"]
    C --> D["Stylesheet downloads"]
    D --> E["CSSOM built"]
    B --> F["DOM complete"]
    F --> G["Render tree"]
    E --> G
```
*The DOM and CSSOM build in parallel, but the render tree can't form until both branches finish.*

### Layout: geometry from structure

With the render tree in hand, the browser runs **layout** (sometimes called **reflow**). Layout is the process of computing the exact position and size of every element. The browser starts at the root and works its way down the render tree, calculating widths, heights, coordinates, and relationships between every box.

Layout is one of the more expensive stages because elements are not independent — the size of a parent element can depend on the sizes of its children, and a change in one element's width can ripple through everything around it. This interdependence is what makes layout expensive to repeat at runtime, which is a topic for later rungs.

### Paint: pixels on layers

After layout knows where everything goes, **paint** turns the render tree into pixels. The browser walks through each element and draws the visual parts — backgrounds, borders, text, images, shadows — onto one or more surfaces called layers. Paint is not a single pass over the whole page; the browser often splits content into layers (especially for elements that move or change independently) and paints each layer separately.

The final step is **composite**: the GPU assembles all the painted layers into the final image you see on screen. Transform and opacity changes can happen at this stage without requiring a repaint of the underlying pixels, which is why those properties are the preferred choices for animation.

At this point, the user sees something. The first time text or an image appears is **First Contentful Paint (FCP)**. The time when the largest image or text block in the viewport finishes rendering is **Largest Contentful Paint (LCP)** — one of the three Core Web Vitals.

### Where JavaScript fits into this sequence

Synchronous (plain `<script>`) tags are particularly disruptive. When the HTML parser encounters a synchronous script tag, it must stop parsing HTML entirely, wait for the script to download, execute the script completely, and only then continue parsing. This is because scripts can modify the DOM being built — they can call `document.write()`, add nodes, remove nodes — so the browser takes no chances and pauses.

A script that takes 400ms to download and 100ms to execute means the browser has added a 500ms gap in its HTML parsing right at that spot in the document. Any resources that would have been discovered in the HTML below that script are also delayed by that 500ms.

```mermaid
sequenceDiagram
    participant P as HTML Parser
    participant N as Sync Script
    P->>P: Parsing HTML top to bottom
    P->>N: Encounters synchronous script tag
    Note over P: Parsing halts completely
    N->>N: Download script, 400ms
    N->>N: Execute script, 100ms
    N-->>P: Script done
    Note over P: Parsing resumes, 500ms later
```
*The parser can't tell what a script will do to the DOM, so it stops and waits rather than guessing.*

The `async` and `defer` attributes exist to loosen this constraint. Both allow the script to download in parallel with HTML parsing. The difference is in when they execute: `async` scripts execute the moment they finish downloading, in whatever order they arrive; `defer` scripts execute only after the HTML is fully parsed, in the order they appear in the source. For most application code, `defer` is the right choice. For independent third-party analytics tags that do not depend on your DOM, `async` is fine.

### The sequence, summarized

The overall sequence looks like this:

1. Browser sends request
2. DNS, TCP, TLS handshakes (TTFB gap begins)
3. Server processes request, sends first byte (TTFB gap ends)
4. HTML bytes arrive and parsing begins immediately
5. Preload scanner races ahead, kicking off fetches for referenced resources
6. DOM builds incrementally as HTML streams in
7. Stylesheets download and build the CSSOM (render-blocking gap begins)
8. Synchronous scripts download and execute if encountered (parser-blocking gap)
9. DOM + CSSOM combine into the render tree
10. Layout computes geometry
11. Paint draws pixels
12. Composite assembles layers → first pixels on screen

Each step depends on the previous. A slow step at position 2 pushes everything after it out by exactly that amount. Nothing is parallelizable with the step that blocks it.

---

## Reading the waterfall

### The shape of every bar

A network waterfall is a chart with one horizontal bar per request. The left edge of a bar is when the request started; the right edge is when the response finished. The length is the total time. Bars are stacked vertically but offset horizontally, so you can see which requests ran in parallel and which ran sequentially.

Inside each bar, different segments are color-coded by phase. The typical breakdown is:

- **Queueing / stalled** — the request was ready but something delayed it starting (too many connections to this origin, or the browser deprioritized it)
- **DNS lookup** — time spent resolving the domain
- **Initial connection / TCP** — TCP handshake time
- **SSL** — TLS handshake time
- **Waiting (TTFB)** — the gap between the browser finishing sending the request and the first byte of response arriving; this is the server-think time
- **Content download** — the time to transfer the response body

For the very first request on a page (the HTML document), you will see all of these segments. For subsequent requests to the same origin, DNS, TCP, and SSL are often zero because the connection is already open (this is HTTP keep-alive and HTTP/2 multiplexing). For third-party origins, you will see those costs again because a new connection must be established.

### Reading the HTML document bar

The HTML document bar is almost always the first and tallest one (often at the top). Its TTFB segment tells you how fast your server is. Its content-download segment tells you how large your HTML is. For most pages the HTML should be small and fast; if the TTFB is long, that is a server problem.

The moment the HTML bar's content starts downloading is when parsing begins. You can think of everything else on the waterfall as being triggered by what the parser finds.

### Resource types and their waterfall signatures

**CSS files** appear early and typically have a long gap before the first paint-related event. They are render-blocking, so the paint marker on the waterfall will not appear until all CSS bars have finished. If you see two or three CSS bars staggered — one finishing and then the next starting — that is a request chain (perhaps a CSS file that imports another CSS file), and it serializes load time in a painful way.

**Synchronous scripts** show up in the middle of the waterfall and, on close inspection, reveal that no new HTML-parser-discovered resources start loading during their duration. The parser was frozen. This is visible as a quiet period on the waterfall — no new bars begin — while the script bar is still active.

**Async/deferred scripts** show up with bars that overlap with other requests. They do not create that quiet period.

**Images** typically appear later, after the HTML is mostly parsed. The LCP image is one specific image bar you want to identify — it is the one the browser finished loading latest among the candidate LCP elements. Its finish time directly determines the LCP metric.

**Fonts** are notorious for appearing very late on a waterfall, often after the CSS has been parsed, because fonts are only discovered when the browser processes a `@font-face` rule and determines that a font is actually needed to render text in view. This late discovery causes the Flash of Invisible Text (FOIT) or Flash of Unstyled Text (FOUT) that users experience as text popping in.

### Two signature shapes to recognize

**Shape one: the long flat gap at the start.** This is a slow TTFB. The first bar (the HTML document) has a very long yellow segment (the waiting/TTFB portion) before any download begins. Nothing else can start during this time because no HTML has arrived to discover resources from. The entire waterfall is shifted right by the TTFB duration. Fixing this requires server-side or network changes — caching, faster database queries, a CDN, edge rendering.

**Shape two: the staircase.** Instead of many bars running in parallel with overlapping start times, you see bars starting one after another, each beginning only after the previous one finishes. This is a request chain. Common causes: a CSS file that `@import`s another CSS file; a script that, on execution, creates another script tag and waits for it; a config endpoint that must resolve before the real data endpoint is called. Each stair step adds a full round trip of latency. The fix is to collapse the chain — inline the imported CSS, preload the late-discovered resource, or restructure the dependency so requests can run in parallel.

---

## The workflow (copy this)

Follow these steps on any real page you want to understand.

1. **Open DevTools.** In Chrome or Edge, press F12 or Cmd+Opt+I. Navigate to the Network tab.

2. **Hard-reload the page.** Press Cmd+Shift+R (Mac) or Ctrl+Shift+F5 (Windows). This bypasses the cache and gives you a cold-load waterfall — the worst-case first visit, which is what you want to measure.

3. **Wait for the load to complete.** Watch the status bar at the bottom of the Network tab until the spinning indicator stops and you see the load time.

4. **Sort by start time.** The default sort is usually already by start time (the order bars appear), but confirm the bars are ordered by when they began, not by size or name.

5. **Identify the HTML document bar.** It is almost always first. Click it. In the Timing tab of the detail pane, note the TTFB. If it is over 600ms, the server is slow. Under 200ms is healthy. Between 200ms and 600ms is a caution zone.

6. **Find where CSS bars appear.** Stylesheets are typically right after the HTML document. Note whether they appear immediately (the preload scanner found them in early HTML) or with a delay (they were discovered late). Note when each CSS bar ends — paint cannot happen before the last one finishes.

7. **Find script bars.** Look for JavaScript files. Are their bars overlapping with CSS and other resource bars (good — parallel download) or are there quiet periods where no other bars begin during their duration (bad — parser blocking)? Check whether scripts that appear after a quiet period suggest a synchronous `<script>` tag was encountered.

8. **Identify the LCP image.** The LCP candidate is usually the hero image, the above-the-fold product photo, or the largest text block. In the Network tab, filter by Img type and look for the image that corresponds to the LCP element. Note when its bar finishes — that is the ceiling on your LCP score.

9. **Look for the two signature shapes.** Is there a long flat gap at the very start (slow TTFB)? Are there bars that start only after previous bars finish (request chains / staircase)?

10. **Mark up a screenshot.** Take a screenshot of the waterfall. In any annotation tool (even the OS screenshot annotator), add labels: "HTML document," "render-blocking CSS," each script as "sync script" or "async/defer script," "LCP image," and a vertical line at the point where the HTML document's download begins (TTFB boundary). This is your artifact.

---

## Produce the artifact

Below is a template for the annotated waterfall. After you do steps 1–9 above, fill in the bracketed fields and use a real screenshot as the backing image.

```
ANNOTATED NETWORK WATERFALL — [Page URL]
Captured: [date/time], [network throttle setting], [CPU throttle setting]
Browser: [browser + version]

── TIMELINE ──────────────────────────────────────────────────────────────────
0ms                    500ms                   1000ms                  1500ms
|                       |                        |                       |

BAR 1: HTML document (/index.html)
  └─ DNS+TCP+TLS: [Xms]  TTFB: [Xms]  Download: [Xms]
  ↑ TTFB boundary marked here
  TTFB assessment: [ FAST < 200ms / CAUTION 200-600ms / SLOW > 600ms ]

BAR 2: [stylesheet name] — RENDER-BLOCKING CSS
  └─ starts at: [Xms]  ends at: [Xms]  size: [Xkb]
  NOTE: Paint is blocked until this bar finishes.

BAR 3: [stylesheet name if present] — RENDER-BLOCKING CSS (chain?)
  └─ starts after BAR 2 finished? [ YES = chain / NO = parallel ]

BAR 4: [script name] — [ SYNC (parser-blocking) / ASYNC / DEFER ]
  └─ starts at: [Xms]  ends at: [Xms]  size: [Xkb]
  NOTE if sync: HTML parsing paused during this entire bar.

BAR 5: [script name] — [ SYNC / ASYNC / DEFER ]
  └─ starts at: [Xms]  ends at: [Xms]

BAR N: [LCP image filename] — LCP IMAGE ← mark this clearly
  └─ starts at: [Xms]  ends at: [Xms]  size: [Xkb]
  LCP candidate: [ YES — this is the largest in-viewport element ]
  LCP ceiling: [Xms] — LCP cannot be better than this bar's end time

── SHAPE DIAGNOSIS ───────────────────────────────────────────────────────────
Slow TTFB (long flat gap before bar 1 downloads)? [ YES / NO ]
  If YES: server/network problem — not a frontend fix.

Staircase / request chain (bars starting sequentially)? [ YES / NO ]
  If YES: identify the chain: [describe which bars depend on each other]

── SUMMARY ───────────────────────────────────────────────────────────────────
Total resources: [N]
TTFB: [Xms]
Last render-blocking CSS finishes: [Xms]
LCP image finishes: [Xms]
Estimated LCP ceiling: [Xms]
```

A filled-in version of this template — with the screenshot attached and each label pointing to the actual bar — is the lesson artifact. You should be able to hand it to anyone and have them understand exactly what each resource is and why it matters.

---

## Pitfalls

**Pitfall 1: Confusing TTFB with total load time.**
The tell: someone says "the page is slow, TTFB is 800ms" and then proposes optimizing their JavaScript bundle.
Fix: TTFB is purely about server response speed. Until you fix TTFB, all frontend optimizations run on a shifted baseline. Treat TTFB and frontend load time as separate budgets with separate owners.

**Pitfall 2: Ignoring the connection setup segments inside a bar.**
The tell: you look at a third-party resource bar and say "it only took 100ms to download" without noticing the 300ms of DNS+TCP+TLS in front of it, making the real cost 400ms.
Fix: always click into a bar and look at the full timing breakdown, not just the bar's visible length. The visible length includes all segments. What matters is the breakdown — which part of that length is download (content) versus overhead (handshakes).

**Pitfall 3: Assuming HTML must fully download before parsing begins.**
The tell: estimating LCP or FCP by looking at when the HTML bar finishes, rather than when it starts.
Fix: remember that parsing begins with the first bytes. The preload scanner is already running partway through the HTML download. Resources discovered in the first few kilobytes of HTML start loading almost immediately, well before the HTML document finishes downloading.

**Pitfall 4: Reading bar length as a proxy for importance.**
The tell: focusing optimization effort on the longest bar, which turns out to be a large analytics script that loads async and has no effect on first paint.
Fix: what matters is whether a resource is on the critical path — whether any paint event is waiting for it to finish. A large async script that loads after LCP is irrelevant to load performance (though it may matter for runtime performance). A tiny 2kb synchronous script that blocks parsing is critical. Length and criticality are independent.

**Pitfall 5: Forgetting that cache state changes the entire shape.**
The tell: you run a waterfall once, see fast numbers, and declare victory — only to discover those fast numbers were from a warm browser cache on your developer machine.
Fix: always measure with a hard reload (Cmd+Shift+R or Ctrl+Shift+F5) for the true cold-load experience. Better yet, use DevTools' "Disable cache" checkbox in the Network tab while DevTools is open. Your users' first visits hit cold caches; that is the experience that matters for LCP.

**Pitfall 6: Treating the waterfall as a pass/fail rather than a story.**
The tell: glancing at the load time number and not reading the sequence of bars at all.
Fix: the value of a waterfall is its narrative. Which resources ran in parallel? Which ran sequentially? Where is the longest gap? What is the browser waiting for before it can paint? The total load time is a single number; the waterfall is the explanation of why that number is what it is.

---

## Terms used

- **Time to First Byte (TTFB):** The gap between the browser sending a request for the HTML document and receiving the first byte of the response. Includes DNS, TCP/TLS handshakes, and server processing time. A slow TTFB shifts the entire waterfall right.

- **DOM (Document Object Model):** The tree structure the browser builds by parsing HTML. Constructed incrementally as the HTML byte stream arrives — not after the file finishes downloading.

- **CSSOM (CSS Object Model):** The parallel tree of computed styles built from stylesheet downloads. The browser cannot build the render tree until the CSSOM is complete, making CSS render-blocking.

- **Render tree:** The combination of DOM and CSSOM that contains only the elements that will actually display on screen. Elements with `display: none` are excluded. Input to the layout stage.

- **Layout (reflow):** The pipeline stage that computes position and size for every element in the render tree. Expensive because element sizes are interdependent.

- **Paint:** The pipeline stage that rasterizes elements into pixels on layers. Properties like color, background, and box-shadow trigger paint.

- **Composite:** The final pipeline stage where painted layers are assembled, typically on the GPU. Transform and opacity changes can be handled here without re-painting.

- **Critical rendering path:** The sequence of steps (HTML parse, CSSOM, render tree, layout, paint) that must complete before the first pixels appear. Shortening it is the foundational load optimization.

- **Network waterfall:** A chart with one horizontal bar per request, offset by start time and proportional to duration. Reveals the shape of a page load — where time is spent, what runs in parallel, what chains sequentially.

- **Render-blocking resource:** A resource (primarily stylesheets) that the browser will not paint without. Any stylesheet that applies to the current document holds up first paint until it finishes loading and parsing.

- **Parser-blocking script:** A synchronous `<script>` tag that halts HTML parsing while the script downloads and executes. Creates a quiet period in the waterfall where no new resources are discovered.

- **Preload scanner:** A browser optimization that peeks ahead in the raw HTML byte stream to discover and begin fetching resources before the main parser reaches them. Invisible to dynamically injected resources.

- **First Contentful Paint (FCP):** When the first piece of content — any text or image — paints on screen. An early loading milestone, not itself a Core Web Vital.

- **Largest Contentful Paint (LCP):** When the largest image or text block in the viewport finishes rendering. One of the three Core Web Vitals. Directly bounded by when the LCP resource finishes loading.

- **Request chain:** A serial dependency where one request can only begin after another finishes. Visible as a staircase pattern in the waterfall. Multiplies latency by the number of steps in the chain.

- **async:** A `<script>` attribute that allows the script to download in parallel with HTML parsing and execute immediately when it arrives, in any order.

- **defer:** A `<script>` attribute that allows the script to download in parallel with HTML parsing but defers execution until parsing is complete, preserving source order.

- **DNS lookup:** Translating a hostname to an IP address. Has a meaningful cost on first connection to a new origin; can be warmed with a `dns-prefetch` or `preconnect` resource hint.

- **TLS handshake:** The cryptographic negotiation for an HTTPS connection. Adds one or two round trips on top of the TCP handshake for new connections to an origin.

---

## Going deeper

**Read:** If you open the Rendering panel in Chrome DevTools (the three-dot menu > More tools > Rendering), you can enable "Paint flashing" to see which parts of the page repaint as you interact. Watching this live gives you physical intuition for what "paint" means before you study it formally.

**Practice:** Take three different pages — a news article, an e-commerce product page, and a single-page application — and produce the annotated waterfall artifact for each. Notice how the shapes differ: news sites often have many parallel image bars; SPAs often have a minimal HTML bar followed by a large JS bar before anything meaningful appears; product pages often reveal fonts loading late.

**Practice:** In the waterfall for any page, try to find: (a) the TTFB boundary on the HTML bar, (b) the last render-blocking CSS bar, (c) any staircase shape. Just finding these three things on an unfamiliar page is the goal of this rung.

**Bridge to Rung 3:** The waterfall you just produced reveals *what* is render-blocking and *what* is parser-blocking. Rung 3 explains the *why* in full detail — why CSS is architecturally required to block rendering, why synchronous scripts are so dangerous, how `async` and `defer` change the execution model, and how to shorten the critical rendering path by inlining, deferring, and collapsing chains. The waterfall is your before-state; Rung 3 teaches you how to reshape it.
