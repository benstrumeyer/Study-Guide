# L08 — Gestures, Direct Manipulation, and Continuous Input

> **The hand expects physics**: when an interface element moves with your finger and coasts when you flick it, trust is built in milliseconds — break that contract once and it never fully recovers.

**Tier:** Advanced  ·  **Lesson handle:** End-to-end spec for one continuous-input interaction (swipe-to-delete or drag-to-reorder), covering element tracking, physical behavior at limits and on release, discoverability affordance, scroll conflict resolution, and non-gesture fallback.

---

## Intuition

Put a coin on a smooth table and slide it with your fingertip.

Notice what happens. The coin does not wait for you to finish moving and then respond. It does not animate into position after a half-second delay. It is under your finger, precisely where your finger is, at every single frame. When you flick it, the coin keeps moving after your finger lifts — it coasts — because it absorbed the momentum of your push. When it nears the edge of the table, the lip of the table resists it, and if you push hard enough it falls off. You know, without thinking about it, exactly what the coin will do before you do anything, because you have been living in a physics-governed world since birth.

This is the contract that gesture-based interfaces are making with the user. When you swipe a notification off a lock screen, or drag a card to reorder a list, or pinch a photo to zoom it, the user's hand has already imported a complete mental model of expected behavior from years of interacting with physical objects. Your job is not to teach them a new model. Your job is to honor the one they already have.

When that contract holds, the interface feels alive in a way that no amount of polished visual design can replicate. When it breaks — when the element lags behind the finger by even a few frames, or snaps to the final position instead of moving continuously, or ignores the momentum of a flick and just stops dead — the user does not consciously think "the interpolation timing is wrong." They think: "something is off about this." They lose confidence. They tap again, uncertain whether the first gesture registered. They are now in the doubt-loop that rung 1 of this guide warned you about — but at a more visceral, physical level.

This lesson is about designing gesture-based and continuous-input interactions so that they honor that physics contract completely: what it means to track input in real time, how to model physical behavior at limits and on release, how to make invisible gestures discoverable, how to resolve conflicts when two gestures compete, and how to ensure that every gesture interaction has a fallback path for users who cannot or prefer not to perform the gesture.

---

## What's Actually Happening

### Discrete input versus continuous input

Every interaction lands somewhere on a spectrum between fully discrete and fully continuous.

A discrete input is a point-in-time event. A button click, a keyboard keystroke, a tap on a checkbox — these deliver a single signal: "the user did a thing at this moment." The interface responds to the event, not to where the input currently is. Between the press and the release there is nothing to track.

A continuous input is a stream of position data over time. A drag, a swipe, a pinch, a scroll, a pointer-tracking hover — these deliver a new position on every frame for as long as the input is active. The interface does not respond once; it responds continuously, updating its visual state to reflect the current input position on every animation frame. The distinction sounds technical but it has enormous design consequences, because it means:

- The user can change their mind mid-gesture. They can start dragging left, correct to the right, or reverse entirely and let go back at the origin. A discrete interaction has no mid-flight state; a continuous interaction has a fluid mid-flight state that the user controls.
- The interface must be ready to render at any intermediate position, not just the start state and the end state. Every pixel between "not swiped" and "fully swiped" is a valid UI state.
- The interaction can be interrupted at any frame. If a notification arrives or the user changes intent, they can abort. Anything that prevents this feels like being locked inside a non-skippable animation.

Understanding this distinction is the foundation of everything that follows. You are no longer designing an event and a result. You are designing a physical relationship between an input and an element.

### Direct manipulation: the element moves with the input

Direct manipulation is a specific quality of continuous input interactions. The manipulated element tracks the input position directly — not after it, not smoothly interpolated toward it, not with a physics simulation applied to the relationship. Directly. If your finger is at pixel 147 horizontally, the element is at pixel 147 horizontally. There is no lag, no easing, no delay. One-to-one, frame by frame.

This is distinct from an animation that follows input. Imagine dragging a card and the card smoothly chases your finger but is always 50 pixels behind it. That is spring-animated following, and it can feel slippery and imprecise. The user's finger is one place; the card is another. The user cannot reliably position the card where they want it because the card is doing its own thing. Direct manipulation removes that gap. The card is the finger.

