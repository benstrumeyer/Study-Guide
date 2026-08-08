# Motion Principles: Duration, Easing, and Choreography

> **Motion is a language, not a decoration**: every moving element is a sentence telling the user what just changed and why it matters.

**Tier:** Intermediate  ·  **Lesson handle:** A written motion spec for one real state transition — an item deleted from a list — naming every moving element, its duration, its easing curve, its place in the choreography sequence, and a one-paragraph justification of why a viewer understands "this was removed" without reading any text.

---

## Intuition

Picture a stage production. At the end of a scene, the set must change. Suppose the crew wheels in a new backdrop, drags a sofa off left, strikes a lamp on the right, and rolls in a piano — all at exactly the same moment. The result is visual noise. The audience's eye has nowhere to land. They don't follow the story; they watch a blur of simultaneous movement and wait for it to be over.

Now the director gives a different cue. First, the lighting dims just slightly — a single frame of anticipation. Then the sofa slides left, and as it clears the space, the backdrop descends. The lamp follows a beat later. Finally the piano arrives from the right, settling into place as the light comes back up. Each move has its own moment. The audience's eye is led, not overwhelmed. They understand without narration: the scene changed, something left, something arrived, this is where we are now.

That is choreography. And it is exactly the craft that separates interface motion that communicates from interface motion that merely decorates.

The same three variables the director manipulates — *how long each move takes*, *how each move accelerates and decelerates*, and *in what order the moves happen relative to each other* — are the three variables you control every time you animate a state transition. This lesson is about how to use them deliberately, not arbitrarily.

---

## What's actually happening

### Motion as communication, not decoration

The through-line of this lesson, the single idea that everything else hangs from: motion in an interface is a communication medium. It answers the implicit question every user asks when something changes on screen: *what just happened, where did it go, what is this new thing, and is it related to what I was looking at?*

When a row animates off the screen after you delete it, you are not adding a visual flourish. You are teaching the user the spatial model: this item occupied space, now it does not, the space is being reclaimed. When a detail panel slides in from the right, you are encoding direction: this panel came from the right edge, pressing back will return you right. When a button scales briefly on press, you are confirming receipt: I heard you, something is happening.

All of that communication can happen at a speed and style the user barely notices consciously — and that is the goal. Motion that earns its place is motion that the user would miss if you removed it, even if they can't articulate why. Motion that doesn't earn its place is motion the user notices *as motion*, as a thing that is happening before the content they actually want.

The test for any motion you add is always: *what does this communicate?* If you can't answer the question, the motion has nothing to say and should be cut.

### Duration: the short band UI motion lives in

Duration is the most counterintuitive variable when you first start thinking about motion deliberately, because the instinct is to think more duration = more dramatic = more impact. In interface design, that instinct is almost always wrong.

UI motion lives in a narrow band. On the short end, below roughly 100 milliseconds, motion disappears — the change happens too fast for the eye to register it as movement at all, and you might as well have done an instant cut. On the long end, above roughly 500 milliseconds for most common transitions, the motion stops feeling like a transition and starts feeling like a delay. The user's attention has arrived at the destination, but the animation is still running. They wait. The interface feels sluggish even when the underlying operation was fast.

The comfortable working band for most UI transitions sits between roughly 150 and 400 milliseconds. Within that band, duration is not a slider you set by feel — there are meaningful gradations:

**Very short (100–150 ms):** Micro-responses. A button's pressed state. A checkbox ticking. A tooltip appearing. These are acknowledgments, not transitions. The feedback needs to be perceptible but should not interrupt the user's flow at all.

**Short (150–250 ms):** Standard transitions. An element entering or leaving a contained region. A drawer opening. A card flipping. This is the workhorse range. Most transitions that feel "right" live here.

**Medium (250–400 ms):** Large or complex transitions. A full-page navigation. A modal appearing. An element moving a significant distance across the screen. The longer duration gives the eye time to track the movement and build the spatial model.

**Long (400 ms and above):** Use with clear purpose. A storytelling moment. An intentional pause. An onboarding animation. At this length, the motion is no longer incidental — it is a deliberate act of communication, and it must earn the time it takes.

Duration also scales loosely with distance and size. An element moving across the full width of a screen needs slightly longer than one moving a few pixels, not because physics demands it, but because the eye needs time to track the journey. An enormous card animating into view takes slightly longer than a small chip. These are not rigid rules with formula values — they are intuitions about perceptibility, about giving the eye enough time to complete the parse.

