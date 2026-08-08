# Browser Performance — Tools: The Staff Engineer's Instrument Panel

> The instruments that turn a vague "the page feels slow" into a specific, observable fact — which pipeline stage stalled, which task blocked the click, which element shifted, which object never got collected — instead of guessing from the outside.

Browser performance is a discipline where your intuition is almost always wrong and your laptop is almost always lying to you. The expensive thing is rarely the thing that looks expensive, the bug that a thousand real users hit is usually invisible on your fast machine on fast wifi with a warm cache, and the single number you get told to chase (a Lighthouse score) is a lab proxy for a field reality it can only approximate. The gap between a mid-level and a staff-level performance engineer is largely a gap in *instrumentation*: knowing which instrument converts a symptom into a cause, and — the harder skill — knowing which instrument is quietly misleading you. This page is that instrument panel, not the tutorial tour. Every tool here maps back to a rung on the [concepts ladder](./high-level-lesson.md); the tools are how you *watch* those ideas actually behave under load.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Lighthouse / PageSpeed Insights** | "What's wrong on a throttled cold load, and which opportunity moves the needle most?" | First-pass diagnosis; naming specific opportunities; a repeatable before/after score |
| **DevTools Performance panel + flame chart** | "Where did the time actually go on this one load or this one interaction?" | Jank, long tasks, forced layout, hydration cost — anything you can record as a gesture |
| **DevTools Rendering panel** (overlays) | "Which pixels are repainting/shifting, and is the frame rate holding?" | Live visual diagnosis of paint storms, layout shift, and FPS while you interact |
| **DevTools Layers panel** | "How many compositor layers exist, why was each promoted, and what do they cost in VRAM?" | Scroll jank, suspected layer explosion, `will-change` audits |
| **DevTools Memory panel** (heap snapshots) | "What's still reachable that shouldn't be, and who retains it?" | Session-long slowdown, SPA memory growth, detached DOM nodes |
| **Field data: CrUX + RUM + `web-vitals`** | "What are *real users* at p75 actually experiencing, and on what element?" | The truth; catching the field-only bug the lab can't see; attribution |
| **Lighthouse CI / WebPageTest** | "Did this change regress a budget?" / "What does the load look like frame-by-frame on a real device?" | CI gating; deep single-load forensics with a filmstrip and true first byte |

---

## Core tools, deeply

### Lighthouse & PageSpeed Insights — the diagnostic first pass

Lighthouse is Google's automated lab audit: it loads your page on a *simulated* mid-tier mobile device over a throttled network, measures the Core Web Vitals plus lab proxies (TBT, FCP, Speed Index), and rolls them into a weighted 0–100 score. Its real value isn't the number — it's the **Opportunities and Diagnostics** sections, which name specific culprits ("properly size images," "eliminate render-blocking resources," "reduce unused JavaScript" with the exact bytes and files). PageSpeed Insights runs the same Lighthouse lab audit *and* pins your real CrUX field data next to it, so you can see the lab and field verdicts side by side on one screen.

- **How a staff engineer actually uses it:** as a *diagnosis, never a scoreboard.* The number is bait; the opportunities are the signal. They run it as the very first move to get a ranked list of suspects, then immediately leave Lighthouse for the Performance and Network panels to confirm each suspect, because Lighthouse tells you *what* is expensive, never *why*. They also distrust a single run — Lighthouse's simulated throttling is noisy, so they read the trend across a few runs, not one.
- **Power move:** run it in an incognito window with extensions disabled, or via the CLI, to strip the browser-extension main-thread tax that inflates a local score into meaninglessness. The gap between your everyday-profile score and your clean-profile score is itself a diagnostic about how much junk is running on your users' pages.
- **Blind spot:** Lighthouse is a *lab* tool and cannot measure INP at all — it substitutes TBT because INP requires real interactions it can't script. A page can score 98 in Lighthouse and be failing INP for a quarter of real users. It also runs one cold load on one synthetic device; it sees nothing about your warm-cache returning-visitor experience or your real device/connection mix. Never let a green Lighthouse score close an investigation that CrUX opened.

### The Performance panel & flame chart — where the time goes

This is the domain's central instrument. You record a slice of time — one page load, or one specific interaction — and DevTools stitches high-frequency call-stack samples into a **flame chart** (x-axis time, y-axis call depth; a wide, low bar is the hot frame that everything above it waited on). Around the flame chart, the recording carries the annotations that matter for this domain: the **Web Vitals markers** (LCP, FCP, DCL) planted on the timeline, the **Interactions track** that records each interaction and its INP breakdown, and the layout-shift markers that show you exactly when content jumped.

