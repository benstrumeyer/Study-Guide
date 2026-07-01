# L05 — Complex Forms, Wizards, and Persistence

> **Enterprise runs on forms that consumer software would never attempt**: multi-section, conditional, interruptible data-entry is the daily reality of B2B — and the design decisions here determine whether an operator finishes in ten minutes or loses an hour of work to an accidental tab close.

**Tier:** Intermediate  ·  **Lesson handle:** A complex-form design for a real multi-section task: structure choice with rationale, persistence strategy, conditional/repeating-field behavior, validation timing, and the review-and-error-summary step.

---

## Intuition

Think about the difference between entering an email address into a newsletter signup and filing your annual taxes.

The newsletter form is shallow, fast, and forgiving. You type five characters, click submit, and you're done in twelve seconds. If you make a mistake, you try again. If you abandon it, nothing is lost. The entire interaction fits inside a single moment of attention.

Tax filing is something else entirely. You move between sections — income, deductions, dependents, credits — and the answers you give in one section change what questions appear in another. You might work on it for an hour, get interrupted, close the laptop, come back two days later. You're carrying context forward the whole time. Miss a question on page three and you don't find out until page nine. Fill out a field wrong and the error surfaces far from the original mistake.

Enterprise forms live at the tax-filing end of this spectrum. A new vendor onboarding form might have forty fields across six sections — legal entity name, tax ID, remittance address, banking details, contact hierarchy, compliance certifications. A grant application might have branching sections that only appear if you answered "yes" to question seven. A complex service order might have a repeating group of line items, each with its own sub-fields, plus a notes section, plus routing logic that changes based on total cost.

These forms share three characteristics that make them categorically different from their consumer cousins:

**They are long.** Not long like "eight fields instead of three." Long like "twenty minutes of careful data entry if you know exactly what you're doing, an hour if you're looking things up."

**They are conditional.** The form doesn't just ask you questions — it asks you different questions depending on what you've already said. Fields appear and disappear. Sections unlock. Required fields change.

**They are interrupted.** An operator filling out a vendor onboarding form will get a phone call. Their browser will crash. Their manager will walk over and ask them a question. The form must survive all of this without losing a keystroke.

The wizard metaphor is seductive but treacherous. A wizard feels organized: "We'll take you through this step by step." But a wizard is a railroad — it controls the order, hides what's ahead, and punishes backtracking. When the task genuinely branches ("if the entity type is Partnership, show three additional fields; if it's Corporation, show different ones"), a wizard is honest and helpful. When the task is actually flat — forty fields that could live on one long page — a wizard turns a form into an obstacle course. The operator cannot see the full scope of what they're entering. They can't scan ahead. They can't jump to the section they need.

The central skill of this lesson is diagnosing which kind of task you have before you draw a single screen.

---

## What's actually happening

### The structure decision: three shapes for three task types

You have three structural options for a complex form, and the choice should follow the shape of the task, not what feels modern or polished.

**Single long form** is a flat, scrollable page with all sections visible at once. It's the right choice when the task is large but the sections are not sequentially dependent — the operator can fill them in any order, jump back freely, and benefit from seeing the full scope of what they're entering. A long form also makes it easy to copy-paste from a reference document: the operator has their source material open in one window and your form open in the other, moving through it at their own pace.

The failure mode for the single long form is size. When a form genuinely has eighty fields, the scroll becomes disorienting and it's hard to know your position. This is where sections with visible headings and an anchored in-page navigation bar save the day. A sticky "Sections" sidebar that links to each named section — and highlights which one you're currently in — turns a daunting scroll into a navigable document. The form is still one page, but it has a map.

**Sectioned or tabbed form** breaks the same large flat form into named groups, each behind a tab or accordion. This works when the groups are genuinely independent: filling out "Billing Address" has nothing to do with filling out "Primary Contact," and a user might legitimately need to work on one section without touching the others. The sections are parallel, not sequential. The critical design requirement here is that the state of each section must be visible from the outside: a tab or section header should show "complete," "in progress," or "has errors" so the operator can see at a glance where they stand without entering each section.

