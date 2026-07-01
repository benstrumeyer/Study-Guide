# Queries and Their Priority: Roles, Labels, Text
> **Ask what a user sees, not what the DOM contains**: The query you choose is a statement about how discoverable your UI is.

**Tier:** Novice  ·  **Lesson handle:** Take a form and a navigation component and query every interactive element using only role- and label-based queries, with zero test ids. Where you reach for a test id, document why no accessible query worked and what markup change would fix it.

---

## Intuition

Imagine you are sitting next to someone who is using your app with a screen reader for the first time. They cannot see the page. They navigate by asking the screen reader to list all the buttons, all the links, all the form fields. They hear "Submit", "Cancel", "Email address", "Password". If a button has no label, or a field has no associated `<label>`, the screen reader announces something useless — "button" or "unlabeled field" — and the user is stuck.

Testing Library's query priority is built on exactly this mental model. The queries at the top of the ladder are the ones a blind user — or a screen reader, or a browser's accessibility tree — can use to find an element. The queries at the bottom are last resorts that only a developer reading the source code could use.

When you write `getByRole('button', { name: /submit/i })`, you are not writing a test. You are writing an automated check that a human with a screen reader could locate that button. When that query fails, it is not just a test failure — it is evidence that a real user might be lost in your UI.

This is why query priority is not a style preference. It is the mechanism by which testing doubles as an accessibility check.

### The ladder at a glance

Testing Library's official documentation organizes queries into three tiers. Here is the mental model:

**Tier 1 — Queries accessible to everyone** (including assistive tech):
- `getByRole`
- `getByLabelText`
- `getByPlaceholderText`
- `getByText`
- `getByDisplayValue`

**Tier 2 — Semantic queries** (meaningful to the HTML structure, but not always surfaced to assistive tech):
- `getByAltText`
- `getByTitle`

**Tier 3 — Test IDs** (visible only to test code; invisible to users and assistive tech):
- `getByTestId`

Your default reach should be Tier 1. You should rarely touch Tier 2. You should treat Tier 3 as a documented exception — something you write down a reason for, not something you use reflexively.

---

## What's actually happening

### The accessibility tree

Every browser builds two parallel representations of a page: the DOM tree and the accessibility tree. The DOM tree is what you see in DevTools — raw HTML elements with their attributes. The accessibility tree is a cleaned-up view of that same page, filtered and annotated to describe what each element *means* to assistive technology.

The accessibility tree has concepts the DOM does not: **roles**, **accessible names**, and **states**. A `<button>` element has the role `button`. A `<nav>` has the role `navigation`. An `<a href>` has the role `link`. An `<input type="checkbox">` has the role `checkbox`. These roles are not invented by Testing Library — they come from the WAI-ARIA specification and are already baked into HTML elements by the browser.

`getByRole` queries this accessibility tree, not the raw DOM. That is what makes it the highest-fidelity query available. When it finds (or fails to find) an element, it is reproducing exactly what a screen reader would find.

### How `getByRole` works

```js
getByRole(role, options?)
```

The first argument is the ARIA role name — a string like `'button'`, `'link'`, `'textbox'`, `'checkbox'`, `'combobox'`, `'navigation'`, `'heading'`, `'list'`, `'listitem'`, `'dialog'`, `'alert'`, `'img'`, etc.

The second argument is an options object. The most important option is `name`, which filters by accessible name:

```js
screen.getByRole('button', { name: /submit/i })
```

This says: find a button whose accessible name matches the pattern `/submit/i`. The accessible name of a button is determined by (in priority order):
1. `aria-labelledby` pointing at another element's text content
2. `aria-label` attribute
3. The button's own text content (most common case)
4. A `title` attribute (last resort for browsers)

So for `<button>Submit form</button>`, the accessible name is `"Submit form"`. The query `getByRole('button', { name: /submit/i })` matches it. The query `getByRole('button', { name: /cancel/i })` does not.

This is how you disambiguate when a page has multiple buttons — you filter by name, not by position or by adding a test id.

### Implicit roles from HTML elements

Most HTML elements carry implicit ARIA roles. You do not need `role="button"` on a `<button>` — the browser assigns `button` automatically. Here are the most common ones you will encounter:

