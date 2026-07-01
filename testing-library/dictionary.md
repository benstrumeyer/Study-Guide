# Dictionary: Testing Library — User-Centric UI Tests

> Exhaustive, alphabetically sorted glossary of every term of art in the Testing Library ecosystem.
> Entries are plain-English definitions (1–3 sentences) with a brief example where it helps clarity.
> Version-specific limits and pricing are intentionally omitted — always verify against current docs.

---

## A

**accessible name**
The human-readable label that assistive technologies announce for an element. It is computed from visible text, `aria-label`, `aria-labelledby`, or a linked `<label>` element. `getByRole('button', { name: /submit/i })` matches a button whose accessible name is "Submit".

**accessibility tree**
The browser's internal representation of the page exposed to assistive technologies such as screen readers. Testing Library queries operate against the accessibility tree (via jsdom's ARIA implementation) rather than raw HTML, which keeps tests aligned with how real users experience the UI.

**act warning**
A React-specific console warning printed when state updates happen outside of React's `act()` wrapper. In Testing Library, the `render`, `userEvent`, and `waitFor` helpers wrap interactions in `act()` automatically; a raw DOM event or an unawaited promise that triggers a state update can still surface the warning. Fix by awaiting async interactions or using `act()` explicitly around the offending code.

**ARIA role**
A semantic annotation (`role="..."`) that communicates the purpose of an element to assistive technologies. Testing Library prioritizes queries by ARIA role because they map directly to how users and screen readers understand the UI. See also: implicit role, role priority.

**async utilities**
Helper functions — `waitFor`, `waitForElementToBeRemoved`, and the promise-returning `findBy*` queries — that retry or defer assertions until the DOM settles. They replace manual `setTimeout` hacks and are essential for testing components that fetch data or animate.

---

## B

**behavior over implementation**
The core philosophy of Testing Library: tests should assert what the user sees and can do, not how the component is built internally. A test that clicks a button and checks visible text survives internal refactors; a test that asserts internal state or private function calls does not.

---

## C

**cleanup**
The automatic teardown step that unmounts React (or Vue, etc.) component trees and removes them from the document after each test. In modern setups cleanup is wired via `afterEach` automatically; manually calling it is rarely needed but available as `import { cleanup } from '@testing-library/react'`.

**click**
A `userEvent.click(element)` interaction that simulates a full pointer sequence (pointerover, pointerenter, mouseover, mouseenter, pointermove, mousemove, pointerdown, mousedown, pointerup, mouseup, click). It is more realistic than `fireEvent.click`, which fires only the synthetic click event. Use `userEvent.click` by default; fall back to `fireEvent.click` only when you need fine-grained event control.

**component test**
A test that mounts a single UI component in isolation, exercises it through user-facing interactions, and asserts on rendered output. Component tests sit above unit tests and below integration tests in the testing pyramid. Testing Library is most commonly used at this level.

**container.querySelector**
Direct DOM querying using CSS selectors on the `container` element returned by `render`. This approach bypasses accessibility-oriented queries and couples tests to implementation details (class names, HTML structure). It is an anti-pattern; prefer `screen` queries instead.

**custom render**
A wrapper around Testing Library's `render` that injects application-wide providers (Redux store, Router, theme, i18n context) so individual tests do not need to repeat boilerplate. Typically exported from a `test-utils.ts` file that replaces the standard `@testing-library/react` import.

```ts
// test-utils.tsx
function customRender(ui, options) {
  return render(ui, { wrapper: AllProviders, ...options });
}
```

---

## D

**DOM Testing Library**
The framework-agnostic core of the Testing Library family. It provides the query engine, async utilities, and the `screen` object. Framework-specific packages (`@testing-library/react`, `@testing-library/vue`, etc.) wrap DOM Testing Library and add rendering adapters.

---

## E

**end-to-end test**
A test that runs the fully deployed application in a real browser against real or staging back-end services. End-to-end tests catch cross-layer integration bugs but are slow and fragile. Testing Library does not run end-to-end tests; tools like Playwright or Cypress fill that role.

**eslint-plugin-jest-dom**
An ESLint plugin that enforces best-practice usage of jest-dom matchers. It flags patterns like `expect(el.textContent).toBe(...)` in favor of `expect(el).toHaveTextContent(...)`, keeping assertions readable and aligned with the jest-dom API.

**eslint-plugin-testing-library**
An ESLint plugin that enforces Testing Library conventions. Common rules warn against using `container.querySelector`, using `getBy*` queries in `waitFor` callbacks, or importing from the wrong package. Adding this plugin to a project catches mis-use at lint time rather than at test runtime.

