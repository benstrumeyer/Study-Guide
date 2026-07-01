# Locators and Web-First Assertions
> **Lazy queries and retrying expectations**: Role-based locators eliminate more flake than any other single change; web-first assertions keep retrying until they are true.

**Tier:** Novice  ·  **Lesson handle:** Convert a suite of CSS/XPath selectors and non-retrying expects into role-based locators with web-first assertions, and resolve every strict-mode violation without resorting to `.first()`.

---

## Intuition

Imagine you are a friend who volunteers to pick up a coffee order. You walk into the café and look for "the person in the red coat." You do not photograph the café the moment you arrive and then stare at that photograph — you look at the room as it actually is, right now. If the person stepped outside and came back, you would still find them. If two people walked in wearing red coats, you would stop and ask which one.

A Playwright **Locator** works exactly like that. It is a description of an element, not a captured reference to one. Every time you perform an action through a locator — click, fill, check its text — Playwright re-queries the DOM from scratch using your description. The element does not need to be present when you write the locator; it only needs to be present when the action fires.

Compare that to what most people intuitively reach for: a CSS selector like `#submit-btn` or an XPath like `//div[@class='modal']//button[2]`. Those descriptions are implementation details. When a designer renames a class or adds a wrapper div, the selector breaks — not because the button moved, but because the selector was never talking about "the button the user clicks to submit." It was talking about "the second button inside a div that has exactly this class name." That is a contract with the implementation, not with the interface.

Role-based locators — `getByRole('button', { name: 'Submit' })` — describe elements the same way a screen reader does: by what they *are* and what they *say*. They survive most visual redesigns. They also document intent inline: a reader of your test immediately knows which element is meant.

Web-first assertions carry the same philosophy one level further. When you write `await expect(locator).toHaveText('Welcome back')`, Playwright does not read the text once and fail if it is wrong. It reads the text, checks, reads again, checks again, for up to the configured assertion timeout (5 seconds by default — check current docs for your version). The page gets time to finish what it is doing. The assertion is a contract with the eventual state, not the instantaneous state.

These two ideas — lazy re-querying locators and retrying assertions — are the core of rung 3.

---

## What's actually happening

### The Locator object

`page.getByRole('button', { name: 'Submit' })` returns a `Locator` object immediately. Nothing happens to the DOM at that point. The locator holds a recipe: "find all elements whose computed ARIA role is `button` and whose accessible name contains or equals `Submit`."

When you subsequently call `.click()`, `.fill()`, `.textContent()`, or pass the locator to `expect()`, Playwright evaluates that recipe against the live DOM at that moment. The evaluation is repeated on each retry during auto-waiting (covered in rung 2) and on each polling cycle during assertion retrying.

This is why locators are called "lazy." They are queries, not results.

### Strictness

Playwright enforces **strict mode** on all locator actions. If a locator recipe matches more than one element when an action is attempted, Playwright throws a `strict mode violation` error rather than silently operating on the first match. This is intentional: if your locator is ambiguous, your test was probably testing the wrong thing. Strict mode surfaces that problem immediately.

Strict mode does *not* prevent you from using locators that match multiple elements when you explicitly work with them as a list — `.all()`, `.count()`, `.nth()` — but it does prevent ambiguous single-element actions.

### The user-facing locator ladder

Playwright's official documentation and built-in code generator recommend locators in roughly this priority order, from most to least preferred:

1. **`getByRole(role, { name })`** — maps to ARIA roles and accessible names. Works for buttons, links, headings, checkboxes, comboboxes, textboxes, and everything the accessibility tree exposes. This is the default choice.
2. **`getByLabel(text)`** — locates form controls by the text of their associated `<label>`. Ideal for inputs where role alone does not disambiguate.
3. **`getByPlaceholder(text)`** — locates inputs by their placeholder attribute. Useful when no label is present (though label-less inputs are an accessibility problem worth fixing).
4. **`getByText(text)`** — locates elements by their visible text content. Best for paragraphs, headings, and non-interactive elements where role is not relevant.
5. **`getByAltText(text)`** — locates images by their `alt` attribute.
6. **`getByTitle(text)`** — locates elements by their `title` attribute.
7. **`getByTestId(id)`** — locates by the value of a `data-testid` attribute (configurable). The deliberate escape hatch.

