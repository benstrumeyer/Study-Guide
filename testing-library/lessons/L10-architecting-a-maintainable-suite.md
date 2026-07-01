# Architecting a Maintainable, Framework-Agnostic Suite
> **Scale the philosophy, not just the tests**: Design the harness, conventions, and boundaries that let user-centric testing survive contributor turnover and framework migrations.

**Tier:** Master  ·  **Lesson handle:** Design and document a test architecture for a multi-framework or multi-team codebase: build a custom render that wires all required providers, define shared interaction helpers, and write a short conventions guide (query priority, mock boundary, when to reach for e2e). Prove it by porting a real feature's tests onto the new harness.

---

## Intuition

Picture a well-run restaurant kitchen. Every cook knows the house mise en place: where the salt lives, which knife is used for which cut, how a plate should look before it leaves the pass. A new hire does not invent their own system — they slot into the shared one. The kitchen produces consistent food at volume because the *system* carries the standards, not any individual cook's memory.

A test suite without architecture is the opposite: every engineer who writes a test makes micro-decisions in isolation. One imports `render` directly from `@testing-library/react`. Another wraps it with their own provider chain. A third skips providers entirely because they do not know they are needed, and the test passes in isolation but would fail with real data. Over time the suite becomes a patchwork of contradictory idioms — some tests are fast and reliable, others are slow and flaky, and nobody can explain why.

The goal of this lesson is to design the *kitchen*, not just teach individual cooking techniques. You will build:

1. A **custom render harness** that every test in the codebase imports instead of the raw Testing Library render — one place to add providers, one place to change them.
2. **Shared interaction helpers** that encode your app's language (how a user "submits a form," "opens the nav," "selects a date") so test bodies read like acceptance criteria, not DOM manipulation scripts.
3. A **testing pyramid decision table** that answers once, for the whole team, what kind of test belongs at what level.
4. A **conventions document** short enough to fit on a wiki page that codifies query priority, mock boundaries, and the e2e trigger rule.
5. **Lint rules** that enforce the conventions automatically so they do not depend on code review catching every violation.

By the end you will have elevated from "engineer who writes good tests" to "architect who makes it easy for everyone else to write good tests."

---

## What's actually happening

### The DOM Testing Library core is framework-agnostic by design

Every binding — `@testing-library/react`, `@testing-library/vue`, `@testing-library/svelte`, `@testing-library/angular` — is a thin wrapper around the same `@testing-library/dom` core. That core exposes `getByRole`, `getByLabelText`, `screen`, `waitFor`, and the rest. The framework-specific binding's job is only to mount a component into a real DOM node and return a `container` the core can query against.

This means the query priority hierarchy (roles first, labels second, text third, test ids last) is not a React concept — it is a DOM concept. A test written in `@testing-library/vue` that uses `getByRole('button', { name: /submit/i })` is making the same structural assertion as its React counterpart. The conventions you codify in this lesson transfer across framework migrations.

### Custom render is just a function that calls render

Nothing in Testing Library is magic. The canonical pattern for a custom render is:

```js
// test/render.jsx
import { render } from '@testing-library/react'
import { MemoryRouter } from 'react-router-dom'
import { ThemeProvider } from '../src/theme'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { I18nextProvider } from 'react-i18next'
import i18n from './i18n-test-instance'

function AllProviders({ children }) {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  })
  return (
    <QueryClientProvider client={client}>
      <I18nextProvider i18n={i18n}>
        <ThemeProvider>
          <MemoryRouter>{children}</MemoryRouter>
        </ThemeProvider>
      </I18nextProvider>
    </QueryClientProvider>
  )
}

export function renderWithProviders(ui, options = {}) {
  const { route = '/', ...rest } = options
  window.history.pushState({}, '', route)
  return render(ui, { wrapper: AllProviders, ...rest })
}

// Re-export everything from Testing Library so tests only need one import
export * from '@testing-library/react'
export { renderWithProviders as render }
```

