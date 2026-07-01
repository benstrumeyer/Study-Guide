# Page Object Model and Suite Structure
> **Specs read like stories**: encapsulate locators and actions in Page Objects, wire them through fixtures, and your test files describe intent — not mechanics.

**Tier:** Intermediate  ·  **Lesson handle:** Refactor a sprawling multi-step spec into Page Objects delivered through fixtures, so the test reads as business intent with zero raw selectors in the spec file.

---

## Intuition

Picture a travel agency. A junior agent could handle every customer interaction by reading from a thick manual — find the right form, locate the correct field by row and column number, type the passenger name. It works, but it is slow, brittle, and every agent needs to know the manual's layout.

A senior agency instead has *specialists*: one person handles flight bookings, another hotels, another itineraries. Each specialist knows their domain cold. They expose a simple interface to customers: "book me a flight from Boston to Tokyo." The customer does not need to know which form field is column 4, row 7.

The **Page Object Model** is the specialist layer for your tests. Each page (or significant sub-component) of your application gets a class. The class knows where things live and how to perform meaningful actions on that page. Your spec file is the customer: it calls high-level methods like `loginPage.signInAs(user)` and `checkoutPage.completeOrder()`, never raw selectors.

Add Playwright **fixtures** as the reception desk: they instantiate the right specialists and hand them to each test automatically, so every spec arrives pre-equipped and ready to work without any boilerplate setup.

The payoff is that when the UI changes — and it will — you update one class, not fifty test files.

---

## What's actually happening

### Page Object classes

A Page Object is an ordinary TypeScript class. Its constructor receives a Playwright `Page` instance and assigns **Locators** to `readonly` properties. Because Playwright locators are lazy (re-resolved on every use, as you learned in L03), storing them as properties is safe; they do not capture a stale DOM handle.

```ts
// pages/LoginPage.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput    = page.getByRole('textbox', { name: 'Email' });
    this.passwordInput = page.getByRole('textbox', { name: 'Password' });
    this.submitButton  = page.getByRole('button',  { name: 'Sign in' });
    this.errorMessage  = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async signInAs(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

Key points:
- **Role-based locators inside the class.** The spec never sees a CSS selector or `data-testid` string.
- **Methods express user intent.** `signInAs` is what a human does, not a sequence of low-level actions.
- **`goto` is optional but helpful.** Centralising the URL means a route rename is a one-line fix.

### Wiring Page Objects through fixtures

Playwright's `test.extend<T>()` method (from L04) is the mechanism that delivers pre-built Page Objects to every test that needs them. You define a fixture that constructs the POM class from the built-in `page` fixture, then yield it — exactly as you would yield any other resource.

```ts
// fixtures.ts
import { test as base } from '@playwright/test';
import { LoginPage }     from './pages/LoginPage';
import { DashboardPage } from './pages/DashboardPage';

type MyFixtures = {
  loginPage:     LoginPage;
  dashboardPage: DashboardPage;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },
});

export { expect } from '@playwright/test';
```

Because both fixtures depend on the built-in `page` fixture, Playwright's dependency resolver ensures each test gets its own isolated browser context with a fresh `page`. The POM objects are just lightweight wrappers — creating them costs essentially nothing.

Your spec file now imports from `fixtures.ts` instead of `@playwright/test`:

```ts
// tests/login.spec.ts
import { test, expect } from '../fixtures';

test('shows an error for a wrong password', async ({ loginPage }) => {
  await loginPage.goto();
  await loginPage.signInAs('user@example.com', 'wrong-password');
  await expect(loginPage.errorMessage).toBeVisible();
});

test('redirects to dashboard on success', async ({ loginPage, dashboardPage }) => {
  await loginPage.goto();
  await loginPage.signInAs('user@example.com', 'correct-password');
  await expect(dashboardPage.welcomeHeading).toBeVisible();
});
```

Zero raw selectors. The spec reads like a specification, not a script.

### Component objects for reusable widgets

Not every abstraction maps cleanly to a whole page. Navigation bars, modals, data tables, and notification toasts appear on multiple pages. These deserve **component objects** — classes that also accept `Page` (or a `Locator` scope) but represent a bounded widget rather than a whole route.

```ts
// components/NavBar.ts
import { type Page, type Locator } from '@playwright/test';

export class NavBar {
  readonly userMenu: Locator;
  readonly logoutItem: Locator;

