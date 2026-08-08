# Loading, Latency, and Perceived Performance

> **The wait is part of the experience**: How you fill the gap between a user's action and the system's response shapes whether the product feels fast, trustworthy, or broken — independent of how fast it actually is.

**Tier:** Intermediate  ·  **Lesson handle:** A waiting-experience spec (first instant / during / arrival) for one real data-loading screen, with justification for the chosen feedback pattern.

---

## Intuition

Picture two coffee shops side by side. Both have a line. Both take the same amount of time to fulfill your order — call it four minutes from when you pay to when your cup hits the counter. In one shop, after you pay, a barista nods and turns away. You stand at the pickup counter. You don't know if your order was heard. You don't know if you're next. You just wait, staring at the counter, wondering whether to say something.

In the other shop, there's a screen on the wall. It shows your order number. When the barista starts steaming your milk, the item moves. When your cup is waiting for pickup, the item glows. The same four minutes pass. But regulars at the second shop consistently say the wait "feels shorter." Some of them report it feels like two or three minutes, even when the clock says four.

This is the entire thesis of perceived performance in one image. The actual wait did not change. The experience of the wait changed — because the system communicated progress, acknowledged your place in the sequence, and gave your eyes something purposeful to do. You were not anxious. You were informed.

Interface loading is the same phenomenon. A user taps "Load feed." The server needs two seconds to respond. Those two seconds are a fixed physical fact. What is *not* fixed is whether those two seconds feel like a glitch, a stutter, a confirmation that things are working, or something the user barely registers because their eye was already pre-orienting to where the content will land. The designer controls that experience entirely. The backend engineer controls the two seconds. The designer controls everything else.

This lesson is about that everything else.

---

## What's actually happening

### Perceived performance is a separate, designable thing

When engineers talk about performance, they usually mean actual performance: bytes transferred per second, server response time in milliseconds, time-to-first-byte, largest contentful paint. These are real and matter enormously. But users don't experience raw milliseconds. They experience a feeling of speed — a felt sense of whether the product is responsive to them.

Perceived performance is the gap between measured performance and experienced performance. You can improve it without making the server any faster. You can also destroy it on an otherwise fast server by showing feedback that signals dysfunction even when everything is working fine.

Designers can move perceived performance in either direction without touching the backend at all. This is both a power and a responsibility.

### Human time-perception: qualitative bands, not memorized numbers

Researchers have studied how humans perceive time delays for decades, and the findings are directionally consistent even when exact numbers vary. There are qualitative bands that matter for design, and you should understand the logic of each band, not try to memorize specific millisecond cutoffs — those vary by study, context, and individual.

The first band is what you might call **instant-feeling**: a response so fast the user doesn't perceive a gap between action and result. Clicking a button and having it highlight as pressed, toggling a checkbox and seeing it check — these feel direct. The user doesn't feel like they're waiting. Any feedback you show in this zone that signals "loading" will backfire, because the user wasn't aware of needing to wait. You'll have introduced a stutter.

The second band is **attention-hold**: the user notices the gap but their attention stays focused on the task. They're aware something is happening and they're waiting for it to complete. This is the zone where loading feedback is most valuable. A spinner here is readable. A skeleton screen here is excellent. The user's attention is on the screen; they benefit from knowing the system is working.

The third band is **mind-wanders**: the wait is long enough that the user's attention starts to drift. They check their phone, they glance away, they start thinking about something else. When they come back to the screen, they may have lost context. Long waits in this zone benefit from background-mode feedback (toasts, notifications when done) rather than demanding the user stare at a spinner indefinitely.

Verify the specific millisecond boundaries for these bands in current research rather than taking any number you read as authoritative — the important thing is the shape of the spectrum, not the exact cutoffs.

### The spectrum of waiting feedback

There are five broad categories of waiting feedback, each suited to a different situation:

**No indicator.** For operations that resolve within the instant-feeling range, the best feedback is often no loading indicator at all — just the result appearing. Adding a spinner here makes the interaction *feel slower* because it introduces a visual event that reads as "something had to happen." The transition from normal state to loaded state should be smooth enough that the user barely notices the gap.

**Inline spinner (indeterminate progress).** A small animated icon — usually a rotating ring or a pulsing dot — that signals "something is happening, I don't know when it'll be done." Appropriate for short-to-medium waits where you have no meaningful progress information to share. Spinners work, but they communicate nothing about duration or progress. They prevent the user from pre-orienting to the incoming content. They're the minimum viable loading state, not the ideal one.

