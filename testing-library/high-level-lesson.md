# Testing Library — User-Centric UI Tests: A Complete Mini-Course

Testing Library is not a test runner and not a renderer. It is a thin, opinionated query layer that sits on top of whatever rendering environment you're already using (jsdom in unit tests, a real browser in e2e). Its whole bet: tests written to mirror how a real user finds and uses things on a page survive refactors that tests built around implementation details do not. By the end of this lesson (Level 10) you will be able to: explain and defend that philosophy; write the full render→query→assert loop from scratch; pick the right query and the right variant every time; simulate real interactions instead of fake ones; test async UI without flakiness; use your query layer as a live accessibility audit; mock at the correct boundary; diagnose and cure the canonical anti-patterns; and architect a maintainable, framework-agnostic test suite for a whole team.

**How to use this lesson:** Read the levels in order — each builds on the vocabulary and habits of the one before. This file is meant to be talked through out loud: after each level, try explaining the concept back in your own words, or ask to be quizzed on the "Prove it" task before moving on. The Glossary at the end is a fast reference if a term reappears later and you want a refresher.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why Testing Library exists: behavior over implementation |
| 2 | Beginner | Run the render → screen → assert loop and use jest-dom matchers |
| 3 | Novice | Choose queries by the accessibility-first priority ladder |
| 4 | Novice | Choose the right query variant (getBy/queryBy/findBy + All-forms) |
| 5 | Intermediate | Simulate real interactions with user-event vs fireEvent |
| 6 | Intermediate | Test async UI without flake: findBy, waitFor, act() |
| 7 | Advanced | Use role-based queries as a forcing function for accessibility |
| 8 | Advanced | Mock at the correct boundary: network, modules, timers |
| 9 | Expert | Diagnose anti-patterns, flakiness, and read failures fluently |
| 10 | Master | Architect a maintainable, framework-agnostic suite at scale |

---

## Level 1 — The Guiding Philosophy: Test Behavior, Not Implementation

**Capability:** Explain, in plain language, why Testing Library exists and what it asks of you.

**Cluster:** Why Testing Library exists · behavior vs. implementation · Testing Library as a thin, framework-agnostic query layer · data-testid as a deliberate escape hatch, not a default.

### Teaching

Testing Library's founding maxim: "The more your tests resemble the way your software is used, the more confidence they give you." Every design decision in the library flows from that sentence.

Think of two inspectors certifying the same kitchen. Inspector A checks whether every appliance sits in the exact socket it did last year, whether the chef stands where they stood before. If the chef moves the microwave — same food, safer kitchen — Inspector A fails it. Inspector B just orders a plate: right temperature, right taste, delivered on time. The chef can reorganize the whole kitchen tomorrow and Inspector B still gives a clean bill of health, as long as the food is good. Inspector A is a suite that asserts on internal state, prop values, and class names. Inspector B is what Testing Library makes you write.

**Implementation coupling** creates two failure modes pulling in opposite directions. A **false failure** (brittle test) happens when you rename a CSS class as part of a styling migration — nothing changes for the user, but `toHaveClass('btn--active')` breaks, and the suite cries wolf. A **false pass** (hollow test) happens when you assert `component.state.isLoading === false` — the variable really is false, but the rendering path from state to DOM is broken and the spinner never actually disappears; a real user sees it stuck forever, and your test cannot see the bug because it never looked at the DOM.

**Behavior**, in the Testing Library sense, is strictly the observable surface: visible text, whether interactive elements exist and are enabled, what appears or disappears after an action, whether focus lands correctly, whether a form succeeds or shows an error. **Implementation detail** is everything else — which component rendered it, which prop was passed, which state variable holds what, which CSS classes apply. The test suite should be indifferent to implementation detail; it can change freely with no user noticing.

Testing Library enforces this architecturally: it gives you no way to read component state or call instance methods. It surfaces only the DOM — the same artifact the browser renders — and provides queries that mirror how a human (or a screen reader) locates things: by the text they read, the role an element plays, its label. This is also why Testing Library is **framework-agnostic**: the same DOM Testing Library core powers React, Vue, Svelte, Angular, and others. A React test and a Vue test look structurally identical because the framework fills the DOM and Testing Library just reads it. The **host renderer** — jsdom for unit tests, a real browser engine for e2e — is swappable underneath.

`data-testid` (queried via `getByTestId`) is supported but deliberately demoted to last resort. It is an attribute no user ever sees or touches — by definition an implementation detail added purely for the test's benefit. A test relying on it passes even if the visible label changes from "Submit" to "Submit Order," a change a real user would notice. Test IDs have a legitimate niche: an element with no accessible role, label, or stable text (a canvas, a bare wrapper). Reaching for one by default signals you're routing around the philosophy, not embracing it.

The workflow for converting an implementation-coupled test: (1) ask what a real user would actually perceive doing this action; (2) audit the existing assertions and flag anything that isn't visible/clickable/readable; (3) replace each with its behavioral equivalent — `toHaveClass('active')` becomes `toBeVisible()` or a visible-text check or an `aria-pressed` check; `component.state.count === 3` becomes `screen.getByText('3 items')`; (4) always reach for the highest-priority query available (role > label > text > testid); (5) write a short rationale of what the old assertion would and wouldn't have caught versus the new one.

Common traps: removing class assertions but still *locating* elements via `container.querySelector('.btn-primary')` (the coupling lives in the query, not just the assertion); treating any `aria-*` attribute as a stand-in for "is this visible" when `toBeVisible()`/`not.toBeInTheDocument()` are the actual visibility checks; defaulting to `getByTestId` everywhere because it "feels safe" when it's actually opaque; assuming "behavior not implementation" means "no unit tests" — it's a statement about *what to assert*, not *what scope to render*; and letting "just one" class assertion slip in because a semantic equivalent (`toBeDisabled()`, `aria-selected`) almost always exists if you look for it.

**Prove it:** Take an existing test that asserts on internal component state or a class name and rewrite it to assert only on what a user would observe — visible text, roles, and outcomes. Write a one-paragraph rationale explaining what each version would and would not catch.

---

## Level 2 — Render, Screen, and Reading the Output

**Capability:** Write the basic test loop without looking it up, and read `screen.debug()` output to diagnose failures.

**Cluster:** render() and jsdom · the `screen` object vs. destructured queries · jest-dom matchers · automatic cleanup · screen.debug() as first-line debugging.

### Teaching

Every Testing Library test is the same loop: render a component, inspect the DOM, assert. Think of a theater performance: `render()` is the stage crew raising the curtain — the set is built, actors in position, something is now visible. `screen` is the audience member scanning the stage — they don't peek behind the curtain, they look at what's in front of them. The matchers are the critic writing the review: "the lead actor was visible and said the right line — pass."

Tests run in **jsdom**, a pure-JavaScript implementation of the DOM that runs in Node without launching a real browser. You get `document`, `window`, event dispatch — enough to simulate a user experience. `render()` creates a container `div`, appends it to `document.body`, mounts your component using the framework's real rendering mechanism (e.g., `ReactDOM.createRoot`), and returns query helpers plus `container`/`baseElement`. The component is now genuinely alive — effects have run, the DOM reflects the real initial render.

`screen` is a set of query functions pre-bound to `document.body`, exported directly from the framework binding. This is why it's preferred over destructuring queries from `render()`'s return value: destructured queries are scoped to that specific render's container, while `screen` always searches the full, current document. Practically this matters when a component portals a modal outside its own container — `screen` finds it; a destructured query bound to the original container may not. It also makes every DOM interaction grep-able (`screen.` everywhere) and immune to going stale as the DOM updates.

