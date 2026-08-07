# The Controlled Input
> A field's on-screen value is a projection of state — value in, onChange out — and every form bug you'll ever chase traces back to whether that projection is honest.

**Tier:** 1/10 - The Controlled Input | **Lesson handle:** `controlled-inputs`

## Intuition

Think of a text input as a tiny TV screen, not a whiteboard. A whiteboard holds its own marks — you write on it directly, and it remembers what you wrote until someone erases it. A TV screen shows you whatever signal is currently being fed to it. Change the channel (the state), and the picture changes. Try to draw on the screen with a marker and nothing happens to the actual broadcast — you've just smudged the glass.

An uncontrolled input is the whiteboard: the DOM node owns the text, and you only glance at it when you need to (usually on submit, via a ref). A controlled input is the TV: React (or whatever your framework is) owns a piece of state, and the input's `value` prop is wired directly to it. When the user types, the browser doesn't "just update the input" — it fires an `onChange` event, your code decides what the new state should be, and *then* the input re-renders to show that state back.

This sounds like a formality until you need the state for something else — validating on every keystroke, disabling a submit button until a field is non-empty, mirroring one field into another, or masking input as it's typed (auto-inserting dashes into a phone number). All of that requires that the state, not the DOM, be the source of truth. The controlled input is what makes the value programmable instead of just readable.

The cost is that you, the developer, become responsible for closing the loop. If you take input in via `onChange` but never actually store it and feed it back through `value`, you've broken the projection — the field will look "stuck," ignore keystrokes, or become uneditable. This exact bug is the single most common way beginners break forms in React, and it's the reason this rung exists before anything else in the guide: every later lesson (validation timing, dirty tracking, autosave) assumes you already have a clean, working value-in/onChange-out loop. Get this wrong and every later lesson gets harder to reason about, because you can no longer trust that "what the field shows" matches "what your state says."

## What's actually happening

In the DOM, a native `<input>` element has always managed its own value internally — that's just how HTML form elements work, controlled or not. What "controlled" vs "uncontrolled" describes is whether *your application code* also keeps a copy of that value in state and forces the DOM node to match it on every render, or whether it lets the DOM be the only place that value lives.

**Uncontrolled**: you set (at most) a `defaultValue`, the DOM owns everything after that, and you reach in with a ref when you need the current value — typically at submit time.

```jsx
function UncontrolledEmail() {
  const inputRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(inputRef.current.value); // read only when needed
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="" name="email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Controlled**: React state is the source of truth. `value` is always driven from state, and `onChange` is the only path by which state can change in response to typing.

```jsx
function ControlledEmail() {
  const [email, setEmail] = useState("");

  return (
    <input
      value={email}
      onChange={(e) => setEmail(e.target.value)}
      name="email"
    />
  );
}
```

On every keystroke, four things happen in order, and the order matters:

1. The browser applies the keystroke to the *actual DOM node* first (this is unavoidable — it's how native inputs work) and fires a `change`/`input` event.
2. React's synthetic event system catches it and calls your `onChange` handler with the new DOM value already in `e.target.value`.
3. Your handler decides the next state (`setEmail(e.target.value)` — or something transformed, like uppercased, masked, or rejected).
4. React re-renders, and the `value` prop you pass back down is written into the DOM node, overwriting whatever the browser just put there with your decided value.

Step 4 is the part beginners don't expect: the DOM's own edit is *provisionally* applied and then immediately overwritten by whatever your state says it should be. Most of the time state says "yes, keep what was just typed," so this is invisible. But it's also exactly the mechanism that lets you clamp input — e.g., strip non-digits from a phone field — because you can compute a *different* value than what was typed and the DOM will snap to your version, not the browser's.

```mermaid
sequenceDiagram
    participant User
    participant DOM as DOM input node
    participant Handler as onChange handler
    participant State as React state
    participant Render as Re-render

    User->>DOM: types a character
    DOM->>DOM: applies keystroke locally (native behavior)
    DOM->>Handler: fires onChange(event)
    Handler->>State: setState(derived value)
    State->>Render: triggers re-render
    Render->>DOM: writes value prop back into node
    Note over DOM: DOM now shows exactly what state says,<br/>not necessarily what was typed
