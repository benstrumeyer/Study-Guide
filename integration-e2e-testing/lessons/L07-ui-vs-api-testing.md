# L07 — Testing Through the UI vs Through the API

> **The highest-leverage decision in system-level testing is not which assertions to write — it is which entry point to use**: UI-driven tests are maximally realistic but expensive and brittle; API-driven tests reach nearly the same backend behavior at a fraction of the cost and flake.

**Tier:** Advanced  ·  **Lesson handle:** For a suite of UI-driven E2E tests, a per-scenario decision table (keep-in-UI or reassign to API/integration, with reasons), plus resilient-style rewrites (role/accessible-name selectors, state-based waits) and a page-object boundary sketch for the scenarios that stay.

---

## Intuition

Imagine you are hired to certify that a new office building is safe and functional. You have two broad strategies.

The first: you personally ride every elevator, walk every corridor, open every office door, run every tap, and flip every light switch — exactly as a future occupant would. This is the most realistic possible check. If anything is wrong anywhere in the building, you will find it. But it is also exhaustively slow, you can only do one thing at a time, and if the lobby receptionist is on a fifteen-minute break you cannot even begin. Break a door handle during your inspection and you cannot tell whether it broke because of a flaw in manufacturing or because you pulled it at an odd angle.

The second: you read the architectural blueprints, verify that the structural engineer's load calculations are signed off, walk the stairwells of a representative sample of floors, test the fire suppression system by triggering it at the control panel (not by starting a fire), and confirm the HVAC is delivering conditioned air at every distribution point by reading the sensors — not by going to every room and feeling the air personally. You still do a handful of genuine walk-throughs of the paths a real occupant would care about most: the entrance, the elevator to the main floor, the fire exit. But you do not re-prove the whole structure from the lobby every time.

The blueprints and control-panel checks are your API-driven tests. The walk-throughs of critical paths are your UI-driven tests. The skill is knowing which rooms genuinely require the walk-through and which ones can be certified from the panel room.

That is what this lesson is about.

---

## What's actually happening

### The UI-driven test: maximum realism, maximum fragility

A UI-driven end-to-end test launches a real browser, navigates to your application, interacts with it the way a human would — click, type, scroll, wait for a response — and asserts on visible state. Every layer of the system participates: the JavaScript bundle, the rendering engine, the network stack, the server, the database, and any external services. If the test passes you can genuinely say "a user can complete this journey."

That comprehensiveness is the appeal. The fragility is the price.

**What makes a UI-driven test expensive to maintain:**

- **Markup coupling.** The test knows where a button is by some identifier — a CSS class, an element ID, an XPath expression, a position in the DOM. A designer renames a class, a developer restructures the component tree, a framework migration changes the rendered HTML — any of these break the test without changing behavior at all. The test is red; the application works fine.

- **Rendering timing.** A browser test lives in an asynchronous world. The page loads, JavaScript hydrates, an animation plays, a spinner appears and disappears, data fetches resolve on the network. A test that does not wait for the right signal will sometimes assert before the page is ready. Add 50ms of latency under CI load and a test that was green locally turns flaky on the build server.

- **Browser driver overhead.** Launching, controlling, and tearing down a browser is inherently slower than making an HTTP call. A moderate suite of browser tests can take ten minutes where the equivalent API-level suite takes thirty seconds.

- **Failure localization.** When a browser test fails, the failure could be anywhere: a JavaScript error, a network timeout, a server exception, a database constraint violation, a misconfigured environment variable, or a selector that no longer matches. The test says "the journey failed." It does not say where.

None of these are arguments against browser tests. They are arguments for spending them carefully.

### The API-driven test: nearly the same backend, a fraction of the cost

An API-driven system test drives the application through its public API — typically over HTTP — without involving a browser. It sends a request, reads the response, inspects headers, checks a follow-up query, asserts on side effects (emails queued, records written, events published). Every backend layer participates: routing, middleware, business logic, database, integrations. The only thing that does not run is the browser, the JavaScript bundle, and the DOM rendering.

That omission sounds significant. In practice it is usually small.

