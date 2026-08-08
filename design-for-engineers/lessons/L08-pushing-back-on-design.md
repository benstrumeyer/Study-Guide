# L08 — Knowing When (and How) to Push Back on a Design

> **A spec is a strong proposal, not scripture**: the engineer who flags the gaps and proposes cheaper paths becomes the designer's most trusted collaborator — not a nuisance.

**Tier:** Advanced  ·  **Lesson handle:** A spec-gaps memo for a real mock: every missing state, every expensive low-value decision, and every proposed alternative, each question marked blocking or nice-to-have.

---

## Intuition

Imagine a general contractor receiving blueprints from an architect. The blueprints are careful, professional, and largely correct. But the architect has never framed a wall in January, never watched water pool in a flat-roof detail, never seen what happens to an undermined foundation in clay soil. The blueprints say nothing about what happens if the load-bearing beam turns out to be three inches shorter than spec. The architect wasn't negligent — they were doing architecture, not construction. Certain questions only become visible from the building side of the table.

A contractor with bad instincts does one of two things. The first bad contractor builds the flat roof exactly as drawn, watches water pool on day one, and says "not my problem — I followed the prints." The second bad contractor quietly slopes the roof differently without saying anything, then hands the architect a building that looks subtly wrong and creates a trust problem that poisons every future project. The good contractor calls the architect before pouring, says "the flat roof on section C is going to trap water — do you want a one-degree slope, or would a scupper drain serve the same aesthetic intent at lower cost?" and then documents whatever they agree on so the next inspector isn't confused.

You are the contractor. The designer is the architect. The spec (sometimes called the mock, the handoff, the Figma file) is the blueprint. It represents serious, professional thinking. You should honor it. But you sit on the building side of the table. You see things the designer couldn't see from theirs: the states the mock didn't show, the locales the design didn't account for, the animation that will take three weeks and serves no user need, the component that looks right at 40 characters and explodes at 200.

The two failure modes are symmetric and equally damaging. **Pixel-pushing the bug** means you saw that the error state was missing, shrugged, shipped nothing, and now production shows a blank white rectangle when the API fails. You followed the spec literally and delivered something broken. **Silent deviation** means you saw an interaction you didn't like, implemented something different without saying anything, and now the product looks different from the design system direction and the designer has no idea why. Both modes erode trust. Both modes create production defects. Both modes are avoidable.

The middle path has a name: **specific, solution-shaped, prioritized communication**. You flag what you see, you propose an answer, you mark what's blocking and what's cosmetic, and you document whatever you agree on. Done well, this is not friction — it is value. It is the engineering perspective the design process actually needs.

---

## What's actually happening

### Deliberate decision versus oversight

Before you say anything, you have to answer one question: did the designer mean this, or did they miss it?

This distinction matters more than it might seem. If you flag a deliberate decision as a mistake, you waste the designer's time, signal that you haven't read the spec carefully, and start a conversation about taste when there's no real problem to solve. If you silently fix an oversight, you deprive the designer of information they needed, create undocumented drift, and set a precedent that you'll quietly redesign things you don't like.

**How to tell them apart:**

A deliberate decision has fingerprints. The value appears consistently: that 10px radius appears on every card in the file. It matches a token or a style: the color is the semantic danger token, not a one-off hex. It's in the component library: the button variant is a real variant, not an ad-hoc frame. The spec is internally coherent: this pattern appears in multiple screens in the same role. When something is intentional, it tends to be consistent.

An oversight has different fingerprints. The component is in a state the file never shows elsewhere (a dropdown with 3 items but no state for 0 items or 500 items). The value is inconsistent: spacing is 16px here but 12px on the adjacent identical card. The spec implies a behavior but doesn't define it: "selecting a row" is shown in a table, but no selected-state frame exists. The interaction requires multiple steps but only one frame exists. The design assumes a particular data shape that your backend doesn't actually produce.

When you're genuinely unsure, you ask. "Is the tight line-height on the badge intentional — I want to make sure I'm not overriding a deliberate choice before I flag it." That question signals respect. It invites the designer to confirm rather than defend.

