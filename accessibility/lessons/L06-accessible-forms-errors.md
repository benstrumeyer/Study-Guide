# Lesson 6 — Accessible Forms and Error Messaging

> **Forms are the gateway**: every sign-up, payment, and application lives or dies on whether a screen-reader user can find out what went wrong and fix it.

**Tier:** Intermediate  ·  **Lesson handle:** Build or fix a small form with grouped fields and real validation — label and describe every field, and on failed submit associate each error with its field, set `aria-invalid`, ensure a screen-reader user is told what failed, and is taken to or pointed at the first error. Note the validation-timing strategy chosen and why.

---

## Intuition

Imagine walking into a government office to file an important document. There's a long paper form on the desk. You fill it in carefully, walk to the counter, hand it over — and the clerk silently circles two boxes in red pen, pushes it back, and says nothing. You're sighted, so you can scan the page and see the circles. But what if you couldn't? The clerk made a correction — that's it. No words spoken, no indication of which fields are wrong or why.

That's exactly what happens when a web form rejects input with only a red outline. The visual cue is real information for sighted users. To a screen reader, a red border is paint. The browser's accessibility tree does not broadcast "this input is now red." The field doesn't suddenly speak up and explain itself. Without deliberate work from the developer, a screen-reader user hears silence, or at best hears the submit button again, with no idea that anything went wrong.

Forms are where accessibility most directly gates whether a user can accomplish the reason they came to the site. Not a secondary feature, not a nice-to-have — the thing itself. Sign up, buy, apply, book. If the form fails silently, the mission fails completely.

This lesson is about designing the whole form experience: structuring it so every field is understandable before the user types, and then designing the recovery path so when something goes wrong, the user learns exactly what and can correct it with the minimum possible friction.

---

## What's actually happening

### Labels: the contract between text and control

Every form control must have a programmatically associated label. "Programmatically associated" means the browser can compute, from the markup itself, which text string names which field — not from proximity, not from visual layout, not from the fact that a `<p>` happens to sit above the input in a design mockup.

There are two clean ways to create the association:

**The `for`/`id` pair.** The label element carries a `for` attribute whose value matches the input's `id`. When the browser builds the accessibility tree, it reads that relationship and sets the accessible name of the input to the label's text content. Screen readers announce the label when the user focuses the field. Click targeting is a free bonus — clicking the label text moves focus to the input.

```html
<label for="email">Email address</label>
<input type="email" id="email" name="email" autocomplete="email">
```

**Wrapping (implicit association).** The input lives inside the label element. The browser infers the association from nesting. Functionally identical to the explicit pair. Works fine; some teams prefer it for fewer attributes.

```html
<label>
  Email address
  <input type="email" name="email" autocomplete="email">
</label>
```

`aria-label` and `aria-labelledby` also set accessible names and can be necessary in some custom widget scenarios. But for standard form fields, native `<label>` is preferable — it participates in click targeting and has no JavaScript dependency.

**Placeholder is not a label.** This is worth saying twice because it is the most common mistake in form design: `placeholder` text disappears when the user starts typing. Someone with a short-term memory difficulty types a character, glances away, and can no longer tell what field they're in. Low-contrast placeholder text (the browser default is deliberately faint) fails contrast requirements for many users. There is no way to programmatically associate a placeholder with the input as a label in a durable way — it reads as a hint in some screen readers and is announced with the field, but it vanishes the moment focus is in the field and the user begins editing. Never rely on it as the primary label. Use it only for supplementary example text when an explicit visible label is already present.

Visible labels are not just an AT concern. They help everyone: users who dictate with voice control software (Dragon NaturallySpeaking, for example) activate a field by saying its label text, so a missing or non-visible label makes voice control fail. Cognitive load is reduced when the label remains visible throughout entry. There is essentially no accessibility benefit to hiding labels and substantial harm.

### Grouping: fieldset and legend

Some fields only make sense together. A set of radio buttons asking "How would you like to receive your receipt?" needs both the individual option labels ("Email", "Text", "Mail") and the question that gives them context. Without the group context, a screen reader lands on a radio button and announces "Email, radio button, 1 of 3" — but what email? Email what?

