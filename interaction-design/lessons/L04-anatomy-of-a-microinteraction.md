# L04 — The Anatomy of a Microinteraction

> **The charger click**: Every interface moment you never notice has four invisible parts — and knowing them is how you stop guessing when one feels wrong.

**Tier:** Novice  ·  **Lesson handle:** Write the full four-part anatomy (trigger, rules, feedback, loops & modes) of one familiar microinteraction, then redesign one part and state what the user now experiences differently.

---

## Intuition

Picture the moment you plug a laptop charger into the wall and into the port on the side of your machine. The cable seats with a small click. The charging indicator light on the barrel turns green. On your screen, the battery icon in the menu bar shifts — a little lightning bolt appears inside it, and the percentage starts ticking up. Your laptop emits a soft, rising two-note chime.

You did not think about any of this. You barely noticed it happened. And yet if the light stayed dark, if the icon didn't update, if there was no chime — you'd feel it immediately. You'd unplug and replug. You'd wonder if something was wrong with the cable, the port, the machine. Your confidence would drain into a small, nagging doubt: *Is it actually charging?*

That entire moment — plug in, light turns green, icon updates, chime plays — is a microinteraction. It is one small, contained response to one small, contained action. It has a shape, a structure, a beginning and an end. And that structure is the same whether we're talking about a charger light or a heart icon on a photo or a toggle switch on a settings page.

The designer Dan Saffer, in his book *Microinteractions*, gave this structure a name and broke it into four parts: **trigger, rules, feedback, and loops & modes**. These four parts are the anatomy of every microinteraction that has ever been designed. Learn them and you gain two things: a vocabulary for describing what's already there, and a diagnostic tool for finding exactly what's wrong when something feels off.

---

## What's actually happening

### What is a microinteraction?

A microinteraction is a single, contained moment designed around one small task. It is not a screen, not a flow, not an onboarding sequence. It is the moment the switch responds when you flip it. The moment the form field turns red when you leave a required box blank. The moment a message is marked as delivered.

The interaction designer Saffer describes them as the "feel" of a product — the texture that distinguishes a crafted thing from a merely functional one. Two apps can do the same job, store the same data, produce the same output. The one with thoughtfully designed microinteractions feels alive. The other feels like a spreadsheet in a trench coat.

You can also think of it this way: features are the things people come for. Microinteractions are the reason they stay and trust. Nobody switches to a new email client because its checkmark animation is delightful. But they do tell their friends about apps that "just feel right," and what they're pointing at — without knowing it — is a hundred well-designed microinteractions adding up.

### The four parts: an overview

Every microinteraction, from a toggle switch to a pull-to-refresh gesture to a live-updating search field, can be decomposed into the same four parts:

1. **Trigger** — what initiates the microinteraction
2. **Rules** — the logic that governs what happens
3. **Feedback** — what the user perceives as the rules run
4. **Loops & modes** — how the microinteraction behaves over time and in special conditions

Notice the split: trigger and feedback are the *experienced* parts — the user touches and sees and hears them. Rules and loops & modes are the *built* parts — they live in code and logic, invisible to the user but defining everything.

---

### Part 1: The Trigger

The trigger is the initiating event. Something happens, and the microinteraction begins.

Triggers come in two flavors: **manual triggers** and **system triggers**.

A **manual trigger** is a deliberate user action. Tapping a like button. Pressing a toggle. Pulling down on a feed. Typing into a search field. The user consciously did something, and the microinteraction fires in response. Most of the triggers we spend time designing are manual, because we have the most control over how they're presented and how they're initiated.

A **system trigger** is an event the system detected rather than the user caused. The battery reached 20%. A new message arrived. The network connection dropped. GPS detected you entered a geofenced area. The user wasn't pressing anything — the system noticed a condition and the microinteraction fires automatically.

The important design consideration for triggers is that **a trigger should be obvious and should match its affordance**. This is the lesson from Rung 3 replaying in a new frame. A manual trigger needs a signifier that invites the right gesture — the pull-to-refresh interaction is triggered by a downward drag, and if the list doesn't look draggable, users will never find the trigger. A system trigger needs to be timely and contextual — a "battery low" alert that fires while you're in a full-screen presentation is correctly triggered but disastrously timed, which means the *rules* need to account for context even if the trigger itself is sound.

The trigger also sets expectations. A button tap promises immediate response. A press-and-hold promises a deliberate, gated action. A system notification promises it's worth interrupting you. Violating those implicit promises — triggering too early, too late, or with a gesture that doesn't match the advertised affordance — creates the first crack in the microinteraction.

