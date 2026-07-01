# Simulating Interaction: user-event vs fireEvent
> **Fidelity is confidence**: the closer your simulated interaction is to what a real user does, the more your test actually proves.

**Tier:** Intermediate  ·  **Lesson handle:** Rewrite a `fireEvent.change` test to use `user-event` typing, then add a keyboard-only flow (Tab → type → Enter to submit) and observe what the `fireEvent` version silently missed.

---

## Intuition

Imagine you want to verify that a coffee machine works. You have two options.

**Option A:** You open the back panel and manually trip the brew switch directly — bypassing the button, the water sensor, and the warming plate interlock. It brews. You mark the test "passed."

**Option B:** You press the button on the front like a normal person, wait for the machine to heat up, hear the gurgle, and watch coffee pour into the cup.

Option A proves one thing: the brew mechanism physically works in isolation. Option B proves the whole chain — button registers, sensors respond, the machine sequences correctly.

`fireEvent` is option A. It reaches into the DOM and fires a single synthetic event at a node. The browser's natural event cascade — pointer down, focus, pointer up, click, keydown, keypress, keyup, input, change, blur — does not happen. You are tripping the switch with a screwdriver.

`user-event` is option B. It drives the DOM the way a human hand would: moving a pointer, acquiring focus, pressing and releasing keys in the right sequence, triggering every intermediate event that real browser input produces. When you call `userEvent.type(input, 'hello')`, five separate keyboard events fire for every character, focus moves correctly, and the `change` event arrives at the end — just as it would for a real keystroke.

The punchline is that **fidelity of simulation is itself a source of confidence**. A test that only passes because you manually tripped the switch tells you almost nothing about whether the user experience works. A test that passes because you drove the whole interaction the way a human would is evidence that the feature genuinely works.

---

## What's actually happening

### The real event sequence for a single character

When a human presses the letter `a` in an `<input>`, the browser fires roughly this sequence:

1. `pointerover` / `pointerenter` (if moving the cursor there)
2. `mouseover` / `mouseenter`
3. `pointerdown`
4. `mousedown`
5. `focus` (if the element was not already focused)
6. `focusin`
7. `pointerup`
8. `mouseup`
9. `click`
10. `keydown` (key = `a`)
11. `keypress` (key = `a`) — deprecated but still fired
12. `input` (the value has changed)
13. `keyup` (key = `a`)

And if focus then leaves the field:

14. `blur`
15. `focusout`
16. `change` (value differs from when focus was acquired)

`fireEvent.change(input, { target: { value: 'hello' } })` fires exactly one event — step 16 — and sets the `.value` property by hand before doing so. Every handler listening to `input`, `keydown`, `keyup`, or `focus` is never called. If your component validates on `input` events, shows a character counter on `keyup`, or only enables a button after a real `focus` + `input` sequence, the `fireEvent` test passes while the user-facing behavior is broken.

`userEvent.type(input, 'hello')` dispatches the full sequence — once per character, in order. The component sees exactly what it would see from a real keyboard.

### The `@testing-library/user-event` package

`user-event` is a separate package from `@testing-library/dom`. You install it alongside whatever framework adapter you use (`@testing-library/react`, `@testing-library/vue`, etc.). Always verify the current version against the official docs — the API changed significantly between v13 and v14, and v14 introduced the setup pattern that this lesson uses.

### The `setup` pattern and why calls are async

In v14+, you create a `user` instance by calling `userEvent.setup()` before your test body. This instance:

- Owns a shared pointer and keyboard state across multiple interactions in the same test
- Correctly models that Tab moves focus between elements, that held Shift modifies subsequent keystrokes, and that a clipboard has persistent contents across copy/paste operations
- Returns Promises for every interaction method — `await user.click(button)` — because the library must yield to the event loop between events to let React (or your framework) flush state updates synchronously

That last point is load-bearing. If you forget `await`, your assertions run before the event sequence completes, and you get intermittent failures that look like timing bugs but are actually missing `await`s.

### `fireEvent` — what it still does well

`fireEvent` dispatches a single `Event` or `MouseEvent` or `KeyboardEvent` directly onto a DOM node. That makes it:

- Fast — no async, no yielding
- Precise — you control every property of the dispatched event
- Appropriate for events that `user-event` does not model, such as `dragstart`, `drop`, `scroll`, `wheel`, custom events, or events with unusual `detail` payloads
- Necessary in some integration test environments where `userEvent.setup()` cannot be initialized

The rule of thumb: reach for `user-event` whenever you are simulating something a human finger or keyboard could do. Reach for `fireEvent` for everything else.

---

## The workflow (copy this)

