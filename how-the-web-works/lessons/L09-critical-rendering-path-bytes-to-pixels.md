# Rung 9 — The Critical Rendering Path: From Bytes to Pixels

> **Everything before this rung got bytes to the browser**: now those bytes have to become something a human can see — and this pipeline is where most perceived slowness actually lives.

**Tier:** Expert  ·  **Lesson handle:** A symptom-to-stage diagnosis table — blank screen, late text, jank, layout shift — each mapped to the mechanism responsible and the one targeted fix.

---

## Intuition

Imagine you've just bought a piece of flat-pack furniture — one of those dense Swedish boxes with a hundred numbered parts. Assembling it has a very specific sequence of steps, and you cannot skip or reorder them.

First you open the bag of parts and lay them out in order: this is the **parts list read** — the browser parsing HTML into a tree of named nodes (the DOM). You haven't assembled anything yet; you've just understood what pieces exist.

Then you open the style booklet and read the finishing instructions — which panels get stained dark, which get painted white, which stay natural. This is the browser parsing CSS into its own separate tree (the CSSOM). The style booklet is critical: you absolutely refuse to start gluing panels together until you've read it all the way through, because staining a panel after it's already attached is a nightmare. That refusal is exactly what "render-blocking CSS" means.

Now you figure out where each piece goes in the room: does Panel 7 go left or right of the door? How tall does the bookcase need to be to fit under the ceiling? This is **layout** — computing the exact position and size of every element on the page. It's slow because everything affects everything else; move one shelf and the doors have to re-measure.

Next, you actually paint the surfaces: apply the stain, the lacquer, the primer. This is the **paint** step — filling in the pixels of each box on the page. Repainting is expensive but it only affects the visual appearance, not the structure.

Finally, you carry the finished panels into the room and stack them in the right order — heavy bookcase against the wall first, lighter shelves on top, glass doors last. This is **compositing**: the GPU takes finished painted layers and combines them into the final image you see. Crucially, if you want to slide a glass door open and closed without moving the bookcase behind it, you only have to move that one panel — you don't have to repaint anything. That is why animations using `transform` and `opacity` are so cheap: they happen entirely in the compositor, the bookcase never moves.

Understanding this pipeline — parts list, style booklet, geometry, paint, stack — is the entire lesson. Everything else is detail.

---

## What's actually happening

### Step 1: Parsing HTML into the DOM

The moment the first bytes of an HTML document arrive from the network, the browser's HTML parser begins. It does not wait for the entire document. This is intentional: an HTML file can be hundreds of kilobytes and the browser wants to show something as soon as possible.

The parser runs a **tokenizer** first — converting the raw character stream into a stream of tokens: open-tag tokens, attribute tokens, text tokens, close-tag tokens. Tokens are then consumed by the tree-builder, which constructs the **DOM** (Document Object Model) — a live, in-memory tree of nodes. `<html>` becomes the root, `<body>` a child, each `<div>`, `<p>`, `<img>` a further descendant.

The DOM is not just a static record; it is a live data structure. JavaScript can mutate it at any time, and the browser will re-run the affected downstream steps.

One critical nuance: the HTML parser is **incremental but sequential**. It processes the document from top to bottom in document order. Anything that interrupts or blocks the parser at line 10 prevents the parser from even reaching line 100 — which means the browser doesn't yet know that a critical image exists at line 100. This is why resource placement in the document matters so much.

### Step 2: Parsing CSS into the CSSOM

Every `<link rel="stylesheet">` and every `<style>` block causes the browser to build a parallel tree called the **CSSOM** (CSS Object Model). Like the DOM, it is a tree — but of style rules rather than elements. The browser cascades, inherits, and computes styles down this tree to produce a final set of computed values for every possible element.

Here is the property that makes CSS unique in the rendering pipeline: **CSS is render-blocking**. The browser will not paint any content until it has a complete CSSOM. The reason is correct: if the browser painted content before reading the CSS, you would see unstyled content flash on screen — called a Flash of Unstyled Content — and then the page would jump visually when styles were applied. So the browser deliberately waits.

