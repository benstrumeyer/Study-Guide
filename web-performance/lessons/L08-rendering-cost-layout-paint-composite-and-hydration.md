# Rendering Cost — Layout, Paint, Composite, and Hydration

> **The browser is an assembly line, not a light switch**: touch an early station and every downstream station reruns; touch only the final station and the rest of the factory never wakes up.

**Tier:** Advanced  ·  **Lesson handle:** A reworked expensive animation or janky scroll made compositor-only (or correctly using `content-visibility`/`contain`), one read-after-write layout-thrash loop fixed by batching, and a short note judging whether the page's hydration model fits its interactivity.

---

## Intuition

Picture a car assembly line. Station 1 stamps the body panels (style). Station 2 welds and measures the frame (layout). Station 3 sprays paint (paint). Station 4 bolts the completed car onto its wheels and rolls it out the door (composite).

If you change a measurement at Station 2 — say, you decide the door opening needs to be two centimeters wider — every worker downstream has to redo their job. The painter re-masks and re-sprays. The finisher re-installs the trim. Nothing downstream can skip because they were all working from measurements that are now wrong.

If you change *only* the color of the paint at Station 3, Station 2 (measurements) never hears about it. The frame is already welded. Only the painter and the finisher downstream have to act.

If you change *only* the final position of the car on the floor — how far it rolls out, its translation in space — you do not re-stamp, re-weld, re-spray, or re-paint anything. You just move the completed unit. That is composite-only work: all four stations are intact; only the last handoff changes.

This is exactly the browser's rendering pipeline. Every CSS property you touch, every DOM mutation you make, lands at a particular station. The browser cannot skip any downstream station after the one you touched. Knowing which station a property hits is not trivia — it is the difference between an animation that stays silky at 60 frames per second and one that judders whenever the main thread sneezes.

---

## What's actually happening

### The four pipeline stages

**Recalculate style** is the first station. The browser takes the raw CSS rules, applies selector specificity, handles inheritance, and resolves computed values for every element in the DOM. When a class changes, a style attribute is written, or a pseudo-class toggles (like `:hover`), the browser marks affected elements as needing a style recalculation. This pass is generally fast unless the selector complexity is extreme or the DOM is enormous, but it is the mandatory gate before anything downstream can run.

**Layout** (also called reflow) is the geometry station. Given the computed styles, the browser calculates the position and size of every box — width, height, top, left, margins, paddings, borders — and writes those numbers into the layout tree. Layout is expensive because it is deeply cascading: changing the width of a parent can change the width of every child, their children, and their neighbors in a flex or grid container. Layout is also the most common performance landmine because JavaScript can *force* it to run synchronously mid-script.

**Paint** is the rasterization station. The browser takes the sized, positioned elements and draws their visual appearance — colors, backgrounds, borders, box shadows, text glyphs — into bitmaps called layers. Paint does not know about position on screen; it just renders pixels as if each element's layer were its own private canvas. Paint is expensive when layers are large, when they have complex effects like gradients or blur, or when many layers need repainting simultaneously.

**Composite** is the final station. The GPU takes all the painted layers and assembles them into the final frame you see. It handles translation, rotation, scale, and opacity of layers without touching the pixel data inside them. Moving a layer one pixel to the right is a matrix multiply on the GPU — trivially cheap — not a re-paint of the pixels inside. This is why compositing is fast.

### Which property hits which stage

This is a concrete, learnable map. It is not exhaustive but it covers the properties you will encounter most often.

Properties that trigger **layout**: `width`, `height`, `min-width`, `max-width`, `padding`, `margin`, `border-width`, `top`, `left`, `right`, `bottom`, `position` (when switching between static and positioned), `display`, `flex-*`, `grid-*`, `font-size`, `line-height`, `overflow`. Changing any of these forces the browser to redo geometry for the affected element and potentially for many of its ancestors and siblings. This is the most expensive tier.

Properties that trigger **paint** (but not layout): `color`, `background-color`, `background-image`, `border-color`, `box-shadow`, `text-shadow`, `outline`, `border-radius` (when not composited). These skip the geometry recalculation but still require rasterizing new pixels. The cost is proportional to the painted area and complexity of the effect.

