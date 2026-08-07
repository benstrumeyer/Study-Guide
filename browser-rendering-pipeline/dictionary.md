# The Browser Rendering Pipeline — Dictionary

## A

**async** — A script attribute that lets the HTML parser keep going while the script downloads; the script executes as soon as it arrives, pausing the parser at that moment. Execution order across multiple async scripts is not guaranteed — whichever finishes downloading first runs first.

## B

**BeginFrame** — The signal Chrome's scheduler sends (paced to VSync) telling a renderer "start producing the next frame now." It is the heartbeat that drives the frame lifecycle; if the renderer misses replying in time, that frame is dropped or reused.

## C

**checkerboarding** — Blank or solid-color regions shown during fast scrolling when the compositor needs tiles that haven't been rasterized yet. It's the visible symptom of the compositor outrunning the raster pipeline.

**CLS (Cumulative Layout Shift)** — A Core Web Vital that sums the scores of all unexpected layout shifts during a page's lifetime (grouped into session windows). It measures visual instability — content jumping around while the user reads or tries to tap.

**commit** — The step where the main thread hands a consistent snapshot of the rendered state (layers, property trees, display lists) to the compositor thread. The main thread is briefly blocked during commit, then freed while the compositor takes over the frame.

**composite-only property** — A property the compositor thread can animate without asking the main thread for layout or paint — in practice `transform` and `opacity` (and in modern engines, `filter`). Animating these keeps animations smooth even when the main thread is busy.

**composited layer** — A portion of page content given its own backing texture so the compositor can move, fade, or scroll it independently, without repainting the rest of the page. Comes at a memory cost — each layer's pixels live in GPU memory.

**compositor thread** — A separate thread in the renderer process that assembles the final frame from layers and handles scrolling and composite-only animations. Because it doesn't run JavaScript, it can keep the page responsive to scroll even when the main thread is jammed.

**computed style** — The final resolved value of every CSS property for an element after the cascade, inheritance, and value resolution (e.g., `em` → used lengths later at layout). It's what `getComputedStyle()` reports.

**containing block** — The ancestor box that an element's size and position are computed relative to. Usually the nearest block ancestor's content box, but `position: absolute` uses the nearest positioned ancestor, and `fixed` uses the viewport (or an ancestor with a transform/filter — a common gotcha).

**content-visibility** — A CSS property (`content-visibility: auto`) that lets the browser skip rendering work — style, layout, and paint — for off-screen content until it's needed. Effectively containment plus "don't render until relevant."

**CSS containment** — The `contain` property, which promises the browser that an element's layout/paint/style effects stay inside its own subtree, allowing the engine to skip or scope recalculation work when things change elsewhere.

**CSSOM (CSS Object Model)** — The in-memory tree of parsed stylesheets and rules, the CSS analog of the DOM. The browser needs it (combined with the DOM) before it can compute styles and render anything.

## D

**damage rect** — The bounding region of the screen that actually changed and needs re-rasterizing/redrawing this frame. Tracking damage lets the browser repaint a small rectangle instead of the whole viewport.

**defer** — A script attribute that downloads the script in parallel without blocking the parser and executes it only after the document is fully parsed, in document order. The usual right default for scripts that manipulate the DOM.

**display compositor** — The compositor living in the GPU/viz process that takes compositor frames from all sources (renderers, the browser UI) and combines them into the final image presented to the screen. In Chrome this is the "Viz" display compositor.

**display list** — An ordered list of recorded drawing commands ("draw this rect, this text, this image here") produced by paint, before any pixels exist. Rasterization later replays this list to produce actual pixels. In Chrome, paint records are the building blocks of the display list.

**distance fraction** — Half of the layout-shift score: the greatest distance any unstable element moved, divided by the viewport's largest dimension (capped at 1). A small nudge scores less than a full-screen jump, even for a big element.

**DOM (Document Object Model)** — The tree of node objects the browser builds from parsed HTML, representing the document's structure. It's both the internal model rendering starts from and the live API JavaScript mutates.

**draw quad** — A unit of "put this texture at this position on screen" that compositor frames are made of. The display compositor assembles the final frame by drawing quads from all contributing surfaces.