The implication is severe. A large CSS file loaded from a slow origin, or a CSS file that triggers multiple redirects, can hold the entire visible page blank for seconds. This is not a bug; it is the designed behavior. The correct response is to minimize the amount of CSS that must be loaded before the first paint, either by inlining critical CSS directly into the `<head>` or by loading non-critical CSS asynchronously (via `media` attribute tricks or JavaScript-based loading).

### Step 3: Combining DOM + CSSOM into the Render Tree

Once both the DOM and CSSOM are available for a section of the page, the browser combines them into a third structure: the **render tree**. The render tree contains only the nodes that will actually be painted — it excludes `<head>`, `<script>`, and any element with `display: none`. Elements with `visibility: hidden` are still in the render tree (they occupy space) but are not painted.

Each node in the render tree carries its computed styles. At this point the browser knows *what* to display and *how* to style it — but not *where* on screen it goes. That is the next step.

### Step 4: Layout (also called Reflow)

Layout is the process of computing the exact position and dimensions of every node in the render tree. The browser walks the render tree and assigns each node a box — a rectangle defined by its x/y offset from the viewport origin, its width, and its height.

Layout is expensive because the web's box model is deeply recursive. A child's height can affect its parent's height, which can affect a sibling's position. Changing one element's width can ripple through hundreds of descendants. This is called **layout thrashing** when it is triggered repeatedly from JavaScript.

Layout is also the step that gives meaning to units like percentages and `em` values: they cannot be resolved until the browser knows the dimensions of the containing block. That resolution happens here.

When layout runs again after the initial paint — because JavaScript changed the DOM or styles — it is called **reflow**. Reflow is one of the most expensive operations in the browser, and minimizing it is a significant part of runtime performance optimization.

### Step 5: Paint

Paint is the process of converting each render-tree node's computed box and styles into actual pixels. The browser iterates over each element in paint order (roughly back to front, with stacking context rules governing the exact sequence) and fills in colors, borders, text glyphs, shadows, and backgrounds.

Paint is done in software by the browser's rasterizer, writing into pixel buffers. It is faster than layout for small changes, but a full repaint of a complex page is still expensive.

The key insight is that paint is a two-stage concept in modern browsers. First the browser issues **paint instructions** — a display list of drawing commands. Then it executes those commands into pixel buffers. The separation allows the browser to cache the pixel buffers for unchanged layers and only re-execute drawing commands for changed regions. This is the foundation of compositing.

### Step 6: Composite

Compositing is the final step. The browser takes the painted pixel buffers (called **layers**) and hands them to the **compositor**, which typically runs on the GPU. The compositor assembles all the layers into the final image shown on screen.

The key insight: if an element is on its own compositor layer, it can be transformed, moved, or faded independently without triggering paint or layout in any other layer. The GPU can perform these operations in hardware in under a millisecond. This is why `transform: translateX(100px)` is cheap while `left: 100px` is expensive — `left` triggers layout and paint; `transform` is handled entirely by the compositor.

The browser decides which elements get their own compositor layers. Elements that declare `will-change: transform` or `will-change: opacity`, or that already have 3D transforms applied, are promoted. Layer promotion has a cost — each layer consumes GPU memory — so over-promoting layers can hurt rather than help.

---

### The parser-blocking script: the biggest trap in the pipeline

By default, a `<script>` tag encountered during HTML parsing is **parser-blocking**. The parser stops completely. The browser fetches the script (if it is external), executes it synchronously, then resumes parsing. The pause can be seconds long on a slow connection.

Why is this the default? Because JavaScript can call `document.write()`, which injects content directly into the HTML stream. If the parser continued while JS executed, the inserted content would arrive out of order. So the browser plays it safe and halts.

There are two attributes that escape this trap:

