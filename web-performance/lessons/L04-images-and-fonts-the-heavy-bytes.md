# Lesson 4 — Images and Fonts, the Heavy Bytes

> **Most image weight is bytes the screen can never use**: every kilobyte you ship beyond what fits in the user's viewport is pure tax — and fonts carry their own hidden costs in invisible text and jarring shifts.

**Tier:** Novice  ·  **Lesson handle:** A per-asset fix list for a real page's images and fonts — naming format/size change, whether dimensions are reserved, the loading/priority attribute each image should carry, and for fonts the font-display value and whether to preload, self-host, or subset.

---

## Intuition

Imagine you need to hang a postage stamp on a wall. The stamp is roughly 2.5 cm × 3 cm. Now imagine your supplier insists on shipping you a full-size billboard — a 14-meter roll of vinyl — every time you place an order. You unroll it, cut out a postage-stamp-sized piece, throw the rest away, and pin it to the wall. The image looks fine. But you paid the shipping cost for the whole billboard, every single time, on every single device.

That is what happens when a web page ships a 3000-pixel-wide hero image into a 390-pixel column on a phone. The browser will scale it down and render it at the right size. It will look fine. But the network already moved all those bytes. The user's cellular radio already burned the battery to receive them. The decoding work already happened. The damage is done before the image even displays.

Fonts work differently but are just as heavy in a subtler way. You do not pay in file size nearly as obviously — a web font might be 30–80 KB, not megabytes. You pay in *time*. The browser discovers the font late, blocks rendering until it arrives (or does the opposite and shows a blank space), and then when the font finally lands, every word on the page reshuffles into the new letterforms. That reshuffle is a layout shift. That blank space is a visibility gap. Both harm real users in ways they feel immediately, even if they cannot name what went wrong.

This lesson is about bringing those two costs under control: shipping image bytes only as large as the screen actually needs, and managing font loading so text is visible and stable from the start.

---

## What's actually happening

### The image byte budget and modern formats

Every image on a page participates in a quiet auction for the user's bandwidth. The browser has one network pipe — finite, shared, slower than you think on a real phone on a real network — and every resource is competing for it. Images are typically the heaviest assets on a page, often accounting for the majority of the total page weight. Unlike JavaScript, images do not execute, so they do not block the main thread — but they still compete for bandwidth with everything else, including the LCP image that the loading metric is literally measuring.

The first lever is format choice. JPEG was designed for photographs in the early 1990s and is still ubiquitous, but newer formats encode the same visual information more efficiently. WebP typically achieves meaningfully smaller files than JPEG at comparable perceptual quality for photographic content, and AVIF typically achieves smaller files still — sometimes dramatically so, especially at lower quality settings where JPEG degrades badly. The exact savings vary by image content, encoder, and quality setting, so avoid citing specific percentages as gospel; the principle is consistent and the savings are real.

The choice is not always "always use AVIF." There are situations where a lossless PNG is still the right answer: a logo with transparent regions, a UI screenshot with sharp text and hard pixel edges, a diagram with flat colors and precise lines. Lossy compression introduces artifacts precisely in the places those images require accuracy. For sharp-edged, low-color-count, or transparency-required images, stick with PNG (or WebP lossless). For photographic or rich-gradient content — hero images, product photos, backgrounds — AVIF or WebP are the right defaults, with a JPEG fallback for older browsers.

### Display-correct sizing: the billboard problem in numbers

When a browser renders an image, it decodes the full image into a bitmap in memory, then scales it. A 4000×3000 image decoded into a raw bitmap takes a lot of memory even before scaling. A 400×300 version of the same image takes roughly one hundredth as much memory and one hundredth as many bytes over the wire.

The complicating factor is device pixel ratio (DPR). A modern phone with a 2× or 3× retina display needs roughly 2× or 3× more pixels than the CSS pixel slot it occupies to look crisp — because the physical screen packs more pixels per inch. So a 400 CSS-pixel slot on a 2× device wants an 800-physical-pixel image. On a 3× device it wants 1200. On a 1× desktop monitor it only wants 400. Shipping a single 1200px image to every device is safer than shipping 400px to all of them, but it still massively overpays the 1× desktop and even the 2× device. The right answer is to give each device what it actually needs — which is what `srcset` and `sizes` exist to do.

### Responsive delivery: srcset, sizes, and the picture element

