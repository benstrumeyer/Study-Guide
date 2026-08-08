# Wireframe, Choose Fidelity, and Evaluate Against Usability Heuristics

> **The sunk-cost trap**: Every hour you spend polishing pixels on an unvalidated flow is an hour you'll have to write off when testing proves the flow was wrong.

**Tier:** Advanced  ·  **Lesson handle:** For one interface: a fidelity-decision note justified by the current open question, plus a heuristic evaluation against Nielsen's ten listing each concrete violation with a severity rating and a flag marking which findings still need confirmation by real-user testing.

---

## Intuition

Picture a team of five people who spent three weeks getting a checkout flow exactly right. The micro-interactions were buttery. The typography was dialed in. The loading states had been debated and re-debated until they were perfect. Every screen had been through four rounds of design review. The Figma file was, by any honest measure, beautiful.

Then they put five users in front of it.

The users didn't see the typography. They didn't notice the micro-interactions. What they did — every single one of them — was stall on the second screen, confused about whether they were buying one item or subscribing to a recurring delivery. The mental model the flow assumed ("users understand the difference between one-time and subscription at the point of purchase") turned out to be wrong. The flow itself was wrong. And the team, having sunk three weeks into polishing it, could not bring themselves to throw it away. So they patched it. They added a tooltip here, a disclaimer there. The fix was cosmetic. The underlying confusion persisted. The conversion numbers showed it.

That story is not unusual. It is, in fact, the default outcome when teams skip the discipline this lesson is about.

Here is the discipline in a sentence: **fidelity is a dial set by the question you are trying to answer, not a knob you crank to maximum because high fidelity feels professional.**

Think of it like building a physical prototype. If you're testing whether a door handle is positioned at the right height, you don't manufacture the entire door out of solid mahogany first. You tape a cardboard cylinder to a foam-core board at roughly the right height and ask people to reach for it. The cardboard communicates everything you need to know. The mahogany would cost ten times as much to build and would make it far harder to say "we were wrong, let's move it six inches lower" — because now you've got a mahogany door.

Low-fidelity wireframes are cardboard. They are deliberately crude. The crudeness is not a failure of craft — it is a feature. When reviewers look at a sketch of boxes and labels, they critique the thinking. When they look at a polished mockup, they critique the fonts.

Heuristic evaluation is the companion discipline. Before you spend real users' time on a test, you do a fast expert walk against a set of established usability principles — Nielsen's ten — and you catch the obvious problems yourself. Not because expert review replaces user testing (it does not, and we will be very clear about why), but because it clears the weeds so that user testing can find the trees.

Together, these two skills form a tight pre-validation screen: pick the right artifact for the question, build minimally, then walk the heuristics before burning anyone's time on a live test.

---

## What's actually happening

### The fidelity spectrum

Fidelity is how closely an artifact resembles the final product. It lives on a continuous spectrum, but it helps to name three rough zones.

**Napkin sketch / paper prototype.** Drawn by hand, often literally on paper. Individual screens or flows are sketched in minutes. Interactions are pantomimed — a facilitator flips pages or moves paper cutouts as the user "taps" things. This is the fastest artifact to produce and the fastest to kill. It answers questions about gross structure: Is this the right number of steps? Does this navigation model make sense? Do users understand what this screen is for?

**Digital low-fi wireframe.** Boxes, labels, placeholder text ("Lorem ipsum" or just "Product Name"), arrows. Drawn in a tool but with no real visual design applied — gray boxes, no color, system fonts. Takes hours, not days. Still disposable. Answers the same structural and flow questions as a napkin sketch, but can be shared asynchronously, clicked through in a prototype tool, and revised without reprinting anything. This is the workhorse of early-stage design.

**High-fi mockup / interactive prototype.** Real layout. Real type. Real color. Real imagery. May be wired up in a tool so that it behaves like the real product. Takes days to weeks. Expensive to change. Use this when the question on the table is genuinely visual — "does this density feel overwhelming?", "does this color treatment read as an error state or a success state?", "does the hierarchy guide the eye correctly?" — or when you need a realistic stimulus for a test that requires visual fidelity to produce meaningful results (a comparison test on brand perception, for instance, or a test of a data visualization where the real data matters).

