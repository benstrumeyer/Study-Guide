# GSAP — Professional Web Animation: Dictionary

> Exhaustive alphabetical glossary of every term of art in GSAP (GreenSock Animation Platform).
> Definitions are concise (1–3 sentences) with brief examples where helpful.
> Version-specific limits and pricing are intentionally qualitative — verify against current GreenSock docs.

---

## A

**autoAlpha**
A GSAP-specific shorthand property that controls both `opacity` and CSS `visibility` together. When `autoAlpha` reaches `0`, GSAP also sets `visibility: hidden`, removing the element from the accessibility tree and preventing pointer events; going back above `0` restores `visibility: visible`. Example: `gsap.to(el, { autoAlpha: 0 })`.

**autoRotate**
A MotionPathPlugin option that makes an element automatically rotate so its front face points in the direction of travel along the path. Accepts `true` (aligns to the tangent) or a numeric offset in degrees to fine-tune the heading angle. Example: `gsap.to(el, { motionPath: { path: "#curve", autoRotate: true } })`.

**autoSleep**
A GSAP engine setting (set via `gsap.ticker`) that determines how many frames of inactivity trigger the ticker to pause itself, saving CPU. When new animations begin the ticker wakes automatically; the value is a frame count, not milliseconds.

---

## B

**bezier (legacy)**
The old BezierPlugin approach (pre-GSAP 3) for animating along a curve defined by waypoints. Superseded in GSAP 3 by MotionPathPlugin, which accepts SVG path data directly. Mentioned here for legacy awareness.

**boolean shorthand**
When GSAP expects a `true`/`false` option, shorthand values like `0`/`1` or `"true"`/`"false"` are often accepted. Always prefer explicit booleans for clarity.

---

## C

**callbackScope**
A vars-object key that sets the `this` context for all callback functions (onStart, onUpdate, onComplete, etc.) within a tween or timeline. Useful when callbacks are class methods that need access to instance properties.

**cleanup** — see *gsap.context / revert*

**compositor**
The GPU process in a browser responsible for compositing layers. Animations that run entirely on the compositor thread (opacity, transform) never block the main thread and produce silky performance. GSAP's `force3D` and `will-change` hints help promote elements to their own compositor layer.

**containerAnimation**
A ScrollTrigger option that links a ScrollTrigger's progress to another GSAP animation (usually a horizontal-scroll tween) rather than to the page scroll position. Enables nested scroll-driven effects inside a container that is itself being animated. Example: `ScrollTrigger.create({ trigger: card, containerAnimation: hScroll })`.

**CSS variables (custom properties)**
GSAP can animate CSS custom properties (e.g., `--hue`, `--gap`) directly, which then cascade to any element that uses them. Because custom-property values are strings, GSAP needs the CSSPlugin (bundled in the core) to interpolate them properly.

---

## D

**defaults inheritance**
A mechanism on timelines that lets you set shared vars-object options once via `timeline.defaults({})` so every child tween inherits them. Avoids repeating `duration`, `ease`, or other common options on every individual tween. Example: `const tl = gsap.timeline({ defaults: { duration: 0.4, ease: "power2.out" } })`.

**delay**
A vars-object property that postpones the start of a tween by the specified number of seconds after it is created (or after its position in a parent timeline). Unlike a timeline label, `delay` is local to the single tween.

**Draggable**
A GSAP Club plugin that makes DOM elements draggable with mouse and touch support. Supports axis locking, bounds clamping, callbacks (onDrag, onDragEnd), and optional inertia via the InertiaPlugin. Example: `Draggable.create(".panel", { type: "x", bounds: "#container" })`.

**duration**
A vars-object property specifying how many seconds a tween takes to complete one forward pass (excluding repeats). Accepts fractional values; `0` creates an instant set. Example: `gsap.to(el, { x: 200, duration: 1.5 })`.

---

## E

**ease**
A vars-object property that controls the rate of change over a tween's duration — the acceleration curve. GSAP ships with a rich library (Power0–4, Back, Bounce, Elastic, Expo, Sine, Circ, Steps, CustomEase) and allows custom curve creation. Example: `ease: "elastic.out(1, 0.3)"`.

