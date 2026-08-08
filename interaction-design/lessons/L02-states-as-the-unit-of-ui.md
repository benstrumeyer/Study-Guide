# Lesson 2 — States as the Unit of UI

> **A component is not a picture**: it is a small state machine, and every state you skip is a moment where your user is left in the dark.

**Tier:** Beginner  ·  **Lesson handle:** A complete state inventory for one control (primary button) and one container (list/data view) — every state named, visually distinguished, and triggered.

---

## Intuition

Think about the light switch on your wall. It has exactly two states: on and off. You always know which state it is in because the physical position of the lever tells you without ambiguity. There is no "probably on," no "on but not working yet," no "on but the circuit is broken." The switch is a beautifully minimal state machine, and you never feel confused using it.

Now think about a typical "Submit" button in a web application. The designer opened their tool, drew a blue rectangle with white text that says "Submit," and delivered it. That is one state — the default. But the button in production will be asked to represent eight distinct situations: waiting to be clicked, being hovered, focused via keyboard, being actively pressed, disabled because the form is incomplete, loading because the request is in flight, errored because the server rejected the input, and maybe succeeded because everything worked. The designer drew one picture and handed it to an engineer who had to invent the other seven from scratch, or more likely, just… did not. The button looks the same disabled as it does enabled. It looks the same while loading as it does idle. Users click it twice. Users wonder if it worked. Users blame themselves when it does not.

This is the single most common reason interfaces feel "buggy" or "cheap" without anyone being able to put their finger on why. The code is not broken. The logic is probably fine. The problem is that the interface was designed as a static snapshot — one frame from a movie — instead of as a small machine that exists in time, moving through states in response to what the user and the system do.

The shift this lesson asks you to make is simple but it changes how you approach every component you will ever build: **stop drawing a component and start enumerating its states.** The drawing comes after. The list comes first.

---

## What's actually happening

### A control is a small state machine

A state machine is a concept from computer science, but you do not need the theory to use the idea. For our purposes, a UI state machine is just this: a component can be in exactly one state at a time, it responds to events by moving to a different state, and each state has a distinct appearance that communicates something to the user.

The word "exactly one state at a time" is doing a lot of work there. A button cannot be simultaneously disabled and loading. It cannot be both hovered and pressed in the same moment. When you think in states, you are forced to make decisions about these combinations rather than leaving them undefined. An undefined combination is a gap in your design, and gaps are where the interface feels broken.

The events that move a component from one state to another are called transitions. A hover state is entered when the cursor enters the element's bounding box. A loading state is entered when the user submits a form. An error state is entered when the server returns a failure response. The transitions are not decoration — they are the mechanism by which the interface communicates that something has changed, that the user's action had an effect, that the system is doing something. Rung 1 of this guide covered feedback as the core principle; states are the concrete vocabulary through which you deliver that feedback.

### The canonical interactive states for a control

When you are designing any interactive control — a button, a link, a checkbox, a select input, a chip, a toggle — you should work through this list and decide what each state looks and feels like:

**Default.** The control at rest, before the user has interacted with it in this session. It is available, it is doing nothing, it is waiting. This is the state you almost always design first, and it sets the visual baseline that all other states are understood relative to.

**Hover.** The cursor is over the control but the user has not clicked yet. On touch devices this state does not exist in the same way, which is a constraint worth knowing. Hover communicates interactivity — it answers the implicit question "can I click this?" A subtle shift in background color, a slight elevation, a cursor change from an arrow to a pointer: these are the conventional signals. Hover should never be the only way the user discovers that something is clickable, because that would make the element a hidden affordance — but more on that in Rung 3.

**Focus.** The control has keyboard focus. This is distinct from hover, and many interfaces collapse the two, which is a significant accessibility failure. A keyboard or assistive technology user who cannot see the cursor needs a visible focus indicator — typically a high-contrast outline — to know where they are in the interface. Browsers provide a default focus ring that many designers immediately remove because it is "ugly," and then ship an interface that is essentially unusable via keyboard. The focus state is not optional. It is where your keyboard and screen reader users live.