---

### Part 2: The Rules

The rules are the invisible logic that defines what the microinteraction is allowed to do, in what order, with what constraints. They're the part you program. The user never sees the rules directly — they only see the rules *through* the feedback. But every failure in feedback eventually traces back to a failure in the rules, because the feedback can only communicate what the rules define.

Rules answer questions like:

- **What's possible?** Can the toggle be in two states or three? Can you "unlike" something you already liked, or is the action irreversible?
- **In what order?** Does the feedback play before or after the server confirms? What if the server takes two seconds?
- **What are the limits?** Can you add unlimited items, or does it cap at some number? What happens when you hit the cap?
- **What's the default?** Does the toggle start on or off? Does a counter start at zero or at some remembered value?
- **Is the action reversible?** Can the user undo it, either explicitly (an undo button) or implicitly (toggling again)?

Rules are where you make the real design decisions, even though they live in the invisible layer. When a designer says "the toggle should remember your preference," that's a rule. When they say "you can unlike a post but it doesn't decrement the public count," that's two rules. When they say "a like triggers immediately without waiting for the server," that's a rule with significant downstream consequences for the feedback and the loops.

The rules also determine what's possible and what isn't. A password field with a "hide/show" toggle has a rule that says both states are always available. A "delete account" button might have a rule that says it triggers a confirmation modal rather than executing immediately. These constraints aren't accidental — they're deliberate choices encoded as rules, and they shape every other part of the microinteraction.

One axis worth thinking about explicitly: **reversibility**. Rules that permit reversal (toggle, undo, unlike) are generally forgiving interactions. Rules that don't (send, delete without confirmation, purchase with one tap) are irreversible interactions that should usually have friction baked into the trigger or the feedback to ensure the user meant it. The rule about reversibility directly shapes the feedback — reversible actions can afford lighter, faster feedback; irreversible ones often warrant a moment of deliberate pause.

---

### Part 3: The Feedback

Feedback is the perceivable manifestation of the rules. It is everything the user sees, hears, or feels as the microinteraction runs. The icon changing. The knob sliding. The haptic pulse. The success chime. The error color.

Feedback is what makes the rules real to the user. Without feedback, rules are just logic running invisibly. With feedback, they become a felt experience.

There is one master principle that governs feedback design: **feedback should be as small as possible while still being clear**. This sounds simple and is constantly violated. The temptation is to make feedback elaborate — satisfying animations, layered sound design, complex transitions. The discipline is to ask: what is the absolute minimum the user needs to perceive to feel confident the rule ran? Often that's much less than what gets built.

Feedback can be delivered through multiple channels:

- **Visual**: color changes, motion, icon state changes, text updates, elevation shifts
- **Audio**: chimes, clicks, confirmation sounds, error tones
- **Haptic**: vibration patterns on touch devices, force feedback on hardware controls

Most feedback is visual because most interfaces are visual. Audio and haptic feedback are powerful but contextually unreliable — users are in a library, or their phone is silenced, or they're using a device that doesn't vibrate. Visual feedback is the baseline; the others are enhancements.

The critical distinction that separates good feedback from confusing feedback: **feedback should illuminate the rules, not the system's internals**. This is subtle but important. If the user presses a toggle and the feedback is "request sent to server," that's system state — it tells them what the computer did, not what they accomplished. If the feedback is the toggle visually switching position and the feature activating, that's user-meaningful state — it tells them what the outcome is, which is what they care about. The rule of thumb: phrase feedback in terms of the user's task, not the implementation's steps.

This is also why good feedback often hides complexity. The like button doesn't say "POST /api/likes HTTP 200." It turns red. The rules ran. The feedback represents the *outcome*, and the outcome is exactly what the user wanted to know.

One more principle: feedback should be **proportional** to the action. A message being sent might warrant a subtle confirmation. An account being permanently deleted might warrant a strong, visually prominent confirmation state. The weight of the feedback signals the weight of the action. Getting this wrong in either direction is jarring — lightweight feedback on a heavy action makes the user nervous ("did it really delete?"); heavyweight feedback on a light action is exhausting ("why is it making such a big deal out of me checking this checkbox?").

---

### Part 4: Loops & Modes

The first three parts — trigger, rules, feedback — describe one instance of a microinteraction. The fourth part asks: what happens across time, repetition, and special conditions?