**`async`**: The script is fetched in parallel with parsing. When the fetch completes, the parser pauses, the script executes, then parsing resumes. Scripts with `async` execute in arrival order, not document order — so two `async` scripts may execute in either order depending on which finishes downloading first. Use `async` for independently operating scripts (analytics, ads) where execution order does not matter.

**`defer`**: The script is fetched in parallel with parsing. Execution is deferred until the HTML has been fully parsed, and multiple `defer` scripts execute in document order before the `DOMContentLoaded` event. Use `defer` for application scripts that need the DOM to be complete but should not block parsing.

```html
<script src="/js/analytics.js" async></script>
<script src="/js/app.js" defer></script>
```

```mermaid
flowchart TD
    A["Parser reaches a script tag"] --> B{"async attribute?"}
    B -- Yes --> C["Fetch in parallel, execute as soon as it arrives"]
    B -- No --> D{"defer attribute?"}
    D -- Yes --> E["Fetch in parallel, execute after parsing completes, in order"]
    D -- No --> F["Parser stops, fetches and executes synchronously, then resumes"]
```
*Only `async` and `defer` let the parser keep moving while the script downloads; the default halts everything.*

The practical rule: every `<script>` in the `<head>` that does not need to run before DOM construction should carry `defer`. Scripts at the bottom of `<body>` behave roughly like `defer` in practice, but `defer` in `<head>` is cleaner and also allows the preload scanner to discover them early.

---

### The preload scanner: the browser's secret lookahead

When the main HTML parser is blocked — waiting for a script to execute or a stylesheet to load — it would be catastrophic if the browser simply sat idle. Instead, a second lightweight parser called the **preload scanner** runs concurrently. It scans ahead in the raw HTML byte stream, looking for resources it can start fetching: `<img src>`, `<link rel="stylesheet" href>`, `<script src>`. It does not construct the DOM; it does not run JavaScript. It only discovers URLs and issues fetch requests at the right priority.

The preload scanner is the reason that putting your render-blocking stylesheet at the top of `<head>` and your images in `<body>` usually works reasonably well — even while the stylesheet is blocking rendering, the preload scanner has already started fetching the images.

Where the preload scanner fails: dynamically injected resources. If JavaScript generates a `<link>` tag, the preload scanner cannot see it because it only reads the original HTML bytes, not the DOM. For these resources you need explicit `<link rel="preload">` hints.

---

### Resource priority and hints

Not all resources are created equal. The browser assigns a **resource priority** — Highest, High, Medium, Low, Lowest — to each fetch based on the type of resource and where it is in the document.

- Render-blocking stylesheets: Highest
- Fonts referenced in CSS: High
- Images in the viewport: High (and rising)
- Images below the fold: Low
- Async scripts: Low

Three developer-facing tools let you intervene:

**`<link rel="preload" as="...">`**: Instructs the browser to fetch a resource at high priority before it would normally discover it. Use for fonts, hero images, and late-discovered CSS that is critical. The `as` attribute is required — it tells the browser the resource type so it can set the right priority and apply correct CORS headers. Preloading a resource you then don't use wastes bandwidth and compete with truly critical resources.

**`<link rel="preconnect" href="...">`**: Instructs the browser to complete the TCP handshake and TLS handshake to an origin before any resource is actually requested. Saves one to two round trips when you know you will need something from a third-party origin. Use sparingly — preconnecting to origins you never use wastes connections.

**`fetchpriority="high"` / `fetchpriority="low"`**: A newer attribute on `<img>`, `<link>`, and `<script>` that lets you nudge the priority up or down relative to the browser's default. Useful for marking your Largest Contentful Paint image as `fetchpriority="high"` so the browser prioritizes it over other images.

---

### The four core metrics and which stage they measure

Each metric is an observable proxy for a specific stage of the rendering pipeline:

**First Contentful Paint (FCP)**: The moment the browser first paints any text, image, canvas, or non-white SVG. FCP measures how long the DOM/CSSOM/render-tree pipeline takes to produce anything visible. The primary enemies of FCP are render-blocking stylesheets and parser-blocking scripts.