**exact match**
When a string is passed to a Testing Library query without specifying `{ exact: false }`, the library performs a case-sensitive, full-string match. `getByText('Hello')` matches `<p>Hello</p>` but not `<p>Hello World</p>`. Use a regex or set `exact: false` for partial or case-insensitive matching.

---

## F

**fake timers**
A testing technique (provided by Jest or Vitest) that replaces `setTimeout`, `setInterval`, `Date`, and related globals with synchronous, manually-controlled stubs. Useful for testing debounce, polling, or animation logic without actually waiting. Combine with `act()` when advancing timers inside React tests.

**findAllBy**
An async query variant that returns a promise resolving to an array of all matching elements. It retries until at least one match exists or a timeout elapses. Use when multiple elements appear asynchronously, e.g., `const items = await screen.findAllBy Role('listitem')`.

**findBy**
An async query variant that returns a promise resolving to a single matching element. It polls the DOM repeatedly until the element appears or a configurable timeout is reached. `findBy` is the preferred way to assert on elements that appear after data fetches or animations.

**fireEvent**
A lower-level event dispatcher (`fireEvent.click(el)`, `fireEvent.change(el, { target: { value: 'x' } })`) that dispatches a single synthetic DOM event. It does not simulate the full browser event sequence that a real user would trigger. Prefer `userEvent` for behavioral fidelity; use `fireEvent` only when you need direct control over a specific event.

---

## G

**getAllBy**
A synchronous multi-element query that throws if zero elements match and returns an array when one or more match. Use when you expect multiple elements to exist and want an error on none. Example: `screen.getAllByRole('checkbox')`.

**getBy**
A synchronous single-element query that throws a descriptive error if zero or more than one element matches. It is the safest default for asserting that an element exists. Example: `screen.getByRole('button', { name: /save/i })`.

**getByAltText**
Queries an element (typically `<img>`) by its `alt` attribute. Useful for asserting that images are present and have meaningful alternative text, which also validates accessibility.

**getByDisplayValue**
Queries `<input>`, `<select>`, or `<textarea>` by its current value. Helpful for asserting that a form field has been pre-populated correctly.

**getByLabelText**
Queries a form control by the text of its associated `<label>` (linked via `for`/`id`, wrapping, or `aria-label`/`aria-labelledby`). This is the highest-priority query for form elements because it verifies that controls are properly labeled for screen readers.

**getByPlaceholderText**
Queries an input by its `placeholder` attribute. Lower-priority than `getByLabelText` because placeholders are not a reliable accessibility label; prefer `getByLabelText` when a visible label exists.

**getByRole**
The highest-priority Testing Library query. It finds elements by their ARIA role and optional accessible name, selected state, or other ARIA attributes. `screen.getByRole('heading', { level: 2 })` finds an `<h2>`. Prefer this query for almost everything; it tests the DOM as assistive technologies see it.

**getByTestId**
Queries an element by its `data-testid` attribute. This is the lowest-priority query and an acknowledged anti-pattern when overused, because `data-testid` has no semantic value and couples tests to implementation attributes rather than user-visible behavior. Use only as a last resort when no accessible query is possible.

**getByText**
Queries an element by its visible text content. Useful for links, buttons with text labels, and static copy. Avoid it for form elements — use `getByLabelText` instead.

**getByTitle**
Queries an element by its `title` attribute. Rarely the best choice, because `title` is inconsistently exposed to assistive technologies and often invisible to sighted users. Use when no better query exists.

---

## I

**implementation detail**
Any internal aspect of a component that users and assistive technologies do not observe: state variables, private methods, class names used only for styling, internal component names, or Redux action types. Testing Library actively discourages asserting on implementation details because such tests break during refactors that preserve correct behavior.

**implicit role**
The ARIA role that a native HTML element carries without an explicit `role` attribute. For example, `<button>` has the implicit role `button`, `<nav>` has `navigation`, and `<input type="checkbox">` has `checkbox`. `getByRole` matches both implicit and explicit roles.

**integration test**
A test that exercises multiple units or layers together — for example, a component tree that includes child components, context, and a mocked API layer — without deploying a real server. Testing Library component tests often act as integration tests when multiple components interact.

---

## J

**jest-dom**
A companion library (`@testing-library/jest-dom`) that extends Jest's (or Vitest's) `expect` with DOM-specific matchers. It provides assertions like `toBeInTheDocument`, `toBeVisible`, `toHaveTextContent`, and `toHaveClass`, making test failure messages far more descriptive than raw DOM property checks.

**jsdom**
A pure-JavaScript implementation of the browser's DOM and HTML APIs that runs inside Node.js. Jest (and optionally Vitest) uses jsdom as the default test environment, allowing Testing Library to query and manipulate a simulated document without a real browser. jsdom has limitations (no layout engine, limited CSS support), which is why visibility-based queries may not fully reflect visual rendering.

---

## K

