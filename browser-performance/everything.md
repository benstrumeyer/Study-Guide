Browser Performance. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/high-level-lesson.md)
5. [Lighthouse Cwv](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L01-lighthouse-cwv.md)
6. [Cls Reproducer](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L02-cls-reproducer.md)
7. [Crp Jank Demo](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L03-crp-jank-demo.md)
8. [Long Task Scheduler](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L04-long-task-scheduler.md)
9. [Loading Strategy](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L05-loading-strategy.md)
10. [Flame Chart Profiler](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L06-flame-chart-profiler.md)
11. [Layer Explosion](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L07-layer-explosion.md)
12. [Rum Inp Memory Leak](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L08-rum-inp-memory-leak.md)
13. [Perf Budget Regression](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L09-perf-budget-regression.md)
14. [Edge Streaming Cwv](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/lessons/L10-edge-streaming-cwv.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-performance/dictionary.md)


Part 1. Index.

Browser Performance.

The ladder.
Lighthouse & Core Web Vitals, LCP, CLS and INP as the three user facing numbers, and Lighthouse as the weighted lab audit that measures them and points at the four canonical fixes.
Core Web Vitals & CLS, The CWV thresholds plus the shift score math (impact fraction x distance fraction, session windows), why undimensioned images relayout, and preload vs prefetch vs preconnect.
Critical rendering path & jank, The six stages from bytes to pixels, CSS as render blocking, the 16ms frame budget, and why animating top costs layout+paint while transform/opacity stay on the compositor.
Long task scheduler, Run to completion main thread tasks, the 50ms long task line and its INP penalty, and time slicing with scheduler.postTask, scheduler.yield and setTimeout.
Loading strategy, Moving LCP with the preload scanner, font display and subsetting, and hero image format, srcset/sizes, fetchpriority and the lazy hero antipattern.
Flame chart profiler, Reading a flame chart (time on x, call stack on y, width = self+children) to find the hot frame, and spotting forced synchronous layout from read after write loops.
Layer explosion demo, Compositor layer promotion as a trade: what triggers it, the VRAM cost per texture, how careless will change multiplies into jank, and enforcing a layer budget in CI.
RUM, INP percentiles & memory leaks, Field vs lab data, why INP is reported at p75, collecting with PerformanceObserver and sendBeacon, and diagnosing detached DOM SPA leaks via heap snapshot retaining paths and WeakRef.
Performance budgets & regression CI, Committing budgets for LCP, INP, CLS, TBT and bundle size, diffing head against baseline on every PR, and designing fail/warn thresholds that survive measurement noise.
Edge streaming CWV simulator, How CSR, full SSR, streaming SSR and islands each land on TTFB/FCP/LCP/INP/CLS across network profiles, and when architecture rather than asset tuning is the only remaining fix.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

Browser Performance, Rubric.

Rate yourself by what you can actually do in front of a real page, a real profile, and a real number, not by whether you have heard of Core Web Vitals or once added. Browser performance is a measurement discipline before it is an optimisation discipline: almost every wasted afternoon in this field comes from someone optimising the thing that was never the bottleneck. Each level below maps to one lesson in this guide, in order, and states the moves you can make on demand plus the honest signal that you are still stuck between that level and the next.

Be honest with the stuck signals. They are the most useful column here.

Related: concepts.md walks the same ten rungs as a route, with the reasoning for the order. tools.md is the instrument list, debug.md the diagnostic playbook, and high level lesson.md the long form narrative.


Part 3. Concepts.

Browser Performance, Concepts.

The route up. Ten rungs, each one lesson, each with a Cluster (the idea it owns) and a Handle (the small thing you build or measure that forces the thinking). The order is not arbitrary: this guide teaches you to measure before it teaches you to optimise, teaches you the pipeline before the tricks that skip stages of it, and teaches you lab numbers before field numbers, because every later rung is a way of moving a number an earlier rung taught you to read.

The throughline: a page feels fast when the largest thing paints early, nothing moves under the user's finger, and the main thread is free to answer input. Everything on this ladder is one of those three, from three different distances.

The shape of the climb.

Rung 1, Beginner Lighthouse & Core Web Vitals.

Lesson: L01 lighthouse cwv.md

Cluster: three numbers that stand in for a feeling

Performance work starts here because you cannot optimise a feeling. LCP asks did the page look ready, CLS asks did it hold still, INP asks did it answer me. Lighthouse is the instrument that turns those into a measurement: it simulates a mid tier mobile device on a throttled network, runs the page, and reports the three vitals plus FCP and Speed Index, blended into a single 0, 100 score.

The critical framing at this rung is that the score is a blend, not the goal. Its weighting, LCP 25%, TBT 30%, CLS 25%, FCP 10%, Speed Index 10%, exists so a single number can rank pages, but you fix the metric that is failing, not the number. The four canonical repairs already appear here in miniature: lazy load what is below the fold so the hero gets the bandwidth, ship the hero at display size in a modern format, reserve space for anything injected late, and break the long click handler into chunks. Every later rung is one of those four, done properly.

Handle: Run Lighthouse against a page you own, write down the three vitals and which one is worst, then make exactly one change aimed at that one metric and re run. Record the delta on all three, including the ones you did not target.

Rung 2, Beginner Core Web Vitals & CLS.

Lesson: L02 cls reproducer.md

Cluster: from "the page jumps" to a number you can compute

Rung 1 gave you the vitals as labels. This rung makes one of them mechanical, and CLS is the right choice because it is the most computable and the most fixable. A shift score is, how much of the viewport the moving elements occupied, times how far the furthest one travelled, and the page's CLS is the sum of the worst session window, not the whole page's total. That detail is why one late banner can dominate a score that otherwise looks clean.

The cause is always the same shape. HTML streams top to bottom; the browser hits an with no dimensions, reserves zero height, and then must relayout when the response finally reveals the size. So the fix is always the same shape too: tell the browser the height before the bytes arrive, with, explicit width/height, or the padding top wrapper.

Resource hints sit here because they are the other half of "tell the browser earlier": preload for this page with a known URL, prefetch for the next page with a known URL, preconnect for this page when you know the origin but not the path. Over use of preload causes contention, the hint is a priority statement, and everything cannot be first.

Handle: Build the broken/fixed pair yourself. Two identical panels, one image with reserved space and one without, revealed on a timer. Compute the broken panel's shift score by hand from the pixel movement and check it against what DevTools reports.

Rung 3, Novice Critical rendering path & jank.

Lesson: L03 crp jank demo.md

Cluster: the six stages between bytes and pixels

You now know what to measure. This rung is why the numbers move: everything the browser shows passes through parse HTML becomes DOM, parse CSS becomes CSSOM, style into the render tree, layout, paint, composite. Two facts from this pipeline drive most of the remaining guide.

First, CSS is render blocking, the browser will not build the render tree until the CSSOM is complete, so a slow stylesheet delays the very first frame. Second, at 60 fps there are roughly 16 ms per frame, and where your change lands in the pipeline decides whether you fit. Animating top invalidates layout and drags paint and composite along behind it, every frame. Animating transform or opacity on a promoted element touches only the composite stage, which runs on the GPU thread in parallel with the main thread. That is the whole reason "only transform and opacity are free."

The honest caveat, which the lesson makes you feel with a live FPS counter: transform does not guarantee 60 fps. The compositor does not wait for your JavaScript, but your JavaScript can still starve rAF, so frames stop being scheduled at all.

Handle: Animate the same element two ways, el.style.top per rAF tick, then, with an FPS meter built from. Turn on paint flashing and watch one repaint the whole box every frame while the other flashes nothing.

Rung 4, Novice Long task scheduler.

Lesson: L04 long task scheduler.md

Cluster: one thread, run to completion

Rung 3 explained frames. This rung explains why frames stop entirely. The main thread runs your JavaScript, layout, paint, and input handling, and it processes tasks run to completion: it picks one, finishes it, then looks around. Paint and input only happen between tasks. A task holding the thread past 50 ms is a long task, and if a click lands during one, that whole duration is charged to INP as input delay.

The fix does not reduce the work, it changes where the task boundaries are. Chunk the loop and yield between chunks: when you want explicit priority so rendering and input jump ahead of your continuation, when inherited priority is what you want, as the fallback that always exists but has no priority concept and a minimum clamp. Yielding costs a little wall clock time per boundary; an 800 ms freeze traded for twenty 40 ms chunks is nearly always the right trade.

The chunk size is the part people get wrong. It is a measurement, not a constant: size it so a chunk fits inside the frame budget, and verify with inside the loop rather than assuming.

Handle: Run the same heavy loop twice with a rAF heartbeat counter on screen. Blocking run: the counter freezes dead. Yielded run: it keeps ticking and a progress bar advances. Log wall clock time and max per chunk block time for both, and confirm no chunk exceeds 50 ms.

Rung 5, Intermediate Loading strategy.

Lesson: L05 loading strategy.md

Cluster: sorting the truck, what arrives first, and how big is it

With the pipeline and the thread understood, you can finally aim at LCP properly. Two resources dominate almost every LCP: the body font and the hero image. Both are levers of ordering and size, and this rung is about pulling them deliberately.

Ordering: the preload scanner is a lookahead parser that queues resources while the main parser is blocked, but it only sees what is in the static HTML, which is why a URL buried inside JavaScript is discovered late. moves a font fetch to HTML parse time instead of waiting for CSS to download and parse. on the LCP image lifts it out of the browser's default low to medium queue for images.

Size: decides what the user sees while the font is in flight, block hides text (FOIT) and delays FCP, swap shows a system fallback immediately, fallback and optional trade the swap away. Subsetting to the code points the page actually uses routinely takes a font from six figures of bytes to a small fraction of that. For images, AVIF beats WebP beats JPEG at equal quality, and srcset + sizes stops a narrow viewport from downloading a desktop width file.

And the two antipatterns worth memorising as a pair: on an above the fold hero defers the fetch until after layout, which is the opposite of what you want; and lazy images without dimensions hand the CLS problem from Rung 2 straight back to you.

Handle: Take one real page. Change one loading knob at a time, format, then fetchpriority, then font preload, then subset, and after each, confirm in the Network waterfall that the fetch actually started earlier or transferred less. Record LCP after each step so you know which knob paid.

Rung 6, Intermediate Flame chart profiler.

Lesson: L06 flame chart profiler.md

Cluster: stop guessing which function is slow

Rungs 1, 5 are things you can do from a checklist. Rung 6 is where you stop needing one. The Performance panel samples the call stack thousands of times a second and renders it as a flame chart: x is time, y is the call stack, and a bar's width is its own time plus everything it called. The bar you want is the one that is wide and low, everything above it is just waiting.

The specific pathology this rung exists to teach is forced synchronous layout. Write a style, then read a geometry property (offsetWidth, getBoundingClientRect) in the same loop iteration, and the browser must recalculate layout synchronously before it can answer you. Do that 800 times and you get 800 layouts. The damning detail: those Recalculate Style and Layout bars appear inside your call but exist nowhere in your source, so the pattern is invisible in code review and obvious in a profile. This is precisely why profiling comes before the remaining optimisation rungs.

The fix is structural, not clever: batch all reads, then all writes. One geometry read up front, then arbitrarily many writes. Where call sites are scattered across a large codebase, a read/write queuing pattern enforces it; where you cannot hoist the read, rAF lets you defer writes to the top of the next frame.

Handle: Write the slow version, style write then geometry read, 800 iterations, profile it, and find the browser inserted Layout bars. Rewrite it with the read hoisted, profile again, and record the ratio. Then flip to Bottom Up and confirm it ranks the same frame you picked visually.

Rung 7, Advanced Layer explosion.

Lesson: L07 layer explosion.md

Cluster: the optimisation that becomes the problem

Rung 3 told you compositing is cheap. This rung tells you what it costs. Promoting an element gives it its own GPU texture, so transform and opacity changes skip layout and paint entirely, genuinely powerful, and the reason a promoted element animates smoothly under main thread load. But each layer is a texture living in VRAM, roughly four bytes per pixel, so a full viewport element is measured in megabytes.

Promotion is triggered by more than: animated transform/opacity, and sticky, filter, and the legacy hack all do it. Properties that need layout or paint, top, left, width, height, cannot be promoted away; they stay on the main thread by definition.

The failure mode is organisational as much as technical. One added to a shared card component multiplies across every instance on a listing page. VRAM runs out, the browser evicts and re uploads textures mid scroll, and you have manufactured exactly the jank the hint was meant to prevent. That is why this rung ends with a budget: count layers and estimated memory in a headless script, and fail CI when the ceiling is breached, the same instinct that Rung 9 generalises to every metric.

Handle: Take a page with several animatable elements. Promote one, check the Layers panel and note the count and memory. Promote all of them, note it again, then turn on layer borders and scroll. Write a script that counts layers and fails against a declared ceiling.

Rung 8, Advanced RUM, INP percentiles & memory leaks.

Lesson: L08 rum inp memory leak.md

Cluster: what real users on real devices actually got

Everything so far was measured on your machine. This rung is the correction. Lab data (Lighthouse, WebPageTest) is repeatable, scriptable, and perfect for catching regressions, and it is not what happened to anyone. Field data (CrUX, your own RUM) is non reproducible and segmentable and true.

Reading field data correctly is a statistics problem before it is a performance problem. INP is already a worst case within a visit, the longest input to paint of the session, decomposed into input delay, processing time, and presentation delay. Across visits you report the p75, because a mean is dragged down by a mass of trivially fast interactions while a quarter of your users sit past half a second. Collection is PerformanceObserver on event entries (or the library, which handles attribution), shipped with navigator.sendBeacon from visibilitychange/pagehide so the data survives unload. Observing longtask entries alongside lets you attribute input delay to a specific third party script rather than blaming your own code.

Memory sits on this rung for a reason that only shows up in the field: an SPA never reloads, so the heap accumulates across a whole session and the page a user has had open for an hour is not the page you profiled. The classic leak is a global collection holding strong references to unmounted DOM nodes, the node is detached from the document but uncollectable. The diagnosis is mechanical (baseline snapshot, repeat the action, second snapshot, comparison view, filter detached, read the retaining path) and the fix is usually a single type change from a strong reference to a WeakRef or WeakMap.

Handle: Stream a realistic distribution of interaction timings, mostly fast, a meaningful slow tail, and compute p50, p75, p95, and the mean side by side. Watch the mean stay comfortable while p75 crosses the threshold. Then build the leak: a global Map of route to node, navigate repeatedly, snapshot, and fix it with WeakRef.

Rung 9, Advanced Performance budgets & regression CI.

Lesson: L09 perf budget regression.md

Cluster: making it stay fast without you

Every rung so far fixes a page once. This one keeps it fixed. A budget is just a set of maximum values, LCP, INP, CLS, TBT as the lab proxy, and JS bundle size as the leading indicator because every kilobyte must be downloaded, parsed, and compiled before the app can answer input, committed as config in the repo and reviewed like any other policy.

The loop is: on every PR, build baseline and head, measure both, diff each metric against its budget, and post a scorecard. The threshold design is the part that decides whether the gate survives contact with a real team. A tolerance band above budget before failing absorbs synthetic measurement variance, because a check that fails clean PRs gets disabled within a month. A warn zone below budget flags "you are approaching the wall" while it is still cheap to turn around. Making it a required status check is what gives it teeth; posting wins as well as regressions is what stops it being read purely as a cop.

The last piece is rhetorical and it matters: a budget defended in latency terms is an arbitrary engineering rule, and a budget defended in conversion terms is a business decision. The second one survives a roadmap argument.

Handle: Write the budget config for a real repo, then write the CI script that measures head and baseline and produces the scorecard as structured data. Deliberately regress the bundle and confirm the check fails and blocks. Then tune the tolerance band until clean PRs stop flapping.

Rung 10, Master Edge streaming CWV.

Lesson: L10 edge streaming cwv.md

Cluster: the decision that sets the ceiling on every other rung

This is last because it is the only rung that can invalidate the others. Every metric traces the same pipeline, DNS/TCP/TLS, then TTFB, then FCP, then LCP, then INP, then CLS, and the rendering architecture decides where in that pipeline your bytes and your JavaScript land.

CSR ships empty HTML, so FCP waits on bundle download plus parse plus execute, LCP waits longer still because the hero URL lives inside the JavaScript, and CLS is poor because content is injected after a blank paint. Full SSR sends rendered HTML, which fixes FCP and LCP sharply, but server think time lands directly in TTFB and the whole bundle still ships for hydration, so INP stays bad. Streaming SSR flushes the shell immediately and streams chunks as boundaries resolve, and selective hydration stops one giant hydration task from owning INP. Islands pre generate HTML served from a CDN near the user, shipping near zero JS for static content, with the constraint that content must be static or fetched per island on the client.

Edge delivery is the multiplier: proximity collapses round trip time, which effectively removes TTFB for anything cacheable, Islands and streaming shells, while doing nothing for TTFB on strategies that require origin compute per request.

The conclusion that makes this the top rung: a client rendered app with a large bundle cannot pass LCP on a slow connection no matter how well you execute Rungs 5, 6, and 7. When asset optimisation has run out of road, the remaining fix is architectural.

Handle: Model all four strategies against four network profiles and compute TTFB, FCP, LCP, INP, and CLS for each of the sixteen combinations. Find the cells where no amount of asset work passes the budget, and write down, for each strategy, the constraint it imposes in exchange for the metric it buys.

Related: rubric.md is the same ten rungs as a self assessment with stuck signals. tools.md lists the instruments, debug.md the diagnostic playbook, and high level lesson.md the long form narrative.


Part 4. High Level Lesson.

Browser Performance.

Browser performance is the discipline of making pages load fast, stay visually stable, and respond instantly, measured not by vibes but by three Core Web Vitals (LCP, CLS, INP) that Google turns into search ranking signal and that correlate directly with conversion and retention. This ladder takes you from "run Lighthouse and read the score" to "architect a rendering strategy and a CI gate that guarantees the whole team keeps hitting budget forever." By Level 10 you will be able to: diagnose any of the three CWVs from first principles, explain exactly which browser pipeline stage a given code change touches (and why that determines its cost), fix the four most common regressions (unsized images, long tasks, layer explosion, memory leaks) with the correct primitive, read a real flame chart and a real heap snapshot, and build the organizational machinery (RUM, percentiles, perf budgets, CI gates) that keeps a team's performance honest over time, including choosing the rendering architecture (CSR/SSR/streaming/islands + edge) that determines whether hitting budget is even possible.

The levels build in a straight line: L1 L2 give you the vocabulary and the metrics themselves; L3 L5 explain the rendering pipeline and how to keep it out of the user's way (jank, long tasks, loading order); L6 L7 teach you to read the browser's own instrumentation (flame charts, compositor layers); L8 L9 move from a single page to production reality (real users, percentiles, memory over a session, CI enforcement); L10 zooms out to the architectural decision that makes everything else possible or impossible.

How to use this lesson.

Read top to bottom once for the full arc, then use it as a reference, jump to any level's "Teaching" section when you hit that concept in real work. Each level ends with a "Prove it" line: a concrete, hands on artifact that would demonstrate you've actually internalized the level, not just read about it. Ask follow up questions on anything, the glossary at the end has quick reference definitions for every term used across all ten levels.

