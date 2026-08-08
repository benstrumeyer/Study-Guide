Gsap. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/high-level-lesson.md)
5. [First Tween And The Property Model](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L01-first-tween-and-the-property-model.md)
6. [Easing The Feel Of Motion](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L02-easing-the-feel-of-motion.md)
7. [Timelines Sequencing And Control](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L03-timelines-sequencing-and-control.md)
8. [Stagger And Keyframes](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L04-stagger-and-keyframes.md)
9. [Scrolltrigger Fundamentals](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L05-scrolltrigger-fundamentals.md)
10. [Responsive And Resilient Scrolltrigger](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L06-responsive-and-resilient-scrolltrigger.md)
11. [Performance And The Rendering Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L07-performance-and-the-rendering-pipeline.md)
12. [Accessibility And Motion Preferences](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L08-accessibility-and-motion-preferences.md)
13. [The Plugin Ecosystem Flip Motionpath Draggable](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L09-the-plugin-ecosystem-flip-motionpath-draggable.md)
14. [Architecting Large Animation Systems](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/lessons/L10-architecting-large-animation-systems.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/gsap/dictionary.md)


Part 1. Index.

GSAP, Professional Web Animation.
From "I tweened opacity once" to "I orchestrate complex, performant animation systems."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: first tween and the property model
L02: easing the feel of motion
L03: timelines sequencing and control
L04: stagger and keyframes
L05: scrolltrigger fundamentals
L06: responsive and resilient scrolltrigger
L07: performance and the rendering pipeline
L08: accessibility and motion preferences
L09: the plugin ecosystem flip motionpath draggable
L10: architecting large animation systems


Part 2. Rubric.

GSAP, Professional Web Animation: Self Assessment Rubric (1, 10).

GSAP (GreenSock Animation Platform) rewards layered learning. The first few levels are genuinely approachable; the upper levels require you to think about the browser's rendering pipeline, accessibility ethics, and software architecture simultaneously. Use this rubric to find your honest starting point, most working developers land somewhere between 3 and 6, even if they've shipped animated UIs before.

Rate yourself on what you can do without looking it up mid task, not on what you've vaguely seen.

Specifics such as exact version numbers, plugin pricing tiers, and API signatures evolve, always cross reference the official GSAP documentation (gsap.com/docs) for current details.


Part 3. Concepts.

GSAP, Professional Web Animation.

GSAP (GreenSock Animation Platform) is the industry standard JavaScript animation library, fast, precise, and framework agnostic. It runs everywhere, handles transforms, CSS properties, SVG, canvas, and arbitrary numeric object properties through one consistent API, and ships a plugin ecosystem that covers scroll, physics, layout transitions, path motion, and drag. This ladder climbs from a first tween to architecting a maintainable motion system for a real product. Work each rung until the practice handle feels obvious before moving up. Always verify specifics, plugin availability, tier requirements, and API details, against the current GSAP documentation.

Rung 1, Beginner Your First Tween and How GSAP Sees Properties.

Cluster: gsap.to / gsap.from / gsap.fromTo; targets (selector strings, DOM elements, arrays, NodeLists); the vars object; duration and delay; how GSAP reads and writes any numeric property, CSS, transforms, SVG attributes, and plain JS object properties, through a unified property model rather than a CSS only animation.

GSAP does not operate through stylesheets; it drives values frame by frame via a shared requestAnimationFrame loop, which means it can animate anything with a number in it. gsap.to animates from the current state to the vars you specify; gsap.from treats the vars as the starting state and animates to where the element currently sits; gsap.fromTo locks both ends explicitly so the animation is fully self contained and repeatable regardless of prior state. Understanding which method to reach for, and why fromTo exists, is the single most clarifying concept for beginners.

Handle: Animate a single card from off screen to its resting position using gsap.from, then reproduce the exact same motion with gsap.to and gsap.fromTo, and explain out loud why fromTo exists and when you would need it.

Rung 2, Beginner Easing: The Feel of Motion.

Cluster: Why linear motion looks robotic; the standard ease families (power, sine, expo, circ, back, elastic, bounce); ease modifiers (in / out / inOut); configurable ease parameters; steps eases; the GSAP Ease Visualizer as a working tool; matching ease intent to context (entrance vs exit vs attention vs delight).

Easing is the difference between animation that feels mechanical and animation that feels alive. Each ease family has a character, expo accelerates or decelerates dramatically and suits bold entrances; back overshoots its target slightly for a springy feel; elastic rings; bounce thuds. The modifier (in, out, inOut) controls where the acceleration energy is concentrated. Steps eases produce frame by frame discrete jumps useful for sprite sheets or counting effects. Use the Ease Visualizer to build intuition rather than memorizing names.

Handle: Take the same 800 ms move from rung 1 and render it five times side by side, each with a different ease. Write a one sentence justification for which ease belongs on an entrance, which on an exit, and which on a playful bounce interaction.

Rung 3, Novice Timelines: Sequencing and Playback Control.

Cluster; chaining tweens; the position parameter (absolute seconds, relative offsets and, label strings, and label relative offsets); defaults inheritance; playback controls (play, pause, reverse, restart, seek, timeScale); nesting timelines for reusable, composable sequences.

A timeline is a container that treats its member tweens as a single controllable object. Without timelines, chaining animations requires nesting callbacks or carefully calculated delays, a maintenance nightmare. The position parameter is the core power: it lets you place tweens at absolute times, relative to the previous tween's end, or anchored to named labels, enabling complex overlapping sequences with a single readable chain. Timelines can be nested inside other timelines, making reusable animation modules that snap into larger sequences without their internal timing leaking out.

Handle: Build a multi step intro sequence (logo, headline, CTA button) as a single timeline using the position parameter and labels, then wire play / pause / reverse buttons to that one timeline object and confirm the whole sequence responds as a unit.

Rung 4, Novice Stagger and Keyframes: Many Targets, Multi Step Motion.

Cluster: Stagger basics (a plain number) and advanced stagger config (amount vs each, from, grid, axis, ease, repeat); animating arrays and NodeLists of targets in one tween; keyframes in array form and object / percent form for multi step motion inside a single tween; combining stagger with keyframes.

Stagger lets one tween drive dozens of targets with cascading start times, no manual looping required. The advanced stagger config object turns simple cascades into spatially aware patterns: grid radiates the delay from a center cell, a corner, or any position in a 2D grid; ease bends the timing distribution across the group. Keyframes move a single tween past the A to B limitation: you describe a sequence of property states, and the tween interpolates through all of them in order, optionally with per keyframe eases and durations. Combining grid stagger with per item keyframe paths produces choreography that would otherwise require dozens of manual tweens.

Handle: Animate a grid of items in with a grid aware stagger radiating from center, where each item follows a multi step keyframe path (e.g., scale up, translate, then settle) rather than a straight A to B move.

Rung 5, Intermediate ScrollTrigger: Tying Motion to the Scrollbar.

Cluster: Registering plugins with gsap.registerPlugin; trigger, start, end, and the start/end string syntax (, etc.); toggleActions vs scrub; markers for debugging; pin; the conceptual difference between play on enter animations and scrubbed (scroll linked) animations; onEnter / onLeave / onLeaveBack / onEnterBack callbacks; basic refresh behavior on window resize.

ScrollTrigger is the most widely used GSAP plugin and the one most likely to produce subtle bugs if you do not understand the measurement model. Start and end strings describe positions as pairs: a point on the element and a point on the viewport. Scrubbing binds the timeline's playhead directly to scroll position, the animation only progresses as the user scrolls, which feels physical but requires you to think about timeline duration differently. Pinning holds an element in viewport relative position while the page continues to scroll past it, enabling immersive section transitions. Markers should be removed before shipping; they exist only to make start/end positions visible during development.

Handle: Build a section that pins while a timeline scrubs to scroll position, with markers on during development. Correctly identify the start/end strings needed relative to viewport and element edges, then remove markers before calling it done.

Rung 6, Intermediate Responsive, Resilient ScrollTrigger Systems.

Cluster: gsap.matchMedia for breakpoint scoped animations; ScrollTrigger.refresh and when layout shifts invalidate measurements; invalidateOnRefresh; coordinating multiple ScrollTriggers; ScrollTrigger.batch for entrance reveals at scale; containerAnimation for horizontal scroll; cleanup with revert and proper teardown in SPAs.

A ScrollTrigger measurement taken at desktop viewport dimensions is wrong on mobile, and if you do not scope or clean up, you get stacking, double init, and ghost animations across route changes. gsap.matchMedia provides a breakpoint system that mirrors CSS media queries: each context block runs, then cleanly reverts when the condition no longer matches, applying the correct animation set for the current viewport. ScrollTrigger.batch is the correct tool for long lists of reveal animations, it groups visible targets into batches and staggers them on enter, avoiding hundreds of individual ScrollTrigger instances. invalidateOnRefresh tells a tween to re read its starting values after a refresh, which prevents stale measurements when layout has shifted.

Handle: Take the rung 5 pinned section and make it correct across breakpoints using matchMedia. Batch a long list of cards into staggered entrance reveals. Prove it survives resize and simulated route changes without leaking or mismeasuring.

Rung 7, Advanced Performance: Animating With the Browser, Not Against It.

Cluster: Why transform and opacity are cheap (compositor thread) and why layout/paint properties like width, top, left, are expensive; avoiding layout thrash; force3D and when GPU promotion helps or hurts; the cost and correct, sparing use of; gsap.ticker and the single shared rAF loop; quickSetter / quickTo for high frequency pointer driven updates; batching reads and writes; profiling with browser DevTools Performance panel.

GSAP is fast, but it cannot save you from animating expensive properties. The browser's compositor thread can move and fade elements without touching layout, but the moment you animate width, height, top, left, padding, or most color properties, you force layout recalculation every frame, which collapses frame rate. quickTo (and the older quickSetter) bypass tween overhead for cursor followers and slider driven values where you need raw speed. Overusing wastes GPU memory and can cause its own jank. Profiling is not optional at this rung, hypotheses about what is slow must be validated in the Performance panel before and after a fix.

Handle: Profile a janky scroll driven animation, identify the expensive properties causing paint or layout, refactor onto transform and opacity, add a quickTo driven pointer follower, and show a measurable before/after improvement in frame time using the browser Performance panel.

Rung 8, Advanced Accessibility: Respecting prefers reduced motion.

Cluster: What actually requests (attenuate vestibular triggers, not "remove all animation"); reading the preference via window.matchMedia in JS and via gsap.matchMedia conditions; designing a reduced motion variant that provides meaningful, non vestibular feedback; specific vestibular triggers to avoid (large scale parallax, spinning, rapid zooming, full viewport sweeps); responding to live changes in OS preference; focus management, ARIA, and not trapping users in animated intermediate states.

is a user consent signal, not a kill switch. Users who set it often have vestibular disorders where certain motion causes genuine physical harm, disorientation, nausea, or migraine. The correct response is not to strip all feedback but to replace large spatial motion (slides, parallax, scale changes) with fades, subtle opacity shifts, or instant state transitions that convey the same information without triggering symptoms. gsap.matchMedia is the cleanest integration point because the reduced motion branch is co located with the full motion branch and reverts automatically when the preference changes at the OS level. Accessibility at this layer is both a legal consideration in many jurisdictions and a basic respect for users.

Handle: Add a reduced motion branch to the rung 6 system using gsap.matchMedia so users with the preference set receive an accessible, non vestibular variant. Verify it updates live when the OS setting changes mid session.

Rung 9, Expert The Plugin Ecosystem: Flip, MotionPath, Draggable.

Cluster: Flip for state change animation (record state becomes mutate DOM becomes Flip.from) and the FLIP technique intuition (First, Last, Invert, Play); MotionPathPlugin for animating along SVG paths or explicit point arrays with align and autoRotate; Draggable for pointer and touch dragging, bounds, inertia (via the separate InertiaPlugin), and snapping; how plugins layer onto the core tween/timeline model without changing it; registering plugins; tree shaking considerations; awareness that some plugins are part of a paid Club tier, verify current documentation for which features require a license.

These three plugins cover the interaction patterns most likely to appear in a professional brief: reordering layouts gracefully, cinematic path following motion, and drag and drop with physics. The FLIP technique underpinning the Flip plugin is a mental model worth internalizing even if you implement it manually, record DOM state before a change, apply the change, compute the delta, then animate from the inverted delta back to zero. MotionPathPlugin requires SVG path data or coordinate arrays and handles the math of moving along a curve, including orienting the element to the path's tangent. Draggable abstracts pointer, touch, and wheel events into a unified interface with configurable snap targets and optional momentum via InertiaPlugin.

Handle: Build a layout that animates between two arrangements with Flip on a reorder trigger, sends an element along a curved MotionPath, and makes a panel Draggable with bounds and snap, all three wired into one coherent interaction.

Rung 10, Master Architecting Large Animation Systems.

Cluster: gsap.context for scoping, cleanup, and framework integration; reusable animation factories and a shared motion language (design tokens for duration and ease); gsap.defaults and gsap.config for global tuning; coordinating dozens of timelines and ScrollTriggers without conflicts; integration patterns in React, Vue, and other component lifecycles (setup on mount, revert / cleanup on unmount); preventing double init and memory leaks; building a documented, testable, maintainable motion layer for a product team.

At production scale, the enemy is drift, each engineer applies their own durations and eases, animations conflict, ScrollTriggers leak across route changes, and the codebase accumulates disposable one off tweens. A motion system answers this with a small shared module: a token file (canonical durations, a curated ease palette), factory functions that return timelines rather than running them immediately, and gsap.context wrapping every component's animation block so it can be reverted cleanly on unmount. The module is the contract between design intent and implementation; it makes motion reviewable, refactorable, and consistent without requiring every engineer to hold the full GSAP API in their head.

Handle: Design a small animation system module, ease/duration tokens, two or three reusable timeline factories, gsap.context scoped mount/cleanup for a component, and a light registry coordinating active ScrollTriggers, then prove it mounts, reverts, and re mounts cleanly across simulated navigation without leaking instances or mismeasuring scroll positions.


Part 4. High Level Lesson.

GSAP, Professional Web Animation: The Complete Mini Course.

GSAP (GreenSock Animation Platform) is the industry standard JavaScript animation library. It is fast, precise, and framework agnostic: it animates CSS transforms, plain CSS properties, SVG attributes, and arbitrary numeric fields on plain JS objects through one unified engine, and it ships a plugin ecosystem covering scroll driven motion, layout state transitions, path following, and drag interactions. By the end of this lesson you will be able to: write and reason about tweens and timelines; choose easing with intention; choreograph large groups of elements; wire animation to scroll position and make that wiring survive resize, breakpoints, and SPA navigation; animate without fighting the browser's rendering pipeline; respect correctly; wield the Flip/MotionPath/Draggable plugin layer; and architect a maintainable, team scale motion system.

The ten levels build on each other in a straight line: tween becomes feel (easing) becomes sequence (timelines) becomes scale (stagger/keyframes) becomes scroll binding becomes resilience becomes performance becomes accessibility becomes the specialist plugin layer becomes architecture. Nothing here is optional trivia, each level's concepts are load bearing for the next.

Always verify specifics, plugin availability, tier requirements (free vs. paid Club GSAP), and exact API details, against the current GSAP documentation at gsap.com/docs, since these evolve across releases.

How to use this lesson.

Read it top to bottom once for the full arc, then use it as a reference during voice Q&A, ask "explain stagger's amount vs each again" or "walk me through the FLIP technique" and dig into any level. The Glossary at the end is a fast lookup for any term you hear and forget.

The 10 Level Map.

Level 1, Your First Tween and How GSAP Sees Properties.

Capability: Call, and against a selector string, DOM element, or array of targets, understand the vars object, and explain why GSAP's property model is not CSS only.

Cluster: gsap.to / gsap.from / gsap.fromTo; targets (selector strings, DOM elements, arrays, NodeLists); the vars object; duration and delay; the unified property model spanning CSS, transforms, SVG attributes, and plain JS object properties.

Teaching.

A tween is an instruction, not a hand drawn frame sequence: tell GSAP who to animate (the target), what to change (properties), how long it takes (duration), and how it feels (ease). GSAP renders every frame in between via a shared requestAnimationFrame loop. You never write requestAnimationFrame yourself and never manually interpolate.

The three tween factories share a signature but differ in which end of the journey you describe, the common case. GSAP reads the target's current state at tween start and interpolates toward the values you declare., you declare the starting values; GSAP treats the element's current (already final) state as the destination. This is the classic "enter from off screen" pattern, the element is already at its resting CSS position, and from makes it arrive there., both ends are declared explicitly. GSAP ignores whatever the live state is.

Why does fromTo exist if from can do the same thing? Because gsap.from reads live state at tween start time, and live state can drift: if a prior tween already moved the element, or the function that creates the tween runs more than once, gsap.from silently animates toward whatever the element happens to be at right now, not toward the value you originally intended. fromTo removes that ambiguity: both endpoints are pinned in code and cannot drift. Prefer fromTo any time a tween may fire more than once or both endpoints matter to correctness.

Every tuning knob lives in the vars object (or toVars for fromTo). GSAP splits its keys into two categories: properties to animate (x, opacity, rotation, scaleX, anything numeric it recognizes on the target) and special control keys it does not interpolate, duration (seconds, default 0.5), delay, ease, repeat, yoyo, stagger, onComplete/onStart/onUpdate, id, paused.

The deepest concept in this level is the unified property model: GSAP does not write to stylesheets. For transforms (x, y, rotation, scale) it manages its own transform cache so that animating x never clobbers an independently set rotation, unlike hand writing a single transform string, where every component must be re specified together. Non transform CSS (opacity, backgroundColor, borderRadius) goes through GSAP's bundled CSS plugin. SVG attributes (cx, cy, r, strokeWidth) are handled directly. And for plain JavaScript objects, not DOM elements at all, GSAP tweens numeric fields directly, which is what makes it usable for canvas state, audio parameters, or WebGL uniforms. The rule: if it's numeric and nameable, GSAP can tween it, this is what separates GSAP from CSS animations, which are fundamentally CSS only.

Targets accept a CSS selector string, a direct DOM element reference (React ref, etc.), an array of elements/selectors (flattened), or a plain object. GSAP defaults positional values (x, y) to pixels; override with unit strings.

Prove it.

Animate a card from off screen to its resting position using gsap.from, then reproduce the identical motion with gsap.to (pre setting the start state via gsap.set) and with gsap.fromTo. Explain out loud why fromTo exists, specifically, what breaks if gsap.from fires from a function called multiple times while a previous tween has already moved the target.

Level 2, Easing: The Feel of Motion.

Capability: Choose an ease family and modifier (in/out/inOut) deliberately for a given intent, entrance, exit, attention, instead of defaulting to linear or leaving ease unset everywhere.

Cluster: Why linear motion looks robotic; standard ease families (power, sine, expo, circ, back, elastic, bounce); ease modifiers; configurable ease parameters; steps eases; the GSAP Ease Visualizer; matching ease intent to context.

Teaching.

An ease is a function mapping normalized time t (0 becomes 1) to normalized progress p (0 becomes 1, or briefly outside that range for overshoot eases). linear is, constant velocity, no personality, the "robot door" that snaps open with no sense of weight. Named eases encode a character: power2.out decelerates like a car braking smoothly; elastic.out oscillates past the target like a rubber band; bounce.out thuds like a dropped ball approaching from one side without ever passing it. You never write these mapping functions, you name them, but understanding that elastic's p briefly exceeds explains why an elastic element visibly overshoots.

Every family comes in three modifiers, determined by where the acceleration happens, slow start, accelerates toward the end (a car pulling away from a stoplight)., fast start, decelerates toward the end (a car braking to a stop). This is the natural default for most families because physical objects decelerate into rest., slow fast slow, symmetrical, reads as deliberate.

Standard families:
Power (power1, power4), the workhorses; polynomial curves, higher number = more exaggerated. power2 is closest to natural physical motion and the default choice for professional UI; power1 is gentle/subtle; power4 is dramatic/theatrical.
Sine, smooth sinusoidal arc, no hard corners; ideal for seamless looping (breathing/pulsing) because start and end velocities match.
Expo, extremely aggressive, near zero movement then a slam into full speed (or reverse); dramatic, cinematic, easy to overuse.
Circ, similar character to expo but based on a circular arc, slightly smoother at the extremes; a middle ground between power4 and expo.
Back, overshoots the target briefly then settles; overshoot amount is parametric ( default, exaggerated). back.out signals arrival ("I'm here!") for modals/cards; back.in creates wind up anticipation before something launches off screen.
Elastic, oscillates past the target multiple times before settling, tuned by amplitude and period. The most attention commanding ease; reserve for isolated delight moments (a success checkmark), never for structural/navigation transitions.
Bounce, like a ball hitting the floor; discrete diminishing impacts, never passes the target (unlike elastic). More literal, less elegant; good for playful/game UI.
Steps, a quantized staircase, not a smooth curve at all: jumps through 12 discrete states. Essential for sprite sheet frame stepping.

Configurable eases, back, elastic, and others accept parameters in parentheses; these are not arbitrary and should be tuned by eye, not by guessing.

The GSAP Ease Visualizer (gsap.com/ease visualizer) is a core workflow tool, not a nice to have: pick a family, drag the sliders, watch a live preview, copy the generated string. The correct habit is: need a new ease becomes open visualizer becomes tune becomes copy becomes paste, not five rounds of edit and refresh guessing, especially for non linear parameters like elastic's amplitude/period which interact non linearly.