**Skeleton screen.** Grey placeholder shapes in the rough form of the incoming content — a title-width bar, a paragraph of shorter bars, an image box. The skeleton screen communicates the *structure* of what's coming, letting the user's eye land where content will appear before it arrives. This makes the reveal feel faster because the layout doesn't jump: the user has already oriented to where things will be. It also communicates a sense of forward movement — the interface has already partially arrived; the content is filling in.

**Determinate progress (progress bar or step indicator).** A bar that advances from zero to one hundred, or a step indicator ("Step 2 of 5: Processing your file"). Appropriate when you have genuine information about how far along the operation is. Determinate progress is the most honest form of loading feedback, but it carries a heavy contract: users will notice if the bar lies. A progress bar that gets stuck at 87% for thirty seconds is more frustrating than a spinner, because it implies the system is frozen rather than working.

**Background / non-blocking feedback (toast).** For operations that don't need to block the user's current task, you can move the work to the background and surface a result via a transient notification — a toast — when it completes. "Your export is ready. Download." This pattern is appropriate for operations that are genuinely non-blocking: the user can continue using the product while the work completes, and the result doesn't disrupt their current context.

### Choosing by two axes: how long, and how predictable

Every loading scenario can be placed on a grid with two axes.

The first axis is **duration**: how long is the expected wait? Short waits (instant-feeling range) need no feedback or very subtle feedback. Medium waits (attention-hold range) need a visible indicator. Long waits (mind-wanders range) may need background handling or chunked feedback.

The second axis is **predictability**: do you know how long the wait will be, or is it fundamentally unknown? Predictable waits (file uploads, multi-step processing with known stages) can use determinate progress honestly. Unpredictable waits (server queries, third-party API calls) should use indeterminate indicators — a skeleton, a spinner — because trying to fake determinacy will get caught when reality diverges from the estimate.

Lay these over each other:

- Short + unpredictable: no indicator, or brief skeleton
- Short + predictable: no indicator, or instant transition
- Medium + unpredictable: skeleton screen (preferred) or spinner
- Medium + predictable: determinate progress
- Long + unpredictable: background + toast
- Long + predictable: determinate progress + background option + toast on completion

The grid doesn't give you one answer in every case, but it eliminates most wrong answers quickly.

### Why a spinner for a very short delay feels slower

This deserves more than a bullet point because it's counterintuitive and widely gotten wrong.

Imagine a screen where data loads in under the instant-feeling threshold — call it "fast." The data arrives so quickly that without a spinner, the user barely notices a gap. Now a well-intentioned developer adds a spinner because "we should show something while loading." The spinner appears briefly, then disappears as the data loads.

The result feels *worse*. Here's why.

The spinner is a visual event. When it appears, the user's brain registers: "something happened." When it disappears, the brain registers: "something happened again." The two events together — spinner appears, spinner disappears — read as a stutter or a flash, even though the actual content arrived quickly. The user now has a fleeting impression that something went wrong and corrected itself, or that the interface is janky.

The solution is a **delay-before-spinner**: a brief timeout before you show any loading indicator at all. If the data arrives before the timeout expires, no spinner ever appears, and the transition is seamless. If the data is still loading when the timeout fires, the spinner appears — but now it's appropriate, because enough time has passed that the user actually needs feedback.

This pattern feels like doing nothing, but it's actively suppressing a flash that would otherwise degrade the experience. The threshold for this delay is in the same range as the instant-feeling band — you want to catch fast responses and hide the spinner from them, while still showing the spinner in time to be useful for medium waits.

```js
const timer = setTimeout(() => showSpinner(), 250);  // delay-before-spinner
fetchFeed()
  .then(data => { clearTimeout(timer); hideSpinner(); render(data); })
  .catch(err  => { clearTimeout(timer); hideSpinner(); showError(err); });
```
*The timer is cancelled the instant a response arrives — fast responses never see a spinner, slow ones get one right on time.*

### Skeleton screens in depth: why they work, and when they don't

A skeleton screen is a layout placeholder — the bones of your UI without the flesh. A news feed skeleton might show a row of: avatar circle, two lines of text at different widths, an image rectangle. The shapes roughly match what will arrive.

Skeleton screens feel faster than spinners for two reasons.