**Active / Pressed.** The user is in the act of clicking or tapping — the mouse button is held down, or the finger is touching the screen. This state exists for a fraction of a second, but it is the moment that provides the physical sensation of "I pushed this button." Without a pressed state, a button feels like tapping on glass. With one — a slight inward shift, a darker background, a reduced scale — the button behaves like a physical object responding to force. This is the state that makes interfaces feel tactile rather than flat.

**Disabled.** The control exists and is visible, but cannot be interacted with. This is one of the four "unglamorous critical" states that we will spend more time on below. The visual convention is reduced opacity — often around 40-50% — combined with a non-pointer cursor. The critical question that most interfaces skip: why is it disabled? If the user cannot tell what they need to do to enable it, the disabled state becomes a frustration rather than helpful guidance.

**Loading.** The control has been activated and is waiting for a response from a system — a network request, a background process, an asynchronous operation. A button in a loading state should typically become non-interactive (to prevent double-submission), and it should show some indication that work is happening. A spinner inside the button, the label changing to "Saving…", a progress indicator: the exact treatment depends on context. Without a loading state, users click twice. With a bad loading state, users abandon the page because they do not know if anything is happening.

**Error.** Something went wrong. The control is reporting a failure. In form contexts this might be the field highlighting in red with an inline message. In a button context it might mean reverting to the default state while a toast or inline error appears nearby. The error state is distinct from disabled — the operation was attempted and it did not succeed, and the user needs to understand that, understand why, and understand what they can do next.

**Selected.** The control is in a chosen state. This applies to options, chips, tabs, navigation items, checkboxes, radio buttons — anything where the interaction means "I have chosen this." Selected must be visually distinguishable from both hover and default, and ideally distinguishable from focus as well. Conflating hover and selected is a very common mistake that makes users unsure whether their choice was registered.

That is eight states for a basic interactive control. Most design tools have components that represent three of them.

### The canonical states for a container or data view

Controls are not the only things that have states. Any surface that displays content — a list, a table, a card grid, a search results area, a feed — is itself a state machine. The states here are different:

**Loading.** The data has been requested but has not arrived yet. This is where skeleton screens and spinners live. The container knows it will have content soon; it just does not have it yet. The loading state for a container is often the most neglected — many applications show a white void or a raw spinner with no indication of what is being loaded or how long it will take.

**Empty.** The data has loaded successfully and there is none of it. This is the state that distinguishes a first-time user from a returning user with no activity, an inbox with no messages, a playlist with no songs, a search with no results. The empty state is an enormous opportunity to guide the user — "You haven't added anything yet. Here's how to start" — and most interfaces treat it as an error to be hidden or ignored, resulting in a blank expanse that feels like a bug.

**Populated.** The normal operating state. Data is present and displayed. This is the happy path that most interfaces are designed entirely around, which is exactly why the other states feel like afterthoughts.

**Error.** The request failed. The data cannot be displayed. Not because there is no data, but because something broke in the attempt to retrieve it. This requires a different treatment from empty: the user needs to know that a failure occurred, not just that there is nothing here.

**Partial / Paginating.** The container has some data and more is available or being loaded. Infinite scroll interfaces live in this state as the user scrolls toward the bottom. Paginated interfaces surface this through pagination controls. The partial state requires careful handling: if new content loads while the user is reading, jumping them around in the list is a jarring experience. The container's behavior in this state — does it append silently? Does it notify and ask to refresh? Does it lock scroll position? — is a design decision, not a default.

### Why "buggy-feeling" UIs are almost always missing states

Let us walk through three concrete scenarios where a missing state produces a feeling of brokenness.