  constructor(page: Page) {
    this.userMenu   = page.getByRole('button', { name: 'User menu' });
    this.logoutItem = page.getByRole('menuitem', { name: 'Log out' });
  }

  async logout() {
    await this.userMenu.click();
    await this.logoutItem.click();
  }
}
```

A page that has a nav bar can compose it:

```ts
export class DashboardPage {
  readonly nav: NavBar;
  readonly welcomeHeading: Locator;

  constructor(page: Page) {
    this.nav            = new NavBar(page);
    this.welcomeHeading = page.getByRole('heading', { name: /Welcome/ });
  }
}
```

The spec can then call `dashboardPage.nav.logout()` — still no raw selectors, and the `NavBar` class is reusable anywhere the nav bar appears.

### Assertions: in the spec, not the POM

A common early mistake is putting `expect` calls inside Page Object methods:

```ts
// tempting but fragile:
async signInAs(email: string, password: string) {
  await this.emailInput.fill(email);
  await this.passwordInput.fill(password);
  await this.submitButton.click();
  await expect(this.page).toHaveURL('/dashboard'); // ← don't do this
}
```

This buries the assertion inside the action. Two tests might both call `signInAs` but expect *different* outcomes — one expects success, one expects an error. If the assertion is inside the method, the second test has no way to opt out.

**Rule of thumb:** Page Object methods perform actions. Assertions live in the spec, against locators or properties exposed by the Page Object. The spec decides what to verify and when.

The one accepted exception: *guard assertions* inside navigation methods that confirm you actually landed on the page before the method returns (e.g., `await expect(this.page).toHaveURL('/dashboard')`). These prevent confusing downstream failures. Keep them narrow and document the intent with a comment.

---

## The workflow (copy this)

Follow these steps when your spec file starts showing multiple repeated selectors, or when a single test file is doing setup, navigation, interaction, and assertion all in raw `page.*` calls.

**1. Identify the pages and widgets involved.**
List each distinct UI surface the failing/growing spec touches. Each surface becomes either a Page Object or a Component Object.

**2. Create a `pages/` directory and one file per surface.**

```
tests/
  pages/
    LoginPage.ts
    DashboardPage.ts
  components/
    NavBar.ts
    DataTable.ts
  fixtures.ts
  login.spec.ts
  dashboard.spec.ts
```

**3. Write each Page Object class.**
- Constructor accepts `page: Page`.
- Assign every locator as a `readonly` property using role-based locators.
- Write one method per meaningful user action (not one per click).

**4. Create or update `fixtures.ts`.**
- Import `test as base` from `@playwright/test`.
- Define a `MyFixtures` type listing all your POM fixtures.
- Call `base.extend<MyFixtures>({ ... })` where each fixture instantiates its class from `{ page }` and calls `use(instance)`.
- Re-export `expect` so spec files only ever import from `fixtures.ts`.

**5. Update spec files to import from `fixtures.ts`.**
Replace every `import { test, expect } from '@playwright/test'` with the path to your fixtures file.

**6. Replace raw locator calls in specs with POM method calls.**
Each `page.getByRole(...)` or `page.fill(...)` in the spec becomes a call to the appropriate POM method. Remove selectors from the spec file entirely.

**7. Verify.**
Run `npx playwright test` — all tests should pass without behavior change. Diff the spec files: if any raw `page.getBy*` call remains, move it to the POM.

---

## Produce the artifact

Below is a self-contained worked example. Imagine a small e-commerce site with a login flow and a product search. Start with a sprawling spec, then refactor it step by step.

### Before: the sprawling spec

```ts
// tests/shopping.spec.ts  (before refactor)
import { test, expect } from '@playwright/test';