**keyboard interaction**
Simulating key presses through `userEvent.keyboard('{Tab}')`, `userEvent.type(el, 'hello')`, or `userEvent.tab()`. Keyboard interactions verify that components are keyboard-navigable and meet accessibility requirements. `userEvent` correctly fires `keydown`, `keypress`, and `keyup` events in sequence.

---

## L

**logRoles**
A utility (`import { logRoles } from '@testing-library/dom'`) that prints every ARIA role present in a DOM container along with the elements that carry each role. Invaluable when debugging why a `getByRole` query is not matching — it reveals the roles the library actually sees.

---

## M

**Mock Service Worker (MSW)**
A network-mocking library that intercepts HTTP and GraphQL requests at the Service Worker level (in browsers) or using Node.js interceptors (in tests). Because MSW intercepts at the network layer rather than patching `fetch` or `axios`, tests remain isolated from implementation details of the HTTP client. The recommended approach for mocking API calls in Testing Library tests.

**module mock**
Replacing an entire module (e.g., `jest.mock('../api')`) so that every export returns a controlled stub. Overused module mocks are an anti-pattern because they test that your code calls the mock, not that the full behavior is correct. Prefer MSW for API boundaries and reserve module mocks for genuinely external side-effect modules.

**MSW**
See Mock Service Worker.

---

## N

**network mocking**
Intercepting outgoing HTTP requests in tests and returning controlled responses. Testing Library tests pair best with MSW for network mocking; this lets components behave as they do in production (using real `fetch` or `axios` calls) while controlling the data that comes back.

**normalizer**
A function that pre-processes text before Testing Library compares it to a query string. The default normalizer trims leading/trailing whitespace and collapses internal whitespace. You can supply a custom normalizer via `{ normalizer: myFn }` to handle special characters, Unicode normalization, or other text transformations.

---

## O

**over-mocking**
The anti-pattern of mocking so many dependencies that a test no longer exercises real behavior. An over-mocked test may pass even when the real integration is broken. Signs include mocking the module under test itself, mocking child components, or mocking so many imports that the component renders nothing meaningful.

---

## P

**page object**
A test helper class or object that encapsulates the queries and interactions for a specific page or component, exposing a higher-level API to test files. Example: `loginPage.fillEmail('a@b.com'); await loginPage.submit()`. Page objects reduce duplication and centralize selector logic, making large test suites easier to maintain.

**provider wrapper**
A React component (or equivalent) that wraps the component under test with application context providers (Router, Redux `<Provider>`, theme, etc.) so that the component renders correctly in tests. Supplied via the `wrapper` option of `render` or baked into a custom render function.

---

## Q

**query**
The mechanism Testing Library uses to locate DOM elements. Queries are grouped by prefix (`getBy`, `queryBy`, `findBy`, `getAllBy`, `queryAllBy`, `findAllBy`) and by selector type (role, label text, placeholder text, text, display value, alt text, title, test ID). Choosing the right query is the primary skill in using Testing Library well.

**query priority**
The recommended ordering in which to choose queries, from most to least preferred: `getByRole` > `getByLabelText` > `getByPlaceholderText` > `getByText` > `getByDisplayValue` > `getByAltText` > `getByTitle` > `getByTestId`. Higher-priority queries align more closely with how assistive technologies and real users perceive the UI.

**queryAllBy**
A synchronous multi-element query that returns an empty array when no elements match (instead of throwing). Use it when you want to assert that zero, one, or many elements exist and need to distinguish between "none" and "some" in your assertion.

**queryBy**
A synchronous single-element query that returns `null` when no element matches (instead of throwing). Use it exclusively to assert that an element is absent: `expect(screen.queryByRole('alert')).not.toBeInTheDocument()`. For positive assertions, always use `getBy*` so you get a descriptive error on mismatch.

---

## R

**React Testing Library**
The React-specific adapter (`@testing-library/react`) built on top of DOM Testing Library. It provides `render` (which mounts a React component into jsdom), the `screen` object, `act`-wrapped async utilities, and `renderHook` for testing custom hooks. It is the most widely used package in the Testing Library family.

**regex matcher**
Passing a JavaScript `RegExp` instead of a string to a query. `screen.getByText(/hello/i)` matches any visible text that contains "hello" (case-insensitive), enabling partial and flexible matching without setting `{ exact: false }`.

**render**
The function that mounts a component into a real (jsdom) DOM node and returns query helpers bound to that subtree. In React Testing Library: `const { getByRole } = render(<MyComponent />)`. Most modern code ignores the returned object and queries via `screen` instead.

**renderHook**
A utility in `@testing-library/react` that mounts a custom React hook inside a minimal component wrapper so you can invoke and assert on the hook in isolation. Prefer testing hooks through the components that use them when possible; use `renderHook` when the hook is complex enough to warrant standalone tests.

