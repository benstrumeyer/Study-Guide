# Accessibility-Driven Selectors as a Forcing Function
> **Your query layer is your accessibility audit**: if you cannot select an element by role and name, a screen reader user probably cannot reach it either.

**Tier:** Advanced  ·  **Lesson handle:** Run `logRoles` (or the testing-playground suggestion tool) on a component, then make a deliberately inaccessible widget (an unlabeled icon button, a `div` acting as a button) queryable by fixing the markup — not by adding a test id. Note the accessibility bug each fix also resolves.

---

## Intuition

Imagine hiring a building inspector who only checks whether the blueprints compile. The structure might look fine on paper, but the inspector never tested whether a wheelchair can fit through the door. That is what happens when you write tests using `getByTestId`: the test passes, the build is green, and the person using a screen reader still cannot activate your "Close" button because it has no accessible name.

Testing Library's query priority — `getByRole` first, test id last — is not arbitrary style preference. It is a direct consequence of one physical fact: **the accessibility tree and the test query engine read from the same source of truth.** Both the browser's accessibility APIs (which screen readers consume) and Testing Library's `getByRole` look at the computed ARIA role and the computed accessible name of each element. If your test can find the button by role and name, an assistive technology can find it too. If your test *cannot* find it by role and name, that is a real bug — not a test-writing inconvenience to work around with a `data-testid`.

This lesson reframes the query layer as a built-in, zero-extra-cost accessibility audit that runs every time your test suite runs.

---

## What's Actually Happening

### The Accessibility Tree

Browsers build two parallel trees from your HTML: the DOM tree (what your JavaScript manipulates) and the **accessibility tree** (what assistive technologies consume). The accessibility tree is a pruned, annotated version of the DOM. Each node carries:

- A **role** — what kind of thing this is (button, textbox, checkbox, dialog, tab, listbox, etc.)
- An **accessible name** — the human-readable label for this thing
- **State** — is it checked? expanded? disabled? hidden?

Testing Library's `getByRole(role, { name })` queries against the accessibility tree, not the DOM tree. This is the mechanism that makes the test-quality/accessibility-quality correlation exact rather than approximate.

### How Roles Are Assigned

Every HTML element has an **implicit ARIA role** derived from its tag. You get these for free when you use semantic markup:

| Element | Implicit role |
|---|---|
| `<button>` | `button` |
| `<a href="...">` | `link` |
| `<input type="text">` | `textbox` |
| `<input type="checkbox">` | `checkbox` |
| `<select>` | `combobox` |
| `<ul>` / `<ol>` | `list` |
| `<li>` | `listitem` |
| `<nav>` | `navigation` |
| `<main>` | `main` |
| `<dialog>` | `dialog` |
| `<table>` | `table` |
| `<h1>`–`<h6>` | `heading` (with `level` 1–6) |

A `<div>` or `<span>` has **no implicit role**. When you make a `<div>` act as a button, you have left the accessibility tree with nothing to announce. That is an accessibility defect, and it is also why `getByRole('button')` cannot find it.

You can assign an explicit role with `role="button"`, but that is usually a sign you should have used `<button>` in the first place.

### How Accessible Names Are Computed

The accessible name is computed by the browser following the **Accessible Name and Description Computation** (ANDC) algorithm. In practice, the sources are (in rough priority order):

1. `aria-labelledby` pointing to another element's text content
2. `aria-label` attribute (a string directly on the element)
3. A `<label>` element associated via `for`/`id` or wrapping the input
4. The element's own text content (for buttons, links, headings)
5. `alt` text on images
6. `title` attribute (weakest; avoid relying on it)

A button with no text content, no `aria-label`, and no `aria-labelledby` has an **empty accessible name**. Screen readers announce it as something useless like "button." `getByRole('button', { name: /close/i })` will not find it, because there is no name to match — which is exactly the right behavior. The test failure is the bug report.

### The `hidden` Option

By default, `getByRole` only finds elements that are **not** hidden from the accessibility tree. Elements with `display: none`, `visibility: hidden`, `aria-hidden="true"`, or the `hidden` attribute are excluded. You can opt in to searching hidden elements with `{ hidden: true }`, but the default is intentional: if a user relying on a screen reader cannot reach an element, your test should not be able to reach it either without explicitly acknowledging the exception.