`<fieldset>` and `<legend>` solve this at the structural level. The `<fieldset>` wraps the group; the `<legend>` is its first child and provides the group's name. Screen readers typically prepend the legend text when announcing the first item in the group, and some re-announce it on every item. The user always knows what they're choosing.

```html
<fieldset>
  <legend>Receipt delivery method</legend>
  <label><input type="radio" name="receipt" value="email"> Email</label>
  <label><input type="radio" name="receipt" value="text"> Text message</label>
  <label><input type="radio" name="receipt" value="mail"> Postal mail</label>
</fieldset>
```

Fieldset/legend applies equally to checkbox groups (where several independent yes/no choices relate to the same question), and to compound address fields where the group context is "Shipping address" and the individual labels are "Street", "City", "State", "Postal code". The legend provides the context that the visual layout implies but the accessibility tree would otherwise miss.

A common mistake is styling `<fieldset>` away entirely (setting `border: none`) and then deciding to use a `<div>` instead because "it's simpler." The grouping semantics are lost. If you don't want the default fieldset border, remove it with CSS — don't remove the element.

### Descriptions and hints: aria-describedby

Labels name a field. Descriptions explain it. Format requirements, length limits, context that helps the user succeed — these belong in a visible hint that is programmatically tied to the field.

`aria-describedby` takes a space-separated list of `id` values. The browser concatenates the text content of those elements and makes it the field's accessible description. Screen readers announce the description after the label and role, typically when the field receives focus (behavior varies by screen reader and verbosity setting — more on that in Rung 8).

```html
<label for="password">Password</label>
<input
  type="password"
  id="password"
  name="password"
  autocomplete="new-password"
  aria-describedby="password-hint"
>
<p id="password-hint">Must be at least 10 characters and include one number.</p>
```

The hint paragraph is visually present (not hidden with `display: none` or `visibility: hidden`, which would pull it from the accessibility tree), has an `id`, and is referenced by `aria-describedby`. The screen reader user hears: "Password, edit text. Must be at least 10 characters and include one number."

Floating instructions that appear near the field but lack this association are dead to assistive technology. The visual proximity is meaningful on screen; it is invisible in the accessibility tree. If the instruction matters, associate it explicitly.

`aria-describedby` can reference multiple elements. When an error message appears, you add the error's `id` to `aria-describedby` alongside the existing hint — the user then hears both the hint and the error when they focus the field.

### Input semantics: type, inputmode, autocomplete

The `type` attribute is more than a visual toggle — it shapes the keyboard that appears on mobile, the browser's built-in validation behavior, and the field's role in the accessibility tree.

- `type="email"` — brings up an email keyboard on iOS/Android; the browser can validate format
- `type="tel"` — numeric dialpad; for phone numbers
- `type="url"` — URL-optimized keyboard
- `type="number"` — numeric input; but note this has pitfalls for things like account numbers or postal codes (it allows non-integer increments and strips leading zeros); for those cases use `type="text"` with `inputmode`
- `type="search"` — semantically a search field; some AT announces it differently

`inputmode` fine-tunes the mobile keyboard without changing the semantic type:

- `inputmode="numeric"` on a `type="text"` field brings up the numeric keypad without the semantic complications of `type="number"`
- `inputmode="decimal"` for fields that accept a decimal point
- `inputmode="tel"`, `inputmode="email"`, `inputmode="url"` mirror the type equivalents but on a `type="text"` field

`autocomplete` tokens tell the browser (and, crucially, the user) the purpose of a field in a machine-readable way. A user with a cognitive disability who relies on browser autofill to handle address forms doesn't have to re-memorize their information every time. A password manager knows to offer credentials. The WCAG success criterion on "Identify Input Purpose" (1.3.5 at AA) requires this for inputs that collect personal information.

Common tokens: `name`, `given-name`, `family-name`, `email`, `tel`, `street-address`, `address-line1`, `postal-code`, `country`, `new-password`, `current-password`, `cc-number`, `bday`. Use them. The cognitive load reduction for real users is significant and the implementation cost is one attribute per field.