Plain Jest matchers (`toBe`, `toEqual`) don't understand DOM nodes. `@testing-library/jest-dom` extends `expect` with DOM-aware matchers — `toBeInTheDocument()`, `toBeVisible()`, `toHaveTextContent()` — that read like sentences and produce far better failure messages (e.g., `toHaveTextContent` shows expected vs. actual text side by side). You wire it up once via a setup file imported in your test config, not per-file.

**Cleanup** runs automatically between tests once you import from a framework binding: the previously-rendered tree is unmounted and its container removed from `document.body`, so every test starts from a blank document. This is what makes tests independent — without it, DOM nodes bleed across tests and you get baffling intermittent "found multiple elements" errors.

**`screen.debug()`** is your first tool when a query fails — call it (or `screen.debug(specificElement)`) to print the current `document.body` as readable HTML. This is ground truth: either the element you expect is there (your query is wrong) or it isn't (your component didn't render it). Either way you now have a concrete next step instead of a guess.

The setup workflow: install `@testing-library/react` (or the matching framework package) and `@testing-library/jest-dom`; create a setup file that imports jest-dom and point your test config at it; set `testEnvironment: 'jsdom'` (Jest defaults to `node` in recent versions, which has no DOM); write a small component; render it, call `screen.debug()` first and read the output before writing any assertion; then write the `getByRole` + matcher assertion; write a second test with different props to confirm cleanup — if you see "Found multiple elements," cleanup isn't running.

Common traps: forgetting to import jest-dom (symptom: `toBeInTheDocument is not a function`); using destructured queries from `render()` instead of `screen` (misses portal content); leaving `screen.debug()` calls in committed code (floods every test run); assuming `render()` flushes async effects — it only flushes synchronous rendering, async content needs Level 6's tools; not setting `testEnvironment: 'jsdom'`; querying before calling `render()`; and relying on `container.querySelector` for assertions instead of `screen` (misses portaled/modal content and re-introduces implementation coupling).

**Prove it:** Set up a minimal test file from scratch: render a simple component, use `screen` plus a DOM-aware matcher to assert a heading is visible, and use `screen.debug()` to print the rendered output. Confirm tests clean up so a second test starts from an empty document.

---

## Level 3 — Queries and Their Priority: Roles, Labels, Text

**Capability:** Know the query priority ladder by heart and default to `getByRole`.

**Cluster:** the accessibility tree · implicit ARIA roles · accessible name computation · the three-tier query ladder (role/label/placeholder/text/display-value → alt/title → test-id) · `name` option for disambiguation.

### Teaching

Imagine sitting next to someone using your app with a screen reader for the first time. They can't see the page; they ask the reader to list buttons, links, fields, and hear "Submit," "Cancel," "Email address." If a button has no label, the reader announces "button" — useless — and the user is stuck. Testing Library's query priority is built on exactly this model: queries at the top of the ladder are the ones a screen reader can use to find an element; queries at the bottom are last resorts only a developer reading source could use. When you write `getByRole('button', { name: /submit/i })` you're not just writing a test — you're checking that a screen reader user could locate that button.

Every browser builds two parallel trees: the DOM tree, and the **accessibility tree** — a filtered, annotated view describing what each element *means* to assistive technology, carrying **roles**, **accessible names**, and **states** that the raw DOM doesn't have. `getByRole` queries this tree, not the raw DOM, which is what gives it the highest fidelity of any query.

**Tier 1 (accessible to everyone):** `getByRole`, `getByLabelText`, `getByPlaceholderText`, `getByText`, `getByDisplayValue`. **Tier 2 (semantic but markup-dependent):** `getByAltText`, `getByTitle`. **Tier 3 (test-only):** `getByTestId`. Your default reach is Tier 1; Tier 2 rarely; Tier 3 only as a documented exception.

Most HTML elements carry **implicit ARIA roles** for free: `<button>` → `button`, `<a href>` → `link`, `<input type="text">` → `textbox`, `<input type="checkbox">` → `checkbox`, `<select>` → `combobox`, `<h1>`–`<h6>` → `heading` (with a `level`), `<ul>`/`<ol>` → `list`, `<li>` → `listitem`, `<nav>` → `navigation`, `<main>` → `main`, `<header>` → `banner`, `<footer>` → `contentinfo`, `<img alt="...">` → `img`. A bare `<div>` or `<span>` has no implicit role at all — this is exactly why `getByRole('button')` fails on a clickable `<div>`, and it's a real accessibility bug, not a test inconvenience.

**Accessible name** — the human-readable label assistive tech announces — is computed in priority order from: `aria-labelledby` pointing at another element's text, `aria-label`, the element's own text content, or (weakly) `title`. The `name` option on `getByRole` filters by this computed name, which is how you disambiguate two buttons with the same role: `getByRole('button', { name: /submit/i })`.

`getByLabelText` is often the more ergonomic choice for form fields specifically because it verifies the label *association* itself — `for`/`id` pairing, wrapping, or `aria-label`/`aria-labelledby` — not just presence. `getByPlaceholderText` is technically Tier 1 but a known accessibility smell: placeholders vanish once typing starts and aren't reliably announced as labels; use it only when there's genuinely no label. `getByText` is for non-interactive display content (headings, paragraphs, status messages) — not buttons or inputs, where it misses the role check entirely. `getByDisplayValue` finds a control by its current value, useful for asserting a pre-populated field. `getByAltText` covers images (though `getByRole('img', { name })` is arguably better because it also verifies the role); `getByTitle` is a weak last option for things like SVG `<title>` elements in icon libraries.

`getByTestId` is the documented last resort: use it only when the element genuinely has no role, label, text, or alt, and when you use it, write down what markup change would make it unnecessary — often adding `aria-label` or swapping a `<div>` for a real interactive element.