**Loops** are about how the microinteraction behaves the tenth time, the fiftieth time, the thousandth time. Saffer calls this the **long loop**. What the user experiences on their first encounter with a microinteraction is almost never what they experience after months of daily use. The toggle animation that felt polished and satisfying the first three times they used it might feel like an obstacle by week two.

The long loop is one of the most commonly neglected parts of microinteraction design, for a simple reason: designers and developers experience the interaction far fewer times than power users do. You prototype it, you test it, you ship it. You've seen it maybe a hundred times total. A daily user will see it ten thousand times in a year. Feedback that requires the user to watch a half-second animation before they can move on is fine when you're discovering the interface. It's death by a thousand cuts when it's the hundredth time.

Good long-loop thinking asks: does this feedback *interrupt* the user or merely *inform* them? Can it be subtle enough to fade into the background on the hundredth use while still being perceivable? Is there anything in the feedback design that becomes an obstacle over time — a delay, a forced pause, an animation the user can't skip?

**Modes** are special operational states that change the rules. A few common modes worth designing for deliberately:

- **Offline mode**: what happens to the microinteraction when there's no network? A like button that usually fires a server request — does it still work offline? Does it queue? Does it silently fail? Does it tell the user it'll sync later?
- **First-run mode**: the very first time a user encounters a microinteraction, do they need additional signposting? A pull-to-refresh needs a visual hint the first time because the gesture is hidden. After that, the hint can disappear.
- **Error mode**: what happens when the rules run but something goes wrong? The optimistic like fired immediately, but the server returned an error. Does the state roll back? Does the user find out?
- **Disabled mode**: what does the microinteraction look like when it's present but unavailable? A toggle that's off and locked looks different from a toggle that's off and interactive.

Modes are where most microinteractions are underspecified. Designers define the happy path — the case where everything works as intended — and stop there. Then a user on a train enters a tunnel, and the like button enters an undefined state, and nobody knows what it should do because nobody designed the offline mode.

---

### Worked example 1: The toggle switch

Walk the toggle switch through all four parts.

**Trigger**: Manual trigger. The user taps or clicks the toggle control. The affordance — a pill-shaped track with a round knob inside it — signals "slide this" or "tap this." The signifier matches the trigger.

**Rules**: Binary state — on or off. Only one state is active at a time. Tapping switches to the opposite state. The new state persists; it's written to storage or state management and survives page reload, app close, session end. The toggle cannot be in an intermediate state (exception: an indeterminate state may exist during saving, which is effectively a loading state and belongs to the feedback layer). There may be a disabled mode where tapping has no effect.

**Feedback**: Visual. The knob slides from one side of the track to the other. The track changes color — typically a muted neutral for "off," a saturated accent color for "on." The motion of the slide is directional and communicates which state is now active by virtue of the knob's position. On mobile, there may also be a subtle haptic pulse on completion. The feedback takes roughly 200–300 milliseconds — long enough to be perceived as a deliberate transition, short enough to not feel slow.

**Loops & modes**: The long loop is benign — the toggle animation is short and unobtrusive, and over thousands of uses it fades into background perception rather than becoming an obstacle. Special modes: if the feature the toggle controls is unavailable (network required but offline, or permission not granted), the disabled visual state needs to communicate why the toggle is locked, ideally through a tooltip or adjacent text, not just through visual dimming alone. First-run mode: no special treatment needed — the toggle is a platform convention and users recognize it.

Now try redesigning one part. What if we changed the **feedback** to omit the sliding motion entirely — the knob just *blinks* from one side to the other, no animation? The user now experiences a less spatial response. The transition no longer communicates direction — they can't read "the knob moved right, so it's now on." They have to read the color and/or text label to know the new state. The interface feels slightly more abrupt, slightly more uncertain. The feedback was doing real communicative work with its motion, and removing it means that work now falls entirely on color and label. The experience is subtly less confident.

```js
toggleEl.addEventListener('click', () => {           // trigger
  if (state.disabled) return;                         // rules
  const next = !state.on;
  state.on = next;
  saveToStorage('toggle.on', next);
  toggleEl.classList.toggle('is-on', next);            // feedback
  toggleEl.setAttribute('aria-checked', String(next));
});
```
*Each line of the handler maps to one part of the anatomy — the comments are the anatomy, not decoration.*

---

### Worked example 2: Pull-to-refresh

**Trigger**: Manual trigger, but a *hidden* one. The user pulls down on a scrollable list past its natural top edge. This is a gesture trigger, not a tap. The challenge is discoverability — the trigger has no visible affordance until the gesture is partially performed. This is why first-run mode matters: some implementations show a small indicator arrow or animate a hint the first time, then suppress it on subsequent sessions.