The failure mode for sectioned forms is hiding errors. If the operator has a validation error in the "Billing Address" tab and is currently looking at "Primary Contact," they may not know. The tab must signal the error clearly — a red badge, an icon, a color change — not hide it until submit.

**Stepped wizard** is the right scaffold when the task genuinely branches: when step three's content depends on the answer given in step two, when the form has multiple discrete outcomes that require completely different fields. The wizard is honest about this sequential dependency. It doesn't pretend you can fill section five before section two, because you literally can't — the fields in five don't exist yet.

The wizard must show a progress indicator that gives the operator a sense of where they are in the total task. "Step 3 of 7" is minimally acceptable. A named step list — "1. Entity Type | 2. Tax Information | 3. Compliance | ..." — is much better because it tells the operator what's coming and lets them plan.

The failure modes for wizards are over-application and poor back navigation. Wizards applied to flat tasks feel patronizing and slow — you're clicking "Next" six times when one scroll would have done it. And wizards where the "Back" button loses your data are punishing and untrustworthy. Every wizard must allow full backward navigation with all previously entered data preserved.

**How to choose:** Map the task as a dependency graph. If the sections are truly independent, flat or tabbed. If there is genuine sequential dependency (later sections cannot be filled without earlier answers), wizard. If the task is large but linear without branching, a single long form with anchored navigation beats both. When in doubt, start flat. You can always add a wizard wrapper later. You cannot easily flatten a wizard that users have already learned.

### Persistence is not a feature — it is the foundation

Here is the failure mode that costs operators the most: they spend forty minutes filling out a complex form. Their laptop battery dies, or a colleague asks them to look at something on another screen and they accidentally close the tab, or the network times out on submit and the browser shows a connection error page. The form is gone. All forty minutes of it.

In consumer software, this is annoying. In enterprise software, where the operator may need to look up tax IDs, reference physical documents, make phone calls to get answers, and coordinate with three other people to fill out ten fields — this is a workplace disaster. It breaks trust in the product at a fundamental level.

**Autosave** is the minimum. Every form with more than roughly thirty seconds of entry should be saving to the server silently and continuously. Not on blur. Not on tab switch. Continuously — on each change or on a short timer (a few seconds of inactivity). The indicator is subtle: a small "Saved" or a timestamp in the corner. It should never interrupt. The operator should be able to trust that if the browser crashes right now, they lose at most the last few keystrokes.

The autosave indicator deserves careful thought. "Saving..." versus "Saved" versus "Save failed" are three meaningfully different states. An operator who sees "Save failed" needs to know immediately — not because they did something wrong, but because they need to copy their content before it's lost. The failed state should be prominent, not a faint timestamp. It should suggest an action: "Save failed — try again" or "Your changes are not saved — check your connection."

**Draft persistence** means the form exists as a resumable entity on the server with an identity of its own. The operator can navigate away from the form and return to it by finding the draft in a list — "Drafts (3)" in the navigation, or a "Resume draft" prompt when they try to start a new instance of the same form. The draft has a name or reference number. It knows where it was. It knows what was filled in.

Draft persistence is distinct from autosave. Autosave keeps you safe within a session. Draft persistence keeps you safe across sessions, browser restarts, and device changes. They work together: autosave writes the draft continuously; draft persistence makes the draft findable and resumable later.

**Save-and-resume** is the explicit user-facing affordance: a "Save & Exit" button that names the draft and sends the operator back to their work queue with the confidence that the form will be there when they return. This is particularly important for forms that require information the operator doesn't have on hand. They should be able to fill what they know, save, go find the missing information, and return.

**The dirty-state guard** is the last layer. When an operator has unsaved changes (either because autosave failed, or because they are working offline, or because they changed something in the last two seconds) and tries to navigate away, close the tab, or follow a link — the product must intercept and ask. "You have unsaved changes. Leave anyway?" is sufficient. Without this guard, a rogue click on a navigation link mid-entry silently discards work. The dirty-state indicator — often a small dot or asterisk in the document title or a label like "Unsaved changes" — makes the state visible before the guard has to trigger.