Matching intent to ease (a practical cheat sheet): entrance becomes power2.out/power3.out (energy on arrival); exit becomes power2.in (accelerates away, doesn't linger); modal appearing becomes; state change/toggle becomes power2.inOut (symmetrical, deliberate); looping idle becomes sine.inOut; hero cinematic reveal becomes expo.out; playful delight becomes; sprite animation becomes; dragging/scrubbing becomes linear (let user input define motion).

A subtlety worth internalizing: setting ease on a sets the default for tweens that don't specify their own, but if your entrances, exits, and attention getters all share that one default, they will all feel identical. Set a sensible timeline default, then override per tween where intent differs.

Prove it.

Take the same 800ms move from Level 1 and render it five times side by side, each with a different ease (linear, power2.in, power2.out, back.out(1.7), elastic.out(1,0.3)). Write one sentence justifications for which ease belongs on an entrance, which on an exit, and which on a playful bounce interaction.

Level 3, Timelines: Sequencing and Playback Control.

Capability: Build sequences with, place tweens using the position parameter (absolute times, / offsets, labels), use defaults inheritance, and drive the whole sequence with play/pause/reverse/restart/seek/timeScale; nest timelines for reuse.

Cluster; chaining tweens; the position parameter; defaults inheritance; playback controls; nesting timelines.

Teaching.

Real interfaces orchestrate many things, not one. Wiring that with independent calls and manual delay arithmetic is a maintenance nightmare, change one duration and every downstream delay is wrong. A timeline fixes this: it's a container with its own internal playhead running from 0 to the timeline's total duration, and every tween added to it is placed at an offset on that internal clock. Crucially, a timeline is itself an animation object, it has play, pause, seek, timeScale, so once built, you control an entire multi element sequence with one method call, the same way you'd control a single tween. This scales cleanly from two tweens to two hundred.

Once a tween lives inside a timeline, it delegates playback to the parent: you call, not. If a tween isn't animating, check the parent timeline's state, not the tween's.

The position parameter is the single most important concept in this lesson. Every timeline method (to, from, fromTo, add) accepts an optional last argument specifying where on the timeline's clock to place the tween:

Omitting the position parameter defaults to (sequential, start right after the previous tween ends). Real motion design almost always wants deliberate overlap and staggered timing rather than pure sequence, and the position parameter is how you get it without ever touching delay.

defaults on are inherited by every child tween unless overridden per tween, the timeline's version of a shared CSS custom property, letting you change duration/ease for the whole sequence in one place.

Playback controls: play, pause, reverse (plays backward from the current playhead position, not from the end, so reversing near t=0 does almost nothing visible), restart (jump to 0, play forward), (jump instantly, no play), (speed multiplier, invaluable for slow motion debugging), (get/set normalized position, the foundation of scroll scrubbed animation in Level 5).

Labels are named markers used both as position anchors for later tweens  and as seek targets. They're more stable than relative offsets as a sequence grows, a relative is always calculated from whatever tween was most recently added, which can drift as you insert more tweens; a label's absolute position doesn't.

Nesting: because a timeline is itself an animation object, places one timeline inside another, playing as a single unit. This is the key to composable, reusable animation modules, build a "card reveal" timeline as a standalone factory function, it wherever needed, at any nesting depth. Note: a nested child's own state is still respected inside a parent, never set on a timeline you intend to nest, reserve that flag for top level, manually controlled timelines.

Prove it.

Build a multi step intro sequence (logo, headline, CTA button) as a single timeline using the position parameter and labels, then wire play/pause/reverse buttons to that one timeline object and confirm the whole sequence responds as a unit.

Level 4, Stagger and Keyframes: Many Targets, Multi Step Motion.

Capability: Stagger a group with both a simple number and an advanced config object (distinguishing amount from each, using from, grid, axis, stagger ease), and express multi step motion inside one tween via keyframes (array and percent forms), combining both without a tangle of separate tweens.

Cluster: Stagger basics and advanced config; animating arrays/NodeLists in one tween; keyframes (array and object/percent form); combining stagger with keyframes.

Teaching.

A tween against a multi element target (array or matching selector) is one Tween instance internally, not a hidden loop, one object in the playhead stack, one thing to. Stagger is a property on that tween's vars telling GSAP how to offset each target's individual start time within the tween's own duration.

Three levels of stagger control:
Plain number, each element starts 0.1s after the previous, in DOM order. Total duration grows by.
Config object, where the distinction between amount and each is the single most important idea: each is a fixed gap between consecutive starts (total wave time scales with item count, 20 items no 0.1s each = 1.9s spread); amount is a fixed total time budget divided across all elements (add more items and each gap shrinks, but the wave always finishes in the same wall clock time). Use each when the gap feeling should stay constant; use amount when the wave duration should stay constant, important for responsive layouts where item count varies.
Grid aware stagger, adding grid (either, inferred from bounding boxes, or explicit ) tells GSAP to measure spatial distance from each element to the from origin and use that distance, not DOM order, to compute the offset. This produces the "ripple from center" effect. axis controls whether that distance is radial (null, circular ripple), horizontal only (, vertical stripe sweep), or vertical only (, horizontal stripe sweep). from sets the origin: (DOM order, default), (reversed), (radiates outward), (radiates inward from corners), or a specific index.

Keyframes solve a different problem: a single tween normally moves target(s) straight from A to B. Keyframes let one tween pass through multiple waypoints. Two equivalent syntaxes:
Array form, each step starts where the last left off; steps can carry individual duration/ease.
Percent/object form, keys are percentages of total duration (, ), mirroring CSS syntax, useful when porting existing CSS animations or thinking in "it should peak at 60%" terms.

Composing stagger + keyframes: the keyframe path applies to each element individually; the stagger offset determines when each element's individual multi step journey begins. A critical pitfall avoidance rule here: when using keyframes with per step eases, set the outer tween's (linear). The outer ease controls how progress is distributed across the whole tween; if it's non linear and the keyframe steps have their own eases, the two compound unpredictably. Linear outer + per step eases = clean, predictable motion.

Practical notes: is the underlying mechanism the stagger config object uses, callable directly for custom non grid layouts. repeat/yoyo on a stagger tween gives each element its own phase offset infinite loop (useful for idle/loading states). For very large collections, animate only transform/opacity (compositor friendly, see Level 7) since the scheduling cost of one tween is low but per frame style application to hundreds of DOM nodes is not free.

Prove it.

Animate a grid of items in with a grid aware stagger radiating from the center, where each item follows a multi step keyframe path (e.g., scale up, translate, then settle) rather than a straight A to B move.

Level 5, ScrollTrigger: Tying Motion to the Scrollbar.

Capability: Register ScrollTrigger, configure trigger/start/end with the full string syntax, distinguish toggleActions from scrub, use markers for debugging, pin an element, and wire onEnter/onLeave/onEnterBack/onLeaveBack.

Cluster: gsap.registerPlugin; trigger/start/end string syntax; toggleActions vs scrub; markers; pin; play on enter vs scrubbed animation; callbacks; basic refresh on resize.

Teaching.

ScrollTrigger is a plugin, shipped separately from core GSAP and inert until registered. Skip this and the scrollTrigger key is silently ignored, the tween just plays immediately on load as if there were no scroll connection at all, with no error. Registration is idempotent.

Every ScrollTrigger describes a scroll distance range using three properties. trigger is the DOM element (or selector) that anchors the calculation. start/end are two word strings of the form, e.g. means "the top edge of the trigger element meets the center of the viewport." Valid edge keywords: top, center, bottom; pixel offsets  and percentages are also valid. Think of it as two rulers sliding past each other, the page and the viewport, and start/end are the tick marks where the animation region opens and closes.

Two mutually exclusive playback modes answer different questions:
toggleActions answers "did the reader reach this section?", a tripwire. It's a four slot string, each slot one of play/pause/resume/reset/restart/complete/reverse/none. Default is (play once on enter, do nothing else). A common pattern: plays forward on enter and reverses when scrolling back past start.
scrub answers "how far through this section is the reader?", it ties the animation's playhead directly to scroll position within the region. snaps 1:1; (or any number) adds that many seconds of lag so the playhead "catches up" to scroll for a smoother, more cinematic feel. When scrub is active, toggleActions is ignored entirely, the two are mutually exclusive; pick one.

freezes the trigger element (or ) in the viewport while the scroll region is active; ScrollTrigger auto inserts compensating padding so downstream content doesn't jump. This is how "sticky feature sections" are built, content scrolls past a pinned panel, or a scrubbed timeline plays out while the section holds still.

draws labeled, colored lines on the page during development showing exactly where start/end land, for both the scroller (viewport) and the trigger (document). This turns hours of "why does it fire too early" debugging into a five second visual check. Remove markers before shipping, leaving them in is a classic, embarrassing shipped bug.

Callbacks fire at the same four moments as toggleActions: onEnter, onLeave, onEnterBack, onLeaveBack, plus a continuous where self.progress is a 0, 1 value, useful for driving non GSAP side effects like a progress bar or analytics event.

recalculates all cached positions; called automatically (debounced) on window resize, and you should call it explicitly after any DOM change ScrollTrigger doesn't know about (images loading, accordions opening). The full resilience story is Level 6.

A performance note that plants a seed for Level 7: scrubbing calls on every scroll event, so if the scrubbed properties are layout triggering (left, top, width) you get continuous reflow; animate x/y/scaleX/scaleY/opacity instead.

Prove it.

Build a section that pins while a timeline scrubs to scroll position, with markers on during development. Correctly identify the start/end strings needed relative to viewport and element edges, then remove markers before calling it done.

Level 6, Responsive, Resilient ScrollTrigger Systems.

Capability: Use gsap.matchMedia to scope animations to breakpoints, know when/how to call ScrollTrigger.refresh, understand invalidateOnRefresh, implement ScrollTrigger.batch for reveals at scale, wire containerAnimation for horizontal scroll, and clean up via revert in SPAs.

Cluster: gsap.matchMedia; ScrollTrigger.refresh and layout shift invalidation; invalidateOnRefresh; coordinating multiple ScrollTriggers; ScrollTrigger.batch; containerAnimation; cleanup with revert.

Teaching.

A ScrollTrigger measures the DOM once, synchronously, at initialization, element positions, document height, viewport size, and caches those pixel offsets. This is deliberate: getBoundingClientRect on every scroll tick would be far too expensive. But it means any subsequent layout change, resize, font swap, late loading image, class toggle, makes the cached model drift from reality, like a surveyor who measured a field and refuses to re measure after someone plows new furrows overnight. Three disciplines keep this honest: scope (which animations exist at which breakpoints), refresh (know when measurements go stale and recompute), and cleanup (kill what you no longer need).

re runs measurements for every active ScrollTrigger. GSAP calls it automatically (debounced) on window resize, so you rarely call it for resize yourself, but you must call it explicitly after layout changes resize doesn't cover, or for late images.

on a tween tells GSAP to re read that tween's starting/computed values whenever refresh runs. Without it, function based values  get computed once at init and the result is cached, refresh recalculates positions but reuses the stale computed number, so the animation slides too far or not far enough after a resize. This matters most for tweens whose values depend on viewport relative math.

is the idiomatic breakpoint system, it wraps window.matchMedia but adds the crucial behavior that animations declared inside a condition callback are wrapped in a. When the media query stops matching, GSAP automatically calls, undoing every tween and killing every ScrollTrigger created inside. You never manually check window.innerWidth mid tween or hand kill specific ScrollTriggers, you declare what exists at each breakpoint and the system maintains the boundary:

solves the "entrance reveal at scale" problem: one ScrollTrigger per card in a list of 80 means 80 position calculations and 80 scroll listeners, expensive and unnecessary. batch groups elements that enter the viewport in the same scroll "moment" via a single intersection strategy and fires one callback with an array of matched elements, letting you run one staggered tween on the group. batchMax bounds how many elements land in a single callback.

containerAnimation links a ScrollTrigger's progress to another GSAP animation (typically a horizontal scroll tween) rather than to page scroll, enabling nested scroll driven effects inside a container that is itself being scrubbed.

Cleanup in SPAs: a ScrollTrigger created inside a component that unmounts without cleanup keeps firing against elements that may no longer exist, silent errors, wrong animations on the next page, memory pressure. is the lifecycle safe scoping tool: create a context, do all your GSAP work inside its callback, store the context, and call on unmount, it kills every tracked tween/ScrollTrigger and removes inline styles. Passing a scope element as the second argument scopes selector strings to that subtree, preventing a selector from accidentally matching a different component's cards.

Prove it.

Take the Level 5 pinned section and make it correct across breakpoints using matchMedia. Batch a long list of cards into staggered entrance reveals. Prove it survives resize and simulated route changes without leaking or mismeasuring.

Level 7, Performance: Animating With the Browser, Not Against It.

Capability: Distinguish compositor only properties from layout/paint triggering ones, use force3D and deliberately, use gsap.ticker and quickTo/quickSetter for high frequency updates, and profile jank in DevTools.

Cluster: Why transform/opacity are cheap (compositor thread) and why width/top/left/ are expensive; layout thrash; force3D; sparing; gsap.ticker; quickSetter/quickTo; batching reads/writes; DevTools Performance profiling.

Teaching.

Every rendered frame passes through up to five pipeline stages, in order: JavaScript (your code runs) becomes Style (computed styles recalculated) becomes Layout/reflow (browser recalculates every box's position and size) becomes Paint (pixels rasterized into layer bitmaps) becomes Composite (layers assembled and pushed to screen). Skipping later stages is always faster. transform and opacity skip layout and paint entirely, touching only composite, handled by a dedicated compositor thread separate from the main thread, so these updates never block the main thread even under JS load. Every other geometric/visual property (width, height, top, left, margin, padding, ) forces layout and/or paint. Animating left versus x/translateX is not a style preference, it is a pipeline depth choice: left forces layout 60 times a second; x never does.

Layer promotion: for the compositor to handle an element independently, it must be promoted to its own GPU texture. Browsers do this automatically when a transform/opacity animation starts. hints the browser to promote early, before the animation begins, but every promoted layer costs GPU memory, and blanket application ( on hundreds of elements, or globally in CSS) can make things slower than no promotion at all by exhausting GPU memory and inflating compositing overhead. Apply it surgically: add it in onStart, remove it in onComplete. GSAP's own force3D option (default ) triggers this promotion automatically for transform tweens and demotes afterward to save memory.

Layout thrash is the anti pattern of interleaving DOM reads and writes in a loop, reading offsetWidth forces a layout flush to guarantee accuracy, and if you then write a layout changing style and read again next iteration, you force a full recalculation every iteration. Fix: batch all reads before all writes. GSAP handles this internally for properties it controls (read once, write per tick), the discipline is on your surrounding code, especially inside onUpdate/gsap.ticker callbacks, where calling getBoundingClientRect/offsetWidth/scrollTop after GSAP has already written transform values forces a mid frame layout recalculation.

gsap.ticker is GSAP's single shared requestAnimationFrame loop, every tween, timeline, and ScrollTrigger rides it. Registering your own competing requestAnimationFrame loop for custom per frame logic (canvas drawing, physics, pointer tracking) doubles rAF overhead and can desync by a frame relative to GSAP's own renders; instead use so custom logic fires on the same heartbeat, in the right order.

quickSetter/quickTo solve the high frequency update problem: calling inside a mousemove handler allocates a full new tween object per event (200 events/sec = 200 allocations/sec = eventual GC pauses and dropped frames). returns an optimized setter that snaps a value instantly with no allocation, ideal for raw high frequency values. is the same idea but with smooth interpolation, each call updates the destination of one persistent internal tween rather than spawning a new one, the correct primitive for a smooth cursor follower.

Profiling: open DevTools Performance panel, record while interacting, watch the frame chart, bars exceeding the 16.7ms budget (60fps) are colored red/yellow. Click a frame to see its flame chart: a tall purple block is Layout, a tall green block is Paint; if these repeat every frame during your animation, you're triggering layout/paint in the loop. The Layers panel (More tools becomes Layers) shows which elements are promoted and how much GPU memory they consume, useful for catching over application. Always profile on the slowest target hardware (or with CPU throttling), not your dev machine.

Prove it.

Profile a janky scroll driven animation, identify the expensive properties causing paint or layout, refactor onto transform and opacity, add a quickTo driven pointer follower, and show a measurable before/after improvement in frame time using the browser Performance panel.

Level 8, Accessibility: Respecting prefers reduced motion.

Capability: Read via both native matchMedia and gsap.matchMedia, design a reduced motion variant that provides meaningful non vestibular feedback, avoid vestibular triggers, respond to live OS level preference changes, and manage focus/ARIA correctly.

Cluster: What actually requests; reading it in JS and via gsap.matchMedia; designing meaningful reduced motion variants; specific vestibular triggers to avoid; responding to live changes; focus management and ARIA.

Teaching.

is a real consent signal tied to real physical harm: users with vestibular disorders can experience genuine disorientation, nausea, or migraines from motion that doesn't correspond to their body's actual physical movement, the inner ear's vestibular system cross references visual motion against physical motion, and a mismatch (sitting still while the screen convincingly "moves") triggers symptoms. Estimates put vestibular dysfunction at roughly one in three adults at some point in their lives. Designers rarely see this in feedback because affected users simply leave rather than complain.

The beginner mistake is treating this as a kill switch, "disable all animation when the flag is set." That breaks the UI in a different way: buttons give no feedback, transitions have no continuity cue, the interface feels dead or broken. The correct mental model: reduced motion is a different motion budget, not zero motion. Design two experiences that achieve the same communication goals with a different instrument palette, like a film score using piano instead of full orchestra for a quiet scene, telling the same story.

Specific triggers to eliminate in the reduced branch: large spatial displacement (an element sliding 300px), spinning/rotation (especially continuous), zooming (scale changes that feel like rushing toward/away from the viewer), and parallax (one of the most common triggers, foreground/background moving at different rates relative to scroll). Fades, small transforms, color transitions, and instant layout changes are generally safe and should be preserved, not stripped, a fade on a modal entry orients the user to what appeared; removing it is disorienting.

Reading the preference, but critically, the preference can change live while the page is open (users toggle it in OS settings mid session), and the MediaQueryList fires a change event. Checking only once at page load silently breaks for anyone who toggles later. is the preferred pattern precisely because it's a real live listener under the hood, when the OS setting changes, GSAP tears down the stale branch's tweens/ScrollTriggers and re runs the callback fresh, at zero extra implementation cost:

Replacement strategy table: slide in hero (translateX) becomes fade in (opacity); scroll scrubbed parallax becomes no parallax, natural scroll flow; continuous spinning loader becomes static icon or opacity pulse; route zoom transition becomes instant show/hide or fast crossfade; staggered fly in becomes staggered fade in with the same rhythm (stagger timing preserved, spatial movement removed); scale up modal becomes opacity fade, scale pinned at 1. scrub is banned in the reduced branch, any continuous scroll coupled motion is exactly the uncoupled visual movement that triggers symptoms, regardless of how small the values are; replace with or drop the ScrollTrigger.

Interactive feedback must survive, hover states, button presses, focus indicators should still animate, just without spatial movement (a subtle opacity or color shift is safe and important for usability; a UI that goes completely still on interaction reads as broken).

Focus/ARIA: elements revealed by animation must remain focusable in correct order; a common GSAP specific mistake is autoAlpha (GSAP's combined opacity+visibility shorthand) staying at 0 if a reveal tween gets interrupted mid branch switch, always explicitly animate to in the reduced branch, and manage in onComplete for anything that must receive keyboard focus, so users are never trapped in a hidden intermediate state.

Prove it.

Add a reduced motion branch to the Level 6 system using gsap.matchMedia so users with the preference set receive an accessible, non vestibular variant. Verify it updates live when the OS setting changes mid session (test both via DevTools' Rendering panel emulation and the actual OS accessibility setting).

Level 9, The Plugin Ecosystem: Flip, MotionPath, Draggable.

Capability: Use Flip to animate DOM state changes (record becomes mutate becomes Flip.from), animate along SVG/coordinate paths with MotionPathPlugin, build draggable interfaces with bounds/inertia/snapping via Draggable, and understand how plugins layer onto the core model without changing it.

Cluster: Flip and the FLIP technique (First, Last, Invert, Play); MotionPathPlugin (align, autoRotate); Draggable (bounds, inertia via InertiaPlugin, snapping); plugin registration and tree shaking; awareness of paid Club tier plugins.

Teaching.

Think of GSAP's core as a precision lathe, it interpolates numbers beautifully but doesn't natively solve layout transition math, path following math, or drag physics math. Plugins are attachments that solve those specific hard problems without changing the underlying model: every plugin still outputs tweens, still sits on timelines, still obeys duration/easing. Everything from Levels 1, 8 carries forward completely.

Plugin registration  exists specifically to support tree shaking: if plugins auto registered on import, bundlers couldn't prove unused ones were safe to strip, bloating every build. Explicit registration, done once, at app startup, never inside a component, keeps bundles lean. Licensing: GSAP has a free tier and a paid Club GSAP tier; at time of writing Flip, MotionPathPlugin, and Draggable are free, while some others (MorphSVG, SplitText, the full InertiaPlugin) require Club membership, but the exact mapping changes, so verify current tier status at gsap.com before shipping.

Flip mechanizes the FLIP technique (First, Last, Invert, Play), a UI pattern for animating layout state changes that the DOM defines, not GSAP: (1) First, record every element's current position/size via before any DOM change; (2) Last, make the DOM mutation (reorder, reparent, resize), elements jump instantly to new positions; (3) Invert, offset each element back to its old visual position using a transform, so nothing appears to have moved yet; (4) Play, animate those transform offsets back to zero, so elements glide from old to new position. The browser only does one real layout pass (at the mutation step); the visible animation is entirely compositor friendly transforms. must be called before mutation, call it after and there's no delta to invert. runs steps 3, 4 and returns a real GSAP timeline, fully composable, nestable, chainable. The option temporarily makes elements during the transition to prevent layout reflow mid animation (but clips against any ancestor with ). onEnter/onLeave callbacks handle elements that entered or left the recorded set during mutation.

MotionPathPlugin animates a target along an SVG or an explicit array of points, sampling path length internally and computing (x, y) per tick, sparing you painful manual SVG length math. Key options inside the motionPath vars key: path (SVG path element/selector or point array); align (offsets the element so it visually tracks the path, accounting for its own size, is almost always correct); autoRotate (rotates the element to match the path's tangent, true for automatic, or a numeric degree offset if the asset's default facing doesn't match the tangent direction); alignOrigin ( fractions specifying which point of the element tracks the path, is center); start/end (0, 1 fractions to animate only part of the path). Point arrays get a Catmull Rom spline through them, tunable via curviness (0 = straight segments, higher = loopier). The path itself doesn't need to be visible, SVG tracks are common.

Draggable wraps pointer/touch events and feeds position back through GSAP's own transform pipeline, so dragged elements never conflict with GSAP driven transforms the way raw element.style.left manipulation would. returns an array of instances. Key options: type (, or ); bounds (selector, element, or explicit rect, constrains drag range); (continues motion with momentum after release, decelerating to a stop, requires the separate, Club tier InertiaPlugin; without it, silently does nothing on CDN builds or throws in a bundler); snap (a function, or functions, receiving the post inertia resting value and returning a corrected/snapped value, this is where grid snapping or magnetic docking lives); edgeResistance (rubber band feel near bounds, higher = stiffer); lifecycle callbacks onDragStart/onDrag/onDragEnd where this is the Draggable instance (this.x, this.y, ). To move a Draggable element programmatically via GSAP, animate it then call to resync internal state. In SPAs, call on teardown or listeners leak.

Composition: all three plugins produce or consume standard tweens/timelines, so you can add a timeline into a master timeline as a labeled section, scrub a MotionPath tween with ScrollTrigger, or have a Draggable's onDragEnd trigger a Flip transition, the same tween becomes timeline becomes ScrollTrigger stack from Levels 3, 6, just with new inputs.

Prove it.

Build a layout that animates between two arrangements with Flip on a reorder trigger, sends an element along a curved MotionPath, and makes a panel Draggable with bounds and snap, all three wired into one coherent interaction (e.g., a shuffle button that Flips a card grid, then auto launches a token flight; a sidebar the user can drag and snap independently).

Level 10, Architecting Large Animation Systems.

Capability: Use gsap.context to scope and clean up all tweens/ScrollTriggers per component, define a shared motion language via tokens, write animation factories that return (not play) timelines, set gsap.defaults/gsap.config globally, coordinate many timelines/ScrollTriggers without conflict, and integrate lifecycle safely into React/Vue/etc.

Cluster: gsap.context for scoping/cleanup/framework integration; reusable animation factories and shared motion tokens; gsap.defaults/gsap.config; coordinating many timelines/ScrollTriggers; integration patterns across component lifecycles; preventing double init and leaks; documented maintainable motion layer.

Teaching.

At product scale, the failure mode is drift: every engineer picks their own duration numbers and eases by feel, animations start conflicting, ScrollTriggers leak across route changes, and the codebase fills with disposable one off tweens nobody can audit, the hero, the modal, and the carousel end up feeling like three different products. The fix mirrors how a visual design system solves the analogous problem for colors and spacing: name your values, build components (here: factory functions) that consume those named values, and centralize teardown so nothing outlives what created it.

is the mechanism: it executes fn immediately, and while it runs, tracks every tween, timeline, and ScrollTrigger GSAP creates inside it (not by magic, those factories route through the same GSAP scheduler the context hooks into). It returns a context object with, killing every tracked animation and resetting targets to their pre animation state, and, for registering additional cleanup or animations after initial creation. The optional scope argument (an element or ref) lets selector strings inside the callback resolve relative to that subtree, preventing the classic bug where a selector matches the wrong component's cards on a page with multiple mounted instances. Mental model: every animation created inside a context gets a colored sticky note; revert peels off every note of that color, tweens, timelines, ScrollTriggers, gone.

sets property defaults inherited by every tween created after the call (not retroactively, call it once at app entry, before any component renders, or some animations will inherit tokens and some won't). is distinct: engine level flags (auto sleep behavior, unit preferences) rather than animation properties.

Why double init breaks everything: in frameworks with strict mode or HMR, setup functions can run twice against the same DOM. Without cleanup between runs you get doubled tweens, doubled ScrollTriggers, doubled listeners, and the resulting erratic timing is hard to debug because the symptom is far from the cause. The canonical fix is the context pattern: create context in setup, in teardown, so if teardown runs before the next setup (as it does in every well implemented lifecycle), there's no accumulation.

Factories vs. direct calls: a direct call is hard to reuse or coordinate. A factory, a pure function that takes DOM references and returns a paused, configured timeline rather than playing it, separates configuration from playback. This lets a page transition coordinator, or any factory's output without knowing its internals, and makes the animation testable in isolation.

A motion system module is the concrete shape this takes: a tokens file (the only place raw duration numbers/ease strings are written, stagger rhythms) that everything else imports from; a defaults/init module calling gsap.registerPlugin and gsap.defaults/gsap.config once at startup; a set of factories (pure functions returning paused timelines, consuming tokens); a ScrollTrigger registry, a Map from string IDs to instances, exposing register/get/kill/killAll, so page transitions can killAll before tearing down a page without accidentally killing persistent UI (a sticky nav) that wasn't registered; and a lifecycle hook (React's useEffect/Vue's onMounted/Svelte's onMount) that wraps factory calls in gsap.context, stores the context, and calls on unmount.

The mount revert remount test is the canonical correctness proof: render a component, verify the animation played, unmount (triggering revert), verify styles cleared and registry entries removed, remount, verify it works correctly a second time. This is the regression test for double init and leaks, and should be extended to real router navigation (forward/back/forward again), not just a unit test harness, since real navigation has different timing (outgoing unmounts while incoming mounts).

Common failure patterns worth internalizing: running a factory outside a context (its output is untracked and won't be reverted); holding a timeline reference across a revert boundary and calling on the now dead timeline; forgetting to scope selectors (unscoped matches every instance on the page); calling from inside a ScrollTrigger callback (causes a recursive refresh loop, push to next tick with instead); and using as a substitute for, killTweensOf kills tweens on a target but doesn't reset inline styles or kill ScrollTriggers; it's a targeted interruption tool, not a lifecycle tool.

Prove it.

Design a small animation system module, ease/duration tokens, two or three reusable timeline factories, gsap.context scoped mount/cleanup for a component, and a light registry coordinating active ScrollTriggers, then prove it mounts, reverts, and re mounts cleanly across simulated navigation without leaking instances or mismeasuring scroll positions.

Glossary.

autoAlpha, Shorthand controlling opacity and CSS visibility together; at it also sets (removing the element from the accessibility tree and pointer events); rising above restores.

autoRotate, MotionPathPlugin option rotating an element to face its direction of travel along the path; true aligns to the tangent, or pass a numeric degree offset.

autoSleep, A gsap.ticker setting: how many frames of inactivity before the ticker pauses itself to save CPU.

back (ease), Overshoots the target briefly before settling; overshoot amount is parametric.

bounce (ease), Simulates a ball bouncing to a stop; approaches from one side, never passes the target.

callbackScope, Sets the this context for callbacks (onStart, onUpdate, etc.) within a tween/timeline.

circ (ease), Circular arc based, similar character to expo but smoother at extremes.

compositor (thread), The GPU adjacent browser thread that assembles pre painted layers and pushes them to screen; transform/opacity changes on a promoted layer never touch the main thread.

containerAnimation, ScrollTrigger option linking progress to another GSAP animation (e.g., a horizontal scroll tween) instead of page scroll.

defaults inheritance, Shared vars set once via, inherited by every child tween unless overridden.

delay, Seconds a tween waits before starting; local to that tween (inside a timeline, prefer the position parameter instead).

Draggable, Plugin making elements draggable via pointer/touch, with bounds, inertia (via InertiaPlugin), and snapping.

duration, Seconds a tween takes for one forward pass; default 0.5.

ease, Controls the tween's rate of change curve; named families (power, sine, expo, circ, back, elastic, bounce, steps) each with // modifiers.

FLIP technique, First, Last, Invert, Play: capture element position/size before a layout change, then animate only the difference via transforms, converting an expensive layout animation into a cheap compositor one.

Flip (plugin), Mechanizes FLIP: snapshots, computes and plays the inverse animation, returning a real timeline.

force3D, Controls whether GSAP promotes an element to a compositor layer via; (default) promotes during animation and demotes after.

from / gsap.from, Tween factory: vars define the start state; the target's current computed state becomes the destination.

fromTo / gsap.fromTo, Tween factory requiring explicit start and end vars; ignores live state entirely; most deterministic of the three factories.

GSAP Club plugins, Premium plugins requiring a paid membership (varies over time, verify current list at gsap.com); ScrollTrigger, Flip, MotionPathPlugin, Draggable are free at time of writing.

gsap.context, Scopes all tweens/timelines/ScrollTriggers created inside a callback to one object; kills them all and resets targets. Essential for component lifecycle cleanup.

gsap.defaults, Sets vars object defaults inherited by every tween created after the call, project wide.

gsap.matchMedia, Runs different animation setups per CSS media query, auto reverting each context when the query stops matching; used for both responsive breakpoints and.

gsap.registerPlugin, Required one time call registering a plugin (ScrollTrigger, Flip, etc.) before use; supports bundler tree shaking.

gsap.set, Instant (zero duration) property application; internally a tween.

gsap.ticker, GSAP's single shared requestAnimationFrame loop; all tweens/timelines/ScrollTriggers ride it; custom per frame logic should use rather than a competing rAF.

gsap.to, Tween factory animating from the target's current state to the declared vars.

gsap.utils, Namespace of animation independent helpers: clamp, mapRange, pipe, random, shuffle, snap, toArray, distribute, selector, and more.

immediateRender, Controls whether from/fromTo applies starting values immediately on creation vs. waiting until the tween begins.

inertia, Physics based momentum continuing after a Draggable release, via the separate InertiaPlugin (Club tier).

invalidateOnRefresh, ScrollTrigger option forcing GSAP to re read a tween's starting/computed values whenever refresh runs; essential for function based, viewport relative values.

keyframes, Array or percent object vars property describing multiple sequential states inside one tween.

label, Named marker at a specific timeline position; used as both a position anchor and a seek target.

layout thrash, Interleaving DOM reads and writes in a loop, forcing repeated layout recalculation; fixed by batching all reads before all writes.

markers, ScrollTrigger debug option drawing labeled start/end lines on the page; remove before shipping.

motion tokens, Named constants (duration, ease, stagger rhythm) that centralize a product's motion vocabulary.

MotionPathPlugin, Animates a target along an SVG path or point array, handling length sampling and tangent based rotation.

overwrite, Controls how conflicting tweens on the same target resolve; (default) kills only overlapping properties, true kills all, false lets them coexist.

pin, ScrollTrigger option freezing the trigger element in the viewport for the scroll region's duration, with auto inserted compensating space.

position parameter, The optional last argument to timeline methods (to/from/fromTo/add) specifying where the tween is placed: absolute seconds, / relative offsets, a label, or label+offset.

power (ease), Polynomial ease family (power1, power4); power2 is the natural feeling workhorse.

prefers reduced motion, CSS media feature signaling the user's OS level request for less motion; values reduce and. Not a kill switch, a request to avoid vestibular triggers while preserving meaningful feedback.

progress, Normalized 0, 1 tween/timeline position; settable to jump to any point (e.g., ).

quickSetter, Optimized function setting one property on one target without allocating a tween object; for instantaneous high frequency updates.

quickTo, Like quickSetter but with duration/easing, smoothly catching up to new destination values on each call; for smooth cursor following.

repeat / repeatDelay / repeatRefresh / yoyo / yoyoEase, Vars controlling repetition count, inter repeat pause, re reading dynamic values each repeat, alternating direction, and a distinct backward pass ease.

revert, on a gsap.context or gsap.matchMedia instance; kills tracked animations and resets inline styles.

ScrollTrigger, The flagship scroll driven plugin; links tweens/timelines to scroll position with pinning, scrubbing, and batch capabilities.

ScrollTrigger.batch, Groups elements entering the viewport together, firing one callback per batch instead of per element; performance correct approach for long reveal lists.

scrub, Ties a ScrollTrigger's playhead directly to scroll progress; true is 1:1, a number adds that many seconds of catch up lag.

stagger, Time offset between targets in a multi target tween; plain number, or a config object with amount/each/from/grid/axis/ease.

start / end, ScrollTrigger strings of form defining the scroll region's boundaries.

target, What a tween animates: selector string, DOM element, array/NodeList, or plain JS object.

timeline, A GSAP container sequencing tweens (and nested timelines) on one shared playhead; itself a fully controllable animation object.

toggleActions, Four slot string defining discrete actions at onEnter/onLeave/onEnterBack/onLeaveBack.

transform (shorthand), GSAP's named aliases (x, y, rotation, scaleX, etc.) for individual CSS transform components, managed independently so they don't clobber each other.

tween, The atomic GSAP animation unit: interpolates one or more properties on one or more targets over a duration.

vars object, The configuration object passed to any tween factory; contains both properties to animate and special control keys (duration, ease, stagger, callbacks, etc.).

vestibular motion, Large scale spatial/rotational/zoom motion capable of triggering dizziness, nausea, or migraines in users with vestibular sensitivity; the specific category exists to let users opt out of.

will change, CSS hint promoting an element to its own compositor layer in advance of animation; costly if applied broadly or left on indefinitely, use transiently.

Verify plugin availability, Club tier licensing, and exact API signatures against the current GreenSock documentation at gsap.com/docs, these evolve across releases.


Part 5. First Tween And The Property Model.

Your First Tween and How GSAP Sees Properties.
Animation is interpolation: a tween is nothing more than an instruction to move a numeric value from A to B over time, GSAP handles the math, the timing, and the rendering.

Tier: Beginner Lesson handle: Animate a single card from off screen to its resting position using gsap.from, then reproduce the same motion with gsap.to and gsap.fromTo, and explain out loud why fromTo exists.

Intuition.

Picture a director on a film set. She doesn't draw every frame herself, she tells the actor: "Start off stage left, walk to the mark in the center, take two seconds, ease into it." That single instruction is enough. The crew handles the frames.

A tween is exactly that instruction. You tell GSAP:
Who to animate (the target, a DOM element, an object, anything)
What to change (the properties, x position, opacity, color, volume, a made up number)
How long it takes (duration)
How it feels (easing, covered fully in L02)
Any other timing details (delay, repeat, callbacks)

GSAP then plays every frame between your start state and your end state, updating the target's properties on each tick. You never write requestAnimationFrame. You never manually lerp. You just describe the destination, and GSAP drives there.

The deeper intuition: GSAP doesn't care whether it's animating a CSS property, a canvas context variable, a JavaScript object field, or a WebGL uniform. If it's numeric and GSAP can read and write it, GSAP can tween it. This is the property model, and it's what separates GSAP from CSS animations, which are fundamentally CSS only.

What's Actually Happening.

The three tween factories.

GSAP exposes three functions for creating tweens. They share an identical signature except for which end of the journey you're describing.

gsap.to, the most common. You describe the end state. GSAP reads the current state of the target at the moment the tween starts, and interpolates toward your declared values.

gsap.from, you describe the start state. GSAP reads the current state as the destination and starts from your declared values instead. This is the "enter from off screen" pattern.

gsap.fromTo, you declare both ends explicitly. GSAP ignores whatever the current state is and uses only what you provide. This is the most deterministic of the three.

Why does fromTo exist if from can do the same thing?.

gsap.from reads the target's live state at tween start time to determine the destination. That's usually fine, but it can bite you in two situations:
The element's state was already changed by a previous animation. If another tween moved the card to before yours fires, gsap.from will animate toward, not toward. Surprise.
You're inside a timeline with a delay, and properties may have shifted by the time the tween starts. The "destination" you expected may no longer be the live state.

gsap.fromTo removes that uncertainty entirely, both endpoints are declared in code and cannot drift. For complex, repeating, or multi step sequences, prefer fromTo any time both endpoints matter to correctness.

The vars object, your single configuration surface.

Every option you'll ever pass to a tween lives in the vars object (or toVars for fromTo). GSAP inspects this object and routes each key either to a property it will interpolate, or to a special control parameter it recognizes.

Properties to animate, any key that matches a DOM property, CSS variable, SVG attribute, or plain JS object field:

Special control keys, recognized by GSAP and not interpolated as properties:

You'll use duration, ease, and delay on almost every tween you write. The rest you'll reach for situationally.

How GSAP reads and writes properties, the unified property model.

This is the part most beginners don't fully appreciate, and it's what makes GSAP dramatically more powerful than CSS animations.

When you write, GSAP doesn't produce. It writes to the element's transform matrix via its own transform cache. This means:
x and y map to translateX / translateY in the transform string, but GSAP manages them as independent values, so animating x doesn't clobber a rotation you set separately.
rotation, rotationX, rotationY, skewX, skewY, scaleX, scaleY, scale all live in the same transform without interfering with each other.
CSS properties that are not transforms, like opacity, backgroundColor, borderRadius, fontSize, are handled by GSAP's CSS plugin, which is included automatically in the browser build.
For SVG elements, GSAP can animate SVG attributes like cx, cy, r, strokeWidth, etc.
For plain JavaScript objects (not DOM elements at all), GSAP animates the object's numeric fields directly, useful for canvas rendering, audio parameters, Three.js uniforms, and more.

The key rule: if it's numeric and you can name it, GSAP can tween it. The target doesn't have to be a DOM element.

Targets, who GSAP animates.

The first argument to any tween factory is the target. GSAP accepts:
A CSS selector string, GSAP queries the DOM and resolves all matching elements. If multiple elements match, they all animate identically (for per element staggering, see L04).
A DOM element reference, a React ref's, etc.
An array of elements or selectors, GSAP flattens and animates all of them.
A plain JavaScript object, GSAP tweens the object's properties, and you read the updated value yourself each frame via onUpdate.

Units and defaults.

GSAP uses pixels for positional properties (x, y) by default. You can override with string values:

For transforms (x, y, rotation, scale, etc.), always prefer the GSAP shorthand over the raw CSS transform string, it's cleaner and GSAP manages the compositing correctly.

The Workflow (copy this).

This is the exact sequence to follow every time you write a new GSAP tween from scratch.

1. Load GSAP.

For quick experiments, use the CDN:

For a real project, install via npm and import:

Check the GSAP docs for the current package name and version, it changes occasionally.

2. Set up the element's resting (final) state in CSS.

Don't use CSS to hide or offset the element for animation purposes. Let CSS define where the element belongs when everything is settled. GSAP will handle where it starts.

3. Select your target.

Decide whether to use a selector string or a direct element reference. For simple cases, selector strings are fine. For React / Vue / Svelte components, use refs so you're not relying on class names surviving a build.

4. Choose your factory.
Use gsap.from when: the element is already at its final position in CSS, and you just want it to arrive from somewhere.
Use gsap.to when: the element is at a known start state and you're driving it somewhere.
Use gsap.fromTo when: you need to be explicit about both ends, or when the tween may fire at an unpredictable time.

5. Build the vars object incrementally.

Start with just duration and the property you care about. Confirm it works. Then add ease, then delay, then callbacks. Don't write a 12 property vars object on the first try.

6. Verify in the browser.

Open DevTools. Check the element's computed styles during the animation. If something looks wrong, add an onUpdate callback and log the tweened value:

Produce the Artifact.

Here is the complete HTML file to build and study. Your task is to:
Read through the skeleton.
Fill in the three commented sections, one for gsap.from, one for gsap.to, one for gsap.fromTo.
Toggle between them (comment out two, run one) and observe that the visual result is identical.
Then answer the reflection question at the bottom out loud or in writing.

Reference solution.

Once you have attempted it yourself, compare against this:

All three produce an identical slide in. The difference is entirely in which values you manage explicitly versus let GSAP infer.

Pitfalls.
Using left/top instead of x/y.

Mistake:

Problem: left and top are CSS layout properties that trigger browser reflow on every frame. This is expensive and causes jank. They also only work if the element has.

Fix: Use x and y (which map to translateX / translateY) for all positional animation. They are compositor friendly and require no layout recalculation.
Setting animation related styles in CSS, then fighting GSAP.

Mistake: Writing in your CSS stylesheet on an element you plan to animate in. The element starts invisible in all browsers, even before JavaScript loads. But worse, when GSAP reads the "current state" for a gsap.to, it reads and tries to animate to your declared value, not from zero.

Fix: Let CSS own only the element's final, resting appearance. Use GSAP (or gsap.set) to manage any pre animation state. If you need the element invisible before JS loads (to avoid a flash), apply the hiding class from JavaScript itself:

Or use gsap.set which applies values instantly with no interpolation:
Forgetting duration and being confused by instant changes.

Mistake:

Problem: GSAP's default duration is 0.5 seconds, short enough that beginners sometimes think nothing happened, especially if they're looking at the wrong element.

Fix: Always specify duration explicitly while learning. It makes your intent clear and makes debugging easier.
Targeting a selector that matches nothing.

Mistake:

Problem: GSAP will silently do nothing. No error is thrown. This is a common source of "why isn't it animating?" confusion.

Fix: Before writing the tween, verify your selector in the DevTools console:

If it returns an empty NodeList, fix the selector first.
Running GSAP before the DOM is ready.

Mistake:

Problem: The script runs before the element is parsed, so GSAP finds nothing.

Fix: Either put your script tag at the bottom of (after all elements), or wrap in a DOMContentLoaded listener:

In modern frameworks (React, Vue, Svelte), run GSAP inside the component's mount lifecycle hook (useEffect, onMounted, onMount) for the same reason.
Confusing gsap.from in repeated contexts.

Mistake:

Problem: If a previous tween moved the card to, calling gsap.from again will animate FROM TO, not to. The destination drifts.

Fix: Use gsap.fromTo so both endpoints are pinned:

Terms Used.

Tween
A single animation instruction that interpolates one or more properties on a target from a start value to an end value over a specified duration. The word comes from "in between", the frames between keyframes that animators once drew by hand.

Target
The thing being animated. Can be a CSS selector string, a DOM element, an array of elements, or a plain JavaScript object.

vars object
The configuration object passed to any tween factory. Contains both the properties to animate (e.g., x, opacity) and GSAP control parameters (e.g., duration, ease, delay). It is the single surface through which you configure a tween.

gsap.to
Tween factory that animates to the declared values from the target's current live state.

gsap.from
Tween factory that animates from the declared values to the target's current live state. Useful for entrance animations when the element is already at its resting position.

gsap.fromTo
Tween factory that requires explicit start and end values. The most deterministic of the three; ignores the element's live state entirely.

gsap.set
Instantly applies property values to a target with no interpolation. Equivalent to a zero duration tween. Useful for setting up initial state before a gsap.to.

Duration
The length of the tween in seconds. Controlled via the duration key in vars. Defaults to 0.5, always set it explicitly while learning.

Delay
The number of seconds GSAP waits after the tween is created before it starts playing. Set via the delay key in vars.

Property model
GSAP's internal system for reading and writing properties across DOM elements, SVG, and plain JS objects through a unified interface. This is why GSAP can animate CSS transforms, SVG attributes, and arbitrary object fields using the same API.

Transform shorthand
GSAP's named aliases for CSS transform components: x, y, rotation, scale, scaleX, scaleY, skewX, skewY, rotationX, rotationY. Always prefer these over raw transform strings.

gsap.getProperty
A utility that reads a single current property value from a target, useful for debugging and for reading tweened values in onUpdate callbacks.

Going Deeper.

You now have the core vocabulary: tween factories, the vars object, the property model. Every GSAP API you encounter from here forward is a variation on these primitives.

Study next:
GSAP Ease Visualizer (gsap.com/docs/v3/Eases), Interactive tool that lets you preview every named ease and its curve. Bookmark it; you will use it constantly.
gsap.set, Read the brief docs entry. It's the same as a zero duration tween and you'll reach for it constantly to snap elements to a starting position before an animation.
The GSAP Cheat Sheet, The official quick reference covers all special vars keys in one place.

Bridge to L02 (Easing: The Feel of Motion):
You've been writing without knowing what it means. In the next lesson you'll learn the named ease families, what the in / out / inOut variants communicate emotionally, and how to use the ease visualizer to choose the right feel rather than guessing. Easing is what separates animation that feels right from animation that merely moves.


Part 6. Easing The Feel Of Motion.

Easing: The Feel of Motion.
Stop accepting default motion: choose the ease that communicates the right thing, every time.

Tier: Beginner Lesson handle: Take the same 800 ms move and render it five times side by side with different eases, then write a one sentence justification for which ease belongs on an entrance, an exit, and a playful bounce.

Intuition.

Imagine a door swinging open. A robot programmed to move at exactly constant speed would look mechanical and unsettling, the door would snap to full open with no sense of weight or momentum. But a real wooden door has physics: it starts fast (you pushed it), slows as it reaches the wall, and bounces once before settling. That trajectory, fast start, deceleration, subtle overshoot, is what we call an ease.

Now imagine you are designing that same door but digitally. You have three questions to answer:
Should it start fast or slow?
Should it end fast or slow?
Should it overshoot, bounce, or arc smoothly?

Every ease in GSAP is just a named answer to those three questions. means "start fast, decelerate to a stop", like a ball you throw across a table. means "overshoot and wobble before settling", like a rubber band snapping. means "no personality at all, robot door."

Most beginners leave ease unset or set it to for everything. That is the equivalent of choosing the same font for every word on a page. Easing is expressive typography for motion. This lesson teaches you the alphabet.

What's actually happening.

The ease function is just math.

Under the hood, every ease is a function that maps a normalized time value t (ranging from at the start of the tween to at the end) to a normalized progress value p (also nominally to, but can exceed that range for overshoot eases). GSAP multiplies p by the total distance to get the current position each frame.

For linear, the mapping is trivially. For power2.out, the mapping is approximately. For elastic.out, the mapping oscillates above 1 before settling, which is why the element overshoots and springs back.

You never have to write these functions yourself. You just name them. But knowing why an elastic ease goes past the endpoint, because p briefly exceeds, helps you avoid the confusion of "why is my element disappearing off screen?"

The three modifiers: in, out, inOut.

Every ease family comes in three flavors, determined by where in the tween the acceleration happens:

The default when you write just (no modifier) is for most families, GSAP treats ease out as the most natural default because things in the physical world tend to decelerate into their final position.

The modifier is appended with a dot:

The standard ease families.

GSAP ships with a comprehensive built in set. Here is the practical vocabulary every GSAP developer should know:

Power eases (power1 through power4).

The workhorses. They are polynomial curves, the higher the number, the more exaggerated the acceleration., gentle. Good for subtle UI transitions., the most natural feeling, closest to how physical objects move. The workhorse of professional UI., energetic. Good for hero animations., dramatic. Borders on theatrical. Use sparingly.

is essentially what you get when you write in CSS.

Sine (sine).

A smooth, organic arc based on a sine wave. Gentler than power1, with no hard corners anywhere. Excellent for continuous looping animations (breathing, pulsing) because the start and end velocities match, creating seamless loops.

Expo (expo).

Extremely aggressive, starts or ends with almost no movement and then slams into full speed (or vice versa). Visually arresting. Use for dramatic reveals, cinematic entrances, or any moment where you want the viewer to feel a burst of energy. Not for everyday UI, it will feel jarring if overused.

Circ (circ).

Similar to expo in character but based on a circular arc. Slightly smoother at the extremes. A useful middle ground between power4 and expo when you want dramatic without quite as much snap.

Back (back).

Introduces a small overshoot, the element briefly passes its target, then settles. The amount of overshoot is configurable:

back.out is ideal for UI elements that arrive, modals, tooltips, card pops, because the slight overshoot signals "I'm here!" back.in creates a wind up anticipation, good before an element flies off screen.

Elastic (elastic).

The rubber band. The element oscillates past the target multiple times before settling. Parameters control amplitude and period:

Elastic is the most attention commanding ease in the library. Use it for delightful micro interactions (a checkmark confirming success, a badge animating in) and almost never for navigation or layout transitions where it will feel chaotic.

Bounce (bounce).

Simulates a ball bouncing off the floor, discrete impacts, each smaller than the last. Unlike elastic, it never passes the target; it only approaches from one side and rebounds.

Bounce is more literal and less elegant than elastic. It works well for playful, game like interfaces and less well for refined product UIs.

Steps (steps).

Not a smooth curve at all, a quantized, staircase function that jumps between discrete states. Essential for sprite animation.

If you have a sprite sheet with 12 frames and want to step through them, is your tool. Used with background position, it drives traditional frame by frame animation.

Configurable eases via parameters.

Several families, back, elastic, rough, and slow, accept parameters that tune their behavior. The syntax is always a string with the parameters in parentheses:

These are not arbitrary numbers, each parameter has a specific meaning documented in the GSAP reference and visualizable in the ease visualizer. When you change them, immediately check the visualizer to see the effect.

The GSAP Ease Visualizer.

GreenSock maintains a live ease visualizer at. This is not a nice to have, it is a core part of the workflow. When you select an ease family and drag the parameter sliders, the visualizer shows you:
The curve shape (how progress changes over time).
A live preview animation of a box moving with that ease.
The exact string to paste into your code.

Make this your first stop when choosing or tuning an ease. The muscle memory you want is: need a new ease becomes open visualizer becomes play becomes copy string becomes paste.

The workflow (copy this).

This is the procedure for any new animation where you need to pick an ease:

1. Define the role of the animation.
Ask: Is this an entrance (something appearing), an exit (something leaving), a state change (something transforming in place), or an attention getter (a wiggle, bounce, or highlight)?

2. Pick a family based on the role.
Use the table in the "Matching ease to intent" section below as your first filter.

3. Pick the modifier.
Entrance becomes (fast arrival, settles naturally)
Exit becomes (accelerates away, doesn't linger)
State change becomes (symmetrical, reads as deliberate)
Attention getter becomes or, often with overshoot (back/elastic)

4. Open the ease visualizer.
Go to, select your family + modifier, tune any parameters. Watch the preview until it feels right.

5. Paste the string and run your animation.
Check it in context, does the eased element feel connected to the surrounding UI, or does it feel like a stranger? Adjust one step up or down in intensity (e.g. power2 becomes power3) as needed.

6. Compare against linear.
Temporarily set and play both back. If linear looks better or the same, your chosen ease may be too subtle or wrong for the context. Most of the time this comparison will reveal exactly how much personality your original ease was adding.

Produce the artifact.

Build this side by side comparison in a single HTML file. The goal is to see five eases on the same motion and write justifications, not just memorize names.

Your task after building this.

Run the file in a browser and click Play several times. Then answer these three questions in a comment at the bottom of the block:

There is no single correct answer, but the reasoning matters. Here is the argument a senior animator would make:
Entrance: power2.out, it arrives with energy and decelerates into place, which signals "I have arrived, look at me." An ease in entrance would start invisibly slow and accelerate away from the viewer just as it reaches its resting point, which reads as awkward.
Exit: power2.in, starts gently (so the user sees the element begin to leave) and accelerates out of frame, which feels like it is being pulled away. Ease out on an exit decelerates toward the edge of the screen and then stops, creating a "bang into the wall" feeling.
Playful bounce, the overshoot and return are inherently joyful and communicate energy and life. The elastic ease is the one that makes a checkmark feel like a celebration instead of a chore.

Matching ease to intent.

This table is a quick reference cheat sheet. It is opinionated but grounded in established animation principles (primarily from Disney's Twelve Principles of Animation and industry practice in UI motion design).

Pitfalls.

Pitfall 1: Using for layout transitions.

The mistake: Elastic eases look cool in isolation. Developers apply them to everything, accordion opens, sidebar slides, content reflows.

Why it fails: Elastic animations oscillate past the target. If the layout shifts while the element is mid oscillation, downstream elements that depend on that space jump around. Elastic also has a longer effective duration than its duration value suggests (the tail of the wobble adds perceived time). On a navigation animation that should feel snappy and decisive, elastic feels broken.

The fix: Reserve elastic for decorative, isolated elements. Use back.out (which overshoots once and stops) for interface arrivals. Use power2.out for anything structural.

Pitfall 2: Setting ease in on entrances.

The mistake: looks like the "energetic" choice. Beginners apply it to sliding elements and wonder why the animation feels slow and anticlimactic.

Why it fails: means slow start. An element entering the screen starts out invisible and then starts barely moving, the viewer misses the start of the animation entirely and catches only the ending burst.

The fix: Entrances almost always want. Think of the element as being thrown onto the screen: it arrives with momentum and decelerates into its resting place.

Pitfall 3: Confusing with or.

The mistake: Ease strings are case sensitive. throws a console warning (or silently falls back) because GSAP expects lowercase.

The fix: Always write eases in lowercase. If your animation feels wrong and you can't figure out why, check the console for warnings.

Pitfall 4: Not checking the ease visualizer before guessing parameters.

The mistake: A developer decides is not quite right, changes it to and refreshes, then changes it again and refreshes. After five rounds they are further from a good result than when they started.

Why it fails: Elastic parameters interact non linearly. You cannot reason about them without seeing the curve.

The fix: Open the ease visualizer first. Drag the sliders until the curve looks like what you want. Copy the generated string. One round trip, not five.

Pitfall 5: Applying a long elastic or bounce ease inside a short duration.

The mistake.

Why it fails: Elastic eases need time to oscillate. At 200 ms, the wobble is so compressed it reads as a glitch, not an animation.

The fix: Elastic works best at or longer. If you need something fast and snappy, use, it overshoots once with no oscillation and can read well at even.

Pitfall 6: Setting ease on a timeline instead of individual tweens when you need variety.

The mistake: A developer sets on the constructor and expects it to apply to all tweens inside.

What actually happens: The defaults property on a timeline sets the default for tweens that don't specify their own ease, but all tweens will share the same ease. If your entrances, exits, and attention getters all live in one timeline, they all feel the same.

The fix: Set on the timeline for your baseline, then override per tween where the intent differs:

Terms used.

Ease function, A mathematical function that maps normalized time t (0, 1) to normalized progress p (0, 1, or outside that range for overshoot eases). Determines the velocity profile of a tween.

Ease in, The acceleration happens at the end. Starts slow, finishes fast.

Ease out, The acceleration happens at the beginning. Starts fast, finishes slow. The most natural feeling direction; objects in the physical world decelerate into rest.

Ease inOut, Accelerates through the midpoint, decelerates on both sides. Symmetrical. Reads as deliberate and controlled.

Linear ease, Constant velocity throughout. No personality, no feel of weight.

Power ease (power1, power4), Polynomial eases. Higher numbers are more dramatic. The most versatile family for general UI.

Sine ease, Based on a sinusoidal curve. Extremely smooth, good for loops.

Expo ease, Extremely steep polynomial. Dramatic, cinematic. Use sparingly.

Circ ease, Based on a circular arc. Similar character to expo, slightly softer at extremes.

Back ease, Includes a brief overshoot past the target before settling. Amount of overshoot controlled by a parameter.

Elastic ease, Oscillates past the target multiple times before settling, like a spring. Controlled by amplitude and period parameters.

Bounce ease, Approaches the target from one side and bounces multiple times, like a ball hitting the floor.

Steps ease, Quantized, staircase jump. No interpolation between frames. Used for sprite animation.

Ease visualizer, The interactive tool at for previewing and generating ease strings. Should be opened before tuning parameters.

Amplitude (elastic), Controls how far the elastic ease overshoots. First parameter in.

Period (elastic), Controls how quickly the oscillations repeat. Smaller = faster oscillation, more bounces. Second parameter in.

Overshoot (back), How far past the target the back ease travels before returning. Controlled by the single parameter in.

Going deeper.

Now that you can choose an ease with intention, the next challenge is sequencing multiple tweens so they feel like one coherent piece of choreography rather than a pile of individual animations happening at the same time.

Next up, L03: Timelines: Sequencing and Playback Control. You will meet, learn the position parameter (the most powerful and most misunderstood feature in GSAP), and discover that a timeline is not just a list of tweens, it is a controllable, reversible, seekable playback object that you can hand off to a scroll handler, a click event, or a state machine.

The bridge concept to carry forward: the ease you choose for a tween is about the feel of that one move. The timeline is about the feel of the composition as a whole. Good animation needs both.

Verify all API details, ease string syntax, available families, and visualizer location, against the current GSAP documentation, as these may evolve across major versions.


Part 7. Timelines Sequencing And Control.

Timelines: Sequencing and Playback Control.
One object, total control: A timeline turns a pile of tweens into a single, seekable, reversible, composable animation object.

Tier: Novice Lesson handle: Build a multi step intro sequence (logo, headline, CTA) as a single timeline using the position parameter and labels, then expose play/pause/reverse buttons that drive the whole sequence as one object.

Intuition.

In L01 you wrote tweens. A tween is a great atomic unit, it describes what happens to one target over a fixed window of time. But real interfaces don't animate one thing. They orchestrate many things: a logo fades in, then a headline slides up 200ms later, then a CTA button pops in just as the headline lands. If you wire that with three independent calls and a pile of delay properties you get spaghetti. Change the logo duration and suddenly every downstream delay number is wrong. Add a fourth element and you're doing arithmetic in your head.

A timeline is the fix. Think of it like a film editor's timeline: a horizontal strip of time with clips placed at specific positions. Each clip is a tween. You decide where each clip starts on the strip. Once the strip is complete, you can hand it to someone and say "play this", "pause here", "go backwards", or "skip to the three second mark", and the entire composition obeys as one thing.

The key insight is that a timeline is itself an animation object. It has a play, a pause, a seek, a timeScale. Once you've built it, it behaves identically to a single tween from the outside. That means you can pause an entire complex sequence with one method call, reverse it with one method call, or nest it inside a parent timeline. The architecture scales cleanly from two tweens to two hundred.

What's actually happening.

The timeline is a container with its own playhead.

When you call, GSAP creates a new animation object with its own internal clock, a playhead that moves from 0 to the timeline's total duration. Each tween you add to the timeline gets placed at a specific offset on that internal clock.

As the playhead advances, GSAP checks which tweens are active at that moment and updates their targets accordingly. If you on a timeline that's four seconds long, GSAP instantly moves the playhead to the 2 second mark and renders every tween's state as it would appear at that exact moment, even tweens that haven't "played" yet (they jump to their starting state) and tweens that have "finished" (they sit at their ending state).

This is different from chained delay values. With delays, each tween has an absolute start time baked in at creation. If you change the first tween's duration, the second tween's start time doesn't automatically shift. With a timeline, every position is relative to the container's playhead, so changing one tween's duration propagates naturally throughout the sequence.

Tweens added to a timeline lose their independence.

Once a tween lives inside a timeline, it delegates its playback to the parent. You don't call, you call. The timeline drives the playhead; the tween just responds to where it is. This is important to understand when debugging: if your tween isn't animating, check whether the parent timeline is paused, not just the tween itself.

The position parameter: the single most important concept in this lesson.

Every method that adds a tween to a timeline, to, from, fromTo, add, accepts an optional position parameter as its last argument. This parameter tells GSAP where on the timeline's internal clock to place the start of that tween.

Three forms:

When you omit the position parameter entirely, GSAP uses, "start immediately after the previous tween ends." That default produces a purely sequential chain, which is the most common starting point. But real motion design almost never wants perfectly sequential: you want overlap, staggered arrivals, and precisely orchestrated delays. The position parameter is how you get all of that without a single delay property.

defaults inheritance.

accepts a configuration object with a defaults key. Any property in defaults is inherited by every tween added to that timeline, unless the tween overrides it explicitly. This is primarily useful for setting a shared ease or duration so you don't repeat yourself:

Change defaults.duration in one place and every tween in the sequence updates. This is the timeline's version of a CSS custom property.

Playback controls.

A timeline exposes the same playback API as a tween. The ones you'll use most:

These work at any point, before, during, or after the animation completes. A timeline remembers its position even when paused, so called after completion plays the entire sequence backwards from the end.

Labels.

Labels are named markers you plant at specific positions in a timeline. They serve two purposes: as position targets for subsequent tweens (place this tween at label "intro"), and as seek targets for playback control (jump to label "outro" when the user clicks a button). Add them with or embed them inline in the chain with at the current insertion point.

Nesting timelines.

Because a timeline is itself an animation object, you can add one timeline to another using. The child timeline plays as if it were a single tween at whatever position you specify. This is the key to composable animation: build a reusable "card reveal" timeline as a standalone function, then it wherever you need it. Nesting works to any depth.

The workflow (copy this).
Create the timeline once. Call at the top of your animation scope. Give it a option if you want manual control over when it starts. Capture the return value in a variable, you'll need it for playback control.
Set shared defaults. If most tweens share a duration or ease, put them in rather than repeating them per tween.
Add tweens with the position parameter in mind. Start by accepting the default sequential behavior. Then go back and introduce overlaps or early starts using where the motion design calls for it. Do not reach for raw delay properties, use the position parameter instead.
Add labels at meaningful moments. Anywhere you might want to seek, branch, or trigger a side effect, add a label. Think of labels as named chapters.
Wire playback controls. Attach play, pause, reverse, and restart to UI controls. Point them all at the same timeline variable. The entire sequence obeys.
Test with timeScale. Set during development so you can see exactly what's happening at each moment without waiting through full speed animation. Remove before shipping.
Nest if you repeat. If you find yourself writing the same sequence of tweens in two places, extract it into a function that returns a fresh timeline, then the result wherever needed.

Produce the artifact.

Below is a complete, runnable implementation of a three element intro sequence, logo, headline, CTA, driven by a single timeline with play/pause/reverse controls. Read it carefully, then build it from scratch in your own environment.

HTML skeleton.

JavaScript, intro.js.

What to observe after building it.
Click Pause mid animation. All three elements freeze simultaneously. There is no per tween cancellation, one pause stops the world.
Click Reverse from any paused position. The sequence runs backwards through all three elements in exact reverse order, including the overlaps.
Click Restart. The elements snap back to their from states and play again from the top.
In the browser console, run and then. The logo is already in its final position; only the headline and CTA animate.
Run and then. Watch the overlap between the logo and headline in slow motion. That overlap is subtle at full speed; at slow motion you see exactly what it buys you.

Extension challenge.

Once the base version works, try these one at a time:
Add a fourth element, a subheadline paragraph, positioned with an absolute time value instead of a relative offset. Compare how that feels vs.
Extract a function makeIntroTimeline that returns a fresh timeline each time. Call it twice and both returned timelines into a master timeline spaced 0.5 seconds apart. Observe that the second sequence starts cleanly after the first.
Wire a range to on its input event. You've built a manual scrubber, the foundation of the scroll linked animations you'll build in L05.

Pitfalls.

Pitfall 1: Using delay inside a timeline.

Symptom: A tween inside a timeline has a property, so you expect it to start 0.5 seconds after the previous one. Instead it either overlaps strangely or the timing is confusing.

What's happening: Inside a timeline, delay is applied relative to the tween's calculated start position. It does not participate in the timeline's automatic position tracking. If GSAP calculated the tween's start as 1.2s, adding pushes it to 1.7s, but the next tween's default start is still calculated from 1.2s, not 1.7s. The sequence de syncs.

Fix: Remove all delay from timeline tweens. Use the position parameter exclusively. is zero overlap; is a 0.5s gap; is absolute. Let the position parameter own all timing decisions.

Pitfall 2: Forgetting and being surprised by autoplay.

Symptom: You build a timeline and wire it to a button, but the animation fires immediately on page load before the user clicks anything.

What's happening: By default, starts playing immediately on creation. If you haven't added, the animation runs the moment the JavaScript executes.

Fix: Add to the timeline's config object whenever you want manual control:

This is the single most common source of "why is my animation playing at the wrong time" bugs.

Pitfall 3: Calling play on a completed timeline and getting nothing.

Symptom: After the animation finishes, you click the play button and nothing happens.

What's happening: When a timeline completes, its playhead sits at the end (progress = 1). play on a completed timeline moves forward from the current position, but the current position is already the end, so there's nowhere to go.

Fix: Use restart if you want to play from the beginning. Use reverse if you want to play backwards from the current (finished) position. Use play only when the timeline is paused mid sequence. If your UI only has a single "play" button, consider using to handle both cases gracefully.

Pitfall 4: Mutating the timeline after it has started.

Symptom: You add tweens to a timeline mid animation (inside an event handler or a callback), and the timing is wrong or tweens are skipped.

What's happening: Adding tweens while a timeline is playing forces GSAP to recalculate the timeline's total duration and the internal positions of all subsequent tweens. This works in simple cases but can produce unexpected behavior, especially near the end of the sequence or with complex position parameters.

Fix: Build the entire timeline before playing it. If you genuinely need to add animations dynamically, create a separate timeline for those additions rather than mutating the original.

Pitfall 5: Confusing relative offset reference point.

Symptom: You use expecting a 0.3 second overlap with the previous tween, but the overlap amount is wrong.

What's happening: The offset is relative to the end of the most recently added tween, not the end of the most recently completed tween, and not the current playhead. If the previous tween was 0.5 seconds long, starts the new tween 0.3 seconds before the previous one would have ended, so there's 0.3 seconds of overlap. If you place a tween at an absolute time and the most recently added tween ends before that, the relative offset is still calculated from that most recently added tween's end, not from your absolute placement.

Fix: When timing gets complex, use labels as anchors instead of relative offsets. Labels are stable reference points that don't shift as you add more tweens. always means 0.5 seconds after the "intro" label, no matter what else you add to the sequence.

Pitfall 6: Forgetting that reverse plays backward from current position.

Symptom: You call at the start of the animation (position near 0) and nothing visually changes because there's almost nothing to reverse.

What's happening: reverse moves the playhead backward from wherever it currently is. If the playhead is at t=0.1, reversing plays 0.1 seconds backward, almost imperceptible.

Fix: If you want to play the full sequence in reverse, either let it complete first, or call to jump to the end and reverse from there. Alternatively, use.

Pitfall 7: Nesting a paused child timeline inside a parent.

Symptom: You add a child timeline to a parent with, but the child never plays.

What's happening: The child timeline's own paused state is respected even inside a parent. A paused child stays paused even when the parent's playhead reaches it.

Fix: Do not set on a timeline you intend to nest. The paused option is for top level timelines that you control manually. Timelines meant to be nested should be created and returned without.

Terms used.

timeline, A GSAP animation container that holds tweens positioned on an internal time axis. Itself an animation object with full playback control.

position parameter, The optional last argument to timeline tween methods (to, from, fromTo, add). Accepts a number (absolute time in seconds), a relative string, a label name, or a label+offset string. Controls where on the timeline's internal clock a tween is placed.

label, A named marker at a specific position in a timeline. Used as a seek target  and as a position anchor for subsequent tweens.

playhead, The internal cursor that tracks the timeline's current position. Moved forward by play, backward by reverse, and snapped to any position by seek or progress.

defaults, A key in the config object whose properties are inherited by every tween added to that timeline unless overridden., A flag on that prevents the timeline from auto playing on creation. The timeline waits for an explicit play call.

timeScale, A multiplier on playback speed. plays at half speed; at double speed. Invaluable for debugging and for dynamic slow motion effects.

reverse, Plays the timeline backward from the current playhead position. Does not reset position before reversing.

seek, Instantly moves the playhead to a time (in seconds) or a label name, rendering all tweens at that moment without playing.

progress, Gets or sets the timeline's position as a normalized 0, 1 value (0 = start, 1 = end). Useful for scrubbing and scroll linked control.

nesting, Placing one timeline inside another via. The child timeline plays as a unit at whatever position you specify in the parent. Enables composable, reusable animation modules.

Going deeper.

You now have a composable, controllable animation system. Two immediate paths branch from here.

Stagger and keyframes (L04): The next rung takes the timeline skills you just built and adds density, animating many targets with one declaration (stagger) and packing multi step motion into a single tween (keyframes). Both compose naturally with timelines. If you want your logo reveal to cascade across five logo fragments, or your CTA to pulse twice before settling, that's the lesson.

Revisit the position parameter with complex sequences: Before moving to L04, take an existing timeline you've built and intentionally try all five position parameter forms on it, absolute, label, and label+offset. Draw the resulting timeline on paper or in a tool like the GSAP Timeline Visualizer (available in GreenSock's tools). The position parameter rewards time spent with it; it's the single mechanism that unlocks everything from precise choreography to scroll scrubbed motion.

One line bridge to L04: Stagger is what happens when you want your timeline's power applied to a group of elements simultaneously, with each element offset by a rhythm you control.


Part 8. Stagger And Keyframes.

Stagger and Keyframes: Many Targets, Multi Step Motion.
One declaration, many lives: animate a whole collection expressively, controlling rhythm, origin, and choreography, without writing a loop.

Tier: Novice Lesson handle: Animate a grid of items in with a grid aware staggered entrance radiating from the center, where each item follows a multi step keyframe path rather than a straight A to B move.

Intuition.

Picture a concert hall where a thousand musicians raise their bows at once. That is not stagger, that is a single tween applied to every element simultaneously. Now picture the same hall where the conductor cues the front row first, then the second, then the third, the ripple spreading back through the orchestra like a wave rolling toward the rear wall. That is stagger.

Stagger is about time offset. Each element in your collection gets the same animation, but each one starts a little later than the one before it. The total effect feels alive because the viewer's eye is dragged through space by the motion wave. A simultaneous entrance is a wall. A staggered entrance is a crowd.

Keyframes are a different but complementary idea. A single tween moves a target from state A to state B in a straight line (modulated by easing). But what if the journey should have a detour, rise up, then settle down, or flash bright before fading in? Keyframes let you define multiple waypoints inside one tween. The tween still has a single duration and a single target, but internally it follows several steps.

When you combine the two, stagger across a grid, keyframes along each element's path, you get motion that feels like it was hand choreographed, written in one compact block of code.

What's Actually Happening.

How GSAP Processes a Multi Target Tween.

When you pass an array (or a CSS selector that matches multiple nodes) as the first argument to, GSAP doesn't secretly write a loop for you. It constructs one Tween instance whose internal target list contains every matched element. That tween manages a single timeline position and a single vars object. Stagger is a property on that tween's vars that tells GSAP how to offset each individual target's start time within the tween's own duration.

This matters for performance: one tween in the playhead stack, one set of property calculations per frame (spread across targets), one object to when you're done.

The stagger Property: Three Levels of Control.

Level 1, A plain number.

Each card starts 0.1 seconds after the previous one. GSAP works through the NodeList in DOM order. Total duration of the tween grows by seconds on top of whatever duration you set.

Level 2, The stagger config object.

amount vs each is the single most important distinction in the stagger config object:
each: the gap between each consecutive element's start. If you have 20 cards and, the last card starts 1.9 s after the first, regardless of how many cards there are.
amount: the total time budget to divide across all elements. If you have 20 cards and, each card gets 1.2/19 ≈ 0.063 s between starts. Add 40 cards and each gap shrinks proportionally. The wave always takes the same wall clock time regardless of count.

Use each when the gap feeling should be constant. Use amount when the wave duration should be constant.

Level 3, Grid aware stagger.

When grid is provided, GSAP measures the spatial distance from each element to the from origin and uses that distance to compute the time offset. Elements closer to the origin animate first (or last, depending on configuration). This is what produces the "ripple from center" effect that looks hand crafted but isn't.

introspects the elements' bounding boxes to infer rows and columns. You can override with an explicit array if your layout is CSS Grid and the DOM order doesn't match spatial order.

axis controls whether the distance measurement is 2D radial (null), horizontal only, or vertical only. A null axis produces a circular ripple. produces a vertical stripe reveal. produces a horizontal stripe reveal.

The from value can be, DOM order, first element begins first (default), reversed DOM order, radiates outward from the center element, radiates inward from the corners, shuffled, each run looks different
A zero based index, radiates from that specific element

Keyframes: Waypoints Inside a Single Tween.

There are two syntaxes. Both produce the same result.

Array form, each object in the array is a set of properties to reach, with an optional duration override per step:

Each step begins where the previous one left off. You can give individual steps their own ease and duration. Steps without a duration share the remaining tween time equally.

Object/percent form, keys are percentages of total tween duration:

The percent form mirrors CSS keyframe syntax, which makes it easy to port an existing CSS animation into GSAP or express designs that thinking in percentages naturally (e.g., "it should peak at the 60% mark").

Composing Stagger with Keyframes.

When you put both in the same tween, the keyframe path applies to each element individually, and the stagger offset determines when each element's keyframe sequence begins. The effect: element 0 starts its multi step journey immediately, element 1 starts the same journey 0.1 s later, and so on. Each card traces an identical arc through space, just offset in time.

Note the on the outer tween. When you use keyframes, the outer ease controls how GSAP distributes progress across the whole tween, setting it to (linear) lets each step's individual ease do the work without a second layer of easing distorting the rhythm. If you set both outer ease and per step eases, they compound, which often produces unexpected acceleration.

The Workflow (Copy This).
Identify your targets. Give every card a shared class (e.g., ). Confirm the selector matches what you expect: in the console.
Set initial state with or CSS. Hide the cards before the animation runs so they don't flash in on load.
Write the keyframe path for one card. Test it on a single element first, ignoring stagger entirely. Confirm the arc feels right.
Add stagger to all targets. Replace the single element selector with the group selector and add the stagger config.
Tune amount and from. Increase amount if the wave feels rushed. Try or a specific index for from to change the radial origin.
Tune the keyframe arc. Adjust the overshoot percentage (the step) and the y offset at that step. Try different eases on individual steps.
Wrap in a ScrollTrigger or timeline trigger. Once the animation feels right on its own, integrate it into your page's trigger mechanism (covered in L05).

Produce the Artifact.

Below is a complete, self contained example. Drop it into a plain HTML file with GSAP loaded from the CDN.

Experiment checklist:
Change to and watch the ripple invert.
Change to, the ripple collapses into a vertical stripe sweep.
Change to, the wave compresses into an almost simultaneous burst.
Change to, the wave stretches into a slow cascade.
Add a third keyframe stop at to create a longer hang at the apex.
Replace the outer with and notice how the timing of each step warps.

Pitfalls.

Pitfall 1: Confusing amount and each.

Symptom: You change the number of cards in your grid and the wave speed changes dramatically, or the wave takes forever when there are many items.

Fix: If the wave duration should be independent of item count, use amount. If the gap between items should be constant (e.g., "always 80ms between adjacent cards"), use each. For responsive grids where count varies, prefer amount.

Pitfall 2: Double easing with keyframes.

Symptom: The animation feels sluggish or weird at the start, like it's easing into an ease. Individual step eases don't feel right.

Fix: Set the outer tween's. The outer ease controls how the playhead moves through the whole tween. When keyframes define per step eases, a second outer ease compounds the effect. Linear outer + per step eases = clean, predictable motion.

Pitfall 3: not detecting rows/columns correctly.

Symptom: The ripple doesn't look centered, it fans out diagonally or from the wrong element.

Cause: measures bounding boxes at the time the tween is created. If the grid hasn't been laid out yet (e.g., the tween runs before first paint, or inside a DOMContentLoaded that fires before CSS is applied), GSAP may measure all elements at position 0,0 and treat them as a single column.

Fix: Run the tween after the layout has settled. is safer than DOMContentLoaded for this. Alternatively, pass the explicit grid: (rows then columns) and bypass introspection.

Pitfall 4: Initial state flashing before.

Symptom: The cards briefly appear at full opacity before the animation makes them invisible.

Fix: Set the initial state in CSS, not only in GSAP. Either add to your CSS rule, or call synchronously in a tag in the (before the elements paint). If using a framework, set the initial state in the component's initial render, not in a useEffect.

Pitfall 5: Killing the tween while it's mid stagger.

Symptom: You kill the tween (e.g., on a route change) and some elements are left partially animated, stuck in a mid keyframe state.

Fix: Call on the tween reference, then immediately call (or reapply your known resting state) to snap every element back to a clean baseline. Storing the tween in a variable lets you kill it precisely:

Pitfall 6: Stagger on a selector that also matches parent/wrapper elements.

Symptom: The parent container gets animated alongside the children, producing a jumbled result.

Fix: Be specific. If your wrapper is also a, either change the class name hierarchy or use with querySelectorAll. Passing an array explicitly  eliminates ambiguity entirely.

Pitfall 7: Percent form keyframes with properties that don't interpolate.

Symptom: A property like display or visibility doesn't animate smoothly between keyframe steps.

Fix: GSAP animates numeric values. Non numeric properties (display, visibility, pointerEvents) can only be set at specific keyframe boundaries, not interpolated. For visibility transitions, animate opacity instead. For display, set it in a onStart or onComplete callback on the relevant step, or use autoAlpha (GSAP's combined opacity + visibility shorthand).

Terms Used.

Stagger
The time offset applied between each element in a multi target tween. Can be a plain number (gap in seconds between each element) or a config object with advanced control over amount, origin, grid layout, axis, and ease.

amount
A stagger config property: the total number of seconds to spread across all elements in the collection. The per element gap is derived by dividing amount by. Count agnostic, the wave takes the same wall clock time regardless of how many items are animated.

each
A stagger config property: the fixed gap in seconds between each consecutive element's start time. The total wave duration scales with item count.

from
A stagger config property: the origin element from which the stagger wave radiates. Accepts, or a zero based index integer.

grid
A stagger config property: tells GSAP to measure spatial distance between elements and their stagger origin, enabling true radial ripples. Accepts (GSAP infers layout from bounding boxes) or an explicit array.

axis
A stagger config property used with grid: controls whether distance is measured in 2D (null, radial ripple), horizontal only (, vertical stripe), or vertical only (, horizontal stripe).

Keyframes (array form)
A way to define multiple animation steps inside a single tween by passing an array of property objects. Each step starts where the last one ended. Steps can have individual duration and ease values.

Keyframes (percent/object form)
A way to define animation waypoints as percentages of total tween duration. Keys are strings like. Mirrors CSS syntax. A top level ease property inside the object sets the default ease across all steps.

Outer ease
The ease applied to the tween as a whole, controlling how GSAP distributes progress across the entire duration. When using keyframes with per step eases, this should typically be (linear) to avoid compounding with the step level eases.

A zero duration tween used to immediately place elements in a known state without animation. Used to establish initial state before a tween runs, or to snap elements to a clean state after killing a tween mid flight.

clearProps
A special GSAP property (valid in and as an end state in tweens) that removes inline styles GSAP has applied, restoring the element to its CSS driven state. Useful for cleanup after animations end.

Going Deeper.

Stagger + Timeline.

The examples in this lesson run the stagger tween as a standalone call. In production you will usually want it to be a beat in a larger orchestration, a hero section that first fades in a heading, then triggers the grid entrance. Drop the stagger tween into a timeline with the position parameter you learned in L03:

The repeat and repeatDelay Properties on Stagger Tweens.

Every individual element's sub tween inside a stagger can repeat. Add (infinite) and to the outer tween and you get each card pulsing on its own phase offset loop, a simple way to build an idle animation for a loading state.

Under the hood, the stagger config object uses to map element positions to time offsets. You can call distribute directly to compute custom stagger arrays, which is useful when your layout isn't a regular grid or when you want non linear spacing between elements.

Performance Note.

Stagger tweens that operate on large collections (hundreds of elements) are still a single tween object, so scheduling overhead is low. The heavier cost is the per frame style application to many DOM nodes. For very large collections, prefer animating transform and opacity only (compositor friendly properties), and consider on the items during the animation, a topic covered in depth in L07.

Bridge to L05, ScrollTrigger: You now control the shape of an animation (stagger timing, keyframe arc) and can make it feel hand crafted at any scale. The next question is: when does it run? L05 teaches you to tie the start, and optionally the entire scrubbing progress, of any tween or timeline to the user's scroll position, which is the foundation of nearly every modern marketing site.


Part 9. Scrolltrigger Fundamentals.

ScrollTrigger: Tying Motion to the Scrollbar.
Scroll as timeline: connect any GSAP animation to the scrollbar so motion lives where the reader is, not just when the page loads.

Tier: Intermediate Lesson handle: Build a section that pins while a timeline scrubs to the scroll position, with markers on during development, and correctly identify start/end relative to viewport and element.

Intuition.

Imagine a film projector where the reel advances not because of a motor, but because you push it forward by hand. You control exactly how far through the scene you are. Scroll fast and the film jumps. Scroll slow and it creeps. Stop scrolling and the film freezes mid frame. That is a scrubbed ScrollTrigger.

The other mode is simpler: a tripwire. You walk across it, the alarm fires, and it does not matter whether you crossed it quickly or slowly. A toggleActions ScrollTrigger is a tripwire, scroll past a threshold and a pre built animation plays, at its own speed, on its own clock.

Both modes are scroll driven. But they answer different questions:
toggleActions: "Did the reader reach this section?", plays a looping hero animation, fades in a card, bounces an icon.
scrub: "How far through this section is the reader?", parallax depth, a progress bar that advances as you scroll, a product rotating as you scroll through its feature list.

ScrollTrigger is a plugin, it ships separately from the GSAP core and must be registered before you use it. Once registered, it intercepts the scroll event and maps a range of the document (defined by start and end) to animation progress (0 to 1). Everything else, pinning, callbacks, batching, is built on top of that mapping.

What's actually happening.

Plugin registration.

GSAP plugins extend the core without bloating it. They are not auto imported; you must call once before any ScrollTrigger instance is created. Skipping this step produces a silent failure: the tween runs immediately on page load as if no scroll connection existed. Registration is idempotent, calling it multiple times is harmless.

If you are loading from a CDN rather than npm, both scripts must be present on the page before your code runs:

The trigger, start, and end model.

Every ScrollTrigger describes a range of scroll distance. Three properties define that range:
trigger, a DOM element (or selector string) that anchors the calculation. The trigger is the element whose position on the page defines where your animation region lives.
start, a string describing when the trigger region begins, expressed as.
end, the same format, describing when the region ends.

The string syntax is two space separated words: first, a position on the trigger element; second, a position on the viewport. "top center" means "when the top edge of the trigger aligns with the center of the viewport." "bottom 80%" means "when the bottom of the trigger hits 80% down from the top of the viewport."

Valid keywords for either slot: top, center, bottom. You can also use pixel values  or percentages relative to the viewport.

Visualize it like two rulers sliding past each other. One ruler is the page; the other is the viewport window. start is the tick mark where the animation region opens; end is where it closes.

Choosing between toggleActions and scrub for a given ScrollTrigger, the two modes are mutually exclusive.

toggleActions.

When you are not scrubbing, toggleActions tells ScrollTrigger what to do at four discrete moments: entering forward, leaving forward (scrolling past the end), entering backward (scrolling back in), and leaving backward (scrolling back past the start).

Each slot accepts one of, or.

The default is, play once when you enter, do nothing else. Common alternatives:

scrub.

replaces the four action model with continuous mapping. The animation's progress is tied directly to how far the scroll position sits between start and end. Scroll to 50% through the region, the tween is at 50% completion.

snaps immediately. adds a small lag, the playhead "catches up" to the scroll position over 0.5 seconds, which gives a smoother, more cinematic feel. Larger values create more lag.

When scrub is active, toggleActions is ignored. The two systems are mutually exclusive, scrub is the authority.

Pinning.

tells ScrollTrigger to freeze the trigger element (or a specified element via ) in place while the scroll region is active. The page continues to scroll, but the pinned element stays on screen. ScrollTrigger automatically adds padding to the page to compensate for the length of the pin so subsequent content does not jump.

Pinning is how you build "sticky feature sections", a section that stays in the viewport while text or panels scroll past it, or while a scrubbed timeline plays out. It is one of the most used ScrollTrigger features on marketing sites.

markers.

During development, draws colored lines directly on the page showing exactly where start and end are, both on the scroller (viewport edges) and on the document (trigger edges). This turns what would be hours of "why does it start too early?" debugging into a five second visual diagnosis.

The markers label themselves, "scroller start", "scroller end", "start", "end", so you can see at a glance which edge is which. Remove markers before production; leaving it in is a common source of embarrassing shipped bugs.

Callbacks.

ScrollTrigger fires callbacks at the same four moments as toggleActions:

onUpdate fires continuously while the scroll position is inside the region, useful for driving non GSAP side effects (updating a counter, sending analytics, driving a canvas draw). self.progress is a 0 to 1 value.

ScrollTrigger.refresh.

ScrollTrigger calculates all positions at page load. If the DOM changes after load (images finish loading, accordions open, content lazy loads), the cached positions become wrong. recalculates everything. It is also called automatically on window resize, with a small debounce. You will revisit the full resize and lifecycle story in L06.

The workflow (copy this).
Register the plugin, one call, at the top of your JS file, before any other GSAP code.
Build your animation without ScrollTrigger first, write the tween or timeline and verify it looks correct. Then add scrollTrigger to it. This isolates whether a visual bug is in the animation or in the trigger configuration.
Turn on markers, set immediately. Do not guess where the trigger fires; look at it.
Tune start and end, adjust the two word strings while watching the markers move on the page. The markers make the feedback loop instant.
Choose toggleActions or scrub, ask the question: "Is this animation playing at its own pace, or is the scroll position the clock?" Pick one.
Add pin if needed, if the element should stay on screen while the scroll region is active, add. Check that the compensating padding did not push downstream content unexpectedly.
Remove markers before committing, search the codebase for before shipping.
Call ScrollTrigger.refresh after any dynamic DOM change, if content loads asynchronously after the initial render, refresh positions.

Produce the artifact.

Build a "product feature" section that pins to the viewport while a three panel timeline scrubs through the scroll. The reader scrolls through 2400px of distance while the section stays in place and three features animate in sequentially.

HTML skeleton.

JavaScript, main.js.

What to observe.

After opening this in a browser:
Scroll down from the top spacer. Watch the ScrollTrigger markers appear: two green lines (the viewport top/bottom where your start fires) and two red/orange lines (on the document, where the trigger element edges are).
When the top of meets the top of the viewport, the section freezes in place. Your scroll thumb keeps moving but the section does not scroll away.
As you scroll through the 2400px window, the three panels fade and rise in sequence. The progress bar fills left to right.
Scroll back up: the animation reverses because scrub works in both directions.
When you scroll past the end marker, the section unpins and the "You made it through" spacer comes into view.

Try these experiments before moving on:
Change to and note how the markers shift and when the pin engages.
Change to, notice the motion feels more mechanical, snapping immediately rather than catching up.
Remove, the section scrolls away while the animation tries to play in the empty space it left. This is the classic mistake; see Pitfalls below.
Change to, now the panels rush through in a very short scroll distance, then the section unpins quickly.

Pitfalls.

Forgetting to register the plugin.

Symptom: The animation plays immediately on page load, completely ignoring scroll position. No errors in the console.

Cause: Without, the scrollTrigger key in your vars object is silently ignored. GSAP does not know what ScrollTrigger is.

Fix: Call once, at the top of your entry file, before any other GSAP code. If you are using a bundler with tree shaking, import ScrollTrigger explicitly, it will not be included automatically just because it is installed.

Using scrub and toggleActions together.

Symptom: You set both and. The toggleActions appear to have no effect.

Cause: These two systems are mutually exclusive. When scrub is active, ScrollTrigger is the playhead driver. toggleActions would tell the animation to "play", but play means nothing when the progress is already being overridden by scroll position.

Fix: Choose one. If you want the animation to play at its own pace when triggered, use toggleActions and do not set scrub. If you want the scroll position to drive progress, use scrub and remove toggleActions.

Pinning without enough end distance.

Symptom: The section pins, but the animation barely has time to play before the pin releases and the section scrolls away.

Cause: The end value (or the distance between start and end) is too short. If your timeline is 2 seconds and the scroll region is only 400px, a fast scroller blows through all three panels in an instant.

Fix: Use to give the reader enough scroll room to experience the animation at a comfortable pace. A rough heuristic: budget around 600, 900px of scroll distance per second of animation you want the reader to "feel." Adjust by watching real users.

Leaving markers in production.

Symptom: QA or a client screenshots the page and the colored marker lines are visible.

Cause: was left in the code.

Fix: Treat markers like console.log, useful locally, always removed before a commit. Search your codebase for before shipping. Some teams add a lint rule that flags it.

start/end strings backwards or relative to the wrong element.

Symptom: The animation fires at the wrong scroll position, either too early (before the element is in view) or too late (after you have scrolled well past it).

Cause: The two word syntax is. Reversing them, writing when you meant, means "when the center of the trigger hits the top of the viewport," which is a completely different scroll position.

Fix: Read the string out loud. "top center" = "top of the trigger, center of the viewport." Then check the markers, they show you exactly which positions you described. Adjust the words until the markers land where you expect.

Animating layout properties instead of transforms in a scrubbed animation.

Symptom: The scrubbed animation feels janky or stutters, especially on mid range devices.

Cause: Scrubbing calls on every scroll event. If you are animating left, top, width, or height, each update triggers a layout recalculation. At 60 events per second this causes continuous reflow.

Fix: Animate x, y, scaleX, scaleY, and opacity, properties that map to CSS transforms and compositor layers. GSAP translates x to translateX automatically. L07 covers this in depth; start building the habit now.

Content jumping when a pin engages or releases.

Symptom: When the section pins, the content below it jumps up by the section's height. Or when it unpins, content below jumps down.

Cause: ScrollTrigger adds compensating padding to push content down when an element is taken out of flow for pinning. If your layout has on a parent, or if you are using a custom scroller, the padding may not apply correctly.

Fix: Check that no ancestor of the pinned element has. If you are using a custom smooth scroll library (Lenis, Locomotive, etc.), you must configure ScrollTrigger to use that library as the scroller, see the ScrollTrigger documentation for the scroller option. L06 covers this integration pattern.

Not calling ScrollTrigger.refresh after dynamic content loads.

Symptom: Everything looks correct on a fast connection, but on a slow connection (or with lazy loaded images) the trigger fires at the wrong position.

Cause: ScrollTrigger calculates page positions at initialization. If images load after that calculation, the page gets taller and all cached positions are stale.

Fix: Call after dynamic content settles. For images, a reliable pattern is listening for all images to load before initializing ScrollTrigger, or calling refresh inside an image onload handler. L06 covers the full refresh lifecycle.

Terms used.

Plugin registration, the one time call that makes GSAP aware of a plugin before use. Without it, plugin specific vars keys are silently ignored.

trigger, the DOM element whose position anchors the scroll region's start and end calculations.

start / end, two word strings of the form that define the open and close boundaries of the scroll region. Example: means "top of the trigger meets center of the viewport."

toggleActions, a space separated string of four action keywords describing what to do when the scroll position crosses the start or end boundary in either direction. Format.

scrub, a boolean or number that ties the animation's playhead directly to scroll progress within the region. snaps immediately; adds N seconds of lag for a catch up effect.

pin, a ScrollTrigger option that freezes the trigger element (or another specified element) in the viewport while the scroll region is active. ScrollTrigger automatically compensates for the removed flow space by adding padding.

markers, a development only option  that draws labeled lines on the page showing the exact scroll positions where start and end fire. Invaluable for debugging; must be removed before production.

onEnter / onLeave / onEnterBack / onLeaveBack, callback functions fired when the scroll position crosses the start or end of the region in either direction.

onUpdate, a callback fired continuously while scroll position is inside the region, receiving the ScrollTrigger instance as an argument. self.progress is a 0 to 1 value representing how far through the region the scroll position is.

ScrollTrigger.refresh, recalculates all ScrollTrigger positions. Call after any DOM change that affects page height (dynamic content, images loading, accordions opening).

compensating padding, layout space ScrollTrigger automatically adds to the page when pinning an element, ensuring downstream content does not jump up to fill the pinned element's gap.

scrubbed animation, an animation whose progress is driven by scroll position rather than time. The playhead is at exactly the percentage of scroll distance through the trigger region.

play on enter animation, an animation that plays at its own pace (driven by GSAP's internal clock) when a scroll threshold is crossed, using toggleActions rather than scrub.

Going deeper.

You have built one scroll driven section that works on your machine, at your screen size, with your browser. The next lesson, L06: Responsive, Resilient ScrollTrigger Systems, tears that apart in a productive way. A single ScrollTrigger breaks in predictable ways: resize the window and positions are stale, load the page on a phone and the animation fires too early, navigate away in a React app and event listeners accumulate. L06 gives you the three tools that fix all of these at once: matchMedia for scoping animations to breakpoints, the full refresh lifecycle for keeping positions accurate, and gsap.context for teardown so your animations do not outlive the components that created them. Everything you built here will still work; L06 just makes it work everywhere and for everyone.

Before moving on, study:
The ScrollTrigger documentation's "demos" section, the GSAP team maintains a large library of working examples that cover every combination of pin, scrub, and callback. Reading code that works is faster than debugging code that does not.
The "start/end string" reference page in the GSAP docs, it shows a visual diagram of every edge keyword and how they map to the page and viewport. Bookmark it; you will return to it every time you build a new trigger.
The GSAP forums' "ScrollTrigger FAQ" thread, it is long, but the first ten questions cover 80% of issues every intermediate user hits. The compensating padding jump and the custom scroller integration are both answered there with working CodePen links.

Verify current plugin licensing status before using ScrollTrigger in a commercial project. At the time of writing, ScrollTrigger is free for most uses, but bonus plugins (SplitText, MorphSVG, etc.) require a Club GreenSock membership or a commercial license. The GSAP licensing page is authoritative; the landscape changes and training data goes stale.


Part 10. Responsive And Resilient Scrolltrigger.

Responsive, Resilient ScrollTrigger Systems.
From "works on my screen" to "works everywhere, every time": scope animations by breakpoint, survive layout shifts, batch reveals at scale, and clean up after yourself in SPAs.

Tier: Intermediate Lesson handle: Take the rung 5 pinned section and make it correct across breakpoints with matchMedia, batch a long list of cards into staggered reveals, and prove it survives resize and route changes without leaking or mismeasuring.

Intuition.

Imagine you built a beautiful pinned horizontal scroll section on your laptop. It pins perfectly, the trigger fires at exactly the right moment, the animation scrubs smoothly. You hand it to a colleague with a phone. It's broken, the panel is half off screen, the pin fires too early, text overlaps. You hand it to a QA engineer who resizes the window. The measurements are stale. You hand it to a React developer who uses client side routing. Old ScrollTriggers from the previous page are still listening and firing on the new one.

The problem is not that ScrollTrigger is fragile. The problem is that ScrollTrigger measures the page once and trusts those measurements. If the page changes shape, because of a different viewport, a font load, a lazy image, or a route transition, and you don't tell ScrollTrigger about it, the measurements are wrong. It's like a surveyor who measures a field, goes home, someone plows new furrows overnight, and the surveyor refuses to re measure because they already did that job.

Resilient ScrollTrigger work is about three disciplines:
Scope: Define which animations exist at which breakpoints so you never have conflicting or irrelevant animations running simultaneously.
Refresh: Know when layout changes invalidate measurements and trigger a remeasure at the right moment.
Cleanup: Kill what you no longer need, exactly when you no longer need it, leaving nothing behind.

Master these three disciplines and your animations will be as solid on a 375px phone as on a 4K monitor, on first load and after ten route transitions.

What's actually happening.

The ScrollTrigger measurement model.

When ScrollTrigger initializes, it reads the DOM synchronously: element positions, document height, viewport size. It converts your start and end strings (like ) into pixel offsets. Those pixel offsets are cached. They do not update automatically when the page reflows.

This is intentional. Measuring the DOM is expensive. Reading getBoundingClientRect on dozens of elements on every scroll event would crater performance. So ScrollTrigger measures once and holds those numbers.

The consequence is that any change to layout after initialization, a window resize, a font swap, an image that loaded late, a CSS class toggle that shifts content, makes ScrollTrigger's internal model drift from reality.

re runs all the measurements for every active ScrollTrigger on the page. It reads the DOM again, recalculates pixel offsets, and updates the internal model to match reality. Calling it after any layout shift restores correctness.

GSAP fires automatically on window resize after a brief debounce. You do not need to call it on resize yourself in most cases. But you do need to call it explicitly after any layout change that is not triggered by a resize, for example, after a dynamic content injection or after you programmatically toggle a class that changes element heights.

on a tween instructs GSAP to re read the tween's starting values when refresh runs. Without it, tweens remember their original from values and animate from wrong numbers after a resize. This matters most for tweens whose start state is computed (e.g., tweens where x or width was captured at initialization time).

is the official mechanism for breakpoint scoped animations. Under the hood it wraps the browser's window.matchMedia API, but it handles all the add/remove listener plumbing and, crucially, it integrates with GSAP's context system.

When you declare animations inside a matchMedia callback, GSAP wraps them in a. When the media query stops matching, GSAP automatically calls, which undoes every tween and kills every ScrollTrigger that was created inside that context. When the media query starts matching again, the callback runs fresh and creates new animations.

This means you never manually check window.innerWidth inside a tween. You never try to kill specific ScrollTriggers by hand. You declare what should happen at each breakpoint and let the system maintain and tear down those declarations.

is designed for the "entrance reveal" pattern at scale: a list of cards, a grid of images, any collection of elements that should animate in as the user scrolls past them. Creating one ScrollTrigger per element works for a handful of items but degrades with hundreds: hundreds of scroll listeners, hundreds of position calculations, hundreds of DOM queries.

batch uses a single intersection observation strategy to group nearby elements that enter the viewport in the same scroll "moment" and fire a single callback for all of them at once. You get the visual of per element animation with the cost of far fewer event handlers.

The revert / cleanup contract in SPAs.

In a single page app, components mount and unmount. If you create a ScrollTrigger inside a component and the component unmounts without cleaning up, the ScrollTrigger continues to fire against elements that may no longer be in the DOM. This produces silent errors, wrong animations on new pages, and eventual memory pressure.

is the tool for lifecycle safe scoping. You create a context, run all your GSAP code inside it, and store the context object. When the component unmounts, you call. Every tween and ScrollTrigger created inside that context is killed and its inline styles are removed. Nothing leaks.

The workflow (copy this).

Step 1, Audit what is breakpoint specific.

Before writing a line of matchMedia, decide which animations need to be scoped and which do not. Scroll driven reveals with no layout difference across breakpoints can be declared once outside any matchMedia block. Pinned panels, horizontal scroll sections, and any animation that depends on computed widths or pixel values that change with the viewport must be scoped.

Write a table:

Step 2, Set up.

The returned cleanup function is optional but important if you set up anything outside GSAP's awareness inside the callback, a custom event listener, a ResizeObserver, a timer.

Step 3, Move your pinned section inside matchMedia.

Take the pinned horizontal panel from L05 and move it wholesale into the wide viewport callback:

Note. The x value and the end value are both functions that depend on track.scrollWidth and window.innerWidth. Without this flag, GSAP would compute those once and cache them. With it, every call re invokes those functions and recalculates the correct pixel values.

Step 4, Add for card reveals.

For a long list of cards, say, a portfolio grid or a news feed, replace individual ScrollTriggers with a single batch call:

batch fires onEnter once per batch, not once per element. elements is an array of DOM nodes that all crossed the threshold in the same scroll tick. GSAP runs one tween on all of them with the stagger you specify.

Step 5, Handle post load layout shifts.

If your page has images that load after the initial render, they push content down and invalidate ScrollTrigger's measurements. The robust pattern is to delay initialization until images are loaded, or to call refresh after they load:

If you use a font that affects layout (a display font that changes line heights), refresh after document.fonts.ready:

Step 6, Wrap component level code in.

In any framework with component lifecycle (React, Vue, Svelte, Angular):

The second argument to is a scope root. Any CSS selector string used inside the callback is queried relative to that element, not the entire document. This prevents your selector from accidentally matching cards in a different component that also uses.

Step 7, Test the full lifecycle.

Do not ship without verifying:
Start on a wide viewport. Confirm the pinned section works.
Resize below 1024px. Confirm the pin disappears and no ghost ScrollTrigger fires.
Resize back up. Confirm the pin re initializes correctly with accurate measurements.
Navigate away and back (in your SPA). Confirm no ScrollTrigger errors in the console and no stale animations on the new page.
Scroll through the card grid. Confirm batched reveals fire in coherent groups.
Open DevTools Performance, record a scroll, confirm no long tasks from ScrollTrigger calculations during the scroll.

Produce the artifact.

Below is the complete reference implementation. It assumes a page structure with a wide horizontal scroll panel and a card grid beneath it.

React component integration pattern:

Pitfalls.

Pitfall 1, Running matchMedia inside a useEffect without revert.

What happens: Every time the component re renders, a new matchMedia listener is added. Old ones accumulate. Animations stack and fight each other.

The fix: Always store the mm instance and call in the cleanup return of useEffect. Better yet, wrap the whole block in and call, the context cleans up any matchMedia instances created inside it.

Pitfall 2, Forgetting invalidateOnRefresh on function based values.

What happens: You have. On resize, fires. But because GSAP captured the computed value at initialization time (not the function itself), it re uses the stale number. The animation slides too far or not far enough.

The fix: Add to the scrollTrigger config of any tween whose values depend on viewport relative calculations. This forces GSAP to discard the cached from values and re compute them on every refresh.

Pitfall 3, Calling before fonts or images load.

What happens: You call refresh at the end of your initialization script. Fonts haven't swapped yet. Images haven't loaded. Heights are wrong. Scroll positions are off by the height of late loading content.

The fix: Hook refresh to actual readiness signals, document.fonts.ready for fonts, for images, or explicit callbacks after programmatic content injection. Do not assume DOMContentLoaded means the page has its final dimensions.

Pitfall 4, Using as a general cleanup strategy.

What happens: In a large SPA, you may have animations on persistent UI (a sticky nav, a notification banner) that you do not want killed on route change. getAll kills them too.

The fix: Use scoped to each page or component. Only revert the specific context, not everything. Alternatively, use GSAP's id property to target specific ScrollTriggers.

Pitfall 5, Creating too many individual ScrollTriggers for list reveals.

What happens: You write. On a page with 80 cards that's 80 ScrollTriggers, each measuring its own position. Scroll performance degrades. Memory footprint grows.

The fix: Use. It handles grouping and uses a more efficient intersection strategy. Reserve individual ScrollTriggers for elements that need genuinely independent, bespoke behavior.

Pitfall 6, Using CSS class breakpoints instead of matchMedia to toggle animations.

What happens: You try to disable animations by toggling CSS classes or inline display properties. GSAP does not know about this and its ScrollTriggers continue firing. You end up fighting GSAP with CSS.

The fix: Own the breakpoint logic inside GSAP via matchMedia. The authoritative place to turn animations on and off is in GSAP's scoping system, not in CSS overrides applied on top of GSAP managed styles.

Pitfall 7, Not handling the revert of batch ScrollTriggers in components.

What happens: creates a ScrollTrigger internally. If you call it inside a component without a wrapper, that internal ScrollTrigger outlives the component. On unmount it tries to measure and animate elements that no longer exist.

The fix: Always put calls inside when they are component scoped. The context captures the internally created ScrollTrigger and kills it on.

Terms used.

A GSAP utility that wraps window.matchMedia and integrates with GSAP's context system. Animations declared inside a matchMedia callback are automatically scoped and reverted when the media query stops matching.

A GSAP scoping container that tracks every tween and ScrollTrigger created within a callback. Calling kills all of them and removes their inline styles. Accepts an optional DOM element as a root for scoping selector queries.

invalidateOnRefresh
A ScrollTrigger config option (true/false). When true, GSAP discards any cached from values on the associated tween and re reads them fresh every time runs. Essential for tweens with function based or viewport relative values.

Re runs all position measurements for every active ScrollTrigger. Call explicitly after layout changes that are not caused by a window resize (which GSAP handles automatically after a debounce).

A batch optimized alternative to creating one ScrollTrigger per list element. Groups elements that enter the viewport in the same scroll tick and fires a single callback with an array of matched elements. Trades per element control for significant performance savings.

batchMax
A option controlling how many elements can be grouped into a single batch callback. Tune this to control how many cards reveal simultaneously.

The cleanup method on a instance. Kills all tweens and ScrollTriggers created inside the context and reverts any inline styles GSAP applied.

The cleanup method on a instance. Removes all media query listeners and reverts all contexts that were created inside the callbacks.

Retrieves a specific ScrollTrigger by its id string, allowing targeted kills without affecting unrelated ScrollTriggers.

Selector scope
The second argument to. When provided, all CSS selector strings used inside the context callback are resolved relative to root instead of document. Prevents cross component selector collisions.

Going deeper.

Coordinate with the render pipeline. Everything in this lesson is still operating in the "write side", you declare animations, GSAP manages them. The next rung (L07, Performance) goes inside the rendering pipeline itself: why GSAP is fast, which CSS properties trigger layout and which do not, how to use the browser profiler to diagnose jank, and how quickTo/quickSetter let you drive high frequency updates without generating garbage. Once you understand why transform is cheap and width is not, every animation decision you make becomes deliberate rather than guesswork.

Revisit L05 after this lesson. Everything from the L05 pinned horizontal scroll can now be made production safe by wrapping it in a matchMedia block and adding invalidateOnRefresh. The pattern is: L05 gives you the animation; L06 gives you the system that keeps it honest.

Further reading:
GSAP docs on, covers context.conditions for querying which conditions are active within a single callback that handles multiple media queries simultaneously.
GSAP docs on, covers interval, proxyMethodByName, and the onRefresh hook for fine tuning batch behavior.
GSAP ScrollTrigger migration guide for React/Vue/Svelte, official guidance on lifecycle integration patterns for each framework. Always check these against the current release; the patterns have evolved as frameworks' own reactivity models have matured.


Part 11. Performance And The Rendering Pipeline.

Performance: Animating With the Browser, Not Against It.
Compositor vs. main thread: the browser has a fast lane for certain properties, learn to stay in it

Tier: Advanced Lesson handle: Profile a janky scroll driven animation, identify the expensive properties causing paint/layout, refactor it onto transform/opacity with a quickTo driven pointer follower, and show a before/after frame time improvement in the performance panel.

Intuition.

Picture a restaurant kitchen. There is one head chef, the browser's main thread, who handles every order that comes in: parse HTML, run JavaScript, recalculate styles, do layout, and paint pixels. When that chef is busy, everything stalls. Tables wait. Food gets cold.

Now imagine a dedicated expediter whose only job is to slide finished plates out to tables. That is the compositor thread. It does not cook; it just moves plates. And it is very, very fast.

Certain CSS properties, transform and opacity being the two canonical ones, are handled entirely by the expediter. Once the layer is painted and uploaded to the GPU, changing transform or opacity never sends work back to the head chef. The compositor can recompose layers on its own, often hitting 60 fps or more even when the main thread is under load.

Every other visual property, width, height, top, left, padding, margin, makes the head chef stop what they are doing, recalculate how everything on the page fits together (layout), and repaint pixels (paint). Do that 60 times a second and you will feel every dropped frame.

GSAP is fast for two reasons. First, it nudges you toward transform and opacity through its API design. Second, it runs a single shared requestAnimationFrame loop for your entire page, so you never accidentally schedule competing rAF loops. The engine batches all your tweens into one pass per frame. None of this is magic, it is just disciplined cooperation with the browser's own architecture.

What's actually happening.

The rendering pipeline.

Every frame the browser renders goes through some or all of these stages, in order:
JavaScript, your code runs, GSAP applies property values
Style, computed styles are recalculated
Layout (also called reflow), the browser figures out where every box is on the page
Paint, pixels are drawn into layer bitmaps
Composite, layer bitmaps are assembled and pushed to the screen

Skipping later stages is always faster. transform and opacity skip layout and paint entirely, they only trigger composite. Every other geometric or visual property re triggers layout and/or paint.

Compositor only properties skip two of the four pipeline stages; everything else pays for layout and paint on every frame.

What triggers what.

Animating left vs. translateX is not a stylistic preference, it is a pipeline depth choice. left triggers layout 60 times a second. translateX does not.

Layer promotion and will change.

For the compositor to handle a layer independently, that layer must be promoted out of the default stacking context and uploaded to the GPU as its own texture. The browser promotes layers automatically when it detects that a transform or opacity animation is active. You can hint it to promote earlier with, this tells the browser "this element is about to animate; get the texture ready now."

The cost: every promoted layer consumes GPU memory and increases compositing overhead. Promoting hundreds of elements simultaneously can hurt performance more than the layout thrash you were trying to avoid. Use surgically, add it just before an animation starts, remove it when the animation ends.

GSAP's force3D option (on by default when animating transforms) triggers layer promotion by applying or automatically. This is fine for most use cases; just be aware it is happening.

Layout thrash.

Layout thrash is what happens when you mix DOM reads and writes in a loop. Reading element.offsetWidth forces the browser to flush any pending style/layout changes so the value is accurate. If you then immediately write a style that changes layout and read again in the next iteration, you force a layout recalculation every single iteration.

The fix is to batch all reads before all writes:

GSAP handles this automatically for properties it controls: it reads initial values once and writes on each rAF tick, never interleaving with your JavaScript reads.

gsap.ticker, the single shared rAF loop.

GSAP owns one requestAnimationFrame loop for your entire page. Every tween, timeline, and ScrollTrigger shares it. This matters because requestAnimationFrame itself has overhead, if five libraries each register their own rAF loop, you pay that overhead five times and risk them firing in an uncoordinated order.

You can tap into GSAP's loop directly:

This is the right way to drive any per frame logic, pointer tracking, physics integration, canvas updates, because it keeps everything on the same heartbeat.

quickSetter and quickTo.

For high frequency updates, mouse tracking, scroll listeners, touch events, creating and killing tweens on every event is wasteful. Each tween allocation creates a new object, initializes defaults, and registers with the ticker. If a user moves their mouse 200 times a second, 200 tween objects per second is unnecessary garbage.

gsap.quickSetter creates a highly optimized setter function for a single property on a single target. It skips tween allocation entirely and applies the value directly through GSAP's render pipeline on the next tick:

gsap.quickTo (added in GSAP 3.10) goes further, it gives you a quickSetter but with easing and duration, so values are interpolated smoothly rather than snapping. It is the correct primitive for a smooth cursor follower:

Every call to moveX or moveY updates the destination of a single persistent tween rather than spawning a new one. Zero garbage, zero allocation on each event.

Profiling: how to actually see the problem.

Open Chrome DevTools (or Firefox's performance tools, the concepts are identical). The Performance panel records a timeline of every main thread activity including JavaScript execution, style recalculation, layout, paint, and compositing.

The key column to watch is the frame chart at the top. Each bar is one frame. A frame that exceeds your target frame time (16.7 ms for 60 fps) is colored red or yellow. Click it. Below you will see a flame chart of what consumed time inside that frame. A tall purple "Layout" block is a reflow. A tall green "Paint" block is pixel painting. If those blocks are wide and repeating every frame, you are triggering layout or paint in your animation loop.

The Layers panel (accessible from the three dot menu in DevTools) shows you which elements are promoted to their own compositor layers and how much GPU memory they consume. Too many layers and you will see composite time grow.

The workflow (copy this).

This is the procedure to take a janky animation and make it fast. Follow it in order.

1. Record a baseline.
Open DevTools Performance. Enable "Screenshots" and "Web Vitals." Click Record, interact with the janky animation for 3, 5 seconds, click Stop. Note the worst frame times and what categories (Layout, Paint, Composite, JS) are eating them.

2. Identify the offending properties.
In the Summary panel at the bottom, look at the breakdown: purple = rendering (layout + style), green = painting, yellow = scripting. Click individual frames in the flame chart. Find the function calls or property names driving the expensive work.

3. Replace layout triggering properties.
Audit every property being animated. Substitute:
left / right / top / bottom becomes x / y (GSAP's shorthand for translateX / translateY)
width / height becomes scaleX / scaleY (be careful about how scale affects children and text)
Avoid animating margin, padding,

4. Replace paint triggering properties.
changes on every frame becomes pre bake into two states and fade between them using opacity on overlay elements
becomes fake with a pre rendered pseudo element and animate its opacity
filter (blur, drop shadow) becomes expensive; animate sparingly and prefer CSS transitions for simple cases

5. Apply will change surgically.
For elements that animate on user interaction (hover, scroll in), add just before the animation starts and remove it in the onComplete:

Do not set globally in CSS on many elements. Check the Layers panel to confirm you have not promoted hundreds of layers unnecessarily.

6. Move high frequency updates to quickTo / quickSetter.
Any property updated from a mousemove, scroll, or touchmove listener belongs in a quickSetter or quickTo, not a gsap.to called on every event.

7. Drive per frame logic through gsap.ticker.
Any custom per frame code (canvas drawing, physics, manual interpolation) should be added to rather than registering a competing rAF.

8. Record an after profile.
Repeat step 1. Compare frame times. Look specifically for the disappearance of Layout and Paint blocks from the frame detail.

Produce the artifact.

Below is a complete before/after example. The "before" version animates top/left in response to mouse movement, causing layout thrash on every frame. The "after" version uses transform via quickTo and is compositor only.

The HTML scaffold.

What to observe in DevTools after each version.

With the "before" code uncommented:
Open DevTools Performance, record 5 seconds of mouse movement.
In the flame chart, click any active frame. Look for purple "Recalculate Style" + "Layout" blocks repeating.
Note frame times, on a mid range laptop you may see frames at 20, 30 ms, well over the 16.7 ms budget.

With the "after" code:
Repeat the recording.
Layout blocks disappear. You should see only a thin composite call.
Frame times drop, often to 2, 4 ms for the cursor update alone, leaving the rest of the frame budget free.

Pitfalls.

Pitfall 1: Animating top/left instead of x/y.

Mistake: Using because it feels more intuitive, "I want it 100px from the top."

Why it hurts: top and left are layout properties. Changing them on every frame forces a layout recalculation per frame.

Fix: Use. GSAP's x and y are shorthands for translateX and translateY. Same visual result, compositor only cost.

One exception: if the element uses (not positioned), transforms still work, but verify visually that the result is what you intend. Elements that are absolutely positioned from a different origin may need a gsap.set to establish the initial position via transform before you start animating.

Pitfall 2: Blanketing everything with.

Mistake:

Why it hurts: Each element is promoted to its own GPU layer immediately and stays there. If you have many elements, you exhaust GPU memory, increase compositing time, and can actually make the page slower than without any promotion at all. The Layers panel will show hundreds of tiny textures.

Fix: Apply transiently, add it in onStart, remove it in onComplete. Or use GSAP's on the tween itself, which scopes the promotion to the tween's active duration.

Pitfall 3: Calling gsap.to inside a mousemove or scroll listener.

Mistake:

Why it hurts: This creates a new tween object on every mouse event. At 120 Hz, that is 120 tween allocations per second. Each tween goes through GSAP's full initialization path. The garbage collector eventually runs and causes frame drops (GC pauses).

Fix: Use gsap.quickTo (with duration/easing) or gsap.quickSetter (instantaneous). These reuse a single internal structure rather than allocating new ones.

Pitfall 4: Running per frame logic in a separate requestAnimationFrame.

Mistake:

Why it hurts: You now have two rAF loops, GSAP's and yours. They may fire in different orders relative to each other, causing one frame lag between animation state and your logic. They also double the rAF callback overhead.

Fix:

Now your logic fires in the same tick as GSAP's renders, in the right order.

Pitfall 5: Animating filter on every frame without awareness of the cost.

Mistake:

Why it hurts: filter (blur in particular) triggers paint. It does not trigger layout, but painting a blurred layer is expensive, the blur kernel must sample many surrounding pixels. Scrubbing this on scroll means painting every frame.

Fix: If the blur is a reveal effect (blurred becomes sharp), consider whether you can achieve the illusion with an opacity transition instead. If blur is essential, minimize the size of the affected element and test on target hardware. You can also animate a CSS on a pseudo element overlay and fade it with opacity, which reduces the painted area.

Pitfall 6: Forgetting that scaleX/scaleY affects children.

Mistake: Replacing width animation with scaleX without considering that text inside the element will also stretch.

Why it hurts: Scaling a card with text produces visually distorted type.

Fix: For elements with text content, prefer clipPath animation or structure the animation so the text element is a sibling, not a child, of the scaled container. Alternatively, counter scale the text: if the container scales to on X, the text gets to compensate. Or simply accept opacity only animations for text heavy cards.

Pitfall 7: Reading layout triggering properties inside a GSAP callback.

Mistake:

Why it hurts: getBoundingClientRect, offsetWidth, offsetHeight, scrollTop, all force the browser to flush pending style/layout changes before returning an accurate value. If you call these inside your tick function after GSAP has written transform values, you force a layout recalculation mid frame.

Fix: If you must read layout values at runtime, do so before GSAP writes, or cache the values in a separate event listener that runs outside the rAF loop (e.g., a ResizeObserver callback).

Terms used.

Compositor thread
A browser thread separate from the main thread whose only job is to assemble pre painted GPU layer bitmaps and push them to the screen. Animations that only require compositing never block the main thread.

Layout (reflow)
The browser stage where it calculates the position and size of every box on the page. Triggered by changes to geometric CSS properties. Expensive because it is synchronous and cascading, changing one element can invalidate the layout of many others.

Paint
The browser stage where it rasterizes (draws into bitmaps) the pixels for one or more layers. Triggered by changes to visual properties like, and filter. Less expensive than layout, but still requires CPU work proportional to the painted area.

Compositor only properties
transform and opacity. Changes to these properties, on a promoted layer, skip layout and paint and are handled entirely by the compositor thread. The gold standard for smooth animation.

Layer promotion
The act of moving a DOM element out of the default stacking context into its own GPU texture. Enables compositor only updates. Triggered automatically by transform/opacity animations, or hinted explicitly with.

will change
A CSS property that hints to the browser that an element is likely to be animated, prompting early layer promotion. Should be applied transiently (just before animation, removed after) and to specific elements only.

force3D
A GSAP tween option (default: ) that controls whether GSAP appends to promote an element to a compositor layer during the animation. When, GSAP promotes the element for the duration of the animation and demotes it afterward.

gsap.ticker
GSAP's shared requestAnimationFrame loop. All tweens, timelines, ScrollTriggers, and custom per frame callbacks share one heartbeat. Reduces rAF overhead and keeps animation state synchronized.

gsap.quickSetter
A factory that returns a highly optimized setter function for one property on one target. Applies values on the next GSAP tick without allocating a full tween object. Ideal for instantaneous high frequency updates (raw mouse position).

gsap.quickTo
Like quickSetter but with duration and easing, updates the destination of a persistent internal tween on each call. Ideal for smoothly interpolated high frequency updates (cursor followers, spring like tracking).

Layout thrash
The performance anti pattern of interleaving DOM reads and writes inside a loop, forcing the browser to repeatedly flush and recalculate layout. Avoided by batching all reads before all writes.

GC pause (garbage collection pause)
A momentary halt in JavaScript execution while the engine reclaims memory from objects that are no longer referenced. In animation, frequent object allocation (new tweens per event) causes more frequent GC runs, which appear as random frame drops.

Frame time
The time in milliseconds to render a single frame. At 60 fps the budget is 16.7 ms. Frames that exceed this budget appear as jank (dropped frames, stuttering). Visible in the DevTools Performance panel as red tipped bars.

Going deeper.

The concepts in this lesson compound when combined:
Scroll and performance: ScrollTrigger's scrub mode drives an animation from the scroll position, meaning any paint or layout cost you trigger is paid on every scroll tick, not once. This is why the cards on scroll example earlier in the guide are the most common source of scroll jank. Apply this lesson's principles there first.
The Layers panel: spend time in DevTools More tools Layers after you add any declarations. Watch GPU memory. If you see hundreds of layers or GPU memory climbing past a few hundred MB, you have over promoted.
FLIP technique: sometimes you genuinely need to animate a layout change, an element changing size, position, or parent. The GSAP Flip plugin (covered in L09) solves this without triggering layout mid animation: it reads positions before and after the layout change, then animates the difference using transform only.
The inert attribute and visibility: during heavy animations, marking off screen content as inert or (not, which re triggers layout) prevents the browser from considering it during style recalculation, reducing the scope of work.
Profiling on target hardware: always profile on the slowest device your users will have, not your development machine. A 16 core workstation will hide sins that a mid range Android phone will expose. Use Chrome's CPU throttling (4x slowdown) to simulate weaker hardware.

Bridge to L08, Accessibility: Once your animations are smooth, ask whether they should run at all for users who have requested reduced motion. is not just an accessibility concern, it is also a performance win, since users who opt out of motion are often on lower powered devices. L08 shows how to wire this into your GSAP setup so that reduced motion users get a coherent, intentional experience rather than a blank page.


Part 12. Accessibility And Motion Preferences.

Accessibility: Respecting prefers reduced motion.
Motion is a privilege, not a given: build a reduced motion branch so every user gets a functional, non harmful experience.

Tier: Advanced Lesson handle: Add a reduced motion branch to the rung 6 system using gsap.matchMedia so users who request reduced motion get an accessible, non vestibular variant that updates live when the OS setting changes.

Intuition.

Imagine you hand someone a beautifully animated brochure, and it vibrates. Not gently, it shakes and spins and zooms in their hands while they try to read it. For most people, that is annoying. For someone with vestibular disorders, migraines, or motion sensitivity, it is genuinely nauseating, sometimes incapacitating for hours afterward.

That is not a metaphor. The CSS media query exists because real people reported real harm from motion on the web. Parallax effects, full screen spinning loaders, and aggressive zoom transitions have sent people with vestibular disorders to bed. The media query is their way of telling the browser: "I asked my operating system to reduce motion. Please respect that."

The beginner mistake is to treat this as a checkbox: "toggle all animations off when the flag is set." The problem with that approach is that your UI stops communicating. Buttons give no feedback. Page transitions happen with no continuity cue. Form validation is silent. You have replaced a harmful experience with a confusing one.

The right mental model: reduced motion is a different motion budget, not zero motion. Your job is to design two experiences, one that uses the full palette, one that achieves the same communication goals with safer, minimal motion. Fades are almost always safe. Instant position changes are fine. What causes harm is large scale spatial movement, spinning, and fast zooming. Cut those; keep the rest.

Think of it like a film score. A blockbuster gets a full orchestra. A quiet drama gets a piano. The same story is told in both cases, the instrumentation is just calibrated to context.

What's actually happening.

The OS signal.

Every major operating system exposes a "reduce motion" or "limit motion" setting in its accessibility panel. When a user enables it, the OS sets a flag that the browser exposes as:

This is a CSS media query, exactly like. You can read it in CSS with or in JavaScript with.

The complementary value is, which means the user has not expressed a preference (or has explicitly chosen full motion). The spec intentionally avoids a "wants more motion" value, absence of preference is not a green light to go wild, just a signal that you have design latitude.

Important: the preference can change while the page is open. Users can toggle the setting live in system preferences, and the browser fires a change event on the MediaQueryList object. Any accessibility solution that only checks the preference at page load will silently break for users who toggle mid session.

What the query actually requests.

The spec says the user has indicated they prefer "interfaces that remove or replace the types of motion based animation that trigger discomfort for those with vestibular motion disorders." It is not a request to remove all animation. The W3C guidance identifies the specific types of motion to avoid:
Large spatial displacement, elements that travel a significant distance across the viewport. A paragraph sliding in from 300px off screen is a candidate. A subtle 4px lift on hover is not.
Spinning or rotation, especially continuous or large angle rotation.
Zooming in or out, scaling that makes elements feel like they are rushing toward or away from the viewer, particularly at fast speeds or large scale factors.
Parallax, foreground and background elements moving at different speeds relative to scroll. This is one of the most common triggers.
Flashing or flickering, related but distinct; also covered by WCAG success criterion 2.3.1 (Three Flashes or Below Threshold).

Fades, color transitions, very small transforms, and instant layout changes are generally safe and should be preserved. Keeping a fade on a modal entry, for example, is good design, it orients the user to what appeared. Removing it entirely can be disorienting.

Reading it in JavaScript.

This is the raw browser API. GSAP wraps this pattern in gsap.matchMedia, which you used in rung 6 for responsive breakpoints. The same mechanism handles motion preferences, in fact, it is the preferred GSAP pattern for exactly this use case.

How gsap.matchMedia works.

gsap.matchMedia accepts a block of condition strings (standard CSS media query syntax) and callbacks that fire when each condition matches. When a condition no longer matches, GSAP automatically reverts all tweens and kills all ScrollTriggers that were created inside that callback. This is the cleanup for free behavior you learned in rung 6.

Because this is a real matchMedia listener under the hood, when the user changes their OS setting mid session, GSAP tears down the currently active branch and re runs the callback with the new conditions. Live updates are built in at zero extra cost.

The vestibular threat model.

Vestibular disorders affect a meaningful fraction of the population, estimates from medical literature put vestibular dysfunction at roughly one in three adults at some point in their lives, with a subset experiencing chronic sensitivity. Designers often don't see it because affected users leave rather than complain.

The inner ear's vestibular system cross references visual motion with physical motion. When large on screen motion does not correspond to physical movement (because you are sitting still looking at a screen), the mismatch can trigger dizziness, nausea, and migraines. The effect is especially pronounced with:
Rapid full screen transitions (slide or zoom) between routes in single page apps.
Sticky parallax where different layers move at different rates.
Continuous looping animation (spinning loaders, rotating backgrounds).
Large objects accelerating toward or away from the viewer (scale tweens from near zero to full size on large elements).

Your reduced motion branch should eliminate all of these categories. The replacement strategy for each:

The workflow (copy this).

Success criteria: the rung 6 scroll system has a gsap.matchMedia block where delivers a safe, attenuated experience; toggling the OS setting live reflows the experience without a page reload; all ScrollTrigger parallax is disabled in the reduced branch; a baseline fade still runs so users get orientation cues.
Audit your existing animations for vestibular risk. Go through every tween and ScrollTrigger in your rung 6 system. Flag anything with large x/y displacement, scale, rotation, or scrub driven parallax. These need a reduced motion alternative, not just disabling.
Wrap your animation initialization in gsap.matchMedia. Move your full motion setup code into the fullMotion condition block. Do not change any of it yet.
Write initReducedMotionAnimations. For each flagged animation:
Replace spatial movement with a fade. Keep the same duration and easing so rhythm is preserved.
Remove all scrub based ScrollTriggers. Replace with toggleActions that trigger a simple fade, or remove the ScrollTrigger entirely and let content appear at its natural scroll position.
Replace spinning/rotation with a static state.
Replace scale animations with opacity only transitions.
Any stagger that was doing fly ins now does fade ins with the same stagger timing.
Preserve interactive feedback. Hover states, button presses, and focus indicators should still animate, just without spatial movement. A subtle background color shift or opacity change on hover is safe and important for usability. Do not make the reduced motion experience feel dead.
Test the live toggle. Open browser devtools. In Chrome: open the Rendering panel (More tools becomes Rendering) and find the "Emulate CSS media feature prefers reduced motion" dropdown. Toggle between and reduce while the page is live. Verify your gsap.matchMedia branches swap without a page reload and without leaving orphaned tweens or stale ScrollTriggers.
Test at the OS level. Devtools emulation is good for fast iteration, but also test with the actual OS setting. On macOS: System Settings becomes Accessibility becomes Display becomes Reduce Motion. On Windows: Settings becomes Ease of Access becomes Display becomes Show animations in Windows. On iOS: Settings becomes Accessibility becomes Motion becomes Reduce Motion. Toggle it and return to your page; verify the correct branch is running.
Check focus and ARIA. After reduced motion animations, elements that are revealed must still be focusable in the correct order. Verify with keyboard only navigation that no element is trapped in a hidden state or left with or from a tween that was cut short. If you use autoAlpha (GSAP's combined opacity/visibility helper), confirm fully visible elements end at.
Run a real world vestibular check. Close your eyes, describe your animations out loud to someone who cannot see the screen. If any description includes the word "flying," "spinning," "rushing," or "sweeping across," that animation needs a reduced motion alternative regardless of size.

Produce the artifact.

Below is a complete, self contained implementation you can drop into the rung 6 scaffold. It assumes a page with hero text, a staggered card list, and a parallax background, the typical rung 6 system. Adapt selectors to match your markup.

What this demonstrates.
gsap.matchMedia with named conditions, reducedMotion and fullMotion, so the logic reads as intent rather than boolean flags.
The full motion branch uses large y displacement and scrub driven parallax (both vestibular risks).
The reduced motion branch uses only autoAlpha fades with the same stagger rhythm, same communication, zero spatial movement.
The parallax scrub ScrollTrigger is absent from the reduced branch entirely.
Interactive hover still exists in the reduced branch but is clamped to zero movement.
Initial state is set once with gsap.set before the matchMedia block, so neither branch has to worry about elements flashing visible.

Pitfalls.

Pitfall 1: Checking the preference once at load and never again.

Fix: use gsap.matchMedia. It wraps a live MediaQueryList listener. When the OS setting changes, GSAP tears down the stale branch and activates the new one automatically.

Pitfall 2: Removing all animation in the reduced branch.

Fix: design a minimal variant. Fade in reveals still orient the user. Stagger timing still communicates list structure. Color and opacity changes on interaction still confirm input received. Removing everything makes the page feel broken.

Pitfall 3: Leaving elements hidden after an animation that got cut.

If you set as the initial state and then the user switches to reduced motion mid page load, the full motion tween that was going to reveal the element gets killed, but the element stays invisible.

Fix: in your reduced motion branch, always explicitly animate to (or the target visible state), even if the duration is short. Do not assume anything is already visible.

Pitfall 4: Putting hover effects inside matchMedia when they should be always on.

If you put your hover quickTo inside the matchMedia callback, it gets torn down every time the preference changes. Users who toggle back to full motion lose their hover rig until the next scroll event re fires.

Fix: hover effects that are safe in both modes (very small transforms, color changes) go outside matchMedia. Inside the hover handler, read inline to clamp the magnitude.

Pitfall 5: Paralaxing with CSS transform outside GSAP's awareness.

Some teams run parallax through vanilla CSS or transform set by scroll event listeners outside GSAP. These are invisible to gsap.matchMedia teardown.

Fix: centralize all motion inside gsap.matchMedia callbacks, or add your own change listener to the MediaQueryList and manually kill/restart non GSAP motion.

Pitfall 6: Scrub driven animations in the reduced branch.

Even with a small y value, a animation moves every time the user scrolls, which is exactly the uncoupled visual motion that triggers vestibular symptoms. Replace with toggleActions (one shot at entry) or remove the ScrollTrigger entirely.

Fix: in the reduced branch, scrub is banned. Use or no ScrollTrigger at all.

Pitfall 7: Forgetting clearProps on properties that were reset.

When the full motion branch runs first and sets on the parallax background, then the user switches to reduced motion, GSAP reverts the tween, but the element may have its inline transform partially applied or cleared differently depending on timing. Using in the reduced branch ensures the property is cleanly reset.

Pitfall 8: Assuming means "wants maximum motion".

means the user has not expressed a preference, not that they want aggressive animation. Users on mobile data, in bright sunlight, with attention difficulties, or simply with aesthetic taste may not have enabled OS reduce motion but still experience fatigue from excessive animation. Use as design latitude, not a mandate for spectacle.

Pitfall 9: Trapping keyboard focus inside an animated overlay.

If a modal or drawer animates open, keyboard focus must move to the opened element, and tab order must not escape to behind the modal content. This is a WCAG requirement independent of motion preferences. Common GSAP mistake: hides elements visually and removes them from tab order (because is set), which is correct, but if your reveal tween is delayed or staggered, focus may try to enter the element before GSAP has set. Fix by setting immediately in the reduced branch (short or zero duration), and managing focus programmatically with in the tween's onComplete.

Terms used.

A CSS media feature that reflects the user's operating system preference for reduced interface motion. Its values are reduce (user has requested less motion) and (user has expressed no preference).

vestibular disorder
A class of inner ear and neurological conditions that affect balance and spatial orientation. Visual motion that does not correspond to physical movement can provoke dizziness, nausea, and migraines in affected individuals.

A GSAP utility that registers animation setup callbacks against CSS media query conditions. When a condition becomes active, the callback runs; when it becomes inactive, GSAP automatically reverts all tweens and kills all ScrollTriggers created inside that callback.

conditions object
The first argument to when using the named condition form, a plain object mapping human readable names to CSS media query strings. GSAP resolves these and passes a context.conditions object with boolean values into the callback.

autoAlpha
A GSAP specific pseudo property that combines opacity and visibility. When autoAlpha reaches, GSAP sets (removing the element from tab order and screen reader flow). When it rises above, visibility is restored to visible. This is the preferred way to reveal/hide elements in accessible animations.

clearProps
A GSAP utility (used in gsap.set or as a tween property) that removes inline styles set by GSAP, restoring the element to its CSS defined state. Critical when switching branches to avoid stale transform values.

toggleActions
A ScrollTrigger property that fires a named animation action (play, pause, resume, reverse, restart, reset, complete, none) when the scroll position crosses each of the four trigger checkpoints (onEnter, onLeave, onEnterBack, onLeaveBack). Unlike scrub, it fires discrete one shot actions rather than continuously mapping animation progress to scroll position.

scrub
A ScrollTrigger mode that directly couples animation progress to scroll position, creating a continuous visual motion response to scrolling. A vestibular risk in the reduced motion context; replaced with toggleActions in the reduced branch.

MediaQueryList
The browser API object returned by. It exposes (current state) and a change event that fires when the matched state changes. gsap.matchMedia is built on top of this API.

WCAG (Web Content Accessibility Guidelines)
The international standard for web accessibility, published by the W3C. Relevant here: success criterion 2.3.3 (Animation from Interactions) in WCAG 2.1 Level AAA, which states that motion animation triggered by interaction can be disabled unless it is essential to the functionality.

Going deeper.

Verify current WCAG criterion numbers and levels in the official W3C documentation, the spec evolves and success criteria can move between levels. As of this writing, animation from interactions is covered at AAA, but browser vendors and accessibility advocates have argued for promoting it; check the current spec before citing compliance in production work.

Study the intersection of ARIA live regions and animation. When content updates dynamically (a counter incrementing, a notification appearing), you often want both a visual tween and an ARIA region announcement. Coordinating the two, so the screen reader announces after the animation completes, not while the element is invisible, requires careful use of onComplete callbacks and.

Explore the media query as the next accessibility frontier in CSS. It is analogous to for users who run high contrast or system color modes (common in low vision and photosensitivity contexts). GSAP color animations should be audited against forced colors mode just as spatial animations are audited against reduced motion.

The bridge to rung 9: now that your animation system is scoped, cleanly torn down, and accessible, you are ready to extend it with the specialized plugin layer. Rung 9 introduces Flip (layout state animation), MotionPath (curved trajectory), and Draggable, each a plugin that slots into the same GSAP core model you have been building on, and each carrying licensing considerations worth verifying against current GSAP documentation before shipping.


Part 13. The Plugin Ecosystem Flip Motionpath Draggable.

The Plugin Ecosystem: Flip, MotionPath, Draggable.
Expand the engine: GSAP's plugin layer solves the hard animation problems the core deliberately leaves to specialists, layout transitions, path following, and rich drag interactions.

Tier: Expert Lesson handle: Build a layout that animates between two arrangements with Flip on a reorder, sends an element along a curved MotionPath, and makes a panel Draggable with bounds and snap, wiring all three into one coherent interaction.

Intuition.

Think of GSAP's core engine as a precision lathe. It interpolates numbers beautifully, opacity, x, scaleX, whatever you hand it. But a lathe does not bend pipe, and it does not drill holes. For that you reach for the right attachment.

GSAP's plugins are attachments. Each one solves a class of problem that would require painful, fragile, hand rolled math if you tried to wedge it into raw tweens. They don't replace the core model, they extend it. Every plugin still outputs tweens, still sits on timelines, still obeys easing and duration. The API surface you learned in the first eight lessons carries forward completely. You are just handing a harder instruction to the same engine.

The three plugins this lesson covers each handle a problem that comes up constantly on real products:

Flip handles state change animation, the case where you want to animate between two layout states that the DOM, not GSAP, defines. Think reordering a card grid, moving an element from one container to another, or expanding a collapsed panel. Normally you'd have to calculate pixel deltas yourself. Flip does the math.

MotionPath handles path following animation, the case where an element needs to travel along a curve, not a straight line. Backgrounds in hero sections, icons orbiting a central element, game tokens moving along a board. You describe the path in SVG; MotionPath handles position and (optionally) rotation.

Draggable handles drag interactions, the case where the user's pointer or touch controls an element's position, with optional bounds, inertia, and snapping. It composes cleanly with Flip and timelines so that a throw can launch the next animation.

A fourth concept runs underneath all three: the plugin registration system. GSAP plugins must be registered before use. Understanding why, and understanding how to import only what you need for tree shaking, is what separates production code from prototype code.

What's Actually Happening.

The plugin registration model.

GSAP ships its core engine and its plugins as separate modules. When a plugin registers itself, via, it installs new capabilities into the shared gsap namespace. Registration is a one time, application level operation; do it once at startup, usually in your root file.

Why require explicit registration at all? Tree shaking. Modern bundlers (Vite, Webpack, Rollup) can eliminate code that is imported but never referenced at execution time. If plugins auto registered on import, the bundler couldn't prove they were unused and would bundle everything. Explicit registration keeps your bundle lean: import only the plugins you actually call, register them, and the rest stays out of the build.

In a no bundler/CDN context you get a UMD build where plugins auto register on load, but the explicit call is still harmless and is good habit.

Licensing tiers.

Before going further: GSAP has a free tier and a paid Club tier. The free tier covers the core engine, ScrollTrigger, and several plugins including Flip, MotionPathPlugin, and Draggable. Some plugins, including MorphSVG, SplitText, InertiaPlugin (the full physics quality version), and a few others, require a Club GreenSock or Club GSAP membership. The exact plugin to tier mapping changes as GSAP evolves, so always verify against current docs at gsap.com before shipping. This lesson uses only plugins that are in the free tier at the time of writing, but treat that as a starting point, not a guarantee.

Flip: the FLIP technique, mechanized.

The FLIP technique (First, Last, Invert, Play) is a UI pattern coined by Paul Lewis. The idea is elegant:
First, record where elements are right now, before any DOM change.
Last, make your DOM change (reorder, reparent, show/hide). Elements jump to their new positions instantly.
Invert, immediately offset each element back to its old visual position using transform, making it appear as though nothing moved yet.
Play, animate the transforms back to zero, so the elements appear to glide from old to new position.

The browser only does one layout pass (at step 2). The animation runs entirely in the compositor via transforms. This is why FLIP is fast, it converts expensive layout animation into cheap transform animation.

One real layout pass at "Last"; everything from "Invert" onward is transform only and compositor friendly.

GSAP's Flip plugin mechanizes all four steps. You never manually calculate pixel offsets. Flip records positions via, you do your DOM mutation, then runs the invert and play automatically.

accepts a selector string, a NodeList, or an array of elements. It snapshots each element's bounding rect and computed transforms before the DOM change. then creates a timeline (a real GSAP timeline, fully composable) that runs the invert and play animation. The returned timeline can be added to a parent timeline, paused, reversed, it's just a timeline.

The onEnter and onLeave callbacks receive elements that entered or left the recorded set during the DOM mutation. This is how you animate new elements flying in and removed elements flying out, keeping everything in sync.

One more important option: absolute. When set to true, Flip temporarily makes animating elements during the transition. This prevents the layout from reflowing as elements move, essential when animating grid children that would push siblings around mid animation.

MotionPath: path following animation.

MotionPathPlugin lets a GSAP tween target move along an SVG path or an explicit array of points. Under the hood, it samples the path's length at each tick, computes the (x, y) coordinate for the current progress, and sets the element's x and y accordingly. All the length math that would be painful with raw SVG APIs is handled internally.

The most common usage: pass a path selector or path data string to the motionPath property in a call.

path, the SVG path element or path data string to follow.

align, if provided, GSAP offsets the element's position so it visually aligns to the path (accounting for the element's own size and transform origin). When align equals path, the element tracks the path precisely.

autoRotate, when true, the element rotates to match the tangent of the path at each point, so it looks like it is actually traveling along the curve rather than sliding sideways. You can pass a number instead of true to add a fixed rotation offset (useful when your element's "nose" isn't pointing at 0°).

alignOrigin, as fractions of the element's width/height, defining which point of the element tracks the path. is the center; would put the bottom center on the path.

start and end, fractions (0, 1) letting you animate along only a portion of the path.

The path itself does not have to be visible. A common pattern is an SVG with that exists purely as an invisible track. MotionPath will still sample it correctly.

You can also pass a raw array of points and GSAP will build a smooth curve through them via a Catmull Rom spline:

curviness controls how aggressively the spline curves between points. is straight line segments; is very loopy.

Draggable: pointer and touch drag with physics.

Draggable wraps an element in a pointer/touch event system and, crucially, feeds position back into GSAP so that all transforms stay in sync. Without Draggable, you might set element.style.left with pointer events and then try to animate with GSAP, which sets. They conflict. Draggable keeps everything on the same transform pipeline.

returns an array of Draggable instances (one per element matched). The destructured first element is the instance you interact with.

type, what axes are draggable., (both), or (rotational drag around a center point).

bounds, constrains dragging to a container (selector, element, or object). The element cannot be dragged beyond the bounds of the container.

inertia, when true, releasing the drag continues motion with momentum and decays to a stop. This requires InertiaPlugin, which is a Club tier plugin. If you don't have it, omit and the drag stops immediately on release. Always check current licensing docs.

snap, a function (or object with x/y functions) that receives the post inertia resting value and returns the snapped value. Runs after the throw decays, pulling the element to the nearest grid point, angle, or custom target. This is where you implement magnetic docking or grid alignment.

onDragStart, onDrag, onDragEnd, callback hooks. Inside these, this is the Draggable instance, giving you this.x, this.y, this.deltaX, this.deltaY, this.target, this.isDragging, and more.

Draggable also fires standard GSAP events (onPress, onRelease) and dispatches DOM custom events if you need to listen from outside GSAP.

To programmatically move a Draggable element, use GSAP to animate its position and then call to sync the internal state:

How plugins compose with the core model.

The key insight: all three plugins produce or consume standard GSAP tweens and timelines. Flip.from returns a timeline. MotionPathPlugin adds a property handler that gets called every tick alongside opacity, scale, or anything else in the same tween. Draggable's callbacks can trigger gsap.to calls that join existing timelines.

This means you can:
Add a Flip timeline to a master timeline as a labeled section.
Scrub a MotionPath tween with ScrollTrigger (set ).
Have Draggable's onDragEnd kick off a Flip state transition.
Nest a MotionPath tween inside a staggered timeline.

The composition surface is the same stack from lessons 3 through 6. Plugins add new inputs to that stack, not a new stack.

The Workflow (copy this).

This workflow wires all three plugins into a single coherent demo: a card grid that reorders with Flip, a token that flies along a curved path, and a sidebar panel that is draggable with snap.

1. Register all plugins once at app startup.

Do this before any component or module that uses animation runs. In a React/Vue/Svelte app, put it in your root entry file, not in a component.

2. Build the Flip reorder.

Set up a button that shuffles cards. On click:

is a built in utility that shuffles an array in place and returns it.

3. Build the MotionPath flight.

Add an SVG track to your HTML (can be ):

Trigger the flight on a button:

4. Build the Draggable panel.

edgeResistance gives a "rubber band" feel as you approach the bounds boundary. Values closer to 1 feel stiffer.

5. Connect them into one coherent interaction.

The power comes from chaining. When the user throws the panel to a new docked position, onDragEnd fires a Flip to reflow the grid. When the grid reorders, returns a timeline you can then off to launch the token flight:

Produce the Artifact.

Below is a self contained HTML file you can open in a browser directly (uses CDN). Read it end to end before running, each section is annotated with what it demonstrates.

Save this as and open it in a browser. You should see:
A draggable sidebar panel that snaps to a 50px grid on release.
Eight cards in a grid. Click "Shuffle Cards", they animate to their new positions. After they settle, the rocket token automatically flies along the dashed curve.
The "Launch Token" button triggers the flight independently.

This is the complete composed interaction. Each plugin does its job; GSAP's timeline model stitches them together.

Pitfalls.

Forgetting to register plugins.

Symptoms: nothing animates, or you get a warning like. Fix: always call before any animation code runs. Put it at the top of your entry file, not inside components.

Calling after the DOM change.

The entire point of Flip is to capture positions before mutation. If you call getState after moving elements, Flip has no delta to invert, the animation is a no op or produces garbage positions. Fix: always snapshot, then mutate, never the reverse.

MotionPath path coordinates are in the wrong coordinate space.

If your element flies off to a strange position, the path element's coordinate system (its parent SVG's viewport) doesn't match the animating element's coordinate system. Fix: put the SVG in the same stacking context as the element you're animating, or use align to let GSAP compute the offset automatically. is almost always what you want.

Draggable conflicts with GSAP transforms.

If you set element.style.left or element.style.top directly (not via GSAP) and then attach Draggable, the internal state goes out of sync. Fix: use only GSAP (gsap.set, gsap.to) to position elements that will be Draggable, and call after any programmatic position change.

Using without InertiaPlugin.

In the CDN build, silently does nothing if InertiaPlugin isn't loaded; in a bundler, it throws. InertiaPlugin is a Club tier plugin. Fix: check your licensing tier, load InertiaPlugin if you have access, or implement simpler momentum with a custom ease instead.

Not cleaning up Draggable instances in SPAs.

If you mount/unmount components repeatedly, Draggable attaches event listeners that won't be removed unless you call. Fix: in React's useEffect, Vue's onUnmounted, or Svelte's onDestroy, store the instance and call on teardown. Lesson 10 covers gsap.context as the unified cleanup solution for all of this.

Absolute positioning during Flip causing visual artifacts.

temporarily makes elements during the Flip transition. If the container has, absolutely positioned elements will clip at its boundary mid animation. Fix: set on the container during the Flip, or omit and accept that siblings may shift slightly mid animation.

Applying autoRotate when the asset faces the wrong direction.

aligns the element's right edge (0° in SVG) to the path tangent. If your asset faces upward by default, it will appear to travel sideways. Fix: pass (or whatever offset corrects for the asset's default orientation).

Terms Used.

Flip (plugin), GSAP plugin that implements the FLIP technique: records element positions before a DOM change, then animates the delta as compositor friendly transforms.

FLIP technique, First, Last, Invert, Play. A UI pattern that converts expensive layout changes into cheap transform animations by capturing bounding rects before and after a DOM mutation., Records the current position, size, and transform of the target elements. Must be called before any DOM mutation., Runs the invert and play step. Returns a GSAP timeline. Accepts onEnter/onLeave callbacks for entering/leaving elements.

absolute, Flip option that temporarily makes animating elements during the transition to prevent layout reflow mid animation.

MotionPathPlugin, GSAP plugin that animates an element along an SVG path or array of points, handling length sampling and optional rotation alignment.

motionPath, The property key used inside a vars object to specify MotionPath options: path, align, autoRotate, alignOrigin, start, end.

autoRotate, MotionPath option that rotates the element to match the path tangent at each frame. Accepts true or a number (degree offset).

align, MotionPath option that offsets the element's position so it visually tracks the path, accounting for the element's size and transform origin.

alignOrigin, MotionPath option specifying which point of the element (as ) tracks the path.

Draggable, GSAP plugin that makes an element moveable via pointer or touch events, outputting coordinates through GSAP's transform system., Factory that returns an array of Draggable instances. Options include type, bounds, inertia, snap, and lifecycle callbacks.

bounds, Draggable option constraining drag to a container element or explicit rect. The element cannot be dragged beyond the boundary.

edgeResistance, Draggable option giving a rubber band feel near bounds. Higher values feel stiffer.

snap, Draggable option: a function or object of functions that receive the post inertia resting value and return a corrected value (e.g., grid snapping).

InertiaPlugin, Separate Club tier plugin that adds physics based throw momentum to Draggable. Required for to have any effect., One time call that installs a plugin into the GSAP namespace. Required for bundler tree shaking to work correctly.

Club GreenSock / Club GSAP, The paid membership tier that unlocks premium plugins. Exact plugin to tier mapping should be verified at gsap.com., Removes all event listeners and cleans up a Draggable instance. Required in SPAs to prevent listener leaks on unmount., Syncs a Draggable instance's internal position state after the element has been moved programmatically via GSAP.

Going Deeper.

Flip + scroll: Try feeding a Flip timeline into a ScrollTrigger with. The card reorder becomes a scroll driven layout morph, a technique common on portfolio sites.

MotionPath + draw on: Animate on the path element in sync with the token's motionPath progress so the track appears to draw itself as the element travels along it. Combine both in a single timeline.

Draggable + Flip: When a dragged element is dropped into a new container, call before the DOM reparenting and immediately after. The result is a drag and drop reorder where items animate naturally into their new slots, the interaction pattern used in kanban boards and list builders.

InertiaPlugin deep dive: If you have Club access, InertiaPlugin exposes a physics solver you can use independently of Draggable, for spinning wheels, elastic sliders, or any element you want to decelerate with realistic momentum.

gsap.utils: Explore the full gsap.utils namespace. It contains shuffle, clamp, mapRange, interpolate, toArray, and more, small utilities that eliminate a lot of boilerplate in plugin heavy code.

Rung 10 bridge: You now have a toolkit that can handle almost any animation problem. The final rung asks: how do you build a system out of these tools? Lesson 10 covers gsap.context for lifecycle safe scoping and teardown, a shared motion language across a product, and coordination strategies when dozens of timelines and ScrollTriggers coexist in a framework based app. The move from "I can animate anything" to "our team animates consistently and safely" is what separates expert from master.


Part 14. Architecting Large Animation Systems.

Architecting Large Animation Systems.
From animator to architect: Build a maintainable motion layer with shared tokens, reusable factories, lifecycle safe scoping, and a ScrollTrigger registry, then prove it mounts, reverts, and re mounts cleanly across navigation.

Tier: Master Lesson handle: Design a small animation system module: ease/duration tokens, a few reusable timeline factories, gsap.context scoping for component mount/cleanup, and a registry coordinating ScrollTriggers, then prove it mounts, reverts, and re mounts cleanly across navigation.

Intuition.

Think about how a design system works for visual UI. Before it exists, every engineer picks their own font sizes, spacing values, and button colors. The product looks inconsistent, and changing the brand palette means hunting through a thousand files. The design system solves this by establishing tokens, named values that carry meaning, and components that consume them. When the brand color changes, you update one token and the whole product follows.

Animation has the same problem at product scale. Without intentional architecture, every engineer writes durations like and and, picks eases by feel, and builds timelines that are impossible to audit or change systematically. The hero animation and the modal animation and the carousel animation feel like they belong to three different products. When the creative director says "everything needs to feel snappier," you're back to searching and praying.

A motion system applies the same token and component thinking to animation:
Duration tokens give semantic names to time intervals. duration.fast is faster than duration.base, which is faster than duration.slow. You never hard code again.
Ease tokens give semantic names to timing curves. ease.enter means something different from ease.exit and ease.emphasize.
Animation factories are functions that take a target and produce a configured timeline. They consume tokens internally so changing a token changes every factory that uses it.
gsap.context is the mechanism that keeps all of the above from leaking across component lifecycles. It is what turns a collection of animations into a system that can be safely mounted, unmounted, and remounted.

The analogy for gsap.context: imagine every animation you create inside a component gets tagged with a colored sticky note. When the component unmounts, you peel off every sticky note of that color and throw them away, tweens, timelines, ScrollTriggers, all of them, gone. Without it, animations from destroyed components keep running, ScrollTriggers keep listening, and you get memory leaks and ghost animations that flicker on pages they no longer belong to.

At product scale, you also need a way for many components, many ScrollTriggers, and many timelines to coexist without stepping on each other. That is the job of a registry, a thin coordinator that gives each animation a name, tracks what is alive, and provides a single point of control for global operations like pausing all motion during a loading state or killing everything before a page transition.

What's actually happening.

gsap.context, the mechanism.

When you call, GSAP does two things:
It executes fn immediately, and while that function runs, it tracks every tween, timeline, and ScrollTrigger that GSAP creates, not by magic, but because all those factories go through the GSAP scheduler, which the context hooks into.
It returns a context object with a method. Calling kills every tracked animation and resets every target to its pre animation state. A method lets you keep adding animations to the same context after initial creation.

The optional scope argument is an element or ref. When a scope is provided, you can use selector strings inside the context function and GSAP will scope them to that element, preventing the classic bug where matches the wrong element on a page with multiple components.

A component is in exactly one state at a time; is what makes remounting safe instead of leaking tweens and ScrollTriggers.

Global defaults, gsap.defaults and gsap.config.

sets property defaults that apply to every tween created after the call. If you set, every subsequent tween that does not specify its own ease or duration will inherit those values. This is how you make your token system apply globally without passing options to every call.

controls engine level behavior: whether GSAP auto sleeps after inactivity, the unit used for transforms, and so on. Unlike defaults, these are engine flags, not animation properties.

The ScrollTrigger refresh lifecycle.

Every ScrollTrigger instance calculates its trigger positions at creation time. When the page layout changes, on resize, after dynamic content loads, after a font finishes loading, those cached positions go stale. recalculates all of them. In an architecture with many triggers, you want a single coordinated refresh, not each component independently calling refresh and causing a cascade.

lets you hook into the refresh cycle to update anything that depends on scroll positions.

Why double init breaks everything.

In frameworks with strict mode or hot module reloading, component setup functions can run twice. If your animation setup code runs twice against the same DOM without cleanup between runs, you get doubled tweens, doubled ScrollTriggers, and doubled event listeners. The result is erratic motion and scroll behavior that is almost impossible to debug because the symptom (weird animation timing) is far from the cause (a stale second instance).

gsap.context solves this because the canonical pattern is: create context in setup, call in teardown. If teardown runs before setup runs again, which it does in every well implemented framework lifecycle, there is no double init.

Factories vs. direct calls.

A factory is a function that returns a configured, paused timeline. The caller decides when to play it. This separation of configuration from playback is the architectural key:

When all your animations are factories, a page transition coordinator can call on each one in order, them during loading, or them on exit, without knowing anything about their internals.

The workflow (copy this).

1. Define your motion tokens.

Create a single module, that exports named duration and ease values. These are the only place you ever write raw numbers or ease strings. Everything else imports from here.

2. Set global defaults.

In your app's entry point (before any animations run), call with your base token values. This means factories that do not specify an ease or duration will automatically use your tokens, saving you from threading tokens through every call.

3. Write animation factories.

Each factory is a pure function: it takes DOM references (or a container element), creates a paused timeline using tokens, and returns it. It does not play the timeline. It does not know about the component lifecycle. It does not touch the DOM beyond what GSAP needs.

4. Wire factories into components via gsap.context.

In each component, create a gsap.context in the mount/setup hook, run your factories inside it, and call on the timelines you want to start immediately. Store the context object. In the unmount/cleanup hook, call.

5. Build a ScrollTrigger registry.

Create a module that maintains a Map from string IDs to ScrollTrigger instances. Expose, and killAll. Components register their triggers through this registry. Page transitions call killAll before tearing down the page. This prevents stale triggers from outliving their DOM.

6. Test mount revert remount.

In your test harness or a dedicated test page, render a component, verify animations play, unmount it (triggering ), verify all styles are cleared, and mount it again. Verify animations play correctly the second time. This is your regression test for double init and memory leaks.

Produce the artifact.

Below is a complete, runnable motion system. It is intentionally small, the point is the shape, not the size. Extend it rather than replacing it., the shared motion language., global GSAP configuration., the ScrollTrigger coordinator., reusable timeline factories., React hook for lifecycle safe mounting.

HeroSection.jsx, a component that uses the system., coordinating navigation.

The mount revert remount test.

This is the core correctness proof for your system. Run it manually on a dedicated test page, or automate it in your test suite using a headless browser:

Pitfalls.

Pitfall 1: Running factories outside a context.

If you call a factory function outside a gsap.context, the timeline and any ScrollTriggers it creates are untracked. They will not be reverted when the component unmounts. The fix: always create your context first, then call factories inside it.

Pitfall 2: Storing the timeline reference outside the context and playing it after revert.

If you need to replay the animation, re create the context. Do not hold references to timelines across a revert boundary.

Pitfall 3: Not scoping selectors.

Without a scope element, matches every on the page. On a page with multiple mounted instances of the same component, every instance animates every card. Always pass the container element as the scope or use.

Pitfall 4: Calling inside a ScrollTrigger callback.

Refreshing inside an onUpdate or onEnter callback causes a recursive refresh loop. Keep refresh calls outside of callbacks, use to push it to the next tick if you need to refresh in response to an event.

Pitfall 5: Forgetting gsap.registerPlugin when the plugin is tree shaken.

In a bundled app, plugins are tree shaken unless explicitly imported and registered. If ScrollTrigger animations silently do nothing, the first thing to check is whether was called before any ScrollTrigger usage. Call it once in your initMotionSystem entry point.

Pitfall 6: Double registering triggers without checking.

If a component's setup function runs twice (React strict mode, HMR) without an intervening cleanup, and your registry's register does not kill the existing trigger before storing the new one, you end up with two live triggers pointing to the same DOM element. The registry's register implementation above handles this with an explicit kill check, keep that guard.

Pitfall 7: Hardcoding durations in some factories and using tokens in others.

The whole point of the token system is consistency. Audit your factories periodically: grep for raw duration numbers and ease strings in and replace them with token references. A linter rule that flags raw numbers in that file pays dividends at scale.

Pitfall 8: Calling after animations have already started.

affects tweens created after the call, not tweens already in flight. If you set defaults late, after components have begun mounting, some animations will inherit the defaults and some will not. Always call initMotionSystem (which sets defaults) in your app's entry point, before any component tree renders.

Pitfall 9: Using instead of.

kills tweens targeting that element, but does not reset inline styles and does not kill ScrollTriggers. It is a sledgehammer for specific targets, not a lifecycle tool. Use for component teardown; reserve killTweensOf for targeted interruption of specific animations.

Pitfall 10: Not testing on actual route navigation.

The mount revert remount unit test catches double init bugs, but real navigation has timing differences, the outgoing page unmounts while the incoming page begins mounting. Test your page transition sequence end to end in a browser: navigate forward, navigate back, navigate forward again. Watch for ghost animations and stale ScrollTriggers using the browser's animation inspector and.

Terms used.

motion system, The combination of tokens, factories, lifecycle hooks, and a ScrollTrigger registry that together constitute a maintainable, team scale animation layer.

duration token, A named constant representing a semantic time interval (e.g., ). Used in place of raw number literals.

ease token, A named constant representing a semantic timing curve (e.g., ). Used in place of raw ease strings.

animation factory, A pure function that accepts DOM references and returns a paused, configured GSAP timeline. It does not play itself; the caller controls playback.

gsap.context, A GSAP API that tracks all tweens, timelines, and ScrollTriggers created within a scope function, and provides a method that kills them all and resets their targets., The context method that kills all tracked animations and removes any inline styles GSAP set on their targets, restoring the DOM to its pre animation state.

scope element, The optional second argument to gsap.context. When provided, selector strings inside the context function are resolved relative to this element rather than the document root.

ScrollTrigger registry, A Map based coordinator that tracks named ScrollTrigger instances. Enables centralized cleanup before page transitions and global operations like disabling all triggers during a loading state., Sets property defaults that are inherited by every tween created after the call, unless the tween specifies its own values. The mechanism by which global token values propagate without explicit threading., Sets engine level GSAP flags (auto sleep, unit preferences, etc.) that are distinct from per tween animation properties.

double init, The bug that occurs when a component's setup function runs twice against the same DOM without an intervening cleanup, producing duplicate tweens and ScrollTriggers.

mount revert remount test, The canonical integration test for a gsap.context based motion system: render a component, verify animations, unmount, verify cleanup, remount, verify animations again., A method on the context object that lets you register additional cleanup functions or add more animations to a context after its initial creation., Returns a selector function scoped to a given element, so CSS selector strings only match descendants of that element.

Going deeper.

You have now worked through the complete arc from individual tween to product scale motion architecture. Here is where to go next:

Deepen gsap.context mastery. The GSAP docs cover advanced patterns: adding named functions to the context so they can be called externally (for imperative triggers like button clicks), conditional cleanup logic, and context reuse across async operations. Read the official context documentation with your new mental model, it will land differently now.

Explore the GSAP Plugin Club. Lessons 9 and 10 have referenced the club plugins (Flip, MotionPath, Draggable, SplitText, MorphSVG, and others) without going deep on each. Each plugin has its own architectural considerations for lifecycle and cleanup. The patterns in this lesson, contexts, factories, registry, apply equally to club plugin animations.

Study real motion design systems. Several design forward companies have published their animation tokens and principles: look for Stripe, Linear, and Vercel's motion documentation. The vocabulary you've built in this guide lets you read and critique these systems technically rather than just aesthetically.

Write a motion audit. Take an existing codebase and apply the lens from this lesson: where are raw duration literals? Which animations are not inside contexts? Which ScrollTriggers are not tracked? A motion audit is a high leverage engineering task that produces measurable improvements in consistency and robustness.

Integrate with your router. The pageTransition.js module in this lesson is a sketch. Wiring it to your actual router (React Router, Next.js, TanStack Router, Vue Router) requires hooking into navigation events, each router exposes this differently. The GSAP community forums and the ScrollTrigger docs have router specific examples worth studying.

Performance profile your system. Lesson 7 covered the rendering pipeline and compositor friendly properties. Now that you have a system, run a Chrome Performance trace during a page load: look for long running JS frames during animation setup, and for paint or layout events triggered by your tweens. The system you built in this lesson makes that easier, because all animation creation is centralized and traceable.

This is the final lesson in the GSAP Professional Web Animation guide. The arc: a single tween (L1) becomes the feel of motion (L2) becomes sequences (L3) becomes many targets (L4) becomes scroll driven motion (L5) becomes resilient scroll systems (L6) becomes performance fundamentals (L7) becomes accessibility (L8) becomes the plugin ecosystem (L9) becomes and now, the architecture of the system that produces it all (L10). The tools are in your hands. Build things that move with intention.


Part 15. Debug.

GSAP: Debugging at Staff Level.
Motion bugs are bugs in time and geometry, the fix is almost never in the tween itself but in what the browser measured, when it measured it, and whether the animation was ever cleaned up.

The trap of animation debugging is that the symptom and the cause live in different places. The element jumps, so you stare at the tween. But the tween is fine; the layout it measured against shifted after a font loaded. The scroll animation fires late, so you tune the start string. But the start string is right; a ScrollTrigger from the previous route is still alive and fighting yours. A staff engineer's whole edge here is refusing to debug the thing that is visibly wrong and instead interrogating the invisible state around it: measurement timing, instance lifecycle, and which thread is doing the work.

How this layer fails.

GSAP animation has a small, recurring set of characteristic failure modes. Learn the taxonomy and most bugs announce their family before you've finished reading the report.
Stale measurement failures. ScrollTrigger and from/fromTo tweens record positions and starting values at a moment in time. If layout changes after that moment, a web font swaps in, an image without intrinsic dimensions loads, a lazy section expands, a sibling animation resizes a container, every measurement is now wrong and the animation fires at the wrong pixel, pins the wrong height, or scrubs across the wrong range. Nothing errors; the geometry silently lies.
Lifecycle / leak failures. In any SPA or component framework, animations and ScrollTriggers created on mount but never reverted on unmount accumulate. Symptoms: reveals that get faster or double trigger, scroll positions that drift, memory climbing across navigation, and "ghost" animations firing on elements that no longer exist. This is the dominant failure class in React/Vue GSAP work.
FOUC / initial state failures. With gsap.from, the element's final state is its natural DOM state, so on slow loads it renders fully visible for a frame before GSAP yanks it to the start, a flash of the un animated content. fromTo and explicitly set initial states exist largely to defeat this.
Property cost / jank failures. The animation is logically correct but animates layout or paint triggering properties (width, top, left, ), forcing the browser to recompute geometry or repaint every frame and collapsing frame rate. Feels like "GSAP is slow"; is actually "you asked the browser to do expensive work sixty times a second."
Registration / bundling failures. A plugin works in dev and vanishes in production because it was registered in a code path that tree shaking dropped, or never registered at all. The properties it would handle are silently ignored.
Conflict / override failures. Two tweens target the same property of the same element. GSAP's overwrite behavior resolves the conflict, but not always the way you expected, and one animation appears to "not run" because another killed it.
Reduced motion / preference failures. The animation ignores, or a matchMedia branch fails to revert when the viewport or OS preference changes, leaving the user in a stuck intermediate state.

The triage sequence, the first fifteen minutes.

Order matters because each step is cheaper than the last and rules out an entire failure family. Do them in this order and resist skipping ahead to the fix.
Read the console first. Thirty seconds. A missing plugin warning, a trial domain warning, or (for a dead animation) a check that your selector matches anything, returning an empty array ends the investigation immediately. You are ruling out the silent registration and empty target failures before spending any real effort. An animation that "does nothing" with a clean console is a very different problem from one with a warning, and you must know which you have.
Turn on markers (for anything scroll linked). The next cheapest ground truth. Markers instantly separate "the trigger positions are wrong" from "the trigger is right but firing against stale geometry." This single observation splits the two largest scroll failure families apart. If markers are placed exactly where you intended and the animation still misbehaves, you have a staleness or lifecycle bug, not a configuration bug, and you've saved yourself an hour of tuning strings that were never wrong.
Check the live instance count. and. Navigate away and back and watch the numbers. Climbing counts are a leak; that reframes the entire investigation from "my animation is wrong" to "an old animation is interfering." This is third because it's slightly more work than steps 1 and 2 but catches the failure family they can't.
Only now, look at the tween itself, its properties, its ease, its duration, its overwrite behavior. By the time you reach here you've eliminated registration, empty targets, position config, staleness, and leaks. The tween is usually innocent, which is exactly why you check it last.

The discipline is that steps 1, 3 each cost seconds and each eliminate a whole class. Juniors invert this order, they start editing the tween (step 4) and burn the afternoon because the real bug was a stale measurement (step 2) they never checked.

Localizing the fault, cutting the search space in half.
Freeze time, then bisect space. Scrub the timeline (GSDevTools, or set manually in the console) and park the playhead exactly on the frame where things look wrong. A frozen animation turns a moving bug into a static layout bug you can inspect in the elements panel. Now bisect: is the broken element's transform wrong, or its position in the flow wrong? One points at the tween, the other at the layout it measured.
Halve the timeline. For a sequencing bug in a long timeline, disable the second half of the tweens and see if the fault survives. If it does, it's in the first half; recurse. A timeline is a linear structure, binary search across its children finds the offending tween in a handful of steps instead of reading all of them.
Kill everything, add back one. For conflict, leak, and jank bugs, revert or comment out all animations and confirm the page is clean. Then add exactly one back. The moment the symptom returns, the last thing you added owns it. This is the fastest way to corner an override conflict, because it forces the two fighting tweens to reveal themselves one at a time.
Toggle the environment, not the code. For "works locally, breaks in prod," don't diff the code, diff the build. The bug is almost always bundling (a tree shaken plugin registration) or a measurement race that only appears at production asset load timing. Reproduce against a production build locally before you touch a line.
Isolate the property. For jank, replace the animated property with transform/opacity on a copy and profile both. If the copy is smooth, the original property is your culprit, you've halved the search from "the whole animation" to "this one property" with a single swap.

The hard bugs.

The stale measurement race (the classic nightmare). ScrollTrigger measures start/end during setup. A web font loads 400ms later, reflows the text, and every position below it shifts, but ScrollTrigger still holds the old numbers. It works on fast connections and in your dev environment (font cached) and breaks only for first time visitors on slow networks, which is precisely the population you can't easily reproduce. How you corner it: throttle the network in DevTools to force the late reflow, and confirm the fix by calling after fonts and images settle (font loading promises, image load events). The professional move is to design against it, reserve space for images with explicit dimensions and refresh on the font ready signal, rather than debug it reactively each time.

The zombie ScrollTrigger. You navigate away from a page in an SPA; the component unmounts but its ScrollTriggers were never reverted. They keep listening to scroll, keep firing callbacks against detached DOM, and when you return the new instance stacks on top of the corpse. Reveals fire twice, scroll math drifts, memory leaks. How you corner it: watch across navigations, a monotonically rising number is the confession. The fix is architectural: gsap.context scoping with revert on unmount, applied everywhere, so cleanup is structural rather than remembered case by case.

The from tween flash (FOUC heisenbug). gsap.from leaves the element in its natural, fully visible state until GSAP's first frame runs. On a fast load you never see it; on a slow load, or when the script is deferred, the element flashes in fully formed and then snaps to its hidden start position. It's a heisenbug because adding logging or slowing things down to observe it is exactly what makes it appear. How you corner it: stop trying to catch it in the act and reason about it structurally, any from on content that must not appear early is the suspect. Convert to fromTo with an explicit hidden start, or set the initial state up front (a hidden class GSAP clears, or gsap.set before paint), so there is no visible frame where the un animated state exists.

The invisible override conflict. Two tweens touch the same property of the same element, often one deliberate and one accidental, e.g. a hover tween and a scroll driven tween both writing scale. GSAP's overwrite logic kills one; the survivor is sometimes the one you didn't want, and the "dead" animation looks like a GSAP bug. How you corner it: the kill everything add one back bisection surfaces it fast, but the real tell is asking "does any other code path animate this exact property on this exact element?" Overwrite conflicts are always two tweens that don't know about each other; find the second one.

The scrub that lags behind the scroll. A scrubbed animation feels rubber banded or trails the scrollbar. It reads like a ScrollTrigger config problem but is usually a cost problem, the scrubbed timeline animates an expensive property, so each scroll event triggers layout/paint and the playhead can't keep up with the input. How you corner it: Paint flashing during the scroll. If the element repaints every frame, the lag is property cost masquerading as a scrub smoothing issue. Refactor onto compositor friendly properties before you touch the scrub value.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them keeps you from spending an hour in the wrong file.
"The start string is wrong." Usually it isn't, markers prove it's right. The real cause is stale measurement (step 2 vs step 3 in triage). Tuning a correct start string forever is the single most common wasted afternoon in ScrollTrigger work.
"GSAP is slow / it's a GSAP bug." GSAP is animating exactly what you asked at the frame rate the browser allows; the slowness is an expensive property, not the library. The fix is in your property choice, not in swapping animation tools.
"The animation didn't run." Feels like a broken tween; is almost always an empty target selector or a missing plugin registration, both silent, both caught in triage step 1. You can rewrite the tween ten times and it will never run against zero elements.
"It only breaks in production, so it's an environment/server issue." Rarely infrastructure; almost always a tree shaken plugin registration or a measurement race that production asset timing exposes. The bug is in your bundle config or your refresh timing, reproducible locally against a prod build.
"Reduced motion users report a stuck state, so reduced motion is buggy." The bug is usually that a matchMedia branch didn't revert when the condition changed, leaving a half applied animation, a lifecycle failure wearing an accessibility costume.

When to stop debugging.

Root causing a motion bug is satisfying, but a staff engineer knows motion is almost always decoration over working content, which changes the calculus: you can very often disable the animation and ship functioning, if plainer, UI while you investigate at leisure. That option is a luxury backend incidents rarely have, use it.

Mitigate first when: the animation is causing real harm, janking a checkout flow, trapping reduced motion users in a stuck state, or throwing errors that pollute your monitoring. Ship a fade in place of the broken motion, or gate the animation off entirely, now. A missing entrance animation costs you polish; a broken one costs you conversions and, for accessibility failures, potentially legal exposure. The content underneath still works, so stabilizing is cheap and almost never controversial.

Roll back first when: the regression arrived with a specific deploy and the animation layer is the suspect. Revert to the last known good build to stop the bleeding, then reproduce the bug on a branch off the bad commit. Because animation code is usually well isolated, rolling back just the motion layer rarely entangles other work.

Preserve evidence while you stabilize. Before you disable the animation, capture what you'll need to root cause later: a Performance panel recording of the janky interaction, a screen capture of the visible glitch, the value of at the moment of failure, and the exact viewport, network throttle, and device where it reproduced. Stale measurement and leak bugs are viciously environment dependent, if you stabilize without recording the conditions, you may never reproduce them again, and you'll be back here in a month with no more information than you have now. Stabilize the user experience, but never destroy the crime scene on your way out.

See also./tools.md, the instruments referenced throughout this playbook (markers, GSDevTools, the Performance and Rendering panels)./concepts.md, the concepts ladder these failures map onto (ScrollTrigger measurement, lifecycle/cleanup, the property cost model)./browser rendering pipeline/ index.md, why transform/opacity are cheap and layout/paint properties are not, at the browser level./web performance/ index.md, profiling, frame budgets, and measuring before/after./accessibility/ index.md, and not trapping users in animated intermediate states


Part 16. Tools.

GSAP: Tools.
The staff engineer's instrument panel for seeing motion that is otherwise invisible, where the playhead is, what the scrollbar thinks, and what the browser is actually painting.

Animation debugging is uniquely hard because the bug is a moving target, literally. By the time you notice the jank, the frame that caused it is gone. The whole point of the instruments below is to freeze motion, make hidden state visible, and turn "it feels off" into a measurement you can act on. A junior reaches for console.log inside onUpdate and drowns in a flood of numbers scrolling past sixty times a second. A staff engineer reaches for a tool that renders the timeline as a thing you can scrub, or paints the browser's own work back onto the screen.

The toolbox at a glance.

Core tools, deeply.

ScrollTrigger markers.

What it is. Setting on a ScrollTrigger (or globally via ) draws four labeled lines on the page: the trigger's start and end, and the viewport's start and end scroller positions. It is the single most important debugging aid in the entire library, because ScrollTrigger's start/end string syntax  describes a pair of positions, one on the element, one on the viewport, and humans are terrible at holding both in their head at once.

How a staff engineer actually uses it. Not as a last resort but as the default working mode while building any scroll linked section. You turn markers on before you write the animation, watch where the lines land as you tune start and end, and only then attach the tween. The tutorial teaches markers as a thing you add when something breaks; the professional treats them as the ground truth you build against, then strips before shipping. When several triggers overlap, markers stack, so you name them (the marker config accepts custom values) to tell your pin trigger's start from your reveal trigger's start.

One power move. When a scrub feels like it starts too early, don't guess, scroll until the element's start marker crosses the viewport start marker and read whether the animation begins exactly there. If it does, your start string is right and the bug is in the tween's duration or the scrub value, not the trigger. That one observation cuts the problem space in half instantly.

Blind spot. Markers show you where positions are now, after the last refresh. They cannot tell you that those positions were measured against a layout that has since shifted, a late loading web font, an image without dimensions, or an accordion that expanded. The markers will look perfectly placed and the animation will still fire at the wrong pixel, because both were computed from stale geometry. Markers show intent, not staleness.

GSDevTools.

What it is. A GUI scrubber that overlays the page and binds to the global timeline (or a timeline you hand it). It gives you a draggable playhead, play/pause, a loop toggle, adjustable time scale, and in/out points, a video editor transport for your animation.

How a staff engineer actually uses it. To answer "does this sequence read correctly?" without reloading and watching it fly by in real time. You scrub slowly through a complex intro timeline to confirm the CTA never appears before the headline, drag back and forth across the exact moment two tweens overlap, and park the playhead on a single frame to inspect layout in the elements panel while the animation is frozen mid flight. This is the tool that turns "the last step sometimes doesn't run" from a shrug into a located fault, you scrub to the end and see whether the step is on the timeline at all or just mistimed. Verify current licensing/tier for GSDevTools against the GreenSock docs before you depend on it in a build.

One power move. Feed it a single suspect timeline rather than the global one, so the scrubber's full range maps to just that sequence. Now the playhead's resolution is spent entirely on the thing you're debugging instead of being compressed against every other animation on the page.

Blind spot. It shows you logical time, where the playhead is on the timeline, not rendered performance. A timeline can scrub perfectly in GSDevTools and still drop frames in production, because the tool lets you move through time at whatever pace you drag, decoupled from the browser's real per frame budget. For frame cost you need the Performance panel; GSDevTools answers "is the choreography right," never "is it fast."

Browser DevTools, Performance panel.

What it is. The browser's flame chart profiler. You record while the animation runs, then read a timeline of main thread activity: scripting, style recalculation, layout, paint, and composite, with long tasks and dropped frames flagged.

How a staff engineer actually uses it. With a hypothesis, never as a fishing expedition. Rung 7 of the concepts ladder is explicit that profiling is not optional at the performance rung, but the discipline is record a specific interaction, find the long frames, and read what kind of work fills them. Purple bars (layout) or green bars (paint) recurring every frame mean you are animating an expensive property and forcing the browser to recompute geometry or repaint pixels sixty times a second. A frame that is almost all "Composite" is the healthy state you are refactoring toward. The professional move is to record the same interaction before and after a change and compare frame times as a number, because "it feels smoother" is not evidence and does not survive a code review.

One power move. Enable CPU throttling (4x or 6x slowdown) before recording. Your dev machine hides jank that a mid range phone will surface brutally; throttling makes the expensive frames long enough to see and forces you to fix the animation for the hardware your users actually hold.

Blind spot. It tells you that layout or paint happened and how long it took, but it is coy about which property triggered it. You will see a tall purple layout bar without a label reading "you animated width." Closing that gap is what the Rendering tab below is for. The Performance panel measures the symptom; it does not name the property.

Browser DevTools, Rendering tab.

What it is. A panel of live overlays: Paint flashing tints regions green as the browser repaints them; Layer borders outline compositor layers; the Frame rendering stats / FPS meter shows a live frame rate readout and GPU memory.

How a staff engineer actually uses it. As the confirmation step between "the Performance panel says something is expensive" and "here is the property to fix." Turn on Paint flashing and run the animation: if the whole animated element (or worse, a large region around it) flashes green every frame, you are repainting and the property you're animating is not compositor friendly. If nothing flashes while the element moves, it's running on the compositor thread, exactly where transform and opacity belong. Layer borders let you verify that a or force3D hint actually promoted the element to its own layer rather than silently doing nothing or, worse, promoting half the page and blowing the GPU memory budget.

One power move. Use Paint flashing to prove a fix landed, not just to find the bug. Refactor top/left to transform, re run with flashing on, and watch the green disappear. That green to nothing transition is the most persuasive single artifact you can paste into a PR about animation performance.

Blind spot. It shows the browser's rendering work, not GSAP's scripting cost. An animation with zero repaints can still be slow because your onUpdate callback does heavy work or reads layout every frame (thrash). Paint flashing will be reassuringly dark while the main thread quietly melts. For that class of bug you are back in the Performance panel reading the scripting bars.

The console, GSAP's own warnings.

What it is. GSAP fails loud in some situations and completely silent in others, and knowing which is which is a professional grade instrument in itself. It warns when you reference a plugin you never registered, when a trial/unregistered plugin runs on a non allowed domain, and it can warn when a target selector matches nothing.

How a staff engineer actually uses it. As the first place to look when an animation "does nothing." The classic silent failure is a selector string that matches zero elements, GSAP happily creates a tween with no targets and no error, and the animation simply never appears. The second classic is a missing, where the properties you set are treated as unknown and ignored. Before you open any heavier tool, you read the console: an empty console with a dead animation points at targets or registration; a warning points you straight at the line.

One power move. When a tween mysteriously no ops, log the target resolution directly, returns exactly the elements GSAP would animate. An empty array is your answer in one line, before you ever open the Performance panel.

Blind spot. The console cannot see timing or layout bugs. A tween that runs perfectly but at the wrong scroll position, or against stale measurements, produces a spotless console. Silence here means "GSAP found valid targets and ran," not "the animation is correct."

Choosing under pressure.
"The scroll animation fires at the wrong spot." Markers first, always. Nine times out of ten the start/end string is describing a position you didn't intend, and markers show it in five seconds. Only reach for introspection or refresh logic once markers prove the positions themselves are placed where you meant.
"It's janky / dropping frames." Rendering tab (Paint flashing) first for the fast read on whether you're repainting, then Performance panel to quantify and to catch scripting side thrash. Resist refactoring properties before you've seen the paint, you may be optimizing a frame that was never the problem.
"The sequence plays wrong, steps missing or out of order." GSDevTools. Scrub the timeline slowly and watch the choreography; markers and profilers tell you nothing about logical ordering.
"It works on route A, breaks after navigating to B and back." Programmatic introspection: climbing on each navigation is a leak; shows orphaned tweens that were never reverted. This is a lifecycle bug, and only the live instance count reveals it.

Setup that pays rent.

The incident is not the time to add logging. Wire these in before you need them so the instruments are already at hand when a frame drops in production.
A global markers switch. Gate behind an environment or query string flag  so any teammate can flip every trigger's markers on in a live build without a redeploy. Debugging a client's staging site at 5pm is not the moment to rebuild with markers hardcoded.
A dev only GSDevTools mount. Conditionally create the scrubber in non production builds, bound to your main sequence. When "the intro looks wrong" arrives, the transport is already on the page.
Centralized plugin registration. Register every plugin once, in one module, and import that everywhere. The single most common "it works locally, breaks in prod" GSAP bug is a plugin registered in dev time code paths but tree shaken out of the production bundle, a centralized registration point makes that failure impossible instead of intermittent.
A cleanup contract from day one. Wrap component animations in gsap.context and revert on unmount from the very first component, not after you discover the leak. Retrofitting scoping across a codebase that assumed animations live forever is a far bigger job than doing it right once. The instrument here is discipline, and it's cheapest when it's free.
A performance baseline. Record one Performance panel trace of your key interaction while things are healthy and keep it. When someone reports "the site got janky," you have a before to compare against instead of arguing about whether it was ever fast.

For the underlying failure taxonomy and the triage order these tools plug into, see./debug.md. For the concepts each tool serves, see./concepts.md.


Part 17. Dictionary.

GSAP, Professional Web Animation: Dictionary.
Exhaustive alphabetical glossary of every term of art in GSAP (GreenSock Animation Platform).
Definitions are concise (1, 3 sentences) with brief examples where helpful.
Version specific limits and pricing are intentionally qualitative, verify against current GreenSock docs.

A.

autoAlpha
A GSAP specific shorthand property that controls both opacity and CSS visibility together. When autoAlpha reaches, GSAP also sets, removing the element from the accessibility tree and preventing pointer events; going back above restores. Example.

autoRotate
A MotionPathPlugin option that makes an element automatically rotate so its front face points in the direction of travel along the path. Accepts true (aligns to the tangent) or a numeric offset in degrees to fine tune the heading angle. Example.

autoSleep
A GSAP engine setting (set via gsap.ticker) that determines how many frames of inactivity trigger the ticker to pause itself, saving CPU. When new animations begin the ticker wakes automatically; the value is a frame count, not milliseconds.

B.

bezier (legacy)
The old BezierPlugin approach (pre GSAP 3) for animating along a curve defined by waypoints. Superseded in GSAP 3 by MotionPathPlugin, which accepts SVG path data directly. Mentioned here for legacy awareness.

boolean shorthand
When GSAP expects a true/false option, shorthand values like / or / are often accepted. Always prefer explicit booleans for clarity.

C.

callbackScope
A vars object key that sets the this context for all callback functions (onStart, onUpdate, onComplete, etc.) within a tween or timeline. Useful when callbacks are class methods that need access to instance properties.

cleanup, see gsap.context / revert

compositor
The GPU process in a browser responsible for compositing layers. Animations that run entirely on the compositor thread (opacity, transform) never block the main thread and produce silky performance. GSAP's force3D and hints help promote elements to their own compositor layer.

containerAnimation
A ScrollTrigger option that links a ScrollTrigger's progress to another GSAP animation (usually a horizontal scroll tween) rather than to the page scroll position. Enables nested scroll driven effects inside a container that is itself being animated. Example.

CSS variables (custom properties)
GSAP can animate CSS custom properties (e.g., ) directly, which then cascade to any element that uses them. Because custom property values are strings, GSAP needs the CSSPlugin (bundled in the core) to interpolate them properly.

D.

defaults inheritance
A mechanism on timelines that lets you set shared vars object options once via so every child tween inherits them. Avoids repeating duration, ease, or other common options on every individual tween. Example.

delay
A vars object property that postpones the start of a tween by the specified number of seconds after it is created (or after its position in a parent timeline). Unlike a timeline label, delay is local to the single tween.

Draggable
A GSAP Club plugin that makes DOM elements draggable with mouse and touch support. Supports axis locking, bounds clamping, callbacks (onDrag, onDragEnd), and optional inertia via the InertiaPlugin. Example.

duration
A vars object property specifying how many seconds a tween takes to complete one forward pass (excluding repeats). Accepts fractional values; creates an instant set. Example.

E.

ease
A vars object property that controls the rate of change over a tween's duration, the acceleration curve. GSAP ships with a rich library (Power0, 4, Back, Bounce, Elastic, Expo, Sine, Circ, Steps, CustomEase) and allows custom curve creation. Example.

ease (parametric)
Eases that accept configuration arguments in parentheses, like or. The numbers tune amplitude, period, or overshoot; defaults are used when parentheses are omitted.

endTrigger
A ScrollTrigger option that specifies a different DOM element (or selector) to use as the reference point for the end boundary calculation, when it differs from the trigger element.

F.

FLIP technique
An animation strategy (First, Last, Invert, Play) that captures an element's position/size before and after a layout change, then animates the difference so the browser does the heavy layout work once and GSAP handles only cheap transform tweens. Coined by Paul Lewis; implemented in GSAP as the Flip plugin.

Flip
A GSAP Club plugin implementing the FLIP technique. snapshots positions; generates the inverse tween so elements appear to glide from their old positions to their new ones. Handles reordering, reparenting, and class changes seamlessly.

force3D
A GSAP specific vars object (or global config) flag that controls when GSAP promotes an element to a 3D layer via or translate3d. Setting true keeps the layer permanently promoted; (default) promotes during animation and demotes on completion to save memory.

fromTo, see gsap.fromTo

G.

global defaults
Configuration applied to all GSAP tweens and timelines project wide via. Useful for setting a site wide ease or duration once; individual tweens can still override. Example.

GSAP Club plugins
Premium plugins available to GreenSock Club members (paid subscription tier). At the time of writing these include: ScrollTrigger (also free), Flip, MotionPathPlugin, Draggable, InertiaPlugin, SplitText, MorphSVGPlugin, DrawSVGPlugin, ScrambleTextPlugin, GSDevTools, CustomBounce, and CustomWiggle, among others. Always check the current GreenSock site for the exact list and licensing terms.

gsap.context
A GSAP utility that scopes all tweens, timelines, and ScrollTriggers created inside its callback to a single context object, making cleanup trivial via. Essential for React, Vue, and other component frameworks where animations must be torn down on unmount. Example.

gsap.delayedCall
Schedules a function to run after a set number of seconds, integrated into the GSAP ticker so it respects timeScale and can be paused or killed. More reliable inside GSAP animations than setTimeout.

gsap.exportRoot
Exports all root level (non timeline child) tweens and timelines into a new timeline, giving you a handle to pause, speed up, or reverse everything at once. Useful for pausing the entire page animation on modal open.

gsap.from
Creates a tween where the vars object defines the starting values and the element's current computed state is the end state. The element appears to animate into its natural position. Example.

gsap.fromTo
Creates a tween that explicitly defines both from and to states, ignoring the element's current computed values. Takes three arguments: targets, fromVars, toVars. Example.

gsap.getById
Retrieves a tween or timeline by its id string (set via the id vars object property). Useful for controlling animations from unrelated parts of the codebase without passing references around.

gsap.getProperty
Returns the current value of a CSS property or GSAP tracked transform component for a target element. Example: returns the current x transform value as a number.

gsap.isTweening
Returns true if the specified target currently has an active tween. Helpful for guard conditions before starting a competing animation.

gsap.killTweensOf
Immediately stops all tweens targeting the specified element(s) or object(s), optionally limited to specific properties. Example.

gsap.matchMedia
A GSAP utility that runs different animation setups based on CSS media queries, fully cleaning up each context when a breakpoint changes. The idiomatic replacement for manually checking window.matchMedia and reverting by hand. Example.

gsap.registerEase
Registers a custom easing function under a string name so it can be referenced by that name in any subsequent tween. Example.

gsap.registerEffect
Registers a reusable animation effect (a named function that returns a tween/timeline) so it can be called via. Reduces repetition for common compound animations.

gsap.registerPlugin
Required call that registers external or Club plugins with the GSAP core before use. Without it the plugin is inert. Example.

gsap.set
Creates an instant (zero duration) tween, effectively setting properties immediately without animation. Internally it is a gsap.to with. Example.

gsap.ticker
The global heartbeat of the GSAP engine, driven by requestAnimationFrame. You can add your own callbacks via to run code in sync with the animation loop. Also exposes and.

gsap.timeline, see timeline

gsap.to
The most common tween factory. Animates targets from their current state to the values defined in the vars object. Example.

gsap.utils
A namespace of helper utilities bundled with GSAP: clamp, mapRange, pipe, random, shuffle, snap, splitColor, toArray, unitize, wrap, wrapYoyo. These work independently of animation and are useful for building data for tweens.

I.

id
A vars object string property that gives a tween or timeline a unique name, retrievable later via. Also used by GSDevTools to label animations in its inspector.

immediateRender
A vars object boolean that controls whether a gsap.from or gsap.fromTo applies its starting values immediately on creation (true) or waits until the tween actually begins (false). Defaults to true for from/fromTo, false for to.

inertia
Provided by the InertiaPlugin (a Club plugin). After a Draggable drag ends, inertia continues the motion with momentum and gradually decelerates, optionally snapping to target values. Simulates physical flick behavior.

invalidateOnRefresh
A ScrollTrigger option  that calls when ScrollTrigger.refresh runs, forcing GSAP to re read starting values. Prevents stale "from" values after layout recalculation on resize.

K.

keyframes
A vars object property that accepts an array of state objects, each optionally with its own duration and ease, describing multiple sequential animation steps within a single gsap.to call. Eliminates the need to chain multiple tweens for simple sequential effects. Example.

kill, see gsap.killTweensOf

L.

label
A named marker placed on a timeline at a specific time position. Used as a reference point in the position parameter. Example.

lag smoothing
A ticker feature  that caps the perceived elapsed time after a long frame gap, preventing animations from jumping ahead after the browser was in a background tab.

layout thrash
A performance antipattern where JavaScript reads and then writes DOM layout properties in alternating calls, forcing the browser to recalculate layout repeatedly. GSAP avoids this internally; you should batch your own reads and writes and never read layout inside a GSAP onUpdate.

M.

markers
A ScrollTrigger debug option  that renders colored lines and labels in the viewport showing the start and end positions of both the trigger element and the scroller. Remove before production.

matchMedia, see gsap.matchMedia

motion tokens
Design system tokens (CSS custom properties or JS constants) that store animation values, duration, ease curve names, distance, centrally. Referenced in GSAP vars objects so the whole product's motion personality can be changed from one place.

MotionPathPlugin
A GSAP plugin (free with a Club license; check current docs) that animates a target along any SVG element or an array of points. Supports autoRotate, percentage based path offsets, and alignment to arbitrary path segments. Example.

N.

nested timeline
A timeline added as a child of another timeline using. The child's internal timeScale and playhead are controlled by the parent. Enables modular, composable animation architecture.

normalizeScroll
A ScrollTrigger utility that standardizes scroll behavior across browsers and devices, particularly useful for preventing the iOS bounce effect and enabling scroll jacking on mobile.

O.

onComplete
A vars object callback invoked once when a tween or timeline finishes its final iteration. Does not fire on each repeat; use onRepeat for that.

onRepeat
A vars object callback invoked at the start of each repeat cycle (after the first play through).

onReverseComplete
A vars object callback invoked when a tween or timeline finishes playing in reverse (reaches time 0).

onStart
A vars object callback invoked the first time a tween's playhead begins moving forward.

onUpdate
A vars object callback invoked on every render frame while the tween or timeline is active. Useful for syncing non GSAP state with animation progress.

opacity
A standard CSS property GSAP animates natively via the CSSPlugin. Prefer autoAlpha when you also need visibility toggling for accessibility. Unlike autoAlpha, bare still allows pointer events.

overwrite
A vars object property that controls how conflicting tweens on the same target are handled. (default in GSAP 3) kills only the overlapping properties of existing tweens; true kills all existing tweens on the target; false lets them coexist. Example.

P.

paused
A vars object boolean  that creates a tween or timeline without starting it. Control it later with, etc.

pin
A ScrollTrigger option that keeps the trigger element (or another specified element) fixed in the viewport while the user scrolls through the animation's scroll distance. GSAP inserts a spacer element to preserve document flow. Example.

pinSpacing
A ScrollTrigger option that controls whether GSAP adds compensating space below (or beside) a pinned element to push subsequent content down. Set to false to skip the spacer (useful for stacked full screen panels).

position parameter
The optional last argument to timeline methods like, that specifies where in the timeline the tween is inserted. Accepts: absolute seconds, label strings, label relative offsets, relative offsets from the end ( for "same start as last", for overlap), and more.

prefers reduced motion
A CSS media feature  that signals the user has requested minimal motion. Always query this in JS  or via gsap.matchMedia and substitute safe, non spatial alternatives (fade only, no large translations).

progress
A normalized 0, 1 value representing how far a tween or timeline has advanced through its duration (0 = start, 1 = complete). Readable and settable via; setting it lets you jump to any point. Example: jumps to the midpoint.

Q.

quickSetter
A GSAP utility that returns a high performance function for setting a single property on a single target, bypassing the full tween API. Ideal for pointer tracking or scroll synced effects called on every frame. Example.

quickTo
Similar to quickSetter but returns a function that tweens to a new value each call, smoothly catching up rather than jumping. Useful for smooth cursor following. Example.

R.

repeat
A vars object integer specifying how many additional times a tween plays after the first. means 3 total plays. loops infinitely.

repeatDelay
A vars object number (seconds) that inserts a pause between each repeat cycle. Does not apply before the first play. Example.

repeatRefresh
A vars object boolean that forces GSAP to re calculate starting values (and any function based values) at the start of each repeat cycle. Essential when using dynamic or randomized function values in combination with repeat.

requestAnimationFrame
The native browser API that calls a callback before the next repaint, synchronized with the display refresh rate. GSAP's ticker wraps requestAnimationFrame and provides lag smoothing, the ability to run multiple subscribers at once, and fallback mechanisms.

revert, see gsap.context; also callable on individual tweens/timelines via to restore targets to their pre animation state.

reverse
Calling on a tween or timeline plays it backward from the current playhead position. Reverses both direction and easing. A timeline playing in reverse plays its children in reverse order at their correct mirrored times.

S.

scrub
A ScrollTrigger option that ties the animation's playhead directly to the scroll position instead of triggering it as a one shot. links them 1:1; adds a lag (in seconds) so the animation lethargically catches up to scroll, creating a smooth drag feel.

ScrollTrigger
The flagship GSAP plugin for scroll driven animations. Links any GSAP tween or timeline to scroll position, page sections, or a custom scroller, with pinning, scrubbing, snapping, and batch capabilities. Requires.

ScrollTrigger.batch
A ScrollTrigger utility that groups multiple elements and fires coordinated onEnter/onLeave callbacks in batches, useful for staggered reveal animations on lists of cards. More efficient than creating individual ScrollTriggers per element when all elements share the same animation pattern.

ScrollTrigger.refresh
Forces ScrollTrigger to recalculate all start/end positions, typically called after layout changes (e.g., after images load, after font swap). Call sparingly; GSAP calls it automatically on window resize.

seek
Calling or on a tween or timeline jumps the playhead to that position without playing. Useful for programmatic scrubbing or debugging. Example.

snap
In a ScrollTrigger context, snap causes the scroll position to snap to defined progress values or incrementally spaced steps after the user stops scrolling. In a Draggable context, snap rounds the final position to a grid or set of values.

stagger
A vars object property that offsets the start time of a tween across multiple targets. Accepts a simple number (seconds between each target's start), or a configuration object for complex patterns. Example.

stagger from
A stagger config key  that controls which element in the target array animates first. Values include (default), or an index number. Example.

stagger grid
A stagger config that treats the targets as a 2D grid, calculating stagger delays based on each element's distance from a focal point in grid space rather than DOM order. Requires specifying or. Example.

start / end
ScrollTrigger options defining where in the scroll the animation begins and ends, expressed as strings describing the relationship between the trigger element and the scroller viewport. Format. Example: means "when the top of the trigger meets the center of the viewport." Accepts pixel offsets and percentages too.

SVG transform
GSAP normalizes SVG transforms to use the same CSS like system as HTML, accounting for browser inconsistencies in SVG. Always set SVG transform origins via GSAP's svgOrigin or transformOrigin rather than directly in SVG attributes.

T.

target
The element(s), object(s), or selector string that a tween animates. GSAP accepts a single element, an array, a NodeList, a selector string, or a generic JavaScript object with numeric properties.

timeScale
A multiplier on a tween's or timeline's playback speed. plays twice as fast; plays in slow motion; plays in reverse. Can be tweened itself for smooth speed ramps.

timeline
A container that sequences and overlaps multiple tweens (and nested timelines) on a single shared playhead. Created via. Provides a single control point for play, pause, reverse, seek, and timeScale across all children.

toggleActions
A ScrollTrigger option that defines what happens to the linked animation at four scroll events: onEnter, onLeave, onEnterBack, onLeaveBack. Each accepts, or. Example.

toggleClass
A ScrollTrigger option that adds a CSS class to a target element when the trigger is active and removes it when inactive. Useful for combining GSAP with CSS transitions or utility class styling.

transform
The CSS property GSAP decomposes into individual components: x, y, z, rotation, rotationX, rotationY, scaleX, scaleY, skewX, skewY. Animating these individual components is more composable than animating the raw transform string and avoids conflicts between multiple tweens on the same element.

transformOrigin
A vars object string (e.g., ) that sets the pivot point for rotations and scaling. GSAP applies it via inline style, overriding CSS. SVG elements use svgOrigin for coordinate space accuracy.

trigger element
The DOM element (or selector) that ScrollTrigger watches. When this element's position crosses the start boundary in the scroller, the associated animation fires. Can differ from the animated element.

tween
The atomic animation unit in GSAP, an object that interpolates one or more properties of one or more targets over a duration. Created by gsap.to, gsap.from, gsap.fromTo, or gsap.set. A tween has its own playhead, callbacks, and control methods.

U.

unit
GSAP infers CSS units from existing computed styles but you can specify them explicitly in string values. Mixing units in from/to is supported via GSAP's internal unit conversion.

V.

vars object
The configuration object passed as the last argument to gsap.to, gsap.from, etc. Contains the target property values to animate, plus special GSAP keys like duration, ease, delay, stagger, repeat, onComplete, and so on. GSAP distinguishes "special" keys from "property" keys internally.

vestibular motion
The inner ear, based motion perception system that some users rely on more acutely, making large translations, rotations, and parallax effects nauseating or disorienting. Respect to avoid triggering vestibular discomfort. Replace spatial animations with opacity fades or subtle scale changes.

W.

will change
A CSS property hint  that tells the browser to promote an element to its own compositor layer in advance. GSAP's force3D effectively does this during animation. Over applying to many elements can waste GPU memory, use it on elements that are about to animate, not globally.

Y.

yoyo
A vars object boolean that makes a repeating tween play forward then backward alternately, like a yo yo. Requires repeat to be set. yoyoEase allows a different ease on the backward pass. Example.

yoyoEase
A vars object property that specifies a different ease for the backward (yoyo) pass of a repeating animation. Accepts any GSAP ease string or true (reverses the forward ease). Example.

Z.

z / zIndex
GSAP can animate the CSS property and the 3D z transform component (depth on the Z axis). Animating z implies a 3D transform context and triggers GPU compositing; zIndex remains a layout property and should be changed sparingly to avoid stacking context repaints.

Always verify plugin availability, licensing tiers, and API signatures against the current GreenSock documentation.