The cardinal sin is building high-fi artifacts to answer structural questions. "Does this three-step flow work, or should we collapse it to two?" is a structural question. A gray-box wireframe can answer it. A polished Figma prototype can also answer it, but at ten times the cost and with the added hazard that you'll be reluctant to throw it away when the answer is "collapse it."

### Naming the open question before picking fidelity

The mechanism is simple: before you touch a design tool, write down — literally write it down — the open question you are trying to answer. Then pick the minimum fidelity that can answer it.

| Open question | Right fidelity |
|---|---|
| Is the navigation model understandable? | Paper sketch or low-fi wireframe |
| Do users understand the purpose of each screen? | Low-fi wireframe |
| Is this flow the right number of steps? | Low-fi wireframe |
| Does this visual hierarchy guide attention correctly? | High-fi mockup |
| Does this data visualization communicate the trend? | High-fi mockup with real or realistic data |
| Does this onboarding flow feel trustworthy? | High-fi mockup or interactive prototype |
| Does this error state communicate what went wrong? | High-fi mockup (error states are visual by nature) |

Notice the pattern: structural and flow questions go low-fi. Visual, perceptual, and emotional questions go high-fi. Most questions in the early stages of a feature are structural.

### Why low-fi works as a test stimulus

There is an empirical reason to start low-fi that goes beyond just cost. When users look at a polished interface, they respond to it the way they respond to a polished product — with social deference. They assume it was made by professionals who know what they are doing, and they are reluctant to say "this is confusing" because it feels like a criticism of someone's competence. When they look at a rough sketch, the message is "this is a draft, your opinion is the point." They are more willing to tell you it is wrong.

This is not universal — some users are deferential regardless of fidelity — but it is consistent enough to be a real effect. Low-fi prototypes produce more candid feedback in testing.

### Heuristic evaluation: expert review before user testing

A heuristic evaluation is a structured walk through an interface conducted by one or more evaluators against a set of established usability principles. The evaluators are not representative users — they are people with UX expertise (or, in the context of this lesson, engineers who have internalized these principles). The goal is to surface obvious violations before spending user time on a test.

The most widely used set of principles is Nielsen's ten heuristics, developed by Jakob Nielsen. They are principle-level, not prescriptive rules, which means they require judgment to apply. Here they are, each explained concretely.

#### 1. Visibility of system status

The system should always keep users informed about what is going on, through appropriate feedback within reasonable time.

In practice: Does the interface tell the user what state it is in? When a user submits a form, do they see a loading indicator, a success message, or an error — or does the page just sit there? When a file is being uploaded, does the user know it is happening? When a background process is running, is there any signal at all?

The failure mode is silence. A silent interface after an action is terrifying. The user does not know whether their tap registered, whether the system is working, or whether something went wrong.

#### 2. Match between system and real world

The system should speak the users' language, using words, phrases, and concepts familiar to the user, rather than system-oriented terms. Follow real-world conventions.

In practice: Is the terminology in the interface drawn from the users' vocabulary or the engineering team's vocabulary? Does the icon chosen for an action make sense in the real world? Does the metaphor the interface is using (a "folder" for a collection, a "trash can" for deletion) match what users already know?

The failure mode is jargon. "Cache invalidation" on a button label is not helpful to a non-technical user. "Clear saved data" is.

#### 3. User control and freedom

Users often choose system functions by mistake and will need a clearly marked "emergency exit" to leave the unwanted state without having to go through an extended dialogue.

In practice: Can the user undo the last action? Can they get back to where they were? Can they cancel a multi-step process mid-way without mysterious consequences? Is the path out of any state clearly marked?

The failure mode is the roach motel: easy to get into, hard to get out of. Multi-step wizards with no "back" button. Deletion dialogs with no "undo". Subscriptions that can only be cancelled by phone.

#### 4. Consistency and standards

Users should not have to wonder whether different words, situations, or actions mean the same thing. Follow platform conventions.

In practice: Does "Save" mean the same thing everywhere in the product? Is the primary action always the blue button? Does the interface follow the conventions of the platform it lives on (iOS gestures, Android navigation patterns, web link underlines)? Are similar things labeled the same way across screens?

The failure mode is local invention. When a product invents its own conventions — a custom navigation pattern that exists nowhere else, a custom icon vocabulary with no labels — it forces users to learn a new language just for this product.

#### 5. Error prevention