**The disabled button that looks enabled.** A checkout form requires an email address and a shipping address before the user can proceed. The developer disables the "Continue" button until both are filled. But the disabled state was never designed — the button looks exactly the same as the enabled button. Users click it. Nothing happens. They click it again. They check whether the form submitted without feedback. They refresh and start over. The "bug" is not in the logic; the logic is working perfectly. The bug is in the missing visual distinction between enabled and disabled states.

**No empty state.** A task management app launches with a beautiful populated view that the design team spent weeks on. A new user signs up and is dropped into an empty list. The app renders the container header, the add button — and then nothing. No illustration, no copy, no call to action. The new user wonders if the app loaded correctly. They try refreshing. They check whether they are logged in. They leave. The missing empty state turns a normal, expected condition into a confusion that reads as a failure.

**No submitting / loading state.** A user fills out a contact form and clicks "Send Message." The button does not change. The form does not change. The network request takes two seconds. The user, seeing nothing happen, clicks "Send Message" again. Now two requests are in flight. The server processes both. The recipient gets two identical messages. When the response eventually comes back as a success, the button is already in an undefined state because it was clicked twice. Duplicate submissions, confused recipients, and a user who still is not sure the form worked. All of this from one missing state.

### The unglamorous critical four

There is a tendency in design to spend time on the states that make the interface look polished — the hover animations, the pressed micro-feedback — and to treat the edge states as low priority. This is exactly backwards. The states that matter most to the user experience are the ones the user hits when things are hard or wrong.

**Disabled** is hit when the system is preventing the user from doing something. If the why is invisible, the user is left to guess. Guessing is frustrating. The disabled state is the system's opportunity to communicate a constraint clearly and, ideally, to tell the user what they need to do to remove it.

**Loading** is hit every time the system is doing something that takes time. In a networked application, this is constantly. The loading state is the promise: "I heard you, I am working, something will happen." Without it, every moment of latency is experienced as a potential failure.

**Empty** is hit when the user has no data — either because they are new or because they have cleared everything out. This is often the first experience a new user has, and the quality of the empty state determines whether they understand the product's value proposition or feel confused and leave.

**Error** is hit when something the user needed to succeed did not. This is the highest-stakes state in the system. The user is frustrated, possibly anxious, definitely in need of help. A good error state tells them exactly what happened (without technical jargon), whether their data was preserved, and what they can do next. A bad error state blames them, loses their input, and leaves them with a red box and no path forward.

### Transitions between states: where trust is won or lost

States are the vocabulary; transitions are the grammar. How a component moves from one state to another communicates as much as the states themselves.

Some transitions should be instantaneous. When you press a button, the pressed state should appear at the speed of your click — any delay and it feels like lag. When you hover off an element, the hover state should dissolve quickly. These are direct-manipulation moments where latency between input and visual response destroys the physical metaphor.

Other transitions should be earned. A loading state transitioning to a success state should feel like a delivery — something was accomplished. A brief moment of emphasis (a checkmark appearing, a color shift to green, a subtle pulse) marks the arrival. Instant-snapping from "loading" to "done" without any acknowledgment skips the moment of confirmation that the user needed.

The transition does not have to be elaborate. It does not have to involve animation at all, at the beginner stage. The transition just has to exist, be perceptible, and be matched to the weight of the moment. We will get much deeper into how to tune transitions with timing and easing in Rung 5. For now, the rule is simpler: every state change is a communication, and you are the one responsible for deciding what it communicates.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Hover: cursor enters
    Hover --> Idle: cursor leaves
    Idle --> Focus: tab lands on button
    Focus --> Idle: tab away
    Idle --> Pressed: mouse-down / touch-start
    Pressed --> Loading: mouse-up on enabled button
    Loading --> Error: server returns error
    Loading --> Success: server returns success
    Error --> Idle: user edits field / retries
    Success --> Idle: auto-revert after 1.5s
    Idle --> Disabled: required fields empty
    Disabled --> Idle: all required fields valid
