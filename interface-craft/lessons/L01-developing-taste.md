# Developing Taste — Learning to See What Feels Right

> Before you can build motion that feels right, you have to be able to SEE it — this rung trains the eye and starts your personal reference collection of interactions worth stealing.

**Tier:** Beginner · **Lesson handle:** developing-taste

## Intuition

Think about the last time you noticed a car door close. You probably haven't, not really — not the sound, not the weight of it, not the little resistance right before it latches. But if you've ever ridden in a well-made car after a lifetime of cheap ones, you *felt* the difference the first time even if you couldn't say why. That's the gap this lesson lives in: the difference between noticing that something happened, and perceiving exactly how it happened.

Most people interact with software the way most people ride in cars — as passengers. A panel appears, a toggle flips, a list reorders, and the eye registers "thing moved" and moves on to the content. Design engineers — the people who get paid to make software feel expensive, considered, alive — do not watch this way. They watch the way a sommelier tastes wine, or a drummer listens to a mix: with attention deliberately narrowed onto the one dimension everyone else is filtering out. A sommelier isn't magic; they've just spent years training a specific kind of attention onto tannin and finish. You are about to start doing the same thing with motion.

Here's the useful reframe: **taste is not a personality trait, it's a trained perceptual skill**, and like any perceptual skill it responds directly to deliberate practice. You were not born able to hear the difference between a I-IV-V chord progression and a ii-V-I; you learned it by listening closely, over and over, to music you loved, until your ear organized sound differently than it used to. Motion is the same. The instant you start asking "why does this specific moment feel good" instead of "did something move," your eye starts organizing interfaces differently, permanently, and you cannot un-see it again. That's the whole goal of this rung. Every later lesson in this guide — easing curves, spring physics, the Motion library, choreography, rebuilding the greats — is a *vocabulary* for describing and reproducing things your eye has already learned to catch. Skip this rung and you'll spend the rest of the ladder copying numbers out of examples without knowing why they're right. Do this rung properly and every later lesson will feel like finally having words for something you already sensed.

One more piece of intuition, borrowed from Emil Kowalski's framing at animations.dev: *taste is not innate; it comes from exposure to good work, done deliberately.* You don't develop a trained eye by using software. You develop it by **studying** software — the way a painting student studies the old masters at a museum, standing close enough to see the individual brushstrokes, not walking past at gallery-tour speed. This lesson is your first trip to that museum, and the assignment is to walk slowly.

## What's actually happening

When you watch an interaction at normal speed, your brain does a huge amount of unconscious smoothing and summarizing. This is a feature for everyday life and a huge liability for craft study, because it means the exact details that separate "fine" from "exceptional" — a 40-millisecond stagger, an easing curve that's 10% snappier on exit than on entry, a shadow that grows before the element lifts instead of after — are precisely the details your perceptual system throws away as noise. To actually see them, you have to defeat your own smoothing, and there are three concrete techniques for that.

**1. Slow it down.** Screen-record the interaction and play it back at a fraction of speed — 0.25x is a good default, 0.1x for anything under 200ms. At normal speed a drawer's spring settle reads as "it stopped." At quarter speed you can see it overshoot slightly and glide back, and now you know it's a spring with fairly low damping, not a tween. Most operating systems and phones have a native slow-motion capture mode; if not, any screen recording opened in a video editor (even the free ones bundled with your OS) lets you scrub frame by frame.

**2. Scrub frame by frame.** Speed tells you the shape of a curve; frame-by-frame scrubbing tells you the choreography — the *order* things happen in. Does the backdrop fade in before or after the panel starts moving? Does the close button appear before the panel finishes its entrance, or only after? These sequencing decisions are almost never visible at real-time speed, and they are very often the entire reason an interaction feels "considered" instead of "assembled."

**3. Isolate one variable at a time.** When you first watch a great interaction, everything happens at once and your brain can't separate the contributing causes. So watch it multiple times, each time asking a single narrow question: *only* the duration this time. *Only* the easing shape next time. *Only* what's entering versus what's exiting. *Only* the stagger between siblings. This is the same discipline a mixing engineer uses when soloing individual tracks instead of listening to the full mix — you can't diagnose the bassline by listening to the whole band.

Underneath all three techniques is one habit that matters more than any tool: **naming what you see in specific, falsifiable language.** "That felt smooth" is not an observation, it's a shrug wearing the costume of an observation — it can't be argued with, tested, or reproduced, because it doesn't point at anything. Compare these two descriptions of the same drawer closing:

> Bad: "The drawer animation felt really nice and smooth."

> Good: "The drawer's exit is noticeably faster than its entrance — maybe 180ms out versus 280ms in — so it gets out of the way instead of lingering. There's no bounce on exit, but there was a slight overshoot on entry, which reads as energetic without feeling silly."

The second description is falsifiable — you could screen-record it, measure the durations, and check whether you were right. That's the difference between a critic and a fan, and it's the exact skill this rung installs. Notice too that the good description names a *principle*, not just a measurement: "exit is faster than entrance so it gets out of your way" is a rule of thumb you can now carry into your own work, independent of this one drawer. That's the payoff of specific language — it generalizes. Vague language doesn't generalize; it just describes one moment and evaporates.

A second thing that's "actually happening" here, worth naming explicitly: you are building a **mental library of reference points**, and reference points are how all expert judgment works, in any craft. A chef doesn't evaluate a sauce against an abstract ideal of "correctness" — they evaluate it against the hundred sauces they've tasted before, weighted toward the best ones. When you eventually tune a spring's damping value in L4, you won't be reasoning from first principles about differential equations — you'll be reaching for the *feeling* of a specific reference (say, the resistance of iOS's sheet-dismiss gesture) and adjusting numbers until your version matches that feeling. The reference library you start today is the raw material every later technical lesson will draw against. Without it, "make the spring feel more natural" is a directive with no target. With it, it's a diff against something you've actually studied.

## The workflow (copy this)

This is the repeatable loop. Use it on every interaction you study, not just for this lesson's artifact — it's meant to become a permanent habit, not a one-time exercise.

**Step 1 — Find something that made you stop.**
Not "this is fine," but the specific feeling of *"wait, that felt better than it needed to."* Good hunting grounds: a native OS interaction you use daily (opening an app drawer, pulling down to refresh, the keyboard sliding up), a well-funded consumer product (Linear, Arc, Vercel's dashboard, Apple's own product pages), or a specific, famous interaction people write about — the iOS Dynamic Island's expand/contract, or the "Family Drawer" pattern where a sheet's height smoothly resizes to fit its changing content. Don't manufacture examples from your imagination; work from real captures.

**Step 2 — Capture it.**
Screen-record it. On a phone, use the native screen recorder. On desktop, any built-in OS screen capture or a lightweight recorder works — you don't need anything fancy, you need footage you can replay and scrub. Capture the interaction cleanly: trigger it, let it fully settle, and if possible trigger it two or three times so you have multiple takes (a live drawer opening in slightly different conditions is more honest than one perfect take).

**Step 3 — Slow it down and scrub it.**
Drop the clip into any video player that supports playback speed control (0.25x) and frame-stepping. Watch it once at 0.25x for the overall shape. Then scrub frame by frame through the first 100ms — the beginning of a motion is where almost all of the "personality" lives, because that's where velocity and delay decisions get made.

**Step 4 — Ask the four questions.**
For every capture, answer these explicitly:
- *What triggered it, and did the motion begin before or after the trigger completed?* (Does it feel connected to your input, or does it feel like it's reacting after the fact?)
- *Is anything getting out of the way faster than it appeared?* (Exits are almost always quicker than entrances in great interactions.)
- *Is there a stagger or sequence, or does everything move as one block?*
- *Does anything overshoot and settle, or does everything ease cleanly to a stop?* (This tells you tween vs. spring — you'll formalize this distinction in L4.)

**Step 5 — Write two sentences that would survive an argument.**
Not vibes — a specific, falsifiable claim about *what* earns the feeling, in the style of the "Good" example above. If you can't point to a concrete detail, you haven't looked closely enough yet — go back to Step 3.

**Step 6 — File it.**
Add it to your inspiration library (built in the next section) with its annotation. Do this the same day you capture it — reference libraries that don't get filed immediately don't get filed at all.

Repeat this loop for the rest of your career, not just this lesson. The version of you at L10 will still be running Steps 1–6 on new interactions; the only thing that changes as you climb is that your explanations in Step 5 get more technically precise, because by then you'll have the vocabulary — easing curves, spring parameters, orchestration — to name the *mechanism*, not just the *feeling*.

## Produce the artifact

Build a living **inspiration library**: a folder of 8–10 captured reference interactions, each with a short, specific annotation naming the exact detail that makes it feel right. This is the seed of the taste-development loop you'll formalize into a full practice at L10 — treat it as something you'll keep adding to indefinitely, not a homework assignment you finish once.

**Folder structure.** Keep it dead simple — a flat folder of clips plus one markdown file that indexes and annotates them:

```
inspiration-library/
  001-ios-app-drawer-open.mp4
  002-linear-command-palette.mp4
  003-vercel-dashboard-toast.mp4
  004-ios-sheet-dismiss-drag.mp4
  005-family-drawer-resize.mp4
  006-dynamic-island-expand.mp4
  007-notion-page-transition.mp4
  008-arc-tab-hover.mp4
  009-spotify-now-playing-swipe.mp4
  010-stripe-checkout-success.mp4
  NOTES.md
```

**NOTES.md format.** One entry per capture, in this shape:

```markdown
# Inspiration Library

## 001 — iOS App Drawer Open
**Source:** iPhone, home screen, pulling up the app library
**What earns the feeling:** The icons don't all fade in together — they
stagger by roughly 20-30ms per row, top to bottom, so the drawer reads
as "unfolding" rather than "appearing." The backdrop blur ramps in
slightly ahead of the icon grid, which separates the two layers in time
and makes the depth read as real rather than flat.
**Category:** entrance, stagger, layering

## 002 — Linear Command Palette
**Source:** linear.app, Cmd+K
**What earns the feeling:** The palette doesn't scale up from nothing —
it's already full size but starts at 96% opacity-scaled and settles in
under 150ms, so it feels instant rather than "animated." There's no
bounce at all; this is a tool for power users and any overshoot would
read as slow, not playful. The restraint IS the taste decision.
**Category:** speed, restraint, context-appropriate motion

## 003 — Vercel Dashboard Toast
**Source:** vercel.com dashboard, after a deploy
**What earns the feeling:** The toast enters from the bottom with a
noticeable overshoot (springy), but exits with a plain, fast fade +:
a small downward slide, no bounce. The asymmetry is the whole point —
arriving is an event worth a little flourish, leaving is just cleanup.
**Category:** exit vs entrance asymmetry, spring vs tween

## 004 — iOS Sheet Dismiss Drag
**Source:** iPhone, Photos app, swipe-down-to-dismiss
**What earns the feeling:** The sheet tracks your finger 1:1 while
dragging — zero lag, zero smoothing — and only when you lift does a
spring take over, and it clearly inherits the velocity of your swipe:
a fast flick dismisses in one continuous motion, a slow drag settles
back if it doesn't cross the dismiss threshold. Nothing "restarts."
**Category:** gesture-following, velocity handoff, interruptibility
```

Aim for **8–10 entries minimum**, and deliberately choose a spread rather than 10 variations on the same idea — include at least one entrance, one exit, one drag/gesture-driven interaction, one that uses a stagger across multiple elements, and one that's a full page or view transition (not just a small component). This forces you to exercise the "four questions" from the workflow against genuinely different problems, which is what makes the library useful later rather than repetitive.

A note on scope for this rung specifically: **do not write any code yet.** This artifact is intentionally observational — video clips and prose annotations, nothing else. The temptation to jump straight to "let me try building this in CSS" is strong and it's the wrong move at L1; you'll get to build immediately in L2 and L3, once you have the vocabulary (easing, springs) to describe what you're reproducing instead of guessing. Right now the entire job is sharpening the eye. If you find yourself itching to write `transition: transform 0.3s ease-out` while annotating clip #004, that itch is a good sign — it means the eye is starting to demand a vocabulary. Write it down as a note in NOTES.md ("this feels like it wants a spring, not an ease curve") and come back to it once you've done L2–L4. That prediction, checked later, is one of the best ways to know your taste is actually calibrating correctly.

Keep this folder around permanently and treat it as append-only. When you reach L10 and formalize the lifelong taste-development practice, this is the folder that keeps growing — the same loop, just with sharper tools each time you run it.

## Pitfalls

**Mistaking "smooth" for the whole judgment.** Beginners collapse every quality of motion into a single axis: smooth (good) versus janky (bad). Smoothness is a performance property (you'll dig into this properly in L9), not a taste property — an animation can be perfectly smooth at 60fps and still feel cheap, robotic, or unconsidered because the *choreography* is wrong, not the frame rate. Don't let "it didn't stutter" satisfy your Step 5 write-up.

**Writing vague annotations.** "This felt premium" or "nice use of easing" are Step-5 failures — go back and reread the Bad/Good example above. If your annotation doesn't name a measurable, falsifiable detail (a duration comparison, a sequencing order, an overshoot-versus-clean-stop), it isn't done yet.

**Studying only your own platform's defaults.** If every capture in your library is an iOS system animation, you're studying one design language's taste, not motion in general. Deliberately include at least one native OS interaction, one web product, and one interaction from a totally different context (a game UI, a native desktop app) — the contrast between conventions is often where the sharpest insights show up, because it reveals which choices are "convention" and which are actually load-bearing for the feeling.

**Skipping the slow-motion step because "I can already tell what's happening."** You almost certainly can't, and this is the single most common way people shortcut this lesson and end up with a shallow library. The entire value of this rung is in the details real-time playback hides. If you're not surprised by at least one thing per capture when you watch it at 0.25x, you're moving too fast through the workflow.

**Treating this as a one-time homework assignment.** The rubric signal for this rung isn't "completed a folder of 10 clips once" — it's an ongoing sensitivity: noticing dead, linear, or over-long motion in shipped products *unprompted*, as you go about your day. If you finish this artifact and never touch the folder again, you've done the exercise but not installed the habit. Set a low-friction rule for yourself — "any time an interaction makes me stop, capture it before I forget" — and this becomes self-sustaining.

**Confusing "I could rebuild this" with "I understand why it works."** You don't need to know CSS or Motion yet to do this lesson well. Resist the urge to reverse-engineer the *implementation* this early — that's L5–L7's job, once you have the technical vocabulary. Right now, precision about the *feeling and its cause* is the entire goal; implementation guesses at this stage are usually wrong anyway and distract from the perceptual training.

## Terms used

**taste** — A trained sensitivity to what feels right, built by looking hard at excellent work; not innate, but the perceptual foundation every later craft decision in this guide rests on.

**interface craft** — The design-engineer's hands-on discipline of making software feel right through motion, micro-interactions, and obsessive attention to detail — implementation-grounded and taste-driven, as distinct from abstract design theory.

**reference capture** — A screen recording of a real interaction you're studying, meant to be replayed slowly and scrubbed frame by frame rather than watched once at normal speed.

**choreography** — The overall design of how multiple motions relate to each other in time and space; you're only observing it in this lesson, but you'll design it directly starting at L6.

**stagger** — Offsetting the start of each element's animation by a small delay so a group enters as a considered sequence instead of popping in all at once; one of the first patterns your trained eye will start catching.

**inferring intent** — Motion that reads more than the raw triggering event — for example, following a drag's direction or speed rather than just reacting to discrete start/stop events; you'll build this in L6, but you can already start spotting it by eye.

**velocity handoff** — The moment a gesture's speed (e.g., a fast flick) is carried into the motion that follows it (e.g., a spring settle), so the interaction never feels like it "restarts"; look for this specifically in any drag-to-dismiss interaction you capture.

## Going deeper

This lesson is the entry point to a discipline, not a closed loop — keep feeding it from real sources.

- **[animations.dev](https://animations.dev)** — Emil Kowalski's interactive web-animation course. Its very first module, Animation Theory, is built around exactly this question — *why do some animations feel better than others* — before a single line of CSS. Once you've built your first library here, that module is the natural next stop; it gives you the vocabulary (easing, purpose, taste) for the details you're currently only able to point at.
- **[devouringdetails.com](https://devouringdetails.com)** — an interactive reference manual of interaction and motion principles (inferring intent, interaction metaphors, simulating physics, motion choreography, and explicitly "drawing inspiration" as its own principle) demonstrated through real, production-quality React components. Treat it as a second museum to walk slowly through with the same Step 3/Step 4 discipline you just practiced.
- **[interfacecraft.dev](https://interfacecraft.dev)** — a membership library specifically about taste, intentionality, and craft-as-discipline in interface design, written by a designer with Wealthfront and Dropbox pedigree. Its whole premise — that products people love are the product of thousands of small, deliberate decisions rather than one big idea — is the underlying thesis of this entire guide, and this lesson is its starting move.

**Sibling guide:** if you want the conceptual, design-theory side of this same territory — feedback, affordances, the anatomy of a microinteraction, perceived performance, when to use optimistic UI, why restraint matters — that's covered end to end in **[interaction-design](../../interaction-design/_index.md)**, this guide's theory companion. That guide will teach you *what a microinteraction is made of and why*; this guide teaches you to *build it with your own hands and make it feel right*. Reading both is more efficient than either alone: interaction-design gives you the concepts, this guide gives you the craft to execute them.

From here, the ladder continues with **[Easing & Timing](./L02-easing-and-timing.md)** — the first lesson where your trained eye gets a real vocabulary (duration, cubic-bezier curves) to describe what it's already learning to see.