### Conditional fields and dependent dropdowns

Real enterprise forms do not ask every user every question. They ask different questions based on what kind of entity they're dealing with, what choices were made earlier in the form, what permissions the user has, and what business rules apply.

**Conditional fields** appear or hide based on other field values. The implementation detail that matters for UX is how and when the transition happens. Fields should not flicker — appearing and disappearing while the user is mid-keystroke in the triggering field. The transition should happen cleanly on commit (on blur of the triggering field, or on selection in a dropdown). Fields that appear should arrive with an animation subtle enough to signal change without being jarring — a gentle fade or expand rather than an abrupt pop.

When a conditional field disappears because the user changed an earlier answer, the data that was in it should be cleared. Sending a server payload that includes hidden field data is confusing and can cause silent business-logic errors. More importantly, the user should not see a field they thought they deleted silently reappear on the review screen.

**Dependent / cascading dropdowns** are a specific pattern where one select's options depend on another select's value. Country → State/Province is the classic example; in enterprise forms it might be Business Unit → Cost Center, or Product Category → Product Line → SKU. The rules are:

- When the parent changes, the child must reset (its current value may no longer be valid).
- The child should show a loading state if its options must be fetched from the server.
- If the parent has no value yet, the child should be either disabled or clearly empty with a hint: "Select a Business Unit first."
- Never populate a child with a default value silently when its parent changes — make the user choose.

**Repeating groups** let the user add multiple instances of a sub-form — line items in an invoice, dependents in a benefits form, contact roles in a vendor record. The design requirements are: clear add-another affordance, clear remove affordance per instance (with confirmation if the instance has data), and a consistent position for the add button (below the last instance, always). Repeating groups that grow very long — more than ten or fifteen instances — need their own scroll management or a compact summary/expand interaction to prevent the parent form from becoming unnavigable.

### Validation timing: when to tell the user they're wrong

Validation timing is one of the highest-leverage and most consistently mishandled aspects of form design. There are three moments when you can validate and they serve different purposes.

**On blur** (when the user leaves a field) is the default for most field-level validation. It's the right time to say "this phone number doesn't look right" or "this field is required and you left it empty." The key insight is that you must not validate while the user is still typing. Telling someone their email address is invalid while they've only typed the first four characters is anxious and annoying — it interrupts cognitive flow and creates a hostile form experience. Wait until they've finished with the field.

The exception is a field with a format mask (a date field formatted MM/DD/YYYY) where real-time input shaping is helpful because it's guiding, not judging.

**On submit** is when you validate completeness and business rules. Some validations cannot happen field-by-field because they span multiple fields: "If you selected Enterprise pricing, then the Account Owner field is required." The form doesn't know this until the user tries to submit, because it depends on the combination of answers.

On-submit validation is also where server-side and async validation happens. Does this email address already exist in the system? Is this tax ID valid? Does this SKU exist in the current catalog? These checks require a server round trip and cannot happen on blur without adding latency to every field exit. They happen on submit.

**The spectrum between format and business-rule validation** matters for error messaging. Format errors ("this doesn't look like a phone number") are immediate, deterministic, and field-specific. Business-rule errors ("the ship date cannot be before the order date") are relational and may feel surprising to the operator. The message for a business-rule error must explain the rule, not just name the constraint: "Ship date must be on or after Order date" is more useful than "Invalid date."

A form that validates aggressively mid-keystroke trains operators to distrust it. A form that validates nothing until submit and then fires fourteen errors trains operators to dread submit. The calibrated middle — quiet during entry, clear on blur, thorough on submit — respects the operator's pace.

### The review step and the error summary

For the longest, highest-stakes forms — vendor onboarding, grant applications, complex orders — a review step before final submission is worth the extra screen. The review step shows every section with its entered values in read-only form. It gives the operator one final chance to catch a mistake before the record is committed. It answers the question "what am I actually submitting?" before committing.