First, **progress toward a recognizable destination**. The skeleton communicates "I know what's coming, here's where it will land." It's not a neutral "wait" signal — it's a partial arrival. The user's sense of time is different when they can see progress than when they're staring at a rotating indicator.

Second, **eye pre-orientation**. When the content arrives, the skeleton shapes are already in place. If the skeleton is accurate, the real content drops in where the placeholder was, and the user's eye is already there. The reveal is smooth rather than jarring. Compare this to a spinner: when the content arrives and replaces the spinner, the entire layout appears simultaneously, and the user's eye has to scramble to find what changed.

When do skeleton screens fail?

**When the skeleton doesn't match the real layout.** If your skeleton shows a two-column grid and the real content is a single-column list, the moment of reveal is jarring — the layout jumps. A skeleton that misrepresents the incoming structure is worse than a spinner, because it misleads the user's eye rather than leaving it neutral.

**When the content is highly variable in structure.** If your content could be a single headline or a twelve-item list, the skeleton can't accurately represent it. In this case, a neutral spinner may be more honest.

**When loading is genuinely instant**. A skeleton appearing and disappearing in under the instant-feeling threshold causes the same flash problem as a spinner. Use the delay-before-any-indicator pattern here too.

**When the user is on a very slow connection and the skeleton stays for a long time.** A skeleton is comforting for medium waits; for very long waits, it starts to feel like a broken screen. Consider offering a way to acknowledge that the wait is longer than usual for extreme cases.

### Determinate progress: the contract you're making with the user

When you show a progress bar, you are making a promise: "I know how much of this work is done, and I'm showing you accurately." Users hold you to this.

The most common failure of progress bars is **back-loading** — the bar rushes to 90% in two seconds, then crawls through the last 10% for fifteen seconds. This happens because the early stages of processing (accepting the upload, acknowledging the task) are fast, while the slow stages (actual processing) happen later. The engineer often uses easy-to-measure events (bytes uploaded) to drive the bar, and doesn't account for the server-side processing that comes after.

The user experience of a stalled-at-99% progress bar is actively worse than a spinner. With a spinner, the user knows they're waiting. With a bar frozen at 99%, the user starts to believe the process has hung. They may try to cancel, refresh, or repeat the action — which can cause duplicate submissions or data loss.

The honest fix is **move early and continuously**. Users forgive imprecision but not apparent freezing. A progress bar that moves at a steady pace and arrives at 100% is more trusted than one that jumps to 80% and then stops — even if the first bar's timing was less accurate. If you have no real progress information after a certain point, it's better to switch to an indeterminate spinner for the tail end than to show a frozen determinate bar.

**Phantom progress** — artificially advancing the bar even when you don't have real data — is a well-known design trick and can work if done carefully. The bar moves slowly and continuously, giving the user a sense of forward motion. The risk is that it diverges from reality: if the real process completes early, the bar jumps to 100%, which looks odd. If the real process takes much longer than the bar implies, you've broken trust. Use phantom progress only when you have a reasonable sense of the expected duration and can keep the estimate close.

### Acknowledging the action immediately

Whatever else you do for the loading state, you must acknowledge the triggering action in the instant-feeling range. This is the single most important rule.

If a user taps a button and nothing visibly changes for even a brief moment, their first thought is "did that work?" That doubt — the doubt-loop — is the beginning of bad perceived performance, regardless of what happens next. The button should look pressed the moment the finger lifts. The form should look submitted the moment the button is clicked. Something must change immediately.

This acknowledgment is separate from the loading indicator. You can acknowledge the action (button goes to a pressed/submitted state) and *then* show a skeleton or spinner once the delay-before-indicator timeout fires. The two are different feedback for different moments:

- **Moment 0** (instant): acknowledge that the action was received
- **Moment 1** (after delay-before-indicator threshold): show loading state if still waiting
- **Moment 2** (on arrival): resolve into real content, clearly

If you only do one of these three things, do Moment 0. An acknowledged wait is tolerable. An unacknowledged wait makes users feel like they're shouting into a void.

### Non-blocking operations and toasts

Some operations don't need to block the user at all. Exporting a report, sending a batch email, generating a file — the user triggered the action, but they don't need to stare at a spinner while it completes. They can keep using the product.

