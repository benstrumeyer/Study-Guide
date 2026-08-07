# Accessible Errors and Focus
> An error a sighted mouse user notices instantly is invisible to a screen-reader user unless you wire the DOM to say so out loud.

**Tier:** 7/10 - Accessible Errors and Focus | **Lesson handle:** `accessible-errors-focus`

## Intuition

Picture your validation logic from Lesson 3 working perfectly: the rule fires, `errors.email` becomes `"Invalid email"`, and a red `<span>` appears under the field. For you, testing with your eyes and a mouse, the form works. Now close your eyes. Turn on a screen reader. Tab through the same form.

You land on the email input. The screen reader says "Email, edit text." Nothing about the red text a few pixels below. You type something invalid, tab away, and a message appears in the DOM — but nothing announces it, because inserting text into the page does not, by itself, make an screen reader say anything. You submit the form. Nothing visibly happens except your cursor is still sitting in the "Terms" checkbox at the bottom, and somewhere above, off-screen, three fields are red. A sighted user scrolls up and sees them. You have no idea anything is wrong.

This is not a hypothetical minority-case concern you can defer — it's the same validation state you already built, just consumed through a different channel. The wiring is almost entirely `id` attributes, `aria-*` attributes, and one `focus()` call at the right moment. The hard part was never available in Lessons 1-6; it's small, mechanical, and skipped constantly because it produces no visible difference on your own screen.

## What's actually happening

Assistive technology (a screen reader like NVDA, JAWS, or VoiceOver; a switch device; voice control software) does not see your form the way you do. It builds its own model of the page from the **accessibility tree** — a parallel structure derived from the DOM, where every element carries a role, a name, and a state. Your job is not to make errors *look* correct. It's to make sure that tree contains the same information your eyes get for free.

Four separate problems live under "accessible errors," and conflating them is the most common source of half-finished a11y work:

**1. Labeling.** Does the input have a programmatically associated name? A visual `<label>` sitting near an `<input>` means nothing to the accessibility tree unless it's linked via `htmlFor`/`id`, wraps the input, or the input has `aria-label`/`aria-labelledby`. Without that link, the screen reader announces "edit text" with no name at all — the field state from Lesson 2 (touched, dirty, focused) is irrelevant if the user doesn't know *which* field they're in.

**2. Marking invalidity.** Does the field itself announce that it's currently wrong? This is `aria-invalid="true"`, driven by the exact same boolean you already compute for the red border — `shouldShowError` from Lesson 3. There's no new state to invent; you're just also setting an attribute.

**3. Connecting the error text.** Does the field know *which* text on the page is its error message? A `<span>` under the input is meaningless to the accessibility tree unless the input's `aria-describedby` points at that span's `id`. This is the single most-skipped step, because it's the one with zero visual effect — the page looks identical with or without it.

**4. Announcing changes and moving focus.** When validation runs asynchronously (on blur, on submit, after a debounced server check), the DOM changes after the user has already moved on. Static attributes like `aria-invalid` are read when the screen reader visits the field, not when they change out from under it. You need one of two active mechanisms: a **live region** that announces on update no matter where focus is, or **moving focus** to the thing that needs attention — most importantly, to the first invalid field on a failed submit.