| HTML element | Implicit ARIA role |
|---|---|
| `<a href="...">` | `link` |
| `<button>` | `button` |
| `<input type="text">` | `textbox` |
| `<input type="checkbox">` | `checkbox` |
| `<input type="radio">` | `radio` |
| `<input type="number">` | `spinbutton` |
| `<select>` | `combobox` |
| `<textarea>` | `textbox` |
| `<h1>`–`<h6>` | `heading` (with `level` 1–6) |
| `<ul>`, `<ol>` | `list` |
| `<li>` | `listitem` |
| `<nav>` | `navigation` |
| `<main>` | `main` |
| `<header>` | `banner` |
| `<footer>` | `contentinfo` |
| `<form>` with accessible name | `form` |
| `<img alt="...">` | `img` |
| `<img alt="">` | (presentation — hidden from tree) |

The implicit role is what `getByRole` uses. You query `getByRole('textbox')` to find an `<input type="text">`, not `getByRole('input')`.

One subtlety: `<input type="text">` without an associated `<label>` or `aria-label` does have the role `textbox`, but it has no accessible name. A screen reader would find it but announce it as "unlabeled text field." This is valid (the element exists in the accessibility tree) but bad UX.

### `getByLabelText` — the form field workhorse

When you have a properly labeled form field, `getByLabelText` is often more ergonomic than `getByRole` because it lets you query by what the user reads, not by the technical role:

```js
// Finds the input associated with this label:
// <label for="email">Email address</label>
// <input id="email" type="text" />
screen.getByLabelText(/email address/i)
```

This works for:
- `<label for="id">` paired with `<input id="id">`
- `<label>` wrapping an `<input>` directly (no `for` / `id` needed)
- `aria-label="Email address"` on the input itself
- `aria-labelledby="someOtherId"` where that element contains "Email address"

`getByLabelText` is the right choice for form fields because it mirrors the user's experience exactly: the user reads the label and then interacts with the associated field. If `getByLabelText` fails, it almost always means the field is not properly labeled — and that is a real accessibility bug, not a test problem.

### `getByPlaceholderText` — useful but limited

Placeholder text is the greyed-out hint inside an unfilled input. Some UIs use it as a substitute for a visible label, but this is a known accessibility problem: screen readers do not reliably announce placeholder text as a label, and the placeholder disappears once the user starts typing.

Use `getByPlaceholderText` only when:
- There is genuinely no label available (rare)
- The field has both a label AND a placeholder, and you specifically want to target the placeholder for some reason (uncommon)

More often, a `getByPlaceholderText` query is a sign that a label is missing from the markup.

### `getByText` — for non-interactive elements

`getByText` finds elements by their visible text content. It is most appropriate for paragraphs, headings, list items, and static display elements — not for form fields (use `getByLabelText`) or buttons (use `getByRole`).

```js
// Good use: asserting a heading or message is present
screen.getByText(/welcome back, alex/i)
screen.getByText('Error: invalid credentials')

// Less ideal: prefer getByRole('button', { name: ... })
screen.getByText('Submit') // works but misses the role check
```

`getByText` by default looks for an exact match on text content. Pass a regex for case-insensitive or partial matching. Pass `{ exact: false }` if you need substring matching against a string.

### `getByDisplayValue` — for controlled selects and textareas

`getByDisplayValue` finds a form element by its current displayed value. This is useful when you want to assert that a field currently shows a particular value — for example, after a form is pre-populated:

```js
// Finds an <input> or <select> currently displaying "Canada"
screen.getByDisplayValue('Canada')
```

### `getByAltText` and `getByTitle` — Tier 2

These exist for elements where Tier 1 queries genuinely do not apply.

`getByAltText` is primarily for images: `<img alt="Company logo">`. Because images have the role `img` and their accessible name comes from `alt`, you can actually query them with `getByRole('img', { name: /company logo/i })` — this is slightly preferable because it also verifies the role. But `getByAltText` is fine for straightforward image assertions.

`getByTitle` finds elements with a `title` attribute. The `title` attribute is accessible only in limited contexts (it shows as a tooltip on hover for sighted mouse users, but is unreliable for screen reader users). Use it only when `title` is genuinely the identifying attribute — for example, SVG elements inside icon libraries that use `<title>` as their accessible name.

### `getByTestId` — the documented last resort

`getByTestId` finds elements by their `data-testid` attribute (configurable, but this is the default). It bypasses the accessibility tree entirely and selects elements the way a developer reading the source code would — by a marker that exists only in tests.

Use it when:
- The element genuinely has no accessible role, no label, no text, and no meaningful alt text
- You have exhausted Tier 1 and Tier 2 options
- You document why — either as a comment in the test or as a note in the markup

When you reach for a test id, also write down what markup change would make it unnecessary. Often the answer is adding an `aria-label` or restructuring the element to be a proper interactive control.

---

## The workflow (copy this)

Use this procedure every time you write queries for a new component.

**1. Open the component and list every interactive or meaningful element.**