The felt difference between a 200 ms transition and a 400 ms transition is enormous in practice, even though the absolute difference is a fifth of a second. Sit with a transition at both values and the longer one will feel conspicuously heavy. This is one of the cheapest places to improve the feel of an interface: audit durations and cut anything that has drifted above 350 ms for routine transitions.

### Easing: the acceleration profile is the carrier of feel

Duration tells you how long. Easing tells you how the motion is distributed across that time.

**Linear easing** is constant velocity — the element moves the same distance per unit of time from start to finish. It looks and feels mechanical. Nothing in the physical world moves with constant velocity except machines: conveyor belts, trains on flat track, factory arms. When your interface elements move linearly, they feel manufactured, robotic, inhuman. Linear is almost never the right choice for UI transitions. Its one legitimate use case is things that should feel mechanical: a progress bar advancing at a constant measured rate, a loading indicator cycling on loop.

**Ease-out (decelerate)** means the motion starts fast and slows into its resting position. This is the physics of the physical world: you throw something, it arrives, it decelerates as it settles. A ball rolling to a stop. A door pushed open swinging to rest. Ease-out is the natural curve for *entrances* — elements arriving on screen, panels opening, menus appearing. The fast start means the user's eye catches the motion immediately. The slow finish means the element arrives gracefully, settling rather than slamming. This is the default curve you should reach for first when something new appears.

**Ease-in (accelerate)** is the reverse: the motion starts slow and accelerates. This is the physics of departure: a car pulling away from a stop, a ball thrown into the air. Ease-in is the natural curve for *exits* — elements leaving the screen, panels closing, items being dismissed. The gradual start gives the user a moment to register that something is leaving before it's gone. The fast finish means the exit is clean — the element doesn't linger.

**Ease-in-out (both)** starts slow, speeds through the middle, and slows again at the end. This is a complete journey — departure and arrival — appropriate for elements that travel a distance *within* the same screen: a modal repositioning, a card sliding from one column to another, an element that is being reordered. It feels deliberate and contained.

The common mistake with entrances is applying ease-in — starting slow means the motion is barely visible at the moment it starts, and the user misses the beginning of the transition. The element seems to materialize from nothing and then rush to its position. Ease-out solves this: the fast start makes the entrance visible immediately, the slow arrival makes it feel natural.

The mistake with exits is applying ease-out — the element decelerates as it leaves, lingering on screen. Ease-in makes exits clean. The element accelerates away.

### Easing as a spectrum, not a binary

It's tempting to treat easing as one of four modes: linear, ease-in, ease-out, ease-in-out. In practice, each of those is a family with a spectrum from gentle to dramatic.

A gentle ease-out barely decelerates — the element arrives with most of its velocity intact, feeling brisk. A dramatic ease-out starts very fast and nearly halts before reaching its final position, feeling elastic and springy. Both are "ease-out." The choice between them is a choice about character: is this interface crisp and efficient, or playful and expressive?

The underlying math of an easing curve is a cubic bezier — a mathematical description of how the velocity changes over time. You don't need to understand the math to use easing well, but you do need to know that the curve shape is the variable you're actually tuning. Tools that expose easing curves visually — showing you the velocity ramp as a graph — let you develop intuition for what different curves feel like before you commit.

The key concept is the **acceleration profile as the carrier of feel**. The same transition at the same duration but with a different easing curve feels like a different interface personality. An aggressive ease-out feels energetic and direct. A gentle ease-in-out feels measured and confident. Linear feels cold. A dramatic spring (which overshoots and bounces back) feels playful but can read as childish on serious professional tools. These are not aesthetic preferences in a vacuum — they are personality choices that either reinforce or undermine the product's character.

**Spring and elastic motion** deserve a note here. Spring-based easing — where the element overshoots its destination and oscillates before settling — is attractive and feels physically satisfying on small, contained UI elements: a toggle snapping into place, a bottom sheet bouncing lightly as it arrives. It becomes a problem on structural layout changes. When a list collapses and the remaining items spring into place and then oscillate, the user is watching physics, not understanding layout. Spring motion on structural changes creates the feeling that the interface is unstable. Reserve it for small, decorative confirmations.

```css
:root {
  --ease-out: cubic-bezier(0.0, 0.0, 0.2, 1);  /* entrances */
  --ease-in:  cubic-bezier(0.4, 0.0, 1, 1);    /* exits */
}
.row--exiting {
  transition: opacity 200ms var(--ease-in), transform 200ms var(--ease-in);
  opacity: 0;
  transform: translateX(-8px);
}
.row--reflow {
  transition: transform 180ms cubic-bezier(0.4, 0.0, 0.2, 1);
  transition-delay: 140ms; /* starts 80% through the exit above */
}
```
*Named curves for entrance/exit, plus a delayed reflow transition — the delay is what creates the overlap the choreography section below describes.*