### Required fields and constraints

Communicate "required" in two ways: the `required` attribute (which tells the browser and the accessibility tree) and a visible text or symbol. Color alone is insufficient — this is the callback to Rung 4's principle that color never carries meaning alone. A red asterisk with no text explanation is incomplete; include a legend near the form ("Fields marked with * are required") and the word "required" in the label or via `aria-describedby` if you prefer not to show it inline.

The `required` attribute causes screen readers to announce "required" when the field is focused. It also triggers native browser validation if no custom validation is applied, though most production forms suppress native validation to control UX. When you do suppress it (`novalidate` on the form), you take on full responsibility for communicating required/invalid states yourself.

For minimum/maximum/pattern constraints, communicate them in the visible description text tied via `aria-describedby`. Don't rely on browser tooltips from the `title` attribute — they're not consistently accessible and they're invisible on touch devices.

---

### Error handling: the hard half

Here is where most forms fail screen-reader users. The visual design is usually clear: a red outline on the field, red text nearby describing the problem. The sighted user sees it in a glance. The screen-reader user has submitted the form, heard the page respond in some way, and is now navigating — but nothing has announced where the errors are or what they are, and the fields don't announce their problems unless the user happens to navigate back to them.

The accessible error recovery path has four components working together:

**1. `aria-invalid` on the field**

When a field fails validation, set `aria-invalid="true"` on the input. The browser exposes this as the `invalid` state in the accessibility tree. Screen readers announce it — typically "invalid data" or "invalid entry" — when the user focuses the field. It is a signal, not the full message, but it is the signal that tells the user "this field has a problem."

Remove `aria-invalid` (or set it to `false`) when the user corrects the value and it passes validation. Don't leave stale `aria-invalid` on correct fields.

```mermaid
stateDiagram-v2
    [*] --> Untouched
    Untouched --> Valid : field passes validation
    Untouched --> Invalid : field fails validation
    Valid --> Invalid : edited to a bad value
    Invalid --> Valid : corrected, aria-invalid removed
    Invalid --> Invalid : still failing, aria-invalid stays true
```

*A field's `aria-invalid` state only ever reflects its current value — never left stale after a fix.*

**2. Error message associated to the field**

The error message text must be programmatically associated with the field via `aria-describedby`. When the user tabs to or arrow-keys through the field, they hear the label, then "invalid," then the description (which now includes the error).

```html
<label for="email">Email address</label>
<input
  type="email"
  id="email"
  name="email"
  autocomplete="email"
  aria-describedby="email-hint email-error"
  aria-invalid="true"
>
<p id="email-hint">We'll use this to send your confirmation.</p>
<p id="email-error" role="alert">Enter a valid email address, for example name@domain.com.</p>
```

Note that `aria-describedby` now references both the hint and the error by listing both ids. The screen reader user hears both. The `role="alert"` on the error paragraph causes it to be announced by some screen readers when it appears in the DOM — this is a supplemental announcement, not the primary discovery mechanism.

**3. Error summary at the top of the form**

Relying solely on per-field association means the user has to discover errors by navigating field by field. If there are five errors and the user has scrolled deep into a long form, they may not even know the form failed. The accessible solution is a summary block that:

- Appears (or is made visible) at the top of the form, or near the submit button
- Lists every error with enough description to understand the problem
- Contains an in-page link to each failing field (a link whose `href` is `#field-id`), so the user can jump directly to the problem field
- Receives focus after the submit attempt so the screen reader announces it immediately

```html
<div id="error-summary" tabindex="-1" role="alert">
  <h2>There are 2 problems with your submission</h2>
  <ul>
    <li><a href="#email">Email address: Enter a valid email address</a></li>
    <li><a href="#phone">Phone number: This field is required</a></li>
  </ul>
</div>
```

`tabindex="-1"` makes the container focusable via JavaScript without inserting it into the tab order. After submission fails, call `document.getElementById('error-summary').focus()` — this moves the user's position to the summary and the screen reader reads its content. The user then has in-page links to navigate directly to each problem.

