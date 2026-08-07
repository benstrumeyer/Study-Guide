# Layer explosion demo

> The browser renders by compositing stacked GPU layers — promoting too many elements wastes VRAM and can hurt performance as badly as painting everything from scratch.

## Intuition

Imagine a theatrical lighting rig. Each independent spotlight on stage is controlled directly from the booth — no painter has to re-color the stage floor. That's a **compositor layer**: the GPU moves and blends it without touching the CPU. It sounds purely good, until the lighting team starts treating *every prop and actor* as its own spotlight with its own dimmer circuit. Suddenly the booth has 400 sliders to juggle, each consuming power and wiring. The stage still looks fine, but the rig is bloated and fragile. That's **layer explosion**.

## What's actually happening

Every pixel you see goes through the **rendering pipeline**: JavaScript → Style → Layout → Paint → Composite. The last step — composite — runs on a separate GPU thread and can happen at 60fps even while the main thread is busy, because it is just blending textures the GPU already holds.

**Layer promotion** is the mechanism that lets an element be handled entirely by the GPU thread on transform/opacity changes, skipping Layout and Paint:

- `will-change: transform` (or `opacity`) signals to the browser: "this element will animate — bake it into its own texture now."
- A CSS `transform` or `opacity` change on a promoted element never triggers reflow or repaint; the GPU thread composites the existing texture at a new position or alpha.
- This is why `transform: translateX(100px)` animates smoothly even under heavy JS load — it never touches the main thread during the frame.

**The cost**: each compositor layer is a texture that lives in GPU memory (VRAM). For a 1920×1080 element at RGBA (4 bytes/pixel) that's ~8 MB. Multiply by 200 careless `will-change` declarations and you've exhausted mobile VRAM. The browser then has to evict and re-upload textures mid-scroll — exactly the jank you were trying to avoid.

**Layer promotion triggers** (not just `will-change`):
- `transform` / `opacity` CSS properties being animated
- `position: fixed` or `position: sticky`
- `filter`, `backdrop-filter`, `mix-blend-mode`
- 3D transforms: `translateZ(0)` — the old "GPU hack"
- Having a descendant that has its own layer (layer squashing prevents most of this)

**What doesn't** promote: `top`/`left`/`width`/`height`/`background-color` — these require Layout or Paint and must run on the main thread.

**CI perf budget**: just like bundle-size budgets, teams enforce a max layer count and memory ceiling as a CI check so that a new `will-change: transform` on a shared card component doesn't silently multiply across 300 product cards.

## Walkthrough

The demo simulates a page's elements as cards, each promotable independently.

**Default state** — all 7 elements are unpromoted. The pipeline panel shows all five stages lit (Layout, Paint, Composite all active). Layer count = 1 (only the root layer). VRAM estimate is minimal.

**Promoting a single element** — click "promote" on, say, "Hero image". Layer count goes to 2. The pipeline panel dims Layout and Paint: the hero's transform/opacity animations now bypass the main thread entirely. VRAM ticks up by the per-tile cost.

**Promote all (layer explosion)** — click the amber button. Every element becomes its own GPU layer. Layer count jumps to 8. VRAM shoots up. The pipeline stages show Composite-only — which looks like a win, until you notice the VRAM number. On a mid-range mobile GPU this is already a problem; at 50+ promoted elements it's catastrophic.

**Run CI budget check** — click the green button. The check compares current layer count and VRAM against the declared budgets (`≤ 20 layers`, `≤ 512 KB`). With everything promoted the check fails and shows a red FAILED banner with the violated rule. Reset, promote only the animated elements, re-run — the banner turns green.

**Pipeline panel** tracks the correct stages for the current state: if any element is promoted and the rest are not, the "skip" message is accurate only for the promoted ones. In a real browser, the compositor thread handles promoted elements independently; Layout/Paint still runs for the unpromoted ones.

**Layer stack visualisation** (bottom right) draws a stacked representation — one strip per layer — so you can feel the depth physically. Up to 12 are shown; overflow is counted.

## Tools

- **Chrome DevTools → Layers panel** — the real version of this demo's layer stack. Open it via More tools → Layers. Every colored box is a compositor layer; hover for memory cost. Use it when scroll or animation jank survives JS profiling.
- **Chrome DevTools → Performance panel → "Enable advanced paint instrumentation"** — records which frames triggered Paint vs Composite-only. The green "Composite Layers" bar at the top of the main thread track shows compositor work; purple "Paint" bars show CPU rasterization. Use when you need proof that `will-change` is actually saving paints.
- **`will-change: transform` / `will-change: opacity`** — the CSS properties that promote an element. Use only on elements you *know* will animate; remove after the animation ends if you can.
- **`transform: translateZ(0)` / `translate3d(0,0,0)`** — the legacy "GPU hack" for browsers that don't honor `will-change`. Avoidable today except for targeting very old browsers.
- **Chrome DevTools → Rendering → Layer borders** — overlays color-coded borders on every compositor layer in the live page. Green = tiled layer (rasterized in chunks), orange = composited layer. Flip it on and scroll to spot accidental layer explosion in production.
- **Chrome DevTools → Rendering → Paint flashing** — highlights in green every region that is repainted on each frame. If large static areas flash on scroll, something is bypassing the compositor. Use before reaching for `will-change` to confirm a paint problem actually exists.
- **Lighthouse — "Avoid non-composited animations"** — the audit that catches `top`/`left` animations that should be `transform`. It runs in CI via `lighthouse-ci` and can enforce this as a blocking check.
- **`lighthouse-ci` / `bundlesize` pattern for layer budgets** — there is no native CLI flag for layer count in 2025, but you can instrument a Puppeteer/Playwright script that calls `page.metrics()` (which includes `LayoutCount`) or uses the Chrome DevTools Protocol `LayerTree.compositingReasons` to count layers and fail a CI step when the budget is exceeded.
- **Chrome DevTools → Memory → Heap snapshot** — not directly for layers, but useful when GPU memory pressure is causing texture eviction: look for large `HTMLCanvasElement` or off-screen `Image` objects holding raster data.
