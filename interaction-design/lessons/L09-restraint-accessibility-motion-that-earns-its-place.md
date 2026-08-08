# Restraint, Accessibility, and Motion That Earns Its Place

> **The maturity rung**: Motion has real costs — attention, time, distraction, vestibular discomfort, and device performance — and must earn its place by communicating something that static UI could not.

**Tier:** Expert  ·  **Lesson handle:** A motion audit + reduced-motion variant spec + redundant-channel check for one flow

---

## Intuition

Imagine a document where every single word is in bold.

Not a few keywords — every word: headings, body copy, footnotes, button labels. The author clearly intended to emphasize important things. But when everything is emphasized, nothing is. The contrast that makes bold meaningful has been destroyed by its own overuse. You can't add emphasis by adding more bold; you add it by using bold *less*.

Motion works the same way.

An interface that animates every hover, slides every panel, bounces every button, and fades every tooltip has spent its entire emphasis budget before the user has done anything important. When a genuinely critical piece of feedback arrives — a destructive action confirming, an error surfacing, a save completing — it has no contrast to stand against. The user's brain has already learned to filter the motion out, the way you stop hearing an air conditioner five minutes after entering the room.

The expert flip is this: instead of asking "how do I add motion to this interaction?", you ask "should this move at all? What would be lost if it didn't?"

That question sounds simple. It is not. It requires you to articulate what a motion is *doing* — what information it encodes, what state change it signals, what spatial relationship it communicates. If you can't answer that question, the motion is decorative. And decorative motion is not neutral. It has costs.

This lesson is about the costs, the accounting, and the craft of subtraction.

---

## What's actually happening

### The real costs of motion

Before you can practice restraint, you need to understand what you're spending when you add motion. These are not hypothetical costs. They are real, measurable burdens that every animation places on every user every time.

**Attention cost.** The human visual system evolved to detect movement. A moving thing in peripheral vision pulls the eye involuntarily — this was a survival feature when the moving thing was a predator. In a UI, it means any animation competes for the user's attention whether you want it to or not. A spinning loader in the corner of a form pulls focus from the field the user is trying to fill. A pulsing badge on a nav icon distracts from the button the user is trying to click. Motion is an attention tax that runs on every interaction.

**Time cost.** Every transition that plays is time the user is waiting. A 300ms slide-in panel is 300ms the user spends watching instead of doing. Multiply that across every navigation event in a session, across every session across a product's lifetime, and the number becomes significant. Transitions that exist solely to look smooth are, in aggregate, a meaningful chunk of a user's time quietly consumed.

**Distraction cost.** In task-heavy environments — enterprise software, medical tools, financial dashboards — the user's working memory is fully occupied with the task. Decorative motion creates cognitive interruptions. Every interruption costs a context-switch penalty to recover from. An interface that animates for the sake of feeling "alive" in a focused work context is actively hostile.

**Device performance cost.** Animations are computationally expensive relative to static rendering. On low-end devices, heavy motion causes dropped frames. Dropped frames produce jank — the visual stuttering that is perceptually worse than no animation at all, because it creates a broken expectation. Many of your users are on mid-range phones from three years ago running a dozen background processes. Your 60fps design machine is not representative.

**Vestibular cost.** This one is different in kind from the others, and it is the most serious. Approximately one in twenty people experiences some degree of vestibular disorder — conditions affecting the inner ear's sense of spatial orientation. For these users, certain types of on-screen motion trigger real physical symptoms: dizziness, nausea, disorientation, and in some cases migraine onset. The triggers are specific and well-documented:

- Large parallax effects (background moving at a different rate than foreground)
- Spinning or rotating elements that span large portions of the screen
- Rapid zooming in or out across a wide focal range
- Full-screen sweeps and slides that replace the entire viewport
- Auto-playing animations with no user initiation

These are not "uncomfortable" in an aesthetic sense. They are physically harmful for a meaningful portion of your audience. This is the point where motion design stops being a preference question and becomes an ethics question.

### Meaningful motion versus decorative motion

The distinction sounds easy. In practice it requires honest interrogation of your design choices.

**Meaningful motion** communicates something that a static UI could not communicate as efficiently or clearly. It encodes information. Examples:

