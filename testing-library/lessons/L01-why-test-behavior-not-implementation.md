# The Guiding Philosophy: Test Behavior, Not Implementation
> **Tests as user evidence**: A UI test earns its keep only when it fails for the same reason a real user would fail to accomplish something.

**Tier:** Beginner  ·  **Lesson handle:** Take an existing test that asserts on internal component state or a class name and rewrite it to assert only on what a user would observe — visible text, roles, and outcomes. Write a one-paragraph rationale explaining what each version would and would not catch.

---

## Intuition

Picture a restaurant inspector whose job is to certify that a kitchen is safe. Imagine two inspectors with two different philosophies.

Inspector A walks into the kitchen and checks whether every appliance is plugged into the socket it was plugged into last year, whether the chef is standing in the same spot as during the previous inspection, and whether the prep labels use the exact same font as the written procedure. If the chef moved the microwave to a slightly more ergonomic position — new socket, same microwave, same food — Inspector A marks it a failure. The kitchen is actually safer and produces the same food. Inspector A cannot tell.

Inspector B ignores the socket positions entirely. She orders a plate of food, checks that it arrives at the right temperature, looks and tastes correct, is plated without contamination, and is delivered within a reasonable time. The chef can reorganize the entire kitchen tomorrow and Inspector B will give a clean bill of health — as long as the food is still good.

Inspector A is a test suite that asserts on internal component state, prop values, and CSS class names. Inspector B is what Testing Library is designed to make you write.

The core maxim of Testing Library is stated plainly in its own documentation:

> "The more your tests resemble the way your software is used, the more confidence they give you."

Every decision Testing Library makes — the query priority ladder, the absence of utilities to read component state, the encouragement to interact through simulated user gestures — flows from that sentence. This lesson is about internalizing *why* that maxim is true, not just accepting it on faith.

---

## What's Actually Happening

### Implementation coupling and why it hurts

When a test reaches inside a component to read its internal state, or asserts that a particular CSS class is present, it is coupling itself to the implementation. The test becomes a second consumer of the implementation detail. Now that detail has two stakeholders: the production code that uses it, and the test that watches it.

This creates two failure modes that pull in opposite directions:

**False failures (brittle tests).** You rename a CSS class from `btn--active` to `btn-active` as part of a BEM-to-utility-class migration. Nothing changes for the user; the button still looks and behaves identically. But the test that did `expect(button).toHaveClass('btn--active')` now fails. You spend twenty minutes updating tests that were never providing value. Worse: over time, engineers stop trusting the test suite because it cries wolf.

**False passes (hollow tests).** You assert that `component.state.isLoading === false`. The state variable is set to `false`, so the test passes. But somewhere a bug means the loading spinner in the DOM never actually disappears — the rendering path from state to DOM is broken. A user would see a spinner stuck forever. Your test cannot see it because the test was looking at the state variable, not the visible outcome.

Implementation-coupled tests occupy the worst possible quadrant: they fail when they should pass (false failures) and pass when they should fail (false passes). They generate noise and give hollow confidence.

### What "behavior" means

Behavior, in the Testing Library sense, is strictly the observable surface of a user interaction:

- What text is visible on screen
- What interactive elements exist and whether they are enabled or disabled
- What happens after an action: does a new element appear, does something disappear, does the URL change, does a network request fire
- Whether the focus lands in the right place
- Whether a form submission succeeds or surfaces an error message

Everything else — which component rendered it, which prop was passed, which state variable holds what value, which CSS classes are applied — is implementation. It can change freely without any user noticing. The test suite should be indifferent to it.

### How Testing Library enforces the philosophy

Testing Library does not give you a way to read component state or instance methods. This is a deliberate design decision, not an oversight. The library surfaces the DOM — the same artifact the user's browser renders — and provides queries that mirror how a human locates things on a page: by the text they read, by the role an element plays, by its label.

