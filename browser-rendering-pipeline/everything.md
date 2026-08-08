Browser Rendering Pipeline. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/high-level-lesson.md)
5. [Pixels On A Schedule](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L01-pixels-on-a-schedule.md)
6. [Parsing Dom Cssom Preload Scanner](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L02-parsing-dom-cssom-preload-scanner.md)
7. [Style Recalc And The Layout Tree](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L03-style-recalc-and-the-layout-tree.md)
8. [Layout And Reflow](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L04-layout-and-reflow.md)
9. [Paint And Layerization](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L05-paint-and-layerization.md)
10. [Compositor Raster And Gpu](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L06-compositor-raster-and-gpu.md)
11. [Raf Frame Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L07-raf-frame-lifecycle.md)
12. [Layout Paint Composite Triggers](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L08-layout-paint-composite-triggers.md)
13. [Thrashing And Escape Hatches](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L09-thrashing-and-escape-hatches.md)
14. [Inp Cls Architect Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/lessons/L10-inp-cls-architect-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/browser-rendering-pipeline/dictionary.md)


Part 1. Index.

The Browser Rendering Pipeline.
From bytes to pixels: a 10 rung ladder through parsing, style, layout, paint, and compositing, until jank is a diagnosis, not a mystery.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

The Browser Rendering Pipeline, Rate Yourself 1 10.

Be honest. Place yourself at the highest level where every descriptor is true without looking anything up. This guide covers the machine underneath rendering, from bytes arriving over the network to pixels on glass. (The sibling browser performance guide covers symptoms and tooling; this one covers the pipeline itself.)

Level 1, Frame Watcher.
You know the browser redraws the screen many times per second (typically 60) and that "jank" means it missed a redraw deadline.
You can say, in one sentence, that HTML/CSS/JS come in as text and end up as pixels through a multi step pipeline.
You know JavaScript and page rendering compete for the same main thread.

Level 2, Parser.
You can explain how HTML text becomes a DOM tree (tokenize, then build nodes) and that the DOM is a live object tree, not the source text.
You know a plain tag pauses HTML parsing and why defer/async exist.
You can describe what the preload scanner does: it races ahead of the blocked parser to discover and fetch resources early.
You know CSS is parsed into a separate structure (the CSSOM) and that CSS blocks rendering, not parsing.

Level 3, Stylist.
You can explain style recalculation: matching selectors against elements to produce a computed style for every element.
You know the difference between the DOM and the tree the browser actually renders from (e.g., nodes have no box; pseudo elements do).
You can predict roughly which DOM or class changes force styles to be recalculated, and that the browser tries to invalidate only affected subtrees.

Level 4, Surveyor.
You can define layout (reflow): computing the size and position of every box.
You can explain why layout is global ish: a width change in one element can cascade through containing blocks and shift the whole page.
You can name several properties that always cause layout when changed (width, height, top/left, font size) without checking a reference.

Level 5, Painter.
You can explain paint as recording drawing commands (a display list), not immediately putting pixels on screen.
You know what a stacking context is and roughly which properties create one.
You can explain layerization: why the browser promotes some content to its own composited layer, and the memory cost of doing so.

Level 6, Compositor.
You can describe the compositor thread's job and why scrolling can stay smooth while the main thread is busy.
You can explain rasterization (turning paint records into pixel tiles) and that final assembly of the frame happens in the GPU process.
You can sketch the thread/process handoff: main thread becomes commit becomes compositor thread becomes raster becomes display, in order, from memory.

Level 7, Frame Conductor.
You can walk the full per frame lifecycle in order: input handling, requestAnimationFrame callbacks, style, layout, paint, commit, composite.
You know when rAF callbacks run relative to style/layout, and why rAF is the right place for visual updates instead of setTimeout.
You can explain VSync, the frame budget, and what actually happens when a frame is dropped.

Level 8, Trigger Tracker.
Given a CSS property change, you can classify it correctly: triggers layout+paint+composite, paint+composite, or composite only, for the common properties, from memory.
You can explain why transform and opacity can skip layout and paint.
You know which JS reads (offsetHeight, getBoundingClientRect, getComputedStyle) can force the browser to do work early, and why.

Level 9, Jank Surgeon.
You can define forced synchronous layout and layout thrashing precisely, spot the read write read write pattern in real code, and restructure it (batch reads, then writes).
You use will change, transform based animation, and off main thread animation deliberately, and you can articulate when will change hurts (layer explosion, memory).
You can apply CSS containment / content visibility and explain what work each one lets the browser skip.

Level 10, Pipeline Architect.
You can explain INP mechanically, input delay, processing duration, presentation delay, and tie each segment to specific pipeline stages.
You can explain CLS mechanically: what counts as a layout shift, how the impact and distance fractions work, and which pipeline stage detects it.
You can describe Chrome's RenderingNG architecture at a working level (e.g., what happens at commit, why raster and compositing moved off the main thread) and use that model to predict performance behavior in systems you haven't profiled yet.
You make architectural calls, animation strategy, layer budgets, virtualization vs containment, from the pipeline model first, and use profiling to confirm rather than explore.


Part 3. Concepts.

The Browser Rendering Pipeline, The Route Up.

Ten rungs from "the screen just updates" to architect level judgment about how bytes become pixels. Each rung assumes only the rungs below it. Canon sources: Chrome's "Inside look at modern web browser" series, the RenderingNG docs, and web.dev's rendering performance guides.

Rung 1, Frame Watcher.

Concepts: frames and refresh rate, the 16.7 ms frame budget at 60 Hz, jank as a missed deadline, the bird's eye pipeline (bytes becomes DOM becomes style becomes layout becomes paint becomes composite), main thread vs other threads at a glance.

Handle: The browser is a flipbook artist with a 16 millisecond deadline per page.

Lesson: L01, Pixels on a Schedule

Rung 2, Parser.

Concepts: tokenization and DOM tree construction, parser blocking scripts, defer/async, the preload scanner and speculative fetching, CSS parsing into the CSSOM, render blocking vs parser blocking resources.

Handle: Scripts stop the parser, but a scout runs ahead fetching everything it can see.

Lesson: L02, Parsing: DOM, CSSOM, and the Preload Scanner

Rung 3, Stylist.

Concepts: style recalculation, selector matching and computed style, the layout tree vs the DOM (, pseudo elements, anonymous boxes), style invalidation and why the browser recalcs subtrees rather than the world.

Handle: Style recalc is a courtroom: every element stands trial against every selector, and the computed style is the verdict.

Lesson: L03, Style Recalc and the Layout Tree

Rung 4, Surveyor.

Concepts: layout (reflow), box geometry, containing blocks, why one size change can cascade page wide, dirty bits and incremental layout, layout triggering properties, the fragment tree as RenderingNG's immutable layout output.

Handle: Layout is surveying: move one fence post and every neighbor's property line gets re measured.

Lesson: L04, Layout and Reflow

Rung 5, Painter.

Concepts: paint as recording a display list (paint records), paint order and stacking contexts, paint invalidation and damage rects, layerization, what gets promoted to its own composited layer and what that costs in memory.

Handle: Paint writes the recipe; nothing hits the pan yet, and some ingredients get their own pan entirely.

Lesson: L05, Paint and Layerization

Rung 6, Compositor.

Concepts: the compositor thread, commit (main thread hands the compositor a snapshot), tiling and rasterization, the GPU process and textures, draw quads and the display compositor, why scrolling survives a busy main thread.

Handle: The compositor is a collage artist on another thread: it can slide the pre rastered pieces around even while the painter is stuck.

Lesson: L06, The Compositor, Raster, and the GPU

Rung 7, Frame Conductor.

Concepts: the full per frame lifecycle in order (input becomes rAF becomes style becomes layout becomes paint becomes commit becomes composite), VSync and BeginFrame scheduling, where requestAnimationFrame sits and why it beats setTimeout for visual work, dropped frames and checkerboarding.

Handle: Every frame is the same concert program in the same order, and VSync is the conductor's baton.

Lesson: L07, The rAF Aligned Frame Lifecycle

Rung 8, Trigger Tracker.

Concepts: the three change classes, layout+paint+composite, paint+composite, composite only; why transform and opacity are compositor friendly; property to pipeline mapping for the common properties; JS reads that force early pipeline work (offsetHeight, getBoundingClientRect, getComputedStyle).

Handle: Every property change enters the pipeline at some floor and rides it all the way down, the cheap ones board at the bottom.

Lesson: L08, What Triggers Layout, Paint, or Composite

Rung 9, Jank Surgeon.

Concepts: forced synchronous layout, layout thrashing and the read write interleave, batching reads before writes, will change done right (and layer explosion done wrong), transform based and off main thread animation, CSS containment and content visibility as work skipping contracts.

Handle: Never ask the surveyor a question right after moving a fence post, batch your questions, then your moves.

Lesson: L09, Thrashing, Forced Sync Layout, and the Escape Hatches

Rung 10, Pipeline Architect.

Concepts: INP mechanics (input delay, processing duration, presentation delay mapped to pipeline stages), CLS mechanics (layout shift detection, impact fraction no distance fraction), RenderingNG's architecture as a predictive model, architect level calls: animation strategy, layer budgets, containment vs virtualization, reasoning before profiling.

Handle: INP and CLS are not scores, they are stack traces of the pipeline, read them like one.

Lesson: L10, INP, CLS, and Architect Level Judgment


Part 4. High Level Lesson.

The Browser Rendering Pipeline, High Level Lesson.
One self contained mini course over the whole ladder: how bytes become pixels, sixty times a second. Ten parts, one per rung, each with the core mental model (the Handle), the full mechanism in plain prose, a worked example, and self quiz questions. Designed to be read aloud or quizzed from on a phone, no diagrams required, everything is in the words.

Canon sources behind everything here: Chrome's "Inside look at modern web browser" series by Mariko Kosaka, the Chromium RenderingNG architecture docs, and web.dev's rendering performance guides. When this lesson and a random blog post disagree, trust this lesson; when this lesson and a DevTools trace disagree, trust the trace.

Part 1, Pixels on a Schedule (Frame Watcher).

The Handle: The browser is a flipbook artist with a 16 millisecond deadline per page.

The mechanism.

Everything on a screen is an illusion of motion built from still images. Your display refreshes at a fixed rate, sixty times per second on most screens, higher on newer ones, and at each refresh it shows whatever finished picture the browser has ready. Each of those still pictures is called a frame. At 60 hertz, a new frame is due every 16.7 milliseconds. That number is the single most important budget in front end performance, so say it out loud: sixteen point seven milliseconds.

If the browser finishes a new frame in time, the animation looks smooth. If it doesn't, the display simply shows the old frame again. Nothing crashes, nothing errors, the picture just doesn't change when it should have. The user experiences this as jank: a stutter, a hitch, a scroll that feels like it's dragging through mud. Jank is not a mysterious quality; it is a missed deadline, and every missed deadline has a cause you can find in a profiler.

So what has to happen inside those 16.7 milliseconds? The bird's eye pipeline, which the rest of this course unpacks stage by stage, goes like this: bytes arrive from the network and become the DOM, a tree of elements. CSS becomes the CSSOM, a parallel structure of style rules. Style calculation marries the two, deciding what every element should look like. Layout figures out where every box goes and how big it is. Paint records instructions for what pixels to draw. And compositing assembles the final image from pre drawn pieces and hands it to the screen. Bytes, DOM, style, layout, paint, composite. Not every frame runs every stage, that fact is the key to the whole course, but that is the full order, and stages never run out of order.

One more foundation: the browser is not one program on one thread. A modern browser like Chrome is split into multiple processes. The browser process handles the address bar, network, and coordination. Each tab typically gets its own renderer process, which is where your page actually lives, the DOM, your JavaScript, the pipeline stages above. And a GPU process talks to the graphics hardware. Inside the renderer process, the star of the show is the main thread: it runs your JavaScript, style calculation, layout, and paint. Almost everything expensive happens there, which means almost every jank problem is a main thread problem. But there is a second important character, the compositor thread, which can do a surprising amount of work, including keeping scrolling alive, even when the main thread is completely stuck. Hold that thought; it becomes the hero of Part 6.

Worked example.

Imagine a page with a spinning loading indicator, animated by JavaScript that runs every frame. Now a click handler kicks off a function that takes 200 milliseconds to run on the main thread, parsing a big JSON blob, say. What happens to the spinner? Two hundred milliseconds is twelve frame deadlines. If the spinner is driven by JavaScript, it needs the main thread every frame, and the main thread is busy, so the spinner freezes for twelve frames, visibly, since anything over about three dropped frames reads as a stutter to a human. If the same spinner were a CSS animation of a compositor friendly property, it could keep spinning through the entire block, because the compositor thread doesn't need the main thread to redraw a moving texture. Same visual, same 200 millisecond task, completely different user experience, and the difference is entirely about which thread owns the animation.

Self quiz.
What is the frame budget at 60 hertz, and what exactly happens visually when the browser misses it?
Recite the bird's eye pipeline stages in order, from network bytes to the screen.
Which thread runs JavaScript, style, layout, and paint, and why does that make it the usual suspect in jank investigations?

Part 2, Parsing: DOM, CSSOM, and the Preload Scanner (Parser).

The Handle: Scripts stop the parser, but a scout runs ahead fetching everything it can see.

The mechanism.

HTML arrives from the network as a stream of bytes, and the browser starts building immediately, it does not wait for the whole document. The bytes are decoded into characters, the characters are fed through a tokenizer that recognizes tags and text, and a tree builder assembles those tokens into DOM nodes. This process is incremental and it never fails: the HTML spec defines exact error recovery for every malformed input, which is why all browsers build the same DOM from the same broken markup. The browser can even render the partial DOM it has so far, which is why the top of a long page appears before the bottom has finished downloading.

But the parser has an off switch, and it's the classic script tag. When the parser hits a plain, no defer, no async, it must stop building the tree, download the script if it's external, execute it to completion, and only then resume. This isn't laziness; the language forces it. A script can call document.write, which injects markup at the current parse position, meaning the parser literally cannot know what comes next until the script has run. And scripts get synchronous DOM access with a guarantee that they see the document exactly as parsed so far.

There's a second blocker layered on top: a script might read computed styles, and the answer depends on every stylesheet that appears before it. So the browser will not execute a script until the render blocking stylesheets above it have downloaded and parsed. Chain the rules and you get the classic worst case: a stylesheet link followed by a classic script means DOM construction below the script is blocked on the script, and the script is blocked on the stylesheet. The CSS, which never blocks parsing by itself, now transitively blocks parsing through the script.

The escape hatches are attributes. defer downloads in parallel and executes after parsing completes, in document order, before DOMContentLoaded, the parser never stops, and this is the default choice for application code. async downloads in parallel but executes the instant the download lands, in arrival order, possibly pausing the parser mid document, right only for independent scripts like analytics. Module scripts are deferred by default.

Now the scout. If a blocking script also blocked all resource discovery, the network would sit idle behind every script. Browsers prevent that with the preload scanner: a lightweight second scanner that races ahead through the raw markup, especially while the main parser is blocked, spotting fetchable resources like image sources, script sources, and stylesheet links, and kicking off speculative downloads immediately. By the time the real parser arrives, the bytes are already in flight. The critical corollary is what the scanner cannot see, because it reads markup only. It is blind to resources referenced from CSS, like background images and fonts. It is blind to anything injected by JavaScript, like a client rendered hero image. And it is blind to chains inside stylesheets, which become hidden serial waterfalls. When a critical resource is invisible to the scanner, the fix is to restore visibility: put it back in the markup, a real tag beats a CSS background for your biggest image, or use.

CSS gets its own parser and its own tree, the CSSOM. The load bearing fact: stylesheets are render blocking by default. The DOM keeps building underneath, but the browser refuses to paint anything until the render blocking CSS is ready, because painting unstyled content that visibly restyles a moment later, the flash of unstyled content, was judged worse than showing nothing. Keep the two vocabulary terms separate forever: scripts are parser blocking, CSS is render blocking. Half of all waterfall misdiagnoses come from mushing those together.

Worked example.

A page has, in its head, a 100 kilobyte stylesheet, then a classic script tag, then the body containing ten images. Walk the timeline. The parser starts building the DOM, sees the stylesheet link, starts the CSS download, and keeps parsing. It hits the script and freezes. The script downloads quickly but cannot execute, the stylesheet above it isn't done, and the script might read styles. Meanwhile the preload scanner has already read ahead into the body and started downloading all ten images, so the network is saturated the whole time. The stylesheet lands, the CSSOM builds, the script executes, parsing resumes, and the images are already local. Now change one detail: suppose the biggest image was not an tag but a CSS background image. Its URL lives inside the stylesheet, invisible to the scanner, discoverable only after the CSS downloads, parses, and style resolves, pushing your largest visual element multiple network round trips later. One markup decision, potentially a second of difference in when the hero appears.

Self quiz.
Why must a classic script stop the parser? Name the two language level capabilities that force it.
Explain how a stylesheet can delay DOM construction even though CSS is not parser blocking.
Name three kinds of resources the preload scanner cannot discover, and the fix for each.

Part 3, Style Recalc and the Layout Tree (Stylist).

The Handle: Style recalc is a courtroom: every element stands trial against every selector, and the computed style is the verdict.

The mechanism.

At the end of parsing the browser holds two trees, DOM and CSSOM, and neither says what anything looks like. Style recalculation is the marriage. For each element, the browser must determine which selectors match it, gather the matching declarations, resolve conflicts using specificity and cascade order, fill gaps with inheritance from the parent and with defaults, and convert relative values into absolute ones. The output for each element is its computed style: a complete, resolved set of every CSS property with a concrete value. Nothing is left ambiguous, every element gets a verdict on every property, whether or not any author stylesheet mentioned it.

Selector matching is the expensive part, and browsers optimize it with a trick worth knowing: they match selectors right to left. For a selector like, the browser starts from the rightmost part, is this element an anchor?, and only if that matches does it walk up the ancestors checking the rest. Most elements fail the rightmost test immediately, which prunes the search. This is why an over broad rightmost key like a bare universal or tag selector is more costly than a specific class: it forces the ancestor walk for far more elements.

Browsers also refuse to re judge the whole world on every change. Style invalidation is the machinery that limits recalculation: when a class changes on one element, the engine uses precomputed invalidation sets to figure out which descendants and siblings could possibly be affected by that change, and recalculates only those. This is why toggling a class on a leaf node is cheap but toggling one on the body element, or rewriting a stylesheet, can trigger a page wide recalc.

The second output of this stage is subtler and more important: the layout tree, historically called the render tree. It is not the DOM. The layout tree contains one node for each thing that will actually occupy space, and the mapping to DOM is lossy in both directions. Elements with exist in the DOM but have no layout node at all, they are simply absent from geometry. Contrast, which keeps its layout node and its space; it just isn't drawn. In the other direction, things appear in the layout tree that were never DOM elements: and pseudo elements get real layout nodes, and the engine invents anonymous boxes to satisfy structural rules, for example, wrapping raw text that sits directly inside a block. So the layout tree is the geometric cast of characters: everything that will be measured in the next stage, and nothing that won't.

Worked example.

A page toggles dark mode by adding a class to the element, and the stylesheet has hundreds of rules scoped under that class. What happens? The class change on the root invalidates, potentially, every element on the page, the invalidation sets say "anything could match differently now", so the browser recalculates computed style for the entire tree. On a 5,000 element page that might take tens of milliseconds, a visible hitch. Compare toggling an class on one button whose rules only ever target the button and its icon: invalidation sets confine the recalc to that tiny subtree, and it costs microseconds. Same operation, classList.add, wildly different cost, entirely determined by how much of the tree the change could plausibly affect. This is also why CSS custom properties changed at the root, then referenced everywhere, can make theme switches expensive: the invalidation surface is the whole document.

Self quiz.
What are the two inputs and the two outputs of the style stage?
Why do browsers match selectors right to left, and what kind of selector defeats that optimization?
Give two ways the layout tree differs from the DOM, one where DOM content is missing from it and one where layout tree content was never in the DOM.

Part 4, Layout and Reflow (Surveyor).

The Handle: Layout is surveying: move one fence post and every neighbor's property line gets re measured.

The mechanism.

Layout answers the question style cannot: exactly where does every box sit, and exactly how big is it? The input is the layout tree with computed styles; the output is geometry, for every box, its position and size in precise coordinates. In Chromium's modern architecture, RenderingNG, that output is called the fragment tree, and it's immutable: layout produces a fresh read only geometry snapshot rather than scribbling positions onto mutable objects, which makes it safe to hand to later stages and to other threads.

The reason layout is the most feared stage is that geometry is relational. A box's size can depend on its parent, a percentage width resolves against the containing block. A parent's size can depend on its children, a shrink to fit box, or any normal block whose height is determined by its content. Siblings depend on each other, in normal flow, each block starts below the previous one, so one growing element pushes every following sibling down. Text makes it worse: change a font size and every line box in the paragraph re wraps, changing the paragraph's height, changing everything after it. This is the cascade the Handle warns about: one fence post moves, and the surveyor may have to re measure a chain of neighbors that reaches the bottom of the page.

The key structural concept is the containing block: the ancestor box against which an element's percentage sizes and positioned offsets resolve. For a normally flowing element it's essentially the nearest block ancestor's content area; for an absolutely positioned element it's the nearest positioned ancestor; for fixed position elements it's usually the viewport. Containing blocks define the channels along which size changes propagate, when you ask "how far can this change cascade," you're asking "what chain of containing blocks and following siblings hangs off this box."

Browsers do not re layout the world every time. Like style, layout is incremental: when something changes, the engine marks the affected boxes dirty, a dirty bit is just a flag saying "this geometry is stale", and dirtiness propagates up the ancestor chain, since a child's new size might change its parent's. At the next layout pass, the engine walks the tree and re measures only dirty subtrees, reusing cached geometry everywhere else. The practical consequence: the cost of a layout is not fixed. It's proportional to how much of the tree your change could affect. Resizing a leaf badge is nearly free; changing the width of the page's main column re measures nearly everything inside it.

Which changes dirty layout? Anything that could alter size or position: width, height, padding, margin, borders, top and left on positioned elements, display, position, float, font properties, adding or removing DOM nodes, and changing text content. Keep that list loosely in mind, Part 8 turns it into a formal classification system.

Worked example.

Consider a chat app with 400 messages in a scrollable column, and a new message is appended at the bottom. What does layout do? The new message's box must be measured, its text wrapped into line boxes, its height determined. The column's content height grows, dirtying the column. But the 400 existing messages above it? Their geometry is untouched, nothing above an appended last child moves, so the engine reuses their cached layout. Cheap. Now instead, suppose the app changes the column's width by 20 pixels because a sidebar toggled. Every one of the 400 messages has a percentage based or auto width resolving against that column: every message is dirty, every paragraph re wraps its text, every height potentially changes, and layout re measures the entire list. Same app, both "one small change," but one dirties a leaf and one dirties a containing block with 400 dependents. Estimating this blast radius before you make a change is the surveyor's core skill.

Self quiz.
What is a containing block, and why is it the right concept for predicting how far a size change cascades?
Explain dirty bits and incremental layout: how does the engine avoid re measuring the whole page?
Why does changing a font size tend to be a page wide layout event rather than a local one?

Part 5, Paint and Layerization (Painter).

The Handle: Paint writes the recipe; nothing hits the pan yet, and some ingredients get their own pan entirely.

The mechanism.

With geometry settled, the browser must decide what pixels to draw, but here's the twist that surprises everyone: the paint stage doesn't draw any pixels. Paint is a recording step. The main thread walks the layout results and produces display lists, ordered sequences of paint records like "fill this rectangle with this color," "draw this text run at these coordinates," "draw this image scaled into this box." It's a recipe, a list of drawing commands, not a bitmap. The actual pixel pushing, rasterization, happens later, on other threads, in Part 6. Separating the recording from the execution is what lets the expensive part leave the main thread.

Paint order matters and is not simply document order. CSS defines a strict stacking algorithm: backgrounds and borders, then negative z index children, then in flow content, then floats, then positioned and higher z index content. The unit of this ordering is the stacking context, an element that becomes an atomic group for z ordering, created by things like a positioned element with a z index, opacity below one, a transform, or a filter. Inside a stacking context, children are ordered relative to each other; the context as a whole is then ordered as one unit among its siblings. This is why z index 9999 on a tooltip can still lose to a modal with z index 10: if the tooltip is trapped inside a stacking context whose own z index is low, no number inside it can escape. Stacking contexts are paint's jurisdiction rules.

Like style and layout, paint is incremental. When appearance changes, a background color, a text change, the engine computes damage: the region whose recorded display items are stale, sometimes called the damage rect or invalidated region. Only that region's paint records are re recorded, and only the corresponding area will be re rasterized. A blinking cursor invalidates a sliver; a full screen background change invalidates everything.

Now layerization, the bridge to the compositor. The browser can decide that some content deserves its own layer, its own separate recipe and, eventually, its own independent texture in memory, like a cel in classic animation drawn on its own transparent sheet. Content gets promoted because it moves independently or can change independently: things with active transform animations, elements with will change hints, videos, canvases, fixed position elements, scrollable areas. The payoff is that a promoted layer can be moved, faded, or scrolled without repainting anything, the compositor just repositions the sheet. The cost is memory: every layer is a bitmap, and a full screen layer at device resolution costs megabytes. Promote everything and you get a layer explosion that can crash a phone tab. In RenderingNG, Chromium refactored this whole area so that transforms, clips, scrolling, and effects live in compact side structures called property trees, rather than being baked into a layer hierarchy, layers reference nodes in the transform tree, clip tree, effect tree, and scroll tree. That factoring is why a transform change can be expressed as "update one value in the transform tree" instead of "rebuild the layer world", a fact Part 8 leans on hard.

Worked example.

A card flips over on hover using a 3D rotation animation. Before the hover, the card is ordinary content painted into the page's main layer. When the animation starts, the engine promotes the card to its own composited layer: its display list is recorded separately and rasterized into its own texture. During the flip, each frame's rotation is just the compositor drawing that same texture at a new angle, zero repainting of the card or the page behind it. Meanwhile the page behind the card, which is now visible through the flipping edges, was already painted in its own layer, so revealing it costs nothing either. Now the anti pattern: a developer, having heard layers are fast, adds will change transform to all 200 cards in the grid. Two hundred textures get allocated, at, say, 300 by 200 device pixels times four bytes each, roughly a quarter megabyte per card, fifty megabytes total, for cards that flip maybe once a session. Scrolling gets worse, not better, because the compositor now manages 200 sheets and the GPU is memory starved. Layers are a scalpel, not a coat of paint.

Self quiz.
What does the paint stage actually produce, and why is it significant that it isn't pixels?
Explain why a huge z index can fail to bring an element to the front. What concept governs this?
What is the benefit and the cost of promoting content to its own composited layer, and what do RenderingNG's property trees factor out of layers?

Part 6, The Compositor, Raster, and the GPU (Compositor).

The Handle: The compositor is a collage artist on another thread: it can slide the pre rastered pieces around even while the painter is stuck.

The mechanism.

Everything so far ran on the renderer's main thread. Now the work leaves it. Once paint has recorded display lists and layerization has decided the layer structure, the main thread performs a commit: it hands the compositor thread a consistent snapshot of everything it needs, the display lists, the layer list, the property trees. Commit is a synchronization point, and after it, the main thread is free to go run JavaScript or start the next frame's work. The compositor thread takes over.

The compositor's first job is rasterization, finally turning recipes into pixels. Layers can be enormous, think of a long scrollable page, so the compositor divides each layer into tiles, typically a few hundred pixels square, and rasterizes tiles rather than whole layers. Tiling enables prioritization: tiles near the viewport are rastered first, tiles far offscreen may not be rastered at all until you scroll toward them. The raster work itself runs on a pool of dedicated raster threads, and in modern Chromium it happens on the GPU: raster threads issue commands to the GPU process, which executes the display list's drawing operations directly on graphics hardware and stores the results as textures in GPU memory. A texture is just a bitmap living where the graphics chip can use it.

With textures in hand, the compositor thread produces the frame: for each visible tile it emits a draw quad, an instruction saying "draw this texture at this screen position with this transform and opacity." The bundle of quads is a compositor frame, and it's submitted to the GPU process, where a component called the display compositor (Viz, in Chromium) aggregates frames, from the page, from the browser UI, from iframes in other processes, and issues the final draw calls that put pixels on glass.

Now the payoff, the single most important architectural fact in this course: the compositor thread does not need the main thread. When you scroll, the scroll input can be handled entirely on the compositor thread: it already has rastered tiles, it knows from the scroll property tree what moves, so it just recomputes quad positions and submits a new frame. This is why scrolling stays silky even when the main thread is buried under a two second JavaScript task, and why the same page's click handlers are frozen solid at that exact moment. Scrolling is compositor work; clicking needs the main thread. There is fine print: if you register a non passive touch or wheel event listener, the compositor must wait to ask the main thread whether you called preventDefault before it can scroll, which is exactly why passive event listeners exist, to tell the compositor "scroll immediately, don't wait for me."

The compositor's independence has a visible failure mode worth naming: scroll somewhere whose tiles haven't been rastered yet, faster than raster can keep up, and the compositor has nothing to draw, you see a blank or checkerboard region until the tiles arrive. That's checkerboarding, and it's the compositor honestly saying "I can move sheets, but I can't invent their contents."

Worked example.

You're reading a long article and flick scroll hard while an ad script hogs the main thread for a full second. Frame by frame: the flick lands on the compositor thread, which owns scrolling. It has rastered tiles for the current viewport and a band above and below. Each frame, it moves the quads up according to scroll velocity and submits a new compositor frame, sixty of them a second, without asking the main thread anything. The scroll is perfectly smooth. But your flick was strong, and you sail past the pre rastered band; raster threads are churning out new tiles, but for two frames a gray checkerboard band flickers at the bottom before tiles land. Meanwhile a "back to top" button on the page ignores your tap entirely for that second, its click handler needs the frozen main thread. One page, same second: smooth scroll, checkerboard flash, dead button. All three behaviors fall directly out of which thread owns which job.

Self quiz.
What does the main thread hand over at commit, and what happens to the main thread afterward?
Trace the path from a display list to pixels on glass: tiles, raster threads, GPU process, quads, display compositor.
Why does scrolling survive a blocked main thread while click handlers don't, and how can an event listener accidentally break that?

Part 7, The rAF Aligned Frame Lifecycle (Frame Conductor).

The Handle: Every frame is the same concert program in the same order, and VSync is the conductor's baton.

The mechanism.

You now know all the players; this part is the sheet music. The display emits a synchronization pulse at its refresh rate, VSync, and the browser's frame scheduler aligns all rendering work to it. When the compositor decides a new frame is needed (something changed, or an animation is running), it sends the main thread a BeginFrame signal, and the main thread runs the frame lifecycle in fixed order: first, input event handlers, queued taps, clicks, key presses are dispatched. Second, requestAnimationFrame callbacks run. Third, style recalculation. Fourth, layout. Fifth, paint recording. Then commit hands off to the compositor thread, which rasters what needs rastering and submits the frame in time for the next VSync. Same program, same order, every frame. Stages that have nothing to do are skipped, but nothing ever runs out of order.

The placement of requestAnimationFrame is the whole reason it exists. A rAF callback runs after input, immediately before style and layout, once per frame, aligned to the display's rhythm. Compare setTimeout: a timer has no relationship to frames. Set a 16 millisecond timer for animation and it drifts, sometimes two timers fire within one frame, doing double work for no visual benefit; sometimes a timer lands just after the frame's style pass, so its visual change waits a full extra frame. It can also keep firing in background tabs, burning battery. rAF, by contrast, fires exactly once per displayed frame, right where a visual mutation is cheapest, your change flows immediately into that same frame's style, layout, and paint. The rule: all visual work driven from JavaScript belongs in requestAnimationFrame. Timers are for non visual scheduling.

There's a matching callback on the other side of the pipeline: requestIdleCallback runs when a frame finished early and the main thread has slack before the next BeginFrame, the place for deferrable, non visual work.

Understanding the lifecycle also explains the failure modes precisely. A long JavaScript task delays everything, input, rAF, style, all of it, because the lifecycle can't start until the task yields; that's a dropped frame, and the display re shows the previous image. A moderately long rAF callback plus heavy style and layout can overrun the budget even with no single "long task." And the compositor side failure is the checkerboard from Part 6: main thread committed fine, but raster couldn't keep pace with scrolling. When you look at a performance trace, you're reading this exact program, the same named stages, in the same order, with the gaps and overruns visible.

One subtlety that catches people: rAF callbacks scheduled during a frame run in the next frame, not the current one. And multiple rAF callbacks scheduled by different code all run in the same batch, in registration order, sharing the frame, one bloated callback in the batch starves the rest.

Worked example.

You're animating a progress bar with JavaScript. Version one uses setTimeout with a 16 millisecond delay, updating a style each tick. On a busy page the timers drift against VSync: a trace shows some frames receiving two timer callbacks, two style writes, one of which is pure waste, and other frames receiving none, so the bar visibly stutters even though the "math" is right. Version two moves the update into requestAnimationFrame and computes position from the timestamp the callback receives, rather than assuming fixed ticks. Now exactly one update runs per displayed frame, positioned right before style; the bar advances by the true elapsed time each frame, so even if a frame is dropped, the next one draws the bar where it should be, a skipped frame, not a slowed animation. The timestamp based math matters: counting callbacks assumes no frame is ever dropped; using elapsed time makes the animation frame rate independent.

Self quiz.
Recite the per frame lifecycle in order, from input to composite, and name what triggers it to start.
Give two concrete reasons requestAnimationFrame beats setTimeout for visual updates.
In a performance trace you see a frame where rAF ran but layout took 30 milliseconds. What does the user see for that frame, and why?

Part 8, What Triggers Layout, Paint, or Composite (Trigger Tracker).

The Handle: Every property change enters the pipeline at some floor and rides it all the way down, the cheap ones board at the bottom.

The mechanism.

The pipeline never re runs stages it doesn't have to, and stages only run downstream from the point of change. So every style mutation can be classified by the first stage it dirties, its entry floor, and the browser runs that stage plus everything after it. Three lanes.

The layout lane, the expensive one: anything that can change a box's size or position. Width, height, padding, margin, border widths, top and left on positioned elements, display, position, float, font size and other text properties, flex and grid properties, plus DOM insertion, removal, and text changes. These dirty layout, so the full line runs: style, layout, paint, raster, composite, with the cascade risk from Part 4 attached.

The paint lane, the middle: anything that changes how pixels look without touching geometry. Color, background properties, border color, border radius, box shadow, outline, text shadow, visibility. Layout is skipped, the geometry is still valid, but paint re records the damaged region and raster redoes those tiles. Cheaper, but not free: raster cost scales with invalidated area, and a full viewport paint lane change on a low end phone is often the dominant frame cost. Memorize the classic contrast pair here: visibility hidden is paint lane, the box keeps its space, it just isn't drawn, while display none is layout lane, because the box leaves the tree and everything reflows around the hole.