The 10 Level Map.

Level 1, Lighthouse & Core Web Vitals.

Capability. Run Lighthouse, read the three Core Web Vitals, and understand exactly what each one measures and why.

Concepts in this level's cluster: LCP, CLS, INP, the Lighthouse performance score and its weighted formula, TBT and FCP as supporting lab metrics.

Teaching. The three Core Web Vitals turn three user feelings into three numbers. LCP (Largest Contentful Paint) measures how long until the largest image or text block in the viewport is rendered, the proxy for "does the page look ready?" Its usual killers are large uncompressed images, images competing for bandwidth with other below fold assets, and render blocking resources that delay the browser from painting anything at all. The standard fix set is: serve the hero image at display resolution, encode it as a modern format, and lazy load everything not visible on first paint. CLS (Cumulative Layout Shift) measures how much visible, already painted content jumps around without user interaction. Each shift event is scored as, and scores accumulate across the page's life; ≤0.1 is "good." The textbook cause is a banner, ad, or image that loads after the surrounding text has already painted and shoves everything below it downward because no space was reserved, the fix is always to reserve that space up front. INP (Interaction to Next Paint) replaced FID (First Input Delay) in 2024 as the responsiveness Core Web Vital; it measures the time from any click, keypress, or tap to when the browser paints the next frame in response, not just when the handler starts, the full round trip to visible feedback. The near universal cause of poor INP is a long task: synchronous JavaScript running for hundreds of milliseconds, blocking the main thread from doing anything else, including responding to input. The fix is chunking the work and yielding between chunks.

Lighthouse is Google's open source automated auditing tool (Chrome DevTools tab, CLI, or CI integration). It simulates a mid tier mobile device on a throttled network, runs the page, measures the CWVs and a few supporting lab metrics, then rolls them into a single 0, 100 score using a weighted blend: LCP 25%, TBT (Total Blocking Time, a lab proxy for INP, since INP needs real interactions and Lighthouse can't script arbitrary user behavior) 30%, CLS 25%, FCP (First Contentful Paint, first pixel painted at all) 10%, and Speed Index 10%. Notice TBT gets the single largest weight, responsiveness dominates the composite score even though INP itself can't be measured in a lab run. The practical workflow: run Lighthouse first as your diagnosis, it will name specific "opportunities" (which images are unoptimized, which scripts block render), then use the Performance and Network panels to go deeper on whichever metric is worst.

Prove it. Take a page with unoptimized images, a late loading banner, and a heavy synchronous click handler; apply the four standard fixes (lazy load below fold images, serve the hero as a correctly sized modern format image, reserve space for the banner, chunk the click handler) one at a time and watch the Lighthouse score climb from the low teens toward 97, confirming each fix's effect on its specific metric.

Level 2, Core Web Vitals & CLS deep dive.

Capability. Calculate CLS by hand, reproduce a real layout shift, fix it, and use resource hints (preload/prefetch/preconnect) correctly.

Concepts in this level's cluster: the CLS scoring formula (impact fraction no distance fraction, session windows), why unsized images cause shift, the aspect ratio / width height fix, preload vs prefetch vs preconnect.

Teaching. Go one level deeper than Level 1's summary: CLS is not a vague "did things move" score, it's arithmetic. Each layout shift event contributes, where impact fraction is how much of the viewport the moved elements occupied (union of before and after positions) and distance fraction is how far the furthest moving element traveled relative to the viewport. The final CLS a page reports is the sum of the largest "session window", shifts within 5 seconds of each other, separated by at least a 1 second gap between windows, not a lifetime total, so a page with one bad burst of shifting scores worse than the same total shift spread thinly. Scores above 0.25 are "poor."

The mechanism behind almost every real world CLS bug: the browser lays out top to bottom as HTML streams in. When it hits an with no width/height, it has no idea how tall the final image will be, so it reserves zero space for it. When the image response later arrives and the browser learns the real dimensions, it must relayout, recompute positions for everything below that point, and that recomputation is the layout shift. The fix is a single, permanent habit: always give the browser the height information before the image loads, either via CSS (, or the older padding top percentage trick for older browser support) or by simply setting the HTML width/height attributes directly on the tag. Either way, the layout slot is pre reserved and no shift occurs when the real image arrives.

Separately from CLS, resource hints are tags that tell the browser about assets it will need before the normal parser would discover them. preload means "fetch this now, I need it for this page", use it for your LCP image, hero font, or a critical script; overusing it causes bandwidth contention because everything preloaded competes for the same pipe. prefetch means "fetch this at low priority, I'll need it on the next page", use it for lazy routes or predicted navigations. preconnect means "open the TCP/TLS handshake to this origin now, I don't know the exact URL yet", use it for third party origins like a CDN, font host, or API you know you'll call. The mnemonic: preload = this page + known URL; prefetch = future page + known URL; preconnect = this page + unknown URL.

Prove it. Reproduce a page where a hero image with no reserved dimensions pushes a paragraph downward, watch the CLS score climb to roughly 0.23 as the pixel shift is scored live, then add an container with a skeleton placeholder and confirm CLS drops to 0.000 with nothing moving on arrival.

Level 3, Critical rendering path & jank.

Capability. Explain the six stage critical rendering path, know exactly why CSS blocks rendering, and distinguish animations that stay on the compositor from ones that force the main thread to redo layout and paint every frame.

Concepts in this level's cluster: the six CRP stages (Parse HTML becomes DOM, Parse CSS becomes CSSOM, Style calc becomes Render Tree, Layout/reflow, Paint, Composite), render blocking CSS, the 16ms frame budget, transform/opacity as compositor only properties.

Teaching. Before a browser can show you a single pixel it runs a fixed six stage pipeline called the critical rendering path (CRP). (1) Parse HTML becomes DOM: the byte stream is tokenized into a tree of nodes. (2) Parse CSS becomes CSSOM: every stylesheet and tag is parsed into the CSS Object Model, critically, this step is render blocking, meaning the browser refuses to proceed to the next stage until the entire CSSOM is built, so a large or slow to download stylesheet delays the very first paint no matter how fast your HTML arrived. (3) Style calculation becomes Render Tree: DOM and CSSOM are merged; invisible nodes  are pruned, and every visible node gets its final computed styles attached. (4) Layout (reflow): the browser computes the exact pixel position and size of every box. Changing top, left, width, height, margin, or invalidates layout and forces this stage to re run. (5) Paint: each layer is rasterized into a bitmap, colors, text, images, borders, shadows. Changing or triggers paint but not layout, so it's cheaper. (6) Composite: the GPU assembles all layers in the correct stacking order onto the screen. Animating transform or opacity touches only this final stage, layout and paint are skipped entirely.

This hierarchy is why the rule "only animate transform and opacity" isn't a superstition, it's a direct consequence of the pipeline. At 60fps the browser has roughly 16ms per frame. If your animation loop sets el.style.top every frame, the browser must run layout becomes paint becomes composite before it can show the next frame, frequently over 16ms, so frames get dropped and the motion looks janky. If instead you set, the compositor thread (which runs independently of the main JS thread) handles the move on the GPU while the main thread stays free for everything else, script, event handling, and 60fps is easy to sustain. Note the caveat: even a transform animation can miss its frame budget if the main thread is so saturated with other JS work that requestAnimationFrame callbacks themselves can't get scheduled, the compositor doesn't wait for JS, but JS can still starve the frame scheduling loop that drives the animation's state changes.

Prove it. Step through the six CRP phases against a page with a large render blocking stylesheet and note where the amber "render blocking" warning appears; then animate the same element first via top (watch FPS collapse under load) and then via (watch FPS hold steady at 60), confirming the mechanism with a live FPS counter driven by requestAnimationFrame timestamps.

Level 4, Long task scheduler.

Capability. Diagnose why a long task destroys INP, and fix it with time slicing using the correct yield primitive for the situation.

Concepts in this level's cluster: the main thread and its task queue, the 50ms long task threshold, time slicing/yielding, scheduler.postTask, as fallback, the chunk size tradeoff.

Teaching. The browser's main thread runs your JavaScript, layout, paint, and input handling all on one lane, processing a task queue: it takes one task, runs it start to finish with zero interruption, then takes the next. Only between tasks can the browser paint a frame or respond to a click. A long task is formally any task holding the main thread for more than 50ms; Chrome DevTools flags these in red. This is the exact mechanism behind poor INP: if a user clicks while a 400ms task is mid execution, that click's response is delayed by however much of the 400ms remains, INP directly measures this delay.

Time slicing is the universal fix: split the heavy work into chunks, and after each chunk, yield, give the browser a chance to run other tasks (paint, respond to input) before you resume. Three primitives implement this, in order of preference: schedules the continuation as a new task with an explicit priority (, or ), using background priority lets genuinely higher priority work like user input or rendering jump ahead of your resumed chunk in the queue. (Chrome 129+) is terser sugar for the same idea but inherits the current task's priority automatically, a background task's continuations stay background without you specifying it each time. is the universal fallback: it always works, has no priority concept, and carries a roughly 1ms minimum clamp, use it only where the modern scheduler APIs aren't available.

The tradeoff is real but small: each yield adds roughly 0.1, 1ms of overhead, so total wall clock time for the whole computation grows slightly. That's almost always worth paying, an unbroken 800ms task feels catastrophic, while twenty 40ms chunks each feel instant because paint frames land in between. Chunk sizing is itself a tuning problem: chunks that are too large still exceed the 50ms/16ms budget individually (defeating the purpose); chunks that are too small waste proportionally more time on yield overhead. The practical heuristic is to pick a chunk size that empirically stays under one frame ( 16ms) and measure with inside the loop to confirm.

Prove it. Run 5 million iterations of a numeric loop two ways, as one unbroken for loop (watch a requestAnimationFrame driven "heartbeat" counter freeze dead for the whole duration) and as 50,000 item chunks separated by calls (watch the heartbeat keep ticking and the page stay clickable), and confirm the yielded version's max single chunk block time stays under 50ms while the blocking version's one "chunk" is the entire task.

Level 5, Loading strategy.

Capability. Tune font display, image format, responsive image sizing, and fetchpriority to minimize LCP without touching a page's logic at all.

Concepts in this level's cluster: TTFB, the preload scanner, FCP vs LCP, values (block/swap/fallback/optional), font subsetting, image format tradeoffs (AVIF/WebP/JPEG), responsive images via srcset+sizes, why on a hero image is an antipattern.

Teaching. A page load runs through a predictable sequence: TTFB (first HTML byte arrives) becomes the preload scanner (a second, "lookahead" thread scans raw HTML for, tags while the main parser is stalled on a blocking script or stylesheet, queuing resources it finds early, but only if they appear in static HTML, not ones injected by JS) becomes FCP (first text or image painted; blocked by fonts using the default, which hides text until the font loads) becomes LCP (the largest visible element painted, usually the hero image on marketing pages, Google's headline loading metric with a ≤2.5s target).

Two resources dominate LCP almost everywhere: the hero image and the body font. For fonts, 's descriptor controls the fetch behavior: block/auto hides text for 3s then swaps (FOIT, flash of invisible text, which delays FCP); swap shows the system font immediately with zero block period and swaps in the real font whenever it arrives (FOUT, flash of unstyled text), this is the standard production choice because text is readable instantly; fallback gives a brief 100ms invisible flash then system font with only a short swap window; optional gives the same brief flash but lets the browser skip the swap entirely if the font isn't ready fast enough, avoiding any CLS from the swap. Pairing swap with starts the font fetch during HTML parsing rather than waiting for CSS to download and parse first, often 200, 400ms earlier. Subsetting, stripping Unicode code points the page doesn't actually use, is the single easiest size win: a full Latin+Cyrillic+Greek font can be 150KB while a subset of just the used characters is often under 20KB.

For the hero image: format matters most, AVIF is roughly 50% smaller than JPEG at equivalent quality and now widely supported; WebP ( 35% smaller than JPEG) is the safe fallback via or CDN content negotiation. Responsive images (srcset+sizes) matter almost as much: without them, a 390px wide mobile visitor downloads the full 1200px desktop hero, 9 no more pixels than needed, requiring a build step (sharp, ImageMagick, Cloudflare Images) that generates multiple sizes. on the hero overrides the browser's default low to medium priority for images, telling it to allocate bandwidth immediately rather than competing with everything else. And critically: on the hero image is an antipattern, lazy defers the fetch until the image nears the viewport, which for an above the fold hero means waiting for layout before the fetch even starts, adding real delay; eager (the default) is correct for anything visible on first paint, lazy is only for below the fold images. Finally, any lazy image without explicit dimensions reintroduces the CLS problem from Level 2, always pair with width/height or.

Prove it. Starting from a baseline of JPEG + + no preload + no fetchpriority, flip each knob one at a time (AVIF, + font preload, Unicode subsetting) and track the simulated LCP/FCP delta after each change, confirming which single change moves the needle most (usually the image format/size fix).

Level 6, Flame chart profiler.

Capability. Read a real flame chart to find the hot frame, and detect and fix forced synchronous layout (layout thrashing).

Concepts in this level's cluster: flame chart axes (time no call stack), self time vs total time, hot frames, forced reflow/layout thrashing, batching reads before writes.

Teaching. The DevTools Performance panel records the call stack thousands of times per second during any recorded interaction and stitches the samples into a flame chart: the x axis is time, the y axis is the call stack (the function at the bottom called the one above it, which called the one above that). A wide bar means that function took a long time; a tall stack means many nested calls happened before anything returned. Width equals self time plus children time, a function that calls five slow helpers is as wide as all of them combined, so narrow bars are cheap and wide bars are expensive. When a bar is both wide and low in the stack, everything above it was blocked waiting on it, that's the hot frame, and it's the only bar worth optimizing; everything above it is just an effect, not a cause.

The most important pattern to recognize, because it's invisible in your source code but screams in a flame chart, is forced synchronous layout (a.k.a. layout thrashing). It happens when JS writes a style property (invalidating layout) and then reads a geometry property like offsetWidth or getBoundingClientRect before the next natural repaint, the browser cannot answer that read with stale data, so it must synchronously recompute the entire layout right then, mid script, to give you an accurate number. Do this inside a loop, write, read, write, read, and you get one forced layout per iteration. In a flame chart this shows up as a "Recalculate Style" or "Layout" bar nested inside your function call, inserted by the browser rather than written by you, and it's wide precisely because layout recomputation is expensive and you're forcing it hundreds of times.

The fix is a single discipline: batch all reads before any writes. Read every geometry value you need once, up front (one forced layout, unavoidable if the DOM already changed since the last natural layout), then perform all your writes afterward using only the values you already captured, no interleaving. The same total information is gathered, but instead of hundreds of forced layouts you get one (or zero, if nothing changed layout since the last frame).

Prove it. Run the same 800 iteration loop two ways: interleaved ( then immediately el.offsetWidth inside every iteration, producing 800 forced layouts and a flame chart with wide red "hot frame" bars for both your function and the browser inserted "Layout (forced)" child) versus batched (one offsetWidth read up front, then 800 pure math writes with no further reads), and confirm the batched version is a narrow bar with a tiny "Layout (once)" sliver and a 10, 40 no real time speedup.

Level 7, Layer explosion.

Capability. Understand GPU compositor layers, what triggers layer promotion, and why promoting everything is as harmful as promoting nothing.

Concepts in this level's cluster: the compositor thread, layer promotion, the full list of promotion triggers, VRAM cost per layer, layer budgets as a CI check.

Teaching. The final stage of the rendering pipeline, Composite, runs on a separate GPU thread and can hit 60fps even while the main thread is busy, because it's simply blending textures the GPU already holds in memory. Layer promotion is the mechanism that lets a specific element be handled entirely by that GPU thread for transform/opacity changes, skipping Layout and Paint completely: (or opacity) tells the browser "this element will animate, bake it into its own GPU texture now," and after that, a transform or opacity change on that element never triggers reflow or repaint, the GPU thread just composites the existing texture at a new position or alpha. This is exactly why animations stay smooth even under heavy main thread JS load: they genuinely never touch the main thread during the animated frame.

The catch is cost, not correctness: every compositor layer is a texture living in GPU memory (VRAM). A 1920 no 1080 element at RGBA (4 bytes/pixel) costs roughly 8MB as its own layer. Multiply that by 200 careless declarations across a page and you exhaust mobile VRAM, the browser then has to evict and re upload textures mid scroll, producing exactly the jank you were trying to avoid in the first place. This is layer explosion: technically every element is "free" to animate, but the aggregate memory pressure makes everything worse.

Layer promotion isn't only triggered by explicit, a longer list of triggers includes: animating transform/opacity; or; filter; legacy 3D transform hacks like; and having a descendant that itself has its own layer (layer squashing tries to prevent unnecessary cascading of this, but it's not foolproof). What does not promote, and therefore still costs Layout or Paint on the main thread, is anything touching top/left/width/height/. Because layer explosion is a silent, easy to introduce regression (one shared card component gaining can multiply across 300 rendered instances), mature teams enforce a CI perf budget on layer count and VRAM estimate, exactly analogous to a bundle size budget, a new layer count ceiling breach fails the build the same way an oversized bundle would.

Prove it. Starting from all elements unpromoted (layer count = 1, minimal VRAM, Layout/Paint/Composite all active in the pipeline panel), promote a single animated element (layer count 2, Layout/Paint dim for that element only, VRAM ticks up by its per tile cost), then promote everything ("layer explosion": layer count jumps to 8+, VRAM spikes) and run a CI budget check  to watch it fail with a named violated rule, then reset and promote only the genuinely animated elements to watch the same check pass green.

Level 8, RUM, INP percentiles & memory leaks.

Capability. Use field data and the correct percentile to judge real user experience, and diagnose + fix an SPA memory leak using heap snapshots and WeakRef.

Concepts in this level's cluster: RUM vs lab data, why p75 (not mean or median) is the CWV standard, INP's three sub components (input delay, processing time, presentation delay), detached DOM nodes, retaining paths, WeakRef/WeakMap/FinalizationRegistry.

Teaching. Lab data (Lighthouse, WebPageTest) is you controlling the device, network, and exact interaction script, repeatable, great for catching regressions in CI, but it doesn't reflect what real users on real devices actually experience. Field data (Chrome's CrUX dataset, or your own RUM, Real User Monitoring) is measured from actual visits: non deterministic and non reproducible, but it's the truth. Google's official Core Web Vitals threshold for INP is the p75 of real visits, not the mean, not the median. The reasoning is the restaurant wait time analogy: if you time a thousand tables and average the wait, one in four customers waiting 45 minutes while everyone else waits 10 minutes gets buried inside an innocuous looking 18 minute average. The p75 answers a different, honest question: "at what wait time were 75% of customers already served?", capturing whether your typical user (not your best case user) had a good experience, and it can't be gamed by a handful of fast bot visits the way a mean can.

INP itself decomposes into three phases: input delay (how long the main thread was busy on something else before it could even start handling the event, long tasks are the culprit here), processing time (your actual event handler executing), and presentation delay (the time for the browser to commit the resulting paint). A good RUM setup also attributes slow interactions to specific origins, third party scripts you don't control (ads, analytics, chat widgets, A/B test SDKs) run on your main thread and cause long tasks that inflate input delay for your interactions, so instrumenting PerformanceObserver on the longtask entry type and cross referencing PerformanceResourceTiming initiators lets you point at exactly which third party origin is responsible.