```mermaid
flowchart TD
  A["Value or behavior you're unsure about"] --> B{"Consistent across the file?<br/>Matches a token or variant?"}
  B -->|"yes"| C["Deliberate decision<br/>confirm with one question, then honor it"]
  B -->|"no"| D["Oversight<br/>flag it"]
  D --> E{"Can you make a correct call<br/>without an answer?"}
  E -->|"no"| F["Blocking<br/>ask before building"]
  E -->|"yes"| G["Nice-to-have<br/>default, document, proceed"]
```
*The two judgment calls this rung asks you to make on every spec gap.*

**Why honoring intentional choices exactly matters:**

Design systems are built on coherence. A border radius of 6px across 400 components is a decision. If you quietly round one component to 8px because it looks better to you, you've introduced an inconsistency that will multiply as others copy your component. The designer might be wrong about 6px. They might also be right in ways you can't see from your vantage point — brand guidelines, cross-platform consistency, accessibility ratios, upcoming system-wide changes. Honor intentional decisions exactly, or ask before you change them. Never quietly improve them.

### What mocks routinely omit

A mock is a snapshot. It shows the happy path at a particular data size in a particular locale at a particular moment in the user journey. It is not the product. Here are the categories of reality that mocks almost universally leave out.

**Non-happy states.** The empty state: what does the page look like when the user has no data yet? The error state: what does the component show when the API call fails? The loading state: what renders while data is in flight — a spinner, a skeleton, nothing? The partial state: what if only some of the data loads? The timeout state: what if the API call takes 30 seconds? These aren't edge cases in the pejorative sense — they are load-bearing parts of the product that real users hit on day one. A missing empty state for a new user's first session is a broken first impression. Designers sometimes omit these not because they don't matter but because designing every state for every screen is a large amount of work, and some states were deprioritized. Flagging them as a group, with proposed fallbacks, is genuinely useful.

**Overflow and truncation.** The mock shows a user whose name is "Alex Chen." Your users include "María José Rodríguez-Fernández de la Vega." The card that looks perfect at 20 characters clips, wraps, or overflows at 60. The table column that fits "Pending" doesn't fit "Awaiting third-party verification." These are almost never shown in mocks. They are almost always a problem. The fix is usually cheap (a well-placed `text-overflow: ellipsis`, a truncation tooltip, a wrapping adjustment) once you know it's needed — but you have to ask.

**Locale and internationalization.** English is typically among the shortest languages for UI labels. "Settings" in German is "Einstellungen." A button that fits its English label at 120px of width might need 180px for the same word in another language. Currencies, date formats, and number separators vary by locale in ways that break fixed-width layouts. Right-to-left scripts require entire layout mirrors. If your product will be localized — now or ever — these need to be in scope at spec time, not discovered after launch.

**Interaction and transition details.** The mock is static. It says nothing about how a modal appears (fade? slide? instant?), whether a checkbox has a transition, how a toast notification enters and exits, what the drag-and-drop feedback looks like mid-drag. Designers often have opinions about this that they simply haven't had time to spec. If the interaction is load-bearing to the experience — a confirmation dialog, a file upload, a multi-step form — you need to ask. If it's ambient and you have good taste, you can use judgment and document what you did.

**Accessibility gaps.** The mock shows visual states but not ARIA states. It shows focus styling (sometimes) but not focus order. It shows a custom dropdown but says nothing about keyboard operability or the screen-reader announcement model. It defines contrast ratios for the default text but not for the disabled or placeholder states. Accessibility is a floor that the spec rarely fully defines. You have to fill this in — and sometimes "filling it in" means asking whether a custom component is worth building given the accessibility cost, or proposing a native alternative.

**Responsive and density variants.** Many mocks are desktop-only. If you're building for mobile-web or a range of viewport widths, you need to know how the layout reflows. The mock implies a responsive behavior but doesn't define it. This is a category of question that is almost always blocking: you cannot build the responsive behavior correctly without understanding the intent.

**Data shape mismatches.** The design assumes an object structure that doesn't match what the API returns. The mock shows a user avatar everywhere but the API returns null for users who haven't uploaded one. The component assumes a finite list but the API can return thousands of items with no pagination built into the design. These are engineering-side discoveries that must be surfaced before the component is built.