Properties that can be handled **compositor-only**: `transform` (translate, scale, rotate, skew), `opacity`, `filter` (with some restrictions), `will-change` (when it causes promotion). These are the properties you should reach for first when building animations. They do not cause layout or paint on the main thread; the compositor thread handles them entirely on the GPU, independently of whatever JavaScript is blocking the main thread.

The practical takeaway: if you want to move an element, use `transform: translateX()` instead of animating `left`. If you want to fade something, use `opacity` instead of toggling `background-color` from opaque to transparent. If you want to scale something, use `transform: scale()` instead of animating `width` and `height`.

```mermaid
flowchart TD
    A[Property changes] --> B{"Which category?"}
    B -->|"width, padding, top, display"| C[Layout]
    B -->|"color, box-shadow, background-image"| D[Paint]
    B -->|"transform, opacity"| E[Composite]
    C --> D --> E
```
*Entering the pipeline further left means every station to the right must rerun too.*

### Why compositor-only animation is smooth under load

The browser's main thread is a single queue handling JavaScript execution, style recalculation, layout, paint, and event dispatch. When your JavaScript runs a heavy computation or a library triggers an avalanche of re-renders, the main thread is occupied for tens or hundreds of milliseconds. During that time it cannot run animations that depend on layout or paint — those stages need the main thread.

The compositor thread runs separately. It is watching a list of layer transforms and opacities and blending them on the GPU at whatever rate the display requests. When the main thread is buried in work, the compositor thread keeps blending. An element animating with `transform` will glide across the screen at 60 fps even while your main thread is technically "busy." An element animating with `left` will stutter the moment any meaningful script runs, because `left` forces layout on the main thread.

This is why the distinction between compositor-only and layout-triggering properties matters so much for INP and for scroll/animation smoothness: it determines whether performance degrades gracefully under concurrent load or falls off a cliff.

### Promoting deliberately with `will-change`

`will-change` is a hint to the browser that an element is about to change. When you write `will-change: transform`, the browser promotes that element to its own compositor layer *before* the animation starts, so there is no jank on the first frame while it builds the layer.

The correct use is narrow: apply it to elements that genuinely animate, shortly before the animation begins, and remove it when the animation ends. A common pattern is to apply `will-change: transform` in a JavaScript hover handler or on an animation start class and remove it when the animation ends.

The failure mode is applying `will-change` broadly as a "performance optimization" across many elements. Every promoted layer consumes GPU memory for its backing texture. A page with dozens or hundreds of promoted layers can exhaust GPU memory, causing the browser to swap layers back to software rendering — which is both slower and more expensive than if you had never used `will-change` at all. This is the layer explosion failure mode. On mobile devices with limited GPU memory, it can degrade performance catastrophically. The rule: use `will-change` surgically, not preventively.

### `content-visibility`: skipping off-screen rendering work

`content-visibility: auto` is a CSS property that tells the browser it can skip layout and paint for elements that are not in the viewport. It is conceptually powerful: if you have a long article with ten sections, the browser can fully render only the first section, skipping the geometry and painting work for sections that are scrolled far offscreen. When the user scrolls toward those sections, the browser renders them just in time.

The rendering savings can be substantial on pages with large amounts of content below the fold.

The required companion is `contain-intrinsic-size`. When the browser skips rendering an element, it has no computed dimensions for it. Without `contain-intrinsic-size`, all the skipped elements collapse to zero height and the scrollbar geometry becomes wildly wrong — the page looks much shorter than it is, and the scrollbar thumb jumps as sections render. `contain-intrinsic-size` gives the browser a placeholder size to use for layout purposes even when the element's contents are not rendered.

The wrong use is applying `content-visibility: auto` to elements that are visible on first load, including above-the-fold content. Doing so tells the browser it *may* skip rendering work that it absolutely needs to do immediately — at best it has no effect; at worst it can delay the LCP element from rendering and hurt your most visible metric.