These four line up cleanly with the ARIA authoring pattern used across mature form libraries (Radix, React Aria, Headless UI's underlying primitives, and the plain-HTML pattern in the WAI-ARIA Authoring Practices Guide). None of it requires an accessibility framework. It requires discipline about `id`s.

```mermaid
flowchart TD
    A["User submits form"] --> B{"Validate all fields\n(Lesson 3/4 logic)"}
    B -- "all valid" --> C["Submit to server"]
    B -- "one or more invalid" --> D["Set aria-invalid=true\non each invalid field"]
    D --> E["Write error text into\nelement referenced by\naria-describedby"]
    E --> F["Update live region:\n'3 errors found'"]
    F --> G["focus() the FIRST\ninvalid field in DOM order"]
    G --> H["Screen reader announces:\nfield name, invalid,\nerror message — automatically"]
```
**A submit failure is a chain of DOM writes and one focus call — skip any link and the announcement breaks silently for AT users while looking fine to you.**

> **Common misconception:** "I added `role="alert"` to my error `<span>`, so it's accessible now." A `role="alert"` div only announces if the *content changes while it's already in the DOM and already has that role* — and even then, behavior varies by screen reader and browser, and it says nothing about *which field* the error belongs to. It does not label the field, does not set `aria-invalid`, and does not move focus. Live regions solve *one* of the four problems (announcement), not all of them. You still need `aria-describedby` for the field-to-message link and `aria-invalid` for the field's own state.

## The workflow (copy this)

The four problems map to four concrete wiring steps, done once per field and once per form.

**Step 1 — Every field gets three linked ids.** Give the input an `id`. Give the label a `htmlFor` pointing at it. Give the error message an `id` derived from the field name (e.g. `${name}-error`), and wire the input's `aria-describedby` to it *only when an error is currently shown* — otherwise point `aria-describedby` at a hint/description id if one exists, or omit it.

```tsx
function Field({ name, label, value, error, showError, onChange, onBlur, hint }) {
  const inputId = `${name}-field`;
  const errorId = `${name}-error`;
  const hintId = hint ? `${name}-hint` : undefined;

  // aria-describedby is a space-separated list — include hint AND error
  // when both exist, so AT users hear the hint even while the error shows.
  const describedBy = [hintId, showError ? errorId : undefined]
    .filter(Boolean)
    .join(" ") || undefined;

  return (
    <div>
      <label htmlFor={inputId}>{label}</label>
      {hint && <p id={hintId}>{hint}</p>}
      <input
        id={inputId}
        name={name}
        value={value}
        onChange={onChange}
        onBlur={onBlur}
        aria-invalid={showError ? "true" : undefined}
        aria-describedby={describedBy}
      />
      {showError && (
        <p id={errorId} role="alert">
          {error}
        </p>
      )}
    </div>
  );
}
```

Two details that are easy to get backwards:

- `aria-invalid` should be `"true"` or *absent*, not `"false"`. Some screen readers treat an explicit `aria-invalid="false"` as noteworthy state and announce it ("not invalid"), which is noise. Omit the attribute entirely when the field is valid.
- `showError` here is exactly the boolean from Lesson 3's timing logic (validate-late-then-eager). Accessibility wiring is not a second validation system — it consumes the one you already built.

**Step 2 — One live region for form-level announcements, mounted once.** Per-field `role="alert"` spans (as above) work for *that field's* error appearing while the user is still on the page and, in most screen readers, do get picked up because the element enters the DOM with the role already attached (a well-known quirk: mutating an *existing* `role="alert"` node's text is unreliable across engines; freshly *inserting* the node tends to work better). But for a form-level summary — "3 fields need attention" — use a dedicated, always-present live region so you're not depending on insertion timing:

```tsx
function LiveRegion({ message }) {
  return (
    <div aria-live="assertive" aria-atomic="true" className="sr-only">
      {message}
    </div>
  );
}
```

Render this once near the top of the form, and update `message` (e.g. `"3 errors found. Review the highlighted fields."`) when a submit fails. `aria-live="assertive"` interrupts; use it sparingly — only for submit-time summaries, not for every keystroke. Field-level errors that appear during typing should generally use `aria-live="polite"` (or nothing extra, since `aria-invalid`/`aria-describedby` already inform anyone who tabs there) so you aren't talking over the user constantly.

**Step 3 — Focus the first invalid field on failed submit.** This is the single highest-leverage line in the whole lesson. Without it, a screen-reader or keyboard-only user has no idea where to go next — they'd have to tab from the top of a 40-field form hoping to bump into the problem.

```tsx
function handleSubmit(values, validate) {
  const errors = validate(values);
  const errorFields = Object.keys(errors);

  if (errorFields.length > 0) {
    // DOM order, not object key order — a field declared last in your
    // schema but rendered first on screen must still be focused first.
    const firstInvalidEl = document.querySelector('[aria-invalid="true"]');
    firstInvalidEl?.focus();
    setLiveMessage(
      `${errorFields.length} ${errorFields.length === 1 ? "error" : "errors"} found. Review the highlighted fields.`
    );
    return;
  }

  submitToServer(values);
}
```

Querying `[aria-invalid="true"]` after the re-render (not walking your errors object) guarantees DOM order rather than schema or object-key order, which is what actually matters for "first" from a tab-order perspective. Run this after the DOM has updated — in React, that typically means inside a `useEffect` keyed off the error count, not synchronously inside the submit handler, since the `aria-invalid` attributes haven't painted yet at that point.

**Step 4 — Keyboard and structural checks that aren't ARIA but break the same users.** A field can be perfectly labeled and still be unusable if:
- It's a custom-built control (a date picker, a combobox, a tag input) that doesn't respond to `Tab`, `Enter`, `Escape`, and arrow keys the way a native element would. Prefer native `<input>`/`<select>` wherever the design allows; when you must build custom, follow the WAI-ARIA APG pattern for that widget rather than improvising.
- Error text is conveyed by color alone (a red border, no icon, no text) — this fails for low-vision and colorblind users even with perfect ARIA wiring, because ARIA describes *text content*, and there's no text describing "the border is red."
- Focus is trapped or lost — e.g., a field that re-renders and unmounts/remounts on every keystroke will drop focus each time, silently kicking a screen-reader user back to the top of the document.