For these operations, the right pattern is to acknowledge immediately ("Export started — we'll notify you when it's ready"), do the work in the background, and surface a toast when it's done. The toast is a small, transient notification: "Your export is ready. Download." It appears, lives for a few seconds, and disappears — or lingers until the user interacts with it, depending on whether the action is time-sensitive.

Toasts have their own design traps. They should not be the *only* feedback for a blocking operation — if the user has to wait and has nothing to do in the meantime, a toast on completion doesn't help them during the wait. Toasts are for non-blocking background work. They're not a substitute for a loading state.

### The fastest loading is no loading: forward reference to rung 7

There's a technique that sidesteps the waiting problem entirely by responding instantly as if the operation already succeeded — updating the UI before the server confirms, and rolling back quietly if the server disagrees. This is called optimistic UI.

It's the fastest "loading" feedback because there is none. The interaction feels immediate. Rung 7 covers this pattern fully: when to use it, how to design the rollback, and what honest feedback looks like when the optimistic assumption turns out to be wrong. For now, file it as: the best wait is a wait the user doesn't experience.

---

## The workflow (copy this)

**Use this process any time you need to design the waiting experience for a data-loading screen.**

1. **Estimate the expected wait.** Get a real number from engineering — p50, p95. Not "usually fast." Understand the realistic range: what does a typical user experience, and what does a slow-network user experience? Design for both.

2. **Classify the wait by the two axes.** Plot it on the duration/predictability grid. Short + unpredictable? Medium + predictable? Long + non-blocking? This gives you the candidate feedback patterns.

3. **Choose the feedback pattern.** From your classification, you likely have one or two candidates. Rule out options that don't fit. Prefer skeletons over spinners when the content has a known layout. Prefer background + toast over blocking the user when the operation is genuinely separable from their current task.

4. **Design the three moments explicitly.**
   - **Moment 0 — First instant:** What changes the moment the user acts? Button state? Form state? Something must change here.
   - **Moment 1 — During the wait:** After the delay-before-indicator threshold, what does the user see? Skeleton? Spinner? Progress bar? Specify the layout of this state.
   - **Moment 2 — Arrival:** What happens when the content arrives? Does it snap in? Fade in? Does the skeleton dissolve into real content? Is there a success signal, or does the content speak for itself?

5. **Specify the delay-before-indicator threshold.** If your p50 is in the instant-feeling range, you may want to suppress the loading indicator for fast responses and only show it when the wait extends. Confirm with engineering what value makes sense for your context.

6. **Check for the edge cases.** What does the user see if the request fails? What does the user see if the data is empty? These are not loading states, but they are arrival states that must be designed.

7. **Check for the very-slow case.** If the wait goes long — network dropout, server overload — what does the user see after an extended delay? Is there a fallback message? An option to cancel and retry? A background notification that frees the user to leave the screen?

8. **Document it.** Produce the artifact below. This becomes the spec for both engineering and QA.

---

## Produce the artifact

Copy this template and fill it in for one loading screen. The goal is a written spec that any engineer or QA tester can read and verify.

```
## Waiting Experience Spec: [Screen Name]

### Context
- What action triggers this load? (e.g., "User navigates to Feed tab")
- What data is being fetched? (e.g., "Personalized post feed, ~20 items")
- Expected wait range: [p50 estimate] / [p95 estimate]
- Is the wait predictable in length? [Yes / No / Partially]
- Is the operation blocking or non-blocking? [Blocking / Non-blocking]

### Classification
- Duration band: [Instant-feeling / Attention-hold / Mind-wanders]
- Predictability: [Determinate / Indeterminate]
- Chosen feedback pattern: [None / Delay+Skeleton / Delay+Spinner /
  Determinate Progress / Background+Toast]
- Justification: (1–3 sentences explaining why this pattern over alternatives)

### Moment 0 — First Instant (within immediate acknowledgment range)
- What changes the moment the user acts?
- Example: "The tab bar item shows a selected state immediately. The previous
  screen content fades to reduced opacity."

### Moment 1 — During the Wait (after delay-before-indicator threshold)
- Delay-before-indicator threshold: [value, e.g., "250ms" — confirm with eng]
- What does the user see if still loading after the threshold?
- Specify layout: how many skeleton rows? What shapes? Where is the spinner?
- Example: "Three skeleton rows appear: a 40px circle on the left, a full-width
  bar at 18px height, and two shorter bars at 14px height. Row height matches
  the real card height. Grey, no animation beyond a subtle shimmer."

### Moment 2 — Arrival
- How does the real content replace the loading state?
- Is there a transition? (e.g., crossfade, skeleton dissolves, content drops in)
- Is there a success signal? (e.g., subtle scale, toast, nothing extra needed)
- Example: "Skeleton bars crossfade to real content over 150ms. No additional
  success animation — the content arriving is self-evident."

### Edge Cases
- Empty state: (What does the user see if the fetch succeeds but returns zero items?)
- Error state: (What does the user see if the fetch fails?)
- Very long wait (beyond [N] seconds): (Is there a message? A cancel option?)
- Cached / instant load: (If data is already cached and appears before the
  delay-before-indicator threshold, no skeleton should flash.)
```

