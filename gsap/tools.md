---
title: "GSAP — Professional Web Animation: Tools"
tags: [gsap, animation, web, study-guide, tools]
---

# GSAP: Tools

> The staff engineer's instrument panel for seeing motion that is otherwise invisible — where the playhead is, what the scrollbar thinks, and what the browser is actually painting.

Animation debugging is uniquely hard because the bug is a moving target — literally. By the time you notice the jank, the frame that caused it is gone. The whole point of the instruments below is to freeze motion, make hidden state visible, and turn "it feels off" into a measurement you can act on. A junior reaches for `console.log` inside `onUpdate` and drowns in a flood of numbers scrolling past sixty times a second. A staff engineer reaches for a tool that renders the timeline as a thing you can scrub, or paints the browser's own work back onto the screen.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| ScrollTrigger `markers` | Where does GSAP think this trigger's start/end are, relative to the viewport and the element? | Any ScrollTrigger that fires at the wrong scroll position, pins wrong, or scrubs early/late |
| GSDevTools | What is on the global timeline, and what does frame X actually look like when I scrub to it? | Sequencing bugs, "the last step never runs," verifying a timeline reads correctly end to end |
| Browser DevTools → Performance panel | Which frames are slow, and is the main thread or the compositor to blame? | Dropped frames, stutter, "smooth on my machine, janky on the client's" |
| Browser DevTools → Rendering tab (Paint flashing / Layer borders / FPS meter) | Is the browser repainting or relaying out on every frame instead of just compositing? | Confirming *why* an animation is expensive before you refactor properties |
| Ease Visualizer (gsap.com) | What does this ease curve actually look like, and which one matches the intent? | Choosing or tuning easing; explaining feel to a designer |
| Programmatic introspection (`ScrollTrigger.getAll()`, `gsap.globalTimeline.getChildren()`, `.progress()` / `.time()` / `.duration()`) | How many live instances exist right now, and what state is each one in? | Leaks, double-init, ghost animations after route changes |
| The console (GSAP's own warnings) | Did GSAP silently fail to find a target, load a plugin, or accept a property? | Animation "does nothing" with no error; missing-plugin symptoms |

## Core tools, deeply

### ScrollTrigger `markers`

**What it is.** Setting `markers: true` on a ScrollTrigger (or globally via `ScrollTrigger.defaults({ markers: true })`) draws four labeled lines on the page: the trigger's start and end, and the viewport's start and end scroller positions. It is the single most important debugging aid in the entire library, because ScrollTrigger's start/end string syntax (`"top center"`, `"bottom 80%"`) describes a *pair* of positions — one on the element, one on the viewport — and humans are terrible at holding both in their head at once.

**How a staff engineer actually uses it.** Not as a last resort but as the *default working mode* while building any scroll-linked section. You turn markers on before you write the animation, watch where the lines land as you tune `start` and `end`, and only then attach the tween. The tutorial teaches markers as a thing you add when something breaks; the professional treats them as the ground truth you build against, then strips before shipping. When several triggers overlap, markers stack — so you name them (the marker config accepts custom values) to tell your pin trigger's start from your reveal trigger's start.

**One power move.** When a scrub feels like it starts too early, don't guess — scroll until the element's start marker crosses the viewport start marker and read whether the animation begins *exactly* there. If it does, your start string is right and the bug is in the tween's duration or the scrub value, not the trigger. That one observation cuts the problem space in half instantly.

**Blind spot.** Markers show you where positions are *now*, after the last refresh. They cannot tell you that those positions were measured against a layout that has since shifted — a late-loading web font, an image without dimensions, or an accordion that expanded. The markers will look perfectly placed and the animation will still fire at the wrong pixel, because both were computed from stale geometry. Markers show intent, not staleness.

### GSDevTools

**What it is.** A GUI scrubber that overlays the page and binds to the global timeline (or a timeline you hand it). It gives you a draggable playhead, play/pause, a loop toggle, adjustable time scale, and in/out points — a video-editor transport for your animation.

**How a staff engineer actually uses it.** To answer "does this sequence read correctly?" without reloading and watching it fly by in real time. You scrub slowly through a complex intro timeline to confirm the CTA never appears before the headline, drag back and forth across the exact moment two tweens overlap, and park the playhead on a single frame to inspect layout in the elements panel while the animation is frozen mid-flight. This is the tool that turns "the last step sometimes doesn't run" from a shrug into a located fault — you scrub to the end and *see* whether the step is on the timeline at all or just mistimed. Verify current licensing/tier for GSDevTools against the GreenSock docs before you depend on it in a build.

**One power move.** Feed it a single suspect timeline rather than the global one (`GSDevTools.create({ animation: myTimeline })`), so the scrubber's full range maps to just that sequence. Now the playhead's resolution is spent entirely on the thing you're debugging instead of being compressed against every other animation on the page.

**Blind spot.** It shows you *logical* time — where the playhead is on the timeline — not *rendered* performance. A timeline can scrub perfectly in GSDevTools and still drop frames in production, because the tool lets you move through time at whatever pace you drag, decoupled from the browser's real per-frame budget. For frame cost you need the Performance panel; GSDevTools answers "is the choreography right," never "is it fast."

### Browser DevTools — Performance panel

**What it is.** The browser's flame-chart profiler. You record while the animation runs, then read a timeline of main-thread activity: scripting, style recalculation, layout, paint, and composite, with long tasks and dropped frames flagged.

**How a staff engineer actually uses it.** With a hypothesis, never as a fishing expedition. Rung 7 of the concepts ladder is explicit that profiling is not optional at the performance rung — but the discipline is *record a specific interaction, find the long frames, and read what kind of work fills them.* Purple bars (layout) or green bars (paint) recurring every frame mean you are animating an expensive property and forcing the browser to recompute geometry or repaint pixels sixty times a second. A frame that is almost all "Composite" is the healthy state you are refactoring toward. The professional move is to record the *same* interaction before and after a change and compare frame times as a number, because "it feels smoother" is not evidence and does not survive a code review.

**One power move.** Enable CPU throttling (4x or 6x slowdown) before recording. Your dev machine hides jank that a mid-range phone will surface brutally; throttling makes the expensive frames long enough to see and forces you to fix the animation for the hardware your users actually hold.

**Blind spot.** It tells you *that* layout or paint happened and how long it took, but it is coy about *which property* triggered it. You will see a tall purple layout bar without a label reading "you animated `width`." Closing that gap is what the Rendering tab below is for. The Performance panel measures the symptom; it does not name the property.

### Browser DevTools — Rendering tab

**What it is.** A panel of live overlays: **Paint flashing** tints regions green as the browser repaints them; **Layer borders** outline compositor layers; the **Frame rendering stats / FPS meter** shows a live frame-rate readout and GPU memory.

**How a staff engineer actually uses it.** As the confirmation step between "the Performance panel says something is expensive" and "here is the property to fix." Turn on Paint flashing and run the animation: if the whole animated element (or worse, a large region around it) flashes green every frame, you are repainting and the property you're animating is not compositor-friendly. If nothing flashes while the element moves, it's running on the compositor thread — exactly where `transform` and `opacity` belong. Layer borders let you verify that a `will-change` or `force3D` hint actually promoted the element to its own layer rather than silently doing nothing or, worse, promoting half the page and blowing the GPU memory budget.

**One power move.** Use Paint flashing to *prove a fix landed*, not just to find the bug. Refactor `top`/`left` to `transform`, re-run with flashing on, and watch the green disappear. That green-to-nothing transition is the most persuasive single artifact you can paste into a PR about animation performance.

**Blind spot.** It shows the browser's *rendering* work, not GSAP's *scripting* cost. An animation with zero repaints can still be slow because your `onUpdate` callback does heavy work or reads layout every frame (thrash). Paint flashing will be reassuringly dark while the main thread quietly melts. For that class of bug you are back in the Performance panel reading the scripting bars.

### The console — GSAP's own warnings

**What it is.** GSAP fails loud in some situations and *completely silent* in others, and knowing which is which is a professional-grade instrument in itself. It warns when you reference a plugin you never registered, when a trial/unregistered plugin runs on a non-allowed domain, and it can warn when a target selector matches nothing.

**How a staff engineer actually uses it.** As the *first* place to look when an animation "does nothing." The classic silent failure is a selector string that matches zero elements — GSAP happily creates a tween with no targets and no error, and the animation simply never appears. The second classic is a missing `gsap.registerPlugin(ScrollTrigger)`, where the properties you set are treated as unknown and ignored. Before you open any heavier tool, you read the console: an empty console with a dead animation points at targets or registration; a warning points you straight at the line.

**One power move.** When a tween mysteriously no-ops, log the target resolution directly — `gsap.utils.toArray(yourSelector)` returns exactly the elements GSAP would animate. An empty array is your answer in one line, before you ever open the Performance panel.

**Blind spot.** The console cannot see *timing* or *layout* bugs. A tween that runs perfectly but at the wrong scroll position, or against stale measurements, produces a spotless console. Silence here means "GSAP found valid targets and ran," not "the animation is correct."

## Choosing under pressure

- **"The scroll animation fires at the wrong spot."** Markers first — always. Nine times out of ten the start/end string is describing a position you didn't intend, and markers show it in five seconds. Only reach for introspection or refresh logic once markers prove the positions themselves are placed where you meant.
- **"It's janky / dropping frames."** Rendering tab (Paint flashing) first for the fast read on whether you're repainting, then Performance panel to quantify and to catch scripting-side thrash. Resist refactoring properties before you've *seen* the paint — you may be optimizing a frame that was never the problem.
- **"The sequence plays wrong — steps missing or out of order."** GSDevTools. Scrub the timeline slowly and watch the choreography; markers and profilers tell you nothing about logical ordering.
- **"It works on route A, breaks after navigating to B and back."** Programmatic introspection: `ScrollTrigger.getAll().length` climbing on each navigation is a leak; `gsap.globalTimeline.getChildren()` shows orphaned tweens that were never reverted. This is a lifecycle bug, and only the live instance count reveals it.

## Setup that pays rent

The incident is not the time to add logging. Wire these in *before* you need them so the instruments are already at hand when a frame drops in production.

- **A global markers switch.** Gate `ScrollTrigger.defaults({ markers: <flag> })` behind an environment or query-string flag (`?debug`) so any teammate can flip every trigger's markers on in a live build without a redeploy. Debugging a client's staging site at 5pm is not the moment to rebuild with markers hardcoded.
- **A dev-only GSDevTools mount.** Conditionally create the scrubber in non-production builds, bound to your main sequence. When "the intro looks wrong" arrives, the transport is already on the page.
- **Centralized plugin registration.** Register every plugin once, in one module, and import that everywhere. The single most common "it works locally, breaks in prod" GSAP bug is a plugin registered in dev-time code paths but tree-shaken out of the production bundle — a centralized registration point makes that failure impossible instead of intermittent.
- **A cleanup contract from day one.** Wrap component animations in `gsap.context` and revert on unmount from the very first component, not after you discover the leak. Retrofitting scoping across a codebase that assumed animations live forever is a far bigger job than doing it right once. The instrument here is discipline, and it's cheapest when it's free.
- **A performance baseline.** Record one Performance-panel trace of your key interaction while things are healthy and keep it. When someone reports "the site got janky," you have a before to compare against instead of arguing about whether it was ever fast.

For the underlying failure taxonomy and the triage order these tools plug into, see [./debug.md](./debug.md). For the concepts each tool serves, see [./concepts.md](./concepts.md).
