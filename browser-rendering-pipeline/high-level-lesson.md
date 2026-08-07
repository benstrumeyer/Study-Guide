# The Browser Rendering Pipeline — High-Level Lesson

> One self-contained mini-course over the whole ladder: how bytes become pixels, sixty times a second. Ten parts, one per rung, each with the core mental model (the Handle), the full mechanism in plain prose, a worked example, and self-quiz questions. Designed to be read aloud or quizzed from on a phone — no diagrams required, everything is in the words.

Canon sources behind everything here: Chrome's "Inside look at modern web browser" series by Mariko Kosaka, the Chromium RenderingNG architecture docs, and web.dev's rendering-performance guides. When this lesson and a random blog post disagree, trust this lesson; when this lesson and a DevTools trace disagree, trust the trace.

---

## Part 1 — Pixels on a Schedule (Frame Watcher)

**The Handle:** *The browser is a flipbook artist with a 16-millisecond deadline per page.*

### The mechanism

Everything on a screen is an illusion of motion built from still images. Your display refreshes at a fixed rate — sixty times per second on most screens, higher on newer ones — and at each refresh it shows whatever finished picture the browser has ready. Each of those still pictures is called a frame. At 60 hertz, a new frame is due every 16.7 milliseconds. That number is the single most important budget in front-end performance, so say it out loud: sixteen point seven milliseconds.

If the browser finishes a new frame in time, the animation looks smooth. If it doesn't, the display simply shows the old frame again. Nothing crashes, nothing errors — the picture just doesn't change when it should have. The user experiences this as jank: a stutter, a hitch, a scroll that feels like it's dragging through mud. Jank is not a mysterious quality; it is a missed deadline, and every missed deadline has a cause you can find in a profiler.

So what has to happen inside those 16.7 milliseconds? The bird's-eye pipeline, which the rest of this course unpacks stage by stage, goes like this: bytes arrive from the network and become the DOM, a tree of elements. CSS becomes the CSSOM, a parallel structure of style rules. Style calculation marries the two, deciding what every element should look like. Layout figures out where every box goes and how big it is. Paint records instructions for what pixels to draw. And compositing assembles the final image from pre-drawn pieces and hands it to the screen. Bytes, DOM, style, layout, paint, composite. Not every frame runs every stage — that fact is the key to the whole course — but that is the full order, and stages never run out of order.

One more foundation: the browser is not one program on one thread. A modern browser like Chrome is split into multiple processes. The browser process handles the address bar, network, and coordination. Each tab typically gets its own renderer process, which is where your page actually lives — the DOM, your JavaScript, the pipeline stages above. And a GPU process talks to the graphics hardware. Inside the renderer process, the star of the show is the main thread: it runs your JavaScript, style calculation, layout, and paint. Almost everything expensive happens there, which means almost every jank problem is a main-thread problem. But there is a second important character, the compositor thread, which can do a surprising amount of work — including keeping scrolling alive — even when the main thread is completely stuck. Hold that thought; it becomes the hero of Part 6.

### Worked example

Imagine a page with a spinning loading indicator, animated by JavaScript that runs every frame. Now a click handler kicks off a function that takes 200 milliseconds to run on the main thread — parsing a big JSON blob, say. What happens to the spinner? Two hundred milliseconds is twelve frame deadlines. If the spinner is driven by JavaScript, it needs the main thread every frame, and the main thread is busy, so the spinner freezes for twelve frames — visibly, since anything over about three dropped frames reads as a stutter to a human. If the same spinner were a CSS animation of a compositor-friendly property, it could keep spinning through the entire block, because the compositor thread doesn't need the main thread to redraw a moving texture. Same visual, same 200-millisecond task, completely different user experience — and the difference is entirely about which thread owns the animation.

### Self-quiz

1. What is the frame budget at 60 hertz, and what exactly happens visually when the browser misses it?
2. Recite the bird's-eye pipeline stages in order, from network bytes to the screen.
3. Which thread runs JavaScript, style, layout, and paint — and why does that make it the usual suspect in jank investigations?

---

## Part 2 — Parsing: DOM, CSSOM, and the Preload Scanner (Parser)

**The Handle:** *Scripts stop the parser, but a scout runs ahead fetching everything it can see.*

### The mechanism

HTML arrives from the network as a stream of bytes, and the browser starts building immediately — it does not wait for the whole document. The bytes are decoded into characters, the characters are fed through a tokenizer that recognizes tags and text, and a tree builder assembles those tokens into DOM nodes. This process is incremental and it never fails: the HTML spec defines exact error-recovery for every malformed input, which is why all browsers build the same DOM from the same broken markup. The browser can even render the partial DOM it has so far, which is why the top of a long page appears before the bottom has finished downloading.

But the parser has an off switch, and it's the classic script tag. When the parser hits a plain `<script>` — no defer, no async — it must stop building the tree, download the script if it's external, execute it to completion, and only then resume. This isn't laziness; the language forces it. A script can call `document.write`, which injects markup at the current parse position, meaning the parser literally cannot know what comes next until the script has run. And scripts get synchronous DOM access with a guarantee that they see the document exactly as parsed so far.