Even better than good error messages is a careful design which prevents a problem from occurring in the first place.

In practice: Does the interface make it hard to make a mistake? Does a form validate inline before submission? Does a destructive action require confirmation? Does the date picker prevent the user from selecting a date in the past for a future booking? Are defaults set to the safest or most common option?

The failure mode is blame. Showing an error message after the user has already done the wrong thing is worse than making the wrong thing hard to do.

#### 6. Recognition rather than recall

Minimize the user's memory load. Make objects, actions, and options visible. The user should not have to remember information from one part of the dialogue to another.

In practice: Does the interface surface the information the user needs at the moment they need it? Or does it require the user to remember something from a previous screen? Are options visible rather than hidden in menus the user has to remember exist? Is the current state of the system apparent without the user having to recall what they did to get there?

The failure mode is requiring context the interface didn't provide. A classic example: a multi-step form that shows a summary on the last step — but nowhere in the summary does it show what the user picked in step two, and the user has to click back to check.

#### 7. Flexibility and efficiency of use

Accelerators — unseen by the novice user — may speed up the interaction for the expert user. Allow users to tailor frequent actions.

In practice: Are there shortcuts for power users that don't get in the way of novices? Can users save frequently used settings? Can they skip steps they've already completed? Is the interface equally usable for someone doing the task for the first time and for someone doing it for the fiftieth time?

The failure mode is designing only for first-time users. The onboarding flow that is required every time you open the app. The tooltip that can't be dismissed. The confirmation dialog on an action the power user performs fifty times a day.

#### 8. Aesthetic and minimalist design

Dialogues should not contain irrelevant or rarely needed information. Every extra unit of information in a dialogue competes with the relevant units of information and diminishes their relative visibility.

In practice: Is every element on the screen earning its space? Are there labels for things that are already obvious? Are there warnings the user will never act on? Is there secondary information crowding out primary information?

The failure mode — and this is the important nuance — is not "make it sparse." It is "make it contain only what the user needs at this moment." Minimalist design is not sparse design. A sparse design that omits information the user needs is just as much a failure as a cluttered design that buries it.

#### 9. Help users recognize, diagnose, and recover from errors

Error messages should be expressed in plain language (no codes), precisely indicate the problem, and constructively suggest a solution.

In practice: When something goes wrong, does the error message say what went wrong, in plain language, and tell the user what to do next? "Error 422" is not an error message. "We couldn't save your changes because the title is required — add a title and try again" is.

The failure mode is technical errors surfaced verbatim. Stack traces, HTTP status codes, and database error messages are not for users.

#### 10. Help and documentation

Even though it is better if the system can be used without documentation, it may be necessary to provide help. Any such help should be easy to search, focused on the user's task, list concrete steps to be carried out, and not be too large.

In practice: Is there help available, and is it findable? Is it written in task-oriented language ("how do I do X") rather than feature-oriented language ("about feature Y")? Is it concise?

The failure mode is documentation as a substitute for design. Help docs that exist because the interface is too confusing are a symptom of an interface problem, not a solution to it.

### Severity ratings

Every violation found in a heuristic evaluation gets a severity rating. The standard scale runs from 0 to 4:

- **0 — Not a usability problem.** Noted but no fix required.
- **1 — Cosmetic.** Only fix if extra time is available. Does not affect task completion.
- **2 — Minor.** Low priority fix. User is slowed but can complete the task.
- **3 — Major.** High priority fix. User has significant difficulty; some users will fail.
- **4 — Catastrophic.** Fix before release. Users cannot complete the task or will be severely harmed by the error.

Severity is a function of two factors: frequency (how often will this come up?) and impact (when it does come up, how bad is it?). A rarely triggered bug that causes data loss is still severity 4. A confusing label on a rarely visited settings screen might be severity 1.

```json
{
  "heuristic": "User control and freedom",
  "screen": "Step 3 of 4 checkout wizard",
  "violation": "No back button; users cannot return to step 2",
  "severity": 4,
  "needsUserTest": false
}
```
*One row of a heuristic evaluation, shaped as a record a tracker could actually store.*

### The critical caveat: heuristic review is not user testing

Here is the thing experts get wrong about heuristic evaluation more than anything else: they treat a clean heuristic review as a pass.

It is not a pass. It is a screen.