- A card sliding from a list into a detail view communicates that the detail *is* the card expanded — spatial continuity carries hierarchy information.
- A button compressing on press communicates physical depression — confirming the input was registered.
- A deleted item shrinking to nothing communicates that it's leaving the DOM — the spatial disappearance maps to the data disappearance.
- A progress bar filling communicates how much of a known task is complete — you cannot communicate that with color alone.

**Decorative motion** makes things move because movement feels premium, feels alive, feels polished. Examples:

- A hero section whose headline words fly in from the left, one word at a time, on every page load.
- Button hover states that rotate a small icon 360 degrees.
- Page transitions that slide the entire screen left every time you navigate anywhere.
- Background elements that slowly drift or float to suggest "dynamism."
- Confirmation toasts that bounce in on a spring.

Decorative motion isn't always trivially obvious. The hard cases are the ones where the motion is subtle and the designer can construct a plausible-sounding rationale for it ("it guides the eye," "it creates a sense of depth," "it communicates the hierarchy"). Ask the harder question: if this motion were replaced with an instant state change, would the user lose any information? If no — if the UI is just as understandable without it — the motion is decorative and should be cut.

### The subtraction skill

Removing motion that you carefully crafted is psychologically difficult. It feels like losing work. The instinct is to find a reason the motion is justified. This is the expert's core discipline: treating subtraction as a positive act rather than a loss.

When you find a decorative animation competing with a meaningful one, cutting the decorative one makes the meaningful one more effective. The contrast is restored. The motion that remains earns its attention cost because it isn't surrounded by noise.

The diagnostic question for any motion in a flow: "If a reduced-motion user never saw this animation — if the UI jumped directly to the end state — would they miss any information? Would any communication be lost?" If the answer is no, the animation is delivering atmosphere, not information. Cut it.

### Diagnosing the over-animated interface

Over-animated interfaces have a recognizable texture. You'll see several symptoms appearing together:

**Transitions that slow navigation.** The user knows where they're going. A 400ms slide across the whole screen is not informing them — it's a corridor they have to walk through every single time. When users can outpace an animation — when their finger is already tapping the next thing before the current transition finishes — the interface has tipped from responsive to sluggish.

**Hover effects at scale.** A single hover scale-up on a single card looks playful. A grid of 48 product cards, all of which expand slightly when moused over, creates a field of restless movement as the cursor traverses the page. What seemed charming in isolation becomes exhausting in context.

**Competing animations.** When two animations play simultaneously and neither is clearly more important, the user's attention splits and both are diminished. This often happens with decorative background animation running while a foreground toast or error message also animates — the meaningful feedback competes with the decoration for exactly the attention it needs.

**Repeated loop animations.** An animation that plays once to signal something has changed is using motion correctly. An animation that loops indefinitely — a pulsing glow, a bouncing indicator, a breathing effect — is spending attention budget continuously, for the duration of the user's session. Long-loop fatigue is real: the user's brain starts categorizing the repeated motion as background noise, and then a new, actually meaningful motion in that zone is also ignored.

### `prefers-reduced-motion` as user consent

The CSS media query `prefers-reduced-motion` has a `reduce` value that reflects a system-level accessibility setting the user has explicitly turned on in their operating system. It is available on macOS, iOS, Windows, and Android, all through their respective accessibility settings.

Here is the thing to understand about this setting: the user did not turn it on because they dislike animation aesthetically. They turned it on because motion on their screen causes them harm or significant distraction. It is a consent signal. "I have told my operating system that I do not want large motion, and I expect the software on this system to respect that."

The most common mistake is treating `prefers-reduced-motion: reduce` as a kill switch — a flag that means "turn off all animation entirely." That is the wrong mental model for two reasons.

First, it strips meaningful feedback from the user. If your error state is communicated by a shake animation, removing all animation removes the error feedback. The user with vestibular disorder now has no feedback that their form failed to submit. You have solved one accessibility problem by creating another.

Second, it misunderstands what the user asked for. The request is to reduce *large spatial movement* — the parallax scrolls, the full-screen slides, the zooms, the spins. A subtle cross-fade between states, a gentle 150ms opacity transition, an icon changing from one shape to another — these are unlikely to trigger vestibular symptoms and may be entirely comfortable for the same user who needs large motion removed.