The workflow: list every interactive/meaningful element in the component; write `getByRole` + `name` for every button/link/checkbox/input/select first; prefer `getByLabelText` for labeled form fields specifically; use `getByText`/`getByRole('heading', ...)` for static content; if a query fails, reach for `screen.debug()` *before* a test id, and ask what markup change (missing `aria-label`, unassociated `<label>`, a `<div>` masquerading as a button, `aria-hidden` on something that shouldn't be hidden) would fix it; use `getAllByRole` only when you actually want to assert a count.

Common traps: `getByRole('button')` with no `name` option throwing "found multiple elements" the instant there's more than one button; using `getByText` for buttons/inputs (works, but skips the role check); reaching for `getByTestId` reflexively before trying role/label queries; expecting `<input type="password">` to match `getByRole('textbox')` — it's excluded from that role in accessibility-tree implementations, so use `getByLabelText` instead; forgetting a bare `<form>` has no `form` role in the accessibility tree without an `aria-label`; case-sensitive exact-string name matching causing spurious failures on trivial capitalization differences (use a case-insensitive regex); using `for` instead of `htmlFor` in JSX, silently breaking label association; and querying elements hidden via `aria-hidden="true"` — `getByRole` correctly won't find them, and if you're tempted to add `aria-hidden` just to dodge a failing test, that's a red flag, not a fix.

**Prove it:** Take a form and a navigation component and query every interactive element using only role- and label-based queries, with zero test ids. Where you reach for a test id, document why no accessible query worked and what markup change would fix it.

---

## Level 4 — Query Variants: getBy, queryBy, findBy, and the All- Forms

**Capability:** Confidently choose among the three variant families and their `All` counterparts based on exact failure semantics.

**Cluster:** the 3×2 matrix (getBy/queryBy/findBy × single/All) · exact throw/null/promise contracts · error-message asymmetry · text matcher options (string/regex/function, `exact`, `normalizer`).

### Teaching

Picture a hotel concierge fielding three different questions. "Is the pool open?" — walk over, confirm, and if it's closed or doesn't exist, say so loudly; silence means success. "Is the sauna closed?" — check, and if it's genuinely absent, shrug calmly, no panic. "Can you find my reservation? It might take a moment" — say "give me a second," wait, then hand it over once it appears. Those three modes are exactly Testing Library's three query-variant families: **getBy** expects the element right now and throws loudly if absent; **queryBy** looks and returns `null` calmly if absent, never panicking; **findBy** waits and retries, resolving a Promise once the element shows up (or rejecting on timeout). Each family has an **All** counterpart returning an array instead of a single node.

Exact failure semantics matter because they determine what kind of test you can honestly write:

- **getBy**: zero matches → throws immediately with a detailed error including the full rendered DOM subtree; more than one match → also throws; exactly one → returns it. This is your default workhorse for asserting presence — the loud failure *is* the feature.
- **queryBy**: zero matches → returns `null`, no throw; more than one → throws (same as getBy); one → returns it. The null return is the entire point — it's the only variant letting you write `.not.toBeInTheDocument()` cleanly without a try/catch.
- **findBy**: returns a Promise; internally polls (via `MutationObserver` plus timed retries) the equivalent `getBy` until it succeeds or a timeout elapses; resolves with the element, or rejects with the same detailed error as `getBy` on timeout. Always `await` it.
- **getAllBy/queryAllBy/findAllBy**: same throw contracts as their singular counterparts, but return arrays; the key difference is `queryAllBy` is the *only* variant that cleanly returns an empty array on zero matches — every other All-variant requires at least one match or it throws.

The error-message asymmetry is load-bearing knowledge for reading failures fast: a thrown `getBy`/`findBy` error dumps the full rendered DOM plus the query that failed — useful when you expected something to be there and it wasn't. A failed `queryBy` assertion (`expect(x).not.toBeNull()`) produces a normal, quiet Jest/Vitest matcher failure with no DOM dump — because you already know the element is absent; you don't need the tree.

Text matchers accept a string (exact, case-sensitive full match by default — `getByText('Save')` won't match `'Save changes'`), a regex (idiomatically case-insensitive and partial — `/save/i`), or a function `(content, element) => boolean` for full control. The `exact` option (default `true`) turns a string match into a case-insensitive substring match when set `false` — use sparingly, since it can over-match. The `normalizer` option replaces the built-in whitespace-trimming/collapsing logic for edge cases.

Workflow: ask whether the element exists synchronously right now (`getBy`), should be absent (`queryBy`), or will appear later (`findBy`, always `await`ed); ask whether you expect one or many (plain vs. `All`); for `queryBy` results, always write the explicit assertion — the null return doesn't self-assert; read the error shape to diagnose fast (`TestingLibraryElementError` = a getBy/findBy threw and the DOM dump below tells you what *was* rendered; a plain matcher failure with `Expected: null / Received: <div>` = a queryBy assertion caught an unexpectedly-present element; "found multiple elements" = switch to an `All` variant or tighten the query); never suppress a query's throw with try/catch — the failure mode is information.

Common traps: asserting absence with `getBy` (`getByRole('alert')` then `.not.toBeInTheDocument()` — never reached, because `getBy` already threw for the "wrong" reason); forgetting `await` on `findBy` (a Promise is truthy, so `expect(promise).toBeInTheDocument()` can pass trivially without ever checking the real element); typo-ing `queryBy` where you meant `getBy` (returns `null` silently, next line throws a confusing `TypeError` instead of a clean "not found" error); using `getAllBy` when the count might legitimately be zero (throws instead of letting you assert `toHaveLength(0)` — use `queryAllBy`); overly broad string matchers causing multiple-match throws when a narrower regex or `name` option would disambiguate; and liberal `exact: false` matching far more than intended, versus an anchored regex like `/^add to cart$/i`.

**Prove it:** Write three assertions against the same component — one proving an element exists (`getBy`), one proving an element is absent (`queryBy` + `.not.toBeInTheDocument()`), and one matching multiple items (`getAllBy`) with a length check. Demonstrate the error message difference when a `getBy` fails versus `queryBy`.

---

## Level 5 — Simulating Interaction: user-event vs fireEvent

**Capability:** Reach for `@testing-library/user-event` for any interaction a human could perform; know the narrow cases where `fireEvent` is still correct.

**Cluster:** the real browser event cascade · `userEvent.setup()` and why calls are async · `fireEvent`'s single-event dispatch · when fireEvent remains appropriate.

### Teaching

To verify a coffee machine works, you could open the back panel and manually trip the brew switch directly, bypassing the button, the sensor, the interlock — it brews, "test passed," but you've proven only that the mechanism works in isolation. Or you could press the button on the front like a normal person and watch the whole chain execute: button registers, sensor responds, machine sequences correctly. `fireEvent` is the screwdriver-to-the-switch approach: it dispatches exactly one synthetic DOM event and none of the browser's natural cascade — pointer down, focus, pointer up, click, keydown, keypress, keyup, input, change, blur — occurs. `user-event` is pressing the button like a human: it drives the DOM through the full real sequence, so if you call `userEvent.type(input, 'hello')`, five separate keyboard events fire per character in the correct order, focus moves correctly, and `change` arrives at the end exactly as it would for a real keystroke. **Fidelity of simulation is itself a source of confidence** — a test that only passes because you tripped the switch manually tells you almost nothing about the real user experience.

For a single typed character, the real sequence runs roughly: pointer/mouse events → `pointerdown`/`mousedown` → `focus`/`focusin` → `pointerup`/`mouseup` → `click` → `keydown` → `keypress` (deprecated but still fired) → `input` → `keyup`, and on blur: `blur`/`focusout`/`change`. `fireEvent.change(input, { target: { value: 'hello' } })` fires *only* the final `change` event and sets `.value` by hand — every handler listening to `input`, `keydown`, `keyup`, or `focus` never runs. If your component validates on `input`, shows a counter on `keyup`, or gates a button on a real focus+input sequence, the `fireEvent` test can pass while the real feature is broken.

`@testing-library/user-event` is a separate package (install alongside your framework adapter). In v14+, you create a `user` instance via `userEvent.setup()` — fresh, inside each test body (not at module scope) — which owns shared pointer/keyboard state across multiple interactions (so Tab correctly moves focus, held Shift correctly modifies subsequent keystrokes, clipboard persists across copy/paste). Every interaction method on that instance returns a **Promise** and must be `await`ed, because the library has to yield to the event loop between events so the framework can flush state updates. Forgetting `await` produces intermittent, timing-dependent failures that masquerade as flakiness but are actually a missing `await`.

`fireEvent` still earns its keep for events `user-event` doesn't model — `dragstart`, `drop`, `scroll`, `wheel`, custom events with unusual `detail` payloads — and for cases needing precise, synchronous control over a single event property. Rule of thumb: reach for `user-event` for anything a human finger or keyboard could do; reach for `fireEvent` for everything else.

Workflow: install and `import userEvent from '@testing-library/user-event'`; create `const user = userEvent.setup()` inside each test (or `beforeEach`); render; locate elements via the Level 3 priority ladder; `await` every interaction (`await user.click(...)`, `await user.type(...)`, or for keyboard-only flows `await user.tab()` then `await user.type(...)` then `await user.keyboard('{Enter}')`); assert on the outcome, not intermediate state; use `fireEvent` directly (e.g., `fireEvent.drop(...)`) only when it's the right call.

A concrete worked contrast: a form whose input listens to `onInput` (not `onChange`) and only enables its submit button once the field is non-empty. A `fireEvent.change`-based test sets the value and fires `change` — but the component's `onInput` handler never runs, `touched` never flips, the button stays disabled, and the submit handler is never called: the test fails, correctly revealing it was never exercising the real path. The `user-event`-based version — `await user.type(nameInput, 'Alice')` — fires the whole keystroke sequence, the button genuinely becomes enabled, and `await user.click(submitButton)` genuinely calls the handler. A keyboard-only variant (`user.tab()` → confirm focus with `toHaveFocus()` → type → tab → `user.keyboard('{Enter}')`) additionally catches a regression like `type="button"` accidentally replacing `type="submit"`, because `{Enter}` on a non-submit button does nothing — a bug a mouse-driven `user.click()` test would miss entirely, since `click` fires regardless of button type.

Common traps: forgetting `await` on a `user-event` call, producing non-deterministic pass/fail depending on microtask timing; creating the `user` instance at module or `describe` scope so pointer/keyboard state bleeds between tests (always fresh per test); assuming `user.type` in v14 auto-focuses the element first — it may not, so `click` (or `tab`) to focus before typing if unsure, and check current docs since this has varied across minor versions; defaulting to `fireEvent` everywhere "because it's simpler" — deceptive simplicity, since most interactive components care about focus/input/keydown/pointer events that `fireEvent` silently skips; on controlled inputs, values getting out of sync when `await` is missing or state updates are unusually batched; `user.type` *appending* to an existing value rather than replacing it — `user.clear()` first when reusing a populated input; and mixing v13's synchronous, no-`setup()` API with v14's async `setup()`-based API when copying from older examples.

**Prove it:** Rewrite a test that uses `fireEvent.change` on an input to use `user-event` typing, and add a keyboard-only flow (Tab to focus, type, Enter to submit). Observe a behavior the `fireEvent` version missed.

---

## Level 6 — Async UI: findBy, waitFor, and Taming act() Warnings

**Capability:** Test components that fetch data, debounce, or animate — without arbitrary timeouts or flaky assertions.

**Cluster:** the event-loop gap · findBy* for appearance · waitFor for arbitrary conditions · waitForElementToBeRemoved for disappearance · act() and what its warning actually means · fake timers vs. async helpers.

### Teaching

Picture a health inspector who checks whether your food is on the table the instant after you placed the order — before the kitchen had any chance to cook. They'd wrongly conclude the restaurant fails to deliver. That's exactly what a synchronous `getBy` does against content behind a network request: the element isn't there *yet*, so the test fails for the wrong reason (or worse, checks at the wrong moment and misses a real problem). Testing Library's async primitives make your test a patient observer that waits for the DOM to settle before recording a verdict.

The **event-loop gap**: React (and every modern framework) doesn't synchronously flush all state updates from a single event. A `fetch()` inside `useEffect` leaves the JS thread; control returns to the event loop; eventually, across microtask/macrotask boundaries, the promise resolves, state updates, and a re-render is scheduled (possibly batched). A synchronous assertion runs *before* any of that settles — by the time you call a synchronous query, the component may still show its loading state.

All three async helpers share the same machinery: poll the DOM on a short interval, re-running a callback each tick, until it stops throwing or a timeout elapses. **`findBy*`** wraps the equivalent `getBy*` in that polling loop and returns a promise resolving to the element — use it for "an element will eventually appear." **`waitFor`** retries an arbitrary callback until it doesn't throw — use it for conditions that aren't simply "an element exists" (a count, a value inside an element). **`waitForElementToBeRemoved`** resolves once a previously-present element leaves the DOM — more semantically precise, with a better error message, than `waitFor(() => expect(x).not.toBeInTheDocument())`.

**`act()`** is React's contract: "run this code, then flush all pending state updates and effects before returning." When state updates happen *outside* an `act()` boundary, React logs: `Warning: An update to X inside a test was not wrapped in act(...)`. This is a real diagnostic, not noise — it means the DOM you're about to assert on may not reflect all pending work. The fix is almost never manual `act()` wrapping; it's properly `await`ing the `user-event` calls or async queries that trigger the update. Both `user-event` and all of Testing Library's `findBy*`/`waitFor` helpers already wrap their internals in `act()` — awaiting them automatically satisfies React's bookkeeping. Chase down the unresolved async operation; don't suppress the symptom.

Fake timers (`jest.useFakeTimers()`) intercept `setTimeout`, which is also what `waitFor`/`findBy*` use internally for their polling — so fake timers and async helpers conflict unless you manually advance timers (e.g., inside a `waitFor` callback) or configure Testing Library's `asyncWrapper` explicitly. Most data-fetching tests don't need fake timers at all; reserve them for genuinely timer-driven logic (debounce, polling, auto-dismiss).

Decision table: waiting for a single element to appear → `findBy*`; waiting for a condition or multiple assertions → `waitFor`; asserting an element disappears → `waitForElementToBeRemoved`; asserting absence of something never present → synchronous `queryBy*` (no waiting needed).

Workflow: mock the network layer, not the hook or module (MSW is idiomatic; `jest.spyOn(global, 'fetch')` works for quick cases); render; assert the loading state synchronously with `getBy*` (it's there right now, no await needed); await the resolved content with `findBy*` — don't `waitFor` + `getBy` for single-element appearance, that's what `findBy*` already is; assert the loader is gone with `waitForElementToBeRemoved`, either by grabbing the element reference before it vanishes or passing a query callback; then make remaining assertions synchronously, since the DOM is now stable.

Common traps: using `getBy*` on content that loads asynchronously (throws immediately — swap for `await findBy*`); stacking multiple assertions or side effects inside one `waitFor` callback — if the first passes but the second throws, the *whole* callback restarts, potentially re-triggering side effects and producing confusing failures; the fix is `findBy*` for the anchor element plus separate synchronous assertions after; using `waitFor` to assert absence of something that was never there — it resolves instantly and proves nothing, since the negative condition was already true before any async work ran (wait for the positive case first, then assert absence synchronously); forgetting `await` on `findBy*` (a `Promise` is truthy, so `expect(promise).toBeInTheDocument()` can pass vacuously); manually wrapping things in `act()` to silence a warning instead of finding and awaiting the actual unresolved operation; forgetting to restore real timers after fake-timer tests, causing subsequent `findBy*`/`waitFor` calls in later tests to hang until timeout; and shortening a `waitFor` timeout to make tests "fail faster" — this manufactures flakiness on slower CI machines instead of fixing the real issue.

**Prove it:** Test a component that fetches and renders data: assert a loading state, await the resolved content with `findBy`, then assert the loader is gone with `waitForElementToBeRemoved`. Reproduce an `act()` warning by forgetting an `await`, then fix it.

---

## Level 7 — Accessibility-Driven Selectors as a Forcing Function

**Capability:** Treat an unqueryable element as a bug report against the component, not a reason to fall back to a test id.

**Cluster:** the accessibility tree as query source of truth · accessible name computation (ANDC) · the `hidden` option · composite widget roles (tabs, dialogs, listboxes) · `logRoles` and Testing Playground as discovery tools.

### Teaching

Imagine a building inspector who only checks whether blueprints compile, never whether a wheelchair fits through the door. That's what `getByTestId`-first testing does: the suite is green, but a screen reader user still can't activate your "Close" button because it has no accessible name. Testing Library's role-first priority isn't style preference — it's a direct consequence of one fact: **the accessibility tree and the test query engine read from the same source of truth.** If your test can find something by role and name, an assistive technology can too. If it can't, that's a real bug, not an inconvenience to route around with a `data-testid`.

Each accessibility-tree node carries a **role** (button, textbox, checkbox, dialog, tab, listbox…), an **accessible name**, and **state** (checked/expanded/disabled/hidden). `getByRole(role, { name })` queries this tree directly — the mechanism that makes the test-quality/accessibility-quality correlation *exact*, not approximate.

Implicit roles come free from semantic HTML (see Level 3's table); a `<div>` or `<span>` has none, so making one act as a button leaves it invisible to the tree — exactly why `getByRole('button')` fails on it, and exactly why that failure is itself the accessibility bug report. Accessible names follow the **Accessible Name and Description Computation (ANDC)** algorithm, roughly: `aria-labelledby` → `aria-label` → an associated `<label>` → the element's own text → `alt` → `title` (weakest, avoid relying on it). An element with none of these has an *empty* accessible name — screen readers announce something useless like "button" — and `getByRole('button', { name: /close/i })` correctly can't find it, because there's genuinely nothing to match.

By default `getByRole` excludes elements hidden from the accessibility tree (`display: none`, `visibility: hidden`, `aria-hidden="true"`, the `hidden` attribute). The `{ hidden: true }` option opts back in for the rare cases you deliberately need it — but reaching for it regularly is a sign the element shouldn't be hidden at all, or you should be asserting on the visible state instead.

Some patterns combine multiple roles: a `tablist` containing `tab`s that each control a `tabpanel`; a `listbox` containing `option`s; a `dialog`/`alertdialog` typically needing `aria-labelledby` pointing at an internal heading; a `combobox` with its own associated `listbox`. When a composite widget resists role-based querying, it's almost always because the ARIA scaffolding real users need is missing.

**`logRoles`** (from `@testing-library/dom`) is your X-ray: pass it a DOM node and it prints every role present along with the elements carrying it and their computed accessible names — instantly surfacing an element with an empty `Name ""`, which is your defect. The **Testing Playground** browser extension (and testing-playground.com) lets you click any rendered element and see the query Testing Library would suggest, its computed role/name, and why a role query might fail — invaluable for complex or third-party widgets.

Workflow: render and run `logRoles`, reading every entry for empty names or missing interactive elements; write the *ideal* query you wish worked and run it, reading the error's "here are the accessible roles" listing as a diagnostic; identify the root cause — wrong element type (a `<div>` acting as a control), no accessible name (right role, empty name), or hidden from the tree inappropriately; fix the markup, never the test (no `data-testid`, no `aria-hidden` to suppress); state in a comment what accessibility defect the fix also resolves; use Testing Playground for discovery on complex/unfamiliar widgets.

A concrete pattern worth internalizing: a `<div onClick>` wrapping an SVG "X" icon has *no* implicit role, no accessible name, and isn't keyboard-focusable — `logRoles` prints nothing at all for it. The fix is never adding `aria-label` to the `<div>` (that produces "ARIA theater" — the appearance of accessibility without the substance: still not Tab-focusable, still no Enter/Space activation, still inconsistent across assistive tech). The real fix is `<button type="button" aria-label="Close">`, which gets native keyboard activation and focus management for free, and now both `logRoles` and a screen reader agree it's a real, nameable button. The same pattern applies to a `<div>`-based tab bar (fix: `role="tablist"` wrapper plus real `<button role="tab" aria-selected>` children) and to a dialog (fix: `aria-labelledby` pointing at the modal's own heading, giving it a computed name like "Delete account, dialog").

Common traps: adding `aria-label` (or worse, `role="button"`) to a `<div>` as a shortcut instead of using a real `<button>` — "ARIA theater," missing native keyboard behavior; using `getByLabelText` when `getByRole` with `name` is available and more precise (it confirms both the role *and* the name in one check); forgetting `getByRole` excludes hidden elements by default, so a closed modal correctly fails a `getByRole('dialog')` query unless you use `{ hidden: true }` deliberately; assuming `name` only matches full text exactly — a plain string is exact-but-case-insensitive, while a regex is more robust to minor copy drift; trusting your mental model of ARIA precedence over `logRoles`'s *actual* computed name when an element has multiple possible name sources; multiple identically-named buttons throwing on a single-match query — this is a UX/accessibility problem (screen reader users hear "Save, button" twice with no distinguishing context), not just a test-writing problem, so fix the accessible names, not just the query; and leaving `logRoles` calls in committed test files (it's a diagnostic scratch tool, remove it once you have your passing query).

**Prove it:** Run `logRoles` (or the testing-playground suggestion) on a component, then make a deliberately inaccessible widget (an unlabeled icon button, a `div` acting as a button) queryable by fixing the markup — not by adding a test id. Note the accessibility bug each fix also resolves.

---

## Level 8 — Mocking the Right Layer: Network, Modules, and Boundaries

**Capability:** Draw the mock boundary as far from your own code as possible; know exactly which layers are legitimate to mock.

**Cluster:** the hook-mock problem · MSW (Mock Service Worker) as network-layer interception · legitimate module mocks (browser APIs, third-party SDKs, timers) · fake timers alongside async user-event.

### Teaching

Picture a restaurant kitchen: the dining room is the UI, the chef is your data-fetching hook, the supplier is the network. To test how the kitchen handles a tomato shortage, you could **mock the chef** — tell the test "pretend no tomatoes arrived" — and the plate comes out right, but you've verified zero lines of the chef's actual shortage-handling logic. Or you could **mock the supplier** — intercept the delivery truck and swap in an apologetic note — and now the chef runs their *real* code: calls the supplier, gets the bad news, decides what to serve. Your test now sees the real behavior of every layer between the door and the dining room. The rule: **mock at the true edge of your system, not inside it.** For HTTP, the true edge is the network wire.

The problem with a hook-level mock (`jest.mock('./hooks/useUsers')` returning a canned `{ users, loading, error }`) is everything it fails to verify: whether the hook calls `fetch` with the right URL/method/headers, whether it correctly parses the real API's response shape, whether the component's `loading` branch genuinely renders while a request is in flight, whether a real HTTP 500 flows through the hook into an `error` state the component displays. Rename the hook and the mock breaks even though behavior is identical; change the API's response shape and the hook mock never notices the hook failed to adapt. Every one of those is a regression a real user would hit, and none is caught.

**MSW (Mock Service Worker)** intercepts HTTP/GraphQL requests at the network level — via a Service Worker in browsers, or a Node interceptor in tests — rather than patching `fetch`/`axios` or your own hook. Your component code runs completely for real: it calls `useUsers()`, which calls `fetch('/api/users')`, which MSW intercepts and answers, and the hook parses that response and updates state exactly as it would in production. The only thing that doesn't run is the real network — the correct thing to fake, since it's infrastructure you don't own.

In practice: `setupServer(...)` (from `msw/node`) is configured with **request handlers** built via `http.get`/`http.post`/etc., each matching a method+URL pattern and returning a response via `HttpResponse`. You `server.listen()` once before all tests, `server.resetHandlers()` after each test (critical — without it, one test's override bleeds into the next), and `server.close()` after all tests. `server.use(...)` inside an individual test adds a one-off override — for example, returning a 500 for the error-state test or an empty array for the empty-state test — that `resetHandlers()` then cleans up automatically. Setting `onUnhandledRequest: 'error'` on `server.listen()` turns an accidental real network call (or a URL typo) into a hard test failure instead of a silent hang or warning — strongly recommended.

Not everything is a network call, and some **module mocks are legitimate**: browser APIs jsdom doesn't implement (`window.matchMedia`, `IntersectionObserver`, `ResizeObserver`, `navigator.clipboard`), third-party SDKs with their own side effects (analytics, payment SDKs, auth providers), timer-dependent behavior, and file-system/OS APIs in server-side code. For these, `jest.mock()`/`vi.mock()` at the module level is correct — not for convenience, but because the module genuinely *is* the boundary you don't own. The generalized rule: mock what you do not own, at the point where your code hands off to something external — the network wire for HTTP, the global for browser APIs, the timer API itself for time.

**Fake timers** (`vi.useFakeTimers()`/`jest.useFakeTimers()`) replace `setTimeout`/`setInterval`/`Date` with manually-advanceable stubs, needed for debounce/polling/auto-dismiss logic. They can conflict with async Testing Library queries, since `waitFor`/`findBy*` use real `setTimeout` internally for polling; advancing fake timers inside an `act()` wrapper when the advancement triggers React state updates is one of the few places manually reaching for `act()` is actually correct — you're explicitly controlling time.

Workflow: install MSW and create a shared server setup file exporting default "happy path" handlers plus the `setupServer` instance; wire `beforeAll(listen)`/`afterEach(resetHandlers)`/`afterAll(close)` into your global test setup file; delete the hook mock and any `mockReturnValue` calls entirely; write the success-state test using `findByRole`/`findByText` to await the network-mediated content; write the error-state test using a one-off `server.use()` override returning a non-2xx status, asserting the real error branch renders; write the empty-state test with an empty-array override; and explicitly articulate what each test now proves that the hook mock didn't (real URL/method correctness, real error-branch firing, real distinction between "still loading" and "zero results").

Common traps: forgetting `resetHandlers()` in `afterEach`, so a `server.use()` override from one test leaks into the next (put it in the global setup file, not per test file); using `onUnhandledRequest: 'warn'` in CI, letting a real accidental network call hang or silently mislead instead of hard-failing; abandoning network-level mocking because a URL has dynamic segments — MSW supports path parameters (`:id`) and wildcards natively; asserting before the mocked fetch resolves, since even an instantly-resolving mock still goes through a microtask tick (use `findBy*`, not `getBy*`, for anything downstream of the mock); mocking your own API-client wrapper module instead of the network underneath it, which skips verifying the client's base URL/auth headers/timeout configuration; over-mocking third-party SDKs entirely and then asserting the mock was "called correctly" — you're now testing that you called your own mock, not that the real form or flow works; fake timers stalling `findBy*`/`waitFor` because their internal polling relies on real `setTimeout` — advance timers explicitly inside `act`, or scope fake timers away from the fetch-dependent assertions; and reflexively `jest.mock()`-ing your own data-fetching hooks purely because it's the first pattern most tutorials show.

**Prove it:** Convert a test that mocks an internal fetch hook into one that mocks responses at the network boundary instead, covering both a success and an error/empty state. Verify the component renders the real branch for each, and articulate why this catches more regressions than the hook mock did.

---

## Level 9 — Anti-Patterns, Flakiness, and Reading Failures

**Capability:** Diagnose any flaky or mysteriously failing test, recognize the canonical anti-pattern catalogue on sight, and enforce it mechanically via lint.

**Cluster:** the ten canonical anti-patterns · why flaky tests happen (timing, order, non-determinism in waitFor) · reading Testing Library's verbose error output · eslint-plugin-testing-library and eslint-plugin-jest-dom.

### Teaching

Imagine a building inspector who checks whether the scaffolding is still standing rather than whether the finished walls are square. The scaffolding is meant to come down — every one of their reports goes wrong the moment the real work finishes. That's exactly what an anti-pattern test does: it grabs onto scaffolding — a `data-testid` that was only ever a convenience, a CSS class that changed in a rename, a selector that works only because elements happen to nest in a particular order. The test passes today; the scaffolding comes down during a routine refactor that changes nothing a user would notice; the test turns red and someone burns thirty minutes proving the app is still fine. **Flakiness** is the same problem with a time dimension: a test that passes on your machine and fails in CI, or passes nine times and fails the tenth, depends on ordering, timing, or leftover state — none of which the user cares about.

Anti-patterns enter a suite through three doors: **speed** (typing `data-testid` is faster than working out the right role/name); **unfamiliarity with async** (not knowing `userEvent` methods return promises, or that post-fetch state needs `findBy`, produces a test that happens to pass once on a fast machine and gets committed); and **copying examples without understanding** (`act()` shows up in React's own docs and old tutorials, so developers wrap things in it defensively without knowing what the warning actually means, hiding the symptom instead of fixing the cause).

The mechanism of flakiness has three usual suspects: **timing** (a `waitFor` retry window that's just barely long enough locally but not under CI load); **order** (a test relying on module-level state a previous test left behind — an un-reset mock, an uncleared timer, a mutated global); and **non-determinism inside `waitFor`**, where side effects placed in the callback re-run every time the callback retries — if assertion A passes but assertion B fails, the *whole* callback re-executes, potentially double-firing an API call or a state mutation.

Testing Library's error output, read correctly, is a map rather than noise: it prints the failing query plus the full rendered DOM at that moment. If you expected a button and the tree shows a `<div>` with no role, the bug is markup. If the button is there but its accessible name is subtly different from what you queried (e.g., "Signing in…" instead of "Sign in" because the assertion ran before an async request completed), the output tells you that directly — read it before reaching for `screen.debug()`.

**The ten-item catalogue**, each with a one-move fix:

1. **`getByTestId` as the default query** — passes through refactors that break real users (a button losing its accessible name still has its `data-testid`); couples tests to private naming. Fix: `getByRole` + `name` as default, test id only as documented last resort.
2. **`container.querySelector` / direct DOM traversal** — couples to CSS classes, DOM depth, or element order, all of which change in refactors with zero user impact; especially dangerous with hashed CSS-module/Tailwind class names. Fix: always go through `screen`.
3. **`fireEvent` instead of `userEvent`** — one synthetic event instead of the full real cascade; components with hover/focus/input-mask behavior behave differently under `fireEvent` than in a real browser. Fix: `userEvent.setup()` + awaited `user.*` calls as default.
4. **Missing `await` on `userEvent` calls** — the single most common cause of intermittent failures; passes on a slow machine where the microtask queue happens to flush in time, fails in CI. Fix: always `await`; consider `@typescript-eslint/no-floating-promises`.
5. **Multiple assertions inside one `waitFor` callback** — the whole callback re-runs on each retry if any assertion throws, so any side effect inside it (a mock call, a mutation) fires again, sometimes double-triggering real work. Fix: use `findBy` for element-appearance, or split into separate single-assertion `waitFor` calls.
6. **Unnecessary `act()` wrappers** — redundant when wrapping an already-awaited `userEvent` call; the real damage is cognitive, since it normalizes cargo-culting `act()` and can hide a genuine warning elsewhere. Fix: remove it; treat any remaining `act()` as a code smell needing a comment justifying it.
7. **Asserting absence with `getBy`** — throws before the assertion even runs, producing a confusing "unable to find" error instead of a clean assertion failure. Fix: `queryBy` for any absence check.
8. **Leaky state between tests** — a module-scope mock never reset, a `window`/`localStorage` value never cleaned up, an MSW handler override never removed; produces order-dependent, CI-only failures that vanish when run in isolation. Fix: declare mocks per-test or in `beforeEach`, call `jest.clearAllMocks()`/`resetAllMocks()` in `afterEach`, call `server.resetHandlers()` after each test.
9. **Brittle exact-text matching on dynamic/localized strings** — breaks when a count changes, a locale changes punctuation, or a copy tweak is unrelated to functionality. Fix: match the stable substring via regex, or assert role presence instead of full label text.
10. **Asserting on implementation details (call counts, internal state)** — React Strict Mode's double-invocation of effects, or a correct memoization change, can alter a call count with zero user-facing effect. Fix: assert on the meaningful payload (`toHaveBeenCalledWith(...)`), not the count.

**`eslint-plugin-testing-library`** and **`eslint-plugin-jest-dom`** encode much of this catalogue as lint rules, catching mistakes before a human review even starts: `no-node-access` flags `container.querySelector`/`.parentElement`/`.children`; `no-container` flags destructuring `container` from `render`; `prefer-screen-queries` enforces `screen.*`; `await-async-utils`/`await-async-queries` catch missing `await`s on the *find*-side (not the missing-await-on-a-non-promise direction, which needs discipline or review); `no-unnecessary-act` flags redundant wrapping; `prefer-presence-queries` flags `getBy`/`queryBy` used backwards. The plugin is the enforcement layer; the catalogue above is the understanding layer — both are required, since the linter catches mechanical violations but not semantic ones (a role query with the wrong name, or an assertion that can never fail, both pass lint and still give false confidence).

Diagnosing flakiness systematically: run the failing test in isolation — if it still flakes, the problem is internal timing/non-determinism; if it stops flaking, the problem is cross-test pollution. Check for shared mutable state at module scope. Check every `userEvent`/`findBy` call for a missing `await`. Check every `waitFor` callback for side effects that shouldn't be there. Run the suite three times in a row — flakiness that appears only occasionally needs repeated runs to surface, and "passed on run 1 and 2, failed on run 3" means it isn't fixed yet. Check timer interactions: components using `setTimeout`/`setInterval` need explicit fake-timer setup/teardown or they can leak firing callbacks into the next test.

**Prove it:** Take a small suite riddled with anti-patterns (`testId` queries, `querySelector`, a missing `await`, an assertion inside `waitFor`) and refactor each to the idiomatic form, leaving a short note per fix on the failure mode it would have caused. Optionally wire up the Testing Library eslint plugin and make the suite pass clean.

---

## Level 10 — Architecting a Maintainable, Framework-Agnostic Suite

**Capability:** Make intentional, team-wide decisions about test architecture that outlast any individual contributor.

**Cluster:** custom render harness (provider injection) · page-object-lite interaction helpers · the testing pyramid boundary (component/integration/e2e) · framework-agnostic conventions via the shared DOM Testing Library core · lint-enforced conventions and onboarding.

### Teaching

Picture a well-run kitchen where every cook knows the house mise en place — where the salt lives, which knife for which cut, how a plate should look before it leaves the pass. A new hire slots into the shared system rather than inventing their own. A test suite without architecture is the opposite: one engineer imports `render` directly, another wraps their own provider chain, a third skips providers entirely without knowing they're needed and the test passes in isolation but would fail with real data. Over time the suite becomes a patchwork of contradictory idioms — some fast and reliable, some slow and flaky, and nobody can explain why. This level is about designing the *kitchen*, not just individual techniques.

**DOM Testing Library is the shared, framework-agnostic core** underneath every binding (`@testing-library/react`, `/vue`, `/svelte`, `/angular`); each binding's only job is mounting into a real DOM node and handing back a `container` the same core can query. This means the query priority hierarchy — role first, label second, text third, test id last — is not a React concept, it's a DOM concept, and it transfers unchanged across a framework migration or a multi-framework organization.

A **custom render** is just a function that calls the real `render` with a `wrapper` prop. You build one `AllProviders` component nesting every context a real app tree needs (router, theme, global store, i18n, query-cache client), export a `renderWithProviders` (typically re-exported as `render`), and re-export the rest of Testing Library's surface from the same file — so every test in the codebase imports `render`/`screen`/`userEvent` from one place. Add a new provider once, in one file, and every existing test picks it up automatically; that's the leverage.

The **page-object-lite pattern** is Testing Library's lighter cousin of the classic Selenium page object. Instead of a stateful class wrapping an entire page, you write plain async **interaction helpers** — functions expressing a user action in terms of the current `screen` (`fillLoginForm({ email, password })`, `submitLoginForm()`). A test body then reads like acceptance criteria — render, `fillLoginForm(...)`, `submitLoginForm()`, assert — rather than a DOM-manipulation script. When a redesign changes a label from "Email address" to "Work email," you fix one helper and every caller passes again.

The **testing pyramid**, sharpened for a Testing Library suite: **component tests** render one component in isolation with its network mocked (usually via MSW) — fast, fine-grained, the bulk of the suite. **Integration tests** render a whole feature slice (a page/route component) with real child components but still MSW-mocked network — they catch cross-component wiring bugs component tests miss, while staying sub-second in jsdom. **End-to-end tests** run in a real browser against a real/staging server — the only place to catch actual CSS visibility, browser-specific APIs, SSR hydration, real cookie-based auth flows — and because they're expensive, they're reserved for critical user journeys only. The decision rule: **use the lowest level that can actually catch the bug you care about.**

If an organization runs multiple frameworks, conventions unify at the DOM Testing Library layer since the query vocabulary is identical across bindings — what differs is only the render-harness file, the setup/config wiring, and any framework-specific matcher quirks (though `jest-dom` itself works everywhere). Interaction helpers written against `screen` (not framework-specific utilities) can often be shared verbatim.

`eslint-plugin-testing-library` rules turn conventions from "did you remember?" into "did CI pass?" — `prefer-screen-queries`, `prefer-by-role`, `no-node-access`, `no-wait-for-multiple-assertions`, `no-unnecessary-act` are the ones worth enabling as errors, not warnings, once a codebase is clean.

Workflow, in phases: **audit** — grep for every raw `render` import to find the migration's blast radius, inspect five representative test files to find the union of providers they manually wire, and identify the top recurring interaction sequences as your first helper candidates. **Build the harness** — create the render file, wire every needed provider (accepting configuration via options for things like router initial route or preloaded store state), re-export the full Testing Library surface, and point your test-runner setup file at it. **Build helpers** — one file per domain (auth, navigation, forms), each a plain async function using `userEvent` and `screen`, exported from a single index. **Migrate one real feature** — swap the raw import for the harness import, delete manual provider wrapping, replace repeated interaction sequences with helper calls, run, fix failures (commonly: router not initialized, query-client retry not disabled, i18n fixtures not loaded), and measure the improvement (lines removed, assertions per test). **Write a short conventions document** (under two pages) covering where to import from, query priority, the mock boundary rule, the async-tool decision rule, the pyramid rule, and how to add a new helper — then actually link it from the README and PR template, since an undiscovered document enforces nothing. **Enforce with lint**, phasing rules in as warnings before escalating to errors once violations reach zero.

A concrete before/after: a raw test manually assembling `QueryClientProvider`/`I18nextProvider`/`AppThemeProvider`/`MemoryRouter` inline, with `rest.post(...)` handler setup and a `waitFor` wrapping a single assertion, collapses — once the harness and a `signIn()` helper exist — to a `render(<LoginPage />)`, an `await signIn()`, and one `await screen.findByRole(...)` assertion: well under half the length, every remaining line mapping directly to user experience, readable by a new contributor with zero knowledge of the provider stack.

Common traps: baking test-specific configuration (like Redux `preloadedState`) into a fixed `AllProviders` instead of accepting an options bag, making that configuration inaccessible per-test; forgetting `server.resetHandlers()` between tests once MSW is part of the harness (same Level 8/9 trap, now at scale); writing interaction helpers so fine-grained they're just noisy indirection (`typeInLabeledInput(label, value)` isn't a helper, it's a re-wrapped primitive) versus so coarse-grained that a failure gives no clue where it happened (`completeCheckout(order)` doing everything including assertions) — helpers should encode one unit of *user intent*, and assertions stay in the test body; calling `userEvent.setup()` freshly inside every helper instead of once per test, fragmenting pointer/keyboard state; a conventions document that lives somewhere nobody reads (link it from the README, the PR template, and onboarding); applying the harness to snapshot tests, which test structure rather than behavior and don't actually benefit from any of this (replace `toMatchSnapshot()` with explicit behavioral assertions); and multi-framework teams silently diverging on conventions (React team defaults to `getByRole`, Vue team defaults to `getByTestId`) unless the conventions and lint config live in one shared, installable package.

**Prove it:** Design and document a test architecture for a multi-framework or multi-team codebase: build a custom `render` that wires all required providers, define shared interaction helpers, and write a short conventions guide covering query priority, mock boundary, and when to reach for e2e. Prove it by porting a real feature's tests onto the new harness.

---

## Glossary

**accessible name** — The human-readable label assistive tech announces for an element. Computed from visible text, `aria-label`, `aria-labelledby`, or a linked `<label>`. `getByRole('button', { name: /submit/i })` matches by this value.

**accessibility tree** — The browser's internal representation of the page exposed to assistive technologies. Testing Library queries operate against it, not raw HTML.

**act warning** — A React console warning printed when state updates happen outside `act()`. `render`, `userEvent`, and `waitFor` wrap interactions in `act()` automatically; fix by awaiting async interactions rather than manually wrapping.

**ARIA role** — A semantic annotation (`role="..."`) communicating an element's purpose to assistive tech. See also: implicit role, role priority.

**async utilities** — `waitFor`, `waitForElementToBeRemoved`, and the promise-returning `findBy*` queries. Replace manual `setTimeout` hacks.

**behavior over implementation** — The core philosophy: assert what the user sees and can do, not how the component is built internally.

**cleanup** — Automatic teardown that unmounts rendered trees between tests, wired via `afterEach` automatically in modern setups.

**click** — `userEvent.click(element)`, simulating the full pointer sequence, more realistic than `fireEvent.click`.

**component test** — A test mounting a single UI component in isolation, exercised through user-facing interactions.

**container.querySelector** — Direct DOM querying via CSS selectors on the `container` returned by `render`; an anti-pattern that bypasses accessibility-oriented queries.

**custom render** — A wrapper around `render` that injects application-wide providers, typically exported from a `test-utils.ts` file.

**DOM Testing Library** — The framework-agnostic core providing the query engine, async utilities, and `screen`. Framework packages wrap it.

**end-to-end test** — Runs the fully deployed app in a real browser against real/staging services. Testing Library itself does not run these.

**eslint-plugin-jest-dom** — Enforces best-practice jest-dom matcher usage.

**eslint-plugin-testing-library** — Enforces Testing Library conventions (bans `container.querySelector`, `getBy*` inside `waitFor`, etc.) at lint time.

**exact match** — Default case-sensitive, full-string match for string queries. Use a regex or `{ exact: false }` for partial/case-insensitive matching.

**fake timers** — Jest/Vitest feature replacing `setTimeout`/`setInterval`/`Date` with manually-controlled stubs.

**findAllBy / findBy** — Async query variants returning a promise (array or single element) that polls until a match exists or times out.

**fireEvent** — Dispatches a single synthetic DOM event. Prefer `userEvent` for behavioral fidelity.

**getAllBy / getBy** — Synchronous queries that throw if the expected count (one-or-more / exactly-one) isn't met.

**getByAltText / getByDisplayValue / getByLabelText / getByPlaceholderText / getByRole / getByTestId / getByText / getByTitle** — The named query-method family, ordered highest to lowest priority as: role, label text, placeholder text, text, display value, alt text, title, test id.

**implementation detail** — Any internal aspect users can't observe: state, props, styling-only class names, internal method/component names.

**implicit role** — The ARIA role a native HTML element carries without an explicit `role` attribute.

**integration test** — Exercises multiple units/layers together (component tree, context, mocked API) without a real server.

**jest-dom** — Extends `expect` with DOM-specific matchers (`toBeInTheDocument`, `toBeVisible`, `toHaveTextContent`, `toHaveClass`, etc.).

**jsdom** — A pure-JS DOM/HTML implementation running in Node; the default Jest test environment.

**keyboard interaction** — Simulated key presses via `userEvent.keyboard(...)`, `userEvent.type(...)`, `userEvent.tab()`.

**logRoles** — Prints every ARIA role in a container plus its elements, for debugging failing `getByRole` queries.

**Mock Service Worker (MSW)** — Intercepts HTTP/GraphQL requests at the network level (Service Worker in browsers, Node interceptor in tests). The recommended API-mocking approach.

**module mock** — Replacing an entire module's exports with controlled stubs (`jest.mock(...)`). Legitimate for true external boundaries; an anti-pattern when overused on your own code.

**network mocking** — Intercepting outgoing HTTP requests and returning controlled responses, paired ideally with MSW.

**normalizer** — A function pre-processing text before comparison; the default trims/collapses whitespace.

**over-mocking** — Mocking so many dependencies a test no longer exercises real behavior.

**page object** — A helper encapsulating queries/interactions for a page or component behind a higher-level API.

**provider wrapper** — A component wrapping the unit under test with context providers (router, store, theme), supplied via `render`'s `wrapper` option.

**query / query priority** — The mechanism for locating DOM elements, and Testing Library's recommended ordering from most to least preferred (role → label → placeholder → text → display value → alt → title → test id).

**queryAllBy / queryBy** — Synchronous queries returning `null`/empty-array instead of throwing on zero matches; the correct choice for absence assertions.

**React Testing Library** — The React adapter (`@testing-library/react`) providing `render`, `screen`, `act`-wrapped utilities, and `renderHook`.

**regex matcher** — Passing a `RegExp` for partial/case-insensitive text matching.

**render** — Mounts a component into a real DOM node and returns bound query helpers; most modern code queries via `screen` instead of the returned object.

**renderHook** — Mounts a custom hook inside a minimal wrapper for isolated testing.

**role priority** — See query priority; within `getByRole` itself, narrow with `{ name }`, `{ level }`, `{ checked }`, `{ expanded }`, `{ selected }`, `{ hidden }`.

**screen** — The global query surface bound to `document.body`; the canonical modern usage over destructured `render()` queries.

**screen.debug** — Prints a formatted DOM snapshot to the console; the primary first debugging tool.

**tab** — `userEvent.tab()` simulates Tab-key focus movement (`{ shift: true }` for reverse).

**test flakiness** — Non-deterministic pass/fail with no code change; usually unresolved async, timer-dependent logic, or race conditions.

**test id anti-pattern** — Overusing `data-testid`/`getByTestId`, verifying nothing about accessibility and breaking on attribute renames.

**Testing Library** — The umbrella family (`@testing-library/*`) built on "the more your tests resemble how your software is used, the more confidence they give you."

**Testing Playground** — An interactive tool (site + browser extension) suggesting the best query for any clicked element.

**testing pyramid** — Many fast unit tests, fewer integration/component tests, few slow e2e tests; Testing Library component tests occupy the middle layer.

**toBeInTheDocument / toBeVisible / toHaveTextContent** — Core jest-dom matchers for presence, actual visibility, and text-content assertions respectively.

**type** — `userEvent.type(element, 'text')` fires the full per-character keyboard event sequence; more realistic than `fireEvent.change`.

**user-event** — The `@testing-library/user-event` package simulating realistic interactions via full DOM event sequences; v14 introduced `userEvent.setup()`.

**Vue Testing Library** — The Vue adapter (`@testing-library/vue`), exposing the same `render`/`screen` API as React's.

**waitFor** — Retries a callback until it stops throwing or times out; keep callbacks to a single condition.

**waitForElementToBeRemoved** — Resolves once a previously-present element leaves the DOM; more precise than a negative `waitFor` assertion.