Heuristic evaluation finds the problems that are obvious to an expert walking through the interface with a checklist. It does not find problems that are invisible to experts but obvious to real users. It does not find mental model mismatches — the case where the interface is internally consistent but built on a wrong assumption about what users know or want. It does not find the cases where users interpret an affordance differently than the designer intended. It does not reveal the emotional response of a real person trying to accomplish a real goal under real conditions.

Experts and novices fail differently. An expert evaluator will not fail to find a button because they have years of experience scanning interfaces. A real user might not see the same button at all. The expert will catch the error message that uses jargon. They will not catch that users don't understand the conceptual model the error message assumes they have.

Use heuristic evaluation to clear the weeds — the obvious violations, the broken affordances, the missing feedback, the jargon — so that when you put real users in front of the interface, the test can surface the subtle structural and mental-model problems instead of spending all its time on the obvious ones you could have caught yourself.

---

## The workflow (copy this)

This is the sequence for any new interface or significant redesign. Run it before involving real users in testing.

**Step 1: Name the open question.**
Write it down. One sentence. "Does this flow make the distinction between one-time and subscription purchase clear?" or "Does the dashboard hierarchy guide the user to the right next action?" If you can't name the open question, you're not ready to build an artifact yet. Go back and clarify what decision you're trying to make.

**Step 2: Pick fidelity.**
Apply the rule: structural and flow questions get low-fi wireframes. Visual hierarchy, density, and perception questions get high-fi mockups. Write down the fidelity you chose and why. This is not bureaucratic — it is the thing that keeps you from defaulting to high-fi out of habit.

**Step 3: Build minimally.**
Build exactly enough artifact to answer the open question. If the question is about the flow through three screens, build those three screens. Do not build the other twelve screens you'll eventually need. Do not add visual polish. Do not bikeshed labels. Build the skeleton of the idea and stop.

**Step 4: Walk each of Nielsen's ten heuristics against the artifact.**
Go screen by screen. For each heuristic, ask: is there a violation here? Note every violation you find. Don't fix them yet — finish the walk first.

**Step 5: Rate severity.**
For each violation: 0, 1, 2, 3, or 4. Be honest. A label that uses engineering terminology when users would use a different term is probably a 2 or 3, not a 0.

**Step 6: Triage.**
Anything severity 3 or 4: fix before testing. Anything severity 2: fix if you can do it quickly. Anything severity 1: log it for later. Anything severity 0: discard.

**Step 7: Flag what heuristic review cannot answer.**
Look at your findings. Which ones are about whether the interface violates a principle? Those are the heuristic findings. Which ones are about whether the interface is built on a correct assumption about user behavior or mental model? Those need real-user testing. Flag them explicitly.

**Step 8: Decide whether the artifact is ready for user testing.**
After fixes, is there still a structural hypothesis that needs validation? Schedule a usability test. Do not skip this step just because the heuristic review came back clean.

---

## Produce the artifact

The deliverable is two parts: a fidelity-decision note and a heuristic evaluation table. They can live in a single document or a Notion/Confluence page.

```
## Fidelity Decision

**Interface:** [name of the feature or screen(s)]
**Date:** [date]

**Open question:**
[One sentence. What specific question are we trying to answer with this artifact?]

**Fidelity chosen:** [Low-fi wireframe / High-fi mockup / Interactive prototype]

**Justification:**
[Two to three sentences. Why is this the minimum fidelity that can answer the open question?
What would be lost by going lower? What unnecessary cost would be incurred by going higher?]

**Artifact location:** [Link to wireframe / Figma file / sketch photos]

---

## Heuristic Evaluation

**Evaluator(s):** [Names]
**Date:** [Date]
**Artifact reviewed:** [Link]

| # | Heuristic | Screen / location | Violation description | Severity (0–4) | Needs user testing? |
|---|---|---|---|---|---|
| 1 | Visibility of system status | [e.g., "Form submission"] | [e.g., "No loading indicator after submit — user cannot tell if action registered"] | 3 | No — fix directly |
| 2 | Match between system and real world | [e.g., "Subscription toggle"] | [e.g., "'Recurring cadence' label uses internal terminology; users likely say 'delivery frequency'"] | 2 | No — fix directly |
| 3 | User control and freedom | [e.g., "Step 3 of 4 wizard"] | [e.g., "No back button. Users cannot return to step 2 without starting over."] | 4 | No — fix directly |
| 4 | Error prevention | [e.g., "Destructive delete action"] | [e.g., "Deleting a project has no confirmation dialog; single tap destroys data"] | 4 | No — fix directly |
| 5 | Recognition rather than recall | [e.g., "Checkout summary"] | [e.g., "Summary page does not show which subscription tier was chosen in step 1"] | 2 | No — fix directly |
| 6 | [Heuristic name] | [Screen] | [Violation or 'No violation found'] | [0–4 or N/A] | [Yes/No] |
| ... | | | | | |

**Findings that need user testing to validate:**
- [Finding #X]: [Describe the assumption or mental model question that only a real user can answer]
- [Finding #Y]: [Same]

**Recommended next step:**
[Fix severity 3–4 violations. Then: run a [moderated / unmoderated] usability test to validate [specific structural hypothesis].]
```