### Cost-aware pushback

Not everything in a spec is worth building exactly as specified. Some decisions are expensive to build and carry low user value. Flagging these — with a cheaper intent-preserving alternative — is one of the highest-value things an engineer can do for a project.

What makes something expensive? Custom animation that requires a rendering library and a week of tuning. A bespoke component that duplicates 80% of a native element while requiring you to rebuild all its accessibility from scratch. A visual treatment that requires browser hacks to work across supported browsers. An interaction pattern that requires careful state management for a feature used by 2% of users.

What makes something low value? The user's task is completed without it. Removing it doesn't change behavior. It lives at the bottom of a page users rarely reach. It's a flourish the designer loved but that serves no navigational or informational function.

The formula for cost-aware pushback is: **describe the cost, name the intent, propose the cheaper path.** Not "this animation is too complex," which is an objection. Instead: "The card flip animation will require a custom rendering layer and about three days to get smooth across browsers. The intent looks like 'reveal secondary detail on interaction.' Would a slide-in drawer or an expand-in-place panel serve that intent? Both are about half a day and don't need the custom layer." The designer may say yes. They may say the flip is specifically what they want and it's worth the cost. Either answer is fine — what matters is that the decision was made explicitly rather than you quietly simplifying it, or them never knowing you spent three days on it.

### Communication as the real skill

Everything above is diagnosis. The skill that makes it land is how you communicate it.

**Solution-shaped questions** are the unit of good pushback. A solution-shaped question pairs the gap with a proposed answer. "What's the empty state?" is a question. "What's the empty state — I'd plan to use the same zero-state illustration pattern from the notifications screen, is that right?" is a solution-shaped question. It shows you've thought about it. It makes the designer's job easier — they can confirm rather than design from scratch. It signals that you're a collaborator, not a critic.

**Specificity kills ambiguity.** "The mobile behavior isn't clear" is not useful. "At 375px viewport width, the two-column card grid doesn't fit — does it collapse to one column, or does the card get a horizontal list treatment like the search results screen?" is useful. The more specific you are, the faster the answer comes back and the less likely you are to build the wrong thing.

**Don't raise problems you don't own.** Collecting every visual nit you've ever had and presenting them as a concern list is not design partnership — it's noise. The signal-to-noise ratio of your feedback is the thing designers remember. One well-framed, prioritized gap memo earns more trust than ten nitpicking threads.

### Picking battles: blocking versus nice-to-have

Every item in your gaps memo should be classified. Blocking means you cannot make a correct build decision without this answer before you start the work. Nice-to-have means you can make a reasonable call, document it, and revisit later.

**Blocking:**
- Missing states you cannot fake (error state on a critical payment flow)
- Data shape mismatches (you don't know what the API returns, so you don't know what to render)
- Responsive behavior on a breakpoint that must work at launch
- Interactions where the behavior genuinely changes the component architecture (does the dropdown close on outside click, or only on explicit selection?)

**Nice-to-have:**
- Transition timing on a non-critical animation
- The exact illustration to use in an empty state that isn't on the critical path
- Micro-copy for a tooltip that's rarely seen
- A color on a component that appears twice in the product

Treating everything as blocking destroys your credibility and stalls the project. Treating everything as nice-to-have means the blocking things get missed. The classification is the act of professional judgment.

### Documenting agreed deviations

When you flag something and you and the designer reach a decision, write it down. This sounds like process overhead. It isn't. It's protection for both of you.

The next engineer who touches this component will see that the card doesn't match the mock and will either silently correct it to match (re-introducing the problem you solved) or file a bug. Without documentation, they have no way to know the deviation was intentional. The designer who reviews your PR will see the difference and wonder why. Future-you will not remember what you agreed on six months ago.

Where you document it depends on your team's conventions. A comment in the component file works. A note in the Figma file works. A ticket comment works. A line in the PR description works. The point is that the agreement lives somewhere findable, says what you decided and why, and doesn't require anyone to reconstruct the conversation.