Testing Library sits on top of a host renderer. In a Node/Jest environment, the host is jsdom — a pure-JavaScript implementation of the browser DOM that runs without a real browser. In a Playwright or Cypress environment, the host is a real browser engine. Testing Library itself is indifferent; it operates on the DOM tree regardless of how that tree was produced. This is why a `@testing-library/react` test and a `@testing-library/vue` test look structurally identical: the framework fills the DOM, and Testing Library reads it.

### Why test IDs are an escape hatch, not a default

You will see `data-testid` attributes scattered through production code in many codebases. Testing Library supports querying them via `getByTestId`. The reason they are demoted to last resort on the query priority ladder is precisely the philosophy we are discussing: a `data-testid` is an attribute that no user ever sees, reads, or interacts with. It is, by definition, an implementation detail added for the test's benefit. A test that relies on `getByTestId('submit-button')` passes even if the button's visible label changes from "Submit" to "Submit Order" — a change a real user would notice and which might represent a genuine regression in copy or intent.

Test IDs have legitimate uses: when an element has no accessible role, no label, and no stable text — a canvas, a generic wrapper, a data visualization — a test ID is sometimes the only hook available. But reaching for it by default is a signal that you are routing around the philosophy rather than embracing it.

---

## The Workflow (Copy This)

When you encounter a test that feels implementation-coupled, or when you are writing a new test, apply this five-step procedure:

**1. Identify what a real user would perceive.**
Before writing a single line of test code, ask: "If I were using this feature right now, what would I see, read, and click?" Write that down in plain language. Example: "I would see a button labeled 'Add to cart'. After clicking it, I would see the text '1 item in cart' appear somewhere on the page."

**2. Check what the current test actually asserts.**
Read the existing test. For each assertion, ask: "Is this something the user can see or do?" If the answer is "no" — it is a class name, a state variable, a prop value, an internal method call — flag it as a candidate for rewriting.

**3. Replace implementation assertions with observable ones.**
Map each flagged assertion to its behavioral equivalent:
- `toHaveClass('active')` → `toBeVisible()`, or check visible text, or check `aria-pressed`/`aria-selected` attributes that actually affect accessibility and rendering
- `component.state.count === 3` → `screen.getByText('3 items')` or whatever the user actually sees
- `wrapper.find('Button').prop('disabled')` → `expect(screen.getByRole('button', { name: /submit/i })).toBeDisabled()`

**4. Use the highest-priority query available.**
Prefer `getByRole` with an accessible name. Fall back to `getByLabelText`, then `getByText`, then `getByPlaceholderText`, then `getByAltText`, then `getByTestId`. The lower you go, the more you are testing implementation rather than behavior.

**5. Write your one-paragraph rationale.**
For each rewrite, document what the old test would and would not have caught, and what the new test catches. This makes the reasoning explicit and durable for future teammates.

---

## Produce the Artifact

Here is a realistic before-and-after pair. Study it, then apply the same transformation to a component you own.

### The component

```jsx
// ToggleButton.jsx
import { useState } from 'react';

export function ToggleButton() {
  const [on, setOn] = useState(false);

  return (
    <button
      className={on ? 'toggle toggle--on' : 'toggle toggle--off'}
      aria-pressed={on}
      onClick={() => setOn(prev => !prev)}
    >
      {on ? 'On' : 'Off'}
    </button>
  );
}
```

### Before: Implementation-coupled test

```jsx
// ToggleButton.test.jsx  —  THE OLD WAY (do not copy)
import { render } from '@testing-library/react';
import { ToggleButton } from './ToggleButton';

test('applies the correct class when toggled on', () => {
  const { container } = render(<ToggleButton />);
  const button = container.querySelector('button');

  // Assert initial class
  expect(button.className).toBe('toggle toggle--off');

  // Simulate click by directly firing a DOM event
  button.click();

  // Assert the class changed
  expect(button.className).toBe('toggle toggle--on');
});
```

### After: Behavior-focused test