**ease (parametric)**
Eases that accept configuration arguments in parentheses, like `"back.out(2.5)"` or `"elastic.in(1, 0.4)"`. The numbers tune amplitude, period, or overshoot; defaults are used when parentheses are omitted.

**endTrigger**
A ScrollTrigger option that specifies a different DOM element (or selector) to use as the reference point for the `end` boundary calculation, when it differs from the `trigger` element.

---

## F

**FLIP technique**
An animation strategy (First, Last, Invert, Play) that captures an element's position/size *before* and *after* a layout change, then animates the *difference* so the browser does the heavy layout work once and GSAP handles only cheap transform tweens. Coined by Paul Lewis; implemented in GSAP as the Flip plugin.

**Flip**
A GSAP Club plugin implementing the FLIP technique. `Flip.getState(targets)` snapshots positions; `Flip.from(state, options)` generates the inverse tween so elements appear to glide from their old positions to their new ones. Handles reordering, reparenting, and class changes seamlessly.

**force3D**
A GSAP-specific vars-object (or global config) flag that controls when GSAP promotes an element to a 3D layer via `translateZ(0)` or `translate3d()`. Setting `true` keeps the layer permanently promoted; `"auto"` (default) promotes during animation and demotes on completion to save memory.

**fromTo** — see *gsap.fromTo*

---

## G

**global defaults**
Configuration applied to all GSAP tweens and timelines project-wide via `gsap.defaults({})`. Useful for setting a site-wide ease or duration once; individual tweens can still override. Example: `gsap.defaults({ ease: "power2.inOut", duration: 0.6 })`.

**GSAP Club plugins**
Premium plugins available to GreenSock Club members (paid subscription tier). At the time of writing these include: ScrollTrigger (also free), Flip, MotionPathPlugin, Draggable, InertiaPlugin, SplitText, MorphSVGPlugin, DrawSVGPlugin, ScrambleTextPlugin, GSDevTools, CustomBounce, and CustomWiggle, among others. Always check the current GreenSock site for the exact list and licensing terms.

**gsap.context**
A GSAP utility that scopes all tweens, timelines, and ScrollTriggers created inside its callback to a single context object, making cleanup trivial via `ctx.revert()`. Essential for React, Vue, and other component frameworks where animations must be torn down on unmount. Example: `const ctx = gsap.context(() => { gsap.to(".box", { x: 100 }) }, containerRef)`.

**gsap.delayedCall**
Schedules a function to run after a set number of seconds, integrated into the GSAP ticker so it respects `timeScale` and can be paused or killed. More reliable inside GSAP animations than `setTimeout`.

**gsap.exportRoot**
Exports all root-level (non-timeline-child) tweens and timelines into a new timeline, giving you a handle to pause, speed up, or reverse everything at once. Useful for pausing the entire page animation on modal open.

**gsap.from**
Creates a tween where the vars-object defines the *starting* values and the element's current computed state is the *end* state. The element appears to animate *into* its natural position. Example: `gsap.from(".hero", { opacity: 0, y: -50, duration: 1 })`.

**gsap.fromTo**
Creates a tween that explicitly defines both *from* and *to* states, ignoring the element's current computed values. Takes three arguments: targets, fromVars, toVars. Example: `gsap.fromTo(el, { opacity: 0 }, { opacity: 1, duration: 0.8 })`.

**gsap.getById**
Retrieves a tween or timeline by its `id` string (set via the `id` vars-object property). Useful for controlling animations from unrelated parts of the codebase without passing references around.

**gsap.getProperty**
Returns the current value of a CSS property or GSAP-tracked transform component for a target element. Example: `gsap.getProperty(el, "x")` returns the current x-transform value as a number.

**gsap.isTweening**
Returns `true` if the specified target currently has an active tween. Helpful for guard conditions before starting a competing animation.

**gsap.killTweensOf**
Immediately stops all tweens targeting the specified element(s) or object(s), optionally limited to specific properties. Example: `gsap.killTweensOf(el, "x,y")`.

**gsap.matchMedia**
A GSAP utility that runs different animation setups based on CSS media queries, fully cleaning up each context when a breakpoint changes. The idiomatic replacement for manually checking `window.matchMedia` and reverting by hand. Example: `gsap.matchMedia().add("(max-width: 768px)", () => { /* mobile tweens */ })`.