**4. Announcement via live region or focus**

Between the summary receiving focus (which causes its content to be read) and the per-field `aria-invalid` + `aria-describedby` association, the screen-reader user has a complete picture: what failed, in aggregate, and the specific message on each field. Don't double up by also using an `aria-live` region for the same content — that leads to double announcements. Choose one announcement mechanism (focus-to-summary is the most reliable) and let the per-field associations handle discovery.

Some patterns use a `role="status"` or `aria-live="polite"` region to announce "Form submitted with 2 errors" as a softer announcement. This can complement the summary but should not replace it — live region announcements are queued and may be delayed or missed if the user is actively navigating.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Form
    participant SR as Screen Reader
    U->>F: Submit form
    F->>F: Run validation
    F->>F: Set aria-invalid on failing fields
    F->>F: Build error summary with links
    F->>F: Call focus() on summary
    F->>SR: Focus moves to summary
    SR->>U: Announce summary heading and error list
    U->>F: Activate link to first error field
    F->>SR: Focus moves to field
    SR->>U: Announce label, invalid, error message
    U->>F: Correct value, leave field
    F->>F: Remove aria-invalid, remove error id from aria-describedby
```

*Focus-to-summary plus per-field association gives the user both the big picture and the specific fix, without doubling up on announcements.*

---

### Validation timing: a deliberate tradeoff

When to validate is a design decision with accessibility implications.

**On-submit** is the most predictable and least noisy strategy. The user fills out the form at their own pace with no interruptions. On submit, you validate everything, build the error summary, associate errors to fields, set `aria-invalid`, and focus the summary. The tradeoff is that errors surface only after the full attempt. For short forms this is ideal. For long forms, a user might correct many fields before reaching a problem near the top.

**On-blur (when leaving a field)** provides early feedback — the user finishes a field, moves to the next, and immediately learns if there's a problem. The accessibility concern is premature interruption: a user who tabs through the form once to get oriented before filling it in will trigger a cascade of "required" errors. The rule of thumb is to validate on blur only if the field has been interacted with (touched) and only after the user leaves it — never while they're still typing in it for the first time. When a field fails on blur, the error message appears and is associated via `aria-describedby`, so when the user tabs back it will be announced.

**Live/async validation** is needed for things like username availability checks. Use `aria-live="polite"` on the message container so the result is announced without interrupting whatever the user is currently doing. Keep the message brief ("Username available" / "Username taken — try another"). Don't announce on every keystroke — debounce to avoid a barrage of announcements.

A pragmatic approach: default to on-submit for most forms. Add on-blur for fields with known tricky formats (passwords, phone numbers) after the user has interacted and left. Add async live regions only where server-side uniqueness checks are required.

```mermaid
flowchart TD
    A["Choosing validation timing"] --> B{"Field has a known tricky format?<br/>(password, phone)"}
    B -->|Yes, and user has left the field| C["On-blur: validate after<br/>the field is touched and left"]
    B -->|No| D["On-submit: validate everything,<br/>build summary, focus it"]
    C --> E{"Needs a server-side check?<br/>(username availability)"}
    D --> E
    E -->|Yes| F["Add async live region,<br/>aria-live polite, debounced"]
    E -->|No| G["Done"]