- **How a staff engineer actually uses it:** they *never* record "the app" — they record one gesture. Load-time bug? Record from a cold, throttled reload and read up to the LCP marker. INP bug? Record, perform the one slow interaction, and open the Interactions track to see the input-delay / processing / presentation split — which tells you whether the problem is a task that ran *before* your handler (input delay, usually a third party or hydration) or your handler itself (processing time). They read the flame chart in two modes: top-down for "what called what," and the bottom-up / self-time view for "which single function burns the most on its own."
- **Power move:** plant `performance.mark()` and `performance.measure()` milestones around your own phases (boot, first data, hydrate, the expensive transform). Those measures render as labeled regions right in the recording's timeline, so instead of decoding minified function names you correlate "the wide bar" with "the hydrate phase" directly. This is the single cheapest way to make a real-world flame chart legible.
- **Blind spot:** a sampling profiler can miss work that is frequent but individually brief — death by a thousand cuts falls between samples. It shows you the hot function but flattens *why* it's hot (bad algorithm vs. GC pressure vs. forced layout). And recording perturbs timing, so a race-sensitive jank can shift under observation. It says nothing about memory retention or VRAM — for those you leave for the Memory and Layers panels.

### The Rendering panel — making invisible frames visible

The Rendering panel is a set of live overlays you leave on *while you interact*, and it's the fastest way to catch paint and shift problems in the act. **Paint flashing** tints every region the browser repaints green — scroll a page and if the whole viewport flashes, something is forcing full-screen repaints instead of compositor-only movement. **Layout Shift Regions** highlights areas the moment they shift, so a CLS you can't reproduce by eye becomes an unmistakable blue flash. **Frame Rendering Stats** overlays a live FPS meter and GPU memory readout, so you can *watch* the frame rate collapse under a specific interaction. There's also a Core Web Vitals overlay that shows live LCP/CLS/INP as you use the page.