```jsx
// ToggleButton.test.jsx  —  THE NEW WAY
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ToggleButton } from './ToggleButton';

test('toggles between Off and On when clicked', async () => {
  const user = userEvent.setup();
  render(<ToggleButton />);

  // The user sees a button labeled "Off" that is not pressed
  const button = screen.getByRole('button', { name: /off/i });
  expect(button).toHaveAttribute('aria-pressed', 'false');

  // The user clicks it
  await user.click(button);

  // Now the user sees it labeled "On" and pressed
  expect(screen.getByRole('button', { name: /on/i })).toHaveAttribute('aria-pressed', 'true');
});
```

### The one-paragraph rationale

The original test asserts that the button's `className` string equals specific literal values. It would catch a bug where the class logic was inverted, but it would also fail if a developer renamed the CSS classes during a design-system migration — even if the rendered appearance remained identical. Worse, it would pass if someone broke the `aria-pressed` attribute or the visible label while leaving the class logic intact. The rewritten test ignores class names entirely and instead asserts two things a real user can perceive: the button's accessible label (the text "Off" or "On" that both sighted and screen-reader users encounter) and its `aria-pressed` state (which communicates the toggle's current position to assistive technology and is also the correct semantic signal for a pressed state). This test would survive a wholesale CSS refactor, a rename of the component's internal state variable, or a switch to a CSS-in-JS library — none of which affect what the user sees. It would correctly fail if the label stopped updating, if `aria-pressed` were dropped, or if the click handler were broken.

---

### Now do it yourself

Find a test in your own codebase that:
- Asserts on a class name, or
- Reads component state or instance variables, or
- Uses `container.querySelector` with a class or tag selector

Apply the five-step workflow. Rewrite it. Write your own one-paragraph rationale.

---

## Pitfalls

### Pitfall 1: Mistaking "no class assertions" for the entire philosophy

**The mistake:** You remove `toHaveClass` from your tests and consider yourself done. But you still query with `container.querySelector('.btn-primary')` to find the element in the first place.

**The fix:** The philosophy applies to *queries* as much as to *assertions*. If you are locating an element by its class name, you are coupling the test to an implementation detail before you even assert anything. Use role and accessible name to find elements. Reserve class-based selectors for situations where no semantic alternative exists.

---

### Pitfall 2: Asserting on `aria-*` attributes as a proxy for visual state

**The mistake:** You replace `toHaveClass('hidden')` with `toHaveAttribute('aria-hidden', 'true')`, feel virtuous, and move on. But `aria-hidden` is itself a markup attribute — it is somewhat closer to user-observable reality (it does affect accessibility tree visibility) but it is still not the same as asking "can the user see this?"

**The fix:** Prefer `toBeVisible()` and `not.toBeInTheDocument()` for visibility assertions. These assertions evaluate the actual computed rendering — CSS `display: none`, `visibility: hidden`, the `hidden` attribute, and ancestors with `aria-hidden` — which is what actually governs what a user perceives. Use `aria-*` attribute assertions when the attribute itself is the behavioral contract (like `aria-pressed` for a toggle), not as a substitute for checking visibility.

---

### Pitfall 3: Using `getByTestId` as the default query everywhere

**The mistake:** Your component has a `data-testid="submit-btn"` attribute, and every test that touches the button does `screen.getByTestId('submit-btn')`. This feels safe and stable.

**The fix:** It is stable — but it is also opaque. A test that does `screen.getByRole('button', { name: /submit order/i })` will fail if someone accidentally changes the label to "Place order" without a corresponding copy-review decision. That is a useful failure. `getByTestId` will sail through it. Use test IDs as a last resort, and when you do use them, make sure they are on elements that genuinely have no accessible hook.

---

### Pitfall 4: Believing "behavior tests" means "no unit tests"

**The mistake:** You read the philosophy and conclude that all tests should be integration tests that render the full application. You abandon focused component tests entirely.

**The fix:** "Test behavior, not implementation" is a principle about *what* to assert, not about the *scope* of what you render. A tightly focused test that renders a single `<LoginForm />` and asserts on visible error messages is a behavior-focused unit test. The principle does not prescribe test scope; it prescribes test perspective. You can have small, fast, focused tests that still assert entirely on user-observable outcomes.

---

### Pitfall 5: Keeping a "just one" class assertion because it feels easier

**The mistake:** "This one class assertion is fine, it's just to check the active state." Every class assertion that has ever crept into a suite started with that reasoning.

**The fix:** Ask what the class *means* to a user. If it means the element is visually highlighted, check `toBeVisible()` or a text change. If it means the element is disabled, check `toBeDisabled()`. If it means something is selected, check `aria-selected`. There is almost always a semantic equivalent. If there genuinely is not — if the class purely drives a cosmetic animation with no user-perceivable outcome — ask whether that behavior even needs a unit test, or whether it belongs in a visual regression test.

---

## Terms Used

**Implementation detail**
Any internal aspect of a component's construction that a user cannot observe: state variables, prop values, CSS class names used for styling only, internal method names, which child component was chosen to render something.

**Behavioral assertion**
An assertion that checks something a user can perceive: visible text, accessible roles and names, disabled/enabled state, presence or absence of elements in the DOM, form validation messages.

**Host renderer**
The environment that turns component code into a DOM tree. In unit tests this is typically jsdom (a JavaScript DOM emulator); in end-to-end tests it is a real browser engine (Chromium, Firefox, WebKit). Testing Library is indifferent to which host is used.

**jsdom**
A JavaScript implementation of the DOM and HTML standards, designed to run in Node.js without a real browser. It is the default environment for Jest-based Testing Library tests. It is not a browser and has gaps (no layout engine, limited CSS support), but it is sufficient for testing DOM structure and event handling.

**Query**
A function that locates one or more elements in the rendered DOM. Testing Library provides a family of queries: `getBy*`, `queryBy*`, `findBy*`, and their `*All` variants. Query choice is the primary lever for controlling how closely a test mirrors user behavior.

**Accessible name**
The human-readable label associated with an element by the browser's accessibility tree. For a button, it is typically its text content. For an input, it is typically its associated `<label>`. For an image, it is the `alt` attribute. Testing Library's `getByRole` accepts an accessible name as a filter, which is why using it forces you to write accessible markup.

**ARIA role**
A semantic category assigned to an element, either implicitly by its HTML tag (`<button>` has the implicit role `button`) or explicitly via `role="..."`. Roles are the primary axis by which assistive technologies and Testing Library queries navigate a page.

**data-testid**
A custom HTML attribute (e.g., `data-testid="submit-button"`) added to an element solely to give tests a stable hook. It has no semantic meaning and is invisible to users. It is the lowest-priority query target in Testing Library's hierarchy.

**False failure**
A test failure that occurs even though the user-facing behavior is correct. Caused by implementation coupling: the test detects a change in internal wiring that has no user impact.

**False pass**
A test that passes even though the user-facing behavior is broken. Caused by testing a proxy (like internal state) instead of the actual rendered outcome.

**`screen`**
The primary Testing Library object for querying the currently rendered DOM. It is a global surface that exposes all query methods bound to `document.body`. Using `screen` rather than destructuring from `render(...)` is the idiomatic modern style because it makes queries easier to read and debug.

---

## Going Deeper

The philosophy this lesson establishes is not self-enforcing — you need practical tools to act on it. The immediate next step is to understand *how* Testing Library exposes the DOM and how to read its output when things go wrong.

**Next rung (L02): Render, Screen, and Reading the Output** — You will learn the mechanical loop of every test: mount the component with `render`, locate elements through `screen`, and assert with DOM-aware matchers from `@testing-library/jest-dom`. Crucially, you will learn to use the `debug()` output and error messages as your primary feedback tool when a query does not find what you expect. That skill — reading Testing Library's own output to understand what is in the DOM — is what turns the philosophy from an idea into a practice you can execute at speed.