The correct mental model: `prefers-reduced-motion: reduce` is a request to *replace large spatial movement with meaning-preserving alternatives*, not to remove all temporal change from the UI.

### Designing reduced-motion variants

For every animation in your interface, the reduced-motion variant asks: what is this animation communicating? Then: can I communicate the same thing without large spatial movement?

The toolkit for reduced-motion alternatives is smaller but sufficient:

**Fade (opacity transition).** A short, gentle fade between an element's before and after state communicates "something changed here" without moving anything through space. A modal that slides in from the bottom in full motion can simply fade in at its final position. The information "a modal appeared" is preserved. The spatial sweep is removed.

**Instant state change.** Sometimes the right answer is no transition at all — just cut immediately to the end state. This is appropriate when the animation was decorative, or when the state change is triggered by a direct user action (they already know it happened; they pressed the button). Instant cuts are never wrong for reduced-motion users; they are the baseline.

**Subtle color or opacity pulse.** A single, brief opacity pulse (one cycle, not looping) can signal "attention here" without causing spatial disorientation. This is useful for replacing attention-grabbing bounces or pulses. The key: one cycle only, gentle amplitude.

**Icon morphing or static swap.** If a motion communicates a state transition by physically transforming a shape — a hamburger icon rotating into an X — the reduced-motion version might simply swap between the two states with a short fade or instantly. The information (menu is now open / closed) is in the icon's shape, not its rotation path.

What reduced-motion variants should *not* do: replace one problematic motion with another. A full-screen slide replaced by a full-screen zoom is not an improvement. The vestibular concern with zoom is the same as with slides — rapid movement across a large spatial range.

```css
.modal {
  transform: translateY(24px);
  opacity: 0;
  transition: transform 350ms ease-out, opacity 350ms ease-out;
}
.modal.is-open { transform: translateY(0); opacity: 1; }

@media (prefers-reduced-motion: reduce) {
  .modal {
    transform: none;               /* no spatial travel */
    transition: opacity 80ms ease-out;
  }
}
```
*Same "a modal appeared" information in both variants — only the spatial slide is removed under reduced motion.*

### Vestibular triggers to specifically avoid

Even without a `prefers-reduced-motion` check, these patterns should prompt hard scrutiny regardless of user settings, because their potential for harm is high:

**Parallax scrolling.** Content layers moving at different speeds during scroll creates the strongest vestibular trigger of any common UI pattern. The inner ear's orientation system expects elements in the visual field to maintain spatial relationships; parallax violates this and creates the sensation of physical movement that isn't happening. Avoid parallax for non-critical decorative layers entirely; if you must use it, use extremely subtle rates and always disable it under `prefers-reduced-motion`.

**Spinning elements.** Rotation that spans a large radius — a loading spinner sized to fill the viewport, a logo that rotates as a hero treatment — creates circular motion that the vestibular system interprets as real rotation. Small spinners (the classic 24px loading indicator) are generally tolerable because the radius is too small to create strong vestibular signal. Large spinning elements are not.

**Rapid zooming.** Zooming the viewport or a large element rapidly changes the apparent distance of all visual elements simultaneously. It is one of the most potent vestibular triggers because it mimics forward physical movement at a speed the body is not experiencing.

**Full-screen sweeps.** Transitions that replace the entire viewport by sweeping in from one side create the same vestibular signal as physical lateral movement. The faster and larger the sweep, the stronger the effect. Page transitions that slide the whole screen are the most common instance of this in production code.

**Auto-playing, looping background animations.** Video backgrounds or animated illustrations that play automatically in a large region create sustained vestibular input that compounds over time. Even users without formal vestibular disorders find these fatiguing; for users with diagnosed conditions they can be debilitating within seconds.

### The redundant-channel rule

Accessibility in interaction design has a foundational rule: no communication should depend on a single perceptual channel. This applies to both motion and color.