CSS and XPath selectors are still supported via `page.locator('css=...')` and `page.locator('xpath=...')`, but they are the last resort. Use them only when no user-facing locator can reach the element.

### `getByTestId` — the escape hatch

When an element has no accessible role, no label, no meaningful text, and no alt — a custom icon button, a drag handle, a canvas — `getByTestId` is the right answer. Add a `data-testid` attribute to that element in the application code and query it by name. The attribute name is configurable via `playwright.config.ts` (`testIdAttribute` in `use`), defaulting to `data-testid`.

This is not a cop-out. The Playwright team explicitly positions `getByTestId` as a deliberate, stable coupling point — a contract between your app and your tests. The key discipline is: use it only when the semantic alternatives genuinely do not apply, and never use it as a shortcut to avoid thinking about semantics.

### Filtering and chaining

Two locators in the same scope can be composed:

- **Chaining** narrows scope. `page.getByRole('listitem').getByRole('button', { name: 'Delete' })` first finds all list items, then within each one finds a Delete button. Because the outer locator returns a collection, each action on the chained locator is scoped to that sub-tree.
- **`locator.filter({ hasText, has })`** narrows a locator by an additional condition. `page.getByRole('listitem').filter({ hasText: 'Alice' })` returns only the list item(s) that contain the text "Alice." The `has` option accepts another locator: `.filter({ has: page.getByRole('checkbox', { checked: true }) })`.
- **`locator.and(other)`** narrows a locator by requiring *both* conditions to match the same element. Useful when you need to combine two independent locators that both point at the same node.
- **`locator.or(other)`** returns a locator that matches *either* condition. Use this when a page can be in one of two valid states and you want to branch on whichever is present — though heavy use signals unclear test intent.

### Web-first assertions

`expect(locator).toBeVisible()`, `expect(locator).toHaveText('...')`, `expect(locator).toHaveValue('...')`, and all their siblings are **web-first assertions**. They:

- Re-evaluate the locator on each polling cycle.
- Retry the check until it passes or the assertion timeout expires.
- Throw a meaningful error on timeout that includes what was expected, what was actually found, and a snapshot of the element.

The default assertion timeout is 5 seconds (check current docs for the exact default in your version and how to set `expect.timeout` in `playwright.config.ts`).

Negated forms (`expect(locator).not.toBeVisible()`) also retry — they keep polling until the element is *not* visible, or time out.

**Non-retrying expectations** — things like `expect(value).toBe(x)` where `value` is a plain JavaScript value you already extracted — check once and fail immediately if wrong. They have their place (asserting the result of `await locator.count()` or `await locator.getAttribute('href')`), but using them on dynamic content is a common source of flake. The rule of thumb: if the left side is a `Locator`, use a web-first assertion. If the left side is a resolved value, a plain Jest-style assertion is fine.

Key web-first assertions to know:

| Assertion | What it checks |
|---|---|
| `toBeVisible()` | Element is attached to DOM and visible (not `display:none`, not `visibility:hidden`, not zero size) |
| `toBeHidden()` | Element is not visible (negation of above) |
| `toBeEnabled()` / `toBeDisabled()` | Form control enabled/disabled state |
| `toBeChecked()` | Checkbox or radio is checked |
| `toHaveText(str \| RegExp)` | Element's visible text matches (substring or exact, configurable) |
| `toHaveValue(str)` | Input/textarea/select current value |
| `toHaveCount(n)` | Locator matches exactly n elements |
| `toHaveAttribute(name, value)` | Element has an attribute with the given value |
| `toHaveClass(str)` | Element has a class (among others) |
| `toHaveURL(str \| RegExp)` | Page URL matches |
| `toHaveTitle(str \| RegExp)` | Page title matches |

---

## The workflow (copy this)

Work through this in order every time you write or convert a locator.

**Step 1 — Name what you are trying to find in user terms.**
Ask: what would a person with a screen reader call this element? "The Submit button." "The Email address field." "The list of search results." "The image of a golden retriever." If you can answer this, a semantic locator exists.