A minimal agreed deviation note looks like: "Empty state: spec doesn't define this. Agreed with [designer] on [date] to use the global zero-state pattern from the notifications screen. Revisit if the marketing team provides a component-specific illustration." That's it. Two sentences, four facts: what's different, who agreed, when, and the condition under which it should be revisited.

### Becoming the engineer designers want to work with

There is a reputation that engineers can build with designers, and it is worth intentionally building. The engineers designers love working with have a recognizable profile: they read specs carefully enough to know what's intentional, they flag gaps early (not after they've shipped), they bring proposed answers not just problems, they honor intentional choices exactly, they document what they change, and they never waste time on a silent redesign.

The engineers designers dread working with also have a recognizable profile: they question every decision as if design were guessing, they implement whatever they want and say nothing, they raise every concern as equally urgent, or they ask no questions at all and ship something that doesn't match or doesn't work.

The difference between these profiles is almost entirely in the habits this lesson is about. It's not about taste. It's not about being a designer. It's about having a professional stance toward a spec: respect the decisions, flag the gaps, communicate specifically, document the outcomes.

---

## The workflow (copy this)

Follow this sequence for any spec you're about to implement.

**Step 1: Read the spec as a designer would.**
Before you look for problems, understand what it's trying to do. What is the screen's job? What is the user's task? What is the hierarchy of information? Spend five minutes on comprehension before spending five minutes on critique. You are less likely to flag intentional decisions as mistakes when you understand the intent first.

**Step 2: Run your design QA pass (rung 7).**
Check the spec for internal consistency: do spacing values repeat on the base unit scale? Are colors from the palette? Are components using defined variants? Inconsistencies inside the spec are the first category of likely oversights.

**Step 3: Walk the non-happy paths.**
For every interactive element: what's the empty state? The loading state? The error state? What happens at the data extremes — zero items, one item, the max realistic count? For every string: what happens at double the shown length? At triple? At a translated length? Write down what you don't know.

**Step 4: Walk the user journey around the screen.**
How does the user arrive here? What state are they in when they do? What happens after they complete the task? Are there states triggered by prior actions (first-time user vs. returning user) that would change what they see? Write down what isn't shown.

**Step 5: Flag the interaction and transition unknowns.**
For every interactive behavior: is the animation/transition specified? Is the keyboard behavior specified? Is the mobile touch behavior specified? Write down the gaps.

**Step 6: Classify each gap: deliberate decision or oversight?**
For each item you've written down, apply the fingerprint test. If it looks intentional and consistent, confirm it with a single question rather than flagging it as a problem. If it looks like an oversight, flag it.

**Step 7: Classify each oversight: blocking or nice-to-have?**
Can you make a reasonable default call and proceed? Or does not knowing this prevent you from making any correct implementation decision? Mark each item.

**Step 8: For each item, draft a solution-shaped question or proposal.**
Don't present problems. Present "here is the gap, here is what I'd plan to do — is that right?" For expensive-to-build decisions, present "here is the cost, here is the intent I read, here is a cheaper path — does that work?"

**Step 9: Send the memo before you start building.**
The earlier you send it, the cheaper it is to incorporate the answers. Send it as a single consolidated document (not a stream of Slack messages over days) so the designer can answer in one session. Mark the blocking items clearly.

**Step 10: Document the outcomes.**
For every item the designer answers, note the decision. For every item you agree to deviate from, note the deviation. For every item deferred to later, note that it's deferred and the condition for revisiting.

---

## Produce the artifact

The spec-gaps memo. Copy, fill in, send before building.