**gsap.registerEase**
Registers a custom easing function under a string name so it can be referenced by that name in any subsequent tween. Example: `gsap.registerEase("myEase", (t) => t * t)`.

**gsap.registerEffect**
Registers a reusable animation effect (a named function that returns a tween/timeline) so it can be called via `gsap.effects.myEffect(targets, config)`. Reduces repetition for common compound animations.

**gsap.registerPlugin**
Required call that registers external or Club plugins with the GSAP core before use. Without it the plugin is inert. Example: `gsap.registerPlugin(ScrollTrigger, Flip, MotionPathPlugin)`.

**gsap.set**
Creates an instant (zero-duration) tween, effectively setting properties immediately without animation. Internally it is a `gsap.to` with `duration: 0`. Example: `gsap.set(el, { opacity: 0, y: 50 })`.

**gsap.ticker**
The global heartbeat of the GSAP engine, driven by `requestAnimationFrame`. You can add your own callbacks via `gsap.ticker.add(fn)` to run code in sync with the animation loop. Also exposes `gsap.ticker.fps()` and `gsap.ticker.lagSmoothing()`.

**gsap.timeline** — see *timeline*

**gsap.to**
The most common tween factory. Animates targets *from their current state* to the values defined in the vars object. Example: `gsap.to(".box", { x: 300, rotation: 45, duration: 1, ease: "power2.out" })`.

**gsap.utils**
A namespace of helper utilities bundled with GSAP: `clamp`, `mapRange`, `pipe`, `random`, `shuffle`, `snap`, `splitColor`, `toArray`, `unitize`, `wrap`, `wrapYoyo`. These work independently of animation and are useful for building data for tweens.

---

## I

**id**
A vars-object string property that gives a tween or timeline a unique name, retrievable later via `gsap.getById()`. Also used by GSDevTools to label animations in its inspector.

**immediateRender**
A vars-object boolean that controls whether a `gsap.from` or `gsap.fromTo` applies its starting values immediately on creation (`true`) or waits until the tween actually begins (`false`). Defaults to `true` for `from`/`fromTo`, `false` for `to`.

**inertia**
Provided by the InertiaPlugin (a Club plugin). After a Draggable drag ends, inertia continues the motion with momentum and gradually decelerates, optionally snapping to target values. Simulates physical flick behavior.

**invalidateOnRefresh**
A ScrollTrigger option (`invalidateOnRefresh: true`) that calls `tween.invalidate()` when ScrollTrigger.refresh() runs, forcing GSAP to re-read starting values. Prevents stale "from" values after layout recalculation on resize.

---

## K

**keyframes**
A vars-object property that accepts an array of state objects, each optionally with its own `duration` and `ease`, describing multiple sequential animation steps within a single `gsap.to` call. Eliminates the need to chain multiple tweens for simple sequential effects. Example: `gsap.to(el, { keyframes: [{ y: -50, duration: 0.3 }, { y: 0, ease: "bounce.out", duration: 0.6 }] })`.

**kill** — see *gsap.killTweensOf*

---

## L

**label**
A named marker placed on a timeline at a specific time position. Used as a reference point in the position parameter (`"myLabel"`, `"myLabel+=0.5"`). Example: `tl.addLabel("intro", 1).to(el, { x: 100 }, "intro")`.

**lag smoothing**
A ticker feature (`gsap.ticker.lagSmoothing()`) that caps the perceived elapsed time after a long frame gap, preventing animations from jumping ahead after the browser was in a background tab.

**layout thrash**
A performance antipattern where JavaScript reads and then writes DOM layout properties in alternating calls, forcing the browser to recalculate layout repeatedly. GSAP avoids this internally; you should batch your own reads and writes and never read layout inside a GSAP onUpdate.

---

## M

**markers**
A ScrollTrigger debug option (`markers: true`) that renders colored lines and labels in the viewport showing the `start` and `end` positions of both the trigger element and the scroller. Remove before production.

**matchMedia** — see *gsap.matchMedia*