The second half of this level is SPA memory leaks. Modern single page apps never do a full page reload between routes, so the JS heap accumulates across an entire session, and the single most common leak pattern is a global collection holding a strong reference to DOM nodes that have already been unmounted. When a node is removed from the document, the garbage collector can reclaim it, but only if literally nothing else references it. A global Map, a closure captured by a leftover event listener, or a framework store can all keep it alive indefinitely. These are called detached DOM nodes: present in the JS heap, absent from the live document tree, visible in a DevTools heap snapshot under the "Detached" filter. The diagnostic recipe: take a baseline heap snapshot, perform the suspected leaky action N times (navigate, open a modal), take a second snapshot, switch to "Comparison" view, sort by delta, filter to "Detached HTMLElement," then click a growing node to see its retaining path, the literal chain of references keeping it alive, which tells you exactly what to fix.

The fix is WeakRef/WeakMap: a WeakRef wraps a reference to an object without preventing garbage collection, if nothing else holds a strong reference, the object is collected and simply returns undefined on the next access. Swapping for in a route cache is often the entire fix. FinalizationRegistry goes one step further, letting you register a cleanup callback that fires after a WeakRef's target is actually collected, useful for evicting stale entries or logging GC events during development.

Prove it. Stream simulated RUM samples (a realistic mix: 60% fast interactions, 25% medium, 15% slow outliers) and watch p50, p75, p95, and mean update live, noticing the mean stays deceptively low while p75 correctly crosses into "poor" territory; separately, toggle between a leaking cache and a fixed cache across repeated simulated navigations, and confirm the heap snapshot shows unboundedly growing detached node bytes in the leaking version versus a flat, all live nodes snapshot in the fixed version.

Level 9, Perf budgets & regression CI.

Capability. Design a CI gate that enforces performance budgets automatically and ties regressions to business impact.

Concepts in this level's cluster: performance budgets as explicit numeric ceilings, the CWV plus bundle size metric set, the CI diff loop (baseline vs head), fail/warn thresholds, why p75 over median for budgets too, tying metrics to business outcomes.