Most behavior that matters — authorization, data validation, persistence, state transitions, business rules, error handling, integration with external systems — lives entirely in the backend. A user "checking out a shopping cart" involves the UI for exactly one thing: presenting the form and submitting it. Everything interesting — inventory reservation, payment processing, order creation, confirmation email dispatch — happens in the backend and is fully exercised by a well-constructed API test.

**What makes an API-driven test cheaper:**

- **No selector coupling.** There is no DOM. There are no class names, no XPath, no rendered tree. An API test couples to the API contract — the URL shape, the request schema, the response schema, the status codes. Those are intentionally stable surfaces designed to be depended on.

- **No rendering timing.** An HTTP response either arrives or it does not. There is no spinner, no animation, no hydration delay. Asynchrony still exists (async background jobs, event propagation) but it is bounded and testable at the right level of abstraction.

- **Speed.** Making an HTTP request to a local server takes milliseconds. A suite of hundreds of API-level system tests often runs in the time it takes a browser to fully load a single page.

- **Sharp failure localization.** When an API test fails, the stacktrace is usually on your server. A 500 response with a logged exception is far easier to diagnose than a browser test that timed out waiting for a button to become clickable.

### The resolving principle: test through the UI only what is genuinely about the UI

These two entry points are not competing philosophies. They are tools with different cost profiles and different things they verify. The correct choice is not "always API" any more than it is "always UI." The correct choice is: **test through the UI only what is genuinely about the UI.**

What is genuinely about the UI?

1. **Critical user journeys where the rendered path matters end-to-end.** If your business depends on a user successfully completing checkout, and checkout involves a multi-step wizard with client-side validation and a third-party payment iframe, you want at least one browser test that walks that path completely. Not because the backend cannot be tested otherwise, but because the assembled experience — the specific sequence of pages, the transitions, the error states the user sees — is itself a concern.

2. **Rendering and interaction concerns only a browser can verify.** Keyboard navigation, focus management, responsive layout at a specific viewport, a CSS animation that gates user progress, a drag-and-drop interaction — these are things a browser test verifies and an API test cannot.

3. **JavaScript-heavy behavior that lives almost entirely in the client.** A rich text editor, a real-time collaborative canvas, a client-side validation flow with complex conditional logic — the backend may be nearly absent. An API test would prove almost nothing.

Everything else should be pushed down.

Authorization logic? API test. Data validation? API test (and below that, a unit test on the validator). The "create an account" happy path that you have already verified has the right markup? API test. The "forgot password" flow where you care that the email is sent and the token works? API test or integration test. The error message when a 404 is returned? An API test confirms the 404; a unit test on the component confirms the rendering of the error state.

### The spectrum is a dial, not a binary switch

There is no hard line between "UI test" and "API test." There is a spectrum of entry points:

- Full browser test with real server and real database
- Browser test with an in-memory or containerized database
- Browser test with an API server stub (the frontend in isolation)
- API test with real server and real database
- API test with containerized dependencies
- API test with an in-process test server and mocked collaborators
- Unit test of a single service with all collaborators doubled

The lesson from Rung 3 (The Test Double Line) applies here again: draw the line at the right seam. For system-level tests, the seam you are drawing is between "does the rendering layer participate?" and "does the rendering layer sit this one out?"

### Resilient UI selectors: role and accessible name

When you do keep a test in the browser, the primary cause of fragility is selector coupling. The antidote is selecting by what the element *is to the user* rather than what it *is in the DOM*.

Every interactive element has a role — button, link, textbox, checkbox, dialog, heading — that describes its semantic purpose. Most have an accessible name — the label the screen reader would announce. These are the most stable identifiers in the entire UI: they are stable because changing them is a *user-facing change*, which means the test breaking is correct behavior. A test that breaks because a developer renamed a class from `btn-primary` to `button--primary` was wasting everyone's time. A test that breaks because a developer changed "Submit Order" to "Place Order" is doing its job.

The principle: when writing a UI-driven test selector, ask "what would a screen reader tell a user this element is?" and select by that. The exact API for doing so varies by the testing tool you use — consult your framework's documentation. The principle is tool-agnostic and universally applicable.