### Choreography: sequencing so the eye follows the story

Choreography is what happens when more than one thing moves.

The naive implementation of any transition animates everything simultaneously: all elements fade, slide, and scale at once. The result is unparseable. The user's eye doesn't know where to look, and the transition conveys nothing except that a lot changed at once.

Deliberate choreography means making decisions about:

**1. What moves and what does not.** Not every element in a scene change needs to animate. Elements that are not part of the story being told should hold still. Motion draws the eye; you want the eye drawn to what changed, not to everything on screen.

**2. Sequencing.** Which element moves first? Sequencing encodes causality. When a row is deleted: the row animates out first, then the remaining rows shift to close the gap. In that sequence, the removal causes the reflow — the causality is legible. If both happened simultaneously, the gap closure would start before the removal was even registered.

**3. Staggering related elements.** When you have multiple elements of the same kind — a list of cards, a row of chips, a stack of items — and they all need to animate, stagger their start times by a small fixed interval rather than starting them all at once. A stagger of 30–60 milliseconds between items creates a visual wave that reads as "these are related items behaving as a group." Stagger too much (more than 100 ms between items) and the list feels like it's loading one by one; stagger too little and you're back to simultaneous.

**4. Shared-element transitions.** A shared-element transition is when an element is visibly the same element in two different states. The canonical example: a card in a grid that expands into a detail view. Rather than the card disappearing and the detail view appearing — two separate events that the brain has to explicitly connect — the card itself appears to transform into the detail view, growing and repositioning. The user understands: *this is still the same thing, just seen differently now.* Shared-element transitions are the most powerful choreography tool for communicating spatial identity across navigation states.

### Borrowing from the twelve principles of animation

The Disney animators of the 1930s codified a set of principles for making hand-drawn characters feel alive and physically believable. These principles are now considered canonical grammar for anyone working with motion — not just animators, but interface designers. You don't need to memorize all twelve, but three of them map directly onto UI motion craft:

**Anticipation** is a preparatory movement before the main action. A character winds up before throwing. A door handle rotates before the door swings. In UI, anticipation is subtle: a list item that compresses very slightly before it slides out is communicating "this is about to leave" before it does. Anticipation gives the eye a moment to prepare. It's used sparingly in interfaces — mostly for significant, irreversible actions where you want the user to have a beat of awareness.

**Follow-through** is the continuation of movement past the stopping point — the elements that were connected to the main element continue moving briefly even after the main action is complete. A row exits a list and the remaining items follow-through, settling slightly past their new positions before snapping back. This is physically accurate to the way things behave when other things stop pulling on them, and it reads as weight and mass.

**Staging** is the principle that movement should be arranged so the audience's eye is drawn to the most important action. In UI, staging means: animate what changed, keep still what didn't, and sequence so the causally important event happens first. If you delete a row and the most important information is that the row is gone, the row's exit should be the first and most prominent motion. The reflow is secondary.

**Ease-in-out** (sometimes called slow in, slow out in animation contexts) is in the Disney list too — the idea that moving objects have inertia, that they accelerate away from rest and decelerate into it. This is the physical-world intuition that drives the ease-out/ease-in defaults above. The animators codified it because it makes drawn motion feel plausible. The same principle makes interface motion feel plausible.

### Motion that directs attention versus motion that competes with content

There are two failure modes for motion in terms of what it does to the user's attention:

**Invisible motion** is motion so fast, so subtle, or so poorly timed that it fails to communicate anything. The row disappears before the user registers it was there. The panel slides in at the wrong moment, when the user's eye was elsewhere.

**Competing motion** is motion so prominent, so prolonged, or so pervasive that it draws attention away from the content the user is trying to use. Three panels all sliding simultaneously. Every card in a list animating on every page load. A sidebar that takes 600 ms to open while the user watches and waits.

The goal is a third category: **motion that directs**. Motion that is perceptible enough to catch the eye at exactly the right moment, brief enough to release attention quickly, and purposeful enough that what the eye sees is the change that matters, not the motion itself.

Directing attention through motion requires knowing what changed (the anchor for the sequence), designing the motion to start at that change and let secondary changes follow, and trusting that you do not need to make the motion large or long to make it noticed. Perceptibility and prominence are not the same thing. A 200 ms slide is perceptible. It does not need to be 400 ms to be noticed.