There's a second blocker layered on top: a script might read computed styles, and the answer depends on every stylesheet that appears before it. So the browser will not execute a script until the render-blocking stylesheets above it have downloaded and parsed. Chain the rules and you get the classic worst case: a stylesheet link followed by a classic script means DOM construction below the script is blocked on the script, and the script is blocked on the stylesheet. The CSS — which never blocks parsing by itself — now transitively blocks parsing through the script.

The escape hatches are attributes. `defer` downloads in parallel and executes after parsing completes, in document order, before DOMContentLoaded — the parser never stops, and this is the default choice for application code. `async` downloads in parallel but executes the instant the download lands, in arrival order, possibly pausing the parser mid-document — right only for independent scripts like analytics. Module scripts are deferred by default.

Now the scout. If a blocking script also blocked all resource discovery, the network would sit idle behind every script. Browsers prevent that with the preload scanner: a lightweight second scanner that races ahead through the raw markup — especially while the main parser is blocked — spotting fetchable resources like image sources, script sources, and stylesheet links, and kicking off speculative downloads immediately. By the time the real parser arrives, the bytes are already in flight. The critical corollary is what the scanner cannot see, because it reads markup only. It is blind to resources referenced from CSS, like background images and fonts. It is blind to anything injected by JavaScript, like a client-rendered hero image. And it is blind to `@import` chains inside stylesheets, which become hidden serial waterfalls. When a critical resource is invisible to the scanner, the fix is to restore visibility: put it back in the markup — a real `<img>` tag beats a CSS background for your biggest image — or use `link rel=preload`.

CSS gets its own parser and its own tree, the CSSOM. The load-bearing fact: stylesheets are render-blocking by default. The DOM keeps building underneath, but the browser refuses to paint anything until the render-blocking CSS is ready, because painting unstyled content that visibly restyles a moment later — the flash of unstyled content — was judged worse than showing nothing. Keep the two vocabulary terms separate forever: scripts are parser-blocking, CSS is render-blocking. Half of all waterfall misdiagnoses come from mushing those together.

### Worked example

A page has, in its head, a 100-kilobyte stylesheet, then a classic script tag, then the body containing ten images. Walk the timeline. The parser starts building the DOM, sees the stylesheet link, starts the CSS download, and keeps parsing. It hits the script and freezes. The script downloads quickly but cannot execute — the stylesheet above it isn't done, and the script might read styles. Meanwhile the preload scanner has already read ahead into the body and started downloading all ten images, so the network is saturated the whole time. The stylesheet lands, the CSSOM builds, the script executes, parsing resumes, and the images are already local. Now change one detail: suppose the biggest image was not an `<img>` tag but a CSS background-image. Its URL lives inside the stylesheet, invisible to the scanner, discoverable only after the CSS downloads, parses, and style resolves — pushing your largest visual element multiple network round trips later. One markup decision, potentially a second of difference in when the hero appears.

### Self-quiz

1. Why must a classic script stop the parser? Name the two language-level capabilities that force it.
2. Explain how a stylesheet can delay DOM construction even though CSS is not parser-blocking.
3. Name three kinds of resources the preload scanner cannot discover, and the fix for each.

---

## Part 3 — Style Recalc and the Layout Tree (Stylist)

**The Handle:** *Style recalc is a courtroom: every element stands trial against every selector, and the computed style is the verdict.*

### The mechanism

At the end of parsing the browser holds two trees — DOM and CSSOM — and neither says what anything looks like. Style recalculation is the marriage. For each element, the browser must determine which selectors match it, gather the matching declarations, resolve conflicts using specificity and cascade order, fill gaps with inheritance from the parent and with defaults, and convert relative values into absolute ones. The output for each element is its computed style: a complete, resolved set of every CSS property with a concrete value. Nothing is left ambiguous — every element gets a verdict on every property, whether or not any author stylesheet mentioned it.

Selector matching is the expensive part, and browsers optimize it with a trick worth knowing: they match selectors right to left. For a selector like `.sidebar ul li a`, the browser starts from the rightmost part — is this element an anchor? — and only if that matches does it walk up the ancestors checking the rest. Most elements fail the rightmost test immediately, which prunes the search. This is why an over-broad rightmost key like a bare universal or tag selector is more costly than a specific class: it forces the ancestor walk for far more elements.

Browsers also refuse to re-judge the whole world on every change. Style invalidation is the machinery that limits recalculation: when a class changes on one element, the engine uses precomputed invalidation sets to figure out which descendants and siblings could possibly be affected by that change, and recalculates only those. This is why toggling a class on a leaf node is cheap but toggling one on the body element — or rewriting a stylesheet — can trigger a page-wide recalc.

