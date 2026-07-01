# Web Performance — Core Web Vitals & the Frontend Critical Path — Dictionary

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.

---

- **aspect-ratio**: A CSS property (or equivalent `width`/`height` HTML attributes) that reserves an element's display space before it loads. Setting it on images prevents the layout shift that occurs when a late-arriving image suddenly pushes surrounding content around, protecting your CLS score.

- **async**: A `<script>` attribute that tells the browser to download the script in parallel with HTML parsing and execute it the moment it arrives, regardless of document order. Because execution can interrupt parsing at an unpredictable moment, it is suited to independent third-party tags that do not depend on the DOM being complete.

- **Attribution data**: The diagnostic detail the web-vitals attribution build attaches to each metric: which element was the LCP target, which interaction produced the worst INP and how that time split across input delay, processing, and presentation delay, and which node caused the largest layout shift. Attribution data turns a passing or failing number into an actionable pointer.

- **Barrel file**: An index module (`index.js`) that re-exports many sibling modules in one place for convenience. Importing a single named export through a barrel can force the bundler to pull in the entire re-exported set, defeating tree-shaking and bloating the bundle.

- **Beacon (sendBeacon)**: A browser API that sends collected performance data to an analytics endpoint in the background without blocking page unload. Because the browser manages queuing and delivery, using `sendBeacon` avoids harming the very page you are measuring.

- **blockedURLPatterns**: A DevTools and Lighthouse mechanism for blocking specific URL patterns during a profiling run. Blocking third-party scripts in isolation lets you measure their cost and separate first-party from third-party contributions to a metric.

- **Browser priority model**: The heuristics by which the browser internally ranks resource fetches given finite bandwidth: HTML and CSS are fetched at the highest priority, blocking-phase fonts and images in the initial viewport are elevated, async scripts and offscreen images are deprioritized. Understanding this model is the prerequisite for using `fetchpriority` and resource hints effectively.

- **Bundle**: The combined JavaScript output produced by a bundler. The entry or initial bundle ships on the first page load; additional lazy chunks load on demand. A large initial bundle is the most common cause of slow Time to Interactive and high TBT.

- **Bundle analyzer / treemap**: A visualization where the area of each rectangle is proportional to the size of a module or package. A treemap turns an opaque large bundle into a ranked list of specific culprits, making the right optimization target obvious at a glance.

- **CDN (Content Delivery Network)**: A geographically distributed network of servers that cache and serve assets from a location close to the user. A CDN reduces the physical distance a request must travel, cutting latency on static assets and, when paired with edge rendering, on the HTML document itself.

- **CI gate**: A continuous-integration check that fails a pull request when a performance budget is exceeded. A CI gate catches regressions before they ship to users, shifting the cost of poor performance from a post-deploy incident to a pre-merge code review.

- **Client-Side Rendering (CSR)**: A rendering model where the server sends a near-empty HTML shell and the browser constructs the full page by downloading and executing JavaScript. CSR delays meaningful content until the bundle arrives and runs, making a fast LCP harder to achieve without careful optimization.

- **Code-splitting**: Dividing one large bundle into smaller chunks that load on demand, typically via dynamic `import()`. The initial load ships only what the first view needs; other chunks fetch when the user navigates to the relevant route or triggers the relevant feature.

- **CommonJS**: The `require` / `module.exports` module system used in Node.js. Its dynamic, runtime-evaluated nature makes static analysis harder, which can prevent bundlers from safely tree-shaking unused exports — a key reason ES modules are preferred for packages that want good tree-shaking.

- **Compositor-only animation**: Animating CSS `transform` and `opacity` so the browser can handle the motion entirely on the compositor thread, off the main thread. Compositor-only animations stay smooth at sixty frames per second even when the main thread is busy with JavaScript.

- **contain**: A CSS property that declares a subtree's isolation boundary for layout, paint, or style. When an internal element changes, the browser limits recalculation to within the containment boundary rather than invalidating the whole page.

- **content-visibility**: A CSS property that instructs the browser to skip rendering work (layout and paint) for off-screen subtrees entirely. Paired with `contain-intrinsic-size` to supply a placeholder size, it can dramatically reduce initial render time on long pages. It should not be applied to elements that are always visible.

- **Core Web Vitals (CWV)**: Google's deliberately small, stable set of three user-centric performance metrics — LCP, INP, and CLS — each measuring a distinct moment a real user feels something go wrong during a page visit. CWV scores are used in Google Search ranking and are the industry standard for measuring perceived quality.