**Motion-only feedback** is feedback that is communicated exclusively through animation and conveys no information in the static end state. If a success state is communicated by a brief celebration animation — confetti particles, a checkmark that draws itself in — and the UI after the animation completes looks identical to the UI before the action was taken, a user who never sees the animation receives no feedback at all. Under `prefers-reduced-motion: reduce`, the animation is absent. On a slow device where the animation drops frames and becomes unintelligible, the animation fails. If the user blinks or glances away during the 300ms window the animation plays, the feedback is missed with no trace remaining.

The fix is always to ensure that the *end state* of an animation contains the same information as the animation itself. The checkmark should remain visible after the drawing animation completes. The success state should persist in the UI, not vanish after the motion plays.

**Color-only feedback** is feedback communicated exclusively through hue, with no supporting static channel. The archetypal example is a form validation error shown by turning the field border red. Approximately eight percent of men and half a percent of women have some form of red-green color deficiency — the most common form being deuteranopia, where the distinction between red and green is significantly reduced or absent. An input that turns red to signal an error may be visually indistinguishable from a valid input to a meaningful segment of your users.

The fix is to pair color with at least one non-color channel: an icon (a warning triangle or X), a text label ("Error" or an inline description of what went wrong), or a shape change (an outlined border becomes a thicker filled border). This fix, critically, improves the interface for everyone: text descriptions of errors are more useful than red borders for every user, not just colorblind ones.

The general rule: every piece of feedback must survive the removal of any single perceptual channel. Remove motion — does the feedback still communicate? Remove color — does the feedback still communicate? Remove text — well, probably not, but text is the most robust channel and should be present for every important state.

### Accessibility as a design constraint that improves the design

There is a common framing of accessibility as a compliance concern — a checklist to satisfy to avoid legal exposure, handled in a separate pass by a specialist, after the "real" design is done. This framing produces bad accessibility and, as a side effect, bad design.

The more useful framing: accessibility constraints are robustness constraints. They expose weaknesses in the design that would otherwise go unnoticed because the designers and testers don't have those particular perceptual conditions.

If your success state depends on a confetti animation, that state is fragile: it fails on reduced-motion, it fails on slow devices, it fails if the user blinks. Adding a persistent success message or icon to satisfy the redundant-channel rule makes the success state robust across all those failure modes — not just for the users who triggered your concern.

If your error state depends on a red border, that state is fragile: it fails for colorblind users, it fails in screenshots taken in monochrome contexts, it fails in high-contrast modes. Adding a text description makes the error state robust — and a text description of the error is objectively more useful feedback than a color change even for users with full color vision.

Accessibility review is not a polish pass. It is a stress test that reveals the design's actual weaknesses. The expert designer treats it as diagnostic input, not compliance output.

---

## The workflow (copy this)

This workflow takes one complete user flow — a checkout, a form submission, a content publishing flow — and systematically audits it, cuts what should be cut, and hardens what remains.

**Step 1: Inventory every motion in the flow.**

Go through the flow interaction by interaction and write down every piece of motion. Include: page transitions, component enter/exit animations, hover effects, state transition animations, loading indicators, feedback animations (error shakes, success bounces), micro-motions (icon rotations, label fades). Include everything, even the ones that feel small and obvious. You cannot audit what you haven't enumerated.

**Step 2: For each motion, state what it communicates.**

Write one sentence: "This animation communicates ___." If you cannot complete the sentence with something specific and informational, mark the motion as decorative. Be honest — "it makes the UI feel more alive" is not communication. "It communicates spatial origin: the detail panel came from the list item" is communication.

**Step 3: Cut all decorative motions.**

Remove every motion you marked as decorative in step 2. Replace each with an instant state change — the element appears, disappears, or changes without transition. Note whether anything meaningful was lost. If you find yourself unable to cut something that failed your test in step 2, notice that instinct and interrogate it. The question is not "will it look worse" but "does it communicate something."

**Step 4: For each remaining (meaningful) motion, design a reduced-motion variant.**

For each motion you kept, ask: does this involve large spatial movement? Large spatial movement means: element travels more than a small fraction of its own size through space; parallax; zoom across a significant range; rotation; full-viewport sweep. If yes, design a variant that communicates the same thing without that movement. Usually this is a fade or an instant cut. Write the variant down.

**Step 5: Audit for motion-only feedback.**