**motion tokens**
Design-system tokens (CSS custom properties or JS constants) that store animation values — duration, ease curve names, distance — centrally. Referenced in GSAP vars objects so the whole product's motion personality can be changed from one place.

**MotionPathPlugin**
A GSAP plugin (free with a Club license; check current docs) that animates a target along any SVG `<path>` element or an array of points. Supports `autoRotate`, percentage-based path offsets, and alignment to arbitrary path segments. Example: `gsap.to(el, { duration: 3, motionPath: { path: "#myPath", align: "#myPath" } })`.

---

## N

**nested timeline**
A timeline added as a child of another timeline using `.add(childTimeline, position)`. The child's internal `timeScale` and playhead are controlled by the parent. Enables modular, composable animation architecture.

**normalizeScroll**
A ScrollTrigger utility that standardizes scroll behavior across browsers and devices, particularly useful for preventing the iOS bounce effect and enabling scroll-jacking on mobile.

---

## O

**onComplete**
A vars-object callback invoked once when a tween or timeline finishes its final iteration. Does not fire on each repeat; use `onRepeat` for that.

**onRepeat**
A vars-object callback invoked at the start of each repeat cycle (after the first play-through).

**onReverseComplete**
A vars-object callback invoked when a tween or timeline finishes playing in reverse (reaches time 0).

**onStart**
A vars-object callback invoked the first time a tween's playhead begins moving forward.

**onUpdate**
A vars-object callback invoked on every render frame while the tween or timeline is active. Useful for syncing non-GSAP state with animation progress.

**opacity**
A standard CSS property GSAP animates natively via the CSSPlugin. Prefer `autoAlpha` when you also need `visibility` toggling for accessibility. Unlike `autoAlpha`, bare `opacity: 0` still allows pointer events.

**overwrite**
A vars-object property that controls how conflicting tweens on the same target are handled. `"auto"` (default in GSAP 3) kills only the overlapping properties of existing tweens; `true` kills all existing tweens on the target; `false` lets them coexist. Example: `gsap.to(el, { x: 100, overwrite: "auto" })`.

---

## P

**paused**
A vars-object boolean (`paused: true`) that creates a tween or timeline without starting it. Control it later with `.play()`, `.seek()`, `.reverse()`, etc.

**pin**
A ScrollTrigger option that keeps the trigger element (or another specified element) fixed in the viewport while the user scrolls through the animation's scroll distance. GSAP inserts a spacer element to preserve document flow. Example: `ScrollTrigger.create({ trigger: ".panel", pin: true })`.

**pinSpacing**
A ScrollTrigger option that controls whether GSAP adds compensating space below (or beside) a pinned element to push subsequent content down. Set to `false` to skip the spacer (useful for stacked full-screen panels).

**position parameter**
The optional last argument to timeline methods like `.to()`, `.from()`, `.add()` that specifies *where* in the timeline the tween is inserted. Accepts: absolute seconds (`1.5`), label strings (`"intro"`), label-relative offsets (`"intro+=0.2"`), relative offsets from the end (`"<"` for "same start as last", `"-=0.3"` for overlap), and more.

**prefers-reduced-motion**
A CSS media feature (`@media (prefers-reduced-motion: reduce)`) that signals the user has requested minimal motion. Always query this in JS (`window.matchMedia("(prefers-reduced-motion: reduce)")`) or via `gsap.matchMedia` and substitute safe, non-spatial alternatives (fade only, no large translations).

**progress**
A normalized 0–1 value representing how far a tween or timeline has advanced through its duration (0 = start, 1 = complete). Readable and settable via `.progress()`; setting it lets you jump to any point. Example: `tl.progress(0.5)` jumps to the midpoint.

---

## Q

**quickSetter**
A GSAP utility that returns a high-performance function for setting a single property on a single target, bypassing the full tween API. Ideal for pointer-tracking or scroll-synced effects called on every frame. Example: `const setX = gsap.quickSetter(el, "x", "px"); setX(mouseX)`.

**quickTo**
Similar to quickSetter but returns a function that *tweens* to a new value each call, smoothly catching up rather than jumping. Useful for smooth cursor-following. Example: `const moveX = gsap.quickTo(el, "x", { duration: 0.3 }); moveX(mouseX)`.

---

## R