The physical expectation the user has brought from the coin-on-table mental model is that the thing they are touching is exactly under their finger. Honor that expectation.

This does not mean all aspects of a gesture interaction must be direct. What happens after release — the momentum coast, the spring-back from a rubber-band, the snap to a target — can and should have physics applied. But while the input is active, the element tracks it directly.

### Physical behaviors: momentum, rubber-banding, and snapping

When you design a continuous-input interaction, you are designing three distinct physical phases.

**Phase 1: Active tracking.** Input is down, element moves with it. One-to-one, direct, no lag. This is the "coin under your finger" phase.

**Phase 2: Behavior at limits.** What happens when the user drags past a valid boundary? Two options exist, and only one feels physically honest.

A hard stop immediately arrests the element at the boundary, refusing to move further. This is what a wall does to a ball when you throw it directly into it. It communicates "you cannot go here" very clearly, but it also feels abrupt and slightly aggressive. More problematically, a hard stop gives the user no indication of how far past the limit they tried to go. The gesture feels dead at the boundary.

Rubber-banding is the physically honest alternative. As the user drags past the limit, the element continues to follow — but with increasing resistance. The first pixel past the limit moves the element almost a full pixel. Twenty pixels past the limit might move it only five or six pixels. The motion still happens; it just gets progressively harder. When the user releases, the element springs back to the limit position with appropriate momentum. This communicates two things simultaneously: "you have reached the end" (via the resistance) and "the boundary here is a soft wall, not an absolute lock" (via the spring-back). It feels honest because it matches how physical objects behave when they hit elastic limits — a stretched rubber band, a bungee cord, a door bumper.

The spring-back itself should feel snappy but not instantaneous. It should have the character of a physical spring: fast initial movement that decelerates and settles precisely at the target without oscillating unless oscillation is intentional. If it overshoots and bounces back and forth three times, that reads as cheap or cartoonish rather than natural.

```js
function onPointerMove(dx) {
  const raw = originX + dx;
  el.style.transform = raw > maxX
    ? `translateX(${maxX + (raw - maxX) * 0.25}px)`  // rubber-band resistance
    : `translateX(${raw}px)`;                          // direct 1:1 tracking
}
```
*Below `maxX` the element is glued to the pointer; past it, only a quarter of each pixel of drag gets through.*

**Phase 3: Behavior on release.** When the user lifts their finger (or releases the mouse button), the interaction has to decide what happens next. Several behaviors are common:

Momentum (inertia) keeps the element moving in the direction of the gesture, decelerating over time. The velocity at the moment of release determines how fast it was moving; a friction coefficient determines how quickly it decelerates. This is the "coin you just flicked" behavior. A slow deliberate drag releases with low momentum; a fast flick releases with high momentum.

Snapping means that on release, the element finds the nearest valid resting position and moves there, rather than stopping wherever momentum decays to zero. Drag-to-reorder snaps to the position where the item will be inserted. A carousel snaps to the nearest slide. A draggable sheet snaps to the nearest open or closed position. Snapping is essential when intermediate positions are not meaningful. If your reorder list has ten items, there are ten valid positions for a dragged item — not one thousand. The snap is the interaction acknowledging that.

Snapping and momentum can work together. The element decelerates due to momentum, but when it comes to rest, rather than stopping at an arbitrary mid-position it settles to the nearest valid snap point. The snap itself should have a brief easing animation — not a cut, not a linear move, but a quick ease-out that feels like the item settling into place.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Tracking: pointer-down
    Tracking --> Tracking: pointer-move (direct 1:1)
    Tracking --> AtLimit: dragged past boundary
    AtLimit --> Tracking: dragged back inside boundary
    Tracking --> Released: pointer-up
    AtLimit --> Released: pointer-up
    Released --> Coasting: momentum from release velocity
    Released --> SpringingBack: released past boundary
    Coasting --> Settled: velocity decays to zero
    Coasting --> Tracking: grabbed mid-flight
    SpringingBack --> Settled: reaches boundary
    Settled --> [*]