Go through every piece of feedback in the flow: errors, successes, confirmations, warnings, empty states, loading states. For each one, ask: if the animation were removed entirely (reduced-motion), does the end state still communicate what happened? If no — if the communication lives only in the animation — add a static channel: persistent icon, text label, shape change, or persistent color + non-color combination.

**Step 6: Audit for color-only feedback.**

Go through every piece of feedback again. For each one, ask: if color were removed — if the UI were rendered in grayscale — would the feedback still be distinguishable from its neutral state? Red error border in grayscale looks identical to gray default border. If the feedback collapses in grayscale, add a non-color channel.

**Step 7: Review the long-loop animations.**

Find any animation that loops or recurs across the duration of a session. Ask whether it is still necessary after step 3 cut the decoratives. For the ones that remain, consider: does the user need to see this loop throughout the session, or only until they've seen it once? An attention pulse on a new notification is useful once; after the user has glanced at it, continuing to pulse is noise. Consider whether the loop should have a stop condition.

**Step 8: Write the spec.**

Produce the artifact (below). For each flow, this is your canonical source of truth for what moves, why, what the reduced-motion alternative is, and what non-motion/non-color channels carry every piece of feedback.

---

## Produce the artifact

A motion audit + reduced-motion variant spec + redundant-channel check for one flow. Copy this template for your flow.

```
# Motion Audit: [Flow Name]
Date: [YYYY-MM-DD]
Auditor: [Name]

---

## Section 1: Motion Inventory and Verdict

| ID  | Location / Element         | Motion Description                          | What it communicates (or "Decorative") | Verdict       |
|-----|----------------------------|---------------------------------------------|----------------------------------------|---------------|
| M01 | Page transition: List→Detail | Full-screen slide from right, 350ms ease-out | Spatial hierarchy: detail is child of list | KEEP          |
| M02 | Hero headline                | Words stagger in from below, 800ms total    | Decorative                             | CUT           |
| M03 | Button press                 | Scale to 0.96, 80ms ease-in-out            | Physical confirmation of press         | KEEP          |
| M04 | Card hover                   | Elevation lift + scale to 1.02, 150ms      | Affordance: this is interactive        | KEEP (reduce scope) |
| M05 | Toast notification enter     | Bounce spring from bottom                   | Decorative (fade is enough)            | SIMPLIFY      |
| M06 | Delete item                  | Item shrinks to zero height, 200ms ease-in  | Spatial: item leaving list             | KEEP          |
| M07 | Background orb drift         | Slow-looping float, infinite               | Decorative                             | CUT           |
| M08 | Error field                  | Horizontal shake, 300ms                     | Attention: this field has an error     | KEEP          |

---

## Section 2: Reduced-Motion Variants

For each KEEP or SIMPLIFY item with large spatial movement, define the reduced-motion alternative.

| ID  | Full-Motion Description              | Large Spatial Movement? | Reduced-Motion Variant                            |
|-----|--------------------------------------|------------------------|---------------------------------------------------|
| M01 | Full-screen slide right, 350ms       | YES — full viewport     | Instant cut with 80ms opacity cross-fade          |
| M03 | Scale 0.96, 80ms                     | No — same position      | No change needed; scale is minimal and brief      |
| M04 | Scale 1.02, elevation lift           | Borderline — small      | Elevation only (shadow change), no scale          |
| M05 | Bounce spring from bottom            | Simplified to fade      | 150ms opacity fade-in at final position           |
| M06 | Shrinks to zero height, 200ms        | YES — large travel      | Instant removal with 100ms opacity fade-out first |
| M08 | Horizontal shake, 300ms              | YES — lateral movement  | Brief 100ms opacity pulse (one cycle); icon added |

Implementation note: All reduced-motion variants activate when
`@media (prefers-reduced-motion: reduce)` resolves to true.

---

## Section 3: Redundant-Channel Audit

For each piece of feedback in the flow, verify it survives loss of motion AND loss of color.

| Feedback                | Motion channel?         | Survives motion removal?      | Color channel?           | Survives color removal?           | Action needed                                   |
|-------------------------|-------------------------|-------------------------------|--------------------------|-----------------------------------|-------------------------------------------------|
| Form field error        | Shake animation (M08)   | NO — static end state is identical | Red border + red label text | Partially — text survives, border doesn't  | Add error icon (e.g. ⚠ or X) to field; ensure red border has no meaning not in text |
| Delete confirmation      | Item shrinks away (M06) | With variant: YES — item gone  | No color signal          | YES                               | No action needed                                |
| Submit success          | Toast fades in (M05)    | With variant: YES — toast visible | Green icon in toast      | Partially — "Saved" label survives | Icon should be shape-distinct (checkmark), not color-only |
| Save in progress        | Spinner in button       | NO — need static "Saving…" label | No color signal         | YES                               | Add "Saving…" text label alongside spinner      |
| Required field unfilled | None                    | YES                           | Red asterisk             | NO                                | Add "(required)" text label                     |

Legend:
- Motion channel: Does the feedback rely on an animation to communicate?
- Color channel: Does the feedback rely on color to communicate?
- Survives removal: Would the feedback still be understood without that channel?
```

