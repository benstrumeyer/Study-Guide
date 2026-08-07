# Loading strategy

> The browser fetches everything at once — your job is to tell it which resources matter and make the ones that do as small as possible.

## Intuition

Imagine you're moving into a new apartment and a moving truck arrives with everything you own. You need to cook dinner in 30 minutes. You don't unload the truck alphabetically — you rush past the boxes labeled "winter clothes" and "spare books" to grab the pots, a knife, and food first. The kitchen is ready fast even though the truck isn't empty yet.

The browser is the same. It starts parsing your HTML immediately and begins fetching everything it encounters. Left to its own defaults it treats a decorative footer image and your hero image with similar urgency. **Loading strategy is you sorting the moving truck:** tell the browser which resources unlock the page, get those as small as possible, and push the rest out of the critical path.

Two resources dominate almost every LCP time: the **hero image** and the **body font**. Fix both and LCP often drops by several hundred milliseconds — without changing any code logic.

## What's actually happening

When a browser loads a page it goes through a predictable sequence:

1. **TTFB** — the first byte of HTML arrives.
2. **Preload scanner** — while the main parser is blocked on a script or stylesheet, a second "lookahead" thread scans the raw HTML for `<link>`, `<img>`, and `<script>` tags. Resources it finds get queued early — but only if they appear in the static HTML.
3. **FCP (First Contentful Paint)** — the first text or image is painted. Fonts with `font-display: block` (the default) hold text invisible until the font loads, delaying FCP.
4. **LCP (Largest Contentful Paint)** — the largest image or text block in the viewport is painted. For most marketing pages this is the hero image. LCP is the Core Web Vital that matters most for perceived load speed; Google targets < 2.5 s.

Three levers move LCP the most:

### 1. Font strategy (`font-display`)

`@font-face` has a `font-display` descriptor that controls what happens during the font-fetch:

| Value | Block period | Swap period | What you see |
|---|---|---|---|
| `block` / `auto` | ~3 s | infinite | Text invisible (FOIT) — FCP delayed |
| `swap` | 0 ms | infinite | System font shown immediately, swapped when loaded (FOUT) |
| `fallback` | ~100 ms | ~3 s | Brief invisible flash, then system font, then no swap |
| `optional` | ~100 ms | 0 | Brief invisible, then browser decides (no CLS) |

`swap` is the most common production choice: text is readable immediately, the font swaps in when it arrives. Pair with a `<link rel="preload" as="font">` to start the font fetch during HTML parse rather than waiting for the CSS to be downloaded and parsed — that's often 200–400 ms earlier.

**Subsetting** — stripping all Unicode code points your page doesn't use — is the single easiest size reduction. A full Latin + Cyrillic + Greek font can be 150 KB. A subset of just the characters on the page is often under 20 KB.

### 2. Hero image strategy

**Format** — AVIF is the modern winner: roughly 50% smaller than JPEG at equivalent quality, natively supported in all modern browsers. WebP is the safe fallback (~35% smaller). Serve AVIF with a WebP fallback using `<picture>` or a CDN content-negotiation header.

**Responsive images** — without `srcset` + `sizes`, a mobile visitor at 390px wide downloads the 1200px hero. That's 9× more pixels than needed. Responsive images require generating multiple sizes at build time (sharp, ImageMagick, Cloudflare Images) and telling the browser which to pick.

**`fetchpriority="high"`** — the browser's default priority for an `<img>` is low-to-medium. Setting `fetchpriority="high"` on the LCP image tells the browser to allocate more bandwidth to it immediately. It's a single attribute addition with a measurable effect.

**`loading="lazy"` on the hero** is an antipattern. `lazy` defers loading until the image is near the viewport — which for an above-the-fold hero means the browser waits for layout before starting the fetch. Use `eager` (the default) for hero images and `lazy` only for below-the-fold images.

**CLS** — lazy images without explicit `width`/`height` (or `aspect-ratio`) cause layout shift when they load. The browser doesn't reserve space so content jumps. Always set dimensions on `<img>` elements.

## Walkthrough

The PoC lets you tune four image knobs and three font knobs and watch simulated LCP update in real time.

**Image panel:**
- **Format** — switches between JPEG, WebP, and AVIF, each reducing the effective payload (AVIF ~45% of JPEG, WebP ~65%).
- **loading** — `eager` vs `lazy`. Setting the hero to `lazy` adds ~300 ms because the fetch is deferred until after layout.
- **fetchpriority** — `high` removes the browser's default queuing delay; `low` competes with everything else.
- **Responsive srcset** — toggle to see the smaller-payload benefit of serving the right resolution.

**Font panel:**
- **font-display** — switch between `block`, `swap`, `fallback`, and `optional`. Watch FCP (which is capped by font blocking) respond.
- **`<link rel=preload>`** — fires the font fetch 60+ ms earlier by letting the preload scanner find it before CSS is parsed.
- **Unicode subset** — reduces font payload, which shortens the fetch time even when preloaded.

**"Apply all fixes"** steps through each change with a 600 ms pause so you watch each metric move individually. The before/after panels show the baseline (all bad defaults) and the fully-optimised target side by side.

**"Show generated HTML snippet"** generates the exact `@font-face` declaration and `<img>` markup that matches your current settings — showing how the attributes translate to real code.

The LCP delta callout at the bottom tracks how far your current config is from baseline and from the target.

## Tools

- **`fetchpriority="high"`** — HTML attribute on `<img>` that elevates a resource's priority in the browser's fetch scheduler; use it on the LCP image, never on decorative images.
- **`<link rel="preload" as="font" crossorigin>`** — starts a font fetch during HTML parse, before CSS is encountered; use in `<head>` for every font used above the fold.
- **`font-display: swap`** — CSS `@font-face` descriptor; prevents FOIT by immediately showing a system-font fallback; use it as the default for all body fonts.
- **`srcset` + `sizes`** — HTML attributes that let the browser pick the right image resolution for the viewport; use with a build step that generates multiple sizes.
- **`loading="lazy"`** — HTML attribute that defers off-screen image fetches; use on every below-the-fold image, never on the LCP hero.
- **Chrome DevTools → Network panel** — inspect the waterfall to see when the font and hero image fetches start relative to HTML parse; use it to confirm a preload moved a fetch earlier.
- **Chrome DevTools → Performance panel → Timings row** — shows TTFB, FCP, and LCP markers directly on the timeline; use when measuring the effect of each change.
- **Lighthouse** — run in the Performance tab or CLI; reports LCP, FCP, CLS, and points to the specific element that is the LCP candidate; use before and after any loading-strategy change to measure the delta.
- **WebPageTest** — richer waterfall with filmstrip view and multi-location testing; use when you need to validate real-device + real-network performance rather than lab conditions.
- **Squoosh / sharp / ImageMagick** — image compression and resizing tools; use in a build pipeline to generate AVIF + WebP variants at multiple resolutions.
- **`glyphhanger` / Google Fonts subsetting API** — produce Unicode-subset WOFF2 files for only the characters a page uses; use when a font is > 30 KB after format conversion.
- **Chrome DevTools → Coverage panel** — shows bytes of CSS / JS / font not used on the current page; use to find subsetting opportunities.