```
**Every keystroke round-trips through your state before the screen updates — state is not a cache of the DOM, it's the DOM's boss.**

This round-trip is also why controlled inputs have a performance cost that uncontrolled inputs don't: every keystroke triggers a state update and a re-render of (at least) that component. For a handful of fields this is free. For a 40-field form re-rendering the whole tree on every keystroke, it's the exact problem Lesson 10 (Forms at Scale) exists to solve — but you can't appreciate why field-level subscriptions matter until you've felt naive controlled state get slow first.

### The rule React enforces: don't switch modes mid-flight

React inspects whether `value` is `undefined` to decide whether an input is controlled. If you initialize state as `undefined` and later set it to a string, you've flipped an uncontrolled input into a controlled one after the user already started interacting with it — React will warn about a component changing from uncontrolled to controlled. The fix is boring but non-negotiable: always initialize controlled state to the "empty" value of the right type (`""` for text, not `undefined`, not `null`).

```mermaid
flowchart TD
    A["Does your input pass a value prop?"] -->|No| B[Uncontrolled]
    A -->|"Yes, value is always defined (never undefined/null)"| C[Controlled]
    A -->|"Yes, but value can be undefined on some renders"| D["Bug: switches modes mid-lifecycle"]
    D --> E["Fix: seed state with '' not undefined"]
```
**"Controlled" isn't a vibe, it's a contract — value must be defined on every single render or React accuses you of switching modes.**

## The workflow (copy this)

1. **Decide the field needs to be controlled at all.** If you truly only read the value at submit time and never validate live, mask, mirror, or disable anything based on it, an uncontrolled ref is legitimate and cheaper. Most form fields in a real product need live validation or dirty-tracking eventually (see Lesson 2), so default to controlled unless you have a specific reason not to.
2. **Seed state with the field's empty value, typed correctly.** Strings get `""`, checkboxes get `false`, numbers you're storing as a string (recommended — see Pitfalls) get `""`, multi-selects get `[]`. Never `undefined`, never `null`, unless you're deliberately building an uncontrolled field.
3. **Wire `value` from state and `onChange` back into state**, doing the minimum transformation needed (trim whitespace on blur, not on change; strip illegal characters on change if you're masking).
4. **Never mutate state directly and never read `e.target.value` outside the handler that sets it.** The event object is pooled/reused in some environments — pull the value out synchronously, don't stash the event and read it later.
5. **Verify the loop is closed**: type into the field, confirm what renders always matches what you'd expect state to hold (log it, or use React DevTools), then intentionally break the round-trip (comment out the `setEmail` call) and confirm the field visibly stops accepting input. If it doesn't visibly break when you sever the loop, you weren't actually controlling it.

## Produce the artifact

Build a small controlled form with two fields that demonstrates the projection explicitly — including one derived field, to prove state is driving the DOM rather than merely echoing it.

```jsx
import { useState } from "react";