`content-visibility: hidden` is the stricter variant that behaves like `display: none` for rendering purposes but preserves the element's rendered state (so revealing it later is instant). Use it for content that should be rendered once and then hidden, like an off-screen panel.

### `contain`: isolating a subtree from the rest of the page

`contain` is a CSS property that declares a containment boundary around a subtree, informing the browser that changes inside that subtree cannot affect the geometry, painting, or style of elements outside it.

`contain: layout` means nothing inside this element affects the outside layout, and vice versa. The browser can skip checking this subtree when recalculating layout for an unrelated change elsewhere on the page.

`contain: paint` means nothing inside can visually overflow the element's border box, so the browser can skip repainting this subtree when something outside changes, and can skip painting it when it is offscreen.

`contain: strict` is shorthand for layout + paint + size + style containment, the most aggressive option.

The value for component-based architectures is real: a self-contained widget (a chat bubble, a data table, a card) marked with `contain: strict` can be laid out and painted independently of the rest of the page. A style change inside it does not trigger a global layout recalculation. On pages with many independent components rendering and updating simultaneously, this can meaningfully reduce rendering overhead.

### Layout thrashing

Layout thrashing is one of the most damaging and most invisible performance problems in frontend JavaScript. Here is how it happens.

The browser is smart about layout: it does not recalculate geometry after every single style write. Instead it batches up pending style writes and runs layout once, just before it needs to paint. This is called the "pending layout" optimization.

But there is a catch: whenever JavaScript *reads* a layout property — `offsetWidth`, `offsetHeight`, `getBoundingClientRect()`, `scrollTop`, `clientHeight`, and a long list of others — the browser must give back a fresh, accurate answer right now, not a stale one. If there are pending style writes sitting in the queue, the browser has to flush them and run layout synchronously before it can return the value.

In a loop, this becomes catastrophic:

```javascript
// thrashing version
for (let i = 0; i < items.length; i++) {
  const height = items[i].offsetHeight;      // READ — forces layout flush
  items[i].style.height = height + 10 + 'px'; // WRITE — queues a pending change
}
// Next iteration: READ again — flushes again. Layout runs N times.
```

Each iteration forces a synchronous layout recalculation (a forced reflow). On a list of a hundred items, you have just made the browser run layout a hundred times where once would have sufficed. This shows up in the DevTools flame chart as purple "Recalculate Style" and "Layout" blocks clustering densely in a tight band, often annotated with "Forced reflow."

```mermaid
sequenceDiagram
    participant JS as JS loop
    participant Engine as Layout engine
    loop each item
        JS->>Engine: read offsetHeight
        Engine-->>JS: flush pending writes, run layout, return value
        JS->>Engine: write style.height
        Note over Engine: change queued, not yet applied
    end
```
*Every read finds a dirty queue, so the browser pays for a full layout pass on every single iteration.*

The fix is to separate reads from writes:

```javascript
// batched version — reads first
const heights = items.map(item => item.offsetHeight);

// writes second — browser now runs layout once before painting
heights.forEach((height, i) => {
  items[i].style.height = height + 10 + 'px';
});
```

All reads happen before any writes. The writes queue up in the browser's pending-layout buffer. Layout runs exactly once, before paint. You have reduced N forced reflows to zero.

When you cannot restructure a loop this cleanly — perhaps because the read depends on the previous write — `requestAnimationFrame` can help by deferring the work to the next frame boundary. Libraries like FastDOM formalize the read/write batching pattern. But the conceptual solution is always the same: never interleave reads and writes to layout properties.

### Hydration cost

Server-Side Rendering (SSR) sends the browser a complete HTML document. The user sees content quickly — the LCP image paints, the text is readable. But the page is not yet interactive. The HTML is a static picture. Buttons do nothing. Forms do not submit. Scroll handlers do not fire.

To make the page interactive, the JavaScript framework must download, parse, and execute the client-side bundle, then walk the entire server-rendered DOM tree, claim ownership of each element, and attach event listeners. This process is called hydration. Until it completes, the page has what some practitioners call "the uncanny valley" effect: it looks like a working page but responds to taps and clicks with silence.