The second output of this stage is subtler and more important: the layout tree — historically called the render tree. It is not the DOM. The layout tree contains one node for each thing that will actually occupy space, and the mapping to DOM is lossy in both directions. Elements with `display: none` exist in the DOM but have no layout node at all — they are simply absent from geometry. Contrast `visibility: hidden`, which keeps its layout node and its space; it just isn't drawn. In the other direction, things appear in the layout tree that were never DOM elements: `::before` and `::after` pseudo-elements get real layout nodes, and the engine invents anonymous boxes to satisfy structural rules — for example, wrapping raw text that sits directly inside a block. So the layout tree is the geometric cast of characters: everything that will be measured in the next stage, and nothing that won't.

### Worked example

A page toggles dark mode by adding a class to the `<html>` element, and the stylesheet has hundreds of rules scoped under that class. What happens? The class change on the root invalidates, potentially, every element on the page — the invalidation sets say "anything could match differently now" — so the browser recalculates computed style for the entire tree. On a 5,000-element page that might take tens of milliseconds, a visible hitch. Compare toggling an `is-active` class on one button whose rules only ever target the button and its icon: invalidation sets confine the recalc to that tiny subtree, and it costs microseconds. Same operation — classList.add — wildly different cost, entirely determined by how much of the tree the change could plausibly affect. This is also why CSS custom properties changed at the root, then referenced everywhere, can make theme switches expensive: the invalidation surface is the whole document.

### Self-quiz

1. What are the two inputs and the two outputs of the style stage?
2. Why do browsers match selectors right to left, and what kind of selector defeats that optimization?
3. Give two ways the layout tree differs from the DOM, one where DOM content is missing from it and one where layout-tree content was never in the DOM.

---

## Part 4 — Layout and Reflow (Surveyor)

**The Handle:** *Layout is surveying: move one fence post and every neighbor's property line gets re-measured.*

### The mechanism

Layout answers the question style cannot: exactly where does every box sit, and exactly how big is it? The input is the layout tree with computed styles; the output is geometry — for every box, its position and size in precise coordinates. In Chromium's modern architecture, RenderingNG, that output is called the fragment tree, and it's immutable: layout produces a fresh read-only geometry snapshot rather than scribbling positions onto mutable objects, which makes it safe to hand to later stages and to other threads.

The reason layout is the most feared stage is that geometry is relational. A box's size can depend on its parent — a percentage width resolves against the containing block. A parent's size can depend on its children — a shrink-to-fit box, or any normal block whose height is determined by its content. Siblings depend on each other — in normal flow, each block starts below the previous one, so one growing element pushes every following sibling down. Text makes it worse: change a font size and every line box in the paragraph re-wraps, changing the paragraph's height, changing everything after it. This is the cascade the Handle warns about: one fence post moves, and the surveyor may have to re-measure a chain of neighbors that reaches the bottom of the page.

The key structural concept is the containing block: the ancestor box against which an element's percentage sizes and positioned offsets resolve. For a normally-flowing element it's essentially the nearest block ancestor's content area; for an absolutely-positioned element it's the nearest positioned ancestor; for fixed-position elements it's usually the viewport. Containing blocks define the channels along which size changes propagate — when you ask "how far can this change cascade," you're asking "what chain of containing blocks and following siblings hangs off this box."

Browsers do not re-layout the world every time. Like style, layout is incremental: when something changes, the engine marks the affected boxes dirty — a dirty bit is just a flag saying "this geometry is stale" — and dirtiness propagates up the ancestor chain, since a child's new size might change its parent's. At the next layout pass, the engine walks the tree and re-measures only dirty subtrees, reusing cached geometry everywhere else. The practical consequence: the cost of a layout is not fixed. It's proportional to how much of the tree your change could affect. Resizing a leaf badge is nearly free; changing the width of the page's main column re-measures nearly everything inside it.

Which changes dirty layout? Anything that could alter size or position: width, height, padding, margin, borders, top and left on positioned elements, display, position, float, font properties, adding or removing DOM nodes, and changing text content. Keep that list loosely in mind — Part 8 turns it into a formal classification system.

### Worked example

Consider a chat app with 400 messages in a scrollable column, and a new message is appended at the bottom. What does layout do? The new message's box must be measured — its text wrapped into line boxes, its height determined. The column's content height grows, dirtying the column. But the 400 existing messages above it? Their geometry is untouched — nothing above an appended-last child moves — so the engine reuses their cached layout. Cheap. Now instead, suppose the app changes the column's width by 20 pixels because a sidebar toggled. Every one of the 400 messages has a percentage-based or auto width resolving against that column: every message is dirty, every paragraph re-wraps its text, every height potentially changes, and layout re-measures the entire list. Same app, both "one small change," but one dirties a leaf and one dirties a containing block with 400 dependents. Estimating this blast radius before you make a change is the surveyor's core skill.

### Self-quiz

1. What is a containing block, and why is it the right concept for predicting how far a size change cascades?
2. Explain dirty bits and incremental layout: how does the engine avoid re-measuring the whole page?
3. Why does changing a font size tend to be a page-wide layout event rather than a local one?

---