```

*Timing is layered, not chosen once: on-submit is the default, on-blur is added selectively, live regions only where a server round-trip is unavoidable.*

---

## The workflow (copy this)

Follow these steps in order for every form you build or audit:

**Step 1 — Label every field**
- Does every `<input>`, `<select>`, and `<textarea>` have an explicit `<label>` with a matching `for`/`id` pair, or a wrapping label?
- Remove any placeholder-as-label instances. Move that text to a real label.
- Verify with browser DevTools: inspect the element, look at the Accessibility panel. Does "Name" show the label text? If it's blank, the label is missing.

**Step 2 — Group related fields**
- Identify radio groups, checkbox groups, and any compound fields (address, card expiry/CVV, date split into day/month/year).
- Wrap each group in `<fieldset>`, place `<legend>` as the first child.
- The legend text should read naturally as a question or label for the group.

**Step 3 — Attach descriptions and hints**
- For every field with format requirements, length limits, or contextual notes: create a visible paragraph with an `id`, put the instruction text in it, add that `id` to the field's `aria-describedby`.
- Double-check that hint elements are not hidden with `display: none` or `visibility: hidden` — they must be in the accessibility tree to be referenced.

**Step 4 — Set correct type, inputmode, and autocomplete**
- Review each field's `type`. Is it the most semantically specific correct type?
- Add `inputmode` where `type="text"` is used for numeric or tel-style data.
- Add `autocomplete` tokens for all personal-information fields.
- Mark required fields with `required` attribute and visible text.

**Step 5 — Wire up validation**
- Choose your timing strategy (on-submit recommended as the default).
- When validation fails:
  - Set `aria-invalid="true"` on each failing field.
  - Create or reveal the error message element for each field; give it an `id`.
  - Add the error `id` to that field's `aria-describedby` (alongside any existing hint id).
  - Build the error summary: heading + list of links, one per error, each link pointing to `#field-id`.
  - Add `tabindex="-1"` to the summary container.
  - Call `.focus()` on the summary container.
- When the user corrects a field and it passes:
  - Remove `aria-invalid` (or set to `false`).
  - Hide or remove the error message element.
  - Remove the error `id` from `aria-describedby`.