**role priority**
See query priority. Within `getByRole` itself, you can narrow a match using options like `{ name }` (accessible name), `{ level }` (heading level), `{ checked }`, `{ expanded }`, `{ selected }`, and `{ hidden }` (include elements hidden from the accessibility tree).

---

## S

**screen**
A global object exported from Testing Library packages that binds all queries to `document.body`. Using `screen` rather than the object returned by `render` means you do not need to destructure queries and your queries always search the full document. `screen.getByRole('button')` is the canonical modern usage.

**screen.debug**
A utility method (`screen.debug()` or `screen.debug(element)`) that prints a formatted snapshot of the current DOM (or a specific subtree) to the console. Useful for diagnosing why a query is failing. Accepts an optional `maxLength` argument to control truncation.

**tab**
`userEvent.tab()` simulates pressing the Tab key, moving browser focus to the next focusable element in DOM order. `userEvent.tab({ shift: true })` moves focus backwards. Used to verify keyboard navigation and focus management in accessible components.

**test flakiness**
The property of a test that passes and fails non-deterministically without code changes. Common causes in Testing Library tests: unresolved asynchronous updates (use `findBy*` or `waitFor`), timer-dependent logic (use fake timers), or race conditions with animations. Flaky tests erode confidence and should be fixed, not retried.

**test id anti-pattern**
The overuse of `data-testid` attributes and `getByTestId` queries. Because `data-testid` has no semantic meaning, these tests do not verify accessibility and break when attributes are renamed. The anti-pattern is adding `data-testid` everywhere by default instead of reaching for accessible queries first.

**Testing Library**
An umbrella family of open-source libraries (`@testing-library/*`) built around the guiding principle "the more your tests resemble the way your software is used, the more confidence they can give you." The family includes framework adapters for React, Vue, Angular, Svelte, and others, all sharing the DOM Testing Library core. See: https://testing-library.com

**Testing Playground**
An interactive online tool (available at testing-playground.com and as a browser extension) where you paste HTML and it suggests the best Testing Library query for any element you click. Invaluable for figuring out the right query without writing test code speculatively.

**testing pyramid**
A model describing the recommended distribution of test types: many fast unit tests at the base, fewer integration/component tests in the middle, and a small number of slow end-to-end tests at the top. Testing Library component tests live in the middle layer and often provide the best cost-to-confidence ratio.

**toBeInTheDocument**
A jest-dom matcher that asserts an element is present in the document. `expect(screen.getByRole('alert')).toBeInTheDocument()`. Pair with `queryBy*` for the negative case: `expect(screen.queryByRole('alert')).not.toBeInTheDocument()`.

**toBeVisible**
A jest-dom matcher that asserts an element is visible to the user: it exists in the document, is not hidden via `display: none`, `visibility: hidden`, `opacity: 0`, or a hidden ancestor, and is not the `<details>` element in a closed state. More specific than `toBeInTheDocument` when you care about actual visibility.

**toHaveTextContent**
A jest-dom matcher that asserts an element's text content matches a string or regex. `expect(el).toHaveTextContent('Hello')`. By default it normalizes whitespace; pass `{ normalizeWhitespace: false }` to disable.

**type**
`userEvent.type(element, 'text')` simulates a user typing character-by-character, firing `keydown`, `keypress`, `input`, and `keyup` events for each character. This is more realistic than setting `element.value` directly or using `fireEvent.change`. For pasting a large string at once, use `userEvent.paste` instead.

---

## U

**user-event**
The `@testing-library/user-event` companion library that simulates realistic user interactions — clicks, typing, tabbing, selecting, dragging — by dispatching the full sequence of DOM events a browser would generate. It is far more realistic than `fireEvent` and is the recommended interaction layer for Testing Library tests. Version 14 introduced a setup API (`userEvent.setup()`) that preserves pointer and keyboard state across interactions.

---

## V

**Vue Testing Library**
The Vue-specific adapter (`@testing-library/vue`) built on top of DOM Testing Library. It wraps Vue's test utilities to mount components into jsdom and exposes the same `render` and `screen` API as the React adapter, so query knowledge transfers directly between framework adapters.

---

## W

**waitFor**
An async utility that repeatedly runs a callback until it stops throwing (or a timeout elapses). Use it to wait for state-driven DOM changes that happen after an event: `await waitFor(() => expect(screen.getByRole('alert')).toBeInTheDocument())`. Keep the callback minimal — assert one thing per `waitFor` to get clear failure messages.

**waitForElementToBeRemoved**
An async utility that resolves once a previously present element is no longer in the DOM. More semantically precise than a `waitFor` with a negative assertion. `await waitForElementToBeRemoved(() => screen.queryByRole('spinner'))`.