**Largest Contentful Paint (LCP)**: The render time of the largest image or text block visible in the viewport. LCP measures the full pipeline including resource loading: the LCP element cannot be painted until its image is fetched, decoded, and laid out. The primary enemies of LCP are slow image transfers, render-blocking resources that delay the pipeline, and images discovered late (not seen by the preload scanner).

**Interaction to Next Paint (INP, formerly FID)**: Measures how quickly the browser responds to user input. After the DOM is interactive, a long JavaScript task on the main thread will block the browser from responding to clicks or keystrokes for the duration of that task. This is not directly a rendering-path metric, but it is affected by the same main-thread contention that large scripts create.

**Cumulative Layout Shift (CLS)**: A score of unexpected layout shifts during the page's lifespan. A layout shift occurs when a rendered element changes its position without user interaction. The primary cause is content with unknown dimensions at layout time — images without `width`/`height` attributes, embeds, ads, and web fonts that cause a flash of invisible text before loading. The fix is to reserve space before content loads.

---

### Why transform and opacity are special

The two CSS properties that are safe to animate without triggering layout or paint are `transform` and `opacity`. The reason is architectural.

`transform` changes the visual position or shape of an element purely within the compositor. The browser never recalculates layout for neighboring elements. The element's painted pixels are not changed — they are simply repositioned or scaled by the GPU. This is a hardware matrix multiplication that takes less than a millisecond on modern GPUs.

`opacity` changes how much of the underlying layer shows through. Again, this is a single float the compositor applies per-layer. No layout, no paint.

Contrast this with `width`, `height`, `top`, `left`, `margin`, or `padding`: changing these properties affects the geometry of the element and potentially of every adjacent and ancestor element. The browser must run layout again from that node up through the tree, then re-paint the affected region, then composite. On a complex page with many elements, a layout-triggering animation running at sixty frames per second is asking the browser to do this work sixty times every second. Modern hardware often cannot keep up, producing the visible stuttering called **jank**.

The diagnostic signal: if an animation feels smooth on a simple page but stutters on a dense one, it is almost certainly triggering layout or paint. Open the Performance panel in DevTools and look for wide purple "Layout" bars inside animation frames.

---

## The workflow (copy this)

Use this sequence whenever a page feels slow or a metric is failing.

**Step 1: Identify the symptom.**
- Page stays blank for a long time? Suspect render-blocking CSS or a parser-blocking script in `<head>`.
- Page shows content but the hero image appears late? Suspect LCP — slow image transfer or late discovery.
- Page feels jerky during scroll or animation? Suspect jank — layout-triggering animations or main-thread contention.
- Elements jump around after load? Suspect layout shift — unsized images, late-loading embeds, or late font swaps.

**Step 2: Open DevTools and go to the Performance panel.**
Record a page load (not a warm reload — click the record button, then navigate to the URL fresh). Zoom into the flame chart.

**Step 3: Find the blocking resource in the Waterfall.**
Open the Network panel. Enable the "Waterfall" column. Look for resources with long bars before the FCP timestamp. The waterfall makes render-blocking stylesheets and parser-blocking scripts visible as horizontal gaps before any painting begins.

**Step 4: Look at the main-thread flame chart for layout.**
In the Performance panel, tall purple "Layout" blocks during animations or scroll handlers indicate layout thrashing. Look at the call stack to find which JavaScript triggered it.

**Step 5: Check the Rendering panel for layer promotion issues.**
Enable "Layer borders" and "Paint flashing" in the Rendering panel. A green flash on every frame means the browser is repainting that region every frame — likely an animation triggering paint rather than staying in the compositor.

**Step 6: Apply the targeted fix (see artifact below).**

**Step 7: Re-record and compare the metrics.**
Do not rely on subjective feel. Compare FCP, LCP, and CLS numbers before and after. Check Lighthouse scores if you want a single-number summary.