Teaching. A performance budget is just a number: the maximum acceptable value for a metric that correlates with user experience and business outcomes, checked automatically on every PR rather than discovered after the fact in a periodic audit, the finance team analogy is exact: track every "purchase" (every PR) against the budget as it happens rather than reconciling at year end after the damage has compounded silently. The metric set that matters in practice mirrors Core Web Vitals plus one leading indicator: LCP (≤2500ms at p75, usually broken by slow server responses, render blocking resources, or unoptimized images), INP (≤200ms at p75, poor INP means long tasks are delaying visual feedback), CLS (≤0.1, caused by unsized images/ads or late injected content), TBT (≤300ms, the lab measurable proxy for INP, since real interactions can't be scripted in CI the way long task time can), and JS bundle size, a strong leading indicator because every kilobyte shipped is a kilobyte the browser must download, parse, and compile before it can even start responding to input.

The CI loop itself: when a PR opens, CI builds both the main baseline and the PR's head, measures each (via Lighthouse CI, a Playwright + script, or a managed tool like Calibre/SpeedCurve), then a bot diffs every metric against its budget. The standard threshold math: is a fail that blocks merge as a required check; is a warn, a comment is posted but merge is still allowed; anything below that passes. The 5% overage tolerance exists specifically to absorb synthetic measurement noise so the gate doesn't flap on runs that didn't actually regress; the 90% warn zone exists to flag "you're approaching the ceiling" before an actual breach, giving a team room to notice a trend before it becomes a blocking failure. As in Level 8, p75 not median is the right aggregate for these budgets too, for the identical reason: a median can look fine while a real, sizable fraction of users are over budget.

The mechanism that makes a budget stick organizationally rather than being an arbitrary rule engineers route around is tying it to a business number: Amazon's oft cited claim of roughly a 1% conversion change per 100ms of load time change (and similar findings elsewhere) means an eng lead can say "this regression costs us roughly X transactions per day", at that point the budget stops being a technical preference and becomes a business decision that a team can consciously choose to accept, revise, or block on. A live perf budget scorecard on a PR typically shows one of four outcomes in practice: a clean PR (everything within 1% of baseline, all green, merges immediately), a perf regression (e.g. an unshaken import bloats the bundle, LCP and TBT both blow past threshold, merge blocked with a red banner and named failing rows), a perf win (a lazy load + font preload pass drops LCP meaningfully, green downward trend arrows, since the bot is a scoreboard as much as a gate), and a mixed result (one metric improves while a new dependency pushes bundle size over budget, a warning that forces a conscious choice: raise the budget deliberately, or trim the dependency, rather than letting it slide silently).

Prove it. Run all four CI scenarios (clean, regression, win, mixed) against a fixed policy and confirm the bot's fail/warn/pass classification matches the / threshold math exactly for each metric row, including a case where one metric improves while another regresses past its own threshold independently.

Level 10, Edge streaming CWV simulator.

Capability. Choose the rendering architecture (CSR, full SSR, streaming SSR, or islands) plus edge delivery that determines whether hitting Core Web Vitals budgets is even architecturally possible.

Concepts in this level's cluster: the load pipeline (DNS/TCP/TLS becomes TTFB becomes FCP becomes LCP becomes INP becomes CLS), the four rendering strategies and their structural tradeoffs, selective/partial hydration, islands architecture, edge delivery and CDN proximity, why some regressions can't be optimized away without an architecture change.

Teaching. Every millisecond from a click to "the page is usable" runs through a fixed pipeline: DNS + TCP + TLS (the network round trip before any byte of the page arrives) becomes TTFB (first response byte, includes both server "think time," i.e. rendering plus data fetches, and raw network latency) becomes FCP (first text or image painted, requires HTML + CSS, blocked if JS is render blocking) becomes LCP (the largest visible element painted, Google's primary loading metric, ≤2500ms target at p75) becomes INP (gesture to next frame latency, dominated in practice by hydration long tasks, ≤200ms target) becomes CLS (unexpected movement, worst in architectures that inject content after an initial blank/placeholder paint).

The four architectures sit on a clear spectrum, using the restaurant analogy: CSR (client side rendering) ships essentially empty HTML and makes the browser download, parse, and execute the full JS bundle before anything meaningful renders, on a 3G connection with a 180KB bundle that alone can be 4, 6 seconds, LCP is even later because the hero image's URL often only exists inside the JS, INP is poor because the full bundle creates long tasks, and CLS is bad because content gets injected after the initial blank paint. Full SSR sends pre rendered HTML from the origin, so FCP and LCP improve sharply, the browser has real content immediately after CSS, but server render time now adds directly to TTFB, and the full JS bundle still has to ship for hydration, which is itself a long task that blocks INP. Streaming SSR fixes the TTFB problem by flushing the page shell instantly with no blocking wait for data, then streaming content chunks as boundaries resolve; selective hydration means only the genuinely interactive components hydrate eagerly, so INP improves because the main thread isn't held hostage hydrating the entire page as one blocking unit. Islands architecture goes furthest: HTML is generated at build time and served from a CDN physically near the user, so TTFB is near zero; the JS payload is tiny because static content ships literally zero JS, and only small interactive "islands" (a date picker, a cart counter) carry any script at all, the constraint is that content must be static, or fetched client side independently within each island.

Edge delivery multiplies whichever strategy you picked: CDN proximity cuts round trip time from roughly 150, 400ms down to 5, 20ms. For islands and streaming SSR, where the shell itself is cacheable, edge delivery can collapse TTFB almost entirely. For CSR and full SSR, which require origin compute to build the response, the edge speeds up subsequent asset delivery but does not help TTFB, because the origin still has to do the work before anything can be cached or served locally. This is the level's core lesson, and it's genuinely architectural rather than a tuning knob: a CSR app shipping a 180KB JS bundle cannot pass an LCP budget on a slow 3G connection no matter how aggressively you optimize images or fonts, because the bottleneck (JS download+parse+execute before content even exists) sits upstream of every Level 1, 9 fix. The only real fix at that point is a different rendering strategy, which is why this decision belongs at the top of the ladder: it's the one lever that can make every other technique in this guide either sufficient or structurally irrelevant.

Prove it. Run the same simulated page under all four rendering strategies against four network profiles (4G/40ms RTT, 3G/150ms, Slow 3G/400ms, Edge CDN/10ms RTT+high bandwidth) and confirm the pattern: CSR becomes effectively unusable on Slow 3G (LCP 8s) regardless of any image/font optimization, while Islands stays comfortably within budget even on Slow 3G because its TTFB and JS payload are structurally near zero, proving the architecture choice, not the asset level tuning, is what decided the outcome.

Glossary.
LCP (Largest Contentful Paint), time until the largest visible image or text block renders; Google's primary loading Core Web Vital, ≤2.5s good.
CLS (Cumulative Layout Shift), sum of unexpected visible content movement, scored as impact fraction no distance fraction per shift, summed over the largest session window; ≤0.1 good.
INP (Interaction to Next Paint), time from any user interaction to the next painted frame in response; replaced FID in 2024; ≤200ms good; decomposes into input delay + processing time + presentation delay.
TBT (Total Blocking Time), lab proxy for INP; time the main thread is blocked by long tasks ( 50ms) between FCP and interactive; ≤300ms good.
FCP (First Contentful Paint), time until the first text or image is painted at all, regardless of size.
TTFB (Time to First Byte), time until the first byte of the server's HTTP response arrives.
Lighthouse, Google's automated lab auditing tool; runs on a throttled simulated mobile device and produces a weighted 0, 100 performance score.
RUM (Real User Monitoring), field measurement of actual users' real sessions, as opposed to lab/synthetic measurement.
CrUX (Chrome User Experience Report), Google's aggregated 28 day rolling field dataset per URL, the source of truth behind search ranking CWV signals.
p75 / percentile, the value at or below which 75% of measured visits fall; the correct aggregate for CWV/perf budget thresholds because it captures the real user long tail that a mean or median hides.
Critical Rendering Path (CRP), the six stage pipeline: Parse HTML becomes DOM, Parse CSS becomes CSSOM, Style calc becomes Render Tree, Layout, Paint, Composite.
Render blocking, a resource (typically CSS) that the browser must fully fetch and parse before proceeding to the next rendering stage.
Reflow / Layout, the pipeline stage that computes pixel positions and sizes; re triggered by geometry affecting property changes.
Forced synchronous layout / layout thrashing, a JS write followed by a geometry read before the next natural repaint, forcing the browser to recompute layout synchronously mid script.
Compositor / Composite, the GPU thread final pipeline stage that assembles layers into the final frame; runs independently of the main thread.
Layer promotion, making an element its own GPU compositor layer/texture (via, animated transform/opacity, filters, etc.) so transform/opacity changes skip Layout and Paint.
Layer explosion, promoting so many elements that aggregate VRAM use causes texture eviction/thrash, negating the benefit of promotion.
Long task, any main thread task running longer than 50ms, flagged red in DevTools; the direct cause of poor INP.
Time slicing / yielding, splitting a long computation into chunks and returning control to the browser's event loop between them.
scheduler.postTask /, modern browser scheduling APIs for yielding with explicit or inherited task priority.
Flame chart, a time (x) no call stack (y) visualization of recorded main thread execution; bar width = self+children time; a wide, low bar is the "hot frame."
Detached DOM node, a node removed from the live document but still referenced somewhere in the JS heap, so the garbage collector can't reclaim it.
Retaining path, the chain of references in a heap snapshot that explains why a specific object is still alive.
WeakRef / WeakMap / FinalizationRegistry, JS primitives that hold references without preventing garbage collection, used to fix memory leaks in long lived SPA caches.
Performance budget, an explicit numeric ceiling on a metric (LCP, INP, CLS, bundle size, etc.), enforced automatically in CI., the descriptor controlling text visibility during font fetch: block (FOIT), swap (FOUT, standard choice), fallback, optional.
Resource hints, preload (fetch now for this page, known URL), prefetch (fetch low priority for next page), preconnect (open connection now, URL unknown yet).
fetchpriority, HTML attribute elevating or lowering a resource's fetch priority; use only on the true LCP element.
CSR / SSR / Streaming SSR / Islands, the four rendering architectures on the client/server rendering spectrum, trading off TTFB, JS payload size, and hydration cost differently.
Selective / partial hydration, hydrating only the interactive parts of a server rendered page instead of the whole tree at once, reducing the INP blocking hydration long task.
Edge delivery, serving cacheable content from CDN nodes physically near the user, cutting round trip time and (for cacheable architectures) collapsing TTFB.


Part 5. Lighthouse Cwv.

Lighthouse & Core Web Vitals.
Three numbers, LCP, CLS, INP, tell you whether a page feels fast and stable to real users; Lighthouse measures them so you know exactly what to fix.

Intuition.

Imagine you are waiting for a bus. Three things determine whether the experience was good:
LCP (Largest Contentful Paint), how long until the bus actually arrives and you can board. If it takes 8 seconds you are frustrated regardless of anything else.
CLS (Cumulative Layout Shift), you step forward to board and the door moves. Then it moves again. That lurching, shifting feeling is layout shift: content that was already painted jumps to a new position because something loaded late and shoved it.
INP (Interaction to Next Paint), you press the "door open" button and nothing happens for 600 ms. Interaction to Next Paint measures how long the page takes to visually respond after any click, key press, or tap.

All three are in the user's interest: fast first paint, stable layout, responsive input. Google weights them heavily in search ranking precisely because they correlate with users staying on the page.

What's actually happening.

LCP measures the render time of the largest image or text block visible in the viewport when it first becomes stable. The main causes of slow LCP are:
Large, uncompressed images (JPEG at full resolution, no WebP/AVIF)
Images that share bandwidth with other below fold images that should be lazy loaded
Render blocking resources (scripts/stylesheets) that delay when the browser even starts painting

The fix is usually: serve the hero image at the correct display size, encode as WebP, and add to every image the user cannot see on first paint.

CLS measures how much visible content shifts during the page's life. Each shift is scored as. Scores accumulate; the threshold for "good" is ≤ 0.1. The classic cause: a banner, ad, or image loads after the surrounding text has painted, and since no space was reserved, the browser re flows everything. The fix is always to reserve the space before the content loads, with a fixed height, or CSS, so the layout is stable from the first paint.

INP replaced FID in 2024 as the responsiveness Core Web Vital. It measures the longest time from any user interaction to when the browser paints the next frame in response. The culprit is almost always a long task on the main thread, JavaScript that runs synchronously for hundreds of milliseconds, blocking the browser from doing anything else, including responding to clicks. The fix is breaking the work into smaller chunks and yielding between them (via, scheduler.postTask, or requestIdleCallback).

Lighthouse is Google's open source automated auditing tool. It runs in Chrome DevTools, as a CLI, or via CI. It simulates a mid tier mobile device on a throttled network, runs the page, measures the three CWVs (and others), and produces a 0, 100 performance score using a weighted blend:

Walkthrough.

The demo presents a simulated "broken page" with four fixable problems. Each toggle represents one real code change and moves the corresponding metric toward its "good" threshold.

Fix 1, Add to below fold images.
In a real page you add the attribute to every the user cannot see on first paint. The browser stops fetching those images immediately and only starts when they scroll close to the viewport. This frees bandwidth for the LCP hero image. In the demo it drops LCP by 1.8 s.

Fix 2, Serve the hero image at the correct size as WebP.
The original page serves a full resolution 4 MB JPEG. After the fix, the image is resized to the display dimensions and encoded as WebP, cutting the transfer to 400 KB. This is the biggest single LCP win, 3.6 s in the simulation, because the browser simply finishes downloading it faster.

Together, fixes 1 and 2 take LCP from 8.2 s (poor) to a sub 2.5 s result (good). You can apply them independently to see which contributes more.

Fix 3, Reserve space for the late loading banner.
The broken page inserts a promotional banner after the page first paints; it shoves the article content down, producing a CLS of 0.42, deep in "poor" territory. The fix adds (or ) to the banner container so the browser reserves that space in the initial layout. No shift occurs. CLS drops from 0.42 to 0.02 (good).

Fix 4, Break up the long click handler.
The broken page runs a 600 ms synchronous loop every time the user clicks, blocking the main thread for the entire duration. INP = 620 ms (poor). The fix splits the work into small chunks with pauses between them so the browser can paint a response frame after each chunk. INP drops to 45 ms (good).

Use "Fix all" to watch each fix apply in sequence at 700 ms intervals, the performance score climbs from the low teens to 97. Use "Reset" to start over. Clicking any row while it's active expands a short explanation of why that specific fix works.

Tools.
Lighthouse (Chrome DevTools becomes Lighthouse tab), run a full audit against your page; shows the performance score, CWV values, and specific "opportunities" (which images are unoptimised, which scripts are blocking, etc.). Use it as the starting diagnosis for any performance work.
Lighthouse CLI, run the same audit in a terminal or CI pipeline; output as JSON for automated budget checks.
Chrome DevTools becomes Performance panel, record a real interaction to see long tasks as red blocks on the main thread flame chart; trace exactly which JavaScript is responsible for a high INP.
Chrome DevTools becomes Network panel, filter by "Img" to see image transfer sizes and timings; compare the LCP candidate's load time before and after format/size optimisation.
Chrome DevTools becomes Elements becomes Rendering becomes Layout Shift Regions, highlights elements that shift in real time so you can pinpoint the CLS offender visually., browser native attribute; zero JavaScript, zero dependencies; safe to add to any image not in the initial viewport.
/ requestIdleCallback, modern APIs for yielding long tasks back to the browser so it can paint and respond to input between chunks of work; use when a click handler or data processing loop is causing high INP.
web vitals npm package, measures LCP, CLS, and INP in real users' browsers (field data); call onLCP, onCLS, onINP and beacon the values to your analytics to track real world performance alongside Lighthouse's lab data.
PageSpeed Insights (pagespeed.web.dev), combines Lighthouse lab data with real world Chrome User Experience Report (CrUX) field data; shows whether your Lighthouse score translates to good metrics for actual visitors.


Part 6. Cls Reproducer.

Core Web Vitals & CLS.
The three numbers Google uses to decide whether a page "feels good" to real users, and the most common, most fixable one: content that jumps around while the page is still loading.

Intuition.

Imagine reading a menu at a restaurant. You lock your eyes on "Steak frites, $24" and reach for your wallet. Then the waiter suddenly drops a bread basket on the table, the menu bends, and now your finger is pointing at "Veal sweetbreads, $48." That is CLS.

Or imagine pressing a button and nothing happening for two seconds: that is INP. Or watching a spinner for four seconds before the main photo fills in: that is LCP.

Core Web Vitals (CWV) are the browser's way of turning those three feelings, slow to load, sluggish to respond, visually unstable, into a single number each, measured in real users' sessions in the field.

What's actually happening.

The three metrics.

How CLS is calculated.

Each layout shift event produces a score:
Impact fraction, what fraction of the viewport was occupied by the elements that moved (before + after their positions).
Distance fraction, how far the furthest moving element traveled, as a fraction of the viewport dimension.

The final CLS is the sum of the largest "session windows" (groups of shifts within 5 s of each other, 1 s gap between windows). Scores above 0.25 are "poor."

Why images without dimensions cause CLS.

The browser builds layout from top to bottom as HTML streams in. When it hits with no width/height, it has no idea how tall the image will be, it reserves zero space. Later, when the image response arrives and the browser learns the dimensions, it must redo the layout (relayout), shifting everything below the image downward. That relayout is a layout shift.

The fix is a single CSS rule: give the container a known aspect ratio so the browser can reserve the exact height before the image loads:

Or set the HTML attributes directly:

Either approach tells the browser the height before the image downloads, so the layout slot is pre reserved and no shift occurs.

Resource hints.

Separate from CLS, resource hints let you tell the browser about assets it will need soon so it can start fetching them earlier:
preload, "fetch this now, I need it for this page." Use for your LCP image, hero font, or critical script. Over use causes bandwidth contention.
prefetch, "fetch this at low priority; I'll need it on the next page." Use for lazy routes or predicted navigations.
preconnect, "open the TCP/TLS handshake to this origin; I don't know the exact URL yet." Use for third party origins (CDN, font host, API).

Walkthrough.

CLS panels.

Press Play. After 1.8 seconds, a "hero image" loads in both panels simultaneously.

Broken panel (left): The image has no reserved space. When it appears, it pushes the paragraph of text downward, a visible jump. The CLS score climbs to roughly 0.23, calculated from the actual pixel shift using the impact fraction no distance fraction formula. The border turns red.

Fixed panel (right): The image container has set. A skeleton placeholder occupies the same height before the image loads. When the image arrives, it fills the pre reserved slot, nothing moves. CLS stays 0.000. The border stays green.

Core Web Vitals strip.

Click any of the three metric cards (LCP, INP, CLS) to expand a description of what it measures and its "good" threshold. CLS starts expanded because that is what this PoC demonstrates.

Resource hints accordion.

The three hints (preload / prefetch / preconnect) are collapsible. Click each to see when to use it and a real tag example. The pattern to remember: preload = this page + known URL; prefetch = future page + known URL; preconnect = this page + unknown URL.

Tools.
React (useState, useEffect, useCallback), drives the timed image reveal and CLS accumulator; useCallback with a useRef held timer prevents stale closures from leaking timeout IDs.
Framer Motion (AnimatePresence, motion), animates the metric detail panels expanding and collapsing so the expand/collapse feels smooth rather than jarring.
Chrome DevTools becomes Performance panel, record a page load, then look for "Layout Shift" entries in the Experience row; click one to see exactly which elements shifted and by how much.
Chrome DevTools becomes Lighthouse, run an audit to get CLS, LCP, and INP scored against real thresholds, with specific element callouts and fix recommendations.
npm package, in a real app, gives you the live CLS score in field data so you can beacon it to your analytics., place in before any other resource references to maximize the browser's scheduling headroom.
Chrome DevTools becomes Network panel becomes Priority column, shows whether a resource was fetched at High/Low priority; preload bumps a resource to High before the parser would have discovered it.
PageSpeed Insights / CrUX, field CWV data aggregated from real Chrome users; the source of truth for "does this page pass Core Web Vitals in the real world?"


Part 7. Crp Jank Demo.

Critical rendering path & jank.
The browser must complete a specific pipeline before it can show you a single pixel, and every CSS file can pause that pipeline entirely.

Intuition.

Imagine a stage crew setting up before a performance. The set must be fully built (HTML parsed into the DOM) and the lighting plan finalised (CSS parsed into the CSSOM) before anyone decides which scenery is actually visible, where every piece sits, and what colours to paint it. Only then do the stagehands rush out and physically paint the floor.

Now imagine the lighting designer is still downloading their notes from the internet, the whole crew stops and waits. That is CSS being render blocking.

Once the scene is finally painted, a separate GPU rigging crew (the compositor thread) handles all the smooth camera moves and spotlights. Crucially, the main crew and the GPU crew work in parallel. An animation that asks the main crew to re measure and re paint every frame (animating top) jams up the whole operation. An animation done entirely by the GPU crew (animating transform) never bothers the main crew at all.

What's actually happening.

The browser turns bytes into pixels through six ordered stages, together called the critical rendering path (CRP):
Parse HTML becomes DOM, the HTML byte stream is tokenised into a tree of nodes.
Parse CSS becomes CSSOM, every and tag is parsed into the CSS Object Model. This is render blocking: the browser will not proceed to the next step until the full CSSOM is built, so a large or slow to download stylesheet delays the first frame.
Style calculation becomes Render Tree, DOM + CSSOM are merged. Invisible nodes  are pruned; every visible node gets its computed styles attached.
Layout (reflow), the browser calculates the exact pixel position and size of every box in the render tree. Changing top, left, width, height, margin, or invalidates layout and forces this step to re run.
Paint, each layer is rasterised to a bitmap: colours, text, images, borders, shadows. Changing or triggers paint but not layout.
Composite, the GPU assembles all the layers in the correct stacking order and draws the final frame on screen. Animating transform or opacity only touches this step; layout and paint are skipped entirely.

Why it matters for animation: at 60 fps the browser has 16 ms per frame. If your JS animation changes top each frame, the browser must run layout + paint + composite before it can display the next frame, that is often more than 16 ms, causing the frame to be dropped (jank). If you use instead, the compositor handles the move on the GPU thread while the main thread is free to do other work, easily hitting 60 fps.

The rule of thumb: only transform and opacity are truly "free" animations because they never leave the compositor stage.

Walkthrough.

The demo has two sections.

CRP waterfall, Press "Run" to step through each of the six phases in sequence. The bar for each phase is sized relative to how long that phase typically takes. The amber warning icon marks CSS parsing as render blocking. The detail caption at the bottom explains what the browser is doing at that moment and what kinds of changes would trigger that phase to re run. Press "Reset" to start over.

Layout jank vs compositor animation, Two mode buttons switch between top and transform. Press "Start" to begin animating a ball in a sine wave. The FPS counter (updated every 500 ms using requestAnimationFrame timestamps) shows the real cadence the browser is achieving.
In top mode the animation sets el.style.top each rAF tick, forcing layout becomes paint becomes composite on every frame. On a loaded tab this can drop well below 60 fps.
In transform mode the animation sets, which the GPU compositor handles independently of the main thread. The FPS meter should read a stable 60 fps (or your screen's refresh rate).

Switching modes while the animation is running stops it so you can cleanly compare. Watch the FPS number change colour: green for ≥ 55 fps, amber for 30, 54, red for 30.

Edge cases to notice:
Even transform may not hit 60 fps if the main thread is saturated with other JS work, the compositor does not wait for JS but JS can still block rAF from firing.
The FPS meter itself uses rAF, so it measures the cadence at which the main thread is scheduling frames, not the raw GPU throughput.

Tools.
Chrome DevTools becomes Performance panel, record a short interaction, look for long purple "Layout" bars and orange "Paint" bars in the flame chart; use it whenever an animation feels janky to find exactly which frame exceeded 16 ms and why.
Chrome DevTools becomes Rendering panel (More tools becomes Rendering), enable "Paint flashing" to see green overlays wherever the browser is repainting; animated top causes the whole box to flash every frame, animated transform causes no flashing at all.
Chrome DevTools becomes Layers panel, shows which elements are promoted to their own GPU layer; use it when you suspect too many layers (layer explosion) or too few., hint to the browser to promote an element to its own compositor layer before the animation starts, eliminating a one time promotion cost; use sparingly, every extra layer consumes GPU memory.
requestAnimationFrame, the correct way to drive JS animations; callbacks fire just before the browser paints, giving you one slot per frame; use instead of setInterval., high resolution timestamps for FPS measurement and frame timing; use to build FPS counters or detect dropped frames in your own code.
Lighthouse (Performance audit), reports "Eliminate render blocking resources" when stylesheets or synchronous scripts are delaying the first paint; run it in CI to catch regressions.
for CSS, fetch a stylesheet at high priority before the parser discovers it, reducing the render blocking window; use for above the fold critical CSS.


Part 8. Long Task Scheduler.

Long task scheduler.
A single JavaScript task that runs longer than 50 ms freezes paint, blocks input, and tanks INP, breaking it into yielded chunks fixes all three without changing the total work done.

Intuition.

Imagine a surgeon performing a six hour operation. If they work without pause, the nurse cannot hand them instruments, the monitor cannot update, and no one can interrupt with new information. Now imagine the same operation broken into one hour blocks with brief stops between each: the nurse hands tools, alarms can sound, the patient's status updates on the screen. The total work is identical. The responsiveness is worlds apart.

Your browser main thread is that single surgeon. Every task, a click handler, a for loop, a React render, runs start to finish with no interruption. If a task takes 500 ms, the browser cannot paint a single frame or respond to a single key press for that entire half second. Breaking the work into chunks and yielding between them hands control back to the browser between chunks, just like the surgeon's scheduled pauses.

What's actually happening.

The browser runs your JavaScript, layout, paint, and input handling all on one main thread. Internally it processes a task queue: it picks one task, runs it to completion, then picks the next. Between tasks, and only between tasks, it can do paint, respond to clicks, and run rAF callbacks.

A long task is any task that holds the main thread for more than 50 ms. Chrome DevTools flags them in red. The INP (Interaction to Next Paint) metric measures directly how long a user's interaction is delayed by long tasks: if a click fires while a 400 ms task is running, INP gets a 400 ms penalty.

Time slicing is the fix: split the heavy loop into chunks and, after each chunk, yield, give the event loop a chance to run other tasks. The primitives, schedules callback as a new task with an explicit priority (, ). Yielding via background lets higher priority work (user input, rendering) jump the queue before you resume., a terser one liner that yields with inherited priority (Chrome 129+). Same idea: gives the browser a task boundary., the classic fallback. Always schedules a new macrotask, but has no priority concept and has a 1 ms minimum clamping.

The tradeoff: chunking adds overhead per yield ( 0.1, 1 ms), so total wall clock time grows slightly. That cost is almost always worth it: an 800 ms blocking task felt terrible; 20 no 40 ms chunked tasks each feel instant, and paint frames fire in between.

Walkthrough.

The demo runs 5 million Math.sqrt iterations, enough to produce a clearly visible freeze. You can run each approach independently.

Heartbeat counter, at the top, a requestAnimationFrame loop increments a counter on every paint frame. When the main thread is free, this ticks every 16 ms (60 fps). When the main thread is blocked, it freezes completely. This is the live proof: watch the counter stop dead during the blocking run and keep ticking throughout the yielded run.

Blocking panel, calls runBlocking, a plain for loop over all 5 M items. The entire loop is a single task. The heartbeat freezes, the page is unresponsive, and any clicks or scrolls during this window are queued (or dropped). After the loop finishes the browser unfreezes and the result appears.

Yielded panel, calls runYielded, which:
Processes 50 000 items (one chunk).
Awaits, this completes the current task and schedules the continuation as a new background priority task, letting higher priority tasks (paint, input) run first.
Repeats until all items are processed.
A progress bar updates after each chunk because the UI can actually paint between chunks. The heartbeat keeps ticking. The page stays interactive.

Stats shown, wall clock time and the maximum per chunk block time. The blocking approach shows one number for both (the whole duration is one block). The yielded approach shows a much smaller per chunk number ( the time to process 50 k items), confirming no single task exceeds the 50 ms budget.

Chunk size matters, 50 k items per chunk is a heuristic chosen to stay under 16 ms (one frame). If your chunks are too large, tasks still go long; too small and the yield overhead dominates. In production, measure with inside the chunk loop and size accordingly.

Tools.
React (useState, useCallback, useRef), drives the side by side panels and progress updates; each setProgress call inside the yield loop causes a re render only because the main thread has returned to the event loop.
scheduler.postTask, the primary yield primitive; use it when you need priority control over resumed work. Available in Chrome 94+, behind a flag or polyfill elsewhere., cleaner sugar for postTask with inherited priority; use it in Chrome 129+ when priority inheritance is what you want (a background task's continuations stay background)., the universal fallback yield; always works, no priority concept, minimum 1 ms delay per yield.
requestAnimationFrame, used here as the "alive" heartbeat; also use it in production when you want to batch DOM mutations to coincide with the browser's paint cycle.
Chrome DevTools becomes Performance panel, record a profile, look for red "Long task" bars in the Main thread track. Click one to see its flame chart. This is the first tool to reach for when INP is high.
DevTools becomes Performance Insights / Interactions track, shows each user interaction alongside the tasks that delayed its response; directly maps to INP.
Chrome DevTools becomes Performance Monitor, live overlay showing JS heap, DOM nodes, and layouts/sec; use it to spot runaway heap growth or layout thrashing during heavy computation.
performance.mark / performance.measure, instrument chunk boundaries to measure actual per chunk duration in production; feed the data to your RUM pipeline to catch regressions.
web vitals library, collects real INP from real users; pair with percentile dashboards (p75, not average) to know whether time slicing improvements are actually landing in the field.
Lighthouse (CLI or DevTools), flags long tasks in the "Avoid long main thread tasks" audit; run in CI to catch regressions before they reach users.


Part 9. Loading Strategy.

Loading strategy.
The browser fetches everything at once, your job is to tell it which resources matter and make the ones that do as small as possible.

Intuition.

Imagine you're moving into a new apartment and a moving truck arrives with everything you own. You need to cook dinner in 30 minutes. You don't unload the truck alphabetically, you rush past the boxes labeled "winter clothes" and "spare books" to grab the pots, a knife, and food first. The kitchen is ready fast even though the truck isn't empty yet.

The browser is the same. It starts parsing your HTML immediately and begins fetching everything it encounters. Left to its own defaults it treats a decorative footer image and your hero image with similar urgency. Loading strategy is you sorting the moving truck: tell the browser which resources unlock the page, get those as small as possible, and push the rest out of the critical path.

Two resources dominate almost every LCP time: the hero image and the body font. Fix both and LCP often drops by several hundred milliseconds, without changing any code logic.

What's actually happening.

When a browser loads a page it goes through a predictable sequence:
TTFB, the first byte of HTML arrives.
Preload scanner, while the main parser is blocked on a script or stylesheet, a second "lookahead" thread scans the raw HTML for, and tags. Resources it finds get queued early, but only if they appear in the static HTML.
FCP (First Contentful Paint), the first text or image is painted. Fonts with (the default) hold text invisible until the font loads, delaying FCP.
LCP (Largest Contentful Paint), the largest image or text block in the viewport is painted. For most marketing pages this is the hero image. LCP is the Core Web Vital that matters most for perceived load speed; Google targets 2.5 s.

Three levers move LCP the most:
Font strategy.

has a descriptor that controls what happens during the font fetch:

swap is the most common production choice: text is readable immediately, the font swaps in when it arrives. Pair with a to start the font fetch during HTML parse rather than waiting for the CSS to be downloaded and parsed, that's often 200, 400 ms earlier.

Subsetting, stripping all Unicode code points your page doesn't use, is the single easiest size reduction. A full Latin + Cyrillic + Greek font can be 150 KB. A subset of just the characters on the page is often under 20 KB.
Hero image strategy.

Format, AVIF is the modern winner: roughly 50% smaller than JPEG at equivalent quality, natively supported in all modern browsers. WebP is the safe fallback ( 35% smaller). Serve AVIF with a WebP fallback using or a CDN content negotiation header.

Responsive images, without srcset + sizes, a mobile visitor at 390px wide downloads the 1200px hero. That's 9 no more pixels than needed. Responsive images require generating multiple sizes at build time (sharp, ImageMagick, Cloudflare Images) and telling the browser which to pick., the browser's default priority for an is low to medium. Setting on the LCP image tells the browser to allocate more bandwidth to it immediately. It's a single attribute addition with a measurable effect.

on the hero is an antipattern. lazy defers loading until the image is near the viewport, which for an above the fold hero means the browser waits for layout before starting the fetch. Use eager (the default) for hero images and lazy only for below the fold images.

CLS, lazy images without explicit width/height (or ) cause layout shift when they load. The browser doesn't reserve space so content jumps. Always set dimensions on elements.

Walkthrough.

The PoC lets you tune four image knobs and three font knobs and watch simulated LCP update in real time.

Image panel:
Format, switches between JPEG, WebP, and AVIF, each reducing the effective payload (AVIF 45% of JPEG, WebP 65%).
loading, eager vs lazy. Setting the hero to lazy adds 300 ms because the fetch is deferred until after layout.
fetchpriority, high removes the browser's default queuing delay; low competes with everything else.
Responsive srcset, toggle to see the smaller payload benefit of serving the right resolution.

Font panel:
font display, switch between block, swap, fallback, and optional. Watch FCP (which is capped by font blocking) respond., fires the font fetch 60+ ms earlier by letting the preload scanner find it before CSS is parsed.
Unicode subset, reduces font payload, which shortens the fetch time even when preloaded.

"Apply all fixes" steps through each change with a 600 ms pause so you watch each metric move individually. The before/after panels show the baseline (all bad defaults) and the fully optimised target side by side.

"Show generated HTML snippet" generates the exact declaration and markup that matches your current settings, showing how the attributes translate to real code.

The LCP delta callout at the bottom tracks how far your current config is from baseline and from the target.

Tools., HTML attribute on that elevates a resource's priority in the browser's fetch scheduler; use it on the LCP image, never on decorative images., starts a font fetch during HTML parse, before CSS is encountered; use in for every font used above the fold., CSS descriptor; prevents FOIT by immediately showing a system font fallback; use it as the default for all body fonts.
srcset + sizes, HTML attributes that let the browser pick the right image resolution for the viewport; use with a build step that generates multiple sizes., HTML attribute that defers off screen image fetches; use on every below the fold image, never on the LCP hero.
Chrome DevTools becomes Network panel, inspect the waterfall to see when the font and hero image fetches start relative to HTML parse; use it to confirm a preload moved a fetch earlier.
Chrome DevTools becomes Performance panel becomes Timings row, shows TTFB, FCP, and LCP markers directly on the timeline; use when measuring the effect of each change.
Lighthouse, run in the Performance tab or CLI; reports LCP, FCP, CLS, and points to the specific element that is the LCP candidate; use before and after any loading strategy change to measure the delta.
WebPageTest, richer waterfall with filmstrip view and multi location testing; use when you need to validate real device + real network performance rather than lab conditions.
Squoosh / sharp / ImageMagick, image compression and resizing tools; use in a build pipeline to generate AVIF + WebP variants at multiple resolutions.
glyphhanger / Google Fonts subsetting API, produce Unicode subset WOFF2 files for only the characters a page uses; use when a font is 30 KB after format conversion.
Chrome DevTools becomes Coverage panel, shows bytes of CSS / JS / font not used on the current page; use to find subsetting opportunities.


Part 10. Flame Chart Profiler.

Flame chart profiler.
The DevTools Performance panel is a time machine for your code: it shows exactly which functions ran, for how long, and why, so you fix the real problem instead of guessing.

Intuition.

Imagine watching a race from a helicopter. You can see every car, every lane change, and which stretch of road causes traffic to back up. That helicopter view is what a flame chart gives you.

The x axis is time. The y axis is the call stack, the function at the bottom called the one above it, which called the one above that. A wide bar means "this function took a long time." A tall stack means "many nested calls before anything returned."

When a bar is wide and near the bottom of the stack, it's your bottleneck, everything above it is blocked waiting. That bar is the hot frame, and it's the only one worth optimizing.

What's actually happening.

Every time you interact with a page, the browser runs a task on the main thread. During that task, the JS engine pushes and pops frames on the call stack. The DevTools Performance panel records a sample of the call stack thousands of times per second and stitches those samples into a flame chart.

Three things make a flame chart readable:
Width = self time + children time. A function that calls five slow helpers will be as wide as all of them combined. Narrow bars are fast; wide bars are expensive.
Hot frames appear as a wide plateau. If a function calls one thing and that thing is the bottleneck, the chart shows a wide bar with one tall child eating most of the width.
Forced layout (reflow) is the silent killer. When JS reads a geometry property (offsetWidth, getBoundingClientRect) after writing a style, the browser must synchronously recalculate layout before it can return the value. This shows as a "Recalculate Style" or "Layout" bar inserted by the browser, not your code, deep inside your call. It's invisible in source but screams in the flame chart.

The fix is always the same: batch reads before writes. One geometry read becomes infinite writes becomes no forced layouts.

Walkthrough.

The PoC runs two versions of the same 800 iteration loop and renders a synthetic flame chart for each, mirroring what DevTools would show.

Run slow version calls slowWork:

Each iteration: one style write (layout invalidated), then one geometry read (browser must synchronously recalculate before returning). 800 forced layouts. The flame chart shows:
A wide slowWork bar at depth 1, outlined in red (hot frame).
A wide child bar, another hot frame.
A wide child bar, the silent killer.

Hover those frames; the tooltip labels them "hot frame" and shows their duration.

Run fast version calls fastWork:

One geometry read up front, then 800 pure math iterations. The flame chart shows fastWork as a narrow bar, as a tiny sliver, and no red outlines. The speedup counter (top right) shows the real time ratio, typically 10, 40 no.

The speedup counter and the before/after frame widths tell the story a flame chart would tell: the slow version's main thread task was dominated by forced layouts; the fast version barely touches the renderer.

Hover any bar in either chart to see the frame name, duration, and whether it was flagged as hot. Frames at depth 2 (browser inserted work) are the ones you'd look for in a real DevTools recording.

Tools.
Chrome DevTools becomes Performance panel, record any interaction; the flame chart appears in the "Main" track. Use it whenever a click or keystroke feels slow; it pinpoints the hot frame in seconds.
"Bottom Up" and "Call Tree" tabs, in DevTools, flip to these after recording to rank functions by self time (Bottom Up) or total time (Call Tree). Use when the flame chart is too dense to scan visually.
"Long Tasks" marker, any task over 50 ms gets a red corner flag in the Performance panel. Use it as a fast scan before diving into the flame chart., high resolution timer in JS; use to instrument a suspect function and log its wall clock duration without opening DevTools.
/, add named markers that appear as annotations in the flame chart; use when you want to highlight the exact span your code owns vs browser inserted work.
requestAnimationFrame (rAF), schedule work to run at the top of the next frame, before style/layout; use it to defer writes safely when you can't batch all reads up front.
FastDOM / manual read write batching, library and pattern for queuing reads and writes separately; use in large codebases where call sites are scattered and manual batching is error prone.
Lighthouse becomes "Avoid large layout shifts" / "Minimize main thread work", lab mode audit that flags forced layout patterns before you open the Performance panel; use in CI as a regression gate.
PerformanceObserver with longtask type, runtime API that fires a callback whenever a long task ( 50 ms) runs; use in production RUM to catch layout thrash that only appears under real user data.


Part 11. Layer Explosion.

Layer explosion demo.
The browser renders by compositing stacked GPU layers, promoting too many elements wastes VRAM and can hurt performance as badly as painting everything from scratch.

Intuition.

Imagine a theatrical lighting rig. Each independent spotlight on stage is controlled directly from the booth, no painter has to re color the stage floor. That's a compositor layer: the GPU moves and blends it without touching the CPU. It sounds purely good, until the lighting team starts treating every prop and actor as its own spotlight with its own dimmer circuit. Suddenly the booth has 400 sliders to juggle, each consuming power and wiring. The stage still looks fine, but the rig is bloated and fragile. That's layer explosion.

What's actually happening.

Every pixel you see goes through the rendering pipeline: JavaScript becomes Style becomes Layout becomes Paint becomes Composite. The last step, composite, runs on a separate GPU thread and can happen at 60fps even while the main thread is busy, because it is just blending textures the GPU already holds.

Layer promotion is the mechanism that lets an element be handled entirely by the GPU thread on transform/opacity changes, skipping Layout and Paint:
(or opacity) signals to the browser: "this element will animate, bake it into its own texture now."
A CSS transform or opacity change on a promoted element never triggers reflow or repaint; the GPU thread composites the existing texture at a new position or alpha.
This is why animates smoothly even under heavy JS load, it never touches the main thread during the frame.

The cost: each compositor layer is a texture that lives in GPU memory (VRAM). For a 1920 no 1080 element at RGBA (4 bytes/pixel) that's 8 MB. Multiply by 200 careless declarations and you've exhausted mobile VRAM. The browser then has to evict and re upload textures mid scroll, exactly the jank you were trying to avoid.

Layer promotion triggers (not just ):
transform / opacity CSS properties being animated
or
filter,
3D transforms, the old "GPU hack"
Having a descendant that has its own layer (layer squashing prevents most of this)

What doesn't promote: top/left/width/height/, these require Layout or Paint and must run on the main thread.

CI perf budget: just like bundle size budgets, teams enforce a max layer count and memory ceiling as a CI check so that a new on a shared card component doesn't silently multiply across 300 product cards.

Walkthrough.

The demo simulates a page's elements as cards, each promotable independently.

Default state, all 7 elements are unpromoted. The pipeline panel shows all five stages lit (Layout, Paint, Composite all active). Layer count = 1 (only the root layer). VRAM estimate is minimal.

Promoting a single element, click "promote" on, say, "Hero image". Layer count goes to 2. The pipeline panel dims Layout and Paint: the hero's transform/opacity animations now bypass the main thread entirely. VRAM ticks up by the per tile cost.

Promote all (layer explosion), click the amber button. Every element becomes its own GPU layer. Layer count jumps to 8. VRAM shoots up. The pipeline stages show Composite only, which looks like a win, until you notice the VRAM number. On a mid range mobile GPU this is already a problem; at 50+ promoted elements it's catastrophic.

Run CI budget check, click the green button. The check compares current layer count and VRAM against the declared budgets. With everything promoted the check fails and shows a red FAILED banner with the violated rule. Reset, promote only the animated elements, re run, the banner turns green.

Pipeline panel tracks the correct stages for the current state: if any element is promoted and the rest are not, the "skip" message is accurate only for the promoted ones. In a real browser, the compositor thread handles promoted elements independently; Layout/Paint still runs for the unpromoted ones.

Layer stack visualisation (bottom right) draws a stacked representation, one strip per layer, so you can feel the depth physically. Up to 12 are shown; overflow is counted.

Tools.
Chrome DevTools becomes Layers panel, the real version of this demo's layer stack. Open it via More tools becomes Layers. Every colored box is a compositor layer; hover for memory cost. Use it when scroll or animation jank survives JS profiling.
Chrome DevTools becomes Performance panel becomes "Enable advanced paint instrumentation", records which frames triggered Paint vs Composite only. The green "Composite Layers" bar at the top of the main thread track shows compositor work; purple "Paint" bars show CPU rasterization. Use when you need proof that is actually saving paints.
/, the CSS properties that promote an element. Use only on elements you know will animate; remove after the animation ends if you can.
/, the legacy "GPU hack" for browsers that don't honor. Avoidable today except for targeting very old browsers.
Chrome DevTools becomes Rendering becomes Layer borders, overlays color coded borders on every compositor layer in the live page. Green = tiled layer (rasterized in chunks), orange = composited layer. Flip it on and scroll to spot accidental layer explosion in production.
Chrome DevTools becomes Rendering becomes Paint flashing, highlights in green every region that is repainted on each frame. If large static areas flash on scroll, something is bypassing the compositor. Use before reaching for to confirm a paint problem actually exists.
Lighthouse, "Avoid non composited animations", the audit that catches top/left animations that should be transform. It runs in CI via and can enforce this as a blocking check.
/ bundlesize pattern for layer budgets, there is no native CLI flag for layer count in 2025, but you can instrument a Puppeteer/Playwright script that calls (which includes LayoutCount) or uses the Chrome DevTools Protocol LayerTree.compositingReasons to count layers and fail a CI step when the budget is exceeded.
Chrome DevTools becomes Memory becomes Heap snapshot, not directly for layers, but useful when GPU memory pressure is causing texture eviction: look for large HTMLCanvasElement or off screen Image objects holding raster data.


Part 12. Rum Inp Memory Leak.

RUM, INP percentiles & memory leaks.
Real User Monitoring tells you what real users experience, not what your laptop experienced in a clean Chrome tab, and the right percentile is everything; SPA memory leaks are the silent drain that degrades that experience over a session.

Intuition.

RUM and percentiles: Imagine you run a restaurant and you want to know how long customers wait for food. You could time a thousand tables and compute the average, but if 1 in 4 customers waited 45 minutes while everyone else waited 10, the average of 18 minutes hides a disaster. The p75 (75th percentile) tells you: "what's the wait time at which 75% of customers were already served?" That's the number that captures whether your typical user had a good experience, without the long tail pulling the honest answer away.

Google uses the p75 of INP across real visits as the official Core Web Vitals threshold. The mean would be gamed by a few lightning fast bot visits; p75 can't be.

Memory leaks: Picture a hotel where each guest gets a room key card. When they check out, the front desk marks the room "available", but a broken script keeps a photocopy of every key card ever issued in a filing cabinet. The room is never re occupied, the cabinet fills up, and eventually the hotel runs out of rooms. That filing cabinet is a global Map holding strong references to detached DOM nodes; the GC is the hotel's room recycling process, which can't run because the Map still "holds the key."

What's actually happening.

INP and why percentiles matter.

Interaction to Next Paint (INP) is the Core Web Vitals metric that replaced FID in 2024. It measures the worst interaction latency during a page visit: from the moment a user taps, clicks, or presses a key until the browser paints the visual response. The breakdown:
Input delay, how long the main thread was busy before even starting to handle the event (long tasks are the culprit).
Processing time, your event handler running.
Presentation delay, time for the browser to commit the paint.

Because INP is measured per visit (worst interaction of the session), you aggregate across thousands of visits and report the p75, the value at or below which 75% of visits fall. The thresholds: ≤ 200 ms is Good, ≤ 500 ms is Needs Improvement, 500 ms is Poor.

Field data vs lab data:
Lab (Lighthouse, WebPageTest): you control the device, network, and script of interactions. Repeatable, great for catching regressions in CI. Doesn't reflect real users.
Field (CrUX, your own RUM): real devices, real connections, real interaction patterns. Non deterministic and can't be reproduced, but it's the truth. CrUX is Google's aggregated field dataset; your own RUM is faster and can be segmented (by country, device class, user cohort).

Third party audit: Scripts you don't control (ads, analytics, A/B test SDKs, chat widgets) run on your main thread. They cause long tasks that inflate input delay. A good RUM setup includes PerformanceObserver on longtask entries so you can attribute slow interactions to a specific third party origin via the PerformanceResourceTiming initiator.

SPA memory leaks.

Modern SPAs never do a full page reload between routes, the JavaScript heap accumulates across the entire session. The most common leak pattern: a global collection holds a strong reference to DOM nodes that have been unmounted.

When a node is removed from the document (, framework unmount), the GC can collect it, but only if nothing else holds a reference. A global Map, a closure captured by an event listener, a framework store, or even a DevTools console variable (!) can keep the node alive.

Detached DOM nodes are nodes that exist in the JavaScript heap but are not attached to the live document tree. They show up in a DevTools heap snapshot under the "Detached" filter. To find the leak:
Open DevTools becomes Memory tab.
Take a baseline snapshot.
Perform the leaky action N times (navigate, open modal, etc.).
Take a second snapshot and select "Comparison" view.
Sort by "Delta", nodes that grew are candidates. Filter by "Detached HTMLElement".
Click a node to see its retaining path, the chain of references keeping it alive.

The fix: Use WeakRef (or WeakMap) for caches that map keys to DOM nodes. A WeakRef doesn't prevent GC; if the node has no other strong references, it's collected, and returns undefined on the next access.

Walkthrough.

The demo has two tabs.

Tab 1, RUM & INP percentiles.

Click "Stream RUM" to start a simulated firehose of interaction timings (one sample every 600 ms). Each sample has a realistic distribution: 60% fast (40, 140 ms), 25% medium (150, 350 ms), 15% slow outliers (400, 1000 ms), matching real world INP shapes where most interactions are fine but a tail is not.

The scoreboard shows four values live:
p50, half of users saw this or better.
p75 INP, the official CWV metric, highlighted with the Good / Needs Improvement / Poor color rating.
p95, the tail; important for SLA monitoring, but not the CWV threshold.
Mean, shown to contrast: watch it stay lower than p75 while the "poor" interactions accumulate.

The histogram shows the five INP buckets (0, 100, 100, 200, 200, 300, 300, 500, 500+). The bucket containing your current p75 turns amber so you can see where the distribution is centered.

"One interaction" adds a single sample so you can study individual data points without the stream.

The key lesson: if you only watched the mean, you'd declare victory while 25% of users experience an interaction over 500 ms.

Tab 2, Memory leak + heap snapshot.

Toggle between Leaking (global Map) and Fixed (WeakRef cache). Then click "Navigate" several times to simulate SPA route transitions.

In Leaking mode, each navigation adds two detached DOM nodes  to the heap, they're unmounted from the document but the global routeCache Map keeps a strong reference. After 3+ navigations, a red callout appears explaining the retaining path. Click "Heap snapshot" to see the simulated snapshot: detached nodes highlighted in red, showing their label and byte size. The total detached bytes grow unboundedly.

In Fixed mode, the same navigation cycle uses WeakRef. Old nodes are not retained by the cache; the heap stays flat. The snapshot shows only live, attached nodes. After 3+ navigations, a green callout confirms no leak.

The code snippet above each simulation shows the exact before/after change, the only diff is becomes.

Tools.
PerformanceObserver + event entry type, the browser API that measures real INP. Fires after the browser paints following an interaction. Use it in your own RUM script.
navigator.sendBeacon, the right way to ship RUM data. Unlike fetch, it survives page unload and doesn't block navigation. Use it in visibilitychange / pagehide handlers.
Chrome CrUX (Chrome UX Report), Google's field dataset, updated monthly, query via BigQuery or PageSpeed Insights API. Use it to understand your p75 INP across the real Chrome population, segmented by country or device.
library (Google), gives you a production ready INP measurement with correct attribution, including the interaction target and type. Use in every production app.
DevTools becomes Performance panel, record an interaction and read the flame chart: input delay is the gap before the event handler fires; long tasks show as red bordered bars on the main thread. Use it to find what is causing input delay (a third party script, a layout recalc, a React render).
DevTools becomes Memory becomes Heap snapshot, take two snapshots and diff them to find detached nodes. Use "Retainers" panel to trace the exact reference chain holding a leaked node. The most powerful tool for diagnosing SPA leaks.
DevTools becomes Memory becomes Allocation instrumentation on timeline, records allocations in real time as you interact; shows which call stacks allocated memory that was never freed. Use when heap snapshots show growth but the retaining path isn't obvious.
WeakRef / WeakMap, JS language primitives for GC safe references. WeakMap keys are weak (perfect for DOM node keyed side channel data); WeakRef wraps any object with a that returns undefined after GC. Use when your cache should not prevent collection.
FinalizationRegistry, lets you register a cleanup callback that fires after a WeakRef target is collected. Use to evict stale map entries or log when a node is GC'd in development.
Lighthouse (lab), automated lab audit scoring INP via synthetic interaction injection. Use in CI as a regression gate; understand it reflects lab conditions, not your p75 field INP.
WebPageTest, richer lab environment with filmstrip, waterfall, and custom scripting. Use when Lighthouse doesn't give enough detail about the loading sequence contributing to INP.


Part 13. Perf Budget Regression.

Performance budgets & regression CI.
A perf budget is a promise your team makes to users, and a CI gate is how you keep it. Together they turn "we care about performance" from a value into a verifiable constraint.

Intuition.

Think about how a finance team controls spending. They don't wait until the end of the year and then panic about overspend, they set a budget upfront, track every purchase against it, and get an alert the moment someone goes over. A PR that ships a 150 kB unshaken import or a slow third party script is exactly like an unexpected purchase: if nobody checks at the time, the damage compounds silently until the next audit.

Performance budgets work the same way: you define the numbers that matter (page load speed, bundle size, interactivity), set a threshold for each, and run a check on every PR. A bot posts the scorecard as a comment, green means no regression, red means the PR is blocked until fixed.

What's actually happening.

Budgets are just numbers: maximum allowed values for metrics that correlate with user experience and business outcomes.

The metrics that matter most in 2025 align with Google's Core Web Vitals, the field metrics that actually move rankings and conversions:
LCP (Largest Contentful Paint), how quickly the page's biggest visible element loads. Good: ≤ 2500 ms (p75). Poor LCP is usually caused by slow server responses, render blocking resources, or unoptimized images.
INP (Interaction to Next Paint), how responsive the page feels to user input. Good: ≤ 200 ms (p75). Poor INP means long tasks on the main thread are delaying visual feedback.
CLS (Cumulative Layout Shift), how much content moves around unexpectedly. Good: ≤ 0.1. Caused by images/ads without reserved dimensions, late injected content.
TBT (Total Blocking Time), a lab proxy for INP; measures how long the main thread is blocked by long tasks ( 50 ms each) between FCP and TTI. Good: ≤ 300 ms.
JS bundle size, a strong leading indicator: every kB you ship is kB the browser must download, parse, and compile before your app can respond to input.

The CI loop:
When a PR is opened, CI builds both the main branch (baseline) and the PR branch (head).
Each build is measured, in practice via Lighthouse CI, Playwright +, or Calibre/SpeedCurve collecting real synthetic runs.
A bot script diffs every metric against its budget: if, it's a fail (the required check blocks merge); if, it's a warn (comment posted, merge still possible); otherwise it passes.
The scorecard comment stays updated on every new push so the author always sees the latest numbers.

Why p75, not median? Because the median hides the long tail. If your LCP p75 is 2.5 s, half your users are over 2.5 s, that's real users with slow phones or bad connections. Averages and medians let you feel good while your slowest users are suffering.

Tying to business metrics is what makes the budget credible. Every 100 ms of LCP improvement correlates with a measurable conversion lift (Amazon's famous 1% per 100 ms claim, and many others like it). When an eng lead can say "this regression would cost us roughly X transactions/day," the budget stops being an arbitrary tech rule and becomes a business decision.

Walkthrough.

The PoC simulates the bot comment a CI job would post on a GitHub PR. Pick one of four scenarios:

Clean PR, head measurements are within 1% of baseline, all well under budget. Every row is green. The PR can merge immediately.

Perf regression, the head branch has a ballooned bundle (an unshaken import), elevated LCP, and TBT over budget. The bot posts a red "merge blocked" banner. The LCP row shows, the bundle row shows, both failing their thresholds. The author must fix before merge.

Perf win, a lazy load + font preload pass cut LCP by 350 ms. The delta column shows green downward trend arrows. The bot celebrates the improvement, which makes the incentive clear: the bot isn't just a cop, it's also a scoreboard.

Mixed result, a new feature improved INP (better interaction chunking) but added a new library that pushed the bundle past its threshold. One fail among otherwise passing metrics produces a warning. The team can choose to raise the bundle budget with a deliberate policy decision, or trim the library, but they have to make that call consciously.

Each run increments the PR number to mimic the CI webhook firing on a new push.

The budget policy panel at the bottom shows the org wide thresholds at a glance. In a real system this config lives in a in the repo root, committed and code reviewed like any other policy.

Threshold math: = fail; = warn. The 5% overage tolerance prevents noise from synthetic measurement variance triggering false failures. The 90% warn zone flags "you're approaching the limit" before you hit it, useful for trending in the right direction even before you breach.

Tools.
React (state), drives the scenario selector and bot comment render; the structured data model (MetricResult, PRRun) mirrors what a real CI script would produce as JSON.
Framer Motion, row entrance animations and panel transitions make the delta changes easy to see at a glance; use for any UI where you need to direct attention to new values.
Lighthouse CI (lhci), the standard tool for running Lighthouse in CI and asserting budgets; collects scores, applies your lighthouserc.json budget file and exits non zero on failure.
JS library, reports CWV from real browsers in the field; the RUM counterpart to Lighthouse's lab measurements. Use in your app's entry point to beacon p75 values to your analytics.
Calibre / SpeedCurve / Treo, SaaS perf monitoring that runs synthetic tests on a schedule, tracks trends over time, and can post PR comments natively; use when you want managed infra rather than DIY CI scripts.
Bundlewatch / bundlesize, lightweight CI tools that assert JS/CSS asset sizes against a config; the simplest starting point if LCP/INP measurement is too noisy to start with.
Chrome DevTools becomes Performance panel, flame chart for diagnosing why TBT or INP is high; find the long task, identify the culprit function, fix, verify the delta.
DevTools becomes Network panel, waterfall for diagnosing LCP: look for render blocking scripts, late discovered LCP images, and TTFB; use with throttling (Slow 4G) to reproduce real mobile conditions.
performance.mark / performance.measure, instrument your own code with User Timing marks so they appear in the Performance panel and in Lighthouse traces; use to attribute long tasks to specific features.
GitHub Actions required status checks, in your branch protection rules, mark the check as required; this enforces the budget as a hard gate with no bypass path (absent an admin override and a paper trail).


Part 14. Edge Streaming Cwv.

Edge streaming CWV simulator.
The highest leverage rendering decision you make is not a framework choice, it is where and when HTML arrives in the browser, and how much JavaScript the browser must run before a user can see or touch anything.

Intuition.

Think of a restaurant with a kitchen at varying distances. CSR is ordering a fully custom meal: the waiter hands you an empty plate (blank HTML) and you wait for every ingredient to arrive before cooking starts in front of you (the JS bundle runs in your browser). Full SSR is food that is cooked at a central kitchen, then trucked to you, arrives ready, but the truck trip (TTFB) is long. Streaming SSR is a food truck that drives to your neighborhood and starts serving appetizers the moment it arrives while the main course is still being plated. Islands is a vending machine next to your desk, the HTML is pre made and cached at the edge, and only the tiny interactive bits (a date picker, a cart counter) need a power connection (JS).

Core Web Vitals (CWV) are the ruler that measures which restaurant actually fed you fastest.

What's actually happening.

Every millisecond from a user's click to "page is usable" is a pipeline:
DNS + TCP + TLS, the network round trip before a single byte of your page arrives.
TTFB (Time to First Byte), how long until the server sends the first response byte. Includes server think time (rendering, data fetches) and network latency.
FCP (First Contentful Paint), when the browser first paints any text or image. Requires HTML + CSS; blocked if JS is render blocking.
LCP (Largest Contentful Paint), when the most visible element (usually a hero image or headline) is painted. Google's primary loading metric. Target: ≤ 2500 ms at p75.
INP (Interaction to Next Paint), the latency from a user gesture to the next frame. Dominated by long tasks on the main thread; hydration is the biggest culprit. Target: ≤ 200 ms.
CLS (Cumulative Layout Shift), total unexpected layout movement. Caused by content injected after initial paint (CSR especially). Target: ≤ 0.1.

Why rendering strategy drives all of these:
CSR ships empty HTML. FCP is gated behind download + parse + execute. On a 3G connection with a 180 KB JS bundle, that is easily 4, 6 s. LCP is even later because the hero image URL lives inside JS. INP is poor because the full bundle creates long tasks. CLS is terrible because content is injected after the blank page paints.
Full SSR sends pre rendered HTML from the origin server. FCP and LCP improve sharply because the browser has content immediately after CSS. The problem: server render time adds directly to TTFB, and the full JS bundle still ships for hydration, creating a long task that blocks INP.
Streaming SSR solves the TTFB problem by flushing the page shell instantly (no blocking wait for data) and streaming content chunks as boundaries resolve. Selective hydration means only the interactive components hydrate eagerly, INP drops because the main thread is not held up by hydrating the entire page at once.
Islands architecture takes it further: HTML is generated at build time and served from a CDN co located near the user (RTT 5, 20 ms vs 150, 400 ms from the origin). TTFB is near zero. The JS payload is tiny because static content ships zero JS. INP and CLS are excellent by default. The constraint: content must be static or fetched client side within each island.

Edge delivery amplifies all strategies. CDN proximity cuts RTT from 150, 400 ms to 5, 20 ms. For Islands and Streaming SSR (where the shell is cacheable), edge delivery collapses TTFB completely. For CSR and full SSR (which require origin compute), the edge does not help TTFB but does accelerate subsequent asset delivery.

Walkthrough.

The simulator has two controls and one action:

Rendering strategy, pick one of the four modes. Each produces a structurally accurate model of how that strategy delivers bytes to the browser:
CSR, blank HTML, then JS bundle, then render. Watch TTFB look fine but FCP/LCP crater on slow networks.
Full SSR, pre rendered HTML, higher TTFB, large JS for hydration. FCP and LCP both improve, INP stays poor.
Streaming SSR, shell flushed immediately, second chunk after server data resolves, selective hydration. All five metrics land in the green on good networks.
Islands, CDN cached static HTML, minimal JS. Even on slow 3G the TTFB is near zero; LCP is gated only on image download.

Network / delivery, pick 4G (40 ms RTT), 3G (150 ms), Slow 3G (400 ms), or Edge CDN (10 ms RTT, very high bandwidth). The network is the multiplier on every transfer. Slow 3G is the stress test: CSR becomes essentially unusable (LCP 8 s), while Islands stays well within budget.

Run simulation, triggers a brief animated progress bar, then reveals:
CWV scorecards, each of TTFB, FCP, LCP, INP, CLS with its computed value, color coded to Google's thresholds (green = good, amber = needs improvement, red = poor).
Overall grade, pass/fail at a glance.
Loading timeline, ordered events with their time from start in milliseconds, colored by type (network, parse, render, hydrate). The indentation encodes relative timing, so you see how far out LCP lands compared to TTFB.
Strategy note, a plain language explanation of the mode's specific tradeoffs and the key constraint to watch for.

The key insight the simulator drives home: streaming SSR and islands are not just implementation details, they are architectural decisions that determine whether you can hit CWV budgets at all on the networks your real users are on. A CSR app with a 180 KB JS bundle cannot pass LCP on 3G no matter how much you optimize images. The only fix is a different rendering strategy.

Tools.
React (useState, useCallback), drives the simulation state and animates results; the simulation itself is a pure function so the same model runs in tests or CI.
Framer Motion (AnimatePresence, motion.div), animates timeline events appearing sequentially and the results panel sliding in; use it whenever you need physics aware layout transitions without writing keyframes.
Chrome DevTools becomes Performance panel, the real world counterpart of this simulator; record a page load and read the waterfall to find where TTFB ends, when FCP fires, and which task blocks INP. Use it to validate that your rendering strategy change actually moved the needle.
Chrome DevTools becomes Network panel (throttling), set "Slow 3G" or "Fast 3G" to reproduce what users on mobile data see; always profile with throttling enabled, never on a dev laptop's native connection.
Lighthouse (lab), automated CWV audit in DevTools or CI; use it for before/after comparison when changing rendering strategy.
library, measures real CWV in page and sends them to your analytics backend. The field equivalent of Lighthouse.
Chrome User Experience Report (CrUX), Google's 28 day rolling p75 field data per URL; the source of truth for search ranking. Accessible via PageSpeed Insights API or BigQuery. Use it to verify that your lab improvements show up in field data at the p75 percentile, not just p50.
React DevTools becomes Profiler, shows which components hydrate and how long each takes; pinpoints the hydration long task that is killing INP.
PerformanceObserver API, browser API to measure LCP, CLS, and INP in production. The primitive that wraps. Use directly when you need a custom aggregation pipeline.
Edge runtimes (Cloudflare Workers, Vercel Edge, Fastly Compute), the delivery layer that makes Islands and cacheable streaming shells truly low TTFB; the edge node runs physically closer to users than any origin server can be.
Astro / Next.js App Router / Qwik, the frameworks that operationalize islands, streaming SSR, and resumability respectively; each enforces the architectural constraints the simulator models.


Part 15. Debug.

Browser Performance: Debugging at Staff Level.
Performance bugs are rarely where the symptom is, the slow paint is downstream of a blocking resource you didn't notice, the laggy click is a task that started before the click, the jump is an element that loaded fine but shoved another one, and the worst offender runs on a machine and a network nothing like yours. This is the playbook for finding the cause fast, cornering the classic nightmares, and knowing when to stop root causing and stabilize.

The thing that makes browser performance debugging distinct is the distance between what the user feels and what caused it, multiplied by the fact that your development environment systematically hides the bug. A fast laptop on fast wifi with a warm cache and no third party ads is the one environment where most performance defects don't reproduce. So staff debugging in this domain starts from a discipline juniors skip: trust the field over your eyes, reproduce under throttling before you theorize, and route each symptom to the pipeline stage that produces it before you open a single panel.

How this layer fails.

Browser performance failures aren't generic crashes, they cluster into a handful of shapes you should be able to name on sight, each tied to a specific stage of the load or render pipeline:
Unsized media layout shift. An image, ad, banner, or web font loads after surrounding content has already painted, and because no space was reserved, everything below jumps down. Symptom: content that visibly reflows a beat after it appears; a CLS that's fine on your warm cache machine and terrible on a cold slow load.
Long task input delay. A synchronous block of JavaScript holds the main thread for hundreds of milliseconds, and any click, tap, or keypress during that window waits for it to finish before the browser can even start responding. Symptom: taps that feel dead, then everything happens at once; a failing INP with high input delay.
Render blocking critical path. A large or slow stylesheet or a synchronous script sits between the browser and first paint, so nothing shows until it resolves. Symptom: a long blank/white period, a late LCP, a Lighthouse "eliminate render blocking resources" flag.
Forced synchronous layout (layout thrashing). JS writes a style, then reads a geometry property (offsetWidth, getBoundingClientRect) before the next natural repaint, forcing the browser to recompute layout synchronously mid script, and in a loop, once per iteration. Symptom: jank with no obvious heavy function; a flame chart full of browser inserted "Layout" bars nested inside your own call.
Layer explosion / VRAM thrash. So many elements get promoted to their own GPU compositor layer (usually via careless ) that aggregate texture memory exhausts mobile VRAM, forcing eviction and re upload mid scroll. Symptom: scroll jank that's worse after someone "optimized" it by adding everywhere.
SPA memory leak / detached nodes. A single page app never fully reloads, so a global collection or a leftover listener retains DOM nodes and state across an entire session and the heap climbs without bound. Symptom: the tab is fine on load and molten after an hour; the fix is invisible in any single moment tool.
The third party tax. An ad SDK, chat widget, analytics beacon, or A/B test script runs long tasks on your main thread and inflates your interactions' input delay. Symptom: INP failures with no matching long task in your own code.
Hydration cliff. A server rendered page paints real content fast (great LCP) but is dead to input while the full JS bundle hydrates the whole tree as one blocking task (terrible INP). Symptom: a page that looks ready but ignores clicks for a second or two, reproducing only in the production build.
Field vs lab divergence. Everything is green in Lighthouse and red in CrUX. Symptom: no reproducible local problem, but real p75 metrics are failing, the most disorienting shape until you internalize that lab ≠ field.
Architectural ceiling. A CSR app shipping a large JS bundle cannot meet an LCP budget on a slow connection no matter how you tune images or fonts, because the bottleneck sits upstream of every asset level fix. Symptom: you've optimized everything and the number won't move on slow 3G.

The triage sequence, the first 15 minutes.

Order matters because each step cheaply rules out a whole class, and, crucially, prevents the most expensive mistake in this domain: debugging a bug that doesn't reproduce in the environment you're standing in.
Go to the field first, confirm the bug is real and locate it at p75. Open CrUX/RUM before you touch a panel. Which specific CWV is failing (LCP, INP, or CLS), at p75, and in which segment (device class, connection, country, route)? This does two things: it stops you chasing a lab ghost that no user hits, and it hands you the conditions under which the bug does reproduce. A "slow page" with green field data is a different investigation than a red p75 on mobile.
2. Reproduce under the field's conditions, not yours. Throttle CPU (4, 6 no slowdown) and network to a slow preset, disable cache, and if the field pointed at mobile, emulate it. Most performance bugs are simply invisible at desktop speed, reproducing under throttle is what makes them appear at all. If it won't reproduce even throttled, suspect a third party, a specific ad fill, or a warm vs cold cache difference, and reach for WebPageTest from a real device.
3. Route the symptom to a pipeline stage, this picks your tool. LCP becomes loading and critical path (Network panel). INP becomes main thread tasks (Performance panel, Interactions track). CLS becomes layout (Rendering panel, Layout Shift Regions). This one mental step prevents the classic waste of opening the flame chart for a loading bug or the Network panel for a jank bug.
4. Record exactly one thing. One cold throttled load or one slow interaction, never "the app." Read the relevant lane: the LCP marker and the waterfall for loading, the Interactions track's input delay/processing/presentation split for INP, the layout shift markers for CLS. A recording of one gesture is legible; a recording of thirty seconds is noise.
5. Only now open the code. By this point you know the metric, the segment, the pipeline stage, and the specific element or task. You're editing with an address, not a theory.

The why of this order: the field check prevents the single most common wasted hour (optimizing something no user experiences); throttling is what makes the bug exist on your machine at all; stage routing prevents opening the wrong panel; single gesture recording keeps the evidence readable. Every step is cheaper than the one after it and eliminates a larger class.

Localizing the fault, cutting the search space in half.
Binary search the critical path. For a bad LCP, the question is "what must finish before the LCP element can paint?" In the Network waterfall, halve the render blocking set, defer or async half the scripts, inline or split half the CSS, and watch whether first paint moves. The half that moves it contains the blocker.
Bisect the long task in the flame chart. Find the hot frame (wide and low), then collapse its call subtree and look at which child subtree owns most of the width. Half the stack at a time until a single function owns the self time. That's your task to slice (Level 4) or your forced layout to batch (Level 6).
Bisect first party vs. third party. Use the Network panel's request blocking to block the suspect third party origins and re measure. If INP or LCP recovers with the ad/chat/analytics origin blocked, you've proven the tax is external, which changes the fix from "optimize my code" to "defer, sandbox, or evict the vendor."
Bisect CLS by region, then by time. Layout Shift Regions names which element moved; then walk up the DOM from it to find what loaded late above it without reserved space. The shift victim is never the cause, the cause is always the unsized thing higher on the page that pushed it.
Bisect the layer set. In the Layers panel, read the compositing reason for each layer and toggle off on half your suspects. When the layer count and VRAM estimate drop and the scroll jank clears, the removed half held the offender. Promote back only the genuinely animated elements.
Bisect the leak with three snapshots. Snapshot, run the suspect cycle N times, snapshot, compare by delta, filter to Detached, follow the retainer path. This is the bisection, it isolates precisely what survives a cycle that should have freed it.
Bisect architecture vs. asset. The decisive cut for a stubborn LCP: if no asset level change (format, size, preload, fetchpriority) moves the number under a slow connection profile, the bottleneck is upstream, bundle download/parse/execute before content exists, and the only real lever is a rendering architecture change (Level 10). Proving asset fixes can't help is how you justify the expensive fix.

The hard bugs.
The field only regression (green lab, red field). Lighthouse says 98; CrUX says a quarter of mobile users fail INP. It's a heisenbug because your machine and network never reproduce it, the very conditions that expose it (mid tier CPU, slow radio, real third party fill, cold cache) are the ones absent from your dev setup. Corner it by becoming the failing segment: read CrUX split by device and connection to find who's affected, pull the attribution to get the exact element or interaction, then reproduce that one interaction under matching CPU/network throttle. The fix is downstream of reproducing it at all, which is the whole battle here.
The intermittent CLS from late async content. A banner, ad, or font swaps in after paint and shoves the article down, but only sometimes, because on a warm cache or fast connection the content arrives before the surrounding layout paints and no shift occurs. Every static demo and every fast machine test passes. Corner it by forcing the failing conditions: throttle hard, disable cache, and turn on Layout Shift Regions so the shift flashes visibly; confirm the exact frame with a WebPageTest filmstrip. The fix is always the same discipline, reserve the space up front with or explicit width/height (Level 2), but the hard part is catching a shift that hides whenever timing is favorable.
The third party long task tax. Your INP is failing, your own code has no long task, and the culprit is a chat widget or A/B SDK holding the main thread when users try to interact. It's invisible in your source and your unit tests. Corner it by attributing long tasks to their initiating script, the Long Animation Frames capability or a longtask observer cross referenced to resource timing names the origin, then prove causation with request blocking: block the origin, watch INP recover. The fix is rarely "optimize your handler"; it's deferring, lazy loading on interaction, sandboxing in a worker/iframe, or negotiating the vendor out.
The forced synchronous layout thrash. A loop that writes a style and then reads geometry recomputes layout on every iteration, hundreds of forced layouts your source code doesn't visibly contain. It's a nightmare because reading the code tells you nothing; the cost is inserted by the browser, not written by you. Corner it in the flame chart, where it appears as wide "Recalculate Style"/"Layout" bars nested inside your function, one per iteration. The fix is a single discipline: batch every geometry read up front, then do every write afterward, read then write, never interleaved (Level 6).
The hydration INP cliff. Server rendered HTML paints real content fast, so LCP looks great and everyone declares victory, but the page is unresponsive while the entire component tree hydrates as one blocking task, so early clicks are swallowed. It reproduces only in the production/SSR build, not the dev client, which makes it easy to ship. Corner it by recording the first few seconds in the Performance panel and watching the Interactions track: an interaction landing during hydration shows enormous input delay against a giant hydration long task. The fix is architectural, selective/partial hydration or islands so the main thread isn't held hostage hydrating the whole page at once (Level 10).

False trails.

These symptoms reliably point people at the wrong cause:
"Lighthouse scored 98, so performance is fine." Lighthouse is a lab tool that can't measure INP at all (it substitutes TBT) and runs one cold synthetic load. A great score coexists comfortably with a failing field p75. The alarm that matters comes from CrUX, not the lab number.
"The bundle is small, so JavaScript isn't the problem." Download size is one cost; parse, compile, execute, and hydration are others. A small bundle that runs one big synchronous task on boot still tanks INP. Chase main thread time, not payload bytes.
"CLS is caused by the element that jumped." No, it's caused by whatever loaded late above it without reserved space. The element that moved is the victim; the unsized loader higher on the page is the perpetrator. Fixing the victim does nothing.
"It repaints/reflows a lot, so that's my perf bug." Reflow and repaint are normal and constant by design. Only forced synchronous layout in a hot loop, or a genuinely oversized layout, costs real time. Confirm duration in a recording before you touch anything, the mere fact of a reflow is not a defect.
"Memory went up, so it's a leak." Heaps grow and the GC sawtooths; a single upward reading is just normal allocation between collections. Only repeated, unrecovered growth across identical cycles (the three snapshot delta) is a leak. One tall snapshot proves nothing.
" fixed my jank, so add it everywhere." Over promotion is exactly how you cause layer explosion and make scroll jank worse under VRAM pressure. At scale the fix is fewer deliberate layers, not more, promote only what genuinely animates.
"INP is bad, so I need to optimize my handler." Often the cost is input delay from a task that ran before the click ever reached your handler, a third party script or hydration, not your handler's own processing time. Decompose INP into its three phases first; optimizing processing time when the problem is input delay buys nothing.

When to stop debugging.

Root causing is a cost, and staff judgment is knowing when to stop paying it and stabilize instead, especially here, where the "bug" is also a live search ranking and conversion signal actively bleeding while you investigate.

Mitigate first when the regression is new and user facing. If a deploy tanked CWV, the correct first move is usually not the root cause. It's: roll back the deploy if the metric stepped at a specific release (the fastest, safest mitigation you have), or ship a narrow, ugly but safe stabilizer, reserve space for the offending element, defer/lazy load the script that introduced the long task, feature flag off the third party widget, revert the one commit that added the. A slightly slower but stable page beats a fast but shifting one, and a stable p75 beats a clever fix you're still writing while users bounce.

The rollback first tell: the metric has a step in the field or CI timeline aligned to a release. If you can revert, do it before you fully understand it, understanding is far cheaper when nobody is watching the conversion graph drop.

Accept that some ceilings can't be fixed in the incident window. You cannot convert a CSR app to islands, or re architect hydration, under fire (Level 10). When the real fix is architectural, mitigate consciously, edge cache the shell, defer non critical JS, add a skeleton to stop the shift, or deliberately raise the budget with the tradeoff written down, and schedule the structural work as its own project. Pretending you can root cause an architectural ceiling in an afternoon is how incidents stretch to midnight.

Preserve evidence while you stabilize. The failure mode of mitigation is destroying the crime scene, and performance heisenbugs are brutal to re hunt from zero. Before you roll back or patch: export the Performance panel recording (save the trace as JSON), screenshot the CrUX/RUM view showing the bad p75 and the affected segment, save the attribution payload naming the element/interaction, export the heap snapshot if it's a leak, and record the WebPageTest run URL and its filmstrip, along with the exact device, connection, cache state, and release in play. A CLS or INP regression you mitigated without a saved trace and a field screenshot is a regression you'll be re diagnosing next week with none of the conditions that produced it. Stabilize the users, but photograph the scene on your way out.

See also.
Tools, the staff engineer's instrument panel, the instruments these techniques read from.
The concepts ladder, the ten rungs the failure modes map back to (this guide's ladder lives in; there is no separate concepts.md).
L04, Long task scheduler, the yielding toolkit for input delay bugs.
L06, Flame chart profiler, cornering forced synchronous layout.
L08, RUM, INP percentiles & memory leaks, field vs lab, p75, and the three snapshot leak hunt.
Browser rendering pipeline, the stages a performance bug stalls in.
React, from components to architecture, when the jank is render storms and hydration, not the raw pipeline.
Event loop and schedulers, the task/microtask model behind long tasks and yielding.


Part 16. Tools.

Browser Performance, Tools: The Staff Engineer's Instrument Panel.
The instruments that turn a vague "the page feels slow" into a specific, observable fact, which pipeline stage stalled, which task blocked the click, which element shifted, which object never got collected, instead of guessing from the outside.

Browser performance is a discipline where your intuition is almost always wrong and your laptop is almost always lying to you. The expensive thing is rarely the thing that looks expensive, the bug that a thousand real users hit is usually invisible on your fast machine on fast wifi with a warm cache, and the single number you get told to chase (a Lighthouse score) is a lab proxy for a field reality it can only approximate. The gap between a mid level and a staff level performance engineer is largely a gap in instrumentation: knowing which instrument converts a symptom into a cause, and, the harder skill, knowing which instrument is quietly misleading you. This page is that instrument panel, not the tutorial tour. Every tool here maps back to a rung on the concepts ladder; the tools are how you watch those ideas actually behave under load.

The toolbox at a glance.

Core tools, deeply.

Lighthouse & PageSpeed Insights, the diagnostic first pass.

Lighthouse is Google's automated lab audit: it loads your page on a simulated mid tier mobile device over a throttled network, measures the Core Web Vitals plus lab proxies (TBT, FCP, Speed Index), and rolls them into a weighted 0, 100 score. Its real value isn't the number, it's the Opportunities and Diagnostics sections, which name specific culprits ("properly size images," "eliminate render blocking resources," "reduce unused JavaScript" with the exact bytes and files). PageSpeed Insights runs the same Lighthouse lab audit and pins your real CrUX field data next to it, so you can see the lab and field verdicts side by side on one screen.
How a staff engineer actually uses it: as a diagnosis, never a scoreboard. The number is bait; the opportunities are the signal. They run it as the very first move to get a ranked list of suspects, then immediately leave Lighthouse for the Performance and Network panels to confirm each suspect, because Lighthouse tells you what is expensive, never why. They also distrust a single run, Lighthouse's simulated throttling is noisy, so they read the trend across a few runs, not one.
Power move: run it in an incognito window with extensions disabled, or via the CLI, to strip the browser extension main thread tax that inflates a local score into meaninglessness. The gap between your everyday profile score and your clean profile score is itself a diagnostic about how much junk is running on your users' pages.
Blind spot: Lighthouse is a lab tool and cannot measure INP at all, it substitutes TBT because INP requires real interactions it can't script. A page can score 98 in Lighthouse and be failing INP for a quarter of real users. It also runs one cold load on one synthetic device; it sees nothing about your warm cache returning visitor experience or your real device/connection mix. Never let a green Lighthouse score close an investigation that CrUX opened.

The Performance panel & flame chart, where the time goes.

This is the domain's central instrument. You record a slice of time, one page load, or one specific interaction, and DevTools stitches high frequency call stack samples into a flame chart (x axis time, y axis call depth; a wide, low bar is the hot frame that everything above it waited on). Around the flame chart, the recording carries the annotations that matter for this domain: the Web Vitals markers (LCP, FCP, DCL) planted on the timeline, the Interactions track that records each interaction and its INP breakdown, and the layout shift markers that show you exactly when content jumped.
How a staff engineer actually uses it: they never record "the app", they record one gesture. Load time bug? Record from a cold, throttled reload and read up to the LCP marker. INP bug? Record, perform the one slow interaction, and open the Interactions track to see the input delay / processing / presentation split, which tells you whether the problem is a task that ran before your handler (input delay, usually a third party or hydration) or your handler itself (processing time). They read the flame chart in two modes: top down for "what called what," and the bottom up / self time view for "which single function burns the most on its own."
Power move: plant and milestones around your own phases (boot, first data, hydrate, the expensive transform). Those measures render as labeled regions right in the recording's timeline, so instead of decoding minified function names you correlate "the wide bar" with "the hydrate phase" directly. This is the single cheapest way to make a real world flame chart legible.
Blind spot: a sampling profiler can miss work that is frequent but individually brief, death by a thousand cuts falls between samples. It shows you the hot function but flattens why it's hot (bad algorithm vs. GC pressure vs. forced layout). And recording perturbs timing, so a race sensitive jank can shift under observation. It says nothing about memory retention or VRAM, for those you leave for the Memory and Layers panels.

The Rendering panel, making invisible frames visible.

The Rendering panel is a set of live overlays you leave on while you interact, and it's the fastest way to catch paint and shift problems in the act. Paint flashing tints every region the browser repaints green, scroll a page and if the whole viewport flashes, something is forcing full screen repaints instead of compositor only movement. Layout Shift Regions highlights areas the moment they shift, so a CLS you can't reproduce by eye becomes an unmistakable blue flash. Frame Rendering Stats overlays a live FPS meter and GPU memory readout, so you can watch the frame rate collapse under a specific interaction. There's also a Core Web Vitals overlay that shows live LCP/CLS/INP as you use the page.
How a staff engineer actually uses it: as a live confirmation loop, not a report. They turn on Paint flashing before scrolling to prove a "smooth" animation is secretly repainting; they turn on Layout Shift Regions and reload on a throttled connection to catch the late loading element that shoves content down; they watch Frame Rendering Stats while triggering the janky gesture to confirm the FPS drop is real and tied to that gesture, not ambient.
Power move: pair Paint flashing with a transform vs top animation experiment (Level 3's mechanism): flip the animation from top to transform and watch the green paint flash region vanish entirely, visual, instant proof that you moved the work off the main thread and onto the compositor.
Blind spot: the overlays tell you that a region repaints or shifts and when, never the JavaScript cause. A flashing region tells you paint is happening; it can't tell you which line invalidated it. It's a symptom detector that hands off to the Performance panel for the cause.

The Layers panel, auditing the compositor.

The Layers panel is the specialist tool for Level 7's failure mode. It renders the page as its actual stack of GPU compositor layers in a 3D view, and, this is the part that earns it a place on the panel, clicking any layer shows its compositing reasons (why the browser promoted it: an animated transform, a filter, a 3D transform hack) and its estimated memory cost. It turns "I think we have too many layers" into an exact count with a per layer VRAM estimate and a named reason for each one.
How a staff engineer actually uses it: they open it whenever scroll jank appears on a page that "should" be smooth, and they read the reasons, not just the count. A shared card component that quietly gained and then rendered 300 times shows up here as 300 layers each citing the same reason, which points straight at the one line to fix. They use the memory estimate to sanity check against a mobile VRAM ceiling.
Power move: use the compositing reason readout as an audit against intentional promotion. Every layer should have a reason you meant. A layer promoted by an accidental filter or a leftover hack is free VRAM you're burning for nothing, the panel names it so you can delete the trigger.
Blind spot: the memory numbers are estimates, and the panel shows you the layer tree at one instant, it won't catch a promotion that only happens mid animation, or the eviction/re upload thrash that layer explosion causes under memory pressure (that shows up as jank in the Performance panel, not here). It tells you the layer inventory, not the runtime churn.

The Memory panel, who is holding the heap.

A leak in the browser is never memory the engine forgot, the garbage collector is correct. A leak is reachability you didn't intend: something still points at objects you're done with, so they can't be collected (Level 8). The Memory panel's heap snapshot is a full census of the live heap, and its killer feature is the retainers path, which walks from a leaked object back to the GC root keeping it alive, the growing global Map, the closure held by a listener you never removed, the detached DOM node.
How a staff engineer actually uses it: the three snapshot technique. Snapshot, perform the suspect cycle (navigate a route, open and close a modal) several times, snapshot again, then use the Comparison view to see exactly what survived a cycle that should have died. They filter to Detached to isolate DOM nodes that left the document but not the heap, then click a growing node and read its retaining path to name the culprit. This converts "the tab gets slow after an hour" from a ghost story into a specific line.
Power move: in the Comparison view, sort by the delta (objects allocated but not freed between snapshots) rather than absolute size. Absolute size is dominated by legitimate live data and hides the leak; the delta across identical cycles is the leak, isolated.
Blind spot: snapshots are heavy and perturb timing, reading a retainer graph in a large app takes real judgment (everything is reachable from something, distinguishing "cached" from "leaked" is domain knowledge the tool can't supply), and it sees only the JS heap. A leak in native/GPU memory or in the browser's own DOM structures can be invisible here.

Field data, CrUX, RUM, and the library.

Everything above is lab: you controlling the device, network, and script. Field data is the truth, what real users on real devices actually got. CrUX (the Chrome User Experience Report) is Google's aggregated 28 day rolling field dataset per URL, the same data that feeds search ranking; you read it via PageSpeed Insights, the CrUX API, or its BigQuery dataset. Your own RUM is finer grained: the JavaScript library reports LCP, INP, CLS, FCP, and TTFB from real sessions, and its attribution build goes further, it names the culprit LCP element, the specific interaction target and its INP phase breakdown, and the largest shift source. Under the hood this is the PerformanceObserver API observing entry types like, event (Event Timing, the basis of INP), and longtask.
How a staff engineer actually uses it: field data drives what to fix; lab tools drive how to fix it. They read CrUX at p75 (never the mean, one slow quartile hides inside an innocuous average) and segment by device class and connection type, because a global average "pass" routinely conceals a mobile only failure. They wire attribution into telemetry so a slow interaction arrives already tagged with the element and phase responsible, turning a non reproducible field complaint into an address.
Power move: attribute long tasks to their origin. Observing the longtask entry type (or the newer Long Animation Frames capability, which attributes a slow frame to a specific script) and cross referencing the initiating third party script lets you say "the chat widget's SDK is inflating our INP" with evidence, the single most useful thing RUM tells you that lab never can, because third party scripts you don't control run on the main thread you do.
Blind spot: field data is non deterministic and non reproducible by construction, it tells you a problem is real and where it concentrates, but you cannot step through it. It also lags (CrUX is a 28 day rolling window, so a fix takes weeks to fully show), and it can't tell you the mechanism, for that you take the attributed element back to the lab and reproduce it under throttling.

Lighthouse CI & WebPageTest, the gate and the deep forensic load.

Two tools bracket the everyday panels. Lighthouse CI runs Lighthouse in your pipeline and asserts against explicit budgets, so a regression fails the build as a required check instead of being discovered weeks later in CrUX (Level 9). WebPageTest is the opposite end, a single deeply instrumented load from a real device on a real network, giving you a frame by frame filmstrip, a true connection view (DNS/TCP/TLS/TTFB broken out), and a waterfall far richer than DevTools' own.
How a staff engineer actually uses it: Lighthouse CI as the ratchet, every escaped regression earns a tightened budget so the same mistake can't recur silently. WebPageTest as the forensic scope when a field bug won't reproduce locally: the filmstrip shows the exact millisecond content appears (and jumps), and the connection view separates "slow server think time" from "slow network" in a way local throttling blurs.
Power move: use WebPageTest's filmstrip to nail down CLS timing visually, you can see the frame where the banner pushes the article down and read the timestamp, which tells you exactly which late resource to reserve space for.
Blind spot: both are still synthetic single loads. Lighthouse CI's simulated throttling flaps (hence the tolerance math in Level 9's gate), and one WebPageTest run is one sample from one location, neither replaces the population truth of CrUX. Use them to localize and gate, not to judge real user reality.

Choosing under pressure.
"LCP is bad, the page takes forever to show its main content." Start in the Network panel: what's on the critical path before the LCP element can paint? Look for render blocking CSS/JS and an oversized or late hero image. Confirm the LCP element and its timing in the Performance panel's LCP marker. Do not start in the flame chart, LCP is usually a loading/critical path problem, not a main thread compute one.
"Interactions feel laggy, INP is failing." Record the one slow interaction in the Performance panel and open the Interactions track. Read the input delay / processing / presentation split first: high input delay means a task ran before your handler could start (suspect third party scripts or hydration, check field attribution), high processing time means your own handler is the long task. Only then decide between yielding your handler (Level 4) and evicting the third party.
"Content jumps around, CLS." Turn on Layout Shift Regions in the Rendering panel and reload on a throttled connection with cache disabled, because CLS hides on fast warm loads. The overlay names the region; then bisect what loads late above it without reserved space. Confirm the exact frame with a WebPageTest filmstrip if it's subtle.
"It's fine on load but the tab gets slow over a long session." This is the one symptom where the console and flame chart will actively mislead you, they show a moment, and this is accumulation across moments. Go straight to the Memory panel's three snapshot technique and follow the retainer path. Do not profile CPU first.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation, by then the field state that would have explained it has already rolled out of the window. You configure these before you need them, so that when something breaks you are reading instruments, not installing them:
Ship RUM with the attribution build on day one, wired to telemetry. A field regression that arrives already tagged with the culprit element, interaction target, and INP phase is a bug with an address; the same regression without attribution is a week of guessing. This is the single highest leverage thing on this list.
Stand up PerformanceObserver for longtask (and the Long Animation Frames capability where available) and record the initiating script. The third party main thread tax is invisible until you measure it, and you can only evict what you can name.
Put a perf budget in CI with Lighthouse CI before you have a regression to catch. A budget added after the regression only prevents the next one; the point is to fail the build on the way in. Tie the numbers to CWV thresholds at p75 plus a JS bundle size leading indicator (Level 9).
Keep a live CrUX/field dashboard segmented by device and connection. The global average is a liar; the mobile slow connection segment is where ranking and conversion actually live. Watch the segment, not the blend.
Upload source maps with every release so RUM stacks de minify. The first production INP attribution you get at 2 a.m. should point at a real file and line, not minified hex.
Plant durable performance.mark/measure milestones around the phases that matter, boot, first data, hydrate, the expensive transform. They cost nothing unused and turn an opaque flame chart into an annotated timeline the instant you record one.
Make your default DevTools profile match your users, not your machine. Keep CPU throttling and a slow network preset as your reflex when profiling, and test in a clean/incognito profile, most perf bugs are invisible precisely because your dev environment is nothing like the field.

See also.
Debugging at staff level, the playbook that drives every instrument on this panel.
The concepts ladder, the ten rungs each tool lets you observe (this guide's ladder lives in; there is no separate concepts.md).
L06, Flame chart profiler, reading the Performance panel and cornering forced synchronous layout.
L07, Layer explosion, the Layers panel and the VRAM cost of over promotion.
L08, RUM, INP percentiles & memory leaks, field data, p75, and the three snapshot heap technique.
Browser rendering pipeline, the pipeline stages these instruments watch.
Web performance, the broader delivery and loading view.
Profiling & benchmarking, measuring rigorously beyond a single flame chart.


Part 17. Dictionary.

Browser Performance, Dictionary.

Every term this guide's ten lessons actually use, defined in plain English, one or two sentences, no more. Reach for this when a lesson drops an acronym or an API name and you want the meaning without re reading the whole page.

A.

aspect ratio
A CSS property that reserves an element's height relative to its width before its content (typically an image) has loaded. Setting on an container tells the browser the exact box size up front, so no layout shift occurs when the image finally arrives, the classic fix for CLS caused by dimensionless images.

AVIF
A modern image format that is roughly 50% smaller than JPEG at equivalent visual quality and is natively supported in all modern browsers. It's the top choice for a hero image when LCP is the bottleneck; pair it with a WebP fallback via or content negotiation for older browsers.

B.

Bottom Up view
A tab in Chrome DevTools' Performance panel that ranks functions by self time rather than showing the nested call structure. Use it when a flame chart is too dense to scan visually and you just want to know which function is burning the most time on its own.

bundle size budget
A performance budget applied specifically to JS/CSS asset size, checked on every PR. Bundle size is treated as a leading indicator because every kilobyte shipped is a kilobyte the browser must download, parse, and compile before the page can respond to input, tools like Bundlewatch/bundlesize or Lighthouse CI assert it directly.

C.

Call Tree view
A tab in Chrome DevTools' Performance panel that ranks functions by total time (self time plus everything they called), mirroring the nested call structure. Use it alongside Bottom Up when you need to see which call chain, not just which single function, is expensive.

CLS (Cumulative Layout Shift)
The Core Web Vital that measures how much visible content moves unexpectedly during a page's life. Each shift is scored as impact fraction no distance fraction, and scores are summed within the worst session window; ≤ 0.1 is "good," above 0.25 is "poor." The classic cause is content, an image, banner, or ad, loading after the surrounding layout has already painted without any space reserved for it.

composite
The final stage of the rendering pipeline, where the GPU assembles all layers in stacking order and draws the finished frame. Animating transform or opacity on a promoted element touches only this stage, which runs on a separate GPU thread in parallel with the main thread, the reason those two properties are the only "free" animations.

compositor layer
A texture the GPU can move, fade, or blend independently of the main thread. An element becomes its own compositor layer through layer promotion, letting transform/opacity changes on it skip layout and paint entirely.

critical rendering path (CRP)
The ordered sequence the browser follows to turn bytes into pixels: parse HTML becomes DOM, parse CSS becomes CSSOM, merge into the render tree, layout, paint, composite. Understanding which stage a given CSS change re triggers is what explains why some animations are cheap and others are not.

CrUX (Chrome UX Report)
Google's aggregated field dataset of real Chrome users' Core Web Vitals, queryable via PageSpeed Insights or BigQuery. It's the source of truth for whether a page actually passes Core Web Vitals for real visitors, as opposed to what a single Lighthouse lab run reports.

CSR (client side rendering)
A rendering strategy where the server ships nearly empty HTML and the browser must download, parse, and execute a JS bundle before anything meaningful renders. FCP and LCP are gated behind that bundle, and content injected after the blank first paint tends to produce poor CLS.

CSSOM
The CSS Object Model, the tree the browser builds by parsing every stylesheet and tag. Building the CSSOM is render blocking: the browser will not proceed to building the render tree until it's complete, so a large or slow stylesheet delays the very first paint.

D.

detached DOM node
A DOM node that has been removed from the live document but is still reachable from JavaScript (through a global collection, closure, or framework store), so the garbage collector cannot reclaim it. These are the telltale sign of an SPA memory leak and show up in a heap snapshot under the "Detached" filter.

distance fraction
Half of the CLS shift score formula: how far the furthest moving element traveled, expressed as a fraction of the viewport's relevant dimension. Multiplied by the impact fraction to produce the score for a single layout shift event.

E.

edge delivery
Serving content from CDN nodes physically close to the user rather than a single origin server, cutting round trip time from roughly 150, 400 ms to 5, 20 ms. It collapses TTFB for anything cacheable, islands architecture and streaming SSR shells especially, but does little for strategies that require origin compute on every request, like CSR or full SSR.

F.

FCP (First Contentful Paint)
The moment the browser first paints any text or image. It requires the HTML and CSS to be parsed and is delayed by render blocking resources or a font in mode holding text invisible.

field data
Performance measurements collected from real users on real devices and networks (CrUX, your own RUM). It's non reproducible and noisy, but it's the truth, in contrast to lab data, which is repeatable but synthetic.

FinalizationRegistry
A JavaScript primitive that lets you register a cleanup callback to run after a WeakRef's target has been garbage collected. Useful for evicting stale cache entries or logging when a node is actually collected during development.

flame chart
A visualization of a recorded profile where the x axis is time and the y axis is call stack depth. A bar's width is its own time plus everything it called; a bar that is both wide and low in the stack is the hot frame, the actual bottleneck everything above it was waiting on.

font display
A CSS descriptor controlling what the user sees while a web font is still downloading. block/auto hides text (causing FOIT) until the font loads or times out; swap shows a fallback font immediately and swaps in the real one when ready (causing FOUT); fallback and optional compromise between the two. swap is the common production default.

font subsetting
Stripping a font file down to only the Unicode code points a page actually uses. A full Latin + Cyrillic + Greek font can be 150 KB; a subset of just the characters on the page is often under 20 KB, the single easiest font size reduction available.

forced synchronous layout
What happens when JavaScript writes a style property and then, in the same task, reads a geometry property like offsetWidth or calls getBoundingClientRect. The browser must synchronously recompute layout before it can answer the read. It shows up as a "Recalculate Style" or "Layout" bar in a flame chart that has no corresponding line in your source code, which is why it's invisible in code review and obvious in a profile.

FOIT (Flash of Invisible Text)
The effect of, text stays invisible for a period while the custom font is still loading, delaying FCP.

FOUT (Flash of Unstyled Text)
The effect of, a fallback system font shows immediately and is swapped for the custom font once it arrives, so text is readable right away at the cost of a visible font swap.

frame budget
The time available to produce one frame at a given refresh rate, roughly 16 ms at 60 fps. Any work on the main thread that pushes past this budget causes a dropped frame, felt by the user as jank.

full SSR
A rendering strategy where the server sends fully pre rendered HTML. FCP and LCP improve sharply over CSR because content is present immediately, but server render time lands directly in TTFB, and the whole JS bundle still has to ship and run for hydration, which is why INP often stays poor.

H.

heap snapshot
A full census of the live JavaScript heap taken in DevTools' Memory panel. Comparing two snapshots (baseline, then after repeating a suspect action) and filtering by "Detached" is the standard technique for finding memory leaks; clicking a growing node reveals its retaining path.

hot frame
The wide, low bar in a flame chart, the function that actually consumed the time, as opposed to the functions above it that were merely waiting for it to return. It's the only frame worth optimizing.

hydration
The process of attaching JavaScript event handlers and interactivity to server rendered HTML that has already been painted. A full page hydration pass is a long task that blocks the main thread and is the most common cause of poor INP right after a page first appears usable.

I.

impact fraction
Half of the CLS shift score formula: what fraction of the viewport was occupied by the elements that moved, combining their positions before and after the shift. Multiplied by the distance fraction to produce a single event's shift score.

INP (Interaction to Next Paint)
The Core Web Vital that measures the longest delay from any user interaction (click, tap, key press) to the browser painting the next frame in response. It replaced FID in 2024 and decomposes into input delay, processing time, and presentation delay; the almost always culprit for a poor score is a long task blocking the main thread.

input delay
The portion of an INP measurement spent waiting for the main thread to become free before the event handler even starts running, usually caused by a long task already in progress, whether from your own code or a third party script.

islands architecture
A rendering strategy where HTML is generated at build time and served from a CDN, with only small interactive components ("islands") shipping their own JavaScript to hydrate. TTFB is near zero and INP/CLS are excellent by default, at the cost of requiring content to be static or fetched independently within each island.

J.

jank
The visible stutter that occurs when the browser fails to produce a frame within its frame budget, a dropped or delayed frame that the user perceives as choppiness rather than smooth motion.

L.

lab data
Performance measurements collected under controlled, repeatable conditions, a fixed device profile, throttled network, scripted interactions, as produced by Lighthouse or WebPageTest. Great for catching regressions in CI, but it does not reflect what any real user actually experienced; contrast with field data.

layer borders
A Chrome DevTools Rendering panel overlay that draws colored borders around every compositor layer on the live page (green for tiled, orange for composited). Used to spot accidental layer explosion by scrolling and watching how many borders appear.

layer explosion
The failure mode where too many elements get promoted to their own compositor layer, each consuming GPU memory (VRAM) as a texture. Beyond some threshold the browser starts evicting and re uploading textures mid scroll, producing exactly the jank the promotion was meant to avoid.

layer promotion
The mechanism that gives an element its own compositor layer so that transform/opacity changes on it are handled entirely by the GPU thread, skipping layout and paint. Triggered by, animated transform/opacity, /sticky, filter, or the legacy hack.

layer squashing
The browser's mechanism for merging some layers together to avoid promoting every descendant of a promoted element into its own separate layer, one of the reasons layer counts don't always scale linearly with the number of declarations.

layout (reflow)
The pipeline stage where the browser calculates the exact pixel position and size of every box in the render tree. Changing top, left, width, height, margin, or invalidates layout and forces this stage to re run.

layout thrashing
Repeatedly interleaving style writes and geometry reads in a loop, forcing the browser to recompute layout synchronously on every iteration instead of once. It's the pattern that produces forced synchronous layout; the fix is to batch all reads before all writes.

LCP (Largest Contentful Paint)
The Core Web Vital that measures when the largest image or text block visible in the viewport is painted and stable, a proxy for "did the page look ready?" Good is ≤ 2.5 s. The main causes of a slow LCP are oversized images, bandwidth competition from resources that should be deprioritized, and render blocking resources that delay the first paint.

Lighthouse
Google's open source automated auditing tool, runnable from Chrome DevTools, the CLI, or CI. It simulates a mid tier mobile device on a throttled network, measures the Core Web Vitals plus lab proxies like TBT and Speed Index, and rolls them into a weighted 0, 100 performance score.

Lighthouse CI (lhci)
The tool that runs Lighthouse inside a CI pipeline and asserts the results against a committed budget file. collects the scores and applies the budget, exiting non zero, and blocking the merge, on a violation.

loading="lazy"
An HTML attribute on that defers the image's fetch until it's near the viewport. Correct for every below the fold image; an antipattern on the LCP hero image, since it delays the fetch of exactly the resource you most need to start early.

long task
Any task on the main thread that runs for more than 50 ms. Because the browser can only paint or respond to input between tasks, a long task directly delays both, and is the near universal cause of a poor INP score.

longtask entry
The PerformanceObserver entry type that fires whenever a long task ( 50 ms) runs on the main thread. Used in production RUM to attribute slow interactions to a specific script, including third party code you don't control.

M.

main thread
The single thread that runs JavaScript, layout, paint, and input handling in the browser. It processes work as a task queue, one task at a time, run to completion, which is why any one task holding it for too long freezes everything else.

N.

navigator.sendBeacon
A browser API for sending a small payload asynchronously without blocking page navigation or unload, unlike fetch. It's the standard way to ship RUM data from visibilitychange/pagehide handlers, since it reliably completes even as the page is closing.

P.

p75
The 75th percentile of a distribution of measurements, the value at or below which 75% of samples fall. Google uses p75 of field INP (and other Core Web Vitals) as the official threshold, because it captures the typical user's experience without being masked by a mean dominated by fast requests.

p95
The 95th percentile of a distribution, useful for SLA style tail monitoring, but not itself a Core Web Vitals threshold. It surfaces the worst case experience that p75 can hide.

paint
The pipeline stage where each layer is rasterized to a bitmap, colors, text, images, borders, shadows. Changing or triggers paint but not layout.

paint flashing
A Chrome DevTools Rendering panel overlay that tints, in green, every region the browser repaints. Turning it on while scrolling or animating quickly reveals whether an animation is secretly forcing full region repaints instead of staying compositor only.

PageSpeed Insights
A Google tool (pagespeed.web.dev) that combines a Lighthouse lab audit with real world CrUX field data for the same URL, showing side by side whether a good lab score actually translates to a good experience for real visitors.

performance budget
A defined maximum acceptable value for a performance metric, LCP, INP, CLS, TBT, or bundle size, checked automatically on every PR so a regression is caught before it merges rather than discovered later.

performance.mark / performance.measure
JS APIs for adding named timing annotations to your own code, which then appear as labeled regions in a DevTools Performance recording or a Lighthouse trace. Used to correlate a wide bar in a flame chart with a specific phase of your app (boot, hydrate, a data fetch) instead of decoding minified function names.

performance.now
A high resolution timestamp API in JavaScript. Used to build FPS counters, measure frame timing, or size a work chunk against the frame budget without opening DevTools.

PerformanceObserver
The browser API underlying most modern performance measurement, you observe an entry type (longtask, event, ) and receive a callback with matching entries as they occur. It's the primitive that libraries like wrap.

prefetch
A resource hint  telling the browser to fetch a resource at low priority for a future navigation, a known URL, but needed on the next page rather than this one.

preconnect
A resource hint  telling the browser to open the TCP/TLS handshake to an origin ahead of time, when the exact URL isn't known yet but the origin is (e.g. a CDN or font host).

preload
A resource hint  telling the browser to fetch a specific resource now, at high priority, because this page needs it, used for the LCP hero image, a critical font, or above the fold CSS. Overusing it causes bandwidth contention, since not everything can be first.

preload scanner
A secondary "lookahead" parser thread that scans the raw HTML for, and tags while the main parser is blocked on a stylesheet or script, queuing those resources early. It only discovers resources present in the static HTML, a URL that only exists inside JavaScript is missed until much later.

presentation delay
The portion of an INP measurement spent after an event handler finishes, before the browser actually commits the resulting paint to the screen.

processing time
The portion of an INP measurement spent inside your own event handler actually running, distinct from the input delay before it starts and the presentation delay after it finishes.

R.

read/write batching
The pattern of grouping all geometry reads (offsetWidth, getBoundingClientRect) together before any style writes, instead of interleaving them. It eliminates forced synchronous layout because the browser only needs to compute layout once, not on every iteration.

render tree
The tree produced by merging the DOM and CSSOM: invisible nodes are pruned and every visible node gets its computed styles attached. It's the direct input to the layout stage.

render blocking
Describes a resource, most commonly a stylesheet, that the browser must fully download and parse before it will proceed to the next stage of the critical rendering path. A large or slow loading render blocking resource delays the very first paint.

required status check
A branch protection setting in a CI system (e.g. GitHub Actions) that makes a check, such as a perf budget gate, mandatory before a PR can merge, with no bypass path absent an explicit admin override.

retaining path
The chain of references DevTools' Memory panel shows from a leaked object back to the GC root that's keeping it alive, a global Map, a closure held by a listener, a framework store. Reading it is how you name the actual line of code responsible for a memory leak.

RTT (round trip time)
The time for a network request to travel to a server and a response to return. It's the multiplier edge delivery targets: a CDN node close to the user might have an RTT of 5, 20 ms versus 150, 400 ms to a distant origin.

RUM (Real User Monitoring)
Collecting performance data directly from real users' browsers in production, as opposed to a controlled lab run. It's the source of field data and the only way to know what actual visitors, on actual devices and networks, are experiencing.

run to completion
The main thread's execution model: once it picks a task off the task queue, it runs that task fully to completion before doing anything else, including painting or handling input. This is why a single long task can freeze the whole page.

S.

scheduler.postTask
schedules a callback as a new task at an explicit priority (, background). The core primitive for time slicing a long running loop, since yielding at background priority lets input and rendering jump ahead before your work resumes.

scheduler.yield
A newer, terser API (Chrome 129+) that yields the current task with inherited priority, giving the browser a task boundary in one line, equivalent in spirit to but with priority automatically preserved for continuations.

selective hydration
Hydrating only the interactive components of a server rendered page eagerly, rather than the entire page at once. It's what lets streaming SSR keep INP low, no single giant hydration task holds the main thread hostage.

self time
The time a function spent executing its own code, excluding time spent inside functions it called. DevTools' Bottom Up view ranks functions by self time to surface the actual hot frame rather than a parent that's merely wide because of what it calls.

session window
A grouping of layout shift events used when computing CLS: shifts within 5 seconds of each other, with at most a 1 second gap between windows, are grouped together. The page's final CLS score is the sum of the largest such window, not the sum of every shift across the page's whole life.

sizes
The HTML attribute paired with srcset that tells the browser how wide the image will actually be displayed at different viewport widths, so it can pick the right candidate from srcset without downloading an oversized file.

Speed Index
A Lighthouse lab metric measuring how quickly the visible content of a page is populated during load. It contributes 10% of the weighted Lighthouse performance score.

srcset
An HTML attribute listing multiple candidate image files at different resolutions, letting the browser choose the smallest one that satisfies the display size (as declared by sizes) instead of always downloading a single fixed file.

streaming SSR
A rendering strategy where the server flushes an initial HTML shell immediately, then streams further content chunks as data resolves (e.g. via boundaries), paired with selective hydration. It fixes full SSR's TTFB problem and its INP problem at the same time.

T.

task queue
The ordered list of tasks the main thread works through one at a time. Paint and input handling only happen in the gaps between tasks, never during one, which is why a task's duration directly determines how long the page is unresponsive.

TBT (Total Blocking Time)
A lab metric that acts as a proxy for INP: the total time the main thread was blocked by long tasks (each over 50 ms) between First Contentful Paint and the page becoming interactive. It carries the heaviest single weight (30%) in the Lighthouse performance score.

time slicing
Breaking a long running block of work into smaller chunks and yielding to the browser between them, so no single chunk exceeds the frame budget or the long task threshold. The total work done is unchanged; the responsiveness gained is not, paint and input can happen between chunks that could never happen during one unbroken task.

TTFB (Time to First Byte)
How long it takes from a request being sent until the first byte of the response arrives, including server think time and network latency. It's the earliest point in the loading pipeline and directly gates everything downstream, including FCP and LCP.

V.

VRAM
GPU memory. Every compositor layer is a texture stored in VRAM, a full 1920 no 1080 layer at RGBA is roughly 8 MB, so promoting large numbers of elements can exhaust it, especially on mobile GPUs, leading the browser to evict and re upload textures mid scroll.

W.

WeakMap
A JavaScript collection whose keys are held weakly, meaning an entry does not prevent its key object from being garbage collected. Well suited for DOM node keyed side channel data where you don't want the map itself to keep nodes alive.

WeakRef
A JavaScript object that wraps a reference to another object without preventing it from being garbage collected; calling returns the object, or undefined once it has been collected. The standard fix for a cache that was leaking DOM nodes by holding them with a strong reference.

web vitals
Google's npm library for measuring Core Web Vitals directly in a user's browser (field data). Calling onLCP, onCLS, or onINP gives production ready measurements, including attribution data (which element, which interaction) that you can beacon to analytics via navigator.sendBeacon.

WebP
An image format roughly 35% smaller than JPEG at equivalent quality, the safe, broadly supported fallback to AVIF for hero images and other LCP candidates.

will change
A CSS property ( or ) that hints to the browser to promote an element to its own compositor layer ahead of time, avoiding a one time promotion cost when an animation starts. Overused across many elements, it's the direct cause of layer explosion.