The composite lane, the fast one: transform and opacity, plus, in modern engines, additions like filter, applied to content that already has its own composited layer. Nothing about the layer's pixels changed, so the rastered texture is still valid; the compositor just updates a value in the transform or effect property tree and redraws the same texture differently. No layout, no paint, no raster. Better yet, declarative animations of these properties, CSS transitions, CSS animations, compositable Web Animations, are ticked on the compositor thread itself, which is why a transform animation keeps running while the main thread is blocked.

Why exactly these properties? Two reasons that predict all the edge cases. First, transforms are applied after layout by spec, a scaled element still occupies its original layout box, siblings never move, so the browser knows without checking that no geometry changed. Second, moving or fading a texture doesn't change what's in the texture; it's texture sampling, which GPUs do natively. The fine print: the fast lane requires a composited layer, an unpromoted element may pay paint and memory on frame one to create it, which is what will change requests in advance. A texture rastered at one scale and displayed at three x is stretched and blurry until the engine re rasters at rest, that's why zoomed text sharpens a beat after the animation settles. And a JS driven transform in a rAF loop still needs the main thread each frame even though it skips layout and paint; only declarative animations get compositor ticking.

The nastier half of this rung: reads can trigger pipeline work too. Normally writes are lazy, setting a width just marks layout dirty, and the real layout happens once at the frame boundary, batched. But geometry getters, offsetWidth, offsetHeight, clientWidth, scrollTop, getBoundingClientRect, layout dependent getComputedStyle, must return the truth. If layout is dirty when you ask, the browser runs style and layout synchronously, inside your JavaScript, before the getter returns. That's forced synchronous layout. The read is only expensive if a write dirtied the tree earlier in the same task; on a clean tree, geometry reads are cheap cache lookups. Don't memorize frozen property tables, engines evolve, reason it out: does this change geometry? Then layout lane. Just pixels? Paint lane. Neither? Check for the fast lane. And verify in a trace.

Worked example.

Two implementations of a drawer sliding in from the left. Implementation A animates left from minus 300 pixels to zero on a positioned element. Left is a layout property: every single frame runs style, then layout, where the browser must at least prove nothing else moved, then paint, then raster, then composite. Sixty full pipeline runs per second, all needing the main thread; any script hiccup stutters the drawer. Implementation B animates transform translateX over the same distance as a CSS transition, with the drawer promoted to its own layer. Frame one may pay promotion cost; every frame after is a single transform tree value update ticked on the compositor thread. Mid animation, a 500 millisecond analytics task lands on the main thread: drawer A freezes mid slide; drawer B glides through, untouched. Identical pixels when it works, opposite floors of the pipeline, opposite failure behavior.

Self quiz.
Classify these into lanes: margin left, background color, transform, visibility, display none, box shadow.
Why can the compositor apply a transform change without re rasterizing, but not a background color change?
When is reading offsetWidth expensive, when is it cheap, and what determines the difference?

Part 9, Thrashing, Forced Sync Layout, and the Escape Hatches (Jank Surgeon).

The Handle: Never ask the surveyor a question right after moving a fence post, batch your questions, then your moves.

The mechanism.

Part 8 named forced synchronous layout; this part is the surgery. The catastrophic pattern is layout thrashing: a loop that alternates writes and geometry reads. Each write dirties layout; each read then forces a fresh synchronous layout to answer truthfully; the next iteration's write re dirties it; and so on. Fifty iterations means fifty full style and layout passes inside one task, turning a two millisecond job into a long task. The signature in DevTools is unmistakable: a JavaScript task stuffed with repeated purple Layout blocks, each flagged with a forced reflow warning pointing at your line of code.

The cure is a scheduling discipline, not an API: batch reads, then batch writes. Do all your geometry reads first, while the tree is clean and reads are cheap lookups. Then do all your writes, each just sets a dirty bit, and the one real layout happens at the frame boundary, amortized across every write. Restructuring the fifty iteration loop into "read all fifty measurements into an array, then apply all fifty style changes" collapses fifty forced layouts into zero, with one natural layout at the frame edge. When reads and writes come from different components that can't see each other, the same discipline can be enforced by phase: reads at the top of a requestAnimationFrame callback before anything writes, writes after, which is essentially what libraries like fastdom institutionalize.

Second instrument: will change, done right. Writing will change transform tells the engine to promote the element ahead of time, so an upcoming transform animation is compositor ready on frame one instead of paying promotion cost mid interaction. Done wrong, it's the layer explosion machine from Part 5: applied to hundreds of elements, or left on permanently "for luck," it allocates a texture per element and drowns the GPU in memory. The discipline: apply it shortly before the animation, on hover intent, on interaction start, remove it when the animation ends, and never apply it in a broad selector. If the element is animated constantly, promotion is fine; if it animates once a session, promotion should live only around that once.

Third: move animation off the main thread entirely wherever the design allows. Motion expressed as transform, fades as opacity, driven declaratively, CSS transitions, animations, or compositable Web Animations, get ticked on the compositor and become immune to main thread congestion. A JS rAF loop writing transforms is the fallback for genuinely dynamic motion, and it at least stays out of layout and paint, but it re enters the main thread lottery.

Fourth, the work skipping contracts. CSS containment, contain: layout, paint, or the strict combination, is a promise you make to the engine: "nothing inside this box affects layout or paint outside it, and vice versa." The engine can then trust the boundary and skip recalculating the subtree when outside changes, or vice versa, shrinking invalidation blast radii. content visibility auto goes further: the engine skips rendering work, style, layout, paint, for offscreen subtrees entirely, resurrecting them as they approach the viewport, with contain intrinsic size providing a placeholder size so the scrollbar doesn't lie. For long pages of repeated sections, content visibility auto delivers virtualization like wins in one CSS line, with the caveat that the sizes must be estimated honestly, or you trade rendering cost for scroll anchoring jumpiness.

Worked example.

A resizable columns table: dragging a divider resizes 30 columns, and the original code loops over columns doing "read this column's offsetWidth, then set its neighbor's width", the textbook interleave. The drag handler fires per mousemove, each invocation forcing 30 synchronous layouts; the trace shows 60 millisecond tasks and the drag visibly chugs. Surgery, in order. First, split phases: one loop reads all 30 widths into an array off the clean tree; a second loop writes all 30 new widths, the trace collapses to one layout per mousemove. Second, throttle to frames: move the write phase into a rAF callback so ten mousemoves within one frame produce one layout, not ten. Third, contain the blast: contain: strict on each cell's content wrapper means a column resize re lays out that column's cells without the engine proving the whole table innocent. The drag goes from chugging to fluid, and no algorithm changed, only when questions were asked relative to when fence posts moved.

Self quiz.
Describe layout thrashing mechanically: what does the write do, what does the read do, and why does a loop multiply the cost?
What are the two failure modes of will change, and what's the discipline for using it correctly?
What promise does contain: strict make to the engine, and what does content visibility auto add beyond containment?

Part 10, INP, CLS, and Architect Level Judgment (Pipeline Architect).

The Handle: INP and CLS are not scores, they are stack traces of the pipeline, read them like one.

The mechanism.

The top rung is reading the user facing metrics as pipeline diagnostics, and making design time calls before any profiler runs.

Interaction to Next Paint, INP, measures, for interactions across the page's life, the time from user input to the next frame that visibly responds, reporting roughly the worst of them. It decomposes into three phases that map exactly onto machinery you now own. Input delay: the tap arrived, but the main thread was busy with an existing task, so the event handler couldn't start, that's Part 1's long task problem; the cure is breaking up tasks and yielding. Processing duration: the handlers themselves ran long, heavy synchronous work, or forced layouts inside handlers from Part 9; the cure is doing less synchronously and deferring non visual work past the paint. Presentation delay: handlers finished but the frame took long to produce, massive style recalc from Part 3, wide layout from Part 4, expensive paint and raster from Parts 5 and 6. Given a bad INP, you ask which phase dominates, and each answer indicts a specific pipeline stage. That's why the Handle calls it a stack trace.

Cumulative Layout Shift, CLS, measures visual instability: existing, visible elements changing their start position between two frames without a recent user input to justify it. Each shift scores as impact fraction times distance fraction, how much of the viewport the moving elements occupied across both frames, times how far they moved as a fraction of the viewport's larger dimension, and the metric sums the worst burst of shifts. Mechanically, every layout shift is a Part 4 event: something entered or resized in the layout tree and pushed neighbors through their containing blocks. The classic offenders are all late arriving geometry: images without width and height attributes (the fix, declared dimensions, lets layout reserve space before the image loads), injected ads and banners without reserved slots, and web fonts whose metrics differ from the fallback, re wrapping every paragraph on arrival. Note the deep connection: transform animations don't count as layout shifts precisely because transforms happen after layout, the composite lane is CLS invisible by construction. The pipeline model and the metric agree.

Architect level judgment is applying all ten rungs at design time. Animation strategy: define motion in composite lane vocabulary, translate and scale, opacity fades, as a design system rule, so the accordion is designed as a transform based reveal rather than discovered to be a height animation in a profiler. Layer budget: treat composited layers as allocated memory, promote the few persistently animating surfaces deliberately, and audit with the Layers panel rather than sprinkling will change. Long list strategy: for thousands of items, choose between content visibility auto, one line, engine managed, sizes must be estimable, and JS virtualization, more control, more machinery, based on item height predictability and interaction needs. And the meta skill: RenderingNG is regular enough to reason about predictively. "This change dirties geometry in a wide containing block, so layout will dominate; the interaction budget is 200 milliseconds; therefore reserve space up front and animate the reveal with a transform" is a sentence you can now say before writing code. Profiling confirms; the model predicts.

Worked example.

A product grid page ships with INP of 620 milliseconds on the "add to cart" tap and CLS of 0.31. Read them like stack traces. Field data splits the INP: 250 input delay, 300 processing, 70 presentation. The input delay points to long tasks near interaction time, a trace shows a 400 millisecond analytics flush; it gets chunked and yielded. The processing duration points inside the handler, it synchronously recomputes the cart panel and reads offsetHeight after writes, forcing layout; reads get hoisted, the recompute deferred until after the confirming paint. Presentation was fine, the pipeline itself was healthy; the main thread was just late and overworked. CLS decomposes into two shifters: product images without dimension attributes, each image load reflowed the grid, fixed by declared width and height so layout reserves the boxes; and a promo banner injected at the top, pushing the entire grid down, impact fraction huge because the whole grid moved, fixed by a reserved slot with min height. Post fix: INP 180, CLS 0.02. No stage of that investigation was guesswork; every number indicted a rung.

Self quiz.
Name INP's three phases and, for each, one pipeline cause and its fix.
How is a single layout shift scored, and why are transform animations exempt from CLS by construction?
You're designing an expandable FAQ accordion before writing any code. Walk the architect reasoning: which lane should the animation live in, what CLS risk exists, and what would you decide up front?

Closing: the whole pipeline in one breath.

Bytes stream in and become the DOM incrementally while a scout pre fetches everything visible in markup; CSS builds its own tree and blocks the reveal, not the build. Style recalc tries every element against the selectors and emits computed styles plus a layout tree of everything that occupies space. Layout surveys the geometry, cascading through containing blocks, re measuring only dirty subtrees, and emits an immutable fragment tree. Paint records display lists in stacking order and layerization decides which content gets its own sheet, with transforms and effects factored into property trees. Commit hands the snapshot to the compositor thread, which tiles, rasters on the GPU, and assembles draw quads into frames, independently enough that scrolling survives a dead main thread. VSync conducts the same program every frame: input, rAF, style, layout, paint, commit, composite. Every property change boards at one floor, geometry rides the whole line, pixels skip layout, transform and opacity board at the compositor. Reads after writes force the pipeline early; batching, will change discipline, containment, and content visibility are the escape hatches. And INP and CLS are the pipeline reporting its own stack traces from the field. Sixteen point seven milliseconds; you now know where every one of them goes.


Part 5. Pixels On A Schedule.

Pixels on a Schedule.
Every frame the browser shows you is the output of a fixed pipeline racing a hard deadline, and jank is nothing more mysterious than that pipeline missing its train.

Tier: 1/10 Frame Watcher Lesson handle:

Intuition.

Picture a small animation studio that ships one finished movie frame at a time, on a conveyor belt that never stops.

The belt moves at a fixed speed, a new slot passes the delivery window at a steady rhythm, whether the studio is ready or not. Inside the studio, the work is an assembly line: a writer decides what changed in the scene, a stylist decides how everything should look, a surveyor measures where every prop and actor goes, a painter records the brushstrokes, and finally a print shop turns the instructions into an actual picture and slides it into the next open slot on the belt.

Two things about this studio explain almost everything you'll learn in this guide:
The belt does not wait. If the studio misses a slot, the belt shows the previous frame again. The audience sees a stutter, the same image held for two beats instead of one.
Most of the studio is one person. The writer, stylist, surveyor, and painter are all the same overworked employee, the browser's main thread. If that employee is busy doing something else (running your JavaScript, say), nobody is preparing the next frame, no matter how idle everyone else is.

There is one saving grace: the print shop is a different employee. Once the painter's instructions are handed over, the print shop can keep re printing shifted or scaled versions of what it already has, which is why, as you'll see, scrolling can stay smooth even while the main employee is buried.

That is the whole mental model of this lesson: a fixed rhythm belt, an assembly line, one overloaded worker, and a semi independent print shop. The next nine lessons zoom into each station. This one makes sure you can see the whole factory floor.

What's actually happening.

The pipeline, end to end.

When the browser turns your HTML, CSS, and JavaScript into pixels, the work flows through a sequence of stages. Chrome's rendering team (in the RenderingNG documentation) describes the full pipeline in these terms, and the shape is essentially the same in every modern engine:

The blue stages run on the main thread; commit hands off to the compositor side (purple/green), which can keep working even when the main thread is busy.

Read the stages once, slowly, because every later lesson hangs off this list:
Parse. Incoming HTML bytes are tokenized and built into the DOM, the tree of elements. CSS is parsed into the CSSOM, the tree of style rules. (Lesson 2 covers this, including the preload scanner and why scripts block.)
Style. For every element, the engine matches selectors and resolves the cascade to produce a computed style, the final, concrete value of every CSS property for that element. (Lesson 3.)
Layout. Given the computed styles, the engine calculates geometry: how big each box is and where it sits. Change one element's width and the consequences can ripple through everything below it. (Lesson 4.)
Paint. The engine does not directly color pixels here. It records a list of drawing commands, "fill this rectangle with this color, draw this text run at this position", into a display list, in correct visual stacking order. (Lesson 5.)
Layerize and commit. The engine decides which pieces of content get their own compositing layer (content that can move independently, like a transform animated element or the scrolling document), then commits, hands a snapshot of all this data across to the compositor. (Lessons 5 and 6.)
Raster. The recorded drawing commands are executed to produce actual pixels, in tiles, typically with GPU help. (Lesson 6.)
Composite and display. The GPU process assembles the rastered tiles, positioned, scaled, blended, into the final frame and hands it to the operating system for display. (Lesson 6.)

Two structural facts matter even at this altitude.

First: the pipeline runs in order, and each stage consumes the previous stage's output. Style needs the DOM and CSSOM. Layout needs computed styles. Paint needs geometry. You cannot paint a box you haven't measured; you cannot measure a box whose styles you haven't resolved. This ordering is why, in later lessons, "which stage does my change dirty?" becomes the single most useful performance question you can ask: a change that invalidates layout necessarily re runs everything after layout too, while a change that only affects compositing skips nearly the whole line.

Second: the pipeline is incremental, not from scratch. After the first render, the browser doesn't rebuild the world every frame. It tracks what changed, which elements have dirty style, dirty layout, dirty paint, and re runs only the necessary stages over only the affected parts. A frame where nothing changed does close to zero work. A frame where one element's opacity changed can skip straight to compositing. A frame where you inserted 500 DOM nodes re runs a lot of everything. The pipeline is a machine for reacting to change, and the cost of a frame is roughly the cost of the changes you fed it.

The metronome: VSync and the frame budget.

Your display refreshes at a fixed rate. The most common rate is 60 Hz, sixty refreshes per second, though 90 Hz, 120 Hz, and higher displays are increasingly common, especially on phones. At 60 Hz, a new frame is displayed every 1/60th of a second ≈ 16.7 milliseconds. At 120 Hz, every 8.3 ms.

The display's refresh signal, historically called VSync (vertical synchronization), is the conveyor belt from the intuition section. It fires on schedule regardless of what the browser is doing. The browser aligns its rendering work to this signal: when a VSync tick arrives and something on the page needs updating, the browser begins producing a frame, aiming to finish before the next tick.

That gap between ticks is the frame budget. At 60 Hz you have roughly 16.7 ms to run any pending JavaScript, recalc styles, do layout, paint, commit, raster, and composite. In practice the browser itself needs a slice of that time for its own coordination work, so the usable budget for your code plus rendering is meaningfully less than the full interval, a common working assumption is that you should aim to keep your per frame work near 10 ms or under at 60 Hz, leaving headroom. Treat the exact number as a target zone, not a law; the law is only this: all the work for a frame must fit between two ticks.

Here is the crucial asymmetry, and it's the reason "slightly too slow" feels much worse than it sounds:

Frames are not delivered late, they are delivered at the next tick. The display doesn't slow down to accommodate a frame that took 20 ms. If your frame isn't ready at tick N, the display shows the old frame again at tick N, and your new frame appears at tick N+1. A frame that took 17 ms costs exactly as much perceived stutter as a frame that took 33 ms: one full missed interval. Rendering deadlines are cliff edged, not gradual.

A frame that overruns the budget isn't shown late, the old frame repeats, and that repeat is what the user perceives as jank.

This is the precise definition worth internalizing: jank is a missed frame deadline. Not "the page is slow" in some vague sense, a specific, countable event where the pipeline failed to deliver a new frame in time and the display repeated the previous one. During an animation or a scroll, even a handful of repeated frames is visible as a hitch, because human vision is extremely good at detecting rhythm breaks in motion. A page can be "fast" by every loading metric and still jank horribly during scroll; a page can load slowly and then animate like silk. Loading performance and rendering performance are different disciplines. This guide is about the second one.

The main thread: one worker, many jobs.

Now the uncomfortable part. In each renderer process, the stages Parse, Style, Layout, and Paint all run on a single thread, the main thread, and that same thread is also where your JavaScript runs, where DOM events are dispatched, where setTimeout callbacks fire, and where garbage collection pauses land.

The main thread processes work as a queue of tasks, one at a time, to completion. There is no preemption: once a task starts, it runs until it finishes. If a click handler takes 300 ms, then for those 300 ms nothing else happens on that thread, no style recalc, no layout, no paint, no other event handlers. The rendering pipeline's front half is simply parked behind your task in the queue.

This has two headline consequences:

1. Long JavaScript tasks starve rendering. The browser typically gets the chance to produce a frame between tasks, not during them. A 300 ms task at 60 Hz means roughly 18 consecutive frame opportunities where the pipeline couldn't even start. The screen freezes, not because rendering is slow, but because rendering never got a turn.

2. Rendering work starves input. It cuts the other way too: if style + layout + paint for your enormous DOM takes 80 ms per frame, then user input events queue up behind that rendering work. The user taps; nothing happens for a beat; the tap handler finally runs. This delay, input waiting for the main thread to free up, is exactly what the INP metric (Interaction to Next Paint) measures, and Lesson 10 will decompose it stage by stage. For now, just register that responsiveness and rendering share one thread, so they compete.

A useful discipline follows directly: think of every piece of main thread work, your code and the browser's, as spending from one shared per frame budget. The question is never "is my function fast?" in isolation; it's "does the sum of everything the main thread must do this frame fit under the deadline?"
Common misconception: "The browser renders the page continuously, like a game engine redrawing every frame." It does not. The browser is lazy and event driven: if nothing changed, no pipeline stages run and no new frame is produced, the display just keeps showing the last composited result. The pipeline wakes up only when something is dirty (a style changed, the DOM mutated, the user scrolled, an animation ticked). This is why an idle page costs 0% CPU, and it's also why the shape of your changes, not the size of your page, determines your frame cost. A huge static page is cheap; a tiny page mutating layout every frame is expensive.

The escape hatch: the compositor thread.

If everything lived on the main thread, a busy main thread would freeze the entire page, scrolling included. It doesn't, because of the pipeline's most important architectural split.

At the commit step, the main thread hands a snapshot of its output, the layer structure, the display lists, the geometry, to the compositor thread, a separate thread in the renderer process. From that point on, raster and compositing proceed off the main thread. Chrome's "Inside look at modern web browser" series and the RenderingNG docs describe this division in detail; the practical upshot is:

The compositor thread can produce new frames from the data it already has, without asking the main thread for anything.

What can it do alone? Anything that amounts to rearranging already rastered content: scrolling (shift the page layer up), and animations of properties like transform and opacity that have been promoted to run on the compositor. When you scroll, the compositor handles the scroll input, offsets the layers, has tiles rastered as needed, and submits a new frame, even if the main thread is mid way through a 500 ms JavaScript task. This is why scrolling on a busy page often stays smooth while clicking on the same page feels dead: scroll is served by the compositor; the click needs the main thread.

What can't it do alone? Anything requiring new style, layout, or paint. If your scroll handler runs JavaScript that changes the DOM, or if the animation touches a property like width that changes geometry, the main thread must get involved, and now the animation is hostage to the main thread's availability again. The full rules for what lands where are Lessons 6 and 8; the two worker picture is what matters now.

One more piece of the puzzle at this altitude: the browser is multi process. In Chrome's architecture there is a browser process (UI, navigation, coordination), typically one renderer process per site (where everything in this lesson happens, main thread and compositor thread both live inside the renderer), and a GPU process that does the final assembly of frames and talks to the actual graphics hardware. You don't need the process diagram memorized yet; you need to know that "the main thread" means the renderer's main thread, and that after commit, work flows through threads and processes that your JavaScript cannot block.

Putting it together: what a frame is.

So a "frame," properly understood, is not a picture, it's a deadline met. On each VSync tick where something needs to change, the browser runs whatever pipeline stages the pending changes require, on whichever threads own those stages, and tries to have a composited result ready for the display before the next tick. When that succeeds sixty times a second, motion looks continuous. When it fails, the previous frame repeats, and the user's eye catches the skip.

Every performance technique you will learn in this guide is a way of tilting that race:
Do less work per frame (invalidate less, Lessons 3, 4, 8).
Do the work on a cheaper stage (composite instead of layout, Lessons 8, 9).
Do the work on a different thread (compositor driven animation, Lessons 6, 9).
Don't let unrelated work eat the budget (break up long tasks, Lessons 7, 10).

That's the whole game. The rest is mechanism.

The workflow (copy this).