### Composite Widget Roles

Some UI patterns involve multiple ARIA roles working together:

- **Tabs**: A `tablist` contains `tab` elements; each `tab` controls a `tabpanel`.
- **Listbox/options**: A `listbox` contains `option` elements.
- **Dialog**: A `dialog` (or `alertdialog`) contains its content; it typically needs an accessible name via `aria-labelledby` pointing at a heading inside it.
- **Combobox**: The `combobox` role (used by `<select>` and custom dropdowns) has its own associated `listbox`.

Testing Library can query all of these: `getByRole('tab', { name: /details/i })`, `getByRole('dialog', { name: /confirm deletion/i })`, and so on. When a composite widget is hard to query this way, it is almost always because the widget is missing the ARIA scaffolding real users need.

### `logRoles` — Your X-Ray Vision

`logRoles` is a utility exported from `@testing-library/dom`. You pass it a DOM node (typically `document.body` or the `container` returned by `render`) and it prints a formatted list of every role present in that subtree, along with the elements that carry that role and their accessible names.

```js
import { logRoles } from '@testing-library/dom';
// or from your framework adapter:
// import { render, screen } from '@testing-library/react';

const { container } = render(<MyComponent />);
logRoles(container);
```

Example output:
```
button:

Name "Submit order":
<button />

Name "":
<button />   ← THIS IS THE BUG: no accessible name
```

The second button, with an empty name, is your defect. The test cannot select it by name, and a screen reader user cannot meaningfully interact with it.

### Testing Playground

The **testing-playground** browser extension (and its companion site at testing-playground.com) lets you click any element in a rendered page and immediately see:
- Which `getBy*` query Testing Library would suggest
- The computed role and accessible name
- Why a role-based query might not work (e.g., the element has no role or an empty name)

This is especially useful for complex or third-party components where the accessibility tree is not obvious from reading the source.

---

## The Workflow (Copy This)

The following procedure converts the habit "add a test id when a query fails" into the habit "fix the markup when a query fails."

**1. Render and run `logRoles`.**

In a test file (or a throwaway test), render the component and call `logRoles` on the container. Read every entry. Pay attention to any element with an empty `Name ""` or any interactive element missing from the list entirely.

```js
import { render } from '@testing-library/react';
import { logRoles } from '@testing-library/dom';
import { IconButton } from './IconButton';

test('debug: inspect roles', () => {
  const { container } = render(<IconButton icon="x" onClick={() => {}} />);
  logRoles(container);
  // This test is a scratchpad; delete or skip it after inspection.
});
```

**2. Attempt the ideal query.**

Write the query you *wish* worked: `screen.getByRole('button', { name: /close/i })`. Run the test. If it fails, the error message will tell you what roles *are* present and what names were found. Read it carefully — it is a diagnostic, not just a failure notice.

**3. Identify the root cause.**

There are three common root causes:

- **Wrong element type**: a `<div>` or `<span>` is acting as an interactive control. Fix: use the correct semantic HTML element.
- **No accessible name**: the element has the right role but an empty name. Fix: add `aria-label`, associate a `<label>`, or add visible text content.
- **Hidden from accessibility tree**: the element has `aria-hidden="true"` or `display: none` inappropriately. Fix: remove the `aria-hidden` if the element should be reachable.

**4. Fix the markup, not the test.**

Do not reach for `data-testid`. Do not add `aria-hidden` to suppress the warning on the other button. Fix the underlying markup issue. Verify that the fix is both semantically correct (it makes the HTML more accessible) and causes the desired query to pass.

**5. Confirm the accessibility win.**

For each markup fix, state (even in a code comment) what accessibility defect it resolves. This turns your test suite into a living record of accessibility improvements.

**6. Use testing-playground for discovery.**

When you are unsure what query to use for a complex widget — a custom dropdown, a date picker, a third-party modal — open testing-playground, paste the rendered HTML or use the browser extension on your dev server, click the element, and read the suggestion. Then apply the same fix if the suggestion is a test id.

---

## Produce the Artifact

Below is a worked example. Start with a broken component, go through the `logRoles` diagnostic, and arrive at fixed markup and a passing test. Work through each stage yourself on a real component in your codebase.

