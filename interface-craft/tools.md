# Interface Craft: Tools

> The staff engineer's instrument panel for motion work — what you reach for to see a frame you'd normally never notice, prove where 16ms went, and tell a spring that feels wrong from a spring that's actually dropping frames.

Motion is the one craft in frontend where your own eyes are both your primary instrument and your least trustworthy one. An animation that stutters on a mid-range Android but glides on your M-series laptop will pass every "looks good to me" test you run at your desk and fail every user who paid for the product. So the toolbox here is really two toolboxes stacked: the ones that slow time down enough for your trained eye (from [L01](./lessons/L01-developing-taste.md)) to actually see what's happening, and the ones that replace your eye entirely with numbers when your eye can't be trusted. A staff engineer knows which of the two a given question needs, and never confuses "I felt a hitch" with "I measured a dropped frame."

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Screen recording + frame-by-frame scrubbing | "What is actually happening in the 200ms I keep glossing over?" | Studying a reference to steal, or diffing your rebuild against the real thing ([L07](./lessons/L07-rebuilding-the-greats.md)) |
| DevTools Performance panel (record + flame chart) | "Where did my 16ms frame budget go — layout, paint, script, or the GPU?" | Any time motion feels janky and you need proof, not a hunch |
| Rendering tab: paint flashing + layer borders | "Is this animation actually on the compositor, or am I repainting on every frame?" | Verifying transform/opacity-only ([L03](./lessons/L03-css-motion-toolkit.md)) before you trust it |
| Layers panel | "What got promoted to its own GPU layer, and is it costing memory I didn't intend?" | Auditing `will-change` sprawl and unexplained memory growth |
| Animations inspector | "What's the real duration and easing curve on this transition, and can I scrub it?" | Reverse-engineering someone's timing, or slowing your own to 10% to feel it |
| cubic-bezier / easing editors (cubic-bezier.com, easings.net) | "What four numbers give me this exact feel?" | Authoring a curve from [L02](./lessons/L02-easing-and-timing.md) and comparing named curves side by side |
| Spring playground (live stiffness/damping/mass sliders) | "What do these three physics numbers actually feel like together?" | Tuning a spring from [L04](./lessons/L04-spring-physics.md) — always by feel, never by guessing |
| CPU + network throttling | "Does this still hold 60fps on hardware a real user owns?" | Before you call any motion 'done' ([L09](./lessons/L09-motion-that-earns-its-place.md)) |
| `prefers-reduced-motion` emulation | "What does someone who gets motion-sick actually experience here?" | Every feature, not the last-minute a11y sweep |
| The FPS / frame-rendering meter | "Is the frame rate holding steady, or sagging under sustained interaction?" | Stress-testing drag and rapid-repeat input ([L08](./lessons/L08-good-vs-great.md)) |

## Core tools, deeply

### Screen recording and frame-by-frame scrubbing

**What it is.** A screen capture of an interaction, played back slowly enough that you can step through it one frame at a time. This is the foundational instrument of the whole craft — the thing rung one is really teaching you to use.

**How a staff engineer actually uses it.** Not to admire the interaction, but to interrogate it. You capture the real thing at the highest frame rate you can, then scrub. The questions you ask are specific and always comparative: Is the exit faster than the entrance? Does the motion begin a beat *before* the finger lifts, meaning it read intent rather than reacted to an event? Where exactly is the overshoot, and how many frames does the settle take? When you're rebuilding (L07), you don't eyeball your version against the reference — you record *both* and scrub them in the same tool, side by side, because the 20% gap that separates "close" from "matches" lives in a difference of two or three frames that you cannot hold in memory long enough to compare from recall.

**One power move.** Put your rebuild and the reference on the same timeline, aligned to the frame where each begins, and step through them together. The gap stops being a vibe and becomes a countable number of frames at a specific moment — which is a bug you can fix, not a feeling you can chase forever.

**Its blind spot.** A recording tells you nothing about *cost*. A janky animation and a buttery one can look identical in a recording that was itself captured at an inconsistent frame rate, and a recording can't tell you whether the smoothness you see will survive on a slower device. It shows you the *what*, never the *how much it cost to render*.

### The DevTools Performance panel

**What it is.** The recorder that captures a timeline of everything the browser did — scripting, style, layout, paint, compositing — during a slice of activity, and lays it out as a flame chart against the frame boundaries.

**How a staff engineer actually uses it.** The tutorial usage is "record, look at the big red bars." The real usage is frame-accounting. You have roughly 16ms per frame to hit 60fps, and this panel is where you find out which stage ate the budget. You record the interaction, find the frames that ran long, and read *which stage* dominated them. Long purple/layout blocks mean you're animating a geometric property and forcing reflow — the exact mistake L03 warns against. Long yellow/scripting blocks during a CSS animation mean JavaScript is contending for the main thread while your animation needs it. The skill is reading the flame chart as a *story of one frame*, not as an aggregate.

**One power move.** Record on a throttled CPU (4x or 6x slowdown), not native speed. Jank hides at native speed because your machine has budget to spare; throttling collapses that headroom and surfaces the dropped frames a real user's phone would drop — before they ship instead of after.

**Its blind spot.** It tells you a frame ran long and which stage caused it, but it won't tell you the fix is "use transform instead of top" — that's craft judgment you bring. And it measures your machine under your conditions; a clean profile on your laptop is evidence, not proof, until you've throttled or tested on real hardware.

### The Rendering tab — paint flashing and layer borders

**What it is.** Live overlays. Paint flashing highlights, in real time, any region the browser is repainting. Layer borders outlines every element the browser has promoted to its own compositor layer.

