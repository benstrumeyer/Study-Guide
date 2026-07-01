# Render, Screen, and Reading the Output
> **The basic test loop**: mount a component, inspect what landed in the DOM, assert what a user would see.

**Tier:** Beginner  ·  **Lesson handle:** Set up a minimal test file from scratch: render a simple component, use `screen` plus a DOM-aware matcher to assert a heading is visible, and use `screen.debug()` to print the rendered output. Confirm tests clean up so a second test starts from an empty document.

---

## Intuition

Imagine you are a QA engineer sitting at a desk with a browser open. Your job is brutally simple: you load the page, you look at what is on screen, and you decide whether it is correct. You do not care what hooks fired, what state was set, or what the component's internal variables are called. You look at the page. You assert on what you see.

Testing Library hands you a programmatic version of that same desk. The `render()` call is equivalent to loading the page — it mounts your component into a real (but minimal) DOM environment. The `screen` object is your eyes — it exposes a set of query methods that search that DOM for elements the way a human or an assistive technology would. The DOM-aware matchers from `@testing-library/jest-dom` are your verdict — they let you write assertions that read like plain English sentences: "this element should be visible," "this element should have this text."

That is the entire loop. Everything else in Testing Library is a refinement of one of those three steps.

Here is the analogy that makes the ordering stick: think of a theater performance.

- **`render()`** is the stage crew raising the curtain. The set is built, the actors are in position, the lights are on. Something is now visible to an audience.
- **`screen`** is the audience member scanning the stage. They do not peek behind the curtain or read the director's notes. They look at what is in front of them and find the elements they want to evaluate.
- **The matchers** are the critic writing the review. "The lead actor was visible and delivered the right line." Pass. "The lead actor was missing." Fail.

Once that picture is vivid, the mechanics follow naturally.

---

## What's actually happening

### The test environment: jsdom

When you run a Testing Library test in Jest (or Vitest), your code does not run in a real browser. It runs in Node.js, with a package called **jsdom** — a JavaScript implementation of the browser's DOM APIs — providing the illusion of a document. You get `document`, `window`, `document.body`, `querySelector`, event dispatch, and most of what you need to simulate a user experience, all without launching a browser process.

This is important because it means your component actually mounts into a real `document.body`. The HTML it produces really exists as DOM nodes. Queries really traverse those nodes. This is not a shallow snapshot; it is a living tree that you can poke, click, and inspect.

### What `render()` does

```js
import { render } from '@testing-library/react'; // or /vue, /svelte, etc.

render(<Greeting name="Alice" />);
```

Under the hood, `render()`:

1. Creates a `div` container (by default).
2. Appends that container to `document.body`.
3. Mounts your component into the container using the framework's own rendering mechanism — `ReactDOM.createRoot` in React 18+, for example.
4. Returns a handful of utilities: `container` (the div), `baseElement` (usually `document.body`), and a set of bound query functions.

The component is now alive. Effects have run. The DOM reflects the initial render.

### The `screen` object

`screen` is imported directly from `@testing-library/react` (or whichever framework binding you use). It is a collection of query functions pre-bound to `document.body`. Every query you could call on `screen` — `getByRole`, `getByText`, `getByLabelText`, and so on — searches the entire document body, not just the container div from the most recent `render()` call.

```js
import { render, screen } from '@testing-library/react';
```

This is why `screen` is preferred over destructuring queries from `render()`'s return value. The older pattern looked like this:

```js
// Older pattern — avoid this
const { getByRole } = render(<Greeting name="Alice" />);
const heading = getByRole('heading');
```

The newer, idiomatic pattern is:

```js
// Idiomatic — use this
render(<Greeting name="Alice" />);
const heading = screen.getByRole('heading');
```

The difference is subtle but meaningful. When you destructure from `render()`, the bound queries are scoped to that specific render's container. When you use `screen`, queries always search `document.body` — which is the truthful, complete picture of what is visible to the user right now, across any number of portals, teleports, or render calls. It also makes every query call visually distinct and easy to search for in a file: you can grep for `screen.` and immediately see all the DOM interactions.

There is also a practical benefit: `screen` works the same way regardless of how many components you have rendered. If a component renders a modal into a portal (which appends to `document.body` outside the container), `screen` finds it; the destructured queries from a specific container may not.