## Part 5 — Paint and Layerization (Painter)

**The Handle:** *Paint writes the recipe; nothing hits the pan yet — and some ingredients get their own pan entirely.*

### The mechanism

With geometry settled, the browser must decide what pixels to draw — but here's the twist that surprises everyone: the paint stage doesn't draw any pixels. Paint is a recording step. The main thread walks the layout results and produces display lists — ordered sequences of paint records like "fill this rectangle with this color," "draw this text run at these coordinates," "draw this image scaled into this box." It's a recipe, a list of drawing commands, not a bitmap. The actual pixel-pushing — rasterization — happens later, on other threads, in Part 6. Separating the recording from the execution is what lets the expensive part leave the main thread.

Paint order matters and is not simply document order. CSS defines a strict stacking algorithm: backgrounds and borders, then negative-z-index children, then in-flow content, then floats, then positioned and higher-z-index content. The unit of this ordering is the stacking context — an element that becomes an atomic group for z-ordering, created by things like a positioned element with a z-index, opacity below one, a transform, or a filter. Inside a stacking context, children are ordered relative to each other; the context as a whole is then ordered as one unit among its siblings. This is why z-index 9999 on a tooltip can still lose to a modal with z-index 10: if the tooltip is trapped inside a stacking context whose own z-index is low, no number inside it can escape. Stacking contexts are paint's jurisdiction rules.

Like style and layout, paint is incremental. When appearance changes — a background color, a text change — the engine computes damage: the region whose recorded display items are stale, sometimes called the damage rect or invalidated region. Only that region's paint records are re-recorded, and only the corresponding area will be re-rasterized. A blinking cursor invalidates a sliver; a full-screen background change invalidates everything.

Now layerization, the bridge to the compositor. The browser can decide that some content deserves its own layer — its own separate recipe and, eventually, its own independent texture in memory, like a cel in classic animation drawn on its own transparent sheet. Content gets promoted because it moves independently or can change independently: things with active transform animations, elements with will-change hints, videos, canvases, fixed-position elements, scrollable areas. The payoff is that a promoted layer can be moved, faded, or scrolled without repainting anything — the compositor just repositions the sheet. The cost is memory: every layer is a bitmap, and a full-screen layer at device resolution costs megabytes. Promote everything and you get a layer explosion that can crash a phone tab. In RenderingNG, Chromium refactored this whole area so that transforms, clips, scrolling, and effects live in compact side structures called property trees, rather than being baked into a layer hierarchy — layers reference nodes in the transform tree, clip tree, effect tree, and scroll tree. That factoring is why a transform change can be expressed as "update one value in the transform tree" instead of "rebuild the layer world" — a fact Part 8 leans on hard.

### Worked example

A card flips over on hover using a 3D rotation animation. Before the hover, the card is ordinary content painted into the page's main layer. When the animation starts, the engine promotes the card to its own composited layer: its display list is recorded separately and rasterized into its own texture. During the flip, each frame's rotation is just the compositor drawing that same texture at a new angle — zero repainting of the card or the page behind it. Meanwhile the page behind the card, which is now visible through the flipping edges, was already painted in its own layer, so revealing it costs nothing either. Now the anti-pattern: a developer, having heard layers are fast, adds will-change transform to all 200 cards in the grid. Two hundred textures get allocated — at, say, 300 by 200 device pixels times four bytes each, roughly a quarter megabyte per card, fifty megabytes total — for cards that flip maybe once a session. Scrolling gets worse, not better, because the compositor now manages 200 sheets and the GPU is memory-starved. Layers are a scalpel, not a coat of paint.

### Self-quiz

1. What does the paint stage actually produce, and why is it significant that it isn't pixels?
2. Explain why a huge z-index can fail to bring an element to the front. What concept governs this?
3. What is the benefit and the cost of promoting content to its own composited layer, and what do RenderingNG's property trees factor out of layers?

---

## Part 6 — The Compositor, Raster, and the GPU (Compositor)

**The Handle:** *The compositor is a collage artist on another thread: it can slide the pre-rastered pieces around even while the painter is stuck.*

### The mechanism

Everything so far ran on the renderer's main thread. Now the work leaves it. Once paint has recorded display lists and layerization has decided the layer structure, the main thread performs a commit: it hands the compositor thread a consistent snapshot of everything it needs — the display lists, the layer list, the property trees. Commit is a synchronization point, and after it, the main thread is free to go run JavaScript or start the next frame's work. The compositor thread takes over.

The compositor's first job is rasterization — finally turning recipes into pixels. Layers can be enormous — think of a long scrollable page — so the compositor divides each layer into tiles, typically a few hundred pixels square, and rasterizes tiles rather than whole layers. Tiling enables prioritization: tiles near the viewport are rastered first, tiles far offscreen may not be rastered at all until you scroll toward them. The raster work itself runs on a pool of dedicated raster threads, and in modern Chromium it happens on the GPU: raster threads issue commands to the GPU process, which executes the display list's drawing operations directly on graphics hardware and stores the results as textures in GPU memory. A texture is just a bitmap living where the graphics chip can use it.