```
*Interruptibility is the `Coasting --> Tracking` edge — the only reason it's drawable is that velocity and position are live state, not a baked animation.*

### Interruptibility

This is one of the most important and most frequently violated properties of continuous-input interactions.

If the user has performed a flick gesture and the element is mid-coast, they should be able to grab it and stop it. The element should immediately transition from its momentum-driven movement back to direct tracking. The user's hand takes control again. This is how a real object works — a coin sliding across a table stops the moment you put your finger back on it.

When an interaction is non-interruptible — when the system locks out input while a gesture animation plays to completion — the user feels like a passive observer of their own interface. They initiated something, lost control, and now have to wait for the system to finish before they can act again. This is the same failure mode as a non-skippable animation (covered in rung 5), but it feels worse in a gesture context because the user's physical expectation of control is so strong. The mental model is: my hand is in contact with this thing, I should be able to move it.

Interruptibility requires that your motion implementation store current velocity and position as live state, not pre-baked animation values. If a spring or momentum simulation is running, you need to be able to read current position at any frame and transition to direct tracking at that exact position. This is an implementation detail, but it should inform how you spec the interaction — always note explicitly that mid-flight interruption is valid behavior.

### Gesture discoverability: the hidden affordance problem

Rung 3 of this guide introduced the concept of hidden affordances — interactive capabilities that exist but are not advertised visually. Gestures are the supreme example of hidden affordances. A button has a border, a background, a label, a cursor change — multiple signifiers pointing to "this does something." A swipe gesture on a list item has nothing. There is no visual cue that says "slide me left."

This creates a genuine discoverability problem. Power users who have explored the platform or watched tutorials know to try swiping. New users, users coming from different platforms, users with accessibility needs — they may never discover the gesture exists. If the gesture is the only way to perform an important action, those users are locked out.

The design responses to hidden gesture affordances fall into a few categories:

**Platform convention.** Some gestures are so well-established on a given platform that a significant portion of the user base will try them without being prompted. Swipe-to-delete on iOS list items is a strong example — iOS users broadly expect this and try it. This convention does real discoverability work, but it is not universal. Users on other platforms, older users, users with motor differences, and users new to the platform still may not know. Convention reduces the discoverability problem; it does not eliminate it.

**Peek affordances.** The element is shown in a slightly displaced state — an item peeked a few pixels to the left with just a hint of the action panel visible behind it — to signal that the item can be moved in that direction. This is the visual equivalent of leaving a drawer slightly open. The peek can appear on first load, disappear after a moment, and reappear on first use. It is a one-time hint, not a permanent visual change.

**Handle and visual affordance.** A drag handle — typically three horizontal lines stacked — is an explicit visual indicator that an item is draggable. It is unambiguous. It is also visually heavier than a peek, and it takes up space. For reorder interactions, a handle is usually the right call. For less frequent or supplementary gestures, a peek or hint may be less intrusive.

**Onboarding overlays and hints.** A one-time tooltip or animated hint on first use explicitly teaches the gesture. This has the advantage of being direct; it has the disadvantage of being an interruption that the user may dismiss without reading.

No single approach solves the discoverability problem completely. In most cases the right answer is layered: rely on platform convention where it is strong, add a visual affordance (peek or handle) as a fallback, ensure a non-gesture alternative exists, and use onboarding hints for non-obvious gestures.

### Gesture conflict

Continuous-input interactions rarely exist in isolation. A list with swipe-to-delete lives inside a scrollable container. A horizontally-panned map lives on a page that also scrolls vertically. A drag-to-reorder item might be adjacent to a tap target. When two gestures share the same input space, they conflict, and the system must have a principled way to resolve which one wins.

The most common conflict is horizontal gesture inside a vertical scroll. The user begins a touch interaction. In the first few pixels of movement, both a horizontal swipe and a vertical scroll are possible. How does the system decide which to execute?

Direction lock is the primary resolution mechanism. The system watches the first several pixels of movement and computes the angle. If the angle is predominantly horizontal, it locks the interaction to horizontal and suppresses vertical scroll. If the angle is predominantly vertical, it locks to vertical scroll and suppresses the horizontal gesture. The threshold that triggers this decision — how many pixels of movement must occur, and at what angle ratio — determines how forgiving the gesture detection is.

A narrow angle threshold (any movement 15 degrees off vertical is considered horizontal) makes swipe gestures very easy to trigger, but it also means the user frequently triggers swipe when they intended to scroll. A wide angle threshold (only movement nearly exactly horizontal triggers swipe) makes swipe hard to trigger accidentally, but also hard to trigger intentionally, especially for users with less precise motor control.

The right threshold depends on the importance and frequency of the gesture. A frequently used gesture (swipe-to-delete on every item in the primary navigation pattern) can afford a more responsive threshold. A rarely used supplementary gesture should have a more conservative threshold to avoid false triggers interfering with scroll.

It is also worth noting that once direction lock is established for a gesture interaction, it should not be reconsidered mid-gesture. If the system has committed to a horizontal swipe, it should track horizontal movement to completion even if the user's finger drifts vertical. Switching mid-flight feels jerky and unpredictable.

### Touch targets and the fat-finger reality

Every gesture interaction has a touch target — the region of the screen where the gesture can be initiated. The visual affordance of an element (its drawn size on screen) and its actual touch target can and often should be different, with the target larger than the visual.

For drag handles, a handle icon might be drawn as a 16×16 pixel element but have a 44×44 pixel touch target around it. This is not deceptive — users do not notice or care that the interactive zone extends beyond the visual. They care that the thing they are trying to grab responds when they reach for it.

For swipe interactions on list items, the full row height is usually the touch target for the swipe, even if the visual content of the row is shorter. This is correct behavior. The user's intent when swiping a list item is to interact with the item, not to interact with a precise pixel within the item.

The most common failure here is treating the visual size and the touch target as the same thing. Interactive elements that are only as large as they appear frequently fail to respond when users touch them slightly off-center. The user taps again. The gesture fails again. The user concludes that the feature is broken or does not exist.

### Fallbacks: the non-gesture path

The rule is simple and non-negotiable: no important action should be gesture-only.

Swipe-to-delete should also be accessible via a context menu, a long-press menu, a "..." overflow button, or an edit mode with explicit delete controls. Drag-to-reorder should have an edit mode or an explicit "move" control. A pinch-to-zoom should have explicit zoom in/out controls. A multi-finger gesture for any action should have a single-point alternative.

The reasons are several:

Users with motor differences may not be able to perform swipe or drag gestures reliably. Screen readers interact with elements differently and may never trigger a gesture. Keyboard users have no gesture equivalent at all. Users on desktop with a mouse can drag but cannot swipe in the touch sense. Users in a hurry, users using one hand, users with a cracked screen that misregisters touches — all of these people need the fallback path.

The fallback does not need to be as fast or as visually elegant as the gesture. It can be one level deeper in the UI — behind an edit mode, inside a context menu. What it cannot be is absent. If deleting a message requires a swipe and there is no other way to delete a message, you have made deletion impossible for a meaningful portion of your users.

Designing the fallback first is a useful discipline. If you specify "the user can access delete via the '...' overflow menu, and as a convenience the same action is also available via swipe," you have correctly prioritized. The gesture is an accelerator for users who discover it, not the primary path.

---

## The Workflow (copy this)

Use this workflow every time you are designing a continuous-input interaction from scratch.

**Step 1: Define the tracked property.**
What is the element? What property changes as the input moves? For a swipe-to-delete, the tracked property is the horizontal translation of the list item — how many pixels it is offset from its origin. For a drag-to-reorder, you are tracking both the visual position of the dragged element and the logical insertion point in the list. Name these explicitly. Do not say "the element moves." Say "the element's `translateX` value tracks the cumulative horizontal delta of the pointer from the touch-start position."

**Step 2: Define the valid range and what happens at its limits.**
What is the maximum meaningful displacement? What is the minimum? For swipe-to-delete, the minimum is 0 (origin position, no swipe) and the maximum might be the full width of the element (fully revealed delete action). What happens if the user swipes past the maximum? Define the rubber-band behavior: how much resistance, how quickly does spring-back occur on release, at what velocity.

**Step 3: Define release behavior.**
What does the interaction do when the input lifts? For swipe-to-delete, there is typically a threshold — if the user has swiped past 40% of the element width, the element animates to fully open (revealing the action). If the user has swiped less than 40%, the element springs back to closed. Define this threshold explicitly. Define the animation that executes after release: its duration, its easing, its destination.

**Step 4: Define velocity-based behavior.**
A slow deliberate drag past 40% → open. A fast flick, even if it only traveled 20% before release → should also open, because the user's intent was clearly to flick. Add a velocity threshold: if release velocity exceeds a value, treat as a completed gesture regardless of position. Define what "fast" means in your system (it will vary by platform and element size).

**Step 5: Add the discoverability affordance.**
What visual signal indicates this gesture is available? Choose the right level of affordance for the gesture's importance and frequency. Document what triggers the affordance to appear (first visit, first time the element is rendered, always, etc.) and when it disappears (after first use, after a few seconds, never).

**Step 6: Define gesture conflict resolution.**
What scroll direction does the containing viewport use? Is this gesture in the same axis? If so, define the direction-lock threshold: how many pixels of input movement, at what angle, triggers gesture mode vs scroll mode. What happens to the element if scroll mode is chosen — does it return to its origin immediately, or stay slightly displaced?

**Step 7: Define the fallback.**
What non-gesture path accomplishes the same action? Where is it? How many taps does it take to reach it? Ensure this path exists and is documented.

**Step 8: Specify touch targets.**
For any gesture initiation zones (handles, swipe-able rows), specify the rendered visual size and the actual interactive hit area. If they differ, say so explicitly.

---

## Produce the Artifact

Below is the complete spec template for a swipe-to-delete interaction. Fill in the bracketed values for your specific context.

```
CONTINUOUS-INPUT INTERACTION SPEC
Interaction: Swipe-to-Delete
Element: [List item / row card / notification tile]