Read the JSX (or HTML). Make a list:
- What buttons are there? What do they say?
- What form fields? Are they labeled?
- What links? What do they say?
- What headings? What level?
- What images? What is their `alt`?
- What dynamic text might appear?

**2. Start with `getByRole` for every interactive element.**

For each button, link, checkbox, radio, select, and text input, write a `getByRole` query with a `name` option. Run the test. If it passes, you are done for that element.

**3. For form fields with visible labels, prefer `getByLabelText`.**

If the field has a visible `<label>`, `getByLabelText` often reads more naturally. It also verifies the label association, which `getByRole` with `name` does not explicitly test.

**4. For non-interactive display elements, use `getByText` or `getByRole('heading', { name: ... })`.**

Assert that headings, status messages, and paragraphs contain the right text. Use `getByRole('heading', { level: 2, name: /... / })` for headings where level matters.

**5. If a query fails, use `screen.debug()` before reaching for a test id.**

Print the rendered output. Ask: is the element there? Does it have a role? Does it have an accessible name? Is the name what I expected?

```js
screen.debug() // prints the full DOM
screen.debug(screen.getByRole('form')) // prints just that subtree
```

**6. If you cannot find the element with Tier 1 or Tier 2 queries, investigate the markup.**

- Is `aria-label` missing?
- Is the `<label>` not associated (missing `for` / `id` pair)?
- Is the element a `<div>` with a click handler instead of a `<button>`?
- Is the text hidden from the accessibility tree with `aria-hidden`?

Document the markup issue as a comment. Then, if you must, use `getByTestId` — but commit to fixing the markup later.

**7. Avoid `getAllByRole` unless you intend to assert quantity.**

`getAllByRole` returns an array. Use it when there are multiple elements of the same role and you want to assert a count, or when you need to target by index. But if you can distinguish elements by name, do that instead of relying on position.

---

## Produce the artifact

Below is a complete worked example. Study it, then reproduce it against your own components.

### The markup

```jsx
// LoginForm.jsx
export function LoginForm({ onSubmit }) {
  return (
    <form aria-label="Log in to your account">
      <h2>Log in</h2>

      <label htmlFor="email">Email address</label>
      <input id="email" type="text" placeholder="you@example.com" />

      <label htmlFor="password">Password</label>
      <input id="password" type="password" />

      <label>
        <input type="checkbox" />
        Remember me
      </label>

      <button type="submit">Log in</button>
      <button type="button">Forgot password?</button>
    </form>
  );
}

// SiteNav.jsx
export function SiteNav() {
  return (
    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/about">About</a>
      <a href="/pricing">Pricing</a>
      <a href="/blog">Blog</a>
      <a href="/contact">Contact</a>
    </nav>
  );
}
```

### The tests — zero test ids

```jsx
import { render, screen } from '@testing-library/react';
import { LoginForm } from './LoginForm';
import { SiteNav } from './SiteNav';

describe('LoginForm queries', () => {
  beforeEach(() => {
    render(<LoginForm onSubmit={jest.fn()} />);
  });

  test('the form landmark is findable by its label', () => {
    // The <form> has aria-label, giving it the "form" role with an accessible name.
    screen.getByRole('form', { name: /log in to your account/i });
  });

  test('the heading is findable by role and name', () => {
    // <h2> has implicit role "heading" with level 2.
    screen.getByRole('heading', { level: 2, name: /log in/i });
  });

  test('the email field is findable by its label text', () => {
    // getByLabelText verifies both that the element exists AND that
    // the label association is correct (for="email" + id="email").
    screen.getByLabelText(/email address/i);
  });

  test('the email field is also findable by role + name', () => {
    // <input type="text"> has implicit role "textbox".
    // Its accessible name comes from the associated <label>.
    screen.getByRole('textbox', { name: /email address/i });
  });

  test('the password field is findable by its label text', () => {
    // <input type="password"> does NOT have an implicit role that
    // appears in the accessibility tree as "textbox" — it is excluded
    // from some ARIA mappings. getByLabelText is the right choice here.
    screen.getByLabelText(/password/i);
  });

  test('the remember-me checkbox is findable by role + name', () => {
    // The <label> wraps the <input type="checkbox">, so the checkbox's
    // accessible name is the label's text content: "Remember me".
    screen.getByRole('checkbox', { name: /remember me/i });
  });

  test('the submit button is findable by role + name', () => {
    // Two buttons exist. We disambiguate by name.
    screen.getByRole('button', { name: /log in/i });
  });

  test('the forgot-password button is findable by role + name', () => {
    screen.getByRole('button', { name: /forgot password/i });
  });
});

describe('SiteNav queries', () => {
  beforeEach(() => {
    render(<SiteNav />);
  });

  test('the nav landmark is findable by its label', () => {
    // <nav aria-label="Main navigation"> has role "navigation".
    screen.getByRole('navigation', { name: /main navigation/i });
  });

  test('each link is findable by role + name', () => {
    // <a href> elements have implicit role "link".
    // Their accessible name is their text content.
    screen.getByRole('link', { name: /home/i });
    screen.getByRole('link', { name: /about/i });
    screen.getByRole('link', { name: /pricing/i });
    screen.getByRole('link', { name: /blog/i });
    screen.getByRole('link', { name: /contact/i });
  });

  test('there are exactly five nav links', () => {
    // When quantity matters, getAllByRole returns the array.
    const links = screen.getAllByRole('link');
    expect(links).toHaveLength(5);
  });
});
```