With textures in hand, the compositor thread produces the frame: for each visible tile it emits a draw quad — an instruction saying "draw this texture at this screen position with this transform and opacity." The bundle of quads is a compositor frame, and it's submitted to the GPU process, where a component called the display compositor (Viz, in Chromium) aggregates frames — from the page, from the browser UI, from iframes in other processes — and issues the final draw calls that put pixels on glass.

Now the payoff, the single most important architectural fact in this course: the compositor thread does not need the main thread. When you scroll, the scroll input can be handled entirely on the compositor thread: it already has rastered tiles, it knows from the scroll property tree what moves, so it just recomputes quad positions and submits a new frame. This is why scrolling stays silky even when the main thread is buried under a two-second JavaScript task — and why the same page's click handlers are frozen solid at that exact moment. Scrolling is compositor work; clicking needs the main thread. There is fine print: if you register a non-passive touch or wheel event listener, the compositor must wait to ask the main thread whether you called preventDefault before it can scroll — which is exactly why passive event listeners exist, to tell the compositor "scroll immediately, don't wait for me."

The compositor's independence has a visible failure mode worth naming: scroll somewhere whose tiles haven't been rastered yet, faster than raster can keep up, and the compositor has nothing to draw — you see a blank or checkerboard region until the tiles arrive. That's checkerboarding, and it's the compositor honestly saying "I can move sheets, but I can't invent their contents."

### Worked example

You're reading a long article and flick-scroll hard while an ad script hogs the main thread for a full second. Frame by frame: the flick lands on the compositor thread, which owns scrolling. It has rastered tiles for the current viewport and a band above and below. Each frame, it moves the quads up according to scroll velocity and submits a new compositor frame — sixty of them a second — without asking the main thread anything. The scroll is perfectly smooth. But your flick was strong, and you sail past the pre-rastered band; raster threads are churning out new tiles, but for two frames a gray checkerboard band flickers at the bottom before tiles land. Meanwhile a "back to top" button on the page ignores your tap entirely for that second — its click handler needs the frozen main thread. One page, same second: smooth scroll, checkerboard flash, dead button. All three behaviors fall directly out of which thread owns which job.

### Self-quiz

1. What does the main thread hand over at commit, and what happens to the main thread afterward?
2. Trace the path from a display list to pixels on glass: tiles, raster threads, GPU process, quads, display compositor.
3. Why does scrolling survive a blocked main thread while click handlers don't, and how can an event listener accidentally break that?

---

## Part 7 — The rAF-Aligned Frame Lifecycle (Frame Conductor)

**The Handle:** *Every frame is the same concert program in the same order, and VSync is the conductor's baton.*

### The mechanism

You now know all the players; this part is the sheet music. The display emits a synchronization pulse at its refresh rate — VSync — and the browser's frame scheduler aligns all rendering work to it. When the compositor decides a new frame is needed (something changed, or an animation is running), it sends the main thread a BeginFrame signal, and the main thread runs the frame lifecycle in fixed order: first, input event handlers — queued taps, clicks, key presses are dispatched. Second, requestAnimationFrame callbacks run. Third, style recalculation. Fourth, layout. Fifth, paint recording. Then commit hands off to the compositor thread, which rasters what needs rastering and submits the frame in time for the next VSync. Same program, same order, every frame. Stages that have nothing to do are skipped, but nothing ever runs out of order.

The placement of requestAnimationFrame is the whole reason it exists. A rAF callback runs after input, immediately before style and layout, once per frame, aligned to the display's rhythm. Compare setTimeout: a timer has no relationship to frames. Set a 16-millisecond timer for animation and it drifts — sometimes two timers fire within one frame, doing double work for no visual benefit; sometimes a timer lands just after the frame's style pass, so its visual change waits a full extra frame. It can also keep firing in background tabs, burning battery. rAF, by contrast, fires exactly once per displayed frame, right where a visual mutation is cheapest — your change flows immediately into that same frame's style, layout, and paint. The rule: all visual work driven from JavaScript belongs in requestAnimationFrame. Timers are for non-visual scheduling.

There's a matching callback on the other side of the pipeline: requestIdleCallback runs when a frame finished early and the main thread has slack before the next BeginFrame — the place for deferrable, non-visual work.

Understanding the lifecycle also explains the failure modes precisely. A long JavaScript task delays everything — input, rAF, style, all of it — because the lifecycle can't start until the task yields; that's a dropped frame, and the display re-shows the previous image. A moderately long rAF callback plus heavy style and layout can overrun the budget even with no single "long task." And the compositor-side failure is the checkerboard from Part 6: main thread committed fine, but raster couldn't keep pace with scrolling. When you look at a performance trace, you're reading this exact program — the same named stages, in the same order, with the gaps and overruns visible.

One subtlety that catches people: rAF callbacks scheduled during a frame run in the next frame, not the current one. And multiple rAF callbacks scheduled by different code all run in the same batch, in registration order, sharing the frame — one bloated callback in the batch starves the rest.