### Stage 1: The Broken Component

```jsx
// IconButton.jsx — BEFORE: inaccessible
export function IconButton({ onClick }) {
  return (
    <div onClick={onClick} style={{ cursor: 'pointer' }}>
      <svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">
        {/* X icon paths */}
        <path d="M18 6L6 18M6 6l12 12" />
      </svg>
    </div>
  );
}
```

This is a `<div>` with an SVG icon inside. Problems:
- `<div>` has no implicit role — it is invisible to the accessibility tree as a control
- There is no accessible name
- It is not keyboard-focusable (no `tabIndex`, no native focus semantics)
- A screen reader user has no way to discover or activate this

### Stage 2: Run `logRoles`

```js
test('debug icon button', () => {
  const { container } = render(<IconButton onClick={() => {}} />);
  logRoles(container);
});
```

Output:
```
(no output — no roles found)
```

Nothing. The entire component is invisible to the accessibility tree. `getByRole` with any argument will fail.

### Stage 3: Attempt the Ideal Query

```js
// This test is the goal — write it first, then make it pass.
test('can be activated by keyboard and screen reader users', async () => {
  const handleClick = jest.fn();
  render(<IconButton onClick={handleClick} />);

  const button = screen.getByRole('button', { name: /close/i });
  await userEvent.click(button);

  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

Running this: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "/close/i"`.

### Stage 4: Fix the Markup

```jsx
// IconButton.jsx — AFTER: accessible
export function IconButton({ onClick }) {
  return (
    <button
      type="button"
      onClick={onClick}
      aria-label="Close"
    >
      <svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">
        <path d="M18 6L6 18M6 6l12 12" />
      </svg>
    </button>
  );
}
```

Changes made and why each one matters:

| Change | Testing Library benefit | Accessibility benefit |
|---|---|---|
| `<div>` → `<button>` | Element now has `button` role | Native keyboard activation (Enter/Space), focus management |
| `type="button"` | N/A | Prevents accidental form submission in forms |
| `aria-label="Close"` | `getByRole('button', { name: /close/i })` now matches | Screen readers announce "Close, button" |
| SVG keeps `aria-hidden="true"` | Icon text not included in name computation | Screen readers skip the decorative SVG |

The test now passes. Two bugs were fixed that the test id approach would have silently ignored: the control was unreachable by keyboard, and it had no announced name.

### Stage 5: A Second Example — The `div` Acting as a Tab

```jsx
// TabBar.jsx — BEFORE: inaccessible
function TabBar({ tabs, activeTab, onChange }) {
  return (
    <div className="tab-bar">
      {tabs.map(tab => (
        <div
          key={tab.id}
          className={`tab ${activeTab === tab.id ? 'active' : ''}`}
          onClick={() => onChange(tab.id)}
        >
          {tab.label}
        </div>
      ))}
    </div>
  );
}
```

`logRoles` output for `<TabBar tabs={[{id:'a', label:'Overview'}, {id:'b', label:'Details'}]} />`:
```
(no output — no roles found)
```

The ideal test would be:
```js
screen.getByRole('tab', { name: /overview/i })
```

The fix:
```jsx
function TabBar({ tabs, activeTab, onChange }) {
  return (
    <div role="tablist" className="tab-bar">
      {tabs.map(tab => (
        <button
          key={tab.id}
          role="tab"
          aria-selected={activeTab === tab.id}
          onClick={() => onChange(tab.id)}
          className={`tab ${activeTab === tab.id ? 'active' : ''}`}
        >
          {tab.label}
        </button>
      ))}
    </div>
  );
}
```

Now `logRoles` shows:
```
tablist:

<div />

tab:

Name "Overview":
<button />

Name "Details":
<button />
```

And the test:
```js
test('switches to the Details tab', async () => {
  const handleChange = jest.fn();
  render(
    <TabBar
      tabs={[{ id: 'a', label: 'Overview' }, { id: 'b', label: 'Details' }]}
      activeTab="a"
      onChange={handleChange}
    />
  );

  await userEvent.click(screen.getByRole('tab', { name: /details/i }));
  expect(handleChange).toHaveBeenCalledWith('b');
});
```

Each failing query identified a real widget that keyboard and screen reader users could not operate.