Do not select by:
- CSS class names that exist for styling
- Auto-generated IDs that encode internal framework identifiers
- XPath that encodes structural position in the DOM (`/div[3]/span[2]/button`)
- Text content that is subject to i18n or copywriting changes (with care — some text-based selectors are actually the right choice if the text is stable and meaningful)

Do select by:
- ARIA roles and accessible names
- Semantic HTML element types where they are stable and meaningful
- Stable `data-testid` attributes you own and control (as a last resort — it is better than a class, but worse than a role)

```typescript
// Fragile: coupled to markup structure
await page.click("div.checkout-form__submit-btn");

// Resilient: coupled to the accessible interface contract
await page.getByRole("button", { name: "Pay now" }).click();
```

### Wait on observable conditions, not the clock

The other primary source of UI test flakiness is timing. The fix is always the same: wait on a condition the application makes observable, not on a fixed duration.

"Wait 2 seconds for the spinner to go away" is a guess. It will be wrong sometimes — too short under load, and unnecessarily slow the rest of the time. "Wait until the submit button is no longer disabled" is a fact. It waits exactly as long as needed, no more, no less, and it is tied to the actual state the application exposes.

Observable conditions to wait for:
- An element becoming visible or gaining focus
- A network request completing (most modern testing tools can intercept this)
- A specific text or count appearing in a list
- A URL changing to a specific path
- A toast or notification becoming visible
- An element being removed from the DOM

The general rule: find the application state transition you care about and wait for the signal that announces it, rather than sleeping and hoping the transition has finished.

### Page objects and the screenplay pattern: managing the coupling you cannot eliminate

Some UI coupling in browser tests is unavoidable. If you test through the UI, you have to talk to the UI somehow. The question is whether that coupling is concentrated or smeared.

A smeared suite has selector strings like `"button.checkout-form__submit-btn"` repeated in forty test files. When the selector changes, you update forty files. When the checkout flow changes, you update forty files. The suite becomes expensive to maintain even for legitimate changes.

The **page object** pattern concentrates this coupling. A `CheckoutPage` class (or object, or module) owns all the selectors and interactions for the checkout flow. Tests talk to `CheckoutPage.submitOrder()` and `CheckoutPage.assertOrderConfirmed()`. The selector string lives in exactly one place. When the markup changes, you update the page object and every test that uses it benefits.

The **screenplay pattern** goes further, organizing tests around *actors*, *tasks*, and *questions*. An actor (representing a user persona) performs tasks (high-level user intentions like "complete checkout") which are composed of interactions (low-level browser operations). Tests read at the level of user intent; the browser machinery is encapsulated below. The screenplay pattern scales better to large suites because the vocabulary of tasks is reusable across many test scenarios.

Both patterns serve the same purpose: they give you a boundary where the UI coupling lives, so that when the UI changes, the test logic does not have to.

Where does the page-object boundary live? At the level of user intent, not at the level of DOM operations. A `CheckoutPage` exposes `fillInShippingAddress(address)`, not `typeIntoElement("#address-line-1", address.line1)`. The first is stable because the concept of filling in a shipping address is stable. The second is fragile because it mirrors the DOM.

### The advanced skill: auditing a bloated browser suite

You have inherited a test suite with 200 browser tests. CI takes forty minutes. Failures are constant. Nobody trusts red builds anymore. How do you fix it?

The skill is triage: look at each scenario and ask "does this test verify something a browser is uniquely suited to verify, or is it testing backend behavior that would be cheaper and steadier at the API layer?"

A reliable heuristic: if you removed the browser and replaced the interaction with a direct API call, would the test still catch the same class of bugs? If yes, it should probably be an API test. If no — because the concern is a client-side interaction, a rendering edge case, a multi-step wizard flow, an animation gate — it may belong in the browser.

Signs a browser test belongs at the API layer:
- The test fills in a form and asserts on a database record — nothing about the rendering matters
- The test verifies that a 404 path shows an error — the 404 is a backend concern; the rendering of the error can be a component unit test
- The test verifies that a forbidden action is rejected — authorization belongs at the API layer
- The test duplicates an integration test that already exists, just expressed via the browser
- The test is green, flaky, and nobody knows why it exists