---

## Pitfalls

**Pitfall 1: Treating reduced-motion as "turn off all animation"**
The tell: your `prefers-reduced-motion` implementation is a single CSS rule that sets every transition and animation duration to zero, or a global JavaScript flag that skips all motion. The result: error shakes are gone (user gets no feedback on invalid input), success animations are gone (user is unsure if the save worked), loading spinners are gone (blank button, no indication of activity).
Fix: Implement reduced-motion variants — not an absence of motion, but an alternative that preserves meaning without large spatial travel. Each piece of meaningful feedback needs its own variant.

**Pitfall 2: Decorative motion justified as "premium"**
The tell: in design review, the motion is defended with "it makes the product feel high-end" or "this is what separates us from the competition" or "users in testing said it felt polished." None of these answers the question "what information does this communicate?"
Fix: Accept that high craft in restraint looks more premium than high craft in decoration. The premium feeling comes from the interaction responding exactly as expected, precisely when expected, without friction. Silence is a form of polish.

**Pitfall 3: Error states in color alone**
The tell: red border, red text, red icon — and if you squint or view in grayscale, the error state is visually indistinguishable from the default state.
Fix: Every error state needs at least one non-color channel. An inline text description of the error is the strongest (and most useful for all users). An icon with a distinct shape (triangle with exclamation, circle with X) is the minimum.

**Pitfall 4: Success communicated only by an animation that plays and disappears**
The tell: the user submits a form, a green checkmark animates and fades out over 800ms, and the form returns to its default state looking identical to before the submission. A user on reduced-motion, a user on a slow device, or a user who looked away during that 800ms window receives no feedback that anything happened.
Fix: Success states should persist. Either navigate to a success state screen, change the form to a "submitted" state with static visible confirmation, or display a persistent toast that requires a user action to dismiss (or stays visible long enough to be reliably seen — several seconds minimum).

**Pitfall 5: Ignoring long-loop fatigue**
The tell: a pulsing badge, breathing button, or drifting background element that runs continuously across the entire session. Initially noticed, then tuned out — along with everything else in the same visual region, including feedback that actually matters.
Fix: Loop animations should have stop conditions. Attention indicators should pulse once or twice then hold static. Background animations that serve no communicative purpose should be cut at the source rather than suppressed only under reduced-motion.

**Pitfall 6: Dismissing performance jank as a non-design concern**
The tell: "that's an engineering problem" when an animation drops frames. Frame drops produce motion that stutters and then snaps — a broken expectation that reads as worse than no animation at all.
Fix: Animation smoothness is a design concern because the experience of using the interface includes its physical responsiveness. A designer should know which CSS properties animate without triggering layout (opacity and transform are the safe ones; animating width, height, margin, or top/left forces layout recalculation and drops frames). When engineering constraints prevent smooth animation, the right answer is to reduce the animation, not to ship the jank.

---

## Terms used

- **Restraint** — The practice of deliberately omitting or reducing motion when it does not communicate information, in service of making the motion that remains more effective.

- **Decorative motion** — Animation whose removal would cost the user no information; motion that exists for aesthetic reasons rather than communicative ones.

- **Meaningful motion** — Animation that encodes information, communicates a state change, or establishes a spatial relationship that the user needs to understand — information that static UI cannot carry as clearly.