### Stage 6: The Dialog Example

A common pattern is a modal that can be queried by its heading:

```jsx
// ConfirmModal.jsx — accessible
function ConfirmModal({ title, onConfirm, onCancel }) {
  return (
    <dialog open aria-labelledby="modal-title">
      <h2 id="modal-title">{title}</h2>
      <p>This action cannot be undone.</p>
      <button type="button" onClick={onConfirm}>Confirm</button>
      <button type="button" onClick={onCancel}>Cancel</button>
    </dialog>
  );
}
```

Test:
```js
test('confirm button triggers onConfirm', async () => {
  const onConfirm = jest.fn();
  render(
    <ConfirmModal
      title="Delete account"
      onConfirm={onConfirm}
      onCancel={() => {}}
    />
  );

  // The dialog itself is queryable by its computed name
  expect(screen.getByRole('dialog', { name: /delete account/i })).toBeInTheDocument();

  await userEvent.click(screen.getByRole('button', { name: /confirm/i }));
  expect(onConfirm).toHaveBeenCalledTimes(1);
});
```

The `aria-labelledby="modal-title"` attribute causes the dialog's accessible name to be computed from the `<h2>` content. Screen reader users hear "Delete account, dialog" when the modal opens. The test benefits from the same computation.

---

## Pitfalls

### Pitfall 1: Adding `aria-label` to suppress the test failure without fixing the real problem

```jsx
// Wrong approach
<div onClick={handleClose} aria-label="Close">
  <svg>...</svg>
</div>
```

You added `aria-label`, so now `getByRole` finds... nothing, because a `<div>` without an explicit `role` attribute still has no role. Even if you added `role="button"`, you have created a **fake button** that:
- Cannot be focused with Tab (unless you also add `tabIndex="0"`)
- Cannot be activated with Enter or Space (unless you also add `onKeyDown` handling)
- Does not receive the native disabled behavior
- Behaves inconsistently across assistive technologies

The fix is always to use `<button>`. Adding ARIA attributes to `<div>` elements is known as "ARIA theater" — the appearance of accessibility without the substance.

**Rule of thumb**: If you are adding `role=` to a `<div>` or `<span>`, you should be using a native element instead.

### Pitfall 2: Querying by `aria-label` text with `getByLabelText` when `getByRole` is available

```js
// Fragile — queries label text, not the control's role+name
screen.getByLabelText('Email address');

// Better — queries the control by its semantic role and computed name
screen.getByRole('textbox', { name: /email address/i });
```

`getByLabelText` is not wrong, but `getByRole` with a name is more precise: it confirms both that the element *is* a textbox *and* that it has the right name. `getByLabelText` would match any element with that label association, regardless of role.

### Pitfall 3: Forgetting that `getByRole` excludes hidden elements by default

```js
// A modal that is closed (display: none or aria-hidden)
screen.getByRole('dialog'); // fails — dialog is hidden

// Only use { hidden: true } if you deliberately need to find hidden elements
screen.getByRole('dialog', { hidden: true }); // finds it
```

This is usually correct behavior: you should not be asserting on elements users cannot see. If you find yourself reaching for `{ hidden: true }` regularly, ask whether the element should be hidden at all — or whether you should be asserting on the visible state instead.

### Pitfall 4: Assuming `name` in `getByRole` matches the full text only

The `name` option accepts a string (exact match, case-insensitive by default) or a regex. A plain string `"Close"` will match an element whose accessible name is exactly "Close". A regex `/close/i` is more robust across minor text changes. Use regex for labels that might have leading/trailing whitespace or vary slightly in capitalization.

### Pitfall 5: Misidentifying the accessible name source

An icon button with both `aria-label` and visible text — or an input with both `aria-label` and an associated `<label>` — may have a computed name that surprises you. `logRoles` will show you the *computed* name, which is what the browser actually uses. When in doubt, trust `logRoles` over your mental model of ARIA precedence.

### Pitfall 6: Using `getByRole('button', { name: /save/i })` when there are multiple Save buttons

If your UI has multiple "Save" buttons (e.g., one in a form header and one in the footer), this query will throw because it found multiple matches. This is not a test-writing problem — it is a UX/accessibility problem: screen reader users hearing "Save, button" twice with no distinguishing context are just as confused. The fix is to differentiate the accessible names: "Save changes" vs "Save draft", or use `aria-label` to disambiguate, or restructure the UI.

