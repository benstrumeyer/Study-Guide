Interface Craft. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/concepts.md)
4. [Developing Taste](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L01-developing-taste.md)
5. [Easing And Timing](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L02-easing-and-timing.md)
6. [Css Motion Toolkit](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L03-css-motion-toolkit.md)
7. [Spring Physics](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L04-spring-physics.md)
8. [Motion Production Tool](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L05-motion-production-tool.md)
9. [Microinteractions Choreography](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L06-microinteractions-choreography.md)
10. [Rebuilding The Greats](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L07-rebuilding-the-greats.md)
11. [Good Vs Great](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L08-good-vs-great.md)
12. [Motion That Earns Its Place](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L09-motion-that-earns-its-place.md)
13. [Motion System And Craft Practice](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/lessons/L10-motion-system-and-craft-practice.md)
14. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/debug.md)
15. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/tools.md)
16. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/interface-craft/dictionary.md)


Part 1. Index.

Interface Craft, Motion, Micro interactions & the Details That Make Software Feel Right.
The design engineer's hands on craft of motion, the actual easing curves, spring params, CSS, and Motion/React code you wield to make an interface feel right, climbing from developing taste to shipping a coherent motion system.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: developing taste, learning to see what feels right
L02: easing & timing, the grammar of motion
L03: css as your first motion tool
L04: spring physics & natural motion
L05: motion (framer motion), the production tool
L06: micro interactions & choreography
L07: rebuilding the greats
L08: good vs great, the polish layer
L09: motion that earns its place
L10: a motion system & a craft practice


Part 2. Rubric.

Interface Craft, Motion, Micro interactions & the Details That Make Software Feel Right: 1, 10 Self Assessment Rubric.

Score yourself on what you can actually build to a high finish under real conditions, not what you've watched, admired, or half copied from a tutorial. Interface craft is a maker's discipline: the honest question at every rung is whether you can produce the code, tune the parameters, and ship the polish yourself, from a blank file, without a reference open in another tab.


Part 3. Concepts.

Interface Craft, Motion, Micro interactions & the Details That Make Software Feel Right: The Route Up.

Each rung on this ladder is load bearing for the ones above it. You cannot tune a spring you can't feel the difference for, and you can't feel that difference until you've trained your eye to see motion instead of just watching it. You can't build production Motion components without first being fluent in the CSS primitives the browser actually renders cheaply. You can't rebuild the Family Drawer without owning easing, springs, layout animation, and gestures as separate tools you already trust. And you can't ship a coherent motion system until you've built and hardened enough real components that a pattern of good decisions is visible to extract. This is a craft ladder, not a topic list, skipping a rung doesn't just leave a gap, it means the rungs above it are standing on nothing.
Beginner Developing Taste, Learning to See What Feels Right.

Cluster: the craft mindset; seeing motion instead of just watching it; naming why one interaction feels better than another; building a personal reference library of interactions worth stealing.

Most people experience an interface the way a passenger experiences a car ride, they register that something moved and they move on with their day. The design engineer experiences it the way a mechanic experiences the same car ride: hearing the engine hesitate on the upshift, feeling the half second the suspension takes to settle after a bump. That second kind of attention is not a talent you're born with; it's a habit you install by deliberately slowing things down. Screen record an interaction you admire, play it back at a quarter speed, scrub it frame by frame, and ask what specifically is happening in the 200 milliseconds you'd normally never notice. Is the exit faster than the entrance? Does the motion start a beat before your finger even lifts, so it feels like it's reading your intention rather than reacting to your action? Naming these specifics is the whole exercise, "it's smooth" is not an observation, it's the absence of one.

This rung matters because taste, as animations.dev and interfacecraft.dev both insist, is not innate, it is a trained sensitivity built by looking hard at excellent work and bad work side by side until the gap between them becomes obvious and articulable. Once you've trained this eye you cannot un train it: you'll start noticing dead, linear, over long motion in shipped products from companies with huge design teams, and it will genuinely bother you, the way a musician can't unhear a flat note in a song everyone else thinks sounds fine. This guide is the hands on, implementation grounded companion to the interaction design guide's theory ladder, but even here, before a single line of CSS, the very first move isn't a concept, it's a perceptual habit. Everything from cubic bezier curves to spring physics to full motion systems is downstream of being able to actually see what's happening in front of you.

Handle: Start a personal reference collection: capture 8 10 short screen recordings of interactions you admire (drawers, toggles, list reorders, page transitions), and for each write two sentences naming the specific detail that earns the feeling.
Beginner Easing & Timing, The Grammar of Motion.

Cluster: ease in / ease out / ease in out; custom cubic bezier curves; duration choices; why linear reads as robotic; the numeric ranges that feel natural.

Every animation, no matter how sophisticated it eventually becomes, is two decisions in a trench coat: how long does it take, and how does it spend that time. Duration is the easy half, a number in milliseconds, usually shorter than beginners guess. Easing is where the actual feeling lives, because easing is the velocity curve: whether the motion starts slow and accelerates into its finish (ease in), bursts out of the gate and glides to a stop (ease out), or does a bit of both (ease in out). Linear, constant velocity from start to finish, is the default nobody should reach for in an interface, and the reason is almost embarrassingly simple: nothing in the physical world moves at a constant speed. A dropped ball accelerates. A closing drawer decelerates as it meets the frame. A hand reaching for a doorknob doesn't travel at one speed the whole way. Linear motion reads as robotic precisely because it violates every physical intuition you've built since childhood, which is why it's reserved almost exclusively for things that loop forever, like a spinner, where there's no start or end to shape.

A cubic bezier curve is just four numbers that define the shape of that acceleration, and learning to read them is a lot like learning to read a chord on a page of sheet music, at first it's abstract symbols, and then suddenly you can hear it before you play it. cubic bezier(0.2, 0, 0, 1) is a confident, snappy ease out; a symmetric curve feels calm and considered; a curve that dips past 1 before settling back overshoots and reads as playful or bouncy. The classic taste move here, straight from Emil Kowalski's animation theory at animations.dev, is directional: things entering the screen should feel quick and welcoming, so they lean on ease out, while things leaving should get out of the user's way without lingering, so exits lean on ease in or are simply faster than their matching entrance. Every rung above this one, springs, Motion components, full choreographed sequences, is written in this grammar. If you can't yet choose a duration and an easing on purpose and defend the choice, nothing built on top of that choice will feel intentional either.

Handle: Build an easing playground: a page with the same element animated under several named easings and a live cubic bezier editor, so you can trigger identical motions side by side and feel the difference.
Novice CSS as Your First Motion Tool.

Cluster: transform & opacity; transition vs @keyframes; animating the compositor friendly properties (not layout); hardware acceleration and will change; copy usable CSS recipes.

You do not need a JavaScript animation library to make an interface feel alive, you need to understand which CSS properties are cheap for the browser to animate and which ones are expensive, because that distinction is the difference between buttery motion and visible stutter. The browser renders a frame in stages: layout (figuring out where every element sits and how big it is), paint (rasterizing what each element looks like), and composite (stacking those painted layers together, often on the GPU). Animate a property like width, top, or margin and you force the browser to recompute layout on every single frame, 60 times a second if you're lucky, which is expensive and often means dropped frames. Animate transform (translate, scale, rotate) or opacity instead, and the browser can hand the whole thing to the compositor, skipping layout and paint entirely. This is not a minor optimization detail; it is the single most important fact in this entire rung, and it's why almost every smooth, professional interface you've ever used is built almost exclusively from those two properties.

Once you've internalized transform and opacity first, the rest of CSS motion is two tools for two different jobs. transition animates a property when it changes because of a state change, hover to active, closed to open, which makes it the natural fit for anything triggered by user interaction. @keyframes defines a self running timeline of states, which makes it the natural fit for anything that plays on its own, like a pulsing badge or a loading spinner. will change is a promise you make to the browser, "this element is about to animate, please prepare a compositor layer for it in advance", and it can meaningfully smooth out an animation's first frame, but it is not a sprinkle it everywhere fix; each layer it creates costs memory, so you apply it narrowly, right before the animation starts, and remove it once the animation is done. This is the layer animations.dev calls its CSS Animations module, and it's the point where the taste from rungs one and two stops being abstract and becomes real, pasteable code you can hand to any project.

Handle: Build a set of CSS only micro animations, an animated button (hover/press/loading), a card that lifts on hover, a spinner, and an entrance animation, each transform/opacity only and copy ready.
Novice Spring Physics & Natural Motion.

Cluster: springs vs duration based tweens; stiffness / damping / mass; simulating physics; overshoot and settle; when a spring feels right and when a curve is better.

A duration based tween is a scripted journey: "travel from A to B in exactly 300 milliseconds, along this curve." It's precise and repeatable, but it has a weakness that only shows up under real use, if something interrupts it mid flight, a tween has no graceful way to redirect, so it either snaps to a new destination or restarts from scratch, and both read as broken. A spring solves this by describing motion completely differently: instead of a scripted timeline, it says "you are attached to your target by a physical spring, go," and it has no fixed duration at all. It settles whenever the underlying physics say it's settled. That physics is described by three parameters worth knowing cold: stiffness controls how hard the spring pulls toward its target (higher stiffness means a snappier, faster pull); damping controls how much friction resists that pull (low damping lets the motion overshoot and bounce before settling, high damping glides straight in with no bounce at all); and mass controls how heavy the object feels (more mass makes everything feel more sluggish and deliberate, less mass feels light and quick).

The payoff of building motion as a continuous physical simulation rather than a fixed timeline is that a spring can absorb an interruption seamlessly, change its target mid flight and it simply redirects from wherever it currently is, carrying its current velocity with it, with no jarring restart. This is the exact mechanism behind interfaces that feel physically connected to your finger while you drag them, and it's devouringdetails.com's "simulating physics" principle made concrete rather than theoretical. The taste lesson that separates a novice from someone with real judgment here is that springs are not universally superior to tweens, a spring is the right choice when motion should feel physical, weighty, and interruptible, like something following a drag gesture, while a precisely tuned cubic bezier tween is the right choice when you need the exact same repeatable motion every time, like a modal that always opens in exactly 200ms regardless of context. The only way this distinction stops being abstract is to build the same transition twice, once each way, and feel it for yourself.

Handle: Build the same motion twice, a panel sliding in via a duration+cubic bezier tween, and via a spring, with live stiffness/damping/mass sliders on the spring version, and feel the difference including mid flight interruption.
Intermediate Motion (Framer Motion), The Production Tool.

Cluster: the Motion library (npm 'motion', import 'motion/react'); variants; AnimatePresence for exit animation; layout & shared layout animations; gestures and drag; real problems past the happy path.

CSS gets you remarkably far, but production React apps run into walls that CSS alone can't climb. You cannot animate a component as it unmounts, the DOM node is simply gone the instant React removes it. You cannot cheaply and automatically transition an element between two different positions or sizes in the DOM without manually computing coordinates yourself. And coordinating many elements into one choreographed gesture by hand, with raw CSS delays, becomes unwieldy fast. Motion, the library formerly known as Framer Motion, now published as the npm package 'motion' and imported from 'motion/react', exists specifically to solve these. Its core primitives are worth naming individually: a motion element animates declaratively by describing where it should be; variants let a parent component choreograph all of its children together under a single named state, so an entire menu can open as one coordinated gesture instead of a dozen independent ones; AnimatePresence keeps an element mounted in the tree just long enough to finish animating its exit, which is how it solves React's unmount problem; and the layout prop performs the FLIP technique automatically, smoothly animating an element whenever its position or size changes for any reason at all, including morphing an element visually from one location in the UI to an entirely different one via shared layout animation.

This is exactly the territory animations.dev's Motion module frames as "beyond the happy path," and that framing matters because the real skill here isn't reproducing the first docs demo, it's surviving the second day, when exit animations flicker because a key changed unexpectedly, a layout animation fights with your own CSS transitions, or a gesture needs to hand its release velocity off to a spring so the motion doesn't feel like it hit a wall. Because Motion's exact API surface is version sensitive and does shift over time, treat any specific signature here as conceptually correct rather than gospel, and verify against the current Motion documentation before you ship it. What this rung gives you that CSS alone never could is the ability to build stateful, interruptible, gesture driven motion inside a real component tree, which is the substrate every rung above this one, from choreographed micro interactions to full interaction rebuilds, is actually built on.

Handle: Build an animated list with add/remove/reorder (AnimatePresence + layout animations) plus a drawer that springs open and can be dragged to dismiss, a real component, not the docs demo.
Intermediate Micro interactions & Choreography.

Cluster: the anatomy of a great micro interaction; orchestration and staggered timing; motion choreography; inferring intent; contained gestures.

A micro interaction is a single contained moment, flipping a toggle, liking a post, opening a menu, and the gap between a forgettable one and a memorable one lives almost entirely in how its individual parts are choreographed against each other in time. Choreography, at its simplest, is orchestration: when several elements need to animate together, moving all of them at the exact same instant reads as a mechanical pop, the visual equivalent of a chord played with every note struck simultaneously and too hard. Offset each element's start by a few tens of milliseconds instead, a stagger, and the same group reads as a considered sequence, like a hand of cards fanning out one after another rather than slapping onto the table at once. This staggered, orchestrated territory is exactly where devouringdetails.com lives, and it's worth sitting with why a 30 50ms stagger specifically reads as intentional: fast enough that it still feels like one gesture, slow enough that your eye can actually track the sequence.

Choreography isn't only about timing between elements, though, it's also about how a single interaction reads the user's intent rather than just reacting to a raw event. Inferring intent means a drag's velocity and direction get used as signal: a fast downward swipe on a drawer predicts dismissal before the user's finger even lifts, and the motion can lean that way in anticipation rather than waiting for the gesture to fully complete. Contained gestures means that whatever the interaction lets the user do, its effect stays legible and reversible the whole time, the user can always feel exactly where they are and back out cleanly, which is what makes direct manipulation feel trustworthy instead of risky. The discipline this rung actually demands is finish: taking one small, humble interaction and giving it disproportionate care, the anticipation before it starts, the stagger across its parts, the overshoot, the settle at the very end, until it feels crafted rather than merely assembled from parts that technically work. This is the maker's counterpart to the interaction design guide's microinteraction anatomy rung: there you learn the four part conceptual model, here you actually build one to a finish that would survive scrutiny.

Handle: Take one micro interaction (a notification toast stack, an add to cart burst, or a multi item menu) and finish it to a high polish, orchestrated stagger, intent aware timing, a considered settle.
Advanced Rebuilding the Greats.

Cluster: deconstructing premium interactions; reverse engineering the feel; the Family Drawer, the iOS Dynamic Island, morphing surfaces / shared layout transitions; iterate toward the target.

There's a reason nearly every serious motion course, animations.dev included, culminates in rebuilds rather than more theory: reconstructing a genuinely great interaction from scratch forces an understanding at a resolution that passive watching simply never provides. Set out to rebuild the Family Drawer, the interaction where a sheet's surface smoothly resizes itself as its content changes height, and you quickly discover it isn't one trick but several stacked together: a shared layout animation handling the resize, carefully tuned spring physics governing how that resize feels, and a content cross fade timed to hide the jump underneath. You can't fake any single piece of that stack; each one has to actually work. Rebuild the iOS Dynamic Island and you learn how one surface morphs fluidly into an entirely different shape while its contents simultaneously redistribute themselves inside it. Build a real sheet or drawer with genuine drag physics and you learn velocity handoff firsthand, the exact moment the user's finger lifts and a spring inherits whatever momentum was already there.

The method is always identical regardless of which interaction you pick: capture a reference recording of the real thing, deconstruct it into the individual mechanisms you already own from rungs two through six, easing, spring parameters, layout animation, gesture handling, build a rough first version, and then iterate, comparing your version against the reference side by side and chasing down the specific gap between them. That gap chasing is the entire point of the exercise, not a chore on the way to it: the first eighty percent of any rebuild comes together fast, and the remaining twenty percent, the exact overshoot amount, the precise stagger, the specific damping value, is where the actual craft lives, and where most people stop short. This is the walkthrough spine of animations.dev itself (the Family Drawer, the Dynamic Island, and further real examples), and it's worth being disciplined about working only from real, well known interactions like these rather than inventing fictional product names to rebuild, the whole value of this exercise comes from the reference actually existing and being scrutable.

Handle: Pick one real premium interaction (the Family Drawer, the Dynamic Island, or a morphing surface) and rebuild it from scratch with Motion, iterating side by side against a reference capture until the feel matches.
Advanced Good vs Great, The Polish Layer.

Cluster: the polish layer; interruptibility; gesture following and velocity handoff; responsiveness under rapid/real input; ergonomic interactions.

Here is an uncomfortable fact about the difference between a good animation and a great one: it is almost never visible on the happy path. Trigger either one once, cleanly, and let it play out uninterrupted, and they look identical. The difference shows up only under real, messy, human input, the user changes their mind halfway through, spams a toggle five times in a second, flicks a drawer open and closed repeatedly, drags something and releases it at speed. A merely good animation quietly assumes it will always be allowed to finish undisturbed; a great one assumes from the start that it will be interrupted constantly and is built to redirect gracefully every time that happens. This is precisely why springs from rung four matter so much at this level of craft, a spring naturally carries its current velocity through an interruption and just redirects, where a duration based tween has no mechanism for that and simply restarts or jumps.

Velocity handoff is the single signature move of this rung, worth understanding in detail: while a user is actively dragging a surface, it should follow their finger exactly, one to one, with no spring or easing in the way at all, pure direct manipulation. The instant they release, a spring takes over and inherits the exact velocity their finger had at that moment, so there's no seam, no discontinuity, between "you are moving this" and "it is now settling on its own." The motion never breaks character or reveals the underlying mechanism. Ergonomic interactions extends this same care to the physical reality of the input itself, designing around where fingers and cursors actually rest and travel, not an idealized center of screen tap. This is animations.dev's own "Good vs Great" module and devouringdetails.com's "responsive interfaces" principle pointing at the same target: the craft lives specifically in interruption handling, velocity continuity, and behavior under chaotic stress, because that's the exact test that ninety nine percent of interfaces silently fail simply because nobody ever tried to break them on purpose.

Handle: Take a "good" component (your L5 drawer or L6 micro interaction) and make it "great", add full interruptibility, 1:1 gesture following with velocity handoff on release, and hardening against rapid repeated input.
Expert Motion That Earns Its Place.

Cluster: 60fps and avoiding jank; the compositor and what runs cheaply; prefers reduced motion and accessibility; purpose over decoration; transferring feeling, not just movement.

By this point in the ladder you can make almost anything move beautifully, and that capability is exactly what makes restraint the harder and more consequential discipline from here on. Motion earns its place in an interface in three distinct ways, and this rung is about auditing for all three at once. The first is performance: an animation that stutters is worse, unambiguously, than no animation at all, so you keep everything on the compositor by sticking to transform and opacity from rung three, profile with the browser's own performance tools to catch dropped frames before a user ever does, and hold a genuine 60fps budget on hardware people actually own rather than the machine on your desk, every single frame gets roughly sixteen milliseconds, and learning exactly where that budget disappears to is a real, teachable skill. The second is accessibility: prefers reduced motion is a real, system level signal from users who experience genuine motion sickness or distraction from movement on screen, and honoring it is not optional polish, but the actual craft here is nuance, because "reduced" almost never means "none." The skilled move is keeping the feedback and the state change cues intact while stripping out the large sweeping movement, so the interface stays alive and communicative without making anyone physically ill.

The third and deepest way motion earns its place is purpose, and it's the lesson interfacecraft.dev and animations.dev's own theory modules both return to again and again: the best motion transfers feeling and meaning, not just pixels, it shows where something came from, confirms that an action had a real effect, or makes a relationship between two elements visible. Motion that transfers none of that is decoration, and decoration costs real performance and real attention while giving nothing back. The expert move, then, is not adding more animation, it's auditing a real, existing interface and having the judgment and the nerve to cut the motion that doesn't earn its place, keeping only what actually communicates. This rung leans directly on the web performance, browser rendering pipeline, and accessibility guides for the mechanics underneath it; this rung is where you apply those mechanics as a craft judgment rather than a checklist.

Handle: Audit and fix a real UI (yours or an open source app): profile for jank, move animations to compositor friendly properties, add a correct prefers reduced motion path, and cut motion that's pure decoration.
Master A Motion System & a Craft Practice.

Cluster: a coherent motion language; motion tokens (durations, easings, spring presets); a reusable interaction/component library; the lifelong taste development practice, drawing inspiration, devouring details, teaching.

A pile of beautiful individual animations, no matter how well each one is built, is not a motion system, a motion system is what makes a hundred separate animations feel like they all came out of the same mind. The move to mastery is consolidation. The named easing curves you built a feel for in your rung two playground, the spring presets you tuned on your rung four bench, and the durations you've been choosing deliberately ever since rung two all get promoted into motion tokens, a small, opinionated, named vocabulary (a fast token, a standard token, a slow token; a bouncy spring, a smooth spring, a stiff spring) that every component in a product draws from, so consistency stops depending on any one person's memory of what "felt right last time." Around that token vocabulary you assemble the actual components you built and hardened across rungs three through eight into a real, reusable library, with every single one of them meeting both the good vs great bar from rung eight and the earns its place bar from rung nine, nothing gets grandfathered in just because it shipped once. And critically, you write the motion language down as prose, not just code, the principles for when to reach for which token, what the product's motion is supposed to feel like as a whole, so the system can outlive your own memory of building it and scale to people who never sat at your bench.

But the deepest deliverable of this final rung isn't code or documentation at all, it's the practice itself. The masters that interfacecraft.dev and devouringdetails.com both model never actually stop doing rung one: they keep drawing inspiration, keep devouring the fine details of interactions they didn't build, keep occasionally rebuilding a great interaction just to stay sharp. And they teach, because explaining a piece of craft to someone else is the only reliable way to discover which parts of it were still tacit and half understood in your own hands. This rung closes the loop that opened all the way back at rung one: taste built the system you just shipped, and that system is now itself a tool for continuing to build more taste, in yourself and in whoever you hand it to next. Cross link the design systems guide for the broader systemization discipline, and the interaction design guide as the theory companion to everything built across this entire ladder.

Handle: Ship a small motion system, a documented set of motion tokens (durations, easings, spring presets) plus a reusable component library assembled from your L3 L8 work, and write a short piece teaching one interaction you built.


Part 4. Developing Taste.

Developing Taste, Learning to See What Feels Right.
Before you can build motion that feels right, you have to be able to SEE it, this rung trains the eye and starts your personal reference collection of interactions worth stealing.

Tier: Beginner Lesson handle: developing taste

Intuition.

Think about the last time you noticed a car door close. You probably haven't, not really, not the sound, not the weight of it, not the little resistance right before it latches. But if you've ever ridden in a well made car after a lifetime of cheap ones, you felt the difference the first time even if you couldn't say why. That's the gap this lesson lives in: the difference between noticing that something happened, and perceiving exactly how it happened.

Most people interact with software the way most people ride in cars, as passengers. A panel appears, a toggle flips, a list reorders, and the eye registers "thing moved" and moves on to the content. Design engineers, the people who get paid to make software feel expensive, considered, alive, do not watch this way. They watch the way a sommelier tastes wine, or a drummer listens to a mix: with attention deliberately narrowed onto the one dimension everyone else is filtering out. A sommelier isn't magic; they've just spent years training a specific kind of attention onto tannin and finish. You are about to start doing the same thing with motion.

Here's the useful reframe: taste is not a personality trait, it's a trained perceptual skill, and like any perceptual skill it responds directly to deliberate practice. You were not born able to hear the difference between a I IV V chord progression and a ii V I; you learned it by listening closely, over and over, to music you loved, until your ear organized sound differently than it used to. Motion is the same. The instant you start asking "why does this specific moment feel good" instead of "did something move," your eye starts organizing interfaces differently, permanently, and you cannot un see it again. That's the whole goal of this rung. Every later lesson in this guide, easing curves, spring physics, the Motion library, choreography, rebuilding the greats, is a vocabulary for describing and reproducing things your eye has already learned to catch. Skip this rung and you'll spend the rest of the ladder copying numbers out of examples without knowing why they're right. Do this rung properly and every later lesson will feel like finally having words for something you already sensed.

One more piece of intuition, borrowed from Emil Kowalski's framing at animations.dev: taste is not innate; it comes from exposure to good work, done deliberately. You don't develop a trained eye by using software. You develop it by studying software, the way a painting student studies the old masters at a museum, standing close enough to see the individual brushstrokes, not walking past at gallery tour speed. This lesson is your first trip to that museum, and the assignment is to walk slowly.

What's actually happening.