---

## Pitfalls

**Pitfall 1: Spinner for everything, regardless of duration**
The tell: Your loading state is a centered spinner. You use it whether the operation takes 80ms or 8 seconds. Short operations flash the spinner and resolve before the user has time to process it. Long operations leave the user staring at a rotating ring with no sense of progress.
Fix: Classify each loading scenario by duration and predictability. Add a delay-before-spinner threshold so fast responses never show an indicator at all. Replace spinners with skeletons for medium-duration loads where the content structure is known.

**Pitfall 2: Skeleton that doesn't match the real layout**
The tell: Your skeleton screen shows a layout with one column and two lines per card. The real content has three columns and a full-bleed image header. When the content arrives, the layout jumps completely, and the user's eye has to reorient from scratch.
Fix: Build your skeleton to match the actual content structure as closely as possible. If your content is highly variable in structure, a skeleton may not be appropriate — a neutral spinner is more honest than a misleading skeleton. Treat the skeleton layout as a design deliverable that must stay in sync with the real layout through product changes.

**Pitfall 3: Progress bars that lie or get stuck**
The tell: The progress bar races to 90% in the first two seconds, then crawls. Or it pauses at 99% for fifteen seconds. Or it jumps backward when a stage estimate is recalculated. Users start to believe the process has hung.
Fix: Use determinate progress only when you have genuine, meaningful progress information. Move early and continuously rather than front-loading easy stages. If the last stage of a process is unpredictable, switch to an indeterminate indicator for the tail rather than showing a frozen bar. Phantom progress (slow, continuous movement) is acceptable when duration is somewhat predictable, but cap how far the bar advances before real completion data is available.

**Pitfall 4: Blocking the whole UI for a small async action**
The tell: The user clicks "Export to PDF." The entire screen overlays with a spinner and is unresponsive for eight seconds while the export generates. The user can't navigate elsewhere, can't start another task, can't even close the screen.
Fix: Non-blocking operations should be handled in the background. Acknowledge immediately ("Export started"), free the user to keep working, and surface a toast when the export is ready. Reserve full-screen blocking indicators for operations that genuinely prevent any further action — which is rarer than most products assume.

**Pitfall 5: No feedback at all on a slow action**
The tell: The user clicks "Submit." Nothing changes. No button state change, no indicator, no message. After three seconds they click again. After five seconds they wonder if the page is frozen. When the response finally arrives, two duplicate submissions have been created.
Fix: Always acknowledge the action at Moment 0 — the instant of the user's gesture. The button can show a loading state, a disabled state, or simply appear pressed. Something must change immediately. Even if you choose to suppress a loading indicator for fast responses, the acknowledgment must happen instantly.

**Pitfall 6: Flashing a loading state for cached or instant data**
The tell: Data is already in cache. It will appear in under the instant-feeling threshold. But the code unconditionally shows a skeleton or spinner first, then immediately replaces it. The user sees a brief flash of skeleton that disappears before they can even read it.
Fix: Use a delay-before-indicator pattern unconditionally. If the data arrives before the threshold fires, cancel the pending indicator before it renders. This requires the loading-state timer to be cancellable. The result is that cached and fast responses are seamless, while slower responses get appropriate feedback. Never show a loading state that you know will be visible for less than a perceptible moment.

---

## Terms used

- **Perceived performance** — The felt sense of how fast an interface responds, which can diverge significantly from measured actual performance. Perceived performance is designable independently of backend speed.

- **Actual performance** — Measured technical speed: server response time, bytes transferred, time to first byte, largest contentful paint. Controlled by engineering, not directly by interaction design.