### Pitfall 7: Treating `logRoles` output as a permanent fixture

`logRoles` is a debugging tool, not something to leave in committed test files. Use it to diagnose, fix the markup, write the passing query, then remove the `logRoles` call. Leaving it in produces noisy output during normal test runs.

---

## Terms Used

**Accessibility tree**
A parallel tree structure built by the browser alongside the DOM. Assistive technologies (screen readers, switch access, etc.) consume the accessibility tree rather than the DOM directly. `getByRole` queries this tree.

**Implicit ARIA role**
The role automatically assigned to an HTML element by the browser based on its tag name. `<button>` has implicit role `button`; `<input type="checkbox">` has implicit role `checkbox`; `<div>` has no implicit role.

**Accessible name**
The human-readable label computed for an element by the browser's Accessible Name and Description Computation (ANDC) algorithm. Sources include `aria-labelledby`, `aria-label`, associated `<label>` elements, and text content.

**`aria-label`**
An attribute that directly specifies an element's accessible name as a string. Best used for elements that have no visible text content (e.g., icon buttons).

**`aria-labelledby`**
An attribute that computes an element's accessible name from the text content of one or more other elements (referenced by their `id`s). Preferred over `aria-label` when a visible label already exists in the DOM.

**`aria-hidden`**
An attribute that removes an element (and all its descendants) from the accessibility tree. Appropriate for decorative images, icons, and other elements that add no informational value for assistive technology users.

**`logRoles`**
A utility function from `@testing-library/dom` that prints the roles and accessible names of all elements in a given DOM subtree. Used as a diagnostic tool to discover what `getByRole` can see.

**Testing Playground**
A browser extension and companion website (testing-playground.com) that inspects a rendered element and suggests the appropriate Testing Library query, including the computed role and accessible name.

**ARIA theater**
The practice of adding ARIA attributes to non-semantic elements (like `<div role="button">`) to create the appearance of accessibility without the substance — missing the native keyboard behavior, focus management, and cross-AT consistency that native elements provide.

**Composite widget**
A UI pattern composed of multiple ARIA roles working together (e.g., `tablist`/`tab`/`tabpanel`, `listbox`/`option`, `combobox`/`listbox`). Each role must be present and correctly associated for assistive technologies to understand the widget's structure.

**`hidden` option**
The `{ hidden: true }` option passed to `getByRole` queries to include elements that are hidden from the accessibility tree. Off by default because hidden elements are inaccessible to screen reader users.

---

## Going Deeper

The diagnostic skills from this lesson — reading `logRoles`, tracing accessible name computation, fixing markup instead of routing around it — transfer directly to the next challenge: what to do when you cannot control the markup at all because the data comes from a network call.

**Rung 8: Mocking the Right Layer — Network, Modules, and Boundaries** picks up here. You now know how to select elements faithfully; the next question is how to feed those elements realistic data without real network calls, and why mocking at the network layer (rather than inside your component logic) keeps the same user-centric fidelity you have built up through this rung.

### Recommended next steps

- **Read the ARIA Authoring Practices Guide** (APG) at w3.org/WAI/ARIA/apg/ for the canonical patterns for complex widgets — tabs, dialogs, comboboxes, trees. Each pattern specifies the required roles, states, and keyboard interactions.
- **Install the testing-playground browser extension** and spend ten minutes clicking around your own app's dev build. For any element where the suggestion is `getByTestId`, that is a queue to investigate the markup.
- **Add `eslint-plugin-jsx-a11y`** to your project. It catches many of the same issues at write time — missing `alt`, non-interactive elements with click handlers, inputs without labels — before you even run a test.
- **Run axe-core** (via `@axe-core/react` or `jest-axe`) as a complementary check. Where `getByRole` catches queryability problems, axe catches a broader range of WCAG violations. The two tools are complementary: Testing Library's query layer tests behavior; axe tests the structural rules.
- **Practice the substitution test**: any time you write `getByTestId`, ask "what would have to be true about this markup for `getByRole` to work instead?" If the answer is "it would need to be a real button with a real label," that is your fix.