**Step 2 — Pick the highest locator on the ladder.**
```
role available?          → getByRole(role, { name })
associated label?        → getByLabel(text)
placeholder only?        → getByPlaceholder(text)
visible text content?    → getByText(text)
image alt?               → getByAltText(text)
title attribute?         → getByTitle(text)
none of the above?       → add data-testid, use getByTestId
```

**Step 3 — Check for strict mode violations.**
Run the test. If you see "strict mode violation: locator resolved to N elements," do not reach for `.first()`. Instead:
- Add `{ name }` or `{ exact: true }` to your `getByRole` call.
- Chain from a more specific parent: `page.getByRole('dialog').getByRole('button', { name: 'Confirm' })`.
- Use `.filter({ hasText })` to narrow the match.
- Only after all else fails, use `.nth(n)` — and document *why*.

**Step 4 — Pair every locator with a web-first assertion before acting.**
If you click a button and then want to confirm a result, do not extract a value and assert it. Point `expect` at a locator:
```ts
await page.getByRole('button', { name: 'Submit' }).click();
await expect(page.getByRole('status')).toHaveText('Order placed');
```

**Step 5 — Delete hard-coded waits.**
If you see `await page.waitForTimeout(2000)` anywhere near a web-first assertion, delete it. The assertion is already waiting. The sleep is noise that makes the suite slower without making it more reliable.

**Step 6 — Verify the negative case retries correctly.**
For elements that disappear (spinners, toasts, overlays), use `not` forms:
```ts
await expect(page.getByRole('status', { name: 'Loading' })).not.toBeVisible();
```
This will keep retrying until the spinner is gone, not just check once.

---

## Produce the artifact

Below is a before/after conversion exercise. Study the "before" block — it is a realistic but flaky test written the way many people first write Playwright tests. Rewrite it using the workflow above. The "after" block follows.

### Before (fragile)

```ts
// tests/checkout.spec.ts  — BEFORE

test('completes checkout', async ({ page }) => {
  await page.goto('/shop');

  // CSS selector tied to implementation detail
  await page.click('.product-card:first-child button.add-to-cart');

  // XPath — brittle and unreadable
  await page.click('//header//a[contains(@href, "/cart")]');

  // Non-retrying assertion on dynamic content — flaky
  const count = await page.$eval('.cart-badge', el => el.textContent);
  expect(count).toBe('1');

  // Raw CSS selector
  await page.click('#proceed-to-checkout');

  // Hard-coded sleep masking a race condition
  await page.waitForTimeout(2000);

  // Fragile XPath for a label-less input
  await page.fill('//input[@name="email"]', 'alice@example.com');

  // Checking text by extracting and comparing once
  const confirm = await page.textContent('.confirmation-banner');
  expect(confirm).toContain('Order placed');
});
```

### After (robust)

```ts
// tests/checkout.spec.ts  — AFTER

test('completes checkout', async ({ page }) => {
  await page.goto('/shop');

  // Role + accessible name: survives CSS redesign
  await page.getByRole('button', { name: 'Add to cart' }).first().click();
  // Note: .first() is justified here because we deliberately want the first
  // product. Document it: there are multiple "Add to cart" buttons by design.

  // Navigation link by its visible text
  await page.getByRole('link', { name: 'Cart' }).click();

  // Web-first assertion: retries until the badge shows 1
  await expect(page.getByRole('status', { name: 'Cart count' })).toHaveText('1');

  // Role-based for the CTA button
  await page.getByRole('button', { name: 'Proceed to checkout' }).click();

  // Label-based locator for the email field — no sleep needed
  await page.getByLabel('Email address').fill('alice@example.com');

  // Web-first assertion on the confirmation banner: retries until visible
  await expect(page.getByRole('alert')).toHaveText(/Order placed/);
});
```

### A filtering example

Suppose you have a table of orders and want to assert the status of a specific one:

```ts
const aliceRow = page
  .getByRole('row')
  .filter({ hasText: 'Alice Johnson' });

// Narrow to the status cell within that row
await expect(aliceRow.getByRole('cell', { name: /shipped/i })).toBeVisible();
```

No index math. No fragile nth-child. If the table reorders, the test still finds Alice's row.

### A `getByTestId` example