### DOM-aware matchers: `@testing-library/jest-dom`

The standard Jest matchers (`toBe`, `toEqual`, `toBeTruthy`) are designed for plain JavaScript values. They know nothing about DOM nodes. Asserting visibility with them is awkward:

```js
// Without jest-dom — clunky and opaque
expect(heading).not.toBeNull();
expect(heading.textContent).toBe('Hello, Alice');
```

`@testing-library/jest-dom` extends Jest's `expect` with a set of matchers that understand DOM nodes:

```js
// With jest-dom — reads like a sentence
expect(heading).toBeInTheDocument();
expect(heading).toBeVisible();
expect(heading).toHaveTextContent('Hello, Alice');
```

These matchers also produce better failure messages. When `toBeInTheDocument()` fails, the error tells you the element was not found in the document. When `toHaveTextContent()` fails, it shows you the expected text and the actual text side by side. This makes debugging dramatically faster.

You wire up `jest-dom` once, in a setup file:

```js
// jest.setup.js (or vitest.setup.ts)
import '@testing-library/jest-dom';
```

Then point your test config at that file:

```js
// jest.config.js
module.exports = {
  setupFilesAfterFramework: ['./jest.setup.js'],
  // ...
};
```

After that, every test in the suite has access to the extended matchers automatically.

### Automatic cleanup

Between tests, Testing Library runs `cleanup()` automatically. This unmounts any components rendered during the previous test and removes their containers from `document.body`. The result: every test starts from a blank document. You do not have to call `cleanup()` yourself in `afterEach` — it is wired in automatically when you import from the framework binding.

This automatic cleanup is what makes tests independent. Without it, DOM nodes from one test would bleed into the next, causing intermittent failures that are maddening to debug.

### `screen.debug()` — your first debugging tool

When a query fails, your first move should be to call `screen.debug()` before the failing query. This prints the current state of `document.body` to the console, formatted as readable HTML:

```js
render(<MyComponent />);
screen.debug(); // prints the full DOM
```

You can also pass a specific element:

```js
const form = screen.getByRole('form');
screen.debug(form); // prints just the form subtree
```

The output looks like this:

```html
<body>
  <div>
    <h1>
      Hello, Alice
    </h1>
    <p>
      Welcome back.
    </p>
  </div>
</body>
```

This is the ground truth. If your query is failing and you cannot figure out why, `screen.debug()` shows you exactly what is in the DOM at that moment. The element you expect to be there either is there (meaning your query is wrong) or is not (meaning your component did not render it). Either way, you have a concrete next step.

---

## The workflow (copy this)

This is the procedure to follow every time you write a new test from scratch.

**1. Install and configure the tools (once per project)**

```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom
# or: @testing-library/vue, @testing-library/svelte, etc.
```

Create a setup file if one does not exist:

```js
// jest.setup.js
import '@testing-library/jest-dom';
```

Point your test config at it:

```js
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterFramework: ['./jest.setup.js'],
};
```

Check your framework binding's README for the currently recommended configuration — specifics change between major versions.

**2. Write the component under test**

Keep it small for your first test. Resist the urge to test something complex before you have confirmed the loop works.

```jsx
// src/Greeting.jsx
export function Greeting({ name }) {
  return (
    <div>
      <h1>Hello, {name}</h1>
      <p>Welcome back.</p>
    </div>
  );
}
```

**3. Create the test file**

```js
// src/Greeting.test.jsx
import { render, screen } from '@testing-library/react';
import { Greeting } from './Greeting';
```

**4. Write the first test — render and debug**

Before asserting anything, render the component and call `screen.debug()`. Run the test. Read the output. Confirm the DOM looks like what you expect.

```js
test('renders a greeting heading', () => {
  render(<Greeting name="Alice" />);
  screen.debug(); // <-- read this output first
});
```

**5. Add the assertion**

Once you can see the heading in the debug output, write the query and the assertion:

```js
test('renders a greeting heading', () => {
  render(<Greeting name="Alice" />);
  const heading = screen.getByRole('heading', { name: /hello, alice/i });
  expect(heading).toBeVisible();
});
```

Remove or comment out `screen.debug()` once the test is passing. Leave it in during active debugging.

**6. Confirm cleanup by writing a second test**