**repeat**
A vars-object integer specifying how many *additional* times a tween plays after the first. `repeat: 2` means 3 total plays. `repeat: -1` loops infinitely.

**repeatDelay**
A vars-object number (seconds) that inserts a pause between each repeat cycle. Does not apply before the first play. Example: `gsap.to(el, { x: 200, repeat: 3, repeatDelay: 0.5, duration: 0.6 })`.

**repeatRefresh**
A vars-object boolean that forces GSAP to re-calculate starting values (and any function-based values) at the start of each repeat cycle. Essential when using dynamic or randomized function values in combination with `repeat`.

**requestAnimationFrame**
The native browser API that calls a callback before the next repaint, synchronized with the display refresh rate. GSAP's ticker wraps `requestAnimationFrame` and provides lag smoothing, the ability to run multiple subscribers at once, and fallback mechanisms.

**revert** — see *gsap.context*; also callable on individual tweens/timelines via `.revert()` to restore targets to their pre-animation state.

**reverse**
Calling `.reverse()` on a tween or timeline plays it backward from the current playhead position. Reverses both direction and easing. A timeline playing in reverse plays its children in reverse order at their correct mirrored times.

---

## S

**scrub**
A ScrollTrigger option that ties the animation's playhead directly to the scroll position instead of triggering it as a one-shot. `scrub: true` links them 1:1; `scrub: 0.5` adds a lag (in seconds) so the animation lethargically catches up to scroll, creating a smooth drag feel.

**ScrollTrigger**
The flagship GSAP plugin for scroll-driven animations. Links any GSAP tween or timeline to scroll position, page sections, or a custom scroller, with pinning, scrubbing, snapping, and batch capabilities. Requires `gsap.registerPlugin(ScrollTrigger)`.

**ScrollTrigger.batch**
A ScrollTrigger utility that groups multiple elements and fires coordinated `onEnter`/`onLeave` callbacks in batches, useful for staggered reveal animations on lists of cards. More efficient than creating individual ScrollTriggers per element when all elements share the same animation pattern.

**ScrollTrigger.refresh**
Forces ScrollTrigger to recalculate all start/end positions, typically called after layout changes (e.g., after images load, after font swap). Call sparingly; GSAP calls it automatically on window resize.

**seek**
Calling `.seek(time)` or `.seek("label")` on a tween or timeline jumps the playhead to that position without playing. Useful for programmatic scrubbing or debugging. Example: `tl.seek("chapter2")`.

**snap**
In a ScrollTrigger context, `snap` causes the scroll position to snap to defined progress values or incrementally spaced steps after the user stops scrolling. In a Draggable context, `snap` rounds the final position to a grid or set of values.