When you watch an interaction at normal speed, your brain does a huge amount of unconscious smoothing and summarizing. This is a feature for everyday life and a huge liability for craft study, because it means the exact details that separate "fine" from "exceptional", a 40 millisecond stagger, an easing curve that's 10% snappier on exit than on entry, a shadow that grows before the element lifts instead of after, are precisely the details your perceptual system throws away as noise. To actually see them, you have to defeat your own smoothing, and there are three concrete techniques for that.

1. Slow it down. Screen record the interaction and play it back at a fraction of speed, 0.25x is a good default, 0.1x for anything under 200ms. At normal speed a drawer's spring settle reads as "it stopped." At quarter speed you can see it overshoot slightly and glide back, and now you know it's a spring with fairly low damping, not a tween. Most operating systems and phones have a native slow motion capture mode; if not, any screen recording opened in a video editor (even the free ones bundled with your OS) lets you scrub frame by frame.

2. Scrub frame by frame. Speed tells you the shape of a curve; frame by frame scrubbing tells you the choreography, the order things happen in. Does the backdrop fade in before or after the panel starts moving? Does the close button appear before the panel finishes its entrance, or only after? These sequencing decisions are almost never visible at real time speed, and they are very often the entire reason an interaction feels "considered" instead of "assembled."

3. Isolate one variable at a time. When you first watch a great interaction, everything happens at once and your brain can't separate the contributing causes. So watch it multiple times, each time asking a single narrow question: only the duration this time. Only the easing shape next time. Only what's entering versus what's exiting. Only the stagger between siblings. This is the same discipline a mixing engineer uses when soloing individual tracks instead of listening to the full mix, you can't diagnose the bassline by listening to the whole band.

Underneath all three techniques is one habit that matters more than any tool: naming what you see in specific, falsifiable language. "That felt smooth" is not an observation, it's a shrug wearing the costume of an observation, it can't be argued with, tested, or reproduced, because it doesn't point at anything. Compare these two descriptions of the same drawer closing:
Bad: "The drawer animation felt really nice and smooth."
Good: "The drawer's exit is noticeably faster than its entrance, maybe 180ms out versus 280ms in, so it gets out of the way instead of lingering. There's no bounce on exit, but there was a slight overshoot on entry, which reads as energetic without feeling silly."

The second description is falsifiable, you could screen record it, measure the durations, and check whether you were right. That's the difference between a critic and a fan, and it's the exact skill this rung installs. Notice too that the good description names a principle, not just a measurement: "exit is faster than entrance so it gets out of your way" is a rule of thumb you can now carry into your own work, independent of this one drawer. That's the payoff of specific language, it generalizes. Vague language doesn't generalize; it just describes one moment and evaporates.