`srcset` is how you tell the browser that multiple variants of the same image exist, each at a different width. You list the candidates and their widths:

```html
<img
  src="hero-800.jpg"
  srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
  alt="A mountain at sunrise"
/>
```

That alone is not enough. Without `sizes`, the browser assumes the image will be displayed at 100vw — the full viewport width — so it will almost always fetch the largest candidate, which defeats the point. `sizes` tells the browser how wide the image slot will actually be at each breakpoint:

```html
<img
  src="hero-800.jpg"
  srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 800px"
  alt="A mountain at sunrise"
/>
```

Read that `sizes` value as: "on screens narrower than 600px, the image fills the full viewport; on screens 600–1200px wide, it fills half the viewport; otherwise it is 800px." The browser uses this to pick the most appropriate candidate from `srcset`, factoring in the device's pixel ratio. A 375px phone at 2× DPR, told the image is 100vw, needs 750 physical pixels — so it fetches the 800w candidate. A 1440px desktop at 1× told it is 800px needs 800 physical pixels — it fetches the 800w candidate too. A 1440px display at 2× told it is 800px needs 1600px — it fetches 1600w. Each device gets what it needs, nothing more.

```mermaid
flowchart TD
    A["Determine viewport width"] --> B["Evaluate sizes media conditions<br/>to get CSS slot width"]
    B --> C["Multiply slot width x DPR<br/>= required physical pixels"]
    C --> D{"Smallest srcset candidate<br/>≥ required pixels?"}
    D --> E["Fetch that candidate"]
```

*The browser never picks the biggest image out of caution — it computes exactly how many physical pixels the slot needs and fetches the smallest candidate that covers it.*

The `<picture>` element is `srcset`/`sizes` extended in two directions. First, it handles art direction: you might want a wide landscape crop on desktop but a tighter, vertically framed crop on mobile. Second, it handles format negotiation with explicit `<source>` elements:

```html
<picture>
  <source
    type="image/avif"
    srcset="hero-400.avif 400w, hero-800.avif 800w, hero-1600.avif 1600w"
    sizes="(max-width: 600px) 100vw, 800px"
  />
  <source
    type="image/webp"
    srcset="hero-400.webp 400w, hero-800.webp 800w, hero-1600.webp 1600w"
    sizes="(max-width: 600px) 100vw, 800px"
  />
  <img
    src="hero-800.jpg"
    srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
    sizes="(max-width: 600px) 100vw, 800px"
    alt="A mountain at sunrise"
  />
</picture>
```

The browser picks the first `<source>` whose `type` it supports. A browser that speaks AVIF gets the smallest file. One that only speaks WebP gets that. One that supports neither falls back to the JPEG in the `<img>`. The `<img>` is always required and serves as both the universal fallback and the place where `alt`, `loading`, `fetchpriority`, and dimension attributes live.

```mermaid
flowchart TD
    Start["Browser parses picture element"] --> Q1{"Supports image/avif?"}
    Q1 -->|Yes| A["Use AVIF source"]
    Q1 -->|No| Q2{"Supports image/webp?"}
    Q2 -->|Yes| B["Use WebP source"]
    Q2 -->|No| C["Fall back to img element (JPEG)"]
```

*Each `<source>` is tried in order; the first supported `type` wins, and the `<img>` at the bottom is the guaranteed last resort.*

### Reserving space to prevent CLS

Layout shift — the CLS metric — happens when content that has already painted suddenly moves because something new arrived and pushed it. Images are one of the primary causes. A browser that does not know an image's dimensions reserves no space for it. It places the text below the image, then when the image loads and the browser learns it is 400px tall, everything below lurches downward. The user who was reading that text just had it jump out from under their eyes.

The fix is to always communicate the image's intrinsic aspect ratio before it loads. The oldest way is `width` and `height` attributes on the `<img>` tag — numerical pixel values matching the image's natural dimensions. Modern browsers read those attributes and automatically derive an `aspect-ratio` for the slot, holding the space in the layout even before the image bytes arrive. Do not skip these attributes just because you are controlling size with CSS — the browser uses them to compute the ratio, not to override your CSS dimensions.

The alternative, especially useful when CSS controls the layout and the image's intrinsic dimensions are variable, is to set `aspect-ratio` directly in CSS:

```css
.hero-image {
  width: 100%;
  aspect-ratio: 16 / 9;
}
```

That rule tells the browser exactly how tall the container will be for any given width, so the layout is stable from the moment the HTML parses — no shift when the image loads.