```
# Spec Gaps Memo — [Screen / Component Name]
**Date:** [date]
**Engineer:** [your name]
**Designer:** [designer name]
**Spec ref:** [link to Figma frame / handoff]

---

## Blocking gaps
(Must be resolved before implementation begins.)

### [GAP-01] [Short title]
**What's missing:** [Describe the gap in one sentence — the state, behavior, or case the spec doesn't cover.]
**Where it appears:** [Component / screen / breakpoint]
**My proposed call:** [What I'd build if you say yes — phrased as a concrete proposal, not an open question alone.]
**Alternative considered:** [If relevant: a cheaper path and why it might work.]
**Question:** [The specific yes/no or choice question you need answered.]

### [GAP-02] [Short title]
...

---

## Nice-to-have clarifications
(I'll make a default call and proceed; flag if I'm wrong.)

### [GAP-03] [Short title]
**What's missing:** [...]
**My default call:** [What I'll build if I don't hear back.]
**Check-in:** [Flag this if the default isn't right.]

### [GAP-04] [Short title]
...

---

## Expensive-to-build flags
(I want to make sure the cost/value is intentional.)

### [FLAG-01] [Short title]
**The decision:** [What the spec asks for.]
**Estimated cost:** [Rough engineering effort — not hours, just relative: "half a day" / "three days" / "week-plus".]
**Intent I read:** [The user-value goal I think this serves.]
**Cheaper path:** [An alternative that preserves the intent at lower cost.]
**Your call:** [Do you want the original or the cheaper path?]

---

## Confirmed deliberate decisions
(I checked these — they look intentional. Confirming before I lock them in.)

- [Item]: Looks intentional because [reason]. Proceeding with spec unless you say otherwise.
- ...

---

## Agreed deviations (fill in after conversation)

| Item | What the spec says | What we're building | Reason | Agreed by | Date |
|------|--------------------|---------------------|--------|-----------|------|
| | | | | | |

---

## Deferred items (not blocking; revisit when)

- [Item]: Deferred. Will revisit when [condition — e.g., "marketing provides empty-state illustration"].
```

---

## Pitfalls

**Pitfall 1: Silent deviation — redesigning unilaterally.**
The tell: you noticed something you didn't like, implemented it differently, and didn't say anything. The build diverges from the spec in ways that aren't documented anywhere.
Fix: flag it, propose it, document the outcome. If you genuinely disagree with a decision, say so with a reason and a proposed alternative. "I'd like to propose X because Y — open to pushback" is a professional stance. Quietly doing X is not.

**Pitfall 2: Pixel-pushing the bug.**
The tell: you saw the error state was missing, shrugged, built nothing, and shipped a blank rectangle or an unhanded exception state. The spec was silent so you were silent.
Fix: mocks are incomplete by definition. Shipping a state the spec didn't define is your responsibility, not the spec's. The question is whether you make a default call and document it, or whether you ask. Missing states on critical paths should always be asked about.

**Pitfall 3: Raising problems without proposed solutions.**
The tell: your feedback memo is a list of things that are wrong or missing, with no proposed answers. The designer now has to do all the design work to respond.
Fix: every item gets a "my proposed call" or a "cheaper path." Even if your proposal is wrong, it gives the designer something to react to, which is faster and easier than designing from scratch. Solution-shaped questions are the unit of useful pushback.

**Pitfall 4: Nitpicking everything — eroding signal.**
The tell: your memo includes the transition timing on a rarely-used tooltip, the exact kerning on a one-off label, and a color preference disagreement, alongside the missing error state on the payment flow. Everything is in the same list at the same urgency.
Fix: prioritize ruthlessly. Blocking items only go in the blocking section. Cosmetic preferences that don't affect correctness or usability don't go in the memo at all — or they go at the bottom, clearly labeled as low-priority. The designer should be able to read the first section and know what actually needs to be resolved.

**Pitfall 5: Not documenting the agreed deviation.**
The tell: you had a Slack thread, reached a decision, and built accordingly — but the decision lives in a DM history that will be forgotten. Three months later someone files a bug because the component doesn't match the spec.
Fix: document every deviation, however small, in a findable place. A comment in the component, a note in the PR, a line in the Figma file. The format doesn't matter. The survival of the information does.

**Pitfall 6: Treating every gap as blocking.**
The tell: your memo has twelve blocking items and none of them are actually blocking. The designer has to drop everything to answer questions that you could have reasonably defaulted.
Fix: be honest about what "blocking" means. If you can make a correct implementation decision without the answer, it's not blocking. Default, document, and move on. Reserve "blocking" for things where you genuinely have no reasonable path forward without the answer.

---

## Terms used