The review step should not replace inline validation — it is an addition, not a substitute. By the time the operator reaches review, all field-level validations should already be clean. The review step catches human-judgment errors ("I see now I entered the wrong bank routing number") rather than format errors.

**The error summary** is the pattern for when submit does fail. When the user hits submit and there are validation errors, the response must do two things: show a consolidated list of every error at the top of the form (or at the top of the current step), and link each item in the list directly to the offending field.

The nightmare scenario is what happens without an error summary: the user hits submit, the form shakes or shows a generic "Please fix errors" banner, and now the user has to scroll the entire form — possibly across multiple sections — hunting for the red fields. On a long form, this is demoralizing and slow. The error summary turns "find the errors" from a hunt into a navigation task. Clicking "Ship date must be on or after Order date" jumps the user to the exact field, expanded and focused, ready to edit.

Error summary items should be written in plain language that names both the problem and the field: "Billing ZIP Code: must be 5 digits" rather than "Invalid field." They should appear in the same order as the fields on the form, so the operator can work through them top to bottom.

---

## The workflow (copy this)

Use this workflow when designing a complex form for an enterprise task.

**Step 1 — Map the task, not the form.**
Before drawing anything, write out the task as a sequence of decisions and data points. What information is being collected? In what order does the business actually need it? Which sections depend on answers from other sections? Which sections are genuinely independent?

**Step 2 — Choose the structure.**
Apply the decision rule: independent sections of a large task → flat or tabbed; genuine sequential branching → wizard; large but linear → single long form with anchored navigation. Write a one-sentence rationale for the choice and be able to defend it against "why not a wizard?"

**Step 3 — Identify every conditional.**
For each field or section, ask: does this always appear, or does it appear only if...? Map every conditional. Note which fields trigger conditionals and which fields are triggered. This map becomes your implementation spec for the conditional logic.

**Step 4 — Define the persistence model.**
Decide: will the form autosave continuously or on an interval? Where is the draft stored (locally, server, both)? How is the draft found later — by URL, by draft list, by in-progress notification? What is the dirty-state guard trigger — navigation, tab close, session timeout? Write these decisions down before building.

**Step 5 — Map validation timing per field.**
For each field or field group, assign: format validation (blur), completeness check (submit), async/business-rule check (submit). Note any cross-field rules. Note any server validations that require a round trip.

**Step 6 — Design the error summary.**
Write the error messages before you build the form. For each validation rule, write the summary-line version ("Billing ZIP Code: must be 5 digits") and the field-level inline version. Define the anchor behavior (click in summary → focus field).

**Step 7 — Build a review step if warranted.**
For any form where the submitted action is consequential and hard to reverse — contract submission, financial transaction, public record — add a review-before-submit step. Define which fields appear in read-only review and confirm that all edits from review take the operator back to the right section.

**Step 8 — Test with interruption.**
Before shipping, explicitly test: close the tab mid-form and reopen (draft survives?), navigate away and return (dirty-state guard triggers?), submit with deliberate errors (error summary links work?), submit with the network offline (autosave failure state visible?).

---

## Produce the artifact

Below is the template. Fill it out for a real multi-section task in your product domain. The output is a design spec that can be handed directly to an engineer.