Fill every row. If you walk a heuristic and find no violation, write "No violation found" with severity 0. An empty row looks like you skipped it. Show your work.

---

## Pitfalls

**Pitfall 1: Defaulting to high fidelity because it feels more professional.**
The tell: you open Figma and start applying your design system before you've written down the open question. You justify it by saying "we'll need the high-fi version eventually anyway."
Fix: Write the open question first, every time, before opening any design tool. If the question is structural, the answer is a low-fi wireframe, and "we'll need it eventually" is not a reason to build it now. Building high-fi now is borrowing against future willingness to change.

**Pitfall 2: Polishing before the flow is validated.**
The tell: team feedback sessions spend more time on color, font choice, and icon style than on whether the flow is correct. Designers feel pressure to show "finished" work.
Fix: Separate reviews explicitly. "This is a flow review — we are not discussing visual design today" is a legitimate meeting structure. Low-fi wireframes enforce this separation physically, because there is no visual design to comment on.

**Pitfall 3: Treating a heuristic pass as a substitute for user testing.**
The tell: after a clean heuristic review, the team decides "we've validated this" and moves to implementation without a user test.
Fix: A heuristic evaluation answers "does this interface violate established usability principles?" User testing answers "does this interface work for real users with real goals?" These are different questions. A clean heuristic review means you can test something that won't fail for obvious reasons. It does not mean the thing works. Always identify the structural hypothesis that needs a real-user test.

**Pitfall 4: Vague violation descriptions with no severity.**
The tell: the heuristic evaluation table has entries like "navigation could be clearer" or "error messages might be confusing" with no specific location and no severity rating.
Fix: Every violation must name the specific screen or location, describe the specific problem a specific user would encounter, and carry a severity rating justified by frequency and impact. "The error message on the payment screen uses the term 'gateway timeout' — users will not know what this means or what to do — severity 3" is a finding. "Error messages are confusing" is not.

**Pitfall 5: Ignoring platform conventions under the banner of originality.**
The tell: "we want our product to feel different" is used to justify navigation patterns, gestures, or interactions that violate the conventions of the platform the product runs on.
Fix: Platform conventions are free learning that users bring to your product. Every deviation from convention is a learning cost you impose on the user with no benefit except novelty. Heuristic 4 (consistency and standards) exists for this reason. Violate conventions deliberately, with a clear rationale, and only when the benefit to users is concrete — not because your product wants to feel unique.

**Pitfall 6: Confusing "minimalist" with "sparse and confusing."**
The tell: a design review removes information on the grounds that it is "cluttered," and the result is an interface where users can no longer tell what to do next.
Fix: Heuristic 8 says to remove information that competes with the relevant information — not to remove information that is relevant. The test is: does removing this element help the user focus on what matters, or does it leave them without something they need? If the latter, keep it. Minimalism is about signal-to-noise ratio, not absolute minimization.

---

## Terms used

- **Wireframe**: A low-fidelity representation of an interface showing structure, layout, and flow using boxes, labels, and arrows, with no visual styling applied. The purpose is to answer structural questions cheaply.

- **Mockup**: A high-fidelity static representation of an interface showing real visual design — layout, typography, color, imagery — without necessarily being interactive. Used when visual hierarchy or perception is the question being answered.

- **Prototype**: An artifact that simulates interaction — the user can click, tap, or navigate through it as if it were the real product. Can be low-fi (paper prototype with a human flipping pages) or high-fi (an interactive Figma file). Fidelity and interactivity are separate dimensions.