- **How a staff engineer actually uses it:** as a live confirmation loop, not a report. They turn on Paint flashing before scrolling to prove a "smooth" animation is secretly repainting; they turn on Layout Shift Regions and reload on a throttled connection to catch the late-loading element that shoves content down; they watch Frame Rendering Stats while triggering the janky gesture to confirm the FPS drop is real and tied to that gesture, not ambient.
- **Power move:** pair Paint flashing with a `transform`-vs-`top` animation experiment (Level 3's mechanism): flip the animation from `top` to `transform` and watch the green paint-flash region vanish entirely — visual, instant proof that you moved the work off the main thread and onto the compositor.
- **Blind spot:** the overlays tell you *that* a region repaints or shifts and *when* — never the JavaScript cause. A flashing region tells you paint is happening; it can't tell you which line invalidated it. It's a symptom detector that hands off to the Performance panel for the cause.

### The Layers panel — auditing the compositor

The Layers panel is the specialist tool for Level 7's failure mode. It renders the page as its actual stack of GPU compositor layers in a 3D view, and — this is the part that earns it a place on the panel — clicking any layer shows its **compositing reasons** (why the browser promoted it: an animated transform, `position: fixed`, a filter, `will-change`, a 3D-transform hack) and its estimated memory cost. It turns "I think we have too many layers" into an exact count with a per-layer VRAM estimate and a named reason for each one.

- **How a staff engineer actually uses it:** they open it whenever scroll jank appears on a page that "should" be smooth, and they read the *reasons*, not just the count. A shared card component that quietly gained `will-change: transform` and then rendered 300 times shows up here as 300 layers each citing the same reason — which points straight at the one line to fix. They use the memory estimate to sanity-check against a mobile VRAM ceiling.
- **Power move:** use the compositing-reason readout as an audit against *intentional* promotion. Every layer should have a reason you meant. A layer promoted by an accidental `filter` or a leftover `translateZ(0)` hack is free VRAM you're burning for nothing — the panel names it so you can delete the trigger.
- **Blind spot:** the memory numbers are estimates, and the panel shows you the layer tree at one instant — it won't catch a promotion that only happens mid-animation, or the eviction/re-upload thrash that layer explosion causes under memory pressure (that shows up as jank in the Performance panel, not here). It tells you the layer *inventory*, not the runtime *churn*.

### The Memory panel — who is holding the heap

A leak in the browser is never memory the engine forgot — the garbage collector is correct. A leak is *reachability you didn't intend*: something still points at objects you're done with, so they can't be collected (Level 8). The Memory panel's **heap snapshot** is a full census of the live heap, and its killer feature is the **retainers path**, which walks from a leaked object back to the GC root keeping it alive — the growing global `Map`, the closure held by a listener you never removed, the detached DOM node.

- **How a staff engineer actually uses it:** the **three-snapshot technique**. Snapshot, perform the suspect cycle (navigate a route, open and close a modal) several times, snapshot again, then use the **Comparison** view to see exactly what survived a cycle that should have died. They filter to **Detached** to isolate DOM nodes that left the document but not the heap, then click a growing node and read its retaining path to name the culprit. This converts "the tab gets slow after an hour" from a ghost story into a specific line.
- **Power move:** in the Comparison view, sort by the *delta* (objects allocated but not freed between snapshots) rather than absolute size. Absolute size is dominated by legitimate live data and hides the leak; the delta across identical cycles *is* the leak, isolated.
- **Blind spot:** snapshots are heavy and perturb timing, reading a retainer graph in a large app takes real judgment (everything is reachable from *something* — distinguishing "cached" from "leaked" is domain knowledge the tool can't supply), and it sees only the JS heap. A leak in native/GPU memory or in the browser's own DOM structures can be invisible here.

### Field data — CrUX, RUM, and the `web-vitals` library

Everything above is lab: you controlling the device, network, and script. Field data is the truth — what real users on real devices actually got. **CrUX** (the Chrome User Experience Report) is Google's aggregated 28-day rolling field dataset per URL, the same data that feeds search ranking; you read it via PageSpeed Insights, the CrUX API, or its BigQuery dataset. Your own **RUM** is finer-grained: the **`web-vitals`** JavaScript library reports LCP, INP, CLS, FCP, and TTFB from real sessions, and its *attribution* build goes further — it names the culprit LCP element, the specific interaction target and its INP phase breakdown, and the largest shift source. Under the hood this is the **`PerformanceObserver`** API observing entry types like `largest-contentful-paint`, `layout-shift`, `event` (Event Timing, the basis of INP), and `longtask`.

- **How a staff engineer actually uses it:** field data drives *what to fix*; lab tools drive *how to fix it*. They read CrUX at **p75** (never the mean — one slow quartile hides inside an innocuous average) and segment by device class and connection type, because a global-average "pass" routinely conceals a mobile-only failure. They wire `web-vitals` attribution into telemetry so a slow interaction arrives already tagged with the element and phase responsible — turning a non-reproducible field complaint into an address.
- **Power move:** attribute long tasks to their origin. Observing the `longtask` entry type (or the newer Long Animation Frames capability, which attributes a slow frame to a specific script) and cross-referencing the initiating third-party script lets you say "the chat widget's SDK is inflating *our* INP" with evidence — the single most useful thing RUM tells you that lab never can, because third-party scripts you don't control run on the main thread you do.
- **Blind spot:** field data is non-deterministic and non-reproducible by construction — it tells you a problem is real and where it concentrates, but you cannot step through it. It also lags (CrUX is a 28-day rolling window, so a fix takes weeks to fully show), and it can't tell you the *mechanism* — for that you take the attributed element back to the lab and reproduce it under throttling.

### Lighthouse CI & WebPageTest — the gate and the deep forensic load

Two tools bracket the everyday panels. **Lighthouse CI** runs Lighthouse in your pipeline and asserts against explicit budgets, so a regression fails the build as a required check instead of being discovered weeks later in CrUX (Level 9). **WebPageTest** is the opposite end — a single deeply instrumented load from a real device on a real network, giving you a frame-by-frame **filmstrip**, a true connection view (DNS/TCP/TLS/TTFB broken out), and a waterfall far richer than DevTools' own.

- **How a staff engineer actually uses it:** Lighthouse CI as the *ratchet* — every escaped regression earns a tightened budget so the same mistake can't recur silently. WebPageTest as the *forensic scope* when a field bug won't reproduce locally: the filmstrip shows the exact millisecond content appears (and jumps), and the connection view separates "slow server think-time" from "slow network" in a way local throttling blurs.
- **Power move:** use WebPageTest's filmstrip to nail down CLS timing visually — you can see the frame where the banner pushes the article down and read the timestamp, which tells you exactly which late resource to reserve space for.
- **Blind spot:** both are still synthetic single loads. Lighthouse CI's simulated throttling flaps (hence the tolerance math in Level 9's gate), and one WebPageTest run is one sample from one location — neither replaces the population truth of CrUX. Use them to *localize and gate*, not to *judge real-user reality*.

---

## Choosing under pressure

- **"LCP is bad — the page takes forever to show its main content."** Start in the **Network panel**: what's on the critical path before the LCP element can paint? Look for render-blocking CSS/JS and an oversized or late hero image. Confirm the LCP element and its timing in the **Performance panel's** LCP marker. Do *not* start in the flame chart — LCP is usually a *loading/critical-path* problem, not a main-thread-compute one.
- **"Interactions feel laggy — INP is failing."** Record the one slow interaction in the **Performance panel** and open the **Interactions track**. Read the input-delay / processing / presentation split *first*: high input delay means a task ran before your handler could start (suspect third-party scripts or hydration — check field attribution), high processing time means your own handler is the long task. Only then decide between yielding your handler (Level 4) and evicting the third party.
- **"Content jumps around — CLS."** Turn on **Layout Shift Regions** in the Rendering panel and reload on a **throttled** connection with cache disabled, because CLS hides on fast warm loads. The overlay names the region; then bisect what loads *late above it* without reserved space. Confirm the exact frame with a WebPageTest filmstrip if it's subtle.
- **"It's fine on load but the tab gets slow over a long session."** This is the one symptom where the console and flame chart will actively mislead you — they show a moment, and this is accumulation across moments. Go straight to the **Memory panel's three-snapshot technique** and follow the retainer path. Do not profile CPU first.

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation — by then the field state that would have explained it has already rolled out of the window. You configure these *before* you need them, so that when something breaks you are *reading* instruments, not installing them:

- **Ship `web-vitals` RUM with the attribution build on day one, wired to telemetry.** A field regression that arrives already tagged with the culprit element, interaction target, and INP phase is a bug with an address; the same regression without attribution is a week of guessing. This is the single highest-leverage thing on this list.
- **Stand up `PerformanceObserver` for `longtask` (and the Long Animation Frames capability where available) and record the initiating script.** The third-party main-thread tax is invisible until you measure it, and you can only evict what you can name.
- **Put a perf budget in CI with Lighthouse CI before you have a regression to catch.** A budget added after the regression only prevents the *next* one; the point is to fail the build on the way in. Tie the numbers to CWV thresholds at p75 plus a JS-bundle-size leading indicator (Level 9).
- **Keep a live CrUX/field dashboard segmented by device and connection.** The global average is a liar; the mobile-slow-connection segment is where ranking and conversion actually live. Watch the segment, not the blend.
- **Upload source maps with every release so RUM stacks de-minify.** The first production INP attribution you get at 2 a.m. should point at a real file and line, not minified hex.
- **Plant durable `performance.mark`/`measure` milestones around the phases that matter** — boot, first data, hydrate, the expensive transform. They cost nothing unused and turn an opaque flame chart into an annotated timeline the instant you record one.
- **Make your default DevTools profile match your users, not your machine.** Keep CPU throttling and a slow-network preset as your reflex when profiling, and test in a clean/incognito profile — most perf bugs are invisible precisely because your dev environment is nothing like the field.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook that drives every instrument on this panel.
- [The concepts ladder](./high-level-lesson.md) — the ten rungs each tool lets you observe (this guide's ladder lives in `high-level-lesson.md`; there is no separate `concepts.md`).
- [L06 — Flame-chart profiler](./lessons/L06-flame-chart-profiler.md) — reading the Performance panel and cornering forced synchronous layout.
- [L07 — Layer explosion](./lessons/L07-layer-explosion.md) — the Layers panel and the VRAM cost of over-promotion.
- [L08 — RUM, INP percentiles & memory leaks](./lessons/L08-rum-inp-memory-leak.md) — field data, p75, and the three-snapshot heap technique.
- [Browser rendering pipeline](../browser-rendering-pipeline/_index.md) — the pipeline stages these instruments watch.
- [Web performance](../web-performance/_index.md) — the broader delivery-and-loading view.
- [Profiling & benchmarking](../profiling-benchmarking/_index.md) — measuring rigorously beyond a single flame chart.