Write a second test that renders a different component or the same component with different props. If cleanup is working, the second test should start from an empty document and not see anything from the first test.

```js
test('renders a different name', () => {
  render(<Greeting name="Bob" />);
  // If the DOM were dirty from the previous test, this would find two headings
  // and getByRole would throw because it expects exactly one match.
  const heading = screen.getByRole('heading', { name: /hello, bob/i });
  expect(heading).toBeInTheDocument();
});
```

If you see an error like "Found multiple elements with the role heading," cleanup is not running. Check your setup file configuration.

---

## Produce the artifact

Here is the complete, minimal test file you should be able to produce from scratch after this lesson. Fill in the component path; everything else is a direct copy.

```jsx
// src/Greeting.test.jsx
import { render, screen } from '@testing-library/react';
import '@testing-library/jest-dom'; // can be omitted if wired via setup file
import { Greeting } from './Greeting';

// First test: the basic render → query → assert loop
test('renders the greeting heading with the correct name', () => {
  render(<Greeting name="Alice" />);

  // Uncomment the next line any time a query fails and you need to see the DOM:
  // screen.debug();

  const heading = screen.getByRole('heading', { name: /hello, alice/i });
  expect(heading).toBeVisible();
});

// Second test: confirms cleanup ran between tests
test('renders a different name without contamination from the previous test', () => {
  render(<Greeting name="Bob" />);

  // If cleanup failed, there would be two headings and getByRole would throw.
  const heading = screen.getByRole('heading', { name: /hello, bob/i });
  expect(heading).toBeInTheDocument();
  expect(heading).toHaveTextContent('Hello, Bob');
});
```

Run this with `npx jest` (or `npx vitest`). Both tests should pass, and you should see no output from `screen.debug()` because that line is commented out.

Now un-comment `screen.debug()` in the first test and run again. Read the printed HTML. This is the habit you want to build: whenever a query fails in the future, the first thing you reach for is `screen.debug()`, not the component source code.

---

## Pitfalls

### Forgetting to import `@testing-library/jest-dom`

**Symptom:** `TypeError: expect(...).toBeInTheDocument is not a function`

**Cause:** The jest-dom matchers are not loaded.

**Fix:** Either import `@testing-library/jest-dom` in your setup file and register it in `setupFilesAfterFramework`, or add the import at the top of each test file. The setup file approach is strongly preferred — you should not have to remember to import it in every file.

---

### Using the destructured queries from `render()` instead of `screen`

**Symptom:** Tests work in isolation but silently miss elements rendered into portals or by sibling `render()` calls.

**Cause:** The destructured queries (`const { getByRole } = render(...)`) are scoped to the container div, not `document.body`.

**Fix:** Always import and use `screen`. Delete the destructured query variables. The habit is: `import { render, screen }` — always both, always from the same import.

---

### Calling `screen.debug()` and leaving it in committed code

**Symptom:** Every test run floods the console with HTML, making it hard to see real failures.

**Cause:** `screen.debug()` calls left in after debugging.

**Fix:** Treat `screen.debug()` like a `console.log` you left in by accident. Add it when you need it, remove it when you are done. Some teams lint for `screen.debug()` calls in CI.

---

### Assuming `render()` is synchronous about all side effects

**Symptom:** An element that appears after a `useEffect` or a data fetch is not in the DOM immediately after `render()`.

**Cause:** `render()` mounts the component and flushes synchronous rendering, but asynchronous effects (data fetching, timers, lazy imports) have not resolved yet.

**Fix:** This is the right instinct — you have hit the edge of what this lesson covers. Async UI testing is the subject of Lesson 6. For now, stick to components that render their content synchronously (props-only, no fetching). The fix for async is `findBy` queries and `waitFor`, not calling `render()` differently.

---

### Not configuring `testEnvironment: 'jsdom'`

**Symptom:** `document is not defined` or `ReferenceError: window is not defined`

**Cause:** Jest defaults to the `node` test environment in recent versions. The `node` environment has no DOM.

**Fix:** Add `testEnvironment: 'jsdom'` to your Jest config, or add `@jest-environment jsdom` as a docblock comment at the top of the test file:

```js
/**
 * @jest-environment jsdom
 */
import { render, screen } from '@testing-library/react';
// ...
```

Vitest uses `happy-dom` or `jsdom` depending on config; check your `vite.config.ts` for the `test.environment` field.

