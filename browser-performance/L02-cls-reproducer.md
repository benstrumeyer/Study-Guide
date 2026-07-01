# Core Web Vitals & CLS

> The three numbers Google uses to decide whether a page "feels good" to real users — and the most common, most fixable one: content that jumps around while the page is still loading.

## Intuition

Imagine reading a menu at a restaurant. You lock your eyes on "Steak frites — $24" and reach for your wallet. Then the waiter suddenly drops a bread basket on the table, the menu bends, and now your finger is pointing at "Veal sweetbreads — $48." That is CLS.

Or imagine pressing a button and nothing happening for two seconds: that is INP. Or watching a spinner for four seconds before the main photo fills in: that is LCP.

**Core Web Vitals (CWV)** are the browser's way of turning those three feelings — *slow to load, sluggish to respond, visually unstable* — into a single number each, measured in real users' sessions in the field.

## What's actually happening

### The three metrics

| Metric | Measures | "Good" threshold |
|--------|----------|-----------------|
| **LCP** — Largest Contentful Paint | When the *largest* image or text block is painted. A proxy for "did the page look ready?" | ≤ 2.5 s |
| **INP** — Interaction to Next Paint | The *worst* end-to-end delay from user input to the next frame. Replaced FID in 2024. | ≤ 200 ms |
| **CLS** — Cumulative Layout Shift | Sum of all unexpected layout shifts over the page's lifetime. A shift = visible content moves without user interaction. | ≤ 0.1 |

### How CLS is calculated

Each layout-shift event produces a score:

```
shift score = impact fraction × distance fraction
```

- **Impact fraction** — what fraction of the viewport was occupied by the elements that moved (before + after their positions).
- **Distance fraction** — how far the furthest-moving element traveled, as a fraction of the viewport dimension.

The final CLS is the sum of the largest "session windows" (groups of shifts within 5 s of each other, 1 s gap between windows). Scores above **0.25** are "poor."

### Why images without dimensions cause CLS

The browser builds layout from top to bottom as HTML streams in. When it hits `<img src="…">` with no `width`/`height`, it has no idea how tall the image will be — it reserves zero space. Later, when the image response arrives and the browser learns the dimensions, it must **redo the layout** (`relayout`), shifting everything below the image downward. That relayout is a layout shift.

The fix is a single CSS rule: give the container a known **aspect ratio** so the browser can reserve the exact height before the image loads:

```css
/* Modern, preferred */
img { width: 100%; aspect-ratio: 16 / 9; }

/* Or the classic padding-top trick */
.wrapper { position: relative; padding-top: 56.25%; }
.wrapper img { position: absolute; inset: 0; }
```

Or set the HTML attributes directly:

```html
<img src="/hero.avif" width="1280" height="720" alt="…">
```

Either approach tells the browser the height *before* the image downloads, so the layout slot is pre-reserved and no shift occurs.

### Resource hints

Separate from CLS, **resource hints** let you tell the browser about assets it will need soon so it can start fetching them earlier:

- **`preload`** — "fetch this now, I need it for *this* page." Use for your LCP image, hero font, or critical script. Over-use causes bandwidth contention.
- **`prefetch`** — "fetch this at low priority; I'll need it on the *next* page." Use for lazy routes or predicted navigations.
- **`preconnect`** — "open the TCP/TLS handshake to this origin; I don't know the exact URL yet." Use for third-party origins (CDN, font host, API).

## Walkthrough

### CLS panels

Press **Play**. After 1.8 seconds, a "hero image" loads in both panels simultaneously.

**Broken panel (left):** The image has no reserved space. When it appears, it pushes the paragraph of text downward — a visible jump. The CLS score climbs to roughly **0.23**, calculated from the actual pixel shift using the impact-fraction × distance-fraction formula. The border turns red.

**Fixed panel (right):** The image container has `aspect-ratio: 16/9` set. A skeleton placeholder occupies the same height before the image loads. When the image arrives, it fills the pre-reserved slot — nothing moves. CLS stays **0.000**. The border stays green.

### Core Web Vitals strip

Click any of the three metric cards (LCP, INP, CLS) to expand a description of what it measures and its "good" threshold. CLS starts expanded because that is what this PoC demonstrates.

### Resource hints accordion

The three hints (preload / prefetch / preconnect) are collapsible. Click each to see when to use it and a real `<link>` tag example. The pattern to remember: **preload** = this page + known URL; **prefetch** = future page + known URL; **preconnect** = this page + unknown URL.

## Tools

- **React (`useState`, `useEffect`, `useCallback`)** — drives the timed image reveal and CLS accumulator; `useCallback` with a `useRef`-held timer prevents stale closures from leaking timeout IDs.
- **Framer Motion (`AnimatePresence`, `motion`)** — animates the metric detail panels expanding and collapsing so the expand/collapse feels smooth rather than jarring.
- **Chrome DevTools → Performance panel** — record a page load, then look for **"Layout Shift"** entries in the Experience row; click one to see exactly which elements shifted and by how much.
- **Chrome DevTools → Lighthouse** — run an audit to get CLS, LCP, and INP scored against real thresholds, with specific element callouts and fix recommendations.
- **`web-vitals` npm package** — in a real app, `onCLS(fn)` gives you the live CLS score in field data so you can beacon it to your analytics.
- **`<link rel="preload" / prefetch / preconnect>`** — place in `<head>` before any other resource references to maximize the browser's scheduling headroom.
- **Chrome DevTools → Network panel → Priority column** — shows whether a resource was fetched at High/Low priority; preload bumps a resource to High before the parser would have discovered it.
- **PageSpeed Insights / CrUX** — field CWV data aggregated from real Chrome users; the source of truth for "does this page pass Core Web Vitals in the real world?"