Follow these steps each time you write or migrate an interaction test.

**1. Install and import**

```bash
npm install --save-dev @testing-library/user-event
```

```js
import userEvent from '@testing-library/user-event';
```

**2. Create a `user` instance at the top of each test (or in `beforeEach`)**

```js
const user = userEvent.setup();
```

Do this inside the test body, not at module scope. Each test should start with a fresh pointer/keyboard state.

**3. Render the component**

```js
render(<MyForm />);
```

**4. Locate elements using the priority ladder from L03**

```js
const nameInput = screen.getByRole('textbox', { name: /your name/i });
const submitButton = screen.getByRole('button', { name: /submit/i });
```

**5. `await` every user-event call**

```js
await user.click(nameInput);         // focus via click
await user.type(nameInput, 'Alice'); // type the string character by character
await user.click(submitButton);      // submit
```

Or for keyboard-only navigation:

```js
await user.tab();                    // Tab to first focusable element
await user.type(nameInput, 'Alice'); // type while focused
await user.keyboard('{Enter}');      // press Enter to submit
```

**6. Assert on the outcome — not on intermediate state**

```js
expect(screen.getByText(/thank you, alice/i)).toBeInTheDocument();
```

**7. When `fireEvent` is the right call, use it directly**

```js
import { fireEvent } from '@testing-library/react'; // or /dom

fireEvent.drop(dropZone, { dataTransfer: { files: [file] } });
```

---

## Produce the artifact

Below is a self-contained example. It shows a `fireEvent` version, then the migrated `user-event` version, then the keyboard-only extension. Work through it in a real project or a CodeSandbox to see the behavior difference firsthand.

### The component under test

```jsx
// ContactForm.jsx
import { useState } from 'react';

export function ContactForm({ onSubmit }) {
  const [name, setName] = useState('');
  const [touched, setTouched] = useState(false);
  const isValid = name.trim().length > 0;

  function handleInput(e) {
    setName(e.target.value);
    setTouched(true);
  }

  function handleSubmit(e) {
    e.preventDefault();
    if (isValid) onSubmit({ name });
  }

  return (
    <form onSubmit={handleSubmit} aria-label="Contact form">
      <label htmlFor="name">Your name</label>
      <input
        id="name"
        type="text"
        value={name}
        onInput={handleInput}   // <-- listens to input, NOT change
        aria-invalid={touched && !isValid}
      />
      {touched && !isValid && (
        <span role="alert">Name is required</span>
      )}
      <button type="submit" disabled={!isValid}>
        Submit
      </button>
    </form>
  );
}
```

Notice that this form listens to `onInput`, not `onChange`. The `Submit` button stays disabled until `name` is non-empty. There is also an inline validation message that only appears after the field has been touched.

### Version 1 — the `fireEvent` test (broken)

```jsx
// ContactForm.fireEvent.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import { ContactForm } from './ContactForm';

test('submits the form with the entered name (fireEvent version)', () => {
  const handleSubmit = jest.fn();
  render(<ContactForm onSubmit={handleSubmit} />);

  const nameInput = screen.getByRole('textbox', { name: /your name/i });

  // Directly sets .value and fires a single "change" event.
  // The component's onInput handler NEVER runs.
  fireEvent.change(nameInput, { target: { value: 'Alice' } });

  const submitButton = screen.getByRole('button', { name: /submit/i });
  fireEvent.click(submitButton);

  // This assertion FAILS — handleSubmit was never called because
  // the button remained disabled (isValid stayed false).
  expect(handleSubmit).toHaveBeenCalledWith({ name: 'Alice' });
});
```

Run this test. It fails. The `fireEvent.change` call fires `change`, but the component listens to `input`. The value appears set in the DOM, but `touched` is never flipped to `true`, `isValid` stays `false`, the button remains `disabled`, and the submit handler is never called. The `fireEvent` version confidently missed a real user-facing bug in our mental model — or, in a real scenario, it would confidently pass while a broken feature goes undetected.

### Version 2 — migrated to `user-event` (correct)

```jsx
// ContactForm.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ContactForm } from './ContactForm';

test('submits the form with the entered name', async () => {
  const user = userEvent.setup();
  const handleSubmit = jest.fn();

  render(<ContactForm onSubmit={handleSubmit} />);

  const nameInput = screen.getByRole('textbox', { name: /your name/i });

  // user.type fires focus, then keydown/keypress/input/keyup for each
  // character. The component's onInput handler fires on every keystroke.
  await user.type(nameInput, 'Alice');

  // The button is now enabled because isValid flipped to true.
  const submitButton = screen.getByRole('button', { name: /submit/i });
  expect(submitButton).not.toBeDisabled();

  await user.click(submitButton);

  expect(handleSubmit).toHaveBeenCalledTimes(1);
  expect(handleSubmit).toHaveBeenCalledWith({ name: 'Alice' });
});
```