**Rules**: The pull must cross a threshold distance before the refresh fires — a short, accidental pull doesn't trigger it. Below the threshold, releasing returns the list to its resting position without refreshing. Above the threshold, releasing fires the refresh. While refreshing, additional pull-to-refresh gestures are ignored (the interaction is non-reentrant while in progress). On completion, the list updates and returns to its top position.

**Feedback**: As the user pulls, the list drags down and a loading indicator becomes visible above the list content. The indicator may track the pull distance (more drag = more indicator revealed), giving the user a sense that they're "pulling" the data toward themselves. Once the threshold is crossed, the indicator may snap into a distinct state (spinning, or a different icon) to signal that release will trigger the refresh. On completion, the indicator disappears and new content appears at the top.

**Loops & modes**: Long loop — pull-to-refresh is a fast enough gesture that it doesn't become burdensome. The animation is tied to user motion (you're pulling it, so the motion feels earned). Modes: offline mode is critical here — if there's no connection, pulling should not appear to start a refresh and then silently fail. The feedback should communicate the inability to refresh. Error mode: if the refresh request fails, the list should return to its previous state and signal the failure.

---

### Worked example 3: The like button

**Trigger**: Manual trigger. A tap or click on a heart or thumbs-up icon. The affordance is the icon itself — its shape communicates "react to this."

**Rules**: Toggle behavior — liking once marks the content as liked; liking again unlikes it (most implementations). The like count visible to other users may or may not update in real time. Whether the action fires the server request before or after the feedback is a consequential rules decision — optimistic UI (covered in Rung 7) fires the feedback instantly and sends the request in parallel. The rules must also decide what happens on failure: if the server rejects the like, does the UI roll back?

**Feedback**: The icon state changes — outlined to filled, with an accent color. Many implementations add a small burst or bounce animation on the fill transition (a quick scale-up, a particle burst). The like count increments by one. If there are secondary social signals (who else liked it), those may update in a secondary zone.

**Loops & modes**: A social like is typically a low-frequency action on any given piece of content, so the animation doesn't become exhausting. But on an app used heavily throughout a day (say, a photo feed), the like animation fires many times. It should be fast and unobtrusive. Offline mode: likes are a good candidate for optimistic action with a queue — fire the feedback immediately, queue the request, send when connection restores. Error mode: if the server fails and the UI rolled back, the user should understand the like didn't register without having to guess.

---

## The workflow (copy this)

Use this process every time you encounter or design a microinteraction.

**Step 1: Name the trigger.**
What initiates this? Is it a deliberate user action (manual) or a detected system event (system)? Does the trigger have a visible signifier that matches the gesture required? Is the trigger discoverable?

**Step 2: Write the rules.**
What states are possible? What's the sequence? What are the limits? Is the action reversible? What's the default? Where does the state live (session, storage, server)? Write these down before touching any visual design. They are your contract with the feedback.

**Step 3: Design the feedback.**
What is the minimum perceivable response that fully communicates the rule outcome? Which channels does it use (visual, audio, haptic)? Does the feedback represent the user's outcome or the system's internal steps? Is its weight proportional to the action's weight?

**Step 4: Specify loops & modes.**
What does this feel like on the fiftieth use? On the five hundredth? Does the feedback create any obstacle over time? What modes must be designed: offline, error, disabled, first-run? For each mode, what do the rules and feedback do differently?

**Step 5: When it feels wrong, diagnose by part.**
Something is off. Before guessing at solutions, locate the break:

- Does the trigger not fire when expected, or fire unexpectedly? → Trigger problem.
- Does the wrong thing happen after a valid trigger? → Rules problem.
- Does the right thing happen but feel undetectable, confusing, or disproportionate? → Feedback problem.
- Does it feel fine at first but tedious or broken in specific conditions (offline, repeat use, error)? → Loops & modes problem.

Most microinteraction complaints, when you trace them back, are **feedback problems** — the rules are running correctly but communicating the wrong thing or communicating nothing at all. The second most common failure is **an unconsidered loop or mode** — usually offline or error — that was never designed and defaults to a silent or broken state.

