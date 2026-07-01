# CSS pipeline

> Three ways to style the same component — Tailwind, CSS Modules, and runtime CSS-in-JS — and exactly what each one costs you at build time and at render time.

## Intuition

Imagine a restaurant where every dish needs a sauce. Three cooks have different strategies:

- **Tailwind** is the prep cook who makes every sauce on Sunday and labels the containers. On dinner-service, the chef just reaches for "emerald-glaze, jar 4." No cooking at runtime — the work is already done.
- **CSS Modules** is the sous chef who writes each sauce recipe on a card that lives with that dish's recipe file. The sauce is still made ahead of service, but it's stored per-dish rather than in a shared pantry.
- **CSS-in-JS** is the line cook who mixes sauce fresh every single time a plate is ordered. The sauce is always perfect for that plate, but the mixing takes time during service — and if 2 000 identical plates come in, the sauce is mixed 2 000 times (or at least once-per-hash, then cached).

The restaurant's throughput is your render performance. The pantry is your final CSS bundle. The Sunday prep is your build step.

## What's actually happening

Every approach solves the same problem — ship CSS to the browser — but at different points in time and with different tradeoffs.

### Tailwind (utility-first, PostCSS plugin)

Tailwind runs as a **PostCSS plugin at build time**. It scans your source files for class strings (`rounded-full`, `text-xs`, etc.) and emits exactly those atomic rules into one `.css` file. Nothing is shipped that isn't used.

- **Bundle cost per component:** near zero — classes like `text-xs` are written once and shared by every component that uses them.
- **Runtime cost:** zero. Styling is a string comparison (`className = "..."`) with no JS object allocation.
- **Downside:** dynamic styles (color derived from a JS variable, not a known class) are awkward — you must safelist classes or use inline styles for truly dynamic values.

### CSS Modules

CSS Modules is a **build-time transform** (Vite/webpack handle it). Each `.module.css` file is processed so every class name becomes a unique hash (`_badge_1x2y3z`). Your JS imports a map object and uses `styles.badge`. The CSS ships as a normal static file.

- **Bundle cost per component:** one rule-set per component (not shared across components like Tailwind atoms).
- **Runtime cost:** near zero — one property lookup on the styles object per element; no serialization.
- **Downside:** each component owns its own scoped file; you can't share a utility across files without a separate shared module.

### CSS-in-JS (emotion, styled-components, etc.)

CSS-in-JS libraries accept style **objects or template literals at runtime**. They serialize them to a hash, check whether that hash is already in the document's `<style>` tag, and inject a new rule if not. The component's `className` is set to the hash.

- **Bundle cost:** the library itself (~12–15 kB gzipped for emotion/styled-components) ships to every user.
- **Runtime cost:** object allocation + serialization on every render for every styled element. Caching by hash deduplicates identical styles, but the serialization still runs.
- **Upside:** truly dynamic styles — any JS expression becomes valid CSS. This is the strongest case for CSS-in-JS.
- **Downside at scale:** in a list of 2 000 items, each render cycles the serializer. React Server Components make this worse: runtime CSS-in-JS does not work server-side without special streaming support.

### Why the benchmark numbers look the way they do

The demo renders 2 000 badge nodes via raw DOM manipulation (matching what React commit-phase work looks like under the hood). Tailwind wins because `span.className = "..."` is a single string assignment. CSS-in-JS style assignment walks every property key — proportional to the number of CSS properties, not the number of elements.

## Walkthrough

The PoC puts all three approaches side by side with a live preview and a runtime benchmark.

**Approach picker (left panel):** click any of the three to switch the live preview and cost-profile panel. The preview renders three badge variants (success / warning / error) using the real implementation of that approach.

**Cost profile (right panel):** shows the static facts about each approach — runtime library size, approximate CSS output per component, whether classes are deduplicated, and whether styles are dynamic. These numbers match what you'd read from a bundle analyzer on a real project.

**Benchmark (right panel bottom):** click "Bench ×2000" to run all three approaches back-to-back. Each is measured 3 times and the median is shown. The bar chart normalizes to the slowest result so relative cost is immediately visible. The key finding: Tailwind and CSS Modules are within noise of each other (both zero-runtime), while CSS-in-JS adds a measurable overhead per render.

**Edge case — dynamic styles:** the cost profile flags "Dynamic styles: Yes" for CSS-in-JS and "No" for Tailwind/Modules. If you need a CSS value that isn't a known class (e.g., `color: ${brand.primaryHex}`), Tailwind forces you to use an inline style or a CSS custom property; CSS-in-JS handles it natively. That's the real reason CSS-in-JS persists despite the cost.

## Tools

- **Vite / webpack** — the bundler that invokes PostCSS (for Tailwind) and the CSS Modules transform at build time; use the dev server to see source maps and the prod build to inspect final CSS output.
- **PostCSS** — the transformation pipeline Tailwind runs through; understand it when you need a custom CSS transform (e.g., autoprefixer, nesting, custom media queries) in your build.
- **Tailwind CSS** — utility-first atomic CSS framework; reach for it when you want zero-runtime styling with excellent build-time deduplication and a consistent design token system.
- **CSS Modules** — scoped class names via a build-time transform; reach for it when you want component-scoped CSS without a runtime library, especially in non-Tailwind codebases.
- **emotion / styled-components** — runtime CSS-in-JS libraries; reach for them when styles genuinely depend on runtime JS values and the ergonomics justify the bundle cost.
- **Rollup Bundle Analyzer / `vite-bundle-visualizer`** — inspect what's in your final bundle; use it to confirm that unused Tailwind classes were purged and to measure CSS-in-JS library size.
- **Chrome DevTools → Performance panel** — flame chart shows "Recalculate Style" tasks; heavy CSS-in-JS render loops appear as long style-recalculation tasks under React's reconciliation work.
- **Chrome DevTools → Elements → Styles pane** — inspect the computed class names for each approach; CSS Modules hashes are visible here, proving scoping works.
- **`performance.now()`** — the timing primitive the benchmark uses; reaches for it (rather than `Date.now()`) for sub-millisecond resolution in render-cost measurements.