```
*The primary submit button's full transition graph — the table lists each state, this shows how they actually connect.*

---

## The workflow (copy this)

Use this sequence any time you are about to design or build a new component.

**Step 1: Name the component and its purpose.** Before listing any states, be clear about what the component does in one sentence. "A primary action button that submits a form." "A list of recent documents." Clarity here prevents scope creep in the state inventory.

**Step 2: Choose the component category.** Is this a control (a button, input, toggle, checkbox) or a container (a list, table, feed, card grid)? Controls and containers have different canonical state sets. Use the appropriate list as your starting template.

**Step 3: List every state.** Write down every state from the canonical list. Do not pre-filter. Even if you think a state does not apply, write it down and then make an explicit decision to exclude it. Exclusions you can see are recoverable. Exclusions you never considered are gaps.

**Step 4: For each state, answer three questions.** What does it look like? (What is visually different from the default?) What triggers the move into this state? What triggers the move out of this state and to where? These three answers are the complete specification of that state.

**Step 5: Check the unglamorous four.** Explicitly audit: disabled, loading, empty, error. If any of these is described as "same as default" or is left blank, stop and design it before continuing.

**Step 6: Check for collapsed states.** Look for hover-vs-focus conflation, selected-vs-hover conflation, disabled-vs-loading conflation. Each of these pairs communicates something different and should look different.

**Step 7: Draw or spec each state.** Only now do you open your design tool. Create a frame or component variant for each state. Label them. If your tool supports component states or variants, use that feature — it forces you to maintain the inventory as the design evolves.

**Step 8: Hand off with the inventory, not just the design.** The state inventory table is a deliverable. Engineers should not have to infer states from looking at a static mockup. The table tells them: here are all the states, here is what they look like, here is what triggers each one.

---

## Produce the artifact

Copy this template and fill it in for any control and container you are designing. The example below shows a completed version for a primary form submit button and a list of search results.

```
# State Inventory — [Component Name]
# Version: [date]
# Designer: [name]

---

## Control: Primary Submit Button

| State      | Visual distinction from default                        | Trigger IN                                      | Trigger OUT                          |
|------------|--------------------------------------------------------|-------------------------------------------------|--------------------------------------|
| Default    | Blue background, white label "Submit", pointer cursor  | Page load / form reset                          | Any other state trigger              |
| Hover      | Slightly darker blue background, subtle shadow lift    | Cursor enters bounding box                      | Cursor leaves bounding box           |
| Focus      | Default appearance + high-contrast outline (2px)       | Tab key lands on button / click without drag    | Tab away / click elsewhere           |
| Pressed    | Inset shadow, scale 0.97, darker blue                  | Mouse-down / touch-start                        | Mouse-up / touch-end                 |
| Disabled   | 40% opacity, not-allowed cursor, label "Submit"        | Required form fields are empty or invalid       | All required fields are valid        |
| Loading    | Spinner replaces label, non-interactive, width locked  | User submits form (mouse-up on enabled button)  | Server responds (success or error)   |
| Error      | Reverts to Default; inline error message appears below | Server returns error response                   | User edits field / retries           |
| Success    | Checkmark + "Sent!" label, green tint, 1.5 s duration  | Server returns success response                 | Auto-reverts to Default after 1.5 s  |

Notes:
- Disabled state should include a tooltip or nearby helper text explaining what is required.
- Loading state must lock button width to prevent layout shift when label changes.
- Error state preserves all form field values — never clear on error.

---

## Container: Search Results List