---

## Produce the artifact

Copy this table and fill in the "Verified" column after applying each fix to your slow page.

```
SYMPTOM → STAGE → MECHANISM → TARGETED FIX

┌─────────────────────────────┬───────────────────┬───────────────────────────────────────────┬──────────────────────────────────────────────────────────────────┬──────────┐
│ Symptom                     │ Stage             │ Mechanism                                 │ Targeted Fix                                                     │ Verified │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Blank screen for 2-5 s      │ CSSOM / Render    │ Render-blocking stylesheet loaded from    │ Inline critical CSS in <head>; load rest async via               │ [ ]      │
│                             │ tree blocked      │ slow third-party origin, or huge CSS      │ media="print" onload trick or JS loader.                         │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Blank screen + DevTools     │ Parser blocked    │ Plain <script src> in <head> without      │ Add defer to the script tag. Or move to end of <body>.           │ [ ]      │
│ shows parsing paused        │                   │ defer/async; parser waits for fetch+exec  │                                                                  │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Late hero image (high LCP)  │ Resource fetch    │ LCP image discovered late (injected by    │ Add <link rel="preload" as="image" href="hero.jpg"                │ [ ]      │
│                             │ / paint           │ JS or CSS background) or low priority     │ fetchpriority="high"> in <head>.                                 │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Text invisible then flashes │ Paint             │ Web font is render-blocking; text hidden  │ Add font-display: swap in @font-face. Preload critical font       │ [ ]      │
│ in (FOIT)                   │                   │ until font loads (FOIT)                   │ files with <link rel="preload" as="font" crossorigin>.            │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Jank / stutter during       │ Composite /       │ Animation uses left/top/width instead     │ Replace with transform/opacity. Add will-change: transform       │ [ ]      │
│ scroll or animation         │ Layout forced     │ of transform; triggers layout every frame │ on animated elements if not already promoted.                    │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Elements jump after load    │ Layout shift      │ Images/embeds without explicit width/     │ Always set width and height on <img> and <iframe>. Reserve       │ [ ]      │
│ (high CLS)                  │ (CLS)             │ height; browser doesn't reserve space     │ space for ads/embeds with min-height or aspect-ratio CSS.        │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Scrolling is slow, CPU      │ Paint             │ Large element repaints every scroll       │ Add will-change: transform or use CSS contain: paint to          │ [ ]      │
│ spikes on scroll            │                   │ event; not composited                     │ promote element to its own layer.                                │          │
├─────────────────────────────┼───────────────────┼───────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────┤
│ Input lag / frozen UI       │ Main thread       │ Long synchronous JS task blocks event     │ Break task into smaller chunks with scheduler.postTask() or      │ [ ]      │
│ after page loads            │ contention        │ loop; browser can't handle input events   │ setTimeout(0). Defer non-critical work until after load.         │          │
└─────────────────────────────┴───────────────────┴───────────────────────────────────────────┴──────────────────────────────────────────────────────────────────┴──────────┘
```

---

## Pitfalls

**Pitfall 1: Blocking scripts in `<head>` without `defer`**
The tell: the waterfall shows a flat line — no painting, no resource loading — while a script is executing. The network is idle but the clock is running. You will see this in the "Evaluate Script" blocks at the very start of the main-thread timeline.
Fix: Add `defer` to every `<script src>` in `<head>` that does not need to run before DOM construction. Move inline scripts that query the DOM to `DOMContentLoaded` listeners rather than top-of-file execution.

**Pitfall 2: Huge render-blocking CSS bundles**
The tell: a single stylesheet that is hundreds of kilobytes, loaded synchronously before any paint. The browser must parse the entire file before it can build the CSSOM and begin rendering. The FCP is proportional to the size and latency of this file.
Fix: Extract the critical CSS — the rules needed to style above-the-fold content — and inline it in `<style>` in `<head>`. Load the full stylesheet asynchronously by setting `media="print"` and switching it to `media="all"` via JavaScript on load. This is a well-established pattern.