**Step 6 — Test by ear**
- Tab through the form with a keyboard only: does every field get labeled? Does the hint announce?
- Submit the form with errors: does focus move to the summary? Does the screen reader read the summary heading and list?
- Tab to a failing field: does it announce "invalid" and then the error message?
- Correct the field, move off it: does `aria-invalid` clear? Is the error gone from the announcement?
- Correct all errors and submit: does focus move appropriately (to a success message, or the next page's logical first element)?

---

## Produce the artifact

Copy this checklist and fill it in for your form. One row per field or group.

```
# Form Accessibility Checklist

Form name / URL: _______________
Date audited: _______________
Tester: _______________

## Field Inventory

| Field / Group | Label method | Label visible? | Description (aria-describedby)? | type | inputmode | autocomplete | required marked? |
|---|---|---|---|---|---|---|---|
| Email | label[for] | Yes | hint: #email-hint | email | — | email | required attr + text |
| Password | label[for] | Yes | hint: #pw-hint | password | — | new-password | required attr + text |
| [Receipt method] | fieldset/legend | Yes | — | radio | — | — | not required |
| Street address | label[for] | Yes | — | text | — | address-line1 | required attr + text |
| ... | | | | | | | |

## Error Handling Audit

| Field | aria-invalid set on failure? | Error msg has id? | Error id in aria-describedby? | aria-invalid cleared on fix? |
|---|---|---|---|---|
| Email | Yes | Yes (#email-error) | Yes | Yes |
| Password | Yes | Yes (#pw-error) | Yes | Yes |
| ... | | | | |

## Error Summary

- [ ] Summary container exists with tabindex="-1"
- [ ] Summary receives focus on failed submit
- [ ] Summary heading describes count of errors
- [ ] Each error is a link pointing to #field-id
- [ ] Summary appears at top of form / before fields

## Validation Timing

Strategy chosen: [ ] On-submit  [ ] On-blur (touched fields only)  [ ] Async live region
Rationale: _______________

## Announcement Check (manual, with screen reader)

- [ ] Focused field announces label
- [ ] Focused field announces hint (description)
- [ ] After failed submit: focus lands on summary, summary is read
- [ ] Tabbing to invalid field: "invalid" announced, then error text
- [ ] Fixing field removes invalid state and error from announcement
- [ ] Successful submit: focus moves to confirmation / next meaningful element

## Outstanding Issues

| Issue | Field | Severity | Fix |
|---|---|---|---|
| | | | |
```

---

## Pitfalls

**Pitfall 1: Placeholder as label**
The tell: the input has `placeholder="Email address"` and no `<label>`. In DevTools Accessibility panel, the Name field is empty or shows the placeholder value. The placeholder disappears as soon as the user starts typing.
Fix: Add a real `<label>` element. If design forbids a visible label (rare — push back), use `aria-label` as a last resort, but document why a visible label was ruled out.

**Pitfall 2: Error only as color or outline**
The tell: on failed submit, the field gets a red border or red background. No text changes. No `aria-invalid`. No error message appears.
Fix: Add `aria-invalid="true"`, display an error message element, associate it with `aria-describedby`. The red outline can stay — it's useful — but it cannot be the only signal.

**Pitfall 3: Error text exists but is not associated**
The tell: an error message paragraph appears near the field and is visible, but it has no `id`, and `aria-describedby` is absent or unchanged. The error is visually obvious but inert in the accessibility tree.
Fix: Give the error element an `id`. Add (or append) that `id` to the field's `aria-describedby` value. Don't just replace the hint `id` — combine them: `aria-describedby="email-hint email-error"`.

**Pitfall 4: Focus left in place after submit with no announcement**
The tell: the form fails validation, but focus stays on the submit button (or wherever it was) and nothing is announced. The user presses Enter again, the form fails again, silence again.
Fix: After detecting errors, build the summary, reveal it, and call `.focus()` on the summary container. This is the moment the screen reader delivers the news. Without this step, the user is stranded.

**Pitfall 5: Disabled submit button with no explanation**
The tell: the submit button is `disabled` until all required fields have values. A keyboard user tabs to it, hears "Submit, button, dimmed" and doesn't know why it's not activating.
Fix: Don't disable the submit button as a validation gate — this pattern is widely considered problematic for AT. Instead, allow submission and surface errors on submit. If you must disable it, use `aria-disabled="true"` instead of the `disabled` attribute (which removes the element from the tab order), and add an `aria-describedby` or adjacent text explaining the condition ("Complete all required fields to continue").

**Pitfall 6: Field value cleared on error**
The tell: the user types a phone number in a subtly wrong format, submits, gets an error — and the field is now empty. They have to retype the whole value.
Fix: Never clear field values on validation failure. Preserve whatever the user entered. Display the error alongside the field content so they can correct rather than re-enter. This is a basic usability issue for everyone but is especially punishing for users with motor difficulties or who type slowly.

**Pitfall 7: Over-eager on-keystroke validation**
The tell: the user types the first character of their email address and immediately hears "invalid email address." The field is flagged before they've had a chance to finish.
Fix: Never validate while the user is actively typing in a field for the first time. Validate on blur (when they leave), not on input. If you do validate on blur, check that the field has been touched and is not still in its initial empty state — don't flag an empty required field the moment it loses focus before the user has interacted with it at all.

---

## Terms used

- **Accessible name** — The text string that identifies a control to assistive technology, computed by the browser from the label, `aria-label`, `aria-labelledby`, or fallback mechanisms. Announced when the control receives focus.

- **Accessible description** — Secondary text that provides additional context about a control, sourced from `aria-describedby` (or `title` as a last resort). Announced after the name and role, depending on AT verbosity settings.

- **`aria-describedby`** — An ARIA attribute whose value is a space-separated list of `id`s; the browser concatenates the text content of those elements and uses it as the control's accessible description.

- **`aria-invalid`** — An ARIA state attribute. When set to `true`, it signals that the current value of the control does not conform to expected format or constraints. Screen readers announce this state as "invalid" when the field is focused.

- **Assistive technology (AT)** — Software or hardware that adapts a computer interface for users with disabilities: screen readers, switch access, eye-tracking, voice control software, refreshable Braille displays.

- **`autocomplete` tokens** — Standardized string values for the HTML `autocomplete` attribute that programmatically identify the purpose of an input (for example `email`, `postal-code`, `new-password`). Required by WCAG 1.3.5 for inputs collecting personal information.

- **Error summary** — A block, typically injected at the top of the form on failed submission, that lists all validation errors as links pointing to the specific fields, allowing screen-reader users to understand what failed and navigate directly to each problem.

- **`fieldset` / `legend`** — Native HTML elements that group related form controls (`<fieldset>`) and provide the group's label (`<legend>`). Screen readers announce the legend as context when entering the group.

- **`inputmode`** — An attribute that hints to mobile browsers which soft keyboard to display, without changing the input's semantic type. Values include `numeric`, `decimal`, `tel`, `email`, `url`, `text`, `none`.

- **Label** — A `<label>` element explicitly associated with a form control via a `for`/`id` pair, or implicitly by wrapping the control. Sets the control's accessible name and increases the clickable target area.

- **Live region** — An element with `aria-live="polite"` or `aria-live="assertive"` (or a role that carries live region semantics such as `role="status"` or `role="alert"`). The browser watches it for DOM changes and instructs screen readers to announce new content, either when the user is idle (polite) or immediately (assertive).

- **Placeholder** — The `placeholder` attribute provides sample or hint text inside an input that disappears when the user types. It is not a substitute for a `<label>` — it has low contrast by default, disappears during entry, and is not reliably exposed as the accessible name.

- **Programmatically determinable purpose** — The WCAG concept (Success Criterion 1.3.5) that an interface must express the purpose of certain inputs in a machine-readable way (via `autocomplete` tokens), not just visually.

- **`role="alert"`** — A live region role with assertive semantics. Content injected into an element with this role is announced immediately by most screen readers. Use sparingly — assertive announcements interrupt whatever the user is currently hearing.

- **Screen reader** — Software that reads the accessibility tree aloud (or sends it to a Braille display), enabling blind and low-vision users to navigate and interact with digital interfaces. Common examples: NVDA and JAWS on Windows, VoiceOver on macOS/iOS, TalkBack on Android.

- **`tabindex="-1"`** — A value that makes an element focusable programmatically (via JavaScript `.focus()`) without inserting it into the keyboard tab order. Useful for error summary containers that should receive focus on demand but not be tab stops during normal navigation.

- **Validation timing** — The strategy for when form validation runs: on submit (after the user attempts to send the form), on blur (when leaving a field), or live/async (while typing or after server-side checks). Each has different accessibility tradeoffs.

- **WCAG** — Web Content Accessibility Guidelines: the internationally recognized standard (developed by the W3C) that defines testable success criteria for accessible web content, organized into conformance levels A, AA, and AAA. AA is the common legal and contractual target.

---

## Going deeper

**Read:**
- The WAI-ARIA Authoring Practices Guide (APG) on form patterns — the same organization that maintains the ARIA spec publishes canonical patterns for form error handling, grouped inputs, and error summaries.
- WCAG Success Criteria 1.3.1 (Info and Relationships), 1.3.5 (Identify Input Purpose), 3.3.1 (Error Identification), 3.3.2 (Labels or Instructions), 3.3.3 (Error Suggestion) — read the Understanding documents, not just the criteria text.
- The GOV.UK Design System's form and error-message components are a well-documented, battle-tested reference implementation for accessible government forms.

**Practice:**
- Take a real production form (checkout flow, signup page, contact form). Run it through DevTools Accessibility inspector and tabulate: which fields have no associated label? Which have floating hints with no `aria-describedby`? Submit it with empty required fields — what happens to focus? What does a screen reader hear?
- Build a minimal form from scratch: one text field, one radio group, one checkbox group, a submit button. Wire up on-submit validation: error summary with focus management, per-field `aria-invalid` and error association. Test with VoiceOver (macOS/iOS, free) or NVDA (Windows, free).
- Audit three different validation timing strategies on the same form and compare what a screen-reader user experiences at each stage.

**Bridge to Rung 7:** The form patterns in this lesson depend on native HTML elements — `<input>`, `<select>`, `<fieldset>` — which the browser understands natively and exposes to the accessibility tree without additional ARIA. The next leap is building interactive widgets the platform never gave you: dialogs that trap focus and return it on close, tab panels that respond to arrow keys, comboboxes that filter a dropdown list, menus with keyboard navigation. For these, the browser has no native element. You own the semantics entirely via ARIA roles and states, and you own focus management entirely via JavaScript. Rung 7 teaches you the patterns, the keyboard contracts, and the discipline of not losing the user's place.