---

### Querying before `render()` has been called

**Symptom:** `TestingLibraryElementError: Unable to find an element...` even though the component clearly renders the element.

**Cause:** The `screen.getByRole(...)` call appears before `render()` in the test body (easy to do when copy-pasting).

**Fix:** The order is always: `render()` first, then query, then assert. Reading the test top-to-bottom should tell the story in the same order as the user's experience.

---

### Relying on `container` for assertions

**Symptom:** Tests pass but are fragile; elements inside portals or modals are not found.

**Cause:** Using `container.querySelector(...)` instead of `screen` queries. `container` is the div that `render()` created — it does not include the full `document.body`.

**Fix:** Use `screen` queries. They search `document.body` and find everything. Reserve `container` for the rare cases where you need to assert on the container element itself (e.g., checking a CSS class on the wrapper div), not for finding elements inside the rendered output.

---

## Terms used

**`render()`**
The Testing Library function that mounts a component into a DOM container appended to `document.body`. It is the first step in every test, equivalent to a user loading the page.

**`screen`**
An object exported from Testing Library that provides query methods pre-bound to `document.body`. It is the canonical surface for querying the DOM in a test. Prefer it over destructuring queries from `render()`'s return value.

**jsdom**
A JavaScript implementation of the browser's DOM APIs that runs inside Node.js. It is the test environment that makes `document`, `window`, and DOM node traversal available without a real browser.

**`@testing-library/jest-dom`**
A package that extends Jest's `expect` with DOM-aware matchers: `toBeInTheDocument`, `toBeVisible`, `toHaveTextContent`, `toHaveValue`, and many others. Must be imported or configured in a setup file.

**`toBeInTheDocument()`**
A jest-dom matcher that passes if the element exists somewhere in `document.body`. It is the baseline existence check.

**`toBeVisible()`**
A jest-dom matcher that passes if the element and all its ancestors are rendered visibly — not hidden by `display: none`, `visibility: hidden`, `opacity: 0`, or the `hidden` attribute. Stricter than `toBeInTheDocument()`.

**`toHaveTextContent(text)`**
A jest-dom matcher that passes if the element's text content matches the given string or regex. Case-sensitive by default; use a regex with the `i` flag for case-insensitive matching.

**`screen.debug()`**
A utility function that prints the current state of `document.body` (or a specific element) to the console as formatted HTML. Your primary debugging tool when a query fails.

**cleanup**
The process of unmounting components and removing their containers from `document.body` between tests. Testing Library runs this automatically via a `afterEach` hook when you import from a framework binding. Ensures tests are independent.

**Query**
A function that searches the DOM for an element matching a given description. Queries are the middle step of the render → query → assert loop. They come in several variants (`getBy`, `queryBy`, `findBy`) covered in detail in Lesson 4.

**DOM container**
The `div` element that `render()` creates and appends to `document.body`. Holds the rendered output of the component under test. Removed during cleanup.

**testEnvironment**
A Jest/Vitest configuration option that controls what global environment is available to test code. Must be set to `jsdom` (or `happy-dom`) to get DOM APIs. Defaults to `node` in recent Jest versions.

---

## Going deeper

The loop you have practiced here — render, query, assert — is the skeleton of every test you will ever write with Testing Library. The next question is: what query should you use? `getByRole` appeared in this lesson without much explanation. It is not arbitrary; it is the top of a deliberate priority ladder that connects your tests to accessibility.

**Lesson 3: Queries and Their Priority: Roles, Labels, Text** introduces that ladder. You will learn why `getByRole` is the default reach, how to compute accessible names (the second argument to `getByRole`), and when to reach for `getByLabelText`, `getByText`, or — only as a last resort — `getByTestId`. The key insight: the query you choose reveals whether your markup is accessible to real users, not just to your tests.

Before moving on, make sure you can:

- Set up a test file from scratch with the correct imports and jest-dom configuration.
- Call `render()`, follow it with `screen.debug()`, and read the HTML output.
- Write a passing `getByRole` + `toBeVisible()` assertion.
- Write a second test and confirm it starts from a clean DOM.

If any of those feel shaky, run through the workflow section again with a different component. The loop should feel automatic before Lesson 3 introduces the nuances of which query to reach for.