The rule of thumb: every `<img>` tag should either have `width` and `height` attributes, or have `aspect-ratio` applied via CSS. No exceptions for images in the viewport.

### Loading strategy: lazy for offscreen, high-priority for LCP

Not all images are equally urgent. An image far below the fold — in a section the user has not scrolled to yet — competes for bandwidth with the content that is actually on screen right now. Every byte it receives is a byte the LCP image did not get.

`loading="lazy"` defers fetching an image until it is near the viewport. The browser uses an internal heuristic (a certain number of viewport heights of margin) to decide when "near" means "start fetching now." This is built in, no JavaScript required:

```html
<img src="team-photo.jpg" loading="lazy" width="400" height="300" alt="The team" />
```

Use `loading="lazy"` on every image that is not visible on first load. It is safe, free, and meaningfully reduces the bandwidth pressure during the critical load window.

But do not use it on the LCP image. The LCP image is by definition the most important thing the browser should be loading. Marking it lazy tells the browser to wait — to not even request it until the user scrolls close. That delays the LCP measurement by the full duration of the lazy deferral. This is one of the most self-inflicted performance wounds on the web: pages that genuinely try to be performant but accidentally throttle the one image the LCP metric is waiting on.

The LCP image deserves the opposite treatment: signal urgency.

`fetchpriority="high"` is part of the Fetch Priority API and tells the browser to rank this image higher in its internal priority queue. The browser already has a priority model — documents and stylesheets are high, images are lower, async scripts are low — and `fetchpriority` lets you nudge a specific resource up or down within that model:

```html
<img
  src="hero-800.jpg"
  srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 800px"
  fetchpriority="high"
  width="1600"
  height="900"
  alt="A mountain at sunrise"
/>
```

For images in `<picture>` elements, put `fetchpriority="high"` on the `<img>` child — that is where the browser looks for it.

`fetchpriority="high"` nudges the image up, but for images that the browser's preload scanner might not discover early enough — images injected by JavaScript, images that only appear after CSS-driven conditions, or images in `<picture>` elements where the scanner might not confidently commit to a candidate — a `<link rel="preload">` in the `<head>` is stronger:

```html
<link
  rel="preload"
  as="image"
  href="hero-800.jpg"
  imagesrcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
  imagesizes="(max-width: 600px) 100vw, 800px"
  fetchpriority="high"
/>
```

That combination — `<link rel="preload">` with `imagesrcset`/`imagesizes` plus `fetchpriority="high"` — is the maximum urgency signal for the LCP image. Use it for the single most important image on the page. Preloading multiple images is almost always a regression because each preloaded resource competes with the others and with the CSS and fonts the page actually needs first.

### Font harm one: Flash of Invisible Text (FOIT)

When the browser encounters a CSS `font-face` declaration and then starts rendering text that uses that font, it has a choice: show a fallback font immediately, or wait for the web font and show nothing in the meantime.

The default browser behavior — historically and still in most browsers without intervention — is to wait a short period (typically about three seconds) before showing a fallback. During that window, the text is invisible. Blank. The layout has space for it, the paragraph shape is there, but the words are gone. This is called Flash of Invisible Text, or FOIT. On slow networks, or when the font server is slow, this blank period is long enough for users to notice they are reading nothing.

FOIT is particularly bad for Largest Contentful Paint if the LCP element is a large text block. The browser considers that text block "not yet rendered" until the font lands and the text becomes visible. So FOIT can silently tank LCP even on pages that have no images at all.

### Font harm two: Flash of Unstyled Text (FOUT)

The other side of the spectrum: show the fallback font immediately, swap to the web font when it arrives. This is called Flash of Unstyled Text, or FOUT. The text is always visible, which is better for LCP and for readability. But when the web font arrives and the browser swaps, the letterforms change. Different fonts have different metrics — different x-heights, different character widths, different line heights. A swap can push text from one line to two, shorten a paragraph by a line, or push a button off-screen. That reshuffling is a layout shift — a CLS contribution.

FOUT is usually preferable to FOIT. Invisible text is worse than text that briefly changes style. But ideally you minimize both the invisible period and the shift.

### font-display as the dial

The `font-display` descriptor in `@font-face` is the control knob across this spectrum:

```css
@font-face {
  font-family: 'MyFont';
  src: url('/fonts/myfont.woff2') format('woff2');
  font-display: swap;
}
```