- **Spec / mock** — The design that defines what to build; a static frame is one snapshot of it. The terms are used interchangeably here and across the guide.

- **Deliberate decision vs oversight** — A choice the designer made on purpose versus a gap they didn't consider. The distinction determines whether you flag it, confirm it, or honor it silently.

- **Edge case** — An uncommon input or condition (a long string, a very large list, missing data, a first-time user) that a mock rarely shows but that production reliably hits.

- **Empty / error / overflow state** — Non-happy UI states: the view when there's no data yet, when something failed, or when content is larger than the container anticipated. Mocks show the happy path; these states are almost always omitted.

- **Intent (design)** — The underlying user-value goal a design decision serves. When proposing a cheaper path, you must preserve the intent even if you change the mechanism.

- **Deviation** — A build choice that departs from the spec. A deviation should be agreed on and documented, never silent.

- **Blocking vs nice-to-have** — Whether a flagged gap must be resolved before you can begin building correctly, or whether you can make a reasonable default call and proceed.

- **Solution-shaped feedback** — Raising a problem together with a proposed answer, rather than presenting a bare objection. The unit of useful design feedback.

- **Design QA** — A repeatable pass comparing a build to its spec across every dimension to find defects. (Rung 7.) Referenced here as the first step of the pre-build gap-scan.

- **Punch list** — The ranked, actionable list of defects a design-QA pass produces.

- **Drift** — The accumulated divergence of a build from its spec, often from many small near-misses or undocumented deviations.

- **Fidelity** — How exactly a build reproduces the spec's values; high fidelity means the build overlays cleanly on the mock.

- **Interaction state** — A visual or behavioral state of a control: hover, focus, active, disabled, loading, error, selected. Mocks often show only the default state.

- **Semantic color** — A color tied to a meaning (danger, success, warning) rather than a surface. Relevant when checking whether a color in the spec is intentional or an ad-hoc override.

- **ARIA** — Attributes that add roles, states, and properties where native HTML semantics fall short. Relevant to the accessibility gaps mocks routinely omit.

- **WCAG** — The Web Content Accessibility Guidelines; the standard an accessibility floor is measured against. Referenced when flagging contrast, keyboard operability, or accessible-name gaps.

- **Handoff** — The artifact a designer hands engineering to build from: a Figma file, a redline, a dev-mode spec.

---

## Going deeper

**Read:**
- The design QA lesson (Rung 7) is the prerequisite skill this lesson assumes. If you haven't internalized a systematic approach to comparing a build against a spec, re-read it — the gap-scan workflow here extends that skill forward in time, from "did I build it right?" to "what do I need to know to build it right?"
- Accessibility guidelines (WCAG) are worth reading at the overview level so you can recognize the categories of gaps that mocks routinely miss — contrast, keyboard operability, accessible names, focus management. You don't need to memorize WCAG criteria. You need to know the checklist of questions to ask.

**Practice:**
- Take any real mock you've built or are about to build. Walk the non-happy paths, the overflow cases, the locale questions, the accessibility gaps. Fill out the memo template even if you don't send it. Classify everything. Notice what ratio of your items are blocking vs nice-to-have. Notice what ratio are deliberate decisions vs oversights. That ratio-sense is the thing you're calibrating.
- Find a past project where you built something without asking, and the production UI has a blank or broken state somewhere. Write the memo you wish you'd sent. What would the questions have been? What would the cheaper paths have been? This is the fastest way to calibrate the skill.

**Bridge to Rung 9:**
At this rung, you can read a spec, judge it, flag what it misses, and propose what it should say. You are working with a spec as raw material and shaping it in partnership with a designer. Rung 9 removes the spec entirely. There is no designer, no Figma file, no handoff. There is a blank screen and a product requirement. You will have to derive the whole system from first principles — the base unit, the scales, the palette with checked contrast, the grid, the conventions — and lean on borrow-and-constrain to arrive somewhere professional without a designer at the table. The analytical stance you've built here — what does the intent require? what's the cheapest path that serves it? what would a designer have specified here? — is exactly the mental model Rung 9 runs on. The difference is that at Rung 9, you're answering those questions yourself.