--- TRACKING ---
Tracked property: translateX of the element
Direction: Left only (or left and right — specify)
Tracking behavior: 1:1 direct, no lag, no easing while input is active

--- VALID RANGE ---
Minimum displacement: 0px (origin, no gesture started)
Maximum meaningful displacement: [full element width, e.g. 360px on 360px screen]
What is revealed at full displacement: Delete action area ([color], [icon], [label])

--- LIMITS BEHAVIOR (rubber-banding) ---
Past-limit behavior: Element continues to track with resistance
Resistance factor: [e.g., each additional pixel of input moves element 0.25px past max]
Release from past-limit: Spring back to [max meaningful displacement] with ease-out
Spring-back duration: [e.g., 220ms]

--- RELEASE BEHAVIOR ---
Position threshold: If displacement >= [40%] of element width on release → animate to OPEN
Position threshold: If displacement < [40%] of element width on release → animate to CLOSED (origin)
Velocity threshold: If release velocity >= [600px/s] regardless of position → animate to OPEN
Open animation: ease-out, duration [180ms], destination: [full width offset]
Close animation: ease-out, duration [200ms], destination: 0px (origin)

--- POST-OPEN STATE ---
Element stays open until: [tap on delete action / tap elsewhere / another swipe / programmatic close]
Delete action: [label and icon] visible; tap triggers [confirmation step or immediate delete]
If immediate delete: element animates out (fade + collapse height) in [250ms]
If confirmation: [describe toast/dialog]