The options and what they do:

**`block`** — the default in most browsers without intervention. A block period of about three seconds: text is invisible while the font loads. After three seconds, it falls back. This is FOIT. Almost never what you want explicitly.

**`swap`** — a very short block period (typically 100ms or less), then fall back immediately and swap when the font arrives. Text is nearly always visible. Swaps will happen and may shift content, but at least nobody is staring at blank paragraphs.

**`fallback`** — a short block period (about 100ms), then a short swap period (about three seconds), then no further swaps. If the font arrives within those three seconds, it swaps; otherwise the fallback is used for the session and the web font is cached for future visits. A good middle ground for large body fonts where a late swap causes significant reflow.

**`optional`** — a very short block period, then the browser decides based on network conditions whether to swap at all. On fast connections it might swap; on slow ones it uses the cached font on the next visit. This is the lowest-risk option for CLS: the browser simply opts out of swapping if it would cause a noticeable shift. The tradeoff is that on some visits the web font never shows.

```mermaid
flowchart TD
    Start["Font-face encountered"] --> Block{"Font arrives during<br/>the block period?"}
    Block -->|Yes| Immediate["Render web font immediately"]
    Block -->|No| Value{"font-display value?"}
    Value -->|block| Invisible["Stay invisible up to ~3s"] --> LateSwap["Swap to web font when ready"]
    Value -->|swap| ShowFallback1["Show fallback font"] --> SwapAnytime["Swap to web font whenever it arrives<br/>(may shift layout)"]
    Value -->|fallback| ShowFallback2["Show fallback font"] --> Window{"Font arrives within<br/>~3s swap window?"}
    Window -->|Yes| SwapNow["Swap to web font"]
    Window -->|No| KeepFallback1["Keep fallback for the session"]
    Value -->|optional| ShowFallback3["Show fallback font"] --> NetworkCheck{"Browser judges connection<br/>fast enough to swap?"}
    NetworkCheck -->|Yes| MaybeSwap["May swap to web font"]
    NetworkCheck -->|No| KeepFallback2["Use fallback, cache font for next visit"]
```

*Same font, four different `font-display` values, four different paths through invisibility and swapping.*

For most use cases, `swap` is the pragmatic default — text is always visible, swaps happen, and the impact of the swap is manageable if you choose fallback fonts carefully. `optional` is the right choice when you want zero CLS risk and are willing to accept that the web font may not show on the first visit.

### Three font cost-cutters

**Preload the critical font.** The browser discovers `@font-face` declarations only after it has parsed CSS, which may happen after the HTML has started rendering. By that time, the font request starts late. A `<link rel="preload">` in the document `<head>` starts the fetch immediately when the HTML parser sees it — potentially seconds earlier:

```html
<link
  rel="preload"
  href="/fonts/myfont.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

The `crossorigin` attribute is required even for same-origin font preloads. Fonts are fetched in "anonymous" CORS mode, and if the preload does not match that mode, the browser fetches the font twice — once from the preload and once from the actual `@font-face` rule — doubling the cost rather than cutting it. This is a common and silent mistake.

Only preload the one or two fonts that matter for the initial viewport — typically the primary body face in its regular weight and the headline face. Preloading a full type family (regular, italic, bold, bold-italic, display, mono) is over-preloading: it saturates bandwidth competing with the very resources the preloads were meant to help.

**Self-host to drop a third-party connection.** Loading fonts from a third-party CDN (Google Fonts, Adobe Fonts, Typekit) requires the browser to open a connection to that external domain. That connection involves DNS lookup, TCP handshake, and TLS negotiation — easily 100–300ms on a real network, and on slow connections more. `<link rel="preconnect">` warms that connection ahead of time and cuts some of this cost:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

But the cleaner solution is to self-host. Download the font files — ideally WOFF2 only, which all modern browsers support — serve them from your own origin, and reference them directly in your CSS. You eliminate the third-party connection entirely. There is no DNS lookup. No handshake. The font file is just another request to your own server, and it benefits from any existing HTTP/2 connection the browser already has open. Self-hosting also gives you precise control over caching headers and removes the dependency on a third-party service's uptime and performance.

**Subset to used glyphs.** A full Latin character set contains hundreds of glyphs. A full web font with multiple Unicode ranges — Latin, Latin Extended, Greek, Cyrillic, symbols — can be quite large. If your page is entirely English, you need maybe 200–250 glyphs. The rest of the font file is pure waste.

Font subsetting tools (there are several open-source options based on the fonttools ecosystem) let you produce a font file containing only the glyphs you actually use. For a typical English-language marketing page, this can cut a font file to a fraction of its original size. Google Fonts does a version of this automatically using `unicode-range` to split fonts into range files the browser only fetches if it encounters those characters. When you self-host, you take on the responsibility of subsetting yourself — tools like `pyftsubset` or build-pipeline font plugins can do this automatically.

The combination of self-hosting and subsetting typically gives you a small, fast, fully controlled font asset. Pair it with a `<link rel="preload">`, a thoughtful `font-display` value, and a close fallback font, and the font experience goes from one of the page's biggest hidden costs to nearly imperceptible.

---

## The workflow (copy this)

1. **Inventory images by transfer size.** Open DevTools Network tab, filter to Img, sort by Size descending. List every image above a threshold you care about (say, 50 KB compressed). For each one, note: its transferred size, its intrinsic dimensions, its displayed dimensions, whether it has `width`/`height` or `aspect-ratio`, its `loading` attribute, its `fetchpriority` attribute, and its format.

2. **Identify the LCP image.** Run a Lighthouse audit or use the DevTools Performance panel's LCP markers. The LCP element is named. If it is an image, mark it in your inventory.

3. **Check each image's format.** Is it JPEG or PNG when it could be WebP or AVIF? Note the candidates for format conversion. Remember: sharp-edged UI and transparency content stays PNG (or WebP lossless); photographic content converts.

4. **Check each image's dimensions.** Is the intrinsic width much larger than the displayed width (accounting for DPR)? For a 400 CSS-pixel slot on a 2× device, an 800px intrinsic image is correct. A 3000px image is not. Note oversized candidates.

5. **Verify srcset and sizes.** For any image that appears at different sizes across breakpoints, check whether it has responsive delivery. If not, add `srcset` with appropriate width candidates and `sizes` matching the actual CSS layout.

6. **Verify space reservation.** Every image in the viewport should have `width` and `height` attributes or CSS `aspect-ratio`. Check your inventory. Mark anything missing.

7. **Assign loading and priority attributes.**
   - LCP image: `fetchpriority="high"`, no `loading` attribute (or `loading="eager"`). Consider a `<link rel="preload">` in `<head>` if the image is in a `<picture>` element or injected by JS.
   - Images below the fold: `loading="lazy"`.
   - Images near the fold but not LCP: no `loading` attribute (browser defaults to eager), consider `fetchpriority="low"` if they are clearly not urgent.

8. **Inventory fonts.** Open DevTools Network tab, filter to Font. Note each font's URL (is it first- or third-party?), its file size, and how many variants are loaded. Check the CSS for `font-display` values.

9. **Check for FOIT risk.** Is `font-display` unset or set to `block`? That is FOIT risk. Mark it.

10. **Decide the font strategy for each font face.**
    - Is it a critical font (body text, primary headline)? Preload it. Is it third-party? Consider self-hosting it.
    - Is it used only in a small UI widget below the fold? Do not preload it.
    - Can it be subsetted? For English-only pages, subsetting almost always makes sense.

11. **Produce the fix list** (see artifact below).

---

## Produce the artifact

Copy this template and fill one row per image asset, then one block per font face. File it in your work notes, a PR description, or a ticket.

```
## Image Fix List — [Page Name] — [Date]

### LCP Image
File: [filename or URL]
Current format: [JPEG / PNG / WebP / AVIF]
Current intrinsic size: [e.g. 3000×2000px]
Displayed slot: [e.g. 400px wide @ 2× DPR → needs 800px]
Transferred size: [e.g. 280 KB]
Dimensions reserved? [Yes — width/height attrs / Yes — aspect-ratio CSS / NO — FIX]
loading attribute: [none / eager / lazy — if lazy, REMOVE IT, this is the LCP]
fetchpriority attribute: [high / auto / missing — should be high]
Preload in <head>? [Yes / No — consider adding]
Format change: [e.g. convert to AVIF → target ~80 KB / keep as PNG for transparency]
srcset/sizes: [present and correct / missing — add 3 widths: 400w 800w 1600w]
Action: [one sentence summary of the change]