Signs a browser test belongs in the browser:
- The test verifies a multi-step flow where the client-side state transitions between steps are the concern
- The test verifies a client-side validation that blocks submission before the server is ever contacted
- The test verifies accessibility behavior — tab order, focus management, screen reader announcements
- The test verifies a rendering state that the backend has no visibility into
- The test covers a critical business journey end-to-end and is worth its cost

The reassignment is not a demotion. An API test that reliably catches the same bug class as a browser test is strictly better: it runs faster, fails less often, and localizes failures more precisely. You lose nothing and gain a lot.

### How this connects to API design

There is a feedback loop here that is worth naming: API-driven testing is only viable if the application has a well-specified, usable API. If your backend is essentially inaccessible without the frontend — if creating an order requires navigating a session-cookie-based flow that only works from a browser, if the API has no documented contract, if every endpoint requires a fresh CSRF token obtained from a rendered page — then you are forced into browser tests even for behavior that does not need them.

A clean public API with predictable authentication (tokens, not browser sessions), documented request and response shapes, and test-friendly authentication bypass (a designated test credential, not a hardcoded backdoor) is what makes API-level system testing practical. When you find yourself unable to write an API test for something that should not need a browser, the root cause is often an API design problem. Name it as such.

This is one of the places where the test suite gives you design feedback. Difficulty testing is a design signal.

---

## The workflow (copy this)

This workflow takes you through auditing an existing browser-test suite and producing the lesson artifact: a per-scenario decision table plus resilient rewrites for the tests that stay.

**Step 1: Inventory the existing suite.**

List every browser test scenario. For each, write one sentence describing what behavior it actually verifies — not what it does mechanically ("fills in the form") but what it proves ("a new user can register with a valid email address and is redirected to the dashboard").

**Step 2: Apply the "browser-unique?" test to each scenario.**

For each scenario, ask: "If I replaced the browser interaction with a direct API call, would this test still catch the same class of bugs?" Record Yes or No. If No, note why — what is the browser-specific concern?

**Step 3: Classify each scenario.**

Mark each as:
- **Keep-in-UI** — the concern is genuinely browser-specific (critical journey, rendering, interaction, client-side behavior)
- **Reassign to API** — the concern is backend behavior; the browser is incidental
- **Reassign to integration** — the concern is a specific component boundary (e.g., database + service layer), not system-wide
- **Reassign to unit** — the concern is a single function or component's isolated behavior

**Step 4: Rewrite the kept UI tests with resilient selectors.**

For each test that stays in the browser, audit every selector. Replace fragile CSS-class or XPath selectors with role/accessible-name equivalents. For every `sleep` or fixed wait, identify the observable condition the application exposes and replace the sleep with a condition wait.

**Step 5: Sketch the page-object boundary.**

For each screen or flow that appears in the kept tests, define the page-object boundary: what high-level methods does it expose? These methods should be at the level of user intent ("submit the order", "assert the confirmation is shown") not DOM mechanics ("click the button with class X").

**Step 6: Write the reassigned tests at their correct layer.**

For each scenario reassigned to API, write the equivalent API test. Verify it catches the same class of bugs. Run both the old and new versions against a broken build to confirm. Then delete the browser version.

**Step 7: Update CI.**

Separate the kept UI tests from the rest. In most pipelines, the right place for browser tests is a dedicated stage that runs after the API and integration layers pass. Failing fast on cheaper signals first means a broken backend is caught in thirty seconds rather than forty minutes.

---

## Produce the artifact

The lesson handle is a **per-scenario decision table** plus resilient rewrites and a page-object sketch. Here is the template:

```markdown
## UI vs API Test Audit — [Feature Area or Suite Name]

### Decision Table

| # | Scenario | Current layer | Keep/Reassign | Reason | Target layer |
|---|----------|---------------|---------------|--------|--------------|
| 1 | New user registration happy path | Browser | Reassign | No rendering concern; validates backend logic | API |
| 2 | Checkout wizard — multi-step client-side state | Browser | Keep | Client-side state transitions between steps are the concern | Browser |
| 3 | 404 page shows error message | Browser | Reassign | 404 is backend; error rendering is a component unit test | API + unit |
| 4 | Payment form — card number validation blocks submission | Browser | Keep | Client-side validation that runs before any server contact | Browser |
| 5 | Admin cannot access user-management page (403) | Browser | Reassign | Authorization is a backend concern; API test is cheaper | API |
| 6 | Drag-and-drop reorder of items in list | Browser | Keep | Interaction only a browser can verify | Browser |

---

### Resilient Selector Rewrites (for kept tests)

**Scenario 2 — Checkout wizard**

Before (fragile):
- Selector: `div.checkout-wizard__step-2 input.shipping-form__street`
- Wait: `sleep(1500)` after clicking "Next"

After (resilient):
- Selector: role=textbox, accessible name="Street address"
- Wait: wait until element with role=heading and name="Shipping Details" is visible

**Scenario 4 — Payment form validation**

Before (fragile):
- Selector: `#submit-btn`
- Assert: button has class `disabled`

After (resilient):
- Selector: role=button, accessible name="Pay now"
- Assert: button is disabled (by ARIA or attribute, not class)

---

### Page-Object Boundary Sketch (for kept tests)

**CheckoutPage**
- `fillShippingAddress(address: { line1, city, postcode })`
- `proceedToPayment()`
- `fillCardDetails(card: { number, expiry, cvv })`
- `submitOrder()`
- `assertOrderConfirmed(orderId: string)`
- `assertValidationError(field: string, message: string)`

**PaymentForm** (nested within CheckoutPage or separate)
- `enterCardNumber(value: string)`
- `assertCardNumberError(message: string)`
- `assertSubmitDisabled()`
- `assertSubmitEnabled()`

