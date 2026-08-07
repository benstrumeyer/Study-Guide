---
title: "Web Performance — Core Web Vitals & the Frontend Critical Path: TOOLS"
tags: [web-performance, core-web-vitals, frontend, tools, study-guide]
---

# Web Performance: Tools

> The staff engineer's instrument panel for the frontend critical path — what each instrument answers, how to read it past the tutorial, the one power move, and the blind spot it will never show you.

A junior reaches for a tool to get a number. A staff engineer reaches for a tool to answer a *specific question they already have* — "why did p75 INP regress on the search route?" — and knows before opening it what a clean result and a damning result each look like. The tools below are not interchangeable. Field RUM tells you *what real users suffered*; a lab trace tells you *why*, in a controlled world that can lie about the field. Confusing the two is the single most common way people waste a week. Everything here maps back to the [concepts ladder](./concepts.md): the tools are how you produce the handles.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Field RUM (web-vitals library + attribution) | What did real users actually experience, at p75 and in the tail? | Always on. First thing you look at for any regression claim. |
| DevTools Performance panel (flame chart, interaction track) | *Why* is this slow — which task, which function, which pipeline stage? | You have a reproducible slow load or interaction and need the cause. |
| Network waterfall (DevTools Network / WebPageTest) | What loaded, in what order, and what serialized behind what? | LCP or first-paint problems; anything about the loading critical path. |
| Lighthouse | What's the lab summary and which category of problem dominates? | Triage and a first opinion — never as the final verdict. |
| WebPageTest | What does load look like on a real device, real network, filmstrip and all? | Reproducing a field issue the lab-on-your-laptop can't show. |
| Bundle analyzer (treemap) | Where does the JavaScript weight actually live? | Bundle-size and TBT problems; before any code-splitting work. |
| Coverage tool | How much shipped CSS/JS went unused on this view? | Hunting dead weight and over-eager bundling. |
| PerformanceObserver / Performance API | Can I capture a specific timing programmatically in prod? | Custom instrumentation, marks around your own critical work. |
| Request blocking / throttling | Is this third party the cause, and how bad on a slow device? | Isolating first-party from third-party; reproducing the slow tail. |

## Core tools, deeply

### Field RUM — the web-vitals library with attribution

**What it is.** A small script running in real users' browsers that captures LCP, INP, and CLS as they actually happen, and beacons them to an analytics pipeline. The version that matters carries *attribution*: not just "INP was 480 ms" but "the worst INP was on the filter dropdown's change handler, and the time split was mostly processing, not input delay."

**How a staff engineer actually uses it.** Not as a dashboard to glance at, but as the source of truth that *starts* every investigation and *closes* it. You never accept "the page feels slow" — you make the field data name the route, the metric, the percentile, and the offending element before anyone touches code. And you read it as a *distribution*: p75 is the pass/fail bar, but you deliberately watch p95 and p99, because a green p75 routinely hides a miserable tail of real people on mid-tier phones and cold caches. The loop is measure → find the worst real experience → reproduce → fix → confirm the field moved. A fix that doesn't move the field didn't happen.

**Power move.** Segment the field data — by device class, by route, by connection, by cold vs warm cache. The aggregate number is almost always a lie of averages; the story lives in the segment where it's bad. "Overall INP is fine, but Android + cold cache on /search is 900 ms" is an actionable sentence that the aggregate buried.

**Blind spot.** It tells you *that* and *where*, never *why* at the call-stack level. Attribution points at an element or interaction; it cannot show you the function that ran too long or the layout that thrashed. It also can't see what didn't happen — the users who bounced before the beacon fired are silently absent, which makes your tail look better than reality.

### DevTools Performance panel — the flame chart and interaction track

**What it is.** A recorder that captures everything the main thread did during a window — script execution, style, layout, paint, composite — and renders it as a flame chart you read top-down, plus an interaction track that isolates a single tap or keypress and its resulting work.

**How a staff engineer actually uses it.** With throttling on *first* — CPU slowdown and network throttling — because an unthrottled trace on a fast laptop hides exactly the long tasks that hurt real users. You record the *specific* interaction the field flagged, find the long task (the block over ~50 ms that blocked input), and walk its call tree down to the responsible function, all the while distinguishing three different costs that look similar: raw script execution, a *forced synchronous layout* (the purple recalc that a read-after-write triggered), and paint. Knowing which of the three you're looking at is what decides the fix — you yield differently for script than you refactor for layout thrash.

**Power move.** Use the interaction track to decompose one INP event into input delay / processing / presentation. That three-way split tells you the fix category before you read a single function name: input delay means the thread was already busy (yield the *other* work), processing means your handler is too heavy (chunk or offload it), presentation means the resulting render is expensive (fewer nodes, cheaper CSS).

**Blind spot.** It shows one load, on your machine, right now. It cannot see device diversity, real interaction sequences, third-party variance across sessions, or the warm-cache return visit. A trace that's clean here while the field burns is not a contradiction to resolve by re-recording — it's the signal that the cause is something the lab structurally cannot reproduce.

### The network waterfall

**What it is.** One horizontal bar per request, offset by start time and length, stacked in load order — the DevTools Network panel or the richer WebPageTest version with a connection view.

**How a staff engineer actually uses it.** To find the *shape* of the load, not to read individual rows. Two shapes are the whole game at the loading layer: a long flat gap before anything downloads (slow TTFB — the problem is upstream of the frontend, hand it to backend/CDN), and a staircase where each request only starts after a previous one finished (a request chain that serialized what should have been parallel). You look for the LCP resource and ask why it started when it did — discovered late in CSS? stuck behind a render-blocking script? demoted by an over-eager preload of something else?