## Produce the artifact

Take one non-trivial field group from your running form project (ideally the one with the most validation rules) and retrofit it fully:

1. Confirm the `<label htmlFor>` / `<input id>` pair is real by opening browser DevTools → Accessibility pane (Chrome/Edge) and checking the computed "Name" matches your label text exactly.
2. Add `aria-invalid` driven by your existing `showError` boolean — verify it flips to `"true"`/absent correctly by triggering and clearing the error.
3. Add the `aria-describedby` wiring (hint + error, space-joined), confirm the DevTools Accessibility pane shows a "Description" matching the error text when shown.
4. Add one form-level `aria-live="assertive"` region and wire it to update on failed submit with a count-based message.
5. Add the focus-first-invalid-field behavior on submit, confirmed by tabbing to a field, entering something invalid, and pressing submit — focus should land back on that field (or the first invalid one, if several).
6. Test the whole thing with a real screen reader for at least the one field group — Windows: NVDA (free); Mac: VoiceOver (built in, Cmd+F5). Reading it off the DevTools tree is not the same as hearing it; the two occasionally disagree.

Do not attempt to retrofit all 40 fields today — the goal is the *pattern*, proven once, that you now stamp onto every field going forward (and, ideally, extract into the shared `Field` component so new fields inherit it automatically instead of each author re-deriving it).

## Pitfalls

- **Setting `aria-invalid="false"` explicitly instead of omitting it.** Verbose, and some AT announces the negative state as if it were notable. Omit the attribute when valid.
- **Reusing one static error container id across fields.** If every field's error renders into `#form-error`, `aria-describedby` on field B silently points at field A's stale text once B's error hasn't fired yet, or worse, all fields describe the same box. Each field needs its own id-scoped message element.
- **Putting the error message in the DOM at all times, just visually hidden with CSS, and toggling a class.** This can work, but many implementations get `display: none` wrong (which *does* remove it from the accessibility tree, silently un-linking `aria-describedby` from anything) versus visually-hidden-but-present techniques. If you hide with `display: none` or `visibility: hidden`, the element — and your `aria-describedby` reference — effectively disappears for AT too. Conditionally rendering the element (as shown above) sidesteps this because when it's absent, you also omit the id from `aria-describedby`.
- **Moving focus to a hidden or off-screen element.** If the first invalid field is inside a collapsed accordion panel or off-screen wizard step (Lesson 9 territory), `focus()` on it does nothing useful, or is actively confusing since AT reports focus somewhere the sighted view doesn't show. Expand/navigate to the containing panel before focusing.
- **Assuming `role="alert"` alone announces reliably.** As covered above, it depends on whether the node is freshly inserted vs. mutated, and behavior isn't perfectly consistent across NVDA/JAWS/VoiceOver. A dedicated always-mounted live region for submit-level summaries is more predictable than relying on many small alert nodes.
- **Firing `aria-live="assertive"` on every keystroke.** This interrupts and talks over whatever the user is currently doing or hearing, and trains users to distrust the live region (or mute it). Reserve assertive announcements for submit-time summaries; let field-level state ride on `aria-invalid`/`aria-describedby`, which get read naturally when the user tabs there.
- **Testing only with a mouse and eyes.** The entire premise of this lesson is that visual correctness and accessibility correctness are orthogonal — you cannot verify one by inspecting the other. Budget real screen-reader passes, not just DevTools tree inspection.

## Terms used

- **Accessibility tree** — a parallel structure to the DOM, built by the browser, that assistive technology actually reads; every element in it has a computed role, name, and state.
- **`aria-invalid`** — boolean-ish attribute (`"true"` or omitted) marking a form field as currently failing validation.
- **`aria-describedby`** — attribute holding a space-separated list of element ids whose text content the browser exposes as the field's "description" (used for hints and error messages).
- **`aria-labelledby` / `htmlFor`** — mechanisms for programmatically associating visible label text with a form control, as opposed to visual proximity alone.
- **Live region (`aria-live`)** — a DOM region that, when its content changes, gets announced by AT even if focus isn't there; `"polite"` waits for a pause, `"assertive"` interrupts immediately.
- **`role="alert"`** — a shorthand that implies `aria-live="assertive"` plus `aria-atomic="true"`, but whose reliable announcement depends on the element being freshly inserted into the DOM rather than mutated in place.
- **Focus management** — deliberately moving keyboard/AT focus via `.focus()` in response to an event (like a failed submit), rather than leaving it wherever it happened to be.
- **WAI-ARIA Authoring Practices Guide (APG)** — the W3C reference of vetted interaction patterns (keyboard behavior, ARIA roles/states) for common custom widgets like comboboxes, date pickers, and dialogs.