## F

**forced synchronous layout** — When JavaScript reads a layout-dependent value (like `offsetHeight`) after mutating styles, forcing the browser to run layout immediately, mid-script, instead of once at the natural point in the frame. One forced layout is a hiccup; in a loop, it's layout thrashing.

**fragment tree** — RenderingNG's immutable output of layout: a tree of fragments (boxes possibly split across lines, columns, or pages) with final geometry. Being immutable, it can be cached and reused when nothing relevant changed.

**frame** — One complete image presented to the display. At 60 Hz the browser must produce a new frame roughly every 16.7 ms whenever anything on screen is changing.

**frame budget** — The time available to produce a frame — about 16.7 ms at 60 Hz, and in practice less (~10 ms) after browser overhead. All your JavaScript, style, layout, paint, and commit work for a frame must fit inside it.

**frame lifecycle** — The fixed order of per-frame steps on the main thread: input event handlers, `requestAnimationFrame` callbacks, style recalculation, layout, paint, then commit to the compositor. Knowing this order explains why reads/writes at the wrong time force extra work.

## G

**GPU process** — A separate browser process that owns the actual GPU/graphics-driver access. Renderers send it commands and share textures; isolating it means a driver crash doesn't take down the whole browser.

## I

**impact fraction** — Half of the layout-shift score: the fraction of the viewport occupied by unstable elements, unioned across their before and after positions. Bigger moving elements → bigger impact.

**INP (Interaction to Next Paint)** — A Core Web Vital measuring the latency from a user interaction (click, tap, key press) to the next frame that paints in response — roughly the worst such interaction over the page's life. It decomposes into input delay + processing time + presentation delay.

**input delay** — The first slice of interaction latency: time between the user's input arriving and the event handler starting to run, usually because the main thread was busy with other tasks. Long tasks are the classic cause.

## J

**jank** — Visible stutter caused by missed frames — the page updates at an uneven rate because some frames blew their budget. The symptom users actually perceive when the pipeline falls behind.

## L

**layer explosion** — The failure mode where too many elements get promoted to composited layers (often via careless `will-change` or 3D-transform hacks), ballooning GPU memory and compositing cost until performance gets worse, not better.

**layerization** — The step where the engine decides how to slice painted content into composited layers, based on what animates, scrolls, or overlaps what. In RenderingNG this happens after paint, driven by the display list and property trees.

**layout** — The pipeline stage that computes the geometry — size and position — of every box in the layout tree. Its output (in Chrome, the fragment tree) is what paint draws from.

**layout shift** — Any change in a visible element's start position between two frames that isn't caused by user interaction (or an in-progress transform animation). Each shift gets a score of impact fraction × distance fraction, which feeds CLS.

**layout thrashing** — Repeatedly interleaving DOM writes and layout-dependent reads (typically in a loop), forcing a synchronous layout on every iteration. Fixed by batching all reads, then all writes.

**layout tree** — The tree of boxes the browser builds by walking the DOM with computed styles: elements with `display: none` are omitted, and things like `::before` pseudo-elements are added. It's the input to layout, distinct from the DOM.

## M

**main thread** — The renderer thread that runs your JavaScript plus parsing, style, layout, and paint for a page. It's the pipeline's bottleneck: anything hogging it delays both rendering and input handling.

## O

**off-main-thread animation** — An animation the compositor thread runs by itself (composite-only properties, and compositor-driven scrolling), so it stays smooth even while the main thread is blocked. The payoff for animating only `transform` and `opacity`.

## P

**paint** — The stage that turns the laid-out boxes into an ordered list of drawing commands (a display list), respecting stacking order. Despite the name, no pixels are produced yet — that's rasterization.

**paint invalidation** — Marking a region or object as needing repainting because its visual appearance changed. The engine tracks invalidations so the next paint/raster pass only redoes the damaged parts.

**paint record** — A recorded drawing operation (or a grouped chunk of them) produced during paint — the unit Chrome's display lists are built from and that raster later replays.