**stagger**
A vars-object property that offsets the start time of a tween across multiple targets. Accepts a simple number (seconds between each target's start), or a configuration object for complex patterns. Example: `gsap.to(".card", { opacity: 1, stagger: 0.1 })`.

**stagger from**
A stagger config key (`from`) that controls which element in the target array animates *first*. Values include `"start"` (default), `"end"`, `"center"`, `"edges"`, `"random"`, or an index number. Example: `stagger: { each: 0.1, from: "center" }`.

**stagger grid**
A stagger config that treats the targets as a 2D grid, calculating stagger delays based on each element's distance from a focal point in grid-space rather than DOM order. Requires specifying `grid: [rows, columns]` or `grid: "auto"`. Example: `stagger: { each: 0.05, grid: "auto", from: "center" }`.

**start / end**
ScrollTrigger options defining where in the scroll the animation begins and ends, expressed as strings describing the relationship between the trigger element and the scroller viewport. Format: `"triggerEdge scrollerEdge"`. Example: `start: "top center"` means "when the top of the trigger meets the center of the viewport." Accepts pixel offsets and percentages too.

**SVG transform**
GSAP normalizes SVG transforms to use the same CSS-like system as HTML, accounting for browser inconsistencies in SVG `transform-origin`. Always set SVG transform origins via GSAP's `svgOrigin` or `transformOrigin` rather than directly in SVG attributes.

---

## T

**target**
The element(s), object(s), or selector string that a tween animates. GSAP accepts a single element, an array, a NodeList, a selector string, or a generic JavaScript object with numeric properties.

**timeScale**
A multiplier on a tween's or timeline's playback speed. `timeScale(2)` plays twice as fast; `timeScale(0.5)` plays in slow motion; `timeScale(-1)` plays in reverse. Can be tweened itself for smooth speed ramps.

**timeline**
A container that sequences and overlaps multiple tweens (and nested timelines) on a single shared playhead. Created via `gsap.timeline(vars)`. Provides a single control point for play, pause, reverse, seek, and timeScale across all children.

**toggleActions**
A ScrollTrigger option that defines what happens to the linked animation at four scroll events: `onEnter`, `onLeave`, `onEnterBack`, `onLeaveBack`. Each accepts `"play"`, `"pause"`, `"resume"`, `"reset"`, `"restart"`, `"complete"`, `"reverse"`, or `"none"`. Example: `toggleActions: "play pause resume reverse"`.

**toggleClass**
A ScrollTrigger option that adds a CSS class to a target element when the trigger is active and removes it when inactive. Useful for combining GSAP with CSS transitions or utility-class styling.

**transform**
The CSS property GSAP decomposes into individual components: `x`, `y`, `z`, `rotation`, `rotationX`, `rotationY`, `scaleX`, `scaleY`, `skewX`, `skewY`. Animating these individual components is more composable than animating the raw `transform` string and avoids conflicts between multiple tweens on the same element.

**transformOrigin**
A vars-object string (e.g., `"50% 50%"`, `"top left"`) that sets the pivot point for rotations and scaling. GSAP applies it via inline style, overriding CSS. SVG elements use `svgOrigin` for coordinate-space accuracy.

**trigger element**
The DOM element (or selector) that ScrollTrigger watches. When this element's position crosses the `start` boundary in the scroller, the associated animation fires. Can differ from the animated element.

**tween**
The atomic animation unit in GSAP — an object that interpolates one or more properties of one or more targets over a duration. Created by `gsap.to`, `gsap.from`, `gsap.fromTo`, or `gsap.set`. A tween has its own playhead, callbacks, and control methods.

---

## U

**unit**
GSAP infers CSS units from existing computed styles but you can specify them explicitly in string values: `"100px"`, `"50%"`, `"90deg"`, `"2rem"`. Mixing units in from/to is supported via GSAP's internal unit conversion.

---

## V

**vars object**
The configuration object passed as the last argument to `gsap.to`, `gsap.from`, etc. Contains the target property values to animate, plus special GSAP keys like `duration`, `ease`, `delay`, `stagger`, `repeat`, `onComplete`, and so on. GSAP distinguishes "special" keys from "property" keys internally.

**vestibular motion**
The inner-ear–based motion perception system that some users rely on more acutely, making large translations, rotations, and parallax effects nauseating or disorienting. Respect `prefers-reduced-motion` to avoid triggering vestibular discomfort. Replace spatial animations with opacity fades or subtle scale changes.

---

## W

**will-change**
A CSS property hint (`will-change: transform, opacity`) that tells the browser to promote an element to its own compositor layer in advance. GSAP's `force3D` effectively does this during animation. Over-applying `will-change` to many elements can waste GPU memory — use it on elements that are *about to* animate, not globally.

---

## Y

**yoyo**
A vars-object boolean that makes a repeating tween play forward then backward alternately, like a yo-yo. Requires `repeat` to be set. `yoyoEase` allows a different ease on the backward pass. Example: `gsap.to(el, { x: 200, repeat: -1, yoyo: true, duration: 0.8 })`.

**yoyoEase**
A vars-object property that specifies a *different* ease for the backward (yoyo) pass of a repeating animation. Accepts any GSAP ease string or `true` (reverses the forward ease). Example: `yoyoEase: "power4.in"`.

---

## Z

**z / zIndex**
GSAP can animate the CSS `z-index` property and the 3D `z` transform component (depth on the Z axis). Animating `z` implies a 3D transform context and triggers GPU compositing; `zIndex` remains a layout property and should be changed sparingly to avoid stacking-context repaints.

---

*Always verify plugin availability, licensing tiers, and API signatures against the current [GreenSock documentation](https://gsap.com/docs/).*
