# The Browser Rendering Pipeline — Rate Yourself 1-10

Be honest. Place yourself at the highest level where *every* descriptor is true without looking anything up. This guide covers the machine underneath rendering — from bytes arriving over the network to pixels on glass. (The sibling browser-performance guide covers symptoms and tooling; this one covers the pipeline itself.)

## Level 1 — Frame Watcher
- You know the browser redraws the screen many times per second (typically 60) and that "jank" means it missed a redraw deadline.
- You can say, in one sentence, that HTML/CSS/JS come in as text and end up as pixels through a multi-step pipeline.
- You know JavaScript and page rendering compete for the same main thread.

## Level 2 — Parser
- You can explain how HTML text becomes a DOM tree (tokenize, then build nodes) and that the DOM is a live object tree, not the source text.
- You know a plain `<script>` tag pauses HTML parsing and why `defer`/`async` exist.
- You can describe what the preload scanner does: it races ahead of the blocked parser to discover and fetch resources early.
- You know CSS is parsed into a separate structure (the CSSOM) and that CSS blocks rendering, not parsing.

## Level 3 — Stylist
- You can explain style recalculation: matching selectors against elements to produce a computed style for every element.
- You know the difference between the DOM and the tree the browser actually renders from (e.g., `display: none` nodes have no box; pseudo-elements do).
- You can predict roughly which DOM or class changes force styles to be recalculated, and that the browser tries to invalidate only affected subtrees.

## Level 4 — Surveyor
- You can define layout (reflow): computing the size and position of every box.
- You can explain why layout is global-ish: a width change in one element can cascade through containing blocks and shift the whole page.
- You can name several properties that always cause layout when changed (width, height, top/left, font-size) without checking a reference.

## Level 5 — Painter
- You can explain paint as recording drawing commands (a display list), not immediately putting pixels on screen.
- You know what a stacking context is and roughly which properties create one.
- You can explain layerization: why the browser promotes some content to its own composited layer, and the memory cost of doing so.

## Level 6 — Compositor
- You can describe the compositor thread's job and why scrolling can stay smooth while the main thread is busy.
- You can explain rasterization (turning paint records into pixel tiles) and that final assembly of the frame happens in the GPU process.
- You can sketch the thread/process handoff: main thread → commit → compositor thread → raster → display, in order, from memory.

## Level 7 — Frame Conductor
- You can walk the full per-frame lifecycle in order: input handling, requestAnimationFrame callbacks, style, layout, paint, commit, composite.
- You know when rAF callbacks run relative to style/layout, and why rAF is the right place for visual updates instead of setTimeout.
- You can explain VSync, the frame budget, and what actually happens when a frame is dropped.

## Level 8 — Trigger Tracker
- Given a CSS property change, you can classify it correctly: triggers layout+paint+composite, paint+composite, or composite-only — for the common properties, from memory.
- You can explain *why* transform and opacity can skip layout and paint.
- You know which JS reads (offsetHeight, getBoundingClientRect, getComputedStyle) can force the browser to do work early, and why.

## Level 9 — Jank Surgeon
- You can define forced synchronous layout and layout thrashing precisely, spot the read-write-read-write pattern in real code, and restructure it (batch reads, then writes).
- You use will-change, transform-based animation, and off-main-thread animation deliberately — and you can articulate when will-change hurts (layer explosion, memory).
- You can apply CSS containment / content-visibility and explain what work each one lets the browser skip.

## Level 10 — Pipeline Architect
- You can explain INP mechanically — input delay, processing duration, presentation delay — and tie each segment to specific pipeline stages.
- You can explain CLS mechanically: what counts as a layout shift, how the impact and distance fractions work, and which pipeline stage detects it.
- You can describe Chrome's RenderingNG architecture at a working level (e.g., what happens at commit, why raster and compositing moved off the main thread) and use that model to predict performance behavior in systems you haven't profiled yet.
- You make architectural calls — animation strategy, layer budgets, virtualization vs containment — from the pipeline model first, and use profiling to confirm rather than explore.