An icon-only "close drawer" button has no visible text and no accessible name (a bug worth filing, but you still need a test):

```html
<button data-testid="close-drawer" aria-label="Close">
  <svg>...</svg>
</button>
```

```ts
await page.getByTestId('close-drawer').click();
// Prefer fixing the aria-label and then using:
// await page.getByRole('button', { name: 'Close' }).click();
```

Leave a comment in the test explaining why `getByTestId` was necessary. It is a sign that the accessibility contract needs attention.

---

## Pitfalls

### Pitfall 1: Resolving strict mode violations with `.first()`

**Mistake:**
```ts
await page.getByRole('button', { name: 'Delete' }).first().click();
```
**Why it hurts:** `.first()` silently picks whichever Delete button appears first in the DOM. If the layout changes, you test a different element with no warning.

**Fix:** Narrow the locator instead.
```ts
// Scope to the correct list item first
await page
  .getByRole('listitem')
  .filter({ hasText: 'Draft post — March 2025' })
  .getByRole('button', { name: 'Delete' })
  .click();
```
If you genuinely mean "the first one in the list by design," add a comment saying so and consider whether `.nth(0)` is clearer than `.first()` for communicating intent.

---

### Pitfall 2: Using `expect(await locator.textContent())` instead of `toHaveText`

**Mistake:**
```ts
expect(await page.locator('.status').textContent()).toBe('Done');
```
**Why it hurts:** `textContent()` resolves the text at a single point in time. If the status updates asynchronously, this assertion runs before the update arrives and fails — or worse, passes on a stale value.

**Fix:**
```ts
await expect(page.locator('.status')).toHaveText('Done');
```
The web-first form retries until the text matches.

---

### Pitfall 3: Chaining locators when you meant to filter

**Mistake:**
```ts
// Tries to find a listitem inside a listitem — structural mismatch
page.getByRole('listitem').getByRole('listitem');
```
**Why it hurts:** Chaining queries nested DOM trees. If your intent is "find the list item that has certain content," use `.filter()` not a second `.getByRole('listitem')`.

**Fix:**
```ts
page.getByRole('listitem').filter({ hasText: 'Alice' });
```

---

### Pitfall 4: Asserting `toHaveText` with the full trimmed string when only a substring is needed

**Mistake:**
```ts
await expect(page.getByRole('paragraph')).toHaveText('Error: email is required');
// Fails because the paragraph also has trailing whitespace or extra content
```
**Fix options:**
- Pass a `RegExp`: `toHaveText(/email is required/i)` — matches substring, case-insensitive.
- Pass `{ exact: false }` option for substring matching.
- Use `toContainText('email is required')` if you want the element to *contain* the text among other content.

---

### Pitfall 5: Forgetting that `not` assertions also retry

Many people write:
```ts
// Waits 2 seconds hoping the spinner is gone
await page.waitForTimeout(2000);
expect(await page.locator('.spinner').isVisible()).toBe(false);
```
The `not` web-first assertion makes this obsolete:
```ts
await expect(page.locator('.spinner')).not.toBeVisible();
```
This keeps checking until the spinner disappears, or reports a clean timeout message if it never does. No sleep. No magic number.

---

### Pitfall 6: Using CSS attribute selectors when `getByTestId` exists

**Mistake:**
```ts
page.locator('[data-testid="submit-btn"]')
```
**Fix:**
```ts
page.getByTestId('submit-btn')
```
`getByTestId` is the idiomatic form. It uses the configured attribute name automatically, so if your team ever changes from `data-testid` to `data-qa`, a single config change updates all tests rather than a global find-and-replace.

---

### Pitfall 7: Adjusting assertion timeout with `waitForTimeout` instead of the `timeout` option

**Mistake:**
```ts
await page.waitForTimeout(10_000); // "give it more time"
await expect(locator).toHaveText('Done');
```
**Fix:** Pass the timeout directly to the assertion:
```ts
await expect(locator).toHaveText('Done', { timeout: 10_000 });
```
Or set it globally in `playwright.config.ts`:
```ts
expect: { timeout: 10_000 }
```
The sleep approach makes all subsequent assertions slower; the option makes only *this* assertion more patient.

---