---

## The workflow (copy this)

Work through these steps in order every time you need to design a state transition.

**Step 1: Name what changed.**
Write one sentence: "The user [action], and as a result [what is now different in the UI]." For a list delete: "The user tapped delete, and as a result the row is gone and the remaining rows occupy that space." This sentence identifies every element that needs to communicate the change.

**Step 2: Identify the elements that move.**
List them explicitly. For a list delete, the moving elements are: (a) the deleted row, (b) the rows below it that shift up to fill the gap. Elements that do not move: everything else on screen. Decide consciously to hold them still.

**Step 3: Sequence the elements by causal order.**
Which event is the cause and which is the effect? The row leaving causes the gap. The rows shifting closes the gap. Sequence: row exits first. After the exit completes (or slightly before it finishes — experiment here), the remaining rows shift up.

**Step 4: Assign a duration to each element's motion.**
Start with the range appropriate to the element's visual size and travel distance. A single row height is a short distance; 200 ms is a reasonable starting point. The reflow of remaining rows is also a short distance; 150–200 ms. Adjust after seeing it in motion.

**Step 5: Assign an easing curve to each element by role.**
The deleted row is an exit: ease-in. The remaining rows shifting up are an in-place repositioning: ease-in-out. If the rows were arriving for the first time, they'd be ease-out; because they're repositioning (not entering), ease-in-out fits better.

**Step 6: Choose the stagger or overlap between elements.**
For a single delete followed by a reflow, the overlap can be zero (row exits, then rows reflow) or slight (rows begin shifting when the deleted row is 70% through its exit). The slight overlap feels more fluid; the zero overlap feels more legible. Try both. For a batch delete of multiple selected rows, stagger the exits by 30 ms between rows before the reflow.

**Step 7: Compare against two baselines.**
First, watch an instant cut (no animation). What information is missing? If the cut is fine, reconsider whether the animation is necessary. Second, apply linear easing to everything. It will feel mechanical. This is why you're using ease-in and ease-in-out.

**Step 8: Check that the motion is describing the change, not performing.**
If someone unfamiliar with your design watched the transition, would they understand "something was removed"? If not, the choreography isn't telling the story.

**Step 9: Run the transition at full speed many times in a row.**
UI motion is experienced repeatedly, not once. A 350 ms transition may feel fine on first viewing and exhausting on the fiftieth. If it feels slow after repeated exposure, reduce duration. If it feels abrupt, add 30 ms. Iterate until it disappears into the background — noticed only if absent.

---

## Produce the artifact

Write this spec before you write code. Fill in every field. If you can't fill in a field, you haven't made the decision yet.

```
Motion Spec: List Item Delete Transition
=========================================

Trigger: User confirms delete action on row [N].

Elements in motion:
-------------------
Element A: The deleted row
  Role: Exit
  Duration: 200 ms
  Easing: Ease-in (accelerates away; clean departure)
  Motion: Fade to 0 opacity + slide 8px toward the left edge
    (the lateral slide encodes directionality — "pushed out")
  Starts: At t=0 (immediately on confirm)

Element B: Rows below the deleted row
  Role: Structural reflow (in-place repositioning)
  Duration: 180 ms
  Easing: Ease-in-out (measured repositioning)
  Motion: Translate upward by one row height
  Starts: At t=140ms (80% through Element A's exit — slight overlap
    makes the sequence feel fluid rather than two separate events)

Stagger (if batch delete):
  If multiple rows are deleted simultaneously, stagger Element A
  exits by 30 ms per row (top to bottom), then trigger Element B
  reflow after the last row's exit is 80% complete.

Elements held still:
  - Column headers
  - Other rows above the deleted row
  - Any sidebar, toolbar, or surrounding content

What the viewer infers without reading text:
  The row occupies space and then does not. The slide-left + fade
  encodes "removed" rather than "moved somewhere else on screen."
  The rows beneath closing upward confirms the space is reclaimed.
  The viewer understands: a thing was taken out of this list,
  permanently, and the list has adjusted. No element telegraphs
  "saved" or "undone" — this is removal.

Does this motion earn its place?
  Yes: an instant cut from N rows to N-1 rows makes the transition
  ambiguous. The user may not notice which row disappeared, or may
  confuse "deleted" with "moved." The animation directs the eye to
  the departing row and encodes "exit" through ease-in + directional
  slide, making the operation unambiguous.

Sanity checks:
  [ ] Transition reads correctly at 1x, 0.5x, and 2x speed
  [ ] On repeated execution (5x in a row) it does not feel slow
  [ ] Instant-cut comparison confirms animation adds legibility
  [ ] Linear easing comparison confirms ease-in/ease-in-out adds
      naturalness
  [ ] No element starts with ease-in when it is an entrance
  [ ] Spring/elastic easing not used on structural layout
```