```
COMPLEX FORM DESIGN SPEC
========================

Task name: [e.g., "New Vendor Onboarding"]
Operator: [who fills this out, role/title]
Frequency: [daily / weekly / occasionally]
Stakes: [what happens if this is submitted wrong]

─────────────────────────────────────────────
STRUCTURE CHOICE
─────────────────────────────────────────────
Structure type: [ ] Single long form   [ ] Sectioned/tabbed   [ ] Stepped wizard
Rationale (one sentence):
Section / Step list:
  1. [Name] — [independent / depends on: step N]
  2. [Name] — [independent / depends on: step N]
  3. ...

─────────────────────────────────────────────
PERSISTENCE MODEL
─────────────────────────────────────────────
Autosave: [ ] Yes — interval: [e.g., "on change, debounced 3s"]
           [ ] No — reason:
Draft storage: [ ] Server   [ ] LocalStorage   [ ] Both
Draft discovery: [e.g., "Drafts list in sidebar, link in in-progress notification"]
Draft naming: [e.g., "Auto-named 'Vendor: {company name}' once company name is entered"]
Dirty-state guard triggers: [ ] Navigation links   [ ] Tab/browser close   [ ] Session timeout
Save-and-resume affordance: [e.g., "'Save & Exit' button in footer and in overflow menu"]

─────────────────────────────────────────────
CONDITIONAL FIELDS MAP
─────────────────────────────────────────────
Field/Section              Condition (show when)           Data cleared on hide?
────────────────────────────────────────────────────────────────────────────────
[Field name]               [Triggering field] = [Value]    [ ] Yes   [ ] No
[Field name]               [Triggering field] = [Value]    [ ] Yes   [ ] No
...

Cascading dropdowns:
  [Parent field] → [Child field]
    Loading state: [e.g., "skeleton select with 'Loading...' placeholder"]
    Reset behavior: [e.g., "child resets to empty on parent change"]

Repeating groups:
  [Group name] — fields per instance: [list]
  Add affordance: [e.g., "+ Add another line item"]
  Remove affordance: [e.g., "Trash icon per row, confirm dialog if row has data"]

─────────────────────────────────────────────
VALIDATION TIMING
─────────────────────────────────────────────
Field                   Format/blur   Completeness/submit   Async/server
──────────────────────────────────────────────────────────────────────────
[Field name]            [rule]        [rule]                [rule or —]
...

Cross-field rules (on submit):
  - [Rule, e.g., "End Date must be after Start Date"]
  - [Rule]

─────────────────────────────────────────────
ERROR SUMMARY
─────────────────────────────────────────────
Placement: [e.g., "Sticky banner at top of form, below the section nav"]
Behavior: [e.g., "Clicking item focuses and scrolls to field, aria-live for screen readers"]
Error messages:
  [Field]      Summary line: "[Fieldname]: [plain-English rule]"
               Inline line: "[Short inline message under field]"
  ...

─────────────────────────────────────────────
REVIEW STEP (if applicable)
─────────────────────────────────────────────
Included: [ ] Yes   [ ] No
Sections shown: [all / subset]
Edit behavior: [e.g., "Edit link per section returns to that section, preserves all other data"]
Submit action name: [e.g., "Submit Vendor Application" — not generic "Submit"]
Post-submit state: [e.g., "Confirmation page with reference number and next-steps copy"]
```

---

## Pitfalls

**Pitfall 1: Using a wizard for a flat form.**
The tell: the form has six steps but no step actually depends on a previous step's answer. The operator keeps hitting "Next" over a form they could navigate freely.
Fix: Audit dependencies. If no step is gated by a prior step's content, flatten to a long form or tabbed sections. Reserve the wizard for genuine branching.

**Pitfall 2: No autosave, no draft persistence.**
The tell: the form has no "Saved" indicator, no "Save & Exit" button, and no drafts list. Operators have lost work to browser crashes or accidental navigation.
Fix: Add continuous autosave with a visible state indicator. Add a draft persistence layer. Add the dirty-state guard. Treat persistence as infrastructure, not a feature — it must be in the first version.

**Pitfall 3: Validating mid-keystroke.**
The tell: red error messages appear under a field while the operator is still typing. "Invalid email address" appears when they've entered just their username before the @.
Fix: Validate on blur (field exit), not on change. The only exception is a format mask that shapes input in real time (guiding, not judging). Suppress inline errors entirely until the operator has committed the field.

**Pitfall 4: Error summary with no field links.**
The tell: the submit button fires, a list of errors appears at the top, and clicking an error does nothing. The operator has to scroll the form to find the red fields.
Fix: Every error summary item is an anchor link or a button that scrolls to and focuses the offending field. This is the single highest-leverage improvement you can make to an existing error-handling implementation.