**Power move.** Read the *priority* column, not just the timing. The browser assigns each request a priority, and the fastest wins are often reprioritization, not deletion — an LCP image sitting at Low because it was discovered in CSS is a `fetchpriority="high"` + preload fix, no bytes removed. The waterfall shows you the misprioritization the file-size view can't.

**Blind spot.** It shows *when* things loaded, not what they *cost the main thread* after loading. A script can arrive early and still wreck INP by executing for 300 ms; the waterfall shows the download bar finishing and says nothing about the damage that follows. Pair it with the Performance panel or you'll optimize arrival and miss execution.

### Lighthouse

**What it is.** An automated audit that runs a single throttled load and produces category scores plus opportunities. Available in DevTools, as a CLI, and inside PageSpeed Insights (which pairs it with field data).

**How a staff engineer actually uses it.** As a *triage opinion and a checklist*, never as the verdict. Its value is direction — "your biggest opportunity is render-blocking resources" points you at the right lesson — and its opportunities are hypotheses to confirm in the waterfall or a trace, not facts to act on blindly. When it's inside PageSpeed Insights, the real move is to read the *field* section (CrUX) first and treat the Lighthouse lab section as the debugging companion to it.

**Power move.** Run it in CI against a stable staging build to catch regressions as a gate, but budget on the *metrics and byte weights*, not the composite score — the 0-100 number is a weighted blend that hides which vital moved, and a passing score can mask a specific vital falling off a cliff.

**Blind spot.** It's one synthetic load in a clean environment. It cannot represent your real users' devices, real interaction sequences, or the p75 of the field — a page can score 100 and still fail real users, and score poorly while real users are fine on warm caches. Treat its number as a lab hypothesis, always.

### Bundle analyzer

**What it is.** A treemap of your production JavaScript bundles, each module sized by its byte contribution, so weight becomes visible as area.

**How a staff engineer actually uses it.** To turn "the app is big" into a *ranked list of named culprits*: a heavyweight date or utility library, a monolithic dependency where a lighter one exists, an entire icon set imported for three icons, the same dependency duplicated at two versions because two packages pinned different ranges. You read it before any splitting work, because you cannot optimize a bundle you haven't looked at, and the biggest wins are usually a single fat dependency, not a thousand small ones.

**Power move.** Hunt for *duplication* specifically — the same library present twice at different versions is pure waste that a size number never reveals but the treemap shows as two boxes with the same name. Deduping via the package manager often beats any amount of splitting.

**Blind spot.** It shows *shipped bytes*, not *executed cost* or *used bytes*. A large module that tree-shakes to nothing at runtime looks scary and isn't; a small module that runs an expensive init on the main thread looks safe and isn't. And it can't tell you what fraction of a module the current view actually uses — pair it with the coverage tool for that.

## Choosing under pressure

- **"A vital regressed in production."** Field RUM first, always — confirm it's real, find the route/metric/percentile/segment, read the attribution. Only then open a lab tool to reproduce. Reaching for Lighthouse or a local trace *before* the field has named the target is how you spend a day fixing something users never felt.
- **"LCP or first paint is slow."** Network waterfall first — this is a loading-order problem, and the shape (TTFB gap vs request-chain staircase vs a demoted LCP resource) tells you whether it's even a frontend problem. Then a trace only if the paint is late for a main-thread reason, not a network one.
- **"An interaction feels janky / INP is bad."** DevTools Performance panel with throttling, recording that exact interaction, using the interaction track to split input delay / processing / presentation. The waterfall is irrelevant here; the resource already loaded. The cost is execution, and only a trace shows it.
- **"The bundle / initial JS is too heavy."** Bundle analyzer to rank culprits, coverage tool to find dead weight on the view, then split by route. Don't start splitting from intuition — start from the treemap so effort flows to the fat boxes.

## Setup that pays rent

The incident is not the time to add logging. Everything that makes a fast diagnosis possible has to be in place *before* the regression lands.

- **Ship field RUM with attribution from day one.** An app without real-user vitals is an app debugging performance blind. Capturing LCP/INP/CLS *with* attribution is the difference between "search feels slow" and "the filter change handler's processing time regressed on Android." Add it before you think you need it, because you'll want the *before* baseline the day something breaks.
- **Wire a performance gate into CI.** A Lighthouse or bundle-size check against a stable staging build, budgeting on the specific metrics and byte weights (not the composite score), so a regression fails the pull request before a user feels it. Derive the thresholds from your measured baseline, not round numbers, or the team learns to ignore a gate that was never grounded.
- **Keep a known-good baseline trace and waterfall.** Save a reference profile of a healthy load and a healthy interaction. Debugging is comparison; without a baseline you're guessing whether 180 ms is normal or a regression.
- **Instrument your own critical work with marks.** Wrap the operations you care about — the expensive computation, the hydration boundary, the data-fetch-to-render window — in performance marks/measures via the Performance API, so a production trace attributes time to *your* named spans instead of anonymous stack frames.
- **Make third-party weight isolable.** Know how to reproduce the load with a given origin blocked, and keep third-party tags behind a mechanism you can flip. When the regression is a marketing tag, being able to prove it with request blocking is what turns a shouting match into a hand-off.

For the mechanisms these tools measure, climb the [concepts ladder](./concepts.md); for hunting the causes once a tool points the way, see the [debugging playbook](./debug.md).