This test passes and tells you something meaningful: the full interaction chain works.

### Version 3 — keyboard-only flow

This version drives the form without touching a mouse at all, which is important for accessibility validation. A screen-reader user or a power user navigating by keyboard must be able to complete the form.

```jsx
test('can be completed using only the keyboard', async () => {
  const user = userEvent.setup();
  const handleSubmit = jest.fn();

  render(<ContactForm onSubmit={handleSubmit} />);

  // Tab into the form. The first focusable element is the name input.
  await user.tab();

  // Confirm focus landed where we expect.
  expect(screen.getByRole('textbox', { name: /your name/i })).toHaveFocus();

  // Type the name — focus is already on the input, no click needed.
  await user.type(screen.getByRole('textbox', { name: /your name/i }), 'Alice');

  // Tab to the Submit button.
  await user.tab();
  expect(screen.getByRole('button', { name: /submit/i })).toHaveFocus();

  // Press Enter to activate the button.
  await user.keyboard('{Enter}');

  expect(handleSubmit).toHaveBeenCalledWith({ name: 'Alice' });
});
```

This test would catch a regression like `button[type="button"]` accidentally replacing `button[type="submit"]` — `{Enter}` on a non-submit button does nothing, and the test would fail. The mouse-driven test would miss it because `user.click()` fires `click` regardless of button type.

### Version 4 — checking validation feedback

```jsx
test('shows validation error after touching an empty field', async () => {
  const user = userEvent.setup();
  render(<ContactForm onSubmit={jest.fn()} />);

  const nameInput = screen.getByRole('textbox', { name: /your name/i });

  // Click to focus, then immediately Tab away without typing.
  await user.click(nameInput);
  await user.tab();

  // The "Name is required" message should now be visible.
  expect(screen.getByRole('alert')).toHaveTextContent(/name is required/i);

  // The input should carry aria-invalid.
  expect(nameInput).toHaveAttribute('aria-invalid', 'true');
});
```

A `fireEvent.blur` call would have produced the same observable result here — and that is a legitimate use case where the two tools converge. But using `user-event` keeps the test consistent and ensures `touched` was set correctly by the click, not just by the blur.

---

## Pitfalls

### Pitfall 1 — Forgetting `await`

```js
// Wrong
user.type(input, 'hello');
expect(input).toHaveValue('hello'); // may pass or fail non-deterministically
```

```js
// Correct
await user.type(input, 'hello');
expect(input).toHaveValue('hello');
```

Every `user-event` v14 method returns a Promise. Missing `await` means the assertion runs before the event loop has processed the keystrokes. The test becomes flaky — sometimes passing (if the microtask queue drains fast enough) and sometimes failing.

### Pitfall 2 — Creating the `user` instance outside the test

```js
// Wrong — shared state between tests causes hard-to-debug failures
const user = userEvent.setup(); // module scope or describe scope

test('first test', async () => { ... });
test('second test', async () => { ... }); // inherits pointer state from first test
```

```js
// Correct — fresh instance per test
test('my test', async () => {
  const user = userEvent.setup();
  ...
});
```

Or in a `beforeEach`:

```js
let user;
beforeEach(() => {
  user = userEvent.setup();
});
```

The `user` instance tracks pointer position, which keys are held, and clipboard contents. Sharing it across tests causes interaction state to bleed between them.

### Pitfall 3 — Using `userEvent.type` on a non-focused element in v14

In v14, `user.type` does **not** automatically click to focus the element before typing. If the element is not focused, the keystrokes fire on `document.body`, not on the input.

```js
// May behave unexpectedly if input is not focused
await user.type(input, 'hello');
```

```js
// Reliable: click first (which also focuses), then type
await user.click(input);
await user.type(input, 'hello');
```

Alternatively, use `user.tab()` to navigate focus to the element before typing. Check the current version's docs for whether `type` auto-clicks — behavior has varied across minor versions.

### Pitfall 4 — Using `fireEvent` for everything because it is simpler

`fireEvent` is synchronous and straightforward, and that makes it tempting. But the simplicity is deceptive. If your component does anything meaningful with `focus`, `input`, `keydown`, or pointer events — which is most interactive components — `fireEvent` will silently skip those handlers. You end up with a passing test suite that never catches the bugs users actually hit.

Use `fireEvent` for genuinely unusual or low-level events. Reach for `user-event` as your default.

### Pitfall 5 — `userEvent.type` on inputs with `value` controlled externally