### Worked example

You're animating a progress bar with JavaScript. Version one uses setTimeout with a 16-millisecond delay, updating a style each tick. On a busy page the timers drift against VSync: a trace shows some frames receiving two timer callbacks — two style writes, one of which is pure waste — and other frames receiving none, so the bar visibly stutters even though the "math" is right. Version two moves the update into requestAnimationFrame and computes position from the timestamp the callback receives, rather than assuming fixed ticks. Now exactly one update runs per displayed frame, positioned right before style; the bar advances by the true elapsed time each frame, so even if a frame is dropped, the next one draws the bar where it should be — a skipped frame, not a slowed animation. The timestamp-based math matters: counting callbacks assumes no frame is ever dropped; using elapsed time makes the animation frame-rate independent.

### Self-quiz

1. Recite the per-frame lifecycle in order, from input to composite, and name what triggers it to start.
2. Give two concrete reasons requestAnimationFrame beats setTimeout for visual updates.
3. In a performance trace you see a frame where rAF ran but layout took 30 milliseconds. What does the user see for that frame, and why?

---

## Part 8 — What Triggers Layout, Paint, or Composite (Trigger Tracker)

**The Handle:** *Every property change enters the pipeline at some floor and rides it all the way down — the cheap ones board at the bottom.*

### The mechanism

The pipeline never re-runs stages it doesn't have to, and stages only run downstream from the point of change. So every style mutation can be classified by the first stage it dirties — its entry floor — and the browser runs that stage plus everything after it. Three lanes.

The layout lane, the expensive one: anything that can change a box's size or position. Width, height, padding, margin, border widths, top and left on positioned elements, display, position, float, font-size and other text properties, flex and grid properties, plus DOM insertion, removal, and text changes. These dirty layout, so the full line runs: style, layout, paint, raster, composite — with the cascade risk from Part 4 attached.

The paint lane, the middle: anything that changes how pixels look without touching geometry. Color, background properties, border-color, border-radius, box-shadow, outline, text-shadow, visibility. Layout is skipped — the geometry is still valid — but paint re-records the damaged region and raster redoes those tiles. Cheaper, but not free: raster cost scales with invalidated area, and a full-viewport paint-lane change on a low-end phone is often the dominant frame cost. Memorize the classic contrast pair here: visibility hidden is paint-lane — the box keeps its space, it just isn't drawn — while display none is layout-lane, because the box leaves the tree and everything reflows around the hole.

The composite lane, the fast one: transform and opacity — plus, in modern engines, additions like filter — applied to content that already has its own composited layer. Nothing about the layer's pixels changed, so the rastered texture is still valid; the compositor just updates a value in the transform or effect property tree and redraws the same texture differently. No layout, no paint, no raster. Better yet, declarative animations of these properties — CSS transitions, CSS animations, compositable Web Animations — are ticked on the compositor thread itself, which is why a transform animation keeps running while the main thread is blocked.

Why exactly these properties? Two reasons that predict all the edge cases. First, transforms are applied after layout by spec — a scaled element still occupies its original layout box, siblings never move — so the browser knows without checking that no geometry changed. Second, moving or fading a texture doesn't change what's in the texture; it's texture sampling, which GPUs do natively. The fine print: the fast lane requires a composited layer — an unpromoted element may pay paint and memory on frame one to create it, which is what will-change requests in advance. A texture rastered at one scale and displayed at three-x is stretched and blurry until the engine re-rasters at rest — that's why zoomed text sharpens a beat after the animation settles. And a JS-driven transform in a rAF loop still needs the main thread each frame even though it skips layout and paint; only declarative animations get compositor ticking.

The nastier half of this rung: reads can trigger pipeline work too. Normally writes are lazy — setting a width just marks layout dirty, and the real layout happens once at the frame boundary, batched. But geometry getters — offsetWidth, offsetHeight, clientWidth, scrollTop, getBoundingClientRect, layout-dependent getComputedStyle — must return the truth. If layout is dirty when you ask, the browser runs style and layout synchronously, inside your JavaScript, before the getter returns. That's forced synchronous layout. The read is only expensive if a write dirtied the tree earlier in the same task; on a clean tree, geometry reads are cheap cache lookups. Don't memorize frozen property tables — engines evolve — reason it out: does this change geometry? Then layout lane. Just pixels? Paint lane. Neither? Check for the fast lane. And verify in a trace.

### Worked example

Two implementations of a drawer sliding in from the left. Implementation A animates left from minus 300 pixels to zero on a positioned element. Left is a layout property: every single frame runs style, then layout — where the browser must at least prove nothing else moved — then paint, then raster, then composite. Sixty full pipeline runs per second, all needing the main thread; any script hiccup stutters the drawer. Implementation B animates transform translateX over the same distance as a CSS transition, with the drawer promoted to its own layer. Frame one may pay promotion cost; every frame after is a single transform-tree value update ticked on the compositor thread. Mid-animation, a 500-millisecond analytics task lands on the main thread: drawer A freezes mid-slide; drawer B glides through, untouched. Identical pixels when it works — opposite floors of the pipeline, opposite failure behavior.