### Above-fold non-LCP Images
[repeat block per image]
File:
Current format:
Intrinsic vs displayed:
Transferred size:
Dimensions reserved?
loading attribute: [should be eager or omitted]
fetchpriority attribute: [auto or low unless critical]
Format change:
srcset/sizes:
Action:

### Below-fold Images
[repeat block per image]
File:
Current format:
Intrinsic vs displayed:
Transferred size:
Dimensions reserved?
loading attribute: [should be lazy — if not, ADD IT]
Format change:
srcset/sizes:
Action:

---

## Font Fix List — [Page Name] — [Date]

### Font: [family name, variant — e.g. "Inter Regular 400"]
URL: [first-party / third-party origin]
File size: [transferred KB]
font-display: [current value / missing → default block → FIX]
FOIT risk: [Yes / No]
Action — font-display: [set to swap / fallback / optional — with reason]
Action — preload: [Yes — add <link rel="preload"> with crossorigin / No — not critical path]
Action — self-host: [Already self-hosted / Move from [origin] to own CDN — saves one connection]
Action — subset: [Already subsetted / Apply unicode-range or pyftsubset — current charset overkill for English page]

[repeat block per font face]
```

---

## Pitfalls

**Pitfall 1: Lazy-loading the LCP image**
The tell: DevTools shows `loading="lazy"` on the image the Lighthouse LCP report names as the largest contentful element. The LCP score is surprisingly bad for a page that otherwise looks fast.
Fix: Remove `loading="lazy"` from the LCP image (or set `loading="eager"` explicitly). Add `fetchpriority="high"`. Consider a preload link in `<head>`. The LCP image is the one image on the page that should feel like the browser is sprinting to fetch it.

**Pitfall 2: Missing width and height attributes**
The tell: Images load fine visually, but Lighthouse or CLS measurement in field data shows unexpected shift. In DevTools Layout Shifts overlay you see the image container as the source.
Fix: Add `width` and `height` attributes to every `<img>` matching the image's natural dimensions, even if you control size via CSS. The browser uses these to reserve the aspect ratio in layout before the image loads. If the image varies in aspect ratio across breakpoints, fall back to CSS `aspect-ratio` on the container.

**Pitfall 3: srcset present but sizes missing (or wrong)**
The tell: You added srcset with three width candidates but the browser always fetches the largest one. In the Network tab, every device — including phones — downloads the 1600w candidate.
Fix: Add a correct `sizes` attribute that matches your actual CSS layout. Without `sizes`, the browser assumes 100vw, which on a 390px phone at 2× DPR asks for a 780px image — so it fetches the next candidate up, often the largest. Match `sizes` to your breakpoints. Test by checking which `srcset` candidate the browser chose in the Network tab's initiator column.

**Pitfall 4: Preloading every font**
The tell: You added `<link rel="preload">` for the full type family — four or more font files. Lighthouse warns about unused preloads, and the LCP time got worse after adding the preloads.
Fix: Preload only the one or two font files that are truly on the critical path for the initial above-the-fold view. Every preloaded resource competes with every other high-priority resource. Preloading four fonts while also trying to preload the LCP image means all five are fighting for the same bandwidth at the worst possible moment.

**Pitfall 5: Forgetting crossorigin on font preload**
The tell: You added a `<link rel="preload" as="font">` but the font appears twice in the Network tab — once from the preload and once from the actual `@font-face` rule. The total font download cost doubled.
Fix: Add `crossorigin` to every font preload, even for fonts on your own origin. Fonts are fetched in anonymous CORS mode. If the preload does not include `crossorigin`, the browser treats the preload fetch and the `@font-face` fetch as different requests and downloads the file twice. The attribute name alone (`crossorigin`, with no value) is sufficient.

**Pitfall 6: FOIT from unset font-display**
The tell: On a slow 3G simulation in Lighthouse or DevTools, there is a multi-second window where text areas are completely blank. Users on slow connections report "the page looks broken" before the fonts load.
Fix: Add `font-display: swap` (or `fallback`, or `optional`) to every `@font-face` declaration. The default behavior in most browsers without this descriptor is `block` — a multi-second invisible-text window. Even `swap` with its brief flash of unstyled text is drastically better than leaving users staring at white space where words should be.

---

## Terms used

- **Largest Contentful Paint (LCP):** The loading vital — time until the largest image or text block in the viewport finishes rendering. A slow LCP means users stare at an incomplete page.

- **Cumulative Layout Shift (CLS):** The stability vital — a score for unexpected movement of already-painted content. Images without reserved dimensions and font swaps are two primary causes.

- **WebP / AVIF:** Modern image formats offering smaller file sizes than JPEG/PNG at comparable perceptual quality. Preferred for photographic content; AVIF is generally the most efficient but has slightly less universal browser support.

- **srcset / sizes:** HTML image attributes that declare multiple width candidates (`srcset`) and the display slot width per breakpoint (`sizes`), so each device fetches an appropriately sized image variant rather than the largest available.

- **aspect-ratio:** A CSS property (or derived from `width`/`height` attributes) that reserves an image's slot in the layout before it loads, preventing the layout shift that occurs when a late-arriving image pushes content downward.

- **loading=lazy:** An image attribute that defers fetching until the image is near the viewport, preventing offscreen images from competing for bandwidth with on-screen ones. Never use on the LCP image.

- **fetchpriority:** The Fetch Priority API attribute (`high`/`low`/`auto`) that nudges a resource's place in the browser's internal priority ranking. `fetchpriority="high"` on the LCP image signals maximum urgency.

- **Flash of Invisible Text (FOIT):** A font-loading harm where text stays blank until the web font arrives. Caused by `font-display: block` or missing `font-display`. Particularly damaging to LCP when the LCP element is text.

- **Flash of Unstyled Text (FOUT):** A font-loading harm where fallback text shows first then swaps to the web font when it arrives, potentially causing a layout shift. Generally preferable to FOIT but still worth minimizing.

- **font-display:** A CSS descriptor in `@font-face` controlling the tradeoff between invisible text and swap-induced shift. Key values: `swap` (nearly always show text, swap when font arrives), `fallback` (short block, short swap window, then give up), `optional` (browser decides based on network conditions, minimal CLS risk).

- **Font subsetting:** Reducing a font file to only the glyphs actually used on the page, cutting the file size to a fraction of the full character set.

- **Self-hosting (fonts):** Serving fonts from your own origin instead of a third party, eliminating the extra DNS, TCP, and TLS connection cost to an external domain.

- **preload:** A `<link rel="preload">` resource hint that starts fetching a critical resource as soon as the HTML parser sees it, before the browser would discover it through normal parsing. Requires correct `as` type; requires `crossorigin` for fonts.

- **preconnect:** A resource hint that warms the DNS, TCP, and TLS connection to a third-party origin before the actual request, hiding handshake latency.

- **Over-preloading:** The failure mode of preloading too many resources, which causes them to compete with each other and can demote the one resource that actually mattered.

- **Browser priority model:** The heuristics by which the browser ranks all resource fetches given finite bandwidth. `fetchpriority` is the attribute that lets you nudge a specific resource's rank within this model.

- **Device pixel ratio (DPR):** The ratio of physical screen pixels to CSS pixels. A 2× retina display needs twice as many image pixels as the CSS pixel slot to appear crisp, which affects what size image variants you need in `srcset`.

---

## Going deeper

**Read:**
- The MDN documentation on `<img>` is the definitive reference for `srcset`, `sizes`, `loading`, and `fetchpriority` attributes — read through the attributes table carefully.
- The CSS Fonts specification section on `font-display` covers the exact timeline semantics of each value.
- Google's web.dev articles on image optimization and font best practices are well-maintained and go deeper on subsetting tooling and format tradeoffs.

**Practice:**
- Take a real page you own. Run DevTools Network tab, filter to images, and sort by size. Pick the three heaviest. For each: identify the format, check dimensions, add correct `srcset`/`sizes` if missing, add `width`/`height`, and assign `loading` and `fetchpriority`.
- For fonts: check every `@font-face` in the page's CSS for `font-display`. Find any missing. Add `swap`. Measure LCP and CLS before and after in a Lighthouse run.
- Try producing the artifact from this lesson for a real page. The act of filling in every row forces you to actually look at what you are shipping.

**Bridge to Rung 5:**
Images and fonts are the heaviest assets in *bytes*, but the most *expensive* asset by another measure is JavaScript. An image that is 100 KB costs 100 KB of network and some decode time. A JavaScript file that is 100 KB costs 100 KB of network, then parse time, then compile time, then execution time — on the main thread, where it blocks everything including user interaction. The next lesson is about understanding why JavaScript is so expensive, how to read a bundle to find out what you are actually shipping, and how tree-shaking and code-splitting let you load only the code each page actually needs.