### Where a test id would be tempting — and what to do instead

Suppose the design adds a "close" button to a modal with no visible label text — just an `×` character:

```jsx
// Problematic markup
<button onClick={onClose}>×</button>
```

A test id is tempting here:

```js
// Fragile fallback
screen.getByTestId('modal-close-button')
```

But the right fix is to make the button accessible:

```jsx
// Fixed markup — now queryable AND accessible
<button aria-label="Close dialog" onClick={onClose}>×</button>
```

And the query becomes:

```js
screen.getByRole('button', { name: /close dialog/i })
```

This is the pattern: when a query fails, ask "what would a screen reader announce for this element?" If the answer is "nothing useful," fix the markup before fixing the test.

---

## Pitfalls

### Pitfall 1: Querying by role without a name, then being surprised by multiple matches

```js
// Fails: "Found multiple elements with the role 'button'"
screen.getByRole('button');
```

**Fix:** Always include `{ name: ... }` when there is more than one element with that role. If you truly want all of them, use `getAllByRole`.

### Pitfall 2: Using `getByText` for buttons and inputs

```js
// Works but misses the role check
screen.getByText('Submit');

// Better: confirms it is actually a button, not just any element
screen.getByRole('button', { name: /submit/i });
```

**Fix:** Reserve `getByText` for non-interactive display elements. Use `getByRole` for anything the user interacts with.

### Pitfall 3: Reaching for `getByTestId` before trying `getByRole`

This is the most common anti-pattern. Developers add `data-testid` reflexively because they learned it first, and it always works. But it bypasses the accessibility check entirely.

**Fix:** Every time you write `getByTestId`, ask: does this element have a role? Does it have a label? Would `getByRole` or `getByLabelText` work here? If the answer is "no" because the markup lacks accessible attributes, fix the markup.

### Pitfall 4: Expecting `<input type="password">` to match `getByRole('textbox')`

Password inputs are intentionally excluded from the `textbox` role in some accessibility tree implementations. Testing Library follows the spec here. If you try `getByRole('textbox', { name: /password/i })`, it may not match.

**Fix:** Use `getByLabelText(/password/i)` for password fields. It finds the element by its associated label without relying on the role.

### Pitfall 5: Forgetting that `<form>` only has the `form` role when it has an accessible name

A bare `<form>` without `aria-label` or `aria-labelledby` does not appear in the accessibility tree as a `form` landmark in many browsers. `getByRole('form')` will fail.

**Fix:** Add `aria-label` to the form: `<form aria-label="Login">`. This also improves screen reader experience for users who navigate by landmark.

### Pitfall 6: Case-sensitive name matching causing unnecessary failures

```js
// Fails if the button says "Log In" (capital I)
screen.getByRole('button', { name: 'log in' });
```

**Fix:** Use a case-insensitive regex for the `name` option:

```js
screen.getByRole('button', { name: /log in/i });
```

This also makes the test resilient to minor copy changes that do not affect behavior.

### Pitfall 7: Wrapping labels incorrectly in React (using `for` instead of `htmlFor`)

```jsx
// Wrong in JSX — "for" is a reserved word in JS
<label for="email">Email</label>

// Correct in JSX
<label htmlFor="email">Email</label>
```

**Fix:** In React, always use `htmlFor`. If the label association is broken, `getByLabelText` will throw and point you at the problem. This is a case where the test failure is the correct signal.

### Pitfall 8: Querying elements hidden with `aria-hidden`

Elements marked `aria-hidden="true"` are removed from the accessibility tree. `getByRole` will not find them — by design.

```jsx
// Not findable by role
<button aria-hidden="true">Decorative button</button>
```