- **CPU and network throttling**: DevTools settings that simulate a slower CPU and a constrained network connection during a profiling session. Throttling brings a lab trace closer to what users on mid-range devices and mobile networks actually experience, bridging the gap between clean developer hardware and real-world conditions.

- **Critical CSS**: The minimal subset of styles required to render the content visible in the initial viewport. Inlining critical CSS in a `<style>` block in the `<head>` eliminates the render-blocking round trip for that stylesheet, letting the browser paint immediately without waiting for an external file.

- **Critical rendering path**: The ordered sequence of steps — fetch HTML, parse DOM, fetch and parse CSS, build render tree, layout, paint — that the browser must complete before it can show anything to the user. Shortening this path is the central goal of load performance optimization.

- **CSSOM (CSS Object Model)**: The parallel tree the browser constructs by parsing all loaded stylesheets. The CSSOM is combined with the DOM to produce the render tree. Because the browser will not render until both trees are ready, CSS is render-blocking by nature.

- **Cumulative Layout Shift (CLS)**: The stability Core Web Vital. It accumulates a score for all unexpected movements of already-painted content throughout the page's lifetime; each shift contributes a product of its impact fraction and distance fraction. The felt harm is content lurching — a button you were about to tap moves, and you tap the wrong thing.

- **defer**: A `<script>` attribute that downloads the script in parallel with HTML parsing but delays execution until parsing is complete and in document source order. Deferred scripts do not block parsing; `defer` is the default choice for application scripts that need a ready DOM.

- **Deferred cost**: The observation that code moved into a lazy chunk is not deleted — it is merely loaded later. A user who navigates to that route still downloads and executes it. Optimizing for a small initial bundle and optimizing for a small total payload are related but different goals.

- **dns-prefetch**: A lightweight resource hint that resolves DNS for a third-party origin before the browser actually needs to connect there. It is cheaper than `preconnect` and appropriate when you want to hint at many origins without spending connection resources on all of them.

- **DOM (Document Object Model)**: The tree of nodes the browser builds by parsing HTML. The DOM is constructed incrementally as HTML streams in, which is why placing scripts at the end of the body or deferring them matters — they can otherwise block the parser mid-tree.

- **Dynamic import()**: The JavaScript syntax for loading a module on demand at runtime rather than at initial bundle evaluation. Dynamic import returns a Promise and is the primary mechanism for route-level and component-level code-splitting.

- **Edge rendering**: Running the rendering or server logic at CDN edge locations geographically close to users rather than in a central data center. Edge rendering reduces TTFB on the document response, which accelerates everything that depends on it.

- **Fast by construction**: A system design philosophy where the framework or component library enforces good performance by default — image components that require explicit dimensions, code-splitting wired up at the router level, font strategies baked into the build — so performance does not depend on every engineer remembering to apply best practices manually.

- **fetchpriority**: An HTML attribute (accepting `high`, `low`, or `auto`) that nudges a resource's position in the browser's internal priority ranking. Setting `fetchpriority="high"` on the LCP image tells the browser to fetch it sooner than it would by default heuristic.

- **Field data**: Performance measurements collected from real users visiting the site in their actual conditions — varying devices, networks, and locations — aggregated over a time window. Field data is the ground truth because it reflects what people actually experienced, not a controlled simulation.

- **First Contentful Paint (FCP)**: The moment when the first piece of content — any text, image, or non-white canvas — appears in the viewport. FCP is an early loading milestone and a prerequisite for LCP, but it is not itself a Core Web Vital; a page can achieve early FCP while still showing a spinner where the main content belongs.

- **First-party vs third-party weight**: The distinction between JavaScript and assets you own and can optimize versus vendor scripts (analytics, chat widgets, A/B testing tools) you can negotiate with or remove but cannot rewrite. Budget policy differs: first-party weight is directly actionable; third-party weight requires a cost–value negotiation.

- **Flame chart**: The DevTools Performance panel's visualization of the JavaScript call stack over time, where each horizontal bar is a function call and nesting represents the call hierarchy. A flame chart lets you find which long task is blocking input and walk down the stack to the specific function responsible.

- **Flash of Invisible Text (FOIT)**: A font-loading failure mode where the browser hides text entirely while the web font downloads, leaving blank space in place of words. FOIT is the default behavior for many browsers when `font-display` is not set; `font-display: swap` trades it for FOUT.

- **Flash of Unstyled Text (FOUT)**: A font-loading behavior where the browser renders text in a fallback system font immediately, then swaps to the web font when it arrives, causing a visible reflow or shift. FOUT is generally preferable to FOIT but can cause CLS if the fallback and web font differ significantly in metrics.