- **Latency** — The delay between a user's action and the system's response. Some latency is irreducible (network round-trip time); some is reducible through optimization; the perception of latency is always designable.

- **Spinner** — An animated icon (rotating ring, pulsing dots) indicating that something is happening without conveying any information about duration or progress. An indeterminate indicator appropriate for short-to-medium unpredictable waits.

- **Indeterminate progress** — A loading indicator that signals "work is happening" without specifying how much is done or how long remains. Spinners are the canonical indeterminate indicator.

- **Determinate progress** — A loading indicator (usually a progress bar or step counter) that shows how much of the work is complete relative to the total. Requires real progress data; breaks trust if it misrepresents the actual state.

- **Skeleton screen** — A layout placeholder made of grey shapes roughly matching the structure of incoming content. Allows the user's eye to pre-orient before content arrives, making the reveal feel faster and less jarring than a spinner replacement.

- **Time-perception thresholds** — Qualitative bands of human delay perception: the instant-feeling range (gap not consciously noticed), the attention-hold range (gap noticed, attention stays focused), and the mind-wanders range (wait long enough that attention drifts). Specific millisecond boundaries vary by study and context; understand the shape, not the numbers.

- **Delay-before-spinner** — A design pattern where you wait a brief timeout before showing any loading indicator. Operations that resolve before the timeout fires show no indicator at all, avoiding a flash. Operations that exceed the timeout show the indicator just in time to be useful.

- **Background (non-blocking) feedback** — A pattern for long operations that don't require the user to wait: acknowledge immediately, do the work in the background, and surface a toast on completion. Frees the user to keep using the product.

- **Toast** — A small, transient notification that appears briefly (typically at the top or bottom of the screen) to communicate the result of a background operation. Used for non-blocking confirmations and completions, not as a substitute for blocking loading states.

- **Acknowledgment** — The immediate (Moment 0) change that confirms the system received the user's action. Separate from the loading indicator. Must happen within the instant-feeling range.

- **Doubt-loop** — The cycle of uncertainty a user enters when an action produces no visible feedback. "Did that work? Should I try again? Is the page frozen?" Begins within the attention-hold range if no acknowledgment has appeared.

- **Loading state** — One of the defined states a UI component can be in: data has been requested but has not yet arrived. A missing loading state is a common source of perceived jank.

- **Empty state** — The UI state when a fetch succeeds but returns no data. A distinct state from loading and error; requires its own design.

- **Optimistic UI** — A technique (covered in rung 7) where the UI updates immediately as if the operation succeeded, without waiting for server confirmation. The fastest form of "loading feedback" because there is none.

- **Phantom progress** — Artificially advancing a progress bar even when no real progress data is available, to give users a sense of forward movement during an unpredictable wait. Useful when done carefully; breaks trust if the bar diverges severely from reality.

---

## Going deeper

**Read:**
- The research literature on perceived wait time and loading indicators is spread across HCI papers and practitioner writeups. Search for work on "skeleton screens vs spinners" and the original Luke Wroblewski writing on skeleton screens for the practitioner perspective. For the psychological underpinning, look into research on "filled" vs "unfilled" waiting time — the consistent finding is that time filled with information passes more quickly.
- Bill Buxton's writing on input latency and "time to first byte of ink" has useful framing even though it predates modern web interfaces.

**Practice:**
- Take one screen in a product you use regularly that has a loading state. Time it with a stopwatch. Classify it by duration band and predictability. Then ask: does the current feedback match that classification? What would you change?
- Try building a delay-before-spinner in a simple prototype. Implement a data fetch that takes a variable amount of time, and observe the difference in feel between always-showing-a-spinner versus showing-only-when-needed.

**Bridge to Rung 7 — Optimistic UI, Rollback, and Honest Feedback:**
Everything in this lesson assumes the system makes the user wait for the server. Rung 7 breaks that assumption. The observation that "the fastest wait is no wait" leads directly to optimistic UI: respond instantly by assuming the operation succeeds, update the interface immediately, and reconcile quietly in the background. This works surprisingly often — many operations (liking a post, reordering a list, marking a task complete) almost never fail, and when they do, a quiet rollback preserves trust better than a blocking spinner would have. But optimistic UI has failure modes of its own: what happens when the assumption is wrong? How do you roll back gracefully? How do you be honest about the failure without alarming the user? Those are the questions rung 7 answers.