**parser-blocking script** — A classic `<script>` (no `async`/`defer`): the HTML parser must stop, download (if external), and execute it before parsing continues, because the script might `document.write` or read the DOM built so far. The historical reason "scripts go at the bottom" became advice.

**preload scanner** — A lightweight second parser that races ahead of the main (possibly blocked) HTML parser, spotting fetchable resources — scripts, stylesheets, images — and starting their downloads early. It's why a parser-blocking script doesn't also serialize every download behind it.

**presentation delay** — The last slice of interaction latency in INP: time from the event handlers finishing to the resulting frame actually being presented — covering style, layout, paint, commit, raster, and display. Heavy rendering work after a handler inflates this.

**property trees** — RenderingNG's separated trees for transforms, clips, effects (opacity/filters), and scrolling, kept apart from the layer list. They let the compositor apply these operations to any content without forcing extra layers into existence. *(sibling term — central to how modern Chrome does layerization.)*

## R

**rasterization** — Turning display-list commands into actual pixels, tile by tile, typically on the GPU (via Skia/Ganesh or Graphite in Chrome). Runs on dedicated raster threads/processes, not the main thread.

**reflow** — An older, still-common synonym for layout, usually used when it happens *again* in response to a change ("this CSS change triggers a reflow"). Same stage, incremental invocation.

**render-blocking CSS** — Stylesheets the browser must download and parse before it will render anything, because painting with incomplete styles would flash unstyled content. CSS doesn't block the HTML parser, but it blocks rendering — and blocks execution of scripts that might query styles.

**RenderingNG** — Chrome's re-architected rendering pipeline (rolled out around 2021): clearly staged (style → layout → pre-paint → paint → layerize → commit → raster → display), with immutable outputs like the fragment tree, property trees, caching at every stage, and more work moved off the main thread and onto the GPU.

**requestAnimationFrame** — The API that schedules a callback to run just before the browser's next rendering pass, once per frame, aligned with the frame lifecycle. The correct place for JS-driven visual updates — unlike `setTimeout`, it can't fire at a useless point mid-frame or faster than the display refreshes.

## S

**selector matching** — Determining, for each element, which CSS rules apply to it. Engines match selectors right-to-left and use hash maps keyed on the rightmost part (id/class/tag) so most rules are ruled out cheaply.

**speculative parsing** — The general technique of parsing ahead of the point the main parser is blocked at, on the assumption the blocked script won't rewrite the document — the preload scanner is its main application. If the speculation is invalidated (e.g., by `document.write`), the work is thrown away.

**stacking context** — A grouping of elements that get painted as one atomic unit in the z-order; `z-index` values only compete within the same stacking context. Created by the root element and by properties like `opacity < 1`, `transform`, `filter`, and positioned elements with `z-index`.

**style invalidation** — Figuring out the *minimal* set of elements whose styles must be recomputed after a DOM or attribute change, instead of recomputing everything. Chrome builds invalidation sets from selectors to make this precise.

**style recalculation** — The stage that (re)computes computed styles for elements affected by a change: selector matching plus cascade plus inheritance. Shows up as "Recalculate Style" in DevTools; its cost scales with how many elements were invalidated and how complex the selectors are.

## T

**texture** — A block of GPU memory holding image data (e.g., a rasterized tile or a composited layer's pixels) that the GPU can sample and draw very cheaply. Compositing is fundamentally "draw these textures in this order with these transforms."

**tile** — A fixed-size chunk (e.g., 256×256) that a layer's content is divided into for rasterization. Tiling lets the browser rasterize only what's near the viewport, prioritize what's visible, and recycle the rest.

**tokenization** — The first step of HTML parsing: chopping the byte stream (after decoding) into tokens — start tags, end tags, text, comments — which the tree builder then turns into DOM nodes.

## V

**VSync** — The display's refresh signal (typically 60 times per second) marking when a new frame can be shown. The whole pipeline is scheduled against it: producing frames faster is wasted work, slower is jank.

## W

**will-change** — A CSS hint telling the browser a property is about to animate, so it can prepare (typically by promoting the element to its own composited layer) before the animation starts. Use it sparingly and remove it after — leaving it everywhere causes layer explosion.