- **font-display**: A CSS `@font-face` descriptor that controls the trade-off between invisible text and swap-shift behavior during font loading. Key values: `block` (short invisibility period), `swap` (show fallback immediately, swap when ready), `fallback` (short block, limited swap window), `optional` (use fallback if font is not cached).

- **Font subsetting**: Reducing a font file to only the Unicode glyphs actually used on the site. A full Latin font might be cut to a few hundred glyphs instead of thousands, reducing the file to a fraction of its original size and eliminating the transfer cost of characters that never appear.

- **Forced reflow (forced synchronous layout)**: The performance penalty incurred when JavaScript reads a layout property (such as `offsetHeight` or `getBoundingClientRect`) immediately after writing a style, forcing the browser to flush pending style changes and recompute layout synchronously mid-script before the read can return a valid answer.

- **hydration**: The process of attaching JavaScript event listeners and framework state to server-rendered HTML to make it interactive on the client. The gap between the HTML painting (fast LCP) and hydration completing (interactive) is a major source of poor INP and high TBT; large JS bundles prolong this gap.

- **INP (Interaction to Next Paint)**: The responsiveness Core Web Vital. It measures the latency from a discrete user interaction — tap, click, or keypress — to the next frame the browser renders in response, across all interactions during the page's life, reported at the 75th percentile. The felt harm is a frozen, unresponsive interface.

- **Input delay**: The first component of INP — the time between when the user interacted and when the event handler could begin, caused by the main thread being occupied with another task. Reducing long tasks on the main thread shrinks input delay.

- **Interaction to Next Paint (INP)**: See **INP** above.

- **Islands architecture**: A rendering approach where most of the page is static HTML that ships no client-side JavaScript, and individual interactive regions (islands) are independently hydrated. Islands limit hydration cost to exactly the components that need interactivity.

- **isInputPending**: A browser API method that returns `true` if user input is queued and waiting. An older pattern for cooperative yielding: a long task checks `isInputPending()` in a loop and yields when it returns true. Availability is limited; `scheduler.yield` is generally preferred where supported.

- **Lab data**: Performance measurements taken from a single, controlled, synthetic page load using a fixed device profile and network condition — the way Lighthouse runs. Lab data is reproducible and debuggable but hypothetical: it represents one specific simulated user, not the distribution of real ones.

- **Largest Contentful Paint (LCP)**: The loading Core Web Vital. It measures the time from navigation start until the largest image or text block visible in the initial viewport finishes rendering. The felt harm is staring at a blank page or a spinner while waiting for the main content to appear. The good threshold is under 2.5 seconds at p75.

- **Layer explosion**: The failure mode where excessive use of `will-change` or other compositing triggers creates so many promoted GPU layers that the browser exhausts GPU memory and performance degrades rather than improves.

- **Layout (reflow)**: The pipeline stage at which the browser calculates the size and position of every element's box based on the render tree. Layout is triggered by geometry-affecting property changes and by forced synchronous layout reads from JavaScript.

- **Layout thrashing**: The performance anti-pattern of interleaving DOM style writes with geometry reads in a loop, causing the browser to flush layout and recompute it on every iteration. Fixed by batching all reads first, then all writes.

- **LCP (Largest Contentful Paint)**: See **Largest Contentful Paint** above.

- **loading=lazy**: An HTML attribute that defers fetching an image until it approaches the viewport during scroll, preventing offscreen images from competing with above-the-fold content for bandwidth. It must not be applied to the LCP image, which needs to load as early as possible.

- **Long task**: Any task that occupies the browser's main thread for more than approximately fifty milliseconds. While a long task runs, the browser cannot process user input, producing the frozen feeling that INP measures. The fifty-millisecond threshold comes from the roughly one hundred millisecond response budget humans perceive as instant.

- **Main thread**: The single execution thread in the browser responsible for parsing HTML, running JavaScript, calculating styles, performing layout, painting, and handling user input events. Its single-threaded nature means JavaScript execution and input handling compete directly; a busy main thread is the root cause of poor INP.

- **Memoization**: Caching the result of a function or the output of a component so it is not recomputed when its inputs have not changed. In UI frameworks, memoization (via `React.memo`, `useMemo`, `useCallback`, or equivalents) skips re-renders, but the comparison itself has a cost that can backfire if applied indiscriminately to cheap operations.

- **modulepreload**: A resource hint that fetches an ES module and its full static import graph early, allowing the browser to parse and compile the modules before they are needed. Useful for lazy routes that would otherwise incur multiple sequential round trips as the import graph resolves.