Note: methods expose user intent, not DOM operations. The selector strings live inside these methods, not in the test files.
```

---

## Pitfalls

**Pitfall 1: "UI tests are the real tests" — treating browser coverage as intrinsically more valuable.**
The tell: a team adds a browser test for every new feature by default, and treats API tests as a lesser substitute. The result is a 200-test browser suite where 150 tests are verifying backend behavior.
Fix: establish the policy explicitly: a browser test requires a justification. "This has rendering/interaction concerns" or "this is a critical end-to-end journey" are justifications. "We want to be sure the feature works" is not — an API test provides that assurance at lower cost.

**Pitfall 2: Reassigning to API and then writing a weaker test.**
The tell: the original browser test verified that after registering, the user lands on the dashboard. The API replacement only checks the response status code is 200. The same class of bugs is no longer caught.
Fix: write the API test to be equivalent in coverage, not just in form. If the browser test verified a redirect, the API test should verify the redirect location header. If the browser test verified that certain data appeared, the API test should verify the response body contains that data. Run both versions against a deliberately broken build to confirm equivalence before deleting the browser version.

**Pitfall 3: Resilient selectors on semantically incorrect markup.**
The tell: you switch to role/accessible-name selectors, but the underlying markup has no semantic roles — everything is `<div>` and `<span>`. The role selector finds nothing or finds the wrong element.
Fix: this is a markup problem, not a test problem. The correct fix is to add semantic HTML elements (`<button>`, `<input>`, `<nav>`) and ARIA roles where they are missing. This is also the right thing to do for accessibility. Adding `data-testid` attributes as a short-term measure is acceptable but should be treated as technical debt.

**Pitfall 4: State-based waits on the wrong signal.**
The tell: you replaced a `sleep(2000)` with a condition wait on an element becoming visible — but the element appears momentarily before the data it is supposed to contain has loaded. The test asserts on an empty state.
Fix: identify the signal that is tightly coupled to the data being ready, not just the element being present. Often this is waiting for a specific piece of content to appear in the element (a count, a title, a key identifier) rather than the element's mere existence.

**Pitfall 5: Page objects that mirror the DOM instead of user intent.**
The tell: the page object has methods like `clickElementWithId(id)`, `waitForClassToDisappear(cls)`, `assertTextInSelector(selector, text)`. It is a thin wrapper around the test driver, not an abstraction.
Fix: rewrite page object methods to express what the user is doing. `submitOrder()` not `clickButton('#submit-btn')`. `assertOrderConfirmed(id)` not `assertTextInSelector('.order-confirmation', id)`. The test file should read like a user story, not a DOM traversal.

**Pitfall 6: Never reviewing the decision table after it is made.**
The tell: the suite was audited once eighteen months ago. Since then, new browser tests have been added without applying the decision criteria. The table is now aspirational rather than descriptive.
Fix: make the classification criteria part of your definition of done for new tests. In a PR review, "why is this a browser test and not an API test?" should be a routine question, not a confrontational one.

---

## Terms used

- **UI-driven test:** A system-level test that drives the real browser UI — maximally realistic but fragile, coupled to markup, layout, and rendering timing.

- **API-driven test:** A system-level test that drives the system through its public API, reaching nearly the same backend behavior at a fraction of the cost and flake of a UI test.

- **End-to-end (E2E) test:** A test that drives the entire assembled system the way a real user or external caller would, through the real UI or the public API and every layer behind it.

- **Flakiness:** A test passing and failing without the code changing, treated as a first-class defect because it destroys trust in red builds.

- **Observable condition:** A real, checkable signal (an element appeared, a status changed, a response arrived) that a resilient test waits on instead of sleeping a guessed number of milliseconds.

- **Role/accessible-name selector:** Selecting UI elements by user-facing roles and accessible names rather than brittle CSS selectors or XPath, making UI tests resilient.

- **Page object:** A pattern that concentrates UI coupling for a screen in one maintainable place instead of smearing selectors across every test.

- **Screenplay pattern:** A UI-test structuring pattern organizing tests around actors, tasks, and questions to keep them maintainable.

- **Failure localization:** How precisely a failing test points to where the problem is — sharp for a small unit test, vague for an E2E test that could fail anywhere.

- **Confidence vs. cost trade-off:** The principle that more realistic tests catch more bug classes but cost more in speed, setup effort, flakiness, and failure-localization difficulty.

- **Lifetime maintenance cost:** The total cost of writing, running, and maintaining a test over its life, weighed against the bugs it would catch when deciding whether to keep or demote it.

- **Async race:** A flake source where a test asserts before the system has actually settled.

- **Test boundary spectrum:** The continuum along which a test is placed by how much real machinery it exercises, from a single isolated function (unit) to the whole assembled system (end-to-end).

- **Testing pyramid:** The canonical default proportioning of tests — a broad base of fast unit tests, a narrower band of integration tests, and a thin cap of slow end-to-end tests.

- **Integration test:** A test that exercises two or more real components against each other, crossing at least one real boundary such as a database, HTTP call, file system, or message queue.

---

## Going deeper

**Read:**
- Study the accessibility tree model for your platform to understand what roles and accessible names are available and how they map to rendered elements. Your testing framework's documentation will show how to query by these — look for "by role" or "accessibility queries" in the docs.
- Look at how your testing tool handles network request interception. The ability to wait for a specific request to complete, or to stub a specific outbound call at the network level, is a powerful tool for bridging the gap between UI tests and the async backend.
- The WCAG accessibility guidelines are worth reading not as compliance documentation but as a vocabulary: they define what roles and states elements should have, which is exactly the vocabulary resilient selectors are written in.

**Practice:**
- Take a real feature in a codebase you know. Write the browser test for it. Then ask: "what fraction of this test is about the browser?" Write the equivalent API test. Compare: how different are they in length, speed, and failure-localization quality? This comparison, done once on real code, teaches more than any description.
- Deliberately break the application at different layers (return a wrong status code from the server; change a database column name; rename a CSS class) and observe which tests fail in each suite. This teaches you what each layer actually sees.

**Bridge to Rung 8 — Consumer-Driven Contract Testing:**
This lesson resolved the question "which entry point — UI or API?" in favor of the API layer wherever possible. Rung 8 confronts the next question: when the API belongs to *another team's independently deployed service*, you cannot simply write an API test against it. You cannot stand both services up together in CI. You need a way to prove the two services agree on their interface without ever running them simultaneously. That is exactly what consumer-driven contract testing solves. The page-object pattern keeps internal UI coupling in one place; contract testing keeps inter-service coupling in one place. They are the same insight applied at different scales.