The dead window between first paint and hydration completing is one of the most impactful sources of poor INP scores and high Total Blocking Time on SSR applications. A large bundle means more parsing. A complex component tree means more reconciliation during hydration. Every millisecond the main thread spends hydrating is a millisecond it cannot spend responding to a user who is tapping a button they can already see.

```mermaid
sequenceDiagram
    participant Server
    participant Browser
    participant User
    Server->>Browser: full HTML (SSR)
    Browser->>User: paint content, LCP fires
    Note over User: page looks done, but taps do nothing
    Browser->>Browser: download, parse, execute JS bundle
    Browser->>Browser: walk DOM, attach event listeners
    Browser->>User: page becomes interactive
```
*The uncanny valley is this gap: everything the user sees exists before the browser has finished wiring it up.*

### Architectural responses to hydration cost

**Partial hydration** hydrates only the components that need to be interactive and leaves purely static markup as plain HTML. A pricing table with no interactivity, a static hero section, a text article — these can remain server-rendered HTML without a client-side component wrapper or event listeners. The savings come from the fact that the hydration cost scales with the number of hydrated components; reducing that number directly reduces cost. The challenge is that most frameworks were designed to hydrate the entire tree, and partial hydration requires either a framework that natively supports it or careful manual partitioning.

**Progressive hydration** hydrates components in priority order over time rather than all at once. Critical interactive components near the top of the page — the nav, the search box, the first CTA — hydrate first and become responsive immediately. Below-the-fold components hydrate later, often idle-scheduled. The user-visible effect is that the parts they are most likely to interact with first become interactive fastest. The tradeoff is implementation complexity: you need to explicitly rank components and manage the hydration queue.

**Selective hydration** (as implemented in some frameworks) defers a component's hydration until the user actually interacts with it — hovering, tapping, or scrolling it into view. The approach takes partial hydration further: components that the user never interacts with on a given visit are never hydrated at all. The risk is that the very first interaction with a component has a small delay while its hydration runs. For rarely-used components deep in a page this is usually a worthy tradeoff; for the primary call-to-action it may not be.

**Islands architecture** treats an SSR page as a largely static document with isolated interactive "islands" — a comment widget, a product picker, a live search box — each of which hydrates independently. The surrounding HTML is never touched by any framework client-side. Islands are loaded and hydrated individually, often with separate small bundles, so the main thread never has to hydrate the whole page in one pass. The page is fast to interactive because there is almost nothing to hydrate globally. The constraint is that islands do not share state directly; inter-island communication requires explicit coordination (events, global stores). This architecture is best suited to content-heavy sites where most of the page is static and interactive regions are well-defined and independent.

**Streaming SSR** changes the delivery model rather than the hydration model. Instead of waiting for the entire HTML document to be ready server-side before flushing the response, the server streams HTML in chunks. The browser can start parsing and rendering the first chunk — typically the shell, the above-fold content, the critical CSS — while the server is still computing later chunks. The user sees meaningful content earlier. When each HTML chunk arrives with its associated component JavaScript, that component can hydrate independently rather than waiting for the entire page's JS to load. React's `Suspense`-based streaming, for example, lets the server flush a loading boundary immediately and fill in the heavy-to-compute content when it is ready. The net effect is that content and interactivity arrive progressively.

None of these approaches is free. Partial hydration requires framework support or careful handcrafting. Progressive hydration requires explicit priority assignments. Selective hydration introduces first-interaction latency. Islands architecture constrains state sharing. Streaming SSR requires a server that supports streaming responses and a framework that understands boundary-based flushing. The question to ask is not "which one is best" but "what is the interactivity profile of this page?" A mostly-static marketing page with one email signup form is an ideal islands candidate. A deeply interactive single-page application where every component has state may be poorly served by any of these approaches and benefits more from aggressive code-splitting and yielding on the client.

---

## The workflow (copy this)

**Step 1 — Record a trace of the janky interaction or scroll.**
Open Chrome DevTools, go to the Performance tab, enable CPU throttling (4x or 6x is realistic for a mid-range Android device), and record ten seconds while reproducing the jank. Save the trace.