A second thing that's "actually happening" here, worth naming explicitly: you are building a mental library of reference points, and reference points are how all expert judgment works, in any craft. A chef doesn't evaluate a sauce against an abstract ideal of "correctness", they evaluate it against the hundred sauces they've tasted before, weighted toward the best ones. When you eventually tune a spring's damping value in L4, you won't be reasoning from first principles about differential equations, you'll be reaching for the feeling of a specific reference (say, the resistance of iOS's sheet dismiss gesture) and adjusting numbers until your version matches that feeling. The reference library you start today is the raw material every later technical lesson will draw against. Without it, "make the spring feel more natural" is a directive with no target. With it, it's a diff against something you've actually studied.

The workflow (copy this).

This is the repeatable loop. Use it on every interaction you study, not just for this lesson's artifact, it's meant to become a permanent habit, not a one time exercise.

Step 1, Find something that made you stop.
Not "this is fine," but the specific feeling of "wait, that felt better than it needed to." Good hunting grounds: a native OS interaction you use daily (opening an app drawer, pulling down to refresh, the keyboard sliding up), a well funded consumer product (Linear, Arc, Vercel's dashboard, Apple's own product pages), or a specific, famous interaction people write about, the iOS Dynamic Island's expand/contract, or the "Family Drawer" pattern where a sheet's height smoothly resizes to fit its changing content. Don't manufacture examples from your imagination; work from real captures.

Step 2, Capture it.
Screen record it. On a phone, use the native screen recorder. On desktop, any built in OS screen capture or a lightweight recorder works, you don't need anything fancy, you need footage you can replay and scrub. Capture the interaction cleanly: trigger it, let it fully settle, and if possible trigger it two or three times so you have multiple takes (a live drawer opening in slightly different conditions is more honest than one perfect take).

Step 3, Slow it down and scrub it.
Drop the clip into any video player that supports playback speed control (0.25x) and frame stepping. Watch it once at 0.25x for the overall shape. Then scrub frame by frame through the first 100ms, the beginning of a motion is where almost all of the "personality" lives, because that's where velocity and delay decisions get made.

Step 4, Ask the four questions.
For every capture, answer these explicitly:
What triggered it, and did the motion begin before or after the trigger completed? (Does it feel connected to your input, or does it feel like it's reacting after the fact?)
Is anything getting out of the way faster than it appeared? (Exits are almost always quicker than entrances in great interactions.)
Is there a stagger or sequence, or does everything move as one block?
Does anything overshoot and settle, or does everything ease cleanly to a stop? (This tells you tween vs. spring, you'll formalize this distinction in L4.)

Step 5, Write two sentences that would survive an argument.
Not vibes, a specific, falsifiable claim about what earns the feeling, in the style of the "Good" example above. If you can't point to a concrete detail, you haven't looked closely enough yet, go back to Step 3.

Step 6, File it.
Add it to your inspiration library (built in the next section) with its annotation. Do this the same day you capture it, reference libraries that don't get filed immediately don't get filed at all.

Repeat this loop for the rest of your career, not just this lesson. The version of you at L10 will still be running Steps 1, 6 on new interactions; the only thing that changes as you climb is that your explanations in Step 5 get more technically precise, because by then you'll have the vocabulary, easing curves, spring parameters, orchestration, to name the mechanism, not just the feeling.

Produce the artifact.

Build a living inspiration library: a folder of 8, 10 captured reference interactions, each with a short, specific annotation naming the exact detail that makes it feel right. This is the seed of the taste development loop you'll formalize into a full practice at L10, treat it as something you'll keep adding to indefinitely, not a homework assignment you finish once.

Folder structure. Keep it dead simple, a flat folder of clips plus one markdown file that indexes and annotates them:

NOTES.md format. One entry per capture, in this shape:

Aim for 8, 10 entries minimum, and deliberately choose a spread rather than 10 variations on the same idea, include at least one entrance, one exit, one drag/gesture driven interaction, one that uses a stagger across multiple elements, and one that's a full page or view transition (not just a small component). This forces you to exercise the "four questions" from the workflow against genuinely different problems, which is what makes the library useful later rather than repetitive.

A note on scope for this rung specifically: do not write any code yet. This artifact is intentionally observational, video clips and prose annotations, nothing else. The temptation to jump straight to "let me try building this in CSS" is strong and it's the wrong move at L1; you'll get to build immediately in L2 and L3, once you have the vocabulary (easing, springs) to describe what you're reproducing instead of guessing. Right now the entire job is sharpening the eye. If you find yourself itching to write while annotating clip number 004, that itch is a good sign, it means the eye is starting to demand a vocabulary. Write it down as a note in NOTES.md ("this feels like it wants a spring, not an ease curve") and come back to it once you've done L2, L4. That prediction, checked later, is one of the best ways to know your taste is actually calibrating correctly.

Keep this folder around permanently and treat it as append only. When you reach L10 and formalize the lifelong taste development practice, this is the folder that keeps growing, the same loop, just with sharper tools each time you run it.

Pitfalls.

Mistaking "smooth" for the whole judgment. Beginners collapse every quality of motion into a single axis: smooth (good) versus janky (bad). Smoothness is a performance property (you'll dig into this properly in L9), not a taste property, an animation can be perfectly smooth at 60fps and still feel cheap, robotic, or unconsidered because the choreography is wrong, not the frame rate. Don't let "it didn't stutter" satisfy your Step 5 write up.

Writing vague annotations. "This felt premium" or "nice use of easing" are Step 5 failures, go back and reread the Bad/Good example above. If your annotation doesn't name a measurable, falsifiable detail (a duration comparison, a sequencing order, an overshoot versus clean stop), it isn't done yet.

Studying only your own platform's defaults. If every capture in your library is an iOS system animation, you're studying one design language's taste, not motion in general. Deliberately include at least one native OS interaction, one web product, and one interaction from a totally different context (a game UI, a native desktop app), the contrast between conventions is often where the sharpest insights show up, because it reveals which choices are "convention" and which are actually load bearing for the feeling.

Skipping the slow motion step because "I can already tell what's happening." You almost certainly can't, and this is the single most common way people shortcut this lesson and end up with a shallow library. The entire value of this rung is in the details real time playback hides. If you're not surprised by at least one thing per capture when you watch it at 0.25x, you're moving too fast through the workflow.

Treating this as a one time homework assignment. The rubric signal for this rung isn't "completed a folder of 10 clips once", it's an ongoing sensitivity: noticing dead, linear, or over long motion in shipped products unprompted, as you go about your day. If you finish this artifact and never touch the folder again, you've done the exercise but not installed the habit. Set a low friction rule for yourself, "any time an interaction makes me stop, capture it before I forget", and this becomes self sustaining.

Confusing "I could rebuild this" with "I understand why it works." You don't need to know CSS or Motion yet to do this lesson well. Resist the urge to reverse engineer the implementation this early, that's L5, L7's job, once you have the technical vocabulary. Right now, precision about the feeling and its cause is the entire goal; implementation guesses at this stage are usually wrong anyway and distract from the perceptual training.

Terms used.

taste, A trained sensitivity to what feels right, built by looking hard at excellent work; not innate, but the perceptual foundation every later craft decision in this guide rests on.

interface craft, The design engineer's hands on discipline of making software feel right through motion, micro interactions, and obsessive attention to detail, implementation grounded and taste driven, as distinct from abstract design theory.

reference capture, A screen recording of a real interaction you're studying, meant to be replayed slowly and scrubbed frame by frame rather than watched once at normal speed.

choreography, The overall design of how multiple motions relate to each other in time and space; you're only observing it in this lesson, but you'll design it directly starting at L6.

stagger, Offsetting the start of each element's animation by a small delay so a group enters as a considered sequence instead of popping in all at once; one of the first patterns your trained eye will start catching.

inferring intent, Motion that reads more than the raw triggering event, for example, following a drag's direction or speed rather than just reacting to discrete start/stop events; you'll build this in L6, but you can already start spotting it by eye.

velocity handoff, The moment a gesture's speed (e.g., a fast flick) is carried into the motion that follows it (e.g., a spring settle), so the interaction never feels like it "restarts"; look for this specifically in any drag to dismiss interaction you capture.

Going deeper.

This lesson is the entry point to a discipline, not a closed loop, keep feeding it from real sources.
animations.dev, Emil Kowalski's interactive web animation course. Its very first module, Animation Theory, is built around exactly this question, why do some animations feel better than others, before a single line of CSS. Once you've built your first library here, that module is the natural next stop; it gives you the vocabulary (easing, purpose, taste) for the details you're currently only able to point at.
devouringdetails.com, an interactive reference manual of interaction and motion principles (inferring intent, interaction metaphors, simulating physics, motion choreography, and explicitly "drawing inspiration" as its own principle) demonstrated through real, production quality React components. Treat it as a second museum to walk slowly through with the same Step 3/Step 4 discipline you just practiced.
interfacecraft.dev, a membership library specifically about taste, intentionality, and craft as discipline in interface design, written by a designer with Wealthfront and Dropbox pedigree. Its whole premise, that products people love are the product of thousands of small, deliberate decisions rather than one big idea, is the underlying thesis of this entire guide, and this lesson is its starting move.

Sibling guide: if you want the conceptual, design theory side of this same territory, feedback, affordances, the anatomy of a microinteraction, perceived performance, when to use optimistic UI, why restraint matters, that's covered end to end in interaction design, this guide's theory companion. That guide will teach you what a microinteraction is made of and why; this guide teaches you to build it with your own hands and make it feel right. Reading both is more efficient than either alone: interaction design gives you the concepts, this guide gives you the craft to execute them.

From here, the ladder continues with Easing & Timing, the first lesson where your trained eye gets a real vocabulary (duration, cubic bezier curves) to describe what it's already learning to see.


Part 5. Easing And Timing.

Easing & Timing, The Grammar of Motion.
Duration and easing are the grammar every animation is written in, this rung teaches the actual curves and numbers that read as natural, and why linear feels dead.

Tier: Beginner Lesson handle: easing and timing

Intuition.

Drop a ball. Watch it fall. It doesn't travel at a constant speed, it starts slow, right at the top of your hand, and by the time it hits the floor it's moving fast. Now watch it bounce: at the very top of each bounce it hangs for a beat, nearly still, before gravity pulls it back down. Every physical object you've ever watched move obeys this shape, slow to fast, fast to slow, rarely a flat, unchanging speed all the way through.

Now open a webpage where a menu drops down at a perfectly constant velocity, arriving abruptly the instant it hits its stop. Something feels off even if you can't say why. That's linear easing, and your nervous system, tuned over your entire life by gravity, friction, and momentum, flags it as wrong before your conscious brain catches up. It's the uncanny valley of motion: technically animated, emotionally dead.

This is the whole lesson in miniature. Every animation you'll ever build is two decisions: how long does it take (duration), and how is that time distributed (easing). Duration is a single number and it's the easy one. Easing is a curve, a tiny story about acceleration and deceleration, and it's where all the feeling lives. Learn to read and write that curve deliberately, and you've learned the grammar every other lesson in this guide is written in. Get it wrong, and no amount of clever choreography, springs, or gesture handling later will save the animation, because the foundation reads as fake.

Think of duration and easing the way a musician thinks about tempo and dynamics. Tempo (duration) tells you how fast the piece goes. Dynamics, the swells, the accents, the held notes, is the shape of the sound over time, and it's what actually makes music feel human instead of like a metronome. Easing is your dynamics. A snappy ease out is a sforzando: hit hard, then taper off gently. A slow ease in out is a legato phrase, no hard edges. Linear is a metronome click, useful for keeping time, useless for feeling.

What's actually happening.

An easing function is a mathematical mapping from "how much time has elapsed" (0 to 1) to "how much progress has been made toward the destination" (also 0 to 1, usually). If you graph it, time on the x axis, progress on the y axis, a linear animation is a perfectly straight 45 degree line: at 50% of the duration, you're at 50% of the distance. Every other easing curve bows away from that straight line, and the shape of the bow is the entire personality of the motion.

The three foundational shapes, and when to reach for each:
ease out (fast start, slow finish), the curve rises steeply at first, then flattens as it approaches 1. This is the shape of something arriving with intention and then settling gently into place, like a person walking briskly into a room and slowing down as they reach their seat. Use it for anything entering the screen: modals opening, tooltips appearing, elements fading in. It reads as responsive, the motion reacts to the user's action immediately, while still landing softly.
ease in (slow start, fast finish), the mirror image: it creeps forward at first, then accelerates hard toward the end. This is the shape of something building energy and launching, like a sprinter leaving the blocks. Use it almost exclusively for things leaving the screen: dismissing a toast, closing a panel. It reads as "getting out of the way with purpose" rather than lingering.
ease in out (slow start, fast middle, slow finish), an S curve, symmetric acceleration and deceleration. This is the shape of something moving from one resting state to another without the screen itself changing, a tab indicator sliding to a new tab, a toggle switch flipping. Nothing is arriving or departing the viewport; it's just relocating, and the symmetric curve reads as calm and controlled.

The taste rule that falls out of this, straight from how Emil Kowalski frames it in animations.dev's animation theory module: things entering should feel quick and welcoming (ease out), things leaving should get out of the way (ease in), and in place moves should be smooth and even (ease in out). You will break this rule constantly once you have more tools (springs, in Lesson 4, are often better than any of these three), but as a default grammar it's correct 90% of the time, and it's the rule beginners skip and immediately regret.

Why linear is (almost) never right: a linear curve has zero acceleration and zero deceleration, constant velocity from the first frame to the last. Nothing in the physical world moves this way except things that are actively powered the whole time, like a conveyor belt or a car on cruise control. That's precisely why linear easing is correct for continuous, self sustaining loops, a spinner rotating forever, a marquee scrolling, where there's no start or stop to shape, only an unbroken cycle. The instant an animation has a beginning and an end (which is almost every UI animation), linear is wrong, because beginnings and endings are exactly where acceleration curves do their work.

Reading a cubic bezier: CSS (and most animation libraries) let you define custom easing curves with. Don't let the math scare you, here's the mental model. A cubic bezier easing curve is defined by two control points, each a coordinate pair. Both points' x values are constrained to control time (0 to 1), and their y values control progress, which is allowed to dip below 0 or rise above 1, that's how you get overshoot and anticipation. The first point (x1, y1) mostly shapes how the animation starts; the second point (x2, y2) mostly shapes how it ends.

A few curves worth memorizing because you'll use them constantly:

Notice that last one: is greater than 1. That's not a typo, it's how a bezier curve fakes a bounce without being a real physics simulation. The curve overshoots past its destination value and then curves back down to it. This is a preview of spring physics (Lesson 4), which does this properly with real physics parameters instead of a hand tuned curve, but you can get a surprisingly convincing taste of it here with four numbers.

Duration, the numeric ranges that read as natural: duration is simpler than easing but still has real craft to it. As a rough, defensible set of ranges for UI motion:
100, 150ms, micro feedback: a button's hover/press state change, a checkbox ticking. Fast enough to feel instantaneous, giving the "the interface responded to me" feeling without any perceptible delay.
150, 300ms, the workhorse range: most enter/exit transitions, dropdowns, tooltips, small panels. Long enough to be perceived as smooth motion (anything much under 100ms starts to feel like a flicker rather than a movement), short enough not to make the user wait.
300, 500ms, larger surfaces moving a longer visual distance: a full screen modal, a page transition, a drawer sliding the width of the viewport. Distance matters, an element traveling further needs more time to read as controlled rather than teleporting, even though we're not linearly scaling duration with pixels.
500ms+, reserved for deliberately slow, ambient, or decorative motion (a background gradient drifting, an illustration's idle animation). If a functional UI transition, something the user is waiting on to do their task, takes longer than 500ms, it starts to feel sluggish and the user's patience visibly runs out.

The single most common beginner mistake is making everything too slow. It feels "smoother" in isolation, scrubbed frame by frame in a design tool, but in real use, at real interaction speed, it reads as molasses. When in doubt, cut your duration by 20 30% from your first instinct, this is a near universal correction, echoed across animations.dev's theory module and every production motion codebase worth studying.

The workflow (copy this).

This is the repeatable process for choosing duration and easing on any animation, not a specific piece of code, internalize it and run it every time you add motion to an interface.
Name what the motion is doing. Is something entering, leaving, or relocating in place? This single classification gets you 80% of the way to the right easing family (ease out / ease in / ease in out) before you've written a line of code.
Estimate the distance and weight. A small icon fading in place needs less time than a full height drawer sliding in from off screen. Bigger, heavier, farther = more duration (within the ranges above), not a different easing shape.
Pick a starting duration from the ranges above, biased toward the shorter end. You can always lengthen it if it feels rushed; you'll almost never need to lengthen it as much as your first instinct wants to.
Pick a starting easing curve. Use a named keyword or one of the curves above as a first draft, don't hand tune a bezier from scratch on the first pass.
Trigger it repeatedly, at real speed, doing the thing a user would actually do, not scrubbed in slow motion in devtools. Slow motion review is for diagnosing a curve later, not for judging it the first time.
Ask the specific feeling question, not the vague one. Not "does this feel good?" but "does this feel like it's reacting to me, or lagging behind me?" (too slow / wrong ease out) and "did I actually see it move, or did it just appear?" (too fast / not enough distinguishable curve).
Adjust one variable at a time, duration OR easing, not both, so you can attribute the improvement (or regression) correctly.
Once it feels right, write down the exact values with a name (, etc.) instead of leaving a bare number in the CSS. You are building your token vocabulary starting right now, this becomes literal, direct input into the motion tokens system you formalize in Lesson 10.

Applied in real CSS, the whole loop looks like this:

And the same grammar expressed with the Motion library (npm package motion, imported from ) in React, same duration and easing decisions, different syntax:

Note that exit in Motion can take its own transition, which is exactly where you'd swap in the faster, sharper ease in curve for the departure, the API detail may drift slightly across Motion versions, so verify the current exit transition syntax against the Motion docs, but the underlying easing decision (fast ease out in, faster ease in out) doesn't change.

Produce the artifact.

Build an interactive easing playground: a single HTML page with a handful of identical elements, each animated under a different named easing, triggered side by side, plus a live editor so you can shape and feel your own curves. This becomes your permanent bench for developing curve intuition, and the named curves you land on here are literally the first entries in the easing tokens you'll formalize in Lesson 10's motion system.

This is real, runnable, copy usable code, no framework required:

Save that as and open it directly in a browser, no build step, no dependencies. Then use it as your workflow bench: every time a future lesson (or a real project) needs an easing decision, pull this page up, punch in candidate curves, and trigger them at realistic speed before committing. When you land on curves you keep reaching for, your personal "confident ease out," your personal "gentle settle", name them. Those names are the seed of the custom properties or the motion token map you'll consolidate for real in Lesson 10.

Pitfalls.
Defaulting to ease or linear because you didn't think about it. The browser's default transition timing function is a generic ease curve that nobody chose on purpose. If you didn't pick your easing deliberately, it's not a decision, it's an accident that happens to compile.
Using the same curve for entrances and exits. It's tempting to reuse one "animation curve" everywhere for consistency, but consistency of feel (fast confident entrance, quick clear exit) matters more than consistency of curve. Reusing ease out for an exit makes the element feel like it's reluctantly, sluggishly leaving instead of getting out of the way.
Making everything slower because it feels smoother in isolation. Slow motion tested in isolation, hovering over the element, always feels "nicer" than the same motion tested at the speed of someone actually trying to get something done. Test at task speed, not admiration speed.
Chasing overshoot/bounce curves for everything because they're fun to tune. An overshooting cubic bezier is a novelty spice, not a base flavor, used on every element it reads as bouncy and unserious rather than playful and deliberate. Reserve it for a small number of genuinely playful moments.
Forgetting that duration should scale (a little) with distance and size. A tooltip fading in place and a full screen panel sliding across the viewport should not use the identical 150ms, the panel needs more time to read as controlled rather than teleporting.
Hand picking numbers with no name and no record. If your curve lives only as a raw string pasted into six different files, you have no system, you have six unrelated accidents. Name it once you like it.
Ignoring from the very first animation you ship. This isn't the focus of this lesson (Lesson 9 covers it properly), but it costs nothing to start the habit now: wrap large positional movement so it's skippable for users who've asked for reduced motion.

Terms used.

easing, The velocity curve of an animation: how it distributes its time between start and end (slow then fast, fast then slow, or both). This is where most of the felt quality of motion lives.

ease in / ease out / ease in out, The three basic easing shapes. Ease in starts slow and accelerates (good for exits). Ease out starts fast and decelerates to a stop (good for entrances). Ease in out does both symmetrically (good for in place moves).

linear, Constant velocity motion with no acceleration. Reads as dead and robotic for most UI motion because nothing physical moves this way; reserved for continuous loops like spinners and marquees.

cubic bezier, A CSS easing function defined by four numbers (two control points) that shape the acceleration curve. Learning to read those numbers lets you author custom curves and predict how they'll feel before you run them.

duration, How long an animation takes. Most UI motion should be shorter than beginners initially expect; duration is the easy half of a motion decision, with easing being the expressive half.

transition, The CSS mechanism for animating a property when it changes due to a state change (e.g., hover to active, class toggled on). The state driven counterpart to, and the primary tool used throughout this lesson.

Going deeper.

This lesson is your first fluent pass at the grammar every later rung in this ladder assumes you already speak, springs (Lesson 4) are a different, physics based way of shaping motion over time, but you can't appreciate why they behave differently until you've hand tuned enough curves here to feel the limits of duration based easing.
animations.dev (Emil Kowalski, Design Engineer at Linear, ex Vercel), go deep on this exact topic in Module 1, Animation Theory, which covers easing, timing, and why some animations feel better than others in far more granular detail than fits in one lesson.
devouringdetails.com, an interactive reference manual with real production React components; useful once you want to see easing decisions embedded in full interactions rather than isolated demos.
interfacecraft.dev, for the broader taste and intentionality framing behind why curve choice is a craft decision and not a default to accept.

For the conceptual/design theory side of motion, feedback, states, affordances, and the broader principles of what makes an interaction feel alive, independent of the specific CSS or code used to build it, see the sibling guide interaction design. That guide is the theory companion to this one: it will tell you why an ease out feels welcoming; this guide is where you actually write the numbers.

Continue to Lesson 3: CSS as Your First Motion Tool, where the easing and duration grammar from this lesson gets applied to real, GPU friendly CSS animations, transforms, transitions, and keyframes, beyond the single property toy examples above.

See also./rubric.md for how this rung is scored./concepts.md for how it fits the full ten rung route, and./dictionary.md for every term used across the guide.


Part 6. Css Motion Toolkit.

CSS as Your First Motion Tool.
Most great micro animations are pure CSS, transforms, transitions, and keyframes on the GPU friendly properties, and this rung makes you fluent in copy usable CSS motion.

Tier: Novice Lesson handle: css motion toolkit

Intuition.

Think about the last time an app felt expensive. Not "had a lot of animations", expensive, like a well made door that closes with a soft, controlled thud instead of a screen door slap. There is a decent chance that feeling was built with almost nothing: a transform, an opacity, a duration, a curve. No animation library. No physics engine. Two CSS properties and some restraint.

This is the part of interface craft that gets skipped over because it looks too simple to be the "real" skill. Engineers reach for a library the moment they need motion, the way someone might reach for a power drill to hang a single picture frame. But the picture frame didn't need a drill, it needed a steady hand and the right nail. CSS transitions and keyframes are the nail. They are cheap, they ship with zero dependencies, they run without JavaScript ever waking up, and, this is the part people miss, they are faster than almost anything a library gives you, because the browser was built to run them well.

Here's the mental model to carry through this whole lesson: the browser doesn't paint your page once and call it done. It renders in stages, over and over, up to 60 times a second, and different CSS properties cost wildly different amounts of work at each stage. Animating width is like asking a construction crew to re survey the lot, re pour the foundation, and repaint the walls on every single frame. Animating is like sliding a photograph across a table that's already been set, nothing underneath needs to change, you're just moving a layer that's already fully baked. Once you feel that difference in your hands, you stop accidentally writing janky CSS and start writing motion the compositor was built to run.

The other half of the intuition: transition and are not two flavors of the same tool. They answer two completely different questions. transition answers "when this property changes because of something (hover, a class toggle, a JS driven state change), how should it get from old value to new value?" answers "please just run this timeline on your own, I don't need a trigger." A button's hover lift is a transition, it only happens because something changed. A loading spinner is a keyframe animation, it just runs, forever, with no state change driving it. Confusing the two is the single most common beginner mistake in CSS motion, and once you see the distinction it never confuses you again.

By the end of this lesson you will have four small, real, copy usable pieces of CSS sitting in a file you own: a button, a card, a spinner, and an entrance animation. They will look unremarkable individually. Together, accumulated across this whole ladder, they become the first shelf of the motion library you formalize at L10.

What's actually happening.

The rendering pipeline, in plain terms.

When the browser needs to produce a frame, it walks through roughly these stages:
Style, figure out which CSS rules apply to which elements.
Layout, compute the geometry: where is everything, how big is everything. This is expensive because a single element's size or position can ripple out and change the position of everything around it.
Paint, rasterize the actual pixels: colors, shadows, text, borders, into layers.
Composite, take the already painted layers and stack them on screen, positioning and blending them, ideally on the GPU.

transform and opacity skip straight to compositing; every other property pays for layout and paint on every single frame.

Most CSS properties, when animated, force the browser back to step 2 or step 3 on every single frame. Animate width, height, top, left, margin, padding, any of these, and the browser has to redo layout every frame, because changing any of them can move other elements. That's the "re survey the lot" cost. Do it 60 times a second on a busy page and you get jank: dropped frames, visible stutter, an animation that looks cheap even if the design behind it wasn't.

transform and opacity are different. A transform (translate, scale, rotate, skew) doesn't change an element's layout box at all, as far as layout is concerned, the element never moved. It only changes where the already painted layer gets composited on screen. opacity is similar: it doesn't require repainting the element's insides, just blending an existing layer at a different alpha. Both can be handled entirely at the compositor stage, frequently on the GPU, without touching layout or paint at all. That's why "GPU friendly" and "compositor friendly" both point at the same short list: transform and opacity. Everything smooth you've ever felt in a well built interface is very likely built almost entirely from those two properties.

This is not a minor implementation detail, it is the single rule that should shape almost every CSS animation you write:
Default to animating transform and opacity. Treat everything else as a last resort.

Practically, that means: instead of animating width to grow a box, animate. Instead of animating top/left to move something, animate. Instead of animating to slide something into view, animate. The visual result is often identical or better, and the frame budget is a fraction of the cost.

transition vs @keyframes.

transition is reactive. It says: "whenever one of these listed properties changes value, for any reason, a hover, a class toggle, a JS style change, animate smoothly between the old and new value, over this duration, using this easing." It requires something else to change the value; a transition by itself does nothing.

Nothing here runs on page load. The transition only fires because changed the computed transform.

is self running. It says: "here is a full timeline of states, please play it, on your own, starting now (or on a loop)." It doesn't need a trigger beyond being attached via animation.

The rule of thumb: if the motion is caused by a state change (hover, focus, an added/removed class, a data attribute flipping), reach for transition. If the motion is a self contained sequence that plays on its own timeline regardless of external state, reach for. A loading spinner, a skeleton shimmer, a subtle idle pulse: keyframes. A button press, a card lift, a menu fading in when a class is toggled: transitions.

They compose, too, you'll often transition an element's resting transform/opacity while a separate keyframe animation runs on a child (like a spinner icon inside a button that's also transitioning its background on hover).

will change: a promise, not a decoration.

tells the browser, ahead of time, "this element's transform (or opacity, or whatever you name) is about to change, go ahead and promote it to its own compositor layer now, instead of discovering that mid animation." Done right, it eliminates a small stutter at the start of an animation, because the browser doesn't have to scramble to create a new layer the instant the animation begins.

Done wrong, it's expensive in a different way: every layer the browser promotes consumes GPU memory, and if you sprinkle across dozens of elements "just in case," you can tank scroll performance and battery life instead of helping anything. The rule:
Apply narrowly, only to the element that's about to animate, right before it animates (e.g., add the property on or via a class toggled a beat before the transition starts).
Remove it once the animation is done, either by removing the class/attribute, or, for CSS only hover cases, by scoping to the state itself so it's automatically "off" at rest:

Here only exists while the card is actually hovered, the browser isn't holding a promoted layer open on an element that's just sitting still. Never apply globally via or to every card in a long list "for safety", that's the anti pattern that turns a helpful hint into a memory problem.

The workflow (copy this).

This is the repeatable sequence for building any CSS micro animation, from a button hover to a full entrance sequence. Run through it every time and you'll rarely write janky motion by accident.

1. Name the trigger. Is this motion caused by a state change (hover, focus visible, a toggled class, a data attribute) or does it need to run on its own on mount/loop? This single question tells you transition or before you write a line of CSS.

2. Pick only compositor friendly properties. List the visual change you want ("grows slightly," "slides up," "fades in," "spins") and translate each into transform and/or opacity. If you catch yourself reaching for width, top, margin, or size, ask: can this be a scale, a translate, or an opacity fade instead? (Box shadow color/opacity changes are cheap enough in practice for small elements, the real offenders are layout affecting properties.)

3. Choose a duration and easing on purpose (this is the grammar you built in L2, reuse it here). Entrances: quick, ease out. Exits: a touch quicker, ease in. In place feedback (hover, press): short and snappy, often ease out or a slight custom curve. Avoid linear for anything except a continuous, non directional loop like a spinner.

4. Write the resting state first, then the changed state. CSS transitions animate between two known states, so define the base transform/opacity on the element, then override it on the trigger selector (, etc.).

5. Scope to the trigger, not the base state. Add it inside the same block that changes the transform/opacity, so it's naturally "off" when nothing is animating.

6. Test on the real GPU cheap path. Open devtools becomes Performance/Rendering tab becomes enable "Paint flashing" or record a timeline while triggering the animation. You want to see compositing, not layout thrash. If you see green "layout" bars firing every frame, you've animated something expensive.

7. Add a fallback for anything with real movement. (Covered fully at L9, but start the habit now, a one line media query costs nothing.)

That's the whole loop. It's short on purpose, the craft here is discipline in a small space, not complexity.

Produce the artifact.

Build a CSS only micro animation snippet set: an animated button, a lifting card, a spinner, and an entrance animation. Every rule below is transform/opacity only (with one deliberately explained exception), copy ready, and dependency free. Save this as its own file (e.g. ), it's the first shelf of the reusable library you formalize at L10.
Button, hover, press, and a loading state.

Note the deliberate detail: the press  uses a shorter duration than the hover. Presses need to feel like they registered the instant a finger lands, a 150ms ease on reads as laggy. This is a taste call, not a technicality, and it's the kind of thing that separates a snippet copied from a tutorial from one you actually tuned.
Card, lift on hover.

here is technically a paint stage cost, not a compositor only one, but for a single card sized element with no layout affecting change, it's cheap enough in every modern browser to be a non issue in practice. The lesson isn't "never touch anything but transform/opacity," it's "know the cost of what you're animating and spend that budget on purpose." If you were animating a shadow across hundreds of list items simultaneously, that calculus would change.
Spinner, a self running keyframe loop.

This is the one legitimate everyday use of linear easing: a continuous, directionless rotation has no "start" or "end" to accelerate toward or decelerate from, it's a loop, not a journey. Linear is correct here precisely because nothing about a spinner should call attention to itself as having a beginning or an end.
Entrance, a staggerable fade + rise.

both in the animation shorthand means the element holds the from state before the animation starts and the to state after it ends, without it, the element would flash back to its natural (fully visible, unmoved) state the instant the animation completes, which produces a visible pop. This is a real, easy to miss gotcha: always reach for (or the shorthand) on entrance animations.

A minimal React wrapper (optional, still CSS driven).

You don't need Motion to trigger a CSS entrance from React, a mount driven class is enough:

Because is a self running animation, it fires the moment the element is mounted into the DOM, no useEffect, no state, no library. This is the exact ceiling of plain CSS in React: it's fantastic for entrance (mount) but it cannot animate an exit (unmount), because React removes the DOM node immediately and CSS has nothing left to animate. That gap, no way to animate something leaving, is the specific hole Motion's AnimatePresence exists to fill, and it's the reason L5 exists as a separate rung rather than "more CSS."

Verify against current CSS/browser support notes for any newer properties (e.g., which is beginning to offer CSS only exit like transitions in some browsers) before relying on them in production, this lesson deliberately sticks to the stable, universally supported baseline.

Pitfalls.

Animating layout properties by habit. top/left/margin/width/height are the default most people reach for because they're the properties you already use to position things. Every time, ask: can this be a translate or scale instead? Nine times out of ten, yes.

Forgetting on entrances. Without it, the element snaps back to its natural state the instant the keyframe animation finishes, producing a visible flash right after the animation you worked to make smooth.

Transitioning all. is tempting because it's short to type, but it means every property change on that element animates, including ones you didn't intend, like a color change from a different rule, or a layout shift from a sibling. It also makes performance harder to reason about, since you've lost the ability to say "only these two cheap properties animate here." Name the properties explicitly.

Using linear outside of true loops. Linear motion reads as robotic for anything with a clear start and end (entrances, hovers, presses) because nothing in the physical world moves at constant velocity. Reserve it for continuous, non directional loops like spinners.

Sprinkling everywhere "to be safe." Each promoted layer costs GPU memory. Apply it narrowly, scoped to the moment right before the animation runs, and let it fall away when the element is at rest (as the scoped examples above do automatically).

Expecting CSS to animate an unmount. React removes the DOM node the instant state says it should be gone; CSS transitions and keyframes have nothing left to animate on an element that no longer exists. If you need something to visibly leave, not just appear, plain CSS is the wrong tool; that's what L5 (Motion) exists to solve.

Not testing with devtools open. It's easy to eyeball an animation on a fast dev machine and assume it's smooth. Record a Performance timeline while it plays; look for layout (purple) and paint (green) bars firing every frame instead of a clean composite only trace.

Ignoring from day one. It costs one media query and a habit. Building it in now, even loosely, means you won't be retrofitting a dozen components later at L9.

Terms used.

transform, a CSS property (translate, scale, rotate, skew) that repositions or resizes an already painted layer without touching layout, making it one of the two default safe properties for smooth motion.

opacity, a CSS property that blends an existing layer at a different transparency without requiring a repaint of its contents; the other default safe property.

compositor, the final stage of the browser's rendering pipeline, which stacks already painted layers (often on the GPU); animating transform/opacity can be handled entirely here, skipping layout and paint.

layout, the rendering stage that computes every element's position and size; animating a property that affects layout (width, top, margin) forces this expensive recomputation on every frame.

jank, visible stutter from dropped frames, usually caused by an animation forcing layout or paint work the browser can't finish inside its 16ms frame budget.

transition, the CSS mechanism that animates a property when its value changes due to some external cause (hover, a toggled class); reactive, not self running.

@keyframes, the CSS mechanism for a self running animation defined as a timeline of states, used for motion that plays on its own (a spinner, a pulse) without an external trigger.

cubic bezier, a CSS easing function defined by four numbers describing an acceleration curve; used inside transition/animation to shape how motion distributes its time.

will change, a CSS hint that tells the browser an element is about to animate so it can pre promote a compositor layer; effective when scoped narrowly and removed after use, costly when applied broadly.

animation fill mode: both, the setting that makes a keyframe animation hold its from state before starting and its to state after finishing, preventing a visible snap back to the element's natural state.

prefers reduced motion, a CSS/system media query signaling a user wants reduced movement; honored here by shortening or disabling transitions for users who opt in.

Going deeper.

This rung is deliberately narrow: it's the CSS module of the craft, and it maps directly onto animations.dev's Module 2 (CSS Animations), Emil Kowalski's course walks through this exact transform/opacity/compositor material with the production polish of someone animating Linear's UI for a living. If any of the "why does this feel snappy" moments in this lesson intrigued you, that module is the next deepest version of the same argument.

devouringdetails.com is worth a slow pass once you have this rung under your hands, specifically its "ergonomic interactions" and "responsive interfaces" principles, its 23 downloadable React prototypes are a good place to see CSS level polish (transform/opacity discipline) sitting underneath much more elaborate interactions than the four you built here.

interfacecraft.dev is the right place to keep feeding the taste practice you started at L1, the "why does this feel right" layer that sits above every technical choice in this lesson.

For the conceptual half of this same territory, what a micro interaction is, the anatomy of feedback and state, why restraint matters, perceived performance, see the sibling guide interaction design. That guide is the design theory ladder; this one is its maker's companion. Read both, but don't expect this lesson to re explain concepts that guide already covers, here the job was purely to make your hands fluent in the CSS itself.

Next on this ladder: L4, Spring Physics & Natural Motion, where duration based CSS transitions meet their limit, anything that needs to feel interruptible, like a gesture driven drawer, needs physics instead of a fixed timeline, and that's where transition and hand off to a different kind of tool entirely.


Part 7. Spring Physics.

Spring Physics & Natural Motion.
Springs describe motion by physics instead of by a fixed duration, this rung teaches stiffness, damping, and mass, and when a spring beats a curve.

Tier: Novice Lesson handle: spring physics

Intuition.

Pull open a kitchen drawer with a mechanical soft close hinge and let go halfway. It doesn't freeze. It doesn't snap back to your hand's exact velocity, frame for frame, in a way you scripted. It just. finishes, on its own terms, according to the physics of the hinge, how strong the spring is, how much friction is in the mechanism, how heavy the drawer is. Now imagine the same drawer, but instead a person offstage is manually pulling a rope on a fixed timer: "in exactly 300 milliseconds, the drawer will be closed, following this exact speed profile." If you nudge the drawer while the rope puller is mid pull, the rope puller doesn't adapt, they either yank it to match the schedule or the whole illusion breaks.

That's the entire difference between a tween and a spring, and once you feel it you can't unfeel it. A tween, the kind of animation you built in L2 with a duration and a curve, is the rope puller. It is choreography: "travel this exact path, in this exact time, no matter what." A spring is the hinge. It doesn't know or care about duration. It knows three things about itself, how strongly it's pulled toward its target, how much it resists that pull, and how heavy it is, and it simulates, frame by frame, where that leaves it right now. Interrupt a spring and it doesn't stutter or restart; it just recalculates from wherever it currently is, carrying its current velocity forward, the same way a real hinge would if you grabbed the drawer mid close and shoved it further. This is the physical honesty that makes spring driven interfaces feel alive under your hand instead of performed at you.

You already have working intuition for springs from real life, you just haven't named it in these terms. A heavy fire door is high mass, low stiffness, it takes real effort to get moving and glides shut slowly. A screen door spring is low mass, high stiffness, low damping, light, snappy, and it bounces a couple of times before it catches. A well oiled soft close drawer is high damping, it's pulled toward closed quite firmly, but the friction is tuned so it glides to a stop without any bounce at all. Interface springs are those same three knobs, wired to x, y, scale, or opacity instead of a piece of hardware.

What's actually happening.

A spring animation is not "a curve that happens to overshoot." It's a small physics simulation that runs every frame, and it is defined by exactly three numbers, borrowed directly from real world spring mass systems:
Stiffness, how hard the spring pulls the element toward its target. Higher stiffness means a stronger pull, which means the element reaches its target faster and with more urgency. Low stiffness feels lazy and slow to commit; high stiffness feels eager and immediate.
Damping, the friction that resists the spring's motion. Low damping lets the element overshoot the target and oscillate back and forth a few times before settling (bouncy, springy, playful). High damping absorbs that energy and lets the element glide to a stop with little or no overshoot (calm, controlled, premium feeling). At the extreme, "critically damped" is the exact damping value where the element reaches the target as fast as possible with zero overshoot, no bounce, no lingering wobble.
Mass, how heavy the element feels. Higher mass means more inertia: it takes longer to get moving and longer to stop, for the same stiffness and damping. Lower mass feels light and responsive.

Crucially, a spring has no duration property. You don't tell it how long to take, you tell it what it's made of, and the simulation runs until it settles (or until you interrupt it, or until it's judged "close enough" to target and stops computing frames to save work). This is precisely why springs handle interruption so gracefully where tweens don't: a tween is a scripted timeline being played back, so redirecting it mid flight means throwing away the schedule and starting a new one, which is exactly why apps that abruptly cancel a tween produce a visible "snap." A spring is a live simulation with a current position and a current velocity at every instant; change its target mid flight and the next frame simply computes a new pull toward the new target, using the velocity the object already had. Nothing resets. This is the physical continuity that Emil Kowalski's animation theory material and devouringdetails.com's "simulating physics" principle both point at directly, it's the mechanism, not a metaphor.

Here's the same idea in CSS, which does not have true physics based springs but does let you fake the feel of one with a tuned that overshoots and settles:

That curve has a control point above, which is what produces the overshoot then settle bounce. It can look spring like in isolation. But it is still a duration based tween underneath, 450ms, fixed, scripted, and it will not gracefully absorb an interruption. If the user re triggers to toggle off while it's mid overshoot, the transition restarts from the current computed value, which is better than nothing, but it does not carry real velocity, CSS transitions don't model velocity at all, they just re run the timing function from wherever the property currently sits. That's a meaningfully different (and lesser) kind of continuity than a true spring.

For a true spring simulation in the browser, you reach for the Motion library (the npm package motion, imported as in React, this is the library formerly known as Framer Motion). Motion's transition is a real physics simulation with exactly the three parameters above:

Change isOpen rapidly, open, close, open again, faster than the animation can finish, and the panel never stutters or jumps. Each new animate target is handed to the same running simulation, which picks up the panel's current position and current velocity and simply redirects. That's the whole trick, and it's not a special case Motion had to code for separately; it's a property that falls out of using real physics instead of a scripted timeline.

Motion also exposes two convenience parameters worth knowing because they're the ones you'll reach for most in practice:
bounce (0 to 1), a friendlier stand in for damping when you just want "how much bounce" without doing the stiffness/damping math yourself. is critically damped (no overshoot); higher values bounce more.
duration, yes, Motion's spring type can accept an approximate duration alongside bounce, computing stiffness/damping to roughly hit that duration. This is a convenience, not a contradiction of "springs have no duration", under the hood it's still solving for stiffness and damping, it's just giving you a friendlier dial. Prefer stiffness/damping/mass directly when you want precise control; reach for bounce/duration when you're aiming for a rough feel quickly.

One quiet mechanical detail worth understanding: because a spring settles asymptotically (it approaches the target and, mathematically, never perfectly reaches it, it just gets closer and closer forever), every real spring implementation defines a "rest" or "settled" threshold, a tiny distance and velocity below which the simulation snaps to the exact target and stops running. Motion handles this internally. When you build your own tiny spring loop later in this lesson, you'll need to make that decision yourself.

Verify against current Motion/CSS docs, spring parameter defaults and the exact bounce/duration interplay are the kind of thing that shifts between minor versions; treat the numbers above as conceptually correct, not gospel.

The workflow (copy this).

This is the repeatable process for deciding "spring or curve?" and then tuning whichever you pick until it feels right, rather than guessing and hoping.

Step 1, Ask what kind of motion this is. Is the element's destination fixed and known in advance, and does this exact motion need to look identical every single time it plays (a toast entering, a modal appearing, a page transition)? That's tween territory, reach for a tuned and a duration, the way you did in L2. Is the element's destination going to change while it's mid motion, because the user is dragging it, because a re trigger can interrupt it, because it needs to feel like it's physically connected to a gesture (a drawer, a bottom sheet, a draggable card, anything that follows a finger or can be flicked)? That's spring territory.

Step 2, If it's a spring, start from a named preset, not from zero. Guessing stiffness/damping/mass numbers cold wastes time. Start from one of these three archetypes and adjust from there:

Step 3, Tune one parameter at a time, and always tune damping relative to stiffness, not in isolation. Raise stiffness first until the speed feels right, how urgently it commits. Then raise or lower damping until the settle feels right, bouncy and alive, or calm and controlled. Only reach for mass last, and rarely; it's the one parameter that changes the whole character (heavy vs. light) rather than just adjusting speed or bounce, so treat it as a deliberate choice, not a tuning knob you nudge by five.

Step 4, Test the interruption case, not just the happy path. Trigger the animation, then re trigger it (or reverse it) before it finishes. If it stutters, snaps, or visibly restarts, you're either not actually using a spring, or you're keying/remounting the element in a way that resets it (a common React mistake, changing a component's key mid animation destroys and recreates it, which throws away the spring's live state no matter how well tuned your numbers are).

Step 5, Compare against a tween of similar duration, side by side. This is the taste building move this whole lesson is built around: build the same transition both ways and trigger them next to each other. You'll feel the tween is more predictable and precise, always the same, every time, which is exactly right for things like a modal that should look identical on open number 1 and open number 500. You'll feel the spring is more alive and responsive, different slightly depending on where it started, connected to input, forgiving of interruption. Neither is "better" in general. The judgment is knowing which one this particular moment calls for.

Produce the artifact.

Build a side by side "eased vs. spring" demo: the same panel, animated two ways, triggered from the same button, with live sliders on the spring version for stiffness, damping, and mass. This becomes your tuning bench for the rest of this ladder, the presets you land on here are the ones you'll promote to named tokens in L10.

Full working React component using Motion:

Supporting CSS, keep it to transform/opacity so both lanes stay compositor friendly, per L3:

Once the sliders work, do the interruption test that the workflow above calls for: click "Open" then immediately click it again before the spring settles. Watch the spring lane redirect smoothly mid flight while carrying its velocity, then imagine (or actually build) the same rapid double click against the eased lane and notice the tween restarting its schedule instead of continuing physically. That felt difference, produced by your own code, is the actual lesson.

If you want to go one step further and earn the physics rather than only consuming Motion's implementation of it, build the loop yourself once in plain JavaScript, this is the same simulation Motion runs, made visible:

Wire that into a requestAnimationFrame loop writing to a on a DOM node, and you have a spring with zero dependencies. You won't ship this, Motion's implementation is more robust and handles edge cases like variable frame timing more carefully, but building it once is how "stiffness pulls, damping resists, mass resists acceleration" stops being a sentence you memorized and becomes something you can see in eleven lines of arithmetic.

Pitfalls.

Treating "spring" as a synonym for "bouncy." A critically damped or over damped spring has zero overshoot, it can look exactly like a very well tuned ease out curve. The point of a spring is not that it bounces; it's that it's a physics simulation with real velocity, which makes it interruptible. Plenty of correct spring uses should show no bounce at all.

Reaching for a spring on something that should be perfectly repeatable. A brand's signature modal entrance animation, a design system's standard toast, anything where "identical every time" is a feature, a spring's settle time can vary slightly based on starting conditions (e.g., interrupted mid animation from different positions), where a tween is deterministic by construction. If exact repeatability matters more than physical feel, use a curve.

Tuning damping without reference to stiffness. Damping is only meaningful relative to stiffness (and mass), is heavily overdamped at but noticeably underdamped at. If your spring feels wrong, don't just crank damping up in isolation; check what stiffness it's paired with first.

Faking a spring in CSS and expecting spring behavior. The overshooting example earlier in this lesson looks spring like in a single, uninterrupted play. It is still a fixed duration tween with no real velocity model, so it will not gracefully absorb interruption the way a true spring transition does. Use the CSS overshoot trick for cheap, simple, uninterruptible flourishes; use a real spring (Motion, or your own simulator) anywhere interruption or gesture following matters.

Breaking the spring's continuity with React keys or remounts. If a motion.div unmounts and remounts (commonly because its key prop changed, or a parent conditionally renders it with instead of animating its own properties), the spring's internal position/velocity state is destroyed and it restarts from scratch on the next mount, no amount of correct stiffness/damping/mass tuning survives that. Keep the element mounted and animate its properties, or use AnimatePresence (covered in L5) when you genuinely need mount/unmount driven exit animation.

Using default parameters and assuming they're right for the moment. A library default spring is tuned to be generically pleasant, not to be your drawer, your toast, your button. The whole point of the L4 bench is that stiffness/damping/mass are levers you pull deliberately based on what the element is and what it's for, a heavy modal and a tiny checkbox should not share the same spring.

Forgetting mass exists. Most tuning sessions live entirely in stiffness and damping and leave mass at forever. That's fine most of the time, but when something should feel genuinely heavy, a large surface, a weighty physical object metaphor, raising mass (rather than just lowering stiffness) produces a distinctly different, more convincing kind of sluggishness, because it changes acceleration itself rather than just the pull strength.

Terms used.

spring, Physics based motion that pulls an element toward its target like a real spring, with no fixed duration; settles when the physics say so and absorbs interruptions gracefully.

stiffness, The spring parameter for how strongly the element is pulled toward its target; higher stiffness means faster, snappier motion.

damping, The spring parameter for friction/resistance; low damping overshoots and bounces, high damping glides in and settles without oscillation.

mass, The spring parameter for how heavy the object feels; more mass makes motion more sluggish and weighty.

tween, Duration based animation that scripts a fixed journey from A to B along an easing curve; precise and repeatable, but restarts jarringly if interrupted mid flight.

critically damped, The exact damping value, for a given stiffness and mass, at which a spring reaches its target as fast as possible with zero overshoot.

settle / rest threshold, The small position and velocity tolerance below which a spring simulation is considered "arrived" and stops computing further frames, since it approaches its target asymptotically and never mathematically reaches it.

velocity handoff, Carrying an object's current velocity into a new phase of motion (e.g., from a drag gesture into a spring's release animation) so there's no discontinuity; springs are what make this possible, and it's explored in full at L8.

interruptibility, The ability of an animation to redirect gracefully from its current position and velocity when re triggered mid flight, instead of snapping or restarting; the core practical payoff of using a spring.

Motion (library), The production React animation library formerly called Framer Motion, npm package motion, imported from; provides the real spring physics transition used throughout this lesson.

Going deeper.

Emil Kowalski's animations.dev covers spring animations directly inside its Module 1 (Animation Theory), positioning springs against duration based easing as a taste decision, not just a technical one, it's the closest thing to a canonical treatment of exactly the judgment call this lesson is built around, and it's worth watching after you've built the artifact above so you can compare your own conclusions against his.

devouringdetails.com's "Simulating physics" principle is the broader design language version of this lesson, real, inspectable React components demonstrating physical motion (including spring driven ones) across many different interaction types, useful once you want to see stiffness/damping/mass judgment applied to drag, scroll, and gesture cases beyond the simple panel built here.

interfacecraft.dev is the right place to keep developing the taste side of this decision over time, when a spring genuinely serves the product versus when it's reflexive polish, as part of the lifelong practice this whole guide builds toward at L10.

For the conceptual, non implementation side of why physical, natural feeling motion matters to users in the first place, perceived performance, feedback, the psychology of motion principles, see the sibling guide interaction design. That guide is the design theory companion to this one: it teaches the concepts, this guide teaches the hands. Don't expect it to cover stiffness/damping/mass in code; that's this lesson's job.

Next: L05, Motion (Framer Motion), The Production Tool, where the spring transitions built here get put to work inside AnimatePresence, layout animation, and real drag gestures. For the CSS fundamentals this lesson assumed you already have, see L03, CSS as Your First Motion Tool. For the full climb, see./concepts.md./rubric.md, and./dictionary.md.


Part 8. Motion Production Tool.

Motion (Framer Motion), The Production Tool.
Motion is the library you'll reach for in real React apps, this rung takes you past the docs demo into variants, AnimatePresence, layout animations, and gestures.

Tier: Intermediate Lesson handle: motion production tool

Intuition.

Picture two ways of moving a couch. The CSS way is you and one friend, each holding a corner, executing a rehearsed plan: "on three, you lift your end 40cm while I shift mine sideways 20cm, and we both do it in 300ms." That works great as long as the couch already exists in the room and nobody changes their mind mid lift. But real moving days are messier than that. Sometimes the couch needs to leave the room entirely, and somebody has to hold the door and walk it out, because if you just let go of it, it doesn't gracefully exit, it vanishes mid air. Sometimes the couch needs to slide from the living room to the bedroom, and you'd rather it visibly travel the hallway than teleport. Sometimes six people are moving six pieces of furniture and you want them to look like a coordinated crew, not six people acting independently. And sometimes someone is dragging the couch by hand and it needs to follow their grip, then keep sliding a little on its own momentum when they let go.

CSS transitions and keyframes are the rehearsed two person lift: precise, cheap, and excellent for a huge amount of UI motion (which is exactly what you built in the CSS rung). But they run out of hands for the "moving day" problems. This is where Motion, the library formerly known as Framer Motion, earns its keep. It's not a fancier way to do what CSS already does; it's the crew that solves problems CSS structurally can't: animating something as it leaves the DOM, morphing an element between two different positions or even two different components, choreographing many elements as one gesture, and wiring real finger drag physics into a spring. This lesson is about the second day with Motion, after you've seen the five minute docs demo where a div fades in, where the real, slightly gnarly problems live: exit timing, key mistakes, layout animations that jump instead of glide, gestures that need to hand off velocity to a spring. That second day is where you actually become dangerous with this tool.

What's actually happening.

The package. The library used to be called Framer Motion, shipped as. It has since been renamed simply Motion, published on npm as the package motion, with the React bindings imported from. If you see in old tutorials, mentally translate it, the concepts transfer almost 1:1, but always double check import paths and exact prop names against the current Motion docs before you ship, since library APIs shift over time and this lesson favors being conceptually correct over pinning an exact version's signature.

The core primitive: a motion element. Any HTML tag gets a motion. prefixed twin, motion.div, motion.li, motion.button, that accepts extra animation props on top of the normal ones. The mental model: instead of imperatively saying "animate from X to Y," you declaratively say "here is what I should look like," and Motion figures out how to get there.
initial, the state before the first animation (skip it with if you don't want an entrance animation, e.g. on first mount of a persistent element).
animate, the state Motion animates to. Change the value of animate (say, because a prop or piece of state changed) and Motion automatically animates from wherever it currently is to the new target, no manual diffing.
transition, how it gets there: duration + easing for a tween, or with stiffness / damping / mass for a spring (see the spring physics rung, same three real parameters, now wired through Motion instead of hand rolled).

That much is the docs demo. The rest of this lesson is what happens once you need more than one element to move together, once elements need to leave, once position changes across renders, and once a human's finger is involved.

Variants, choreographing a group by name. Give related elements a variants object with named states instead of hardcoding initial/animate on each one, then drive the whole group from the parent.

Two things make this more than syntactic sugar. First, children automatically inherit the named state from their nearest motion ancestor that declares animate, you never tell each to go to, the parent's propagates down. Second, staggerChildren on the parent's transition automatically offsets each child's start time, which is the orchestration/stagger technique from the choreography rung, now free instead of hand timed.

AnimatePresence, the thing CSS genuinely cannot do. In plain React, when a component is removed from the tree, React unmounts it immediately, there is no built in hook for "let this finish an exit animation, then actually leave." AnimatePresence solves exactly that: it keeps a departing child mounted in the DOM until its exit animation completes, then removes it.

The rules that trip people up on day two, every one of them load bearing:
Every direct child of AnimatePresence needs a stable, unique key. Motion tracks presence by key, if the key changes (or is missing/duplicated), Motion can't tell "this is the same element updating" from "the old one left and a new one arrived," and your exit animation either never fires or fires on the wrong element.
The child must be conditionally rendered, not conditionally styled. is correct; toggling on an always rendered element bypasses AnimatePresence entirely, there's nothing for it to detect leaving.
AnimatePresence must already be rendered when the child that might exit is rendered. You can't wrap AnimatePresence around a component only at the moment it's about to disappear; it needs to have been watching that key the whole time.
For animating a list of exits, add (verify the exact prop name against current docs) so that departing siblings don't shove the remaining ones around instantly, the remaining items reflow smoothly instead of jumping the moment one leaves.

AnimatePresence holds a departing element in ExitAnimating until its exit finishes, a state plain React unmounting has no room for.

The layout prop, automatic FLIP, for free. Any motion element with layout on it will smoothly animate whenever its position or size changes for any reason, a reorder, a sibling being added or removed, a CSS class changing its width, a flex container reflowing. Motion does this by measuring before and after (the "FLIP" technique, First, Last, Invert, Play, under the hood) and animating the transform delta, so it stays cheap and compositor friendly even though the property that "changed" might have been width or top.

Add that one prop to every item in a reorderable list and drag reordering, filtering, or insertion/removal all animate automatically, no manual position math.

Shared layout animation, morphing between two places. When an element needs to appear to travel from one part of the UI to a visually different one (a card that expands into a detail view, a thumbnail that becomes a hero image), give both the "before" and "after" element the same layoutId. Motion treats them as one continuous element and animates the visual properties between the two.

This is the mechanism behind the Family Drawer's resizing surface and behind the iOS Dynamic Island's shape shifting, a shared layoutId gives you a genuine morph instead of a cross fade. You'll rebuild one of these end to end in the "Rebuilding the Greats" rung; here, know the primitive.

Gestures and drag. Motion elements accept gesture props directly, no separate event wiring:
whileHover / whileTap are declarative states applied only while the gesture is active, no onMouseEnter/onMouseLeave bookkeeping.
constrains dragging to one axis ( allows both); dragConstraints bounds how far it can travel; dragElastic controls how much it resists past the constraint (0 = rigid stop, 1 = follows the finger fully past the edge).
onDragEnd hands you info.offset (distance dragged) and, critically, info.velocity (how fast it was moving at release), this is exactly the number you feed into deciding "should this drawer finish closing or snap back," and it's the seed of the velocity handoff technique you'll harden in the "Good vs Great" rung.

The workflow (copy this).

A repeatable sequence for building any real Motion component, in the order that avoids most of the day two pain:
Build the static version first, with real DOM structure. No animation props at all. Get the layout, keys, and conditional rendering correct as plain React. Most Motion bugs are actually React bugs (missing/unstable keys, conditional rendering done wrong) wearing an animation costume.
Add initial/animate/transition to the elements that enter. Pick a duration and easing (or spring) deliberately, per the easing and spring physics rungs, don't paste a random preset.
Wrap anything that needs to leave in AnimatePresence, and add exit. Immediately check: does every child have a stable unique key? Is the child conditionally rendered (not conditionally hidden)? Is AnimatePresence mounted before the exit could ever happen?
Add layout to elements whose position/size can change (reorder, filter, insert/remove) and verify it doesn't fight any CSS you have that also affects size/position, layout animation and, say, a CSS on the same element will visibly fight each other; keep CSS transitions off properties Motion is also animating.
If two states of "the same thing" appear in different places, give them a shared layoutId instead of two independent animations, so it reads as one object morphing rather than two.
Wire gestures last, once the base motion feels right: whileHover/whileTap for cheap affordance, drag + onDragEnd with info.velocity for anything dismissible.
Interrupt it on purpose before calling it done. Trigger the animation, then immediately re trigger or reverse it mid flight. Does it redirect smoothly or does it visibly reset/flicker? (Full interruptibility hardening is the "Good vs Great" rung, but catching an ugly one now saves you a rebuild later.)
Check the current Motion docs for anything version sensitive, prop names like mode on AnimatePresence, or spring defaults, before shipping the signature you half remember.

Produce the artifact.

Build two components: an animated list with add / remove / reorder, and a draggable spring drawer. Together they're your first library grade interactive components, real enough to reuse, and the base you'll polish further in later rungs.

Part 1, the animated list.

What's actually being exercised here: is stable and derived from real identity, never array index (index keys silently break both AnimatePresence and layout, Motion ends up animating the wrong element because React reused the DOM node for a different item). layout on the is what makes shuffling animate every item smoothly to its new position instead of jumping. AnimatePresence with exit is what makes removed items slide out instead of vanishing. And variants + a shared transition keeps enter/exit/reorder all speaking the same spring so the list feels like one coherent object, not three unrelated animations bolted together.

Part 2, the draggable spring drawer.

Notes on the choices that matter: the panel enters and exits via inside AnimatePresence, which is the only reason it slides instead of teleporting off screen when dismissed, a plain conditional render here would just delete the DOM node instantly. The spring  is tuned for "confident, doesn't overshoot", bump damping down if you want it to bounce a bit on open, which is a legitimate taste choice, not a bug. pins the resting position but lets it stretch downward under your finger with resistance, rigid at the top (can't drag it further open), elastic at the bottom (can drag past its resting point, with give). onDragEnd reads both info.offset.y (did you drag far enough) and info.velocity.y (did you flick it, even if you didn't drag far), that's the same "distance OR velocity" logic real bottom sheets use, and it's the seed of the velocity handoff work in the "Good vs Great" rung. on the panel is a real, necessary CSS line, without it, mobile browsers will fight Motion's drag with their own scroll gesture.

Pitfalls.
Index as key in an animated list. looks fine until you add/remove/reorder, React reuses the DOM node by key, so Motion ends up animating "item at position 2" morphing into whatever item is now at position 2, not the item that actually moved or left. Always key by stable identity (an id).
AnimatePresence with no exit prop on the child. Wrapping in AnimatePresence does nothing by itself, it's exit on the motion element that defines what "leaving" looks like. Forgetting exit means the element just disappears instantly, same as without AnimatePresence at all.
Toggling visibility with a style/class instead of unmounting., or a CSS class toggle all bypass presence detection, Motion only knows an element "left" if React actually removes it from the tree.
layout fighting a CSS transition. If an element has both layout and a CSS (or, etc.), you get two systems animating the same property at once, usually producing a stutter or a weird double ease. Keep CSS transitions off any property Motion's layout is also responsible for; let one system own each property.
Nested layout animations without layoutId where you actually want independent behavior. Slapping layout on every element in a deeply nested tree can cause children to animate in confusing, compounding ways as parents resize. Apply layout deliberately to the elements whose position/size actually needs to animate, not everywhere reflexively.
Forgetting AnimatePresence needs to be mounted before the exit triggering condition changes. If you conditionally render versus, the second form never gets a chance to see the "before" state and can't animate an exit, put AnimatePresence outside the condition, the child inside it.
Drag without dragConstraints or without. An unconstrained draggable element can be flung off screen with no way back; and on touch devices, forgetting means the browser's native scroll/zoom gesture competes with Motion's drag handling, producing jittery, half working drags.
Treating whileTap/whileHover as a substitute for real interaction state. They're presentational gesture feedback, not a replacement for actual onClick/onDragEnd logic, don't try to derive application state from them.
Trusting a half remembered prop name. Motion's API has evolved (the becomes motion rename is the biggest example), and exact prop names/defaults do shift between versions. Treat anything you type from memory, especially AnimatePresence mode values or spring defaults, as a hypothesis to verify against the current docs, not a fact.
Skipping the interruption test. A component that only works when triggered once, cleanly, and left alone isn't done, re trigger it mid animation before you consider it finished (full hardening is the "Good vs Great" rung, but even a quick manual check here catches embarrassing resets).

Terms used.

Motion (library), the production React animation library formerly called Framer Motion; npm package motion, imported from; provides variants, AnimatePresence, layout animation, and gestures.

variants, named animation states defined on a Motion element that let a parent choreograph its children by name, so a whole group animates as one coordinated gesture.

AnimatePresence, a Motion component that keeps an element mounted long enough to play its exit animation, solving React's inability to animate a component as it unmounts.

layout animation, Motion's automatic animation of an element's position/size change (via the FLIP technique) whenever its layout shifts for any reason, triggered by the layout prop.

shared layout animation, a layout animation across two elements sharing the same layoutId, making one appear to morph into the other, as in the Family Drawer or Dynamic Island.

stagger / staggerChildren, offsetting each child's animation start by a fixed delay so a group enters as a sequence rather than all at once.

spring (in Motion), a value; physics based motion with no fixed duration, as covered in the spring physics rung.

gesture props, Motion's declarative gesture API (whileHover, whileTap, drag, onDragEnd) that applies animated states while a gesture is active, without manual event wiring.

velocity (drag), the speed and direction an element was moving at the moment a drag gesture ends, available as info.velocity in onDragEnd, used to decide dismiss vs snap back behavior.

FLIP, First, Last, Invert, Play: the technique Motion's layout prop uses under the hood to animate position/size changes cheaply by measuring before/after and animating a transform delta.

Going deeper.

This rung is exactly the territory of animations.dev's Module 3 (Motion / Framer Motion, beyond the happy path), Emil Kowalski's course walks through rebuilding real premium interactions (the Family Drawer, the Dynamic Island, a navigation menu, SVG animations) with this same library, which is the natural next step after this lesson: animations.dev.

For the choreography and gesture judgment that sits on top of the mechanics taught here, inferring intent from a drag, keeping gestures contained and legible, simulating physics, devouringdetails.com is the canonical reference, with downloadable production React components built on exactly this stack: devouringdetails.com.

For the deeper discipline of taste and craft as practice behind why any of this is worth doing well, see interfacecraft.dev: interfacecraft.dev.

This guide is the maker's companion to the sibling study guide interaction design, that guide covers the theory: feedback, states, affordances, the four part anatomy of a microinteraction, perceived performance, optimistic UI. This lesson deliberately doesn't re teach any of that; it assumes you know what a good microinteraction should feel like and focuses purely on the how, the real Motion code that builds it. Read interaction design for the "why," come back here for the "with what."

From here, the ladder continues into microinteractions choreography, where the list and drawer you just built get pushed to a much higher polish through stagger and intent reading, and eventually into rebuilding the greats, where you'll use the shared layoutId technique from this lesson to reconstruct a real morphing interaction like the Dynamic Island from scratch.


Part 9. Microinteractions Choreography.

Micro interactions & Choreography.
A great micro interaction is many small decisions choreographed into one felt moment, this rung is about staggering, orchestration, and finishing one interaction to a high polish.

Tier: Intermediate Lesson handle: microinteractions choreography

Intuition.

Picture a card dealer fanning a deck across a table. Every card follows the same physical law, gravity, friction, the flick of the wrist, but the dealer doesn't drop all fifty two at once. Each card leaves a beat after the last, so your eye can follow the whole gesture as one motion instead of a mess of falling paper. That half second of offset is the entire difference between "a deck of cards fell" and "a dealer fanned the deck." Nothing about the individual card motion changed. What changed is the timing relationship between the cards, and that relationship is choreography.

Now picture the opposite: you tap a "like" button and five things need to happen, the heart icon fills in, a burst of particles flies outward, a counter increments, a tooltip fades, maybe a haptic buzzes on mobile. If you fire all five as a single Promise.all of simultaneous animations, you get a flinch, a mechanical "pop" where the interface visibly did five things at exactly the same instant, and a flinch reads as a glitch, not a gift. If you instead let the fill lead, the burst follow ten milliseconds later, and the counter increment settle in last, you get something that reads as considered, like the interface has an internal sense of sequence, cause, and effect. This is a micro interaction with choreography, and it's the difference between a button that flashes and a button you want to press again.

This rung is not about learning new motion primitives, you already have easing (L2), CSS (L3), springs (L4), and Motion's toolbox (L5). This rung is about composition: taking those primitives and arranging them in time and space so a cluster of small motions reads as one authored moment. It's also about listening, reading the user's gesture (direction, speed, where their attention is) so the choreography responds to intent rather than just replaying a fixed script. And critically, it's about finishing, most engineers ship a micro interaction the moment it "basically works." This rung asks you to keep going past that point, into the territory devouringdetails.com calls motion choreography and inferring intent, until the one interaction you're building would survive scrutiny from a design engineer at a top product studio.

What's actually happening.

The anatomy of a micro interaction, revisited for making.

The interaction design guide's microinteraction anatomy rung teaches the four part conceptual model: trigger, rules, feedback, loops/modes. That's the design lens, what the interaction is supposed to communicate. This lesson is the maker's lens on the same object: given that four part shape, what are the actual timing decisions, in milliseconds, that make the feedback phase feel crafted instead of assembled? If you haven't read that guide's rung, it's worth doing so as the conceptual scaffolding underneath everything below, this lesson deliberately does not re teach it.

From the maker's chair, a micro interaction decomposes into a timeline you control at the level of individual elements:
Anticipation, a tiny pre motion that primes the eye before the main event (a button that compresses 2px before it triggers its real animation).
The primary motion, the thing that's actually communicating the state change (the fill, the reveal, the transform).
Secondary motions, everything riding along with the primary motion (particles, counters, glows, shadows).
The settle, how everything comes to rest; whether it overshoots and springs back, or eases to a calm stop.

Each of those four phases can, and usually should, be offset from its neighbors by a small amount of time. That offsetting is orchestration, and the specific technique of applying a small, uniform (or curved) delay across a set of elements is staggering.

Orchestration and stagger: the actual numbers.

The number that matters most in this whole lesson is small: 20, 80ms. Below roughly 20ms, a stagger is imperceptible, your eye fuses it back into "simultaneous." Above roughly 100, 120ms per element, a group animation starts to feel slow and deliberate rather than snappy, and if you have more than eight or ten elements, the last one lags noticeably behind the first. The sweet spot most shipped products land in is 30, 50ms per element, which is fast enough to feel like one gesture and slow enough for the eye to register the sequence.

Here's the same list entrance choreography in three forms, plain CSS with a stagger baked into, and Motion's two idiomatic ways of expressing the same thing.

Pure CSS stagger (no JS needed if the list is static or server rendered):

For a variable length list you'd generate the delays with a preprocessor or inline style attribute, $ i 40 ms, rather than hand writing rules per index.

Motion, variants with staggerChildren, this is the idiomatic way to express the exact same choreography declaratively, and it's the one you'll reach for most in production React:

The parent declares staggerChildren; every motion.li that opts into the itemVariants name inherits the offset automatically, you never hand compute a delay per index. This is the real payoff of variants from L5: they're not just about sharing a state name, they're an orchestration mechanism.

Manual stagger with transition.delay, useful when the elements aren't uniform children of one variants tree (e.g., a heterogeneous toast stack):

Note the asymmetry: the entrance is staggered and spring driven (it should feel alive, arriving one after another), but the exit is a fast, un staggered tween (, no delay), when something leaves, it should get out of the way immediately, not linger through a considerate offset. This asymmetry, expressive entrances, brisk exits, is one of the most reliable taste rules in the whole craft, straight from animations.dev's theory module, and it applies as much to choreography as it does to a single element.

Direction matters: staggering from the point of origin.

A subtler move: the order of the stagger should usually follow the spatial or causal origin of the action, not just DOM order. If a user taps a "select all" checkbox at the top of a list, staggering top to bottom feels natural, the wave propagates away from the trigger. If they tap a floating action button at the bottom right and a menu of options fans out above it, the items closest to the button should animate first, with the stagger radiating outward and upward. Getting this backwards, animating the item farthest from the actual tap first, is a common, subtle way choreography reads as "off" even though every individual easing curve is correct.

Inferring intent: reading the gesture, not just the event.

A discrete click is an event: it happened or it didn't. A drag, a scroll, or a hover carries much more, direction, velocity, and trajectory, and devouringdetails.com's "inferring intent" principle is about using that richer signal instead of throwing it away. The clearest example is a swipeable card (think a dismiss to archive email row): rather than waiting for the drag to end and then deciding "was that a dismiss or not," you let the in progress drag position continuously predict the outcome and preview it.

Two intent signals are read here, not one: info.offset.x (how far they've dragged, did they mean to commit) and info.velocity.x (how fast they're moving, a fast short flick should dismiss even if the offset threshold wasn't fully reached, the way a real flick of a card off a table doesn't need to travel far to register). The background tint interpolation is the choreography layer: it doesn't wait for a decision, it leans toward the predicted outcome continuously, so the user feels the interface understanding them mid gesture rather than judging them after the fact. useTransform mapping one motion value to several derived values (opacity, color) so many things read from a single gesture is itself a small piece of choreography, one input driving a coordinated ensemble of outputs. (Verify current useTransform / animate call signatures against the current Motion docs, this is a version sensitive corner of the API.)

Contained gestures: legible and reversible.

A gesture is contained when the user can always feel where they are inside it and can back out cleanly. The above is doing real work: it means the card can be dragged past its natural resting bounds but with resistance, like a rubber band, so the user gets continuous feedback that they're pulling against something rather than the element either being rigidly locked or flying free. Compare this to a naive implementation with no elastic constraint and no return spring on release, the user drags, releases short of the threshold, and the card just stays wherever it was left, disconnected from any "home" state. That's an uncontained gesture: it doesn't communicate its own rules.

The contained gesture checklist worth internalizing:
There's always a legible "home" position the element returns to if the gesture doesn't complete.
The further you drag, the more resistance you should feel (elastic/rubber banding), or a clear boundary.
Releasing mid gesture never leaves the UI in an ambiguous, un styled, in between state.
The visual feedback (tint, scale, blur) during the gesture previews the outcome, so committing never feels like a surprise.

Choreographing a compound moment: the "add to cart" burst as a worked example.

Let's build the full anatomy of one finished micro interaction end to end, since that's literally this rung's artifact. The brief: tapping "Add to cart" should (1) give an immediate anticipatory press, (2) show the primary confirmation (a checkmark morph), (3) launch secondary particles that arc toward a cart icon, (4) increment the cart badge count in sync with the particles' arrival, and (5) settle everything back to rest, all choreographed, not simultaneous.

The particle burst itself is a small staggered ensemble launched from the button's screen position toward the cart icon's screen position, each particle offset by a few milliseconds and given slightly randomized arc parameters so they don't read as identical clones moving in lockstep (real confetti isn't uniform):

Notice the times array, it's what lets a single animate call describe a curved path (out and up, then arcing down into the cart) with a keyframe array instead of a straight line, which is what makes the particles read as thrown rather than teleported. And the badge count increment should itself be delayed to land right as the first particle arrives, usually roughly, so the number ticking up feels like a consequence of the particles landing, not an unrelated simultaneous event. That causal sequencing, button press, then confirm, then particles, then count, then settle, each phase reading a beat after the last, is choreography in miniature, and it is the entire subject of this lesson.

CSS only choreography for when you don't have Motion.

Not every project has React or a JS animation library available, and a huge amount of real choreography ships in pure CSS using custom properties to parameterize the stagger:

This pattern is worth memorizing, it's the CSS native equivalent of staggerChildren and it works with zero JavaScript, which matters for choreography that needs to survive on the very first paint before any hydration has happened.

The workflow (copy this).

A repeatable process for taking one micro interaction from "it basically works" to "finished":
Storyboard the phases on paper (or in a comment) before writing code. List every element that moves and, for each, its trigger, its role (primary or secondary), and roughly when it should start relative to t=0. This forces the choreography decision to be explicit instead of accidental.
Build the primary motion first, alone, with no secondary elements. Get the one thing that actually communicates the state change feeling right in isolation, correct easing (L2), correct property (L3), spring or tween as appropriate (L4).
Add secondary elements one at a time, each with an explicit offset from the primary. Don't add them all at once, you won't be able to tell which offset is wrong. Start with everything at to see the "flinch," then introduce staggering until it dissolves into a sequence.
Tune stagger amount by feel, in the 20, 80ms band, then commit to a number and reuse it. Don't leave it as an arbitrary decision per component, this number is a candidate for your L10 motion tokens.
Check direction. Does the stagger radiate from the trigger's spatial or causal origin? If the interaction was triggered from a specific point (a click, a drag release position), order the sequence outward from there, not from arbitrary DOM order.
Make the exit brisk and un staggered (or lightly reverse staggered) even if the entrance is elaborate. Entrances earn patience; exits should get out of the way.
If the interaction involves a gesture, read velocity and direction, not just the end state. Preview the outcome continuously during the gesture (tint, scale, position) so the user isn't surprised by the resolution.
Verify containment. Drag it and let go early. Drag it and let go late. Does it always resolve to a legible, intentional state? Never leave it stranded mid gesture.
Settle deliberately. Decide, on purpose, whether the final state should overshoot and settle (springy, playful) or ease in and stop (calm, precise), and make sure every element in the ensemble resolves to a stable rest state, not a jittering one.
Test at real speed, then test slow. Trigger it repeatedly at normal human speed to check it feels right, then screen record and scrub at 0.25x (the L1 habit) to check every phase is doing what you intended and nothing is fighting anything else.
Respect even at this micro scale, a reduced path should keep the state communicating feedback (the checkmark, the count updating) while dropping the large sweeping motion (the particle arcs). This is previewed here; the full accessibility treatment is L9's subject.

Produce the artifact.

Build one micro interaction, polished to a high finish. Pick exactly one of: a notification toast stack, an add to cart burst (the worked example above is a real starting point, not a toy, take it further), or a multi item menu that fans open from a trigger. Do not spread effort across multiple interactions this rung, the whole point is disproportionate care on one moment.

Your finished artifact should demonstrably include:
A full phase breakdown: anticipation becomes primary becomes secondary(s) becomes settle, each phase's timing and easing chosen on purpose, not defaulted.
Orchestrated stagger across at least three elements, tuned into the 20, 80ms band, with the direction of the stagger matching the interaction's spatial or causal origin.
An asymmetric entrance/exit, the entrance may be elaborate and staggered; the exit should be fast and get out of the way.
At least one place where intent is inferred, velocity, direction, or drag distance changing the choreography's outcome or preview, not just a binary trigger/response.
A contained gesture, if your chosen interaction involves dragging or a continuous input, a legible home state, resistance at the edges, and no way to leave the UI stranded.
A deliberate settle, decide and be able to say out loud whether it overshoots or eases to a stop, and why that reads as right for this interaction.
A working fallback, even if minimal.

Ship it as a real, runnable component (a CSS file plus markup, or a React component using Motion), not a video, not a Figma prototype. This is the component you'll return to in L8 and hold to the "good vs great" bar (interruptibility, velocity handoff, robustness under spamming), so build it with real state and real event handlers now, not a scripted one shot demo that only works when triggered exactly once.

Pitfalls.
Simultaneous fire ("the pop"). The single most common mistake: every element in the ensemble starts at. It's technically correct and reads as broken. If more than two things change state at once, that's the default flinch to design out.
Stagger too slow. Over staggering a large list (say 150ms+ per item across twenty items) makes the interface feel sluggish and makes users wait through an animation instead of being served by it. If you have many elements, either cap the total stagger duration (compress the per item delay as count grows) or stagger only the first handful and snap the rest in.
Ignoring the origin point. Staggering strictly by DOM order when the trigger was spatially elsewhere (a FAB at the bottom animating a menu top to bottom) reads as subtly wrong even to viewers who can't say why.
Over staggering the exit. A slow, considerate staggered exit makes dismissal feel like it's dragging its feet. Exits should almost always be faster and less staggered (or not staggered at all) than entrances.
Choreographing without reading the gesture. Building a drag to dismiss that only decides the outcome on dragend, with no continuous preview during the drag, throws away the richest signal you have and makes the resolution feel like a verdict instead of a response.
Uncontained gestures. Letting an element get dragged with no elastic resistance, no bounds, and no guaranteed return to home leaves users unsure whether they "did it right," which erodes trust in every other gesture in your product.
Confusing "more particles" with "more polish." Choreography is about the relationships between a small number of well timed elements, not raw quantity. Six well choreographed particles beat thirty simultaneous ones every time.
Forgetting the settle. Ending an interaction the instant the primary motion completes, with secondary elements still mid flight or springs still oscillating, leaves the UI in a state that never quite finishes, always let every element the ensemble touched come fully to rest before considering the interaction "done."
Treating this rung as "add more animations." The rubric signal for this rung is depth on one interaction, not breadth across many. Resist the urge to build five mediocre choreographed moments instead of one excellent one.

Terms used.

orchestration, Coordinating the timing of multiple animating elements so they move as a considered sequence rather than a simultaneous pop.

stagger, Offsetting the start of each element's animation by a small, consistent amount (typically 20, 80ms) so a group reads as a cascade instead of appearing all at once.

choreography, The overall design of how multiple motions relate in time and space; the discipline separating a crafted micro interaction from an assembled one.

inferring intent, Reading a gesture's direction and velocity, not just its discrete start/end events, to predict and preview what the user means before they finish.

contained gesture, A gesture whose effect stays legible and reversible throughout, with a clear home state and resistance at its bounds, so the user always feels in control.

anticipation, A small pre motion (a compress, a lean) that primes the eye immediately before the main motion of an interaction.

settle, How an interaction comes to rest at the end, whether it overshoots and springs back, or eases calmly to a stop, and the discipline of making sure every element involved reaches a stable final state.

variants (Motion), Named animation states that let a parent component choreograph its children collectively, the mechanism underlying declarative stagger via staggerChildren.

velocity handoff, Passing a gesture's release velocity into the animation that follows it (previewed here via info.velocity.x; the full treatment of interruption proofing this is L8's subject).

Going deeper.
devouringdetails.com, this lesson's most direct source; its principles page on motion choreography and inferring intent are exactly this rung's subject, worked through production React component examples you can pick apart. Its contained gestures principle is the deeper read behind the drag to dismiss section above. If you build only one of this lesson's exercises, cross reference your result against a devouringdetails.com component of the same shape and diff the feel.
animations.dev (Emil Kowalski), Module 4, Good vs Great Animations, covers orchestration and the felt difference between a rushed and a considered sequence; its earlier modules are the grammar (easing, springs) this lesson assumes you already have from L2 and L4. Its walkthroughs of the Family Drawer and Dynamic Island (the subject of L7) are themselves choreography case studies worth watching even before you get there.
interfacecraft.dev, useful here less for technique and more for the discipline of finishing: its framing of taste and craft as discipline is the mindset behind this rung's instruction to polish one interaction disproportionately rather than build five average ones.
Sibling guide, interaction design: this is the design theory companion to everything in this lesson. Its own micro interaction rung teaches the four part anatomy (trigger, rules, feedback, loops/modes) conceptually, read it if you want the "why" underneath the timing decisions made here, but this lesson deliberately doesn't restate those concepts, only builds on top of them.
Within this guide: revisit L2, Easing & Timing and L4, Spring Physics & Natural Motion for the primitives this lesson composes; continue to L7, Rebuilding the Greats to see choreography at the scale of a full premium interaction, and L8, Good vs Great to take the artifact you build here and harden it under interruption and rapid input.
See also./rubric.md./concepts.md, and./dictionary.md for this guide's full ladder and term reference.


Part 10. Rebuilding The Greats.

Rebuilding the Greats.
The fastest way to level up is to reverse engineer premium interactions and rebuild them from scratch, the Family Drawer, the Dynamic Island, a morphing surface.

Tier: Advanced Lesson handle: rebuilding the greats

Intuition.

There's an old habit among musicians that has no real analogue in most engineering disciplines: transcription. A jazz player doesn't get great by reading a book about scales, they get great by putting on a Coltrane record, slowing it down, and picking out every single note until they can play the solo themselves, phrase for phrase. Not "something like it." The actual solo. Only after you can reproduce it exactly do you understand why it works, why that particular note lands a half beat late, why the phrase resolves where it does instead of where you expected.

Interface craft has the same secret door, and almost nobody walks through it. Most engineers, shown a beautiful interaction, the way Apple's Messages app "Family Drawer" of app icons expands and recomputes its own height as you scroll, or the way the iOS Dynamic Island fluidly grows from a pill into a live activity card and back, will admire it for four seconds and move on. A design engineer stops and asks a much more dangerous question: could I build that? Not "something in the spirit of that." That. Pixel for pixel, spring for spring, frame for frame.

This lesson is about walking through that door. Up to this rung you've been assembling a toolkit in isolation, an easing curve here (L2), a spring bench there (L4), a drawer with drag physics (L5), one micro interaction polished to a mirror shine (L6). Rebuilding a real premium interaction is the first time you're forced to use all of it at once, under the harshest possible critic: a reference sitting right next to your build, so any gap between them is immediately, embarrassingly visible. There is nowhere to hide sloppy timing. There is nowhere to hide a spring that's slightly too bouncy. The reference doesn't lie, and neither does the side by side comparison.

The payoff is disproportionate to the effort. You will learn more about layout animation from one obsessive week rebuilding the Family Drawer than from a month of tutorials, because tutorials teach you the API surface and rebuilds teach you the decisions, the fact that this is a shared layout animation, not a resize; the fact that the spring is tuned stiffer on the way open than on the way closed; the fact that the content doesn't just appear, it cross fades against the surface's own resize so nothing ever looks like it's "popping" into a bigger box. Nobody writes that down in a blog post. You only find it by chasing the gap.

This is also, not coincidentally, the exact spine of Emil Kowalski's animations.dev course, Family Drawer, Dynamic Island, Navigation Menu, SVG animations, rebuilt live, from scratch, in front of you. That's not an accident of curriculum design. It's the fastest teaching method anyone in this field has found, and this lesson teaches you to run it yourself, on any interaction you want, for the rest of your career.

What's actually happening.

Before you write a line of code, you need to understand what a "rebuild" actually decomposes into, because "rebuild the Dynamic Island" is not a task, it's a bundle of five or six separable tasks, and conflating them is why most attempted rebuilds stall out. Every premium interaction worth rebuilding is a composition of mechanisms you already have names for from earlier rungs. The craft here is the deconstruction: watching the reference and correctly assigning each visible behavior to the mechanism that produces it.

Mechanism 1, the shape is a layout animation, not a resize animation. When the Family Drawer's content changes (say, scrolling reveals a row of app suggestions, and the sheet needs to be taller to fit), the sheet itself changes height. If you reach for height as an animated CSS property, you already know from L3 that you're forcing layout recalculation every frame, and worse, height animations to auto don't even tween correctly in raw CSS, because the browser doesn't know the "auto" endpoint until the frame it's already at. This is precisely the wall Motion's layout prop exists to climb: it measures the element before and after a DOM/state change, and animates the visual difference using transforms under the hood (the FLIP technique, First, Last, Invert, Play), which means it's compositor cheap regardless of which CSS properties actually changed. The lesson from L5 about layout animation solving problems CSS can't reach is not academic here, it's the load bearing mechanism of the entire rebuild.

Mechanism 2, the motion is spring driven, not duration driven. Watch the Dynamic Island closely, frame by frame if you have to (screen record at 0.25x, you learned this move at L1). It does not snap open in a fixed 300ms. It has a slight overshoot on some transitions and a gentle settle on others, and if you interrupt it (tap something that changes the Island's target shape mid animation), it doesn't restart, it redirects smoothly from wherever it currently is. That's the signature of a spring (L4), not a tween. Your rebuild needs with tuned stiffness/damping, not a duration + ease pair, or it will look correct once and wrong every time a user interrupts it, which, per L8's lesson, is most of the time in real use.

Mechanism 3, cross fade, not pop. The content inside the surface almost never just "appears" the instant the surface finishes resizing. It's independently opacity faded, usually with its own (shorter, offset) timing, layered on top of the shape change. If you skip this and let content simply exist/not exist at full opacity, the resize will look mechanical no matter how good your spring is, because the eye reads the abrupt content pop as a second, disagreeing animation happening at the same time as the smooth shape change. This is choreography from L6: two motions need to agree with each other or the whole thing reads as broken, even if each piece in isolation is well tuned.

Mechanism 4, shared layout identity. The truly hard version of this problem, and the heart of what makes the Family Drawer and Dynamic Island specifically famous rebuild targets, is when an element doesn't just resize, it appears to be the same object moving between two completely different places in the layout, sometimes even different DOM parents. A collapsed pill becomes an expanded card; a list item becomes a detail view. Motion's answer to this is the layoutId prop: give two elements, even ones that exist at completely different points in your component tree, even ones that never coexist because one unmounts as the other mounts, the same layoutId, and Motion will treat them as one continuous object, animating the visual transform between the first element's bounding box and the second's. This is what makes a morph feel like a single surface changing shape instead of one thing disappearing while a different thing appears in a different spot.

Mechanism 5, gesture and velocity, when applicable. If your target has a drag to dismiss or drag to expand behavior (a real bottom sheet, not just the Family Drawer specifically), you're pulling in L5's drag handling and L8's velocity handoff: while dragging, the surface tracks the pointer 1:1; on release, the pointer's velocity at the moment of release becomes the initial velocity fed into the settling spring, so there's no seam between "you're moving it" and "it's finishing on its own."

The meta lesson under all five mechanisms: a premium interaction is never one animation. It's several animations, of several different kinds (layout, spring, opacity, gesture), running concurrently, tuned to agree with each other. Reverse engineering means watching until you can point at the reference and say "that's mechanism 3, offset about 60ms after mechanism 1 starts", and you can't do that without the perceptual training from L1 and the vocabulary from L2 through L6. This rung is where all of it finally has to work together, on demand, against a merciless reference.

The workflow (copy this).

This is the actual repeatable process, use it for any interaction, not just the three named here.

Step 1, Capture the reference, not your memory of it. Screen record the real interaction at native frame rate, then create a slowed down copy (most OS screen tools, or just importing into any video editor and setting playback to 0.25x, 0.1x, works fine). You are not allowed to work from vibes. If the interaction is the iOS Dynamic Island, record your own phone. If it's the Family Drawer or a comparable "sheet resizes to fit changing content" behavior, use a real Messages app capture or a well known clone that's known to be faithful, the point is a ground truth you can scrub back to at any time, not a general impression.

Step 2, Deconstruct into a mechanism list before writing code. Watch the slowed capture and write down, in plain English, every distinct thing that's moving and what kind of motion mechanism it is. For example, for the Family Drawer:

Writing this list is not optional busywork, it's the single highest leverage step in the whole exercise, because it converts "make this feel like that" (untestable) into five falsifiable sub claims you can build and check one at a time.

Step 3, Build the skeleton with real content, fake motion. Get the actual DOM/layout correct first, the sheet, its content, its states, with instant, non animated transitions (or ). This isolates layout bugs from motion bugs. If your shared layout morph looks wrong, you want to know immediately whether it's because the underlying boxes are positioned wrong, or because the animation between correctly positioned boxes is wrong. Don't debug both at once.

Step 4, Animate mechanism by mechanism, checking off your Step 2 list. Add the layout animation first (mechanism 1) and get the shape change right before touching content fade. Then tune the spring (mechanism 2) using the L4 bench instincts: start around for a "confident but not bouncy" surface morph and adjust from your slowed down reference, if the reference overshoots and settles, lower damping a bit; if it's crisp with no bounce, raise it. Then layer in the content cross fade (mechanism 3) with a short independent duration and a small stagger offset so it visually agrees with, but is not identical to, the shape change's timing.

Step 5, Side by side diff, frame by frame, and chase the gap. Play your build and the reference at the same slowed speed, side by side (two windows, or record your own build and drop both clips into the same timeline). This is the step almost everyone skips, and it's the entire reason rebuilds work as a teaching method: you will see, undeniably, that your version's overshoot is a little too aggressive, or that your content fades in too late, or that your corner radius is subtly wrong at the mid transition frame. Fix exactly what you see. Repeat. This loop, build, diff, adjust, is where the actual learning happens; everything before it is just setup.

Step 6, Stress it. Interrupt your own animation mid flight (trigger it again before it finishes). Drag it and let go at high velocity. If it breaks, snaps, or restarts jarringly, you've found your next fix, and you've previewed the exact discipline L8 formalizes.

Produce the artifact.

Build a from scratch rebuild of one of the three canonical targets below. Pick the one you're least confident you could build cold, that's the one worth doing. This is explicitly your most ambitious component yet; budget real iteration time, not one sitting.

Target A, The Family Drawer (shared layout height morph).

The core mechanic: a sheet/card whose height smoothly morphs as its content changes, with the content cross fading rather than popping.

Notes on why this works, mapped straight back to Step 2's mechanism list: the outer motion.div's layout prop is doing all of mechanism 1 (the FLIP based height morph), you never animate height directly. on AnimatePresence tells Motion to remove exiting items from layout flow immediately, so the surrounding grid reflows around them rather than waiting, which keeps the shape change and content change from fighting each other. The content items' own initial/animate/exit are mechanism 3, deliberately using a plain, shorter duration transition rather than the spring, content shouldn't visibly "spring," it should just resolve. Verify the exact AnimatePresence mode options and default behaviors against current Motion docs, this is one of the API surfaces most likely to have shifted since any fixed snapshot of it.

Target B, The Dynamic Island (morphing pill via layoutId).

The core mechanic: one visual object that appears to be a single continuous surface even though it's rendered by completely different markup in its collapsed vs. expanded state.

The shared between the two otherwise unrelated motion.divs is the whole trick, Motion measures the exiting element's box and the entering element's box and animates a smooth transform between them, which is exactly the "one continuous surface" illusion the real Dynamic Island relies on. on AnimatePresence here ensures the two states don't overlap mid transition in a way that confuses the shared layout calculation. This is a version sensitive API surface (layoutId, AnimatePresence mode semantics), verify against current Motion docs before shipping, since exact prop names and defaults have moved across major versions of this library.

Target C, A morphing surface / real drag dismiss sheet.

If you'd rather build the gesture heavy version, extend the L5 drawer with real velocity handoff:

The load bearing detail is passed into the settle spring's transition config, that's the literal velocity handoff mechanism from L8, seeded here a rung early because a faithful drag sheet rebuild is incomplete without it. Verify the exact shape of the PanInfo/drag event object and spring velocity option against current Motion docs.

Whichever target you pick: finish Step 5 and Step 6 of the workflow before calling it done. A rebuild that hasn't been diffed against its reference and stress tested against interruption isn't a rebuild yet, it's a rough draft.

Pitfalls.

Skipping the deconstruction step and going straight to code. This is the single most common way rebuilds stall. Without a written mechanism list, you end up guessing at parameters with no way to know which of five simultaneous animations is wrong when the whole thing looks "off." Write the list first, every time.

Animating height (or width) directly instead of using layout animation. It's tempting because it looks like it should work, and it does look almost right, until you notice the janky, non GPU accelerated resize, or the fact that doesn't tween in CSS at all. Reach for Motion's layout prop or layoutId, not raw height transitions, exactly for the reasons established in L3 and L5.

Tuning the spring by feel, in isolation, with no reference playing. You will consistently pick something that feels fine to you and is measurably different from the target the moment you play them side by side. Always tune with the slowed reference clip visible or scrubbing at the same time, L4's bench discipline applies here at full force.

Treating the content swap as instantaneous. If new content just appears the instant the container finishes resizing (or worse, before it finishes), the eye reads it as two disagreeing events. Give content its own fade, usually shorter than the shape's spring and slightly delayed, so the two motions read as one choreographed gesture rather than a shape change and then a content pop.

Forgetting / nuances on AnimatePresence, or a missing/unstable key. Shared layout and exit animations both depend on React correctly identifying which elements are "the same" across renders and which are new. An unstable or missing key, or the wrong AnimatePresence mode for your case, silently breaks the choreography in ways that look like a spring bug but aren't.

Declaring victory after the happy path. The build looks perfect the first time you trigger it slowly and let it finish. Then you tap it three times fast, or drag and release mid animation, and it snaps or stutters or gets stuck in a half state. This is exactly what Step 6 of the workflow exists to catch, and exactly what L8 will hold you to a much stricter bar on, start the habit here.

Stopping at "close enough." The instinct to ship the first version that resembles the reference is strong, especially after real effort. Resist it. The specific discipline this rung is training, diffing frame by frame and chasing the last 10 15% gap, is the discipline that separates people who can copy a demo from people who can rebuild anything they see. Don't skip the rep by declaring an 80% match "done."

Fabricating or half remembering Motion API details instead of checking. The exact prop names, default values, and AnimatePresence mode semantics on this library have shifted across versions. Treat every code sample here, including this lesson's, as conceptually correct and verify signatures against current Motion documentation before you ship, rather than trusting memorized specifics.

Terms used.

shared layout animation, a layout animation that makes an element appear to morph smoothly from one place or shape in the UI to another, as in the Family Drawer or Dynamic Island; in Motion, driven by matching layoutId values across otherwise unrelated elements.

layout animation, automatic animation of an element's position/size change (via the FLIP technique) whenever its layout shifts for any reason, without manually computing coordinates.

FLIP, First, Last, Invert, Play: the technique of measuring an element's position before and after a change, then animating the visual difference using cheap transforms instead of animating the expensive layout property directly.

spring, physics based motion that pulls an element toward its target with no fixed duration; settles when the physics say so and absorbs interruptions gracefully, which is why it's the default choice for morphing surfaces that might be re triggered mid flight.

velocity handoff, the polish move where a dragged element's release velocity is fed directly into the settling spring's initial velocity, so there's no discontinuity between "you're moving it" and "it's finishing on its own."

cross fade, layering an independent opacity (and often small offset) transition on top of a shape change, so content swaps read as agreeing with the shape animation rather than popping in as a separate, disagreeing event.

choreography, the overall design of how multiple concurrent motions relate in time, which is what makes several independently correct animations read as one coordinated gesture instead of a pile of things happening at once.

gap chasing, the iterative practice of diffing your rebuild against a reference frame by frame and fixing the specific, named difference each pass, rather than eyeballing for a vague overall match.

reverse engineering (for motion), watching a real interaction closely enough to correctly assign each visible behavior to the underlying mechanism (layout animation, spring, cross fade, gesture) that produces it, before attempting to reproduce it.

Going deeper.

This lesson's entire method, capture, deconstruct, rebuild, diff, iterate, is lifted directly from animations.dev (Emil Kowalski, Design Engineer at Linear, ex Vercel), whose course walks through exactly this spine of rebuilds: the Family Drawer, the Dynamic Island, a Navigation Menu, and SVG animations, live and from scratch. If this rung clicked for you, that course is the natural next stop, https://animations.dev.

For a deeper library of interactions worth putting through this same process, along with the underlying principles this lesson names in passing (motion choreography, simulating physics, contained gestures, drawing inspiration), go to devouringdetails.com, an interactive reference manual built from real, production grade React components, with 23 downloadable prototypes you can dissect the same way you dissected the Family Drawer here.

For the broader discipline of taste and craft that makes rebuilds worth doing in the first place, why certain details earn their place and others are noise, see interfacecraft.dev, a membership library on interface design principles and craft as discipline from a designer who worked at Wealthfront and Dropbox.

This guide is the maker's companion to interaction design, that guide covers the design theory side of the same territory (feedback, states, affordances, microinteraction anatomy, motion principles as concepts). This lesson assumes that vocabulary and puts it to work with real code; if a term here feels unfamiliar in its conceptual form rather than its implementation form, that guide is where to go.

Within this ladder: the mechanisms you composed here, easing (L2), springs (L4), the Motion library (L5), and choreography (L6), are exactly what the next two rungs push further: L8 hardens today's rebuild against interruption and chaotic real input, and L9 audits it for performance, accessibility, and restraint. Keep whichever target you built here, it's about to get harder to please.


Part 11. Good Vs Great.

Good vs Great, The Polish Layer.
The last 10% is where good becomes great, interruptibility, gesture following, velocity handoff, and holding up under rapid real world input.

Tier: Advanced Lesson handle: good vs great

Intuition.

Watch a demo video of almost any animated interface and it looks great. Someone taps a button once, waits for the sheet to slide up, admires it, taps again to close. Clean, deliberate, one action at a time, like a dance rehearsal where the dancer hits every mark because the music never surprises her. Now hand that same interface to a real user. They double tap because they're impatient. They drag the sheet halfway open, change their mind, and yank it back down before it's finished opening. They flick a list three times in one second because they're scanning, not reading. This is the music changing tempo mid performance, throwing in an extra beat, cutting a measure short, and this is where you find out whether the dancer was actually skilled or just well rehearsed for one specific song.

Good and great animations are, on the happy path, indistinguishable. Trigger either one cleanly, once, and let it run to completion, they both look polished. The entire difference lives in what happens when the user does something the demo never anticipated. A good animation was built assuming it gets to finish. A great one was built assuming it won't. That single assumption, I will be interrupted, changes everything about how you write the code underneath, and it's the difference this lesson is entirely about.

Think about a swinging door versus a spring hinged door versus a rigid mechanical door that swings on a fixed 2 second timer regardless of what hits it. Push the mechanical one halfway and let go, it either snaps to the nearest scripted keyframe or keeps ignoring you and finishes its programmed arc, smacking into your hand. Push a spring hinged door and let go at any point, it responds to exactly the force and position you left it at and settles naturally from there. A tween based animation, for exactly 300ms, is the mechanical door. A spring is the spring hinged door. This lesson is about building spring hinged doors everywhere a user might grab the handle mid swing, and then abusing them, shaking them, slamming them fifty times in ten seconds, until you're sure they hold.

What's actually happening.

There are three separate but related capabilities stacked in this rung, and it's worth pulling them apart before you start writing code, because conflating them is the most common way to half solve the problem.

1. Interruptibility. An animation is interruptible if re triggering it mid flight redirects gracefully from the current position and velocity, instead of snapping to a start state and restarting, or ignoring the new trigger and finishing the old one. Concretely: a toggle switch mid animation gets clicked again, a good implementation continues from wherever the thumb actually is right now, reversing direction smoothly, rather than jumping back to first. This is precisely why springs matter so much here (you built the physics in L4, see the concepts ladder, rung 4). A spring has no fixed timeline; it's a continuous simulation of a value being pulled toward a target. Retarget it mid flight and the physics engine just keeps integrating from the current position and current velocity toward the new target, there's no discontinuity because there was never a scripted keyframe sequence to break. A duration based tween, by contrast, is a lookup table indexed by elapsed time; changing the target mid flight either requires you to manually compute a new curve from an arbitrary starting point (painful, usually skipped) or it just snaps.

2. Gesture following and velocity handoff. This is the direct manipulation half of the polish layer. While the user's finger or cursor is down, the surface should track it 1:1, no easing, no delay, the surface is the finger. This is what makes a drag feel physically connected rather than remote controlled. The instant the user releases, you don't animate to a fixed end state, you hand the finger's velocity at release to a spring, so the settle inherits the momentum the user built up. Flick a drawer down hard and release, and it should fly closed faster than a slow drag and release would, exactly the way a real object keeps moving after you let go of it. This is the signature "feels alive" moment devouringdetails.com's "simulating physics" and "responsive interfaces" principles are both pointing at, and it's the mechanism behind iOS sheet dismissal, the Dynamic Island's fluid morphs, and Family Drawer style drag interactions (which you rebuilt in L07, Rebuilding the Greats).

3. Robustness under rapid, chaotic input. Even with springs and velocity handoff correctly wired, code can still break under repetition: state can desync from what's on screen, event listeners can pile up, a spring can get retargeted mid flight into a broken state, AnimatePresence exit animations can get orphaned if the component unmounts before they finish. This is the "does it survive being spammed" test, click a toggle twenty times in two seconds, drag and release a drawer five times in a row, resize a window while an animation is running. A component earns "great" only once it comes through that abuse looking exactly as clean as it did on the first, careful click.

The common thread across all three: state must be the single source of truth, and the animation must always be a function of current state, not a scripted sequence assumed to run uninterrupted. Every bug in this space traces back to code that implicitly assumed "this will play out exactly once, start to finish, with nothing else happening in between."

Interruptibility in Motion, the mechanism.

With Motion, interruptibility with springs is close to automatic, because animate targets are declarative, you say where it should end up, not how to get there, and Motion's spring engine retargets in place when the target prop changes:

Click that toggle rapidly and the thumb never snaps or stutters, because is just a target, and every re render hands the spring a (possibly new) target while it keeps its current position and velocity. This is the whole trick: don't compute a duration or a keyframe sequence, express the animation as "the current state" and let the spring do the retargeting. A tween version of the same toggle would still animate, but a rapid double click would visibly restart from on every click, because a tween is not resumable mid flight the way a spring is, verify this against current Motion docs, as tween interruption behavior is one of the more version sensitive corners of the API.

Velocity handoff, the mechanism.

This is the move that separates a good drawer from a great one. During the drag, you track the pointer directly (no spring, no lag, 1:1 following). On release, you read the drag's velocity and pass it into the spring as an initial condition, so the settle continues the motion rather than starting cold.

The key details: with gives 1:1 tracking during the gesture, Motion is directly setting the transform from pointer position every frame, no smoothing, no spring, because the finger is the position while it's down. gives a little resistance past the constraint edge (a "contained gesture" in devouringdetails.com's language, you can push past the boundary, but it pulls back, so you always feel the edge). onDragEnd receives info.velocity, the actual release speed, which is exactly the number a naive implementation throws away by just checking info.offset (distance) alone, checking velocity is what lets a fast short flick dismiss just as reliably as a slow long drag, matching how real dismiss gestures behave. When shouldDismiss is true and the component unmounts, runs through AnimatePresence (from L5, see L05, Motion, the Production Tool, rung 5); Motion's exit transitions are spring capable too, so the exit itself remains interruptible if, edge case worth testing, the user manages to re trigger the drawer open again before the close finishes.

the spring never starts from zero, it inherits exactly the speed the finger was moving at the moment of release.

One CSS only technique worth knowing alongside this: even without a JS gesture library, you can express "give a little, then resist" with and a clamped driven by a pointer listener, but production grade contained drag with elastic resistance and velocity capture is genuinely easier with Motion's drag API than hand rolled pointer math, this is a case where reaching for the library is the correct trade, not laziness.

Stress hardening, the mechanism.

Rapid input breaks components in a small number of recurring ways. Know the list, because you'll be auditing for exactly these:
Debounced state that lags reality. If your open/close state is derived from a setTimeout ("wait 300ms then set ") instead of driven by the animation's actual completion or the spring's actual settle, spamming the trigger desyncs the state from what's rendered. Fix: drive state transitions from user intent immediately ( on click, synchronously), and let the animation, not a timer, be responsible for catching up to state, this is exactly why the toggle example above has no timers at all.
Orphaned listeners. Attaching a pointermove/pointerup listener manually on drag start and forgetting to remove it on unmid drag unmount (component removed from the tree while a drag is in progress) leaks a handler that fires against a dead component. Motion's drag prop manages this for you, another reason to prefer it over hand rolled pointer tracking for anything gesture driven.
AnimatePresence exit races. If a list item can be added and removed within one render cycle (a filter that flickers true/false rapidly), make sure each item has a stable, unique key, Motion's exit animations are keyed off React's reconciliation, and a missing or unstable key causes it to treat a re added item as new rather than continuing a previous exit, which reads as a snap or a duplicate flash under rapid toggling.
Un clamped accumulation. A drag handler that does every frame without clamping can, under a fast enough repeated gesture, walk the value outside any sane bound before your dragConstraints catch up, producing a visible jump on release. Always let the constraint/elastic system own the bound, not your own arithmetic.

The concrete test protocol for this rung, which you should actually run, not just imagine: open your browser, and for each interactive element, (a) click/tap it five times as fast as you physically can, (b) start a drag, reverse direction mid drag, and release, (c) trigger it, then immediately unmount the parent component (navigate away) while it's mid animation, and (d) resize the viewport while an animation is in flight. A great component survives all four without a console error, a stuck visual state, or a visible snap.

The workflow (copy this).

This is the repeatable process for taking something that already works and pushing it from good to great. Run it against any component you've already built in this ladder.
Pick a component that already "works." It should already look polished on a single, clean trigger, this workflow is refinement, not a rebuild. Good candidates: your L5 drawer, your L6 polished micro interaction, your L7 rebuild.
Identify every trigger point that can fire more than once. List them explicitly: click, drag start, drag move, drag end, unmount, resize, keyboard. This is your abuse checklist.
Convert every duration based tween that can be re triggered into a spring. If the motion is ever interruptible by user action, it should not be a fixed duration tween, swap for (see L4's playground, the concepts ladder, rung 4, for how to pick the numbers by feel, not guesswork).
Make state the single source of truth, not the animation. Grep your component for any setTimeout/setInterval that's standing in for "wait until the animation is done, then update state." Replace it with state driving the animation (declarative targets) rather than the animation driving state.
If the component involves a gesture, split it into three phases and implement each explicitly: (a) during, 1:1 tracking, no lag; (b) release, capture velocity; (c) settle, spring seeded with that velocity toward the resolved target (open or closed, kept or dismissed).
Run the four part abuse test from the section above (rapid re trigger, reverse mid drag, unmount mid animation, resize mid animation). Watch the browser console for warnings, not just the visual.
Fix what breaks, one abuse case at a time, re testing after each fix, don't batch multiple stress fixes together, because they can mask each other.
Name the specific 10% you added. Write one sentence per improvement: "made the toggle spring based so double clicks redirect instead of restart," "added velocity based dismiss so a fast short flick works, not just a slow long drag," "removed the setTimeout driven isOpen flag that desynced under rapid clicks." If you can't name it, you haven't verified you actually changed anything.

Produce the artifact.

Build: take a component you already have, your L5 drawer, or your L6 polished micro interaction, or anything from L7, and produce a "good to great" refined version. This is the quality bar the whole L10 motion system library has to clear, so build it like it's going in that library, because it probably is.

Minimum bar for the artifact, all of which should be independently demonstrable:
Interruptibility: every animated transition that a user can re trigger mid flight is spring based and visibly redirects, rather than snapping or restarting, when re triggered.
Gesture following with velocity handoff: at least one drag or swipe interaction tracks the pointer 1:1 during the gesture and, on release, feeds the release velocity into the settle so a fast flick behaves differently (and correctly) from a slow drag.
Stress hardened: the component survives the four part abuse test (rapid re trigger, reverse mid drag, unmount mid flight, resize mid flight) with no visual snap, stuck state, or console error.
Documented delta: a short written note, a comment block or a companion NOTES.md, listing the specific things you changed to go from good to great, matched against step 8 of the workflow.

Reference implementation, a "great" version of a dismissible drawer, combining everything above into one file:

A few things worth noticing in that reference, because they're the exact "10%" this lesson is about: the line exists specifically so the spring doesn't fight the live drag, while dragging is true, the motion value is entirely owned by the gesture (1:1 tracking); the instant the drag ends, dragging flips false and the spring takes over from wherever the finger left it, at whatever velocity Motion's internal handoff carries forward. gives resistance only on the dismiss direction, pulling up against the top constraint feels firm, pulling down toward dismiss feels springy and forgiving, which is a small ergonomic detail (devouringdetails.com's "ergonomic interactions") that most implementations skip. And is a small, easy to miss CSS detail that matters enormously on real touch devices, without it, the browser's native scroll gesture recognizer competes with Motion's drag recognizer and the sheet stutters under real (not simulated) touch input, which is exactly the kind of "only shows up under real conditions" bug this whole lesson is about.

Pitfalls.
Treating "it looks fine when I click it once" as proof of quality. This is the whole trap the lesson is named after. Always run the abuse test before calling something done, a single clean trigger tells you almost nothing about robustness.
Reaching for a spring but keeping a setTimeout driven state flag anyway. Half converting a component (springy motion, but state still lags behind on a timer) produces a component that looks interruptible but desyncs under rapid input, the visual redirects, but the underlying isOpen boolean flips at the wrong moment, causing subtle bugs like a second click doing nothing because state thinks it's already mid transition.
Checking distance but not velocity for dismiss gestures (or vice versa). A drawer that only checks misses fast short flicks; one that only checks velocity misses slow deliberate drags past the point of no return. Real dismiss gestures need both checked with an OR, as in the reference implementation.
Forgetting (or the equivalent) on draggable surfaces. This is invisible in desktop testing with a mouse and only appears on a real touchscreen, which is exactly why it survives into production, test drag gestures on an actual phone, not just DevTools' touch emulation.
Adding everywhere "to be safe." reserves a compositor layer per element it's applied to; sprinkling it broadly under the theory that "this makes everything faster" does the opposite under memory pressure. Apply it to the specific element that animates, and if you're not removing it after the interaction settles, at least keep the list of elements that carry it deliberately short (cross reference L03, CSS as Your First Motion Tool and rungs 3 and 9 of the concepts ladder).
Confusing "spring" with "automatically interruptible." A spring is interruptible by construction only if you actually retarget it, i.e., only if your code changes the animate target in response to new state, rather than, say, kicking off a fresh imperative call each time that races against the previous one. Declarative targets  get this for free in Motion; imperative animation triggering code has to earn it.
Testing interruptibility only in the direction you expect. Toggling A becomes B becomes A rapidly is the easy case; the harder case is often A becomes B becomes C where C is a third distinct state reachable mid transition (e.g., a drawer that can be dragged open, released to snap open, then immediately dragged again before the snap open spring has settled), test the state machine's actual graph, not just the two states you had in mind while building it.
Skipping the unmount mid animation case because "the user probably won't do that." They will, navigating away, a parent re render caused by unrelated state, a route change, all can unmount a component mid animation. Verify Motion's AnimatePresence (or your own cleanup) actually handles this rather than assuming it.

Terms used.

interruptibility, the ability of an animation to redirect gracefully from its current position and velocity when re triggered mid flight, instead of snapping or restarting.

velocity handoff, the polish move where a dragged element's release velocity is handed to a spring, so the settle continues the gesture's momentum with no discontinuity between "you're moving it" and "it's settling."

gesture following, motion that tracks the user's finger or cursor 1:1 during a gesture (direct manipulation), before any spring or easing takes over.

spring, physics based motion with no fixed duration, driven by stiffness/damping/mass, that settles when the simulated physics say so; the mechanism that makes interruption and velocity handoff possible.

tween, duration based animation along a fixed curve from A to B; precise and repeatable, but not naturally interruptible mid flight.

contained gesture, a gesture whose effect stays legible and reversible (e.g., elastic resistance past a boundary) so the user always feels where they are and can back out.

ergonomic interactions, designing motion and hit targets around real hands, fingers, and cursors, not idealized ones.

AnimatePresence, Motion's component for keeping an unmounting element in the tree long enough to play its exit animation.

dragElastic, a Motion drag prop controlling how much resistance (0 = rigid, 1 = no resistance) is applied when dragging past a constraint boundary.

touch action, a CSS property that controls which native touch gestures (like scroll) the browser handles versus leaving to JavaScript; setting it to none on a draggable surface prevents the browser's scroll gesture from fighting a custom drag gesture.

will change, a CSS hint that an element is about to animate, letting the browser prepare a compositor layer ahead of time; effective when applied narrowly, costly when applied broadly.

Going deeper.
animations.dev (Emil Kowalski), Module 4, "Good vs Great Animations," is this lesson's direct source material: transferring feeling, orchestration, accessibility, and performance at the level of detail that separates a demo from a shipped product. If you haven't worked through Module 3 (Motion, beyond the happy path) yet, that's the natural prerequisite for the gesture code in this lesson. https://animations.dev
devouringdetails.com, the "responsive interfaces" and "simulating physics" principles are exactly what velocity handoff and gesture following are instances of; its 23 downloadable React prototypes are worth deconstructing the same way you deconstructed the Family Drawer and Dynamic Island in L7. https://devouringdetails.com
interfacecraft.dev, for the taste and discipline framing behind why the last 10% matters at all: the difference between software that's merely functional and software that's loved often lives entirely in details most users can't articulate but every user feels. https://interfacecraft.dev
Sibling guide, interaction design (interaction design): this is the design theory companion to everything in this lesson. Its microinteraction anatomy and optimistic UI rungs cover the conceptual model of feedback, states, and perceived performance; this lesson is the maker's hands, wiring that theory into real springs, real gesture handlers, and real stress tests. Read that guide for why interruptibility and responsiveness matter to a user's trust in an interface; read this one for how to build it so it survives contact with a real thumb.
Next in this ladder: L07, Rebuilding the Greats if you haven't yet rebuilt a reference interaction to apply this polish to, or L09, Motion That Earns Its Place for making sure all this polish stays performant and accessible once it's real. Root references: rubric, concepts, dictionary, index.


Part 12. Motion That Earns Its Place.

Motion That Earns Its Place.
Great motion is also responsible motion, 60fps and no jank, accessible to prefers reduced motion, and present only when it serves a purpose.

Tier: Expert Lesson handle: motion that earns its place

Intuition.

Think about the last time you were in a car with a driver who was technically skilled but showed off, hard accelerations, late braking, tight turns taken a little too fast. Every individual maneuver was impressive. The ride was exhausting. Now think about a driver who is actually good: you barely notice the transitions between speeds, you never feel thrown against the door, and you arrive relaxed. The skill is identical or greater. The difference is that the second driver is optimizing for your experience, not for demonstrating what the car can do.

By the time you reach this rung, you can make almost anything move. You've built springs that feel alive (L4), production components with Motion (L5), staggered choreography that reads as intentional (L6), pixel accurate rebuilds of premium interactions (L7), and interruptible, velocity aware polish that survives chaotic input (L8). You are, mechanically, a very good driver. This lesson is about becoming a responsible one, because an interface animator with full command of the toolkit and no restraint is more dangerous than one with limited skill, not less. A junior engineer who doesn't know how to build a parallax hero section can't hurt anyone with it. You can. That's exactly why this rung exists.

Responsible motion has three obligations, and they map onto three kinds of harm an unaccountable animation can do. It can hurt performance, stutter through frames it can't afford to drop, and stuttering motion reads as broken software even when the underlying app is fine. It can hurt people, some of your users experience motion not as delight but as nausea, vertigo, or a genuine barrier to using the product, and ignoring is the accessibility equivalent of building stairs with no ramp. And it can hurt attention, decorative motion that doesn't tell the user anything is a tax on their patience and their battery, paid for nothing. This lesson gives you the diagnostic tools for all three, and, the harder, more expert skill, the judgment to cut motion you built and liked, because it didn't earn its place.

What's actually happening.

Obligation 1: performance, the 16ms you don't own.

A screen refreshing at 60Hz gives the browser about 16.7 milliseconds to produce each frame. Miss that budget and a frame gets dropped, the browser shows the previous frame again, which reads to your eye as a stutter, a hitch, a millisecond of "something's wrong." You already know from L3 that the render pipeline runs roughly: JavaScript becomes Style becomes Layout becomes Paint becomes Composite. Any property change that forces the browser to redo Layout (width, height, top, left, margin) or Paint (background color, box shadow, border radius on a large element) burns through that 16ms budget doing work the compositor could have skipped entirely. Animate transform and opacity instead, and in the ideal case the entire animation happens on the compositor thread, off the main thread, immune to whatever your JavaScript is doing.

That's the theory you already know. The practice, at this rung, is proving it, with a profiler, on a real page, not from memory.

Open Chrome DevTools becomes Performance panel, click record, trigger the animation, stop recording. You're looking at three things:
The frame chart at the top. Green bars are frames that stayed under budget. Red triangles or a jagged, tall silhouette mean dropped frames, a frame that took the browser longer than 16ms to produce.
The Main track. If you see wide purple ("Layout") or wide magenta/pink ("Paint") blocks recurring every frame during your animation, you've found a property forcing layout/paint every tick, the classic mistake is top/left positioning, animated box shadow, or width/height transitions.
The Rendering tab's "Frame Rendering Stats" and "Layer borders" overlays. Layer borders show you which elements got promoted to their own compositor layer, if the element you're animating doesn't have one, transform/opacity changes on it will still force a repaint of the whole area, because the browser has nothing to composite in isolation.

Here's a before/after you can literally paste into a scratch HTML file and profile yourself:

Note the trade in the second version: scale distorts anything inside the card that shouldn't stretch (text, icons), so it's not a drop in replacement for every width animation, you'd more often reach for scale on a self contained visual element (an avatar, a swatch, a whole modal surface) and reserve real width/height animation, if you truly need it, for cases where you can afford the layout cost or where the animated region is small. That tradeoff judgment, knowing when the "correct" answer has a cost the naive answer doesn't, is itself part of the craft this rung teaches.

deserves the caution the L3/L9 spine gives it: it tells the browser "promote this element to its own layer in advance," which speeds up the animation but costs memory and, applied broadly or left on permanently, can make the rest of the page slower by fragmenting compositing unnecessarily. The idiomatic pattern is to add it just before the animation starts and remove it just after:

In React with Motion, you rarely need manually, Motion applies compositor friendly transforms and manages layers for you, but for hand authored CSS transitions and long lived hover states, this pattern matters.

Obligation 2: accessibility, is a real requirement, not a nice to have.

is a media feature the operating system exposes based on a setting the user explicitly turned on, in macOS, Settings becomes Accessibility becomes Display becomes Reduce Motion; in Windows, Settings becomes Ease of Access becomes Display becomes Show animations; in iOS/Android, similar toggles. Users turn this on for real reasons: vestibular disorders where large scale motion triggers dizziness or nausea, migraine and seizure sensitivity to certain motion patterns, ADHD or general distraction sensitivity, or simply personal preference and battery life on an older device. This isn't a hypothetical minority, accessibility surveys consistently find a meaningful fraction of users have this preference enabled, and for people with vestibular disorders specifically, an un throttled parallax hero or a sweeping page transition isn't merely annoying, it's a barrier that can make the product literally unusable for them in that moment.

The query is trivial to write:

That blunt "kill everything" version is a legitimate baseline, it's what a lot of CSS resets ship, but the craft move at this rung is nuance, not a sledgehammer. "Reduced" motion doesn't mean "no feedback at all." A button that used to scale down on press and now does nothing on press feels broken, not accessible, the user loses the confirmation that their tap registered. The better pattern is: keep small, functional feedback (opacity changes, small scale changes under 5%, color changes) and strip large positional and transform heavy movement (sweeping slides, parallax, spinning, big scale/translate journeys, autoplaying carousels).

With reduced motion active, the modal still fades in, the user still perceives that something appeared, it just doesn't travel 24px to get there. That's the responsible middle ground: the feedback survives, the vestibular trigger doesn't.

In JavaScript, read the same signal to branch animation logic rather than CSS values, which matters a lot once you're doing gesture driven or JS timed animation:

With the Motion library, useReducedMotion is the idiomatic hook, verify the exact import against current Motion docs, but the shape is stable across the Framer Motion to Motion rename:

Notice this still animates y in the reduced motion branch, a 100% of height translate is arguably still "large" by the strict letter of the guideline, and a more careful version would cross fade instead of translate at all when shouldReduceMotion is true. That's a deliberate example of the judgment call you'll make repeatedly: how large is too large for a given element and context. There's no universal number; treat "does this look like it could trigger vestibular discomfort at a glance" as your test, not a fixed pixel threshold.

Obligation 3: purpose, the taste layer, made rigorous.

The first two obligations are checkable, you can profile frame rate, you can test a media query. The third is the one that separates a good engineer from a design engineer, and it's a judgment call you have to defend, not a checkbox you tick. The question for every animation on the page is: what does this motion transfer?

"Transfer" is the precise word animations.dev and interfacecraft.dev both use, and it's worth sitting with. Motion isn't there to look nice in isolation, it's there to carry information from one frame to the next that a static swap of states would lose. A few concrete things motion can transfer:
Origin. A dropdown that grows from the button that triggered it tells the user where it came from and, implicitly, how to make it go away (tap the same spot). A dropdown that just appears centered on screen has severed that connection.
Continuity. When a list item is removed and the ones below it slide up smoothly rather than snapping into the gap, the user's mental model of "where did that thing go, and where is everything else now" stays intact.
Causality. A button that presses down slightly on click closes the loop between the user's action and the system's registration of it, that's the same job a mechanical button's tactile click does.
State change. A toggle animating between positions, rather than snapping, communicates that this is a continuum being flipped, not two unrelated icons being swapped.
Hierarchy / focus. A modal's backdrop dimming while the modal itself scales up tells the eye exactly where attention should go next.

Motion that transfers none of these is decoration, and decoration has a real cost even when performant and accessible: it competes for attention, it adds a wait before the user can act (however small), and on a laptop or phone it burns battery for nothing. A parallax background that drifts as you scroll a settings page; a hero image that does a slow Ken Burns zoom on every marketing page whether or not anyone asked for movement; a card that does a 400ms flourish on hover when the user is scanning a dense table quickly, these are all technically fine and often the first instinct of an engineer who just learned to build springs. The instinct to add motion because you now can is exactly the instinct this rung trains you to resist.

The audit test, stated plainly: for every animation on a page, ask "if I deleted this animation and just snapped the state change instantly, what would the user lose?" If the honest answer is "nothing they'd notice or miss," cut it. If the answer is "they'd lose track of where that item went" or "they wouldn't know their click registered" or "they'd feel the interface lurch," keep it, and now you have your one sentence justification, which is exactly what the artifact for this lesson asks you to write down for every animation you keep.

The workflow (copy this).

This is the repeatable audit and fix loop. Run it against any real UI, your own project or an open source app you have running locally.

1. Inventory every animation on the page. Open the page, and for 5 minutes just interact with it slowly, hover everything, open every menu, scroll, resize, submit a form, and write down every single animated moment you trigger. Don't filter yet. A typical page has more than you think: hover states, focus rings, loading spinners, toast entrances/exits, modal open/close, dropdown open/close, page transitions, skeleton shimmer, tooltip fade, accordion expand, list reorder, scroll triggered reveals, button press states.

2. Profile the ones that look or feel janky first. In DevTools becomes Performance, record a trigger of each suspect animation in isolation. Look at the frame chart for red/dropped frames and the Main track for recurring Layout/Paint blocks during the animation window. Note the offending CSS property for each.

3. Fix performance: move to compositor only properties. For every janky animation, rewrite it to animate transform/opacity only. Re profile. Confirm the frame chart is clean and the Layout/Paint blocks during the animation window are gone (some Layout/Paint is fine before the animation starts, from the initial state change, you're checking the animation's own frames).

4. Add or audit the reduced motion path. For every animation that involves meaningful movement (translate distance greater than roughly a UI unit, scale changes, rotation, parallax, autoplay), add a branch that keeps functional feedback and removes large spatial travel. Test it by actually toggling the OS setting, not just reading the code, a media query that's never been triggered in a real browser is not verified.

5. Run the purpose audit. For every item in your inventory, write the one sentence "what would be lost if this were instant" test. Sort into kept (with the reason) and cut (with the reason, or "replaced with an instant state change").

6. Re profile the whole page end to end, not just the isolated pieces, to catch anything that only jank under compound load (multiple animations firing together, e.g. a toast appearing while a list is reordering).

7. Write the audit up, this is the artifact.

Produce the artifact.

Build a motion audit + fix of a real UI: a before/after with profiling evidence of held 60fps, a working reduced motion path, and a documented list of animations kept vs cut and why.

Concretely, produce these four pieces. Use your own project if you have one with any animation surface at all (even a handful of hover states counts); otherwise pick something you can run locally with source access, so you can actually edit and re profile it.

A. The inventory + audit table. A markdown table, one row per animation found in step 1:

Aim for at least 8 10 real rows from your actual inventory, with a genuine mix of kept and cut, an audit where everything survives isn't an audit, it's a rubber stamp.

B. Before/after code for at least two fixed animations, showing the janky version and the compositor friendly rewrite, structured like the / pair above, real diffs from your actual codebase, not synthetic examples.

C. Profiling evidence. For each fixed animation, a screenshot (or exported DevTools trace) of the Performance panel before the fix (showing dropped frames / Layout Paint blocks) and after (showing a clean frame chart). If your tooling doesn't let you export images easily, a written note of the concrete numbers is an acceptable substitute, but it must be numbers you actually read off the profiler, not estimated: "Before: 14 dropped frames over a 600ms open animation, 40% of frames over the 16.7ms budget, driven by repeated Layout blocks from animating width. After: 0 dropped frames, all frames under 10ms, Layout/Paint absent from the animation window."

D. The reduced motion implementation, working and testable: the CSS custom properties or useReducedMotion branches for at least the two or three animations in your kept list that involve real spatial travel, plus a one line note per animation on what specifically was reduced (distance set to 0, duration shortened, parallax disabled) versus what was preserved (opacity feedback, color change, the fact that something still visibly happens).

This artifact is the direct substrate for L10: the "kept" animations and their tuned durations/easings become candidates for your motion tokens, and the discipline of writing down why each one earns its place is exactly the "motion language" document you formalize at the capstone.

Pitfalls.

Treating as a universal performance fix. Slapping on every animated element "just in case" promotes each to its own compositor layer permanently, which increases GPU memory pressure and can slow down scrolling and compositing elsewhere on the page. Apply it narrowly, right before the animation, and remove it after, or let Motion manage layers for you rather than hand rolling this everywhere.

Reduced motion as an all or nothing kill switch. Wrapping every animation in a blanket "if reduced motion, do nothing" strips out functional feedback along with decorative motion, and a button that no longer confirms your tap under reduced motion is a worse experience for exactly the users this setting is supposed to protect. Reduce the spatial travel; keep the feedback.

Profiling only the isolated trigger, never the compound case. An animation that's silky alone can still jank when it fires simultaneously with another (a toast appearing mid scroll, a list reordering while a modal opens). Always re profile the realistic, busy version of the page, not just each animation in a clean sandbox.

Confusing "I like this animation" with "this animation earns its place." The purpose audit fails the moment you skip the "what would be lost if this were instant" question because the animation is one you're proud of. The craft discipline here is holding your own work to the same bar you'd hold someone else's, cutting your own polished parallax hero is harder than cutting a stranger's, and it's the actual test of this rung.

Fixing performance by removing motion instead of fixing the property. If an animation is janky, the lazy fix is to delete it; the responsible fix is to diagnose why it's janky (usually a layout triggering property) and rebuild it on transform/opacity. Deleting motion that transfers real meaning just because it was implemented sloppily throws away the meaning along with the sloppiness, fix the implementation first, and only cut it if the purpose audit independently says to.

Testing by reading the code instead of toggling the OS setting. A media query you've never actually triggered in a real browser with the real system preference flipped on is unverified. Toggle it (macOS: Accessibility becomes Display becomes Reduce Motion; Windows: Ease of Access becomes Display becomes Show animations off), reload, and interact with the real page.

Chasing a hard 60fps number on hardware nobody in your audience owns. Profile on the lowest spec device you can reasonably expect a real user to have, not your development machine. A MacBook Pro will hold 60fps through animations that visibly stutter on a mid range Android phone or an older laptop, and "it was smooth on my machine" is not evidence of anything.

Terms used.

jank, visible stutter caused by dropped frames when the browser can't finish a frame within its 16ms budget, usually because an animation forces layout or paint every frame.

compositor, the final stage of the browser's rendering pipeline that stacks pre painted layers, often on the GPU; animating transform/opacity stays here and avoids expensive layout/paint work.

transform / opacity, the two CSS properties that can be animated on the compositor without triggering layout or paint; the default safe building blocks of performant motion.

will change, a CSS hint telling the browser an element is about to animate so it can prepare a layer in advance; powerful but costly in memory, so applied narrowly and removed after the animation completes.

prefers reduced motion, a CSS/system media query signaling that a user has requested reduced movement, typically for motion sickness, vestibular, or distraction reasons; honored by removing large spatial movement while usually keeping small functional feedback and state change cues.

frame budget, the roughly 16.7ms window (at 60Hz) the browser has to produce each frame; exceeding it drops a frame and produces jank.

Layout / Paint / Composite, the stages of the browser rendering pipeline; animating properties that force Layout (width, top, margin) or Paint (box shadow, background color on large areas) every frame is the primary cause of animation driven jank.

motion that transfers, the interfacecraft.dev/animations.dev framing that great motion carries real information (origin, continuity, causality, state change, hierarchy) between states, as opposed to decorative motion that carries nothing.

purpose audit, the practice of asking, for every animation, "what would be lost if this state change were instant," and cutting any animation whose honest answer is "nothing."

Going deeper.
animations.dev (Emil Kowalski, Design Engineer at Linear, ex Vercel), Module 4, "Good vs Great Animations," is built almost entirely around this rung's material: transferring feeling, accessibility, and performance as the criteria that separate competent motion from craft. If you've been following the course sequentially, this is the module to revisit now. https://animations.dev
devouringdetails.com, the "Responsive interfaces" principle covers performance and felt responsiveness in production React components with real, runnable code; useful as a second reference set for the compositor friendly patterns in this lesson. https://devouringdetails.com
interfacecraft.dev, the membership library's throughline on intentionality and taste as discipline is the philosophical backbone of the "purpose" obligation in this lesson, motion earning its place because it was chosen, not because it was possible. https://interfacecraft.dev././interaction design/ index.md, the theory companion to this entire guide. Its ladder covers the conceptual model of feedback, perceived performance, and restraint in far more depth than this lesson re teaches; if the "why" behind purposeful motion and cutting decoration wants more grounding, that guide's restraint and perceived performance rungs are the right next stop. This lesson stayed on the maker's side: profiling, compositor properties, and the reduced motion implementation././web performance/ index.md, for the rendering pipeline and frame budget mechanics underneath the profiling work in this lesson, in more depth than a motion focused guide can give them././accessibility/ index.md, for the broader accessibility practice sits inside; this lesson covered the motion specific slice.

Next: L10, A Motion System & a Craft Practice, where the animations you kept here, with their tuned durations, easings, and now justified existence, become the first entries in a documented motion token system.


Part 13. Motion System And Craft Practice.

A Motion System & a Craft Practice.
Everything converges into a coherent motion language, tokens, spring presets, a reusable component library, plus the lifelong taste development loop that keeps you improving.

Tier: Master Lesson handle: motion system and craft practice

Intuition.

Picture two kitchens. In the first, every dish is cooked by a different line cook improvising with whatever's nearby, one plate is oversalted, another undercooked, the sauces don't relate to each other in flavor or color, and nothing on the table looks like it came from the same restaurant. Each dish might individually be fine. Together they're chaos. In the second kitchen, there's a spice rack with five labeled jars, a house stock everyone reduces from, a plating style every cook has internalized, and now forty different dishes, made by six different hands, all read as unmistakably this restaurant's food. Nothing about the ingredients changed. What changed is that someone wrote the vocabulary down and everyone started drawing from the same jars.

That's the jump this lesson asks of you. Across nine rungs you built a spice rack without naming it: an easing playground in L2 taught you which curves feel confident versus gentle; a spring bench in L4 taught you which stiffness/damping/mass combinations feel snappy versus languid; a CSS snippet set in L3, an animated list and a drag to dismiss drawer in L5, a polished micro interaction in L6, a rebuilt Family Drawer in L7, a hardened "great" version of something in L8, and a performance and accessibility audit in L9. You have ingredients. You have technique. What you don't yet have is the jar labels, the small, named, opinionated vocabulary that turns "I know how to animate things well" into "this product has a motion language, and I can hand it to someone else."

There's a second analogy worth holding alongside the first: a type system for motion. Before a design system has type tokens, every screen picks its own font sizes and the product feels improvised. After, nobody re derives "18px, semibold, 0.01em tracking" from scratch each time; they reach for a token and consistency falls out for free. Motion tokens do the same job for time and physics: a fast duration, a gentle spring, an enter easing. This lesson is about writing that token set, building the small library of components that draws from it, writing down the why behind each choice so the system survives without you standing over every PR, and then, because code and docs aren't the whole of mastery, formalizing the practice that keeps your taste growing for the rest of your career. The system is the artifact. The practice is what you do after you ship it.

What's actually happening.

Consolidation, not invention. The core move at L10 is deliberately unglamorous: you are not learning a new animation technique. You're taking decisions you've already made well, a duration here, a cubic bezier there, a spring tuned by feel in L4, and promoting them from "the number I typed in this one component" to "the named constant every component imports." This is exactly the difference between a design system and a pile of one off styles. A single well animated button proves you have skill. A dozen components that all feel like the same hand made them, without anyone having to remember the exact bezier curve each time, proves you have a system.

Motion tokens have three families. Durations are the simplest: a small ordered set (something like fast, base, slow) covering the actual range you use, not an arbitrary scale. Easings are named curves, typically an enter curve (fast start, gentle settle, an ease out shape) and an exit curve (quick departure, often ease in), because entrances and exits earn different curves, a lesson from L2 and animations.dev's theory module. Spring presets are named physics profiles, something like a snappy preset (higher stiffness, well damped) for UI chrome and a gentle preset (lower stiffness, more mass) for large surfaces like sheets and drawers. The naming matters as much as the values: a token named spring.snappy tells the next developer when to reach for it in a way that never will.

A library is a set of promises kept, not a set of features. Every component you promote into your L10 library, a button, a toggle, a drawer, a toast stack, must clear the bars set at L8 (interruptible, velocity aware where it involves gesture, doesn't break under rapid repeated input) and L9 (compositor only properties, a real path, no motion that doesn't earn its place). A component that looks right once but snaps or double fires when you mash it doesn't belong in a shared library, it belongs back on the bench. The library is smaller and more disciplined than your full portfolio of built things; it's the subset you'd trust a teammate to import without checking your work.

Documentation is a design decision, encoded in prose. A motion language document isn't a changelog of what exists; it's the reasoning a future maintainer needs so they don't have to re derive your taste. Good motion docs answer: what should this product's motion feel like in one sentence (weighty and physical? light and instant? playful?); which token to reach for in which situation; and, just as important, what NOT to do (no springs on text, no bounce on system chrome, no motion under 100ms feeling instant vs motion over 500ms feeling sluggish). This is the written form of the taste you trained in L1, now legible to someone who wasn't in your head while you built it.

The practice outlives the project. Here's the part that's easy to skip and shouldn't be: interfacecraft.dev and devouringdetails.com don't model "ship the system once." They model an ongoing loop, keep collecting reference interactions (the L1 habit, now permanent), keep deconstructing things you admire, keep rebuilding hard things (the L7 habit), and teach, because articulating why something works to another person is the sharpest test of whether you actually understand it or just have a feeling you can't defend. The teaching piece isn't a garnish on this lesson, it's the mechanism by which tacit craft becomes durable, transferable expertise, in you and in whoever reads it.

The workflow (copy this).

This is the sequence to actually run, in order. Each step produces a piece of the final artifact.

1. Audit and extract your tokens. Go back through your L2, L9 work (or a real project) and list every duration, easing curve, and spring configuration you've used more than once. Don't invent new values, extract the ones that already earned their keep.

2. Promote components into the library, not invent new ones. Take your L5 drawer, L6 micro interaction, L8 hardened component, reimplement each one importing from the token file instead of hardcoding numbers. This is a refactor, not new feature work.

3. Write the motion language doc. One page. Not exhaustive, decisive. State the feel in one sentence, then a token usage table, then explicit "don't"s.

4. Write the teaching piece. Pick one interaction from your portfolio, the Family Drawer rebuild (L7) is a strong choice, and write it up for someone else: what it does, why each piece (easing, spring, layout animation) was chosen, what you got wrong on the first pass, and the code. This is the practice half of the artifact, not an afterthought.

5. Restart the L1 loop, on purpose. Add three new reference interactions to your inspiration library this week. Deconstruct one on devouringdetails.com or animations.dev you haven't studied yet. This step has no "done", it's the habit that keeps L10 from being a one time deliverable.

Produce the artifact.

Ship a small, real motion system with four pieces. Don't gold plate any one of them, breadth across all four is the point.
Motion tokens, a (or tokens.css) file with your extracted duration scale, named easing curves, and 2 3 named spring presets, each with a one line comment on when to use it. Values must come from work you've already done in this ladder, not invented fresh.
A reusable component library, 3 5 components (a button, a toggle, a drawer, a list with add/remove, a toast) rebuilt or refactored to import exclusively from your token file, no hardcoded durations, eases, or spring configs inside the components themselves. Each must meet the L8 bar (interruptible, doesn't break under rapid input) and the L9 bar (compositor safe properties, working path).
A one page motion language doc, the product's motion "feel" in one sentence, a table mapping situations to tokens, and an explicit "don't" list. This is the artifact someone else uses to extend your system without you in the room.
One teaching piece, a short write up (or a recorded walkthrough) of one interaction you built earlier in this ladder, explaining the choices in plain language for someone two rungs behind you. This is the practice half: proof you can turn tacit feel into explicit, transferable understanding.

Success looks like: you could hand all four pieces to another engineer, walk away, and the next component they ship would still look like it came from your kitchen.

Pitfalls.
Inventing tokens instead of extracting them. If a duration or spring value in your token file doesn't trace back to something you actually tuned and tested in an earlier rung, it's a guess wearing a system's clothes. Pull from your bench work, not from thin air.
Too many tokens. Five durations, six easings, and four springs is not a system, it's the same chaos with extra steps, because nobody can remember when to use versus. A real system is small enough to memorize. If you can't name the situation each token is for in one phrase, cut it.
A library that's a features list, not a quality bar. Adding a tenth component while your third one still snaps under rapid clicking makes the library worse, not better, inconsistency compounds. Every component in the library must clear L8/L9, or it doesn't ship in the library, full stop.
Docs that describe what exists instead of deciding what should happen. "We have three durations: 120ms, 220ms, 400ms" is a changelog. "Use fast for anything the user expects to feel instant, under their finger" is a decision. Write the second kind.
Treating the teaching piece as optional or as a summary. A recap of what you built teaches nothing. A teaching piece has to expose the reasoning and the wrong turns, the parts that were actually hard, or it doesn't do the job of converting feel into transferable knowledge.
Stopping the taste development loop once the system ships. The system is a snapshot of your taste on the day you wrote it. If you stop collecting references and rebuilding hard things, the system calcifies while the state of the craft moves on. The practice in this lesson has no finish line by design.
Forgetting the reduced motion and performance bars from L9 in the "final" library. It's easy to let the polish slip in the rush to consolidate. Re verify every promoted component against and a real frame rate check before calling it done, consolidation is exactly when regressions hide.

Terms used.

motion tokens, a small named vocabulary of durations, easings, and spring presets that every component draws from, making motion consistent across a product without relying on memory.

motion language, the documented set of principles and tokens defining what a product's motion should feel like and when to use which preset; what turns many animations into one coherent system.

spring preset, a named, reusable spring configuration (stiffness/damping/mass) tuned once and reused everywhere that feel is called for, rather than re tuned per component.

design tokens, the general pattern (borrowed from visual design systems) of naming a small set of values, color, spacing, type, and here, motion, so consistency is structural rather than remembered.

component library, here, the specific subset of built interactions that has been hardened to a shared quality bar (interruptible, compositor safe, accessible) and is trusted for reuse without re review.

taste development loop, the ongoing, never finished practice of collecting reference interactions, deconstructing details, rebuilding hard things, and teaching, the habit that keeps craft improving after any single system ships.

velocity handoff, (from L8) handing a dragged element's release velocity to a spring so the settle continues the gesture's motion without a discontinuity; used here in the drawer's dismiss on fling logic.

layout animation, (from L5) Motion's automatic FLIP based animation of position/size changes, used in the library's list add/remove/reorder component.

prefers reduced motion, (from L9) the accessibility signal every promoted library component must honor with a real reduced path, not just removed motion.

Going deeper.

This lesson is the convergence point of the ladder, so the right next steps are less about new technique and more about depth and community:
animations.dev (Emil Kowalski), revisit Module 4, "Good vs Great Animations," specifically its treatment of orchestration and consistency across a whole product; it's the closest existing material to what a shipped motion system should feel like end to end.
devouringdetails.com, keep this as your standing reference manual, not a one time read. Its "Drawing Inspiration" principle is effectively the taste development loop formalized; revisit it whenever your reference collection goes stale.
interfacecraft.dev, the membership library most directly about craft as an ongoing discipline rather than a technique to learn once; its framing of "products that are loved" is the spirit behind writing the motion language doc, not just the tokens.
The sibling guide, (Interaction Design & Microinteractions, Making an Interface Feel Alive) is this guide's theory companion: it covers feedback, states, affordances, microinteraction anatomy, and the interaction system from the design conceptual side. Where this lesson teaches you to build a coherent motion system, that guide's final rung teaches you to reason about one. Read them together.
For the mechanics beneath your compositor safe component library, the and accessibility guides (referenced back in L9) are worth another pass now that you're auditing a whole library instead of one component at a time.

The system you ship today will be wrong in a year, your taste will have moved past it. That's not a flaw in the exercise; it's the proof the practice is working.


Part 14. Debug.

Interface Craft: Debugging at Staff Level.
How motion actually breaks, flicker on unmount, jank that only shows on real hardware, springs that fight your own CSS, gestures that snap on release, and the ordered, evidence first way a staff engineer corners each one instead of nudging numbers until it looks okay.

Debugging motion is strange because half the failures aren't crashes or wrong output, they're feelings. "It feels cheap." "It hitches." "It fights me." The novice trap is to treat these as taste problems and respond by nudging durations and easing values semi randomly until the feeling goes away, which sometimes works and never teaches you anything. The staff engineer's move is to convert every one of these felt failures into a measurable one, a dropped frame, a repaint, a key change, a velocity discontinuity, because a measurable failure has a location, and a location has a fix. This playbook is about that conversion.

How this layer fails.

Motion has its own characteristic failure modes. Naming them precisely is half the battle, because each one has a different first move.
Jank (dropped frames). The animation's math is fine but the browser can't render it in 16ms, so frames drop and the motion stutters. Almost always caused by animating a layout triggering property (width, top, margin), doing expensive work on the main thread during the animation, or promoting so many layers that the compositor itself chokes.
Exit flicker and mount/unmount glitches. An element that should animate out instead vanishes instantly, or double renders, or flashes. In React this is the unmount problem (L05): the DOM node is gone before the exit animation can run, or AnimatePresence lost track because a key changed unexpectedly.
Spring vs tween conflicts. Two motion systems fight over the same property, a Motion layout animation and your own CSS transition both trying to own an element's position, or a spring redirecting into a duration tween. The symptom is a stutter, a snap, or a visible "double move."
Interruption failures. The animation looks perfect fired once, cleanly, and falls apart the instant a human interrupts it, spams a toggle, flicks a drawer open and closed, changes their mind mid drag. It restarts from zero, jumps, or fights the new input. This is the exact gap between "good" and "great" (L08).
Velocity handoff seams. A dragged surface follows the finger perfectly, then on release there's a visible discontinuity, the spring starts from zero velocity instead of inheriting the finger's momentum, so the motion "hits a wall" at the moment of release.
Device specific jank (prod only feel). Buttery on your laptop, stuttery on a real mid range phone. The single most common way motion "passes review" and still ships broken, because the reviewer's hardware had budget the user's doesn't.
Reduced motion breakage. With on, the interface either still swings large distracting movement (ignored the setting) or goes completely dead and stops communicating state changes (over applied it). Both are failures.

The triage sequence, the first 15 minutes.

Order matters, and the order is driven by a single principle: separate "is it broken" from "does it feel wrong," and separate "the math" from "the render," before you touch a single value.

First: reproduce it deliberately and name the failure mode. Trigger the exact interaction that feels wrong and match it against the taxonomy above. Is this jank, a flicker, an interruption failure, a handoff seam? You cannot debug "it feels off", you can debug "the exit flickers when I close it twice fast." Naming it picks your next move for you.

Second: decide whether it's a render problem or a logic problem, with a measurement, not a guess. Open the Rendering tab, turn on paint flashing, and trigger it. If the element repaints every frame, this is a render/cost problem, go to the Performance panel next. If it renders cheaply but still feels wrong, this is a logic/timing problem, the values, the keys, or the physics are wrong, and profiling won't help you. This one branch saves you from the most common wasted hour in motion debugging: profiling a problem that was never about performance, or eyeballing timing on a problem that was actually dropped frames.

Third, if it's a render problem: profile a throttled recording and read which frame stage blew the budget. Long layout blocks mean you're animating geometry, the fix is transform/opacity (L03). Long script blocks mean main thread contention. You look at which stage before you look at which line, because the stage tells you the category of fix.

Third, if it's a logic problem: slow it down until you can see it. Animations inspector to 10% global speed, or your own slow motion toggle, and watch the failure unfold frame by frame. A flicker that's invisible at 200ms is obvious at 2000ms. Why this order: you always cut the problem in half (render vs logic) with a cheap measurement before you invest in the expensive tool for either half.

Localizing the fault.

The domain specific bisection question is always: can I cut the search space in half with one cheap toggle? Motion gives you unusually sharp ones.
The paint flashing cut. One toggle tells you compositor vs main thread. That's the biggest single bisection in the domain, it eliminates half of all possible causes in ten seconds.
The isolation cut. Rip the suspect animation out of the page and reproduce it alone on a bench (your L04 playground is built for exactly this). If it misbehaves in isolation, the bug is in the animation itself, the values, the physics, the keys. If it behaves perfectly alone but breaks in the page, the bug is an interaction: something adjacent is invalidating layout, contending for the main thread, or fighting for the same property. This cut separates "my spring is wrong" from "my spring is fine but something else is stepping on it," which are completely different investigations.
The property cut. When you can't tell which property is expensive, animate them one at a time. Comment out the transform, leave the opacity; then swap. Whichever one, animated alone, still janks is your culprit.
The one vs many cut. For a choreographed sequence (L06) that stutters, drop it to a single element. If one element is smooth and the group janks, your problem is orchestration cost, too many simultaneous layers or staggered timers, not any individual animation.
The hardware cut. Reproduce on throttled CPU, then on a real device. If it only breaks throttled/on device, it's a budget problem, not a logic problem, no amount of re reading the code will reveal it, because the code is correct and the machine is just slower.

The hard bugs.

The exit animation heisenbug (key churn). An element flickers or fails to animate out, but only sometimes, and never when you're watching closely. The cause is almost always a key that changes when you didn't expect, a re render regenerates an ID, or a list re keys, and AnimatePresence (L05) sees the old element as gone and a new one arriving rather than one element leaving. How a staff engineer corners it: stop watching the animation and start watching the keys. Log or inspect the key across the renders that bracket the flicker. A stable key is the fix; the animation was never the problem. This is a heisenbug precisely because the observation (slowing down, adding logging) changes the render timing enough to hide it, so instrument the key, which is stable to observe, not the motion, which isn't.

The prod only phone jank. Flawless in review, janky for users. It's a heisenbug of hardware, not timing. How to corner it: never trust your own machine as the last word. Profile throttled by default, and keep one genuinely mid range physical device around to test on. The frame budget that's invisible on your laptop is the entire problem on the phone, you can only see it by removing the budget, either by throttling or by using the slower hardware.

The spring CSS turf war. An element stutters or double moves because two systems both believe they own its position, a Motion layout animation and a CSS transition on the same property, most classically. How to corner it: the isolation cut plus the property cut. Establish that exactly one system should own each animating property, then find the second owner and remove it. The tell is a motion that looks like two slightly offset copies of the same move; that's two controllers, not one bug.

The velocity handoff seam. A dragged surface hits a wall on release instead of flowing into its settle. The finger's motion and the spring's motion are two segments that don't share a velocity at the seam (L08). How to corner it: slow it to 10% and watch the exact release frame. If the surface is moving fast under the finger and then momentarily stops before the spring pulls it, the release velocity isn't being handed to the spring, the spring is starting from zero. The fix is conceptual (the spring must inherit the gesture's velocity at release), and the slow motion view is how you see the seam you're feeling.

The rapid repeat collapse. Everything's fine until a user spams the trigger, and then animations pile up, fight, or freeze. How to corner it: reproduce it on purpose, this is the whole point of L08's hardening. Fire the trigger as fast as you can and watch with the FPS meter and slow motion. The failure is usually that each new trigger starts a fresh animation instead of redirecting the in flight one, which is the structural argument for springs (L04): a spring redirects, a queued tween pile up doesn't.

False trails.

Motion has a few symptoms that reliably point people at the wrong cause. Knowing them saves hours.
"The animation is too slow, so I'll shorten the duration." Often the real problem is dropped frames, not duration, a 300ms animation that drops half its frames feels slow and laggy, and shortening it to 200ms just gives you a shorter laggy animation. Measure for jank before you touch duration.
"It janks, so my easing is wrong." Easing and jank are unrelated axes. Easing is how the motion spends its time; jank is the browser failing to render the frames. A janky animation with perfect easing still janks. Check the render path first; only tune easing once the frames are landing.
" will fix the stutter, so I'll add it everywhere." promotes layers, and layers cost memory; sprinkle it widely and you can cause jank by overwhelming the compositor, producing the exact symptom you were trying to cure. If adding it made things worse, that's your answer, it's a scalpel, not a seasoning (L03).
"It's smooth for me, so it's fine." The most expensive false trail in the domain. Your machine's spare budget is hiding the problem, not proving its absence. "Smooth for me" is never evidence until it's "smooth throttled" or "smooth on the phone."
"Reduced motion is broken, so I'll disable all motion when it's set." Over correction. The user asked for reduced movement, not a dead interface (L09); killing the state change feedback trades one failure for another. The tell that you've over applied is that the reduced path stops communicating what changed.

When to stop debugging.

A staff engineer knows that motion bugs are almost never incidents, a janky drawer is a quality problem, not a page down, so the calculus is different from a production outage. But the mitigate first instinct still applies in two shapes:

Ship the reduced version, keep root causing the full one. If a specific animation janks on real hardware and you can't corner it before the release, the staff move is to gate it: ship the interaction with the motion simplified or removed (which the path you already built gives you for free), and keep the janky version behind a flag or on a branch to fix properly. A missing animation is invisible to users; a stuttering one actively cheapens the whole product. Degrade to still, not to broken.

Stop chasing the last 5% of feel when it's stopped being a bug and become a preference. L07 is explicit that the final 20% of a rebuild is where the craft lives, but there's a point past which you're no longer closing a measurable gap and are instead relitigating taste against a reference that maybe you shouldn't match exactly anyway. When the frame by frame diff shows you're within a frame or two and the remaining difference is arguable, that's a stopping point, not a failure. Log what you tried so the next person doesn't rediscover the same dead ends.

How you preserve evidence while stabilizing. Before you gate or simplify a broken animation, capture the proof: save the throttled Performance recording that shows the dropped frames, and screen record the failure itself at high frame rate so the misbehavior is scrubable later. The instinct to just "turn it off and move on" throws away exactly the evidence the real fix will need, and motion bugs are heisenbugs often enough (key churn, hardware specific jank) that a reproduction you captured today may be one you cannot reproduce on demand next week. Capture first, then stabilize.

See also.
Tools, the instrument panel these investigations run on
Concepts ladder, the rung structure this playbook keeps pointing back into./web performance/ index.md, the 60fps budget, the frame lifecycle, and profiling mechanics underneath the jank work./browser rendering pipeline/ index.md, layout / paint / composite, the model behind every render vs logic cut./accessibility/ index.md, the contract and what "reduced, not none" actually owes users


Part 15. Tools.

Interface Craft: Tools.
The staff engineer's instrument panel for motion work, what you reach for to see a frame you'd normally never notice, prove where 16ms went, and tell a spring that feels wrong from a spring that's actually dropping frames.

Motion is the one craft in frontend where your own eyes are both your primary instrument and your least trustworthy one. An animation that stutters on a mid range Android but glides on your M series laptop will pass every "looks good to me" test you run at your desk and fail every user who paid for the product. So the toolbox here is really two toolboxes stacked: the ones that slow time down enough for your trained eye (from L01) to actually see what's happening, and the ones that replace your eye entirely with numbers when your eye can't be trusted. A staff engineer knows which of the two a given question needs, and never confuses "I felt a hitch" with "I measured a dropped frame."

The toolbox at a glance.

Core tools, deeply.

Screen recording and frame by frame scrubbing.

What it is. A screen capture of an interaction, played back slowly enough that you can step through it one frame at a time. This is the foundational instrument of the whole craft, the thing rung one is really teaching you to use.

How a staff engineer actually uses it. Not to admire the interaction, but to interrogate it. You capture the real thing at the highest frame rate you can, then scrub. The questions you ask are specific and always comparative: Is the exit faster than the entrance? Does the motion begin a beat before the finger lifts, meaning it read intent rather than reacted to an event? Where exactly is the overshoot, and how many frames does the settle take? When you're rebuilding (L07), you don't eyeball your version against the reference, you record both and scrub them in the same tool, side by side, because the 20% gap that separates "close" from "matches" lives in a difference of two or three frames that you cannot hold in memory long enough to compare from recall.

One power move. Put your rebuild and the reference on the same timeline, aligned to the frame where each begins, and step through them together. The gap stops being a vibe and becomes a countable number of frames at a specific moment, which is a bug you can fix, not a feeling you can chase forever.

Its blind spot. A recording tells you nothing about cost. A janky animation and a buttery one can look identical in a recording that was itself captured at an inconsistent frame rate, and a recording can't tell you whether the smoothness you see will survive on a slower device. It shows you the what, never the how much it cost to render.

The DevTools Performance panel.

What it is. The recorder that captures a timeline of everything the browser did, scripting, style, layout, paint, compositing, during a slice of activity, and lays it out as a flame chart against the frame boundaries.

How a staff engineer actually uses it. The tutorial usage is "record, look at the big red bars." The real usage is frame accounting. You have roughly 16ms per frame to hit 60fps, and this panel is where you find out which stage ate the budget. You record the interaction, find the frames that ran long, and read which stage dominated them. Long purple/layout blocks mean you're animating a geometric property and forcing reflow, the exact mistake L03 warns against. Long yellow/scripting blocks during a CSS animation mean JavaScript is contending for the main thread while your animation needs it. The skill is reading the flame chart as a story of one frame, not as an aggregate.

One power move. Record on a throttled CPU (4x or 6x slowdown), not native speed. Jank hides at native speed because your machine has budget to spare; throttling collapses that headroom and surfaces the dropped frames a real user's phone would drop, before they ship instead of after.

Its blind spot. It tells you a frame ran long and which stage caused it, but it won't tell you the fix is "use transform instead of top", that's craft judgment you bring. And it measures your machine under your conditions; a clean profile on your laptop is evidence, not proof, until you've throttled or tested on real hardware.

The Rendering tab, paint flashing and layer borders.

What it is. Live overlays. Paint flashing highlights, in real time, any region the browser is repainting. Layer borders outlines every element the browser has promoted to its own compositor layer.

How a staff engineer actually uses it. This is your lie detector for the single most important claim in the whole domain: "this animation is on the compositor." You turn on paint flashing and trigger the animation. If the animating element flashes on every frame, you are repainting, your "transform only" animation isn't actually transform only, or something adjacent is invalidating. If it doesn't flash, the compositor is handling it and you've earned your smooth motion. Layer borders is the companion check: it shows you what actually got promoted, which is how you catch that you sprinkled too widely and forgot to remove.

One power move. Toggle paint flashing on during a code review of someone else's motion PR and just use the feature. Green flashing everywhere on hover is a repaint problem the author never saw because their machine absorbed it. You'll catch in ten seconds what a code diff can't show.

Its blind spot. It shows you that something repaints or that a layer exists, not the memory cost of those layers, and not whether the paint is expensive or trivial. A tiny cheap repaint and a full screen expensive one flash the same color.

The spring playground.

What it is. A live bench where the same element animates under a spring whose stiffness, damping, and mass you control with sliders, so you can feel each parameter's contribution in isolation. You build this yourself in L04; it becomes a permanent instrument.

How a staff engineer actually uses it. You never tune a spring by typing numbers into a component and reloading. You tune it on the bench, in isolation, with the interruption case built in, because a spring's whole reason to exist (L04, L08) is graceful interruption, and a playground that only fires the animation cleanly is testing the one case that never reveals anything. You drag the target mid flight and watch whether the redirect carries velocity or snaps. Once it feels right, then you lift the numbers into the real component.

One power move. Bake your spring presets into named tokens the moment they feel right (L10), "smooth," "bouncy," "stiff", and tune future springs by starting from the nearest preset rather than from scratch. You stop rediscovering the same three good springs over and over.

Its blind spot. The bench animates one clean element in isolation. It cannot tell you how the spring will feel when it's fighting your own CSS transitions, contending for the main thread under load, or handing off from a real drag gesture whose velocity is noisier than a slider's. Feel it on the bench, but confirm it in the component.

The Animations inspector.

What it is. A DevTools panel that surfaces every running animation with its real timeline, lets you scrub it, and slow global animation speed down to a fraction.

How a staff engineer actually uses it. Two jobs. First, reverse engineering: point it at a live site whose transition you admire and read the actual duration and easing off the timeline instead of guessing, the fastest possible start to an L07 rebuild. Second, debugging your own: slow global speed to 10% and watch your "instant" 200ms transition unfold, which is how you catch a flicker, a double fire, or a stagger that's off by 20ms that plays too fast to see at full speed.

One power move. Slow to 10% and trigger the animation repeatedly, fast, while it's slowed. Double fires and key change flickers that are invisible at speed become glaring when each play takes two full seconds.

Its blind spot. It reads declarative CSS and Web Animations timelines cleanly; JavaScript driven, per frame spring motion (the L04/L05 substrate) doesn't always surface as a tidy scrubable timeline, because there's no fixed duration to scrub. For those, the playground and the Performance panel are your instruments.

Choosing under pressure.

"It feels janky but I can't say why." Performance panel first, throttled, always. Do not start reading code, and do not start "optimizing." Record the janky interaction on a slowed CPU, find the long frames, read which stage dominated. Jank is a measurement, and you localize it before you theorize about it. (More on this discipline in debug.md.)

"Is this animation actually cheap?" Rendering tab, paint flashing on. Trigger it, watch for per frame flashing. Ten seconds, definitive. This is faster and more honest than reading the CSS and reasoning about whether a property is compositor friendly.

"This spring feels off." The playground, not the component. Isolate it, get the interruption case in front of you, tune by feel. Trying to tune a spring in situ, reload, trigger, judge, edit, reload, is slow and contaminated by everything else on the page.

"I need to match this exact feel." Record the reference and open the Animations inspector on it if it's a live site. Get the real numbers or the real frame count, then rebuild against a side by side capture. Never rebuild from memory of how it felt.

Setup that pays rent.

The staff move is that the incident is never the time to start instrumenting, the frame you're trying to catch has already gone by. Configure these before you need them:
Wire performance profiling into your actual workflow, not just an emergency. Get comfortable recording a Performance timeline on a routine interaction while everything's fine, so you know what a healthy flame chart looks like for your app. You cannot recognize a pathological frame if you've never looked at a normal one.
Make throttled hardware your default, not your exception. Keep CPU throttling on during development often enough that jank shows up while you're building it, not in a bug report three sprints later. The cheapest janky frame fix is the one you make before the animation ever merges.
Build the benches once and keep them. The easing playground (L02) and spring playground (L04) aren't one time exercises, they're standing instruments. Keep them in a scratch route in your project so tuning a new curve or spring is thirty seconds, not a fresh setup.
Put in front of your face from day one. Toggle the emulation on periodically as you build, so the reduced path is something you design alongside the full motion (L09) rather than retrofit under deadline. Retrofitted reduced motion is almost always a lazy "turn everything off," which throws away the state change cues that reduced motion users still need.
Keep the reference library alive. The 8 10 recordings from L01 are an instrument too: when you need to make something feel a specific way, having a curated shelf of "interactions that nail this feeling" turns an open ended design problem into a concrete diff against a known good reference. Add to it continuously; a stale reference shelf is a dull instrument.


Part 16. Dictionary.

Interface Craft, Motion, Micro interactions & the Details That Make Software Feel Right: Dictionary.

Plain English definitions for the terms used across this ladder, the vocabulary of easing curves, spring physics, and the CSS/Motion mechanics that turn code into feel.

@keyframes, CSS mechanism for a self running animation defined as a timeline of states; used for motion that plays on its own, like a pulse or spinner, as opposed to motion triggered by a state change.

AnimatePresence, A Motion component that keeps an element in the tree just long enough to animate its exit, solving React's underlying inability to animate a component as it unmounts.

choreography, The overall design of how multiple motions relate in time and space; the discipline that separates a crafted micro interaction from an assembled one.

compositor, The final stage of the browser's rendering pipeline, where pre painted layers are stacked, often on the GPU. Animating transform/opacity stays entirely on the compositor and skips the expensive layout and paint stages.

contained gesture, A gesture whose effect stays legible and reversible, so the user always feels where they are and can back out, a core principle of trustworthy direct manipulation.

cubic bezier, A CSS easing function defined by four numbers that shape an animation's acceleration curve. Learning to read those numbers lets you author custom curves and predict how they'll feel.

damping, The spring parameter for friction/resistance. Low damping overshoots and bounces before settling; high damping glides straight in with no oscillation.

duration, How long an animation takes. It's the easy half of a motion decision, easing is the expressive half, and most UI motion is shorter than beginners expect.

ease in, An easing shape that starts slow and accelerates toward the end; generally reserved for elements exiting the screen.

ease in out, An easing shape that starts slow, speeds up, then slows again before stopping; suited to motion that starts and ends in place, like a toggle or a menu opening and closing.

ease out, An easing shape that starts fast and decelerates to a stop; generally used for elements entering the screen, since it feels quick and welcoming.

easing, The velocity curve of an animation: how it distributes its time between start and end (slow then fast, fast then slow, or both). This is where most of the felt quality of motion lives, independent of duration.

FLIP, First, Last, Invert, Play: the technique behind automatic layout animation. The browser records an element's starting position, lets it jump to its new position, then animates backward from an inverted transform so the jump reads as a smooth move.

gesture following, Motion that tracks the user's finger or cursor 1:1 during a gesture (direct manipulation), making the interface feel physically connected to the user rather than merely reactive to it.

inferring intent, Designing motion that reads more than the raw event, using a drag's direction and velocity to predict what the user means and leaning the interface that way before the gesture finishes.

interface craft, The design engineer's hands on discipline of making software feel right through motion, micro interactions, and obsessive detail. It is implementation grounded and taste driven, distinct from abstract design theory (see interaction design, its theory companion).

interruptibility, The ability of an animation to redirect gracefully from its current position and velocity when re triggered mid flight, instead of snapping to a new start or restarting from scratch.

jank, Visible stutter caused by dropped frames, usually because an animation forces the browser to redo layout or paint work within its roughly 16ms per frame budget instead of staying on the compositor.

keyframes, See @keyframes.

layout animation, Motion's automatic animation of an element's position or size change (implemented via the FLIP technique) whenever its layout shifts for any reason, without the developer manually computing start/end coordinates.

linear, Constant velocity easing with no acceleration or deceleration. It reads as dead and robotic for UI because nothing physical moves at constant speed; reserved for continuous loops like spinners.

mass, The spring parameter for how heavy the animated object feels. More mass makes the motion more sluggish; less mass makes it feel light and quick to respond.

motion language, The documented set of principles and tokens defining what a product's motion should feel like and when to use which preset, what makes a hundred separate animations feel like they came from one mind.

Motion (library), The production React animation library formerly called Framer Motion, now published as the npm package motion and imported from. Provides variants, AnimatePresence, layout animation, and gesture/drag handling. Verify exact API signatures against current Motion docs, as the API is version sensitive.

motion tokens, A small named vocabulary of durations, easings, and spring presets (e.g. a "fast" token, a "bouncy" spring) that every component in a product draws from, so motion stays consistent without relying on memory.

opacity, A CSS property that, like transform, animates cheaply on the compositor. One of the two default safe properties (alongside transform) that great, jank free motion is built from.

orchestration, Coordinating the timing of multiple animating elements so they move as a considered sequence rather than a simultaneous, mechanical pop.

prefers reduced motion, A CSS/system level media query signaling that a user wants reduced movement, typically for motion sickness or distraction reasons. Honored by removing large sweeping movement while usually keeping feedback and state change animation intact, rather than killing motion entirely.

shared layout animation, A layout animation that makes an element appear to morph smoothly from one place or shape in the UI to another, as in the iOS Dynamic Island expanding or a card growing into a detail view.

spring, Physics based motion that pulls an element toward its target the way a real spring would, defined by stiffness, damping, and mass rather than a fixed duration. It settles when the physics say so, and absorbs interruptions gracefully because it's a continuous simulation, not a scripted timeline.

stagger, Offsetting the start time of each element's animation in a group by a few tens of milliseconds, so the group enters as an elegant cascade instead of appearing all at once.

stiffness, The spring parameter for how strongly the element is pulled toward its target. Higher stiffness produces faster, snappier motion; lower stiffness produces a gentler pull.

taste, A trained sensitivity to what feels right, built by looking hard at excellent work. Not innate, the perceptual foundation every other craft decision in this guide rests on.

transform, A CSS property (translate, scale, rotate) that can be animated entirely on the compositor without triggering layout or paint. One of the two GPU friendly properties, alongside opacity, that great UI motion is built from.

transition, CSS mechanism that animates a property automatically when it changes due to a state change (e.g. hover to active). The state driven counterpart to @keyframes' self running animation.

tween, Duration based animation that scripts a fixed journey from A to B along an easing curve. Precise and repeatable, but restarts jarringly if interrupted mid flight, unlike a spring.

variants, Named animation states in Motion that let a parent element choreograph its children by name, so a whole group (like a menu and its items) can animate as one coordinated gesture.

velocity handoff, The polish move where a dragged element's finger/cursor velocity is handed to a spring the instant the user releases, so there's no discontinuity between "you're moving it" and "it's settling."

will change, A CSS hint telling the browser that an element is about to animate, so it can prepare a compositor layer in advance. Powerful but not free, applied narrowly to elements about to move and removed once the animation finishes.