- **Network waterfall**: A chart with one horizontal bar per request, offset by start time and colored by phase (DNS, connect, TLS, waiting, download). The waterfall reveals slow TTFB, request chains where each resource waits for a predecessor, and the overall shape of a page load at a glance.

- **Over-preloading**: The failure mode of applying `<link rel="preload">` to too many resources. Because bandwidth and browser priority slots are finite and zero-sum, over-preloading can starve the one resource that actually mattered and produce a net regression rather than an improvement.

- **Partial hydration**: A hydration strategy where only the interactive portions of a page are hydrated with JavaScript and the static surrounding markup remains plain HTML. Partial hydration reduces the total cost of making a server-rendered page interactive.

- **Paint**: The pipeline stage where the browser rasterizes styled elements into pixels on layers. Paint is triggered by visual-only property changes such as `color`, `background`, or `box-shadow`. It does not require a layout recalculation when geometry is unchanged.

- **Parser-blocking script**: A synchronous `<script>` tag without `async` or `defer` that halts HTML parsing while the script downloads and executes. The browser stops building the DOM because a script might call `document.write` or otherwise mutate the in-progress parse tree.

- **Performance budget**: A team-enforced limit on a measurable performance attribute — bundle size, total image weight, LCP time — grounded in a measured baseline that corresponds to a good user experience. Budgets give engineers a concrete, automatable pass/fail criterion.

- **Percentile tail (p95/p99)**: The slow end of the field distribution — the five or one percent of visits with the worst measured performance. A passing p75 score can still conceal a miserable experience for users on old devices or congested networks; watching the tail catches those users.

- **Preload scanner**: A browser optimization that speculatively scans ahead in the HTML byte stream to discover and begin fetching resources (images, scripts, stylesheets) before the main parser reaches them. Resources injected dynamically by inline scripts after page load are invisible to the preload scanner.

- **preconnect**: A resource hint that warms the DNS lookup, TCP handshake, and TLS negotiation for a third-party origin before the browser makes the real request. This hides the connection setup cost, which on a cold HTTPS origin can be several hundred milliseconds.

- **prefetch**: A low-priority resource hint that fetches a resource likely needed on the next navigation and stores it in cache. Prefetch makes the subsequent page feel instant because the asset is already local when the user arrives.

- **preload**: A high-priority resource hint that fetches a resource earlier than the parser would discover it. Requires a correct `as` attribute and matching CORS mode; a mismatch causes a double-fetch rather than a benefit. Correct use cases include late-discovered LCP images and web fonts.

- **Presentation delay**: The third component of INP — the time after the event handler finishes until the browser commits the resulting visual update, encompassing style recalculation, layout, paint, and composite for the new frame.

- **Processing time**: The second component of INP — the time spent inside the event handler itself executing JavaScript, from when the handler starts to when it returns and yields back to the rendering pipeline.

- **Progressive hydration**: A hydration strategy where components are hydrated in priority order over time rather than all at once on load. High-priority interactive elements hydrate first; lower-priority regions hydrate lazily, spreading the main-thread cost over the page's lifetime.

- **Real User Monitoring (RUM)**: The practice of instrumenting actual visitor sessions to collect performance metrics from their real devices and network conditions. RUM is the source of field data; it is the only way to observe the actual distribution of experiences your users have.

- **Reconciliation**: A UI framework's process of diffing the previous and new render output to determine the minimal set of DOM mutations required. Unstable or missing list keys force the reconciler to tear down and rebuild nodes unnecessarily, increasing DOM work and INP.

- **Re-render**: A UI framework's re-execution of a component's render function to produce updated output. Excessive re-renders — caused by unstable props, context changes, or missing memoization — are a common runtime cost that inflates processing time and INP.

- **Render tree**: The combined output of merging the DOM and CSSOM, containing only nodes that will actually appear on screen (display:none nodes are excluded). The render tree is the input to the layout stage.

- **Render-blocking resource**: A resource — primarily CSS stylesheets that apply to the current media — that the browser will not paint without. The browser fetches and fully processes render-blocking resources before displaying any content, so their download time directly adds to first paint latency.

- **Rendering pipeline**: The browser's ordered sequence of stages: recalculate style, layout, paint, composite. Which CSS property you animate or change determines how far back in the pipeline the browser must restart; compositor-only properties (transform, opacity) skip layout and paint entirely.

- **Request chain**: A serial fetch dependency where each request starts only after a previous one completes — for example, a stylesheet that `@import`s another stylesheet, or a script that fetches a config JSON that fetches the real data. Each link in the chain adds a full round-trip to load time.

- **RUM**: See **Real User Monitoring** above.