**Step 2 — Identify layout-triggering or paint-triggering animations.**
In the trace, look for "Recalculate Style" and "Layout" blocks that appear on every animation frame. If your animation fires 60 times per second and you see 60 Layout blocks, you are triggering layout on every frame. Find the call stack inside the Layout block — it will point to the CSS property causing it.

**Step 3 — Replace layout-triggering properties with transform/opacity.**
If you are animating `left`/`top`, switch to `transform: translate()`. If you are animating `width`/`height`, consider `transform: scale()` — though be aware scale changes the visual size without changing layout flow, so it is appropriate for things like modals and cards but not for flow-affecting resizes. If you are animating `background-color` for fade effects, `opacity` on a wrapping element is the compositor-only equivalent.

**Step 4 — Verify the animation is now compositor-only.**
Re-record. The Layout blocks should be gone from the animation frames. In the Layers panel, confirm the element has its own layer. If you added `will-change: transform`, confirm it is only on elements that actually animate, and check GPU memory in the Memory panel for unusual growth.

**Step 5 — Find layout thrashing.**
In the same trace, look for the telltale purple "Forced reflow" warnings — they appear as annotations on Layout blocks in the main thread lane. Click one; the call stack will point to the JavaScript line that triggered the forced synchronous layout (the read that followed the write).

**Step 6 — Batch reads before writes.**
Find the loop or sequence causing the thrash. Identify every layout-property read and every style write. Restructure: all reads first, collect the values, then all writes in a second pass. Re-record and confirm the forced-reflow warnings are gone.

**Step 7 — Audit `content-visibility` and `contain` candidates.**
Scan the page for long lists, paginated feeds, long articles, or repeated cards. Apply `content-visibility: auto` with an estimated `contain-intrinsic-size`. Check that nothing in your viewport-critical content (above-the-fold LCP candidates) is wrapped in it. Test scrollbar behavior; adjust `contain-intrinsic-size` estimates if the scrollbar jumps.

**Step 8 — Judge the hydration model.**
Answer these questions: What fraction of this page's elements need client-side interactivity? How large is the framework's hydration bundle? How long does hydration take on a simulated mid-range device (look at TBT in Lighthouse)? Is the page content-first (articles, marketing, docs) or interaction-first (dashboards, editors, forms)? Write a short note — two to four sentences — that states the current hydration approach, whether it fits the page's interactivity profile, and what alternative (if any) would reduce the dead window.

---

## Produce the artifact

A completed audit looks like this. Adapt it to your specific page.

```markdown
## Rendering Cost Audit — [Page Name] — [Date]

### Animation audit
| Element / Effect        | Before         | After                    | Stage saved     |
|------------------------|----------------|--------------------------|-----------------|
| Hero card hover lift   | top: -4px      | transform: translateY(-4px) | Layout + Paint |
| Sidebar fade-in        | opacity: 0→1   | opacity: 0→1 (already ok) | —              |
| Skeleton pulse         | background-color | opacity on overlay     | Paint           |
| Modal scale-in         | width/height   | transform: scale()      | Layout + Paint  |

will-change usage:
- Applied only to .modal-overlay (while open), removed on animationend. ✓
- Removed blanket will-change: transform from .card — was on 80 elements, unnecessary.

### Layout thrash audit
| Location                      | Trigger                      | Fix applied              |
|-------------------------------|------------------------------|--------------------------|
| carousel.js:47 (resize loop)  | offsetWidth read after width write | Batch reads before writes |
| virtualList.js:112            | getBoundingClientRect in render | Moved to ResizeObserver, cached |

Forced reflow warnings before: 12 per scroll event
Forced reflow warnings after: 0

### content-visibility / contain audit
- Applied content-visibility: auto + contain-intrinsic-size: 0 400px to
  .article-section (sections 2–10, all below fold). ✓
- Verified section 1 (LCP candidate) has NO content-visibility applied. ✓
- Added contain: layout paint to .product-card (200 instances in grid). ✓

### Hydration model assessment
Current approach: Full React SSR hydration, bundle ~280 kB gzipped.
TBT on simulated Moto G4 (Lighthouse): ~620 ms.

This is a product listing page. ~15% of components (filters, add-to-cart buttons,
quantity steppers) need interactivity. ~85% is static product data and images.

Verdict: Full hydration is over-serving this page. Islands architecture or partial
hydration targeting only filter/cart components would reduce TBT substantially.
Streaming SSR would help perceived speed but would not reduce hydration cost alone
since the bundle is the bottleneck, not server compute time.

Recommended next step: evaluate framework support for islands or partial hydration;
measure TBT delta with a PoC that hydrates only .filter-panel and .add-to-cart.
```