Every test in the codebase does `import { render, screen, userEvent } from '@/test/render'` and gets the fully-wired environment for free. When a new provider is added to the application — say, a feature-flag context — you add it in one file and every test immediately picks it up. That is the leverage.

### The page-object-lite pattern

Full page objects (as popularized in Selenium suites) encapsulate the entire page behind a class with methods like `loginPage.fillCredentials(user, pass).submit()`. That level of abstraction is often too heavy for component tests and becomes a maintenance burden of its own.

The Testing Library idiom is lighter: **interaction helpers** — plain functions that express a user action in terms of the current `screen`.

```js
// test/helpers/auth.js
import userEvent from '@testing-library/user-event'
import { screen } from '@/test/render'

export async function fillLoginForm({ email, password }) {
  await userEvent.type(screen.getByLabelText(/email/i), email)
  await userEvent.type(screen.getByLabelText(/password/i), password)
}

export async function submitLoginForm() {
  await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
}
```

A test body then reads:

```js
it('shows a dashboard after successful login', async () => {
  render(<LoginPage />)
  await fillLoginForm({ email: 'alice@example.com', password: 'secret' })
  await submitLoginForm()
  expect(screen.getByRole('heading', { name: /welcome, alice/i })).toBeInTheDocument()
})
```

This is not a page object — it has no class, no state, no lifecycle. It is just a named function that documents what "filling the login form" means in your application. When the login form redesign changes the label text from "Email address" to "Work email", you fix one helper, and every test that calls `fillLoginForm` passes again.

### The testing pyramid, revisited for Testing Library

The classic pyramid (many unit tests, fewer integration tests, few e2e tests) is right about the shape but under-specified about the *boundaries*. For a Testing Library-based suite, the useful boundaries are:

**Component tests** — render one component in isolation, mock its direct dependencies (usually via MSW for network, or test doubles for callbacks). Fast, fine-grained, good for edge cases and error states. The bulk of your suite.

**Integration tests** — render a feature slice (a page component or a route-level component) with real child components but still with MSW handling the network. These tests cross component boundaries and catch the wiring bugs that component tests miss. Slower but not slow — still running in jsdom, still sub-second per test.

**End-to-end tests** — run in a real browser against a real or staging server. Catch the things jsdom cannot: actual CSS visibility, browser-specific APIs, server-side rendering hydration, authentication cookie flows. Expensive, so use them sparingly and deliberately. Target critical user journeys only.

The decision rule is: **use the lowest level that can actually catch the bug you care about**. If you are testing that a form submission shows a success message, a component test with MSW is sufficient. If you are testing that a payment flow works across three pages with a real payment provider, that is an e2e test.

### Framework-agnostic conventions

If your organization runs multiple frameworks — a React app and a Vue micro-frontend, say — the conventions can still be unified at the DOM Testing Library layer because the query vocabulary is identical. What differs is:

- The custom render file (one per framework binding, same provider-wiring pattern)
- The setup file and test runner config
- Any framework-specific matchers (though `@testing-library/jest-dom` works for all of them)

The interaction helpers can often be shared verbatim if they are written against `screen` rather than against framework-specific utilities.

### Lint rules that enforce query priority

`eslint-plugin-testing-library` publishes rules that mechanically enforce the conventions from rungs 3 and 9. Key rules to enable:

- `testing-library/prefer-screen-queries` — ban `wrapper.getByRole(...)` in favor of `screen.getByRole(...)`
- `testing-library/prefer-by-role` — nudge toward role-based queries (check the rule's current form in the plugin docs)
- `testing-library/no-node-access` — ban direct `.parentElement`, `.children`, `.querySelector` — the classic implementation-coupling antipattern
- `testing-library/no-wait-for-multiple-assertions` — each `waitFor` callback should assert one thing
- `testing-library/no-unnecessary-act` — flag manual `act()` wrapping that Testing Library already handles

These rules turn code review from "did you remember the convention?" to "did CI pass?" — a far more reliable enforcement mechanism.

---

## The workflow (copy this)

**Phase 1: Audit before you build**

1. Run `grep -r "from '@testing-library/react'" src/` (adjust for your framework). List every place the raw render is imported. This is the blast radius of your migration.
2. Open five representative test files. Note which providers are manually set up in each. The union of those providers is the minimum content of your `AllProviders` wrapper.
3. Identify the top three recurring DOM interaction sequences (e.g., "open dropdown and select item", "fill and submit form", "navigate to a route via the nav"). These become your first interaction helpers.

**Phase 2: Build the render harness**

4. Create `test/render.tsx` (or `.jsx`, `.ts` depending on your stack).
5. Add every required provider to `AllProviders`. For providers that need configuration (QueryClient, router initial entry), accept options via the `renderWithProviders` signature.
6. Re-export the full Testing Library surface from your file so consumers have a single import.
7. Wire the harness into your test runner setup file (`jest.config.js` `setupFilesAfterFramework` or `vitest.config.ts` `setupFiles`). Import `@testing-library/jest-dom` here too.

**Phase 3: Build interaction helpers**

8. Create `test/helpers/` directory. One file per domain area (auth, navigation, forms, etc.).
9. Write each helper as a plain async function. Helpers call `userEvent` from `@testing-library/user-event` and query via `screen`. No return values unless the caller needs an element to make assertions against.
10. Export helpers from `test/helpers/index.ts` for a clean single import.

**Phase 4: Migrate a real feature's tests**

11. Pick one feature that has existing tests with manual provider setup.
12. Replace `import { render } from '@testing-library/react'` with `import { render, screen } from '@/test/render'`.
13. Remove manual provider wrapping from the test file.
14. Replace any repeated interaction sequences with calls to your new helpers.
15. Run the tests. Fix any failures (common causes: router not initialized correctly, QueryClient retry settings not disabled, i18n not loading test fixtures).
16. Measure: count lines removed from the test file. Count assertions per test. Both should improve.

**Phase 5: Write the conventions document**

17. Write a `TESTING.md` in the repo root (or equivalent wiki page). Cover:
    - Where to import render, screen, and userEvent from (your harness, not Testing Library directly)
    - Query priority: role > label > placeholder > text > test-id
    - Mock boundary: MSW for network, no mocking of internal modules
    - Async rule: prefer `findBy` for single elements, `waitFor` for conditions
    - Pyramid rule: component tests for behavior, integration tests for wiring, e2e for critical journeys only
    - How to add a new interaction helper
18. Keep it under two pages. A conventions document no one reads is worse than none.

**Phase 6: Enforce with lint**

19. Install `eslint-plugin-testing-library`.
20. Add the recommended config as a base, then enable or tighten the rules that match your conventions. Check the plugin's current docs for the exact rule names and config shape — they evolve between major versions.
21. Run lint on the full suite and fix violations. For large codebases, add the rules as warnings first, then escalate to errors once the count reaches zero.

---

## Produce the artifact

Below is a complete, copy-paste-ready harness for a React application using React Router, React Query, and react-i18next. Adapt providers to your stack.

### `test/render.tsx`

```tsx
import React from 'react'
import { render, RenderOptions } from '@testing-library/react'
import { MemoryRouter, MemoryRouterProps } from 'react-router-dom'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { I18nextProvider } from 'react-i18next'
import i18n from './i18n-test'          // A test-only i18n instance with fixture translations
import { AppThemeProvider } from '../src/theme/AppThemeProvider'

// -------------------------------------------------------------------
// Provider stack
// -------------------------------------------------------------------

interface WrapperOptions {
  route?: string
  routerProps?: Omit<MemoryRouterProps, 'initialEntries'>
}

function makeAllProviders({ route = '/', routerProps = {} }: WrapperOptions) {
  // Each test gets a fresh QueryClient so cached data never bleeds between tests.
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,          // Don't retry in tests — fail fast
        staleTime: Infinity,   // Prevent background refetches during assertions
      },
      mutations: {
        retry: false,
      },
    },
  })

  return function AllProviders({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <I18nextProvider i18n={i18n}>
          <AppThemeProvider>
            <MemoryRouter initialEntries={[route]} {...routerProps}>
              {children}
            </MemoryRouter>
          </AppThemeProvider>
        </I18nextProvider>
      </QueryClientProvider>
    )
  }
}

// -------------------------------------------------------------------
// Custom render
// -------------------------------------------------------------------

export interface CustomRenderOptions extends Omit<RenderOptions, 'wrapper'> {
  route?: string
  routerProps?: Omit<MemoryRouterProps, 'initialEntries'>
}

export function renderWithProviders(
  ui: React.ReactElement,
  { route, routerProps, ...renderOptions }: CustomRenderOptions = {}
) {
  const Wrapper = makeAllProviders({ route, routerProps })
  return render(ui, { wrapper: Wrapper, ...renderOptions })
}

// -------------------------------------------------------------------
// Re-export everything so tests have a single import source
// -------------------------------------------------------------------

export * from '@testing-library/react'
export { renderWithProviders as render }
```

### `test/i18n-test.ts`

```ts
import i18n from 'i18next'
import { initReactI18next } from 'react-i18next'
import en from '../src/locales/en.json'

// Synchronous init — no async loading in tests
i18n.use(initReactI18next).init({
  lng: 'en',
  fallbackLng: 'en',
  resources: { en: { translation: en } },
  interpolation: { escapeValue: false },
})

export default i18n
```

### `test/helpers/index.ts`

```ts
export * from './auth'
export * from './navigation'
export * from './forms'
```

### `test/helpers/auth.ts`

```ts
import userEvent from '@testing-library/user-event'
import { screen } from '@testing-library/react'

export async function fillLoginForm({
  email,
  password,
}: {
  email: string
  password: string
}) {
  const user = userEvent.setup()
  await user.type(screen.getByLabelText(/email/i), email)
  await user.type(screen.getByLabelText(/password/i), password)
}

export async function submitLoginForm() {
  const user = userEvent.setup()
  await user.click(screen.getByRole('button', { name: /sign in/i }))
}

export async function signIn(email = 'alice@example.com', password = 'correct-password') {
  await fillLoginForm({ email, password })
  await submitLoginForm()
}
```

### `test/helpers/navigation.ts`

```ts
import userEvent from '@testing-library/user-event'
import { screen } from '@testing-library/react'

export async function openUserMenu() {
  const user = userEvent.setup()
  await user.click(screen.getByRole('button', { name: /account menu/i }))
}

export async function navigateTo(linkName: string | RegExp) {
  const user = userEvent.setup()
  await user.click(screen.getByRole('link', { name: linkName }))
}
```

### `test/helpers/forms.ts`

```ts
import userEvent from '@testing-library/user-event'
import { screen } from '@testing-library/react'

export async function fillField(label: string | RegExp, value: string) {
  const user = userEvent.setup()
  const field = screen.getByLabelText(label)
  await user.clear(field)
  await user.type(field, value)
}

export async function selectOption(label: string | RegExp, optionName: string | RegExp) {
  const user = userEvent.setup()
  await user.selectOptions(screen.getByLabelText(label), [
    screen.getByRole('option', { name: optionName }),
  ])
}

export async function submitForm(buttonName: string | RegExp = /submit/i) {
  const user = userEvent.setup()
  await user.click(screen.getByRole('button', { name: buttonName }))
}
```

### Migration: before and after

**Before (raw Testing Library, manual providers):**

```tsx
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { MemoryRouter } from 'react-router-dom'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { I18nextProvider } from 'react-i18next'
import i18n from '../../test-utils/i18n'
import { AppThemeProvider } from '../../theme/AppThemeProvider'
import { server } from '../../mocks/server'
import { rest } from 'msw'
import LoginPage from './LoginPage'

describe('LoginPage', () => {
  it('redirects to dashboard after successful login', async () => {
    const client = new QueryClient({ defaultOptions: { queries: { retry: false } } })
    server.use(
      rest.post('/api/auth/login', (req, res, ctx) =>
        res(ctx.json({ token: 'abc', user: { name: 'Alice' } }))
      )
    )

    render(
      <QueryClientProvider client={client}>
        <I18nextProvider i18n={i18n}>
          <AppThemeProvider>
            <MemoryRouter>
              <LoginPage />
            </MemoryRouter>
          </AppThemeProvider>
        </I18nextProvider>
      </QueryClientProvider>
    )

    const user = userEvent.setup()
    await user.type(screen.getByLabelText(/email/i), 'alice@example.com')
    await user.type(screen.getByLabelText(/password/i), 'correct-password')
    await user.click(screen.getByRole('button', { name: /sign in/i }))

    await waitFor(() => {
      expect(screen.getByRole('heading', { name: /dashboard/i })).toBeInTheDocument()
    })
  })
})
```

**After (harness + helpers):**

```tsx
import { render, screen } from '@/test/render'
import { signIn } from '@/test/helpers'
import { server } from '@/mocks/server'
import { http, HttpResponse } from 'msw'
import LoginPage from './LoginPage'

describe('LoginPage', () => {
  it('redirects to dashboard after successful login', async () => {
    server.use(
      http.post('/api/auth/login', () =>
        HttpResponse.json({ token: 'abc', user: { name: 'Alice' } })
      )
    )

    render(<LoginPage />)
    await signIn()

    expect(await screen.findByRole('heading', { name: /dashboard/i })).toBeInTheDocument()
  })
})
```

The second version is less than half the length. Every line maps directly to the user's experience. A new contributor can read it and understand what the test is proving without knowing anything about your provider stack.

### `TESTING.md` (conventions document)

```markdown
# Testing Conventions

## The rule that governs all others

Tests describe what a user can do, not how the code is wired.
If a test would still pass after you renamed an internal function,
good. If it breaks because you renamed a CSS class, that's a problem.

## Where to import from

Always import `render`, `screen`, and `userEvent` from `@/test/render`.
Never import directly from `@testing-library/react` or `@testing-library/user-event` in test files.

```ts
// Correct
import { render, screen } from '@/test/render'
import userEvent from '@/test/render'  // re-exported from the harness

// Wrong
import { render } from '@testing-library/react'
```

## Query priority

Use queries in this order. Only descend when the one above is genuinely unavailable.

| Priority | Query | Use when |
|----------|-------|----------|
| 1 | `getByRole` + `name` | Almost always. Start here. |
| 2 | `getByLabelText` | Form fields. |
| 3 | `getByPlaceholderText` | Last resort for inputs without labels (and file a bug). |
| 4 | `getByText` | Non-interactive content like paragraphs. |
| 5 | `getByTestId` | Dynamic content with no stable text or role. |

## Query variant rule

- Asserting presence → `getBy` (throws immediately on miss)
- Asserting absence → `queryBy` (returns null, does not throw)
- Asserting async appearance → `findBy` (returns a Promise, retries)
- Asserting async condition → `waitFor` with a `getBy` inside

## Mock boundary

Mock at the network, not inside the code under test.

Use MSW (`src/mocks/`) to intercept HTTP requests.
Never use `jest.mock('../hooks/useAuth')` to stub your own code.
That kind of mock tests nothing real.

Exception: third-party integrations with no HTTP layer
(browser APIs, analytics SDKs) — mock the global or the SDK boundary.

## When to reach for e2e

Write an e2e test when:
- The test requires a real browser API (file download, clipboard, service worker)
- The test spans multiple pages with state held in cookies or localStorage
- The test covers a critical user journey that has historically had production incidents

Do not write an e2e test when:
- A component test with MSW can cover the same assertion
- You are testing an error state or edge case (too slow to maintain at e2e level)

## Adding an interaction helper

If you write the same three-line user-event sequence in two test files,
extract it to `test/helpers/`. Name it after the user action, not the DOM
operation: `submitOrderForm()`, not `clickSubmitButton()`.

## Lint

`eslint-plugin-testing-library` is configured and runs in CI.
Warnings become errors at the PR gate.
```

### `.eslintrc` additions

```json
{
  "plugins": ["testing-library"],
  "extends": ["plugin:testing-library/react"],
  "rules": {
    "testing-library/prefer-screen-queries": "error",
    "testing-library/no-node-access": "error",
    "testing-library/no-wait-for-multiple-assertions": "error",
    "testing-library/no-unnecessary-act": "warn",
    "testing-library/prefer-find-by": "error"
  }
}
```

Check the `eslint-plugin-testing-library` documentation for the current rule names and recommended config — the plugin receives frequent updates and rule names occasionally change between major versions.

---

## Pitfalls

**Pitfall 1: Putting too much in `AllProviders`**

If your provider stack includes a provider that requires specific configuration per test (e.g., a store pre-loaded with different data), baking it into `AllProviders` makes that configuration inaccessible.

Fix: Accept an options bag in `renderWithProviders` and thread relevant options into the provider. For Redux: accept a `preloadedState` option and construct a fresh store inside `makeAllProviders`. Never use a singleton store in tests.

**Pitfall 2: Forgetting to reset MSW handlers between tests**

If you call `server.use(...)` to override a handler in one test, the override persists into the next test unless you reset it.

Fix: In your test runner setup file, call `server.resetHandlers()` in `afterEach`. Call `server.close()` in `afterAll`. The MSW docs show this pattern explicitly.

**Pitfall 3: Interaction helpers that are too fine-grained**

`clickLabel(text)`, `typeInInput(label, value)` — these are just thin wrappers around Testing Library that add a layer of indirection without adding vocabulary. They are not helpers; they are noise.

Fix: Helpers should encode *user intent*, not DOM operations. `fillShippingAddress(address)` is a helper. `typeInLabeledInput('Street address', address.street)` is not.

**Pitfall 4: Interaction helpers that are too coarse-grained**

The opposite extreme: `completeCheckout(order)` that types, clicks, waits, asserts, navigates, and asserts again. When it fails, you cannot tell where.

Fix: Helpers should cover one user action. Assertions stay in the test body. The test reads: action → assertion → action → assertion. Helpers handle the actions; the test body owns the assertions.

**Pitfall 5: The `userEvent.setup()` call inside helpers creates separate instances**

`userEvent.setup()` should ideally be called once per test so pointer state, keyboard state, and timing are consistent across a sequence of interactions.

Fix: Create the `user` instance in the test and pass it to helpers, or export a shared `setup` that tests call once:

```ts
// In the test:
const user = userEvent.setup()
await fillLoginForm(user, { email, password })
await submitLoginForm(user)
```

Or use the module-level `userEvent` methods (without setup) for simpler cases — check the `@testing-library/user-event` docs for the current recommendation on this tradeoff.

**Pitfall 6: The conventions document lives somewhere nobody reads**

A `TESTING.md` that nobody knows exists enforces nothing.

Fix: Link it from the main `README.md`. Reference it in the PR template. Add one rule to your onboarding checklist: "Read TESTING.md before writing your first test." The document is useless if it is undiscoverable.

**Pitfall 7: Applying the harness to snapshot tests**

If your codebase uses `toMatchSnapshot()` extensively, the custom render will not fix the underlying problem. Snapshots test structure, not behavior. They fail on cosmetic changes and pass when behavior regresses silently.

Fix: Replace snapshot assertions with specific behavioral assertions. If a test currently says `expect(container).toMatchSnapshot()`, ask what user-facing behavior it is proving and write that assertion explicitly instead.

**Pitfall 8: Multi-framework teams that diverge on query conventions**

If the Vue team uses `getByTestId` by default and the React team uses `getByRole`, you end up with two different testing cultures in the same organization.

Fix: The conventions document and the lint rules should live in a shared config package that all apps install. The rules are identical — only the framework-specific render harness differs. Publish an internal `@yourorg/test-config` package that exports the ESLint config, the jest-dom setup, and the conventions document as a README.

---

## Terms used

**Custom render / render harness** — A project-specific function that wraps the Testing Library `render` with all required application providers. Tests import from this file instead of directly from Testing Library.

**AllProviders** — The React component (or equivalent in other frameworks) that nests every context provider a component tree needs. Constructed fresh per test to prevent state leakage.

**Interaction helper** — A plain async function that performs a named user action using `userEvent` and `screen`. Encodes app vocabulary; keeps test bodies at the level of user intent rather than DOM manipulation.

**Page-object-lite** — The Testing Library equivalent of the page-object pattern from Selenium: interaction helpers without classes, state, or lifecycle, focused on user actions rather than DOM structure.

**Testing pyramid** — The principle that a test suite should have more fast, focused tests at lower levels (component) and fewer slow, broad tests at higher levels (e2e), shaped like a pyramid.

**Component test** — A test that renders one component in isolation with its network mocked. The bulk of a Testing Library suite.

**Integration test** — A test that renders a feature slice (page or route component) with real child components and MSW-mocked network. Catches wiring bugs that component tests miss.

**End-to-end test (e2e)** — A test that runs in a real browser against a real or staging backend. Used for critical journeys and browser-API-dependent behavior only.

**`eslint-plugin-testing-library`** — An ESLint plugin that encodes Testing Library's query priority and anti-pattern rules as automatically enforceable lint checks.

**MSW (Mock Service Worker)** — A library that intercepts network requests at the Service Worker (browser) or Node.js level. The canonical mock boundary for Testing Library suites.

**Provider** — A React context component (or framework equivalent) that makes global state available to a component tree: router, theme, i18n, query cache, store.

**`userEvent.setup()`** — The recommended way to initialize `@testing-library/user-event` v14+. Returns a `user` object with interaction methods. Maintains pointer and keyboard state across a sequence of interactions within a test.

---

## Going deeper

You have now traveled from the single guiding philosophy of rung 1 — *test behavior, not implementation* — all the way to the organizational layer where that philosophy is encoded into harnesses, helpers, lint rules, and conventions that outlast any individual contributor.

The natural next frontier is **end-to-end testing** with a browser runner — Playwright or Cypress — and specifically how to apply the same user-centric thinking at that level. Playwright ships with its own locator API that deliberately mirrors Testing Library's role-first priority, so the intuition transfers cleanly. The key question is the boundary: what belongs in the jsdom suite you have now built, and what genuinely requires a real browser? That boundary question, answered deliberately, is what keeps a test suite fast and trustworthy at scale.

For multi-team and multi-repo scenarios, explore **component isolation tooling** — Storybook's `play` function, for instance, lets you run Testing Library interactions inside stories, blurring the line between documentation and test. Component libraries with rich Storybook coverage and Testing Library-based play functions can dramatically reduce the component test surface each consuming app needs to own.

Finally, study your test suite's **performance profile**. A suite of thousands of tests that runs in under a minute keeps developers in a fast feedback loop; one that takes fifteen minutes becomes an obstacle that developers route around. Vitest's parallel execution model, jest's `--shard` flag for CI distribution, and targeted use of `isolateModules` are the levers to pull when the suite grows large enough to feel slow.

The philosophy that carried you through ten rungs — *write tests that describe what a user can do* — is simple enough to state in one sentence and rich enough to guide an entire organization's test culture. The harness you have built in this lesson is the vessel that carries that philosophy forward.