function SignupForm() {
  const [username, setUsername] = useState("");
  const [email, setEmail] = useState("");

  // Derived, not stored: proof that value is a *projection* of state,
  // computed fresh every render, not just typed text passed through.
  const suggestedHandle = username.trim().toLowerCase().replace(/\s+/g, "-");

  return (
    <form>
      <label>
        Username
        <input
          value={username}
          onChange={(e) => setUsername(e.target.value)}
          name="username"
        />
      </label>

      <label>
        Email
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          name="email"
        />
      </label>

      <p>Suggested handle: @{suggestedHandle || "..."}</p>
    </form>
  );
}
```

To confirm you actually understand the loop rather than just copying a pattern that happens to work, do this exercise: temporarily change the username input's `onChange` to do nothing (`onChange={() => {}}`). Run it. The field will refuse to accept any keystrokes at all — not "lag behind," but freeze completely, because on every keystroke the DOM tries to update, React re-renders, and slams the *old* state value right back into the node. That frozen field is the entire lesson in one observable fact: the DOM never wins against state in a controlled input.

## Pitfalls

- **Storing numbers as `type: Number` in state for a text input.** If a user types "1." into a numeric field backed by `Number(e.target.value)`, `Number("1.")` is `1`, and the DOM will re-render showing `1`, silently eating the trailing decimal point the user just typed. Store the raw string in state and parse only when you need a number (on submit, or for a derived calculation) — let the *input's* `type` attribute (`type="number"`) plus your validation layer handle numeric constraints.
- **Seeding state with `undefined` or `null`.** This produces the "changing an uncontrolled input to be controlled" warning the first time state updates, and can cause a visible flash where the field is briefly unresponsive. Always seed with the type's empty value.
- **Reading `e.target.value` asynchronously.** `setTimeout(() => console.log(e.target.value), 1000)` inside a handler can read a stale or nulled-out value depending on your framework's event pooling behavior. Destructure the value out synchronously at the top of the handler if you need it later.
- **Doing expensive work directly in `onChange`.** Formatting, validating against a schema, or hitting the network on every keystroke (rather than debounced, see Lesson 6) makes typing feel laggy on longer forms. Keep the `onChange` handler itself cheap — store the raw value, do everything else in an effect or a debounced callback.
- **Forgetting that `onChange` in React fires on every keystroke, not on blur.** Developers coming from vanilla HTML sometimes expect `onChange` to behave like `change` events on native inputs (which fire on blur/commit). React's `onChange` is really wired to the native `input` event — it fires continuously as the user types. If you want blur-only behavior, use `onBlur` explicitly.
- **Controlling a checkbox or radio with `value` instead of `checked`.** These input types don't projection their state through `value` — they use the `checked` boolean prop. Wiring `value` to a checkbox silently does nothing useful and the box will feel uncontrolled even though you wrote the code to control it.

> **Common misconception:** "Controlled" means the *component* controls the input. It doesn't — it means your *state* controls the input, and the component is just the pipe. The bug pattern that reveals this misconception: someone updates a local variable or a mutable object property inside `onChange` instead of calling `setState`, expects the field to update because "the component re-rendered for some other reason," and is baffled when the field shows stale text. Mutating a variable doesn't trigger a re-render at all — only a state setter does, and only the *new* value passed to that setter is what gets projected back into the DOM.

## Terms used

- **Controlled input** — a form element whose displayed `value` is driven entirely by application state, with all mutation routed through an explicit `onChange` handler that updates that state.
- **Uncontrolled input** — a form element that manages its own value internally in the DOM; the application reads it on demand (typically via a ref) rather than mirroring it into state on every keystroke.
- **Source of truth** — whichever location (state vs. DOM) is authoritative for a field's current value; controlled inputs make state the source of truth, uncontrolled inputs leave it in the DOM.
- **Projection** — the idea that what's rendered on screen is a *computed function of* current state, not an independent thing that happens to look similar to state.
- **Synthetic event** — React's cross-browser wrapper around the native DOM event passed into handlers like `onChange`; in modern React versions the underlying event fields are safe to read asynchronously, but treating them as ephemeral is still the safer habit.
- **Round-trip** — the full cycle from keystroke, to `onChange` firing, to state updating, to re-render writing the value back into the DOM.
- **Derived value** — a value computed from state on every render (like `suggestedHandle` above) rather than stored as its own piece of state — avoids the two values drifting out of sync.

## Going deeper

- Read your framework's own docs page on controlled components (React's "Controlled and uncontrolled components" or Vue's `v-model` docs, Svelte's bind directives) — the underlying projection principle is identical across frameworks even though the syntax for wiring `value`/`onChange` differs a lot; Vue and Svelte give you two-way binding sugar that hides the same loop this lesson walks through by hand.
- Look at how a form library like React Hook Form deliberately favors *uncontrolled* inputs with refs by default, specifically to avoid the re-render-per-keystroke cost this lesson describes — and only becomes controlled per-field when you explicitly opt in (via `Controller`). That's a design decision this lesson gives you the vocabulary to evaluate.
- Once this rung feels automatic, Lesson 2 builds directly on top of it: dirty and touched tracking both require you to already have field values living in state, compared against an initial snapshot — none of that is possible on top of an uncontrolled field.

## Check yourself

<details>
<summary>1. A text input shows the user's typed text just fine, but a "Clear" button that calls setEmail("") doesn't visibly clear the field. What's the most likely cause?</summary>

The input isn't actually wired as controlled — its `value` prop is probably missing, or hardcoded, or the input never re-renders from that particular piece of state (maybe it's reading a different variable than the one `setEmail` updates). If it were truly controlled from `email` state, calling `setEmail("")` would force the DOM to show empty on the next render, no exceptions.
</details>

<details>
<summary>2. Why does storing a numeric field's state as a string (rather than as a Number) tend to work better for typing experience?</summary>

Because intermediate typing states like "1." or "-" or "" are not valid numbers, and coercing them to Number on every keystroke either throws, produces NaN, or silently rounds/truncates what the user typed — which then gets projected back into the DOM and overwrites the character they just typed. Keeping the raw string in state lets every intermediate state render faithfully; you convert to a number only when you actually need one (submit time, or a derived calculation).
</details>

<details>
<summary>3. What specifically breaks if you set an input's value from state but never call a state setter inside onChange?</summary>

The field becomes frozen — every keystroke updates the DOM momentarily, React re-renders, and the unchanged value prop gets written straight back over whatever was just typed. It's not laggy or occasionally wrong, it's completely unresponsive to input, because the round-trip's only job (feeding new state back down) never happens.
</details>

<details>
<summary>4. Why does React warn when a component switches from uncontrolled to controlled?</summary>

Because React decides which mode an input is in by checking whether `value` is `undefined` on the very first render, and expects that decision to stay stable for the input's lifetime. If state starts as `undefined` and later becomes a string, the input silently goes from DOM-owned to state-owned mid-life, which can cause the cursor position, event timing, or displayed value to behave inconsistently — hence the warning telling you to pick one mode and seed state accordingly from the start.
</details>

<details>
<summary>5. Is a checkbox controlled the same way a text input is?</summary>

Not quite — a checkbox's on-screen state is projected through the `checked` boolean prop, not `value`, paired with an `onChange` that flips a boolean in state (`e.target.checked`, not `e.target.value`). The underlying value-in/event-out loop is the same shape, but the specific prop that carries the projected value differs by input type (`checked` for checkboxes/radios, `value` for text/select/textarea).
</details>

## TL;DR

- A controlled input's `value` is a projection of application state; the DOM never gets to decide the displayed value on its own — every keystroke round-trips through your `onChange` handler and a re-render before it appears.
- An uncontrolled input lets the DOM own its own value; you read it on demand via a ref, usually only at submit.
- Seed controlled state with the type's empty value (`""`, `false`, `[]`) — never `undefined`/`null` — or React will warn about switching modes mid-lifecycle.
- Store numeric-looking fields as strings in state; coerce to a number only when you need one, or you'll clobber valid intermediate typing states like `"1."`.
- `onChange` in React fires continuously as the user types (it's wired to the native `input` event), not on blur — use `onBlur` explicitly if you want commit-time behavior.
- Checkboxes and radios project through `checked`, not `value`.
- The diagnostic test for "is this actually controlled": sever the `onChange → setState` link and confirm the field visibly freezes. If it doesn't freeze, state was never actually driving it.
- This rung is the foundation every later lesson assumes — dirty/touched tracking, validation timing, schema resolvers, and autosave all require field values to already live in state, not in the DOM.