**How a staff engineer actually uses it.** This is your lie detector for the single most important claim in the whole domain: "this animation is on the compositor." You turn on paint flashing and trigger the animation. If the animating element flashes on every frame, you are repainting — your "transform-only" animation isn't actually transform-only, or something adjacent is invalidating. If it *doesn't* flash, the compositor is handling it and you've earned your smooth motion. Layer borders is the companion check: it shows you what actually got promoted, which is how you catch `will-change` that you sprinkled too widely and forgot to remove.

**One power move.** Toggle paint flashing on during a code review of someone else's motion PR and just *use* the feature. Green flashing everywhere on hover is a repaint problem the author never saw because their machine absorbed it. You'll catch in ten seconds what a code diff can't show.

**Its blind spot.** It shows you *that* something repaints or *that* a layer exists — not the memory cost of those layers, and not whether the paint is expensive or trivial. A tiny cheap repaint and a full-screen expensive one flash the same color.

### The spring playground

**What it is.** A live bench where the same element animates under a spring whose stiffness, damping, and mass you control with sliders, so you can feel each parameter's contribution in isolation. You build this yourself in L04; it becomes a permanent instrument.

**How a staff engineer actually uses it.** You never tune a spring by typing numbers into a component and reloading. You tune it on the bench, in isolation, with the interruption case built in — because a spring's whole reason to exist (L04, L08) is graceful interruption, and a playground that only fires the animation cleanly is testing the one case that never reveals anything. You drag the target mid-flight and watch whether the redirect carries velocity or snaps. Once it feels right, *then* you lift the numbers into the real component.

**One power move.** Bake your spring presets into named tokens the moment they feel right (L10) — "smooth," "bouncy," "stiff" — and tune future springs by starting from the nearest preset rather than from scratch. You stop rediscovering the same three good springs over and over.

**Its blind spot.** The bench animates one clean element in isolation. It cannot tell you how the spring will feel when it's fighting your own CSS transitions, contending for the main thread under load, or handing off from a real drag gesture whose velocity is noisier than a slider's. Feel it on the bench, but confirm it in the component.

### The Animations inspector

**What it is.** A DevTools panel that surfaces every running animation with its real timeline, lets you scrub it, and slow global animation speed down to a fraction.

**How a staff engineer actually uses it.** Two jobs. First, reverse-engineering: point it at a live site whose transition you admire and read the actual duration and easing off the timeline instead of guessing — the fastest possible start to an L07 rebuild. Second, debugging your own: slow global speed to 10% and watch your "instant" 200ms transition unfold, which is how you catch a flicker, a double-fire, or a stagger that's off by 20ms that plays too fast to see at full speed.

**One power move.** Slow to 10% and trigger the animation repeatedly, fast, while it's slowed. Double-fires and key-change flickers that are invisible at speed become glaring when each play takes two full seconds.

**Its blind spot.** It reads declarative CSS and Web Animations timelines cleanly; JavaScript-driven, per-frame spring motion (the L04/L05 substrate) doesn't always surface as a tidy scrubable timeline, because there's no fixed duration to scrub. For those, the playground and the Performance panel are your instruments.

## Choosing under pressure

**"It feels janky but I can't say why."** Performance panel first, throttled — always. Do not start reading code, and do not start "optimizing." Record the janky interaction on a slowed CPU, find the long frames, read which stage dominated. Jank is a measurement, and you localize it before you theorize about it. (More on this discipline in [debug.md](./debug.md).)

**"Is this animation actually cheap?"** Rendering tab, paint flashing on. Trigger it, watch for per-frame flashing. Ten seconds, definitive. This is faster and more honest than reading the CSS and reasoning about whether a property is compositor-friendly.

**"This spring feels off."** The playground, not the component. Isolate it, get the interruption case in front of you, tune by feel. Trying to tune a spring in situ — reload, trigger, judge, edit, reload — is slow and contaminated by everything else on the page.

**"I need to match this exact feel."** Record the reference and open the Animations inspector on it if it's a live site. Get the real numbers or the real frame count, then rebuild against a side-by-side capture. Never rebuild from memory of how it felt.

## Setup that pays rent

The staff move is that the incident is never the time to start instrumenting — the frame you're trying to catch has already gone by. Configure these *before* you need them:

- **Wire performance profiling into your actual workflow, not just an emergency.** Get comfortable recording a Performance timeline on a *routine* interaction while everything's fine, so you know what a healthy flame chart looks like for your app. You cannot recognize a pathological frame if you've never looked at a normal one.

- **Make throttled hardware your default, not your exception.** Keep CPU throttling on during development often enough that jank shows up while you're building it, not in a bug report three sprints later. The cheapest janky-frame fix is the one you make before the animation ever merges.

- **Build the benches once and keep them.** The easing playground (L02) and spring playground (L04) aren't one-time exercises — they're standing instruments. Keep them in a scratch route in your project so tuning a new curve or spring is thirty seconds, not a fresh setup.

- **Put `prefers-reduced-motion` in front of your face from day one.** Toggle the emulation on periodically as you build, so the reduced path is something you design *alongside* the full motion (L09) rather than retrofit under deadline. Retrofitted reduced-motion is almost always a lazy "turn everything off," which throws away the state-change cues that reduced-motion users still need.

- **Keep the reference library alive.** The 8-10 recordings from L01 are an instrument too: when you need to make something feel a specific way, having a curated shelf of "interactions that nail this feeling" turns an open-ended design problem into a concrete diff against a known-good reference. Add to it continuously; a stale reference shelf is a dull instrument.