--- DISCOVERABILITY ---
Affordance type: [peek / handle / onboarding hint / platform convention only]
If peek: Element shown at [8px] left offset for [2s] on first render of this list, then springs to origin
Peek trigger: First session only / every session / until gesture is successfully performed

--- GESTURE CONFLICT ---
Containing scroll axis: Vertical
Direction-lock threshold: After [6px] of input movement, if angle < [25 degrees off horizontal] → gesture mode; else → scroll mode
If scroll mode chosen: Element immediately returns to 0px translateX without animation
Scroll conflict note: Once in gesture mode, vertical scroll is suppressed for the duration

--- FALLBACK (non-gesture path) ---
Primary: Tap [...] overflow menu on row → select "Delete"
Secondary: [Optional: long-press → context menu → Delete]
Keyboard: [Row has focus → Delete or Backspace key → triggers delete confirmation]

--- TOUCH TARGETS ---
Swipe initiation zone: Full row height, full row width
Delete action tap target: Full height of action area, minimum [44px] wide
Handle (if present): Visual size [24x24px], touch target [44x44px]

--- ACCESSIBILITY ---
prefers-reduced-motion: Element snaps to OPEN/CLOSED state immediately on release (no momentum animation), still respects position/velocity thresholds
Screen reader: Delete action available via [accessibilityActions / aria-label on the action button] without gesture
```

---

## Pitfalls

**Pitfall 1: The element lags behind the finger**
The tell: Users report the interaction feels "sluggish" or "disconnected." The element visually trails the input by a noticeable amount during active tracking. This is frequently caused by applying easing or a spring simulation to the tracking phase (while input is active), rather than limiting physics to the release phase.
Fix: During active input, set position directly from input delta with no interpolation. Save easing and spring physics for the release animation only.

**Pitfall 2: Hard stops at limits**
The tell: When the user tries to drag past the valid range, the element simply freezes. There is no sense of physical resistance. The boundary feels like hitting a wall. Users are uncertain whether their gesture registered or whether something broke.
Fix: Implement rubber-banding. Let the element continue to move past the limit with a resistance multiplier. When released, animate back to the boundary with a spring. The bounce communicates the limit clearly while matching physical expectations.

**Pitfall 3: Non-interruptible momentum animations**
The tell: After a fast flick, the element coasts to its destination. If the user tries to touch the element mid-coast, nothing happens — the animation plays to completion and then input resumes. Users feel locked out of their own interaction.
Fix: Ensure the momentum simulation is implemented as live state (current position, current velocity) rather than a pre-baked animation timeline. Any pointer-down event during flight should immediately transition to direct tracking at the current live position.

**Pitfall 4: Gesture as the only path to an important action**
The tell: Product analytics show a significant portion of users never use a feature that requires a gesture — not because they don't need it, but because they don't know it exists or cannot perform the gesture. This is especially apparent for users on assistive technology.
Fix: Audit every gesture action: is there a non-gesture alternative at most two taps away? Add one if not. Treat gestures as accelerators, not primary paths.

**Pitfall 5: Ignoring scroll conflict**
The tell: Users trying to scroll a list frequently trigger swipe-to-delete accidentally. Or the reverse: users trying to swipe items find themselves scrolling instead. In either case, the interaction feels unreliable and unpredictable.
Fix: Define explicit direction-lock logic with a reasonable threshold. Tune it toward the more important interaction in context. If swipe-to-delete is a primary action, bias the threshold toward gesture detection. If it is supplementary, bias toward scroll. Test with real users — the right threshold number is empirical, not derivable in advance.

**Pitfall 6: Visual size equals touch target**
The tell: The gesture initiation zone (especially a drag handle or a small swipe action button) is small and frequently fails to register touches. Users tap harder, tap repeatedly, or give up. This appears in analytics as high failure rates on gesture-initiated interactions.
Fix: Set touch targets to be at least as large as your platform's recommended minimum (commonly around 44 by 44 points or equivalent). Make the visual affordance the aesthetic layer and the touch target the functional layer. The two can differ — the functional zone should always be larger.

---

## Terms Used

- **Continuous input** — An input type that delivers a stream of position data over time (drag, swipe, pinch, scroll), as opposed to a single point-in-time event. The interface responds to where the input currently is, frame by frame.
- **Discrete input** — An input type that delivers a single event at a point in time (tap, click, keypress). There is no meaningful mid-flight state to track.
- **Direct manipulation** — A quality of continuous input where the manipulated element tracks the input position exactly and directly — not chasing it, not lagging behind it. One-to-one correspondence between pointer position and element position while input is active.
- **Gesture** — A purposeful movement of the input device (finger, stylus, pointer) that the system interprets as a command. Swipes, drags, pinches, and flicks are all gestures.
- **Swipe** — A fast, directional gesture typically performed with a finger moving across a surface. Usually triggers a threshold-based action (reveal, dismiss, navigate).
- **Drag** — A sustained gesture where the user moves an element from one position to another. Unlike a swipe, a drag is typically deliberate and slower, with the element following the input continuously.
- **Pinch** — A two-finger gesture where the fingers move toward or away from each other, commonly used for zoom.
- **Momentum (inertia)** — The tendency of a moving element to continue in the direction of movement after the input is released, decelerating due to simulated friction. Matches the physical behavior of objects sliding on a surface.
- **Rubber-banding** — A physical limit behavior where an element continues to move past a boundary with increasing resistance, then springs back to the boundary when released. Communicates limits while matching elastic physical expectations.
- **Snapping** — Post-release behavior where an element moves to the nearest valid resting position rather than stopping at an arbitrary in-between position. Used when intermediate positions are not meaningful.
- **Interruptibility** — The property that a moving or animating element can be grabbed and taken under manual control at any point during its movement. Non-interruptible animations lock the user out mid-flight.
- **Gesture discoverability** — The degree to which a gesture's existence and behavior are communicated to the user without requiring prior knowledge. Gestures are hidden affordances by nature; discoverability must be actively designed.
- **Gesture conflict** — The state where two or more gestures can both be validly triggered from the same input starting position (e.g., horizontal swipe and vertical scroll share the same touch surface).
- **Direction lock (threshold)** — The mechanism that resolves gesture conflict by watching the first few pixels of input movement, determining the predominant direction, and committing to either the gesture or the scroll for the remainder of that input event.
- **Fallback (input)** — An alternative, non-gesture interaction path that accomplishes the same action as a gesture. Required for accessibility, cross-platform support, and keyboard users. Ensures no important action is gesture-only.
- **Touch target** — The actual interactive area of an element, which may be larger than its visual size. Larger touch targets reduce missed taps and improve usability for users with less precise motor control.
- **Hidden affordance** — An interactive capability that is not advertised by any visible signifier. Gestures are the archetypal hidden affordance; users must discover them through exploration, convention, or explicit teaching.
- **Affordance** — What an element can do — its interactive capability, regardless of whether it is communicated visually.
- **Signifier** — A visible cue that communicates an affordance. A drag handle is a signifier for the affordance of being draggable.
- **Peek affordance** — A visual hint where an element is shown slightly displaced from its origin position, suggesting that further displacement is possible.
- **Easing** — A non-linear time curve applied to an animation so that it accelerates and decelerates in a way that feels natural rather than mechanical. Relevant here to post-release animations (spring-back, snap, open/close), not to active tracking.
- **Spring (motion)** — An easing profile that simulates the behavior of a physical spring — fast initial motion that decelerates and settles at the target. Used for rubber-band spring-backs and snap-to-position animations.
- **prefers-reduced-motion** — A system-level accessibility preference that signals the user wants motion to be minimized. Continuous input interactions should still respond to input but should skip or minimize their momentum/spring animations when this preference is active.

---

## Going Deeper

**Read:**
- Study the human interface guidelines published by the major platform vendors (Apple, Google/Material Design, Microsoft Fluent) — specifically their gesture design sections. These document the conventions users already have, which affects discoverability.
- Look for academic and practitioner writing on "physics-based animations" in UI — pay attention to how spring constants, damping ratios, and friction coefficients are described. You do not need to implement these yourself, but understanding the vocabulary helps you spec them precisely for engineers.

**Practice:**
- Pick three apps on your phone that make heavy use of gestures (a messaging app, a photo app, a list-based app). For each gesture interaction you find, run it through the spec template from this lesson. What does it track? Where are its limits and how does it handle them? Is it interruptible? What is its fallback? You will find gaps in most of them.
- Take one gesture interaction you have recently designed or are about to design and write the full spec using the template. Then hand it to an engineer without explaining it verbally. If they can implement it correctly from the spec alone, the spec is good. If they ask questions, the spec has gaps.
- Deliberately try to trigger gesture conflict in several apps. Find the horizontal-swipe-inside-vertical-scroll pattern somewhere and pay attention to what the threshold feels like — how many pixels of movement before the system commits? What happens when you move diagonally? This builds calibration for what "feels right."

**Bridge to Rung 9:**
This lesson has given you significant expressive power. Rubber-banding, momentum, snapping, direct manipulation — these are tools that can make an interface feel physical, alive, and deeply satisfying to use.

Rung 9 is about knowing when not to use them.

Every gesture interaction you add is a discoverability burden, a conflict surface, a fallback you must design, and a motion payload that runs on every frame. Expert-level interaction design requires the discipline to ask — before reaching for a gesture — whether the action is important enough and frequent enough to justify the full cost of a gesture interaction done well. It also requires understanding that for some users, some of the motion that makes these interactions feel alive is not just unnecessary but actively harmful. Motion-sensitivity is real, and the prefers-reduced-motion preference is consent, not a nice-to-have. Rung 9 treats restraint and accessibility not as constraints on expression but as the marks of maturity in a designer who has already mastered the tools.
