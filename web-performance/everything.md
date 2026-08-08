Web Performance. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/high-level-lesson.md)
5. [What The User Feels](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L01-what-the-user-feels.md)
6. [The Page Load Story](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L02-the-page-load-story.md)
7. [Render Blocking And The Critical Path](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L03-render-blocking-and-the-critical-path.md)
8. [Images And Fonts The Heavy Bytes](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L04-images-and-fonts-the-heavy-bytes.md)
9. [Bundle Size Code Splitting And Tree Shaking](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L05-bundle-size-code-splitting-and-tree-shaking.md)
10. [Loading Strategy Lazy Preload Prefetch Priority](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L06-loading-strategy-lazy-preload-prefetch-priority.md)
11. [Runtime Performance Long Tasks Re Renders And Inp](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L07-runtime-performance-long-tasks-re-renders-and-inp.md)
12. [Rendering Cost Layout Paint Composite And Hydration](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L08-rendering-cost-layout-paint-composite-and-hydration.md)
13. [Measurement Field Rum Lab Profiling And Attribution](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L09-measurement-field-rum-lab-profiling-and-attribution.md)
14. [A Performance Culture That Holds The Line](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/lessons/L10-a-performance-culture-that-holds-the-line.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/web-performance/dictionary.md)


Part 1. Index.

Web Performance, Core Web Vitals & the Frontend Critical Path.
Optimizing what the user feels, fast paint, instant response, no lurch, from naming the three vitals to running a performance culture that holds the line.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what the user feels
L02: the page load story
L03: render blocking and the critical path
L04: images and fonts, the heavy bytes
L05: bundle size, code splitting, and tree shaking
L06: loading strategy, lazy, preload, prefetch, priority
L07: runtime performance, long tasks, re renders, and inp
L08: rendering cost, layout, paint, composite, and hydration
L09: measurement, field rum, lab profiling, and attribution
L10: a performance culture that holds the line


Part 2. Rubric.

Web Performance, Core Web Vitals & the Frontend Critical Path: Self Assessment Rubric (1, 10).

Performance is the discipline of optimizing what the user actually feels, how fast the page paints, how quickly it answers a tap, whether it lurches under their thumb, not the number a tool hands you at the end. It is easy to memorize the three Core Web Vitals acronyms and much harder to look at a slow page and know, within a minute, which of a dozen mechanisms is the bottleneck and which fix repays the effort. This rubric is an honest mirror for that skill. Rate yourself on what you can do on demand against a real page in a real browser, not what you can recognize when someone explains it. Mark the highest rung where every sentence feels like second nature. Where a rung names a browser API, an attribute, or a metric, you should be able to reach for it without looking it up, and where it names a tradeoff, you should be able to argue both sides.


Part 3. Concepts.

Web Performance, Core Web Vitals & the Frontend Critical Path: CONCEPTS Ladder.

This guide is about optimizing what the user feels, not the score a tool prints, but the lived experience of a page that paints fast, answers instantly, and never lurches under a thumb. The auditing tool tells you a page is slow; this discipline is everything you do after that, the mechanisms beneath the number. The ladder climbs from "I can describe which of the three Core Web Vitals feels worst on a page" to "I can architect a system that is fast by construction and run a performance culture that holds the line under feature pressure." Each rung builds on the last: you cannot reason about loading strategy before you understand the critical path, and you cannot fix INP before you can read a flame chart. Each rung names its concept cluster, explains it in two substantive paragraphs, and ends with a concrete handle, an artifact you produce that proves you actually own the rung, not just recognize it. Where a rung touches version specific behavior, treat the named API or threshold as a pointer to verify against current browser and web.dev documentation, not a frozen fact.

Rung 1, Beginner What the User Feels.

Cluster: The three Core Web Vitals as felt harms; lab vs field; the 75th percentile; scores as summaries, not the thing itself.

Before any mechanism, you need names for the distinct ways a page can fail a person. There are three, and they are genuinely different experiences. Largest Contentful Paint (LCP) is the loading harm, the main content took too long to appear, and the user stared at a blank or spinner. Interaction to Next Paint (INP) is the responsiveness harm, they tapped a button or typed in a box and the page froze before reacting. Cumulative Layout Shift (CLS) is the stability harm, content jumped while they were reading or aiming, so they clicked the wrong thing. These are the Core Web Vitals: a deliberately small set chosen because each maps to a moment a real user can feel something go wrong. A single performance score blends them, but you cannot fix a freeze by speeding up the first paint, so the names must come first.

Two more ideas belong at the ground floor. First, performance is measured in two contexts: the lab (one synthetic load in a controlled environment, perfectly repeatable but hypothetical) and the field (real users in their real conditions, aggregated over time). The field is the one that matters because it is what actually happened to people; the lab is a tool for reproducing and debugging. Second, field metrics are judged at the 75th percentile, at least three of four real visits must be good for the page to pass, which means you are optimizing a distribution, not an average, and the slow tail counts.

Handle: Open a real page on a throttled connection or a mid tier phone, interact with it, and write a short paragraph naming which of the three vitals feels worst and the exact moment you felt it, before opening any measurement tool.

Rung 2, Beginner The Page Load Story.

Cluster: Request to paint; HTML as a stream; DOM and CSSOM to render tree to layout to paint; TTFB; the network waterfall.

A page does not appear all at once; it assembles through a sequence you can narrate. The browser requests the HTML and the server's first byte arrives (Time to First Byte, TTFB), if that is slow, nothing downstream can start. The HTML streams in and the browser parses it top to bottom, building the DOM. As it parses it discovers links to CSS, scripts, and images and starts fetching them. CSS builds the CSSOM; the DOM and CSSOM combine into the render tree (only the things that will actually display); the browser computes where everything goes (layout) and fills in pixels (paint). Understanding this sequence is the spine of everything else, because every optimization is really "make an important byte arrive sooner" or "let the browser reach paint with less work."

Every optimization is really "make a byte arrive sooner" or "let the browser reach paint with less work."

The tool for seeing this is the network waterfall: a stack of horizontal bars, one per request, offset by when each started and how long it took. You should be able to look at one and pick out the HTML document, the stylesheets, the scripts, and the images, and read the rough order. Two patterns jump out immediately once you can read it: a long flat gap before anything happens (slow TTFB) and a staircase where each request only begins after a previous one finished (a request chain that serializes load). The waterfall is where the abstract "load story" becomes a concrete, measurable shape you can attack.

Handle: Record a network waterfall for a real page, annotate it to label the HTML document, the render blocking CSS, each script, and the LCP image, and mark where TTFB ends and parsing begins.

Rung 3, Novice Render Blocking and the Critical Path.

Cluster: Why CSS blocks rendering; why sync scripts block parsing; async vs defer; the critical rendering path; request chains; inlining and deferring.

Some resources hold up the paint and some do not, and knowing which is the difference between a fast page and a blank one. CSS is render blocking by design: the browser refuses to paint a flash of unstyled content, so it waits for the CSS that applies to the current view. A normal synchronous is parser blocking: because it might call document.write or rewrite the DOM being built, the browser stops parsing, downloads it, runs it, and only then continues. The two attributes that break this are defer (download in parallel, run after parsing finishes, preserve order, almost always what you want for app scripts) and async (download in parallel, run the instant it arrives regardless of order, right for independent third party tags). Choosing the wrong one, or neither, is one of the most common causes of a needlessly delayed first paint.

Picking the wrong one, or neither, is one of the most common causes of a needlessly delayed first paint.

The critical rendering path is the minimal chain of resources that must arrive and be processed before the page can render meaningful content. The whole game at this rung is shortening it: inline the small amount of CSS needed for the initial view so there is no extra round trip, defer or asynchronously load the rest, and move scripts off the blocking path. The enemy is the request chain, CSS that s more CSS, a script that fetches a config that fetches the real script, because each link adds a full round trip that cannot overlap with the others. You learn to flatten these chains and to ask of every resource, "does first paint actually need this?"

Handle: Take a real page, identify every render blocking resource and its place in the critical path, then write a concrete plan (inline critical CSS, defer the rest, fix script attributes, flatten one request chain) with the expected effect on first paint named for each change.

Rung 4, Novice Images and Fonts, the Heavy Bytes.

Cluster: Modern image formats; correct sizing and srcset/sizes; reserving space to prevent CLS; lazy loading and fetchpriority; font display, preloading, self hosting, subsetting.

Images and fonts are where the weight is, and each has a small repertoire of fixes that pay off enormously. For images: serve a modern format (WebP or AVIF) instead of an oversized JPEG or PNG; size the asset to the slot it fills rather than shipping a 4000 pixel wide hero into a 400 pixel column; use srcset and sizes so each device downloads an appropriately sized variant; and always declare width and height (or ) so the browser reserves the space and the surrounding content does not jump when the image arrives, that jump is CLS. Two priority tools matter: defers offscreen images so they do not compete with the things on screen, and together with a preload hurries the one image that is the LCP. The classic self inflicted wound is lazy loading the LCP image itself, which delays the very thing the metric measures.

Fonts cause two specific harms: a flash of invisible text (the user waits with blank space where words should be) or a flash of unstyled text that then swaps and shifts layout. The descriptor lets you choose where on that spectrum you land. Beyond that, three moves cut the cost: preload the one or two critical fonts so the browser fetches them early instead of discovering them deep in the CSS, self host instead of paying a connection to a third party font origin, and subset the font to the characters you actually use so the file is a fraction of the size. The goal is text that appears quickly, in roughly the right place, without a visible swap.

Handle: Audit a real page's images and fonts and produce a fix list naming, per asset: the format and size change, whether dimensions are reserved, the loading/priority attribute it should carry, and for fonts the value and whether to preload, self host, or subset.

Rung 5, Intermediate Bundle Size, Code Splitting, and Tree Shaking.

Cluster: JS as the most expensive byte (download, parse, compile, execute); bundle analysis; tree shaking and what defeats it; route and component level splitting; the bytes vs requests tradeoff; deferred cost is still cost.

JavaScript is uniquely expensive among the bytes a page loads. An image must only be decoded; a script must be downloaded, parsed, compiled, and then executed on the main thread, blocking everything else while it runs. So the discipline of shrinking JS pays twice, less network and less main thread work. The first skill is reading a bundle analyzer treemap to see where the weight actually lives: a heavyweight date or utility library, a monolithic dependency where a lighter one would do, an entire icon set imported for three icons, or the same dependency duplicated at two versions. You cannot optimize a bundle you have not looked at, and the treemap turns "the app is big" into a ranked list of specific culprits.

Two mechanisms shrink the bundle. Tree shaking removes exports nobody imports, but only when the bundler can statically prove they are unused, which requires ES modules, honest sideEffects metadata, and avoiding patterns (CommonJS require, namespace re export barrels, dynamic property access) that make the graph opaque. Code splitting breaks one big bundle into chunks loaded on demand: split by route with dynamic import so the homepage does not ship the checkout code, and split heavy below the fold widgets to their own chunks. The tradeoff is real, every split is a potential extra round trip, and past a point more requests cost more than the bytes they save. And a subtle trap: deferring code to a lazy chunk does not delete it; if the user reaches that route they still pay, so "small initial bundle" and "small total cost" are different wins.

Handle: Run a bundle analyzer on a real app, write a ranked list of the top weight contributors with a specific remedy for each (replace, tree shake, split, or remove), and split one route so its code no longer ships in the initial bundle, noting the before/after initial bundle size.

Rung 6, Intermediate Loading Strategy, Lazy, Preload, Prefetch, Priority.

Cluster: The resource hint family (preload, prefetch, preconnect, dns prefetch, modulepreload); the browser priority model and fetchpriority; over preloading as a failure mode; intent driven speculative loading; lazy load is not free.

By default the browser decides what to fetch and in what order using its own priority heuristics, and they are usually good, but on a page that matters you take deliberate control with resource hints. preload tells the browser to fetch a critical resource now that it would otherwise discover late (an LCP image referenced in CSS, a critical font), and you must get its as type and CORS mode right or the fetch is wasted or duplicated. prefetch fetches a resource for a likely next navigation at low priority, so the next page feels instant. preconnect and warm the connection to a third party origin (analytics, fonts, a payment iframe) before you actually request from it, hiding the handshake cost. modulepreload does the same for an ES module graph. Each is a scalpel; none should be applied by reflex.

The crucial intuition is that priority is zero sum. The browser has finite bandwidth and connections, so when you preload everything you demote the one thing that actually mattered, over preloading is a real and common regression, not a free safety net. The Fetch Priority API (/) lets you nudge the ranking directly. Beyond load time, you can speculatively prefetch based on user intent, on link hover, on viewport proximity, on a route predictor, to trade a little bandwidth for a much faster next interaction. And lazy loading, the inverse move, is not free either: it converts a byte you would have paid for during idle load into a round trip the user waits on at the moment of need, which is exactly why it belongs below the fold and never on the LCP element.

Handle: Design and document a loading strategy for one real page: list every resource hint you would add (with type and rationale), name the one or two things to preload and why, identify anything currently over preloaded, and specify one intent driven prefetch with its trigger.

Rung 7, Advanced Runtime Performance, Long Tasks, Re Renders, and INP.

Cluster: The single main thread; long tasks ( 50 ms) and input blocking; INP decomposed into input delay, processing, presentation; reading a flame chart; yielding and Web Workers; framework re render diagnosis; memoization as a costed tool.

Everything so far was about getting the page on screen; this rung is about keeping it responsive afterward, where INP lives. The main thread is a single queue that handles script, layout, paint, and user input. When a piece of JavaScript runs for more than about 50 milliseconds it is a "long task," and during it the browser cannot react to a tap, the input event waits in line. INP decomposes into three parts you must be able to tell apart: input delay (the main thread was busy when the user acted), processing time (your handler itself ran too long), and presentation delay (the resulting render was expensive). The diagnostic tool is the DevTools Performance flame chart: record an interaction, find the long task, and walk the call tree down to the function responsible, distinguishing script execution from a forced style/layout recalculation from paint.

INP is the sum of all three segments, a slow interaction can hide in any one of them.

The fixes follow from the diagnosis. To unblock the thread you yield: break a long task into chunks and hand control back to the browser between them (via scheduler.postTask, scheduler.yield where available, or older setTimeout/isInputPending patterns) so input can be serviced between slices; or move pure computation entirely off the main thread into a Web Worker. In a component framework the most common runtime cost is excessive re rendering, an unstable callback or object identity recreated each render, state placed too high so a whole subtree re renders on every keystroke, a list reconciled without stable keys. Memoization (memoized components, cached callbacks and values) is the tool, but it has its own cost and can make things slower when applied blindly; it is a deliberate fix for a measured problem, not a default sprinkle.

Handle: Profile a slow interaction on a real app, capture the flame chart, attribute the latency to input delay / processing / presentation, and ship a fix (a yield, a worker, or a re render reduction) with before/after interaction timing.

Rung 8, Advanced Rendering Cost, Layout, Paint, Composite, and Hydration.

Cluster: The style becomes layout becomes paint becomes composite pipeline; cheap (transform/opacity) vs expensive (width/top/shadow) animation; will change, content visibility, contain; layout thrashing and read/write batching; hydration cost; partial/progressive/selective hydration, islands, streaming SSR.

Below the JavaScript layer the browser runs a rendering pipeline, recalculate style, lay out geometry, paint pixels, composite layers, and which CSS property you touch decides how much of that pipeline reruns. Animating transform and opacity can be handled entirely by the compositor, off the main thread, which is why they are smooth; animating width, top, margin, or forces layout or paint every frame and stutters. You wield, and contain to give the browser permission to skip or isolate work, but each can backfire (too many hints cause a layer explosion that eats memory; on the wrong element hides nothing useful), so they are deliberate, measured tools. The signature main thread anti pattern here is layout thrashing: a loop that reads a layout property, writes a style, reads again, forcing the browser to synchronously recompute layout on every iteration. The fix is to batch all reads, then all writes.

Animating transform/opacity skips straight to composite; touching layout affecting properties reruns the whole pipeline every frame.

For server rendered apps there is one more cost that dominates INP and blocking time: hydration. The server sends HTML the user can see immediately, but the page is not usable until the JavaScript downloads and re attaches event listeners to that markup, and the bigger the app, the longer that dead window where taps do nothing. The architectural responses all aim to reduce or reorder this cost: partial and progressive hydration hydrate only what is needed and in priority order; selective hydration and an islands architecture hydrate independent interactive regions separately while leaving static content as plain HTML; streaming SSR sends the page in chunks so content and interactivity arrive progressively. You should be able to reason about which applies when, and that none is free, they trade complexity for a faster time to interactive.

Handle: Take one expensive animation or a janky scroll on a real page and rewrite it to stay on the compositor (or apply /contain correctly), fix one read after write layout thrash loop, and write a short note on whether the page's hydration model is the right one for its interactivity.

Rung 9, Expert Measurement, Field RUM, Lab Profiling, and Attribution.

Cluster: Instrumenting real users with the web vitals library and attribution; distributions and the 75th percentile; reconciling clean lab with failing field; controlled lab investigation (traces, interaction track, layout shift regions, coverage); first party vs third party attribution.

At this rung performance stops being intuition and becomes a measured loop. You instrument real users with the web vitals library, capturing LCP, INP, and CLS with their attribution data, which element was the LCP, which interaction was the worst INP and how its time split, which DOM node shifted and by how much, and you beacon that to an analytics pipeline. Now you debug from evidence: not "the page feels slow" but "the p75 INP regressed on the search route and the attribution points at the filter dropdown's change handler." You read field data as a distribution, not an average: the 75th percentile is the bar, but you watch the tail too, because a passing p75 can hide a miserable p95 that represents real, frustrated users on bad devices.

The expert move is reconciling the two worlds. A page can profile clean in the lab and still fail in the field, and you must be able to say why: the lab cannot see device diversity, real interaction sequences, warm cache return visits, third party variance, or genuine network conditions. So you run controlled lab investigations to reproduce what the field reported, DevTools Performance traces under CPU and network throttling, the interaction track to dissect a specific INP, layout shift regions to find the CLS culprit, the coverage tool to quantify unused CSS and JS, and you attribute the regression to your code versus a third party (isolating with request blocking when needed) so you fix the right thing or hand it to the right team.

Handle: Instrument a real app with the web vitals library including attribution, capture field data for a few days, pick the single worst real user metric, reproduce it in a throttled lab trace, and write a diagnosis that names the responsible element/interaction, whether it is first or third party, and the fix.

Rung 10, Master A Performance Culture That Holds the Line.

Cluster: Performance budgets from measured baselines enforced in CI; first party vs third party weight; prioritization by impact no reach no inverse effort; fast by construction systems; architectural levers (SSR/SSG/CSR/streaming, edge, server components, CDN); communicating in user outcomes; closing the field becomes fix becomes budget becomes field loop.

Individual fixes do not survive a growing team and a year of feature pressure unless the system defends them. A master sets performance budgets, on bundle size, on image weight, on the metrics themselves, grounded in measured baselines and real user thresholds rather than round numbers, and enforces them in CI so a regression fails a pull request before it reaches a user. The budget distinguishes weight you own from third party weight you can only negotiate, because gating a build on a marketing tag you cannot change just teaches the team to ignore the gate. Prioritization is a defensible formula, not the loudest voice: user facing impact no the reach of the affected route no the inverse of effort, so engineering time flows to the fix that moves the p75 for the most real people.

The deepest move is making the system fast by construction so performance does not depend on every engineer remembering every rule: an image component that cannot ship an unsized or unoptimized asset, route boundaries that code split by default, a font strategy baked into the design system. Above the code sit the architectural levers, server vs static vs client rendering, streaming SSR, server component models, edge rendering, CDN strategy, and you choose among them for what they do to the felt critical path, not for fashion. You communicate to non engineers in outcomes ("three of four visitors see the main content in under two and a half seconds"), you recognize when the bottleneck is actually backend latency or the network and hand it off rather than chasing it in the frontend, and you run the whole thing as a closed loop: measure the field, find the worst real experience, fix the mechanism, ship it behind a budget, and confirm the field actually moved.

Handle: Author a one page web performance program for a team covering: the budgets that gate CI and how their thresholds were derived from a baseline, the first party/third party policy, the fix prioritization formula, the two or three "fast by construction" guardrails you would build into the codebase, and how field measurement and CI gates close the loop quarterly, written to satisfy both an engineer staring at a failing build and a PM asking why a number moved.


Part 4. High Level Lesson.

Web Performance, Core Web Vitals & the Frontend Critical Path.

Web performance is the discipline of optimizing what a user actually feels, how fast a page paints, how quickly it answers a tap, whether it lurches under a thumb, not the number a tool prints. This is a ten level ladder: it climbs from naming which of three distinct harms a page inflicts, up through the browser's load sequence, the critical rendering path, images and fonts, JavaScript bundles, loading strategy, runtime responsiveness, rendering cost and hydration, field measurement, and finally the organizational systems that keep performance fast over time. After level 10 you should be able to look at a slow page and, within a minute, know which of a dozen mechanisms is the bottleneck, know which fix repays the effort, instrument real users to find the truth, and build a system so a whole team can't accidentally erode it.

Each level builds strictly on the last: you can't reason about loading strategy before you understand the critical path; you can't fix INP before you can read a flame chart; you can't run a performance culture before you can measure the field. Where a level names a specific numeric threshold or browser API, treat it as a pointer to verify against current web.dev/browser documentation, thresholds get recalibrated and APIs evolve.

How to use this lesson: Read it top to bottom once for the full arc, then use it as a reference you can ask me to go deeper on any level, term, or tradeoff, I have all ten levels loaded and can go as deep as you want on any one mechanism, walk through your own page's numbers, or drill a level's hands on exercise with you.

The 10 Level Map.

Level 1, What the User Feels.

Capability: Open a real page on a throttled connection or mid tier phone and, in plain words before touching any tool, name which of the three Core Web Vitals feels worst and the exact moment it happened.

Concepts in this level's cluster: the three Core Web Vitals as felt harms (LCP, INP, CLS); lab vs. field measurement; the 75th percentile; scores as summaries, not the thing itself.

Teaching.

There are three genuinely distinct ways a page can fail a person, and you need names for them before any mechanism matters. Largest Contentful Paint (LCP) is the loading harm: the largest image or text block visible in the viewport takes too long to finish rendering, and the user stares at blankness or a spinner. It is not about the first pixel or a logo, it's about the thing the user actually came for. The LCP candidate can change as the page loads (an image can supersede a paragraph as "largest"), and LCP freezes the instant the user interacts, because after that the loading experience is effectively over from a UX standpoint.

Interaction to Next Paint (INP) is the responsiveness harm: the latency from a discrete interaction, a tap, click, or keypress, to the next visual update the browser presents in response. It is reported as the worst (with light statistical trimming) interaction across the whole visit, not just the first one, this is why INP replaced the older First Input Delay (FID) metric, which only measured the first interaction and missed pages that degrade as more script runs later in the session. The felt harm is the frozen button feeling: you tapped and nothing happened.

Cumulative Layout Shift (CLS) is the stability harm, not a duration but an accumulation of unexpected movement of already painted content: an image placeholder that expands late, an ad that pushes a paragraph down, a cookie banner that appears over the button you were about to tap. CLS accumulates across the entire session, not just load, and the worst version is a shift that lands right as your finger descends, so you tap the wrong thing.

Why these three and not a dozen others (TTFB, FCP, TBT, TTI)? Because they map to three genuinely distinct perceptual events, "has the thing I came for appeared," "does it respond when I touch it," "does it stay where I can act on it", and a blended average would hide which promise is being broken. Every other metric you'll encounter (TTFB, FCP, TBT) is a diagnostic that helps explain a bad CWV; the three vitals are the scoreboard.

Two more foundational ideas. First, lab vs. field: lab data is one synthetic, controlled, repeatable load (Lighthouse, WebPageTest), like a flight simulator, useful for reproducing and debugging, but nobody real ever experienced it. Field data (Real User Monitoring, RUM) is real visitors' real devices and conditions, aggregated over time, the black box recorder, the ground truth. They will disagree, and when they do, field wins, a great lab score with a failing field score means your lab conditions don't reflect what your real users experience, not that the field data is wrong.

Second, the 75th percentile (p75): Core Web Vitals are judged not by average but by the 750th fastest of 1000 sorted visits, at least three of four real visits must be "good." This forces you to optimize a distribution, not a typical case; a page fast for 900 users and terrible for 100 doesn't get to average those away. Watch p95/p99 too, a passing p75 can hide a genuinely miserable tail.

Finally: a single performance score (a Lighthouse number, a letter grade) is a summary, an alarm, not a diagnosis. Two pages can share a score while feeling opposite: one snappy but slow to arrive, one instant but freezes on tap. Always drill into the three individual vitals.

Prove it: On a throttled connection or mid tier phone, interact with a real page and write a paragraph, before opening any measurement tool, naming which vital felt worst and the exact moment you felt it.

Level 2, The Page Load Story.

Capability: Narrate what happens between a URL request and visible content; read a network waterfall and identify the HTML document, CSS, scripts, and images with their rough order.

Concepts in this level's cluster: request to paint; HTML as a stream; DOM and CSSOM to render tree to layout to paint; TTFB; the network waterfall.

Teaching.

A page assembles in a strict sequence, and every optimization boils down to one of two moves: get an important byte here sooner, or make the browser do less work before it can paint. It starts with Time to First Byte (TTFB), the gap between the browser sending the HTML request and the first byte of the response arriving. Inside that gap: DNS resolution, TCP handshake, TLS negotiation, and server processing time, all four are backend/network concerns, not frontend ones. A long flat gap at the start of a waterfall before anything else happens is slow TTFB, and no amount of bundle optimization fixes it.

Once the first byte lands, HTML is parsed as a stream, not a file, the parser works top to bottom building the DOM incrementally as bytes arrive, discovering resources as it goes. A preload scanner races ahead of the main parser, reading raw HTML bytes to kick off fetches for, and early, its blind spot is anything injected by JavaScript after the fact, since it only sees raw HTML bytes, not the results of script execution.

Stylesheets build the CSSOM in parallel. The browser will not combine DOM and CSSOM into a render tree, and therefore will not paint anything, until all applicable stylesheets are downloaded and parsed. This is why CSS is render blocking: the browser refuses to show a flash of unstyled chaos, so it waits. The render tree contains only elements that will actually display ( nodes excluded). From the render tree, layout (reflow) computes every element's position and size, expensive because element sizes are interdependent, a parent's width can ripple into every child. Paint rasterizes styled elements into pixel layers; composite (typically on the GPU) assembles those layers into the final frame, transform/opacity changes can happen here without touching layout or paint, which is why they're cheap.

Synchronous tags interrupt this whole sequence: because a script might call document.write and rewrite the DOM mid parse, the browser stops parsing entirely, fetches, executes, and only then resumes. async and defer loosen this: both download in parallel with parsing, but async executes immediately on arrival (any order), while defer waits for parsing to finish and preserves source order.

The network waterfall is the literal receipt of this sequence: one horizontal bar per request, offset by start time, colored by phase (DNS, connect, TLS, waiting/TTFB, download). Two shapes to recognize immediately: a long flat gap at the start (slow TTFB, a backend problem) and a staircase where each request only starts after the previous finishes (a request chain, e.g., CSS that s more CSS), each link in a chain is a full round trip that cannot overlap with anything else.

Prove it: Record a network waterfall for a real page; annotate it to label the HTML document, render blocking CSS, each script (sync/async/defer), and the LCP image, marking where TTFB ends and parsing begins.

Level 3, Render Blocking and the Critical Path.

Capability: Identify every render blocking resource on a page and shorten the critical rendering path deliberately.

Concepts in this level's cluster: why CSS blocks rendering; why sync scripts block parsing; async vs. defer; the critical rendering path; request chains; inlining and deferring.

Teaching.

The browser makes two blocking commitments. First: no paint without styles, every stylesheet the browser discovers with no media attribute (or a matching one) is render blocking, because the render tree needs a complete CSSOM. The media attribute is an underused escape hatch: still downloads but never blocks screen rendering, and the same trick works for breakpoint specific CSS via.

Second: no parsing past a sync script. A with no async/defer halts the parser completely because it might call document.write. Worse, a sync script in the must also wait for all preceding stylesheets to finish (in case it queries computed styles), so the delays are additive: CSS download becomes CSS parse becomes script download becomes script execution becomes parse resumes becomes DOM complete becomes render tree becomes layout becomes paint, one long unbreakable chain.

defer and async are the two release valves. defer: download in parallel, execute after parsing completes, preserve source order, the right default for almost all application scripts, since they typically depend on the DOM and on each other executing in order. async: download in parallel, execute the instant it arrives regardless of order, correct only for genuinely independent tags like analytics pixels. Using async on ordered application scripts causes intermittent race condition bugs that vary with network timing.

The critical rendering path is the minimal chain of resources, the HTML document, every render blocking stylesheet, every sync script in the head, that must arrive and process before first meaningful paint. Shortening it means two things: fewer blocking resources, and smaller ones. Three concrete moves:
Inline critical CSS, the small slice (5 15KB) needed for the above the fold view, placed directly in a tag so there's no extra round trip; load the rest with a preload then swap pattern ( with a fallback). The tradeoff: inlined CSS can't be cached separately, so keep it small, inlining 40KB "critical" CSS is a sign your extraction is too broad.
Defer or async everything else, audit every script tag and ask whether it needs the DOM ready (defer) or is truly independent (async); a sync script in the head with no attribute is almost always wrong.
Flatten request chains, CSS is the classic offender: the browser can't discover typography.css until it's fetched and parsed main.css, and the preload scanner can't see into s at all. Merge at build time or use parallel tags instead. The same pattern (a script that fetches config, which fetches the real script) appears in JS.

The preload scanner's blind spot matters here too: resources injected by JavaScript (, a JS rendered ) are invisible to it, the fix is either putting the resource in server rendered HTML or explicitly adding a.

Prove it: For a real page, list every render blocking resource and its place in the critical path, then write a concrete plan, inline critical CSS, defer the rest, fix script attributes, flatten one request chain, naming the expected effect on first paint for each change.

Level 4, Images and Fonts, the Heavy Bytes.

Capability: Audit a real page's images and fonts and produce a per asset fix list.

Concepts in this level's cluster: modern image formats; correct sizing and srcset/sizes; reserving space to prevent CLS; lazy loading and fetchpriority; font display, preloading, self hosting, subsetting.

Teaching.

Images and fonts carry most of a page's weight, and each has a small repertoire of high leverage fixes. For images: prefer WebP or AVIF over JPEG/PNG for photographic content (AVIF generally compresses hardest, WebP has broader legacy support), but keep PNG/WebP lossless for logos, sharp UI screenshots, and anything needing transparency or pixel precise edges, where lossy artifacts show. Size the asset to its actual display slot, accounting for device pixel ratio (DPR), a 400 CSS pixel slot on a 2 no retina display wants an 800 physical pixel image, not 400 and not 3000. srcset/sizes let the browser pick the right variant per device: srcset lists width candidates, sizes tells the browser how wide the slot actually is at each breakpoint (without sizes, the browser assumes 100vw and grabs the largest candidate, defeating the point). extends this for art direction (different crops per breakpoint) and format negotiation via with a final fallback.

Always reserve space, width/height attributes or CSS, so the browser holds the layout slot before the image arrives; skipping this is one of the two primary causes of CLS (images shipped without dimensions push content around when they load).

Priority tools: defers offscreen images so they don't compete with on screen content for bandwidth, safe and free for anything below the fold. But never apply it to the LCP image: doing so tells the browser to wait until the user scrolls near it before even requesting it, directly delaying the metric the page is measured on. This is one of the most common self inflicted wounds in web performance. The opposite treatment for the LCP image: nudges it up the browser's internal priority queue, and if it's referenced somewhere the preload scanner can't see (a in CSS, a JS rendered ), a in the head is the stronger signal. Preloading more than one or two images is almost always a regression, since every preload competes with the others.

Fonts cause two distinct harms. Flash of Invisible Text (FOIT): the browser hides text entirely (often for 3 seconds by default) while a web font downloads, devastating for LCP if the LCP element is text. Flash of Unstyled Text (FOUT): fallback text shows immediately, then swaps to the web font when it arrives, which can shift layout if the fallback and web font have different metrics. is the control knob: block (FOIT, avoid), swap (nearly always visible text, swap induced shift possible, the pragmatic default), fallback (short block, short swap window, then commit to fallback for the session), optional (browser decides based on network conditions, zero CLS risk, but the web font may never show on a given visit).

Three cost cutters beyond: preload the one or two critical fonts (the browser only discovers after parsing CSS, which can be late), always with crossorigin, even for same origin fonts, because fonts fetch in anonymous CORS mode and a mismatched preload causes a silent duplicate fetch; self host instead of a third party font CDN to eliminate an entire DNS+TCP+TLS round trip (use preconnect if you must stay third party); and subset the font file to only the glyphs your page actually uses, cutting a full character set down to what an English page (for example) really needs.

Prove it: Audit a real page's images and fonts and produce a fix list naming, per asset: the format/size change, whether dimensions are reserved, the loading/priority attribute, and for fonts the font display value plus preload/self host/subset decisions.

Level 5, Bundle Size, Code Splitting, and Tree Shaking.

Capability: Read a bundle analyzer, remediate the top weight contributors, and split at least one route out of the initial bundle.

Concepts in this level's cluster: JS as the most expensive byte (download, parse, compile, execute); bundle analysis; tree shaking and what defeats it; route and component level splitting; the bytes vs requests tradeoff; deferred cost is still cost.

Teaching.

JavaScript carries four distinct costs, download, parse, compile, execute, and unlike an image (which only needs decoding, off the main thread), all four of the JS costs after download happen on the main thread, competing directly with user input. A 200KB image and a 200KB JS file cost the same over the wire, but the JS file also has to be parsed into an AST, compiled (JIT engines start with fast unoptimized interpretation, then recompile hot paths), and executed, and a file that parses in 10ms on your MacBook can take 60 80ms on a median phone. Compression (gzip/Brotli) only helps the download number; parse/compile/execute scale with uncompressed size, which is why "gzip size" alone is a misleading budget unit.

A bundle analyzer treemap turns a vague "the app is big" into a ranked list: rectangle area = module weight. Four patterns to look for: a heavyweight monolith (a date/utility library imported wholesale, often with unused locale data); a lighter alternative ignored (a smaller library or a native platform API covering the same need); an entire icon library imported for three icons (often via a barrel file defeating tree shaking); and a duplicated dependency (two versions of React or lodash from conflicting semver resolutions).

Tree shaking is dead export elimination via static analysis of the import graph, the bundler traces what's reachable from the entry point and drops the rest. It needs three things to work: ES modules (not CommonJS require, which is dynamically evaluated and opaque to static analysis); honest sideEffects metadata in package.json ( tells the bundler it's safe to drop unused modules; without it the bundler must conservatively assume every module might do something on import); and named imports of specific members, not namespace imports  or dynamic property access, both of which force the bundler to keep everything. Barrel files, an index.js re exporting an entire directory, are a classic silent defeater: importing one component through a barrel can pull in the whole re exported set if sideEffects isn't accurate.

Code splitting goes further than tree shaking: it physically separates code into chunks loaded on demand via dynamic import. Route level splitting is the highest leverage form, a homepage visitor shouldn't ship the checkout flow's code. Component level splitting targets heavy below the fold widgets (a rich text editor, a charting library). Vendor/runtime chunk separation is a caching play: isolating rarely changing dependencies (React, the router) into their own chunk means a deploy that only touches app code doesn't invalidate the vendor cache for returning visitors.

The bytes vs requests tradeoff is real: each lazy chunk is an extra HTTP request, and past a point, splitting granularity costs more in round trips than it saves in bytes, a rule of thumb is that a split saving under 20 30KB from the initial bundle should be verified, not assumed, to be a net win.

The most missed conceptual point: a small initial bundle is not a small total cost. Code moved to a lazy chunk isn't deleted, a user who reaches that route still pays the full parse/compile/execute cost, just later. There are two separate, real wins here (users who never reach the route pay nothing; users who do reach it pay after the page is already interactive, which is less harmful) but neither substitutes for shrinking the code itself. Measure per route bundle size for your critical routes, not just the initial chunk.

Prove it: Run a bundle analyzer on a real app, produce a ranked top weight contributors list with a specific remedy per item (replace/tree shake/split/remove), and split one route out of the initial bundle, noting before/after initial bundle size.

Level 6, Loading Strategy: Lazy, Preload, Prefetch, Priority.

Capability: Design a deliberate loading strategy for a page instead of accepting the browser's default heuristics uncritically.

Concepts in this level's cluster: the resource hint family (preload, prefetch, preconnect, dns prefetch, modulepreload); the browser priority model and fetchpriority; over preloading as a failure mode; intent driven speculative loading; lazy load is not free.

Teaching.

The browser's default priority model is usually right: the document is highest, render blocking CSS is high, images are medium low, async scripts and prefetched resources are low. It breaks down in three specific cases: an LCP image hidden in a CSS (invisible to the preload scanner until the CSSOM is built); a critical web font discovered late via; and an LCP competing with lower priority scripts and tags that happen to crowd it out. These are the cases worth manual intervention, everything else, leave alone.

preload fetches a critical resource now, before the parser would naturally discover it. The as attribute is load critical, not decoration: it sets the right priority, the right Accept header, and lets the browser match the preload to the eventual fetch, mismatch the as (or omit crossorigin for fonts) and you get a wasted duplicate fetch. Best targets: the LCP image when it's CSS referenced, a critical font, or a critical JS chunk in a code split app. Preloading something the preload scanner already finds in raw HTML (, a normal ) is redundant.

prefetch fetches a resource for a likely next navigation at the lowest priority, using idle bandwidth so the next page feels instant, appropriate for navigation level assets backed by real analytics evidence ("80% of cart sessions go to checkout"), not for speculatively downloading the whole app.

preconnect warms DNS+TCP+TLS to a third party origin ahead of the real request, hiding a handshake that can cost 200 500ms on mobile, cap this at two or three high confidence origins (font CDNs, your main analytics origin) since each one allocates real OS socket/TLS resources; more than that and idle warm connections cost more than they save (they also expire after a few idle seconds). is the cheaper cousin, DNS resolution only, appropriate for origins you're less certain you'll need.

modulepreload is preload for ES modules with a bonus: it recursively fetches and parses the module's entire static import graph, avoiding serial round trips that a plain preload (bytes only, no import resolution) wouldn't prevent.

/ nudges a resource's rank directly without changing what or when it's fetched, the canonical use is on the LCP, since images default to medium low priority. Apply it to at most one or two elements; applying it to ten defeats the purpose since priority is meaningful only relative to what it's competing against.

The single most important, and most often violated, principle: priority and bandwidth are zero sum. The browser has finite simultaneous connection slots. Preloading five resources when only one mattered creates four phantom emergencies crowding out the real one. The diagnostic: if you preload the LCP image and LCP doesn't improve (or worsens), you likely have over preloading elsewhere. Treat resource hints as a tight budget, roughly two or three meaningful preloads before returns invert.

Intent driven speculative loading sharpens plain prefetch with behavioral evidence: hover triggered prefetch (a 100 200ms dwell window before click is enough to fire a fetch), viewport proximity prefetch (an IntersectionObserver on nav links), or route predictors based on observed navigation patterns. The Speculation Rules API is a native declarative direction for this, check current browser support before relying on it.

Finally, lazy loading is not free: it converts an idle time background byte into a round trip the user waits on at the moment of need. Correct for images genuinely below the fold; catastrophic on the LCP element, where the browser's un annotated default (eager) was already correct.

Prove it: Document a loading strategy for one real page: every resource hint you'd add (with as type and rationale), the one or two things to preload and why, anything currently over preloaded, and one intent driven prefetch with its trigger.

Level 7, Runtime Performance: Long Tasks, Re Renders, and INP.

Capability: Profile a slow interaction, attribute its latency correctly, and ship a targeted fix.

Concepts in this level's cluster: the single main thread; long tasks ( 50ms) and input blocking; INP decomposed into input delay, processing, presentation; reading a flame chart; yielding and Web Workers; framework re render diagnosis; memoization as a costed tool.

Teaching.

Everything before this level was about getting pixels on screen; this level is about staying responsive afterward, where INP lives. The browser runs one main thread for JavaScript execution, style recalculation, layout, paint, composite, and input handling, this isn't a fixable design flaw, it's a consequence of the DOM not being thread safe, so the browser deliberately gives JS exclusive access and pays for it with a single serial queue. A long task, roughly 50ms of continuous main thread occupation, means the browser cannot service a tap during that window; the input isn't dropped, but the delay before its handler even starts is the task's full duration. The 50ms threshold comes from wanting headroom within a 100ms window that still feels instant to a human.

INP decomposes into three parts, and confusing them wastes days: input delay (the main thread was busy with something else, a long task, an unintended microtask chain, a recurring timer, when the user acted; fixed by chunking background work and deferring third party init, not by touching the handler itself), processing time (how long the handler itself ran once it started; fixed by chunking the handler's own work or offloading it), and presentation delay (the render triggered by the interaction, style recalc, layout, paint, composite, after the handler finished; this is where you cross into Level 8's territory of rendering pipeline cost). A handler can be a blazing 3ms and still produce a terrible INP if it triggers an expensive style recalc across ten thousand nodes.

The flame chart in DevTools Performance is the diagnostic tool: record the interaction, find the long task (marked with a red corner triangle), and walk down the call tree looking for the widest leaf level bar, that's your culprit. Color coding matters: yellow is JS execution, purple is style/layout, green is paint/composite. Mostly purple long tasks mean the bottleneck isn't your JS at all, it's rendering work (Level 8's fix). The Interactions lane shows each discrete interaction's input delay/processing/presentation breakdown directly.

Two fix families for the JavaScript side. Yielding: break a long task into slices, handing control back to the browser's scheduler between them so queued input gets serviced, is the classic imprecise version; scheduler.postTask adds explicit priority levels (, background); is the newer, cleanest explicit yield point (verify support before relying on it); isInputPending lets you skip unnecessary yields when nothing is actually contesting the thread. Yielding doesn't delete work, it interleaves it with input handling. It's the right fix for long processing time or for a background task blocking input. Web Workers: for computation that's both expensive and doesn't need DOM access (sorting/filtering large datasets, JSON parsing, search indexing, crypto), move it entirely off the main thread via postMessage/onmessage, the main thread stays fully free the whole time. The catch: workers cannot touch the DOM at all, so any DOM writes still have to happen on the main thread after the worker hands back a result; use Transferable objects (like ArrayBuffers) for large payloads to avoid a serialize and copy cost.

In component frameworks, excessive re rendering is the other major runtime cost driver: unstable callback/object identity (a function or object literal recreated inline every render defeats React.memo on a child, since the reference changed even though behavior didn't, fixed with useCallback/useMemo, but only after measuring the cost is real), state placed too high (a state update near the tree's root re renders the whole subtree beneath it, move state down to its actual consumer), context churn (a new context value object every render re renders every consumer), and lists without stable keys (forces the reconciler to destroy and rebuild DOM nodes that merely moved position, instead of reusing them). Memoization is the tool for diagnosed re render cost, not a default: every memoized component pays a shallow comparison cost on every parent render, and blanket applying it to trivial components can make things slower than no memoization at all. Profile first (React DevTools Profiler names the exact component and the exact changed prop), memoize precisely, re profile to confirm.

Prove it: Profile a slow interaction on a real app, capture the flame chart, attribute the latency to input delay/processing/presentation, and ship a fix (yield, worker, or re render reduction) with before/after interaction timing.

Level 8, Rendering Cost: Layout, Paint, Composite, and Hydration.

Capability: Rework an expensive animation to stay on the compositor, fix a layout thrashing loop, and judge whether a page's hydration model fits its interactivity.

Concepts in this level's cluster: the style becomes layout becomes paint becomes composite pipeline; cheap (transform/opacity) vs. expensive (width/top/shadow) animation; will change, content visibility, contain; layout thrashing and read/write batching; hydration cost; partial/progressive/selective hydration, islands, streaming SSR.

Teaching.

Below the JavaScript layer, the browser runs a four stage pipeline, and which CSS property you touch decides how far back in it the browser must restart. Recalculate style resolves computed values from CSS rules, generally fast unless selectors or the DOM are huge. Layout (reflow) computes every box's position and size, expensive because sizes cascade (a parent's width change can ripple through every descendant), and it's the stage JavaScript can force to run synchronously mid script. Paint rasterizes styled elements into pixel layers, cost scales with painted area and effect complexity (gradients, blur). Composite assembles layers on the GPU, handling translation/rotation/scale/opacity as cheap matrix math without touching pixel data.

The practical map: properties like width, height, top, left, margin, padding, display, trigger layout, the most expensive tier, since they can cascade to ancestors and siblings. Properties like color, trigger paint but skip layout. transform (translate/scale/rotate), opacity, and (with restrictions) filter can be handled compositor only, off the main thread entirely, on the GPU. This is why an element animating with transform glides at 60fps even while the main thread is buried in unrelated work, while the same motion done via left stutters the instant any script runs, because left forces layout on the main thread that's currently busy.

promotes an element to its own compositor layer before an animation starts, avoiding first frame jank, but it's a cost, not a free upgrade: apply it narrowly and only shortly before an actual animation, then remove it, because every promoted layer consumes GPU memory, and blanket application across many elements causes layer explosion, GPU memory exhaustion that forces a fallback to slower software rendering, which is worse than never using the hint. lets the browser skip layout/paint entirely for off screen subtrees, powerful on long pages, but it requires as a placeholder (otherwise skipped elements collapse to zero height and the scrollbar goes wild), and it must never be applied to above the fold or LCP candidate content, where it can actively delay the metric it's supposed to help nothing with. contain (layout, paint, or strict) declares an isolation boundary around a subtree so internal changes don't force recalculation of the rest of the page, valuable for independent, repeated components like cards or chat bubbles.

Layout thrashing is one of the most damaging, invisible JS performance bugs: the browser normally batches pending style writes and runs layout once before paint, but any JS read of a layout property (offsetHeight, getBoundingClientRect, scrollTop) forces an immediate flush of pending writes and a synchronous recalculation, because the read must return an accurate answer right now. Interleaving reads and writes in a loop  turns one layout pass into N forced synchronous reflows. The fix is always the same: batch all reads first, collect the values, then perform all writes second, reducing N forced reflows to zero (or one).

Hydration is the SSR specific cost: the server ships HTML the user can see immediately, but the page isn't usable until the client JS bundle downloads, parses, executes, walks the whole server rendered DOM, and attaches event listeners. The dead window between paint and hydration completion, where the page looks interactive but responds to taps with silence, is a major source of poor INP and high Total Blocking Time; a bigger bundle and a more complex component tree both widen this window. Architectural responses each trade complexity for a shorter or reordered version of this cost: partial hydration hydrates only genuinely interactive components, leaving static markup as plain HTML; progressive hydration hydrates in priority order over time rather than all at once; selective hydration defers a component's hydration until the user actually interacts with it (introducing a small first interaction delay in exchange for never paying the cost at all for components never touched); islands architecture treats most of the page as static HTML with independently hydrated interactive "islands" (best for content heavy sites with well defined, mostly independent interactive regions, the constraint being that islands don't share state directly); streaming SSR changes the delivery model, sending HTML in chunks so the browser can start parsing and hydrating the first pieces while the server computes later ones. None is free, and none substitutes for shrinking the bundle in the first place, streaming improves when content arrives, not how much JS eventually has to execute.

Prove it: Rework one expensive animation or a janky scroll to stay compositor only (or correctly apply /contain), fix one read after write layout thrash loop by batching, and write a short note judging whether the page's hydration model fits its interactivity profile.

Level 9, Measurement: Field RUM, Lab Profiling, and Attribution.

Capability: Instrument real users, find the single worst real metric, reproduce it in a controlled lab trace, and diagnose it down to a specific element/interaction and its owner.

Concepts in this level's cluster: instrumenting real users with the web vitals library and attribution; distributions and the 75th percentile; reconciling clean lab with failing field; controlled lab investigation (traces, interaction track, layout shift regions, coverage); first party vs. third party attribution.

Teaching.

At this level, performance stops being intuition and becomes a measured loop, and the sequence matters: field first, then lab, never the reverse. Real User Monitoring (RUM) instruments actual visitor sessions across the full diversity of real devices, networks, and interaction sequences your lab can never script. Google's web vitals library captures LCP, INP, and CLS using the same logic Chrome uses internally, so your numbers are comparable to CrUX/PageSpeed Insights; a basic integration registers onLCP/onINP/onCLS callbacks that fire a name/value/rating/id object per metric.

The real power is the attribution build, which turns "LCP is 3.8s" into a diagnosis. LCP attribution decomposes into timeToFirstByte, resourceLoadDelay (often the preload scanner missing a dynamically injected resource), resourceLoadDuration, and elementRenderDelay (often main thread contention), these four sum to the total and each points at a different fix. INP attribution names the interactionTarget element plus the input delay/processing/presentation breakdown and the longAnimationFrameEntries, the actual scripts running during the delay, including third party ones. CLS attribution names the largestShiftTarget node, its value, and whether the shift happened during load or later.

Correct beaconing matters: metrics that finalize at session end (INP, CLS) must ship via on visibilitychange turning, not unload (unreliable on mobile) and not a blocking fetch (which can be cancelled on navigation and can block the back forward cache). Keep the callback itself lean, no heavy serialization or DOM reads inside it, or your instrumentation becomes a contributor to the very metric it measures.

Read field data as distributions, not averages: an average LCP of 2.2s could mean everyone gets 2.2s or 90% get 1.5s while 10% get 7s, radically different experiences, identical average. p75 is the pass/fail bar; watch p95/p99 as health indicators for the tail, since a passing p75 can coexist with a catastrophic tail affecting your slowest devices and networks. Slice by dimension, route, device class, country, first visit vs. return visit, because a global p75 blends distinct bottlenecks into a meaningless composite.

The central expert skill is reconciling clean lab, failing field. A lab run structurally cannot see: device diversity (a 4x CPU throttle on a fast dev machine isn't the same as a genuinely low end device, especially regarding GC pauses and thermal throttling); real interaction sequences (users click while a background fetch is still running, resize mid animation, contention patterns a scripted test never produces); warm cache return visits (a lab run is always cold cache); third party variance (CDN latency by region and time of day); and genuine bursty network conditions (packet loss causing TCP retransmits that a smooth throttle preset can't reproduce). None of this means distrust the lab, it means the lab's correct role is reproduction and diagnosis of a field failure you already know about, not evidence collection.

Controlled lab investigation follows a protocol once field data gives you a hypothesis: throttle CPU/network to match the affected slice, record a Performance trace of the exact named interaction, read the Interactions lane's breakdown, walk the flame chart for the responsible long task, check layout shift regions for a named CLS culprit, and use the Coverage tool to quantify unused CSS/JS (a file with 70 90% unused code is a splitting/removal candidate, especially relevant when elementRenderDelay is large, meaning the main thread was busy parsing/compiling JS during what should have been paint time).

Finally, first party vs. third party attribution decides who fixes what: the longAnimationFrameEntries name which scripts contributed to a long frame, and you can confirm the split empirically by running a baseline trace, then a second trace with all third party URL patterns blocked (via DevTools URL blocking or Lighthouse's blockedURLPatterns), and comparing. Teams frequently discover a single vendor script accounts for the majority of their INP budget, a finding no amount of first party optimization would have surfaced.

Prove it: Instrument a real app with the web vitals library including attribution, capture a few days of field data, pick the single worst real user metric, reproduce it in a throttled lab trace, and write a diagnosis naming the responsible element/interaction, whether it's first or third party, and the fix.

Level 10, A Performance Culture That Holds the Line.

Capability: Author a one page performance program that survives a growing team and a year of feature pressure without your continued intervention.

Concepts in this level's cluster: performance budgets from measured baselines enforced in CI; first party vs. third party weight; prioritization by impact no reach no inverse effort; fast by construction systems; architectural levers (SSR/SSG/CSR/streaming, edge, server components, CDN); communicating in user outcomes; closing the field becomes fix becomes budget becomes field loop.

Teaching.

Individual fixes are plants; this level builds the fence. A performance budget is an enforced upper limit on a measurable quantity, and "measurable" is doing real work, a budget you can't check automatically is a wish. Budget two kinds of quantities: proxy metrics (initial JS size, image weight, lab LCP, Total Blocking Time, cheap to measure in CI without real users) and field metric thresholds (actual p75 LCP/INP/CLS, which can't gate a PR since they only exist after users have loaded the shipped code, but can trigger an investigation ticket when crossed). Budgets must be derived from a measured baseline, not a round number: if your CI measured LCP baseline is 1.8s with ±0.12s run to run variance, a threshold of catches real regressions without firing on noise; a round "2.5s" catches nothing real, and a round "1.85s" fires on noise and teaches the team to ignore the gate.

CI gates compare a measurement against budget and, critically, fail the PR, not just report. Roll out in two severities: warn (visible but non blocking) for the first four to eight weeks while you calibrate for tool variance false alarms, then error (blocking) once a budget has proven stable. The single most common CI gate failure mode is gating on third party weight, a marketing team's new analytics tag pushes total payload over budget, an unrelated feature PR gets blocked, an exception gets created, and within months every gate has an exception and the team routes around the whole system. The fix: gate first party weight (your code, your images, your fonts, you own it, error severity) separately from third party weight (analytics, chat widgets, ad tags, tracked and reported on a cadence, escalated as a negotiation with the owning team, never blocking an unrelated PR). The same first party/third party split applies to field regressions: if attribution shows a slow TTFB is a backend database problem, hand it to backend with the data rather than chasing it with frontend tricks.

Prioritization should be a defensible formula, not the loudest voice or the most exciting ticket: Score = User Facing Impact no Reach no Inverse Effort. Impact is how much a fix moves the field p75 for the primary metric on the affected route (requires Level 9's measurement to even calculate); Reach is the fraction of real traffic hitting that route (from analytics, not guesses); Effort as the denominator means a fast, moderate win beats a slow, larger win, because the freed time compounds into the next fix. Writing this down converts "this is strategically important" from an override into an input, strategic importance increases Reach, backed by data.

The deepest, most durable move is fast by construction: design the system so the wrong choice is harder to make than the right one, rather than relying on every engineer remembering every rule. Concrete guardrails: an component that requires explicit width/height and auto applies / correctly, so unsized or unoptimized images become structurally impossible; a routing layer that code splits every route by default, so a new route can't accidentally land in the initial bundle without an explicit opt out; a font strategy centralized in the design system (correct, subsetted, self hosted, preloaded) so adding a typeface automatically gets the right treatment; and lint rules against barrel file imports, so tree shaking can't be silently defeated. None of these are free to build, but each pays out forever without requiring the performance expert to be in the room.

Above the code sit architectural levers, chosen for what they do to the felt critical path, not for fashion: CSR has the longest critical path (blank shell, then JS fetches and renders content); SSR puts real content in the initial HTML (faster LCP, higher TTFB, but introduces hydration cost that can hurt INP); SSG pre renders at build time for the best possible TTFB and LCP when content doesn't vary per request; streaming SSR sends HTML in chunks so early sections paint (and can hydrate) while later ones are still computing server side; server components ship zero client JS for components that don't need interactivity, cutting both bundle size and hydration cost directly; edge rendering moves server compute physically closer to users, cutting the latency portion of TTFB. None is universally "better", SSG isn't superior to SSR in the abstract, it's superior for content that doesn't vary per user.

Mastery includes knowing the frontier, recognizing when a regression is not yours to fix. If field attribution shows p75 TTFB dominated by server processing time while median network RTT is trivial, that's a backend problem no frontend optimization touches; hand it off with the data rather than burning cycles chasing it.

Communicate in user outcomes, not metrics: "our Lighthouse score went from 67 to 84" motivates nobody outside engineering; "three of four visitors now see the main content in under two and a half seconds" does. Translate every percentile into a fraction of real people and every millisecond into a felt experience.

Finally, this is a closed loop, run on a cadence (quarterly is reasonable), not a one time setup: measure the field and find the worst real experience; find the mechanism via attribution and lab reproduction; fix the mechanism and ask what guardrail would have prevented it, building that guardrail too; ship the fix behind a budget derived from the new baseline; confirm the field actually moved after enough time has passed; and re tighten the budget to the improved baseline so the gate stays sensitive as the product gets better. A budget that never tightens as the product improves eventually catches nothing real.

Prove it: Author a one page web performance program covering the CI gating budgets and how their thresholds were derived from a baseline, the first party/third party policy, the fix prioritization formula, two or three fast by construction guardrails, and how field measurement and CI gates close the loop quarterly, written to satisfy both an engineer staring at a failing build and a PM asking why a number moved.

Glossary.
aspect ratio, CSS property (or derived from width/height attributes) that reserves an image's display space before load, preventing the layout shift that occurs when a late image pushes content around.
async, script attribute: downloads in parallel with parsing, executes the instant it arrives regardless of order; suited to independent third party tags.
Attribution data, diagnostic detail attached to a web vitals metric naming which element/interaction/node was responsible and how its time split.
Barrel file, an index module re exporting many sibling modules; importing through it can pull in the whole set and defeat tree shaking.
Beacon (sendBeacon), browser API for sending performance data to analytics in the background without blocking page unload.
blockedURLPatterns, a DevTools/Lighthouse mechanism for blocking URL patterns during profiling, used to isolate third party cost.
Browser priority model, the browser's internal heuristics ranking resource fetches given finite bandwidth; document and CSS highest, images medium low, async scripts low.
Bundle / Bundle analyzer (treemap), the bundler's combined JS output (initial + lazy chunks); a treemap visualizes module weight as rectangle area to find specific culprits.
CDN, geographically distributed servers caching/serving assets near users, cutting latency.
CI gate, a continuous integration check that fails a PR when a performance budget is exceeded.
Client Side Rendering (CSR), the server sends a near empty shell; the browser builds the page via JS. Longest felt critical path.
Code splitting, dividing a bundle into on demand chunks, typically via dynamic import.
CommonJS, the require/module.exports module system; dynamic nature defeats static analysis tree shaking.
Compositor only animation, animating transform/opacity so work stays on the compositor thread, off the main thread.
contain, CSS property declaring a subtree's isolation boundary so internal changes don't invalidate the whole page.
content visibility, CSS property skipping rendering work for off screen subtrees; paired with; wrong on always visible elements.
Core Web Vitals (CWV), LCP, INP, CLS: Google's three user centric metrics, each mapping to a distinct felt harm.
CPU and network throttling, DevTools settings simulating slower devices/connections to bring a lab trace closer to real conditions.
Critical CSS, the minimal styles needed for the initial viewport, typically inlined to avoid a blocking round trip.
Critical rendering path, the minimal resource chain (HTML, blocking CSS, blocking scripts) that must complete before first paint.
CSSOM, the parallel style tree built from stylesheets; combined with the DOM to form the render tree; makes CSS render blocking.
Cumulative Layout Shift (CLS), the stability vital; accumulated score of unexpected content movement.
defer, script attribute: downloads in parallel, executes after parsing completes, preserves order; the default for app scripts.
Deferred cost, code moved to a lazy chunk isn't deleted; a user who reaches that route still pays full cost.
dns prefetch, resolves DNS for an origin ahead of time; cheaper than preconnect.
DOM, the node tree built by parsing HTML, built incrementally as HTML streams in.
Dynamic import, runtime module loading that produces a separate chunk; the mechanism for code splitting.
Edge rendering, running server logic at CDN edge locations near users, cutting TTFB.
Fast by construction, designing systems so the correct performance behavior is structurally enforced, not remembered.
fetchpriority, attribute (high/low/auto) nudging a resource's rank in the browser's priority queue.
Field data / Lab data, real user aggregated measurements (ground truth) vs. one synthetic controlled load (reproducible but hypothetical).
First Contentful Paint (FCP), when any content first paints; an early milestone, not itself a Core Web Vital.
First party vs. third party weight, code/assets you own and can fix vs. vendor scripts you can only negotiate or remove.
Flame chart, the DevTools call stack over time visualization used to find long tasks and their responsible functions.
FOIT / FOUT, Flash of Invisible Text (blank while font loads) / Flash of Unstyled Text (fallback shows, then swaps, possibly shifting layout).
font display, descriptor controlling the invisible text vs. swap shift tradeoff (block/swap/fallback/optional).
Font subsetting, reducing a font file to only the glyphs actually used.
Forced reflow (forced synchronous layout), JS reading a layout property right after a style write, forcing synchronous layout recalculation.
hydration, attaching JS event listeners/state to server rendered HTML to make it interactive; the pre completion gap harms INP.
INP (Interaction to Next Paint), the responsiveness vital; latency from a discrete interaction to the next visual update, decomposed into input delay, processing time, presentation delay.
Islands architecture, mostly static HTML with independently hydrated interactive regions.
isInputPending, API checking whether input is queued, used to decide when to yield.
Largest Contentful Paint (LCP), the loading vital; time until the largest viewport element finishes rendering.
Layer explosion, GPU memory exhaustion from excessive /layer promotion.
Layout (reflow), the pipeline stage computing every element's position/size; expensive due to interdependence.
Layout thrashing, interleaving DOM reads/writes in a loop, forcing repeated synchronous layout; fixed by batching reads then writes.
loading=lazy, defers an image fetch until near the viewport; must never be applied to the LCP image.
Long task, main thread occupation over 50ms, during which input cannot be handled.
Main thread, the single browser queue handling script, style, layout, paint, and input.
Memoization, caching a component/callback/value to skip recomputation; a costed tool, not a default.
modulepreload, early fetches an ES module and its full static import graph.
Network waterfall, a chart of one bar per request, revealing TTFB, blocking, and request chains.
Over preloading, preloading too many resources, demoting the one that actually mattered (priority is zero sum).
Paint, the pipeline stage rasterizing elements into pixels; triggered by visual (non geometric) property changes.
Parser blocking script, a sync that halts HTML parsing while it downloads and executes.
Percentile tail (p95/p99), the slow end of the field distribution; a passing p75 can hide a miserable tail.
Performance budget, an enforced, baseline derived limit on a measurable performance attribute.
Preload scanner, a browser lookahead that discovers and fetches resources from raw HTML bytes before the main parser arrives; blind to JS injected resources.
preconnect, warms DNS/TCP/TLS for a third party origin ahead of the real request.
prefetch, low priority fetch of a resource likely needed for the next navigation.
preload, high priority fetch of a critical resource ahead of normal discovery; requires correct as/crossorigin.
Presentation delay / Processing time / Input delay, the three components of INP: render cost after the handler, handler execution time, and main thread busy time before the handler could start, respectively.
Progressive hydration, hydrating components in priority order over time.
Real User Monitoring (RUM), instrumenting real visitor sessions for field performance data.
Reconciliation / Re render / Stable key, a framework's diff and patch process; re executing a component's render; the identity used so reconciliation reuses rather than rebuilds DOM nodes.
Render tree, DOM + CSSOM combined, containing only elements that will display.
Render blocking resource, chiefly CSS, that the browser won't paint without.
Rendering pipeline, style becomes layout becomes paint becomes composite.
Request chain, a serial fetch dependency (e.g., CSS ing CSS) that adds a full round trip per link.
scheduler.postTask / scheduler.yield, APIs for prioritized scheduling and explicit main thread yielding.
Selective hydration, deferring a component's hydration until the user actually interacts with it.
Self hosting (fonts), serving fonts from your own origin to eliminate a third party connection.
Server components, components rendered only server side, contributing zero client JS.
Server Side Rendering (SSR) / Static Site Generation (SSG), per request vs. build time HTML generation.
sideEffects, package.json field declaring which modules have import time side effects, enabling safe tree shaking.
Speculative loading, fetching resources ahead of predicted intent (hover, viewport proximity, route prediction).
srcset / sizes, declare multiple image width candidates and the display slot width per breakpoint.
Streaming SSR, sending server rendered HTML in progressive chunks.
Time to First Byte (TTFB), the gap between request and first response byte; a backend/network concern.
Total Blocking Time (TBT), a lab only sum of main thread blockage beyond 50ms; a proxy for INP.
Tree shaking, dead code elimination via static import graph analysis.
75th percentile (p75), the Core Web Vitals pass/fail threshold: three of four real visits must be good.
Web Worker, a background thread with no DOM access, used to offload pure computation.
web vitals library, Google's library for capturing LCP/INP/CLS (with an attribution build) from real users.
WebP / AVIF, modern image formats offering smaller files than JPEG/PNG at comparable quality.
will change, a CSS hint promoting an element to its own compositor layer ahead of an animation; overuse causes layer explosion.
Yielding, breaking a long task into slices, returning control to the browser between them so input can be serviced.


Part 5. What The User Feels.

L01, What the User Feels.
Three separate promises, three separate ways to break them: LCP, INP, and CLS are not flavors of the same problem, they are genuinely different moments a human notices something going wrong.

Tier: Beginner Lesson handle: A short written paragraph, produced after interacting with a real throttled page, naming which of the three vitals feels worst and the exact moment it was felt, written before opening any tool.

Intuition.

Imagine you are lost in an unfamiliar city. You spot a stranger and ask for directions.

Three things can go wrong, and they feel completely different.

The stranger might take a very long time to respond at all. You stand there, staring at their face, waiting for the first word. The conversation has started, they have not walked away, but nothing useful has come out yet. You feel the particular unease of not knowing whether help is coming. That is the loading harm.

The stranger eventually starts giving directions. You nod along, then say "wait, did you say left or right at the fountain?" The stranger pauses. They do not react. A full two seconds pass before they respond. You wonder if they heard you. You say it again. That frozen, unresponsive pause after you acted, that is the responsiveness harm.

The stranger is gesturing clearly at a building. You commit to walking that way. And then, right as you are about to step off the curb, they shift their arm to point somewhere completely different, because they just remembered something. You almost walked into traffic. That unexpected lurch, the world rearranging itself just as you were acting on it, that is the stability harm.

These three failures are separable. A page can be slow to load but perfectly responsive once it arrives. It can respond instantly to clicks but its layout can thrash unpredictably. It can be completely stable and fast but melt down under a single tap. You do not understand what is wrong with a page until you can name which of these three promises it is breaking, and at what moment.

The Core Web Vitals, LCP, INP, and CLS, are an attempt to capture exactly these three distinct felt experiences in measurable form. Before you look at a single number or open a single tool, you should be able to sit with a slow page and say: "The thing that bothered me most was X, and it happened at the moment Y." That is the skill this lesson builds.

What's Actually Happening.

The Loading Harm: Largest Contentful Paint (LCP).

When you land on a page, your browser has to do an enormous amount of work before you see anything meaningful. It fetches HTML, builds a tree of nodes, fetches stylesheets, processes them, figures out the visual geometry of every element, and then actually draws pixels to the screen. All of this takes time. During that time, from the user's perspective, the page is blank or shows a spinner or skeleton.

The question LCP tries to answer is: when did the user see the main thing?

Not the first pixel. Not the logo in the corner. Not a loading indicator. The largest content element visible in the viewport, the hero photograph on a news article, the product image on an e commerce listing, the big headline on a landing page, a video poster frame. That element is the one users actually came for. When it finishes painting, the user's brain stops registering the page as "loading."

LCP is measured as the time from when navigation began (from the user's perspective, not from the server's perspective, not from when the HTML arrived) to when that largest element finished rendering. If LCP takes too long, the felt experience is staring at blankness or a skeleton while the real content stubbornly refuses to appear.

A few nuances that often trip people up:

LCP is about viewport visible content, not page content. A giant image below the fold does not count. The browser is tracking what the user can actually see.

The "largest element" can change as the page loads. Early in load, the largest painted thing might be a paragraph of text. As the hero image loads in, it takes over as the LCP candidate. The final LCP time is anchored to the last element that qualifies, the browser keeps updating its candidate as content appears.

LCP stops updating once the user interacts. If a user scrolls or clicks before the hero image paints, LCP is finalized at that moment. This is by design, after interaction, the page's loading experience is effectively over from a UX standpoint.

LCP keeps swapping in a bigger candidate until the user acts or nothing bigger arrives.

The felt harm is narrow but vivid: you are waiting for the page to "be there," and it is not there yet.

The Responsiveness Harm: Interaction to Next Paint (INP).

LCP measures loading. But loading finishes. After the page arrives, users start doing things, clicking buttons, typing into fields, opening accordions, submitting forms. INP measures how well the page responds to those actions throughout the entire time the user is on the page, not just during load.

The definition is precise: INP is the latency from a discrete user interaction, a tap, a click, a keypress, to the moment the browser presents the next visual update in response to that action. If you click "Add to cart" and the cart icon does not update for 600 milliseconds, your INP for that interaction is 600ms.

INP is the gap between the tap and the next pixel the browser actually shows in response.

The critical word is discrete. INP is not about hovering over something. It is not about scrolling. It is specifically about deliberate actions where the user took an intentional step and expected the interface to react. The gap between their action and the visible acknowledgment is the thing being measured.

INP is reported as the worst such interaction during a visit (with some statistical trimming to remove flukes on long sessions). This matters: a page that responds snappily to everything except one particular action that took two seconds, a complex filter operation, say, will have a bad INP, because that one moment is what the user remembers.

The felt harm is the frozen button feeling: you did something, and nothing happened, and you wonder if it registered, and you might tap again, and then two things happen at once.

INP replaced an older metric called First Input Delay (FID) because FID only measured the first interaction after load, missing the reality that pages can degrade as more JavaScript runs, more state accumulates, and more third party scripts start doing background work.

The Stability Harm: Cumulative Layout Shift (CLS).

CLS measures something fundamentally different from the other two: not a duration, but an accumulation of unexpected movement.

When a page is loading, elements are often painted before their neighbors arrive. An image placeholder expands when the real image loads. An advertisement pushes down a paragraph that had already rendered. A cookie banner appears over a button the user was about to click. The text you were reading jumps three paragraphs down because a font loaded late and changed the line metrics.

Every one of these is a separate shift; CLS just adds them up across the whole session.

Each of these is a layout shift, a visible, unexpected displacement of content that was already on screen. CLS is the cumulative score of those shifts across the entire page session. The scoring formula accounts for both how much of the viewport was affected and how far elements moved; the details of the formula are documented at web.dev and can evolve, so refer there rather than memorizing constants.

What you need to internalize is the felt experience: CLS is not about slowness. It is about the interface moving when you did not ask it to. And the worst version of CLS is not the mildly annoying paragraph jump while you are reading, it is the button that shifts just as your finger descends, so your tap lands somewhere else entirely. You did not mis tap. The page moved.

CLS is cumulative, meaning a page that shifts a little bit five times throughout a session scores worse than a page that shifts once. It also measures the page's entire life, not just the load window. A delayed ad that loads thirty seconds in and shoves content around still counts.

Why These Three and Not a Dozen.

Web performance has never lacked for metrics. There are dozens of timing points you can measure: Time to First Byte, First Contentful Paint, Time to Interactive, Speed Index, Total Blocking Time, and many more. The question is: which ones map to moments a real human actually notices and cares about?

LCP, INP, and CLS were chosen because they correspond to three genuinely distinct perceptual events:
"Has the thing I came for appeared?" (loading, LCP)
"Does the thing respond when I touch it?" (responsiveness, INP)
"Is the thing staying where I can act on it?" (stability, CLS)

A blended score that averaged all three would be nearly useless for diagnosis. A page with great stability and responsiveness but terrible loading would average out to "decent", but users are leaving before the content arrives. A page with great loading and stability but bad INP would average to "decent", but users are rage tapping unresponsive buttons. Separating the three lets you identify which promise you are breaking and work on it specifically.

Every other metric you will encounter in performance work (TTFB, FCP, TBT, TTI) has value as a diagnostic or proxy, something that helps you understand why a CWV is bad. But the Core Web Vitals themselves are the ones worth holding as the primary scoreboard, because they are the ones that map directly to what a user experiences.

Lab vs. Field: Two Truths About Your Page.

Here is a critical distinction that trips up almost every beginner: there are two completely different ways to measure a page's performance, and they are measuring different things.

Lab data is synthetic. You run a tool, Lighthouse, WebPageTest, Chrome DevTools, and it loads your page once, in a controlled environment, with a specific network speed and CPU throttle applied. The result is repeatable, debuggable, and entirely hypothetical. It tells you what performance would be like if a user with exactly those conditions loaded that exact page right now.

Think of lab data as a flight simulator. A flight simulator is enormously useful for training, for reproducing crashes, for testing specific failure modes. But the simulator is not the sky. No real passenger ever experienced your Lighthouse run.

Field data is real. It comes from actual users who visited your actual page on their actual devices with their actual network conditions. It is aggregated over time, days or weeks of real visits. Google collects this through the Chrome User Experience Report (CrUX). You can collect it yourself by instrumenting your pages with the library and sending results to your analytics backend.

Think of field data as the black box recorder. After something goes wrong, or right, the black box tells you what actually happened, in the real world, to real people.

The two will disagree. Your lab score might be excellent because you are running on a fast desktop with a clean cache and a fast connection. Your field score might be poor because a meaningful fraction of your users are on mid tier Android phones on variable LTE. When they disagree, field data wins ties. Field data is what actually happened. Lab data is a hypothesis about what might happen.

This does not make lab data unimportant, it is far better for debugging, because you can reproduce a problem, change one thing, and measure again. But you always hold lab improvements accountable to what they actually do for field scores.

The 75th Percentile: You Optimize a Distribution.

When you look at Core Web Vitals scores, they are not averages. They are reported at the 75th percentile of real visits. What this means: if you have a thousand visits, sort them from fastest to slowest, and go to the 750th, that is what your score represents. For your page to pass, that 750th visit must be in the "good" range.

This is a deliberate and important choice. Averages are easy to game and easy to misread. A page that loads in one second for 900 users but takes fifteen seconds for 100 users would average roughly two seconds, which sounds fine, but those 100 users had a genuinely bad experience. The 75th percentile ensures that the scoring reflects the experience of users in the slow part of the distribution, not just the majority.

The practical implication: you are not trying to make the typical visit fast. You are trying to make three out of four visits fast. The slow tail, whether caused by slower devices, worse network conditions, cold caches, or your page behaving differently on the tenth visit than the first, cannot be averaged away.

There are also p95 and p99 tails worth watching, especially for high traffic pages. A passing p75 can still hide a genuinely miserable experience for users at the 95th or 99th percentile. Passing the threshold is the floor, not the ceiling.

Rough Thresholds as Pointers, Not Gospel.

The web.dev documentation publishes rough numeric thresholds for what counts as "good," "needs improvement," or "poor" for each vital. These change over time as Google recalibrates them against field data, and any specific numbers written here could be stale by the time you read this. Always verify against the current web.dev documentation.

What you should internalize as rough orientation rather than memorized constants:
LCP is in the range of a couple of seconds for a good score, fast pages get their main content painted well within two seconds of navigation.
INP is in the range of a couple hundred milliseconds for a good score, most interactions feel instant at this scale; above a few hundred milliseconds users start to notice delay.
CLS is a small decimal fraction for a good score, a score of zero means no unexpected shifting; small fractions mean minor shifts the user might not notice.

The specific cutoffs matter when you are measuring and reporting. As orientation for what "fast feels like" to a user, these rough ranges are what you need right now. Do not tattoo the numbers to memory, look them up fresh when you need them.

Why a Single Score Is a Summary, Not the Thing.

Performance tools often produce a single summary number, a score out of 100, a pass/fail badge, a letter grade. These are useful communications shorthand for stakeholders. They are not the thing you optimize.

Two pages can have identical summary scores and feel completely different. One might have excellent LCP and CLS but sluggish INP, fine when loading, maddening to interact with. Another might have great INP and CLS but mediocre LCP, snappy to use, slow to arrive. Their scores might average to the same number while delivering opposite experiences.

When you use a summary score, treat it as an alarm, not a diagnosis. It tells you something might be worth investigating. It does not tell you what is wrong or what to fix. You always drill into the three individual vitals, and then the diagnostic metrics beneath each, to find the actual problem.

The Workflow (Copy This).

This workflow produces the lesson artifact: a plain language note about which vital felt worst and when. Do this before opening DevTools or any performance panel.

What you need:
Chrome or a Chromium based browser
A page you want to evaluate (use a real one, your own project, a competitor, a public site)
CPU and network throttling turned on

Steps:
Open Chrome DevTools (F12). Go to the Network tab. Set the throttle to "Slow 3G" or "Fast 3G." Go to the Performance tab (or the Settings gear in Lighthouse) and enable CPU throttling, 4x or 6x slowdown simulates a mid tier phone.
Close DevTools. You do not want to be looking at a panel while experiencing the page as a user.
Do a hard reload of the page (Ctrl+Shift+R / Cmd+Shift+R to bypass cache). Sit and watch. Do not click anything. Notice the moment you would have closed the tab in real life if this were a page you found in search results. Notice when the main content, the thing the page is actually about, appeared.
Interact with the page deliberately. Click the most important interactive element, a button, a form field, a dropdown. Pause for a half second after each interaction. Notice whether the page reacted immediately or whether there was a perceptible delay.
Watch for layout shifts. Notice any moment where text or elements moved unexpectedly. Note whether any shift happened right as you were about to click something.
Before opening any tool: write a paragraph in plain words. Name the worst moment. Was it the wait for the main content? The frozen response to your click? A layout lurch you were not expecting?
Now you have your artifact. Open DevTools, run Lighthouse or look at the CrUX data, and see how your felt experience maps to the measured scores.

Produce the Artifact.

Write your felt harm note using this template. Filling it out in plain words, before looking at any score, trains the perceptual muscle that makes the rest of this guide useful.

The last two questions, your verdict and your guess, are the most important. Forming a hypothesis before you open the profiler is a discipline that will save you hours. When the tool confirms your guess, your mental model is correct. When the tool surprises you, you learn something real.

Pitfalls.

Pitfall 1: Treating the score as the goal.
The tell: you ship a "fix" that moves the Lighthouse score from 58 to 72, declare victory, and close the ticket without checking whether field scores improved.
Fix: Always close the loop against field data. Lab scores are a leading indicator. Field scores, measured over the following days, are the result. The goal is users having a better experience, not a number on a dashboard.

Pitfall 2: Conflating INP with load time.
The tell: you diagnose a slow page, fix the LCP, and assume INP will follow. Users still report the page feels sluggish.
Fix: INP is not a load metric. A page can have excellent LCP and terrible INP. After the main content paints, JavaScript may start running background tasks, hydrating components, or processing deferred work, all of which can block the main thread and make interactions feel frozen minutes into a session. Measure them separately.

Pitfall 3: Optimizing the average.
The tell: you look at your analytics dashboard, see that average LCP is 1.8 seconds, and conclude you have no problem.
Fix: Averages hide the tail. Check your p75 specifically, that is the threshold that matters for Core Web Vitals pass/fail. Then look at the p95 to understand how bad the worst experiences are. A 1.8s average can coexist with a 6s p95 if the distribution is skewed.

Pitfall 4: Trusting lab over field when they disagree.
The tell: your Lighthouse score is 95 but your CrUX data shows failing LCP. You conclude the CrUX data is wrong or the users are on bad networks and that's not your problem.
Fix: Field data is the ground truth. When lab is good and field is bad, that is a signal your lab setup does not reflect real user conditions, you need to investigate which users are failing, what devices and networks they are on, and whether your lab throttle settings match that reality. "Not your problem" is not a valid position when those users are real people who visited your page.

Pitfall 5: Reciting thresholds as gospel.
The tell: you tell a colleague "LCP must be under 2.5 seconds" as if that is a law of physics, and base architectural decisions on the exact cutoff without verifying the current docs.
Fix: Thresholds are calibrated against real world data and updated by Google periodically. Always link to the current web.dev documentation when sharing numbers. Internalize the rough order of magnitude, a couple of seconds, a couple hundred ms, a small decimal, and look up the precise current values when they matter.

Pitfall 6: Measuring a page only once and only with a warm cache.
The tell: you run Lighthouse from your developer laptop, on a fast connection, with browser extensions disabled, and the cache populated from your earlier development work.
Fix: Always test with a cleared cache (simulate a first visit), apply real throttling, and run multiple times. Single runs have variance. Developers' machines and connections are dramatically better than median user conditions. The page you experience in development is not the page your users experience.

Terms Used.
Core Web Vitals (CWV): Google's deliberately small set of three user centric metrics, LCP, INP, and CLS, each mapping to a distinct moment a real user feels something go wrong.
Largest Contentful Paint (LCP): The loading vital. Measures the time from navigation start until the largest image or text block visible in the viewport finishes rendering. The felt harm is staring at a blank page or spinner.
Interaction to Next Paint (INP): The responsiveness vital. Measures the latency from a discrete user interaction, tap, click, keypress, to the next visual update the browser presents in response. The felt harm is a frozen, unresponsive UI.
Cumulative Layout Shift (CLS): The stability vital. A score accumulating the unexpected movement of already painted content during the page's life. The felt harm is content lurching so you mis tap.
Lab data: Performance measured from one synthetic, controlled, repeatable load, a flight simulator. Ideal for reproducing and debugging specific problems, but hypothetical about real users.
Field data: Performance collected from real users in their real conditions, aggregated over time. The ground truth. What people actually experienced.
Real User Monitoring (RUM): Instrumenting actual visitors to collect field performance data from their real sessions, devices, and networks.
75th percentile (p75): The threshold at which field vitals are judged: at least three of four real visits must be good. You optimize a distribution, not an average.
Percentile tail (p95/p99): The slow end of the distribution representing the worst real experiences. A passing p75 can still hide a miserable tail for users on bad devices or networks.
First Contentful Paint (FCP): When the first piece of any content, any text or image, paints. An early loading milestone, not itself a Core Web Vital. Useful as a diagnostic, not a primary target.
Total Blocking Time (TBT): A lab only metric summing main thread blockage beyond 50ms between FCP and interactivity. Used as a lab proxy for INP but not identical to it.
Time to First Byte (TTFB): The gap between requesting the document and the first byte of the response arriving. A slow TTFB delays everything downstream and is often a backend or network problem.
CPU and network throttling: DevTools settings that simulate slower devices and connections, so a lab trace reproduces conditions closer to what slower real users experience.

Going Deeper.

Read:
web.dev/vitals, the canonical, current reference for LCP, INP, and CLS definitions and thresholds. Read this now if you have not. It is short and authoritative, and the thresholds in it supersede any number you encounter in third party articles.
web.dev/crux, an overview of the Chrome User Experience Report, which is how Google collects field data at scale.

Practice:
Repeat the workflow from this lesson on three different pages: one you own, one from a competitor in your industry, and one that is generally considered well optimized (a major news site or large e commerce retailer). Notice how differently the three harms manifest across domains. A media heavy page will likely have different failure modes than a JavaScript heavy single page app.
After forming your hypothesis in plain words, run Lighthouse and see which vital scores worst. Notice when your felt prediction matches the tool and when it surprises you. Both outcomes are useful.

Bridge to Rung 2:
You can now name what went wrong. But naming it is not the same as knowing why it happened or how to fix it. To answer those questions, you need to understand how a page actually assembles, from the moment a user types a URL to the moment pixels appear on screen. The next lesson walks through that load story step by step: what TTFB means for everything that follows, how the browser turns HTML and CSS into a visible page, and what a network waterfall actually shows you. Once you can read the waterfall, you can trace the felt harm you identified in this lesson back to its specific cause.


Part 6. The Page Load Story.

The Page Load Story.
Every millisecond of load time has a cause: the browser assembles a page in a strict sequence, request, receive, parse, style, layout, paint, and a network waterfall is the receipt that shows exactly where each millisecond went.

Tier: Beginner Lesson handle: An annotated network waterfall screenshot of a real page labeling the HTML document, render blocking CSS, each script, and the LCP image, with the TTFB to parse boundary marked.

Intuition.

Picture a flat pack bookshelf arriving at your door in four boxes. Box one is the side panels, without them you cannot stand anything up. Box two is the shelves themselves. Box three is the back panel. Box four is the hardware bag. The instruction sheet (which arrived instantly as an email attachment) tells you exactly what to do in what order, but it cannot tell you when each box will ring your doorbell.

Now imagine a fifth rule: you are not allowed to start assembling anything until box one is in your hands. You can read the instruction sheet before any box arrives, and you can open boxes two through four the moment they show up, you just cannot begin the structural work until those side panels exist.

A web page loads almost exactly like this. The HTML document is the instruction sheet; it arrives first and the browser starts reading it immediately. The CSS is box one, the side panels, and the browser will not put a single pixel on screen until it has the styles that tell it what color, size, and position everything should be. JavaScript, images, and fonts are the other boxes: they arrive whenever they arrive, and depending on how they are declared in the HTML, they either interrupt assembly or get slotted in as the work progresses.

This lesson traces that entire sequence, from the moment you press Enter in the address bar to the first painted pixels, and then shows you how a network waterfall is the literal receipt of every step in that delivery chain.

What's actually happening.

The journey starts before any HTML arrives: TTFB.

The very first thing the browser does is not parse HTML. It sends an HTTP request to a server and waits. That wait is measured as Time to First Byte (TTFB), the gap between the browser sending the request and the first byte of the response body arriving.

Inside that gap, several things happen that are entirely outside the browser's control:
DNS resolution, translating the domain name to an IP address. If this origin has never been visited, the operating system issues a query up the DNS chain. A warm DNS cache makes this near zero. A cold query can add tens or hundreds of milliseconds.
TCP handshake, the browser and server exchange SYN/SYN ACK/ACK packets to establish a connection. Each round trip takes at least one network round trip time (RTT).
TLS handshake, for HTTPS (which is everything modern), the browser and server negotiate encryption, typically adding another one or two round trips.
Server processing time, the server receives the request, does whatever it needs to do (database queries, template rendering, cache lookups), and sends back a response.

All four of these contribute to TTFB. When you see a long flat gap at the very beginning of a waterfall before anything loads, the culprit is almost always TTFB, and the cause is almost always the server or the network, not anything in your frontend code. This is an important distinction: a slow TTFB is a backend or infrastructure problem, not a JavaScript or CSS problem. No amount of bundle optimization fixes a server that takes 800ms to respond.

Everything inside the TTFB gap is DNS, TCP, TLS, and server think time, none of it frontend code.

Once the first byte arrives, the browser is off and running. Everything downstream starts from this moment.

HTML is a stream, not a file.

A common mental model mistake is to think of HTML the way you think of a downloaded file, something that arrives completely and then gets processed. The reality is the opposite. HTML is a stream. The browser's HTML parser begins working the moment the first bytes arrive and continues as more bytes trickle in. It does not wait for the document to finish downloading.

This is called streaming, and it matters for two reasons. First, content at the top of the page can begin parsing and displaying before the bottom of the page has even left the server. Second, the browser can discover resources early, tags, tags, tags, and start fetching them while the rest of the HTML is still arriving.

The parser works top to bottom through the byte stream, building the DOM, the Document Object Model, as it goes. Each HTML element becomes a node in a tree. A becomes a parent node; the inside it becomes a child node; the links inside that become leaf nodes. This tree is what JavaScript sees when it calls.

The preload scanner: the browser's eager assistant.

The browser has a trick for finding resources before the parser even reaches them: the preload scanner. This is a secondary, lightweight parser that races ahead of the main HTML parser looking for resource references, and kicks off the fetches for those resources before the main parser catches up.

The preload scanner is why images near the bottom of a long HTML document often start downloading before the main parser reaches them. It is also why resources injected by JavaScript, via or similar, are not discovered early: the preload scanner reads raw HTML bytes, not the results of script execution. This is an important asymmetism: resources that live in the HTML are visible to the preload scanner; resources that are created dynamically by JavaScript are not.

CSS builds a parallel tree: the CSSOM.

While the HTML parser is constructing the DOM, any tags it encounters trigger stylesheet downloads. Each stylesheet builds the CSSOM, the CSS Object Model, a separate tree of computed styles. The CSSOM is organized hierarchically like the DOM but contains style rules rather than content nodes.

Here is the critical constraint: the browser cannot combine the DOM and CSSOM into a render tree until all stylesheets have been downloaded and parsed. This is why CSS is called a render blocking resource. The browser is essentially saying: "I refuse to show you anything until I know what everything is supposed to look like." This makes intuitive sense, you would rather see nothing for a moment than watch a page load naked (unstyled) and then suddenly re render with styles.

The consequence is that if your stylesheets are slow to arrive, large files, slow servers, long redirect chains, the user stares at a blank page for exactly that long.

The render tree: DOM meets CSSOM.

Once the browser has both the DOM and the CSSOM (or at least enough of both to render a viewport's worth of content), it builds the render tree by combining them. The render tree is not a one to one copy of the DOM. It contains only the nodes that will actually be visible on screen.

Elements with are omitted entirely. Elements with are included (they take up space). Pseudo elements like and are added, since they do render. The render tree is the data structure the browser will actually use to figure out where to put things.

The DOM and CSSOM build in parallel, but the render tree can't form until both branches finish.

Layout: geometry from structure.

With the render tree in hand, the browser runs layout (sometimes called reflow). Layout is the process of computing the exact position and size of every element. The browser starts at the root and works its way down the render tree, calculating widths, heights, coordinates, and relationships between every box.

Layout is one of the more expensive stages because elements are not independent, the size of a parent element can depend on the sizes of its children, and a change in one element's width can ripple through everything around it. This interdependence is what makes layout expensive to repeat at runtime, which is a topic for later rungs.

Paint: pixels on layers.

After layout knows where everything goes, paint turns the render tree into pixels. The browser walks through each element and draws the visual parts, backgrounds, borders, text, images, shadows, onto one or more surfaces called layers. Paint is not a single pass over the whole page; the browser often splits content into layers (especially for elements that move or change independently) and paints each layer separately.

The final step is composite: the GPU assembles all the painted layers into the final image you see on screen. Transform and opacity changes can happen at this stage without requiring a repaint of the underlying pixels, which is why those properties are the preferred choices for animation.

At this point, the user sees something. The first time text or an image appears is First Contentful Paint (FCP). The time when the largest image or text block in the viewport finishes rendering is Largest Contentful Paint (LCP), one of the three Core Web Vitals.

Where JavaScript fits into this sequence.

Synchronous (plain ) tags are particularly disruptive. When the HTML parser encounters a synchronous script tag, it must stop parsing HTML entirely, wait for the script to download, execute the script completely, and only then continue parsing. This is because scripts can modify the DOM being built, they can call, add nodes, remove nodes, so the browser takes no chances and pauses.

A script that takes 400ms to download and 100ms to execute means the browser has added a 500ms gap in its HTML parsing right at that spot in the document. Any resources that would have been discovered in the HTML below that script are also delayed by that 500ms.

The parser can't tell what a script will do to the DOM, so it stops and waits rather than guessing.

The async and defer attributes exist to loosen this constraint. Both allow the script to download in parallel with HTML parsing. The difference is in when they execute: async scripts execute the moment they finish downloading, in whatever order they arrive; defer scripts execute only after the HTML is fully parsed, in the order they appear in the source. For most application code, defer is the right choice. For independent third party analytics tags that do not depend on your DOM, async is fine.

The sequence, summarized.

The overall sequence looks like this:
Browser sends request
DNS, TCP, TLS handshakes (TTFB gap begins)
Server processes request, sends first byte (TTFB gap ends)
HTML bytes arrive and parsing begins immediately
Preload scanner races ahead, kicking off fetches for referenced resources
DOM builds incrementally as HTML streams in
Stylesheets download and build the CSSOM (render blocking gap begins)
Synchronous scripts download and execute if encountered (parser blocking gap)
DOM + CSSOM combine into the render tree
Layout computes geometry
Paint draws pixels
Composite assembles layers becomes first pixels on screen

Each step depends on the previous. A slow step at position 2 pushes everything after it out by exactly that amount. Nothing is parallelizable with the step that blocks it.

Reading the waterfall.

The shape of every bar.

A network waterfall is a chart with one horizontal bar per request. The left edge of a bar is when the request started; the right edge is when the response finished. The length is the total time. Bars are stacked vertically but offset horizontally, so you can see which requests ran in parallel and which ran sequentially.

Inside each bar, different segments are color coded by phase. The typical breakdown is:
Queueing / stalled, the request was ready but something delayed it starting (too many connections to this origin, or the browser deprioritized it)
DNS lookup, time spent resolving the domain
Initial connection / TCP, TCP handshake time
SSL, TLS handshake time
Waiting (TTFB), the gap between the browser finishing sending the request and the first byte of response arriving; this is the server think time
Content download, the time to transfer the response body

For the very first request on a page (the HTML document), you will see all of these segments. For subsequent requests to the same origin, DNS, TCP, and SSL are often zero because the connection is already open (this is HTTP keep alive and HTTP/2 multiplexing). For third party origins, you will see those costs again because a new connection must be established.

Reading the HTML document bar.

The HTML document bar is almost always the first and tallest one (often at the top). Its TTFB segment tells you how fast your server is. Its content download segment tells you how large your HTML is. For most pages the HTML should be small and fast; if the TTFB is long, that is a server problem.

The moment the HTML bar's content starts downloading is when parsing begins. You can think of everything else on the waterfall as being triggered by what the parser finds.

Resource types and their waterfall signatures.

CSS files appear early and typically have a long gap before the first paint related event. They are render blocking, so the paint marker on the waterfall will not appear until all CSS bars have finished. If you see two or three CSS bars staggered, one finishing and then the next starting, that is a request chain (perhaps a CSS file that imports another CSS file), and it serializes load time in a painful way.

Synchronous scripts show up in the middle of the waterfall and, on close inspection, reveal that no new HTML parser discovered resources start loading during their duration. The parser was frozen. This is visible as a quiet period on the waterfall, no new bars begin, while the script bar is still active.

Async/deferred scripts show up with bars that overlap with other requests. They do not create that quiet period.

Images typically appear later, after the HTML is mostly parsed. The LCP image is one specific image bar you want to identify, it is the one the browser finished loading latest among the candidate LCP elements. Its finish time directly determines the LCP metric.

Fonts are notorious for appearing very late on a waterfall, often after the CSS has been parsed, because fonts are only discovered when the browser processes a rule and determines that a font is actually needed to render text in view. This late discovery causes the Flash of Invisible Text (FOIT) or Flash of Unstyled Text (FOUT) that users experience as text popping in.

Two signature shapes to recognize.

Shape one: the long flat gap at the start. This is a slow TTFB. The first bar (the HTML document) has a very long yellow segment (the waiting/TTFB portion) before any download begins. Nothing else can start during this time because no HTML has arrived to discover resources from. The entire waterfall is shifted right by the TTFB duration. Fixing this requires server side or network changes, caching, faster database queries, a CDN, edge rendering.

Shape two: the staircase. Instead of many bars running in parallel with overlapping start times, you see bars starting one after another, each beginning only after the previous one finishes. This is a request chain. Common causes: a CSS file that s another CSS file; a script that, on execution, creates another script tag and waits for it; a config endpoint that must resolve before the real data endpoint is called. Each stair step adds a full round trip of latency. The fix is to collapse the chain, inline the imported CSS, preload the late discovered resource, or restructure the dependency so requests can run in parallel.

The workflow (copy this).

Follow these steps on any real page you want to understand.
Open DevTools. In Chrome or Edge, press F12 or Cmd+Opt+I. Navigate to the Network tab.
Hard reload the page. Press Cmd+Shift+R (Mac) or Ctrl+Shift+F5 (Windows). This bypasses the cache and gives you a cold load waterfall, the worst case first visit, which is what you want to measure.
Wait for the load to complete. Watch the status bar at the bottom of the Network tab until the spinning indicator stops and you see the load time.
Sort by start time. The default sort is usually already by start time (the order bars appear), but confirm the bars are ordered by when they began, not by size or name.
Identify the HTML document bar. It is almost always first. Click it. In the Timing tab of the detail pane, note the TTFB. If it is over 600ms, the server is slow. Under 200ms is healthy. Between 200ms and 600ms is a caution zone.
Find where CSS bars appear. Stylesheets are typically right after the HTML document. Note whether they appear immediately (the preload scanner found them in early HTML) or with a delay (they were discovered late). Note when each CSS bar ends, paint cannot happen before the last one finishes.
Find script bars. Look for JavaScript files. Are their bars overlapping with CSS and other resource bars (good, parallel download) or are there quiet periods where no other bars begin during their duration (bad, parser blocking)? Check whether scripts that appear after a quiet period suggest a synchronous tag was encountered.
Identify the LCP image. The LCP candidate is usually the hero image, the above the fold product photo, or the largest text block. In the Network tab, filter by Img type and look for the image that corresponds to the LCP element. Note when its bar finishes, that is the ceiling on your LCP score.
Look for the two signature shapes. Is there a long flat gap at the very start (slow TTFB)? Are there bars that start only after previous bars finish (request chains / staircase)?
Mark up a screenshot. Take a screenshot of the waterfall. In any annotation tool (even the OS screenshot annotator), add labels: "HTML document," "render blocking CSS," each script as "sync script" or "async/defer script," "LCP image," and a vertical line at the point where the HTML document's download begins (TTFB boundary). This is your artifact.

Produce the artifact.

Below is a template for the annotated waterfall. After you do steps 1, 9 above, fill in the bracketed fields and use a real screenshot as the backing image.

A filled in version of this template, with the screenshot attached and each label pointing to the actual bar, is the lesson artifact. You should be able to hand it to anyone and have them understand exactly what each resource is and why it matters.

Pitfalls.

Pitfall 1: Confusing TTFB with total load time.
The tell: someone says "the page is slow, TTFB is 800ms" and then proposes optimizing their JavaScript bundle.
Fix: TTFB is purely about server response speed. Until you fix TTFB, all frontend optimizations run on a shifted baseline. Treat TTFB and frontend load time as separate budgets with separate owners.

Pitfall 2: Ignoring the connection setup segments inside a bar.
The tell: you look at a third party resource bar and say "it only took 100ms to download" without noticing the 300ms of DNS+TCP+TLS in front of it, making the real cost 400ms.
Fix: always click into a bar and look at the full timing breakdown, not just the bar's visible length. The visible length includes all segments. What matters is the breakdown, which part of that length is download (content) versus overhead (handshakes).

Pitfall 3: Assuming HTML must fully download before parsing begins.
The tell: estimating LCP or FCP by looking at when the HTML bar finishes, rather than when it starts.
Fix: remember that parsing begins with the first bytes. The preload scanner is already running partway through the HTML download. Resources discovered in the first few kilobytes of HTML start loading almost immediately, well before the HTML document finishes downloading.

Pitfall 4: Reading bar length as a proxy for importance.
The tell: focusing optimization effort on the longest bar, which turns out to be a large analytics script that loads async and has no effect on first paint.
Fix: what matters is whether a resource is on the critical path, whether any paint event is waiting for it to finish. A large async script that loads after LCP is irrelevant to load performance (though it may matter for runtime performance). A tiny 2kb synchronous script that blocks parsing is critical. Length and criticality are independent.

Pitfall 5: Forgetting that cache state changes the entire shape.
The tell: you run a waterfall once, see fast numbers, and declare victory, only to discover those fast numbers were from a warm browser cache on your developer machine.
Fix: always measure with a hard reload (Cmd+Shift+R or Ctrl+Shift+F5) for the true cold load experience. Better yet, use DevTools' "Disable cache" checkbox in the Network tab while DevTools is open. Your users' first visits hit cold caches; that is the experience that matters for LCP.

Pitfall 6: Treating the waterfall as a pass/fail rather than a story.
The tell: glancing at the load time number and not reading the sequence of bars at all.
Fix: the value of a waterfall is its narrative. Which resources ran in parallel? Which ran sequentially? Where is the longest gap? What is the browser waiting for before it can paint? The total load time is a single number; the waterfall is the explanation of why that number is what it is.

Terms used.
Time to First Byte (TTFB): The gap between the browser sending a request for the HTML document and receiving the first byte of the response. Includes DNS, TCP/TLS handshakes, and server processing time. A slow TTFB shifts the entire waterfall right.
DOM (Document Object Model): The tree structure the browser builds by parsing HTML. Constructed incrementally as the HTML byte stream arrives, not after the file finishes downloading.
CSSOM (CSS Object Model): The parallel tree of computed styles built from stylesheet downloads. The browser cannot build the render tree until the CSSOM is complete, making CSS render blocking.
Render tree: The combination of DOM and CSSOM that contains only the elements that will actually display on screen. Elements with are excluded. Input to the layout stage.
Layout (reflow): The pipeline stage that computes position and size for every element in the render tree. Expensive because element sizes are interdependent.
Paint: The pipeline stage that rasterizes elements into pixels on layers. Properties like color, background, and box shadow trigger paint.
Composite: The final pipeline stage where painted layers are assembled, typically on the GPU. Transform and opacity changes can be handled here without re painting.
Critical rendering path: The sequence of steps (HTML parse, CSSOM, render tree, layout, paint) that must complete before the first pixels appear. Shortening it is the foundational load optimization.
Network waterfall: A chart with one horizontal bar per request, offset by start time and proportional to duration. Reveals the shape of a page load, where time is spent, what runs in parallel, what chains sequentially.
Render blocking resource: A resource (primarily stylesheets) that the browser will not paint without. Any stylesheet that applies to the current document holds up first paint until it finishes loading and parsing.
Parser blocking script: A synchronous tag that halts HTML parsing while the script downloads and executes. Creates a quiet period in the waterfall where no new resources are discovered.
Preload scanner: A browser optimization that peeks ahead in the raw HTML byte stream to discover and begin fetching resources before the main parser reaches them. Invisible to dynamically injected resources.
First Contentful Paint (FCP): When the first piece of content, any text or image, paints on screen. An early loading milestone, not itself a Core Web Vital.
Largest Contentful Paint (LCP): When the largest image or text block in the viewport finishes rendering. One of the three Core Web Vitals. Directly bounded by when the LCP resource finishes loading.
Request chain: A serial dependency where one request can only begin after another finishes. Visible as a staircase pattern in the waterfall. Multiplies latency by the number of steps in the chain.
async: A attribute that allows the script to download in parallel with HTML parsing and execute immediately when it arrives, in any order.
defer: A attribute that allows the script to download in parallel with HTML parsing but defers execution until parsing is complete, preserving source order.
DNS lookup: Translating a hostname to an IP address. Has a meaningful cost on first connection to a new origin; can be warmed with a or preconnect resource hint.
TLS handshake: The cryptographic negotiation for an HTTPS connection. Adds one or two round trips on top of the TCP handshake for new connections to an origin.

Going deeper.

Read: If you open the Rendering panel in Chrome DevTools (the three dot menu More tools Rendering), you can enable "Paint flashing" to see which parts of the page repaint as you interact. Watching this live gives you physical intuition for what "paint" means before you study it formally.

Practice: Take three different pages, a news article, an e commerce product page, and a single page application, and produce the annotated waterfall artifact for each. Notice how the shapes differ: news sites often have many parallel image bars; SPAs often have a minimal HTML bar followed by a large JS bar before anything meaningful appears; product pages often reveal fonts loading late.

Practice: In the waterfall for any page, try to find: (a) the TTFB boundary on the HTML bar, (b) the last render blocking CSS bar, (c) any staircase shape. Just finding these three things on an unfamiliar page is the goal of this rung.

Bridge to Rung 3: The waterfall you just produced reveals what is render blocking and what is parser blocking. Rung 3 explains the why in full detail, why CSS is architecturally required to block rendering, why synchronous scripts are so dangerous, how async and defer change the execution model, and how to shorten the critical rendering path by inlining, deferring, and collapsing chains. The waterfall is your before state; Rung 3 teaches you how to reshape it.


Part 7. Render Blocking And The Critical Path.

Rung 3, Render Blocking and the Critical Path.
The browser has one rule it will not break: it will not show you a page that looks broken, so it waits for every ingredient the recipe demands before it plates a single dish.

Tier: Novice Lesson handle: A written critical path plan for a real page that lists every render blocking resource, prescribes inline/defer/async per resource with corrected script attributes, and flattens one request chain, each change paired with its expected effect on first paint.

Intuition.

Picture a restaurant kitchen on a Friday night. Every table has ordered, and the cooks are running. But one cook, the one responsible for the signature dish, refuses to plate anything until every ingredient listed on the critical recipe card is physically on the counter in front of them. Not in the walk in. Not on the way from the supplier. On the counter. Only then do they pick up the plate and start.

The browser's rendering engine is that cook, and the critical recipe card is your page's CSS. The browser knows, from bitter experience, what happens when it plates a dish before the styling ingredients arrive: the user sees a flash of raw, unstyled content, text exploding to full size before snapping into a layout, colors missing, columns collapsing. It looks like a bug. Users notice. So the browser made a decision: it will not paint its first frame until every stylesheet that might apply to the current page has been downloaded, parsed, and merged into the CSSOM.

That wait is the render blocking cost. While the kitchen stalls, the dining room is dark. The user stares at white.

Now add a second constraint. One of the sous chefs, the JavaScript parser, is working through the recipe card (your HTML) step by step, building the DOM as they go. When they hit a line that says "run this script right now" (a synchronous tag with no attribute), they stop what they're doing, wait for the script to arrive, run it completely, then resume. Why? Because the script might rewrite the recipe mid read via document.write. The parser cannot know in advance whether it will, so it must assume the worst.

The combination of these two behaviors, CSS holding up the first paint, sync scripts halting the parser, is what performance engineers mean when they talk about the critical rendering path. This lesson teaches you to see it, measure it, and systematically cut it down.

What's actually happening.

The browser's two blocking commitments.

When the browser receives your HTML and begins building the page, it makes two commitments that drive almost all render blocking behavior:

Commitment one, no paint without styles. The browser builds the DOM (from HTML) and the CSSOM (from CSS) in parallel when it can. The render tree, the combined structure that drives layout, cannot exist without both. A missing CSSOM means a missing render tree means no layout, no paint. So every stylesheet the browser discovers in the that has no media attribute (or a media attribute matching the current device) is treated as render blocking. The page goes dark until that stylesheet finishes loading.

This is not a bug or a conservative browser quirk. It is the correct trade off: a momentary blank page is better than a flash of unstyled chaos that then re renders. The cost is that every kilobyte of CSS added to the critical path is a direct tax on first paint. A stylesheet fetched from a third party origin with a slow handshake can easily add hundreds of milliseconds to the blank page period.

One important escape hatch: the media attribute on a tag lets you mark CSS as conditionally blocking. is not render blocking for screen users, because the browser knows it only applies during printing. Similarly, is not render blocking on a 375px mobile screen. The browser still downloads these stylesheets, it just does not hold up rendering for them when it can determine they don't apply right now. This is a real and underused optimization for large CSS split by breakpoint.

Commitment two, no parsing past a sync script. When the HTML parser encounters a tag without an async or defer attribute, it stops. Completely. It will not process another byte of HTML until the script has been fetched over the network and executed to completion. The reason is document.write: a synchronous script is allowed to insert new HTML into the stream mid parse. That means the parser cannot know what the DOM looks like after the script runs without actually running it.

Crucially, a sync script placed in the also has a CSS interaction: it must wait for all preceding stylesheets to finish loading before it can run. Why? Because the script might query computed styles (getComputedStyle, offsetWidth, etc.), and the CSSOM must be complete for those to be accurate. So the block is additive: a stylesheet in the head delays the CSSOM, the CSSOM delays the sync script, the sync script delays the parser, the parser delay delays the DOM, and the DOM delay delays the render tree.

A single in the head can thus serialize: CSS download becomes CSS parse becomes script download becomes script execution becomes HTML parse resumes becomes DOM complete becomes render tree becomes layout becomes paint. Each arrow is a dependency that cannot be overlapped.

Nothing overlaps: each step waits for the one before it to fully finish.

The preload scanner, and its blind spot.

Browsers are not naive about this. The spec includes a preload scanner: a lightweight second pass that races ahead of the main parser, looking for src and href attributes on, and tags, and kicks off their network fetches before the main parser arrives at those lines. This is why even a page full of sync scripts often loads faster than a naive analysis would predict: the network fetches of those scripts overlap with the execution of earlier ones.

But the preload scanner has one significant blind spot: resources injected by JavaScript. If your script does, that URL is invisible to the preload scanner. It will not be fetched until the script that creates the element actually runs. This matters especially for the LCP image: if your framework renders the image via a JavaScript template rather than a plain tag in the initial HTML, the preload scanner will not discover it, and the LCP element will start loading later than it should. The fix is either to put the in the server rendered HTML, or to add a tag in the where the preload scanner can see it.

async vs defer, the two release valves.

The solution to parser blocking scripts is to tell the browser you don't need it to stop. Two attributes do this:

defer says: download this script in parallel with HTML parsing, but do not execute it until parsing is fully complete. Multiple deferred scripts execute in source order, after the DOM is ready but before the DOMContentLoaded event fires. This is the right choice for almost every application script: your bundle, your framework, your router. They need the DOM to be ready before they run, and they depend on each other executing in order.

async says: download this script in parallel, and execute it the moment it arrives, regardless of where parsing is, regardless of what other scripts have or haven't loaded. Async scripts do not preserve order. If arrives before, it runs first even if it appeared second in the HTML. This makes async correct only for scripts that are truly independent: analytics tags, A/B testing pixels, third party chat widgets, things that do not depend on your application code or on each other.

Async runs the instant it arrives, out of order; defer waits its turn, in order.

The mental model:

A common mistake is using async on your main application bundle because "it sounds faster." If your app has multiple script tags that depend on each other, async will introduce intermittent race condition failures as load order varies by network conditions. Use defer.

The critical rendering path defined.

The critical rendering path is the minimal chain of resources that must arrive and be processed before the browser can paint a meaningful first frame. It is not every resource on the page, images below the fold, lazy loaded bundles, deferred scripts, none of those are on the critical path. The critical path is the small, mandatory set that the render tree depends on before it can produce a single pixel.

In a typical page it consists of: the HTML document itself (because the DOM comes from it), plus every render blocking stylesheet (because the CSSOM comes from them), plus every sync script in the head (because they halt parsing). Each of these is a link in a chain. The total time to first paint is roughly the time to the slowest link in this chain plus any cascading serialization.

Shortening the critical rendering path means two things: reducing the number of blocking resources, and reducing the size of the resources that remain blocking.

Shortening move one, inline critical CSS.

Round trips are expensive. Even on a fast connection, a network fetch costs latency for DNS lookup, TCP connection, TLS handshake, and request/response. For a small stylesheet, say, the 5, 15 KB of CSS needed to style only what's visible in the initial viewport, that round trip can cost more than the CSS itself weighs.

The fix is to inline critical CSS directly into the tag in the document's. The browser parses it immediately as part of the HTML response, no additional round trip. The CSSOM for the initial view is ready before the render tree even needs to consult it. First paint happens sooner.

The tradeoff is real: inlined CSS cannot be cached separately. Each page load ships those bytes again in the HTML response. This is acceptable when the inlined portion is small (a few kilobytes) and the gain from eliminating the blocking round trip is large. It becomes a bad deal when you inline too much, say, the entire stylesheet, because now you've bloated the HTML, potentially pushed it past the initial TCP congestion window, and eliminated caching benefits for a large asset.

The practical pattern: use a tool to extract only the above the fold critical CSS, inline it, and then load the full stylesheet non blockingly:

The preload then swap pattern fetches the full CSS at high priority (so it's ready soon) but does not block rendering on it. The noscript fallback ensures non JS environments still get the stylesheet as a normal render blocking link.

Shortening move two, defer or async everything else.

Once you've handled the critical CSS, turn to scripts. Audit every tag:
Does this script need to run before the DOM is ready? Almost never.
Does this script depend on other scripts? If yes, defer. If no, async.
Is this script in the with no attribute? That is a parser blocker. It should move to before at minimum, but defer in the head is better because the preload scanner can discover and start fetching it early.

Moving all scripts to defer or async eliminates parser blocking and typically shifts their execution to after the initial paint, which is where they belong. The user sees the page, and then the JavaScript activates it.

Shortening move three, flatten request chains.

A request chain is a serial dependency where each request can only start after the previous one has completed. CSS is the classic example:

The browser cannot know about typography.css or buttons.css until it has fetched and parsed main.css. They are hidden behind it. The preload scanner cannot discover them because they are not in the HTML. The load sequence becomes serial: fetch main.css becomes parse it becomes discover and fetch typography.css becomes fetch buttons.css (possibly in parallel with typography if the browser is clever, but still a round trip behind). Each is an extra round trip added to the critical path before the CSSOM can be completed.

Each is invisible to the preload scanner until the file ahead of it has already returned.

The fix: flatten. Merge the CSS files at build time, or use tags in the HTML for each stylesheet so the browser can discover and fetch them in parallel from the first HTML parse. The preload scanner sees all of them at once.

The same pattern appears in JavaScript: a script that fetches a configuration JSON, parses it, then dynamically loads the real application script. Or a module that imports a module that imports a module, creating a three deep waterfall that the preload scanner cannot see into. Each link in that chain is a round trip the browser cannot overlap with anything.

Chain flattening moves: use build tools to merge CSS rather than chains; avoid deep dynamic dependency fetches on the critical path; use to tell the preload scanner about modules that would otherwise be invisible until execution.

How to read this on a waterfall.

A network waterfall is the tool for seeing the critical path. Look for:
Stylesheets in the head, are they thin or fat? Do they start early? Do they finish before the first paint marker?
Scripts without async/defer, they appear as bars that block the HTML parse bar from advancing. The HTML bar pauses, the script bar runs, the HTML bar resumes.
Chains, one resource bar ends, another begins. That staircase shape means serial dependency. Any staircase on the critical path is a flattening opportunity.
Resources discovered late, bars that start long after the HTML finished, despite being important. These are often injected by JS, invisible to the preload scanner.

The first paint marker (usually shown as a vertical line) tells you where on the waterfall rendering was unblocked. Everything to the left of it that is on the critical path is what you're optimizing.

The workflow (copy this).

Use this workflow whenever you're auditing a page's critical path.

Step 1, Load the page in DevTools with the Network tab open.
Set throttling to match your target audience (Slow 3G for a mobile first product, Fast 3G or cable for a desktop first one). Load the page. Look for the DOMContentLoaded (blue line) and first paint events.

Step 2, Identify every render blocking stylesheet.
In the waterfall, sort by start time. Find every that started before the first paint line. These are your blocking stylesheets. Note their sizes and load times.

Step 3, Identify every parser blocking script.
Look for bars in the head that appear to serialize: the HTML parse bar pauses while they load and execute. Or inspect the HTML source for any tag in the without async or defer.

Step 4, Classify each blocking resource as critical or non critical.
Critical: the style or behavior is needed for the initial above the fold view. Non critical: it affects below the fold content, analytics, third party widgets, or routes the user hasn't navigated to yet.

Step 5, Assign a treatment per resource.
Critical CSS, small: inline it.
Critical CSS, large: split out a small critical slice to inline, load the rest non blockingly.
Non critical CSS: defer with the preload then swap pattern or a media query trick.
App scripts: add defer.
Independent third party tags: add async.
Sync scripts that must remain: move them before at minimum.

Step 6, Find one request chain.
Look for staircases in the waterfall on the critical path. Identify the first link resource. Inspect it for rules or dynamic fetch dependencies. Plan to merge or replace with parallel tags.

Step 7, Document your plan in the artifact format below, one row per resource.
Pair each change with its expected effect on first paint: round trip saved, parse unblocked, chain step removed.

Step 8, Implement one change at a time and re run the waterfall.
Confirm each change moved the first paint marker leftward before moving to the next. Compound improvements can interact unexpectedly, and isolating them keeps the audit honest.

Produce the artifact.

Copy this template and fill it out for your page. It is your critical path plan.

Pitfalls.

Pitfall 1: Deferring CSS the first view actually needs, the flash of unstyled content
The tell: after applying the preload then swap pattern or loading CSS non blockingly, users on slow connections see a flash of raw, unstyled HTML before the stylesheet arrives and the page snaps into its designed layout. This is a real FOUT for layout, not just fonts.
Fix: be precise about which CSS is truly non critical. If a style affects any element visible on page load, headers, navigation, the hero section, body font size, it is critical. Only styles for below the fold content, print, or inactive states are safe to defer. Use the Coverage tool in DevTools to see which CSS rules are used on first load versus not.

Pitfall 2: Giving async to ordered application scripts
The tell: your application works in development and on fast connections but throws intermittent errors on slower connections, "X is not defined," "Cannot read property of undefined." The errors are not reproducible reliably. In the console, you see scripts appear to have executed in a different order than in the HTML.
Fix: async guarantees no order. If script B uses a function or variable defined by script A, and both are async, B might execute before A on a fast network response. Use defer for all scripts that have inter dependencies. Reserve async only for genuinely standalone tags.

Pitfall 3: Inlining too much CSS, bloated HTML, lost caching
The tell: your HTML document is unusually large (well over 20, 30 KB of CSS inlined), and you see in the Coverage tool that most of the inlined CSS is not used on the initial view. Repeat visitors experience no caching benefit on the CSS because it's fused into the uncached HTML.
Fix: critical CSS inlining pays off only for the slice genuinely needed above the fold, typically a few kilobytes. If the "critical" slice your tool generates is 40 KB, your above the fold styles are too broad. Either tighten the extraction or accept a small render blocking stylesheet and optimize its size and delivery instead.

Pitfall 4: Forgetting that the page does not need to wait for everything
The tell: you've optimized but first paint is still late. Looking at the waterfall, you see resources that aren't strictly needed for first paint still sitting on the critical path because they were linked without the right attributes.
Fix: internalize the distinction. The browser does not wait for deferred scripts, async scripts, lazy loaded images, prefetched resources, or media query excluded stylesheets. Anything not in that list that is linked in the head is potentially blocking. Question every and in the head: does first paint genuinely need this?

Pitfall 5: Leaving a render blocking font @import
The tell: in your CSS, you have at the top of your main stylesheet. The waterfall shows the stylesheet loads, then triggers a third party connection and another CSS fetch, adding a serial chain to the CSSOM build.
Fix: CSS for fonts is one of the most common accidental chain creators. Move the Google Fonts into HTML so the preload scanner discovers it in parallel with your main stylesheet, or better, self host the font files and use so the browser fetches the woff2 before it's even needed by the CSS.

Pitfall 6: Fixing the blocking resource but creating a new chain via dynamic loading
The tell: you removed a stylesheet from the head and replaced it with JavaScript that dynamically injects it after a condition. The waterfall shows the script running, then the stylesheet fetch beginning, the chain is still there, just later.
Fix: dynamic injection hides resources from the preload scanner and often moves blocking cost rather than removing it. If the resource is needed before first paint, it must be in the HTML where the preload scanner can find it. If it is not needed before first paint, the preload then swap pattern is cleaner and scanner visible.

Terms used.
Critical rendering path, the minimal set of resources (HTML, render blocking CSS, parser blocking scripts) that must arrive and be processed before the browser can paint its first meaningful frame; shortening it is the primary load optimization.
Render blocking resource, a resource, chiefly CSS that applies to the current view, that the browser will not paint without. The CSSOM must be complete before the render tree can be formed.
Parser blocking script, a synchronous with no async or defer attribute that halts HTML parsing while it downloads and executes, because the browser must allow it the chance to call document.write.
async, a script attribute that downloads the script in parallel and executes it the instant it arrives, regardless of parse state or other scripts; suited to independent, orderless third party tags.
defer, a script attribute that downloads the script in parallel but delays execution until HTML parsing completes, preserving source order; the standard choice for application scripts.
Critical CSS, the small slice of styles needed to render the initial above the fold view, typically inlined into the to eliminate a blocking round trip.
Request chain, a serial dependency where each network request can only start after the previous one has finished, CSS ing CSS is the canonical example, serializing load time and lengthening the critical path.
Preload scanner, a browser optimization that races ahead of the main HTML parser to discover src/href resource URLs and start fetches early; cannot see resources injected by JavaScript.
CSSOM (CSS Object Model), the parallel tree of computed styles the browser builds from stylesheets, combined with the DOM to form the render tree; must be complete before layout and paint can proceed.
DOM (Document Object Model), the tree of nodes the browser builds by parsing HTML; constructed incrementally as HTML streams in, but blocked at each synchronous script.
Render tree, the combination of DOM and CSSOM containing only the nodes that will actually be displayed, used as input to layout.
Network waterfall, a stacked chart with one bar per request, offset by start time and duration, used to see blocking, chains, and the relationship between resource fetches and paint events.
First Contentful Paint (FCP), the moment the first piece of content paints; an early signal of whether the critical path was short.
Largest Contentful Paint (LCP), the time until the largest image or text block in the viewport finishes rendering; directly harmed by a long critical path that delays the LCP element's fetch.
Flash of unstyled content (FOUT), visible raw, unstyled HTML appearing before CSS is applied; the user facing harm the browser's render blocking behavior is specifically designed to prevent for layout, though the term is most often used for fonts.
media attribute, an attribute on that marks a stylesheet as non blocking when the media query does not match the current device or mode, allowing selective de blocking of breakpoint specific CSS.
preload, a resource hint that fetches a critical resource now, ahead of parser discovery; visible to the preload scanner when placed in the HTML.
Coverage tool, the DevTools panel that quantifies unused CSS and JavaScript, used to distinguish truly critical styles from over broad inlined CSS.

Going deeper.

Read:
The "Render Blocking Resources" opportunity in any Lighthouse report explains exactly which stylesheets and scripts it flagged and why. Read the specific URLs it lists, not just the summary.
The Chrome DevTools Performance panel's "Network" lane, combined with the CPU flame chart, shows both the blocking relationships and the execution cost after unblocking.
The HTML specification's description of the parsing algorithm explains why document.write makes sync scripts parser blocking, understanding the rule from first principles makes the exceptions (like scripts, which are deferred by default) make intuitive sense.

Practice:
Take any page you work on. Open DevTools Network, throttle to Fast 3G, and identify the first three render blocking resources by their position relative to the first paint marker. Write down their URLs and sizes.
Run the page through Lighthouse and compare its "Render Blocking Resources" list against what you found manually. Note any discrepancies.
Make one change, add defer to one parser blocking script or move one into a, and measure the before/after waterfall. This builds calibration between theory and actual numbers.

Bridge to rung 4:
With the critical path cleared, blocking CSS inlined or deferred, scripts deferred or async, chains flattened, the remaining question is: what are the heaviest bytes left on the path? For most real pages after a critical path audit, the answer is images and fonts. The LCP image is usually the last thing blocking first meaningful paint. Fonts add their own blocking and swap behavior. Rung 4 takes on both: modern image formats and correct sizing with, reserving space to prevent CLS, lazy loading versus fetchpriority, and the full and preload repertoire that trades off invisible text against layout shift.


Part 8. Images And Fonts The Heavy Bytes.

Lesson 4, Images and Fonts, the Heavy Bytes.
Most image weight is bytes the screen can never use: every kilobyte you ship beyond what fits in the user's viewport is pure tax, and fonts carry their own hidden costs in invisible text and jarring shifts.

Tier: Novice Lesson handle: A per asset fix list for a real page's images and fonts, naming format/size change, whether dimensions are reserved, the loading/priority attribute each image should carry, and for fonts the font display value and whether to preload, self host, or subset.

Intuition.

Imagine you need to hang a postage stamp on a wall. The stamp is roughly 2.5 cm no 3 cm. Now imagine your supplier insists on shipping you a full size billboard, a 14 meter roll of vinyl, every time you place an order. You unroll it, cut out a postage stamp sized piece, throw the rest away, and pin it to the wall. The image looks fine. But you paid the shipping cost for the whole billboard, every single time, on every single device.

That is what happens when a web page ships a 3000 pixel wide hero image into a 390 pixel column on a phone. The browser will scale it down and render it at the right size. It will look fine. But the network already moved all those bytes. The user's cellular radio already burned the battery to receive them. The decoding work already happened. The damage is done before the image even displays.

Fonts work differently but are just as heavy in a subtler way. You do not pay in file size nearly as obviously, a web font might be 30, 80 KB, not megabytes. You pay in time. The browser discovers the font late, blocks rendering until it arrives (or does the opposite and shows a blank space), and then when the font finally lands, every word on the page reshuffles into the new letterforms. That reshuffle is a layout shift. That blank space is a visibility gap. Both harm real users in ways they feel immediately, even if they cannot name what went wrong.

This lesson is about bringing those two costs under control: shipping image bytes only as large as the screen actually needs, and managing font loading so text is visible and stable from the start.

What's actually happening.

The image byte budget and modern formats.

Every image on a page participates in a quiet auction for the user's bandwidth. The browser has one network pipe, finite, shared, slower than you think on a real phone on a real network, and every resource is competing for it. Images are typically the heaviest assets on a page, often accounting for the majority of the total page weight. Unlike JavaScript, images do not execute, so they do not block the main thread, but they still compete for bandwidth with everything else, including the LCP image that the loading metric is literally measuring.

The first lever is format choice. JPEG was designed for photographs in the early 1990s and is still ubiquitous, but newer formats encode the same visual information more efficiently. WebP typically achieves meaningfully smaller files than JPEG at comparable perceptual quality for photographic content, and AVIF typically achieves smaller files still, sometimes dramatically so, especially at lower quality settings where JPEG degrades badly. The exact savings vary by image content, encoder, and quality setting, so avoid citing specific percentages as gospel; the principle is consistent and the savings are real.

The choice is not always "always use AVIF." There are situations where a lossless PNG is still the right answer: a logo with transparent regions, a UI screenshot with sharp text and hard pixel edges, a diagram with flat colors and precise lines. Lossy compression introduces artifacts precisely in the places those images require accuracy. For sharp edged, low color count, or transparency required images, stick with PNG (or WebP lossless). For photographic or rich gradient content, hero images, product photos, backgrounds, AVIF or WebP are the right defaults, with a JPEG fallback for older browsers.

Display correct sizing: the billboard problem in numbers.

When a browser renders an image, it decodes the full image into a bitmap in memory, then scales it. A 4000 no 3000 image decoded into a raw bitmap takes a lot of memory even before scaling. A 400 no 300 version of the same image takes roughly one hundredth as much memory and one hundredth as many bytes over the wire.

The complicating factor is device pixel ratio (DPR). A modern phone with a 2 no or 3 no retina display needs roughly 2 no or 3 no more pixels than the CSS pixel slot it occupies to look crisp, because the physical screen packs more pixels per inch. So a 400 CSS pixel slot on a 2 no device wants an 800 physical pixel image. On a 3 no device it wants 1200. On a 1 no desktop monitor it only wants 400. Shipping a single 1200px image to every device is safer than shipping 400px to all of them, but it still massively overpays the 1 no desktop and even the 2 no device. The right answer is to give each device what it actually needs, which is what srcset and sizes exist to do.

Responsive delivery: srcset, sizes, and the picture element.

srcset is how you tell the browser that multiple variants of the same image exist, each at a different width. You list the candidates and their widths:

That alone is not enough. Without sizes, the browser assumes the image will be displayed at 100vw, the full viewport width, so it will almost always fetch the largest candidate, which defeats the point. sizes tells the browser how wide the image slot will actually be at each breakpoint:

Read that sizes value as: "on screens narrower than 600px, the image fills the full viewport; on screens 600, 1200px wide, it fills half the viewport; otherwise it is 800px." The browser uses this to pick the most appropriate candidate from srcset, factoring in the device's pixel ratio. A 375px phone at 2 no DPR, told the image is 100vw, needs 750 physical pixels, so it fetches the 800w candidate. A 1440px desktop at 1 no told it is 800px needs 800 physical pixels, it fetches the 800w candidate too. A 1440px display at 2 no told it is 800px needs 1600px, it fetches 1600w. Each device gets what it needs, nothing more.

The browser never picks the biggest image out of caution, it computes exactly how many physical pixels the slot needs and fetches the smallest candidate that covers it.

The element is srcset/sizes extended in two directions. First, it handles art direction: you might want a wide landscape crop on desktop but a tighter, vertically framed crop on mobile. Second, it handles format negotiation with explicit elements:

The browser picks the first whose type it supports. A browser that speaks AVIF gets the smallest file. One that only speaks WebP gets that. One that supports neither falls back to the JPEG in the. The is always required and serves as both the universal fallback and the place where alt, loading, fetchpriority, and dimension attributes live.

Each is tried in order; the first supported type wins, and the at the bottom is the guaranteed last resort.

Reserving space to prevent CLS.

Layout shift, the CLS metric, happens when content that has already painted suddenly moves because something new arrived and pushed it. Images are one of the primary causes. A browser that does not know an image's dimensions reserves no space for it. It places the text below the image, then when the image loads and the browser learns it is 400px tall, everything below lurches downward. The user who was reading that text just had it jump out from under their eyes.

The fix is to always communicate the image's intrinsic aspect ratio before it loads. The oldest way is width and height attributes on the tag, numerical pixel values matching the image's natural dimensions. Modern browsers read those attributes and automatically derive an for the slot, holding the space in the layout even before the image bytes arrive. Do not skip these attributes just because you are controlling size with CSS, the browser uses them to compute the ratio, not to override your CSS dimensions.

The alternative, especially useful when CSS controls the layout and the image's intrinsic dimensions are variable, is to set directly in CSS:

That rule tells the browser exactly how tall the container will be for any given width, so the layout is stable from the moment the HTML parses, no shift when the image loads.

The rule of thumb: every tag should either have width and height attributes, or have applied via CSS. No exceptions for images in the viewport.

Loading strategy: lazy for offscreen, high priority for LCP.

Not all images are equally urgent. An image far below the fold, in a section the user has not scrolled to yet, competes for bandwidth with the content that is actually on screen right now. Every byte it receives is a byte the LCP image did not get.

defers fetching an image until it is near the viewport. The browser uses an internal heuristic (a certain number of viewport heights of margin) to decide when "near" means "start fetching now." This is built in, no JavaScript required:

Use on every image that is not visible on first load. It is safe, free, and meaningfully reduces the bandwidth pressure during the critical load window.

But do not use it on the LCP image. The LCP image is by definition the most important thing the browser should be loading. Marking it lazy tells the browser to wait, to not even request it until the user scrolls close. That delays the LCP measurement by the full duration of the lazy deferral. This is one of the most self inflicted performance wounds on the web: pages that genuinely try to be performant but accidentally throttle the one image the LCP metric is waiting on.

The LCP image deserves the opposite treatment: signal urgency.

is part of the Fetch Priority API and tells the browser to rank this image higher in its internal priority queue. The browser already has a priority model, documents and stylesheets are high, images are lower, async scripts are low, and fetchpriority lets you nudge a specific resource up or down within that model:

For images in elements, put on the child, that is where the browser looks for it.

nudges the image up, but for images that the browser's preload scanner might not discover early enough, images injected by JavaScript, images that only appear after CSS driven conditions, or images in elements where the scanner might not confidently commit to a candidate, a in the is stronger:

That combination, with imagesrcset/imagesizes plus, is the maximum urgency signal for the LCP image. Use it for the single most important image on the page. Preloading multiple images is almost always a regression because each preloaded resource competes with the others and with the CSS and fonts the page actually needs first.

Font harm one: Flash of Invisible Text (FOIT).

When the browser encounters a CSS declaration and then starts rendering text that uses that font, it has a choice: show a fallback font immediately, or wait for the web font and show nothing in the meantime.

The default browser behavior, historically and still in most browsers without intervention, is to wait a short period (typically about three seconds) before showing a fallback. During that window, the text is invisible. Blank. The layout has space for it, the paragraph shape is there, but the words are gone. This is called Flash of Invisible Text, or FOIT. On slow networks, or when the font server is slow, this blank period is long enough for users to notice they are reading nothing.

FOIT is particularly bad for Largest Contentful Paint if the LCP element is a large text block. The browser considers that text block "not yet rendered" until the font lands and the text becomes visible. So FOIT can silently tank LCP even on pages that have no images at all.

Font harm two: Flash of Unstyled Text (FOUT).

The other side of the spectrum: show the fallback font immediately, swap to the web font when it arrives. This is called Flash of Unstyled Text, or FOUT. The text is always visible, which is better for LCP and for readability. But when the web font arrives and the browser swaps, the letterforms change. Different fonts have different metrics, different x heights, different character widths, different line heights. A swap can push text from one line to two, shorten a paragraph by a line, or push a button off screen. That reshuffling is a layout shift, a CLS contribution.

FOUT is usually preferable to FOIT. Invisible text is worse than text that briefly changes style. But ideally you minimize both the invisible period and the shift.

font display as the dial.

The descriptor in is the control knob across this spectrum:

The options and what they do:

block, the default in most browsers without intervention. A block period of about three seconds: text is invisible while the font loads. After three seconds, it falls back. This is FOIT. Almost never what you want explicitly.

swap, a very short block period (typically 100ms or less), then fall back immediately and swap when the font arrives. Text is nearly always visible. Swaps will happen and may shift content, but at least nobody is staring at blank paragraphs.

fallback, a short block period (about 100ms), then a short swap period (about three seconds), then no further swaps. If the font arrives within those three seconds, it swaps; otherwise the fallback is used for the session and the web font is cached for future visits. A good middle ground for large body fonts where a late swap causes significant reflow.

optional, a very short block period, then the browser decides based on network conditions whether to swap at all. On fast connections it might swap; on slow ones it uses the cached font on the next visit. This is the lowest risk option for CLS: the browser simply opts out of swapping if it would cause a noticeable shift. The tradeoff is that on some visits the web font never shows.

Same font, four different values, four different paths through invisibility and swapping.

For most use cases, swap is the pragmatic default, text is always visible, swaps happen, and the impact of the swap is manageable if you choose fallback fonts carefully. optional is the right choice when you want zero CLS risk and are willing to accept that the web font may not show on the first visit.

Three font cost cutters.

Preload the critical font. The browser discovers declarations only after it has parsed CSS, which may happen after the HTML has started rendering. By that time, the font request starts late. A in the document starts the fetch immediately when the HTML parser sees it, potentially seconds earlier:

The crossorigin attribute is required even for same origin font preloads. Fonts are fetched in "anonymous" CORS mode, and if the preload does not match that mode, the browser fetches the font twice, once from the preload and once from the actual rule, doubling the cost rather than cutting it. This is a common and silent mistake.

Only preload the one or two fonts that matter for the initial viewport, typically the primary body face in its regular weight and the headline face. Preloading a full type family (regular, italic, bold, bold italic, display, mono) is over preloading: it saturates bandwidth competing with the very resources the preloads were meant to help.

Self host to drop a third party connection. Loading fonts from a third party CDN (Google Fonts, Adobe Fonts, Typekit) requires the browser to open a connection to that external domain. That connection involves DNS lookup, TCP handshake, and TLS negotiation, easily 100, 300ms on a real network, and on slow connections more. warms that connection ahead of time and cuts some of this cost:

But the cleaner solution is to self host. Download the font files, ideally WOFF2 only, which all modern browsers support, serve them from your own origin, and reference them directly in your CSS. You eliminate the third party connection entirely. There is no DNS lookup. No handshake. The font file is just another request to your own server, and it benefits from any existing HTTP/2 connection the browser already has open. Self hosting also gives you precise control over caching headers and removes the dependency on a third party service's uptime and performance.

Subset to used glyphs. A full Latin character set contains hundreds of glyphs. A full web font with multiple Unicode ranges, Latin, Latin Extended, Greek, Cyrillic, symbols, can be quite large. If your page is entirely English, you need maybe 200, 250 glyphs. The rest of the font file is pure waste.

Font subsetting tools (there are several open source options based on the fonttools ecosystem) let you produce a font file containing only the glyphs you actually use. For a typical English language marketing page, this can cut a font file to a fraction of its original size. Google Fonts does a version of this automatically using to split fonts into range files the browser only fetches if it encounters those characters. When you self host, you take on the responsibility of subsetting yourself, tools like pyftsubset or build pipeline font plugins can do this automatically.

The combination of self hosting and subsetting typically gives you a small, fast, fully controlled font asset. Pair it with a, a thoughtful value, and a close fallback font, and the font experience goes from one of the page's biggest hidden costs to nearly imperceptible.

The workflow (copy this).
Inventory images by transfer size. Open DevTools Network tab, filter to Img, sort by Size descending. List every image above a threshold you care about (say, 50 KB compressed). For each one, note: its transferred size, its intrinsic dimensions, its displayed dimensions, whether it has width/height or, its loading attribute, its fetchpriority attribute, and its format.
Identify the LCP image. Run a Lighthouse audit or use the DevTools Performance panel's LCP markers. The LCP element is named. If it is an image, mark it in your inventory.
Check each image's format. Is it JPEG or PNG when it could be WebP or AVIF? Note the candidates for format conversion. Remember: sharp edged UI and transparency content stays PNG (or WebP lossless); photographic content converts.
Check each image's dimensions. Is the intrinsic width much larger than the displayed width (accounting for DPR)? For a 400 CSS pixel slot on a 2 no device, an 800px intrinsic image is correct. A 3000px image is not. Note oversized candidates.
Verify srcset and sizes. For any image that appears at different sizes across breakpoints, check whether it has responsive delivery. If not, add srcset with appropriate width candidates and sizes matching the actual CSS layout.
Verify space reservation. Every image in the viewport should have width and height attributes or CSS. Check your inventory. Mark anything missing.
Assign loading and priority attributes.
LCP image, no loading attribute (or ). Consider a in if the image is in a element or injected by JS.
Images below the fold.
Images near the fold but not LCP: no loading attribute (browser defaults to eager), consider if they are clearly not urgent.
Inventory fonts. Open DevTools Network tab, filter to Font. Note each font's URL (is it first or third party?), its file size, and how many variants are loaded. Check the CSS for values.
Check for FOIT risk. Is unset or set to block? That is FOIT risk. Mark it.
Decide the font strategy for each font face.
Is it a critical font (body text, primary headline)? Preload it. Is it third party? Consider self hosting it.
Is it used only in a small UI widget below the fold? Do not preload it.
Can it be subsetted? For English only pages, subsetting almost always makes sense.
Produce the fix list (see artifact below).

Produce the artifact.

Copy this template and fill one row per image asset, then one block per font face. File it in your work notes, a PR description, or a ticket.

Pitfalls.

Pitfall 1: Lazy loading the LCP image
The tell: DevTools shows on the image the Lighthouse LCP report names as the largest contentful element. The LCP score is surprisingly bad for a page that otherwise looks fast.
Fix: Remove from the LCP image (or set explicitly). Add. Consider a preload link in. The LCP image is the one image on the page that should feel like the browser is sprinting to fetch it.

Pitfall 2: Missing width and height attributes
The tell: Images load fine visually, but Lighthouse or CLS measurement in field data shows unexpected shift. In DevTools Layout Shifts overlay you see the image container as the source.
Fix: Add width and height attributes to every matching the image's natural dimensions, even if you control size via CSS. The browser uses these to reserve the aspect ratio in layout before the image loads. If the image varies in aspect ratio across breakpoints, fall back to CSS on the container.

Pitfall 3: srcset present but sizes missing (or wrong)
The tell: You added srcset with three width candidates but the browser always fetches the largest one. In the Network tab, every device, including phones, downloads the 1600w candidate.
Fix: Add a correct sizes attribute that matches your actual CSS layout. Without sizes, the browser assumes 100vw, which on a 390px phone at 2 no DPR asks for a 780px image, so it fetches the next candidate up, often the largest. Match sizes to your breakpoints. Test by checking which srcset candidate the browser chose in the Network tab's initiator column.

Pitfall 4: Preloading every font
The tell: You added for the full type family, four or more font files. Lighthouse warns about unused preloads, and the LCP time got worse after adding the preloads.
Fix: Preload only the one or two font files that are truly on the critical path for the initial above the fold view. Every preloaded resource competes with every other high priority resource. Preloading four fonts while also trying to preload the LCP image means all five are fighting for the same bandwidth at the worst possible moment.

Pitfall 5: Forgetting crossorigin on font preload
The tell: You added a but the font appears twice in the Network tab, once from the preload and once from the actual rule. The total font download cost doubled.
Fix: Add crossorigin to every font preload, even for fonts on your own origin. Fonts are fetched in anonymous CORS mode. If the preload does not include crossorigin, the browser treats the preload fetch and the fetch as different requests and downloads the file twice. The attribute name alone (crossorigin, with no value) is sufficient.

Pitfall 6: FOIT from unset font display
The tell: On a slow 3G simulation in Lighthouse or DevTools, there is a multi second window where text areas are completely blank. Users on slow connections report "the page looks broken" before the fonts load.
Fix: Add (or fallback, or optional) to every declaration. The default behavior in most browsers without this descriptor is block, a multi second invisible text window. Even swap with its brief flash of unstyled text is drastically better than leaving users staring at white space where words should be.

Terms used.
Largest Contentful Paint (LCP): The loading vital, time until the largest image or text block in the viewport finishes rendering. A slow LCP means users stare at an incomplete page.
Cumulative Layout Shift (CLS): The stability vital, a score for unexpected movement of already painted content. Images without reserved dimensions and font swaps are two primary causes.
WebP / AVIF: Modern image formats offering smaller file sizes than JPEG/PNG at comparable perceptual quality. Preferred for photographic content; AVIF is generally the most efficient but has slightly less universal browser support.
srcset / sizes: HTML image attributes that declare multiple width candidates (srcset) and the display slot width per breakpoint (sizes), so each device fetches an appropriately sized image variant rather than the largest available.
aspect ratio: A CSS property (or derived from width/height attributes) that reserves an image's slot in the layout before it loads, preventing the layout shift that occurs when a late arriving image pushes content downward.
loading=lazy: An image attribute that defers fetching until the image is near the viewport, preventing offscreen images from competing for bandwidth with on screen ones. Never use on the LCP image.
fetchpriority: The Fetch Priority API attribute (high/low/auto) that nudges a resource's place in the browser's internal priority ranking. on the LCP image signals maximum urgency.
Flash of Invisible Text (FOIT): A font loading harm where text stays blank until the web font arrives. Caused by or missing. Particularly damaging to LCP when the LCP element is text.
Flash of Unstyled Text (FOUT): A font loading harm where fallback text shows first then swaps to the web font when it arrives, potentially causing a layout shift. Generally preferable to FOIT but still worth minimizing.
font display: A CSS descriptor in controlling the tradeoff between invisible text and swap induced shift. Key values: swap (nearly always show text, swap when font arrives), fallback (short block, short swap window, then give up), optional (browser decides based on network conditions, minimal CLS risk).
Font subsetting: Reducing a font file to only the glyphs actually used on the page, cutting the file size to a fraction of the full character set.
Self hosting (fonts): Serving fonts from your own origin instead of a third party, eliminating the extra DNS, TCP, and TLS connection cost to an external domain.
preload: A resource hint that starts fetching a critical resource as soon as the HTML parser sees it, before the browser would discover it through normal parsing. Requires correct as type; requires crossorigin for fonts.
preconnect: A resource hint that warms the DNS, TCP, and TLS connection to a third party origin before the actual request, hiding handshake latency.
Over preloading: The failure mode of preloading too many resources, which causes them to compete with each other and can demote the one resource that actually mattered.
Browser priority model: The heuristics by which the browser ranks all resource fetches given finite bandwidth. fetchpriority is the attribute that lets you nudge a specific resource's rank within this model.
Device pixel ratio (DPR): The ratio of physical screen pixels to CSS pixels. A 2 no retina display needs twice as many image pixels as the CSS pixel slot to appear crisp, which affects what size image variants you need in srcset.

Going deeper.

Read:
The MDN documentation on is the definitive reference for srcset, sizes, loading, and fetchpriority attributes, read through the attributes table carefully.
The CSS Fonts specification section on covers the exact timeline semantics of each value.
Google's web.dev articles on image optimization and font best practices are well maintained and go deeper on subsetting tooling and format tradeoffs.

Practice:
Take a real page you own. Run DevTools Network tab, filter to images, and sort by size. Pick the three heaviest. For each: identify the format, check dimensions, add correct srcset/sizes if missing, add width/height, and assign loading and fetchpriority.
For fonts: check every in the page's CSS for. Find any missing. Add swap. Measure LCP and CLS before and after in a Lighthouse run.
Try producing the artifact from this lesson for a real page. The act of filling in every row forces you to actually look at what you are shipping.

Bridge to Rung 5:
Images and fonts are the heaviest assets in bytes, but the most expensive asset by another measure is JavaScript. An image that is 100 KB costs 100 KB of network and some decode time. A JavaScript file that is 100 KB costs 100 KB of network, then parse time, then compile time, then execution time, on the main thread, where it blocks everything including user interaction. The next lesson is about understanding why JavaScript is so expensive, how to read a bundle to find out what you are actually shipping, and how tree shaking and code splitting let you load only the code each page actually needs.


Part 9. Bundle Size Code Splitting And Tree Shaking.

L05, Bundle Size, Code Splitting, and Tree Shaking.
JavaScript is not luggage, it's a passenger: every kilobyte of JS demands a seat on the main thread, a meal during parse and compile, and keeps talking through execution. Shrink the headcount before you worry about the seating chart.

Tier: Intermediate Lesson handle: A ranked top weight contributors list from your app's bundle analyzer, one specific remedy per item (replace / tree shake / split / remove), plus one route split out of the initial bundle with before and after initial bundle sizes noted.

Intuition.

Picture an airline loading a plane. Images are checked luggage, they go in the hold, and baggage handlers (the browser's image decoder, running off the main thread) deal with them while passengers are already seated and comfortable. JavaScript is different. JavaScript is a ticketed passenger. Every byte of it must board, find a seat, buckle in, and then, during execute, get up and walk the aisle demanding snacks from the flight attendants (main thread tasks) who are also the only people allowed to respond to the call button (user input).

The analogy has teeth. A 200 KB JPEG and a 200 KB JavaScript file weigh the same on the wire after compression. But the JPEG is offloaded to the baggage carousel and unpacked elsewhere. The JavaScript file has to be parsed, compiled by the JIT engine, and then executed, all in the same queue that handles every tap, scroll, and keyboard event. So a bloated bundle does not just slow the load; it colonises the main thread and makes the page feel frozen even after it has visually appeared.

This lesson is about earning back that main thread headroom. The tactics are three: eliminate dead code (tree shaking), defer code the current view does not need (code splitting), and shrink the unavoidable code by choosing lighter dependencies. Everything else is refinement.

What's actually happening.

The four costs of JavaScript.

JavaScript carries four distinct costs, and it is important to separate them because they respond to different interventions.

Download. The raw network cost. This is the one developers think about most because it shows up immediately in Lighthouse or the network waterfall. Compression (gzip, Brotli) helps, as does reducing the bytes in the first place. A CDN helps. But network latency is only the first tax.

Parse. The browser must read the source text and build an internal representation (an Abstract Syntax Tree). Parsing is proportional to file size, and on a mid range Android phone it is meaningfully slower than on your MacBook Pro. A JavaScript file that parses in 10 ms on your development machine may take 60, 80 ms on a median phone. Parse happens on the main thread.

Compile. Modern engines use Just In Time compilation: they start with a fast, unoptimised interpretation, then upgrade "hot" code paths to native machine code as they observe execution patterns. The initial compilation pass happens during parse; re compilation of hot paths happens during execution. This is largely transparent to you, but large amounts of rarely executed code still pay a first pass compile cost on every load.

Execute. The actual running of your application code, framework bootstrap, store initialisation, router setup, component mounting. This is where long tasks appear, where input handlers queue up and wait, and where INP latency starts before the user has done anything interactive. Execute runs on the main thread.

The important implication: compressing a file reduces the download cost. It does nothing for parse, compile, or execute. Those costs scale with the uncompressed, parsed byte count of your JavaScript. This is why the gzip size shown in your build output is not the full picture.

Compression only shrinks the download step, parse, compile, and execute all still run on the main thread, unaffected by Brotli or gzip.

Why JavaScript is more expensive than images, byte for byte.

It is worth stating this directly rather than assuming it is obvious. When a browser encounters a large image, it fetches it and hands it to the image decoder, which runs on a background thread. The main thread is free. The user can tap buttons, the page can scroll, INP starts accruing normally.

When a browser encounters JavaScript, it fetches it, then parses and compiles it on the main thread (the initial pass), then executes it on the main thread. Everything else pauses. A 200 KB uncompressed JavaScript file running a slow parse on a budget phone can hold the main thread for hundreds of milliseconds. During that time every user interaction, every tap, every swipe, goes into a queue and waits.

This means that a performance budget treating all asset types equally by byte count is misleading. A kilobyte of JavaScript is more expensive than a kilobyte of image or CSS, in terms of its impact on responsiveness. The implication for bundling strategy is that JavaScript byte reduction has compounding returns: smaller parse time, shorter execute, lower total blocking time, better INP.

Reading the bundle treemap.

Modern bundlers can emit a treemap visualisation. In this visualisation, every module is a rectangle; the rectangle's area is proportional to the module's weight (typically the parsed, uncompressed size). The rectangles are nested: a chunk contains its modules, a module may contain imported sub modules.

When you open a treemap for the first time on a real application, you are looking for four patterns.

The heavyweight monolith. A single library occupying a large rectangle, often a date library, a utility library, or a component library imported wholesale. The tell is a large solid rectangle with a familiar name. The question to ask: are you using more than a fraction of its surface area? Many date libraries, for instance, include locale data for dozens of languages even if your application serves one.

The lighter alternative ignored. Next to the large rectangle for your chosen library, mentally ask: does a smaller library exist that covers the same use case? Many heavyweight date libraries have smaller modern alternatives that cover 80% of the common API. Many utility libraries are partially or fully covered by native platform APIs that shipped in recent browser versions.

The entire icon library imported for three icons. This is extremely common. An icon library ships hundreds of SVG derived components as individual exports. If you import them through a barrel file, and tree shaking fails (see below), you may be shipping the entire icon set even though the page renders three icons.

The duplicated dependency. Two versions of the same library appearing in the bundle, often because different packages in your dependency tree resolved different semver ranges. You ship React twice, or lodash twice, at different versions. Deduplication is a bundler/package manager concern, but the treemap is how you catch it.

Initial chunk vs total bundle.

The treemap also reveals the split between what ships in the entry (initial) chunk, loaded on every page visit, blocking interactivity, and what ships in lazy chunks loaded on demand. This distinction matters enormously.

Your initial chunk is the most expensive JavaScript in your application. It runs on every page, including pages that bounce immediately, on the slowest devices accessing the lightest route. Every kilobyte of route specific or feature specific code you keep out of the initial chunk is a kilobyte that never runs for a visitor who never reaches that feature.

Lazy chunks carry a different cost profile: they load only when the user reaches the route or interaction that needs them. They are still JavaScript that must be downloaded, parsed, compiled, and executed, just deferred. The treemap should show you both, and your first goal is to minimise the initial chunk specifically.

Tree shaking: dead export elimination.

Tree shaking is the bundler's ability to remove exports that nothing in your application actually imports. The name is evocative: shake the dependency tree, and unused code falls out like dead leaves.

It works through static analysis of the import graph. The bundler traces which exports are imported by which modules, marks everything reachable from the entry point, and removes the rest before emitting the bundle. If you import only format from a date library and the library properly exposes its exports as individual ES modules, the bundler can prove that parse, differenceInDays, and the rest are unreachable and drop them.

The critical dependency is static analysis. Tree shaking only works when the bundler can determine the complete import graph at build time, before any code runs.

What tree shaking needs to work.

Three conditions must hold for tree shaking to succeed on a dependency.

ES modules (not CommonJS). ES modules use import and export statements, which are syntactically static: the names being imported and exported are fixed in the source text and do not change at runtime. CommonJS uses require and module.exports, which are just function calls and object mutations, the bundler cannot know what you will require until the code runs. Most modern libraries ship an ESM build, but many still ship only CommonJS, or ship both and the bundler picks the wrong one.

Honest sideEffects metadata in package.json. Even if a module's export is unused, the bundler must be conservative: what if the module has side effects at the top level? A module that registers a global polyfill, adds a property to Array.prototype, or calls document.write on import cannot be safely dropped even if none of its exports are referenced, because dropping it would change the program's behaviour. The sideEffects field in package.json is the library author's declaration: tells the bundler "no module in this package has import time side effects; you may drop any unused module entirely." Without this declaration, the bundler must assume every module might have side effects and keep them all. Many older packages lack this field.

Named imports of specific members, not namespace imports. is tree shakeable if the library is properly structured; is not, because you are binding the entire namespace and the bundler cannot know at build time which properties you will actually access on the dateFns object.

What defeats tree shaking.

Understanding the failure modes is as important as understanding the mechanism.

CommonJS require. If a library uses require internally, or if your bundler resolves to the CommonJS build of a dual format package, tree shaking for that library is largely disabled. Check your build output: if a library you thought was tree shakeable appears in full, check which build the bundler is resolving.

Barrel files that pull the world. A barrel file is an index.js that re exports everything from a directory: for every component in a library. When you import one component through this barrel, you nominally ask for one thing, but the static analysis has to trace through the barrel into every module it re exports. If any of those modules have side effects, or if the sideEffects field is absent, the bundler keeps all of them. Large component libraries with a single top level barrel are a common source of the "imported three icons, shipped the whole library" failure pattern.

The fix when you control the library is to either set accurately, or to restructure exports so the bundler can isolate them. When you are consuming a library, the fix is often to import from the specific file path rather than the barrel: rather than.

Dynamic property access the bundler cannot trace., where iconName is a runtime variable, forces the bundler to keep all of icons because it cannot know at build time which property you will read. This is a legitimate pattern sometimes, but if you use it carelessly on a large set of imports it prevents all tree shaking of that set.

Side effectful module top levels. Any module that does real work on import, modifying globals, registering services, initiating network requests, cannot be safely dropped. This is correct behaviour from the bundler's perspective. The fix is to wrap such initialisations in exported functions that are called explicitly, rather than running them on import.

Code splitting via dynamic import.

Tree shaking removes dead exports. Code splitting goes further: it physically separates your bundle into multiple chunks, so code for one route or feature is not shipped to users who never visit it.

The mechanism is dynamic import. Where a static import at the top of a file is resolved at build time and merged into the current chunk, a dynamic import call tells the bundler: "produce a separate chunk for this module and its dependencies, and load it at runtime when this call is reached."

The bundler sees the dynamic import, creates a new chunk file containing CheckoutPage and everything it imports that is not already in the shared chunks, and replaces the call site with code that fetches that chunk file on demand.

The dynamic import defers the request for CheckoutPage's chunk until the call site actually runs, instead of bundling it in at build time.

Route level splitting is the highest leverage split. A modern single page application often contains the code for ten, twenty, or fifty routes in a single bundle. A user visiting the homepage has no need for the admin dashboard, the settings panel, or the checkout flow. Splitting at route boundaries means each page loads only the code its own route requires, plus shared infrastructure.

Component level splitting targets individual heavy widgets that appear below the fold or behind user interaction: a rich text editor, a data visualisation library, a map component. These are candidates for dynamic import wrapped in a loading boundary. The rule of thumb: if a component would not be visible on a fresh page load without scrolling, it is a candidate.

Vendor and runtime chunk separation is a caching strategy as much as a performance one. If all your vendor dependencies, React, the router, utilities, live in a single vendor chunk that changes only when you upgrade a dependency, users who revisit your site after a deployment will find that chunk already cached. They re download only the application code chunk that changed. Without this separation, every deployment invalidates the entire bundle, and returning visitors pay the full download cost each time.

The bytes vs requests tradeoff.

Code splitting is not monotonically beneficial. Each lazy chunk is an additional HTTP request. On a page that code splits aggressively into dozens of small chunks, the round trip latency cost of requesting each chunk can exceed the bytes saved by not shipping them in the initial bundle, especially on high latency connections.

The inflection point depends on connection conditions, but a useful mental model: splitting a large chunk (hundreds of kilobytes) into a smaller initial bundle and a deferred lazy chunk is almost always a win. Splitting a small chunk (a few kilobytes) into two even smaller chunks to save a handful of bytes on first load is almost always a loss, because the round trip cost of the extra request outweighs the benefit.

Bundlers offer configuration to set a minimum chunk size below which chunks are merged together. This guard prevents excessive splitting. The heuristic to apply manually: if a proposed split saves less than about 20, 30 KB from the initial bundle, verify that the round trip cost does not negate it by measuring before and after.

The deferred cost trap.

This is the most important conceptual point in the lesson, and the one most often missed by engineers proud of a small initial bundle.

A small initial bundle is not a small total cost.

Suppose you split a 500 KB initial bundle into a 200 KB initial chunk and a 300 KB lazy chunk for the checkout route. Your homepage is now meaningfully faster. But a user who adds items to their cart and proceeds to checkout still downloads, parses, compiles, and executes those 300 KB. They still pay the full cost. You have not deleted the code; you have deferred it.

This matters because the two wins from code splitting are different:
Win 1: Users who never reach checkout never pay for its code. If 70% of your users never enter the checkout flow, you have saved those users 300 KB of wasted JavaScript.
Win 2: Users who do reach checkout pay for that code later in their session, after the page is already interactive. They experience a brief loading state when they navigate to checkout, but they were not blocked on it during initial load.

Both wins are real. But Win 2 does not make the checkout experience free, it just moves the cost to a moment where it is less harmful. If your checkout page uses a 200 KB charting library and a 150 KB form validation library and 50 KB of its own code, that page is slow regardless of when those bytes arrive. Splitting does not substitute for making the code itself smaller.

Splitting changes when the cost is paid, not whether it is paid, for the users who do reach checkout.

The practical takeaway: measure both initial bundle size and the per route bundle size of your most critical routes. A route that lazy loads 400 KB of JavaScript will have a slow first interactive on a median device, even if the homepage looks great.

The workflow (copy this).

This is the five step loop you run whenever you suspect bundle bloat or want to establish a baseline.

Step 1: Instrument the analyzer.

Add the bundle analyzer plugin to your build tool. For webpack based setups this is; for Vite based setups there is. Run a production build  with the plugin active. Open the treemap.

Note the overall initial (entry) chunk size and total bundle size. Record them somewhere, these are your before numbers.

Step 2: Identify the top five weight contributors in the initial chunk.

Look at the largest rectangles that are children of the initial/entry chunk. Do not look at lazy chunks yet. For each large rectangle, write down: the library name, its size in the treemap (uncompressed), and what you are using it for in the application. Five culprits is a manageable starting list.

Step 3: Assign a remedy to each culprit.

For each item, assign exactly one of four remedies:
Replace: a smaller library covers the same need; swap it.
Tree shake: you are importing more than you use; fix the import to be named and specific, verify sideEffects metadata, check that you are resolving the ESM build.
Split: this library is needed by one route, not all routes; move the import into a dynamic import on that route's component.
Remove: the feature using this library is not worth the cost, or the library duplicates platform functionality; delete it.

If you are unsure which remedy applies, the tie breaker questions are: (a) is this library used on every page, or only some pages? (b) are you using more than half of the library's API surface?

Step 4: Execute the highest impact remedy first.

Pick the largest culprit with a clear remedy. Implement it. Run a fresh production build. Note the new initial chunk size. Did it improve? By how much?

If you are splitting a route: wrap the route's page component in a dynamic import and a loading boundary, confirm the build output shows a new separate chunk file, and confirm the entry chunk is smaller.

Step 5: Record before and after; update the tracker.

Your artifact for this lesson is a ranked list with a remedy and a result per item. Keep it as a living document. Each time you run this cycle, you close the loop with a measurement.

Produce the artifact.

Copy this template and fill it in against your actual build output. The goal is one completed line per culprit and one concrete split executed.

Fill every cell with real numbers from your analyzer. Leave a cell blank only if you genuinely cannot determine the value, not because you skipped the measurement.

Pitfalls.

Pitfall 1: Importing from a barrel and killing tree shaking.

The tell: you import three icons or two utility functions from a large library, but the treemap shows the entire library in your bundle.

Fix: import from the specific sub path of the module rather than from the package root. Check whether the library ships individual module files (it often does, documented in its README). Verify that the sideEffects field in the library's package.json is set to false or to an accurate allowlist. If the library has neither a sub path import strategy nor accurate sideEffects metadata, consider whether a different library is worth the switch.

Pitfall 2: Over splitting into a request storm.

The tell: Lighthouse shows a dramatically longer load time after you added aggressive code splitting, even though the total bytes are similar. The network waterfall shows a cascade of many small chunk requests, each waiting for the previous to complete or all firing simultaneously and competing for bandwidth.

Fix: set a minimum chunk size in your bundler configuration so tiny modules are merged rather than emitted as separate files. Audit your dynamic imports: if a module is under roughly 20 KB uncompressed and is needed within the first few seconds of interaction, it probably belongs in a shared chunk rather than a lazy one. Code splitting is a tool with diminishing returns past a certain granularity.

Pitfall 3: Treating lazy as free.

The tell: your initial bundle is small and Lighthouse scores look great, but users who navigate to the checkout or the data grid or the settings panel notice a visible loading delay and the app feels slow on those pages.

Fix: measure per route bundle sizes, not only the initial chunk. For your most business critical routes (signup, checkout, core workflow), treat the lazy chunk size with the same seriousness you treat the initial chunk. A user spending most of their session on the analytics dashboard should not be paying 400 KB of JS every time they land on it just because it is technically "deferred."

Pitfall 4: Shipping two versions of the same library.

The tell: in the treemap you see two rectangles for React, or two for lodash, or two for a date library, at different version numbers. The bundle is paying twice for the same functionality.

Fix: run your package manager's deduplication command. Check whether conflicting version ranges in your package.json and your dependency tree's package.json files can be resolved to a single version. Lock the shared dependency to a compatible version in your root manifest using the package manager's resolutions or overrides field if necessary. Be cautious with this override approach: it can cause subtle bugs if the library has breaking changes between versions.

Pitfall 5: Measuring gzipped network size and ignoring parse and execute cost.

The tell: you compare two library options by their gzipped transfer size, pick the smaller one, and are surprised that the page is not meaningfully faster. Or you report a "bundle size win" based on Brotli compressed sizes but see no improvement in Total Blocking Time.

Fix: measure the uncompressed (parsed) size of the bundle, not only the compressed transfer size. The uncompressed size is what the parser and JIT compiler see. A library that compresses well from 80 KB to 20 KB still costs 80 KB of parse work. Additionally, use the DevTools Performance panel or Lighthouse's Total Blocking Time to confirm that a bundle size reduction actually reduced main thread pressure, not just transfer time.

Pitfall 6: Assuming CommonJS dependencies are tree shakeable because you import them with ES module syntax.

The tell: your import statement uses, which looks like a tree shakeable named import, but the treemap still shows the entire library.

Fix: check what the bundler is actually resolving. Many packages list an ESM entry point in the module or exports field of package.json, but the actual files are CommonJS. Check the library's source files: if they use require and module.exports, the ESM wrapper is cosmetic and tree shaking will fail. The solution is either to find the library's genuine ESM build (some ship both under different entry points), use a different library that is genuinely ESM, or accept that this dependency will ship in full and treat it as a fixed cost to minimise through other means.

Terms used.
Bundle, the bundler's combined JavaScript output; the entry/initial bundle ships on every page load while lazy chunks load on demand.
Bundle analyzer / treemap, a visualisation where rectangle area equals module weight, turning a vague "large bundle" into a ranked list of specific culprits with names and sizes.
Tree shaking, dead code elimination that removes exports nobody imports; works only when the bundler can statically prove they are unreachable.
sideEffects, a package.json field declaring which modules have import time side effects; tells the bundler it may safely drop any unused module from this package.
Barrel file, an index module that re exports many sub modules; importing through it can pull the entire set into the bundle and defeat tree shaking.
CommonJS, the require/module.exports module system; its dynamic nature prevents the static analysis tree shaking depends on, unlike ES modules.
Code splitting, breaking one bundle into chunks loaded on demand, typically via dynamic import, so the initial load ships only what the first view needs.
Dynamic import, the runtime syntax that loads a module on demand, producing a separate chunk; the primary mechanism for route and component level code splitting.
Deferred cost, the trap that code moved to a lazy chunk is not deleted; a user who reaches that route still pays the full parse, compile, and execute cost.
Main thread, the single browser queue that handles script, style, layout, paint, and user input; JS parse, compile, and execute all compete here.
Long task, any task occupying the main thread for more than roughly 50 milliseconds, during which the browser cannot respond to user input.
Total Blocking Time (TBT), a lab metric summing main thread blockage beyond 50 ms between FCP and interactivity; a useful lab proxy for responsiveness pressure and a direct consequence of heavy JS execution.

Going deeper.

Read:
Your bundler's documentation on the sideEffects field and tree shaking configuration, the specific mechanisms differ between webpack, Rollup, and Vite, and the defaults are not always conservative.
The package.json exports field documentation, which governs which build of a library (CJS or ESM) the bundler resolves; understanding this is the key to diagnosing tree shaking failures.
The Coverage panel in Chrome DevTools, which shows what percentage of each JavaScript file you loaded was actually executed during the session. A file with 80% unused coverage is a candidate for splitting or replacement.

Practice:
Run your bundle analyzer on a real application and fill in the artifact template completely before making any changes. The ranked list before any remediation is the foundation. Then apply one remedy, measure, and record the delta.
Introduce a deliberate barrel file in a test project and observe in the treemap that the entire barrel is included; then switch to a direct sub path import and observe the tree shaking succeed. Seeing the failure mode firsthand makes it intuitive in future audits.
Split one route out of your initial bundle and use the DevTools Network panel in incognito to confirm: (a) the entry chunk is smaller, (b) the lazy chunk file appears only when you navigate to that route, and (c) a fresh load of the homepage no longer downloads the lazy chunk at all.

Bridge to Rung 6: Shrinking the bundle tells you what code the page needs. Rung 6 asks the complementary question: among the code it does need, what should it load first? The resource hint family, preload, prefetch, modulepreload, and the Fetch Priority API let you express intent about ordering. The risk in Rung 6 mirrors the risk in this lesson: just as over splitting creates request storms, over preloading demotes the one resource that mattered. Priority is zero sum, and bandwidth is finite. The next lesson is about using that budget with precision.


Part 10. Loading Strategy Lazy Preload Prefetch Priority.

Loading Strategy, Lazy, Preload, Prefetch, Priority.
The browser is a good air traffic controller, but on the runways that decide the outcome, you need to direct the flights yourself: mastering the resource hint family and Fetch Priority turns a passable load into a deliberate one.

Tier: Intermediate Lesson handle: A documented loading strategy for one real page listing every resource hint to add (with as type and rationale), the one or two things to preload and why, anything currently over preloaded, and one intent driven prefetch with its trigger.

Intuition.

Imagine a busy international airport. Hundreds of flights are inbound at the same time: passenger jets, cargo planes, small propeller aircraft, medical helicopters. The tower's default radar sorts them by a reasonable heuristic, large jets get priority, small aircraft wait, cargo goes to the far terminal. Most of the time that algorithm produces a fine sequence. Flights land, everyone boards their connections, the system hums.

Now imagine one of those inbound flights is carrying a transplant organ. The default heuristic has no way to know that. It looks like an ordinary Cessna. Without a direct call from the ground crew saying "this one lands first, right now," the organ plane circles in the hold stack while a cargo 747 blocks the runway.

That is exactly what happens on a web page when your Largest Contentful Paint image is discovered inside a CSS file, the browser's scanner never sees it in the HTML, so it enters the queue at medium priority behind a stylesheet, two render blocking fonts, and three first party scripts. The page stalls. The "organ", the single resource that determines whether the user thinks your page is fast, is circling.

The resource hint family (preload, prefetch, preconnect, modulepreload) and the Fetch Priority API (fetchpriority) are your direct line to the tower. They do not change physics, bandwidth is finite, connection slots are finite, but they let you redirect that bandwidth and those slots toward the fetches that matter most.

The trap most teams fall into once they discover this control is using it too liberally. If you tell the tower to prioritize every single flight, you have accomplished nothing. Worse, you have bumped the genuinely critical flights out of their original good slots while loading up the pipe with your declared "priorities." Over preloading is not a safety net. It is a regression dressed in optimistic markup.

This lesson is about operating with precision: identify the two or three resources that decide your LCP, use the right hint for each, leave everything else alone, and measure before and after.

What's actually happening.

The browser's default priority model.

Before you can override the browser, you need to understand what it does on its own, because it does quite a lot, and it gets most decisions right.

When the browser starts parsing HTML it fires up a lightweight lookahead called the preload scanner. The scanner races ahead of the main parser, reading raw bytes of HTML to find URLs it can start fetching early. The main parser lags behind because it must execute scripts and apply styles as it goes. The preload scanner's whole job is to fill the pipe during that lag.

The browser assigns a priority to every resource it discovers. The rough intuitions are: the HTML document itself is highest; CSS files that apply to the current page are high (they are render blocking, so they rightly win the queue); fonts referenced in already loaded CSS are high; images are medium low by default; async scripts are low; prefetched resources from a previous page are lowest of all.

These heuristics reflect a reasonable page: the document comes first because nothing else can happen without it; the stylesheet comes next because paint is blocked until it arrives; then the main font; then images visible in the viewport; then images below the fold. For a textbook page this sequence is exactly right and you should leave it alone.

Where it breaks down:

The LCP image hidden in CSS. If your hero image is set as in a stylesheet, the preload scanner sees only the CSS URL, not the image URL. The image URL is not discovered until the browser downloads the CSS, parses it, constructs the CSSOM, and queries it. That is potentially several hundred milliseconds of avoidable delay.

The LCP image doesn't enter the queue until the CSSOM is built, hundreds of milliseconds after HTML parsing starts.

A critical web font. Fonts loaded via in an external stylesheet are not discovered until the CSSOM is built. Even a font that is immediately needed for above the fold text is invisible to the preload scanner until late, meaning the first contentful text may flash through FOUT or FOIT.

The LCP competing with lower priority resources. An is assigned medium low priority. If you have three analytics tags and two non critical scripts executing before the browser gets to the LCP image, those scripts (even deferred ones) and their dependent fetches can crowd out your hero.

These are the three cases where manual intervention pays. Every other case, unless you have profiling data showing otherwise, is best left to the browser.

preload: fetch now, from a source the parser cannot see in time.

tells the browser: "I know this resource is critical. Start fetching it now, at the priority appropriate for its type. Do not wait to discover it through normal parsing."

The as attribute is not optional decoration. It is load critical. The browser uses as to:
Assign the correct priority (a resource with gets a different slot than ).
Set the correct Accept header so the server responds with the right content type.
Match the preload against later fetch requests, if as does not match the resource's eventual use, the browser may issue a second fetch on top of the first, wasting bandwidth and connection slots.

A preload for a font with also requires crossorigin even when the font is on your own origin. Fonts are always fetched in CORS mode; if the preload does not declare crossorigin, the eventual font request goes out as a non CORS request, the browser treats them as separate cache entries, and you get the duplicate fetch.

The most impactful preload targets:
The LCP image defined in a CSS, this is the canonical "late discovered critical resource" the hint was designed for.
A critical web font, particularly when font display is swap and you want to minimize the period before the real font arrives to prevent a jarring swap.
A critical JS chunk, in a code split app, the route entry module for the current page may not be requested until the main bundle executes. Preloading it closes the gap between bundle parse and route chunk fetch.

What preload does not help: resources the preload scanner already finds in the raw HTML. Preloading those is redundant at best and can subtly alter priority scheduling at worst.

prefetch: fetch now, at lowest priority, for the next page.

says: "The user will probably navigate here next. Please fetch this resource when you have truly spare capacity, idle bandwidth, after the current page is fully loaded, and cache it so the next page loads instantly."

The key phrase is "truly spare capacity." Prefetch sits at the lowest priority level the browser offers. In theory it will not compete with resources the current page needs. In practice, on a constrained mobile connection where bandwidth is tiny and every byte sent is a byte taken from the current page's cache budget, over eager prefetching can indirectly hurt the experience.

Prefetch is for navigation level assets: the HTML document for the next page, its critical JS chunk, perhaps its hero image. It is not for speculatively downloading your entire site "in case." A targeted prefetch, "90% of users who land on the product listing page click into a product detail page; prefetch the product detail bundle", is a genuine user experience win. Prefetching every route in your app on first load is waste.

preconnect: warm the handshake before the real request.

initiates DNS lookup, TCP connection establishment, and TLS negotiation with a third party origin before the browser has a real request to send there. When the actual resource request arrives, say, a Google Font, the connection is already warm and the request goes out immediately rather than waiting through a cold handshake that can easily take 200, 500ms on a mobile network.

Targets worth preconnecting:
Font CDNs, Google Fonts makes two origins: fonts.googleapis.com (the CSS) and fonts.gstatic.com (the actual font files). A preconnect on fonts.gstatic.com is often more valuable than one on the CSS origin because the font file is the large, late discovered resource.
Analytics or tag manager origins, their scripts execute early and phone home; a warm connection shaves latency off that call without changing any script behavior.
Payment iframe origins, a Stripe or Braintree iframe starts connecting to its own origin once inserted; preconnecting gets ahead of that.
Your own API origin, if your page immediately makes an authenticated XHR to a different subdomain, a preconnect on that subdomain pays off.

The failure mode is preconnecting to too many origins. Each preconnect allocates OS level sockets and TLS handshake work. A typical limit is around six preconnects before the cost of maintaining unused warm connections starts to exceed the benefit. Treat it as a tool for your top two or three third party origins, not a wholesale solution for every tag on the page.

Preconnect hints also expire. The browser will close an idle warm connection after a few seconds if no request uses it. This means a preconnect for a font that is not loaded until well after page load may waste its warmth.

dns prefetch: the cheaper alternative.

does only DNS resolution, not TCP or TLS. It is much cheaper, DNS lookups cost almost nothing to maintain, and therefore appropriate for origins you are less confident about.

Use when:
You cannot afford the socket cost of preconnect for a given origin.
You are not sure whether the user's journey will actually hit the origin on this page.
The origin is a low priority third party that just needs slightly warmer DNS.

A practical pattern is to preconnect your top two origins (fonts, main analytics) and everything else on your third party inventory. This keeps the socket budget under control while still shaving DNS latency off every origin.

Preconnect spends real socket and TLS budget, so it's reserved for the two or three origins you're sure about.

modulepreload: early fetch for ES module graphs.

is preload for ES modules, with an important bonus: it fetches the module and recursively fetches and parses its static import graph. A regular preload on a JS file fetches the bytes but does not execute static imports. A modulepreload fetches the module and starts fetching every module it statically imports, so the entire graph is ready for execution without serial round trips.

This matters most when you have a critical ES module graph, a route entry file that imports several shared utilities, that is not visible to the preload scanner because it is dynamically requested or referenced from a script block that runs late.

The Fetch Priority API: nudging the ranking directly.

and are attributes you add directly to, and fetch calls to push a resource up or down in the browser's priority queue without changing when or how it is fetched.

The canonical use case is the LCP. An in the viewport gets medium low priority by default. If it is your LCP element, the one resource whose load time determines your most important metric, you almost certainly want to tell the browser explicitly:

This single attribute can measurably move LCP on pages where the hero image competes with other requests.

The downside side of is that it promotes the target resource and implicitly demotes everything else, because bandwidth is finite. Apply it to one, maybe two resources per page. If you apply it to ten images, the browser gives every one of them the same "high" slot and the entire benefit cancels.

is useful for below the fold carousels, decorative images, or third party widgets that should not compete with on screen content. It is gentler than because it still fetches immediately, just at a lower priority.

The zero sum truth: over preloading is a regression.

This is the most important principle in this entire lesson and the one most routinely violated.

The browser has finite bandwidth and a finite number of simultaneous connection slots (typically limited by HTTP/2 multiplexing limits and network conditions). Every resource hint you add competes for those slots. When you preload five resources, you are telling the browser: "fetch all five of these at high priority, right now." If only one of those five was actually critical, you have just created four phantom emergencies that crowd out the one real one.

Teams that discover resource hints often do this: they audit their network waterfall, see that many resources start late, and add preloads for all of them. The waterfall appears denser and more front loaded. Metrics get worse. The LCP image that was previously at position four in the queue is now at position four among eight things all claiming to be critical, in a pipe that can move eight things no faster than it could move four.

The diagnostic is simple: if you add a preload for an LCP image and LCP does not improve, or worsens, you likely have over preloading elsewhere pushing bandwidth away from the thing that matters. Audit your inventory and ask for each one: "If I remove this, does LCP get worse?" If not, remove it.

A useful mental model: resource hints are a budget, not a free tier. You have roughly two to three preloads worth of meaningful benefit before the returns invert.

Intent driven speculative loading.

Standard prefetch says "the user will probably navigate here next." But you can make that signal more precise by tying the prefetch to actual behavioral evidence.

Hover triggered prefetch: When a user moves their pointer over a link, there is a measurable dwell time, typically 100, 200ms, before they click. That window is enough to initiate a prefetch for the target page. Libraries like instant.page have historically used this pattern. The upside is that prefetch only fires for links the user actually expressed intent toward, not speculatively for the whole app.

Viewport proximity prefetch: As a link scrolls into the viewport, the probability that the user will click it increases. An IntersectionObserver watching navigation links can fire a prefetch the moment a link becomes visible.

Route predictors: Some applications use ML based or heuristic based route prediction. After observing that 80% of sessions that land on the cart page navigate to checkout, the app prefetches the checkout bundle when the cart page loads.

The Speculation Rules API is a browser native direction toward expressing speculative loading declaratively via a JSON block in a tag. It supports prefetch and prerender rules at varying confidence levels. The API was in active development as of the knowledge cutoff for this guide; check the current spec and browser compatibility tables before relying on it in production.

The discipline with any speculative loading is specificity. One high confidence prefetch is worth more than ten low confidence ones. Every speculative fetch consumes bandwidth and contributes to the user's data usage on metered connections.

Lazy loading is not free.

on tells the browser to skip fetching the image until it nears the viewport during scroll. This is excellent for long pages full of images, it prevents dozens of below fold images from competing with on screen content during the initial load.

The trap: lazy loading converts an idle time byte into a round trip the user waits on. Without, an image below the fold starts downloading in the background during idle time and arrives before the user ever scrolls to it. With, the image starts downloading only when the user approaches it, meaning there is a window where the user can see a blank placeholder or a loading spinner where content should be.

This trade off is correct for images deep enough in the page that the user is unlikely to reach them immediately. It is catastrophically wrong for the LCP element.

The most common single mistake in lazy loading is adding to the above the fold hero image, often by applying it to every via a global rule, and watching LCP degrade sharply. The browser defaults to NOT lazy loading, which means the right default is already correct for critical images. You only ever need to add to images genuinely below the fold.

A good practical rule: the first two or three images on a page should have (or simply no loading attribute) and optionally on the LCP candidate. Every image below the visible viewport should have.

The workflow (copy this).

Use this as a repeatable six step process for any page you want to tune.

Step 1: Identify the LCP element.
Open Chrome DevTools, run a Lighthouse audit or load the page in the Performance panel, and identify which element is the LCP. It is almost always either the hero or a large hero text block. If it is an image, note exactly how it is referenced, in HTML, or in CSS.

Step 2: Trace when that element's resource enters the network waterfall.
In the Network panel, filter to images (or all resources) and find the LCP image fetch. Check: does it start immediately? Or does it start only after one or more blocking resources (a stylesheet, a font)? If it starts late, note what finished just before it, that is the dependency chain you need to break.

Step 3: Add exactly one preload for the LCP resource if and only if it is late discovered.
If the LCP image is a in CSS, add:

If it is an in the HTML that the preload scanner already sees, do not preload it, instead add directly on the.

Preloading a resource the scanner already found just adds a redundant queue entry; the fix there is priority, not discovery.

If there is a critical web font, add:

Step 4: Audit existing preloads for waste.
List every in your. For each one, ask: does removing it make a measurable difference to LCP or any meaningful metric? If you cannot answer yes, remove it. Also check your bundler output, many build tools auto generate preloads for every chunk, including ones the current page does not need.

Step 5: Add at most two preconnects.
Identify your top two third party origins, typically your font CDN and your analytics provider. Add:

For every other third party origin on the page, consider instead:

Step 6: Add one intent driven prefetch with a defined trigger.
Pick the single highest probability next navigation from the current page. This should be backed by analytics data (session recordings, funnel analysis) not guesswork. Add the prefetch either as a static for near certain navigations, or wire it to a hover or viewport intersection event for uncertain ones.

Step 7: Verify.
Run a before and after comparison using the same lab tool (Lighthouse, WebPageTest). LCP should move. If it does not, re examine step 3, the bottleneck is likely not the resource you preloaded but the connection or TTFB further upstream.

Produce the artifact.

Below is a template for the loading strategy document this lesson produces. Fill it out for one real page.

Pitfalls.

Pitfall 1: Preloading without a matching as attribute (or the wrong one)
The tell: you add a preload for your LCP image but in the Network waterfall you see the image fetched twice, once labeled "preload" and once labeled "img." The browser issued two fetches because the as type did not match the resource's actual use and it could not deduplicate them.
Fix: always include for images, for fonts, for stylesheets, for scripts. Double check by looking at the Network panel's "Initiator" column, a deduplicated preload shows the image fetch inheriting from the preload entry, not spawning a new one.

Pitfall 2: Omitting crossorigin on a font preload
The tell: you add and in the Network panel you still see two requests for that font file.
Fix: fonts are always fetched in CORS anonymous mode. The preload must declare crossorigin (equivalent to ) even for a self hosted font on your own origin. Without it, the preload and the eventual fetch use different cache keys and the browser fetches twice. Add while you are there; it lets the browser skip downloading the hint if the format is not supported.

Pitfall 3: Preconnecting to too many origins
The tell: you look at your and see for eight or ten origins. Your LCP has not improved or has worsened.
Fix: cap preconnect at two to three high confidence origins. Each preconnect allocates real OS resources (sockets, TLS state). Beyond a small number the overhead exceeds the benefit. Demote uncertain origins to. Revisit whether you actually need all those third party origins on the critical path.

Pitfall 4: Prefetching the whole application on first load
The tell: your Network waterfall shows a wave of low priority fetches starting after the page loads, ten or twenty route chunks downloading in the background on every page, regardless of where the user is in the app.
Fix: prefetch based on evidence. Use session analytics to identify the one or two most likely next navigations from each page and prefetch only those targets. "Prefetch everything" uses real bandwidth on metered connections, pollutes caches, and provides negligible user benefit for low probability routes.

Pitfall 5: Applying to too many elements
The tell: you mark six images on the page with thinking it will make them all fast. LCP does not improve; if anything the waterfall looks more congested.
Fix: is meaningful only relative to competing resources. When many resources are "high," none are actually elevated. Restrict to the single LCP image (or at most two images if there is a clear above the fold pair). Use generously on decorative and below fold images to help the one that matters win.

Pitfall 6: Adding to the hero image
The tell: after applying to all page images (often via a global component property or a blanket rule), LCP degrades significantly. The Network waterfall shows the hero image fetch starting only after a scroll event or a delayed intersection, rather than immediately.
Fix: never apply to the LCP element or any above the fold image. The browser's default behavior, no loading attribute, is already correct: it fetches immediately. Only add to images that are genuinely below the fold and unlikely to be reached instantly. If you use a component library that adds by default, override it explicitly for the first image on each page template.

Terms used.
Resource hint, a directive (preload, prefetch, preconnect, modulepreload) that tells the browser to fetch or warm a connection ahead of normal discovery.
preload, a resource hint to fetch a critical resource now, before the parser naturally discovers it; requires a correct as type and crossorigin mode or the fetch is wasted or duplicated.
prefetch, a low priority resource hint to fetch a resource for a likely next navigation, consuming idle bandwidth so the next page feels instant.
preconnect, a resource hint that warms DNS, TCP, and TLS to a third party origin before the real request arrives, hiding the connection handshake cost.
dns prefetch, a cheaper resource hint that resolves only DNS for an origin ahead of time; less costly than preconnect, appropriate for origins you are less certain about.
modulepreload, a resource hint that early fetches an ES module and its full static dependency graph, enabling immediate execution without serial round trips.
fetchpriority, the Fetch Priority API attribute (high, low, auto) that nudges a resource's rank in the browser's fetch queue; applies to, and fetch.
Browser priority model, the heuristics by which the browser ranks resource fetches given finite bandwidth and connection slots; document and CSS are high, images medium low, async scripts low.
Over preloading, the failure mode where preloading too many resources demotes the one that actually mattered, because priority and bandwidth are zero sum.
Speculative loading, fetching resources ahead of expressed user need, triggered by intent signals such as link hover, viewport proximity, or a route predictor.
Largest Contentful Paint (LCP), the loading vital: time until the largest image or text block in the viewport finishes rendering; the primary metric this lesson's optimizations target.
Preload scanner, the browser's lookahead mechanism that reads raw HTML bytes ahead of the main parser to start fetching linked resources early; CSS background images and dynamically inserted resources are invisible to it.
loading=lazy, an attribute that defers an image fetch until it nears the viewport; correct for below fold images, harmful on the LCP element.
Network waterfall, a stacked chart of one bar per request, offset by start time and width representing duration; the primary tool for reading the shape of a page load.
Critical rendering path, the minimal set of resources that must arrive and be processed before first meaningful paint; the target of preload and preconnect optimizations.
Flash of invisible text (FOIT), a font loading harm where text stays blank until the web font arrives.
Flash of unstyled text (FOUT), a font loading harm where fallback text shows and then swaps to the web font, causing a visible shift.
font display, a CSS descriptor controlling the trade off between blank text and swapping text during font load.

Going deeper.

Read:
The web.dev articles on Fetch Priority and the resource hint family cover implementation details and browser support nuances. Check them against the current spec, as support tables shift.
The Chrome developers blog posts on the Speculation Rules API describe the direction for declarative speculative loading; read the current browser compatibility before using in production.
Addy Osmani's writing on preload best practices (available on web.dev) provides concrete case studies showing measured before/after LCP changes from targeted preloads.

Practice:
Take one page from a project you own or a publicly auditable site. Run a Lighthouse audit. Identify the LCP element and its waterfall start time. Add one targeted preload or and re run. Quantify the change.
Use the Network panel's Priority column (right click the column headers to enable it) to read the browser's default priority assignments for every resource on a page. Compare what you expected to what the browser chose.
Audit the auto generated tags your bundler emits. Remove any that are not for resources the current page's critical path needs. Measure before and after.

Bridge to Rung 7:
This lesson has focused entirely on the load phase: getting the right bytes to the browser in the right order so the page appears as fast as possible. With the loading strategy tuned, the next frontier is what happens after load, what the page does in response to user interaction.

Rung 7 covers the runtime performance of an already loaded page: why the browser's single main thread becomes the bottleneck, how long tasks block input, how INP decomposes into input delay, processing time, and presentation delay, and how to read a flame chart to find the specific function responsible for a frozen UI. The concepts shift from network and fetch order to JavaScript execution and scheduler behavior, but the discipline is the same: identify the constraint, measure precisely, intervene surgically.


Part 11. Runtime Performance Long Tasks Re Renders And Inp.

Lesson 7, Runtime Performance: Long Tasks, Re Renders, and INP.
The page loaded fine. Why does it feel broken?: After load, the main thread is still the single point of contention, long tasks, bloated event handlers, and cascading re renders are what make a fast loading page feel sluggish to use.

Tier: Advanced Lesson handle: A profiled slow interaction from a real app: the captured flame chart, an attribution of the latency to input delay / processing / presentation, and a shipped fix (yield, worker, or re render reduction) with before/after interaction timing.

Intuition.

Picture a grocery store with one cashier. This cashier does everything: rings up groceries, restocks shelves when a new pallet arrives, answers the phone for price checks, handles returns, and also (somehow) bags everything. That is the browser's main thread, a single queue that handles JavaScript execution, style recalculation, layout, paint, and user input response, all sequentially, one at a time.

Now a customer walks up with an absolutely enormous cart. Two hundred items. The cashier puts their head down and starts ringing. While they're scanning item 87, your phone rings at the counter. The cashier cannot answer, they're mid scan. You stand there with the phone ringing, waiting. You try knocking. Nothing. Item 138. Item 156. Finally, the order is done and the cashier looks up. "Sorry, can I help you?"

That gap, from when the phone first rang to when the cashier finally picked it up, is your INP. The enormous cart was a long task. The phone call was a user tap. The cashier is the main thread.

This analogy carries through the whole lesson. The fixes are obvious once you see them: have the cashier ring a few items, then stop and pick up the phone, then go back to ringing (yielding). Hire a stockroom person to handle the restocking separately (Web Workers). Stop letting the same customer pile an absurd cart by fixing the upstream process (fixing re render trees). Every fix is just a different way to give the cashier breathing room to answer the phone.

What's actually happening.

The single main thread.

The browser runs your page in one main thread. That thread is responsible for:
JavaScript execution, your event handlers, framework rendering cycles, timers, promise microtasks
Style recalculation, computing which CSS rules apply to which elements after a change
Layout (reflow), computing the geometry of every box in the document
Paint, rasterizing the visual output to layers
Compositing, assembling layers and sending the frame to the screen
Input handling, receiving, routing, and responding to user events (taps, clicks, keypresses, scroll)

All of these compete for the same queue. When JavaScript is running, nothing else can. When layout is recalculating, nothing else can. The main thread does not multitask, it time slices only when tasks complete and control returns to the browser's scheduler.

This is not a design flaw that will be fixed someday. It is a fundamental constraint arising from the fact that JavaScript has unrestricted access to the DOM, and the DOM is not thread safe. Two threads touching the same DOM simultaneously would produce undefined, race prone behavior. The browser deliberately gives JS exclusive access, and the price is this single queue.

Understanding that everything is serial is the key mental model. Every millisecond spent executing a timer callback is a millisecond where a tap is sitting in a queue, waiting its turn.

Long tasks: the 50ms threshold.

The browser targets a new frame every roughly 16 milliseconds at 60fps, or every 8ms at 120fps on newer hardware. But the threshold that defines a "long task" in the Performance API and in tooling is approximately 50 milliseconds.

Why 50ms? A task that takes up to 50ms can be thought of as occupying at most one "budget" unit of main thread time while still leaving headroom in the same 100ms window for the browser to respond and deliver feedback that feels instantaneous to a human. Beyond that threshold, the delay becomes perceptible. Users start to notice the lag. The interaction feels sticky.

Any task that holds the main thread for more than about 50ms is a long task. During that task, the browser cannot pick up a new input event. The event is not dropped, it is queued, but the delay before the handler can even start is the duration of the blocking task.

Long tasks come from many sources:
Expensive JavaScript, heavy synchronous computation, large JSON parsing, synchronous XHR (yes, still in some codebases), long synchronous module initialization
Framework rendering cycles, a large component tree reconciling all at once
Third party scripts, analytics, chat widgets, A/B testing tools that run their own initialization on the main thread
Forced synchronous layout, a pattern so damaging it gets its own section below

INP defined.

Interaction to Next Paint (INP) replaced First Input Delay (FID) as a Core Web Vital because FID only measured one thing: the input delay of the very first interaction on the page. But most pages are used repeatedly, users click buttons, type in search boxes, open dropdowns, and what matters is how any of those interactions felt, not just the first.

INP is defined as the latency of the single worst (or near worst) discrete interaction across the entire page visit, measured from the moment the user acts to the moment the browser delivers the next visual update in response.

"Discrete" means gestures that have a clear start and a clear response: clicks, taps, and keypresses. Scrolling is excluded from INP because it is handled differently (often off the main thread via the compositor). Continuous gestures like mouse drag are also excluded for the same reason.

"Near worst" is a detail worth understanding. On a very long session with many interactions, INP is not literally the worst outlier, it trims the extreme tail slightly to avoid being dominated by accidental brushes of the keyboard. But practically, if you have any interaction that takes several hundred milliseconds, it will dominate your INP score.

The passing threshold is under 200ms. Needs improvement: 200, 500ms. Poor: above 500ms. These are not arbitrary, they reflect the thresholds at which responsiveness shifts from imperceptible to frustrating to outright broken feeling.

INP is not one number's worth of blame, it is three sequential phases, each with a different cause.

Decomposing INP: three parts, three different fixes.

INP is a single number, but it is made of three distinct phases. This decomposition is the most important thing in this lesson, because each phase has a fundamentally different cause and a fundamentally different fix. Confusing them is how engineers spend days optimizing the wrong thing.

Part one: Input delay.

Input delay is the gap between when the user acted and when the browser could start executing the event handler. During this gap, the main thread was busy with something else. The user tapped, but the cashier was mid scan on item 87 and could not look up.

Common causes of input delay:
A long task was running when the tap arrived, often a framework hydration cycle, a third party script firing its load callback, or a timer initiated batch of work
A microtask queue that is not draining, an unintended chain of resolved promises keeps the thread from reaching the event
A recurring timer (setInterval or repeated setTimeout) doing expensive work in the background that happens to fire at the wrong moment

The fix for input delay is about what was running when the user acted, not about the handler itself. Chunking long background work, deferring third party initialization, and generally not holding the main thread for extended periods are what shrink input delay.

Part two: Processing time.

Processing time is how long the event handler itself ran. Once the browser could start the handler, how long did the handler take?

This is the part most engineers instinctively reach for first, and sometimes it is the right place. An onClick handler that synchronously computes something expensive, or triggers a whole cascade of synchronous state updates, or does a synchronous fetch, will have a long processing time.

But processing time is often smaller than engineers expect, because most of the actual cost lives in the third part.

The fix for long processing time is about the handler's logic: chunking expensive computation within the handler, offloading pure computation to a Web Worker, or reducing the scope of state changes triggered per interaction.

Part three: Presentation delay.

Presentation delay is how long the render triggered by the interaction took. After the handler ran, the browser needed to recalculate styles, run layout, paint, and composite. That pipeline cost is the presentation delay.

This is the most overlooked part of INP. A handler can be blazingly fast, 3ms, but if it triggers a style recalculation across ten thousand nodes followed by a full layout, the presentation delay can be hundreds of milliseconds.

Presentation delay is where you are no longer in JavaScript territory. You have crossed into the rendering pipeline, the territory of Rung 8. But from a diagnosis perspective, you need to know it exists, identify when it is the dominant cost, and understand that reducing it means reducing the rendering work triggered by the interaction: fewer DOM nodes in the subtree, compositor only animations where possible, CSS containment, and careful avoidance of layout triggering properties.

The bridge to Rung 8 is exactly this: once INP attribution points at presentation delay as the bottleneck, the lesson of Rung 8 is what to do about it.

Reading a flame chart.

The Performance panel in Chrome DevTools is the primary tool for diagnosing long tasks and INP. Here is how to read it for a slow interaction.

Recording: Open DevTools, go to the Performance panel, click Record, perform the interaction you suspect is slow (click the button, type the keystroke, open the dropdown), stop recording. This gives you a trace that shows every task, every function call, every style recalculation and layout in the period you recorded.

Finding the long task: Long tasks are marked with a red corner triangle on their task bar in the Main thread lane. The bar width represents duration, a wide bar is a long task. Find the wide, red flagged bar that corresponds to your interaction.

Reading the call tree beneath it: Below the task bar, the flame chart shows a stacked call tree. The bottom of the stack is the entry point (often an event listener dispatch or a timer callback). Each row above it is a function that was called by the one below. Width = time spent. A wide bar at some level in the stack means that function and everything it called took a long time.

Walk down the call tree: you are looking for the widest leaf level bar, or the widest bar that does not itself have children (meaning the cost is intrinsic to that function, not delegated). That function is your culprit.

Distinguishing JS from rendering work: The flame chart colors tell you what kind of work is happening:
Yellow bars are JavaScript execution, your code, framework code, library code
Purple bars are style recalculation and layout, the browser's rendering engine computing styles and geometry
Green bars are paint and composite

When you see a long task that is mostly purple, the bottleneck is not in your JavaScript, it is in the rendering pipeline. That means the fix is not in your event handler; it is in reducing the rendering work triggered by the interaction. That is presentation delay territory, and it is Rung 8's domain.

When the long task is mostly yellow, look at the call tree. Is the wide bar your application code or a framework internal? Is it in a third party script? Is it a recursive render function that touches hundreds of components?

The Interactions lane and INP attribution: The Performance panel has an Interactions lane that shows discrete user interactions as small markers. Clicking on an interaction shows its full breakdown: input delay, processing time, and presentation delay, labeled explicitly. This is the INP decomposition described above, visible directly in the trace for each recorded interaction.

Fix family one: yielding.

Yielding is the practice of breaking a long task into multiple shorter tasks, handing control back to the browser's scheduler between each slice. The cashier rings ten items, sets the scanner down, picks up the phone, then resumes. The cart eventually gets rung, nothing is lost, but the phone was answered at the first opportunity.

The classical pattern is, scheduling the next chunk of work as a new task, which gives the browser a chance to process any queued input events before running the next chunk. This works but is imprecise: it does not let you specify priority.

A more modern approach is scheduler.postTask, which allows scheduling tasks with explicit priority levels (, background). Work that is not urgent for the user's next interaction can be scheduled as background, ensuring it yields whenever higher priority work is waiting.

is a newer API that makes the yield point explicit and minimal: you call it, the function suspends, the scheduler processes pending work, then resumes. It is the cleanest expression of "pause here, check for input, come back." As of writing, verify browser support before relying on it in production.

An older pattern that can be combined with yielding is checking, if input is pending, yield; otherwise continue with the next chunk. This avoids unnecessary yields when the thread is not actually being contested, keeping throughput up.

The key insight about yielding: you are not deleting work. All the same computation happens. You are simply interleaving it with input handling so the user's tap does not wait for the entire computation to finish before being acknowledged.

Yielding is the right fix when the culprit is processing time, a long event handler, or when a background task (not initiated by the user) is causing input delay by holding the thread.

Fix family two: Web Workers.

If computation is truly expensive and also truly independent of the DOM, pure number crunching, heavy data transformation, image processing, search indexing, the correct fix is not to yield the main thread periodically but to leave the main thread entirely.

A Web Worker runs in a completely separate thread. It has no access to the DOM at all. You communicate with it via postMessage / onmessage. The main thread posts data to the worker, the worker does its work on its own thread, and it posts back the result. The main thread is completely free the entire time the worker is running.

This is the right model for computation that is both expensive and does not need to touch the DOM to do its job. Examples: sorting or filtering a large dataset before rendering, parsing and transforming large JSON, running a client side search index query, any heavy cryptography.

The limitation: because workers cannot touch the DOM, any work that involves reading from or writing to the DOM cannot be moved to a worker. The data can be computed in a worker and the result handed back to the main thread for DOM application, but the DOM interaction itself always happens on the main thread.

Workers also have a transfer cost: large data payloads passed via postMessage are serialized and copied unless you use Transferable objects (like ArrayBuffers), which move ownership with zero copy. For large data, use Transferables.

Workers are the right fix when the bottleneck is expensive pure computation in the processing phase.

Framework re renders as a runtime cost driver.

In component based frameworks (React, Vue, Svelte, Angular, and others), a "render" is the framework's process of computing what the UI should look like from current state and producing a tree of virtual (or real) DOM nodes. A "re render" is doing that again because something changed.

Re renders are not inherently bad, they are how the framework keeps the UI in sync with state. The problem is unnecessary re renders: components re executing when nothing in their inputs actually changed, because of identity instability in the data passed to them.

Unstable callback identity. In React, a function defined inside a parent component is recreated on every render of the parent. If that function is passed as a prop to a child component, the child sees a "new" prop on every parent render, different reference, same behavior. A child wrapped in React.memo still re renders because the prop reference changed. The fix is useCallback to stabilize the function reference, but only when you have measured that the re render is actually costly.

Unstable object identity. Similarly, an object literal or array literal created inline during render is a new reference each time. passes a new object every render. useMemo can stabilize it.

State placed too high. If a piece of state is held in a component near the top of a large tree, every state update re renders that component and all its descendants. Moving state down to the component that actually needs it (or to a sibling boundary) limits the blast radius.

Context churn. React's Context API re renders every consumer when the context value changes. If the context value is a new object reference each render (a common mistake), all consumers re render on every parent render even if the logical data is unchanged. Splitting contexts and stabilizing values with useMemo address this.

Lists without stable keys. When React reconciles a list of elements, it uses the key prop to match old nodes to new nodes. Without stable keys, or with index as key when the list order can change, React cannot reuse nodes, it destroys and recreates DOM nodes unnecessarily, costing layout and paint time on top of the re render.

All of these are runtime costs. They do not appear in load metrics. They show up in INP because every user interaction that updates state triggers the rendering cycle, and if the cycle is bloated with unnecessary work, that work is processing time and presentation delay.

Diagnosing re renders with a profiler.

React DevTools (browser extension) includes a Profiler tab that records which components re rendered during a time window and why. After enabling it, you record a problematic interaction (click a button, type a keystroke), stop recording, and see a flamegraph or ranked list of components with their render durations and the reason for re rendering ("Props changed", which prop?, or "Context changed" or "Hooks changed").

The Profiler surfaces the exact component and the exact prop that caused an unnecessary re render, turning a vague "re rendering is slow" problem into a specific "this callback prop changes identity on every render of the parent" diagnosis.

Vue, Angular, and Svelte have their own profiling and devtools integrations that expose analogous information, though the terminology and mechanics differ by framework.

Without profiling first, you are guessing at which components are the problem. With it, you see ranked evidence.

Memoization as a costed tool.

After profiling reveals unnecessary re renders, the fix often involves memoization: React.memo (or the equivalent) to skip re rendering a component when its props are shallowly equal, useCallback to stabilize a callback's reference, useMemo to stabilize a computed value.

Memoization is a costed tool, not a free performance upgrade. Each memoized component adds:
A shallow comparison on every render of the parent, comparing each prop by reference (or by value for primitives). This has a cost. For very cheap to render components with many props, the comparison can cost more than just re rendering.
A cache entry that must be kept alive in memory for the lifetime of the parent component.

The failure mode from over memoizing is subtle: you add React.memo everywhere because you've heard it's "good for performance," but most of those components are trivial to render and the comparison overhead adds up across hundreds of components. The result is a slower app than without memoization.

The correct approach is: profile first, identify the specific components with disproportionate render cost, apply memoization precisely to those, re profile to confirm improvement. Memoization is a targeted tool for a diagnosed problem, not a default mode.

The workflow (copy this).

Follow this sequence every time you investigate a slow interaction. Do not skip steps.
Identify the interaction anecdotally. What does the user actually do that feels slow? Be specific: "clicking the Submit button on the checkout form" not "the checkout page is slow." Write it down.
Record in the Performance panel. Open DevTools becomes Performance. Set CPU throttling to 4x or 6x slowdown to simulate a median mobile device (your dev machine is fast; real users are not). Click Record, perform the interaction, stop. If you are using Chrome, the Interactions lane will show the interaction marker.
Open the interaction in the Interactions lane. Click the interaction marker to see the three part breakdown: input delay, processing time, presentation delay. Read the numbers. Which part dominates?
Find the long task. In the Main thread lane, look for the wide bar(s) with red corner triangles. The widest one in or near your interaction is the prime suspect.
Walk the call tree. Click the long task bar and examine the Bottom Up or Call Tree tab. Identify the specific function call responsible for the largest chunk of time. Is it your code? A framework internal? A third party script?
Classify the bottleneck:
Long task before the handler ran becomes input delay becomes fix: chunk background work, defer third party init, yield in competing long tasks
Long task during the handler becomes processing time becomes fix: yield the handler, offload to a worker, reduce state update scope
Purple bars after the handler becomes presentation delay becomes fix: reduce rendering work (see Rung 8)
Extensive yellow framework internal bars becomes likely re render cost becomes fix: profile with framework devtools, then memoize precisely

Same symptom, four different roots, the flame chart tells you which branch you're on before you touch anything.
Apply the fix. The fix depends entirely on the classification from step 6. Do not apply a generic fix. Match the remedy to the diagnosed part.
Re measure. Record the same interaction again under the same throttling conditions. Read the new interaction breakdown. Confirm the dominant phase shrank. Confirm the total INP improved.
Document the before/after. Record the flame chart screenshots, the numeric breakdown, the change made, and the new numbers. This is your artifact.

Produce the artifact.

After completing the workflow, produce a structured interaction report. Use this template:

This document is your proof of work. Vague statements like "it felt faster" are not an outcome. Numbers before and after, with the methodology recorded, are.

Pitfalls.

Pitfall 1: Optimizing load when INP is the problem.
The tell: Your Lighthouse score is green, LCP is fast, the page loads in under two seconds, but users complain the UI feels laggy and unresponsive. You spend a week on bundle size.
Fix: Separate load performance from runtime performance in your thinking. After the page loads, the performance story starts over. Check field INP in your RUM data or via the Chrome User Experience Report before deciding where to invest. If INP is failing and load is passing, the work is in the runtime, not the critical path.

Pitfall 2: Memoizing everything as a first move.
The tell: You wrap every component in React.memo, every callback in useCallback, every computed value in useMemo, because you've read this is "best practice", and then wonder why performance did not improve or slightly worsened.
Fix: Memoization has comparison overhead. Apply it after profiling shows a specific component re rendering expensively and unnecessarily. The rule is: measure first, memoize precisely, measure again.

Pitfall 3: Debouncing the handler but ignoring presentation delay.
The tell: You add a 300ms debounce to a search input handler to reduce "too many" renders, the flame chart shows processing time is now short, but INP is still high. You are puzzled.
Fix: Debouncing reduces how often the handler fires, not how expensive the render is when it does fire. If the resulting style recalculation and layout are expensive, presentation delay is still the bottleneck. Debouncing does not touch the rendering pipeline cost. Profile the full breakdown, not just the handler.

Pitfall 4: Reading a layout property mid handler (forced synchronous layout).
The tell: Your event handler reads element.offsetWidth or after modifying a style. The flame chart shows a purple layout bar appearing inside the yellow JavaScript task, not after it.
Fix: This is forced synchronous layout, the browser has to run layout immediately because your JS read a property that requires up to date geometry. If you must both read and write layout properties, batch all reads together first, then all writes. Reading before any writes avoids triggering a forced recalc. Libraries like FastDOM formalize this pattern.

The fix isn't doing less work, it's reordering the same reads and writes so the browser only has to compute geometry once.

Pitfall 5: Treating one slow render in a lab trace as representative of INP.
The tell: You record a performance trace on your fast laptop with no throttling, see one component that took 40ms to render, fix it, and declare INP fixed. Field data still shows INP at 600ms.
Fix: Lab traces on a fast machine understate what median real users experience. Always throttle CPU to simulate a realistic device. And INP is a field metric, a single lab trace is a hypothesis, not ground truth. After fixing, verify with field data (RUM, CrUX) that the p75 INP actually improved for real users.

Pitfall 6: Confusing input delay caused by third party scripts with your own handler cost.
The tell: You instrument your event handler, it runs in 5ms, but INP is 400ms. You cannot find anything slow in your code.
Fix: Look at what was running before your handler started. Third party scripts, analytics, chat, A/B testing tools, often fire timers and callbacks on the main thread, creating long tasks at unpredictable moments. If a third party long task was running when the user tapped, your handler queued behind it. Use the flame chart to look at the task before the handler dispatch, not just the handler itself. The fix may be deferring third party initialization to idle time.

Terms used.
Main thread, the single browser queue that handles script, style, layout, paint, and user input; the contention point that makes JavaScript so expensive.
Long task, any task occupying the main thread for more than about 50 milliseconds, during which the browser cannot respond to user input.
Interaction to Next Paint (INP), the responsiveness vital: latency from a discrete user interaction (tap, click, keypress) to the next visual update; the felt harm is a frozen, unresponsive UI.
Input delay, the INP component where the main thread was busy when the user acted, so the handler could not start promptly.
Processing time, the INP component measuring how long the event handler itself ran.
Presentation delay, the INP component measuring how long the render (style, layout, paint) triggered by the interaction took to appear.
Flame chart, the DevTools Performance visualization of the call stack over time; used to find the long task and walk down to the responsible function.
Yielding, breaking a long task into chunks and handing control back to the browser between them so input is serviced between slices.
scheduler.postTask / scheduler.yield, scheduling APIs for prioritized tasks and for explicitly yielding the main thread; availability varies, so verify against current docs.
isInputPending, a method to check whether user input is waiting, used in older patterns to decide when to yield the main thread.
Web Worker, a background thread for running pure computation off the main thread, keeping the UI responsive.
Re render, a framework re execution of a component's render; excessive re renders are a common runtime cost driving INP.
Memoization, caching a component, callback, or value to skip recomputation or re render; a costed tool whose comparison overhead can backfire if applied blindly.
Reconciliation, a framework's diffing of previous and next render output; unstable list keys force unnecessary DOM work.
Stable key, a consistent identity given to list items so the framework reconciles efficiently rather than tearing down and rebuilding nodes.
Forced reflow (forced synchronous layout), when JavaScript reads a layout property after a style write, forcing the browser to recompute layout synchronously mid script.
Layout (reflow), the pipeline stage that computes the geometry of every box: position and size; forced when JS reads a layout property after a style write.
Paint, the pipeline stage that rasterizes elements into pixels on layers; triggered by properties like color, box shadow, and background.
Composite, the final pipeline stage that assembles painted layers, typically on the GPU; transform and opacity can be handled here off the main thread.
Rendering pipeline, the browser's sequence of recalculate style, layout, paint, composite; which CSS property you touch decides how much of it reruns.
Total Blocking Time (TBT), a lab only metric summing main thread blockage beyond 50ms between FCP and interactivity; used as a lab proxy for INP, not identical to it.
Real User Monitoring (RUM), instrumenting actual visitors to collect field performance data from their real sessions, devices, and networks.
CPU and network throttling, DevTools settings that simulate slower devices and connections so a lab trace reproduces what slower real users experience.

Going deeper.

Read:
The web.dev article on INP and its three components is the authoritative reference for the decomposition described in this lesson. The attribution build of the web vitals library surfaces input delay, processing time, and presentation delay from real user sessions, read its documentation to understand what fields come back.
The Chrome Developers documentation on long tasks and the Long Tasks API gives the precise definition and the PerformanceObserver pattern to capture them in the wild.
The scheduling explainers for scheduler.postTask and scheduler.yield on the WICG GitHub repository give the rationale and current status of these APIs. Confirm support tables before shipping.

Practice:
Take any interaction in a real application you are working on (or a public demo site). Record a Performance trace with 4x CPU throttle. Find the worst long task. Walk the call tree to the responsible function. Write down which INP phase dominates and why. Then make one targeted fix and re record.
In a React application, open the React DevTools Profiler on any page with a list. Click anywhere that triggers a re render. Look at the ranked components list, which component re rendered most often, and why? Try applying React.memo to the most expensive one and verify with a second profile that it skipped.
Implement a simple yielding pattern: take a loop that processes a large array synchronously and convert it to chunks separated by. Use the Performance panel to confirm the single long task became several shorter ones with gaps between them.

Bridge to Rung 8:
Presentation delay, the third component of INP, is the doorway into the next lesson. When your flame chart shows mostly purple bars after the handler (style recalculation and layout, not JavaScript), the bottleneck is not in your code. It is in the browser's rendering pipeline. Rung 8 covers that pipeline in depth: why some CSS properties are cheap and others expensive, what layout thrashing is and how to eliminate it, how compositor only animation keeps motion smooth even under load, and how hydration architectures shape the rendering cost of modern frameworks. The fix for presentation delay lives there.


Part 12. Rendering Cost Layout Paint Composite And Hydration.

Rendering Cost, Layout, Paint, Composite, and Hydration.
The browser is an assembly line, not a light switch: touch an early station and every downstream station reruns; touch only the final station and the rest of the factory never wakes up.

Tier: Advanced Lesson handle: A reworked expensive animation or janky scroll made compositor only (or correctly using /contain), one read after write layout thrash loop fixed by batching, and a short note judging whether the page's hydration model fits its interactivity.

Intuition.

Picture a car assembly line. Station 1 stamps the body panels (style). Station 2 welds and measures the frame (layout). Station 3 sprays paint (paint). Station 4 bolts the completed car onto its wheels and rolls it out the door (composite).

If you change a measurement at Station 2, say, you decide the door opening needs to be two centimeters wider, every worker downstream has to redo their job. The painter re masks and re sprays. The finisher re installs the trim. Nothing downstream can skip because they were all working from measurements that are now wrong.

If you change only the color of the paint at Station 3, Station 2 (measurements) never hears about it. The frame is already welded. Only the painter and the finisher downstream have to act.

If you change only the final position of the car on the floor, how far it rolls out, its translation in space, you do not re stamp, re weld, re spray, or re paint anything. You just move the completed unit. That is composite only work: all four stations are intact; only the last handoff changes.

This is exactly the browser's rendering pipeline. Every CSS property you touch, every DOM mutation you make, lands at a particular station. The browser cannot skip any downstream station after the one you touched. Knowing which station a property hits is not trivia, it is the difference between an animation that stays silky at 60 frames per second and one that judders whenever the main thread sneezes.

What's actually happening.

The four pipeline stages.

Recalculate style is the first station. The browser takes the raw CSS rules, applies selector specificity, handles inheritance, and resolves computed values for every element in the DOM. When a class changes, a style attribute is written, or a pseudo class toggles (like ), the browser marks affected elements as needing a style recalculation. This pass is generally fast unless the selector complexity is extreme or the DOM is enormous, but it is the mandatory gate before anything downstream can run.

Layout (also called reflow) is the geometry station. Given the computed styles, the browser calculates the position and size of every box, width, height, top, left, margins, paddings, borders, and writes those numbers into the layout tree. Layout is expensive because it is deeply cascading: changing the width of a parent can change the width of every child, their children, and their neighbors in a flex or grid container. Layout is also the most common performance landmine because JavaScript can force it to run synchronously mid script.

Paint is the rasterization station. The browser takes the sized, positioned elements and draws their visual appearance, colors, backgrounds, borders, box shadows, text glyphs, into bitmaps called layers. Paint does not know about position on screen; it just renders pixels as if each element's layer were its own private canvas. Paint is expensive when layers are large, when they have complex effects like gradients or blur, or when many layers need repainting simultaneously.

Composite is the final station. The GPU takes all the painted layers and assembles them into the final frame you see. It handles translation, rotation, scale, and opacity of layers without touching the pixel data inside them. Moving a layer one pixel to the right is a matrix multiply on the GPU, trivially cheap, not a re paint of the pixels inside. This is why compositing is fast.

Which property hits which stage.

This is a concrete, learnable map. It is not exhaustive but it covers the properties you will encounter most often.

Properties that trigger layout: width, height, padding, margin, top, left, right, bottom, position (when switching between static and positioned), display, overflow. Changing any of these forces the browser to redo geometry for the affected element and potentially for many of its ancestors and siblings. This is the most expensive tier.

Properties that trigger paint (but not layout): color, outline, (when not composited). These skip the geometry recalculation but still require rasterizing new pixels. The cost is proportional to the painted area and complexity of the effect.

Properties that can be handled compositor only: transform (translate, scale, rotate, skew), opacity, filter (with some restrictions), (when it causes promotion). These are the properties you should reach for first when building animations. They do not cause layout or paint on the main thread; the compositor thread handles them entirely on the GPU, independently of whatever JavaScript is blocking the main thread.

The practical takeaway: if you want to move an element, use instead of animating left. If you want to fade something, use opacity instead of toggling from opaque to transparent. If you want to scale something, use instead of animating width and height.

Entering the pipeline further left means every station to the right must rerun too.

Why compositor only animation is smooth under load.

The browser's main thread is a single queue handling JavaScript execution, style recalculation, layout, paint, and event dispatch. When your JavaScript runs a heavy computation or a library triggers an avalanche of re renders, the main thread is occupied for tens or hundreds of milliseconds. During that time it cannot run animations that depend on layout or paint, those stages need the main thread.

The compositor thread runs separately. It is watching a list of layer transforms and opacities and blending them on the GPU at whatever rate the display requests. When the main thread is buried in work, the compositor thread keeps blending. An element animating with transform will glide across the screen at 60 fps even while your main thread is technically "busy." An element animating with left will stutter the moment any meaningful script runs, because left forces layout on the main thread.

This is why the distinction between compositor only and layout triggering properties matters so much for INP and for scroll/animation smoothness: it determines whether performance degrades gracefully under concurrent load or falls off a cliff.

Promoting deliberately with.

is a hint to the browser that an element is about to change. When you write, the browser promotes that element to its own compositor layer before the animation starts, so there is no jank on the first frame while it builds the layer.

The correct use is narrow: apply it to elements that genuinely animate, shortly before the animation begins, and remove it when the animation ends. A common pattern is to apply in a JavaScript hover handler or on an animation start class and remove it when the animation ends.

The failure mode is applying broadly as a "performance optimization" across many elements. Every promoted layer consumes GPU memory for its backing texture. A page with dozens or hundreds of promoted layers can exhaust GPU memory, causing the browser to swap layers back to software rendering, which is both slower and more expensive than if you had never used at all. This is the layer explosion failure mode. On mobile devices with limited GPU memory, it can degrade performance catastrophically. The rule: use surgically, not preventively.: skipping off screen rendering work.

is a CSS property that tells the browser it can skip layout and paint for elements that are not in the viewport. It is conceptually powerful: if you have a long article with ten sections, the browser can fully render only the first section, skipping the geometry and painting work for sections that are scrolled far offscreen. When the user scrolls toward those sections, the browser renders them just in time.

The rendering savings can be substantial on pages with large amounts of content below the fold.

The required companion is. When the browser skips rendering an element, it has no computed dimensions for it. Without, all the skipped elements collapse to zero height and the scrollbar geometry becomes wildly wrong, the page looks much shorter than it is, and the scrollbar thumb jumps as sections render. gives the browser a placeholder size to use for layout purposes even when the element's contents are not rendered.

The wrong use is applying to elements that are visible on first load, including above the fold content. Doing so tells the browser it may skip rendering work that it absolutely needs to do immediately, at best it has no effect; at worst it can delay the LCP element from rendering and hurt your most visible metric.

is the stricter variant that behaves like for rendering purposes but preserves the element's rendered state (so revealing it later is instant). Use it for content that should be rendered once and then hidden, like an off screen panel.

contain: isolating a subtree from the rest of the page.

contain is a CSS property that declares a containment boundary around a subtree, informing the browser that changes inside that subtree cannot affect the geometry, painting, or style of elements outside it.

means nothing inside this element affects the outside layout, and vice versa. The browser can skip checking this subtree when recalculating layout for an unrelated change elsewhere on the page.

means nothing inside can visually overflow the element's border box, so the browser can skip repainting this subtree when something outside changes, and can skip painting it when it is offscreen.

is shorthand for layout + paint + size + style containment, the most aggressive option.

The value for component based architectures is real: a self contained widget (a chat bubble, a data table, a card) marked with can be laid out and painted independently of the rest of the page. A style change inside it does not trigger a global layout recalculation. On pages with many independent components rendering and updating simultaneously, this can meaningfully reduce rendering overhead.

Layout thrashing.

Layout thrashing is one of the most damaging and most invisible performance problems in frontend JavaScript. Here is how it happens.

The browser is smart about layout: it does not recalculate geometry after every single style write. Instead it batches up pending style writes and runs layout once, just before it needs to paint. This is called the "pending layout" optimization.

But there is a catch: whenever JavaScript reads a layout property, offsetWidth, offsetHeight, getBoundingClientRect, scrollTop, clientHeight, and a long list of others, the browser must give back a fresh, accurate answer right now, not a stale one. If there are pending style writes sitting in the queue, the browser has to flush them and run layout synchronously before it can return the value.

In a loop, this becomes catastrophic:

Each iteration forces a synchronous layout recalculation (a forced reflow). On a list of a hundred items, you have just made the browser run layout a hundred times where once would have sufficed. This shows up in the DevTools flame chart as purple "Recalculate Style" and "Layout" blocks clustering densely in a tight band, often annotated with "Forced reflow."

Every read finds a dirty queue, so the browser pays for a full layout pass on every single iteration.

The fix is to separate reads from writes:

All reads happen before any writes. The writes queue up in the browser's pending layout buffer. Layout runs exactly once, before paint. You have reduced N forced reflows to zero.

When you cannot restructure a loop this cleanly, perhaps because the read depends on the previous write, requestAnimationFrame can help by deferring the work to the next frame boundary. Libraries like FastDOM formalize the read/write batching pattern. But the conceptual solution is always the same: never interleave reads and writes to layout properties.

Hydration cost.

Server Side Rendering (SSR) sends the browser a complete HTML document. The user sees content quickly, the LCP image paints, the text is readable. But the page is not yet interactive. The HTML is a static picture. Buttons do nothing. Forms do not submit. Scroll handlers do not fire.

To make the page interactive, the JavaScript framework must download, parse, and execute the client side bundle, then walk the entire server rendered DOM tree, claim ownership of each element, and attach event listeners. This process is called hydration. Until it completes, the page has what some practitioners call "the uncanny valley" effect: it looks like a working page but responds to taps and clicks with silence.

The dead window between first paint and hydration completing is one of the most impactful sources of poor INP scores and high Total Blocking Time on SSR applications. A large bundle means more parsing. A complex component tree means more reconciliation during hydration. Every millisecond the main thread spends hydrating is a millisecond it cannot spend responding to a user who is tapping a button they can already see.

The uncanny valley is this gap: everything the user sees exists before the browser has finished wiring it up.

Architectural responses to hydration cost.

Partial hydration hydrates only the components that need to be interactive and leaves purely static markup as plain HTML. A pricing table with no interactivity, a static hero section, a text article, these can remain server rendered HTML without a client side component wrapper or event listeners. The savings come from the fact that the hydration cost scales with the number of hydrated components; reducing that number directly reduces cost. The challenge is that most frameworks were designed to hydrate the entire tree, and partial hydration requires either a framework that natively supports it or careful manual partitioning.

Progressive hydration hydrates components in priority order over time rather than all at once. Critical interactive components near the top of the page, the nav, the search box, the first CTA, hydrate first and become responsive immediately. Below the fold components hydrate later, often idle scheduled. The user visible effect is that the parts they are most likely to interact with first become interactive fastest. The tradeoff is implementation complexity: you need to explicitly rank components and manage the hydration queue.

Selective hydration (as implemented in some frameworks) defers a component's hydration until the user actually interacts with it, hovering, tapping, or scrolling it into view. The approach takes partial hydration further: components that the user never interacts with on a given visit are never hydrated at all. The risk is that the very first interaction with a component has a small delay while its hydration runs. For rarely used components deep in a page this is usually a worthy tradeoff; for the primary call to action it may not be.

Islands architecture treats an SSR page as a largely static document with isolated interactive "islands", a comment widget, a product picker, a live search box, each of which hydrates independently. The surrounding HTML is never touched by any framework client side. Islands are loaded and hydrated individually, often with separate small bundles, so the main thread never has to hydrate the whole page in one pass. The page is fast to interactive because there is almost nothing to hydrate globally. The constraint is that islands do not share state directly; inter island communication requires explicit coordination (events, global stores). This architecture is best suited to content heavy sites where most of the page is static and interactive regions are well defined and independent.

Streaming SSR changes the delivery model rather than the hydration model. Instead of waiting for the entire HTML document to be ready server side before flushing the response, the server streams HTML in chunks. The browser can start parsing and rendering the first chunk, typically the shell, the above fold content, the critical CSS, while the server is still computing later chunks. The user sees meaningful content earlier. When each HTML chunk arrives with its associated component JavaScript, that component can hydrate independently rather than waiting for the entire page's JS to load. React's Suspense based streaming, for example, lets the server flush a loading boundary immediately and fill in the heavy to compute content when it is ready. The net effect is that content and interactivity arrive progressively.

None of these approaches is free. Partial hydration requires framework support or careful handcrafting. Progressive hydration requires explicit priority assignments. Selective hydration introduces first interaction latency. Islands architecture constrains state sharing. Streaming SSR requires a server that supports streaming responses and a framework that understands boundary based flushing. The question to ask is not "which one is best" but "what is the interactivity profile of this page?" A mostly static marketing page with one email signup form is an ideal islands candidate. A deeply interactive single page application where every component has state may be poorly served by any of these approaches and benefits more from aggressive code splitting and yielding on the client.

The workflow (copy this).

Step 1, Record a trace of the janky interaction or scroll.
Open Chrome DevTools, go to the Performance tab, enable CPU throttling (4x or 6x is realistic for a mid range Android device), and record ten seconds while reproducing the jank. Save the trace.

Step 2, Identify layout triggering or paint triggering animations.
In the trace, look for "Recalculate Style" and "Layout" blocks that appear on every animation frame. If your animation fires 60 times per second and you see 60 Layout blocks, you are triggering layout on every frame. Find the call stack inside the Layout block, it will point to the CSS property causing it.

Step 3, Replace layout triggering properties with transform/opacity.
If you are animating left/top, switch to. If you are animating width/height, consider, though be aware scale changes the visual size without changing layout flow, so it is appropriate for things like modals and cards but not for flow affecting resizes. If you are animating for fade effects, opacity on a wrapping element is the compositor only equivalent.

Step 4, Verify the animation is now compositor only.
Re record. The Layout blocks should be gone from the animation frames. In the Layers panel, confirm the element has its own layer. If you added, confirm it is only on elements that actually animate, and check GPU memory in the Memory panel for unusual growth.

Step 5, Find layout thrashing.
In the same trace, look for the telltale purple "Forced reflow" warnings, they appear as annotations on Layout blocks in the main thread lane. Click one; the call stack will point to the JavaScript line that triggered the forced synchronous layout (the read that followed the write).

Step 6, Batch reads before writes.
Find the loop or sequence causing the thrash. Identify every layout property read and every style write. Restructure: all reads first, collect the values, then all writes in a second pass. Re record and confirm the forced reflow warnings are gone.

Step 7, Audit and contain candidates.
Scan the page for long lists, paginated feeds, long articles, or repeated cards. Apply with an estimated. Check that nothing in your viewport critical content (above the fold LCP candidates) is wrapped in it. Test scrollbar behavior; adjust estimates if the scrollbar jumps.

Step 8, Judge the hydration model.
Answer these questions: What fraction of this page's elements need client side interactivity? How large is the framework's hydration bundle? How long does hydration take on a simulated mid range device (look at TBT in Lighthouse)? Is the page content first (articles, marketing, docs) or interaction first (dashboards, editors, forms)? Write a short note, two to four sentences, that states the current hydration approach, whether it fits the page's interactivity profile, and what alternative (if any) would reduce the dead window.

Produce the artifact.

A completed audit looks like this. Adapt it to your specific page.

Pitfalls.

Pitfall 1: Animating width/top instead of transform.
The tell: you have a smooth looking animation in a low load demo that stutters when any other script runs on the page.
Fix: any animation that moves an element should use. Any animation that scales an element should use. Check the DevTools Performance trace; layout blocks appearing on every animation frame confirm the problem.

Pitfall 2: on everything as a "free speed up".
The tell: you added to your card components globally (in a base stylesheet or a component's default styles) "just in case," and now users on low memory devices report sluggish scrolling or visual glitches.
Fix: is a cost, not a benefit, unless animation is imminent. Remove it from static elements. Apply it dynamically (a JavaScript class added on interaction start, removed on end) to the specific elements that will animate.

Pitfall 3: on above the fold or LCP candidate content.
The tell: your LCP score has gotten worse after adding to a section, or the hero image paints late.
Fix: is only for content that starts offscreen. Audit every element you apply it to and confirm it is genuinely below the initial viewport on all target devices. LCP candidates must never be inside a container.

Pitfall 4: Hidden forced reflow inside a library or utility function.
The tell: you do not see interleaved reads/writes in your own code, but the flame chart still shows forced reflow warnings during a list render or animation tick. The call stack in the warning points into a third party module.
Fix: expand the call stack in the DevTools forced reflow annotation. Identify the library function doing the read. Either patch the usage (sometimes you can avoid the call path that triggers the read), cache the value outside the loop, or switch to a library that does not thrash. Sometimes the fix is to batch your writes so the library's read at the start of its tick finds a clean, already flushed layout.

Pitfall 5: Fully hydrating a largely static page.
The tell: Lighthouse reports high TBT on an SSR page; a DevTools trace shows a long hydration task on load; users on mid range devices report a dead window after paint where clicks do nothing.
Fix: audit what fraction of the page's DOM actually needs event listeners. If it is a small fraction, explore partial hydration, islands architecture, or, for very simple cases, not using a framework for the static parts at all. The goal is to shrink the hydration task, which means shrinking the number of components hydrated, not just the network download size.

Pitfall 6: Assuming streaming SSR eliminates the heavy bundle problem.
The tell: you adopted streaming SSR and the perceived load improved (content appears earlier), but TBT and INP on mid range devices stayed high.
Fix: streaming improves the delivery timing of HTML, the user sees content sooner, but if the client side bundle is large, parsing and executing it still blocks the main thread for a long time during hydration. Streaming SSR and bundle reduction address different problems and are complementary, not substitutes. Measure TBT before and after adopting streaming; if it remains high, the bundle is your next target.

Terms used.
Rendering pipeline, the browser's sequence of recalculate style, layout, paint, composite; which CSS property you touch decides how much of it reruns.
Layout (reflow), the pipeline stage that computes the geometry of every box: position and size; forced when JS reads a layout property after a style write.
Paint, the pipeline stage that rasterizes elements into pixels on layers; triggered by properties like color, and background.
Composite, the final pipeline stage that assembles painted layers, typically on the GPU; transform and opacity can be handled here off the main thread.
Compositor only animation, animating transform and opacity so work stays on the compositor off the main thread, producing smooth motion even under load.
will change, a CSS hint that promotes an element to its own layer in anticipation of change; overuse causes a layer explosion that consumes GPU memory.
Layer explosion, the failure mode where too many promoted layers (often from excess ) exhaust GPU memory and degrade performance.
content visibility, a CSS property that skips rendering work for off screen subtrees; paired with and wrong on always visible elements.
contain, a CSS property that isolates a subtree's layout, paint, or style so internal changes do not invalidate the whole page.
Layout thrashing, interleaving DOM reads and writes in a loop so the browser recomputes layout synchronously each iteration; fixed by batching reads then writes.
Forced reflow (forced synchronous layout), when JavaScript reads a layout property after a style write, forcing the browser to recompute layout synchronously mid script.
Hydration, attaching JavaScript event listeners to server rendered HTML to make it interactive; the gap before hydration completes is a major INP and TBT source.
Server Side Rendering (SSR), generating HTML on the server per request so users see content before client JS runs; followed by hydration.
Total Blocking Time (TBT), a lab only metric summing main thread blockage beyond 50 ms between FCP and interactivity; used as a lab proxy for INP.
Partial hydration, hydrating only the interactive parts of a page and leaving static markup as plain HTML to cut hydration cost.
Progressive hydration, hydrating components in priority order over time rather than all at once.
Selective hydration, deferring a component's hydration until a user interacts with it.
Islands architecture, an approach that hydrates independent interactive regions separately while the surrounding content stays static HTML.
Streaming SSR, sending server rendered HTML in chunks so content and interactivity arrive progressively instead of in one blocking response.
Main thread, the single browser queue that handles script, style, layout, paint, and user input; the contention point that makes JavaScript so expensive.
Flame chart, the DevTools Performance visualization of the call stack over time; used to find the long task and walk down to the responsible function.
Interaction to Next Paint (INP), the responsiveness vital: latency from a discrete user interaction to the next visual update; a long dead window during hydration is a primary cause of poor INP.

Going deeper.

Read:
The CSS Triggers project (now maintained by community forks) lists which pipeline stages each CSS property touches, worth bookmarking as a reference rather than trying to memorize the full list.
Google's "Rendering Performance" guide in the Chrome Developers documentation covers the pipeline and compositor thread model in detail.
"Avoid Large, Complex Layouts and Layout Thrashing" in the web.dev performance guides has concrete examples of thrash patterns and the batching fix.
The Astro documentation on islands architecture and the Qwik documentation on resumability both give you a real implementation sense of how these hydration strategies are built in practice.

Practice:
Take a page with a CSS transition on height (accordion, collapsible panel) and rework it to use or the newer CSS approach; measure TBT and the presence of layout blocks in the trace before and after.
Write a microbenchmark that reads offsetHeight 100 times inside a write loop versus batching; open the Performance tab and compare the forced reflow count.
Build or find an SSR page with React or Next.js and use the DevTools Performance tab to find the hydration task. Note its duration. Then comment out half the interactive components (to simulate partial hydration) and re measure; observe the TBT delta.

Bridge to Rung 9:
You now have the mechanical tools to eliminate expensive rendering work: compositor only animations, read/write batching, containment, and hydration model reasoning. But you have been working from lab traces, one device, one controlled load, your own reproduction. Real users run on hardware you do not own, on networks you cannot simulate, with browser extensions, background tabs, and low battery modes that transform performance profiles in ways no DevTools recording captures. Rung 9 is about closing that gap: instrumenting real visitors with field RUM, reading distributions (not just medians), understanding why your clean lab trace can coexist with a failing field p75, and building the attribution trail that lets you connect a specific rendering mechanism, the layout thrash you just fixed, to a measurable shift in real user INP. The techniques you learned here tell you what to fix; measurement tells you whether it mattered for people who were not you.


Part 13. Measurement Field Rum Lab Profiling And Attribution.

Lesson 9: Measurement, Field RUM, Lab Profiling, and Attribution.
The ground truth problem: a clean lab profile means nothing if real users are suffering, field data is the only evidence that matters, and attribution is how you find out why.

Tier: Expert Lesson handle: A real app instrumented with the web vitals library including attribution, a few days of captured field data, the single worst real user metric reproduced in a throttled lab trace, and a written diagnosis naming the responsible element/interaction, whether it is first or third party, and the fix.

Intuition.

Imagine a doctor who has been treating a patient for months based purely on what the patient describes in the waiting room. The patient says they feel tired. The doctor prescribes iron supplements. The patient still feels tired. So the doctor tries a different supplement. Still tired. The problem, of course, is that the doctor has been guessing from reported symptoms rather than ordering a blood test. The blood test would reveal that the patient's thyroid is underactive, a finding that no amount of symptom guessing would reach, because the surface presentation is the same for a dozen different conditions.

Performance optimization without field data is that doctor. You profile your page on your M2 MacBook on a 500 Mbps office connection, watch the waterfall come in at 1.1 seconds, run Lighthouse and see a green score, and conclude the page is fast. Meanwhile, a significant fraction of your actual users, the ones on mid tier Android phones with two year old chipsets, sitting in a car park with intermittent 4G, are watching your Largest Contentful Paint come in at four and a half seconds. They are not imaginary. They are in your field data. But you cannot see them if you are not collecting field data.

The blood test for a web page is Real User Monitoring. It collects the vital signs, LCP, INP, CLS, from actual browsers, actual devices, actual network conditions, and actual interaction sequences that you never would have scripted. It tells you what is actually happening in your population, not what happens on your machine. And like a good blood panel, it does not just tell you the number is bad, with attribution data it names the cause, the organ, the specific marker that is out of range.

This lesson is about closing that gap: instrumenting the page correctly, reading the data as a distribution rather than a single number, understanding what makes the lab fundamentally blind to certain problems, and then using the lab as a precision tool to reproduce and diagnose a specific field failure you already know exists. The sequence matters: field first, then lab. Not lab first, then hope the field agrees.

What's actually happening.

Real User Monitoring defined.

Real User Monitoring is the practice of instrumenting actual visitor sessions to collect performance metrics from their real browsers, devices, networks, and interaction patterns. Unlike a synthetic lab run, which is one controlled load on one simulated device, RUM aggregates thousands or millions of individual data points across the full diversity of conditions your users actually experience.

The distinction matters enormously. A lab run is, by design, a best case scenario: you control the device, you control the network profile, you control the starting state of the browser, and you reload the page fresh. Real users arrive from search results on a phone they have been using for two years with fifty tabs open, on a network that briefly drops packets, after following a link that means the browser has a warm DNS cache for some origins but not others. These are not edge cases. They are the normal. Your p75 field threshold, the bar Google uses to determine whether a Core Web Vital passes, is computed from these real experiences, not from your laptop.

RUM is the evidence layer. Everything else, Lighthouse scores, DevTools traces, bundle analysis, is the debugging layer. You use the evidence to know what is actually broken, and the debugging layer to understand why.

The web vitals library.

Google publishes an open source JavaScript library called that measures LCP, INP, and CLS (and the supporting metrics FCP and TTFB) from real user sessions with the same logic the Chrome browser uses internally. This matters: using the library means your field numbers will be comparable to what Chrome UX Report and PageSpeed Insights show, because they share the underlying implementation.

The basic usage pattern is simple. You import the metric functions and register a callback that fires when each metric is ready to report:

Each callback receives a metric object with a name (e.g. ), a value (the raw measurement in milliseconds for LCP and INP, a unitless score for CLS), a rating (, or ), and an id that uniquely identifies this metric instance for deduplication.

A critical timing nuance: metrics report at different moments. LCP is reported when the browser determines the largest contentful element has finished loading, typically shortly after the page becomes interactive. INP is reported on visibilitychange or pagehide because it accumulates across the whole session and the worst interaction may happen late. CLS accumulates across session windows and is similarly reported at unload. Your collection pipeline must handle reports that arrive when the user is navigating away, which is why beaconing strategy matters.

Attribution: the upgrade that makes RUM debuggable.

The base library tells you that your LCP is 3.8 seconds. That is useful for knowing you have a problem. It does not tell you which element was the LCP, why it was slow, or what part of the pipeline caused the delay. For that you need attribution.

The library ships an attribution build (imported from ) that populates an attribution object on each metric. The attribution data is different for each metric, and each piece of it is a diagnostic clue:

LCP attribution includes element (a CSS selector identifying the LCP node), url (if it is an image, the image URL), timeToFirstByte (how long the document TTFB took), resourceLoadDelay (the gap between TTFB and when the LCP resource started loading, often caused by the preload scanner missing a dynamically injected image), resourceLoadDuration (how long the image itself took to download), and elementRenderDelay (how long after the resource loaded before the element actually painted, often caused by main thread contention). These four numbers sum to the total LCP value, and each one points at a different fix.

The four attribution components sum to the total LCP value, and each one points at a different fix.

INP attribution includes interactionTarget (a CSS selector for the element that was interacted with), interactionType (pointer or keyboard), and the three INP time components: inputDelay (how long the main thread was busy before the handler started), processingTime (how long the event handler ran), and presentationDelay (how long the render triggered by the interaction took). The attribution also includes longAnimationFrameEntries, which are the long animation frames that contributed to the delay, these point directly at the scripts running during the interaction, including third party scripts.

Each of the three phases names a different suspect, from main thread contention to a slow handler to slow rendering.

CLS attribution includes largestShiftTarget (the DOM node that moved the most), largestShiftValue (its contribution to the score), largestShiftTime (when it happened), and loadState (whether the shift happened during initial load or later, e.g. after a lazy loaded element arrived). Knowing the exact node that shifted and whether it happened during load or in response to a late arriving resource is usually sufficient to identify the fix immediately.

Using the attribution build looks like this:

This attribution data, aggregated across thousands of sessions, gives you a ranked list of specific causes rather than a vague performance score. You move from "INP is bad" to "the add to cart button click has a 280ms input delay caused by a third party analytics script, in 83% of poor sessions."

Beaconing: sending metrics without harming the page.

There is a trap in naive metric collection: if you send your metrics data via a regular fetch call and the user navigates away, the browser may cancel the request. More insidiously, if you beacon on unload or beforeunload, you can block the browser from being able to use the back forward cache, which is itself a significant performance win for return visits.

The correct approach uses two mechanisms together. For metrics that report during page load (FCP, TTFB, sometimes LCP), you can use a simple fetch. For metrics that report at session end (INP, CLS), you use, which is specifically designed for this use case: it sends the request asynchronously, does not block navigation, does not cancel when the page unloads, and does not require keeping the page alive. The beacon has a size limit (typically around 64KB), but a small JSON payload with metric data is far below that.

The correct event to trigger your beacon is visibilitychange when the document.visibilityState becomes. This fires reliably on mobile when a user switches apps, as well as on desktop tab switches and navigations. It is more reliable than unload (which does not fire on mobile) and does not block the back forward cache.

The flag on the fetch fallback is the equivalent of sendBeacon for environments that do not support it, it tells the browser to continue the request even after the page unloads.

One more trap: do not add any significant computation inside your metric callbacks. If you do heavy processing (serialization, filtering, aggregation) synchronously in the INP callback, you are harming the very metric you are trying to measure. Keep callbacks lean. Do any enrichment asynchronously or server side.

Reading distributions, not averages.

Once you have field data flowing, the single most important shift in how you read it is to stop looking at averages and start looking at percentiles. An average LCP of 2.2 seconds tells you almost nothing useful. It could mean every single user has a 2.2s LCP, or it could mean 90% of users have a 1.5s LCP and 10% have a 7 second LCP. The average is identical in both cases. The user experience is radically different.

The Core Web Vitals thresholds are specified at the 75th percentile (p75): at least three out of four visits must be in the "good" range for a page to pass. This is the number you optimize toward. But passing p75 is a floor, not a ceiling.

Look at your p95 and p99 as well. These are the people in the tail, the worst real experiences, and they are often on the devices and networks that matter most to equity: users in regions with slower infrastructure, users on older devices, users who cannot easily afford to upgrade. A passing p75 with a catastrophic p99 means you have satisfied Google's ranking signal while leaving your slowest users in misery. Whether that tradeoff is acceptable depends on who those slow users are relative to your product's purpose.

Operationally, watch p75 as your primary target and p95/p99 as health indicators. If p75 improves but p99 stays flat or gets worse, you have optimized the median at the expense of the tail, a common failure mode of changes that add complexity that slow devices disproportionately bear.

Slicing by dimension.

A global p75 number is often the least useful slice of your data. Regressions and wins almost always live in a specific dimension: a particular route, a device class, a country, a connection type.

The dimensions that matter most in practice:

Route / page type: A blog post and a checkout flow are different pages with different bottlenecks. Global INP averages that blend them obscure both. Instrument and track CWV per route.

Device class: The divide between high end and low end devices is enormous. A user on a flagship phone has multiple cores, a GPU with dedicated memory, and fast flash storage. A user on a sub $150 Android phone from three years ago has a single core equivalent effective performance budget, shared memory, and much slower storage. JavaScript parse and compile times alone can differ by a factor of four or five. If your INP is failing on slow devices and passing on fast ones, optimizing your MacBook trace will not help.

Country and connection: Users in regions with higher latency or lower bandwidth see TTFB and LCP affected by network conditions you cannot reproduce in a local lab run without explicitly throttling. A passing global LCP p75 can coexist with a failing LCP p75 in a specific country where your CDN coverage is thinner.

First visit versus return visit: First visits pay the cold cache cost, no cached assets, no preconnects already open, no service worker pre cached content. Return visits may load almost entirely from cache. If you are optimizing primarily from first visit lab runs but a large fraction of your traffic is return visits, you are missing the picture.

Your analytics pipeline should tag each beacon with enough dimensions to slice on at least route, device class (derived from the User Agent string or the navigator.hardwareConcurrency value, which is a rough proxy), and country. With those three dimensions you can isolate almost any regression.

The central expert problem: clean lab, failing field.

Here is the scenario every experienced performance engineer encounters eventually. You load the page in DevTools with CPU 4x slowdown and Fast 3G. Lighthouse scores 82. LCP is 1.9 seconds. You ship the change, wait two days for field data to accumulate, and your INP p75 is 340ms, firmly in the "poor" range. Your lab said nothing was wrong. What happened?

This gap is not a mystery. It is the predictable result of what a lab run structurally cannot see.

Device diversity: A 4x CPU throttle in DevTools simulates a slower CPU, but the throttle is applied as a multiplier on your development machine's clock speed. A 4x throttle on an M2 MacBook produces something closer to a mid tier phone, not a bottom quartile Android. Your actual slow users are on devices that are slower still, and more importantly, they are running your JavaScript on a device where garbage collection pauses, memory pressure, and thermal throttling interact in ways a desktop CPU throttle cannot replicate.

Real interaction sequences: Your lab run tests one page load in isolation from a clean state. Real users navigate from other pages, have other tabs consuming memory, and interact with the page in sequences you did not predict. They click the autocomplete dropdown while a background data fetch is still completing. They resize the window while a carousel is mid animation. These interactions create main thread contention patterns that never appear in a synthetic test.

Warm cache return visits: A lab run is always a cold cache, fresh page load. Real return visits may have all assets cached, which changes which resources are blocking and where the bottleneck moves. An LCP that is slow on first load due to network can be fast on return load but then become slow again because the LCP element is now a dynamically rendered component that waits for hydration.

Third party variance: Your lab run hits the third party CDN from your office network at 10 AM. Real users hit it from all geographies, at all times of day, including when that CDN has elevated latency in a specific region, or when a third party ad auction adds 200ms to its bidding time. This variance is invisible in a lab run unless you specifically test for it.

Genuine network conditions: A network throttle preset simulates a specific bandwidth and latency, but real 4G is not a smooth bandwidth cap. It is bursty, variable, and sometimes briefly drops to zero. A packet loss rate of a few percent can cause TCP retransmits that add unpredictable latency to resource loads. These tail cases push users into slow experiences that no smooth throttle setting reproduces.

Understanding this gap is not a reason to distrust your lab tools. It is a reason to understand their correct role: the lab is a reproduction and diagnosis environment. It is not the evidence collector. Field data collects the evidence. The lab reproduces specific failures you have already identified in the field.

Controlled lab investigation: reproducing a field report.

Once your field data tells you that, for example, INP p75 on the product detail page on mid tier Android devices is 380ms, with the worst interactions being taps on the "Add to cart" button, with a median input delay of 180ms and a median processing time of 120ms, now you open DevTools with a specific hypothesis to test.

The protocol for a controlled reproduction:

CPU and network throttling: Open DevTools Performance panel. Set CPU throttling to 4x or 6x (experiment to match the severity of what your field data shows). Set network to a preset that matches the connection type your affected users are on, if they are on 4G, use the Slow 4G preset. You are not simulating average conditions; you are trying to reproduce the worst affected slice.

Record an interaction trace: Start a performance recording. Perform the exact interaction that your attribution data named, click the "Add to cart" button, as naturally as you would as a user. Stop recording. You now have a flame chart of everything that happened during that interaction.

Read the interaction track: In a modern DevTools Performance panel, interactions are shown as a dedicated track. Find the interaction event that corresponds to your button click. It will show the total duration and, if you look at the main thread below it, you can see the tasks that were running during the input delay, the event handler execution during processing time, and the rendering work during presentation delay.

Walk the flame chart for input delay: If input delay is large, there was a long task running on the main thread when the click arrived. Find that task in the flame chart, it will be a wide bar immediately before the event handler. Walk down its call stack by clicking into it. This is where you will find the function responsible: it might be your own JavaScript (a large render cycle, a filter over a big list), or it might be a third party script (an analytics event flush, an ad library polling).

Check layout shift regions for CLS: If CLS is your problem metric, record a trace and look for layout shift events in the Experience track. Each shift shows which elements moved and by how much. The attribution data from your field RUM will have already named the largestShiftTarget, use the DevTools Elements panel to find that node and understand why it moved. Was it a late loading image without a reserved size? A lazy loaded ad slot? An injected cookie banner?

Coverage tool for unused code: Open the Coverage tool (from the DevTools command palette). Record a page load and interaction sequence. The tool shows you what percentage of each JavaScript and CSS file was actually executed. Files with 70, 90% unused code are candidates for code splitting or removal. This is especially useful when your LCP elementRenderDelay is large, it often means the main thread was busy parsing and compiling JavaScript during what should have been paint time.

First party versus third party attribution.

One of the most practically important, and most commonly skipped, steps in a performance investigation is determining whether the problem is in code you own or code from a vendor. This determines everything: who fixes it, how fast it can be fixed, and whether the fix is "change this function" or "negotiate with a vendor or remove their tag."

Your INP attribution data will include longAnimationFrameEntries. Each entry has a list of scripts that contributed to the long frame. Scripts served from your own origin are first party. Scripts served from external domains (ad platforms, analytics vendors, A/B testing tools, customer data platforms, live chat widgets) are third party. If the dominant contributors are third party scripts, the fix is not in your codebase, it is in vendor configuration, tag management, or the decision to remove the tag.

To isolate first party cost from third party cost in a lab trace, DevTools supports URL blocking. In the Network panel, you can right click any request and block its URL pattern. Alternatively, Lighthouse has a blockedURLPatterns option you can use in a programmatic audit. The technique is: run a baseline trace, then run a second trace with all third party script patterns blocked, and compare the INP and LCP numbers. The difference is the cost attributable to third parties.

This is not an academic exercise. Teams frequently spend weeks optimizing their own JavaScript only to discover that a single third party script is responsible for 60% of their INP budget. The attribution data makes this visible; blocking is how you confirm it. Once confirmed, the conversation with the business becomes factual: "This vendor's script costs our users Xms of input delay. We need to either work with the vendor to improve it, load it with different timing, or evaluate whether the business value justifies the cost."

A particularly common first party failure mode in the INP attribution data is a large processing time concentrated in framework rendering. If you see 80ms of processing time every time a user interacts with a search box, and the flame chart shows React reconciling a large component tree on each keystroke, the fix is memoization, debouncing, or virtualization, all within your codebase. The attribution data's interactionTarget selector will name the input element; the processing time component will quantify what the handler cost; the flame chart will name the function.

The workflow (copy this).

Follow this sequence in full. Starting at step 4 without completing steps 1, 3 is the most common expert mistake.
Install the web vitals attribution build. Add to your project. Import from. Register callbacks for onLCP, onINP, and onCLS.
Instrument your beacon. Send attribution fields for each metric to your analytics endpoint using navigator.sendBeacon on the visibilitychange (hidden) event. Tag each beacon with route, a device class signal, and country (from server side GeoIP or a header). Keep the callback lean, no heavy computation.
Collect for a meaningful window. Wait at least 48, 72 hours before drawing conclusions. You need enough volume that p75 and p95 are stable (not jumping with each new session). For low traffic pages, you may need a week. Do not act on a p75 derived from twenty data points.
Find the worst real metric and its slice. Query your analytics by metric, percentile, and dimension. Identify the metric with the worst p75 relative to its threshold. Then slice: which route, which device class, which country? The intersection of metric + route + device class is your investigation target. Note the attribution fields for the worst sessions in that slice: which element (LCP), which interaction and its time breakdown (INP), which node (CLS).
Open DevTools with a hypothesis. You are not exploring. You know the interaction target, the metric component breakdown, and roughly what device class is affected. Set CPU throttle to match the affected device tier. Set network throttle to match the connection type. Navigate to the specific route.
Reproduce the field failure in a trace. Record a performance trace while performing the exact interaction named in your attribution data. Confirm you can reproduce a similar value to the field p75. If the lab cannot reproduce it at all, increase throttle severity or check whether the issue is conditional on state you are not replicating.
Walk the flame chart. Find the interaction event. Identify which phase (input delay, processing, presentation) dominates. Walk down the call stack of the responsible task. Note which scripts are contributing.
Run a third party isolation test. Block all third party URL patterns and repeat the trace. Compare the two numbers. Attribute the delta to third party cost.
Write your diagnosis. One written paragraph: the metric, the route, the device class, the responsible element or interaction, whether it is first or third party, the phase breakdown, the specific function or script responsible, and the proposed fix. This is the artifact.
Fix and verify in field. Ship the fix. Wait 48, 72 hours. Verify the p75 in the same slice moved in the right direction. Repeat.

Starting at step 4 without completing steps 1 3 is the most common expert mistake.

Produce the artifact.

The artifact is a diagnosis document and the instrumentation code that enabled it. Here is the template:

And the instrumentation code to produce the field data in the first place:

Pitfalls.

Pitfall 1: Trusting the lab over the field
The tell: you ship a Lighthouse score improvement and declare the page faster, without waiting for field data to confirm. The next sprint's field data shows no change or a regression.
Fix: Treat lab scores as hypotheses, not conclusions. The only evidence of user impact is field data moving in the right direction after the change ships. Build a habit of "ship, wait, verify in field" before claiming a win.

Pitfall 2: Optimizing the average
The tell: you look at mean INP across all sessions, see it improve, and call the work done. A week later a user complains the page is unresponsive on their phone.
Fix: Never optimize an average. Always work with p75 as your primary target and monitor p95/p99 as health indicators. Improvements that help the mean but worsen the tail are often regressions in disguise, they typically shift easy cases to "great" while ignoring the hard cases where users are suffering most.

Pitfall 3: Ignoring the tail
The tell: p75 passes the threshold. p95 is three times the "poor" boundary. You ship and move on.
Fix: Set a secondary alert on p95 or p99. While the primary SLO is p75 (it is what Google's algorithm uses), your p99 users are real people. If your p99 LCP is eight seconds, roughly one in a hundred visitors is staring at a blank page for eight seconds. That is not acceptable for most products even if the p75 passes.

Pitfall 4: Attributing without isolating third parties
The tell: you identify a large input delay in your INP attribution data, spend two weeks rewriting your event handler architecture, ship the change, and the field p75 barely moves. The problem was a third party script you never isolated.
Fix: Before any first party optimization work, run the third party isolation test (block all third party URLs in a lab trace, compare INP numbers). If the improvement with all third party scripts blocked is larger than the improvement you are planning to make first party, start with third party investigation.

Pitfall 5: Sampling so thin that the tail is invisible
The tell: you sample 1% of sessions to reduce data volume and storage costs. Your p99 is computed from a handful of data points and jumps wildly between days with no corresponding real change.
Fix: Statistically, the tail requires more samples than the median to be stable, the p99 of a 1% sample of 10,000 users is computed from about 10 data points, which is too few to trust. Use a higher sample rate (5, 10%) for CWV metrics, which are lightweight to collect and store. If storage cost is a real constraint, apply higher sampling to known poor slices (slow devices, specific routes) where you need the resolution most.

Pitfall 6: A beacon that harms the metric it measures
The tell: after instrumenting with web vitals, your field INP p75 worsens slightly. Your own metric collection is a contributing factor.
Fix: Never do synchronous heavy work in a web vitals callback. No JSON serialization of large objects, no array filtering, no DOM reads. Keep callbacks to a single lean sendBeacon call. Prepare the payload data asynchronously if you need enrichment. Test your instrumentation's own overhead by profiling a page with and without the instrumentation and comparing INP values.

Terms used.
Real User Monitoring (RUM): Instrumenting actual visitor sessions to collect performance metrics from their real browsers, devices, and network conditions, as opposed to synthetic lab measurements.
web vitals library: Google's open source JavaScript library that captures LCP, INP, and CLS in real user sessions using the same implementation Chrome uses internally; the attribution build adds diagnostic detail to each metric.
Attribution data: The diagnostic detail accompanying a field metric: for LCP, which element and the four time components; for INP, which interaction element and the three time components plus contributing scripts; for CLS, which node shifted and when.
Beacon (sendBeacon): A browser API for sending small data payloads (typically performance metrics) to an analytics endpoint asynchronously without blocking page unload or harming the back forward cache.
75th percentile (p75): The Core Web Vitals threshold: at least three out of four real visits must be in the "good" range for a metric to pass; this is the primary optimization target.
Percentile tail (p95/p99): The slow end of the distribution representing the worst real experiences; a passing p75 can coexist with a catastrophic tail hiding miserable real users.
Largest Contentful Paint (LCP): The loading vital, time until the largest image or text block in the viewport finishes rendering; the felt harm is staring at a blank page or spinner.
Interaction to Next Paint (INP): The responsiveness vital, latency from a discrete user interaction to the next visual update; composed of input delay, processing time, and presentation delay.
Cumulative Layout Shift (CLS): The stability vital, a score for unexpected movement of already painted content; the felt harm is content lurching so you mis tap.
Input delay: The INP component where the main thread was busy when the user acted, so the handler could not start promptly.
Processing time: The INP component measuring how long the event handler itself ran.
Presentation delay: The INP component measuring how long the render triggered by the interaction took to appear.
Flame chart: The DevTools Performance visualization of the call stack over time; used to find the long task and walk down to the responsible function.
Long task: Any task occupying the main thread for more than approximately 50 milliseconds, during which the browser cannot respond to user input.
CPU and network throttling: DevTools settings that simulate slower devices and connections so a lab trace reproduces what slower real users experience.
blockedURLPatterns: A DevTools and Lighthouse mechanism to block specific URL patterns during a run, used to isolate first party cost from third party scripts.
Coverage tool: The DevTools panel that quantifies unused CSS and JavaScript shipped to the page, surfacing waste to trim.
First party vs third party weight: The distinction between code you own and can optimize versus vendor scripts you can only negotiate or remove, governing both budget policy and investigation routing.
Lab data: Performance from one synthetic, controlled, repeatable load, ideal for reproducing and debugging but hypothetical.
Field data: Performance from real users in their real conditions, aggregated over time; the ground truth that ultimately matters.
Core Web Vitals (CWV): Google's three user centric metrics (LCP, INP, CLS), each mapping to a distinct moment a real user feels something go wrong.

Going deeper.

Read:
The web vitals library README and attribution documentation (the GitHub repo is the authoritative source for the current attribute shapes; they evolve with browser API changes).
The web.dev articles on "Debug performance in the field" and "Debug INP with Long Animation Frames", these walk through the same attribution patterns this lesson covers using concrete before/after examples.
The Chrome User Experience Report documentation to understand how Google aggregates your field data and what it considers a "origin level" versus "URL level" assessment.

Practice:
Instrument a real app (even a side project) with the attribution build. Connect it to any analytics sink that lets you query percentiles (even a simple database you query with SQL). Wait 72 hours. Query p75, p95, p99 by route. Find the single worst number and trace it to its attribution fields.
Run a controlled third party isolation experiment: profile a page with all third party scripts blocked versus unblocked. Write down the before/after numbers for LCP and INP. This exercise alone reveals more than most teams know about their vendor costs.
Practice reading flame charts under throttle until it feels natural. The cognitive overhead of flame chart reading is the main barrier for most developers; it drops sharply after five or ten real sessions of use.

Bridge to Rung 10, A Performance Culture That Holds the Line:
Measuring, attributing, and fixing one regression is satisfying. It is also temporary. In a team of five engineers shipping daily, one fixed regression will be followed by three new ones unless something structural prevents them from shipping. Rung 10 is about making what you learned in Rung 9 durable: turning your measured baselines into enforced budgets, putting those budgets in CI so regressions fail before they reach users, designing systems that are fast by construction so the default choice is the fast choice, and building the prioritization and review practices that keep performance work visible and funded across a full product cycle. The measurement skills you developed here are the evidence layer that Rung 10's culture layer sits on top of, without them, a performance culture has no feedback loop and no way to know whether its work is succeeding.


Part 14. A Performance Culture That Holds The Line.

L10, A Performance Culture That Holds the Line.
The mastery marker is that the line holds without you in the room: performance is not a project you finish; it is a system you build so the team cannot accidentally break it.

Tier: Master Lesson handle: A one page web performance program for a team covering the CI gating budgets and how thresholds were derived from a baseline, the first party/third party policy, the fix prioritization formula, two or three fast by construction guardrails, and how field measurement and CI gates close the loop quarterly.

Intuition.

Imagine a garden planted by someone who knew exactly what they were doing. The beds are clean, the spacing is right, the soil is composted, and in early spring the whole thing looks deliberate and healthy. Then the gardener goes on sabbatical. Six months later the beds are overgrown. Not because any single person sabotaged it. Because weeds do not require intent, they are the default state the garden reverts to the moment you stop actively defending against them.

A web application's performance is exactly this kind of garden. At the moment a performance focused engineer finishes their pass, the numbers look great. Then product ships a new marketing section, a third party A/B testing library gets added, two new routes get bundled together because nobody thought to split them, and the LCP image loses its when someone refactors the hero component. None of these decisions were malicious. Each one was local and reasonable. Collectively they erode the garden in six months.

The individual optimizations you learned in rungs one through nine, inlining critical CSS, right sizing images, yielding long tasks, choosing the right rendering architecture, are the plants. This lesson is about the fence, the irrigation, the soil test cadence, and the written policy that means any gardener can maintain the beds without the original expert present.

That is the distinction between a performance project and a performance culture. A project ends. A culture is a system that defends the garden on your behalf.

The four pieces of that system are:
Budgets that define what "healthy" means in measurable terms, derived from your actual baseline, not from round numbers.
CI gates that enforce those budgets automatically before any change reaches a user.
Fast by construction guardrails that make the right choice easier than the wrong one so developers do not have to remember.
A closed loop, field measurement feeds back into budgets on a regular cadence so the system adapts as the product grows.

Everything that follows is an elaboration of those four pieces.

What's actually happening.

Performance budgets defined.

A performance budget is an enforced upper limit on a measurable quantity. "Measurable" matters: a budget you cannot check automatically is a wish.

The quantities worth budgeting fall into two categories.

Proxy metrics are things a bundler or Lighthouse run can measure in CI without real users: JavaScript transfer size for the initial bundle, total image weight for a given route, total transfer size for the page, number of render blocking resources, Largest Contentful Paint score in a controlled lab environment, Total Blocking Time. These are cheap to compute and cheap to enforce.

Field metric thresholds are limits on the actual p75 LCP, INP, and CLS values from real users. These you enforce differently, you cannot fail a PR on field data because field data only exists after users have already loaded the page. What you can do is treat a field threshold as a trigger for investigation: if the field p75 LCP for the product landing page crosses a threshold, that creates a ticket, not a PR failure.

The key principle for both is that budgets must be grounded in your measured baseline. A round number like "500 KB JavaScript" is not a budget, it is a guess. A threshold derived from your actual baseline is a signal detector.

Here is how you derive a proxy budget threshold. Suppose your Lighthouse run for the product page, measured in CI over the last thirty runs, shows an LCP of 1.8 seconds with a standard deviation across runs of about 0.12 seconds. A threshold set at 1.8 + (2 no 0.12) = 2.04 seconds will catch a genuine regression (a change that adds a new render blocking resource) without alarming on natural measurement noise. A threshold set at 2.5 seconds will miss real regressions. A threshold set at 1.85 seconds will fire on noise and teach the team to ignore the gate.

The same logic applies to bundle size. If your current initial JavaScript bundle is 180 KB compressed, and your CI shows run to run variance of about ±3 KB from tool version differences, a budget of 190 KB catches a meaningful regression. A budget of 250 KB catches nothing real.

Enforcing in CI.

A CI gate is a check that runs on every pull request, measures a proxy metric against its budget, and fails the PR if the budget is exceeded. The word "fails" is doing real work here: a check that merely reports is not a gate. The team must not be able to merge a regressing PR without an explicit override and a recorded reason.

Two severity levels are useful during rollout.

Warn means the gate fires, posts a comment, and marks the check as a warning, but the PR can still be merged. Use warn for the first four to eight weeks after introducing a budget, while the team builds intuition for what the budgets mean and you discover false alarms from tool variance. Also use warn permanently for any budget you are not yet confident you set correctly.

Error means the gate blocks the merge. Use error only after warn has been stable for several weeks with no false alarms, and only when you are confident the threshold is derived from a real measured baseline.

A warn gate teaches the team what a budget means before an error gate is trusted to block anyone.

The tooling options are multiple and the landscape changes; what matters is the principle: a performance measurement tool runs in CI (Lighthouse CI, bundler analysis scripts, purpose built bundle size checkers), its output is compared against budget configuration, and the result gates the PR. The exact tool is an implementation decision, not a cultural one.

Owned weight versus third party weight.

This is the single most common CI gate failure mode, and it is worth spending real time on.

Suppose you gate your initial JavaScript bundle at 190 KB compressed. Your marketing team adds a new analytics tag that adds 40 KB. The gate fires. The developer whose PR contains a completely unrelated feature now has a failing check they cannot fix. They go to their manager. The manager creates an exception. The exception is never reverted. Within three months, every gate has an exception, and the team has been trained that the performance gate is something you route around rather than respond to.

The fix is to separate what you own from what you cannot directly change.

First party weight, your application code, your images, your fonts, should be gated with error severity. You own it. You can fix it.

Third party weight, marketing analytics, A/B testing libraries, chat widgets, tag manager payloads, should be tracked and warned on, but should not block a PR for a feature that did not add them. Instead: measure third party payload size on a cadence (weekly is reasonable), make it visible in a dashboard, and assign someone, typically engineering leadership or a platform team member, to review it. When third party weight crosses a threshold, that triggers a conversation with marketing or product about what the tag is buying and what it is costing, not an automated PR block.

The gate only blocks what the PR's author can actually fix; everything else becomes a tracked conversation instead of a merge failure.

This distinction also applies to field metrics. If your field p75 LCP is failing and the investigation shows the bottleneck is backend latency, a slow TTFB from a database query under load, that is not a frontend performance problem. Hand it to the backend team with the attribution data showing TTFB as the driver. Chasing a 3.2 second TTFB with frontend tricks is borrowing against future complexity to avoid a real fix.

Prioritization as a defensible formula.

When you have a backlog of twenty possible performance improvements, the worst allocation strategy is to work on whatever has generated the most complaints or whatever a senior engineer is most excited about. Both of those are proxies for visibility, not impact.

A defensible formula looks like this:

Score = User Facing Impact no Reach no Inverse Effort

Break each factor down.

User facing impact is how much the fix moves the field p75 for the primary metric on the affected route. A fix that cuts LCP by 800 milliseconds on the route with the worst p75 has higher impact than one that cuts it by 200 milliseconds on a route already passing. This is why rung nine, measurement, must come before this rung. You cannot score impact without field data.

Reach is the fraction of your real traffic that hits the affected route. Your checkout page is seen by far fewer users than your product landing page, so a fix of equal absolute impact on the landing page scores higher. Use your analytics data for this. Real numbers, not guesses.

Inverse of effort is not laziness, it is opportunity cost. A two day fix that moves p75 LCP by 400 milliseconds for fifty percent of traffic beats a two week fix that moves it by 600 milliseconds for five percent of traffic, because the two days spent on the former can then be spent on the next item. Effort is denominator, not numerator; you want high score, so low effort increases the score.

The purpose of making this formula explicit and written down is that it takes prioritization out of the domain of opinion and into the domain of evidence. When a product manager argues that a certain page should be prioritized because it is strategically important, the formula does not refuse the argument, it absorbs it. Strategic importance increases reach. Make the case with data.

Fast by construction: the deepest move.

Budgets and CI gates are reactive. They catch regressions after the fact and ask the developer to fix them. Fast by construction is proactive: it designs the system so that the wrong choice is harder to make than the right one.

Some concrete examples of what this looks like.

A constrained image component. If your design system exports an component (or your framework provides one) that requires explicit width and height props, validates that the src goes through an image optimization pipeline, automatically adds on offscreen images and on the declared LCP image, and renders a compile time error if the props are missing, then a developer cannot accidentally ship an unsized, unoptimized image. The correct behavior is the only behavior the component allows. CLS from missing dimensions and missing LCP priority both become structural impossibilities rather than review time catches.

Default route level code splitting. If your routing layer automatically creates a code split bundle boundary at every route definition, a developer who adds a new route cannot accidentally bundle it into the initial payload. They would have to actively opt out of splitting to create the regression. Dynamic import and the lazy/Suspense pattern in React, or the equivalent in your framework, become the default rather than something you remember to apply.

A font strategy in the design system. If the design system declares all font faces in one place, with the correct, optimized subsets, self hosted on your own CDN, preloaded in the document head, then adding a new typeface to the design system automatically gets the right treatment. The developer using the design system never has to think about font loading; the correct loading strategy is embedded in the system they use.

Lint rules against barrel imports. If your linter flags imports through barrel files (index modules that re export everything) and requires direct module imports instead, tree shaking works reliably and no one can accidentally defeat it by reaching for a convenient re export. The bundler can do its job because the module graph is transparent.

None of these are free to build. Each one requires intentional investment. But each one also pays out forever, they do not require maintenance review per PR, they do not require an engineer to remember, and they do not require the performance expert to be present. That is the value of building them.

Architectural levers and what each does to the felt critical path.

Once the team has mastered budgets, CI enforcement, and fast by construction guardrails, the next leverage is in the rendering architecture. Different architectures produce fundamentally different critical paths.

CSR (Client Side Rendering) has the longest felt critical path: the browser must receive and parse HTML, download and execute JavaScript, and then fetch and render content. The LCP element is typically not in the initial HTML, it arrives via a data fetch after the JS runs. TTFB is low (a tiny shell HTML), but meaningful content takes the longest of any architecture.

SSR (Server Side Rendering) shifts rendering to the server per request. The HTML that arrives contains real content, so the LCP element can be included in the initial document and painted before any JavaScript runs. TTFB is higher (the server does real work), but time to content is faster. The cost is hydration: after the HTML paints, the full JavaScript bundle must arrive and execute to wire up interactivity. Before hydration completes, the page looks interactive but is not, this is a major source of INP failures, because input events arrive before handlers are attached.

SSG (Static Site Generation) pre renders HTML at build time and serves it as static files via a CDN. For content that does not change per request, this gives the best TTFB (served from cache near the user) and the best LCP (real content in the document). Hydration cost is the same as SSR.

Streaming SSR changes the shape of the server response: instead of waiting for the entire page to be ready before sending any bytes, the server sends HTML in chunks. The browser can start parsing and painting early sections while later sections are still being computed on the server. This reduces Time to First Byte for the first visible content even when the total server processing time is long. It also allows selective hydration: sections that arrive first can become interactive before later sections have even been sent.

Server components go further: they render on the server and ship no client JavaScript at all. A component that does database queries, formats data, and renders it to HTML contributes zero bytes to the client bundle and requires no hydration. The components that do need interactivity are standard client components. The split reduces both bundle size (fewer kilobytes to download) and hydration cost (fewer components to wire up). The felt benefit is a smaller INP window.

Edge rendering moves the server side work to CDN edge nodes near the user. For dynamic SSR, this can cut the latency component of TTFB substantially, the server is now five milliseconds away instead of two hundred. The tradeoff is that edge runtimes are constrained: no access to arbitrary Node APIs, smaller memory limits, limited ecosystem support.

The principle across all of these is: choose the architecture that shortens the critical path for your actual content shape and your actual users, not the architecture with the best conference talk. SSG is not better than SSR in the abstract; it is better for content that does not change per user. Streaming SSR is not better than plain SSR in the abstract; it is better when some sections of the page are computationally expensive and others are cheap. The mastery is in knowing what each lever does and choosing deliberately.

Knowing the frontier: recognizing when the bottleneck is not yours.

The critical path runs from the user's intent through the network, through your backend, through the CDN, through the browser, to the paint. Frontend performance work controls the browser portion. It does not control the network or the backend.

If your field attribution data shows that p75 TTFB for the landing page is 1.8 seconds, and the global median connection RTT to your origin is under 50 milliseconds, the bottleneck is almost certainly your server, a slow database query, an uncached expensive computation, infrastructure under provisioning. Frontend optimizations that cut 200 KB from your JavaScript bundle will not meaningfully help a user who is waiting 1.8 seconds for the first byte. The correct response is to hand the attribution data to the backend team with a precise description of the signal and let them own the fix.

The same applies to users on genuinely degraded networks. A user on a mobile connection with high packet loss is experiencing a different problem from a user on a fast connection who is downloading too much JavaScript. The first user may benefit from aggressive aggressive resource budgets and CDN cache tuning; the second benefits from code splitting and bundle trimming. Field data segmented by connection type and device class will tell you which problem you actually have.

Knowing this frontier, knowing what you own and what you do not, is part of the mastery marker. An engineer who chases every field regression with frontend tools, even when the attribution points clearly at backend latency or network conditions outside their control, is wasting the team's time and crediting frontend work for problems it cannot solve.

Communicating in user outcomes.

Engineers working on performance are fluent in p75 LCP and INP percentiles. The people who decide whether to prioritize performance, product managers, executives, designers, are not. Reporting scores instead of outcomes is a common failure mode: "our Lighthouse score went from 67 to 84" communicates nothing meaningful to a non engineer.

Translate every metric into a user statement.

"Three of four visitors to the product page now see the main content in under two and a half seconds" is a user outcome. "Our p75 LCP is 2.4 seconds" is a metric. Both are accurate; only one motivates prioritization in a product planning meeting.

"On mobile, one in twenty visitors waits more than four seconds before they can interact with the page" is a user outcome about the tail. "Our p95 INP is 680 milliseconds" is a metric.

The formula is: translate the percentile into a fraction of real users, translate the metric into a felt experience, state it in time or in user actions. When you report this way, performance work stops being a technical concern that sits outside the product roadmap and starts being a product concern about real people having real experiences.

Closing the loop.

The budget system is not a one time setup. It is a quarterly (or more frequent) cycle.

The loop runs like this.

Measure the field. Pull the current field p75 LCP, INP, and CLS for your top routes from your RUM system. Segment by device class and connection type. Identify the worst real experience, the route with the most traffic and the worst p75 or the most painful tail.

Find the mechanism. Use the attribution data from your RUM instrumentation to understand what is driving the worst metric. Correlate with recent deploys. Run lab profiling focused on the conditions the field data points toward. Identify the specific mechanism: a large unoptimized image, a long task from a marketing script, a missing font preload.

Fix the mechanism and the system. Fix the immediate regression. Then ask: what guardrail would have prevented this? If the answer is "a lint rule against importing this barrel file" or "the image component should enforce optimization," build the guardrail too. Fix the symptom and prevent the recurrence.

Ship behind a budget. The fix goes out with a CI gate that will catch the same class of regression in the future. The budget threshold is set from the post fix baseline, not the pre regression baseline.

Confirm the field actually moved. After the fix has been in production long enough to collect meaningful field data, typically two to four weeks for a high traffic route, check the field p75 again. If it moved in the predicted direction, the loop succeeded. If it did not move, the mechanism you identified was wrong, or there is a confounding factor you missed.

Re budget based on the new baseline. If the field p75 for a route improved significantly, tighten the CI budget to match the new baseline. A budget that was correct six months ago may be too loose today if the product has improved. A budget that never tightens is a budget that never advances.

Each pass through the loop both fixes the current regression and tightens the budget that guards against the next one.

This quarterly cadence is what separates a performance culture from a performance project. The loop is the cultural practice. It does not require a new initiative; it requires scheduled time and clear ownership.

The workflow (copy this).

Follow this sequence when establishing or refreshing the performance program for a team.

Step 1, Measure the baseline.
Run your lab measurement tool against all primary routes with CPU and network throttling that approximates your real p25 device class. Record the LCP, TBT, and initial bundle size for each route. Collect at least ten runs per route to characterize measurement variance. Simultaneously, instrument field measurement if not already present (web vitals library with attribution build, sending to a RUM endpoint). Pull the current field p75 LCP, INP, and CLS for your top five routes by traffic.

Step 2, Set budgets from the baseline.
For each proxy metric (initial JS size, image weight, LCP in lab), set the budget at. Write these numbers into a budget configuration file checked into the repository. Do not use round numbers. Document how each threshold was derived. Set all budgets to warn severity initially.

Step 3, Wire CI gates.
Configure your CI pipeline to run the measurement tool on every PR, compare results against the budget file, and post a detailed comment with a breakdown of any exceeded budget. At this stage, gates warn only, do not block merges yet.

Step 4, Stabilize the gates.
Run the warn gates for four to eight weeks. Track every alarm. Categorize each one: genuine regression, false alarm from tool variance, or third party noise. Adjust thresholds for false alarms. Separate third party weight from first party weight in the budget configuration. Move first party gates from warn to error once they have been stable for two weeks with no false alarms.

Step 5, Define the policy.
Write a one page document (your artifact) that states: which CI gates exist and what their thresholds are and how they were derived; the first party/third party policy and how third party weight is reviewed; the prioritization formula and who uses it; two or three fast by construction guardrails either built or planned; and the quarterly loop schedule with named owners.

Step 6, Build the guardrails.
Pick the one or two fast by construction guardrails with the highest expected ROI, usually the image component and the route splitting default. Build them. Get them into the design system and routing layer. Add lint rules where applicable.

Step 7, Run the first loop review.
Schedule the first quarterly loop review. Pull the current field data. Find the worst real experience. Identify the mechanism. Prioritize the fix using the formula. Assign it. Set a follow up date to confirm the field moved.

Produce the artifact.

Below is a template for the one page web performance program. Fill in the bracketed sections with your actual measured values and team decisions. The program should live in your repository alongside the budget configuration file.

Pitfalls.

Pitfall 1: Round number budgets
The tell: the budget configuration file says "500 KB" or "3 seconds" with no comment explaining the origin.
Fix: replace every round number with a derived threshold. Document the baseline date and conditions. A budget with a paper trail is one the team can defend and adjust; a round number is one they will ignore.

Pitfall 2: Gating on third party weight
The tell: the CI gate fires on a PR that adds a completely new product feature, unrelated to any third party change, because a marketing tag added two weeks ago pushed the total payload over budget.
Fix: split the budget into first party and third party buckets. Gate first party with error severity. Track third party on a cadence and make it visible, but do not let it block feature work. The gate's credibility depends on it only firing on things the author of the PR can fix.

Pitfall 3: Prioritizing by complaint volume
The tell: the performance backlog is dominated by tickets created after someone important complained, with no data on how many users are actually affected.
Fix: score every item using the impact no reach no inverse effort formula. A complaint from a high visibility customer about a low traffic route scores lower than a silent regression on the landing page that most users never notice consciously but which is losing conversions. The formula makes the argument for you.

Pitfall 4: Budgets with no named owner
The tell: the CI gate fires red, a comment is posted, and the PR author adds a justification like "known issue" and merges. This happens repeatedly and nothing is escalated.
Fix: assign explicit ownership. The CI gate comment should tag a named person or team who is responsible for acting on it. Budget exceptions require an explicit approval from the owner, recorded in the PR, with a follow up ticket to address the underlying cause. Ownerless systems atrophy.

Pitfall 5: Choosing an architecture for fashion
The tell: the team migrates to streaming SSR or server components because it is the current recommended approach from the framework authors, without a specific hypothesis about which field metric it will improve and by how much.
Fix: before any architectural change, state the hypothesis explicitly: "We believe streaming SSR will improve our p75 LCP on the product page because the above the fold content is currently blocked waiting for full server rendering, and the LCP element is in that blocked section." Measure before and after. If the field does not confirm the hypothesis, question the model, not the data.

Pitfall 6: Reporting scores instead of outcomes
The tell: the team's performance update in the quarterly business review says "Lighthouse performance score improved from 71 to 88." No one in the room outside the performance team understands what changed or why it matters.
Fix: translate every metric into user language before it leaves the engineering team. Practice the formula: percentile becomes fraction of users, metric becomes felt experience, result becomes business signal. "The fraction of product page visitors who experience a slow load dropped by half" motivates investment. "Lighthouse score improved" does not.

Pitfall 7: A loop that measures but never re budgets
The tell: the field metrics improve quarter over quarter, but the CI budgets are the same ones set eighteen months ago from a much slower baseline. The gates no longer catch anything real because they were set for a worse product.
Fix: at every quarterly loop review, tighten the budgets to match the current baseline. A budget that advances with the product keeps the gate sensitive. A static budget becomes meaningless as the product improves past it.

Terms used.
Performance budget: an enforced upper limit on a measurable proxy metric (bundle size, image weight, lab LCP) grounded in a measured baseline, used to fail a PR before a regression reaches production.
CI gate: a continuous integration check that compares a performance measurement against a budget and fails the PR if exceeded; requires both a measurement tool and a budget configuration to be meaningful.
Warn severity: a CI gate outcome that posts a visible alert but permits the merge; appropriate during onboarding or for thresholds not yet fully trusted.
Error severity: a CI gate outcome that blocks the merge; appropriate for well calibrated first party budgets after warn has proven stable.
First party vs third party weight: the distinction between code and assets you own and can optimize versus vendor scripts you cannot directly change; governs whether a budget gate blocks merges or only warns.
Fast by construction: a system design in which the correct performance behavior (sized images, split routes, correct font loading) is enforced structurally so it does not depend on developer memory.
Impact no reach no inverse effort: the prioritization formula that scores performance fixes by how much they move the p75 for the most real users relative to the engineering cost, making allocation decisions defensible.
Quarterly loop: the recurring cycle of measuring field data, finding the worst real experience, fixing the mechanism, confirming the field moved, and re budgeting based on the new baseline.
LCP (Largest Contentful Paint): the loading vital; time until the largest image or text block in the viewport finishes rendering.
INP (Interaction to Next Paint): the responsiveness vital; latency from a discrete user interaction to the next visual update.
CLS (Cumulative Layout Shift): the stability vital; a score for unexpected movement of already painted content.
p75 (75th percentile): the field threshold at which Core Web Vitals are judged; at least three of four real visits must meet the good threshold.
Percentile tail (p95/p99): the slow end of the field distribution representing the worst real experiences; a passing p75 can hide a miserable tail.
TTFB (Time to First Byte): the gap between requesting the document and the first byte of response; a slow TTFB is often a backend or network problem, not a frontend one.
RUM (Real User Monitoring): instrumenting actual visitors to collect field performance data from their real sessions and devices.
Attribution data: the diagnostic detail that accompanies a field metric, identifying which element was the LCP, which interaction was the worst INP, and how its time split.
web vitals library: the JavaScript library for capturing LCP, INP, and CLS from real users, with an attribution build that pinpoints causes.
SSR (Server Side Rendering): generating HTML on the server per request so content is present before JavaScript runs.
SSG (Static Site Generation): pre rendering HTML at build time and serving as static files via CDN.
CSR (Client Side Rendering): rendering the page in the browser from JavaScript; longest felt critical path.
Streaming SSR: sending server rendered HTML in chunks so the browser can start painting before the full page is ready.
Server components: components that render only on the server and ship no client JavaScript, reducing bundle size and hydration cost.
Edge rendering: running rendering at CDN edge locations near users to reduce document response latency.
Hydration: attaching JavaScript event listeners to server rendered HTML; the gap before completion is a major INP source.
CDN (Content Delivery Network): geographically distributed servers that cache and serve assets close to users.
Total Blocking Time (TBT): a lab only metric summing main thread blockage beyond 50 ms between FCP and interactivity; used as a lab proxy for INP.
Long task: any task occupying the main thread for more than about 50 milliseconds.
Code splitting: breaking one bundle into chunks loaded on demand so the initial load ships only what the first view needs.
Tree shaking: dead code elimination that removes exports nobody imports.
Barrel file: an index module that re exports many modules; importing through it can defeat tree shaking.
Bundle analyzer / treemap: a visualization where rectangle area equals module weight, turning a large bundle into a ranked list of culprits.

Going deeper.

This is the final rung, the capstone. The bridges here do not point to a rung twelve; they point inward and outward.

Inward, synthesis. Every rung in this ladder was preparing for this one. Rung one taught you which harms are real; rung ten teaches you how to make sure those harms stay fixed. Rung nine taught you how to read field data; rung ten teaches you how to close the loop between what you measure and what you build. Revisit lessons two through eight not as isolated techniques but as the inventory of mechanisms you now select from with the prioritization formula. The image sizing from rung four is a candidate guardrail. The long task yielding from rung seven is a candidate fix. The architectural levers from rung eight are architectural choices that belong in the program document.

Outward, read:
The original Core Web Vitals articles from Google's web.dev documentation describe the philosophy of user centric metrics and the rationale for the 75th percentile threshold, understanding the reasoning behind the measurement standard helps you explain it to stakeholders.
Performance budget tooling documentation (Lighthouse CI, bundlesize, your chosen tool) covers the actual configuration syntax that turns the budget thresholds you derive into working CI gates.
Web Almanac reports on the HTTP Archive give annual real world data on how the web performs at scale, useful for calibrating whether your numbers are typical or exceptional and for understanding the distribution of device classes in the wild.

Outward, practice:
Take an existing team's performance setup (or a public open source project) and write out the one page program as if you were the performance lead. Where do you find the baseline? What is the first party/third party split? What would the first three guardrails be? What does the quarterly loop look like?
Attend or watch recordings of performance focused engineering talks with a specific focus on how teams communicate results to non engineers. Notice how the best communicators translate numbers into user stories.

The mastery marker. You have reached the summit of this ladder when you can walk away from the codebase for a quarter and return to find the numbers holding, not because you left detailed instructions, but because the system you built makes regressions hard to introduce, catches the ones that get through, and has a team that knows how to close the loop. The line holds without you in the room.


Part 15. Debug.

Web Performance: Debugging at Staff Level.
The staff level playbook for frontend performance regressions, how this layer fails, the first fifteen minutes triage sequence, how to bisect the search space, the classic nightmare bugs, the false trails that eat days, and when to stop root causing and stabilize.

Performance debugging is different from correctness debugging in a way that trips people up: the page works. Nothing throws. There's no stack trace pointing at the culprit. The bug is a distribution of milliseconds spread across real users you can't see, and the "reproduction" on your fast laptop with a warm cache often refuses to reproduce at all. So the discipline here is not "read the error", it's "measure the field, form a hypothesis about a mechanism, reproduce it under controlled conditions, and confirm the fix moved the real number." This playbook assumes the concepts ladder vocabulary and the tools instrument panel; it's about the judgment that sequences them.

How this layer fails.

The characteristic failure modes of the frontend critical path, each felt as a different harm:
A late LCP. The main content took too long to appear. Almost always a loading order failure: slow TTFB upstream, a render blocking resource in front of the content, the LCP image discovered late or lazy loaded, or a request chain serializing what should parallelize.
A blocked interaction (bad INP). The user acted and the page froze. A main thread failure: a long task holding the single thread when input arrived, a heavy event handler, an expensive re render cascade, or a costly presentation after the handler.
A layout shift (bad CLS). Content jumped. A reservation failure: an image or ad or embed with no reserved space, a late loading font that swaps and reflows, or content injected above what the user was already reading.
Hydration dead time. Server rendered HTML the user can see but not use, because the JavaScript to attach listeners hasn't finished. Taps do nothing during the window; it dominates INP and blocking time on SSR apps.
Death by a thousand cuts. No single villain, the bundle crept up 40 KB a sprint, another third party tag landed, an unmemoized subtree started re rendering on every keystroke. The regression is real and gradual and has no single commit to revert.
The tail only failure. p75 is green, p95 is on fire. A slow device / cold cache / slow network segment suffers while the aggregate looks healthy, so nobody notices until that segment complains.

The triage sequence.

The first fifteen minutes, in order, and why the order:
Confirm it in the field, and name it precisely. Before anything, make the real user data say which route, which vital, which percentile, which segment. Reason: half of all "the site got slow" reports are either not real (someone's laptop) or not where they think. You cannot reproduce what you haven't localized, and reproducing the wrong thing burns the whole session. Read the attribution, which element was the LCP, which interaction was the worst INP and how its time split, which node shifted.
Establish "since when" and "compared to what." Line the regression up against the deploy timeline and your baseline trace. Reason: a regression with a start date is a regression with a suspect set of changes; a regression that's always been there is a different (harder) investigation. This is the cheapest bisection you'll do.
Decide the layer from the harm. LCP becomes go to the network waterfall (loading order). INP becomes go to a throttled Performance trace of that exact interaction (main thread). CLS becomes go to the layout shift regions / attribution (reservation). Reason: the three vitals have disjoint mechanisms and disjoint tools; picking the tool from the harm keeps you from profiling the main thread for a problem that's actually TTFB.
Reproduce under the right constraints. Throttle CPU and network to match the failing segment, cold cache if the field said cold cache, the device class that's suffering. Reason: the default reason a bug "won't reproduce" is that your environment is nothing like the user's, the throttle is the reproduction.

Only after these four do you go looking for the responsible line of code. Skipping to step 4 or step 5 without 1, 3 is the signature junior mistake: fast, confident, and aimed at the wrong thing.

Localizing the fault.

Every bisection here is about cutting the search space roughly in half with one decisive cut:
Frontend vs. upstream: Read TTFB. If the first byte is slow, the frontend can't fix it, it's backend or CDN or network, and you hand it off. This one cut saves entire misdirected investigations. (See backend performance.)
First party vs. third party: Reproduce with the suspect origin blocked. If the regression vanishes with the analytics/ads/font/chat origin removed, you've halved the world and you know which team owns the fix. This is often the single most valuable cut because third parties are where "our code looks clean but the field is bad" usually resolves.
Loading vs. runtime: Does the harm happen before content appears (loading, waterfall) or after, on interaction (runtime, trace)? These are separate machines; deciding which one you're in stops you reading a flame chart for a network problem.
Time bisect the deploys: With a "since when," bisect the release history, check out builds across the suspected window and measure each until the metric jumps. The commit range that flips the number contains your cause. This works even for gradual creep if you bisect widely enough to see the aggregate move.
Component bisect the render: For a re render or hydration cost, cut the tree, disable or stub half the subtree, measure, recurse into the half that still hurts. The unstable identity culprit or the heavy island localizes fast this way.

The hard bugs.

The classics that eat days, and how a staff engineer corners each:
Clean in the lab, failing in the field. The most demoralizing one, and it is not a contradiction to resolve by re recording. The lab structurally cannot see device diversity, real interaction sequences, warm cache return visits, third party variance, or genuine network conditions. Corner it by making the lab more like the field: throttle to the failing segment's device and network, cold cache, script the real interaction sequence instead of one synthetic action, and load the real third parties. If it still won't reproduce, the cause is something only the field has, usually a third party's variance or a device specific path, and you trust the field attribution over the clean trace.
The lazy loaded LCP. Someone applied site wide "for performance" and caught the hero image, delaying the exact element LCP measures. Signature: LCP regressed right after a "perf" change and the waterfall shows the LCP resource starting late at low priority. Corner it by checking the LCP element's own loading attributes first on any LCP regression, the fix (eager load + + preload) is trivial once you look there.
Layout thrash under interaction. A handler reads a layout property, writes a style, reads again in a loop, forcing synchronous layout every iteration, invisible in code review, brutal in a trace. Signature: an interaction trace full of forced reflow (purple recalc) markers interleaved with script. Corner it by finding the read after write in the flame chart and batching all reads, then all writes.
The over preload regression. Priority is zero sum; someone preloaded a dozen resources "to be safe" and demoted the one that mattered. Signature: LCP got worse after preloads were added, and the waterfall shows the real LCP resource losing the bandwidth race to preloaded also rans. Corner it by auditing what's preloaded against what first paint actually needs, and removing the speculative ones, a preload is a scalpel, not a safety net.
The intermittent freeze (a heisenbug of scheduling). An interaction is fine most of the time and occasionally janks hard, because it only collides with a periodic background task (an analytics flush, a polling re render, a timer) some of the time. Signature: INP p50 is great, p95 is terrible, and single traces are inconsistent. Corner it by recording several traces of the same interaction until you catch the bad one, then look for the other work on the thread during the freeze, the culprit is usually not the handler but what it landed next to.
The gradual bundle creep. No commit to revert; the initial JS grew 40 KB a sprint until TBT/INP crossed a threshold. Corner it with the bundle analyzer's ranked treemap (the fat boxes and the duplicate version boxes) rather than a bisect, because the cause is cumulative, and prevent the recurrence with a CI budget, since a gradual bug needs a standing gate, not a one time fix.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
A bad Lighthouse score. It's one synthetic load and a weighted composite; a low score sends people optimizing things real users don't feel, and a perfect score lulls teams whose field p75 is failing. Trust the field over the lab number, always.
A big number in the bundle analyzer. Shipped bytes are not executed cost or used bytes. A large module that tree shakes to nothing at runtime looks scary and isn't; a small module running an expensive main thread init looks safe and is the real INP killer. Confirm cost in a trace before chopping.
"The API is slow." A slow feeling page whose TTFB is actually fine, the delay is render blocking resources or a request chain in front of the content, not the server. Read TTFB before blaming the backend, or you'll route a frontend bug to the wrong team.
Memoization as a reflex. "Re renders are the problem, sprinkle memo everywhere." Memoization has its own cost and can make things slower when applied blindly; the real fix is often stabilizing one identity or moving state down, found by profiling, not by blanket wrapping components.
Averages. A healthy average INP hides a bimodal reality where a device segment suffers. Reasoning from the mean instead of the distribution points you at "everything's fine" while p95 burns.
The most recent deploy. Convenient, often wrong, gradual creep and third party variance have no deploy to blame. Let the "since when" from field data pick the suspect window, not recency bias.

When to stop debugging.

Root causing is a luxury of a stable system. When the field regression is actively hurting users, LCP or INP degraded for a real segment, a checkout or search flow measurably worse, a staff engineer stabilizes first and root causes second, and is not sheepish about it.
Mitigate or roll back when the bleeding is ongoing and the cause is unclear. If there's a "since when" and a suspect deploy, roll it back, a fast field recovery beats an elegant diagnosis while users suffer. If the culprit is a third party, disable or gate the tag. If it's a specific route, feature flag the offending path off. The goal is to get the field number back under the line, then investigate at leisure.
Preserve the evidence while you stabilize. Before you revert, capture what you'll need to root cause later: save the field data for the bad window (with attribution), grab a throttled trace and a waterfall of the failing state, note the exact build and the segment. Reverting without capturing turns a reproducible regression into a mystery you can't reopen. The discipline is: snapshot, then stabilize.
Know when it isn't yours to fix. If TTFB is the problem, or the cause is genuinely a third party you can only negotiate with, the staff move is to prove it with evidence (a blocked origin reproduction, a TTFB reading) and hand it to the team that owns it, not to keep grinding at the frontend. Chasing a backend or network bottleneck in the client is effort that can't succeed.
Then close the loop, permanently. Once stabilized and root caused, the fix isn't done until the field confirms it moved and a budget or a fast by construction guardrail exists so the same regression can't silently return. A gradual bug beaten by hand comes back; a gradual bug behind a CI gate stays dead.

See also.
Tools, the instrument panel
Concepts ladder, the mechanisms beneath the numbers
Browser rendering pipeline, the style becomes layout becomes paint becomes composite machine underneath the vitals
Backend performance, where a slow TTFB actually gets fixed
Profiling & benchmarking, the general discipline of measuring before changing


Part 16. Tools.

Web Performance: Tools.
The staff engineer's instrument panel for the frontend critical path, what each instrument answers, how to read it past the tutorial, the one power move, and the blind spot it will never show you.

A junior reaches for a tool to get a number. A staff engineer reaches for a tool to answer a specific question they already have, "why did p75 INP regress on the search route?", and knows before opening it what a clean result and a damning result each look like. The tools below are not interchangeable. Field RUM tells you what real users suffered; a lab trace tells you why, in a controlled world that can lie about the field. Confusing the two is the single most common way people waste a week. Everything here maps back to the concepts ladder: the tools are how you produce the handles.

The toolbox at a glance.

Core tools, deeply.

Field RUM, the web vitals library with attribution.

What it is. A small script running in real users' browsers that captures LCP, INP, and CLS as they actually happen, and beacons them to an analytics pipeline. The version that matters carries attribution: not just "INP was 480 ms" but "the worst INP was on the filter dropdown's change handler, and the time split was mostly processing, not input delay."

How a staff engineer actually uses it. Not as a dashboard to glance at, but as the source of truth that starts every investigation and closes it. You never accept "the page feels slow", you make the field data name the route, the metric, the percentile, and the offending element before anyone touches code. And you read it as a distribution: p75 is the pass/fail bar, but you deliberately watch p95 and p99, because a green p75 routinely hides a miserable tail of real people on mid tier phones and cold caches. The loop is measure becomes find the worst real experience becomes reproduce becomes fix becomes confirm the field moved. A fix that doesn't move the field didn't happen.

Power move. Segment the field data, by device class, by route, by connection, by cold vs warm cache. The aggregate number is almost always a lie of averages; the story lives in the segment where it's bad. "Overall INP is fine, but Android + cold cache on /search is 900 ms" is an actionable sentence that the aggregate buried.

Blind spot. It tells you that and where, never why at the call stack level. Attribution points at an element or interaction; it cannot show you the function that ran too long or the layout that thrashed. It also can't see what didn't happen, the users who bounced before the beacon fired are silently absent, which makes your tail look better than reality.

DevTools Performance panel, the flame chart and interaction track.

What it is. A recorder that captures everything the main thread did during a window, script execution, style, layout, paint, composite, and renders it as a flame chart you read top down, plus an interaction track that isolates a single tap or keypress and its resulting work.

How a staff engineer actually uses it. With throttling on first, CPU slowdown and network throttling, because an unthrottled trace on a fast laptop hides exactly the long tasks that hurt real users. You record the specific interaction the field flagged, find the long task (the block over 50 ms that blocked input), and walk its call tree down to the responsible function, all the while distinguishing three different costs that look similar: raw script execution, a forced synchronous layout (the purple recalc that a read after write triggered), and paint. Knowing which of the three you're looking at is what decides the fix, you yield differently for script than you refactor for layout thrash.

Power move. Use the interaction track to decompose one INP event into input delay / processing / presentation. That three way split tells you the fix category before you read a single function name: input delay means the thread was already busy (yield the other work), processing means your handler is too heavy (chunk or offload it), presentation means the resulting render is expensive (fewer nodes, cheaper CSS).

Blind spot. It shows one load, on your machine, right now. It cannot see device diversity, real interaction sequences, third party variance across sessions, or the warm cache return visit. A trace that's clean here while the field burns is not a contradiction to resolve by re recording, it's the signal that the cause is something the lab structurally cannot reproduce.

The network waterfall.

What it is. One horizontal bar per request, offset by start time and length, stacked in load order, the DevTools Network panel or the richer WebPageTest version with a connection view.

How a staff engineer actually uses it. To find the shape of the load, not to read individual rows. Two shapes are the whole game at the loading layer: a long flat gap before anything downloads (slow TTFB, the problem is upstream of the frontend, hand it to backend/CDN), and a staircase where each request only starts after a previous one finished (a request chain that serialized what should have been parallel). You look for the LCP resource and ask why it started when it did, discovered late in CSS? stuck behind a render blocking script? demoted by an over eager preload of something else?

Power move. Read the priority column, not just the timing. The browser assigns each request a priority, and the fastest wins are often reprioritization, not deletion, an LCP image sitting at Low because it was discovered in CSS is a + preload fix, no bytes removed. The waterfall shows you the misprioritization the file size view can't.

Blind spot. It shows when things loaded, not what they cost the main thread after loading. A script can arrive early and still wreck INP by executing for 300 ms; the waterfall shows the download bar finishing and says nothing about the damage that follows. Pair it with the Performance panel or you'll optimize arrival and miss execution.

Lighthouse.

What it is. An automated audit that runs a single throttled load and produces category scores plus opportunities. Available in DevTools, as a CLI, and inside PageSpeed Insights (which pairs it with field data).

How a staff engineer actually uses it. As a triage opinion and a checklist, never as the verdict. Its value is direction, "your biggest opportunity is render blocking resources" points you at the right lesson, and its opportunities are hypotheses to confirm in the waterfall or a trace, not facts to act on blindly. When it's inside PageSpeed Insights, the real move is to read the field section (CrUX) first and treat the Lighthouse lab section as the debugging companion to it.

Power move. Run it in CI against a stable staging build to catch regressions as a gate, but budget on the metrics and byte weights, not the composite score, the 0 100 number is a weighted blend that hides which vital moved, and a passing score can mask a specific vital falling off a cliff.

Blind spot. It's one synthetic load in a clean environment. It cannot represent your real users' devices, real interaction sequences, or the p75 of the field, a page can score 100 and still fail real users, and score poorly while real users are fine on warm caches. Treat its number as a lab hypothesis, always.

Bundle analyzer.

What it is. A treemap of your production JavaScript bundles, each module sized by its byte contribution, so weight becomes visible as area.

How a staff engineer actually uses it. To turn "the app is big" into a ranked list of named culprits: a heavyweight date or utility library, a monolithic dependency where a lighter one exists, an entire icon set imported for three icons, the same dependency duplicated at two versions because two packages pinned different ranges. You read it before any splitting work, because you cannot optimize a bundle you haven't looked at, and the biggest wins are usually a single fat dependency, not a thousand small ones.

Power move. Hunt for duplication specifically, the same library present twice at different versions is pure waste that a size number never reveals but the treemap shows as two boxes with the same name. Deduping via the package manager often beats any amount of splitting.

Blind spot. It shows shipped bytes, not executed cost or used bytes. A large module that tree shakes to nothing at runtime looks scary and isn't; a small module that runs an expensive init on the main thread looks safe and isn't. And it can't tell you what fraction of a module the current view actually uses, pair it with the coverage tool for that.

Choosing under pressure.
"A vital regressed in production." Field RUM first, always, confirm it's real, find the route/metric/percentile/segment, read the attribution. Only then open a lab tool to reproduce. Reaching for Lighthouse or a local trace before the field has named the target is how you spend a day fixing something users never felt.
"LCP or first paint is slow." Network waterfall first, this is a loading order problem, and the shape (TTFB gap vs request chain staircase vs a demoted LCP resource) tells you whether it's even a frontend problem. Then a trace only if the paint is late for a main thread reason, not a network one.
"An interaction feels janky / INP is bad." DevTools Performance panel with throttling, recording that exact interaction, using the interaction track to split input delay / processing / presentation. The waterfall is irrelevant here; the resource already loaded. The cost is execution, and only a trace shows it.
"The bundle / initial JS is too heavy." Bundle analyzer to rank culprits, coverage tool to find dead weight on the view, then split by route. Don't start splitting from intuition, start from the treemap so effort flows to the fat boxes.

Setup that pays rent.

The incident is not the time to add logging. Everything that makes a fast diagnosis possible has to be in place before the regression lands.
Ship field RUM with attribution from day one. An app without real user vitals is an app debugging performance blind. Capturing LCP/INP/CLS with attribution is the difference between "search feels slow" and "the filter change handler's processing time regressed on Android." Add it before you think you need it, because you'll want the before baseline the day something breaks.
Wire a performance gate into CI. A Lighthouse or bundle size check against a stable staging build, budgeting on the specific metrics and byte weights (not the composite score), so a regression fails the pull request before a user feels it. Derive the thresholds from your measured baseline, not round numbers, or the team learns to ignore a gate that was never grounded.
Keep a known good baseline trace and waterfall. Save a reference profile of a healthy load and a healthy interaction. Debugging is comparison; without a baseline you're guessing whether 180 ms is normal or a regression.
Instrument your own critical work with marks. Wrap the operations you care about, the expensive computation, the hydration boundary, the data fetch to render window, in performance marks/measures via the Performance API, so a production trace attributes time to your named spans instead of anonymous stack frames.
Make third party weight isolable. Know how to reproduce the load with a given origin blocked, and keep third party tags behind a mechanism you can flip. When the regression is a marketing tag, being able to prove it with request blocking is what turns a shouting match into a hand off.

For the mechanisms these tools measure, climb the concepts ladder; for hunting the causes once a tool points the way, see the debugging playbook.


Part 17. Dictionary.

Web Performance, Core Web Vitals & the Frontend Critical Path, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.
aspect ratio: A CSS property (or equivalent width/height HTML attributes) that reserves an element's display space before it loads. Setting it on images prevents the layout shift that occurs when a late arriving image suddenly pushes surrounding content around, protecting your CLS score.
async: A attribute that tells the browser to download the script in parallel with HTML parsing and execute it the moment it arrives, regardless of document order. Because execution can interrupt parsing at an unpredictable moment, it is suited to independent third party tags that do not depend on the DOM being complete.
Attribution data: The diagnostic detail the web vitals attribution build attaches to each metric: which element was the LCP target, which interaction produced the worst INP and how that time split across input delay, processing, and presentation delay, and which node caused the largest layout shift. Attribution data turns a passing or failing number into an actionable pointer.
Barrel file: An index module (index.js) that re exports many sibling modules in one place for convenience. Importing a single named export through a barrel can force the bundler to pull in the entire re exported set, defeating tree shaking and bloating the bundle.
Beacon (sendBeacon): A browser API that sends collected performance data to an analytics endpoint in the background without blocking page unload. Because the browser manages queuing and delivery, using sendBeacon avoids harming the very page you are measuring.
blockedURLPatterns: A DevTools and Lighthouse mechanism for blocking specific URL patterns during a profiling run. Blocking third party scripts in isolation lets you measure their cost and separate first party from third party contributions to a metric.
Browser priority model: The heuristics by which the browser internally ranks resource fetches given finite bandwidth: HTML and CSS are fetched at the highest priority, blocking phase fonts and images in the initial viewport are elevated, async scripts and offscreen images are deprioritized. Understanding this model is the prerequisite for using fetchpriority and resource hints effectively.
Bundle: The combined JavaScript output produced by a bundler. The entry or initial bundle ships on the first page load; additional lazy chunks load on demand. A large initial bundle is the most common cause of slow Time to Interactive and high TBT.
Bundle analyzer / treemap: A visualization where the area of each rectangle is proportional to the size of a module or package. A treemap turns an opaque large bundle into a ranked list of specific culprits, making the right optimization target obvious at a glance.
CDN (Content Delivery Network): A geographically distributed network of servers that cache and serve assets from a location close to the user. A CDN reduces the physical distance a request must travel, cutting latency on static assets and, when paired with edge rendering, on the HTML document itself.
CI gate: A continuous integration check that fails a pull request when a performance budget is exceeded. A CI gate catches regressions before they ship to users, shifting the cost of poor performance from a post deploy incident to a pre merge code review.
Client Side Rendering (CSR): A rendering model where the server sends a near empty HTML shell and the browser constructs the full page by downloading and executing JavaScript. CSR delays meaningful content until the bundle arrives and runs, making a fast LCP harder to achieve without careful optimization.
Code splitting: Dividing one large bundle into smaller chunks that load on demand, typically via dynamic import. The initial load ships only what the first view needs; other chunks fetch when the user navigates to the relevant route or triggers the relevant feature.
CommonJS: The require / module.exports module system used in Node.js. Its dynamic, runtime evaluated nature makes static analysis harder, which can prevent bundlers from safely tree shaking unused exports, a key reason ES modules are preferred for packages that want good tree shaking.
Compositor only animation: Animating CSS transform and opacity so the browser can handle the motion entirely on the compositor thread, off the main thread. Compositor only animations stay smooth at sixty frames per second even when the main thread is busy with JavaScript.
contain: A CSS property that declares a subtree's isolation boundary for layout, paint, or style. When an internal element changes, the browser limits recalculation to within the containment boundary rather than invalidating the whole page.
content visibility: A CSS property that instructs the browser to skip rendering work (layout and paint) for off screen subtrees entirely. Paired with to supply a placeholder size, it can dramatically reduce initial render time on long pages. It should not be applied to elements that are always visible.
Core Web Vitals (CWV): Google's deliberately small, stable set of three user centric performance metrics, LCP, INP, and CLS, each measuring a distinct moment a real user feels something go wrong during a page visit. CWV scores are used in Google Search ranking and are the industry standard for measuring perceived quality.
CPU and network throttling: DevTools settings that simulate a slower CPU and a constrained network connection during a profiling session. Throttling brings a lab trace closer to what users on mid range devices and mobile networks actually experience, bridging the gap between clean developer hardware and real world conditions.
Critical CSS: The minimal subset of styles required to render the content visible in the initial viewport. Inlining critical CSS in a block in the eliminates the render blocking round trip for that stylesheet, letting the browser paint immediately without waiting for an external file.
Critical rendering path: The ordered sequence of steps, fetch HTML, parse DOM, fetch and parse CSS, build render tree, layout, paint, that the browser must complete before it can show anything to the user. Shortening this path is the central goal of load performance optimization.
CSSOM (CSS Object Model): The parallel tree the browser constructs by parsing all loaded stylesheets. The CSSOM is combined with the DOM to produce the render tree. Because the browser will not render until both trees are ready, CSS is render blocking by nature.
Cumulative Layout Shift (CLS): The stability Core Web Vital. It accumulates a score for all unexpected movements of already painted content throughout the page's lifetime; each shift contributes a product of its impact fraction and distance fraction. The felt harm is content lurching, a button you were about to tap moves, and you tap the wrong thing.
defer: A attribute that downloads the script in parallel with HTML parsing but delays execution until parsing is complete and in document source order. Deferred scripts do not block parsing; defer is the default choice for application scripts that need a ready DOM.
Deferred cost: The observation that code moved into a lazy chunk is not deleted, it is merely loaded later. A user who navigates to that route still downloads and executes it. Optimizing for a small initial bundle and optimizing for a small total payload are related but different goals.
dns prefetch: A lightweight resource hint that resolves DNS for a third party origin before the browser actually needs to connect there. It is cheaper than preconnect and appropriate when you want to hint at many origins without spending connection resources on all of them.
DOM (Document Object Model): The tree of nodes the browser builds by parsing HTML. The DOM is constructed incrementally as HTML streams in, which is why placing scripts at the end of the body or deferring them matters, they can otherwise block the parser mid tree.
Dynamic import: The JavaScript syntax for loading a module on demand at runtime rather than at initial bundle evaluation. Dynamic import returns a Promise and is the primary mechanism for route level and component level code splitting.
Edge rendering: Running the rendering or server logic at CDN edge locations geographically close to users rather than in a central data center. Edge rendering reduces TTFB on the document response, which accelerates everything that depends on it.
Fast by construction: A system design philosophy where the framework or component library enforces good performance by default, image components that require explicit dimensions, code splitting wired up at the router level, font strategies baked into the build, so performance does not depend on every engineer remembering to apply best practices manually.
fetchpriority: An HTML attribute (accepting high, low, or auto) that nudges a resource's position in the browser's internal priority ranking. Setting on the LCP image tells the browser to fetch it sooner than it would by default heuristic.
Field data: Performance measurements collected from real users visiting the site in their actual conditions, varying devices, networks, and locations, aggregated over a time window. Field data is the ground truth because it reflects what people actually experienced, not a controlled simulation.
First Contentful Paint (FCP): The moment when the first piece of content, any text, image, or non white canvas, appears in the viewport. FCP is an early loading milestone and a prerequisite for LCP, but it is not itself a Core Web Vital; a page can achieve early FCP while still showing a spinner where the main content belongs.
First party vs third party weight: The distinction between JavaScript and assets you own and can optimize versus vendor scripts (analytics, chat widgets, A/B testing tools) you can negotiate with or remove but cannot rewrite. Budget policy differs: first party weight is directly actionable; third party weight requires a cost, value negotiation.
Flame chart: The DevTools Performance panel's visualization of the JavaScript call stack over time, where each horizontal bar is a function call and nesting represents the call hierarchy. A flame chart lets you find which long task is blocking input and walk down the stack to the specific function responsible.
Flash of Invisible Text (FOIT): A font loading failure mode where the browser hides text entirely while the web font downloads, leaving blank space in place of words. FOIT is the default behavior for many browsers when is not set; trades it for FOUT.
Flash of Unstyled Text (FOUT): A font loading behavior where the browser renders text in a fallback system font immediately, then swaps to the web font when it arrives, causing a visible reflow or shift. FOUT is generally preferable to FOIT but can cause CLS if the fallback and web font differ significantly in metrics.
font display: A CSS descriptor that controls the trade off between invisible text and swap shift behavior during font loading. Key values: block (short invisibility period), swap (show fallback immediately, swap when ready), fallback (short block, limited swap window), optional (use fallback if font is not cached).
Font subsetting: Reducing a font file to only the Unicode glyphs actually used on the site. A full Latin font might be cut to a few hundred glyphs instead of thousands, reducing the file to a fraction of its original size and eliminating the transfer cost of characters that never appear.
Forced reflow (forced synchronous layout): The performance penalty incurred when JavaScript reads a layout property (such as offsetHeight or getBoundingClientRect) immediately after writing a style, forcing the browser to flush pending style changes and recompute layout synchronously mid script before the read can return a valid answer.
hydration: The process of attaching JavaScript event listeners and framework state to server rendered HTML to make it interactive on the client. The gap between the HTML painting (fast LCP) and hydration completing (interactive) is a major source of poor INP and high TBT; large JS bundles prolong this gap.
INP (Interaction to Next Paint): The responsiveness Core Web Vital. It measures the latency from a discrete user interaction, tap, click, or keypress, to the next frame the browser renders in response, across all interactions during the page's life, reported at the 75th percentile. The felt harm is a frozen, unresponsive interface.
Input delay: The first component of INP, the time between when the user interacted and when the event handler could begin, caused by the main thread being occupied with another task. Reducing long tasks on the main thread shrinks input delay.
Interaction to Next Paint (INP): See INP above.
Islands architecture: A rendering approach where most of the page is static HTML that ships no client side JavaScript, and individual interactive regions (islands) are independently hydrated. Islands limit hydration cost to exactly the components that need interactivity.
isInputPending: A browser API method that returns true if user input is queued and waiting. An older pattern for cooperative yielding: a long task checks isInputPending in a loop and yields when it returns true. Availability is limited; scheduler.yield is generally preferred where supported.
Lab data: Performance measurements taken from a single, controlled, synthetic page load using a fixed device profile and network condition, the way Lighthouse runs. Lab data is reproducible and debuggable but hypothetical: it represents one specific simulated user, not the distribution of real ones.
Largest Contentful Paint (LCP): The loading Core Web Vital. It measures the time from navigation start until the largest image or text block visible in the initial viewport finishes rendering. The felt harm is staring at a blank page or a spinner while waiting for the main content to appear. The good threshold is under 2.5 seconds at p75.
Layer explosion: The failure mode where excessive use of or other compositing triggers creates so many promoted GPU layers that the browser exhausts GPU memory and performance degrades rather than improves.
Layout (reflow): The pipeline stage at which the browser calculates the size and position of every element's box based on the render tree. Layout is triggered by geometry affecting property changes and by forced synchronous layout reads from JavaScript.
Layout thrashing: The performance anti pattern of interleaving DOM style writes with geometry reads in a loop, causing the browser to flush layout and recompute it on every iteration. Fixed by batching all reads first, then all writes.
LCP (Largest Contentful Paint): See Largest Contentful Paint above.
loading=lazy: An HTML attribute that defers fetching an image until it approaches the viewport during scroll, preventing offscreen images from competing with above the fold content for bandwidth. It must not be applied to the LCP image, which needs to load as early as possible.
Long task: Any task that occupies the browser's main thread for more than approximately fifty milliseconds. While a long task runs, the browser cannot process user input, producing the frozen feeling that INP measures. The fifty millisecond threshold comes from the roughly one hundred millisecond response budget humans perceive as instant.
Main thread: The single execution thread in the browser responsible for parsing HTML, running JavaScript, calculating styles, performing layout, painting, and handling user input events. Its single threaded nature means JavaScript execution and input handling compete directly; a busy main thread is the root cause of poor INP.
Memoization: Caching the result of a function or the output of a component so it is not recomputed when its inputs have not changed. In UI frameworks, memoization (via React.memo, useMemo, useCallback, or equivalents) skips re renders, but the comparison itself has a cost that can backfire if applied indiscriminately to cheap operations.
modulepreload: A resource hint that fetches an ES module and its full static import graph early, allowing the browser to parse and compile the modules before they are needed. Useful for lazy routes that would otherwise incur multiple sequential round trips as the import graph resolves.
Network waterfall: A chart with one horizontal bar per request, offset by start time and colored by phase (DNS, connect, TLS, waiting, download). The waterfall reveals slow TTFB, request chains where each resource waits for a predecessor, and the overall shape of a page load at a glance.
Over preloading: The failure mode of applying to too many resources. Because bandwidth and browser priority slots are finite and zero sum, over preloading can starve the one resource that actually mattered and produce a net regression rather than an improvement.
Partial hydration: A hydration strategy where only the interactive portions of a page are hydrated with JavaScript and the static surrounding markup remains plain HTML. Partial hydration reduces the total cost of making a server rendered page interactive.
Paint: The pipeline stage where the browser rasterizes styled elements into pixels on layers. Paint is triggered by visual only property changes such as color, background, or. It does not require a layout recalculation when geometry is unchanged.
Parser blocking script: A synchronous tag without async or defer that halts HTML parsing while the script downloads and executes. The browser stops building the DOM because a script might call document.write or otherwise mutate the in progress parse tree.
Performance budget: A team enforced limit on a measurable performance attribute, bundle size, total image weight, LCP time, grounded in a measured baseline that corresponds to a good user experience. Budgets give engineers a concrete, automatable pass/fail criterion.
Percentile tail (p95/p99): The slow end of the field distribution, the five or one percent of visits with the worst measured performance. A passing p75 score can still conceal a miserable experience for users on old devices or congested networks; watching the tail catches those users.
Preload scanner: A browser optimization that speculatively scans ahead in the HTML byte stream to discover and begin fetching resources (images, scripts, stylesheets) before the main parser reaches them. Resources injected dynamically by inline scripts after page load are invisible to the preload scanner.
preconnect: A resource hint that warms the DNS lookup, TCP handshake, and TLS negotiation for a third party origin before the browser makes the real request. This hides the connection setup cost, which on a cold HTTPS origin can be several hundred milliseconds.
prefetch: A low priority resource hint that fetches a resource likely needed on the next navigation and stores it in cache. Prefetch makes the subsequent page feel instant because the asset is already local when the user arrives.
preload: A high priority resource hint that fetches a resource earlier than the parser would discover it. Requires a correct as attribute and matching CORS mode; a mismatch causes a double fetch rather than a benefit. Correct use cases include late discovered LCP images and web fonts.
Presentation delay: The third component of INP, the time after the event handler finishes until the browser commits the resulting visual update, encompassing style recalculation, layout, paint, and composite for the new frame.
Processing time: The second component of INP, the time spent inside the event handler itself executing JavaScript, from when the handler starts to when it returns and yields back to the rendering pipeline.
Progressive hydration: A hydration strategy where components are hydrated in priority order over time rather than all at once on load. High priority interactive elements hydrate first; lower priority regions hydrate lazily, spreading the main thread cost over the page's lifetime.
Real User Monitoring (RUM): The practice of instrumenting actual visitor sessions to collect performance metrics from their real devices and network conditions. RUM is the source of field data; it is the only way to observe the actual distribution of experiences your users have.
Reconciliation: A UI framework's process of diffing the previous and new render output to determine the minimal set of DOM mutations required. Unstable or missing list keys force the reconciler to tear down and rebuild nodes unnecessarily, increasing DOM work and INP.
Re render: A UI framework's re execution of a component's render function to produce updated output. Excessive re renders, caused by unstable props, context changes, or missing memoization, are a common runtime cost that inflates processing time and INP.
Render tree: The combined output of merging the DOM and CSSOM, containing only nodes that will actually appear on screen (display:none nodes are excluded). The render tree is the input to the layout stage.
Render blocking resource: A resource, primarily CSS stylesheets that apply to the current media, that the browser will not paint without. The browser fetches and fully processes render blocking resources before displaying any content, so their download time directly adds to first paint latency.
Rendering pipeline: The browser's ordered sequence of stages: recalculate style, layout, paint, composite. Which CSS property you animate or change determines how far back in the pipeline the browser must restart; compositor only properties (transform, opacity) skip layout and paint entirely.
Request chain: A serial fetch dependency where each request starts only after a previous one completes, for example, a stylesheet that s another stylesheet, or a script that fetches a config JSON that fetches the real data. Each link in the chain adds a full round trip to load time.
RUM: See Real User Monitoring above.
scheduler.postTask / scheduler.yield: Browser scheduling APIs for assigning priority to tasks (postTask) and for explicitly yielding the main thread mid task (scheduler.yield), allowing queued input events to be processed between work slices. Availability varies across browsers and versions; check current compatibility before relying on them.
Selective hydration: A hydration strategy that defers a component's hydration until the user actually interacts with it, ensuring that the cost of making a component interactive is paid only if the user needs it.
Self hosting (fonts): Serving web fonts from your own origin instead of a third party font service. Self hosting eliminates the extra DNS lookup, TCP connection, and TLS handshake to an external host, and removes a dependency on that host's availability and performance.
Server components: A component model where certain components execute only on the server and contribute no JavaScript to the client bundle. Server components reduce both bundle size and hydration cost because the browser receives rendered HTML from those components, not executable code.
Server Side Rendering (SSR): Generating the page's HTML on the server for each request and sending it to the browser so users see content immediately, before client side JavaScript runs. SSR improves LCP but introduces hydration cost that must be managed to avoid poor INP.
sideEffects: A package.json field that declares which modules in a package execute code at import time (side effects). When a module is marked free of side effects, the bundler can safely drop it during tree shaking if none of its exports are used.
Speculative loading: Fetching resources ahead of need based on predicted user intent, link hover, pointer proximity, a route predictor, or viewport intersection. Speculative loading makes navigations feel instant by the time the user commits to them.
srcset / sizes: HTML attributes on that declare multiple candidate image files at different widths and specify how wide the image will appear at each viewport breakpoint. The browser uses this information to select and download the most appropriately sized variant for each device.
Stable key: A unique, consistent identifier given to each item in a rendered list so the reconciler can track it across renders. Stable keys prevent the reconciler from destroying and recreating DOM nodes that merely moved position, keeping reconciliation efficient.
Static Site Generation (SSG): Pre rendering pages to HTML files at build time and serving them as static assets. SSG delivers the fastest possible first paint because no per request server computation is needed, but it requires content that does not change per user or per request.
Streaming SSR: Sending server rendered HTML to the browser in progressive chunks rather than waiting for the complete document before sending anything. The browser can begin parsing, displaying, and hydrating the first chunks while the server is still generating later ones.
Time to First Byte (TTFB): The elapsed time between the browser sending the document request and receiving the first byte of the response. A slow TTFB delays every subsequent step of the page load because nothing can start until the HTML begins arriving; causes include server processing time, network latency, and CDN cache misses.
Total Blocking Time (TBT): A lab only metric that sums the portions of long tasks exceeding fifty milliseconds between FCP and Time to Interactive. TBT is used as a reproducible lab proxy for INP because INP requires real user interaction; they correlate but are not identical.
Tree shaking: Dead code elimination in a bundler: when a module's exported function or value is never imported, the bundler omits it from the output. Tree shaking requires statically analyzable import/export relationships (ES modules) and accurate sideEffects declarations; dynamic requires and barrel files can defeat it.
75th percentile (p75): The threshold at which Core Web Vitals are officially judged: a site passes when at least seventy five percent of real user visits measure as good. Optimizing to the p75 forces you to treat performance as a distribution rather than a best case number.
Web Worker: A JavaScript thread that runs in a background context separate from the main thread, with no access to the DOM. Web Workers are used to offload pure computation, parsing, encoding, heavy calculations, so that work does not block input handling on the main thread.
web vitals library: Google's JavaScript library for capturing LCP, INP, and CLS from real users in the browser. An attribution build provides diagnostic detail about each measurement. The library is the standard starting point for RUM collection of Core Web Vitals.
WebP / AVIF: Modern image formats that compress photographic content to smaller file sizes than JPEG and PNG at comparable visual quality. AVIF generally achieves the highest compression; WebP has broader legacy support. Both are preferred over JPEG/PNG for new image assets where browser support allows.
will change: A CSS hint that tells the browser to promote an element to its own compositor layer in advance of an expected transformation. Correct, targeted use prevents paint triggering on other elements during animation; overuse causes layer explosion and consumes GPU memory.
Yielding: The practice of breaking a long JavaScript task into smaller slices and intentionally returning control to the browser's event loop between them. Yielding gives the browser windows to process queued input events, reducing input delay and improving INP.