## Going deeper

- The **WAI-ARIA Authoring Practices Guide** is the canonical reference for any custom widget (autocomplete, date picker, multi-select) — don't improvise keyboard behavior for those; the APG has a vetted pattern.
- Look at how a mature headless component library (React Aria, Radix Primitives) wires its `useField`/`Label`/`FieldError` primitives — they implement exactly the id-linking pattern in this lesson, generalized, and are worth reading as reference implementations even if you don't adopt the library.
- Screen reader behavior genuinely differs across NVDA, JAWS, and VoiceOver, especially around live regions and dynamically inserted alerts. If accessibility compliance matters for your project (legal requirement, enterprise contract, or just principle), budget testing time across more than one screen reader rather than trusting a single tool's behavior as representative.
- Automated tools (axe-core, Lighthouse's accessibility audit) will catch missing labels and some ARIA misuse, but they cannot catch "focus moved to a spot that doesn't make sense" or "the live region announced the wrong thing" — those require a human pass, ideally with a screen reader running.

## Check yourself

<details>
<summary>1. Why doesn't a `role="alert"` span solve the entire "accessible error" problem by itself?</summary>

It only handles announcement (problem 4), and even that unreliably depending on whether the node is freshly inserted vs. mutated. It does nothing for labeling the field (problem 1), marking the field itself as invalid via `aria-invalid` (problem 2), or linking the field to that specific message via `aria-describedby` (problem 3) — a screen-reader user tabbing to the field later would still hear only "edit text, invalid" or worse, nothing distinguishing, without the describedby link telling them what's wrong.
</details>

<details>
<summary>2. Why should `aria-invalid="false"` usually be omitted rather than explicitly set?</summary>

Some assistive tech treats the explicit `"false"` value as noteworthy state worth announcing ("not invalid"), which is noise for a field that was never touched or never had an error. Omitting the attribute entirely when valid avoids announcing anything extra.
</details>

<details>
<summary>3. On a failed submit, why query the DOM for `[aria-invalid="true"]` instead of just focusing `Object.keys(errors)[0]`?</summary>

Object/schema key order doesn't necessarily match visual/DOM order — a field declared last in your validation schema might render first on the page. Querying the DOM after re-render gives you the field that's actually first in tab order, which is what "first invalid field" needs to mean for a keyboard/AT user.
</details>

<details>
<summary>4. What's the practical difference between `aria-live="polite"` and `"assertive"`, and which should a field-level typing error use?</summary>

`"polite"` waits for a natural pause before announcing; `"assertive"` interrupts immediately. Field-level errors that can fire on every keystroke or blur should lean polite (or rely on the field's own `aria-invalid`/`aria-describedby`, read when the user tabs there) — using assertive for every keystroke talks over the user. Assertive is better reserved for submit-time summaries.
</details>

<details>
<summary>5. A field's error `<span>` is hidden with `display: none` when there's no error, and `aria-describedby` always points at its id. What breaks?</summary>

`display: none` removes the element from the accessibility tree entirely, so `aria-describedby` points at nothing the AT can read — the field silently loses its description even when an error is later shown, if the toggle only changes CSS and never actually re-renders/removes the reference. The safer pattern is conditionally rendering the element (and its id) so `aria-describedby` only ever references ids that are actually present and populated.
</details>

## TL;DR

- Screen readers read the **accessibility tree**, not your visual layout — a form that looks correct can be silently broken for AT users.
- Four separate problems, four separate fixes: **label** the field (`htmlFor`/`id`), **mark** it invalid (`aria-invalid="true"`, omit when valid), **connect** it to its error text (`aria-describedby` pointing at that error's `id`), and **announce/move focus** when state changes asynchronously.
- `aria-invalid` and `aria-describedby` are driven by the *same* `showError` boolean you already computed in Lesson 3 — this is wiring, not new validation logic.
- `role="alert"` and live regions solve announcement only, unreliably at that if you mutate rather than insert — don't mistake them for the whole solution.
- On failed submit, `focus()` the first invalid field found by DOM order (`document.querySelector('[aria-invalid="true"]')`), not by object/schema key order.
- Reserve `aria-live="assertive"` for submit-time summaries; per-keystroke errors should be quieter (polite, or nothing beyond the field's own attributes).
- Never hide the referenced error element with `display: none`/`visibility: hidden` while still pointing `aria-describedby` at it — conditionally render instead.
- Verify with a real screen reader (NVDA on Windows, VoiceOver on Mac), not just the DevTools Accessibility pane — the two occasionally disagree.