### Self-quiz

1. Classify these into lanes: margin-left, background-color, transform, visibility, display none, box-shadow.
2. Why can the compositor apply a transform change without re-rasterizing, but not a background-color change?
3. When is reading offsetWidth expensive, when is it cheap, and what determines the difference?

---

## Part 9 — Thrashing, Forced Sync Layout, and the Escape Hatches (Jank Surgeon)

**The Handle:** *Never ask the surveyor a question right after moving a fence post — batch your questions, then your moves.*

### The mechanism

Part 8 named forced synchronous layout; this part is the surgery. The catastrophic pattern is layout thrashing: a loop that alternates writes and geometry reads. Each write dirties layout; each read then forces a fresh synchronous layout to answer truthfully; the next iteration's write re-dirties it; and so on. Fifty iterations means fifty full style-and-layout passes inside one task, turning a two-millisecond job into a long task. The signature in DevTools is unmistakable: a JavaScript task stuffed with repeated purple Layout blocks, each flagged with a forced-reflow warning pointing at your line of code.

The cure is a scheduling discipline, not an API: batch reads, then batch writes. Do all your geometry reads first, while the tree is clean and reads are cheap lookups. Then do all your writes — each just sets a dirty bit, and the one real layout happens at the frame boundary, amortized across every write. Restructuring the fifty-iteration loop into "read all fifty measurements into an array, then apply all fifty style changes" collapses fifty forced layouts into zero, with one natural layout at the frame edge. When reads and writes come from different components that can't see each other, the same discipline can be enforced by phase: reads at the top of a requestAnimationFrame callback before anything writes, writes after — which is essentially what libraries like fastdom institutionalize.

Second instrument: will-change, done right. Writing will-change transform tells the engine to promote the element ahead of time, so an upcoming transform animation is compositor-ready on frame one instead of paying promotion cost mid-interaction. Done wrong, it's the layer-explosion machine from Part 5: applied to hundreds of elements, or left on permanently "for luck," it allocates a texture per element and drowns the GPU in memory. The discipline: apply it shortly before the animation — on hover-intent, on interaction start — remove it when the animation ends, and never apply it in a broad selector. If the element is animated constantly, promotion is fine; if it animates once a session, promotion should live only around that once.

Third: move animation off the main thread entirely wherever the design allows. Motion expressed as transform, fades as opacity, driven declaratively — CSS transitions, animations, or compositable Web Animations — get ticked on the compositor and become immune to main-thread congestion. A JS rAF loop writing transforms is the fallback for genuinely dynamic motion, and it at least stays out of layout and paint, but it re-enters the main-thread lottery.

Fourth, the work-skipping contracts. CSS containment — contain: layout, paint, or the strict combination — is a promise you make to the engine: "nothing inside this box affects layout or paint outside it, and vice versa." The engine can then trust the boundary and skip recalculating the subtree when outside changes, or vice versa, shrinking invalidation blast radii. content-visibility auto goes further: the engine skips rendering work — style, layout, paint — for offscreen subtrees entirely, resurrecting them as they approach the viewport, with contain-intrinsic-size providing a placeholder size so the scrollbar doesn't lie. For long pages of repeated sections, content-visibility auto delivers virtualization-like wins in one CSS line — with the caveat that the sizes must be estimated honestly, or you trade rendering cost for scroll-anchoring jumpiness.

### Worked example

A resizable-columns table: dragging a divider resizes 30 columns, and the original code loops over columns doing "read this column's offsetWidth, then set its neighbor's width" — the textbook interleave. The drag handler fires per mousemove, each invocation forcing 30 synchronous layouts; the trace shows 60-millisecond tasks and the drag visibly chugs. Surgery, in order. First, split phases: one loop reads all 30 widths into an array off the clean tree; a second loop writes all 30 new widths — the trace collapses to one layout per mousemove. Second, throttle to frames: move the write phase into a rAF callback so ten mousemoves within one frame produce one layout, not ten. Third, contain the blast: contain: strict on each cell's content wrapper means a column resize re-lays-out that column's cells without the engine proving the whole table innocent. The drag goes from chugging to fluid, and no algorithm changed — only when questions were asked relative to when fence posts moved.

### Self-quiz

1. Describe layout thrashing mechanically: what does the write do, what does the read do, and why does a loop multiply the cost?
2. What are the two failure modes of will-change, and what's the discipline for using it correctly?
3. What promise does contain: strict make to the engine, and what does content-visibility auto add beyond containment?

---

## Part 10 — INP, CLS, and Architect-Level Judgment (Pipeline Architect)

**The Handle:** *INP and CLS are not scores, they are stack traces of the pipeline — read them like one.*

### The mechanism

The top rung is reading the user-facing metrics as pipeline diagnostics, and making design-time calls before any profiler runs.