---

## Pitfalls

**Pitfall 1: Linear easing on everything**
The tell: transitions feel mechanical, robotic, or cold. Each element moves at constant velocity, arriving with no deceleration and departing with no acceleration. The UI feels like factory machinery.
Fix: Default to ease-out for entrances, ease-in for exits, ease-in-out for in-place repositioning. Reserve linear for things that are intentionally mechanical — progress bar advancement, repeating loader cycles.

**Pitfall 2: Ease-in on entrances**
The tell: elements seem to materialize and then rush into position. The start of the animation is nearly invisible because the motion is so slow at the beginning; by the time the user's eye catches it, it's already halfway through. Users miss entrances.
Fix: Entrances need ease-out. Fast start catches the eye immediately. Slow deceleration into the resting position feels like natural arrival. If you're reaching for ease-in, ask whether this element is entering or exiting — ease-in belongs on exits.

**Pitfall 3: Durations that make the UI feel slow**
The tell: the interface feels heavy. Users click something and then wait. Not because the operation is slow, but because the transition is long. Often the culprit is transitions above 350 ms on routine, repeated actions. A transition that takes 500 ms, repeated dozens of times per session, accumulates into genuine fatigue.
Fix: Run transitions repeatedly and see where your patience breaks. If you're impatient on the 5th repetition, cut 50–100 ms. Routine transitions should aim for 150–250 ms. Save longer durations for transitions that happen once or twice in a session and are meant to feel significant.

**Pitfall 4: Animating everything at once**
The tell: a transition fires and several elements all move simultaneously. The eye has nowhere to go. Users cannot tell what changed because everything changed at once. The transition communicates "chaos" rather than a specific event.
Fix: Sequence deliberately. Identify the causal anchor — the primary change — and let it lead. Give the secondary elements a slight delay (even 30–60 ms) so the eye finishes parsing the primary change before the secondary ones begin. Not everything needs its own animation; elements that are not part of the story should hold still.

**Pitfall 5: Decorative motion with nothing to say**
The tell: elements animate without the animation communicating anything the user needed to know. A card jiggles when it appears for no reason. A button pulse-fades on hover for brand reasons. The loading page has an animated logo that plays for two seconds before content appears. None of these answer "what changed?"
Fix: For every animation, ask: what does this communicate? If the answer is "nothing — it looks good," cut it. If you're not sure, do an instant-cut version and compare. If the instant cut is equally comprehensible, the motion was decorative.

**Pitfall 6: Spring/elastic easing on structural layout changes**
The tell: when items reflow — rows closing a gap, columns resizing, items reordering — they overshoot their new positions and bounce back. The interface feels physically unstable, like items are magnetically repelled from their resting positions. On repeated operations (like bulk deletes), the bouncing compounds into visual noise.
Fix: Reserve spring/elastic motion for small, contained, non-structural moments: a toggle snapping, a thumb locking into a notch, a notification chip arriving. For structural layout changes — reflows, resizes, reorders — use ease-in-out. The interface should feel like it knows where things belong, not like it's guessing.

**Pitfall 7: Ignoring the repetition tax**
The tell: you designed a transition in isolation and it feels great. After three weeks of daily use, it feels like friction. The motion that impressed in the demo is now in the way.
Fix: Design for the hundredth time, not the first. Run the transition thirty times in a row immediately after implementing it. If you're already impatient, cut duration. Transitions that happen on high-frequency actions — table row clicks, search queries, filter changes — should be at the shorter end of their duration band. Transitions on low-frequency significant actions — onboarding, destructive confirmations, major navigations — can afford slightly more presence.

---

## Terms used

- **Motion as communication**: the principle that interface animation exists to convey information — what changed, where it went, what caused it — rather than to add visual appeal.

- **Duration**: the length of time a transition takes to complete, measured in milliseconds. The variable that controls whether motion reads as instantaneous, fluid, or sluggish.

- **Easing**: the distribution of motion across a transition's duration; how the velocity changes over time. Determined by an acceleration profile, typically expressed as a cubic bezier curve.

- **Easing curve**: the mathematical description of how an element's velocity changes during a transition. Usually visualized as a graph of progress versus time.