**Pitfall 3: Animating layout-triggering properties**
The tell: the Performance panel shows repeating "Layout" blocks inside animation frames — tall purple rectangles in the middle of what should be compositor work. The frame rate drops from sixty to twenty or below.
Fix: Replace `left`/`top`/`width`/`height` animations with `transform: translate()` / `transform: scale()`. These achieve the same visual effects without touching layout. Use `opacity` instead of toggling `visibility` or `display` when fading elements.

**Pitfall 4: Unsized images and embeds causing layout shift**
The tell: a high CLS score in Lighthouse, or visible jump when an image loads below existing text, pushing it down. The browser had no idea how tall the image was going to be, so it allocated zero pixels for it during initial layout.
Fix: Always provide explicit `width` and `height` attributes on `<img>` elements. Modern CSS uses these attributes to compute the intrinsic aspect ratio before the image loads, reserving the correct space. For third-party embeds (ads, iframes), use a wrapper with a fixed `min-height` or a `padding-bottom` percentage trick.

**Pitfall 5: Over-eager preloading that competes with critical resources**
The tell: Lighthouse warns "preloaded resource was not used within a few seconds" — or worse, your LCP actually gets slower after adding preloads, because the preloaded low-priority resources now compete with the LCP image for bandwidth.
Fix: Preload only resources that are on the critical path and would otherwise be discovered late. Audit your preloads against actual network waterfalls. Every `<link rel="preload">` should correspond to a resource you can name in your symptom-to-fix table.

**Pitfall 6: Assuming JS frameworks bypass the rendering pipeline**
The tell: a React or Vue application that feels slow despite having "fast" JavaScript, because heavy component re-renders trigger large reflows on every state change.
Fix: Frameworks do not replace the browser's rendering pipeline — they drive it. A React component that changes `style.width` on a hundred elements triggers a hundred layout calculations. Profile inside the framework, not just at the framework boundary. Use `React.memo`, `useMemo`, and the virtual DOM diff correctly — but also understand that the diff is not free, and the committed DOM mutations still go through layout and paint.

---

## Terms used

- **DOM** (Document Object Model): The browser's in-memory tree representation of a parsed HTML document. Each HTML element becomes a node. JavaScript reads and mutates this tree; mutations can trigger re-layout and re-paint.

- **CSSOM** (CSS Object Model): A parallel tree to the DOM that represents all parsed CSS rules in a cascaded, computed form. The browser cannot paint until the CSSOM is complete for the styles needed to display a given region.

- **Render tree**: The combined structure of DOM + CSSOM, containing only the nodes that will be painted (visible elements with computed styles). `display: none` elements are excluded.

- **Parser**: The component that reads the raw HTML character stream and converts it into DOM nodes. The HTML parser is incremental — it processes the document top-to-bottom as bytes arrive.

- **Tokenizer**: The first stage of the parser. Converts the raw character stream into a stream of typed tokens (open tags, close tags, attributes, text content) before the tree-builder assembles nodes.

- **Render-blocking**: Describes a resource that prevents the browser from producing any paint output until it finishes loading and processing. Stylesheets are render-blocking by default.

- **Parser-blocking**: Describes a resource that halts the HTML parser's progress until it finishes loading and executing. Plain `<script>` tags are parser-blocking by default.

- **`async` attribute**: An attribute on `<script>` that fetches the script in parallel with parsing and executes it immediately when it arrives, pausing parsing only for the execution. Multiple async scripts may execute in any order.

- **`defer` attribute**: An attribute on `<script>` that fetches the script in parallel with parsing and defers execution until parsing is complete. Multiple deferred scripts execute in document order.

- **Preload scanner**: A secondary, lightweight HTML parser inside the browser that scans ahead in the raw byte stream while the main parser is blocked, discovering resources to fetch early. It does not construct the DOM.