**Fix:** If the element should be interactive, remove `aria-hidden`. If it truly is decorative and should not be interacted with by tests, that is appropriate behavior. But if you are adding `aria-hidden` to work around a test failure, that is a red flag — you are hiding an element from both tests and screen readers.

---

## Terms used

**Accessibility tree** — A parallel representation of the page that browsers build for assistive technologies. It contains roles, accessible names, states, and properties derived from HTML elements and ARIA attributes. `getByRole` queries this tree, not the raw DOM.

**ARIA role** — A semantic label that describes what an element is or does. Comes from the WAI-ARIA specification. HTML elements carry implicit roles (`<button>` → `button`); custom roles can be added explicitly via `role="..."`.

**Accessible name** — The human-readable label for an element as seen by assistive technology. Computed from (in priority order) `aria-labelledby`, `aria-label`, element text content, or the `title` attribute. Passed to `getByRole` via the `name` option.

**Implicit role** — The ARIA role automatically assigned to an HTML element by the browser without any explicit `role` attribute. `<a href>` → `link`, `<button>` → `button`, `<h1>`–`<h6>` → `heading`, etc.

**`getByRole(role, { name })`** — The highest-priority query in Testing Library. Finds an element by its ARIA role and optionally by its accessible name. The closest automated analog to how a screen reader user navigates.

**`getByLabelText(text)`** — Finds a form control by its associated label text. Verifies both the existence of the field and the correctness of the label association. Best choice for most form fields.

**`getByPlaceholderText(text)`** — Finds an input by its placeholder attribute. A Tier 1 query but often a sign of missing labels; use with awareness.

**`getByText(text)`** — Finds elements by their visible text content. Best for non-interactive display elements (headings, paragraphs, status messages).

**`getByDisplayValue(value)`** — Finds a form control by its current displayed value. Useful for asserting the current state of a pre-populated field.

**`getByAltText(text)`** — Finds elements (usually images) by their `alt` attribute.

**`getByTitle(text)`** — Finds elements by their `title` attribute. Tier 2; used for SVG icons and elements where no other query applies.

**`getByTestId(id)`** — Finds elements by their `data-testid` attribute. Tier 3; the last resort. Bypasses the accessibility tree entirely.

**Query priority ladder** — Testing Library's recommended ordering of queries, from most to least accessible. Using higher-priority queries simultaneously tests accessibility; using lower-priority queries (especially test ids) provides no accessibility signal.

**`name` option** — The second argument to `getByRole`, used to filter by accessible name. Accepts a string, regex, or function. Case-insensitive regexes (`/text/i`) are idiomatic.

**`level` option** — Used with `getByRole('heading', { level: N })` to filter headings by their level (1–6), corresponding to `<h1>`–`<h6>`.

---

## Going deeper

### What to study next

**`@testing-library/jest-dom` matchers** — Once you have found elements with the right queries, the matchers you use to assert on them matter just as much. `toBeInTheDocument()`, `toBeVisible()`, `toBeDisabled()`, `toHaveValue()`, and `toHaveAccessibleName()` are the ones you will use constantly. Verify the current list against the `jest-dom` documentation.

**`aria-query` and `dom-accessibility-api`** — Testing Library's `getByRole` implementation is built on these two libraries. Reading their source or docs gives you the exact role-to-element mapping and accessible name computation algorithm. This is the ground truth when you are puzzled why a query does or does not match.

**Chrome DevTools accessibility panel** — Open DevTools, select an element, go to the Accessibility tab. You will see the element's computed role, accessible name, and full accessibility tree node. This is the fastest way to debug a failing `getByRole` query in a real browser — it shows you exactly what Testing Library would see.

**`testing-library/eslint-plugin-testing-library`** — This ESLint plugin enforces the query priority rules automatically. It will warn you when you use `getByTestId` where a role-based query would work, and flag several other anti-patterns from the next rungs. Set it up alongside `eslint-plugin-jest-dom` for the full benefit.

**ARIA Authoring Practices Guide (APG)** — The W3C's practical guide to building accessible widgets. When you encounter a complex component (combobox, datepicker, tabs, accordion), the APG tells you the expected roles, keyboard interactions, and ARIA patterns — which tells you exactly what `getByRole` queries to write.

### Bridge to the next rung

You now know *which* query to use. Rung 4 sharpens *which variant* of that query — `getByRole`, `queryByRole`, `findByRole`, and their `All` forms. Each variant has different failure semantics, and choosing the wrong one produces misleading test results. The single most common mistake — asserting that something is absent using `getByRole` — is the first thing Rung 4 fixes.