test('user can search for a product and add it to cart', async ({ page }) => {
  // Login
  await page.goto('/login');
  await page.getByRole('textbox', { name: 'Email' }).fill('buyer@shop.com');
  await page.getByRole('textbox', { name: 'Password' }).fill('s3cret');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page).toHaveURL('/home');

  // Search
  await page.getByRole('searchbox').fill('noise cancelling headphones');
  await page.getByRole('button', { name: 'Search' }).click();
  await expect(page.getByRole('heading', { name: /results/i })).toBeVisible();

  // Add first result
  await page.getByRole('button', { name: 'Add to cart' }).first().click();

  // Check cart badge
  await expect(page.getByTestId('cart-count')).toHaveText('1');
});
```

Every detail of the UI is baked into the test. If the "Sign in" button label changes to "Log in", this test breaks and you must hunt it down.

### After: Page Objects + fixtures

**`pages/LoginPage.ts`**
```ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly emailInput:    Locator;
  readonly passwordInput: Locator;
  readonly submitButton:  Locator;

  constructor(private page: Page) {
    this.emailInput    = page.getByRole('textbox',  { name: 'Email' });
    this.passwordInput = page.getByRole('textbox',  { name: 'Password' });
    this.submitButton  = page.getByRole('button',   { name: 'Sign in' });
  }

  async goto() { await this.page.goto('/login'); }

  async signInAs(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

**`pages/SearchPage.ts`**
```ts
import { type Page, type Locator } from '@playwright/test';

export class SearchPage {
  readonly searchBox:    Locator;
  readonly searchButton: Locator;
  readonly resultsTitle: Locator;
  readonly cartCount:    Locator;

  constructor(private page: Page) {
    this.searchBox    = page.getByRole('searchbox');
    this.searchButton = page.getByRole('button', { name: 'Search' });
    this.resultsTitle = page.getByRole('heading', { name: /results/i });
    this.cartCount    = page.getByTestId('cart-count');
  }

  async searchFor(query: string) {
    await this.searchBox.fill(query);
    await this.searchButton.click();
  }

  async addFirstResultToCart() {
    await this.page.getByRole('button', { name: 'Add to cart' }).first().click();
  }
}
```

**`fixtures.ts`**
```ts
import { test as base, expect } from '@playwright/test';
import { LoginPage }  from './pages/LoginPage';
import { SearchPage } from './pages/SearchPage';

type ShopFixtures = {
  loginPage:  LoginPage;
  searchPage: SearchPage;
};

export const test = base.extend<ShopFixtures>({
  loginPage:  async ({ page }, use) => use(new LoginPage(page)),
  searchPage: async ({ page }, use) => use(new SearchPage(page)),
});

export { expect };
```

**`tests/shopping.spec.ts`** (after refactor)
```ts
import { test, expect } from '../fixtures';

test('user can search for a product and add it to cart', async ({
  loginPage,
  searchPage,
}) => {
  await loginPage.goto();
  await loginPage.signInAs('buyer@shop.com', 's3cret');

  await searchPage.searchFor('noise cancelling headphones');
  await expect(searchPage.resultsTitle).toBeVisible();

  await searchPage.addFirstResultToCart();
  await expect(searchPage.cartCount).toHaveText('1');
});
```

The spec now reads as a story. Every line is about what the user does, not how the browser is driven.

---

## Pitfalls

### Pitfall 1: One giant god-object Page

**Symptom:** A single `PageObject.ts` with 40 locators and 25 methods covering the entire application.

**Problem:** When any part of the app changes, the blast radius is the entire file. Finding what you need takes longer than reading the raw spec would have.

**Fix:** One class per meaningful page or widget. If a class exceeds ~150 lines, consider whether it is modelling two distinct surfaces. Split aggressively.

---

### Pitfall 2: Assertions inside POM action methods

**Symptom:** `signInAs` calls `expect(page).toHaveURL('/dashboard')` before returning.

**Problem:** A test that expects login to *fail* now cannot use `signInAs` without the assertion firing (and likely failing). The POM is now coupled to one expected outcome.

**Fix:** Return from the action method without asserting. Let the spec file own all `expect` calls. If you need a navigation guard, make it a separate method like `waitForRedirect()` and call it explicitly from specs that need it.

---

### Pitfall 3: Leaky raw selectors in specs

**Symptom:** The spec calls `loginPage.emailInput.fill(...)` directly — accessing the locator property rather than calling a method.

**Problem:** You have exposed the locator (a selector detail) to the spec. The spec now knows *where* the email input lives, which defeats the purpose of the POM.

**Fix:** Keep locator properties `private` or `protected` if you do not need them in assertions. Expose a method instead. For locators you *do* need to assert against in specs (e.g., `errorMessage`), keep them public but clearly named as state indicators, not action handles.

---

### Pitfall 4: POM for everything, including one-off tests

**Symptom:** You create a `PasswordResetPage` class for a single test that will never be repeated.

**Problem:** Abstraction has a cost: extra files to maintain, extra indirection to trace through. If the abstraction is used once, the cost exceeds the benefit.

**Fix:** Apply POM to pages that multiple tests exercise, or that have complex enough selector logic to justify hiding. One-off, exploratory, or ephemeral tests can use inline locators without guilt. The question is always: "Will this selector appear in more than one test file?"

---

### Pitfall 5: Importing from `@playwright/test` instead of your fixtures file

**Symptom:** A spec file imports `test` from `@playwright/test` directly and then wonders why the POM fixture is undefined.

**Problem:** Custom fixtures only exist on the extended `test` object. The base object from `@playwright/test` knows nothing about them.

**Fix:** Every spec in the suite imports `{ test, expect }` from your `fixtures.ts`. Make this a lint rule (`no-restricted-imports` in ESLint) so it is caught automatically. The re-export of `expect` from `fixtures.ts` is specifically to make the single-import pattern frictionless.

---

### Pitfall 6: Instantiating Page Objects inside `beforeEach` hooks

**Symptom:**
```ts
let loginPage: LoginPage;
beforeEach(async ({ page }) => {
  loginPage = new LoginPage(page);
});
```

**Problem:** This replicates what fixtures already do, but less cleanly. The object leaks across test boundaries via a closure variable, and there is no type-safe dependency resolution. If setup throws, the error message is worse.

**Fix:** Delete the `beforeEach` block. Define the POM as a fixture in `fixtures.ts`. The fixture mechanism handles scoping, ordering, and teardown correctly.

---

### Pitfall 7: Deeply nested component hierarchies

**Symptom:** `dashboardPage.layout.sidebar.nav.userMenu.avatar.dropdown.logoutLink.click()`

**Problem:** The POM has mapped every DOM nesting level into a class hierarchy. Any restructuring of the DOM requires updating multiple layers.

**Fix:** Component objects should reflect *user-meaningful* structure, not DOM structure. A nav bar is one component; its internal button hierarchy is not another. Keep nesting to at most two levels: page → widget.

---

## Terms used

**Page Object (PO)**
A class that encapsulates locators and user-meaningful action methods for a single page or route of the application. Tests interact with the PO instead of with raw Playwright APIs.

**Component Object**
A Page Object variant that models a reusable UI widget (modal, nav bar, data table) rather than a whole route. Can be composed into Page Objects.

**`test.extend<T>()`**
The Playwright API for defining custom fixtures. Takes a fixture map where each key is a fixture name and each value is an async function receiving declared dependencies and a `use` callback. Returns an extended `test` object that specs import.

**Fixture dependency resolution**
The mechanism by which Playwright inspects which fixtures a test declares, builds the dependency graph, and instantiates each fixture exactly once per the correct scope (test or worker), in the right order.

**God-object**
An anti-pattern where a single class accumulates responsibilities that belong to many classes. In POM context: one class that models an entire multi-page application.

**Leaky abstraction**
An abstraction that forces callers to know about the implementation it was supposed to hide. In POM context: a spec that accesses raw locator properties instead of calling intent-revealing methods.

**Guard assertion**
A narrow `expect` call placed inside a POM navigation method to verify the page reached its expected state before the method returns. Acceptable when it prevents confusing cascade failures; should be documented and kept minimal.

**`import` aliasing / re-export**
The pattern of re-exporting `expect` from your custom `fixtures.ts` so specs import everything from one file, preventing accidental use of the base `test` object.

---

## Going deeper

- **Official Playwright POM docs** (`playwright.dev/docs/pom`): the canonical examples stay current with the API; check them after any major version upgrade.
- **Extending fixtures further:** fixtures can themselves depend on other fixtures — try building a `loggedInPage` fixture that calls `loginPage.signInAs(...)` inside it, so tests that need an authenticated session get it automatically without any in-spec setup.
- **Combining POM with storage state (L07):** once you serialise auth state into a file (the next major rung), your login-heavy fixtures become instant — no browser round-trip required.

**Bridge to L06:** Your Page Objects now give you a clean boundary between specs and the browser. The next lesson extends that boundary further: rather than letting every action hit the real network, you will intercept HTTP traffic at the route level — stubbing, modifying, and replaying responses so your tests stay deterministic even when the backend is slow, unreliable, or not yet built.