```mermaid
flowchart TD
    A["Something feels off"] --> B{"Trigger fires as expected?"}
    B -->|No| C["Trigger problem"]
    B -->|Yes| D{"Right thing happens after trigger?"}
    D -->|No| E["Rules problem"]
    D -->|Yes| F{"Result feels undetectable,<br/>confusing, or disproportionate?"}
    F -->|Yes| G["Feedback problem"]
    F -->|No| H{"Fine at first, but tedious<br/>or broken offline, on repeat, or on error?"}
    H -->|Yes| I["Loops and modes problem"]
    H -->|No| J["Anatomy is sound — look elsewhere"]
```
*The Step 5 diagnostic as a decision path — most complaints resolve at the feedback branch before reaching loops and modes.*

---

## Produce the artifact

Write a four-part anatomy spec for one microinteraction. Use this template exactly.

```
# Microinteraction Anatomy — [Name of microinteraction]

## Trigger
- Type: [Manual / System]
- What initiates it: [describe the user action or system event]
- Signifier / discoverability: [what makes the trigger findable or obvious]
- Notes: [edge cases, timing, context constraints]

## Rules
- States possible: [list all valid states]
- Sequence: [what happens in what order]
- Limits / constraints: [caps, guards, thresholds]
- Default: [what state does it start in]
- Reversibility: [is it undoable? how?]
- Where state lives: [in-memory / local storage / server / synced]

## Feedback
- Channel(s): [visual / audio / haptic]
- What the user perceives: [describe each feedback element]
- What it communicates: [user-meaningful outcome, not system steps]
- Weight / proportion: [is the intensity right for the action's weight?]
- Minimum viable feedback: [what's the least that must be present to feel complete]

## Loops & Modes
- Long loop: [what does the 500th use feel like? any friction?]
- Offline mode: [what happens without a network?]
- Error mode: [what happens if the operation fails?]
- Disabled mode: [what does it look like when unavailable?]
- First-run mode: [does the first encounter need additional signposting?]

---

## Redesign one part

**Part I'm changing:** [Trigger / Rules / Feedback / Loops & Modes]
**Original:** [what it was]
**Redesign:** [what it becomes]
**What the user now experiences differently:** [one or two sentences, from the user's point of view]
```

Fill this in completely before building anything. If you can't answer a cell, that gap is a design decision you haven't made yet — make it now, not in code.

---

## Pitfalls

**Pitfall 1: Designing feedback before defining rules**
The tell: You have a beautiful animation for a toggle but you haven't decided whether the state persists across sessions. Six weeks later a developer asks "should this reset on logout?" and nobody knows.
Fix: Rules are the contract; feedback is the display. Write the rules first. Every feedback decision should be derivable from the rules you've already made. If the feedback implies something the rules don't support, one of them is wrong.

**Pitfall 2: Forgetting the long loop**
The tell: A micro-animation that received glowing feedback in usability testing becomes a source of subtle irritation six months post-launch. Power users find the interface slow. Nobody can name exactly why.
Fix: For any feedback element that introduces a deliberate pause or required wait, ask: "Would I tolerate this on my fiftieth use today?" If the answer is no, shorten it, make it skippable, or make it ambient (happening in the background without requiring the user to watch it). Satisfaction and habit are different states. Design for the habit, not the discovery.

**Pitfall 3: No offline or error mode**
The tell: On a poor connection, tapping the like button appears to do nothing. Or it appears to work, and then later appears undone with no explanation. Users file bug reports saying the feature "doesn't work."
Fix: Offline and error are not edge cases — they are modes. Every microinteraction that involves a network request must have an explicit answer to "what happens when the network is absent or the server fails?" Even if the answer is "tell the user and do nothing," that is a design decision. Silent failure is never acceptable.

**Pitfall 4: Trigger that doesn't match its signifier**
The tell: Users ask "how do I refresh this?" even though pull-to-refresh is implemented. Or users try to drag a control that only accepts clicks. Or a system trigger fires at a moment that feels random and disconnected.
Fix: Revisit the signifier. If the gesture required by the trigger doesn't match what the element looks like it invites, the trigger is discoverable only by accident. Add signposting (first-run hint, tooltip, visible affordance) or change the trigger to match the affordance that's already there.

**Pitfall 5: Feedback that exposes system internals rather than user outcomes**
The tell: The feedback says "Syncing..." when the user just wanted to know their message sent. Or it shows a request ID. Or it shows a timestamp in UTC. Or the error message says "500 Internal Server Error" instead of "Something went wrong — try again."
Fix: Before finalizing any feedback, ask: "Is this communicating what the user accomplished, or what the system did?" Translate system events into user-meaningful language and state. The rule is that feedback represents outcomes, not implementation steps.