- **Linear easing**: constant velocity from start to finish. The element moves the same distance every millisecond. Feels mechanical; rarely appropriate for UI transitions.

- **Ease-out**: the element starts fast and decelerates into its resting position. Matches the physical behavior of arriving objects. The default for entrances and new elements appearing on screen.

- **Ease-in**: the element starts slow and accelerates away. Matches the physical behavior of departing objects. The default for exits and dismissed elements.

- **Ease-in-out**: the element accelerates at the start, maintains speed through the middle, and decelerates at the end. Appropriate for in-place repositioning — elements that travel from one position to another within the same screen.

- **Acceleration profile**: the pattern of velocity change across a transition's duration. The variable that carries the "feel" of a transition — crisp, gentle, dramatic, mechanical, natural.

- **Choreography**: the deliberate sequencing and coordination of multiple moving elements in a transition so that each element has its moment and the combined motion is legible.

- **Stagger**: a technique where multiple related elements begin their animations at slightly offset start times rather than simultaneously, creating a wave-like effect that reads as "these are a group."

- **Sequencing**: the deliberate ordering of multiple motion events across a transition — deciding which element moves first, which follows, and how much overlap (if any) exists between them.

- **Shared-element transition**: a transition in which an element visibly transforms into another state or context, preserving its visual identity across the change, so the user understands the two states are the same underlying object.

- **Twelve principles of animation**: a set of principles codified by Disney animators describing how motion can feel physically plausible and emotionally expressive. Canonical reference for anyone working with motion.

- **Anticipation**: one of the twelve principles; a small preparatory movement before the main action, giving the eye a moment to prepare for what is about to happen.

- **Follow-through**: one of the twelve principles; the continuation of connected elements past the point where the main action stops, communicating weight and physical consequence.

- **Staging**: one of the twelve principles; the arrangement of motion so that the most important action is the most visible, directing the audience's attention to what matters.

- **Spring (motion)**: an easing profile where the element overshoots its destination and oscillates briefly before settling, mimicking the behavior of a physical spring. Appropriate for small, contained confirmations; problematic on structural layout changes.

- **Decorative motion**: animation that exists for visual interest rather than to communicate information. The failure mode is motion that looks good but says nothing, costing the user time without benefit.

- **Meaningful motion**: animation that communicates something the user needed to know — that something changed, where it went, that an action was acknowledged, what is now different.

- **Motion token**: a named, reusable motion value in a design system — a specific duration or easing curve that is referenced by name rather than hardcoded, so that changing it in one place propagates consistently.

---

## Going deeper

**Read:**
- Frank Thomas and Ollie Johnston's *The Illusion of Life* is the canonical source on the twelve principles of animation, presented with the Disney context that gave them origin. The principles are qualitative and the book is not about UI, but every chapter is directly applicable to interface motion.
- Google's Material Design motion guidelines document their approach to duration, easing, and choreography openly. Read it not as rules to follow but as a worked example of how a mature design system makes motion decisions explicit.
- The Val Head and Rachel Nabors writing on web animation (books, articles, conference talks) covers the CSS and SVG implementation side and connects principles to browser reality without inventing numbers.

**Practice:**
- Take any three transitions in your current product and write a motion spec for each using the template in this lesson. You cannot write the spec without making the decisions. Making the decisions reveals what you have not yet decided.
- Implement the same transition with four easing curves — linear, ease-out, ease-in, ease-in-out — and watch them at the same duration. Articulate in one sentence what each one communicates. This is the fastest way to build intuition for easing.
- Find a transition you've implemented that has been in production long enough that users have seen it hundreds of times. Ask three users what it "feels like." If they cannot describe it, it is likely either right (invisible) or wrong (confusing). If they use words like "slow" or "bouncy," you have a diagnosis.

**Bridge to Rung 6:**
This lesson covered motion that handles *instantaneous* state changes — actions that the system processes immediately and whose result can be shown right away. But most real applications spend significant time in between: the user has acted, the server is working, and nothing has happened yet from the user's perspective.

The techniques above tell you how to animate the *result* of an operation. They do not tell you what to do while the result has not yet arrived. That is the entire craft of Rung 6: matching feedback to wait time, distinguishing a 100 ms delay (where nothing is needed) from a 2-second delay (where a spinner earns its place) from a 30-second operation (where a progress indicator is required), and managing the user's *perception* of speed rather than only the actual speed. Motion principles give you the vocabulary for the moment of change; latency design gives you the vocabulary for the moments of waiting.