If you have a controlled input where the `value` prop is set from state and the `onChange` handler updates that state, `user-event` works correctly out of the box — each keystroke fires `input`, React reconciles, the state updates, and the input re-renders with the new value before the next keystroke fires.

Where this breaks down: if the state update is batched or deferred in an unusual way, or if you forget to `await` (see Pitfall 1), the value can get out of sync. If your test sees the input value not updating as expected, check that you are awaiting correctly and that the component's change handler is correctly wired.

### Pitfall 6 — `clear` before `type` when reusing an input

If an input already has a value (from default props or a previous interaction), `user.type` appends to the existing value rather than replacing it:

```js
// Input already has value "Bob"
await user.type(input, 'Alice');
// input.value is now "BobAlice"
```

```js
// Correct: clear first
await user.clear(input);
await user.type(input, 'Alice');
```

`user.clear()` fires the sequence that a real user selecting-all and deleting would produce.

### Pitfall 7 — Mixing v13 and v14 APIs

The v13 API was called as `userEvent.type(element, text)` with no `setup()` and no `await` at the module level. The v14 API requires `userEvent.setup()` and `await`. If you copy examples from older blog posts or StackOverflow answers, you may end up mixing styles. Check your installed version and use its docs. The v14 docs are clear about which calls are async.

---

## Terms used

**`userEvent.setup()`**
The factory function in `@testing-library/user-event` v14+ that creates a `user` instance with its own pointer, keyboard, and clipboard state. Call it fresh inside each test.

**Event cascade / event sequence**
The ordered chain of DOM events a real browser fires in response to a single user gesture — for example, `pointerdown → mousedown → focus → pointerup → mouseup → click` for a single mouse click. `user-event` replicates this cascade; `fireEvent` fires only the one event you specify.

**`fireEvent`**
A low-level utility in `@testing-library/dom` that dispatches a single synthetic DOM event onto a node. Fast and synchronous, but bypasses the full event cascade.

**`user.type(element, text)`**
A `user-event` method that simulates typing a string into an element one character at a time, firing `keydown`, `keypress`, `input`, and `keyup` for each character. Returns a Promise; must be awaited.

**`user.click(element)`**
Simulates moving the pointer over an element and completing a full click sequence (pointer events, mouse events, focus, click). Returns a Promise; must be awaited.

**`user.tab()`**
Simulates pressing Tab, moving focus to the next focusable element in DOM order (or the previous, with `{ shift: true }`). Returns a Promise; must be awaited.

**`user.keyboard(keys)`**
Dispatches keyboard events for a string of key descriptors, such as `'{Enter}'`, `'{Shift>}a{/Shift}'`, or `'{Control>}c{/Control}'`. Useful for keyboard shortcuts and navigation that `type` does not model naturally. Returns a Promise; must be awaited.

**`user.clear(element)`**
Simulates selecting all text in an element and pressing Delete, leaving it empty. Returns a Promise; must be awaited.

**`aria-invalid`**
An ARIA attribute that communicates to assistive technologies that a form field's current value is invalid. Testing Library's `toHaveAttribute` matcher can assert on it; `toBeInvalid()` is the shorthand matcher.

**Controlled component**
A React (or framework) pattern where an input's `value` is driven by component state and updated via an `onChange` (or `onInput`) handler. The framework owns the value; the DOM reflects it.

---

## Going deeper

The next rung, **L06 — Async UI: findBy, waitFor, and Taming act() Warnings**, addresses the scenario that naturally follows complex interactions: your user-event sequence triggers an async operation — a network request, a timer, a deferred state update — and your assertions need to wait for the UI to settle. You will learn when to reach for `findBy` versus `waitFor`, how to assert that something disappears, and what `act()` warnings are actually telling you so you can fix the root cause rather than suppress the warning.

Before moving on, solidify this rung by doing one concrete exercise: find a test in a codebase you work on that uses `fireEvent.change` or `fireEvent.click`, read the component it tests, and ask yourself whether that component has any handlers on `input`, `focus`, `keydown`, or pointer events that `fireEvent` is silently skipping. If it does, migrate the test to `user-event` and watch whether the test still passes. The answer will tell you something real about whether that test was providing genuine coverage.

**Further reading (verify links are current at time of reading):**
- The official `@testing-library/user-event` README and API reference — the canonical source for the `setup()` pattern and all method signatures
- Kent C. Dodds' writing on "avoid the test user" and implementation-free testing — foundational philosophy that motivates why fidelity matters
- The Testing Library query priority guide (L03 in this series) — because the query you write is as important as the interaction you simulate; a well-simulated interaction on a hard-to-query element is still a fragile test