**Pitfall 6: Weight mismatch between feedback and action**
The tell: Checking a single checkbox triggers a loud sound, a full-screen animation, and a modal confirmation. Or: permanently deleting a file triggers only a subtle icon change with no confirmation.
Fix: Calibrate the intensity of feedback to the irreversibility and consequence of the action. Light, reversible actions — subtle feedback. Heavy, irreversible actions — deliberate, prominent feedback (and often a confirmation step built into the rules). Users read feedback weight as a signal of action weight. Mismatch in either direction destroys trust.

---

## Terms used

- **Microinteraction**: A single, contained interface moment designed around one small task — the unit of texture in a crafted product.

- **Trigger**: The initiating event of a microinteraction. Can be a deliberate user action (manual trigger) or a system-detected event (system trigger).

- **Manual trigger**: A trigger caused by a deliberate user gesture — a tap, click, drag, or press.

- **System trigger**: A trigger caused by a condition the system detected, not a user gesture — a network state change, an arriving notification, a threshold being crossed.

- **Rules (microinteraction)**: The invisible logic governing what a microinteraction is allowed to do, in what sequence, with what constraints. The built layer that the user never sees directly.

- **Feedback**: The perceivable manifestation of the rules — everything the user sees, hears, or feels as a microinteraction runs. Can be visual, audio, or haptic.

- **Loops and modes**: The fourth part of a microinteraction: how it behaves across repeated use (the long loop) and under special conditions (offline, error, first-run, disabled).

- **Long loop**: The experience of a microinteraction across many hundreds or thousands of uses — the measure of whether it wears well or becomes an obstacle.

- **Mode**: A special operational state that alters what a microinteraction's rules do — offline mode, error mode, disabled mode, first-run mode.

- **Toggle**: A binary-state control that switches between on and off. A canonical example for practicing the four-part anatomy because its rules, feedback, and modes are bounded and clear.

- **Pull-to-refresh**: A gesture-triggered microinteraction that reloads list content by dragging past the natural top edge of a scrollable area. Notable for its hidden trigger and threshold-based rules.

- **Affordance**: What an element is actually capable of doing — the real interaction possibility, independent of whether it's visible.

- **Signifier**: The visible cue that advertises an affordance and signals how to interact — the shape, label, color, or motion that says "do this to me."

- **Optimistic UI**: A rules strategy in which the UI assumes success and shows the successful feedback state immediately, before server confirmation, then reconciles if the server disagrees.

- **Silent failure**: A failure mode in which an operation fails without any feedback to the user — an unconsidered error mode that leaves the user without information.

- **Reversibility**: A property of a microinteraction's rules — whether the action can be undone by the user. Reversible actions can afford lighter feedback; irreversible ones typically warrant friction and weight.

- **Discrete input**: Input that fires at a point in time — a tap, a click, a button press. Contrast with continuous input.

- **Continuous input**: Input that streams over time as the user holds or drags — pull-to-refresh mid-pull, a slider being dragged. The feedback must track the gesture in real time.

- **Perceived affordance**: What a user *believes* an element can do, based on its appearance — may or may not match the true affordance.

- **Happy path**: The sequence of steps where everything works as intended — the case most commonly designed, but not the only one that requires design.

---

## Going deeper

**Read:**
Dan Saffer's *Microinteractions: Designing with Details* is the primary source for the four-part model used in this lesson. It is short and the examples are still instructive even where the visual design examples feel dated.

**Practice:**
Pick any app you use daily and find five microinteractions you've never consciously noticed. Run each one through the four-part template in "Produce the artifact." Pay special attention to which parts were clearly designed and which were left to defaults. Notice how often the "modes" section reveals something that was never explicitly designed.

Then find one microinteraction that feels slightly off — one that makes you flinch, pause, or check twice. Use the diagnostic in Step 5 of the workflow to name which of the four parts is the problem. Write one sentence describing the fix in terms of that part.

**Bridge to Rung 5:**
The feedback part of a microinteraction is where motion lives. In this lesson, "the knob slides from one side to the other" and "the icon fills with color" were treated as single facts. They are not — they are design decisions with their own internal variables: how long does the slide take, does it accelerate in or out, does it overshoot? These are the questions of motion craft, and they are the subject of Rung 5. The core insight to carry forward: motion in feedback is not decoration. It is communication. The direction, speed, and character of a move all carry meaning — and when the motion is wrong, the feedback is wrong even if every other part is right.