Your job at this rung is to see frames, to stop experiencing a page as "smooth" or "laggy" and start experiencing it as a stream of met and missed deadlines. Chrome DevTools is the instrument. The workflow:
Open DevTools becomes Performance panel on any page with motion (an animation, an infinite scroll feed, a canvas game).
Record 5 seconds of interaction. Start recording, scroll and interact naturally, stop.
Find the frames track near the top of the recording. Each block is one frame. Healthy frames are short and uniform; dropped or long frames are flagged (Chrome shades/marks them distinctly, hover to see each frame's duration).
Pick one long frame and read it top down. Click it, then look at the main thread flame chart underneath for the same time range. Ask, in order:
What task was running? (Yellow blocks = scripting; purple = style/layout; green = paint/raster in the summary coloring.)
Did a single JS task overrun the budget by itself?
Or did rendering work (style/layout/paint) blow the budget after the JS finished?
Classify the miss. Every janky frame is one of three stories:
Starved: a long task (usually JS) held the main thread so the pipeline never started.
Overweight: the pipeline started but the rendering stages themselves were too expensive.
Both: moderate JS plus moderate rendering that only jointly exceed the budget.
Cross check with the frame rate. Open the Rendering panel (DevTools ⋮ menu becomes More tools becomes Rendering) and enable the Frame Rendering Stats overlay to watch frame throughput live while you interact, a real time view of deadlines being met or missed.
Say the sentence. For each bad frame, you should be able to say: "This frame missed its deadline because took ms on the main thread, which left no room for." If you can't fill in the blanks, keep reading the flame chart until you can.

You are not fixing anything yet. Rung 1 is diagnosis vocabulary: frame, budget, deadline, starved vs. overweight. The fixes come when you know the stages well enough to know which one to blame, that's the rest of the ladder.

Produce the artifact.

Build a one file jank demonstrator and produce an annotated trace from it. This proves you can both cause and read a missed deadline.

Step 1, Build. One HTML file, three parts:
A box animated with CSS transform (e.g., sliding it left right on ). This is your control: an animation the compositor can run.
A second box animated by JavaScript that changes a layout property every frame (e.g., a requestAnimationFrame loop that sets el.style.width to an oscillating value). This exercises the full main thread pipeline every frame.
A "Block main thread" button whose click handler runs a busy wait loop for about 500 ms (e.g., spin on until 500 ms elapse).

Step 2, Predict, in writing, before recording. In a comment block at the top of the file, write your predictions: What happens to each box while the button's busy wait runs? Which box survives? Why? (Commit to answers, this is the part that makes the lesson stick.)

Step 3, Record and verify. Open the Performance panel, record 6 seconds, click the button mid recording. Then check:
The frames track shows a cluster of long/dropped frames during the busy wait.
The flame chart shows your click handler as one long solid task.
The transform box likely kept moving during the block (compositor driven), while the JS driven width box froze (its rAF loop and the layout it triggers both need the main thread). If your environment behaves differently, e.g., the transform animation didn't survive, investigate rather than shrug: did the animation actually get promoted to the compositor? That investigation is a preview of Lessons 5 and 8.

Step 4, Annotate. Save a screenshot of the trace and mark on it: (a) one healthy frame and its duration, (b) the long task from your button, (c) the run of repeated/dropped frames it caused, (d) one frame's worth of the width animation showing style/layout/paint blocks. Under the screenshot, write the one sentence diagnosis from the workflow for the blocked period.

Keep, later lessons will extend it (you'll fix the width animation in Lesson 9, and measure the interaction's responsiveness in Lesson 10).

Pitfalls.
Treating "performance" as one thing. Load time metrics (how fast content appears initially) and rendering metrics (whether frames hit deadlines during use) have different causes and different fixes. Optimizing bundle size does nothing for layout thrash jank, and vice versa. Keep the two ledgers separate in your head.
Averaging away the problem. "We average 55 FPS" can describe a perfectly smooth page or an unbearable one. Ten evenly missed frames per second feels very different from a smooth stream punctuated by one 200 ms freeze on every interaction. Jank lives in the distribution's tail, look at the worst frames, not the mean.
Assuming a fast machine means you're fine. Your dev machine has more headroom than most of your users' devices, and it may also refresh at 120 Hz+ while theirs runs 60 Hz. Budgets differ per display, and the same workload that fits in your budget can miss on a mid range phone. Use DevTools CPU throttling to simulate slower hardware before declaring victory.
Blaming the animation when the culprit is elsewhere on the thread. A perfectly cheap animation janks if some unrelated setInterval task or analytics script periodically eats 100 ms of main thread. The budget is shared; profile the whole thread, not just "your" code.
Believing more FPS is always the fix. The user perceived problem is missed frames, not a low ceiling. A rock steady cadence with zero drops feels better than a higher average with visible stutters. Chase consistency first.
Reading the flame chart without the frames track. The flame chart tells you what ran; the frames track tells you what it cost the user. Long tasks that land during idle moments may be harmless; a much shorter task that lands mid animation may be the whole problem. Always join the two views.

Terms used.
DOM (Document Object Model): the tree of elements the browser builds from parsed HTML.
CSSOM (CSS Object Model): the parsed representation of all CSS rules, consulted during style resolution.
Computed style: the final resolved value of every CSS property for a given element, after cascade and inheritance.
Layout (reflow): the pipeline stage that computes the size and position of every box.
Paint: the stage that records drawing commands (a display list), not the act of coloring pixels itself.
Display list: the ordered list of drawing commands produced by paint, later executed during raster.
Compositing layer: a piece of page content given its own independently movable surface, so it can shift/fade without repainting neighbors.
Commit: the handoff of the main thread's rendering output (layers, display lists, geometry) to the compositor thread.
Raster: executing recorded drawing commands to produce actual pixels, typically in tiles.
Composite: assembling rastered layers/tiles into the final on screen frame.
Main thread: the renderer thread that runs JavaScript, DOM events, parse, style, layout, and paint, one task at a time.
Compositor thread: the renderer thread that produces frames from committed data, independently of the main thread.
VSync: the display's fixed rate refresh signal that frames must align to.
Frame budget: the time between two refresh ticks ( 16.7 ms at 60 Hz) into which all frame work must fit.
Jank: a missed frame deadline, the display repeats the previous frame because the new one wasn't ready.
INP (Interaction to Next Paint): a responsiveness metric measuring how long after an interaction the next frame showing its effect appears (detailed in Lesson 10).

Going deeper.
"Inside look at modern web browser" (Mariko Kosaka, Chrome developer documentation, 4 part series), the canonical illustrated tour of Chrome's process/thread architecture and the rendering pipeline; parts 3 and 4 cover exactly this lesson's territory (renderer internals, compositing, and input).
RenderingNG architecture documentation (Chrome team, developer.chrome.com), the Chrome rendering team's own description of the pipeline stages, threads, and processes in the current architecture; the source for the stage names used in this guide.
"Rendering performance" (Paul Lewis, web.dev), the classic practitioner framing of the pixel pipeline (JS becomes Style becomes Layout becomes Paint becomes Composite) and the frame budget mindset.
Chrome DevTools Performance panel documentation (developer.chrome.com), reference for the frames track, flame chart, and Rendering panel overlays used in this lesson's workflow.

Check yourself.
Name the pipeline stages in order from bytes to pixels, and state which of them run on the main thread.
A frame's work takes 18 ms on a 60 Hz display. Exactly what does the user see, and why is this nearly as bad as a frame that takes 30 ms?
Why can scrolling remain smooth while a 500 ms JavaScript task runs, but a button click during the same task feels dead?
Define jank in one sentence using the words "deadline" and "repeat."
Your page is completely static and the user isn't interacting. How much of the rendering pipeline runs per refresh tick, and why?

Answers
Parse (DOM + CSSOM) becomes Style becomes Layout becomes Paint becomes Layerize/Commit becomes Raster becomes Composite/Display. Parse, style, layout, and paint run on the main thread; at commit the output is handed to the compositor thread, and raster/composite proceed off the main thread (with the GPU process handling final assembly).
The frame misses its VSync tick, so the display shows the previous frame again at that tick; the new frame appears at the next one. Because frames ship at ticks, never in between, an 18 ms frame and a 30 ms frame both cost one full repeated interval. Deadlines are cliff edged.
Scrolling can be handled by the compositor thread, which already holds committed layers and can shift and re composite them without the main thread. A click handler is JavaScript, which must run on the main thread, so it queues behind the 500 ms task.
Jank is a missed frame deadline: the pipeline fails to deliver a new frame before the refresh tick, so the display repeats the previous frame and the user perceives a stutter.
Essentially none. The pipeline is event driven and incremental: with nothing dirty (no style/DOM/scroll/animation changes), no stages run and the display keeps showing the last composited frame.

TL;DR.
Rendering is a fixed pipeline: Parse becomes Style becomes Layout becomes Paint becomes Commit becomes Raster becomes Composite; each stage consumes the previous one's output.
The display refreshes on a fixed rhythm ( 16.7 ms per frame at 60 Hz); all frame work must fit between two ticks, that gap is the frame budget.
Frames ship at ticks, never in between: a slightly late frame and a very late frame both cost one repeated frame. Jank = a missed deadline, and the old frame repeating.
Parse, style, layout, paint, and all your JavaScript share one main thread, one task at a time, long JS starves rendering, heavy rendering starves input, and both spend from the same budget.
At commit, the main thread hands a snapshot to the compositor thread, which can scroll and run promoted transform/opacity animations without the main thread, the reason scroll survives busy pages.
The pipeline is lazy and incremental: nothing changed becomes nothing runs. Frame cost is the cost of your changes, not the size of your page.
Diagnose with the DevTools Performance panel: frames track for missed deadlines, flame chart for the culprit; classify every bad frame as starved (long task blocked the pipeline), overweight (rendering stages too expensive), or both.
Every optimization in this guide is one of four moves: do less work, do it at a cheaper stage, do it on another thread, or stop unrelated work from eating the budget.


Part 6. Parsing Dom Cssom Preload Scanner.

Parsing: DOM, CSSOM, and the Preload Scanner.
HTML streams in as bytes and becomes a DOM tree incrementally; plain scripts freeze that process, the preload scanner races ahead to keep the network busy, and CSS becomes a separate render blocking tree called the CSSOM.

Tier: 2/10 Parser Lesson handle:

Intuition.

Imagine a construction crew building a house from blueprints that arrive by fax, one page at a time. The foreman (the HTML parser) reads each page as it arrives and immediately directs workers: "wall here, door there." He doesn't wait for all the pages, the house grows as the fax machine hums.

But some pages contain a note: "STOP. Call the architect before continuing." That's a tag. The architect might redraw everything the foreman has built so far, or scribble new instructions onto the very next page. So the foreman has no choice: he puts down the blueprints, makes the call, waits on hold (the download), listens to the whole conversation (the execution), and only then picks the blueprints back up.

Meanwhile, a clever assistant (the preload scanner) does something the foreman can't: she flips ahead through the pages that have already arrived, ignoring everything except the shopping list, "we'll need bricks, glass, a chandelier", and phones the suppliers now, so the materials are already on the truck when the foreman finally reaches those pages.

And the paint scheme? That comes on a separate fax (the stylesheet). The foreman keeps framing walls without it, but nobody is allowed to see the house until the paint scheme arrives, because showing guests a house that repaints itself seconds later would be worse than showing them nothing.

That's parsing in one scene: incremental construction, scripts as full stops, a speculative scanner keeping the network saturated, and CSS blocking the reveal rather than the build.

What's actually happening.

Bytes to characters to tokens to nodes.

The network hands the renderer process a stream of bytes. Four conversions happen, and they happen incrementally, the browser does not wait for the full document:
Decoding. Bytes become characters using the document's encoding (from the HTTP header, a tag, or detection heuristics). This is why should appear early: everything downstream depends on it.
Tokenization. The character stream is fed through the HTML tokenizer, a state machine defined exhaustively in the WHATWG HTML Standard. It emits tokens: start tags, end tags, character data, comments, DOCTYPE. The state machine has dozens of states ("tag open state," "attribute value state," and so on), and every input character causes a deterministic transition.
Tree construction. The tree builder consumes tokens and builds actual DOM nodes, guided by "insertion modes" that know HTML's structural rules, that belongs inside, that an open is implicitly closed by a new block element, and so on.
DOM. The output is the Document Object Model: a live tree of Element, Text, and Comment nodes that JavaScript can read and mutate.

Two properties of this pipeline surprise people.

First, HTML parsing never "fails." Unlike XML, the HTML spec defines exact error recovery behavior for every malformed input. Forget a closing tag, nest tags illegally, interleave, the tokenizer and tree builder have a specified, deterministic answer for all of it. That's why every browser builds the same DOM from the same broken markup. There is no such thing as HTML that won't parse; there is only HTML that parses into a tree you didn't expect.

Second, parsing is resumable and interleaved. The parser can stop mid document (for a script), yield to other main thread work, and resume. The browser can also run style, layout, and paint on the partial DOM built so far, which is why you see the top of a long page before the bottom has even arrived over the network. The parser does not gate rendering on document completion.

Why a plain freezes the parser.

When the tree builder encounters a classic tag, no defer, no async, no, it must:
Stop building the tree.
If the script is external, download it.
Execute it to completion.
Only then resume parsing where it left off.

This is not the browser being lazy; it's forced by the language's semantics. Two facts make it unavoidable:
can inject markup at the current parse position. The next characters the tokenizer sees might come from the script, not the network. The parser literally cannot know what the rest of the document is until the script has run.
Synchronous DOM access. A script can read and mutate the DOM the moment it runs, and the spec guarantees it sees the document exactly as parsed up to that point. Continuing to build the tree underneath a running script would break that guarantee.

So a plain external script in costs you: network latency + download time + parse/compile + execute, all serialized on the critical path, with DOM construction frozen the entire time.

There's a second, sneakier blocker layered on top: script execution waits for CSSOM. A script might call getComputedStyle or read element.offsetWidth, and the answer depends on every stylesheet that appears before the script in the document. So the browser will not execute a script until the render blocking stylesheets preceding it have been downloaded and parsed. Chain the two rules together and you get the classic worst case:

Here, DOM construction below the script is blocked on app.js, and app.js is blocked on big.css. The stylesheet, which does not block parsing by itself, now transitively blocks parsing through the script.

Caption: a plain script pauses DOM construction, and must itself wait for earlier CSS, but the preload scanner keeps the network busy the whole time.

defer, async, and modules.

Because the plain script behavior is so expensive, HTML gives you attributes that change the contract:
defer: the browser downloads the script in parallel while parsing continues, and executes it only after the document is fully parsed, in document order, before DOMContentLoaded fires. The parser never stops. This is the default choice for application scripts.
async: download in parallel, then execute as soon as the download finishes, whenever that is. Execution still happens on the main thread and will pause the parser if parsing isn't done yet, and order across multiple async scripts is not guaranteed. Right for independent scripts (analytics) that don't care about the DOM or each other.: module scripts are deferred by default (parse parallel download, execute after parsing, in order). Adding async to a module makes it execute as soon as it and its imports are ready.
Inline scripts (no src): nothing to download, but they still execute synchronously and still wait on earlier render blocking CSS.

Caption: only the classic no attribute external script blocks the parser during download; defer and modules never stop parsing at all.

The preload scanner: speculation while blocked.

If the story ended there, every plain script would also serialize the network: nothing after the script would even start downloading until the parser resumed and discovered it. On a page with a blocking script at the top and ten images below, you'd pay the script's full latency before the first image request left the machine.

Browsers fixed this with the preload scanner (Chrome's docs also call the mechanism speculative parsing). It's a second, lightweight scanner that runs over the raw incoming markup ahead of the primary parser, especially while the primary parser is blocked on a script. It doesn't build a DOM and doesn't execute anything. It does one job: spot fetchable resources in the markup, and friends, and kick off speculative network requests for them immediately.

The payoff is enormous in practice: by the time the primary parser reaches those tags, the resources are already downloading or downloaded. The preload scanner is a major reason the classic advice "scripts in head destroy your page load" is less catastrophic than it was in the 2000s, the parser still blocks, but the network no longer sits idle behind it.

The critical corollary, and the source of most modern loading performance bugs, is what the scanner cannot see. The preload scanner reads markup only. It is blind to:
Resources referenced from CSS: and fonts are discovered only after the CSSOM is built and (for fonts) after style/layout determines they're actually needed.
Anything injected by JavaScript: dynamically created elements, client side rendered tags, framework hydrated content. If your LCP image is rendered by React from a JS bundle, its discovery waits for HTML becomes bundle download becomes execute becomes DOM insertion, a serial chain the scanner cannot shortcut.
in CSS: discovered only after the importing stylesheet downloads and parses, creating a hidden serial waterfall.
Content behind wrong declarations: an above the fold, or a hidden src swapped in later by a lazy loading library, opts out of early discovery.

When a critical resource is invisible to the scanner, your tool is (or an / Link header): you put the resource back into markup where the scanner can see it. That's what preload is for, manually restoring scanner visibility to late discovered critical resources, and why sprinkling preloads on resources the scanner already finds is useless or harmful (it just reshuffles bandwidth priority).
Common misconception: "CSS blocks parsing." It doesn't, the parser keeps building the DOM while stylesheets download. CSS blocks two other things: rendering (the browser won't paint until render blocking CSSOM is ready) and script execution (scripts wait for prior stylesheets, and that transitively blocks parsing when a classic script sits after a ). Keeping "parser blocking" (scripts) and "render blocking" (CSS) as separate vocabulary will save you from misdiagnosing half your waterfall problems.

CSSOM: the other tree.

CSS gets its own parser and its own object model. As stylesheets arrive, each is tokenized and parsed into style rules, selectors plus declaration blocks, and the collection of parsed sheets (UA styles, author styles, inline styles) forms the CSS Object Model. It's the structure the style system will walk in the next pipeline stage (Lesson 3) to compute each element's final style, and it's what you touch from JS via document.styleSheets and getComputedStyle.

The load bearing fact about CSSOM at this rung: stylesheets are render blocking by default. The browser refuses to paint anything governed by a pending stylesheet, because painting with incomplete style information would show unstyled content that visibly re styles when the CSS lands, the flash of unstyled content (FOUC). Browsers chose "show nothing yet" over "show something wrong." So your first paint waits on the slowest render blocking stylesheet in, even though the DOM underneath may be fully built.

You can scope this cost. A or that doesn't match the current environment is still downloaded (at low priority) but is not render blocking. That's the mechanism behind the classic pattern of splitting critical from non critical CSS, and behind the async CSS trick. The attribute exists to make the opposite statement explicitly, "do not render until this is ready."

One more CSSOM trap worth naming now because it's invisible in markup: inside a stylesheet. The importing sheet must download and parse before the browser even learns other.css exists, a serialized, scanner invisible waterfall. Prefer multiple tags, which the preload scanner sees in parallel.

Caption: DOM and CSSOM are built by separate parsers and BOTH must be ready before first render; scripts pause DOM construction and are themselves gated on the CSSOM.

What this rung hands to the next.

At the end of this stage the browser holds two trees: a (possibly partial) DOM and a CSSOM. Neither says anything yet about what any element looks like, that's Lesson 3's job (selector matching, computed style, the layout tree). What you should carry forward is the discovery model: everything downstream can only be as fast as the moment each byte was requested, and the preload scanner plus your markup decide those moments.

The workflow (copy this).

A repeatable audit for the parsing/discovery stage of any page:
Open DevTools becomes Network, disable cache, throttle to a slow profile (e.g. "Slow 4G"). Throttling stretches the waterfall so ordering problems become visible.
Reload and read the waterfall top down. The HTML document is row one. For each subsequent critical resource ask: when did its request start, and what discovered it? Hover the Initiator column, "index.html (parser)" vs a JS file vs "preload" tells you who found it.
Find the parser blocking scripts. Filter to JS; any classic script without defer/async/module is pausing DOM construction. Decide for each: can it be defer (almost always yes for app code), async (independent third party), or moved/removed?
Find the render blocking CSS. Filter to CSS; every default gates first paint. Check for chains (a CSS file initiating another CSS file in the waterfall, a red flag). Check whether any sheet could carry a non matching media attribute.
Hunt late discovered critical resources. Look for requests that start suspiciously late with a JS or CSS initiator: hero images from CSS, fonts, JS injected bundles. Each one is invisible to the preload scanner.
Fix discovery, in order of preference: put the resource in markup (an beats a background image for LCP content) becomes in becomes Early Hints/Link header. Re run and confirm the request's start time moved left.
Verify with a Performance panel trace that DOM construction (long "Parse HTML" blocks interrupted by "Evaluate Script") got shorter or better parallelized, not just reshuffled.

Produce the artifact.

Build a two version discovery gap demo and a waterfall comparison proving you can see the preload scanner's blind spots.
Create slow.html: in, a classic after a; make app.js a file that busy waits 300 ms then writes to the console; in style.css, set a full viewport on a div (use any large local image); below the script, put a paragraph of visible text.
Create fast.html: same content, but the script gets defer, the hero becomes a real (or keeps the background image plus, try both variants).
Serve them locally (any static server), open DevTools becomes Network with "Slow 4G" throttling and cache disabled, and load each.
Capture both waterfalls. Annotate the screenshots (or a written table): for hero.jpg and app.js in each version, record request start time and initiator.
Write a five line explanation of why each request moved, in pipeline terms: which rule (parser blocking script, CSSOM gated execution, scanner blindness to CSS URLs) produced each gap in slow.html, and which mechanism (defer, markup visibility, preload) closed it in fast.html.

You've earned the rung when your annotation correctly attributes every timing shift to a named mechanism, not "it got faster" but "the scanner could now see it in markup, so the request started during the script's download instead of after CSSOM construction."

Pitfalls.
Treating "blocking" as one thing. Scripts are parser blocking; CSS is render blocking; CSS is also script execution blocking. Fixes differ per category, defer does nothing for a render blocking stylesheet, and inlining critical CSS does nothing for a parser blocking script.
Hiding the LCP image from the scanner. Putting your largest visual in a CSS, behind a JS lazy loader, or inside client rendered markup delays its discovery by one or more full round trip chains. If it's the hero, put it in an in the server sent HTML.
on above the fold images. Lazy loading exists to defer discovery; applying it to the first viewport image deliberately defeats the scanner on the one image that matters most.
Preloading everything. is a scalpel for scanner invisible critical resources. Blanket preloading resources the scanner already finds just competes for bandwidth against genuinely critical bytes and can hurt.
chains in CSS. Each level of is a serialized, scanner invisible network hop. Use parallel tags or bundle.
Assuming async is strictly better than defer. async scripts execute the instant they arrive, possibly mid parse (pausing the parser then) and in arrival order, not document order. For anything with dependencies or DOM expectations, defer is the safe default.
Forgetting inline scripts wait for CSS too. A tiny inline after a big stylesheet still can't run until the stylesheet is down and parsed, people burn hours "optimizing" the script when the stylesheet is the gate.
Using document.write at all in new code. It's the reason classic scripts must block, it can blow away the document if called after load, and it defeats speculative work.

Terms used.
Tokenizer, spec defined state machine converting the HTML character stream into tokens (tags, text, comments).
Tree builder, consumes tokens and constructs DOM nodes according to HTML's insertion rules, including error recovery.
DOM (Document Object Model), the live tree of nodes representing the parsed document, mutable from JavaScript.
CSSOM (CSS Object Model), the parsed object model of all stylesheets; input (with the DOM) to style computation.
Parser blocking, pauses DOM construction; the behavior of classic scripts.
Render blocking, allows parsing but gates first paint; the default behavior of stylesheets.
Preload scanner / speculative parsing, lightweight lookahead scanner that discovers fetchable URLs in raw markup and starts speculative downloads while the primary parser is busy or blocked.
defer / async, script attributes: parallel download with execution after parsing in order (defer) vs execution on arrival in arrival order (async).
FOUC (flash of unstyled content), visible re style when content paints before its CSS applies; the failure mode render blocking CSS exists to prevent., legacy API that injects markup at the current parse position; the core reason classic scripts must block the parser., a markup hint that makes a scanner invisible resource visible for early fetch.

Going deeper.
"Inside look at modern web browser," part 3 ("Inner workings of a Renderer Process"), Mariko Kosaka, Chrome Developers blog. The canonical narrative of parsing inside the renderer process, including why scripts block and how the browser looks ahead.
"Don't fight the browser preload scanner", Jeremy Wagner, web.dev. The definitive practical treatment of what the scanner sees, what defeats it, and how to measure the damage.
WHATWG HTML Standard, § "Parsing HTML documents", the actual tokenizer states and tree construction insertion modes, including full error recovery rules. Skim it once to internalize that all of this is specified, not heuristic.
web.dev, "Critical rendering path" learning module (Ilya Grigorik's original CRP material, since updated), DOM + CSSOM construction and render blocking behavior, with the render tree framing this guide refines in Lessons 3 4.
MDN: element (defer, async, module scripts), and "Populating the page: how browsers work", precise reference semantics for every attribute combination discussed here.

Check yourself.
A classic sits after a in. Walk through exactly what is blocked on what, and why the stylesheet ends up delaying DOM construction even though CSS "doesn't block parsing."
Name three kinds of resources the preload scanner cannot discover, and for each, the mechanism you'd use to restore early fetching.
What two language level capabilities of classic scripts force the parser to stop for them?
Why do browsers block rendering on pending stylesheets instead of painting with whatever styles have arrived? What attribute lets a stylesheet opt out of render blocking, and under what condition?
Contrast defer and async on three axes: parser impact, execution timing, and execution order.

Answers
The parser pauses at the script (classic scripts are parser blocking). Before the script can execute, the browser must finish downloading and parsing the stylesheet, because the script might read computed styles that depend on it (script execution is CSSOM gated for preceding sheets). So: parsing waits on the script, the script waits on the CSS, the stylesheet transitively blocks DOM construction through the script.
(a) Resources referenced from CSS, URLs, fonts, restore with or, for LCP images, move them into an in markup. (b) JS injected resources, dynamically created scripts, client rendered images, restore with preload/Early Hints or server render the markup. (c) ed stylesheets, replace with parallel tags or bundling. (Also acceptable: lazily loaded above fold images, remove.)
can insert markup at the current parse position, so the parser can't know the rest of the input until the script runs; and scripts get synchronous DOM access with a guarantee of seeing the document exactly as parsed so far, which continued tree building would violate.
Painting with partial CSS would show unstyled content that visibly re styles when the CSS lands (FOUC); browsers chose delayed but correct over fast but wrong. The media attribute: a stylesheet whose media query doesn't match the current environment is still fetched (low priority) but is not render blocking.
defer: never pauses the parser; executes after parsing completes, before DOMContentLoaded; preserves document order. async: doesn't pause the parser during download, but executes the moment the download finishes, pausing parsing if it's still in progress; execution order is network arrival order, not document order.

TL;DR.
HTML parses incrementally, bytes becomes characters becomes tokens becomes DOM, and the page can render from a partial DOM; parsing never errors, because recovery is fully specified.
Classic tags are parser blocking: download + execute serially, DOM frozen, because document.write and synchronous DOM access make anything else unsound.
Script execution additionally waits for the CSSOM of preceding stylesheets, so CSS can transitively block parsing through a script.
defer = parallel download, execute after parse, in order (default choice); async = execute on arrival, order unguaranteed; modules are deferred by default.
The preload scanner reads raw markup ahead of the blocked parser and speculatively fetches src/href resources, keeping the network busy.
The scanner is blind to CSS referenced URLs, JS injected resources, and, those become late discovery waterfalls; fix with markup visibility or.
CSS is render blocking, not parser blocking: DOM keeps building, but first paint waits for render blocking CSSOM to avoid FOUC.
Non matching media attributes make stylesheets non render blocking; chains are serialized and invisible, avoid.
Output of this stage: two trees, DOM + CSSOM, handed to style recalc (next rung); discovery timing set here bounds everything downstream.


Part 7. Style Recalc And The Layout Tree.

Style Recalc and the Layout Tree.
Selector matching turns the DOM + CSSOM into one computed style per element, the layout tree quietly diverges from the DOM, and invalidation sets are how the browser avoids redoing all of it every time you touch a class.

Tier: 3/10 Stylist Lesson handle:

Intuition.

Imagine a costume department for a play with ten thousand actors. The script (your DOM) says who exists and where they stand in the family tree. The wardrobe manual (your CSSOM) is a stack of rules like "everyone in Act 2 wears blue" and "the third child of any innkeeper gets a hat."

Style recalc is the fitting session: for every actor, the department figures out exactly one final outfit, every property resolved, no "maybes," no conflicting instructions left. That final outfit is the computed style.

Two things make this department fast rather than hopeless:
They don't read the whole manual for every actor. The rules are pre sorted into bins, "rules that mention a hat," "rules that mention innkeepers", so each actor only tries on rules that could plausibly apply.
When the script changes, they don't refit everyone. If one actor changes their name tag from guest to vip, the department has already worked out, ahead of time, which other actors could possibly be affected by that specific change, and only those get called back for a fitting.

And here's the twist most people miss: the cast list that goes to the stage crew (layout) is not the cast list in the script. Actors marked "does not appear"  are cut entirely. Some costumes conjure extra actors that were never in the script (, list bullets, anonymous wrapper boxes). The stage crew works from this second, diverged list, the layout tree, not the DOM.

What's actually happening.

The inputs: DOM and CSSOM meet.

From Lesson 2 you have two trees: the DOM (document structure) and the CSSOM (every stylesheet parsed into rules). Neither alone says what anything looks like. Style recalc, the Style step in the pipeline, is the join operation: for each element, find every rule whose selector matches it, resolve the conflicts, fill in the gaps, and emit a ComputedStyle object: a complete value for every CSS property, whether your stylesheets mentioned it or not.

That "every property" part is worth pausing on. The computed style for a plain with no CSS at all still contains a resolved value for color, transform, contain, all of it, from initial values, inheritance, and the UA stylesheet. Style recalc's job is to remove all ambiguity so that later stages (layout, paint) never have to consult a stylesheet again.

Selector matching, right to left.

Given a selector like:

it's tempting to picture the browser walking left to right: find, then descend to nav, and so on. Engines do the opposite. Matching starts from the rightmost (key) selector, a.active, against the element being styled, then walks up the element's ancestors checking li, nav, in turn.

Why right to left? Because the question being asked is per element: "which rules apply to this element?" Most rules fail immediately at the key selector, this element is a, not an a.active, so the rule is discarded in one comparison without ever touching ancestors. Left to right matching would instead answer "which elements does this rule select?", which would mean traversing subtrees per rule.

On top of that, engines index rules into hash bucket maps keyed by the rightmost selector: rules keyed by ID, by class, by tag name, by attribute, and a leftover bucket. When styling an element, the engine only pulls the buckets relevant to that element's own id/classes/tag, so an element with class btn never even looks at the thousands of rules whose key selector is some other class. This bucketing is why raw stylesheet size matters less than people fear, and why the shape of your rightmost selector matters more than the left side.

Cascade, inheritance, computed value.

The matched rules for an element then go through the cascade, in this order of decreasing precedence (for normal, non declarations):
Origin and importance, transition/animation values, then in UA styles beat in user styles beat in author styles; for normal declarations the order flips (author beats user beats UA). Cascade layers  slot in within the author origin.
Specificity, the (id, class/attribute/pseudo class, type/pseudo element) triple.
Source order, later wins.

Properties no rule set are filled by inheritance (inherited properties like color and copy the parent's computed value) or the property's initial value. Finally, relative values are resolved as far as they can be without layout: em becomes a pixel length using the parent's computed font size, keywords like bold become. Values that genuinely depend on geometry, percentages of a containing block whose size isn't known yet, stay as is; they become used values during layout, not here. That boundary is exactly the boundary between the Style and Layout pipeline stages.

Engines also dedupe aggressively: siblings that match the same rules and inherit the same parent style share a computed style object rather than storing two identical copies. A thousand identical list items is closer to one style computation plus 999 cheap shares. (This is one reason uniform lists are cheap and "every row slightly different via inline styles" is not.)

The layout tree: the DOM's estranged sibling.

Once computed styles exist, the engine builds (or patches) the layout tree (historically "render tree"; in Blink the nodes are LayoutObjects). It is generated from the DOM plus computed styles, but it is not the DOM:

So the mapping is not one to one in either direction: DOM nodes with no box, boxes with no DOM node, and single elements producing several boxes.

RenderingNG (Chrome's current architecture, shipped via LayoutNG) sharpens this further: layout consumes the layout tree and produces an immutable fragment tree as output, but that's Lesson 4's territory. For this rung, the key fact is that the layout tree is the real input to layout, and reasoning about "what will reflow" in terms of raw DOM nodes will mislead you exactly at the rows in the table above.

The layout tree drops subtrees and non visual nodes, and adds pseudo element and anonymous boxes the DOM never contained.

Invalidation: the reason your page doesn't melt.

Naively, any mutation, a class toggled, an element inserted, starting, could change which selectors match anything, so the safe answer is "recompute style for the whole document." Browsers used to be closer to that than you'd like. Modern engines avoid it with style invalidation, and Blink's mechanism is worth knowing by name: invalidation sets.

The idea: when stylesheets are parsed, the engine analyzes each selector and precomputes, per class/id/attribute/pseudo class, a compact answer to the question "if this feature changes on some element, whose style could that possibly affect?" For, the invalidation set for class sidebar records "descendants that are a elements (and nav elements on the path) may be affected." Then at runtime, mutations happen in two phases:
Marking (invalidation): when you toggle on an element, the engine looks up the invalidation sets for sidebar and marks the matching descendants (and, for sibling combinators, relevant siblings) as needing recalc. It does not compute any styles yet, mutations are batched.
Recalc: at the next style update (typically once per frame, before layout, or earlier if you force it; see Lesson 8), the engine walks only the dirty subtrees and recomputes styles there, diffing old vs. new computed style to decide what downstream work (layout? paint? nothing?) each change actually requires.

Two structural consequences:
Scope is determined by your selectors, not your intentions. Toggle a class on and if any selector's invalidation set for that class says "all descendants" (e.g., or heavy use of / with broad right hand sides), you've bought a whole document recalc for a one element change.
Descendant invalidation is coarse by design. Invalidation sets over approximate: they may mark elements whose style turns out unchanged (recalc then confirms no change), but they must never under approximate. Cheap, slightly pessimistic marking beats exact but expensive analysis.

There's a sibling problem too: selectors like, and mean inserting or removing one element can invalidate siblings after it, not just descendants. This is why prepending rows into a long striped table costs more style work than appending.

A mutation only marks elements via precomputed invalidation sets; the actual recalc runs later, scoped to dirty subtrees, and its style diff decides whether layout or paint follows.
Common misconception: "Changing a class recomputes style immediately, and only for that one element." Both halves are wrong. Nothing is recomputed at mutation time, the element is only marked, and recalc runs batched at the next style update (or synchronously if your JS forces it by reading a layout dependent property). And the blast radius isn't "that one element", it's whatever the invalidation sets for that class name say, which is a function of every selector in your stylesheets that mentions the class. One toggle can dirty three elements or thirty thousand.

Where you see this in a trace.

In a Chrome DevTools Performance recording, this stage appears as purple Recalculate Style blocks. Each one reports "Elements affected", that number is the invalidation scope made visible. A well scoped toggle shows tens of elements; a stylesheet whose selectors force document wide invalidation shows a count near your total element count. Enabling the "Selector stats" (CSS selector statistics) option additionally attributes recalc time to individual selectors, slow ones are usually those whose key selector is broad (, bare tag) with expensive left hand context, or heavy usage, which by nature inverts the matching direction and forces the engine to consider ancestors when descendants change.

The workflow (copy this).

When a Performance trace shows fat Recalculate Style blocks, work this sequence:
Read "Elements affected" first. In the trace, click the Recalculate Style block and check the affected element count against how many elements you believe your change touches. A 100 no mismatch means an invalidation problem, not a "CSS is slow" problem.
Find the triggering mutation. The trace links style recalcs to their initiators (the script that mutated class/attribute/DOM). Identify exactly which class/attribute change fired it.
Audit every selector mentioning that feature. Grep your CSS for the class/attribute name. For each selector, ask: if this feature changes on element X, what does this selector force the engine to reconsider? X.foo becomes just X. becomes X's descendants. becomes X's later siblings. becomes potentially everything.
Narrow the key selector or move the class down. Two standard fixes: (a) rewrite so the toggled class sits on (or near) the elements that actually change, instead of a distant ancestor; (b) make the rightmost compound specific (a class) rather than or a bare tag under a toggled ancestor.
Re record and compare. Same interaction, new trace: affected element count and recalc duration should both drop. If duration is high while affected count is low, switch to Selector Stats, you have a per match cost problem (complex, deep chains) rather than a scope problem.
Check the layout tree edge cases before concluding. If "hidden" content is still costing you: confirm whether it's (out of the layout tree, layout free) or / opacity 0 / off screen (still fully in the layout tree, still laid out). This single check resolves a surprising fraction of "why is my closed drawer expensive" mysteries.

Produce the artifact.

Build an invalidation scope demo and capture the before/after trace. One HTML file, two buttons, same visual result, wildly different recalc cost:
Create a page with 5,000 nodes (a script that appends 5,000 is fine).
Stylesheet A (the trap): plus a button that toggles compact on.
Stylesheet B (the fix): plus a button that toggles on one row.
Record a Performance trace for each button press. For each, screenshot the Recalculate Style block and note (a) duration, (b) "Elements affected."
Then extend the demo: give one row and another, toggle the body class again, and check which of the two still shows up in style/layout cost.
Deliverable: the HTML file plus a short markdown note pairing each trace screenshot with one sentence explaining the affected element count in terms of invalidation sets. If you can predict the counts before recording, and be roughly right, the rung is yours.

Pitfalls.
Blaming stylesheet size instead of selector shape. Because of rule bucketing by key selector, 10,000 well bucketed rules can be cheaper per element than 200 rules whose rightmost compound is or a bare div. Measure with Selector Stats before deleting CSS "for performance."
Toggling state classes on html/body for theming without checking blast radius. body.dark themes are fine if the selectors under them are tight; combined with broad descendant selectors they turn every theme flip into a full document recalc. (Custom properties help: flipping a variable's value invalidates elements that use it, and often much less than structural selector churn, but a variable consumed by thousands of elements still recalcs thousands of elements.)
Confusing with. The first removes the subtree from the layout tree (no layout cost while hidden, but a full subtree style/layout/paint build when shown). The second keeps the boxes in the layout tree, fully laid out, just not painted. Each is the right tool for a different job; swapping them "because they look the same" moves cost around invisibly.
Forgetting sibling invalidation., and (newly) mean structural mutations invalidate elements you never touched. Inserting at the top of a striped list restyles the whole list; that's correct behavior, not a browser bug.
Reasoning about layout from the DOM. Pseudo elements, anonymous boxes, and markers all mean the tree that layout walks isn't the tree your JS walks. When DevTools' Layout panel or a reflow cost doesn't match your DOM mental model, the divergence rows in the table above are the first suspects.
Treating recalc as instantaneous because mutations are batched. Batching helps only if you let the batch happen. A layout dependent read (offsetHeight, in many cases) after a mutation forces style (and possibly layout) synchronously, the forced sync layout trap formally covered in Lessons 8 9.

Terms used.
Computed style, the fully resolved value of every CSS property for one element, produced by style recalc; geometry dependent resolution is deferred to used values at layout.
Cascade, the algorithm ordering competing declarations by origin/importance, specificity, and source order.
Specificity, the (id, class/attr/pseudo class, type) weight triple used within one cascade origin.
Key selector, the rightmost compound of a selector; the entry point for right to left matching and rule bucketing.
Rule bucketing, indexing rules by their key selector (id/class/tag/attribute maps) so each element only tests plausibly matching rules.
Layout tree, the tree of layout objects (boxes) built from DOM + computed styles; input to layout. Excludes, includes pseudo element and anonymous boxes.
Anonymous box, a layout tree box with no DOM element behind it, generated to satisfy box model rules (e.g. wrapping bare text next to block children).
Invalidation set, Blink's precomputed per feature (class/id/attribute/pseudo class) description of which elements could be affected if that feature changes; used to mark minimal dirty subtrees.
Style recalc (Recalculate Style), the batched pass that recomputes computed styles for dirty subtrees and diffs them to schedule downstream layout/paint., the element generates no box of its own; its children participate in layout as if promoted to its parent.

Going deeper.
"Inside look at modern web browser," part 3 (Mariko Kosaka, Chrome developer blog), the canonical narrative walk from DOM+CSSOM through style to layout trees, with the pipeline framing this guide follows.
Chrome RenderingNG architecture docs (developer.chrome.com, Chris Harrelson et al.), "RenderingNG architecture" and "Key data structures" describe computed styles, the layout tree, and the immutable fragment tree as they exist in current Chrome.
Blink documentation in the Chromium source tree, ("Style Invalidation in Blink") is the primary source on invalidation sets; the sibling doc on style recalc covers the marking/recalc split.
web.dev, "Reduce the scope and complexity of style calculations" (Paul Lewis), the applied companion: measuring Recalculate Style, affected element counts, and selector cost in DevTools.
CSS Cascading and Inheritance spec (CSS Cascade, W3C), the normative definition of cascade origins, layers, specificity, and the specified becomes computed becomes used value chain.

Check yourself.
Why do engines match selectors right to left, and what data structure makes most rules free to reject?
Name four ways the layout tree differs structurally from the DOM.
You toggle one class on and DevTools reports 18,000 elements affected in Recalculate Style. Explain the mechanism that decided that number, and the two standard fixes.
What's the difference between the marking phase and the recalc phase of style invalidation, and when does each run?
vs: which one still pays layout cost while hidden, and which one pays a large one time cost when revealed? Why?

Answers
Matching is per element ("which rules apply to me?"), and most rules fail at the rightmost (key) selector in one comparison, before any ancestor walking. Rule bucketing, hash maps of rules keyed by the key selector's id/class/tag/attribute, means the element never even tests rules whose key selector it can't match.
Any four of: subtrees are absent; non visual elements (head, script) have no boxes; // create boxes with no DOM node; anonymous boxes wrap bare text mixed with blocks; removes an element's own box and promotes its children; one element can produce multiple layout objects.
Invalidation sets: at stylesheet parse time the engine precomputed, for that class name, which descendants/siblings could be affected by selectors mentioning it, evidently selectors like cover most of the document. Fixes: move the toggled class onto (or near) the elements that actually change, and/or tighten the key selectors under the toggled ancestor so the invalidation set describes fewer elements.
Marking runs at mutation time: look up invalidation sets for the changed feature and flag possibly affected elements dirty, no styles computed. Recalc runs batched at the next style update before layout (or synchronously if JS forces a layout dependent read): recompute styles for dirty subtrees only and diff to schedule layout/paint.
stays in the layout tree, so it's laid out on every relevant reflow while hidden but is cheap to reveal. is absent from the layout tree, zero layout cost while hidden, but revealing it must build styles, layout objects, and paint for the whole subtree at once.

TL;DR.
Style recalc joins DOM + CSSOM into one computed style per element: every property resolved via cascade (origin becomes specificity becomes source order), inheritance, and initial values.
Matching runs right to left from the key selector, over bucketed rules, so most rules cost one failed comparison; your rightmost compound matters more than stylesheet size.
Geometry dependent values (percentages needing a containing block) are not resolved here, that's the Style/Layout boundary.
The layout tree ≠ DOM: gone, present, pseudo elements and anonymous boxes added, boxes removed.
Mutations don't recompute anything, they mark dirty elements via precomputed invalidation sets; recalc runs batched per frame over dirty subtrees, and the style diff decides whether layout/paint follows.
Blast radius of a class toggle = union of what every selector mentioning that class implies; shaped selectors turn one toggle into a document wide recalc.
Sibling combinators and mean inserting one node can restyle siblings you never touched.
Debug loop: Recalculate Style block becomes "Elements affected" becomes grep selectors for the toggled feature becomes tighten key selector or relocate the class becomes re trace; use Selector Stats when duration is high but scope is small.


Part 8. Layout And Reflow.

Layout and Reflow.
Layout turns styled boxes into geometry, a size and position for every box, and because geometry is relational, one change can cascade through ancestors, siblings, and descendants before RenderingNG freezes the result into an immutable fragment tree.

Tier: 4/10 Surveyor Lesson handle:

Intuition.

Picture a land surveyor plotting a new neighborhood. The stylist (previous rung) already decided what each house should look like, two stories, brick, wide porch, but nobody has yet decided where each house sits or how much land it occupies. That's the surveyor's job: walk the whole territory and stake out exact coordinates and dimensions for every parcel.

Now notice the crucial property of this job: parcels constrain each other. If the house on lot 3 turns out to need a wider footprint, lot 4 shifts over, lot 5 shifts after it, and if the whole row no longer fits, the street itself gets longer, which moves every cross street below it. The surveyor can't just re stake one lot in isolation; a local change to size ripples outward through everything positioned relative to it.

That ripple is reflow. And the reason layout is the most expensive stage to re run isn't that measuring one box is slow, it's that boxes are defined in terms of each other. A child's width often comes from its parent; a parent's height often comes from its children. Geometry is a system of simultaneous constraints, and the browser has to solve it every time the constraints change.

One more piece of the analogy for RenderingNG: when the modern surveyor finishes, they don't hand out a pile of scribbled field notes that anyone might edit later. They file a sealed, read only survey document, the fragment tree. Anyone downstream (paint, the compositor) reads from that sealed document. Next time something changes, the surveyor produces a new sealed document, reusing every page that didn't change. That immutability is what makes the rest of the pipeline safe and parallelizable.

What's actually happening.

The inputs and the output.

Layout takes two inputs, both produced by earlier rungs:
The layout tree, the tree of boxes that actually generate visual output (recall from rung 3: elements aren't in it; pseudo elements like are; a single element can generate multiple boxes).
The computed styles attached to those boxes, and so on.

Its output is geometry: for every box, an exact size and position. In Chromium's RenderingNG architecture this output takes a specific form, the immutable fragment tree, which we'll get to. But first, the algorithm.

Layout is a constraint solving tree walk.

Conceptually, layout is a recursive walk over the layout tree. For each box, the engine runs the layout algorithm for that box's formatting context, block layout, inline layout, flex, grid, table, and each algorithm follows the same general shape:
Constraints flow down. A parent hands each child a set of constraints, most importantly the available inline size (usually width, in horizontal writing modes). This is why is resolvable: the parent's content width is known before the child lays out. In LayoutNG (Chromium's layout engine within RenderingNG), this is literally a "constraint space" object passed into each child's layout.
Sizes flow back up. The child lays out its own content under those constraints and reports back its resulting size. A parent with can't know its height until every in flow child has reported theirs. This is why block heights resolve bottom up while widths mostly resolve top down.
Position is assigned by the parent. Once the parent knows how big each child came out, it places them, stacking blocks vertically, flowing inline content into line boxes, distributing flex items along the main axis.

That two way flow, constraints down, sizes up, is the engine of the cascade. Change one number and you potentially invalidate both directions:
Change a child's height becomes the parent's auto height changes becomes the grandparent's changes becomes every later sibling at every level shifts down. The change propagates up and across.
Change a parent's width becomes every percentage width inside it, every line wrapping decision, every flex basis resolution inside it must be redone. The change propagates down.

Text makes this dramatically worse than people expect. Changing a container's width doesn't just scale things, it changes where lines wrap, which changes how many line boxes exist, which changes the height of every text bearing block, which propagates upward again. This is why resizing a window or animating width on a text heavy container is among the most expensive things you can ask a browser to do repeatedly.

Some layout systems require multiple passes by design. Flexbox and grid frequently need a measurement pass (ask children for their intrinsic or hypothetical sizes) before the final pass (distribute space, then lay children out at their resolved sizes). / sizing, interactions, and percentage heights inside flex items are all places where the engine must lay out some subtree more than once to converge on an answer. Nested deeply, these measurement passes can multiply.

Caption: constraints flow down, sizes flow back up, and the parent positions children, which is exactly why one child growing moves its siblings and resizes its ancestors.

Containing blocks: the wiring diagram of the cascade.

The formal machinery that decides whose geometry depends on whose is the containing block. Every box has one, and its percentage sizes and positioning offsets resolve against it:
For a normal in flow box, the containing block is (roughly) the content box of its nearest block container ancestor.
For, it's the padding box of the nearest positioned ancestor (or an ancestor with certain properties, transform, filter, and some values also capture absolutely positioned descendants).
For, it's normally the viewport, unless an ancestor has a transform (or similar), which quietly re parents the fixed element's containing block to that ancestor. This surprises almost everyone the first time.

The containing block graph is the dependency graph of layout. When a box's geometry changes, the engine must revisit anything whose containing block chain runs through it. Conversely, and this is the useful direction, an absolute or fixed box is out of flow: it doesn't contribute to its parent's auto height and doesn't push siblings around. Taking a frequently changing element out of flow is one of the classic ways to cut it out of the cascade, because its geometry changes stop propagating to in flow neighbors.

Reflow, dirty bits, and why the browser is lazier than you think.

"Reflow" is just the traditional name (from Gecko; WebKit/Chromium people tend to say "layout") for re running layout after something invalidated it. The engine does not re lay out the world on every DOM twiddle. Instead:
When style or content changes in a way that can affect geometry, the affected boxes are marked dirty (and ancestors get marked as containing dirty children).
Nothing happens yet. The engine batches.
At the next rendering opportunity in the frame lifecycle (rung 7's territory), the engine walks down from the root, skips clean subtrees, and re lays out dirty ones.

Two consequences matter enormously:
Layout is asynchronous by default. You can mutate the DOM fifty times in one event handler and pay for layout once.
You can defeat the batching from JavaScript. Reading a layout dependent property, offsetHeight, getBoundingClientRect, scrollTop, and friends, while layout is dirty forces the engine to run layout right now, synchronously, so it can hand you a correct answer. That's forced synchronous layout, and interleaving writes and reads turns it into layout thrashing. Rung 9 is devoted to hunting this; rung 4's job is for you to understand precisely why the read is expensive: the engine owes you a fresh solution to the constraint system before it can return a number.

The scope of a reflow varies. Engines work to keep it contained, that's the point of the dirty bit machinery, but how far it spreads depends on the dependency structure you built. A dirty box inside a subtree whose external geometry can't change (a fixed size, out of flow container, or one with /, or ) can be re laid out without touching the rest of the document. A dirty box whose size feeds an auto height chain to the root cannot. You control which of those worlds you live in by how you structure containment and sizing, which is exactly the escape hatch toolkit rung 9 builds on this foundation.
Common misconception: "Reflow always re lays out the entire page." No, engines dirty mark and re lay out scoped subtrees, and RenderingNG aggressively caches and reuses fragments that provably couldn't have changed. The honest statement is: reflow re lays out as much as your dependency structure forces it to. An unconstrained auto height chain to the root forces a lot; a size contained subtree forces very little. The cost is a property of your CSS architecture, not a fixed tax.

RenderingNG and the immutable fragment tree.

Chromium's RenderingNG rebuild (the LayoutNG project, for this stage) changed what layout produces, and the change is worth understanding because it explains several modern behaviors.

Legacy layout worked by mutating the layout tree in place: each layout object carried its own x/y/size fields, and layout overwrote them. That design had chronic problems, intermediate states could leak out mid layout, caching was fragile because anything might have been scribbled on, and one element having two geometries at once (needed for fragmentation, like multi column or printing, where a single box is split across columns or pages) had to be bolted on awkwardly.

LayoutNG inverts this. Layout is (as much as possible) a pure function:
The constraint space is the parent's input: available size, and other context the child needs.
The fragment is the output: an immutable object holding the resulting size, the positioned child fragments, and everything paint needs to know about this piece of the box.

The fragments form the immutable fragment tree, the sealed survey document from the intuition section. Immutability buys concrete things:
Caching that actually works. Because a fragment can never be mutated after creation, "same node + equivalent constraint space" means the engine can reuse the entire old fragment subtree without descending into it. A reflow near the top of the document can splice in untouched fragment subtrees wholesale for the parts whose constraints didn't change.
Fragmentation as a first class concept. One layout box can produce multiple fragments, one per column, one per printed page. The name "fragment" isn't decoration; it's the design. Legacy layout struggled with this for years; NG made it the native output shape.
A safe handoff to the rest of the pipeline. Paint reads the fragment tree; the commit to the compositor thread (rung 6) snapshots derived data. Nobody downstream can be surprised by a mutation, because mutation is impossible. This is a load bearing piece of how RenderingNG isolates pipeline stages from each other.
Fewer bugs from partial state. Under invalidation bugs of the form "someone updated the height but forgot to update a cached value derived from it" structurally can't happen when the output is rebuilt or reused, never patched.

There's also a correctness point hiding here: the fragment tree is the browser's geometric ground truth for that frame. APIs like getBoundingClientRect are answering from (an up to date version of) this world, which is precisely why calling them with dirty layout forces the engine to go produce a fresh fragment tree for the affected subtrees first.

Caption: LayoutNG treats layout as a pure function producing immutable fragments, so a reflow rebuilds only the dirty branches and splices cached fragment subtrees back in untouched.

What actually invalidates layout.

Worth being precise, because rung 8 will build a full classification on top of this. Layout gets dirtied by:
Geometry affecting style changes: width, height, padding, margin, display, position, (on positioned elements), gap, and so on.
Content changes: inserting/removing DOM nodes, text changes (text is layout, line breaking is layout work), images arriving from the network with a different size than the space reserved for them (a canonical CLS source, foreshadowing rung 10).
Environment changes: viewport resize, font loading (a fallback font swapping to the web font re measures every affected text run), scrollbars appearing or disappearing (they change the available inline size, a notorious source of full page reflow).

And, importantly, what doesn't: transform and opacity changes don't touch layout at all. A moves pixels without moving boxes, getBoundingClientRect reflects transforms, but the element's layout position, its effect on siblings, and its parent's size are all computed as if the transform weren't there. That asymmetry, visual movement without geometric consequence, is the entire basis of the "animate transforms, not layout properties" doctrine, and now you know the mechanical reason for it.

The workflow (copy this).

When you suspect layout cost is your problem, a slow interaction, a janky resize, a long purple block in a trace, walk this procedure:
Confirm it's actually layout. Open Chrome DevTools becomes Performance panel becomes record the interaction. Look for purple Layout blocks in the main thread flame chart. Click one: the summary shows how many nodes needed layout and what the invalidation root was. No meaningful purple? Your problem is another stage, stop here and don't "optimize" layout on vibes.
Check for the forced sync warning. If the Layout block appears inside your JavaScript call stack (rather than after scripting, in the rendering section of the frame) and DevTools flags it as a forced reflow, some JS read geometry while layout was dirty. Note the stack, that read is your first suspect.
Identify the invalidation source. What changed? A class toggle, a style write, a DOM insertion, a font arriving? The Performance panel's layout events show the invalidated subtree; work backward to the mutation.
Trace the cascade on paper. For the changed box, answer: (a) Is it in flow? (b) Who is its containing block? (c) Does any ancestor have auto sizing that depends on it? (d) Does the change alter available inline size for descendants (re wrapping text)? This tells you the theoretical blast radius, then compare against the measured node count from step 1.
Shrink the blast radius structurally. In rough order of preference:
Can this change be expressed as transform instead of a geometry property? (No layout at all.)
Can the changing element be out of flow (absolute/fixed) so siblings stop caring?
Can its container get a fixed size (or, or ) so the cascade stops at its boundary?
Can you reserve space up front (explicit dimensions, on media) so late arriving content doesn't reflow neighbors?
Fix any read/write interleaving you found in step 2: batch reads before writes within a task, or move reads to a point where layout is clean. (Rung 9 gives the full playbook; at this rung, just stop interleaving.)
Re record and compare. Same interaction, same trace type. You want: fewer/smaller Layout blocks, smaller invalidated node counts, no forced reflow warnings. Keep the before/after numbers.

Produce the artifact.

Build, a single self contained page that makes the layout cascade visible and measurable, plus a short findings note. This is the rung 4 proof: you can predict a blast radius before measuring it, then confirm it in a trace.
Construct a worst case column. One page, two side by side panels (flex row), each containing the same content: 30 stacked cards, every card with a paragraph of real text, all inside containers with auto heights chaining to the root.
Panel A: naive. A button that, on click, sets style.height of the first card to a new value 20 times in a loop, and after each write reads document.body.offsetHeight. (Deliberate write read interleaving.)
Panel B: structurally isolated. Identical content, but the first card sits in a wrapper with a fixed height and (or make the mutating card inside a fixed size positioning context, your choice, justify it). Same button logic.
Predict before you measure. In an HTML comment at the top of the file, write your prediction: which panel forces sync layouts, roughly how the invalidated node counts should differ, and why, in containing block terms.
Measure. Record a Performance trace of each button press. For each: count Layout events, note nodes needing layout per event, and screenshot any forced reflow warnings.
Write (10 15 lines): your prediction, the measured numbers, where prediction and measurement diverged, and one sentence explaining the divergence using this lesson's vocabulary (containing block, dirty subtree, forced synchronous layout, fragment reuse). Keep every number qualitative or measured, no invented figures.

You've passed the rung when your prediction in step 4 was directionally right before you ever opened DevTools.

Pitfalls.
Treating layout as per element cost. Engineers estimate "I'm only changing one div, how bad can it be?" The cost is the dependency closure of that div, through auto heights, percentage widths, and text re wrapping, not the div itself. One div at the top of an unconstrained page can be the whole page.
Reading geometry mid mutation without noticing. The read that forces sync layout is often hidden inside a helper, a library call, or a getter you didn't write. offsetWidth in a utility function called inside a loop is the classic. Trust the trace's forced reflow attribution over your memory of your own code.
Assuming transform changed the box. After, the element's layout size is unchanged; siblings don't move; the parent doesn't grow. Developers then "fix" overlap with margins and wonder why layout math disagrees with what they see. Transforms are post layout, visual only. (Corollary: an ancestor's transform silently becomes the containing block for fixed descendants, the other direction of the same surprise.)
Fighting reflow with more JavaScript instead of structure. Debouncing and rAF scheduling can hide a cascade problem; containment, out of flow positioning, fixed sizes, and reserved space remove it. Structure first, scheduling second.
Forgetting the non JS invalidation sources. Late images without reserved dimensions, web font swaps, and scrollbar appearance all reflow the page with zero lines of your JavaScript involved. If traces show layout you didn't cause, look at what arrived, not what you wrote.
Over applying as a magic switch. Size containment means the box is sized as if it had no content, apply it to something that needs content based sizing and you get clipped or zero height boxes. Containment is a contract you must actually be able to keep, not a performance sticker.

Terms used.
Layout (reflow): The pipeline stage that computes size and position for every box in the layout tree; "reflow" is the traditional name for re running it after invalidation.
Constraint space: The set of inputs (chiefly available inline size) a parent passes a child in LayoutNG so the child can lay itself out.
Containing block: The ancestor box against which an element resolves percentage sizes and positioning offsets; the edges of the layout dependency graph.
In flow / out of flow: In flow boxes participate in normal layout and affect siblings/ancestors; out of flow boxes (absolute, fixed) are positioned against their containing block without pushing in flow content.
Dirty bit / invalidation: Marking a box as needing re layout without doing the work yet, so the engine can batch and scope the eventual layout pass.
Forced synchronous layout: Layout executed immediately, inside your script, because JS read a geometry dependent value while layout was dirty.
Fragment: LayoutNG's immutable output object for one laid out piece of a box, its size, children's positions, and paint relevant data; one box can produce several fragments under fragmentation.
Immutable fragment tree: The tree of fragments produced by a layout pass; read only, cache friendly, and the geometric ground truth handed to paint.
Fragmentation: Splitting one box's content across multiple fragments, columns, pages, natively supported by the fragment model.
Intrinsic sizing ( / ): Sizes derived from content itself, often requiring extra measurement passes in flex/grid layout.

Going deeper.
"RenderingNG architecture" and "RenderingNG data structures", Chris Harrelson, Chromium team, on developer.chrome.com. The authoritative description of the fragment tree, immutability, and stage isolation.
"Blink LayoutNG" design documentation (Chromium project) and the developer.chrome.com LayoutNG write up, Ian Kilpatrick and Koji Ishii's team's account of layout as pure function, constraint spaces, and fragment caching.
"Inside look at modern web browser, part 3", Mariko Kosaka, developer.chrome.com. The canonical illustrated walkthrough of where layout sits between style and paint.
"Rendering performance" and "Avoid large, complex layouts and layout thrashing", Paul Lewis, web.dev. The practitioner's guide to layout cost, forced synchronous layout, and the pixel pipeline framing this guide uses.
CSS Display Module and CSS Positioned Layout specs (W3C), the formal definitions of box generation and containing blocks, for when you need the exact rule (e.g., which properties make an ancestor the containing block for fixed).
csstriggers style property classifications, per property layout/paint/composite impact tables; treat as engine era specific reference, and verify against a trace in current Chrome (rung 8 builds this habit).

Check yourself.
Explain, in terms of constraint flow, why widths mostly resolve top down but auto heights resolve bottom up, and why that asymmetry is what makes a single child's height change cascade upward.
You read el.offsetHeight immediately after adding a class that changes padding. What does the engine have to do before it can return the number, and what is this pattern called?
What does it mean that LayoutNG fragments are immutable, and name two concrete engineering benefits Chromium gets from that immutability.
An element has, but it's scrolling along with the page inside one section. What's the most likely cause, stated in containing block terms?
Name three ways to stop a frequently changing element's geometry changes from cascading into the rest of the document, and the mechanism by which each one severs the dependency.

Answers
Parents pass available inline size down as a constraint (so a child's is resolvable immediately), but a parent with can only know its height after children report their sizes back up. Because heights flow upward, one child growing taller changes its parent's height, its grandparent's height, and the position of every later in flow sibling at each level, the cascade rides the upward size flow.
The class change dirtied layout. To return a correct offsetHeight, the engine must synchronously run style recalc and layout for the affected subtrees right now, inside your script, instead of batching to the next frame. This is forced synchronous layout; interleaved repeatedly with writes it becomes layout thrashing.
A fragment is never modified after layout produces it; changes produce new fragments. Benefits (any two): reliable caching/reuse of whole untouched fragment subtrees across reflows; native support for fragmentation (one box becomes multiple fragments for columns/pages); a mutation proof handoff to paint and the compositor; elimination of partial update inconsistency bugs.
Some ancestor of the fixed element has a transform (or filter, or certain values), which makes that ancestor, not the viewport, the fixed element's containing block, so the element positions and scrolls with that ancestor.
(a) Express the change as transform/opacity, post layout properties, so no geometry is invalidated at all. (b) Take the element out of flow (absolute/fixed), out of flow boxes don't contribute to ancestor auto sizing or push siblings. (c) Wrap it in a fixed size container with (or ), the containment contract guarantees the subtree's external geometry can't change, so the dirty region stops at the boundary.

TL;DR.
Layout computes a size and position for every box; it's expensive because geometry is relational, not because measuring one box is slow.
Constraints (available width) flow down; sizes (auto heights) flow back up; parents position children, so one change can propagate down, up, and across.
The containing block graph is the dependency wiring: percentages and positioned offsets resolve against it, and transform on an ancestor silently rewires it for fixed descendants.
Reflow is lazy and batched via dirty bits, until JS reads geometry (offsetHeight, getBoundingClientRect) with layout dirty, which forces it synchronously.
Reflow scope is a property of your CSS architecture: unconstrained auto chains spread it; fixed sizes, out of flow positioning, and contain/ fence it.
Text is layout: width changes re wrap lines, which re heights blocks, which cascades upward, the hidden multiplier in "small" changes.
LayoutNG (RenderingNG) makes layout a pure function and outputs an immutable fragment tree.
Immutability enables wholesale reuse of clean fragment subtrees, native fragmentation (one box, many fragments), and a mutation proof handoff to paint and the compositor.
transform/opacity never touch layout, visual movement without geometric consequence is why they're the approved animation channel.
Fonts, late images, and scrollbars reflow pages with zero JS involved; reserve space and trace before blaming your code.


Part 9. Paint And Layerization.

Paint and Layerization.
Paint doesn't draw pixels, it records drawing commands into a display list ordered by stacking contexts, and layerization then decides which slices of that recording deserve their own composited layer.

Tier: 5/10 Painter Lesson handle:

Intuition.

Imagine a courtroom sketch artist who never touches paper during the trial. Instead, she dictates instructions into a recorder: "rectangle, 200 by 60, fill it navy. Text, 'Objection!', 16 pixel serif, white, at offset 12,8. Rounded border, 2 pixels, gray." Later, an assistant in another room plays back the tape and produces the actual drawing, and can replay it as many times as needed, at any zoom level, without the artist being present.

That's paint. The main thread doesn't put pixels anywhere. It walks the layout tree and records a list of drawing commands, a display list. The actual pixel pushing (rasterization) happens later, on other threads, from the recording.

Now imagine the drawing isn't one sheet of paper but a stack of transparency films, like old school animation cels. The background scene is painted on one film, the moving character on another laid on top. When the character moves, nobody repaints the background, you just slide the character's film. Deciding which content gets its own film is layerization. Get it right and animation is nearly free. Get it wrong, one film per leaf on every tree, and you drown in acetate: every film costs memory, and shuffling a thousand films is slower than just redrawing the scene.

Two decisions, then, and this whole lesson is about them:
What order do things get recorded in? (Answer: stacking contexts and paint order, not DOM order.)
What content earns its own film? (Answer: layerization, driven by compositing reasons, and it's a cost benefit call, not a free upgrade.)

What's actually happening.

Where we are in the pipeline.

By the time paint runs, the pipeline has already produced everything geometric. Style recalc gave every element its computed style (Lesson 3). Layout produced the fragment tree, every box's size and position (Lesson 4). Paint's job is the next question: given these boxes with these styles at these positions, what drawing operations, in what order, produce the correct picture?

The output is not pixels. It is:
a display list (in Chromium, a DisplayItemList holding paint operations, PaintOps like DrawRect, DrawTextBlob, DrawImage, Save/Restore, clip and transform ops), and
a set of property trees, separate trees for transforms, clips, effects (opacity, filters, masks), and scrolling, that describe how recorded content is positioned, clipped, faded, and scrolled, without baking those facts into the drawing commands themselves.

This split is one of RenderingNG's central ideas: the display list says what to draw; the property trees say where and under what conditions. Because a transform lives in the transform tree rather than inside the recorded commands, the compositor can later change that transform (say, during a scroll or a transform animation) without asking the main thread to re record anything.

Paint order: stacking contexts, not DOM order.

If the browser painted elements in plain DOM order, a positioned element early in the document could never appear above content that comes later, and couldn't exist. So CSS defines a paint order that is a systematic traversal, and the unit of organization is the stacking context.

A stacking context is an atomic group for painting: everything inside it paints together, as one sealed unit, and then that whole unit is slotted into its parent context at the appropriate level. This is why on an element can still render below something with, if the first element's ancestor established a stacking context with a low z index, the child can never escape it. z index competition only happens between siblings within the same stacking context.

What creates a stacking context? The root element always does. Beyond that, the common triggers: a positioned element with a other than auto; opacity less than 1; any transform, filter, perspective, or mask; naming such a property; a flex or grid item with non auto; or sticky; other than normal. (Notice how many of these are "visual effect" properties, anything that has to composite its subtree as a group must first make that subtree atomic.)

Within one stacking context, the CSS 2.1 painting algorithm (Appendix E) prescribes the phases, and it's worth knowing the shape of it even if you never memorize every step:
Background and borders of the element forming the context
Child stacking contexts with negative z index (most negative first)
In flow, non positioned block level descendants (their backgrounds/borders)
Floats
Inline level content, the text itself
Positioned descendants and stacking contexts with or
Child stacking contexts with positive z index (least positive first)

So backgrounds go down early, text goes on top of its own element's background, negative z children sit between the parent's background and its content, and positive z children go last. Paint walks the layout tree in exactly this order, recording ops as it goes.

A stacking context paints as one atomic unit slotted into its parent's phase order, which is exactly why a huge z index can't escape a low z index ancestor.
Common misconception: "Paint means drawing pixels, so paint cost is about how many pixels change." Not on the main thread. Paint is recording, its main thread cost scales with how much content must be re recorded (number and complexity of display items), not with pixel area. Pixels are produced later, during rasterization, on raster threads. A tiny 10 no 10 region inside a subtree with thousands of text runs can be expensive to re record; a full screen solid color rectangle is one cheap op. When DevTools shows a long "Paint" block on the main thread, it's recording cost; long "Rasterize Paint" work shows up on raster threads.

Paint invalidation: repainting less than everything.

Browsers don't re record the whole page whenever anything changes. Paint is invalidation driven: when a style change affects appearance but not geometry (color, background, outline.), the affected objects are marked as needing repaint, and at the next frame only those parts of the display list are re recorded. RenderingNG made this cheaper still: display items and paint chunks that didn't change are cached and reused across frames, so a small change re records a small amount.

This is the mechanical basis for the classification you'll formalize in Lesson 8: a change skips layout entirely (geometry didn't change) but must re run paint (the recording is now wrong) and then raster and composite. A transform change, by contrast, doesn't even invalidate paint, the recording is still correct; only a node in the transform property tree changed.

From recording to layers: why layers exist at all.

If the whole page were one recording rasterized into one big bitmap, then any visual change, a caret blinking, a hover highlight, would require re rasterizing and re uploading affected pixels, and scrolling would mean re rastering everything that came into view, all gated on the main thread. Layers exist to decouple pieces of content that change independently:
Content that moves or fades as a unit (an animated toolbar, a video, the page's scrolling contents) gets its own layer, so moving it is a compositor side matrix change, not a repaint.
The compositor thread can scroll, animate transforms/opacity, and re assemble the picture without the main thread, which is why scrolling stays smooth while your JavaScript grinds (Lesson 6's territory).

But layers are not free, and this is the tension the engine is constantly resolving:
Memory. A layer's rasterized texture costs roughly width no height no 4 bytes (RGBA), before accounting for tiling overhead or device pixel ratio, which multiplies it further. A full screen layer on a modern phone is tens of megabytes. Promote a hundred list items "for performance" and you can exhaust GPU memory, force texture eviction and re raster churn, and slow the very scrolling you meant to help.
Composite time. Every extra layer is more quads for the compositor and GPU to assemble each frame.
Overlap correctness. Layers must draw in the right order. If a promoted layer overlaps other content that paints above it, that content may also need promotion (or careful ordering) to render correctly, historically the source of "layer explosions," where one promotion cascaded into dozens.

Layerization in RenderingNG: composite after paint.

Here's the part that changed in modern Chromium and that most older articles describe backwards. In the old architecture, the decision "does this element get a layer?" was made before paint, per element, during a tree walk. Modern Chromium (the project was called CompositeAfterPaint, shipped around 2021 as part of RenderingNG) flips it: paint the whole document first into display lists + property trees, then run layerization as a separate pass over the painted output.

The pipeline stage order is: paint becomes layerize becomes commit becomes raster becomes draw.

Layerization groups contiguous runs of painted content, paint chunks, sequences of display items sharing the same property tree state, into composited layers (s). The algorithm asks, roughly: which chunks need to be separated because they'll change independently on the compositor (a compositor driven scroll, an active transform/opacity animation, a video, ), and which chunks can be squashed together into a shared layer because nothing distinguishes how they move? Everything that doesn't need independence gets merged, subject to correctness constraints (paint order and overlap) and cost heuristics.

Why the flip matters:
Decisions are made with global information. The engine sees all painted content and can weigh overlap and memory cost across the whole page, instead of committing to a layer during a local tree walk and discovering conflicts later.
Layers become an optimization detail, not a DOM property. An element doesn't "have" a layer; painted content ends up in some layer this frame. The engine is free to squash, split, or re group as conditions change.
It killed a whole class of layer explosion bugs that came from per element promotion cascading through overlap rules.

For you as a developer the practical model survives: certain conditions make content require compositing. The well established direct compositing reasons include:

Layerization is a global cost benefit pass over painted output: content that must change independently gets a layer, everything else gets squashed, and overlap can force extra layers you never asked for.

and the transform hack, mechanically.

tells the engine: expect this property to change, so pay the setup cost now, typically promoting the content to its own layer so the change, when it comes, is composite only. Two mechanical consequences follow:
It spends memory immediately and continuously. The layer's texture exists whether or not the change ever happens. on dozens of elements, or left on permanently "just in case," is paying rent on apartments nobody lives in. The web.dev / MDN guidance is consistent: apply it shortly before the change (e.g., on hover of a parent, or via JS before starting an animation), remove it after.
It changes rendering subtly. Promotion creates a stacking context, and layer content is rasterized independently, which can shift text antialiasing (composited text can lose subpixel antialiasing against its background) and rounding behavior. "Adding will change made my text look different" is layerization, working as designed.

The older / hack exploited the 3D transform compositing reason to force promotion before existed. It still works, but it's a side effect based spelling of the same request with the same costs and less clarity of intent.

What happens after layerization.

Each frame that has new painted output ends with commit: the layer list and property trees are handed to the compositor thread. Raster threads turn each layer's display list into tiles of actual pixels (usually on the GPU), and the compositor assembles draw quads for the GPU process to put on screen. That machinery, and why it keeps working when the main thread is busy, is Lesson 6. The boundary to hold onto now: everything up to and including paint and layerization runs on the main thread; everything after can proceed without it.

The workflow (copy this).

A repeatable procedure for reading a page's paint and layer story in Chrome DevTools:
See what's repainting. Open DevTools becomes Cmd/Ctrl+Shift+P becomes "Show Rendering" becomes check Paint flashing. Interact with the page. Green flashes are regions being repainted. Ask of every flash: did the pixels there actually need to change? A whole card flash when only a counter's text changed means invalidation is broader than the change.
Inventory the layers. DevTools becomes More tools becomes Layers panel. Rotate the 3D view. For each layer, check the panel's reported size, estimated memory, and, most importantly, its compositing reasons. You should be able to say why each layer exists. "Overlaps other composited content" appearing on layers you never asked for is the overlap cascade in action.
Attribute the cost. Record a Performance trace while interacting. Find Paint entries on the main thread (recording cost, check which they attribute to) and Rasterize Paint on the raster threads (pixel production cost). Long paint during animation of a supposedly "cheap" property is your cue that the property wasn't composite only after all.
Fix in this order:
Repainting too much area? Look for invalidation broadening styles on containers, or add to isolate a widget's paint effects to its own box.
Repainting at all during an animation? Move the animation to transform/opacity so it runs on the compositor with zero paint.
Paint itself slow? Cheapen the recording: large blurred s, and complex clips are the classic heavy items.
Animation janky despite correct properties? Add (or opacity) just before the animation starts, remove it when done, and re check the Layers panel to confirm promotion happened, and that it didn't cascade.
Re measure. Same trace, same interaction. Paint flashing should shrink or vanish for composited animations; layer count and memory in the Layers panel should be explainable line by line.

Produce the artifact.

Build a one file "layerization lab" and produce an annotated before/after report. Concretely:
Create containing: a page filling background with a repeating CSS gradient, a grid of 30 cards with text and, and one floating action button (FAB) animated with a CSS animation. Version A animates the FAB with left/top; Version B animates it with and adds.
For Version A: turn on Paint flashing (screenshot the green storm), record a Performance trace during the animation, and screenshot the recurring Paint entries on the main thread. Open the Layers panel and note the layer count.
For Version B: repeat all three captures. Paint flashing on the FAB should stop; the trace should show no per frame Paint; the Layers panel should show a new layer whose compositing reason you screenshot and quote verbatim.
Now deliberately cause trouble: give every card. Screenshot the Layers panel's layer count and total estimated memory. Remove it and screenshot again.
Write: for each capture, one paragraph explaining in pipeline terms what changed, which stage (paint / raster / composite) was eliminated or added, why the compositing reason string says what it says, and what the memory numbers imply about blanket promotion.

You've earned the Painter rung when a reader of your report can predict, for any property change on that page, whether green rectangles will flash, and where.

Pitfalls.
Treating as a global ranking. It only orders siblings within one stacking context. Debugging "why won't this go on top" starts with finding which ancestor creates the containing stacking context, DevTools' Layers panel and the computed style pane help; so does searching ancestors for transform, opacity, filter.
Accidentally creating stacking contexts. Adding or a no op transform to a container silently seals its children into a new context, breaking z index relationships that used to work. If a dropdown started clipping under a header after a "harmless" style change, this is the first suspect.
Blanket. or promotion sprinkled across a whole list trades a paint problem for a memory and composite problem. Promote the few things that actually animate; let squashing handle the rest.
Leaving on permanently. It's a preparation hint with an ongoing cost. Set it before the change, clear it after.
Assuming promotion is durable or guaranteed. Layerization is the engine's call, re evaluated as content changes; heuristics differ across engines and versions. Verify in the Layers panel rather than trusting the CSS you wrote.
Optimizing paint on the wrong thread. Long Rasterize Paint on raster threads is pixel cost (big areas, expensive filters, too high device pixel ratio textures); long Paint on the main thread is recording cost (too many display items re recorded). The fixes differ; read the trace before choosing one.
Forgetting overlap. Promoting one element can force layers above it into existence to preserve paint order. If the Layers panel shows more layers than you created, read their compositing reasons, "overlap" cascades are usually solvable by rearranging paint order or shrinking the promoted region.

Terms used.
Display list, the recorded sequence of drawing commands (paint ops) produced by paint; the "what to draw," replayed later by rasterization.
Paint op / display item, one recorded drawing command (draw rect, draw text blob, clip, save/restore).
Property trees, separate trees for transform, clip, effect, and scroll state, kept out of the display list so the compositor can change them without re painting.
Stacking context, an atomic painting group; its contents paint together and are slotted into the parent context as a unit.
Paint order, the CSS defined phase order (backgrounds becomes negative z children becomes in flow blocks becomes floats becomes inlines becomes z:0/auto becomes positive z children) within a stacking context.
Paint invalidation, marking only appearance changed content for re recording, so unchanged display items are reused across frames.
Layerization, the pass (after paint, in RenderingNG) that groups painted chunks into composited layers.
Composited layer, a slice of content rasterized into its own texture(s) so the compositor can move/fade/scroll it independently.
Compositing reason, the specific trigger (animation, video, will change, 3D transform, overlap.) that earns content a layer; visible in DevTools' Layers panel.
Squashing, merging multiple chunks that move together into one shared layer to save memory.
Layer explosion, pathological over promotion (historically via overlap cascades) multiplying memory and composite cost.
CompositeAfterPaint, the RenderingNG project that moved layerization to run after paint, over painted output, instead of before paint per element., a CSS hint that a property will change, letting the engine prepare (typically by promoting a layer), at an ongoing memory cost.

Going deeper.
"RenderingNG architecture" and "RenderingNG deep dive: LayoutNG" adjacent posts on developer.chrome.com, Chris Harrelson's RenderingNG series is the canonical description of the paint becomes layerize becomes commit becomes raster becomes draw stage order, property trees, and CompositeAfterPaint.
"Inside look at modern web browser" (part 3), Mariko Kosaka, developer.chrome.com, the accessible walkthrough of paint records, layers, raster, and compositing with the famous illustrations.
web.dev "Rendering performance" and "Stick to compositor only properties and manage layer count", the applied guidance this lesson's workflow is built on, including the layer count and cautions.
CSS 2.1 specification, Appendix E ("Elaborate description of Stacking Contexts"), the normative paint order algorithm; dense but definitive.
MDN: "Stacking context" and MDN, the practical trigger lists for stacking contexts and the official usage cautions for.
Chromium design docs: "Composite After Paint" (chromium.org / Chromium source docs), the engine level rationale for moving layerization after paint.

Check yourself.
Paint's output isn't pixels. What two things does it produce, and why is keeping them separate valuable to the compositor?
An element has but renders below a sibling's child with. Explain mechanically how that happens.
In RenderingNG, does layerization run before or after paint, and what problem did moving it solve?
Name three direct compositing reasons, and explain why blanket on 100 list items is harmful even though each promotion is "an optimization."
During an animation, DevTools shows recurring long Paint entries on the main thread. What does that tell you about the animated property, and what's the standard fix?

Answers
A display list (recorded paint ops, the what to draw) and property trees (transform/clip/effect/scroll state, the where and how). Because transforms, opacity, clips, and scroll offsets live outside the recording, the compositor can change them (scrolls, composited animations) without the main thread re recording anything.
z index only competes within a single stacking context. The 9999 element's ancestor evidently establishes a stacking context that sits at a lower level in its parent context than the sibling (or the sibling's context). The whole ancestor context paints as one sealed unit, and nothing inside it, no matter its z index, can escape above content that paints after that unit.
After paint (CompositeAfterPaint, part of RenderingNG). Layerization runs as a global pass over painted output (paint chunks + property trees) instead of a per element decision during a pre paint tree walk. That gives it whole page information for cost/overlap decisions and eliminated the class of layer explosion bugs caused by cascading per element promotion.
Examples: active transform/opacity animation, video, accelerated canvas, composited scrolling regions, 3D transforms, out of process iframes, fixed/sticky positioning. Blanket promotion is harmful because each layer holds rasterized textures (roughly width no height no 4 bytes, scaled by device pixel ratio) and adds per frame composite work; 100 promoted items can exhaust GPU memory and slow compositing, while squashing would have handled non animating items for free.
The animated property invalidates paint, it's a paint affecting (or worse, layout affecting) property like left, background, or, so every frame requires main thread re recording. Standard fix: express the animation with transform/opacity so only property tree values change and the compositor drives every frame with zero paint; optionally hint with just before the animation and remove it after.

TL;DR.
Paint records drawing commands into a display list; pixels come later, on raster threads, from the recording. Main thread paint cost is recording cost.
Alongside the display list, paint emits property trees (transform/clip/effect/scroll), so the compositor can move, fade, clip, and scroll content without re painting.
Paint order follows stacking contexts, not DOM order: each context paints as a sealed unit (backgrounds becomes negative z becomes in flow becomes floats becomes inlines becomes z:0 becomes positive z), which is why z index can't escape an ancestor's context.
Many innocent properties (transform, opacity 1, filter.) create stacking contexts and can silently rewire your z order.
Paint invalidation re records only appearance changed content; unchanged display items are cached across frames.
Layerization (after paint, in RenderingNG's composite after paint design) groups painted chunks into composited layers: content with a direct compositing reason (animation, video, canvas, composited scroll, will change, 3D transform, iframe) gets its own layer; the rest is squashed.
Layers buy independent motion (composite only animation, off main thread scrolling) at the price of GPU memory ( w no h no 4 bytes per texture) and composite work, promotion is a trade, not a free win.
Overlap can force extra layers you never asked for; read the compositing reasons in DevTools' Layers panel instead of guessing.
= "pay the setup cost now": apply just before the change, remove after; never blanket apply.
Debug loop: Paint flashing becomes Layers panel (count, memory, reasons) becomes Performance trace (Paint vs Rasterize Paint) becomes fix (composite only properties, targeted promotion) becomes re measure.


Part 10. Compositor Raster And Gpu.

The Compositor, Raster, and the GPU.
Commit hands a snapshot of paint output to the compositor thread, tiles get rasterized into GPU textures, and the GPU process assembles draw quads into the final frame, which is why scrolling can stay smooth even while the main thread is buried.

Tier: 6/10 Compositor Lesson handle:

Intuition.

Picture a newspaper printing operation in the pre digital era.

The newsroom (the main thread) writes the stories, decides the layout, and pastes everything onto master boards. That work is slow, creative, and unpredictable, sometimes a breaking story blows the whole evening.

But the newsroom does not print the paper. When a master board is finished, it gets handed, as a complete, frozen snapshot, to the press room (the compositor thread). The press room's job is mechanical and relentless: break the boards into plates, ink them, and run the presses on a fixed schedule. Critically, the press room can keep running last night's plates even if the newsroom is in chaos. If a reader just wants to flip pages (scroll), the press room can do that all by itself: the pages are already printed. It never has to phone the newsroom to ask "may I turn this page?"

And the actual physical printing? That happens on the presses themselves (the GPU process), heavy machinery in a separate building, shared by every newsroom in the company, and deliberately kept away from the journalists so that a fire in one newsroom doesn't burn down the presses.

Three takeaways to carry through this lesson:
The handoff is a snapshot. The compositor works from a frozen copy of what the main thread produced, not a live view.
The press room runs on its own clock. Scrolling, many animations, and pinch zoom can be serviced without ever waking the newsroom.
The presses are shared and isolated. One GPU process serves every tab, and it's sandboxed away from web content.

This is the architectural reason the previous five lessons' work (parse, style, layout, paint) can be slow sometimes without the page feeling dead: everything after commit lives on threads and processes that don't wait for JavaScript.

What's actually happening.

Where we are in the pipeline.

Lesson 5 ended with two outputs from the main thread's rendering steps:
a display list per layer, recorded drawing commands ("fill this rect with blue," "draw this glyph run here"), not pixels;
a layer list plus property trees, the compact data structures that say which content is grouped onto which layer, and how transforms, clips, effects (opacity, filters), and scroll offsets apply to each.

None of that is pixels yet. Turning it into pixels, and doing so on a strict per frame schedule, is the job of three cooperating actors:

In Chromium these pieces have names you'll see in traces and docs: the compositor library is cc ("Chrome compositor," though it's really a content compositor), and the display compositor in the GPU process is Viz. Under RenderingNG, rasterization itself was moved out of the renderer and into the GPU process ("out of process raster"), so "raster" today means: the compositor thread schedules raster work, and the GPU process executes it via Skia.

Commit: the frozen handoff.

At the end of the main thread's rendering update, after paint, comes commit. Commit copies the freshly painted display lists and updated property trees over to the compositor thread's data structures.

Two properties of commit matter enormously:

It's synchronous ish and brief. During commit, the main thread and compositor thread synchronize so the copy is consistent, you never get half of frame N and half of frame N+1. Both threads pay a small cost here, which is one reason "more layers" isn't free: more layers means more stuff to commit.

After commit, the main thread is released. The instant commit finishes, the main thread can go back to running JavaScript, handling timers, whatever. Everything downstream, raster, drawing, the actual appearance of pixels, proceeds without it. This is the pipelining that lets a browser start on frame N+1's JavaScript while frame N is still being rasterized.

The compositor thread keeps the committed data in a tree structure, and Chromium historically uses a pending tree / active tree split: newly committed content lands in the pending tree, rasterization runs against it, and only when enough of it is rasterized does it get activated, swapped in as the active tree that's actually drawn. This double buffering exists so the screen never shows a half rastered new frame; you keep drawing the old content until the new content is ready.

Bold takeaway: after the brief commit handshake, every remaining step to pixels runs off the main thread, the main thread's next job can start immediately.

Tiling: don't rasterize the world.

A layer can be enormous, think of a long article's scrolling contents, which might be tens of thousands of CSS pixels tall. Rasterizing all of it up front would waste memory and time on content nobody may ever scroll to.

So the compositor splits each layer's content into tiles, fixed size rectangles (think "chunks of a mosaic") that can be rasterized, cached, and discarded independently. Tiling buys three things:
Prioritization. Tiles in or near the viewport get rasterized first; far offscreen tiles can wait or never happen.
Incrementality. When a small region is invalidated (repainted), only the tiles it touches need re rasterization.
Memory control. There's a GPU memory budget for tiles; the compositor evicts distant tiles when the budget is tight.

The compositor can also keep low resolution or scaled versions of tiles for fast pinch zoom, and it rasterizes a margin around the viewport (pre painting ahead of the scroll direction) so ordinary scrolling doesn't outrun the rastered area.

When scrolling does outrun rasterization, you fling a page faster than tiles can be produced, you see checkerboarding: blank or solid color regions where content should be, filled in a beat later. Checkerboarding is the visible signature of "compositing kept up, raster didn't." It's ugly, but notice what it is not: it is not jank. The scroll itself stayed responsive; only the content was late. That's the architecture making an explicit trade, responsiveness over completeness.

Raster: display list in, GPU texture out.

Rasterization executes a display list's drawing commands to produce actual pixels. In modern Chrome this is GPU raster: the raster work runs in the GPU process, using Skia to translate drawing commands into GPU operations, and the output tile lives directly in GPU memory as a texture. (There's a software raster fallback path for machines with broken or blocklisted GPU drivers, where tiles are rasterized on the CPU into bitmaps and then uploaded.)

Image decoding rides along here too: a display list doesn't contain decoded image pixels, it contains references to encoded images. Decoding large images is expensive, so the raster subsystem decodes them off the main thread and caches the decoded results, keyed to the tiles that need them.

The important mental model: paint is recording, raster is playback. Paint (lesson 5, main thread) is cheap ish because it just records commands. Raster (GPU process, this lesson) is where the per pixel cost is actually paid, and it's paid off the main thread, in parallel, tile by tile, only for tiles that matter.

Draw: quads, CompositorFrames, and Viz.

Once enough tiles are ready and the pending tree activates, the compositor thread produces the frame's final description: a list of draw quads. A draw quad is roughly "draw this texture (or solid color) at this position on screen, with this transform, clip, and opacity." The quads, bundled with metadata, form a CompositorFrame, and this is what the renderer's compositor thread submits to the GPU process.

Here's the part people miss: your tab's renderer is not the only thing producing CompositorFrames. The browser UI (address bar, tab strip) produces them. Every cross origin iframe in its own renderer process produces its own. Video can have its own surface. Inside the GPU process, the Viz display compositor performs surface aggregation: it collects the latest CompositorFrame from every contributing source, resolves them into a single global list of quads, and issues the GPU commands that draw the final screen, synced to the display's refresh (VSync).

Viz is also the origin of the frame heartbeat: it sends BeginFrame signals to each renderer's compositor thread, telling it "a new frame interval is starting, if you have something new, submit it." (Lesson 7 builds the full per frame lifecycle on top of this signal.)

Bold takeaway: one shared GPU process rasterizes tiles and aggregates CompositorFrames from every renderer, iframe, and the browser UI into a single on screen frame.

Why a separate GPU process at all? Two reasons. Stability: GPU drivers crash; when they do, Chrome loses the GPU process and restarts it, instead of losing your tabs. Security: renderer processes are tightly sandboxed and are not allowed to talk to the GPU driver directly; they send command buffers to the GPU process, which validates and executes them. The GPU process is the single, guarded doorway to the hardware.

The payoff: why scrolling survives a busy main thread.

Now assemble the pieces. Suppose the main thread is stuck in a 400 ms JavaScript task, and the user scrolls.
Scroll input arrives at the compositor thread (input is routed there first precisely for this reason).
The compositor checks: does anything on the main thread need to know about this scroll before it can happen? If the scrolled region has no blocking handlers, the answer is no.
The compositor updates the scroll offset in the scroll property tree, a pure transform change. No new painting is needed; the content's tiles already exist.
It emits a new CompositorFrame with the same tiles at shifted positions. Viz draws it. The page scrolls at full frame rate.
The main thread finds out about the scroll later (your scroll event fires whenever the main thread gets around to it, which is why scroll events are documented as async and can't be canceled).

The same off main thread service applies to compositor driven animations: declarative animations of transform and opacity (CSS animations/transitions on those properties, and equivalent Web Animations) can be ticked entirely on the compositor thread, because they only mutate property tree values applied to existing textures, no style, layout, paint, or raster required per frame. This is the deep reason for the advice you've heard since lesson 1: animate transform and opacity. It's not superstition; it's this thread boundary.

There's one classic way to forfeit the whole benefit: non passive event listeners. If you register a touchstart, touchmove, or wheel listener without on (or above) the scrolling region, the compositor cannot know whether your handler will call preventDefault to cancel the scroll. So it must stop, forward the event to the main thread, and wait for JavaScript to run before scrolling. Your busy main thread is now back in the scroll path, and scrolling janks exactly as badly as everything else. is you promising "I will never cancel this," which lets the compositor scroll immediately and inform the main thread in parallel.

Bold takeaway: scrolling is main thread free by default, a single non passive touch or wheel listener puts the main thread back on the critical path.
Common misconception: "The compositor thread runs on the GPU." No. The compositor thread is an ordinary CPU thread inside your page's renderer process, the same process as the main thread, just a different thread. What lives in the GPU process (a separate process, still mostly CPU code) is rasterization and the Viz display compositor, and only the final drawing commands execute on actual GPU hardware. Three distinct things: compositor thread (renderer, CPU), GPU process (separate process, CPU code driving the GPU), and the GPU hardware itself. Traces and docs only make sense once you keep these apart.

What the compositor can and cannot save you from.

Be honest about the limits, because "the compositor makes scrolling free" over promises:
It can't invent content. If raster falls behind (huge complex layers, tight GPU memory, low end device), you get checkerboarding or delayed content, even though scroll positions update smoothly.
It can't run your layout. If your "animation" is actually driven by JavaScript mutating top/left/width every frame, every frame needs the full main thread pipeline; the compositor just faithfully displays whatever late frames it receives.
It can't skip commit. If the main thread produces a new frame (any DOM/style change), the pipeline still funnels through commit, and monster layers or thousands of layers make commit and activation themselves slow.
Layer explosion has real costs. Every composited layer consumes GPU memory for its textures and adds commit/activation/aggregation overhead. Promoting everything "for performance" trades a paint problem for a memory and commit problem, this is the tension sits in, treated properly in lesson 9.

The workflow (copy this).

Goal: given a real page, observe the commit becomes raster becomes draw machinery and verify which work is escaping the main thread. Chrome DevTools, any moderately rich page (a long news article works well).
See the threads. DevTools becomes Performance panel becomes record while scrolling the page for a few seconds becomes stop. In the track list, expand your page's frame: you'll see Main and, separately, a compositor/raster section (Chrome surfaces these as separate tracks; naming varies slightly by version, look for "Compositor," "Raster," and "GPU" tracks). Confirm scrolling activity (frame production) continues on the compositor/GPU tracks even during main thread activity.
Prove scroll independence. In the Console, run a deliberate main thread stall, and immediately try to scroll during those 2 seconds (start the scroll fling before running it, or bind the stall to a button). The page keeps scrolling. Rubber ducky explain why: tiles already exist; the compositor only shifts a scroll offset.
Break scroll independence. Add then repeat step 2 with a mouse wheel. Feel the difference. Remove it, add the same listener with, and confirm smoothness returns. You've just toggled the compositor's fast path by hand.
See the layers. DevTools becomes More tools becomes Layers panel. Rotate the 3D view. Identify: the document's main scrolling layer, any layers created by transform//video/canvas, and each layer's memory estimate. Ask of every layer: what earned this its promotion? (Lesson 5's criteria.)
Catch checkerboarding raster. In the Performance panel record a very fast fling down a long, image heavy page. Look for raster tasks racing during the scroll, and visually for flashes of blank content during the fling. Correlate: blank flash and raster tasks still running for those tiles.
Classify an animation. Find (or make) a CSS animation on transform, record it, and confirm the Main track is idle while frames are still produced. Then change the animation to left and record again: now every frame lights up Main with style/layout/paint. This single A/B is the most persuasive demo of the thread boundary you will ever run.

Produce the artifact.

Build a one page demo, that makes the thread boundary undeniable, plus a short annotated writeup.

The demo page must contain:
A tall scrollable body (several viewport heights of text/images).
Two visually identical animated boxes, side by side, animating the same visual motion, one via (CSS animation), one via JavaScript setting el.style.left in a requestAnimationFrame loop.
A "Jam the main thread" button that busy loops for 2 seconds.
A checkbox that toggles a non passive wheel/touchmove listener on document (adds it with, removes on uncheck).

The experiment protocol (run it, record results):
Press the jam button while both boxes animate. Predict, then observe: which box freezes for 2 seconds, which keeps moving?
Scroll during the jam with the checkbox off, then on. Predict, then observe.
Record each scenario in the Performance panel; save/screenshot the traces.

The writeup (half a page, in your own words): for each of the four observations, name the exact mechanism from this lesson that explains it, commit snapshot, compositor ticked animation, property tree scroll offset, or blocking input listener. If any observation surprised you, say which prediction was wrong and why.

You've cleared this rung when a reader of your writeup could reconstruct the renderer's thread/process diagram from your explanations alone.

Pitfalls.
Conflating the compositor thread with the GPU process. They're two hops apart. Symptoms of the confusion: expecting to "use the GPU" for arbitrary work, or being baffled that a "GPU accelerated" page still janks when the commit is slow.
Believing composited = free. Every promoted layer costs texture memory, commit time, and aggregation work. On memory constrained phones, layer explosion causes evictions, checkerboarding, and even renderer kills. Promote for a reason, not as a talisman.
Adding wheel/touch listeners at the document level "just to observe." Analytics snippets and scroll tracking libraries are notorious for this. One non passive listener at the top of the tree opts your entire page out of compositor first scrolling. Audit third party scripts for it.
Assuming scroll events can throttle or cancel scrolling. They fire after the fact, on the main thread, at whatever rate it can manage. Work keyed off scroll events (parallax via JS, sticky header math) is inherently one or more frames behind compositor scrolling, which is why JS driven parallax visually "swims" against the scroll on busy pages.
Reading checkerboarding as jank and "fixing" the wrong thing. Blank tiles during a fling are a raster throughput problem (too much complex content per tile, giant images, low end GPU), not a main thread problem. Profiling JS won't help; simplifying paint cost and image sizes will.
Testing scroll performance only on a dev class machine. Raster and GPU memory budgets are where cheap Android hardware diverges hardest from a desktop. The architecture is the same; the point at which raster falls behind is wildly different.

Terms used.
Commit, the brief synchronized handoff copying display lists + property trees from the main thread to the compositor thread.
cc, Chromium's compositor library, running the compositor thread inside each renderer process.
Pending tree / active tree, the compositor's double buffer: new commits land in the pending tree; it activates (becomes the drawn, active tree) once sufficiently rasterized.
Activation, the pending becomes active swap.
Tile, a fixed size rectangle of a layer's content; the unit of rasterization, caching, prioritization, and eviction.
Rasterization (raster), executing display list drawing commands to produce actual pixels; in modern Chrome, performed in the GPU process via Skia, outputting GPU textures.
Checkerboarding, visibly blank/placeholder regions shown when scrolling outruns tile rasterization.
Draw quad, an instruction to draw a texture (or color) at a screen position with a given transform/clip/opacity; the atoms of a submitted frame.
CompositorFrame, the bundle of draw quads + metadata a compositor submits to the GPU process for one frame.
Viz, the display compositor in the GPU process; aggregates CompositorFrames from all renderers and the browser UI and issues the final GPU draw, synced to VSync.
Surface aggregation, Viz's merging of frames from multiple sources (tabs, iframes, browser UI) into one screen image.
BeginFrame, the per refresh signal Viz sends to compositors saying a new frame interval has started.
GPU process, the single sandboxed process that talks to the GPU driver on behalf of all renderers; isolates driver crashes and enforces security.
Passive event listener, a listener registered with, promising never to call preventDefault, which keeps scrolling on the compositor fast path.
Compositor driven animation, a declarative transform/opacity animation ticked on the compositor thread with no per frame main thread work.

Going deeper.
"Inside look at modern web browser" (parts 3, 4), Mariko Kosaka, Chrome developer blog, the canonical illustrated walkthrough of renderer threads, commit, tiling, raster, and why compositor scrolling works; this lesson's spine.
Chrome RenderingNG architecture docs (developer.chrome.com: "RenderingNG architecture" and "RenderingNG data structures"), the authoritative current description of cc, Viz, CompositorFrames, property trees, and the GPU process raster design.
"VideoNG" and "How Chromium's display compositor works" material in the RenderingNG series, for surface aggregation and how video and iframes contribute frames.
web.dev: "Rendering performance" and "Stick to compositor only properties and manage layer count", the applied guidance layer over this architecture.
web.dev / MDN on passive event listeners (addEventListener options), the precise semantics of passive and why touch/wheel listeners block scrolling by default.
Chromium source docs: in the Chromium repository, for when you want the engineers' own description of the compositor, trees, tiling, and activation. Denser, but primary.

Check yourself.
What exactly is copied at commit, from where to where, and what is the main thread free to do the moment commit completes?
Why does the compositor split layers into tiles instead of rasterizing each layer whole? Name at least two benefits.
Trace what happens, actor by actor, when a user scrolls a page whose main thread is blocked for 400 ms (no touch/wheel listeners registered). Why is no new raster work usually needed?
A teammate adds for an analytics library. What did this change about scrolling, mechanically, and what one argument fix restores the fast path (assuming the handler never cancels scrolls)?
Distinguish the compositor thread, the GPU process, and the GPU hardware: where does each live, and which pipeline steps run on each?

Answers
Commit copies the freshly painted display lists and updated property trees from the main thread to the compositor thread's (pending) tree, in a brief synchronized handshake. The moment it completes, the main thread is released to run JavaScript, timers, or start the next frame's work, raster and draw proceed without it.
Tiles enable prioritization (viewport adjacent tiles first, offscreen tiles deferred or skipped), incremental invalidation (a small repaint only re rasters the tiles it touches), and memory management (tiles are individually cached and evicted against a GPU memory budget). They also let scrolling reuse already rastered content.
Input routing delivers the scroll to the compositor thread. With no blocking listeners, it doesn't consult the main thread: it updates the scroll offset in the scroll property tree, builds a new CompositorFrame referencing the existing tiles at shifted positions, and submits it to Viz in the GPU process, which aggregates and draws it at the next VSync. No new raster is needed because the visible content's tiles were already rasterized (including pre painted margin beyond the viewport); the main thread learns about the scroll later via an async scroll event.
The listener is non passive by default for touchmove, so the compositor can no longer scroll immediately, it must dispatch the event to the main thread and wait to learn whether preventDefault cancels the scroll, putting main thread latency (and any long task) into the scroll path. Fix: register with, which promises never to cancel, restoring compositor first scrolling.
Compositor thread: a CPU thread inside the page's renderer process; runs cc, commit receipt, tiling decisions, compositor driven scroll/animations, draw quad/CompositorFrame production. GPU process: a separate sandboxed process shared by all renderers; runs raster (Skia executing display lists into textures) and Viz (surface aggregation, final draw submission). GPU hardware: executes the actual draw/raster commands the GPU process issues via the driver. "Uses the GPU" claims are meaningful only when you say which of the three you mean.

TL;DR.
Commit is a brief synchronized copy of display lists + property trees from main thread to compositor thread; afterward the main thread is free, everything downstream runs without it.
The compositor double buffers content (pending tree becomes activation becomes active tree) so the screen never shows half rastered frames.
Layers are split into tiles: rasterized by priority (viewport first), cached, and evicted under a GPU memory budget; falling behind shows as checkerboarding, not jank.
Paint records; raster plays back, in the GPU process, via Skia, producing GPU textures.
The compositor emits draw quads in a CompositorFrame; Viz in the GPU process aggregates frames from all renderers, iframes, and browser UI, and draws the screen at VSync.
One sandboxed GPU process serves everything, isolating driver crashes and guarding hardware access.
Scrolling is compositor native: a property tree offset change over existing tiles, so it survives a blocked main thread.
Declarative transform/opacity animations tick on the compositor thread with zero per frame main thread work, the real reason they're the "cheap" properties.
One non passive touch/wheel listener re inserts the main thread into the scroll path; restores the fast path.
Layers aren't free: each costs texture memory plus commit/aggregation time, promote deliberately.


Part 11. Raf Frame Lifecycle.

The rAF Aligned Frame Lifecycle.
Every frame runs the same fixed program, input, rAF callbacks, style, layout, paint, commit, composite, kicked off by a VSync driven BeginFrame signal, and knowing that order is the difference between guessing and predicting.

Tier: 7/10 Frame Conductor Lesson handle:

Intuition.

Think of an orchestra with a conductor who raises the baton exactly 60 times per second, no matter what. When the baton drops, the orchestra plays one bar, a frame, and the bar has movements in a fixed order: first the percussion (input handlers), then the strings (your requestAnimationFrame callbacks), then the woodwinds (style recalc), the brass (layout), and finally the finale (paint and commit). The order never changes. The conductor never waits for a straggler.

If a musician is still fumbling with sheet music when the baton drops, say your JavaScript is still running from the previous bar, the conductor simply doesn't cue that orchestra section this time. The bar is skipped. The audience hears a stutter. Crucially, the conductor does not speed up afterward to "catch up"; the skipped bar is just gone.

And here is the twist most people miss: there are actually two conductors. The main thread conductor runs the full program above. A second conductor, the compositor thread, has a much smaller ensemble that can keep playing (scrolling, running a transform animation) even while the main orchestra has collapsed into chaos. That's why a page can scroll smoothly while its main thread is frozen solid.

This lesson is about the sheet music: the exact per frame order, who cues it, and what really happens when a bar gets dropped.

What's actually happening.

VSync and BeginFrame: who starts a frame.

Your display refreshes at a fixed cadence, commonly 60 Hz, increasingly 90/120 Hz on modern devices. Each refresh, the display hardware emits a vertical synchronization (VSync) signal: "I'm about to draw a new image; if you have one ready, hand it over."

Chromium doesn't let every thread react to VSync directly. Instead, a frame scheduler turns the VSync cadence into BeginFrame messages. The GPU/display side of the browser observes VSync, and the compositor thread's scheduler decides, each interval, whether to issue a BeginFrame, and to whom. If nothing on the page changed (no dirty state, no running animation, no pending input), no BeginFrame is sent and the pipeline stays idle. This is why a static page costs essentially zero rendering work: frames are produced on demand, not on a free running loop.

When something has changed, JavaScript touched the DOM, an input arrived, an animation is active, the compositor's scheduler sends a BeginMainFrame to the main thread. That message is what starts the main thread rendering steps. Two consequences fall out of this design:
The main thread does not own the clock. It renders when the compositor scheduler asks it to. If the main thread is busy running a long task, the BeginMainFrame just sits in the queue, and the compositor may produce frames without it (more on that below).
Rendering is batched. You can mutate the DOM a thousand times inside one task; none of it renders until the next BeginMainFrame runs the pipeline once over the final state. The browser never renders "mid task", JavaScript's run to completion semantics guarantee the pipeline only ever sees the DOM between tasks.

The main thread frame: the fixed order.

When BeginMainFrame arrives and the main thread is free, it runs what the HTML spec calls "update the rendering", a fixed sequence. The order below is the one that matters for prediction (simplified to the steps you can observe and reason about):
Input event handlers. Queued input that must run on the main thread is dispatched first, mousemove, touchmove, pointermove and friends are aligned to the frame: instead of firing at the device's raw rate (which can be 240 Hz on a gaming mouse), Chromium coalesces them and delivers them once per frame, right before rAF. This is deliberate: handling input more often than you can render it is wasted work.
requestAnimationFrame callbacks. Every callback registered before this frame started runs now, all in one batch, each receiving the same timestamp (the frame's start time, a DOMHighResTimeStamp on the document's timeline). This is the JavaScript hook that is guaranteed to run once per rendered frame, after input and before style/layout. Note the registration rule: a rAF callback registered during this batch (e.g., a callback re registering itself, the standard animation loop) runs on the next frame, not this one. That's what makes tick exactly once per frame instead of spinning.
Per frame housekeeping the spec interleaves here, running CSS animation/transition events, evaluating media queries, ResizeObserver and IntersectionObserver delivery (ResizeObserver actually runs after layout, in a loop, since resizing observed elements can require re layout).
Style recalculation, computed styles for everything invalidated since the last frame (Lesson 3's machinery).
Layout, geometry for dirty subtrees, producing the fragment tree (Lesson 4).
Paint, display lists for anything repainted (Lesson 5).
Commit, the main thread hands the compositor thread a snapshot of the paint output and property trees, and at this point the main thread is done with the frame. It can go run other tasks while the compositor carries on.

After commit, off the main thread: layerization/rasterization work proceeds (Lesson 6), the compositor activates the new tree, draws quads, and submits the frame toward the GPU process, which displays it at a subsequent VSync.

One more spec accurate detail worth knowing: requestIdleCallback runs after the rendering steps, only if time remains in the frame budget, it's the "if the orchestra finished the bar early, the triangle player may improvise" hook.

One frame is a relay race with a fixed baton order, VSync starts it, the main thread runs its fixed program only up to commit, and the compositor and GPU finish the frame without it.

The rAF timestamp and why you should use it.

Every rAF callback in a batch receives the same timestamp, the current frame's start time, not the moment your particular callback happened to run. If three callbacks run in one frame, all three see an identical value. Animations should advance based on this timestamp (or the delta between successive timestamps), never on sampled inside the callback and never by assuming a fixed per frame step. Two reasons:
Refresh rates vary. An animation that moves "2px per rAF call" runs twice as fast on a 120 Hz display as on a 60 Hz one. Timestamp delta math  is rate independent.
Frames drop. When a frame is skipped, the next timestamp delta is simply larger, and timestamp based math jumps the animation forward the correct amount. Per call stepping would instead make the animation run slower under jank, compounding the visual damage.

What actually happens when a frame drops.

"Dropping a frame" is not one thing. Untangle it into the cases:

Case 1: The main thread is busy with a long task. The BeginMainFrame can't be serviced, the rendering steps never run this interval. But the compositor thread is a separate thread with its own copy of the committed layer tree and property trees. It can still:
scroll the page (compositor driven scrolling hit tests and moves layers without the main thread),
advance compositor driven animations (transform/opacity animations that were promoted off main thread),
raster and submit a new frame from the last committed state.

So the user sees smooth scrolling over stale content. This is the checkerboarding scenario from Lesson 6: scroll far enough into unrastered territory and the compositor shows blank tiles rather than stalling. The key mental model: a "dropped main thread frame" and a "dropped screen frame" are different events. The screen can keep updating at full rate courtesy of the compositor while the main thread misses many consecutive BeginMainFrames.

Case 2: The rendering steps themselves blow the budget. rAF callbacks + style + layout + paint took longer than the frame interval. The commit lands late; the compositor can't submit in time for the next VSync; the display re shows the previous frame. Your rAF driven animation visibly stutters, because this frame's new positions arrived a tick late. On the next frame, the timestamp delta is 2 no the normal interval, and correctly written timestamp math skips the animation ahead.

Case 3: Raster or GPU is the bottleneck. Main thread committed on time, but rasterizing huge or numerous tiles (or GPU contention) delays the submitted frame. Same visible result, a repeated frame, but DevTools attributes it to raster/GPU, not scripting. The fix lives in Lessons 5 6 territory (layer count, layer size, paint complexity), not in your JavaScript.

What never happens: the browser does not queue up missed frames and play them back faster, and it does not run your rAF callback twice to compensate. A missed frame is simply absent. One rAF callback per rendered frame, period. If rendering runs at 30 fps because every frame takes 2 intervals, rAF fires 30 times per second, which is exactly why rAF is also the honest way to measure your achieved frame rate.

There's also a scheduling subtlety Chromium applies under sustained overload: if the main thread consistently can't finish within one interval, the scheduler may deliberately settle into a stable lower cadence (e.g., a consistent half rate) rather than oscillating between fast and slow frames, a steady 30 fps reads as smoother to humans than an erratic 45. Don't rely on the specific policy; do internalize the principle that consistency is a scheduling goal, not just throughput.

A frame "drops" in three distinct places, main thread blocked, rendering steps over budget, or raster/GPU late, and only the first still lets the compositor keep the screen moving.

rAF vs. the other timing hooks.

Getting the frame lifecycle right means knowing what is and isn't frame aligned:

The classic pre rAF mistake, for animation, fails because a 16 ms timer and a 16.7 ms VSync interval beat against each other: some intervals fire twice between frames (wasted work, second write clobbers the first), some fire zero times (visible stutter). rAF exists precisely to eliminate that phase drift: the browser calls you exactly once, at exactly the right point in exactly the frames it will actually render. A bonus: rAF callbacks don't run at all for backgrounded tabs or offscreen iframes in most browsers, so animation work stops when nobody can see it, timers keep burning CPU (albeit throttled).

Where your code sits in the frame changes what it can do.

The same DOM read costs wildly different amounts depending on when in the frame it executes:
Inside a rAF callback, before you've written anything: style and layout from the previous frame are still clean. Reading offsetHeight here is cheap, the value is cached.
Inside the same rAF callback, after you've mutated styles: the same read now forces a synchronous style + layout pass mid frame (Lesson 9's forced synchronous layout). Same API call, 1000 no cost difference in bad cases, qualitative claim, but the mechanism is exactly this.
In a scroll or resize event handler: you're in the input phase, before rAF. Writes here are fine (they'll be picked up by this frame's style/layout), but note that scroll handlers run per frame anyway in modern Chromium, wrapping their body in an extra rAF mostly adds a frame of latency rather than saving work.
In a microtask or setTimeout between frames: any layout triggering read pays for a synchronous pipeline flush if state is dirty, and none of your writes render until the next BeginMainFrame regardless. There is no rendering advantage to doing DOM writes "early", the pipeline runs once per frame over the final state either way.

This is the practical payoff of the lifecycle model: reads belong at the top of the frame (start of rAF, before writes); writes belong after all reads. Lesson 9 weaponizes this into the full read/write batching discipline; here you just need to see why the frame's internal order makes it true.
Common misconception: "requestAnimationFrame runs after the browser paints a frame." It's the opposite, rAF callbacks run at the start of the rendering steps, before style, layout, and paint. That's the entire point: they're your last chance to set up the visual state that this frame will render. Code that needs to run after rendering (e.g., measuring what the user actually saw, marking presentation time) needs rAF followed by a posted task, or, where available, element.requestPaintTime style APIs and the event timing / long animation frame APIs, not a bare rAF.

The double buffered pipeline: latency vs. throughput.

Notice that the full journey, input arrives becomes BeginMainFrame becomes rendering steps becomes commit becomes raster becomes activate becomes submit becomes display at next VSync, spans more than one VSync interval even when nothing is slow. Chromium pipelines the stages: while the compositor rasters and draws frame N, the main thread can already be running frame N+1's rendering steps. Throughput stays at the full refresh rate, but the latency from "you touched the DOM" to "photons" is typically one to two frame intervals at best. Two things follow:
Input to photon latency has a floor you cannot script your way under. Frameworks that promise "instant" feedback are still bound by this pipeline depth.
When you measure with inside a rAF callback, you're timestamping the start of rendering, not display time. The frame you're computing won't be visible until at least the next VSync. For real presentation timing, the Long Animation Frames API (PerformanceLongAnimationFrameTiming) and the event timing API expose the browser's own accounting, use those rather than hand rolled rAF math when precision matters (Lesson 10 leans on this for INP).

The workflow (copy this).

The Frame Conductor's routine: for any per frame work you write or debug, place it deliberately in the lifecycle and verify with the profiler.
Classify the work. Is it (a) a visual update that must land this frame, (b) a measurement of current layout, or (c) deferrable non visual work? becomes (a) goes in rAF, (b) goes at the top of rAF before any writes, (c) goes in requestIdleCallback or a posted task.
Write the canonical loop. Self re registering rAF, timestamp delta driven:

Stop re registering when the animation ends, an idle rAF loop keeps BeginFrames flowing and burns battery even when it changes nothing.
Order within the callback: read, then write. All layout reads before the first style write. If a library forces interleaving, split reads into this frame and writes into a second rAF (accepting one frame of latency), Lesson 9 refines this.
Record a Performance trace of the interaction. In Chrome DevTools Performance panel, find your frames. Check: does (your rAF) sit at the start of each frame's rendering work, followed by Recalculate Style becomes Layout becomes Paint becomes Commit in that order?
Read the frame track. Solid frames at the refresh cadence = healthy. Dropped/partial frames: click one and attribute it, long yellow (scripting) before the rendering steps is Case 1/2; long purple/green (rendering/painting) is Case 2; raster tasks dominating the compositor track is Case 3.
Confirm frame drop behavior is graceful. Artificially inject a long task (e.g., a while loop of 100 ms triggered by a button) mid animation. Timestamp based animation should visibly jump ahead after the stall, not slow down. If it slows down, you have per call stepping hidden somewhere.
Check the idle state. With the animation finished and the page untouched, the Performance trace should show no recurring rAF or rendering work. If frames keep being produced, something is still dirtying state or an rAF loop never stopped.

Produce the artifact.

Build a frame lifecycle observatory: a single HTML file that makes the invisible frame order visible, plus an annotated trace proving you can read it.
Create containing:
A 300 no 300 box animated with a rAF loop that advances by timestamp delta.
Instrumentation that, for one frame per second, logs the intra frame order by timestamping each hook: a pointermove listener, the rAF callback, a queueMicrotask inside rAF, a ResizeObserver on the box, and a requestIdleCallback. Log at each and print the sorted sequence to the page.
A "Jank" button that runs a busy wait of roughly 200 ms.
A readout of achieved fps computed from rAF timestamp deltas over a rolling second.
Predict, in a comment block at the top of the file, the exact order the five hooks will fire within a frame, before running it. Then run it and correct the comment against reality, keeping both prediction and observation.
Record a DevTools Performance trace covering: 2 s of smooth animation becomes one Jank press becomes 2 s of recovery becomes animation stopped becomes 2 s idle.
Produce with three annotated screenshots from the trace:
one healthy frame expanded, with Input becomes Animation Frame Fired becomes Recalculate Style becomes Layout becomes Paint becomes Commit labeled in order;
the janked region, labeled with which case (1/2/3) it is and what the compositor was doing meanwhile (scroll the page during the jank to prove compositor liveness);
the idle region, demonstrating zero rendering work after the loop stopped.

The artifact proves the rung when a reader of your notes can reconstruct the per frame order and the three drop cases without opening this lesson.

Pitfalls.
Animating from timers. setTimeout/setInterval drift against VSync, double fire or zero fire between frames, and keep running in background tabs. Anything visual belongs in rAF.
Stepping per call instead of per elapsed time. each rAF is refresh rate dependent and slows down under jank. Always advance by timestamp delta.
Assuming rAF runs after paint. It runs before the rendering steps. Post render work needs rAF + a posted task, or the long animation frame/event timing APIs.
The immortal rAF loop. A loop that re registers unconditionally keeps the frame pipeline warm forever, measurable battery and CPU cost for zero visual change. Gate re registration on "still animating."
Wrapping scroll handlers in rAF by reflex. Modern scroll/pointermove delivery is already frame aligned; the extra rAF usually just adds a frame of latency. Profile before "optimizing."
Multiple independent rAF loops. Five components each running their own loop still share one frame, fine functionally, but each callback batch runs sequentially and their combined time is what has to fit the budget. Under pressure, consolidate into one scheduler.
Reading layout after writing styles inside the same callback. Forces a synchronous mid frame pipeline flush. Reads first, writes second, always.
Treating a smooth scrolling page as a healthy page. Compositor liveness (Case 1) masks a blocked main thread; clicks and keystrokes are still dead. Verify main thread responsiveness separately.
Measuring "display time" with in rAF. You're measuring render start; presentation is at least a VSync later. Use the purpose built timing APIs for anything user facing.

Terms used.
VSync, the display's fixed cadence refresh signal; the heartbeat frames are timed against.
BeginFrame / BeginMainFrame, Chromium scheduler messages that authorize the compositor (and, when needed, the main thread) to produce a frame; issued only when something is dirty.
Rendering steps ("update the rendering"), the HTML spec defined fixed sequence the main thread runs per frame: input, rAF, style, layout, paint, then commit.
Frame aligned input, coalescing continuous events (mousemove, scroll, etc.) so they're delivered once per frame, just before rAF.
rAF timestamp, the shared DOMHighResTimeStamp passed to every callback in a frame's rAF batch; the frame's start time, the correct basis for animation math.
Commit, the main thread handing its paint output and property trees to the compositor thread; the end of the main thread's involvement in a frame.
Activation / submission, compositor side steps where the newly committed tree becomes the drawn tree and the resulting frame is sent to the GPU process.
Dropped frame, a VSync interval for which no new frame reaches the display; the previous image is shown again. Distinct from a missed main thread frame, which the compositor can paper over.
requestIdleCallback, a hook that runs after rendering, only in leftover frame time, for deferrable work.
Pipelining, overlapping stages of consecutive frames across threads; buys throughput at the cost of one plus frames of input latency.

Going deeper.
"Inside look at modern web browser, part 4" (Mariko Kosaka, Chrome developers blog), the canonical illustrated walkthrough of input, compositing, and why the compositor thread keeps scrolling alive.
HTML Living Standard, "Update the rendering" (WHATWG, Event loops section), the normative ordering of the per frame steps, including exactly where rAF, ResizeObserver, and IntersectionObserver sit.
Chromium RenderingNG architecture docs (chromium.org, "RenderingNG" and "Life of a frame" style deep dives by Chris Harrelson et al.), the real names and thread boundaries: BeginFrame, commit, activation, submission.
web.dev, "Rendering performance" (Paul Lewis's pixel pipeline material), the applied frame budget framing this whole guide builds on.
Jake Archibald, "In the loop" (JSConf.Asia 2018 talk), the best visual explanation ever given of tasks, microtasks, and where rAF fits in the event loop; directly covers the rAF before render ordering.
Chrome DevTools Performance panel docs (developer.chrome.com), how to read the frames track and attribute dropped frames, plus the Long Animation Frames API for production grade frame accounting.

Check yourself.
In what order do these run within a single frame: style recalc, rAF callbacks, layout, input handlers, paint, commit?
Why does every rAF callback in a frame receive the same timestamp, and why must animations advance by timestamp delta rather than by a fixed step per call?
The main thread is stuck in a 500 ms task. What can the user still do smoothly, why, and what will they see if they do a lot of it?
Your animation stutters, then visibly slows down rather than jumping ahead after each stutter. What coding mistake does that symptom pinpoint?
Why does a completely static page consume almost no rendering resources, mechanically, what message is never sent?

Answers
Input handlers becomes rAF callbacks becomes style recalc becomes layout (with ResizeObserver delivery looped after it) becomes paint becomes commit. rAF is before rendering, not after; commit ends the main thread's part.
The timestamp is the frame's start time on the document timeline, shared by the whole batch so all animations in a frame compute against one coherent moment. Delta based math makes motion independent of refresh rate (60 vs 120 Hz) and self correcting across dropped frames, a missed frame just produces a larger delta and the animation jumps to where it should be.
Scrolling (and any compositor driven transform/opacity animations) stays smooth, because the compositor thread owns a committed copy of the layer/property trees and can draw without the main thread. Scroll far enough and they'll hit checkerboarding/blank tiles where nothing was rastered; clicks and typing stay dead until the task finishes.
Per call stepping, advancing a fixed amount per rAF invocation instead of by elapsed time. Under jank, fewer callbacks run per second, so fixed step animation covers less distance per second and decelerates.
BeginFrame (and hence BeginMainFrame) is only issued when something is dirty, pending input, a running animation, or invalidated state. With nothing dirty, the scheduler sends nothing, and no pipeline stage runs. Frames are produced on demand, not on a free running loop.

TL;DR.
The display's VSync drives a scheduler that issues BeginFrame messages, frames are produced on demand, only when state is dirty; a static page renders nothing.
The main thread frame runs a fixed program: input becomes rAF becomes style becomes layout becomes paint becomes commit, and after commit the main thread is done; compositor and GPU finish the frame.
Continuous input (mousemove, scroll) is coalesced to once per frame, delivered just before rAF.
All rAF callbacks in a frame share one timestamp (frame start); animate by timestamp delta so motion survives refresh rate differences and dropped frames.
rAF runs before rendering, not after, it's your last write window for the frame being produced.
A frame can drop in three places: main thread blocked (compositor still scrolls/animates over stale content), rendering steps over budget, or raster/GPU late, DevTools attributes each differently.
Missed frames are gone, never replayed; rAF fires once per rendered frame, making it an honest fps probe.
Reads at the top of the rAF callback are cheap; reads after writes force a mid frame layout flush.
The pipeline is multi frame deep: input to photon latency is 1 2+ VSync intervals even when everything is fast; in rAF measures render start, not display.
Stop rAF loops when animation ends, an idle loop keeps the whole frame pipeline running for nothing.


Part 12. Layout Paint Composite Triggers.

What Triggers Layout, Paint, or Composite.
Every CSS property change enters the pipeline at a specific stage, learn to classify changes as layout, paint, or composite only, and to spot the JS reads that force the pipeline to run early.

Tier: 8/10 Trigger Tracker Lesson handle:

Intuition.

Picture the pipeline as an assembly line in a car factory: chassis welding (layout), paint booth (paint), final assembly (composite). A defect report doesn't always send the car back to the start of the line. If the paint is scratched, you re run the paint booth and final assembly, the chassis is fine. If a wheel is the wrong size, you're back at the welding station, and everything downstream re runs, because paint and assembly depended on the geometry you just changed.

CSS property changes work exactly like defect reports. Each property has an entry point into the pipeline, and the browser must re run that stage and every stage after it. Change width and you've filed a chassis defect: layout, then paint, then composite. Change and you've filed a paint defect: paint, then composite, layout is untouched. Change transform on a composited element and you've filed a final assembly note: the compositor repositions an existing texture. No welding, no paint booth, often no main thread at all.

That's the whole lesson in one image. The rest is learning which properties map to which entry point, why the two famous cheap ones (transform, opacity) are cheap, and the trap on the other side of the ledger: JavaScript reads that don't change anything but still force the browser to run layout early, right in the middle of your script.

What's actually happening.

The three entry points.

By rung 7 you know the frame lifecycle: input becomes rAF becomes style becomes layout becomes paint becomes commit becomes raster becomes composite. When you mutate a style, the browser doesn't blindly re run the whole thing. During style recalc it diffs old and new computed style and classifies the change: does it affect geometry, only appearance, or only compositor updatable properties? That classification decides which dirty bits get set, and the dirty bits decide which stages run on the next frame.

1. Layout triggering properties (the expensive lane). Anything that can change the size or position of a box: width, height, padding, margin, top/left/right/bottom on positioned elements, display, position, float, flex and grid properties, overflow, plus structural changes that add or remove boxes: DOM insertion/removal, text content changes, class toggles that swap display values. These mark the layout tree dirty. On the next frame the browser re runs layout for the affected subtree, and remember from rung 4 that geometry cascades: a width change on a parent can resize every descendant, and a height change pushes every following sibling down through the containing block chain. After layout, paint must re record for anything whose geometry moved, raster must redo the invalidated tiles, and the compositor reassembles. You pay for the whole line.

2. Paint triggering properties (the middle lane). Anything that changes how a box looks without changing where it is or how big it is: color, outline, visibility. These skip layout entirely, the fragment tree from rung 4 is still valid, but paint must re record display items for the invalidated region, and raster must redo the tiles that region touches. Cheaper than layout, but rasterization is real work: a full viewport background change re rasters a lot of pixels, and on low end devices paint plus raster is frequently the dominant frame cost. Note the classic gotcha pair: is a paint lane change (the box still occupies space; it's just not drawn), while is a layout lane change (the box leaves the tree and everything reflows around the hole).

3. Composite only properties (the fast lane). A small set of properties can, under the right conditions, be handled entirely by the compositor thread: primarily transform and opacity, and in modern Chromium also filter and, the compositable set has slowly grown over the years, so treat the exact roster as engine and version dependent; transform and opacity are the two you can rely on across all major engines. When one of these changes on content that already lives on its own composited layer, nothing about the layer's contents changed, the rastered texture is still perfectly valid. The compositor draws the same texture at a new position, scale, rotation, or opacity by updating the property tree values from rung 5. No layout, no paint, no re raster. And for declarative animations (CSS animations/transitions and compositable Web Animations), the animation itself is ticked on the compositor thread, which is why a transform animation keeps running smoothly while the main thread is blocked by a long task, the same mechanism that kept scrolling alive in rung 6.

Caption: classify a property change by the first pipeline stage it dirties, that stage and everything after it re run; everything before it is skipped.

Why transform and opacity are special.

It's worth being precise about why these two get the fast lane, because the reason predicts edge cases.

They don't affect layout by design. A CSS transform is applied after layout, as a purely visual mapping. A element still occupies its original layout box; siblings don't move. That's a spec level guarantee, and it's exactly what makes the fast lane possible: the browser knows, without checking anything, that no other element's geometry can change.

They don't affect the layer's pixels. Moving or fading a texture doesn't change what's in the texture. Rotating a bitmap, scaling it, blending it at 40% alpha, these are texture sampling operations a GPU does natively, per frame, almost for free. Contrast: the pixels themselves are different, so the texture must be re rasterized.

They live in the property trees. From rung 5: RenderingNG factors transforms and effects out of the layer contents into transform and effect property trees. A compositor driven transform change is a node value update in the transform tree, the display lists, the rastered tiles, and the layer assignments all stay valid.

The fine print, which separates a Trigger Tracker from someone who memorized "transform is free":
The fast lane requires a composited layer. If the element isn't already promoted, the first change may trigger paint work to create the layer (and memory to back its texture). This is why exists, it asks for promotion before the animation starts, so frame one is already cheap. Rung 9 covers when that's worth the memory.
Scale doesn't re raster by default. A texture rastered at 1x and displayed at is the same texture stretched, which is why scaled up composited text looks blurry mid animation. Engines may re raster at the new scale when the animation settles. If you've seen text sharpen a beat after a zoom finishes, that's what you watched.
Compositor ticking is for declarative animations. If you drive transform from JavaScript each frame ( inside rAF), you still avoid layout and paint, but every update takes the main thread path through style recalc and commit, so a blocked main thread freezes your JS driven animation while a CSS transition would have kept going.
A property being compositable doesn't mean a given animation composites. Engines fall back to the main thread in specific situations (for example, certain size dependent transform animations on elements whose layout size the compositor can't reason about). Chrome DevTools flags non composited animations in the Performance and Animations panels, trust the tooling over the rule of thumb.
Common misconception: "Animating top/left and animating translate look identical, so they cost the same." They produce the same visual motion but enter the pipeline at opposite ends. top/left are layout properties: every frame re runs layout (position changes can cascade, and even when they don't, layout must run to prove it), then paint, then raster. translate is a composite lane property: the compositor slides an existing texture, and with a CSS transition it doesn't even need the main thread per frame. Same pixels on screen, wildly different work to get there. The same trap applies to animating width/height instead of, and instead of an opacity crossfade between two pre rendered shadows.

The reference table.

Caption: the lane determines the bill, layout pays for five stages, paint for four, composite for one, and only the composite lane works while the main thread is blocked.

One honest caveat on tables like this: the old csstriggers.com reference codified per property, per engine behavior, but it's no longer maintained and engines have changed since (Blink in particular overhauled paint and compositing under RenderingNG). Use the reasoning, "does this property affect geometry? pixels? neither?", rather than memorizing a frozen list, and verify surprising cases in DevTools.

Forced synchronous layout: when a read becomes a trigger.

Everything above is about writes. The nastier half of this rung is that certain reads trigger pipeline work too.

Normally the browser is lazy: you set and it just records "layout is dirty", the actual layout runs later, once, at the next frame's layout phase, batched with every other pending change. This batching is a huge win: a hundred style writes cost one layout.

But layout dependent getters break the laziness. When your script asks a question whose answer depends on geometry, offsetWidth, offsetHeight, offsetTop, clientWidth, clientHeight, scrollTop, scrollHeight, getBoundingClientRect, getComputedStyle for layout dependent properties, innerText (which needs layout to know what's rendered), focus adjacent scrolling APIs, the browser faces a choice: return a possibly stale answer, or compute the truth right now. The spec effectively requires the truth. So if layout is dirty at that moment, the browser runs style recalc and layout synchronously, inside your JavaScript, before the getter returns. This is forced synchronous layout (DevTools may also call it forced reflow).

The crucial subtlety: the read is only expensive if layout is dirty. Reading offsetWidth on a clean tree is a cheap lookup of already computed geometry. The cost appears when a write happens before the read in the same task:

And the catastrophic version is the loop, layout thrashing, where alternating writes and reads force a fresh synchronous layout on every iteration:

Caption: a geometry read after a style write yanks style and layout forward into the middle of your script, and in a write read loop, you pay that toll every single iteration.

The fix is a scheduling discipline, not an API: batch reads, then batch writes. Read all the geometry you need first (tree is clean, reads are cheap), then do all your writes (each just marks dirty; the one real layout happens at the frame boundary). Rung 9 turns this into a full surgical practice, this rung's job is that you can see the trigger.

Two more read side notes worth having in your head:
getComputedStyle doesn't always force layout, asking for color on a clean tree is cheap, but asking for layout dependent values (used values of width, top, etc.) when style or layout is dirty forces the work. When in doubt, treat it as a geometry read.
Forced layout inside a rAF callback is particularly wasteful: the layout phase was about to run anyway, milliseconds later. You paid for an extra layout to learn something you could have read at the top of the callback (before any writes) or in the previous frame.

Seeing the classification in DevTools.

You never have to guess which lane a change took, Chrome DevTools shows you.
Performance panel: record while the change happens. Purple blocks are and Layout; green are Paint and compositing related raster work. A composite only animation shows a nearly empty main thread track while frames keep shipping. A forced synchronous layout appears as a Layout block inside a JavaScript task, flagged with a warning triangle and a link to the line of code that forced it.
Rendering tab becomes Paint flashing: repaints flash green. Animate transform on a composited layer and nothing flashes; animate and the element strobes on every frame.
Layers panel / Animations panel: confirm whether an element actually got its own composited layer and whether an animation is running on the compositor or fell back to the main thread.

This closes the loop with the rung 1 skill of reading a frame: now you can look at a trace and say not just "layout ran" but "layout ran because this property changed / this read forced it."

The workflow (copy this).

When you're about to change a style, or when a trace shows unexpected pipeline work, run this classification:
Name the property (or the read). Be exact: top and translateY are different answers. If it's a JS API, decide whether it's a write or a geometry read.
Ask the geometry question. Could this change any box's size or position, including line boxes (font/text properties) and other elements (display, floats, DOM structure)? If yes: layout lane. Budget for style becomes layout becomes paint becomes raster, and expect cascade cost proportional to the affected subtree.
Ask the pixels question. If geometry is safe, does it change what pixels look like inside the box? If yes: paint lane. Cost scales with invalidated area, a button hover is nothing, a full screen gradient is not.
Check for the fast lane. Is it transform/opacity (or another engine compositable property)? Is the element on a composited layer, or promotable with ahead of time? Is the animation declarative (CSS/WAAPI) so the compositor can tick it? All yes: composite lane, this change survives a busy main thread.
If it's animated, prefer re expressing it in the fast lane. Motion becomes instead of top/left/width/height. Fades and reveals becomes opacity. Shadow "growth" on hover becomes crossfade a pseudo element's opacity instead of animating.
If it's a read, check what precedes it. Any style/DOM write earlier in the same task means this read forces synchronous layout. Restructure to read first write second, or hoist the read to the top of the rAF callback.
Verify, don't trust. Record a Performance trace: confirm the lanes you predicted are the lanes you see, and check for forced reflow warnings. Prediction becomes trace becomes confirmation is the whole rung.

Produce the artifact.

Build a three lane trigger demo and a filled in classification table, the artifact proves you can both predict and verify lanes.
Create with three identical 200 no 200 boxes side by side, each animated by a different mechanism on a 1s loop (CSS animations, ):
Box A animates (position it relative).
Box B animates between two colors.
Box C animates.
Add a button that runs a deliberately blocking while loop for 2 seconds on the main thread. Predict in writing, before you run it: which boxes freeze during the block?
Open DevTools becomes Performance, record 3 seconds covering the block. For each box, note in a table: stages visible on the main thread flame chart (Layout? Paint? neither?), whether paint flashing (Rendering tab) flashes it, and whether it kept animating during the block. Expected shape: A shows per frame Layout+Paint and freezes; B shows per frame Paint and freezes; C shows an idle main thread and keeps moving.
Now add the forced layout exhibit: a fourth button running a loop that, for 50 child divs, sets style.width from container.offsetWidth (the thrashing pattern from this lesson). Record it, screenshot the repeated purple Layout blocks with forced reflow warnings inside the task, then fix it (read once before the loop) and record again, one Layout block instead of 50.
Commit the HTML file plus a short LANES.md containing your prediction table, the observed results, and both trace screenshots. If any observation contradicted a prediction, write one sentence on why, that sentence is usually the most valuable line in the artifact.

You've earned the rung when your predictions match the traces before you run them.

Pitfalls.
Animating layout properties because they're familiar. top/left/width/height/margin animations run the full line every frame. Nearly all motion can be re expressed as transform; nearly all fading as opacity. The exceptions (true reflow animations, like an accordion that must push content) deserve deliberate treatment, rung 9's territory, not a shrug.
Assuming a read is free because it "doesn't change anything." offsetWidth after a write is a synchronous style recalc plus layout. The write set the trap; the read springs it.
Interleaving reads and writes in a loop. The single most common real world jank bug. One forced layout per iteration turns a 2ms task into a long task. Reads first, writes second.
Treating and as interchangeable. One is a paint lane toggle that preserves geometry; the other reflows the whole neighborhood. Choose by which lane you can afford.
Trusting "transform is free" without checking compositing. An unpromoted element pays promotion cost on the first frame; some animations fall back to the main thread; JS driven transforms still need the main thread every frame. The Performance and Animations panels tell you what actually happened.
Memorizing a property list instead of the reasoning. Engines evolve, the compositable set has grown, paint invalidation has gotten smarter. "Geometry? Pixels? Neither?" transfers across engines and versions; a memorized table from an unmaintained site does not.
Forgetting that paint lane changes still cost raster. "It skips layout" is not "it's free." A large blurred animating every frame can be slower than a small layout.

Terms used.
Layout triggering property, a property whose change can alter box size or position, dirtying layout and forcing every later stage to re run.
Paint triggering property, a property that changes drawn pixels but not geometry; skips layout, re runs paint and raster for the invalidated region.
Composite only property, a property (canonically transform, opacity) the compositor can apply to existing rastered textures without main thread layout or paint.
Forced synchronous layout (forced reflow), style recalc + layout executed immediately inside a script, because a geometry read was issued while layout was dirty.
Layout thrashing, alternating writes and geometry reads in a loop, forcing a fresh synchronous layout per iteration.
Layer promotion, giving an element its own composited layer (its own texture) so composite lane changes can bypass paint; requestable ahead of time via.
Compositor driven animation, a declarative animation of compositable properties ticked on the compositor thread, immune to main thread blocking.
Paint invalidation, marking the region of a layer whose display items must be re recorded and re rasterized after a paint lane change.

Going deeper.
web.dev, "Rendering performance" and its companion pages "Stick to compositor only properties and manage layer count" and "Avoid large, complex layouts and layout thrashing" (Paul Lewis), the canonical articulation of the three lane model and the read/write discipline.
Paul Irish, "What forces layout / reflow" (GitHub gist), the community maintained catalog of every DOM API known to force synchronous layout; the practical companion to this lesson's read trigger section.
Chrome team, "Inside look at modern web browser" part 3, 4 (Mariko Kosaka), where the pipeline stage skipping model and the compositor's independence are laid out with the original illustrations.
Chromium RenderingNG architecture docs (developer.chrome.com, Chris Harrelson et al.), property trees, paint invalidation, and why composite lane updates are value changes in the transform/effect trees.
web.dev, "Animations and performance" / MDN "CSS and JavaScript animation performance", the declarative vs JS driven animation distinction and compositor fallback cases.
csstriggers.com (archived), historically the per property lookup table; useful to know it existed and why per engine tables go stale.

Check yourself.
A teammate animates a card's entrance with. Which pipeline stages run every frame, and what one line change moves the animation to the fast lane? What condition must the element meet for the fast lane to fully apply?
Why can the compositor apply a transform change without re rasterizing, but not a change? Answer in terms of what a layer's texture contains.
This code runs in a click handler, where exactly does forced synchronous layout occur, why, and how would you restructure it?
vs: which lane does each enter, and why does the difference follow directly from the geometry question?
During a 2 second main thread block, a CSS transform transition keeps animating but your rAF driven transform loop freezes, despite both animating the same composite lane property. Explain the mechanism.

Answers
is a layout property: style becomes layout becomes paint becomes raster becomes composite run every frame, with layout potentially cascading to siblings. Change it to. For the full fast lane the element must be on a composited layer (already promoted, or promoted ahead of time with ) and the animation should be declarative (CSS transition/animation) so the compositor can tick it.
A composited layer's texture is a rastered bitmap of the layer's contents. transform changes where/how that bitmap is drawn, position, scale, rotation are texture sampling operations on unchanged pixels, expressed as transform tree value updates. changes the pixels inside the bitmap, so the display list must be re recorded and the tiles re rasterized before the compositor has anything valid to draw.
The classList.add write dirties style/layout. offsetHeight is a geometry read; since layout is dirty, the browser must run style recalc + layout synchronously inside the handler before returning the value, that's the forced layout. Restructure read first write second: read offsetHeight before adding the class if the pre change height is what you need, or defer the reads/writes so all reads happen against a clean tree (e.g., read at the top of a rAF callback, then write).
keeps the box in the layout tree at full size, geometry is unchanged, so it's a paint lane change (the box simply isn't drawn). removes the box from the layout tree, so surrounding content reflows, the geometry question ("could any box's size or position change?") answers yes, putting it in the layout lane.
The CSS transition is a declarative animation of a compositable property, so it's ticked on the compositor thread, which is not blocked. The rAF loop needs the main thread to execute JavaScript each frame to compute and set the new transform; with the main thread blocked, no callbacks run, so no new values are produced, even though each individual update, when it does run, avoids layout and paint.

TL;DR.
Every property change enters the pipeline at one stage and re runs that stage plus everything after it: layout lane (geometry) paint lane (pixels) composite lane (neither).
Layout lane: width, height, margin, font/text properties, DOM structure, full line, cascade risk through containing blocks.
Paint lane: color, background, visibility, skips layout, still pays paint + raster proportional to invalidated area.
Composite lane: transform and opacity (plus engine dependent extras like filter) on a composited layer, a property tree value update; no layout, no paint, no raster.
Declarative composite lane animations tick on the compositor thread and survive a blocked main thread; JS driven ones don't, even for the same property.
The fast lane needs a composited layer, promotion may cost paint and memory up front ( moves that cost before the animation).
Geometry reads (offsetWidth, getBoundingClientRect.) force synchronous style + layout if anything dirtied layout earlier in the task.
Write then read in a loop = layout thrashing: one forced layout per iteration. Fix: batch all reads before all writes.
is paint lane; is layout lane, not interchangeable.
Don't memorize property tables; reason "geometry? pixels? neither?" and verify with a Performance trace (forced reflow warnings, paint flashing, Layers/Animations panels).


Part 13. Thrashing And Escape Hatches.

Thrashing, Forced Sync Layout, and the Escape Hatches.
Learn to spot read write thrashing that forces layout mid JavaScript, fix it by batching, and deliberately skip pipeline work with will change, transform animation, containment, and content visibility.

Tier: 9/10 Jank Surgeon Lesson handle:

Intuition.

Imagine a construction site with one foreman (the main thread) and a blueprint that gets redrawn every time anyone moves a wall. The normal rhythm is sane: all the wall moving happens during the day, and the blueprint is redrawn once, at closing time, before the nightly photo of the building (the frame).

Now a contractor shows up with a clipboard and a bad habit. He moves a wall, then immediately asks the foreman, "How wide is the hallway now?" The foreman can't answer from the stale blueprint, a wall just moved, so he stops everything and redraws the entire blueprint on the spot. The contractor nods, moves another wall, and asks again. Another full redraw. He does this forty times in a row. The blueprint that should have been drawn once at closing time gets drawn forty times during the day, and the nightly photo is late. That's layout thrashing: interleaved writes (move a wall) and reads (how wide is it now?) that each force a full synchronous layout the browser was planning to do once, later, for free.

The escape hatches are three ways to stop asking the foreman dumb questions or to shrink his blueprint:
Batch your questions, do all the reads first, then all the writes, so the blueprint is redrawn at most once (fix the thrashing).
Move the work off the foreman's desk, animate with transform and opacity so the compositor thread does it, and use to arrange that ahead of time (skip layout and paint entirely).
Shrink the blueprint, contain and tell the browser "changes inside this box can't affect anything outside it," so redraws stay local instead of site wide (make the work that remains cheaper).

What's actually happening.

The deferred layout contract.

By default, the rendering pipeline is lazy in a specific, beneficial way. When your JavaScript mutates the DOM or styles, appendChild, the browser does not recalculate styles or run layout right then. It marks the affected nodes dirty and keeps running your script. The plan is: let the script finish, and when the next frame's rendering phase arrives (after requestAnimationFrame callbacks, in the style becomes layout becomes paint sequence you learned in Lesson 7), do style recalc and layout once, covering all the mutations in one pass.

This is a great deal. A loop that mutates 500 elements costs one layout, not 500. The dirty bits accumulate; the pipeline settles the bill once per frame.

Forced synchronous layout: cashing the check early.

The deal breaks when your script asks a question whose answer depends on up to date geometry while dirty bits are outstanding. Properties and methods like:
offsetTop, offsetLeft, offsetWidth, offsetHeight
clientWidth, clientHeight, scrollTop, scrollHeight (reading them; and writing scrollTop both scrolls and needs layout)
getBoundingClientRect, when the styles you read depend on layout (and computed style reads generally force at least a style recalc when styles are dirty), reading innerText (which is layout aware, unlike textContent)

These are layout forcing reads. The browser cannot legally return a stale answer, the spec says these reflect current geometry, so if layout is dirty, it must run style recalc and layout right now, synchronously, in the middle of your JavaScript. That's forced synchronous layout (FSL). In the Chrome DevTools Performance panel it shows up as a purple Layout block inside a scripting block, often flagged with a warning that reads roughly "Forced reflow is a likely performance bottleneck."

One FSL per frame is usually survivable, it's the same layout you'd have paid at frame's end, just moved earlier. (Not always identical in cost: if you force layout, then mutate again, the end of frame layout still happens too, you paid twice.)

Layout thrashing: FSL in a loop.

The catastrophe is the loop:

Walk the machine through iteration by iteration. Iteration 1 reads offsetHeight; layout is clean (or gets forced once); fine. Then it writes style.height, layout is now dirty. Iteration 2 reads offsetHeight on the next item, but layout is dirty from the previous write, and the browser can't know the previous write didn't affect this element (in general it can affect it, heights cascade). Forced layout. Write again. Dirty again. Iteration 3: forced layout. With N items you pay up to N synchronous layouts inside one task, each of which can be a substantial walk of the layout tree. This is layout thrashing (Chrome's docs also call the individual event a forced reflow).

Every write then read pair inside one task forces a fresh synchronous layout; reads then writes collapses the whole loop to at most one.

The fix: separate read and write phases.

Because layout forcing reads are only expensive when layout is dirty, the fix is ordering, not avoidance:

The first read may force one layout (if something earlier dirtied it); every subsequent read is free because nothing dirtied layout in between. All writes then accumulate into a single end of frame layout. Same work requested, N no less layout performed.

Two structural upgrades of the same idea:
Phase discipline inside a frame: do reads at the top of your requestAnimationFrame callback (layout is typically clean from the previous frame), then writes after. Libraries like Wilson Page's fastdom institutionalize this, and queue callbacks into separate read and write phases per frame, but the pattern is trivial to hand roll and the discipline matters more than the library.
Cross component discipline: thrashing is often emergent, component A writes in its update, component B reads in its update, and the framework interleaves them. This is why frameworks batch DOM writes (React commits mutations together) and why ResizeObserver and IntersectionObserver exist: they deliver geometry to you at a defined point in the frame lifecycle instead of you polling getBoundingClientRect at random times. Prefer observers over polling reads wherever the question is "did size/visibility change?"

One more subtlety worth owning at this rung: not every read forces layout, and not every forced layout is a bug. Reading offsetWidth once, at the start of an interaction, to decide an animation's target, that's one cheap, clean state read. The pathology requires dirty layout at read time, which requires an earlier write in the same task. When DevTools flags a forced reflow, the question is always "what wrote before this read?"

Escape hatch 1: compositor driven animation and.

Batching fixes the pattern of work. The next hatch removes categories of work entirely, using what you built in Lessons 5 6 and 8: composited layers and the compositor thread.

Recall the classification from Lesson 8: transform and opacity changes on content that has its own composited layer can be applied by the compositor thread, no style recalc on your subtree's geometry, no layout, no paint, no main thread involvement per frame. A CSS transition/animation of transform on a promoted layer keeps running at full frame rate even while the main thread is blocked by a long task. That's not an optimization of pipeline work; it's an exemption from it.

is how you arrange the exemption deliberately:
(or opacity) is a hint that this element is about to be animated. Browsers typically respond by promoting the element to its own composited layer ahead of time, so the first animation frame doesn't stall on layer creation, rasterization of the new layer's content, and texture upload.
It also has a side effect you must know: like transform itself, makes the element a containing block for fixed/absolute descendants and creates a stacking context. Adding it can change layout and stacking behavior, not just performance. (This bites people whose descendant elements suddenly stop being viewport fixed.)

The costs, which are real:
Memory. Every composited layer is backed by GPU textures. Promote a full screen element on a phone and you've allocated a screen sized buffer (times device pixel ratio squared). Promote hundreds, the classic "" crime, and you get layer explosion: memory pressure, slower compositing, and sometimes worse performance than no promotion at all.
Staleness. left permanently on elements that rarely animate wastes memory permanently. The web.dev / MDN guidance is consistent: apply it shortly before the animation (e.g., on hover of the parent, on mousedown, on the state change that precedes motion), remove it when the animation ends (transitionend / animationend), and treat it as a last resort tuning knob, not a default sprinkle.
No rescue for the wrong properties. doesn't make width animation cheap. Width is a layout property; it will run layout every frame on the main thread no matter what you hint. The escape hatch is changing which property you animate, animate instead of width, instead of top, and accepting the visual tradeoffs (scale stretches content; the FLIP technique, First, Last, Invert, Play, exists precisely to fake layout quality motion using only transforms).

A final trick in this family: as a promotion hack predates. Prefer, it states intent, and the old hack has the same containing block/stacking side effects with less clarity.

Escape hatch 2: CSS containment, shrinking the blast radius.

Batching and compositing address when and where work runs. Containment addresses how much work there is, by giving the browser guarantees it cannot infer on its own.

Normally, the engine must assume the worst: a change inside any element might affect layout anywhere (heights cascade upward, floats escape, margins collapse through boundaries) and painting might overflow the box. The contain property lets you promise otherwise, per element:

The payoff shows up exactly where Lessons 3 4 said the cost lives: invalidation scope. With on each card in a 1,000 card feed, mutating one card's contents dirties that card's subtree; style recalc and layout stop at the containment boundary instead of the engine having to prove the change didn't leak. You've turned a page sized problem into a card sized one.

Be honest about the caveat: on a well structured page, engines already scope invalidation aggressively (Lesson 3), so containment's win is largest when (a) subtrees are big, (b) mutations are frequent, and (c) the layout mode would otherwise let changes propagate (e.g., normal flow where heights chain upward). Measure before and after; containment is a guarantee you're giving, and in particular changes rendering if your assumption is wrong.

Escape hatch 3, don't render what's offscreen.

is containment's power application. Applied to a section, it tells the browser: if this element is offscreen, skip rendering its contents entirely, no style recalc for descendants, no layout of the subtree, no paint. The element still exists (find in page and accessibility still work; the browser keeps enough information for that), but the rendering pipeline treats its interior as "not now."

Under the hood it applies containment for you (layout, style, and paint containment; plus size containment while the content is skipped), and as the element approaches the viewport, the browser renders its contents in time for arrival. For long pages, docs, feeds, settings screens with dozens of sections, the initial render win is exactly proportional to how much of the page is offscreen, which is usually most of it. Chrome's original writeup on web.dev ("content visibility: the new CSS property that boosts your rendering performance") demonstrated multi fold initial rendering improvements on a long HTML page; the precise number depends entirely on the page, so measure yours.

The one thing you must pair with it. While contents are skipped, the element has no natural height (size containment means children can't size it), so it would collapse to zero, making your scrollbar lie and causing layout jumps as sections render in. gives a placeholder size (the auto keyword tells the browser to remember the last actual rendered size and use that once known, falling back to your estimate initially). A decent estimate keeps scrolling honest; the auto keyword makes it self correcting.

Where each hatch applies is a decision, so make it a decision procedure:

Diagnose first, then pick the hatch that matches the shape of the cost: batching for thrashing, transform/will change for animations, containment for wide invalidation, content visibility for offscreen bulk.
Common misconception: "Reading offsetHeight is expensive, so cache it and never read layout properties." Reads are free when layout is clean, the browser just returns the stored value from the last layout. The expense is entirely in reading while layout is dirty, i.e., after a write in the same task. Chasing "never read geometry" leads people to cache values that go stale and to contort code for no gain, while the actual bug, a write upstream of the read, survives. Fix the ordering, not the read.

The workflow (copy this).

A repeatable procedure for a jank complaint on a real page:
Record the jank. DevTools becomes Performance becomes record while reproducing (the scroll, the toggle, the animation). Stop. Find the long frames (red flagged frame blocks / long tasks).
Classify the frame's cost. Zoom into one bad frame. Is the time in yellow (script), purple (style/layout), or green (paint/raster)? Your hatch depends on this.
Hunt for forced reflow. Purple Layout blocks inside a script call stack, with a warning on hover, are FSL. Click the block, DevTools shows the JS stack that forced it. That stack names the guilty read; the guilty write is earlier in the same task.
Fix by phase separation. Restructure the guilty code: hoist all reads above all writes within the task; for per frame code, read at the top of the rAF callback and write after. Re record and confirm the Layout blocks inside scripting are gone and total layout count per frame is ≤ 1.
If the cost is per frame animation work: check what's animating. In the Performance panel, per frame purple means a layout property is animating; per frame green with no purple means a paint property. Re express the animation in transform/opacity (FLIP if it's genuinely a layout change). Add on the state change that precedes the animation; remove it on transitionend.
Verify compositor independence. Re record with "CPU 6x slowdown" or while a deliberate long task runs. A properly composited animation stays smooth. Then open DevTools becomes Layers (or the rendering panel's layer borders) and confirm you promoted a handful of elements, not hundreds.
If the cost is wide recalc/layout from small changes: add to the repeating independent units (cards, list rows, widgets). Re record the same interaction; compare style recalc and layout durations and the count of nodes affected.
If initial render or scroll of a long page is the problem: add to major offscreen sections. Verify scrollbar stability while scrolling fast, and re measure initial render.
Regression proof it. Keep the Performance recording (export the profile) as the before/after evidence, and encode the discipline in code review: no geometry reads after DOM writes in the same task; no permanent; containment on repeated independent units by default.

Produce the artifact.

Build, a single self contained page that demonstrates the disease and all three cures, with numbers you measured yourself.
The patient. Render 1,500 rows, each with a paragraph of text and a colored bar whose width should become 1.2 no its current rendered width on button click.
Mode A, thrash. Button "Resize (thrash)": loop over cards, becomes, interleaved. Wrap the loop in timing and display the duration on the page.
Mode B, batched. Button "Resize (batched)": identical outcome, reads collected first into an array, writes applied second. Same timing display.
Mode C, compositor animation. A panel that slides in. Implement it twice, toggleable: animating left (layout property) vs animating with applied on click and removed on transitionend. Add a "Block main thread" button that runs a 500 ms busy loop, click it mid slide in both modes and record what you see.
Mode D, containment. A checkbox that toggles on every card via a class. A "Mutate one card" button changes one random card's text 60 times over a second. Record a Performance profile with containment off and on; note style recalc + layout totals.
Mode E, content visibility. A checkbox that toggles on all cards. Hard reload with it on and off; compare the initial render frame in the profiler.
The evidence block. At the bottom of the page, a hand written table: your machine, your measured ms for A vs B, what happened to each slide in during the busy loop, and the recalc/layout totals for D on/off. Screenshots of the forced reflow warning (mode A) and the Layers panel (mode C) complete the artifact.

You have proven the rung when your table shows: batched beats thrashed by a large factor that grows with N; the transform slide survives the busy loop while the left slide freezes; and containment/content visibility visibly shrink the purple in your own profiles.

Pitfalls.
Fixing the read instead of the write. DevTools points at the line that reads geometry, so people cache or delete that read. The read is innocent when layout is clean; the fix is moving the writes after it. Treat the FSL warning as "find the upstream write."
Batching within a function but thrashing across the frame. Your component batches beautifully; then the framework runs another component's effect that reads getBoundingClientRect after your writes. Thrashing is a per task property, not a per function one. Frame level read/write phases (rAF top reads, or fastdom style queues) are the durable fix.
as a permanent stylesheet decoration. Left on everything "for performance," it allocates GPU memory forever, and on low RAM devices can make things worse than the disease. Apply before the animation, remove after. If you can't say when it's removed, you've misused it.
Forgetting /transform side effects. Both create a stacking context and act as the containing block for /absolute descendants. If a fixed position tooltip inside starts scrolling with the page after your "pure performance" change, this is why.
Animating a layout property and hinting it. doesn't move height animation off the main thread. Layout properties are structurally main thread work; the only escape is animating a different property (transform) or accepting the per frame layout.
(or strict) on content that sizes itself. The element collapses or clips because you promised its children don't determine its size. Reach for by default; only add size when you're supplying dimensions.
without. Skipped sections have no intrinsic height, so the scrollbar jitters and CLS suffers as sections materialize. Always pair with.
Optimizing without a recording. Every hatch has a cost (memory, changed stacking, sizing promises). Adding them speculatively to a page whose jank is actually a 200 ms JSON parse fixes nothing and adds risk. Profile becomes classify becomes then choose.

Terms used.
Forced synchronous layout (FSL) / forced reflow, layout executed synchronously mid script because a geometry read found layout dirty.
Layout thrashing, repeated FSL caused by interleaved writes and layout forcing reads inside one task.
Layout forcing read, an API (offsetHeight, getBoundingClientRect, etc.) whose return value must reflect current geometry, so it flushes pending layout.
Read/write batching, ordering all geometry reads before all DOM/style writes within a task so layout is flushed at most once.
fastdom, a small library formalizing per frame measure/mutate queues; the pattern matters more than the dependency., a CSS hint that a property is about to animate, typically triggering ahead of time compositor layer promotion; creates a stacking context and (for transform related values) a containing block.
Layer explosion, pathological over promotion of composited layers, costing GPU memory and compositing time.
FLIP, First, Last, Invert, Play: measure start and end states, then fake the transition using only transforms so it runs compositor side.
CSS containment (contain), per element promises (layout, paint, size, style, bundled as content/strict) that fence rendering effects inside the element, letting the engine scope invalidation., skips rendering (style/layout/paint of contents) for offscreen elements while keeping them findable/accessible., placeholder size used while an element's contents are skipped; the auto keyword remembers the last rendered size.

Going deeper.
web.dev, "Avoid large, complex layouts and layout thrashing" (Paul Lewis), the canonical treatment of FSL and read/write batching, part of the Rendering Performance series.
web.dev, "Stick to compositor only properties and manage layer count" (Paul Lewis), transform/opacity animation and the layer explosion warning.
Paul Irish, "What forces layout / reflow" (GitHub gist), the maintained community list of layout forcing APIs; keep it bookmarked.
MDN, the authoritative statement of "last resort, apply before, remove after," plus the stacking context/containing block side effects.
MDN, "CSS containment" and the CSS Containment spec, precise semantics of each contain value.
web.dev, "content visibility: the new CSS property that boosts your rendering performance" (Una Kravets & Vladimir Levin), the original explainer with the long page case study, and the pairing.
Chrome Developers, "Inside look at modern web browser" (part 3 4) and RenderingNG architecture docs, why compositor thread animation survives a blocked main thread, from the source.
David Khourshid & others on FLIP (originating with Paul Lewis's "FLIP your animations"), the technique for layout like motion on the compositor.

Check yourself.
Explain why el.offsetHeight is sometimes free and sometimes triggers a full layout pass. What exactly determines which one you get?
A loop reads getBoundingClientRect then sets style.transform on each of 200 items and profiles fine. A colleague changes transform to style.top and it now janks badly with 200 Layout blocks. Explain both halves: why was the original loop safe, and what did the change break?
You add to a modal to smooth its entrance, and a close button inside it stops sticking to the viewport. Why? And what is the correct lifecycle for that declaration?
What promise are you making with, which two shorthand members does it not include compared to, and why is that omission usually what you want?
Why does require to avoid harming CLS, and what does the auto keyword in add over a bare?

Answers
offsetHeight returns a stored value from the last layout when layout is clean, essentially free. If any prior write in the task dirtied style/layout, the browser must flush: run style recalc and layout synchronously before answering, because the API contract requires current geometry. The determining factor is whether layout is dirty at the moment of the read, i.e., whether a mutation happened earlier in the same task without an intervening flush.
The original loop interleaves reads and writes, but its writes are transform, which (on typical content) doesn't dirty layout, transform is applied after layout, so subsequent getBoundingClientRect calls don't find dirty layout needing a flush for geometry purposes (note getBoundingClientRect reflects transforms, but the engine doesn't need a new layout pass for a transform only change). Switching to top makes each write dirty layout, so every subsequent read forces a synchronous layout: classic thrashing, 200 forced layouts. Fix by batching reads first, or better, go back to transform.
(like transform itself) makes the modal a containing block for fixed position descendants, so the button's fixed now resolves against the modal, not the viewport; it also creates a stacking context. Correct lifecycle: add it on the event that precedes the animation (e.g., when the open state change is initiated), let the entrance run, and remove it on transitionend/animationend so the layer and its memory are reclaimed.
=: you promise the element's internal layout can't affect outside layout (and vice versa), its painting is clipped to its box, and counters/quotes don't leak. Compared to strict it omits size, the promise that the element's size is independent of its children. Omitting size means normal content can still size the box, so content is safe to sprinkle on cards/widgets without supplying explicit dimensions.
While offscreen, the element's contents are skipped and size containment applies, so children can't give it height, without a placeholder it collapses toward zero, the document gets shorter, and sections snapping to real size as they approach the viewport shift everything below them (CLS damage, jumpy scrollbar). supplies the placeholder; the auto keyword additionally tells the browser to remember the actual size from the last time the content was rendered and reuse it when skipping again, so the estimate self corrects after first render instead of staying wrong forever.

TL;DR.
The browser defers style/layout until frame's end; geometry reads (offsetHeight, getBoundingClientRect.) with dirty layout force it now, that's forced synchronous layout.
Write then read in a loop = layout thrashing: up to N synchronous layouts in one task. Fix by ordering: all reads, then all writes (per task, or per frame via rAF top reads / fastdom style queues).
Reads are free when layout is clean; hunt the upstream write, not the read DevTools points at.
transform/opacity on a composited layer animate on the compositor thread, immune to a blocked main thread. Layout properties never get this; re express motion as transforms (FLIP) instead of hinting harder.: apply just before animating, remove after; it costs GPU memory per layer and changes stacking/containing block behavior. Never leave it on everything.
fences invalidation inside independent widgets so small changes stop triggering wide recalc/layout; avoid size/strict unless you supply dimensions.
skips rendering offscreen sections entirely, always paired with to keep the scrollbar and CLS honest.
Order of operations for any jank: profile becomes classify (script/layout/paint) becomes pick the matching hatch becomes re profile. Every hatch has a cost; none is a default.


Part 14. Inp Cls Architect Judgment.

INP, CLS, and Architect Level Judgment.
The two field metrics that punish rendering mistakes, Interaction to Next Paint and Cumulative Layout Shift, decomposed into the exact pipeline stages you now know by name, plus the discipline of making animation, layer, and containment decisions from the model before the profiler confirms them.

Tier: 10/10 Pipeline Architect Lesson handle:

Intuition.

For nine rungs you've been learning how a factory works: the intake dock (parsing), the drafting office (style and layout), the paint shop, the assembly line that runs on its own power supply (the compositor), and the shift whistle that keeps everything on a 16.7 ms cadence.

INP and CLS are the two complaints customers actually file about that factory.
INP is the customer saying: "I pressed the button and nothing visibly happened for ages." That's not one problem, it's delay that could have accumulated at three different stations, and each station has a different fix.
CLS is the customer saying: "I was about to tap something and the whole page lurched." That's the drafting office (layout) re issuing floor plans while people are already walking around the building.

An apprentice hears these complaints and starts poking at random stations. An architect hears the complaint, mentally replays the pipeline, and says "that symptom can only come from stations 2 or 5, and given the handler was long, check station 2 first." That is this rung: the metrics stop being scores you chase and become projections of pipeline behavior onto a number. Once you see them that way, you can predict them from the model, and design so they never regress in the first place.

What's actually happening.

INP: one interaction, three pipeline windows.

Interaction to Next Paint (INP) measures, for each user interaction (clicks/taps, key presses, hovers and plain scrolls don't count), the time from the input event until the next frame the browser actually presents after your event handlers run. The page's reported INP is a near worst case interaction over the page's lifetime (for pages with very many interactions, one of the slowest rather than the single slowest, so one freak outlier doesn't define the page). web.dev's guidance: good is 200 ms or less at the 75th percentile of page loads; above 500 ms is poor.

The crucial architect's move: INP is not one duration. It is three, laid end to end, and each maps onto a different part of the machine you've studied.
Input delay, from the hardware event arriving to your first event handler starting. Rung 1 and 7 territory: the event sits in a queue because the main thread is busy, framework hydration, a third party script, a previous interaction's handler still running. Nothing about your handler matters yet; the pipeline simply hasn't gotten to you.
Processing duration, your event handlers themselves, run to completion (all handlers registered for that interaction). Pure main thread JS: synchronous state updates, VDOM diffs, data munging.
Presentation delay, from the end of your handlers to the next presented frame. This is the entire rendering half of the pipeline from rungs 3, 7: style recalc, layout, paint, commit to the compositor thread, raster, and the frame reaching the screen. Your handler can be fast and INP still terrible, if it dirtied styles on thousands of elements, invalidated document wide layout, or forced a huge repaint, the bill lands here.

One INP number hides three separate pipeline windows, input delay (queueing), processing (your JS), presentation (rendering), and each has a completely different fix.

Why this decomposition earns its keep, each window has its own remedy, and remedies for the wrong window do nothing:
Input delay is fixed by not having long tasks on the main thread when input might arrive: break up long tasks, defer non critical scripts, move computation to workers, avoid hydration monoliths. Optimizing your click handler cannot fix input delay, because the clock ran out before your handler existed.
Processing duration is fixed by doing less synchronously in the handler, and by yielding: do the minimal state change, let a frame present, then finish the rest. (or the older pattern) splits the work so the browser can paint in between. The classic architect's pattern: on click, immediately update the piece of UI the user is staring at (open the panel, toggle the spinner), yield, then do the expensive part.
Presentation delay is fixed with everything from rungs 3, 9: keep the invalidated subtree small, use CSS containment and so off screen work is skipped, avoid dirtying layout when a paint or compositor level change would do, don't rebuild giant DOM subtrees when a targeted mutation suffices. A handler that sets one class on a contained subtree presents fast; a handler that re renders a 5,000 row table does not, no matter how quick the JS was.

One subtlety worth internalizing: the "next paint" that stops the clock does not have to show the final result. If you show an immediate visual acknowledgment (pressed state, spinner, optimistic UI) and defer the heavy work past that paint, INP measures the acknowledgment. This is not cheating, it's exactly what the metric was designed to reward, because perceived responsiveness is the acknowledgment. The interaction felt handled.
Common misconception: "INP is a JavaScript metric, if my event handlers are fast, my INP is fine." No. Two of the three windows have nothing to do with your handler's speed. A page with instant handlers can have terrible INP from input delay (main thread hogged by other tasks when the tap lands) or from presentation delay (the handler triggered enormous style/layout/paint work). Always ask which window is long before touching any code.

CLS: layout shifts are a layout stage event, scored.

Cumulative Layout Shift (CLS) measures visual instability: how much visible content moves around unexpectedly. The mechanics tie directly to rung 4 (Layout):
A layout shift occurs when a visible element changes its start position between two rendered frames. This is, by definition, a layout stage event: something changed the geometry inputs (an image got intrinsic dimensions, a font swapped in with different metrics, an ad iframe arrived, JS inserted a banner), layout ran, and boxes landed in new positions.
Each shift gets a layout shift score = impact fraction no distance fraction. Impact fraction: how much of the viewport was occupied by shifting elements across the two frames. Distance fraction: the greatest distance any shifted element moved, as a fraction of the viewport's largest dimension. Both are viewport relative, which is why the same DOM mistake scores worse on mobile, the shifted element eats more of a small screen.
Shifts within 500 ms of a discrete user input are excluded ("had recent input"), the user asked for the change, so it isn't unexpected. Note that this expected shift window is a CLS concept; it doesn't excuse jank in INP terms.
CLS is not the raw sum over the page's whole life. Shifts are grouped into session windows, a window caps at 5 seconds and closes after a 1 second gap with no shifts, and the page's CLS is the largest window's total. This stops a long lived page from accruing infinite blame, and it means one burst of shifts (the classic late ad pile on) dominates the score. web.dev's guidance: good is 0.1 or less at the 75th percentile; above 0.25 is poor.

Now the pipeline payoff, and it's the single most useful CLS fact you own: only layout stage movement counts. An element moved via transform does not register a layout shift, because its layout box never moved, the compositor drew it elsewhere (rung 8's classification doing metric work). The same visual slide implemented by animating top both janks the main thread and can score CLS; implemented with it does neither. The metric is literally an instrument pointed at the layout stage, so anything you keep out of the layout stage is invisible to it.

From this one fact, the standard CLS defenses all derive instead of being memorized:
Reserve space before content arrives. width/height attributes (or ) on images and video mean the box exists at first layout, so the loaded pixels fill a hole instead of pushing content down. Same for ad slots, embeds, and dynamically injected UI: style the container to its final size up front.
Insert below the fold or in reserved space, never above existing content, unless in direct response to user input (inside the 500 ms window), where the shift is excluded anyway.
Fonts: a swap from fallback to web font changes text metrics, which changes line boxes, which is layout stage movement., preloading the font, and metric compatible fallbacks (, on ) shrink or eliminate the reflow.
Animate with transform/opacity, never with top/left/width/height/margins, for anything that moves while the user watches.

The two metrics are one machine viewed twice.

Lay the pipeline out once and both metrics fall onto it:

INP samples the whole pipeline end to end; CLS is an instrument aimed at exactly one stage, layout, which is why compositor driven movement escapes it entirely.

(For completeness: the third Core Web Vital, LCP, is mostly a loading metric, network, resource priority, rung 2's preload scanner, so it lives upstream of this lesson's territory, though its final act, painting the largest element, is the same paint stage you know.)

RenderingNG as a predictive model, not a trivia set.

Everything from rungs 1, 9 compresses into a mental simulator. Given any proposed change, you can run it forward before writing code:
What does this change dirty? A style? Geometry? Content? DOM structure?
Where does it enter the pipeline? Rung 8's classification: layout property becomes style + layout + paint + composite; paint property (color, shadow) becomes style + paint + composite; transform/opacity on a composited layer becomes composite only, potentially entirely off the main thread.
How big is the invalidated region? One contained card, or the whole document because the change is above everything and geometry cascades through containing blocks (rung 4)?
Which thread carries it? Main thread work competes with input (INP input delay!); compositor work survives a busy main thread (rung 6).
What will the metrics see? Layout movement outside an input window becomes CLS. Any of this happening between a tap and the next frame becomes INP presentation delay.

This is what "architect level judgment" means concretely: the model answers first, the profiler confirms. You still profile, the model tells you what to expect and where to look, and a profiler trace that contradicts the model is how you find out the model (or your understanding of the code) is wrong. What you stop doing is treating the performance panel as a random walk debugger.

Worked example, the model running forward. A designer asks for a notification toast that slides in from the bottom right and pushes the page's floating chat button up so they don't overlap.
Slide in: animate + opacity on the toast. Composite only, compositor thread, invisible to CLS, near zero presentation cost. Give it just before animating (or accept the browser's automatic promotion for the animation), remove it after, rung 9's discipline: promotion has memory cost, so it's a scoped tool, not a sprinkle.
Pushing the chat button: the naive version animates the button's bottom value, layout stage movement every frame, main thread work per frame, and if it isn't tied to an input window it can register layout shifts. The model says no before you build it. Instead: the button also moves by transform, coordinated with the toast. Nothing enters layout at all.
The toast's arrival itself: it's and overlays content rather than inserting into flow, so no other element's layout box moves, CLS never sees it appear.

Every one of those calls was made from the pipeline model, at design time, with zero profiling. That's the rung.

Every visual change routes to one of four cost tiers, composite only, paint, layout in input window, or CLS risking layout, and the routing is decidable from the model before any code exists.

The architect's standing decisions.

Three recurring calls at this level, and how the model settles each:

Animation strategy. Default: everything that moves or fades animates via transform/opacity. Escalate off that default only when the animation genuinely changes layout semantics (an accordion whose expansion must reflow siblings), and then constrain the blast radius: contain the region, or use the FLIP pattern (First Last Invert Play: measure the before/after geometry once, then play the whole visual transition as transforms) so layout runs twice total instead of every frame.

Layer budget. Promotion buys main thread independence and costs memory plus commit/raster overhead per layer (rungs 5, 6). The call: promote the few things that animate frequently or must survive main thread jank (the toast, the sticky header during scroll effects, the drag ghost); don't blanket a component library. If you can't articulate which pipeline stage a promotion is saving, it isn't earning its memory.

Containment strategy. (or variants) and are how you tell the engine its invalidation can stop at a boundary (rung 9). The call: long feeds, off screen sections, and widget boundaries get containment as part of the component's design, not as a post hoc patch, because their entire value is capping presentation delay and recalc scope for every future interaction, including ones you haven't written yet. Remember pairs with precisely to avoid creating CLS: without a placeholder size, elements snapping to real size as they scroll in is layout movement.

Field data closes the loop.

The model predicts; field data verifies at scale. INP and CLS are defined as field metrics, Chrome reports them from real users (CrUX), and lab tools approximate them (Lighthouse's TBT stands in for INP ish responsiveness in the lab, since a lab run has no real interactions). The architect's loop is: design from the model becomes verify locally in the Performance panel (interaction timings, "Layout Shift" records, long tasks) becomes confirm in the field with the PerformanceObserver event/ entry types or the library, with attribution builds telling you which element shifted and which interaction was slow. When field data disagrees with your model, the field is right, usually it's a device class or third party script reality your dev machine hid.

The workflow (copy this).

When a page has a responsiveness or stability complaint, or before it ships:
Get the field number and its attribution. From CrUX / your RUM: is it INP, CLS, or both? For INP, use attribution to get the offending interaction and the split across input delay / processing / presentation. For CLS, get the shifted elements and the largest session window's timing.
Name the window (INP) or the layout trigger (CLS) before opening DevTools. Say it out loud from the model: "input delay becomes something else owns the main thread at tap time"; "presentation becomes the handler dirtied too much"; "CLS at 3 s becomes late arriving media or font swap".
Reproduce in the Performance panel and check the prediction. For INP: find the interaction, read the three sub windows off the trace, find the long task or the wide style/layout/paint blocks. For CLS: enable Layout Shift regions or read the Layout Shift records; identify what changed geometry.
Apply the window matched fix.
Input delay becomes break up / defer / offload the competing long tasks.
Processing becomes do less in the handler; paint an acknowledgment, finish after.
Presentation becomes shrink the invalidated subtree: containment, targeted DOM updates, composite only visual changes.
CLS becomes reserve space (, sized containers, ), move insertions out of flow or below the fold, fix font loading, convert positional animation to transform.
Re verify in the lab, then watch the field percentile move. A fix that helps your machine but not the 75th percentile wasn't the real bottleneck.
Feed the lesson back into design defaults. Every incident should end with a rule ("ad slots get fixed size containers", "list rows ship with ") so the class of regression dies, not the instance.

Produce the artifact.

Build a pipeline verdict memo: one page, written before profiling, then graded against a trace.
Pick a real interactive surface you own (or a public page you know well) with at least: one click driven UI change, one piece of late arriving content (image, ad, or web font), and one animation.
For each of the three, write a prediction from the model alone: which pipeline stages run, on which thread, what INP window would absorb the cost, whether CLS can see it, and what you'd change if the numbers were bad. Commit to specifics ("the accordion click will be presentation heavy because it reflows everything below it; containment on the panel should cap it").
Now open DevTools Performance, record the interaction and the load, and grade every prediction: right, wrong, or right for the wrong reason. Capture the interaction's three sub windows and any Layout Shift records as evidence.
Finish the memo with the deltas: where the model was wrong, why (usually a hidden layout dependency or a third party task), and the corrected rule you'll carry forward.

A memo where every prediction was checked, including the wrong ones, is the proof of this rung. The wrong predictions are the valuable part; they're where your simulator gets patched.

Pitfalls.
Treating INP as a single number to "optimize". Teams shave handler JS while 300 ms of input delay from a hydration long task sits untouched. Decompose first; fix the dominant window.
Optimistically painting nothing. Yielding mid handler without first presenting a visual acknowledgment means the user stares at a dead button while your nicely chunked work runs. Paint the acknowledgment before the yield.
Assuming "no CLS in Lighthouse" means no CLS. Lab loads don't scroll, don't wait for slow fonts on slow networks, and don't get the late ad. CLS is a field metric; judge it from field data and session windows.
Fixing CLS by making things invisible until "ready". Hiding a region then popping it in fully formed avoids shift scores but trades them for a worse LCP/perceived load and can still shift siblings when it appears. Reserve the space instead.
Spraying as a talisman. Unscoped promotion inflates memory and commit cost and can make presentation slower. Promotion is a per element, per reason decision with a removal plan.
Containment as an afterthought. Adding contain to a component whose children intentionally overflow it (tooltips, dropdowns) clips them, containment is a design time boundary decision, not a performance sticker.
Trusting the model over the trace. The model tells you where to look; the trace tells you what happened. When they disagree, the trace wins and the model gets updated, that's the entire feedback loop that makes the model trustworthy.

Terms used.
INP (Interaction to Next Paint), Core Web Vital measuring, per interaction, the time from input to the next presented frame after handlers run; page value is a near worst case interaction.
Input delay, INP window 1: time an input event waits for the main thread before handlers start.
Processing duration, INP window 2: total run time of the interaction's event handlers.
Presentation delay, INP window 3: time from handlers finishing to the next presented frame (style, layout, paint, commit, composite).
CLS (Cumulative Layout Shift), Core Web Vital scoring unexpected movement of visible elements; the largest session window's summed shift scores.
Layout shift score, impact fraction no distance fraction for one shift, both viewport relative.
Session window (CLS), grouping of shifts (max 5 s, closed by a 1 s shift free gap); CLS reports the worst window., API to split a long task, letting the browser render and handle input between chunks.
FLIP, First Last Invert Play: measure start and end geometry once, then run the visible motion as transforms so layout doesn't run per frame., placeholder size for content so skipped elements don't cause shifts when rendered.
CrUX (Chrome UX Report), Chrome's public field data corpus for real user Core Web Vitals.
Attribution (web vitals), the library's build that reports which element/interaction caused a metric value.

Going deeper.
web.dev, "Interaction to Next Paint (INP)" and "Optimize INP", the metric's definition, the three part decomposition, and the yield after acknowledgment patterns, from the Chrome team.
web.dev, "Cumulative Layout Shift (CLS)" and "Optimize CLS", impact/distance fractions, session windowing, and the reserve space playbook.
web.dev, "Evolving CLS" (Chrome Speed Metrics team), why session windows replaced the raw lifetime sum; the best explanation of the windowing rationale.
Chrome Developers, "RenderingNG architecture", the canonical description of the pipeline stages and threads this whole guide's model is built on.
Mariko Kosaka, "Inside look at modern web browser" (parts 3, 4), the renderer process and compositor story behind input delay and presentation.
Paul Lewis, "Rendering performance" (web.dev), the original layout/paint/composite triage this lesson's decision flow descends from.
David Khourshid & others on FLIP; Paul Lewis's original "FLIP your animations", the technique for layout changing animations without per frame layout.
library docs (GitHub, GoogleChrome/web vitals), attribution builds for field diagnosis.

Check yourself.
A click's INP is 600 ms, but the event handler measures 40 ms. Name the two other places the time can hide, and one concrete cause plus one concrete fix for each.
Why does animating a panel with produce zero CLS while animating top can produce nonzero CLS, in terms of pipeline stages?
A shift happens 300 ms after a user taps "load more". Does it count toward CLS? Does the layout work count toward anything else?
What are the two fractions in a layout shift score, what are they relative to, and why does the same bug often score worse on mobile?
You're designing (not debugging) an image carousel with lazy loaded slides and a slide in animation. List the three architect calls you'd make from the model alone and the pipeline reasoning for each.

Answers
Input delay (the main thread was mid long task when the click landed, e.g. hydration or a third party script; fix by breaking up/deferring those tasks or moving work off thread) and presentation delay (the handler dirtied a huge subtree so style/layout/paint took the time; fix by shrinking the invalidated region, containment, targeted DOM updates, composite only changes).
transform on a composited layer is applied at the composite stage, the element's layout box never moves, and CLS only observes layout stage position changes between rendered frames. Animating top changes geometry, so layout runs and the element's start position genuinely moves, which CLS can score (and it costs main thread layout every frame besides).
It does not count toward CLS, shifts within 500 ms of a discrete input are excluded as expected. But the layout work itself still happens on the main thread and lands in that interaction's presentation delay, so it can still hurt INP.
Impact fraction (how much of the viewport the shifting elements occupied across the two frames) no distance fraction (the greatest move distance as a fraction of the viewport's largest dimension). Both are viewport relative, so on a small screen the same element occupies and moves a larger fraction, higher score for the identical DOM mistake.
Example calls: (a) slides move via on the track, composite only, compositor thread, CLS invisible; (b) every slide's image container carries (or width/height) so lazy loads fill pre reserved boxes, nothing enters layout when pixels arrive; (c) off screen slides get containment / with so their style/layout/paint cost is skipped without creating snap in shifts. Bonus: promote the track (or rely on the transform animation's compositing) for the duration of the drag only.

TL;DR.
INP = input delay + processing duration + presentation delay; each window maps to a different pipeline territory (task queue / your JS / style layout paint composite) and has a different fix.
Good INP ≤ 200 ms, good CLS ≤ 0.1, both judged at the 75th percentile of real user loads; both are field metrics, the lab only approximates them.
Fix input delay by killing competing long tasks; processing by paint an acknowledgment then yield; presentation by shrinking the invalidated subtree (containment, composite only changes).
CLS = impact fraction no distance fraction, summed within session windows (≤ 5 s, closed by a 1 s gap); the worst window is the score; shifts within 500 ms of input are excluded.
CLS only sees the layout stage, transform moved content is invisible to it, which is why reserve space + transform animation defeats it by construction.
The standard CLS defenses (sized media, reserved slots, font metric overrides, insert below fold) all derive from "keep unexpected movement out of layout".
Architect discipline: run the RenderingNG model forward at design time, what's dirtied, which stage, which thread, what the metrics will see, then use the profiler to confirm or correct the model, not to wander.
Standing defaults: animate with transform/opacity (FLIP when layout must change), promote layers sparingly and with a removal plan, bake containment into component boundaries.
When field data contradicts your model, the field is right, patch the model, then patch the design defaults so the regression class dies.


Part 15. Debug.

The Browser Rendering Pipeline: Debugging at Staff Level.
A playbook for when bytes stop becoming pixels on time, how the rendering pipeline actually fails, the order you look at things, how you cut the search space in half, and when a staff engineer stops root causing and stabilizes instead.

Debugging this layer is different from debugging logic. A logic bug is deterministic: the function returns the wrong value, you find the branch, you fix it. A rendering bug is a timing bug wearing a costume, the same code that runs fine on your workstation drops frames on a phone, the same handler that's instant on a warm cache blocks for 300 ms on a cold one, the animation that's silk in isolation janks the moment a third party script lands. The pipeline doesn't throw exceptions when it misses its deadline; it just quietly presents late, and the user files the complaint.

So the discipline here is not "find the throw." It's localize the cost to a stage and a thread. Every move below serves that one goal, because once you know the time is in layout on the main thread versus raster on the compositor, the fix is nearly decided. The house rule from Lesson 10 governs everything: the model tells you where to look; the trace tells you what happened; when they disagree, the trace wins and you patch the model.

How this layer fails.

The rendering pipeline has a small number of characteristic failure modes. They are worth memorizing as a taxonomy, because naming the failure mode is 80% of choosing the fix.
Forced synchronous layout (and its plural, layout thrashing). JavaScript reads geometry (offsetHeight, getBoundingClientRect, getComputedStyle where layout dependent) while layout is dirty from an earlier write in the same task, forcing the browser to run style recalc + layout synchronously mid script. In a loop, this is thrashing: up to N synchronous layouts inside one task. Symptom: a long task, purple Layout blocks inside yellow scripting, a "forced reflow" warning.
Wide invalidation. A single change high in the tree, or on a property the engine can't scope, dirties a huge subtree, style recalc or layout walks thousands of nodes for one visual tweak. Symptom: big purple blocks with no forced reflow warning; a small DOM change producing a document sized recalc.
Layer explosion. Over promotion (the crime, or dozens of accidental stacking contexts) allocates GPU memory per layer until compositing itself is slow and memory pressure degrades everything. Symptom: hundreds of layers in the Layers panel, high GPU memory, compositing that's worse than no promotion.
Animating the wrong property. A visual motion implemented with a layout property (top, left, width, height, margin) runs layout every frame on the main thread and freezes the moment the main thread is busy, where the same motion in transform/opacity would ride the compositor thread untouched. Symptom: per frame purple during an animation; the animation stutters under load.
Render blocking and parser blocking resources. A synchronous script freezes the parser; a stylesheet blocks the first render until the CSSOM is built. Symptom: a blank screen or delayed first paint, time in network before any pipeline work.
CLS from unreserved space. Late arriving content (unsized images, swapped web fonts, injected ads/banners) changes geometry inputs after first layout, so boxes land in new positions and visible content lurches. Symptom: Layout Shift records outside any input window; the classic late ad pile on.
INP with the cost in the wrong window. The interaction feels slow but the handler is fast, the time is hiding in input delay (main thread busy when the tap landed) or presentation delay (the handler dirtied too much). Symptom: a big INP number and a small handler duration.
Compositor / raster cost. Large or complex layers (huge blurs, big, enormous images) are cheap on the main thread but expensive to rasterize, so frames drop in green (paint/raster) with a quiet main thread. Symptom: jank with no main thread smoking gun.

The triage sequence, the first fifteen minutes.

Order matters because each step cheaply rules out whole categories, so you never waste a careful recording on the wrong hypothesis.
Name the complaint's shape first, scroll/animation jank, a slow interaction (INP), or a visual lurch (CLS). These three route to different instruments and different pipeline territory. You say the likely stage out loud from the model before opening any tool: "slow click becomes probably presentation delay because the handler rebuilds a big list." This prediction is the thing the trace will confirm or destroy, and having it is what separates investigation from random walking.
Take the free visual read before recording anything. Open the Rendering panel. For jank, turn on Paint flashing and reproduce, if the whole viewport floods green on one keystroke, you've localized to document wide paint invalidation in two seconds. For a lurch, turn on Layout Shift Regions and watch for the blue flash to see which element moved. This costs nothing and often names the culprit before you've set up a single recording.
Record the one interaction, scoped, not the whole session, and classify the bad frame by color. Zoom into the long/red frame and ask the single decisive question: is the time yellow (script), purple (style/layout), or green (paint/raster)? This classification alone eliminates two thirds of the possible fixes. Do this with CPU throttling on, because an unthrottled workstation will show you a clean trace for a bug real users feel, the gap is the bug.
If it's an interaction complaint, split INP into its three windows before touching code. Input delay (time before your handler, someone else owns the main thread), processing (your handler's JS), presentation (style/layout/paint after your handler). The remedy for each is disjoint, and a remedy aimed at the wrong window does nothing, so you must know the window before you act. Read the split off the trace, or off attribution if you're starting from field data.
Only now, drill into the guilty block. Purple inside yellow with a warning becomes forced reflow; click it for the JS stack that forced layout. Big lone purple becomes wide invalidation; find what dirtied so many nodes. Per frame purple during motion becomes an animated layout property. Green with a quiet main thread becomes raster/compositor cost. You are matching the trace to your step 1 prediction; a mismatch means your model of the code is wrong and that's the finding.

The logic of the order: cheap and broad before expensive and narrow. The visual overlay (free) filters before the recording (a minute) filters before the deep drill (several minutes). And the INP window split comes before code reading because it's the one classification that most often sends people fixing the wrong thing entirely.

Localizing the fault, cutting the search space in half.

The whole game is bisection: every move should roughly halve the space of possible causes.
Bisect by pipeline stage via the color of the time. The single most powerful cut in this domain. Script / layout / paint raster / composite are four disjoint territories with disjoint fixes; the frame's dominant color tells you which one, and you've thrown away three quarters of the possibilities in one read.
Bisect by thread. Is the cost on the main thread or the compositor? The definitive test: introduce a deliberate long task (or throttle hard) and watch the symptom. If the animation freezes, it's main thread work (layout/paint property, forced reflow). If it survives smoothly, it's compositor work and your jank is elsewhere. This one experiment separates "animate with transform" fixes from "shrink the invalidation" fixes.
Bisect the DOM by containment. Suspect a wide invalidation? Add (or temporarily ) to a subtree and re record. If the recalc/layout cost collapses, the change was leaking across that boundary and the subtree is your culprit. You've halved the tree by fencing it.
Bisect the write that dirtied layout. For a forced reflow, DevTools points at the read. The read is innocent; the bug is the write earlier in the same task. Bisect the task: comment out or reorder the suspected writes above the read and watch the forced layout warning appear or vanish. The write you can toggle the warning with is the guilty one.
Bisect by turning features off. For CLS or mystery jank in production, disable third party scripts/ads one class at a time (or use a request blocking pattern) and re measure. Late arriving external content is the most common cause of field CLS your local machine never reproduces; removing it and watching the shift disappear is a clean bisection.
Bisect by property. Animation janks? Swap the animated property to transform/opacity and re test. If the jank vanishes, it was a layout/paint property; if it persists, the cost is elsewhere (raster, a giant layer, a competing task) and you've ruled out the property.

The hard bugs, the nightmares and how to corner each.

1. The heisenbug that vanishes when you profile. Recording perturbs timing; the jank that plagued a user is smooth in your trace. The corner: stop trying to catch it locally by feel. Add CPU throttling to stretch the timing until the bug is reliably reproducible, and lean on field instrumentation ( attribution, observers) so you're catching the real occurrence on the real device instead of a lab ghost. The bug isn't gone; your machine is too fast to show it.

2. Emergent cross component thrashing. Each component batches its reads and writes perfectly, yet the page thrashes, because component A writes in its update and component B reads getBoundingClientRect in its update, and the framework interleaves them within one task. Thrashing is a per task property, not a per function one, so no single component looks guilty. The corner: stop auditing components in isolation; look at the whole task in the Performance panel and find the read that ran after an unrelated write. The durable fix is frame level phase discipline (all reads at the top of the rAF callback, or fastdom style measure/mutate queues) and preferring observers over polling reads so the interleave can't form.

3. The prod only CLS from late external content. Your lab load is clean; the field CLS is 0.2. The cause is content that only arrives under real conditions, an ad that loads at second 3, a web font that swaps in over a slow network, a personalization banner injected after auth. None of it happens in a fast local load. The corner: this is a field metric, so judge it from field data and the session window timing, then reproduce by simulating the real condition (throttle the network, force the font swap, load the real ad). The fix is almost always reserving space up front (/sized containers, ) so the late arrival fills a hole instead of pushing content.

4. Layer explosion that masquerades as a compositing win. Someone added broadly "for performance," and now the app is slower and the phone runs hot, but each individual promotion looks reasonable. The corner: open the Layers panel and read the count and total GPU memory, not any single layer. Hundreds of layers, or a multi screen memory figure, is the tell. Trace each promotion's "compositing reason," strip the ones with no animation behind them, and confirm the count drops. The bug hides because every local decision looked fine; only the aggregate is pathological.

5. The clock/timing source trap in animation. An animation stutters or runs at the wrong speed because it's driven by setTimeout/setInterval (which don't align to the display's refresh) or advances by a fixed per frame delta instead of the real elapsed time, so it desyncs from VSync and drifts on any dropped frame. The corner: confirm the animation is driven by requestAnimationFrame and advances by the timestamp delta rAF hands you, not a constant, so a dropped frame produces a bigger step, not a slowdown. For anything that must survive a busy main thread, move it to a CSS transform/opacity animation on a composited layer, which the compositor keeps ticking on VSync regardless of main thread state.

False trails, symptoms that reliably point at the wrong cause.
"The geometry read is expensive, cache it and stop reading layout." DevTools flags the read in a forced reflow, so people delete or memoize the read. But reads are free when layout is clean; the cost is entirely the write upstream that dirtied layout. Chasing the read leads to stale cached values and contorted code while the real bug, the ordering, survives. Always ask "what wrote before this read?"
"Green Lighthouse score, so performance is fine." A lab load doesn't interact, doesn't wait for the slow font, doesn't get the late ad. Lighthouse can't measure INP or real CLS, those are field metrics. A perfect lab score routinely coexists with terrible field responsiveness. The score is a checklist, never a verdict.
"INP is high, so my event handler is slow." Two of INP's three windows have nothing to do with your handler's speed. High INP from input delay (main thread hogged when the tap landed) or presentation delay (the handler dirtied a huge subtree) will not budge no matter how much you optimize the handler. Decompose the windows before touching handler code.
"It's smooth for me, so it's fixed." Your workstation is a liar. The absence of jank on fast hardware is not evidence; it's the cause of the false confidence. No performance conclusion counts until it's reproduced under CPU throttling and confirmed against field data.
"The animation janks, so the animation code is wrong." The animation is often the victim, not the culprit, a long task elsewhere (hydration, a third party script) is starving the main thread, and the visible symptom is whatever was animating at that moment. The frozen animation points at the wrong file; the real cost is the competing task.
"Adding made it faster once, so add it everywhere." Promotion is a per element, per reason decision with a memory cost and a removal plan. Sprayed as a talisman it becomes layer explosion and makes presentation slower. One success does not generalize to a stylesheet wide sprinkle.

When to stop debugging, mitigate first, root cause later.

A staff engineer knows that root causing and stabilizing are different jobs, and that in an active incident the second comes first. You stop digging and stabilize when:
Users are actively hurting and a safe reversal exists. If a deploy regressed INP/CLS and you can roll it back or flag off the offending feature, do that now, the field metric is a real user pain signal, and every minute of investigation is paid in user suffering. Root cause on the restored good version, not on the bleeding one.
The cause is external and outside your reach. A third party ad or script tanking CLS/INP isn't yours to fix in the moment. Mitigate: reserve space around the slot so its lateness can't shift layout, defer or sandbox the script, or pull it behind a flag. Stabilize the user experience against the external cause instead of waiting on someone else's fix.
You're past the point of diminishing returns under time pressure. If the interaction is unusable right now and you have a mitigation (reserve space, yield after acknowledgment to paint something immediately, cap the invalidation with containment), ship the mitigation and root cause with a clear head. A shipped mitigation that stops the bleeding beats a perfect root cause that arrives an hour later.

Preserving evidence while you stabilize is the discipline that makes this safe. Before you roll back or flag off, the very act that will make the bug unreproducible, capture it: export the Performance profile of the bad state, screenshot the forced reflow warning and the Layers panel, and record the field attribution (which interaction, which element, which session window, the INP window split). A rollback with no saved trace means you've traded a live bug for a mystery you can no longer investigate. The staff move is to stabilize and walk away holding everything you need to root cause on the calm, restored version, then feed the lesson back into a design default (sized ad slots, on long lists, a CI budget) so the regression class dies, not just this instance.

See also.
Tools, the instrument panel these debugging moves drive.
Concepts, the ten rung model every localization step is bisecting against.
L09, Thrashing, Forced Sync Layout, and the Escape Hatches, the forced reflow hunt and the escape hatch decision procedure in full.
L10, INP, CLS, and Architect Level Judgment, the field metrics and the design time reasoning that prevents these bugs./debugging/ index.md, the general systematic debugging craft this specializes./web performance/ index.md, the wider performance discipline this pipeline sits inside./profiling benchmarking/ index.md, evidence driven measurement technique beyond the browser.


Part 16. Tools.

The Browser Rendering Pipeline: Tools.
The staff engineer's instrument panel for turning "the page feels janky" into a named stage, a named thread, and a named frame, every tool below exists to answer which rung of the pipeline is bleeding time.

You already have the model. Rungs 1, 10 gave you a mental simulator: bytes becomes DOM becomes style becomes layout becomes paint becomes composite, running on a 16.7 ms cadence, split across the main thread and the compositor. Tools do not replace that model, they confirm or correct it. The apprentice opens the Performance panel and random walks. The staff engineer says "this can only be presentation delay from a wide layout invalidation, let me prove it," records, and reads the answer off the trace in thirty seconds because they already know the shape they're looking for.

This page is the instrument panel: what each tool sees, how a staff engineer actually drives it (not the tutorial button tour), the one power move per tool, and, most important, the blind spot, the thing each instrument physically cannot show you, because knowing what a tool can't see is what stops you from concluding "it's fine" when you were looking through the wrong lens.

The toolbox at a glance.

Core tools, deeply.

The Performance panel, your microscope on a single frame.

What it is. A timeline recorder that captures, per frame, the main thread's call tree and the categorized rendering work: scripting (yellow), style/layout (purple), paint/raster (green), compositing, plus interaction and Layout Shift records. It is the one tool that shows all rungs of the pipeline on one timeline, aligned to VSync.

How a staff engineer actually uses it. Not "record everything and squint." The move is scoped and hypothesis driven: reproduce one specific interaction (the scroll, the toggle, the type into input), record only that, then zoom into a single bad frame, the long one, the red flagged one, and ask the one question that decides your fix: what color is the time? Yellow means your JS is the cost (processing duration). Purple means style/layout is the cost. Green means paint/raster. That single classification routes you to a completely different remedy, which is why you make it before touching anything. Then you drill: click the purple Layout block and read the call stack that triggered it; expand the scripting flame to find the function that dirtied the DOM. You are matching the trace against the prediction you made from the model, and a trace that contradicts the model is the most valuable thing on screen, because it means your understanding of the code is wrong.

The power move. A forced reflow hunt: find a purple Layout block sitting inside a yellow scripting block, layout running mid JavaScript. DevTools flags it with a warning ("Forced reflow is a likely performance bottleneck"). Click it, and the panel hands you the exact JS stack that forced the layout. That stack names the guilty read (offsetHeight, getBoundingClientRect); the guilty write is earlier in the same task. You have just localized a thrashing bug to two lines without reading a line of source.

Blind spot. It shows you your machine on this run. It cannot tell you what real users experience, their slower CPUs, their late arriving third party scripts, their cold caches, their scroll behavior. A perfectly clean local trace and a terrible field INP coexist constantly. The panel measures a lab; the metric that matters is a field. It also under weights what didn't happen this recording: the late ad that shifts layout at second 3 won't appear if your recording stopped at second 2.

The Rendering panel, the live overlay you check before recording.

What it is. A set of always on visual debug overlays (open via DevTools' command menu becomes "Show Rendering"): Paint flashing highlights regions the browser repaints in green as they repaint; Layout Shift Regions flashes blue over elements that just shifted; Frame Rendering Stats shows a live FPS/GPU memory heads up; Layer borders outlines composited layers.

How a staff engineer actually uses it. As triage before commitment. Before setting up a careful recording, you flip on Paint flashing and perform the interaction. If the whole viewport flashes green every time you type one character into a search box, you've learned in two seconds that something is invalidating paint document wide, a far faster hypothesis than reading a flame chart. Layout Shift Regions is the fastest way to catch CLS in the act: scroll the page, watch for blue flashes, and you've seen the shift with your own eyes and know which element did it.

The power move. Paint flashing on a "cheap" hover or focus state. Teams routinely discover that a hover which should repaint one button is actually repainting a huge ancestor (a box shadow on a container, a backdrop filter), the green flood makes an invisible cost visible instantly.

Blind spot. It shows that something repaints/shifts, not why or how expensive. A tiny region that flashes constantly might be cheaper than a large region that flashes once. It gives you a lead, never a measurement, you still record to get durations.

The Layers panel, the accountant for GPU memory.

What it is. A 3D ish view of the compositor's layer tree: every composited layer, its size, its estimated GPU memory, and the compositing reason the browser attributes to each promotion (e.g. "has a 3D transform", "animation of transform", "will change").

How a staff engineer actually uses it. To audit the cost side of the Lesson 9 escape hatches. When you promote elements with to buy compositor thread animation, you spend GPU memory, one screen sized layer on a high DPR phone is a large buffer. The Layers panel is where you confirm you promoted a handful of elements, not hundreds. You also use the "compositing reasons" readout to answer "why is this its own layer?", often the answer is a someone left on permanently, or an accidental stacking context.

The power move. After adding, check the layer count and its removal: promote on the event that precedes the animation, then confirm in the Layers panel that the extra layer is gone after transitionend. A promotion with no visible teardown is a memory leak in slow motion.

Blind spot. It's a snapshot of layer structure and memory, not of animation smoothness or frame timing. It tells you you have 200 layers; it does not tell you whether that's why frame 47 dropped, for that you go back to the Performance panel. And it reflects your machine's device pixel ratio and GPU, so the memory numbers are directional, not the phone's reality.

CPU / network throttling, the reality filter.

What it is. Multipliers that slow the simulated CPU (e.g. a 4 no /6 no slowdown) and shape network conditions inside DevTools, so your fast workstation behaves more like a mid tier device on a real network.

How a staff engineer actually uses it. As a non negotiable gate on every performance conclusion. The single most common way performance work fails is being validated only on the engineer's machine, where a blocked main thread clears in 8 ms and everything feels fine. Throttle to a mid tier profile, then record; then believe it. Its highest value use is verifying compositor independence: throttle hard (or run a deliberate long task) and confirm your transform based animation stays smooth while a top based one freezes, that's the proof the animation truly runs off the main thread.

The power move. Reproduce an INP input delay bug that only exists under load: throttle, start a heavy interaction, and try to click something during it. On a fast machine the main thread frees up too quickly to see the delay; throttling stretches the long task until the queued input visibly waits, exactly what a real user on a phone feels.

Blind spot. CPU throttling is a crude uniform multiplier; it does not reproduce a real device's memory pressure, thermal throttling, GPU class, or the specific slowness of a particular SoC. It's a truth filter, not a device. Field data remains the authority.

PerformanceObserver + (attribution), the only tool that sees real users.

What it is. Browser APIs (PerformanceObserver subscribing to entry types like event, ) and the Chrome team's library that packages them. The attribution build additionally reports which element shifted and which interaction was slow, with the INP split across input delay / processing / presentation.

How a staff engineer actually uses it. To close the loop the lab can't. You design from the model, verify locally in the Performance panel, then ship instrumentation so the field tells you the truth at scale. The attribution build is the key: a bare CLS number is useless, but "0.18, caused by this ad container, in the session window at 3.1 s" is an assignable bug. Same for INP: "620 ms, dominated by input delay on this route" points you at competing long tasks, not at your handler.

The power move. Wire the attribution data into your RUM so every bad INP/CLS arrives pre decomposed, the offending element or interaction and which pipeline window owned the time. Your triage now starts from "presentation delay on the accordion route" instead of a screenshot and a hunch.

Blind spot. It's aggregate and after the fact, it tells you that real users suffered and roughly where, but not the frame by frame why. You still reproduce and record locally to see the actual layout/paint work. It also can't see interactions users didn't perform, and sampling/consent gaps mean absence of data isn't proof of health.

Lighthouse, the checklist, not the verdict.

What it is. An automated audit (in DevTools, CLI, or CI) that loads a page under a synthetic profile and scores performance plus best practices, with specific diagnostics ("image elements do not have explicit width and height", "avoid large layout shifts").

How a staff engineer actually uses it. As a first pass checklist and a regression gate in CI, never as the source of truth for responsiveness. A lab load doesn't click, doesn't wait for the slow font on a slow network, and doesn't get the late ad, so its CLS is optimistic and it reports TBT (Total Blocking Time) as a lab stand in for INP ish responsiveness rather than INP itself. The staff move is to mine its diagnostics for cheap, high confidence structural fixes (unsized images, render blocking resources) and then ignore its overall score in favor of field data for the interactive metrics.

The power move. Run it in CI as a ratchet: fail the build if unsized media or render blocking resource diagnostics regress. You're not chasing the score; you're preventing the specific structural mistakes that reliably become CLS and LCP problems in the field.

Blind spot. It cannot measure INP or real CLS, those require real interactions and real user conditions it structurally doesn't have. Treating a green Lighthouse score as "our performance is good" is the classic trap this whole guide is built to prevent.

/ User Timing, the labeled stopwatch.

What it is. High resolution timing  and named markers/measures  that surface as User Timing regions right in the Performance panel timeline.

How a staff engineer actually uses it. To turn "somewhere in this handler is slow" into a labeled measurement. You bracket a suspect block, and now the trace shows your named region aligned to the frame, you can see your code's slice next to the browser's style/layout/paint slices. It's also how you build the honest before/after evidence for a fix: measure the thrash loop and the batched version with the same stopwatch and show the factor.

The power move. Leave durable performance.measure markers around known hot paths (hydration, a big list render) so any future Performance recording is self annotating, the next engineer sees your labels on the timeline instead of decoding an anonymous flame chart.

Blind spot. It measures wall clock spans of your code; it does not attribute time to pipeline stages. A measure around a function that ends with a layout forcing read will include the forced layout in its number without telling you that's what happened, you need the Performance panel's categorized view to see the layout inside your span.

Observers (ResizeObserver / IntersectionObserver), instruments that prevent the bug.

What it is. Browser APIs that notify you when an element's size (ResizeObserver) or viewport intersection (IntersectionObserver) changes, delivered at a defined, safe point in the frame lifecycle.

How a staff engineer actually uses it. As the structural cure for a whole class of thrashing. Polling getBoundingClientRect in a scroll or resize handler forces layout at arbitrary times and interleaves with writes; the observers deliver the same geometry answer without you forcing it, batched at a frame safe point. Reaching for an observer instead of a polling read is a design decision that makes the forced sync layout bug impossible rather than fixing it after.

The power move. Replace a scroll driven "is this element visible / how big is it" poll with an IntersectionObserver and delete the read entirely, the jank doesn't get smaller, it stops existing, because you removed the forced layout at its source.

Blind spot. Observers are diagnostic by prevention, not investigative, they don't help you find an existing bug in a trace. And they change when you learn about geometry (asynchronously, next frame), so code that assumed synchronous measurement needs restructuring, not a drop in swap.

Choosing under pressure.

The right first tool depends entirely on the shape of the complaint. Match the symptom to the instrument:
"The page is janky while scrolling / animating." Rendering panel first (Paint flashing + FPS overlay) for a two second read on what's repainting, then Performance panel to measure the bad frame and classify script vs layout vs paint. Throttle CPU before you trust the result.
"Clicking this button feels laggy" (an INP complaint). Performance panel, record the interaction, and read the three windows: is the time before your handler (input delay, hunt competing long tasks), in your handler (processing, do less, yield after an acknowledgment), or after it (presentation, you dirtied too much; shrink the invalidation). If it's already in production, start from attribution to know which window before you even open DevTools.
"The layout jumps around while loading" (a CLS complaint). Rendering panel's Layout Shift Regions to see the shift and identify the element, then Performance panel's Layout Shift records for timing and the session window. Remember this is a field metric, confirm with field data, because a lab load won't reproduce the late ad or the slow network font swap that causes most real CLS.
"It's smooth on my machine but users complain." You are looking through the wrong lens by definition. Go straight to field data ( attribution / CrUX), and reproduce locally only with CPU throttling on. The gap between your machine and the field is the bug.

Setup that pays rent.

The staff move is that the incident is not the time to start instrumenting. Everything below is configured before you need it, so that when a regression lands you're reading data instead of scrambling to generate it.
Ship field metric instrumentation from day one. Wire the library's attribution build into your RUM before you have a problem. When a bad INP or CLS appears, you want it to arrive already decomposed, the offending interaction/element and the pipeline window, not as an aggregate number you can't action. Retrofitting this mid incident means flying blind through the exact moment you most need sight.
Put a performance budget in CI. A Lighthouse (or equivalent) gate that fails the build on the structural regressions that reliably become field problems, unsized media, new render blocking resources, a jump in TBT, kills the regression class, not the instance. The cheapest layout shift to fix is the one that never merges.
Annotate hot paths with User Timing now. Drop performance.measure markers around the known expensive spans (hydration, the big list render, the route transition) while the code is fresh in your head. Every future recording, by you or the next engineer, becomes self labeling instead of an anonymous flame chart to reverse engineer under pressure.
Bake containment into component boundaries at design time. on repeated independent units and (with ) on long/off screen sections are not post hoc patches, added when the component is written, they cap presentation delay and recalc scope for every future interaction, including ones nobody's written yet. This is instrumentation of a kind: it makes the expensive path structurally cheap before anyone profiles it.
Prefer observers over polling as a house rule. Standardize on ResizeObserver/IntersectionObserver for "did size/visibility change" and ban getBoundingClientRect polling in review. You're not fixing thrashing later; you're making a category of it impossible to introduce.
Keep a throttled profile as the default validation environment. Make "record with CPU throttling on" the team norm for any performance claim, so nobody's workstation ever certifies something a phone will choke on.

See also.
Debugging at Staff Level, the playbook for when the pipeline is already misbehaving in production.
Concepts, the ten rung ladder these tools are pointed at.
L09, Thrashing, Forced Sync Layout, and the Escape Hatches, the DevTools workflow for forced reflow hunting, in depth.
L10, INP, CLS, and Architect Level Judgment, the field metrics these instruments ultimately serve./web performance/ index.md, the broader performance discipline this pipeline lives inside./profiling benchmarking/ index.md, general profiling technique beyond the browser./debugging/ index.md, the general debugging craft the next page specializes for this domain.


Part 17. Dictionary.

The Browser Rendering Pipeline, Dictionary.

A.

async, A script attribute that lets the HTML parser keep going while the script downloads; the script executes as soon as it arrives, pausing the parser at that moment. Execution order across multiple async scripts is not guaranteed, whichever finishes downloading first runs first.

B.

BeginFrame, The signal Chrome's scheduler sends (paced to VSync) telling a renderer "start producing the next frame now." It is the heartbeat that drives the frame lifecycle; if the renderer misses replying in time, that frame is dropped or reused.

C.

checkerboarding, Blank or solid color regions shown during fast scrolling when the compositor needs tiles that haven't been rasterized yet. It's the visible symptom of the compositor outrunning the raster pipeline.

CLS (Cumulative Layout Shift), A Core Web Vital that sums the scores of all unexpected layout shifts during a page's lifetime (grouped into session windows). It measures visual instability, content jumping around while the user reads or tries to tap.

commit, The step where the main thread hands a consistent snapshot of the rendered state (layers, property trees, display lists) to the compositor thread. The main thread is briefly blocked during commit, then freed while the compositor takes over the frame.

composite only property, A property the compositor thread can animate without asking the main thread for layout or paint, in practice transform and opacity (and in modern engines, filter). Animating these keeps animations smooth even when the main thread is busy.

composited layer, A portion of page content given its own backing texture so the compositor can move, fade, or scroll it independently, without repainting the rest of the page. Comes at a memory cost, each layer's pixels live in GPU memory.

compositor thread, A separate thread in the renderer process that assembles the final frame from layers and handles scrolling and composite only animations. Because it doesn't run JavaScript, it can keep the page responsive to scroll even when the main thread is jammed.

computed style, The final resolved value of every CSS property for an element after the cascade, inheritance, and value resolution (e.g., em becomes used lengths later at layout). It's what getComputedStyle reports.

containing block, The ancestor box that an element's size and position are computed relative to. Usually the nearest block ancestor's content box, but uses the nearest positioned ancestor, and fixed uses the viewport (or an ancestor with a transform/filter, a common gotcha).

content visibility, A CSS property  that lets the browser skip rendering work, style, layout, and paint, for off screen content until it's needed. Effectively containment plus "don't render until relevant."

CSS containment, The contain property, which promises the browser that an element's layout/paint/style effects stay inside its own subtree, allowing the engine to skip or scope recalculation work when things change elsewhere.

CSSOM (CSS Object Model), The in memory tree of parsed stylesheets and rules, the CSS analog of the DOM. The browser needs it (combined with the DOM) before it can compute styles and render anything.

D.

damage rect, The bounding region of the screen that actually changed and needs re rasterizing/redrawing this frame. Tracking damage lets the browser repaint a small rectangle instead of the whole viewport.

defer, A script attribute that downloads the script in parallel without blocking the parser and executes it only after the document is fully parsed, in document order. The usual right default for scripts that manipulate the DOM.

display compositor, The compositor living in the GPU/viz process that takes compositor frames from all sources (renderers, the browser UI) and combines them into the final image presented to the screen. In Chrome this is the "Viz" display compositor.

display list, An ordered list of recorded drawing commands ("draw this rect, this text, this image here") produced by paint, before any pixels exist. Rasterization later replays this list to produce actual pixels. In Chrome, paint records are the building blocks of the display list.

distance fraction, Half of the layout shift score: the greatest distance any unstable element moved, divided by the viewport's largest dimension (capped at 1). A small nudge scores less than a full screen jump, even for a big element.

DOM (Document Object Model), The tree of node objects the browser builds from parsed HTML, representing the document's structure. It's both the internal model rendering starts from and the live API JavaScript mutates.

draw quad, A unit of "put this texture at this position on screen" that compositor frames are made of. The display compositor assembles the final frame by drawing quads from all contributing surfaces.

F.

forced synchronous layout, When JavaScript reads a layout dependent value (like offsetHeight) after mutating styles, forcing the browser to run layout immediately, mid script, instead of once at the natural point in the frame. One forced layout is a hiccup; in a loop, it's layout thrashing.

fragment tree, RenderingNG's immutable output of layout: a tree of fragments (boxes possibly split across lines, columns, or pages) with final geometry. Being immutable, it can be cached and reused when nothing relevant changed.

frame, One complete image presented to the display. At 60 Hz the browser must produce a new frame roughly every 16.7 ms whenever anything on screen is changing.

frame budget, The time available to produce a frame, about 16.7 ms at 60 Hz, and in practice less ( 10 ms) after browser overhead. All your JavaScript, style, layout, paint, and commit work for a frame must fit inside it.

frame lifecycle, The fixed order of per frame steps on the main thread: input event handlers, requestAnimationFrame callbacks, style recalculation, layout, paint, then commit to the compositor. Knowing this order explains why reads/writes at the wrong time force extra work.

G.

GPU process, A separate browser process that owns the actual GPU/graphics driver access. Renderers send it commands and share textures; isolating it means a driver crash doesn't take down the whole browser.

I.

impact fraction, Half of the layout shift score: the fraction of the viewport occupied by unstable elements, unioned across their before and after positions. Bigger moving elements becomes bigger impact.

INP (Interaction to Next Paint), A Core Web Vital measuring the latency from a user interaction (click, tap, key press) to the next frame that paints in response, roughly the worst such interaction over the page's life. It decomposes into input delay + processing time + presentation delay.

input delay, The first slice of interaction latency: time between the user's input arriving and the event handler starting to run, usually because the main thread was busy with other tasks. Long tasks are the classic cause.

J.

jank, Visible stutter caused by missed frames, the page updates at an uneven rate because some frames blew their budget. The symptom users actually perceive when the pipeline falls behind.

L.

layer explosion, The failure mode where too many elements get promoted to composited layers (often via careless or 3D transform hacks), ballooning GPU memory and compositing cost until performance gets worse, not better.

layerization, The step where the engine decides how to slice painted content into composited layers, based on what animates, scrolls, or overlaps what. In RenderingNG this happens after paint, driven by the display list and property trees.

layout, The pipeline stage that computes the geometry, size and position, of every box in the layout tree. Its output (in Chrome, the fragment tree) is what paint draws from.

layout shift, Any change in a visible element's start position between two frames that isn't caused by user interaction (or an in progress transform animation). Each shift gets a score of impact fraction no distance fraction, which feeds CLS.

layout thrashing, Repeatedly interleaving DOM writes and layout dependent reads (typically in a loop), forcing a synchronous layout on every iteration. Fixed by batching all reads, then all writes.

layout tree, The tree of boxes the browser builds by walking the DOM with computed styles: elements with are omitted, and things like pseudo elements are added. It's the input to layout, distinct from the DOM.

M.

main thread, The renderer thread that runs your JavaScript plus parsing, style, layout, and paint for a page. It's the pipeline's bottleneck: anything hogging it delays both rendering and input handling.

O.

off main thread animation, An animation the compositor thread runs by itself (composite only properties, and compositor driven scrolling), so it stays smooth even while the main thread is blocked. The payoff for animating only transform and opacity.

P.

paint, The stage that turns the laid out boxes into an ordered list of drawing commands (a display list), respecting stacking order. Despite the name, no pixels are produced yet, that's rasterization.

paint invalidation, Marking a region or object as needing repainting because its visual appearance changed. The engine tracks invalidations so the next paint/raster pass only redoes the damaged parts.

paint record, A recorded drawing operation (or a grouped chunk of them) produced during paint, the unit Chrome's display lists are built from and that raster later replays.

parser blocking script, A classic (no async/defer): the HTML parser must stop, download (if external), and execute it before parsing continues, because the script might document.write or read the DOM built so far. The historical reason "scripts go at the bottom" became advice.

preload scanner, A lightweight second parser that races ahead of the main (possibly blocked) HTML parser, spotting fetchable resources, scripts, stylesheets, images, and starting their downloads early. It's why a parser blocking script doesn't also serialize every download behind it.

presentation delay, The last slice of interaction latency in INP: time from the event handlers finishing to the resulting frame actually being presented, covering style, layout, paint, commit, raster, and display. Heavy rendering work after a handler inflates this.

property trees, RenderingNG's separated trees for transforms, clips, effects (opacity/filters), and scrolling, kept apart from the layer list. They let the compositor apply these operations to any content without forcing extra layers into existence. (sibling term, central to how modern Chrome does layerization.)

R.

rasterization, Turning display list commands into actual pixels, tile by tile, typically on the GPU (via Skia/Ganesh or Graphite in Chrome). Runs on dedicated raster threads/processes, not the main thread.

reflow, An older, still common synonym for layout, usually used when it happens again in response to a change ("this CSS change triggers a reflow"). Same stage, incremental invocation.

render blocking CSS, Stylesheets the browser must download and parse before it will render anything, because painting with incomplete styles would flash unstyled content. CSS doesn't block the HTML parser, but it blocks rendering, and blocks execution of scripts that might query styles.

RenderingNG, Chrome's re architected rendering pipeline (rolled out around 2021): clearly staged (style becomes layout becomes pre paint becomes paint becomes layerize becomes commit becomes raster becomes display), with immutable outputs like the fragment tree, property trees, caching at every stage, and more work moved off the main thread and onto the GPU.

requestAnimationFrame, The API that schedules a callback to run just before the browser's next rendering pass, once per frame, aligned with the frame lifecycle. The correct place for JS driven visual updates, unlike setTimeout, it can't fire at a useless point mid frame or faster than the display refreshes.

S.

selector matching, Determining, for each element, which CSS rules apply to it. Engines match selectors right to left and use hash maps keyed on the rightmost part (id/class/tag) so most rules are ruled out cheaply.

speculative parsing, The general technique of parsing ahead of the point the main parser is blocked at, on the assumption the blocked script won't rewrite the document, the preload scanner is its main application. If the speculation is invalidated (e.g., by document.write), the work is thrown away.

stacking context, A grouping of elements that get painted as one atomic unit in the z order; values only compete within the same stacking context. Created by the root element and by properties like, transform, filter, and positioned elements with.

style invalidation, Figuring out the minimal set of elements whose styles must be recomputed after a DOM or attribute change, instead of recomputing everything. Chrome builds invalidation sets from selectors to make this precise.

style recalculation, The stage that (re)computes computed styles for elements affected by a change: selector matching plus cascade plus inheritance. Shows up as "Recalculate Style" in DevTools; its cost scales with how many elements were invalidated and how complex the selectors are.

T.

texture, A block of GPU memory holding image data (e.g., a rasterized tile or a composited layer's pixels) that the GPU can sample and draw very cheaply. Compositing is fundamentally "draw these textures in this order with these transforms."

tile, A fixed size chunk (e.g., 256 no 256) that a layer's content is divided into for rasterization. Tiling lets the browser rasterize only what's near the viewport, prioritize what's visible, and recycle the rest.

tokenization, The first step of HTML parsing: chopping the byte stream (after decoding) into tokens, start tags, end tags, text, comments, which the tree builder then turns into DOM nodes.

V.

VSync, The display's refresh signal (typically 60 times per second) marking when a new frame can be shown. The whole pipeline is scheduled against it: producing frames faster is wasted work, slower is jank.

W.

will change, A CSS hint telling the browser a property is about to animate, so it can prepare (typically by promoting the element to its own composited layer) before the animation starts. Use it sparingly and remove it after, leaving it everywhere causes layer explosion.