- **`prefers-reduced-motion`** — A CSS media query that reflects a system-level accessibility preference the user has set, indicating that they want large or excessive motion reduced. In CSS: `@media (prefers-reduced-motion: reduce) { … }`.

- **Reduced-motion variant** — An alternative implementation of a motion that preserves the same communicative intent without large spatial movement; typically a fade or instant cut substituted for a slide, zoom, or sweep.

- **Vestibular discomfort** — Physical symptoms including dizziness, nausea, and disorientation triggered by certain types of screen motion in users with vestibular system sensitivities.

- **Vestibular trigger** — A class of animation that reliably causes vestibular symptoms in sensitive users: large parallax, spinning, rapid zooming, and full-screen sweeps are the most common.

- **Parallax** — A scrolling effect where elements at different "depth" layers move at different rates, creating an illusion of three-dimensional space; a potent vestibular trigger.

- **Redundant channel** — A design principle requiring that every piece of feedback be encoded in at least two independent perceptual channels (e.g., color + shape, or motion + text) so that it survives the failure of any single channel.

- **Color-only feedback** — Feedback that is communicated exclusively through color, making it inaccessible to users with color vision deficiencies; always requires a non-color redundant channel.

- **Motion-only feedback** — Feedback that is communicated exclusively through animation and that leaves no information in the static end state; always requires a static redundant channel.

- **Long loop** — An animation designed to repeat continuously (or for an extended duration) across a session; can cause attention fatigue that suppresses the user's perception of nearby meaningful feedback.

- **Interaction audit** — A systematic review of every motion, feedback mechanism, and state transition in a flow to assess communicative value, accessibility compliance, and redundant-channel coverage.

- **Feedback** — Any perceptible response the interface produces in reaction to user input or system state change.

- **Error state** — The visual state of a control or form element indicating that its current value is invalid or that an operation has failed; must be communicated through at least one non-color, non-motion channel.

- **Success state** — The visual state indicating that an operation has completed successfully; must persist in the static UI after any confirmation animation has played.

- **Toast** — A brief, auto-dismissing notification that appears in a consistent screen location to communicate non-blocking feedback; should remain visible long enough to be reliably read.

- **Spinner** — An indeterminate loading indicator; should be accompanied by a text label under reduced-motion settings to ensure the loading state is communicated statically.

---

## Going deeper

**Read:**
- The W3C WCAG 2.1 guidelines, specifically Success Criterion 1.4.3 (contrast), 1.4.11 (non-text contrast), and 2.3.3 (animation from interactions) — not for the compliance language but for the reasoning behind each criterion, which surfaces the actual failure modes these rules are preventing.
- Research on vestibular disorders and photosensitivity in UX contexts published by accessibility researchers; A11Y Project and WebAIM both maintain accessible starting points.
- Val Head's writing on responsible motion design covers the design-side reasoning for reduced-motion in depth and is worth reading alongside the technical specifications.

**Practice:**
- Take a production interface you interact with daily and run the motion audit from step 1 above. Don't design anything — just enumerate and classify. You will find both more decorative motion and more motion-only feedback than you expect.
- Build a small prototype where a form has an error state and a success state, then implement the full redundant-channel audit: make both states pass grayscale rendering and pass reduced-motion rendering without losing any communicative content.
- Turn on `prefers-reduced-motion` in your operating system and spend a day browsing the web and using the apps you build. Notice what breaks. The feedback from your own reduced-motion experience is the most direct diagnostic you have.

**Bridge to Rung 10:**
The judgments you made in this lesson — what to cut, what to keep, what the reduced-motion variant is, which channel carries which feedback — are worth nothing if they have to be re-made on every screen by every designer and developer on your team. Right now, those decisions live in your head and in this audit document. Rung 10 is about making them structural: encoding motion values into design tokens, building reduced-motion behavior into shared components at the system level, and creating interaction patterns so that "the right thing" is also "the default thing." An interaction system doesn't just define what a button looks like; it defines how a button moves, what it communicates when it moves, and what a user on reduced-motion sees instead — and it encodes all three in a single shared source that every surface in the product inherits.