---

## Pitfalls

**Pitfall 1: Animating `width`/`top` instead of `transform`.**
The tell: you have a smooth-looking animation in a low-load demo that stutters when any other script runs on the page.
Fix: any animation that moves an element should use `transform: translate()`. Any animation that scales an element should use `transform: scale()`. Check the DevTools Performance trace; layout blocks appearing on every animation frame confirm the problem.

**Pitfall 2: `will-change` on everything as a "free speed-up".**
The tell: you added `will-change: transform` to your card components globally (in a base stylesheet or a component's default styles) "just in case," and now users on low-memory devices report sluggish scrolling or visual glitches.
Fix: `will-change` is a cost, not a benefit, unless animation is imminent. Remove it from static elements. Apply it dynamically (a JavaScript class added on interaction start, removed on end) to the specific elements that will animate.

**Pitfall 3: `content-visibility` on above-the-fold or LCP-candidate content.**
The tell: your LCP score has gotten worse after adding `content-visibility: auto` to a section, or the hero image paints late.
Fix: `content-visibility: auto` is only for content that starts offscreen. Audit every element you apply it to and confirm it is genuinely below the initial viewport on all target devices. LCP candidates must never be inside a `content-visibility: auto` container.

**Pitfall 4: Hidden forced reflow inside a library or utility function.**
The tell: you do not see interleaved reads/writes in your own code, but the flame chart still shows forced reflow warnings during a list render or animation tick. The call stack in the warning points into a third-party module.
Fix: expand the call stack in the DevTools forced-reflow annotation. Identify the library function doing the read. Either patch the usage (sometimes you can avoid the call path that triggers the read), cache the value outside the loop, or switch to a library that does not thrash. Sometimes the fix is to batch your writes so the library's read at the start of its tick finds a clean, already-flushed layout.

**Pitfall 5: Fully hydrating a largely static page.**
The tell: Lighthouse reports high TBT on an SSR page; a DevTools trace shows a long hydration task on load; users on mid-range devices report a dead window after paint where clicks do nothing.
Fix: audit what fraction of the page's DOM actually needs event listeners. If it is a small fraction, explore partial hydration, islands architecture, or — for very simple cases — not using a framework for the static parts at all. The goal is to shrink the hydration task, which means shrinking the number of components hydrated, not just the network download size.

**Pitfall 6: Assuming streaming SSR eliminates the heavy-bundle problem.**
The tell: you adopted streaming SSR and the perceived load improved (content appears earlier), but TBT and INP on mid-range devices stayed high.
Fix: streaming improves the delivery timing of HTML — the user sees content sooner — but if the client-side bundle is large, parsing and executing it still blocks the main thread for a long time during hydration. Streaming SSR and bundle reduction address different problems and are complementary, not substitutes. Measure TBT before and after adopting streaming; if it remains high, the bundle is your next target.

---

## Terms used

- **Rendering pipeline** — the browser's sequence of recalculate style, layout, paint, composite; which CSS property you touch decides how much of it reruns.
- **Layout (reflow)** — the pipeline stage that computes the geometry of every box: position and size; forced when JS reads a layout property after a style write.
- **Paint** — the pipeline stage that rasterizes elements into pixels on layers; triggered by properties like `color`, `box-shadow`, and `background`.
- **Composite** — the final pipeline stage that assembles painted layers, typically on the GPU; `transform` and `opacity` can be handled here off the main thread.
- **Compositor-only animation** — animating `transform` and `opacity` so work stays on the compositor off the main thread, producing smooth motion even under load.
- **will-change** — a CSS hint that promotes an element to its own layer in anticipation of change; overuse causes a layer explosion that consumes GPU memory.
- **Layer explosion** — the failure mode where too many promoted layers (often from excess `will-change`) exhaust GPU memory and degrade performance.
- **content-visibility** — a CSS property that skips rendering work for off-screen subtrees; paired with `contain-intrinsic-size` and wrong on always-visible elements.
- **contain** — a CSS property that isolates a subtree's layout, paint, or style so internal changes do not invalidate the whole page.
- **Layout thrashing** — interleaving DOM reads and writes in a loop so the browser recomputes layout synchronously each iteration; fixed by batching reads then writes.
- **Forced reflow (forced synchronous layout)** — when JavaScript reads a layout property after a style write, forcing the browser to recompute layout synchronously mid-script.
- **Hydration** — attaching JavaScript event listeners to server-rendered HTML to make it interactive; the gap before hydration completes is a major INP and TBT source.
- **Server-Side Rendering (SSR)** — generating HTML on the server per request so users see content before client JS runs; followed by hydration.
- **Total Blocking Time (TBT)** — a lab-only metric summing main-thread blockage beyond 50 ms between FCP and interactivity; used as a lab proxy for INP.
- **Partial hydration** — hydrating only the interactive parts of a page and leaving static markup as plain HTML to cut hydration cost.
- **Progressive hydration** — hydrating components in priority order over time rather than all at once.
- **Selective hydration** — deferring a component's hydration until a user interacts with it.
- **Islands architecture** — an approach that hydrates independent interactive regions separately while the surrounding content stays static HTML.
- **Streaming SSR** — sending server-rendered HTML in chunks so content and interactivity arrive progressively instead of in one blocking response.
- **Main thread** — the single browser queue that handles script, style, layout, paint, and user input; the contention point that makes JavaScript so expensive.
- **Flame chart** — the DevTools Performance visualization of the call stack over time; used to find the long task and walk down to the responsible function.
- **Interaction to Next Paint (INP)** — the responsiveness vital: latency from a discrete user interaction to the next visual update; a long dead window during hydration is a primary cause of poor INP.

---

## Going deeper

**Read:**
- The CSS Triggers project (now maintained by community forks) lists which pipeline stages each CSS property touches — worth bookmarking as a reference rather than trying to memorize the full list.
- Google's "Rendering Performance" guide in the Chrome Developers documentation covers the pipeline and compositor-thread model in detail.
- "Avoid Large, Complex Layouts and Layout Thrashing" in the web.dev performance guides has concrete examples of thrash patterns and the batching fix.
- The Astro documentation on islands architecture and the Qwik documentation on resumability both give you a real implementation sense of how these hydration strategies are built in practice.

**Practice:**
- Take a page with a CSS transition on `height` (accordion, collapsible panel) and rework it to use `transform: scaleY()` or the newer CSS `calc-size()` approach; measure TBT and the presence of layout blocks in the trace before and after.
- Write a microbenchmark that reads `offsetHeight` 100 times inside a write loop versus batching; open the Performance tab and compare the forced-reflow count.
- Build or find an SSR page with React or Next.js and use the DevTools Performance tab to find the hydration task. Note its duration. Then comment out half the interactive components (to simulate partial hydration) and re-measure; observe the TBT delta.

**Bridge to Rung 9:**
You now have the mechanical tools to eliminate expensive rendering work: compositor-only animations, read/write batching, containment, and hydration model reasoning. But you have been working from lab traces — one device, one controlled load, your own reproduction. Real users run on hardware you do not own, on networks you cannot simulate, with browser extensions, background tabs, and low battery modes that transform performance profiles in ways no DevTools recording captures. Rung 9 is about closing that gap: instrumenting real visitors with field RUM, reading distributions (not just medians), understanding why your clean lab trace can coexist with a failing field p75, and building the attribution trail that lets you connect a specific rendering mechanism — the layout thrash you just fixed — to a measurable shift in real-user INP. The techniques you learned here tell you *what* to fix; measurement tells you *whether* it mattered for people who were not you.