- **Preload** (`<link rel="preload">`): A resource hint that instructs the browser to fetch a specific resource at high priority before it would normally be discovered. Requires `as="..."` to specify the resource type.

- **Preconnect** (`<link rel="preconnect">`): A resource hint that instructs the browser to complete the TCP + TLS handshake to a third-party origin in advance, saving round-trip time when a resource from that origin is later requested.

- **`fetchpriority`**: An attribute on `<img>`, `<link>`, and `<script>` that lets developers signal to the browser whether a resource should be fetched at higher or lower priority than the default. Values: `high`, `low`, `auto`.

- **Resource priority**: The internal fetch priority the browser assigns to each resource. Determines scheduling order when bandwidth is limited.

- **Layout**: The rendering step that computes the exact position and dimensions (the box) of every node in the render tree. Also called reflow when triggered after the initial paint.

- **Reflow**: A re-execution of the layout step, triggered by JavaScript mutations that affect geometry (changing `width`, adding/removing DOM nodes, reading certain layout properties).

- **Paint**: The rendering step that converts each node's computed box and styles into pixel data. Iterates over elements in paint order and fills in colors, text, borders, and shadows.

- **Composite**: The final rendering step, performed by the GPU, that assembles all painted layers into the complete image displayed on screen. Transform and opacity changes are handled entirely in this step.

- **Compositor**: The component (typically GPU-accelerated) responsible for the composite step. Runs independently of the main thread in modern browsers, which is why compositor-only animations do not jank even if the main thread is busy.

- **GPU**: The graphics processing unit. Handles compositing and layer transformations in hardware, orders of magnitude faster than software rasterization on the CPU.

- **First Contentful Paint (FCP)**: A metric measuring the time from navigation start to the browser's first paint of any text, image, or other non-blank content. A proxy for "when did the user first see anything."

- **Largest Contentful Paint (LCP)**: A metric measuring the render time of the largest visible content element in the viewport (usually a hero image or large text block). A proxy for "when did the main content appear."

- **Layout shift**: An unexpected movement of a visible element during the page's lifespan, caused by content with unknown dimensions loading and displacing existing elements.

- **Jank**: Visible stutter or dropped frames during animations or scrolling, caused by work that takes longer than one frame budget (roughly 16 ms at 60 fps) on the main thread or compositor.

---

## Going deeper

**Read:**
- The Chrome Developers documentation on the rendering pipeline — search for "rendering performance" and "critical rendering path" on developer.chrome.com. The content on compositing and layer promotion is particularly precise.
- Web.dev's Core Web Vitals documentation explains the exact measurement methodology for LCP, CLS, and INP, including what counts as an LCP candidate and how CLS is aggregated into a session window score.
- "Pixels are expensive" — any writing by Paul Lewis or Jake Archibald on the topic covers the paint/composite distinction with great clarity.

**Practice:**
- Take any page with a Lighthouse score below 70. Record a Performance panel trace. Find the single widest purple "Layout" bar and trace its call stack to the responsible JavaScript. Fix that one call site and re-measure. This exercise builds the muscle memory for the workflow.
- Deliberately animate `left` on a busy page and profile it. Then switch to `transform: translateX()` and profile again. The before/after in the flame chart is one of the most clarifying things you will ever see.
- Add `fetchpriority="high"` to the LCP image on a content page. Measure the LCP delta in a controlled environment (use WebPageTest with a fixed connection speed to eliminate noise).

**Bridge to Rung 10 — End-to-End Ownership:**
Every stage you have now studied — DNS, TCP, TLS, HTTP, caching, wire versions, and now the rendering pipeline — is a station you can stand at with the right instrument. Rung 10 is about owning the entire path simultaneously: reading a waterfall and knowing at a glance whether a delay is at the DNS stage, the TLS stage, a cache miss, a blocked parser, or a layout-thrashing script. It is about designing systems so that the next failure is detectable at its source — with the right observability at each station — rather than visible only as a vague slowness that could be anywhere. The rendering path is the last station. You now have all of them.