Interaction to Next Paint — INP — measures, for interactions across the page's life, the time from user input to the next frame that visibly responds, reporting roughly the worst of them. It decomposes into three phases that map exactly onto machinery you now own. Input delay: the tap arrived, but the main thread was busy with an existing task, so the event handler couldn't start — that's Part 1's long-task problem; the cure is breaking up tasks and yielding. Processing duration: the handlers themselves ran long — heavy synchronous work, or forced layouts inside handlers from Part 9; the cure is doing less synchronously and deferring non-visual work past the paint. Presentation delay: handlers finished but the frame took long to produce — massive style recalc from Part 3, wide layout from Part 4, expensive paint and raster from Parts 5 and 6. Given a bad INP, you ask which phase dominates, and each answer indicts a specific pipeline stage. That's why the Handle calls it a stack trace.

Cumulative Layout Shift — CLS — measures visual instability: existing, visible elements changing their start position between two frames without a recent user input to justify it. Each shift scores as impact fraction times distance fraction — how much of the viewport the moving elements occupied across both frames, times how far they moved as a fraction of the viewport's larger dimension — and the metric sums the worst burst of shifts. Mechanically, every layout shift is a Part 4 event: something entered or resized in the layout tree and pushed neighbors through their containing blocks. The classic offenders are all late-arriving geometry: images without width and height attributes (the fix — declared dimensions — lets layout reserve space before the image loads), injected ads and banners without reserved slots, and web fonts whose metrics differ from the fallback, re-wrapping every paragraph on arrival. Note the deep connection: transform animations don't count as layout shifts precisely because transforms happen after layout — the composite lane is CLS-invisible by construction. The pipeline model and the metric agree.

Architect-level judgment is applying all ten rungs at design time. Animation strategy: define motion in composite-lane vocabulary — translate and scale, opacity fades — as a design-system rule, so the accordion is designed as a transform-based reveal rather than discovered to be a height animation in a profiler. Layer budget: treat composited layers as allocated memory, promote the few persistently-animating surfaces deliberately, and audit with the Layers panel rather than sprinkling will-change. Long-list strategy: for thousands of items, choose between content-visibility auto — one line, engine-managed, sizes must be estimable — and JS virtualization — more control, more machinery — based on item-height predictability and interaction needs. And the meta-skill: RenderingNG is regular enough to reason about predictively. "This change dirties geometry in a wide containing block, so layout will dominate; the interaction budget is 200 milliseconds; therefore reserve space up front and animate the reveal with a transform" is a sentence you can now say before writing code. Profiling confirms; the model predicts.

### Worked example

A product-grid page ships with INP of 620 milliseconds on the "add to cart" tap and CLS of 0.31. Read them like stack traces. Field data splits the INP: 250 input delay, 300 processing, 70 presentation. The input delay points to long tasks near interaction time — a trace shows a 400-millisecond analytics flush; it gets chunked and yielded. The processing duration points inside the handler — it synchronously recomputes the cart panel and reads offsetHeight after writes, forcing layout; reads get hoisted, the recompute deferred until after the confirming paint. Presentation was fine — the pipeline itself was healthy; the main thread was just late and overworked. CLS decomposes into two shifters: product images without dimension attributes — each image load reflowed the grid — fixed by declared width and height so layout reserves the boxes; and a promo banner injected at the top, pushing the entire grid down — impact fraction huge because the whole grid moved — fixed by a reserved slot with min-height. Post-fix: INP 180, CLS 0.02. No stage of that investigation was guesswork; every number indicted a rung.

### Self-quiz

1. Name INP's three phases and, for each, one pipeline cause and its fix.
2. How is a single layout shift scored, and why are transform animations exempt from CLS by construction?
3. You're designing an expandable FAQ accordion before writing any code. Walk the architect reasoning: which lane should the animation live in, what CLS risk exists, and what would you decide up front?

---

## Closing: the whole pipeline in one breath

Bytes stream in and become the DOM incrementally while a scout pre-fetches everything visible in markup; CSS builds its own tree and blocks the reveal, not the build. Style recalc tries every element against the selectors and emits computed styles plus a layout tree of everything that occupies space. Layout surveys the geometry — cascading through containing blocks, re-measuring only dirty subtrees — and emits an immutable fragment tree. Paint records display lists in stacking order and layerization decides which content gets its own sheet, with transforms and effects factored into property trees. Commit hands the snapshot to the compositor thread, which tiles, rasters on the GPU, and assembles draw quads into frames — independently enough that scrolling survives a dead main thread. VSync conducts the same program every frame: input, rAF, style, layout, paint, commit, composite. Every property change boards at one floor — geometry rides the whole line, pixels skip layout, transform and opacity board at the compositor. Reads after writes force the pipeline early; batching, will-change discipline, containment, and content-visibility are the escape hatches. And INP and CLS are the pipeline reporting its own stack traces from the field. Sixteen point seven milliseconds; you now know where every one of them goes.