**Pitfall 5: Losing draft on navigation.**
The tell: the operator visits another page (maybe to look up a reference number) and returns to find the form blank, or finds a draft that is stale by several minutes.
Fix: Autosave must persist to the server, not only to component state or localStorage. Navigation within the app must not destroy the form's state. The dirty-state guard catches accidental navigation outside the app.

**Pitfall 6: Conditional logic that flickers fields.**
The tell: as the operator types in a field, related conditional fields flash in and out with each keystroke. Or fields appear and disappear unexpectedly when nothing seems to have changed.
Fix: Trigger conditional show/hide on blur or on selection commit, not on every change event. Give the transition a subtle animation so the operator sees what appeared or disappeared. Clear and zero the data in hidden fields before the payload is sent.

---

## Terms used

- **Complex form** — a long, multi-section, conditional data-entry form typical of enterprise tasks like onboarding or claims filing.
- **Wizard** — a stepped form that guides the user through a sequence; the right scaffold when the task genuinely branches, a cage when the task is flat.
- **Sectioned / tabbed form** — a large form broken into independent groups shown as sections or tabs, used when groups are large but not sequentially dependent.
- **Autosave** — automatically persisting form input as the user works so progress survives interruption.
- **Draft persistence** — saving an incomplete form as a resumable draft.
- **Save-and-resume** — the ability to leave a long form and return later to finish it without losing entered data.
- **Conditional fields** — form fields that appear or hide based on earlier answers, keeping irrelevant fields off screen.
- **Dependent / cascading dropdown** — a select whose options depend on the value chosen in another field.
- **Repeating group** — a form section the user can add multiple instances of, such as line items.
- **Validation timing** — when a form validates input (on blur, on submit, async/server) chosen so it warns rather than punishes mid-entry.
- **Error summary** — a consolidated list of a form's errors at submit time, with links that jump to each offending field.
- **Dirty-state guard** — an interception that prevents navigating away from a form with unsaved changes without confirming intent.
- **Optimistic update** — reflecting a change in the UI immediately before the server confirms, rolling back if it fails; trades correctness latency for perceived speed.
- **Pessimistic update** — waiting for the server to confirm a change before reflecting it in the UI; safer for high-stakes edits.
- **Expert daily user** — the resident operator who lives in the product all day, every day; the primary audience B2B UX optimizes for, valuing speed, density, and predictability over onboarding and delight.
- **Workflow** — a goal an operator carries across multiple screens, sessions, and sometimes multiple people; the true unit of B2B design.
- **Stakes** — the cost or consequence if a task goes wrong; high stakes justify guardrails and confirmation even at the cost of speed.

---

## Going deeper

**Read:** Look at how tax software (conceptually, not a specific vendor) handles the wizard vs. flat-form decision across different tax situations. The branching logic in a tax interview is a near-perfect example of when a wizard is genuinely warranted — and where switching to a flat-form mode for power users creates a different but legitimate affordance.

**Practice:** Take any long form in a product you work on or use. Map each section: is it independent of the others, or does it depend on answers given earlier? Draw the dependency graph. Then ask: does the current structure (wizard, tabbed, or flat) match the actual dependency shape? If there's a mismatch, describe in one paragraph what the correct structure would be and why.

**Practice:** Find a form in your product that has no autosave. Time how long a reasonably complete submission takes. Multiply by the number of submissions per week. That product surface now has a concrete number attached to its reliability risk. Bring that number to the next sprint planning.

**Bridge to Rung 6:** You've now designed the happy path for a complex form — it collects data cleanly, persists reliably, validates thoughtfully, and summarizes errors clearly. Rung 6 asks: what does the form look like when nothing goes right? Empty states (first-use, filtered-to-zero), loading states (blocking vs. non-blocking), partial success, permission-denied fields inside an otherwise accessible form, and the form rendered stale because its underlying data changed while the operator was filling it out. The discipline is the same — design the unhappy paths as deliberately as the happy one — but the surface area is larger and the failure modes are less obvious.