- **scheduler.postTask / scheduler.yield**: Browser scheduling APIs for assigning priority to tasks (`postTask`) and for explicitly yielding the main thread mid-task (`scheduler.yield`), allowing queued input events to be processed between work slices. Availability varies across browsers and versions; check current compatibility before relying on them.

- **Selective hydration**: A hydration strategy that defers a component's hydration until the user actually interacts with it, ensuring that the cost of making a component interactive is paid only if the user needs it.

- **Self-hosting (fonts)**: Serving web fonts from your own origin instead of a third-party font service. Self-hosting eliminates the extra DNS lookup, TCP connection, and TLS handshake to an external host, and removes a dependency on that host's availability and performance.

- **Server components**: A component model where certain components execute only on the server and contribute no JavaScript to the client bundle. Server components reduce both bundle size and hydration cost because the browser receives rendered HTML from those components, not executable code.

- **Server-Side Rendering (SSR)**: Generating the page's HTML on the server for each request and sending it to the browser so users see content immediately, before client-side JavaScript runs. SSR improves LCP but introduces hydration cost that must be managed to avoid poor INP.

- **sideEffects**: A `package.json` field that declares which modules in a package execute code at import time (side effects). When a module is marked free of side effects (`"sideEffects": false`), the bundler can safely drop it during tree-shaking if none of its exports are used.

- **Speculative loading**: Fetching resources ahead of need based on predicted user intent — link hover, pointer proximity, a route predictor, or viewport intersection. Speculative loading makes navigations feel instant by the time the user commits to them.

- **srcset / sizes**: HTML attributes on `<img>` that declare multiple candidate image files at different widths and specify how wide the image will appear at each viewport breakpoint. The browser uses this information to select and download the most appropriately sized variant for each device.

- **Stable key**: A unique, consistent identifier given to each item in a rendered list so the reconciler can track it across renders. Stable keys prevent the reconciler from destroying and recreating DOM nodes that merely moved position, keeping reconciliation efficient.

- **Static Site Generation (SSG)**: Pre-rendering pages to HTML files at build time and serving them as static assets. SSG delivers the fastest possible first paint because no per-request server computation is needed, but it requires content that does not change per user or per request.

- **Streaming SSR**: Sending server-rendered HTML to the browser in progressive chunks rather than waiting for the complete document before sending anything. The browser can begin parsing, displaying, and hydrating the first chunks while the server is still generating later ones.

- **Time to First Byte (TTFB)**: The elapsed time between the browser sending the document request and receiving the first byte of the response. A slow TTFB delays every subsequent step of the page load because nothing can start until the HTML begins arriving; causes include server processing time, network latency, and CDN cache misses.

- **Total Blocking Time (TBT)**: A lab-only metric that sums the portions of long tasks exceeding fifty milliseconds between FCP and Time to Interactive. TBT is used as a reproducible lab proxy for INP because INP requires real user interaction; they correlate but are not identical.

- **Tree-shaking**: Dead-code elimination in a bundler: when a module's exported function or value is never imported, the bundler omits it from the output. Tree-shaking requires statically analyzable import/export relationships (ES modules) and accurate `sideEffects` declarations; dynamic requires and barrel files can defeat it.

- **75th percentile (p75)**: The threshold at which Core Web Vitals are officially judged: a site passes when at least seventy-five percent of real-user visits measure as good. Optimizing to the p75 forces you to treat performance as a distribution rather than a best-case number.

- **Web Worker**: A JavaScript thread that runs in a background context separate from the main thread, with no access to the DOM. Web Workers are used to offload pure computation — parsing, encoding, heavy calculations — so that work does not block input handling on the main thread.

- **web-vitals library**: Google's JavaScript library for capturing LCP, INP, and CLS from real users in the browser. An attribution build provides diagnostic detail about each measurement. The library is the standard starting point for RUM collection of Core Web Vitals.

- **WebP / AVIF**: Modern image formats that compress photographic content to smaller file sizes than JPEG and PNG at comparable visual quality. AVIF generally achieves the highest compression; WebP has broader legacy support. Both are preferred over JPEG/PNG for new image assets where browser support allows.

- **will-change**: A CSS hint that tells the browser to promote an element to its own compositor layer in advance of an expected transformation. Correct, targeted use prevents paint-triggering on other elements during animation; overuse causes layer explosion and consumes GPU memory.

- **Yielding**: The practice of breaking a long JavaScript task into smaller slices and intentionally returning control to the browser's event loop between them. Yielding gives the browser windows to process queued input events, reducing input delay and improving INP.