- **Fidelity (low and high)**: How closely an artifact resembles the final product, across dimensions of visual polish, content realism, and interaction completeness. Low fidelity is fast, cheap, and easy to change. High fidelity is slow, expensive, and costly to change. The right fidelity is the minimum that can answer the open question.

- **Heuristic evaluation**: A structured usability inspection method in which evaluators assess an interface against a set of established usability principles (heuristics) to identify violations. An expert review method, not a substitute for testing with real users.

- **Nielsen's ten heuristics**: A set of ten broad principles for interaction design, developed by Jakob Nielsen, widely used as the basis for heuristic evaluations. They are: visibility of system status; match between system and real world; user control and freedom; consistency and standards; error prevention; recognition rather than recall; flexibility and efficiency of use; aesthetic and minimalist design; help users recognize, diagnose, and recover from errors; and help and documentation.

- **Visibility of system status**: The principle that an interface should always communicate its current state to the user through timely, appropriate feedback.

- **Match between system and real world**: The principle that an interface should use language, metaphors, and conventions drawn from the user's world rather than the system's internal logic.

- **User control and freedom**: The principle that users need clearly marked ways to exit unwanted states and undo mistakes, without having to navigate lengthy processes.

- **Consistency and standards**: The principle that similar things should work the same way across an interface and should follow the conventions of the platform.

- **Error prevention**: The principle that well-designed interfaces make errors hard to commit in the first place, rather than relying solely on error messages after the fact.

- **Recognition rather than recall**: The principle that interfaces should surface what users need at the moment they need it, rather than requiring them to remember information from earlier in the interaction.

- **Flexibility and efficiency of use**: The principle that interfaces should serve both novice and expert users, with accelerators available for frequent users that do not impede newcomers.

- **Aesthetic and minimalist design**: The principle that every element in a dialogue should earn its presence — not a principle of visual spareness, but a principle of signal-to-noise ratio.

- **Severity rating**: A score from 0 to 4 assigned to each heuristic violation indicating urgency: 0 is not a problem, 1 is cosmetic, 2 is minor, 3 is major, 4 is catastrophic.

- **Affordance**: A quality of an interface element that communicates how it is meant to be used — a button that looks pressable, a slider that looks draggable. When affordances are absent or misleading, users don't know how to interact.

- **Open question**: The specific, answerable question that an artifact is being built to answer. Naming it before choosing fidelity is the mechanism that prevents over-building.

- **Recognition vs. recall**: The cognitive distinction between recognizing a correct option when it is presented (easier, less error-prone) and retrieving it from memory without a prompt (harder, more error-prone). Good interfaces favor recognition.

- **System status**: The current state of the interface or system — what is happening, what has happened, what the user needs to do next. Communicating system status is one of the most fundamental usability obligations.

---

## Going deeper

**Read:** Jakob Nielsen's original articles on heuristic evaluation and the ten principles are freely available on the Nielsen Norman Group website. The original 1990 paper is worth reading to understand the empirical basis for the heuristics, not just the list itself.

**Practice:** Take any interface you use regularly — a productivity tool, a checkout flow, a mobile app. Walk each of the ten heuristics against it. Write one concrete finding per heuristic, even if the finding is "no violation." Rate severity. This single exercise, done honestly, will recalibrate how you read interfaces for months.

**Practice:** Build the same screen at two fidelities: once as a rough wireframe (gray boxes, placeholder labels, no color) and once as a polished mockup. Show each to a colleague. Notice what feedback you get on each. The difference in the type of feedback — structural vs. cosmetic — is the argument for low-fi prototyping made visceral.

**Bridge to Rung 9:** You now have two cheap tools — fidelity-matched artifacts and heuristic evaluation — for catching problems before they reach users. But heuristic evaluation is still an expert opinion about an interface. It is not the same as evidence. Rung 9 is where you close the loop: you will learn to name the riskiest assumption in your design, identify the cheapest test that could disprove it, run that test, and change the plan before engineering commits a sprint to it. The question at the heart of Rung 9 is not "what is wrong with this interface?" — that is heuristic evaluation's question. The question is "what belief about users are we about to bet a sprint on, and how cheaply can we check if that belief is true?"
