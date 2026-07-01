# Form error announcement

> Forms are the primary way users accomplish goals on the web — and validation errors are invisible to screen-reader users unless you wire the right ARIA attributes to the right elements.

## Intuition

Picture a sighted user and a blind user filling out the same form. The sighted user sees the red border, the error icon, the red text under the field — all at a glance. The blind user hears only what their screen reader (AT, or Assistive Technology) reads aloud. If you haven't connected the error text to the input with code, the AT is silent. The user has no idea what went wrong, or even that something did.

The fix isn't visual redesign. It's a handful of ARIA attributes that wire the parts the browser already renders to the AT's reading order.

## What's actually happening

A screen reader doesn't see your CSS. It reads the **accessibility tree** — a structured representation of the DOM that browsers build from semantic HTML and ARIA attributes. To make a form error accessible, you need four pieces to work together:

**1. Label association** — `<label htmlFor="x">` paired with `<input id="x">` links the label text to the control. When the input receives focus, the AT reads the label. A `<div>` or `<span>` used as a label creates no such link; the AT reads nothing.

**2. `aria-required`** — tells the AT this field must be filled. The AT announces "required" when the user focuses the field, so they know before they skip past it.

**3. `aria-invalid="true"`** — signals that the current value is invalid. Set this only after the user has attempted to submit or blur the field — setting it on load is noisy and unhelpful. The AT announces "invalid entry" when the user re-focuses the field.

**4. `aria-describedby="error-id"`** — points to one or more elements whose text will be read *after* the label when the field is focused. Set it to the `id` of the error paragraph. Now when the user tabs back to the invalid field, they hear: "Full name, required, invalid entry. Full name is required." — the label, the states, and the error text, in order.

**`role="alert"`** on the error paragraph gives you an extra guarantee: as soon as the element appears in the DOM, the AT interrupts and reads it immediately — no need for the user to re-focus. This catches on-submit error injection.

**`role="status"` + `aria-live="polite"`** on a container lets you announce overall form status (success, general errors) without moving focus. `polite` waits for the user to finish what they're doing; `assertive` interrupts — use `assertive` only for time-critical emergencies.

## Walkthrough

The PoC renders two versions of the same sign-up form, switchable at the top. Submit either form empty to trigger validation.

**Accessible form:**
- Every `<input>` has an `id` and a paired `<label htmlFor>` — the AT reads the label on focus.
- Every required field has `aria-required={true}`.
- After submit, fields with errors gain `aria-invalid={true}` and `aria-describedby` pointing to their error paragraph.
- Each error paragraph has `role="alert"` — the AT reads the error text the moment it appears.
- A `<div role="status" aria-live="polite" className="sr-only">` holds an overall status message ("Form has errors…" or "Account created!") that the AT reads politely without disrupting the user.
- The password toggle button has `aria-label="Show password"` / `"Hide password"` so the icon-only button isn't a mystery to AT users.

**Inaccessible form:**
- Labels are `<div>` elements — no `htmlFor`, no `id` on inputs — the AT cannot associate them.
- No `aria-required`, `aria-invalid`, or `aria-describedby` anywhere.
- Errors are plain `<span>` elements with no `role` — never announced.
- No live region — submit result is silent to AT.
- Password toggle has no `aria-label` — the AT announces "button" and nothing else.

The **ARIA attribute diff table** on the right updates live to show which attributes are present or absent in the current mode.

To hear the real difference: enable VoiceOver (macOS: `Cmd+F5`) or NVDA (Windows: `Ctrl+Alt+N`), tab into the form, submit it empty, and listen. In accessible mode, each error is announced as you tab back to the field. In inaccessible mode, the AT is silent after validation — a sighted user and a blind user have a completely different experience.

## Tools

- **`<label htmlFor>`** — the single most impactful change in form accessibility; use it on every input, select, and textarea.
- **`aria-required`** — signals required state to AT without visual-only asterisks; pair with an `aria-hidden` visual asterisk to avoid redundancy.
- **`aria-invalid`** — marks a field as failing validation; set it only after the user has interacted or submitted, not on initial load.
- **`aria-describedby`** — links supplementary text (error, hint, character count) to a field; the AT reads it after the label and role.
- **`role="alert"`** — causes the AT to announce an element's text immediately when it appears; use for error messages injected after submission or async validation.
- **`aria-live="polite"` / `role="status"`** — announces non-urgent updates (success messages, status) without moving focus; prefer `polite` over `assertive` for forms.
- **`aria-label` on icon buttons** — any button whose visible content is an icon alone needs an `aria-label`; otherwise AT reads only "button".
- **React `useId()`** — generates stable, unique IDs for label/input pairing in components that may render multiple times; avoids manual id collisions.
- **axe DevTools (browser extension)** — automated accessibility scanner; run it after adding validation to catch missing labels, ARIA mismatches, and contrast issues without a screen reader.
- **Chrome DevTools → Accessibility panel** — inspect the live accessibility tree for a selected element; shows computed label, role, description, and ARIA state exactly as AT sees them.
- **VoiceOver (macOS, built-in)** — enable with `Cmd+F5`; use `Tab` to move between form controls and hear how errors are announced; the gold standard for Safari + macOS.
- **NVDA (Windows, free)** — the most common screen reader on Windows; test in Firefox or Chrome to cover the majority of AT users.
- **Lighthouse (DevTools → Lighthouse tab)** — runs an accessibility audit and scores label, ARIA, and contrast issues; fast first-pass before manual testing.
