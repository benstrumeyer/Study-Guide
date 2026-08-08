# Perceived vs Actual Performance

> **The core mental move**: frontend performance has two faces — the measurable work the browser does (bytes, parses, renders, layout) and how fast the interface *feels* to a human. A technically heavy page can feel instant; a technically light one can feel glacial. Understanding which face you're fighting — and reaching for the right lever — is what separates optimization that ships from optimization that doesn't matter.

**Tier:** Advanced  ·  **Lesson handle:** For a slow interaction, separate the actual-performance levers (bundle size, render cost, blocking work, layout thrashing) from the perceived-performance levers (optimistic update, skeleton, prioritizing visible content, deferring offscreen work). Propose one fix from each column and predict its effect on a specific metric — INP, LCP, or FID.

---

## Intuition

You optimize a page until Lighthouse is green. A user tries it on a café Wi-Fi connection and says "it still feels slow." You check the waterfall — everything downloaded in under a second. What's happening?

The problem is that *users don't experience milliseconds; they experience transitions*. A blank white screen that resolves after 800 ms feels worse than a skeleton that populates after 1200 ms, even though the second page took longer. A button that doesn't visually react for 200 ms feels broken, even though 200 ms is imperceptibly short for audio. Perception is shaped by feedback, continuity, and causality — not raw duration.

This is why *perceived performance* and *actual performance* are two separate disciplines that happen to share some tools. Actual performance is about reducing real work: smaller bundles, fewer renders, tasks that don't block the main thread (Rung 3), layout that doesn't thrash the pipeline (Rung 2). Perceived performance is about designing the *waiting experience*: skeletons, progressive reveal, optimistic updates, prioritizing the pixels the user is looking at right now.

They interact — you can't skeleton your way past a 10 MB bundle forever — but they're solved with different levers, measured with different instruments, and felt in different ways. Conflating them leads to either wasted optimization work ("I shaved 200 ms off parsing but nobody noticed") or band-aids that hide real problems ("we added a spinner and called it done").

---

## What's Actually Happening

### The render/paint timeline from the user's eyes

When a user loads a page or triggers a transition, they aren't watching a performance trace. They're watching for *signals*: is anything happening? Is it the thing I asked for? Can I use it yet? These moments map roughly to the metrics that field data captures:

- **First Contentful Paint (FCP)** — something appeared. The blank-screen period ended.
- **Largest Contentful Paint (LCP)** — the main content (a hero image, the article body, the list heading) is rendered. The page *represents* itself. This is the first moment perception shifts from "loading" to "here."
- **Interaction to Next Paint (INP)** — when the user taps or clicks, how long until the screen visibly responds? This is the felt responsiveness of the whole session, not just load.

All three are *perception* metrics. They don't care how much work your server did; they care about when a human sees something meaningful. The render pipeline from Rung 2 is what produces these moments — FCP happens when the first paint completes, LCP when the largest element is painted, INP when a user-driven frame finally commits. Main-thread blocking (Rung 3) directly delays all of them: a 500 ms JavaScript task during load delays LCP by 500 ms; a 300 ms event handler delays INP by 300 ms.

### The RAIL model: thinking in user-centered windows

RAIL (Response, Animation, Idle, Load) is a mental model for framing performance budgets around what users can perceive, not around what's fast for a computer:

- **Response** — user input (tap, click, keypress) should produce visible feedback within ~100 ms before the interaction feels disconnected. This is the INP window.
- **Animation** — each frame of a scroll or transition should complete within ~16 ms (60 fps) to feel fluid. Going over means jank, which feels like the UI is fighting back.
- **Idle** — when nothing is happening, the browser has idle time; use it for deferred work (prefetching, lazy initialization) in small chunks, not in one blocking burst.
- **Load** — deliver enough content that the page is usable within the first few seconds; prioritize the critical path over everything else.

RAIL reframes "how fast is it?" as "fast enough for which human moment?" — which prevents both over-optimization (polishing a rarely-visited path) and under-optimization (ignoring a 2-second INP because the LCP is fine).

### Loading strategy: skeletons, progressive rendering, streaming

The single highest-leverage perceived-performance move at load time is controlling what the user sees *while content is arriving*, not just after it arrives.