| State      | Visual distinction                                          | Trigger IN                                   | Trigger OUT                           |
|------------|-------------------------------------------------------------|----------------------------------------------|---------------------------------------|
| Loading    | Skeleton rows (3 placeholder bars), no interactivity        | Search query submitted                       | Response received (any result)        |
| Empty      | Illustration + "No results for '[query]'" + search tips     | Server returns 0 results                     | User modifies query / clears search   |
| Populated  | List of result rows, each with title + snippet + link       | Server returns ≥1 results                    | User clears search / new query fires  |
| Error      | Error icon + "Search failed. Try again." + retry button     | Network error or server 5xx                  | User retries / navigates away         |
| Partial    | Populated rows + "Loading more…" skeleton at bottom         | User scrolls within 200 px of list bottom    | All pages loaded / error              |

Notes:
- Empty state copy should reflect the actual query ("No results for 'interaction design'"), not a generic message.
- Partial/loading-more should not reflow existing results — append only.
- Error state must offer a retry action, not just inform.
```

---

## Pitfalls

**Pitfall 1: Designing only the happy path.**
The tell: your state inventory has exactly three entries — Default, Hover, and Populated. Every other cell says "TBD" or is missing entirely.
Fix: Treat the unhappy states as primary deliverables, not polish. The empty state, the error state, and the loading state are the states your users will hit when they most need the interface to help them. Schedule them in your design sprint alongside the default state, not after it.

**Pitfall 2: A disabled state with no explanation of why.**
The tell: users click the button and nothing happens, so they try clicking it harder, or changing something at random, or refreshing the page.
Fix: Every disabled control should communicate the condition that is blocking it. This can be a tooltip on hover, helper text below the field, or a nearby status message. "Submit (fill in all required fields first)" is infinitely better than a greyed button with no explanation. If you can, progressively disclose what is missing as the user fills in the form.

**Pitfall 3: A loading state that loses the user's context.**
The tell: the button label changes to a generic spinner, the page jumps, or — worst — the form fields are cleared while the request is in flight.
Fix: During loading, lock the layout. Do not let the button resize. Do not clear form values. If the request will take long enough that the user might scroll away, consider a background (non-blocking) feedback pattern rather than locking the whole control. The user's input is their work. Lose it and you have broken their trust, not just their flow.

**Pitfall 4: An error state that blames the user.**
The tell: "Invalid input." "Something went wrong." "Error 500." Messages that describe the failure from the system's perspective rather than the user's.
Fix: Error state copy should answer three questions: what happened, whether the user's data is safe, and what they can do next. "We couldn't send your message — our server had a problem. Your message is saved. Try again or come back in a few minutes." This is longer than "Error," but it is not blame and it is not a dead end.

**Pitfall 5: Hover and selected look the same.**
The tell: the user clicks a tab to select it, then wonders why it does not look selected because the hover style is identical to the selected style and they are still hovering.
Fix: Hover is transient — it communicates "I could act here." Selected is persistent — it communicates "I have acted here; this is my current choice." They should be visually distinct: different weights, different fills, different underlines, different icons. The convention is that selected tends to be more emphatic than hover.

**Pitfall 6: Forgetting focus as a state distinct from hover.**
The tell: the focus ring is removed ("it looks ugly") and keyboard-only users have no idea where they are on the page.
Fix: Focus is a mandatory, accessibility-critical state. It is not optional. The visual treatment does not have to be the browser's default blue ring — you can design a custom one that fits your product's visual language — but it must be visible, it must have sufficient contrast against its background, and it must appear whenever the element has keyboard focus regardless of whether the cursor is hovering. Removing it entirely is not a design choice; it is an accessibility failure.

---

## Terms used

- **State machine (UI):** A model for a component's behavior in which the component exists in exactly one state at a time and responds to events by transitioning to another state. UI components are informal state machines even when not coded as formal ones.

- **Default state:** The appearance and behavior of a control at rest, before the current user interaction. All other states are understood relative to this baseline.

- **Hover state:** The visual treatment applied when a pointing device is positioned over an element but no click or press has occurred. Does not apply to touch-only devices.

- **Focus state:** The visual treatment applied when an element has keyboard focus — it will receive keyboard events. Must be visually distinct from hover and from the default state. Critical for keyboard and assistive technology users.

- **Pressed (active) state:** The visual treatment during the moment of a click or tap — mouse button held down or finger on screen. Communicates physical depression and provides tactile feedback even in a flat interface.

- **Disabled state:** The condition in which a control is visible but non-interactive. Conventionally indicated by reduced opacity and a non-pointer cursor. Should communicate why the control is unavailable.

- **Loading state:** The condition in which a control or container is waiting for an asynchronous operation to complete. Must provide visible progress feedback and should prevent duplicate actions.

- **Error state:** The condition indicating that an operation failed or that input is invalid. Must communicate what went wrong, whether data was preserved, and what the user can do next.

- **Empty state:** The condition of a container that has loaded successfully but contains no data. Distinct from the loading and error states. An opportunity to guide the user rather than display a void.

- **Success state:** A transient state confirming that an operation completed successfully. Often auto-reverts to the default state after a short duration.

- **Selected state:** The persistent state of a control that has been chosen by the user — a tab, an option, a checkbox. Distinct from hover (transient) and must be visually distinguishable from it.

- **Happy path:** The user journey that proceeds without errors, empty states, or unexpected conditions. Most interfaces are designed around the happy path, which is why the other states are often missing.

- **Transition (state):** The moment and mechanism by which a component moves from one state to another. Transitions communicate that something changed and determine whether the change is perceptible, understandable, and trustworthy.

- **Feedback:** A perceptible signal that the interface provides in response to a user action or a system event. State changes are the primary delivery mechanism for feedback in interactive UI.

- **Skeleton screen:** A loading-state treatment in which the approximate shape of the content to come is displayed as neutral placeholder shapes. Perceived as faster than a spinner because it sets layout expectations before content arrives.

- **Toast:** A brief, non-blocking notification that appears at the edge of the screen to confirm an action or report a low-priority error. Used when the success or failure of an operation should not block the user's current context.

- **Affordance:** What an element is capable of doing — its actual interactive capability. A button has the affordance of being clickable. Explored further in Rung 3.

- **Signifier:** The visible cue that communicates what an element can do. The blue color and rectangular shape of a button are signifiers of its clickability. Explored further in Rung 3.

- **Microinteraction:** A small, contained interactive moment in an interface — clicking a button, toggling a switch, submitting a form — that has its own trigger, rules, feedback, and completion. States are the building blocks from which microinteractions are designed. Explored further in Rung 4.

---

## Going deeper

**Read:**
Understanding the distinction between states as a vocabulary and affordances/signifiers as advertising is the bridge to Rung 3. States tell the user what is currently happening; affordances and signifiers tell them what they can do. Both are necessary, and they can undermine each other if misaligned. A button can have perfectly designed hover, focus, and pressed states — but if nothing about it visually signals that it is a button before the user interacts with it, none of those states matter because the user will not click. Rung 3 builds the outward-facing half of this picture.

**Practice:**
Pick any interface you use regularly — a form, a dashboard, an app. Spend fifteen minutes auditing one control and one container using the state inventory template from this lesson. Write down every state you can find in the live product. Then list every state from the canonical set that is absent. What happens when you reach one of the absent states by force — what does the interface actually show? Are there gaps that read as bugs? Are there states that were designed but not visually distinguished? The audit alone, done rigorously, will change how you see every interface you encounter from this point forward.

**Bridge to Rung 3:**
You can now enumerate the states a component moves through across its lifetime. Rung 3 asks the prior question: how does the user know that the component is something they can interact with in the first place? That question is about affordances — the real capability of the element — and signifiers — the visible evidence that advertises that capability. When affordances and signifiers are misaligned, you get false affordances (things that look interactive but are not) and hidden affordances (things that are interactive but do not look it). These problems exist entirely in the default state — the one you draw first. Getting the default state right, so that it honestly advertises what the component can do, is where Rung 3 begins.