## Terms used

**Locator**
An object that holds a description (recipe) for finding one or more elements. The DOM is not queried until an action or assertion is performed. Every use re-evaluates the recipe against the current DOM.

**Strict mode**
Playwright's default behavior of throwing a `strict mode violation` error when a locator action targets an element but the recipe matches more than one node. Prevents silent wrong-element bugs.

**Strict mode violation**
The error thrown when a locator resolves to more than one element during an action that expects exactly one. Resolved by narrowing the locator, not by appending `.first()`.

**`getByRole(role, options)`**
Locates elements by their computed ARIA role and optionally their accessible name. The highest-priority user-facing locator.

**`getByLabel(text)`**
Locates form controls by the text content of their associated `<label>` element. Works with `for`/`id` linking and with label elements that wrap the input.

**`getByPlaceholder(text)`**
Locates inputs by their `placeholder` attribute value.

**`getByText(text)`**
Locates elements by their visible text content. Accepts a string (exact or substring) or a `RegExp`.

**`getByAltText(text)`**
Locates image elements (and others with an `alt` attribute) by their alt text.

**`getByTitle(text)`**
Locates elements by their `title` attribute.

**`getByTestId(id)`**
Locates elements by their `data-testid` attribute (or whichever attribute is configured in `testIdAttribute`). The deliberate escape hatch for elements with no accessible semantics.

**`locator.filter(options)`**
Narrows an existing locator by `hasText` (string or regex) or `has` (another locator). Returns a new locator that matches only elements satisfying both the original recipe and the filter condition.

**`locator.and(other)`**
Returns a new locator that matches elements satisfying *both* the original recipe and `other`. Both locators must match the same element.

**`locator.or(other)`**
Returns a new locator that matches elements satisfying *either* the original recipe or `other`. Useful for pages with multiple valid states.

**Web-first assertion**
An `expect(locator).toXxx()` assertion that polls the locator and retries the check until the condition is satisfied or the assertion timeout expires. Contrasted with a plain one-shot assertion on an already-resolved value.

**Assertion timeout**
The maximum time a web-first assertion will keep retrying before throwing. Defaults to 5 seconds (verify in current docs). Configurable globally via `expect.timeout` in `playwright.config.ts` or per-assertion via `{ timeout }`.

**`toHaveText(expected)`**
Web-first assertion that passes when the locator's element contains text matching `expected` (string or RegExp). Retries until match or timeout.

**`toBeVisible()`**
Web-first assertion that passes when the locator's element is attached to the DOM and visible (not hidden by CSS). Retries until visible or timeout.

**`toHaveValue(value)`**
Web-first assertion that passes when a form control's current value matches `value`. Use instead of extracting `inputValue()` and asserting once.

**`toContainText(text)`**
Web-first assertion that passes when the element's text content *contains* `text` as a substring (looser than `toHaveText`).

---

## Going deeper

You now have locators and assertions as your primary tool. Two natural next problems appear as a suite grows:

- **Setup repetition.** Every test navigates to the same page, logs in, maybe seeds data. That logic belongs somewhere reusable. In rung 4 (Fixtures and Test Isolation) you will move shared setup out of `beforeEach` hooks and into typed, dependency-resolved fixtures — the composable, observable way to express what each test needs.

- **Object sprawl.** As more tests share the same locators, you find yourself copying `page.getByRole('button', { name: 'Submit' })` in five files. In rung 5 (Page Object Model) you will learn to encapsulate locators and user-meaningful actions behind thin, intent-focused objects, wired in through those same fixtures.

The bridge to rung 4 is the question: once you have solid locators and assertions, how do you share the *state* those tests depend on — a logged-in session, a seeded database, an authenticated API token — without duplicating `beforeEach` blocks or hiding side effects in helpers no one notices?

---

*Sources consulted: [Locators | Playwright](https://playwright.dev/docs/locators) · [LocatorAssertions | Playwright](https://playwright.dev/docs/api/class-locatorassertions) · [Assertions | Playwright](https://playwright.dev/docs/test-assertions) · [Best Practices | Playwright](https://playwright.dev/docs/best-practices) · [Other locators | Playwright](https://playwright.dev/docs/other-locators)*