- **Skeleton screens** replace the blank white period with a structural placeholder that matches the shape of the final content. The user sees the page's skeleton immediately; content fills in. Crucially, they convey *progress and structure* — "something is loading here" — rather than an indefinite spinner that conveys only "wait." Skeletons feel faster even when total load time is identical.
- **Progressive rendering** delivers content in priority order — above-the-fold content first, below-the-fold and secondary content deferred. On the server side, this is streaming HTML: the server sends the shell (navigation, above-fold layout) before expensive data queries complete, so the browser can paint and parse early. On the client side, it means avoiding a "render nothing until everything is ready" model in favor of showing partial data as it arrives.
- **Streaming** (server-side) pairs directly with Rung 6's server state model: instead of one round-trip that blocks on the slowest query, you stream partial results. The user sees critical content in 200 ms and secondary content in 800 ms, rather than everything in 800 ms.

None of these reduce actual bytes or actual work. They redistribute *when* the user sees results, and that redistribution is often worth more to perceived speed than shaving 100 ms off total load time.

### Optimistic UI: making causality feel instant

Optimistic UI (introduced in Rung 6's server-state model) is the most powerful perceived-performance lever for *interactions*, not just loads. The pattern: apply the user's action to local state immediately — as if the server already confirmed it — and sync with the server in the background. If the server succeeds (the common case), the user never waited. If it fails, roll back and surface an error.

From the user's perspective, the interface responded *instantly* to their input. The actual network round-trip happened, but they didn't feel it, because the UI committed its response on the near side of the network boundary. This is why some apps feel snappy despite slower network conditions — they've moved perception ahead of truth, deliberately and with a fallback.

The mental model: for any mutation, ask "what would the confirmed state look like?" and apply it speculatively. The cost is rollback complexity; the benefit is that every user on every network feels a near-zero INP for that interaction.

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Server

    User->>UI: Tap action (e.g. Like)
    UI->>UI: Apply expected result to local state
    UI-->>User: Update visible instantly
    UI->>Server: Sync request in background
    alt Server confirms
        Server-->>UI: Success
        Note over UI: No visible change, state was already correct
    else Server fails
        Server-->>UI: Error
        UI->>UI: Roll back local state
        UI-->>User: Surface error
    end
```

*The user's felt response happens before the network round-trip resolves; rollback only shows up on the failure path.*

### Perceived latency tricks: feedback, continuity, and causality

Beyond skeletons and optimistic updates, several lower-effort moves exploit how human perception works:

- **Instant visual feedback on input**: a button that visually depresses on mousedown — before any work starts — closes the "did it register?" loop. A 50 ms visual ack feels faster than a 50 ms processing delay with no feedback.
- **Prioritizing the viewport**: defer loading, rendering, and hydrating anything the user can't see right now. Images below the fold, tabs that aren't active, panels that are collapsed — all of these can wait. The user's attention is above the fold; serve it first.
- **Transition continuity**: animated transitions between states (adding an item to a list, expanding an accordion) give the eye something to follow, reducing the jarring snap of instant state changes. A 150 ms ease feels smoother than an instant repaint even though it takes longer.
- **Progress over completion**: a progress bar that moves, even if the rate is estimated, feels faster than an indefinite spinner. Showing partial results as they arrive feels faster than blocking on the complete set.

### When actual performance is the real culprit

Perceived-performance tricks have limits. When the *actual* work is large enough, no amount of skeleton design covers it:

- **Large JavaScript bundles**: parsing and compiling JS happens on the main thread (Rung 3). A 2 MB uncompressed bundle can block the thread for hundreds of milliseconds before any user code runs — no skeleton or streaming can hide that. The fix is real: code splitting (load only the JS needed for the current view), tree shaking (remove unused code), and deferring non-critical scripts.
- **Long tasks**: any synchronous JS task over ~50 ms that runs on the main thread directly delays INP. A click handler that synchronously processes a large array, or a render pass that recomputes a massive tree, blocks input from being acknowledged. The fix: break work into smaller chunks (yielding back to the event loop between them), offload to a Web Worker, or defer with `requestIdleCallback`.
- **Layout thrashing**: repeatedly reading layout properties (offsetWidth, getBoundingClientRect) and writing style in alternating synchronous calls forces the browser to flush and recalculate layout between each read — Rung 2's pipeline re-triggered in a tight loop. This tanks frame rate, causing real jank that no skeleton can address.
- **Bundle and resource sequencing**: if your critical CSS is blocked by a slow font, or your LCP image is discovered late in the waterfall because it's in a CSS background-image rather than an `<img>`, these are actual loading-order problems that only structural fixes resolve.

The discipline is to reach for actual-performance fixes when the *root* problem is too much work, and perceived-performance design when the root problem is feedback timing. Applying skeletons to a page that blocks the main thread for 2 seconds treats the symptom; reducing the long task treats the cause.

### Measuring both: lab vs field, and the felt metrics

Lab tools (Lighthouse, Chrome DevTools Performance panel, WebPageTest) run in controlled conditions and give you flame charts, waterfall diagrams, and scripted metric scores. They're invaluable for diagnosing *what* is happening — finding the long task, identifying the render-blocking resource, profiling the slow component tree. They're synthetic: real users on real networks in real contexts will differ.

Field data (Core Web Vitals via Chrome User Experience Report, Real User Monitoring) captures what your actual users experienced. LCP, INP, and CLS in the field reflect real network conditions, real devices, and real interaction patterns. Field data tells you *whether* a problem exists; lab tools tell you *why*.

The discipline is to use both:
- **Field data** sets the priority: if INP is poor in the 75th percentile of your user base, that's the thing to fix — regardless of what your laptop's Lighthouse run says.
- **Lab tools** diagnose the cause and verify fixes: profile the interaction that's causing the poor INP, find the long task or forced layout, fix it, confirm it's gone.

The "felt metrics" — LCP, INP, CLS — are useful precisely because they're defined around human perception thresholds. LCP above 2.5 s crosses into "feels slow to load." INP above 200 ms crosses into "feels unresponsive." CLS above 0.1 crosses into "layout is jumping around on me." These aren't arbitrary numbers; they're where field research showed user satisfaction dropping. They are the right success criteria for this rung.

---

## The Workflow (copy this)

To diagnose and improve performance on a screen or interaction:

**Step 1: Separate perceived from actual.** Name the symptom ("it feels slow to load," "clicking feels laggy," "the layout jumps"). Decide which face of performance this is before reaching for a tool.

**Step 2: Measure field data first.** Check CWV field data (CrUX, RUM) to confirm there's a real problem and identify which metric is poor — LCP, INP, or CLS. This prevents optimizing the wrong thing.

**Step 3: Profile in the lab.** Use DevTools Performance panel (or Lighthouse) to find the cause. For poor LCP: find the waterfall, identify the render-blocking resources, find when the LCP element is fetched and painted. For poor INP: record the interaction, find the long task in the flame chart. For CLS: find which element shifts and when.

**Step 4: Apply the right lever.** Actual-performance problems (long tasks, large bundles, layout thrash) need structural fixes — code split, yield, batch DOM reads/writes. Perceived-performance problems (blank screen, slow feedback, jarring transitions) need design fixes — skeleton, optimistic update, instant visual ack, prioritize viewport.

**Step 5: Verify the fix in both lab and field.** Confirm the specific metric improved in a lab run. Then wait for field data (or a staged rollout) to confirm real-user improvement. A lab improvement that doesn't appear in field data means the actual user condition differs from your test.

```mermaid
flowchart TD
    A["Name the symptom<br/>(slow load, laggy tap, jumpy layout)"] --> B["Measure field data<br/>(CrUX, RUM)"]
    B --> C{"Which metric is poor?"}
    C -->|LCP| D["Profile lab: find render-blocking resources"]
    C -->|INP| E["Profile lab: find long task in flame chart"]
    C -->|CLS| F["Profile lab: find the shifting element"]
    D --> G{"Root cause?"}
    E --> G
    F --> G
    G -->|Too much actual work| H["Structural fix:<br/>code split, yield, batch DOM ops"]
    G -->|Missing feedback| I["Design fix:<br/>skeleton, optimistic update, visual ack"]
    H --> J["Verify in lab, then confirm in field"]
    I --> J
```

*The branch at "root cause" is the whole discipline — same poor metric, two different families of fix.*

---

## Produce the Artifact

The artifact is a **performance diagnosis split** — separating actual-performance from perceived-performance levers for a concrete interaction.

**Scenario:** A social app's feed page. Users report it "feels slow and janky." Initial investigation surfaces a 900 ms LCP, occasional layout jumps as images load, and a noticeably laggy Like button (tapping it takes ~300 ms to visually respond).

**Actual-performance column (measurable work):**

- The feed's JavaScript bundle is 1.1 MB uncompressed — it's the same bundle as the entire app, loaded unconditionally. Splitting the bundle so the feed loads only its own code reduces parse/compile time and improves FCP and LCP directly.
- The Like button's tap handler synchronously re-renders the entire feed list to update one item's like count — a long task (~280 ms) that blocks INP. Fixing: update only the affected item (targeted mutation, Rung 5 reconciliation), reducing the task to ~15 ms. INP drops from ~300 ms to ~20 ms.
- Feed images have no `width`/`height` attributes, so the browser doesn't know their dimensions before they load — they shift layout as they arrive, causing CLS. Fix: add explicit dimensions so space is reserved.

**Perceived-performance column (felt experience):**

- The feed renders nothing until all posts are fetched (~700 ms). Replace with a skeleton that shows placeholder post shapes immediately. LCP time (actual) hasn't changed, but FCP drops to ~100 ms and the "blank screen" period disappears. Users stop reporting "it feels slow to load."
- The Like button waits for server confirmation before updating the count. Apply optimistic UI (Rung 6): immediately increment the count and toggle the heart on tap; revert on failure. The interaction now feels instantaneous even though the network round-trip still takes 200 ms.
- Images pop in fully formed, causing a visual jar. Add a CSS fade-in on image load: the content arrives at the same time, but the transition gives the eye continuity.

**Predicted metric outcomes:**

- Bundle split + targeted re-render: INP ~300 ms → ~20 ms (actual fix, field INP improves).
- Image dimensions: CLS 0.18 → ~0.01 (actual fix).
- Skeleton: FCP improves; user-reported "feels slow to load" drops (perceived fix — total LCP bytes unchanged).
- Optimistic Like: user-reported "laggy button" disappears (perceived fix — INP for this interaction was already fixed; this is feedback timing).

**The key insight:** The Like button had *both* an actual-performance problem (280 ms long task) and a perceived-performance problem (no instant feedback). Fixing only the optimistic UI would have removed the perception of lag while hiding the remaining 280 ms main-thread block — fine for this button but a budget leak that would compound. Fixing only the long task would have made the interaction technically fast but still feel slow without immediate visual feedback. Both fixes were necessary, from different columns.

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant MainThread

    User->>User: Before, both fixes applied

    User->>UI: Tap Like
    UI->>UI: Optimistic toggle, increment count
    UI-->>User: Visible response in ~20ms
    UI->>MainThread: Targeted mutation, update one item
    Note over MainThread: ~15ms, not a full re-render
    MainThread-->>UI: Commit
```

*Removing the 280ms full re-render (actual fix) and adding the optimistic toggle (perceived fix) both had to happen, the button was slow for two unrelated reasons.*

---

## Pitfalls

### Pitfall 1: Skeletons over structural problems

Adding skeleton screens to a page that blocks the main thread for 1.5 seconds before rendering doesn't fix the block — it just hides the blank screen for the first 100 ms before the block begins. Skeletons are a perceived-performance tool; they don't reduce actual work. When LCP or INP is poor in field data, profile for long tasks and render-blocking resources before reaching for skeleton design.

### Pitfall 2: Optimizing the lab, ignoring the field

A Lighthouse score is a snapshot on a fast machine with a throttled network simulation. Real users are on low-end Android devices, cellular networks, and browser versions you don't test. Field data (CWV, RUM) is the ground truth. Optimizing Lighthouse without checking whether field metrics improve is optimizing for the wrong audience.

### Pitfall 3: Optimistic UI without rollback

Applying optimistic updates (Rung 6) without handling server errors leaves users in a false state. The count shows 42 likes; the server rejected the request; the actual count is 41. The UI never corrected. Optimistic UI requires an explicit rollback path and, for mutations with meaningful failure modes, error surfacing. The perceived-performance win is real only when the common path works *and* the failure path recovers.

### Pitfall 4: Animating the wrong properties

Adding CSS transitions to improve continuity is a perceived-performance move, but animating layout-triggering properties (width, height, margin, padding) forces the pipeline through layout and paint on every frame (Rung 2) — the animation creates *actual* jank. Animate only transform and opacity; these run on the compositor thread and don't trigger layout or paint.

### Pitfall 5: Deferring too aggressively

Lazy-loading and deferring offscreen content is correct, but over-application defers content the user scrolls to immediately — causing a visible pop-in on fast scroll. The discipline: defer what is genuinely out of viewport at load time, but pre-fetch or eager-load content that's one viewport-height away. Intersection Observer with a generous rootMargin is the standard tool.

### Pitfall 6: Treating INP and FID as the same metric

First Input Delay (FID) measured only the delay before the *first* interaction on a page was processed. INP (Interaction to Next Paint) measures the worst-case interaction latency across the entire page session. A page with a fast first click but a sluggish click after heavy data loads will score well on FID and poorly on INP. INP replaced FID in Core Web Vitals because it better captures the sustained responsiveness users actually feel.

---

## Terms Used

- **Perceived performance** — how fast an interface *feels* to a user; shaped by feedback, continuity, and progressive reveal, not just raw duration.
- **Actual performance** — measurable browser work: bytes downloaded, JS parsed and executed, render pipeline stages triggered, main-thread time used.
- **LCP (Largest Contentful Paint)** — when the main content element is rendered; the primary measure of load-time perception.
- **INP (Interaction to Next Paint)** — time from user input to the next visual frame; the primary measure of interaction responsiveness across a session.
- **CLS (Cumulative Layout Shift)** — unexpected layout movement during load or interaction; measured as a score from 0 (stable) to higher values (unstable).
- **RAIL** — a user-centered performance model: Response (~100 ms), Animation (~16 ms/frame), Idle (deferred work), Load (usable quickly).
- **Core Web Vitals (CWV)** — Google's field-data metrics (LCP, INP, CLS) that define "good" user experience thresholds for the web.
- **Skeleton screen** — a structural placeholder rendered before content arrives, matching the shape of the eventual content; reduces perceived blank-screen time.
- **Progressive rendering** — delivering content in priority order (above-fold first, secondary content deferred) rather than blocking on all content.
- **Optimistic UI** — applying a mutation's expected result to local state immediately, before server confirmation; rolling back on failure (see Rung 6).
- **Long task** — any synchronous JS task exceeding ~50 ms on the main thread; blocks input handling and delays INP.
- **Layout thrashing** — repeatedly alternating between reading layout properties and writing style, forcing the browser to flush layout on each read (see Rung 2).
- **Lab data** — synthetic performance measurements (Lighthouse, DevTools) in controlled conditions; good for diagnosis.
- **Field data** — real-user measurements (CrUX, RUM); the ground truth for whether users experience a problem.
- **Code splitting** — breaking a bundle into smaller chunks loaded on demand, so the critical path doesn't pay for all code upfront.

---

## Going Deeper

**What to read next:**

- web.dev/performance — Google's canonical reference for Core Web Vitals; the LCP, INP, and CLS explainers are each precise and concise.
- Philip Walton, "Defining the Core Web Vitals thresholds" — explains why the 2.5 s / 200 ms / 0.1 numbers exist; grounds them in field research.
- Jake Archibald, "In The Loop" (JSConf Asia 2018, available on YouTube) — the clearest visual explanation of the event loop, task scheduling, and why main-thread blocking kills INP; connects directly to Rung 3.
- "The Illusion of Speed" (various UX research) — surveys the perception studies behind skeleton screens, progress indicators, and optimistic UI; explains *why* the tricks work.

**Practice:**

Open Chrome DevTools on a page you own or use daily. Open the Performance panel and record a page load. Find the LCP event marker — what element is it, and when is it painted? Find the longest task in the flame chart — what is it, and does it overlap with user interaction? Now, separately, enable Network throttling (Slow 3G) and reload — watch FCP and note the blank-screen period. Sketch one actual fix (reduce that long task or split its bundle) and one perceived fix (what would you show in that blank-screen period?). This is the core diagnostic loop; practice it until it's fluent.

**Bridge to Rung 9:**

Performance is largely about what the browser renders and when — but there's a contract that governs *how* what gets rendered should behave for everyone, including users who navigate by keyboard or screen reader. The next rung is accessibility: honoring the platform's built-in semantics so that a fast, well-structured UI is also one everyone can operate.
