# Islands & partial hydration

> The architecture that ships a mostly-static HTML page to the browser but surgically wakes up individual interactive widgets — and only when the user actually needs them.

## Intuition

Picture a newspaper. Ninety percent of it is ink on paper — it doesn't need batteries, it just renders. But the crossword puzzle in the corner is a different beast: it needs to react to your pen. Now imagine that newspaper on the web. The articles, the header, the footer — pure HTML, no JavaScript required. The search box, the like button, the video player: those are the **islands** — small pools of interactivity floating in a static sea.

The key insight is that JavaScript is not free. Shipping 200kB of JS for a page where only one button does anything means the browser parses, compiles, and executes that code before the page is usable. Islands architecture asks: *can we ship exactly the JS for each interactive widget, and defer even that until the widget is actually needed?*

## What's actually happening

### Static HTML as the default

A build-time rendering step (Astro, Eleventy, Qwik City) renders every component to plain HTML strings. Those strings reach the browser as the HTTP response — fully readable before any JS executes. Static regions are **never hydrated**. No JS file is ever fetched for them.

### Islands: hydration on demand

An island is a component annotated with a hydration strategy. The build emits a separate JS bundle for each island. The browser downloads and executes that bundle only when the strategy condition fires:

| Directive | When it fires | Cost model |
|---|---|---|
| `client:load` | Immediately after page load | Same as a traditional SPA — always pays the cost |
| `client:visible` | When the element enters the viewport (IntersectionObserver) | Deferred until the user scrolls near it |
| `client:idle` | When the browser is idle (requestIdleCallback) | Deferred until the main thread has spare time |
| `client:interaction` | On first click or focus | Deferred until the user proves they want it |

### Why this matters for JS payload

A traditional React SPA ships every component's JS upfront, hydrates the entire tree, and reconciles over the server-rendered HTML (full hydration). Islands skip that: the HTML is already correct, so static regions need zero reconciliation. Only the islands' bundles ever reach the client, and only when they're needed.

### Resumability (Qwik's variant)

Qwik goes further: instead of shipping JS that re-runs component code on the client to hydrate, it **serializes the app's execution state** into the HTML (via `qwikloader`). On interaction, it deserializes exactly the closure it needs — no upfront JS execution at all. This is called *resumability*: the app resumes where the server left off rather than restarting.

### Meta-framework selection

Choosing a rendering architecture at the org level is about matching the content-to-interactivity ratio:

- **Heavy interactivity everywhere** (dashboards, editors) → a full SPA (Next.js with client components) is simpler.
- **Mostly content, islands of interactivity** (marketing, docs, e-commerce product pages) → Astro or a partial-hydration Vite setup wins on INP and LCP.
- **Extreme zero-JS default** → Qwik's resumability model.
- **Streaming + edge** → Next.js App Router, Remix, or Nuxt with React Server Components gives you per-component streaming without islands.

## Walkthrough

The demo simulates a real product page split into static regions and interactive islands.

**Static regions** (page header, footer) are shown with dashed borders and a `0kB JS` badge. They never hydrate — nothing to click, nothing to simulate.

**Interactive islands** each carry:
- A JS size (the bundle cost if hydrated).
- A **hydration strategy selector** — change it before running the simulation.
- A live/static badge that updates as the simulation runs.

**Simulating a page load:**

1. Click "Simulate page load." The simulation runs a synthetic timeline:
   - `+0ms` — `client:load` islands hydrate immediately.
   - `+800ms` — `client:visible` islands hydrate (viewport scroll detected).
   - `+1400ms` — `client:idle` islands hydrate (idle callback fires).
   - `+2000ms` — `client:interaction` islands hydrate (simulated first click).

2. Watch the **JS budget meter** climb. Each island's bundle contributes to the total only when it hydrates. If you assign all islands to `client:interaction`, the meter stays near zero for the first two seconds — that's real page-load performance.

3. The **hydration log** records each event with its timestamp, bundle size, and trigger reason.

**Experiment:** set the large bundles (analytics chart at 64kB, hero carousel at 48kB) to `client:idle` or `client:interaction`. Reload the simulation. The page delivers nearly complete HTML to the user in under 100ms while 112kB of JS never loads until the browser has spare time or the user acts.

**Edge case — strategy mismatch:** `client:load` on a below-the-fold widget is the most common mistake. It forces the browser to download and parse that bundle during the critical path. The demo makes this concrete: put all islands on `client:load` and watch the full 190kB land at `+0ms`.

## Tools

- **Astro** — the canonical islands framework; uses the `client:*` directives shown here to annotate which components hydrate and when; reach for it when building content-heavy sites where most regions are static.
- **Qwik / Qwik City** — takes resumability further by serializing execution state into HTML so no JS executes upfront; use when you need near-zero interaction-to-first-byte on any component.
- **Vite** — the underlying build tool powering Astro and many islands setups; use `import()` + IntersectionObserver manually to hand-roll islands in a Vite project without a full framework.
- **Rollup / esbuild** — the bundlers under Vite; they emit the per-island code-split chunks that the hydration strategies load on demand.
- **IntersectionObserver** — the browser API behind `client:visible`; use it directly when implementing a custom hydration trigger.
- **`requestIdleCallback`** — the browser API behind `client:idle`; use it to schedule low-priority hydration work without blocking user input.
- **Chrome DevTools → Network panel** — filter by JS and watch which island bundles load and when; the waterfall shows exactly how deferred hydration shifts bundle load timing.
- **Chrome DevTools → Performance panel** — look for the "Parse HTML" task completing early, then isolated "Evaluate Script" tasks for each island as it hydrates; confirms the architecture is working.
- **Lighthouse** — measures LCP and INP; a well-tuned islands page should have a low LCP (HTML arrives fully formed) and a low INP (JS for non-visible widgets never blocks the main thread during scroll).
- **`@astro/check`** — static type-checker for Astro components; run it in CI to catch misconfigured `client:*` directives before they ship.
- **Bundle analyzer (rollup-plugin-visualizer)** — visualize per-island bundle sizes; use it to find islands that are too large and should be split further or deferred more aggressively.
