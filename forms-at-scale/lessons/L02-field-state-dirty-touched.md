# Field State Beyond the Value
> A field is more than its value — dirty, touched, and focused are the metadata that tell your form when to speak.

**Tier:** 2/10 - Field State Beyond the Value | **Lesson handle:** `field-state-dirty-touched`

## Intuition

Picture a hotel front desk. The value in the field is the guest's name on the reservation — the thing you actually care about. But the desk clerk also needs to know: has this reservation been *changed* since it was made? Has the guest actually *checked in* (visited the counter) or are they still en route? Are they standing at the desk *right now*?

Those three questions have nothing to do with the name itself. They're metadata about the guest's relationship to the reservation over time. A form field has the exact same shadow data: **dirty** (has the value changed from what it started as), **touched** (has the user visited this field and left it), and **focused** (is the user in it right now). None of these are the value. All three exist to answer one downstream question: *when should the form talk to the user?*

Lesson 1 gave you a field that faithfully mirrors state — `value` in, `onChange` out. That's necessary but insultingly incomplete. A field that only tracks its value can't tell you whether an empty email box represents "user hasn't gotten there yet" (fine, say nothing) or "user typed something, deleted it, and left" (not fine, say something). Without dirty/touched/focused, you're flying blind on *when* to speak — which is exactly the problem lesson 3 (validation timing) needs solved first.

## What's actually happening

Every controlled field, in addition to its `value`, needs a small state machine tracking its history:

- **`dirty`** — has the current value diverged from the field's *initial* value? Not "is it non-empty" — a field that starts pre-filled with `"Ben"` and gets edited to `"Bee"` is dirty; a field that starts empty and stays empty is not. Dirty is a **comparison against a baseline**, not a property of the current value alone. This is why you must capture and retain `initialValue` somewhere stable — it's the yardstick every future value gets measured against.

- **`touched`** — has the user visited this field and left it (a blur event), at least once, ever? Touched is a **one-way ratchet**: `false → true` on first blur, and it should almost never go back to `false` (the exception: an explicit form reset). Touched answers "has this field had its chance to be judged yet" — it's the classic gate for "don't show a required-field error before the user has even looked at the field."

- **`focused`** — is the user's cursor/selection in this field *right now*? Unlike dirty and touched, focused is **transient and reversible** — it flips on `onFocus`, off on `onBlur`, constantly, for the whole lifetime of the form. It answers a different question than the other two: not "has this happened" but "is this happening."

These three are orthogonal — you need all three because they answer different questions, and conflating them is the most common bug in field-state code:

| Question you're asking | Field state that answers it | Wrong state that people reach for |
|---|---|---|
| "Should I dim/hide this field's error right now?" | `focused` | `touched` (error flickers as you type) |
| "Has the user had a chance to fill this in?" | `touched` | `value !== ''` (fails on legitimately-empty optional fields) |
| "Should autosave fire / is there unsaved work?" | `dirty` | `touched` (marks fields dirty that were only glanced at) |
| "Should I warn before navigating away?" | `dirty` (any field) | `touched` (touching isn't changing) |
| "Should the submit button be enabled?" | `dirty` (form-level, for edit forms) | usually not `touched` at all |

The event wiring that produces this state is a fixed, memorizable pattern:

```mermaid
sequenceDiagram
    participant U as User
    participant F as Field
    participant S as State

    U->>F: click into field
    F->>S: onFocus → focused = true
    U->>F: types characters
    F->>S: onChange → value = newValue
    S->>S: dirty = (value !== initialValue)
    U->>F: clicks/tabs away
    F->>S: onBlur → focused = false
    F->>S: onBlur → touched = true (ratchet, stays true)
```
**Focus toggles freely, touched only ever flips on and stays on, dirty is recomputed against the original value on every change.**

Three different lifetimes, three different update rules. `focused` is a light switch. `touched` is a switch with the "on" position glued down. `dirty` isn't a switch at all — it's a live comparison, recomputed on every keystroke against a fixed reference point.

> **Common misconception:** "A field with a non-empty value is dirty, and an empty field is clean." False in both directions. A field pre-populated with `"jane@example.com"` (edit form, loaded from the server) that the user never touches is non-empty but **not dirty** — nothing changed. A required field that starts empty, gets a value typed in, then gets fully deleted again is empty but **is dirty** — the user did act on it, even though the net result looks like the untouched state. Dirty must always be `currentValue !== initialValue`, never a truthiness check on the current value alone.

> **Common misconception:** "Touched means the user typed something." No — touched means the user *left* the field, typed or not. A user who tabs through a field without typing has touched it (and if it's required, that's exactly the moment you're allowed to show the "required" error). Touched is about visiting, not editing — that's what `dirty` is for.

## The workflow (copy this)

This is the sequence to build field-state tracking into any form, from a single input to a full library-backed form:

1. **Capture the initial value once, and freeze it.** On mount (or on data load for edit forms), store `initialValue` in state that does *not* get overwritten by subsequent edits — usually a `ref` or a value set exactly once. This is your dirty-comparison baseline for the field's entire lifetime (until an explicit reset, which re-freezes a new baseline).
2. **Wire `onFocus` to set `focused = true`.** Trivial, but don't skip it even if you don't use it yet — lesson 3 and 7 both need it.
3. **Wire `onChange` to update `value` and recompute `dirty` in the same update.** Don't store `dirty` as a separately-set boolean flipped once — recompute it every time as `value !== initialValue` (or a deep-equal for object/array values). This makes "undo back to original" correctly un-dirty the field for free.
4. **Wire `onBlur` to set `focused = false` AND `touched = true`.** Both happen on blur, but they're two different assignments with two different futures — don't merge them into one boolean.
5. **Never let `touched` be set back to `false` except on an explicit, whole-form reset.** If you find yourself resetting `touched` on every re-render or on value change, you've built an accidental alias for `focused` and lost the "has this ever been visited" signal.
6. **Roll field-level dirty up into form-level dirty** as `Object.values(fields).some(f => f.dirty)`. This single boolean is what drives navigation guards (lesson 8) and enabling a "Save" button on an edit form.
7. **Keep this state next to the value, not instead of it.** The shape per field is `{ value, initialValue, dirty, touched, focused }` — five things, one object, not five sibling variables scattered through the component.

```mermaid
stateDiagram-v2
    [*] --> Pristine: mount, initialValue captured
    Pristine --> Focused: onFocus
    Focused --> Editing: onChange (value diverges)
    Editing --> Focused: onChange (value matches initialValue again)
    Focused --> Touched: onBlur (still equals initial)
    Editing --> DirtyTouched: onBlur
    Touched --> Focused: onFocus (re-visit)
    DirtyTouched --> Focused: onFocus (re-visit)
    DirtyTouched --> Touched: onChange back to initialValue, then onBlur
```
**`touched` only accumulates going right/down through this diagram — there is no arrow back to Pristine short of a form reset.**

## Produce the artifact

Build a single reusable `useField` hook (or the equivalent in your framework of choice) that any input can plug into, and prove it with one email field. This is deliberately small — the point is the state machine, not a component library.

```tsx
import { useRef, useState, useCallback } from "react";

interface FieldState<T> {
  value: T;
  dirty: boolean;
  touched: boolean;
  focused: boolean;
}

function useField<T>(initialValue: T) {
  // Frozen baseline: captured once, never overwritten by edits.
  const initialRef = useRef(initialValue);

  const [value, setValue] = useState(initialValue);
  const [touched, setTouched] = useState(false);
  const [focused, setFocused] = useState(false);

  // Dirty is *always* recomputed, never stored as an independent flag.
  const dirty = value !== initialRef.current;

  const onChange = useCallback((next: T) => setValue(next), []);
  const onFocus = useCallback(() => setFocused(true), []);
  const onBlur = useCallback(() => {
    setFocused(false);
    setTouched(true); // one-way ratchet — never set back to false here
  }, []);

  const reset = useCallback((next: T = initialRef.current) => {
    initialRef.current = next;
    setValue(next);
    setTouched(false); // the ONLY place touched goes back to false
  }, []);

  const state: FieldState<T> = { value, dirty, touched, focused };
  return { ...state, onChange, onFocus, onBlur, reset };
}

// --- usage: one email field, proving all three signals independently ---
function EmailField({ initialValue = "" }: { initialValue?: string }) {
  const field = useField(initialValue);

  return (
    <div>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={field.value}
        onChange={(e) => field.onChange(e.target.value)}
        onFocus={field.onFocus}
        onBlur={field.onBlur}
      />
      {/* Show "required" only once the user has left the field — not while typing. */}
      {field.touched && !field.focused && field.value === "" && (
        <p role="alert">Email is required.</p>
      )}
      {/* Debug strip — delete in production, but useful while building this rung. */}
      <small>
        dirty: {String(field.dirty)} · touched: {String(field.touched)} · focused:{" "}
        {String(field.focused)}
      </small>
    </div>
  );
}
```

Verify it by hand against these five cases before moving on — each one isolates a signal the naive version gets wrong:

1. Load with `initialValue="jane@example.com"`, don't touch it → `dirty: false, touched: false`.
2. Click in, click out without typing → `dirty: false, touched: true`. (Required-error should NOT show, because the loaded value wasn't empty.)
3. Load empty, click in, type `"j"`, delete it back to `""`, click out → `dirty: true, touched: true`, value is `""`. This is the case naive "dirty = non-empty" implementations get wrong.
4. While focused and typing an invalid value, confirm no error renders (guarded by `focused` in the example's `!field.focused` clause) — error should only appear after blur.
5. Call `reset()` → `dirty: false, touched: false`, and a fresh `initialRef` baseline for anything typed after.

## Pitfalls

- **Storing `dirty` as an independently-toggled boolean instead of a live comparison.** The moment you write `setDirty(true)` inside `onChange` and never reconsider it, you've built a field that can never become clean again even if the user restores the original value. Always recompute from `value !== initialValue`.
- **Comparing dirty by reference for objects/arrays.** `{a:1} !== {a:1}` in JS even when "equal." If your field value is structured (a date range, a multi-select array), use a deep-equal comparison or a stable serialization (`JSON.stringify`, with key-order caveats) for the dirty check.
- **Resetting `touched` on every value change.** This silently turns `touched` into a second `focused` and destroys the "has this field ever been judged" signal that lesson 3 needs to decide when errors are allowed to first appear.
- **Using `touched` for autosave triggers.** Autosave should key off `dirty` (something actually changed) not `touched` (something was merely visited). A user tabbing through 40 fields without typing shouldn't fire 40 autosave writes.
- **Forgetting to re-freeze `initialValue` after a successful save.** If a form saves and then the user keeps editing, and you don't call `reset(savedValue)` after the save resolves, the field will forever compare against the pre-save baseline and stay dirty even though the server now has the current value.
- **Conflating "empty" with "clean" for pre-filled edit forms.** A required field that loads with a real value and gets blurred without edits is `touched: true, dirty: false` — showing a "required" error here is a bug; there IS a value, it's just unmodified.
- **Computing focus state from `document.activeElement` instead of the events.** It works until a re-render, a portal, or a custom input component breaks the DOM assumption. `onFocus`/`onBlur` handlers on the element you control are the reliable source.

## Terms used

- **Dirty** — the current value of a field differs from its captured initial value. A comparison, not a stored fact; must be recomputed on every value change.
- **Touched** — the user has visited (focused) and left (blurred) the field at least once. A one-way ratchet that only resets on an explicit form reset.
- **Focused** — the field currently has input focus. Transient, toggles on every focus/blur pair, does not accumulate history.
- **Pristine** — the state before any interaction: not dirty, not touched. The default a field starts in and the state a reset returns it to.
- **Baseline / initial value** — the frozen reference value a field's dirty check compares against; captured once per "session" of the field (mount, or last successful save/reset).
- **Ratchet** — a value that can move in one direction only without an explicit reset action; the mental model for how `touched` should behave.
- **Form-level dirty** — the OR of all field-level dirty flags; drives navigation-away guards and enable/disable state on save actions for edit forms.

## Going deeper

- **React Hook Form's `formState`** exposes `dirtyFields`, `touchedFields`, and `isDirty` as first-class, performance-optimized outputs of exactly this model — worth reading its docs once you've hand-rolled the hook above, to see the same three signals in a production library's API surface.
- **Formik's `meta` object** (from `useField`) exposes `touched`, `value`, and `error` per field with the same semantics described here — a second reference implementation of the identical mental model, useful for confirming this isn't one library's idiosyncratic choice but a convergent pattern.
- **The HTML `:user-invalid` and `:user-valid` CSS pseudo-classes** are the browser platform's own attempt at "touched + invalid" as a native selector, without JavaScript — worth a look to see how much of this state machine the platform is starting to absorb natively, and where it still falls short (no equivalent for `dirty` distinct from `touched`, no cross-field awareness).
- **Redux Form's history-heavy dirty tracking** (an older, now largely superseded library) is worth a brief look specifically as a cautionary tale — it computed dirty by diffing entire form snapshots on every action, which is instructive for understanding *why* the field-local, ref-based comparison in this lesson's artifact is the leaner design.

## Check yourself

<details>
<summary>1. A form loads an edit page with a `bio` field pre-filled from the server. The user clicks into `bio`, reads it, and clicks away without typing anything. What are `dirty`, `touched`, and `focused` immediately after?</summary>

`dirty: false` (value never changed from the loaded initial value), `touched: true` (they visited and left via blur), `focused: false` (they left). This is the case that trips up "dirty = has been touched" implementations.
</details>

<details>
<summary>2. Why must `dirty` be recomputed on every change rather than set once to `true` the first time the value changes?</summary>

Because the user might edit a value and then edit it back to the original — e.g., type a typo fix and then undo it. If `dirty` were a one-way flag like `touched`, the field would incorrectly stay "changed" forever, breaking navigation-guard prompts, save-button enablement, and any UI that says "no unsaved changes."
</details>

<details>
<summary>3. Why is `touched` a one-way ratchet, but `focused` is not, even though both are driven by focus/blur events?</summary>

They answer different questions. `focused` answers "is the user here right now," which is inherently transient — it must be able to flip back to true on a later visit. `touched` answers "has this field ever had its chance to be judged," a historical fact once true — reverting it to false on every re-focus would erase the signal that lets you gate first-error-display on "user has left at least once," and it would flicker validation UI in and out as focus moves around the form.
</details>

<details>
<summary>4. A 40-field form needs to warn the user before they navigate away if there's unsaved work. Which field-state signal should drive that warning, and why not the other two?</summary>

`dirty`, aggregated across all fields (form-level dirty = any field dirty). `touched` is wrong because merely visiting and leaving fields without changing them isn't unsaved work. `focused` is wrong because it says nothing about history — a field can be unfocused right now and still hold unsaved changes.
</details>

<details>
<summary>5. After a form successfully saves, what field-state operation must happen, and what breaks if you skip it?</summary>

The field's `initialValue` baseline must be re-frozen to the just-saved value (typically via the hook's `reset(savedValue)`, which also clears `touched` for that fresh session). Skip it and every field stays compared against the pre-save baseline forever — so the form reports `dirty: true` and the navigation-guard warning fires even though the server already has the current value.
</details>

## TL;DR

- A field's value alone can't tell you *when* to show an error or fire an autosave — you need dirty, touched, and focused as separate signals answering separate questions.
- **Dirty** = current value ≠ frozen initial value. Always recompute; never store as a one-way flag. Watch for reference-equality bugs on object/array values.
- **Touched** = has been focused-then-blurred at least once. A one-way ratchet — resets only on explicit form reset, never on re-render or on value change.
- **Focused** = has focus right now. Transient, toggles freely on every focus/blur pair, carries no history.
- Freeze `initialValue` once per "session" (mount, or after a successful save/reset) — it's the fixed yardstick dirty is measured against.
- Use `touched && !focused` to gate "user has left, and isn't currently mid-edit" before showing validation errors — the pattern lesson 3 builds directly on top of.
- Use `dirty` (not `touched`) to drive autosave triggers and navigation-away guards.
- Store all four values (`value`, plus dirty/touched/focused metadata) together per field, not scattered across separate state variables.
- A field-level hook (`useField`) that exposes this shape is the reusable unit every subsequent rung — schema validation, async fields, autosave, wizards — builds on top of.
