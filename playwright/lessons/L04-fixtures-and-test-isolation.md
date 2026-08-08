# Fixtures and Test Isolation
> **Composable, observable setup**: Move shared setup out of hooks and into typed, dependency-resolved fixtures with explicit lifetimes — every test gets a fresh isolated context automatically.

**Tier:** Novice  ·  **Lesson handle:** Replace a `beforeEach` blob and shared globals with typed custom fixtures (a logged-in page and a seeded entity), proving each test still runs in full isolation.

---

## Intuition

Picture a restaurant kitchen. In a badly run kitchen, each cook grabs whatever tools are lying on the counter — some clean, some dirty from the last order. If one cook leaves a pan coated in last night's sauce, the next dish comes out wrong, and nobody knows why.

A well-run kitchen has a prep station: everything is set up fresh per order, in a defined sequence, and cleaned up afterward. The chef calls for "a medium saucepan, deglazed" and it appears — clean, right size, ready to go. The chef does not care how it was washed.

Playwright fixtures are that prep station. Each test declares what it needs; the runner provisions it fresh, in the right order, and tears it down afterward. Tests do not share state. Nobody finds a dirty pan.

The alternative — `beforeEach` hooks and shared variables — is the messy kitchen. State leaks, test order matters, and failures in one test corrupt the next. Fixtures eliminate this entire class of problem at the architectural level.

---

## What's actually happening

### The built-in fixture layer

When you write a Playwright test, you have already been using fixtures without calling them by that name. The function arguments `page`, `context`, `browser`, and `request` are fixtures injected by the runner:

```typescript
test('example', async ({ page, request }) => {
  // page and request were provisioned by fixtures — you didn't new them up
});
```

These four are the core built-ins:

| Fixture | Scope | What it provides |
|---|---|---|
| `browser` | Worker | A single `Browser` instance shared across all tests in a worker |
| `context` | Test | A fresh `BrowserContext` per test — the isolation boundary |
| `page` | Test | A fresh `Page` inside that context |
| `request` | Test | An `APIRequestContext` for direct HTTP calls |

The key insight is that `browser` is **worker-scoped** (expensive to launch, so shared), while `context` and `page` are **test-scoped** (cheap to create, so fresh for every test). This is why tests are isolated by default: every test gets its own `BrowserContext`, which is Chromium/Firefox/WebKit's native isolation unit — separate cookies, separate storage, separate network state.

### How `test.extend()` works

Custom fixtures are defined with `test.extend()`. You pass an object where each key is a fixture name and each value is an async function that:

1. Does setup work before `await use(value)`
2. Calls `await use(value)` to hand the fixture to the test
3. Does teardown work after `await use(value)` returns

```typescript
import { test as base } from '@playwright/test';

const test = base.extend<{ greeting: string }>({
  greeting: async ({}, use) => {
    // --- setup ---
    const value = 'hello world';
    await use(value);         // test runs here
    // --- teardown ---
    console.log('greeting fixture torn down');
  },
});
```

The runner resolves the dependency graph automatically. If fixture B depends on fixture A, the runner provisions A first and tears it down last — no manual ordering required.

### Fixture scopes

Every fixture has a **scope**: either `'test'` (the default) or `'worker'`.

- **`test` scope**: Set up before each test that uses it, torn down after that test. Full isolation; no sharing.
- **`worker` scope**: Set up once when the worker starts, torn down when the worker exits. Shared across all tests in that worker process. Use for expensive one-time work: launching a database, seeding reference data, authenticating once.

You declare scope with a tuple:

```typescript
const test = base.extend<{}, { dbConnection: DbClient }>({
  dbConnection: [async ({}, use) => {
    const db = await DbClient.connect(process.env.DATABASE_URL!);
    await use(db);
    await db.disconnect();
  }, { scope: 'worker' }],
});
```

Notice the generic split: `extend<TestFixtures, WorkerFixtures>`. Worker-scoped fixtures go in the second type argument. This is enforced at the type level — TypeScript will complain if you put a worker-scoped fixture value in the test-scoped slot.

### Automatic fixtures

A fixture can opt in to being provisioned for every test automatically, even if the test doesn't list it in its argument list:

```typescript
const test = base.extend<{ auditLog: void }>({
  auditLog: [async ({}, use) => {
    startAuditCapture();
    await use();
    stopAuditCapture();
  }, { auto: true }],
});
```

With `auto: true`, every test using this `test` object gets `auditLog` set up, silently. Useful for things like resetting a database to a clean snapshot, clearing caches, or capturing console errors — infrastructure every test needs but that clutters the argument list.

### Dependency resolution and ordering

The runner resolves the fixture dependency graph before any test runs. If your `loggedInPage` fixture depends on `page` and `authToken`, the runner:

1. Provisions `authToken` (and whatever `authToken` depends on)
2. Provisions `page` (via `context` via `browser`)
3. Provisions `loggedInPage` using both
4. Runs the test
5. Tears down in reverse order: `loggedInPage` → `page` → `context` → `authToken`

You never write teardown ordering logic. The graph does it.

```mermaid
sequenceDiagram
    participant Runner as Test runner
    participant AuthToken as authToken (worker-scoped)
    participant Page as page (test-scoped)
    participant LoggedIn as loggedInPage
    participant Body as Test body

    Runner->>AuthToken: provision once per worker
    Runner->>Page: provision fresh context and page
    Runner->>LoggedIn: provision using authToken and page
    LoggedIn-->>Body: use(loggedInPage)
    Body->>Body: run test assertions
    Body-->>LoggedIn: test finished
    LoggedIn->>LoggedIn: teardown
    Runner->>Page: teardown page and context
    Note over Runner,AuthToken: authToken torn down only when the worker exits
```
*Provisioning runs in dependency order; teardown unwinds in the reverse order automatically.*

### Why this beats `beforeEach`

`beforeEach` hooks have three structural problems:

1. **Shared mutable variables**: Setup results are stored in `let` variables at describe-block scope. Any test can mutate them. Order dependency creeps in.
2. **All-or-nothing**: You can't compose two `beforeEach` blocks from different files without nesting or inheritance.
3. **Opacity**: To understand what a test needs, you have to read the entire `beforeEach` chain above it. With fixtures, the test signature IS the dependency list.

Fixtures solve all three: values are passed as function arguments (no shared state), they compose by name (just add to the argument list), and the signature is self-documenting.

---

## The workflow (copy this)

Follow these steps to migrate a real `beforeEach` blob into fixtures.

**1. Identify what your `beforeEach` is producing**

Look at your existing hook. It probably does two or three things: launch a page, authenticate, seed some data. Each of those becomes a fixture.

**2. Create a `fixtures.ts` file**

Keep fixtures in a dedicated file so they can be imported by any spec.

```typescript
// tests/fixtures.ts
import { test as base, expect } from '@playwright/test';

// Define the shape of your custom fixtures
type MyFixtures = {
  authenticatedPage: Page;    // test-scoped: fresh per test
  seededTodo: { id: string; title: string }; // test-scoped
};

type MyWorkerFixtures = {
  workerAuthToken: string;    // worker-scoped: shared in worker
};

export const test = base.extend<MyFixtures, MyWorkerFixtures>({
  // Worker-scoped: authenticate once per worker
  workerAuthToken: [async ({}, use) => {
    const token = await fetchAuthToken({
      username: process.env.TEST_USER!,
      password: process.env.TEST_PASSWORD!,
    });
    await use(token);
    // teardown: nothing needed for a token string
  }, { scope: 'worker' }],

  // Test-scoped: fresh page with auth applied
  authenticatedPage: async ({ page, workerAuthToken }, use) => {
    await page.addInitScript((token) => {
      localStorage.setItem('authToken', token);
    }, workerAuthToken);
    await page.goto('/app');
    await use(page);
    // teardown: page is closed automatically by the runner
  },

  // Test-scoped: create an entity, hand it to the test, delete it after
  seededTodo: async ({ request }, use) => {
    const response = await request.post('/api/todos', {
      data: { title: 'Fixture todo', done: false },
    });
    const todo = await response.json();
    await use(todo);
    // teardown: clean up after ourselves
    await request.delete(`/api/todos/${todo.id}`);
  },
});

export { expect } from '@playwright/test';
```

**3. Import from your fixtures file, not from `@playwright/test`**

```typescript
// tests/todos.spec.ts
import { test, expect } from './fixtures'; // <-- your file, not Playwright's

test('shows seeded todo', async ({ authenticatedPage, seededTodo }) => {
  await authenticatedPage.goto(`/todos/${seededTodo.id}`);
  await expect(authenticatedPage.getByRole('heading')).toHaveText(seededTodo.title);
});

test('can mark todo done', async ({ authenticatedPage, seededTodo }) => {
  await authenticatedPage.goto(`/todos/${seededTodo.id}`);
  await authenticatedPage.getByRole('checkbox').check();
  await expect(authenticatedPage.getByRole('checkbox')).toBeChecked();
});
```

**4. Verify isolation**

Run the tests with `--reporter=list`. Each test should show a fresh context being created. To be certain, add a console log inside the fixture and confirm it fires per test (for test-scoped) or once per worker (for worker-scoped).

**5. Delete the old `beforeEach` block**

Once your fixture handles the same work, remove the hook. If a test was relying on the hook's side effects in ways fixtures don't cover, that's a signal the test had hidden dependencies — surface and fix them.

---

## Produce the artifact

Here is a self-contained example you can drop into a real project. It models a Todo app with an API, an auth system, and a database. The before-state (what you're replacing) is shown first, then the after-state (fixtures).

### Before: the beforeEach anti-pattern

```typescript
// tests/todos-before.spec.ts  — DO NOT WRITE CODE LIKE THIS
import { test, expect, Page } from '@playwright/test';

let page: Page;
let todoId: string;

test.beforeEach(async ({ browser }) => {
  const context = await browser.newContext();
  page = await context.newPage();

  // login
  await page.goto('/login');
  await page.fill('[name=email]', 'test@example.com');
  await page.fill('[name=password]', 'secret');
  await page.click('button[type=submit]');
  await page.waitForURL('/dashboard');

  // seed a todo
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title: 'Test todo' }),
  });
  const data = await res.json();
  todoId = data.id;
});

test.afterEach(async () => {
  await fetch(`/api/todos/${todoId}`, { method: 'DELETE' });
  await page.close();
});

test('displays todo', async () => {
  // page is shared — mutations from a previous run can leak in
  await page.goto(`/todos/${todoId}`);
  await expect(page.getByRole('heading')).toHaveText('Test todo');
});
```

Problems: `page` and `todoId` are shared mutable state. The `afterEach` runs only if `beforeEach` succeeded. If one test throws before `todoId` is set, cleanup skips. Test order matters.

### After: the fixtures pattern

```typescript
// tests/fixtures.ts
import { test as base, expect, Page } from '@playwright/test';

type Fixtures = {
  authenticatedPage: Page;
  seededTodo: { id: string; title: string };
};

export const test = base.extend<Fixtures>({
  authenticatedPage: async ({ page }, use) => {
    // Setup: navigate to login, authenticate
    await page.goto('/login');
    await page.getByLabel('Email').fill('test@example.com');
    await page.getByLabel('Password').fill('secret');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await page.waitForURL('/dashboard');

    // Hand the authenticated page to the test
    await use(page);

    // No explicit teardown needed: context (and page) are closed by the runner
  },

  seededTodo: async ({ request }, use) => {
    // Setup: create a todo via the API
    const response = await request.post('/api/todos', {
      data: { title: 'Test todo' },
    });
    expect(response.ok()).toBeTruthy();
    const todo = await response.json() as { id: string; title: string };

    // Hand the todo data to the test
    await use(todo);

    // Teardown: always runs, even if the test throws
    await request.delete(`/api/todos/${todo.id}`);
  },
});

export { expect } from '@playwright/test';
```

```typescript
// tests/todos.spec.ts
import { test, expect } from './fixtures';

test('displays the seeded todo', async ({ authenticatedPage, seededTodo }) => {
  await authenticatedPage.goto(`/todos/${seededTodo.id}`);
  await expect(authenticatedPage.getByRole('heading')).toHaveText(seededTodo.title);
});

test('can mark todo as done', async ({ authenticatedPage, seededTodo }) => {
  await authenticatedPage.goto(`/todos/${seededTodo.id}`);
  await authenticatedPage.getByRole('checkbox', { name: 'Done' }).check();
  await expect(authenticatedPage.getByRole('checkbox', { name: 'Done' })).toBeChecked();
});

test('can delete a todo', async ({ authenticatedPage, seededTodo }) => {
  await authenticatedPage.goto(`/todos/${seededTodo.id}`);
  await authenticatedPage.getByRole('button', { name: 'Delete' }).click();
  await expect(authenticatedPage.getByRole('heading')).not.toBeVisible();
  // seededTodo teardown will still fire, hitting a 404 — handle that in the fixture
});
```

Each test is fully self-describing. The teardown for `seededTodo` runs even if the test body throws — the `await use()` pattern guarantees it.

### Adding a worker-scoped fixture to speed things up

If login is expensive (real OAuth round-trip, MFA, etc.), do it once per worker:

```typescript
// tests/fixtures.ts — extended with a worker-scoped auth token
import { test as base, expect, Page } from '@playwright/test';

type TestFixtures = { authenticatedPage: Page };
type WorkerFixtures = { authToken: string };

export const test = base.extend<TestFixtures, WorkerFixtures>({
  // Authenticate once per worker, reuse the token
  authToken: [async ({}, use) => {
    const response = await fetch('/api/auth/token', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username: 'test@example.com', password: 'secret' }),
    });
    const { token } = await response.json();
    await use(token);
    // No teardown needed for a token string
  }, { scope: 'worker' }],

  // Per-test page with the token injected
  authenticatedPage: async ({ page, authToken }, use) => {
    await page.addInitScript((tok: string) => {
      localStorage.setItem('authToken', tok);
    }, authToken);
    await page.goto('/dashboard');
    await use(page);
  },
});
```

Now login happens once per worker. Each test still gets a **fresh page and context** (fully isolated), but they skip the login flow. The isolation guarantee holds because `context` is test-scoped — the worker-shared token is just a string, not a live browser session.

---

## Pitfalls

### Pitfall 1: Putting teardown logic after `use()` but forgetting `await`

```typescript
// WRONG
seededTodo: async ({ request }, use) => {
  const todo = await seedTodo(request);
  await use(todo);
  request.delete(`/api/todos/${todo.id}`); // missing await — fire and forget
},
```

The delete fires but isn't awaited. The runner moves on. Your database accumulates stale rows. The fix is always `await` your teardown.

```typescript
await request.delete(`/api/todos/${todo.id}`);
```

### Pitfall 2: Sharing mutable state through worker-scoped fixtures

Worker-scoped fixtures are shared, so if one test mutates the shared value, later tests see the mutation. Use worker scope only for immutable values (tokens, connection objects that are themselves stateless) or values that have their own thread-safe isolation.

```typescript
// WRONG — tests can mutate items and pollute each other
sharedList: [async ({}, use) => {
  await use({ items: [] }); // mutable — don't do this at worker scope
}, { scope: 'worker' }],
```

If you need mutable state per test, keep it test-scoped. Worker scope is for setup cost reduction, not data sharing.

### Pitfall 3: Importing from `@playwright/test` instead of your fixtures file

Your specs must import `test` from your fixtures file, not directly from `@playwright/test`. If you import from the wrong place, your custom fixtures don't exist and TypeScript will tell you — but only if you've typed them properly.

```typescript
// WRONG
import { test } from '@playwright/test'; // custom fixtures not available

// RIGHT
import { test } from './fixtures'; // your extended test object
```

### Pitfall 4: Trying to use a test-scoped fixture in a worker-scoped one

The runner enforces this: a worker-scoped fixture cannot depend on a test-scoped fixture, because the worker fixture outlives any individual test. TypeScript will catch this at the type level if you've split your type arguments correctly. At runtime you'll get a clear error.

```typescript
// WRONG — 'page' is test-scoped, cannot be used in a worker-scoped fixture
workerThing: [async ({ page }, use) => { // runtime error
  ...
}, { scope: 'worker' }],
```

### Pitfall 5: Storing fixture output in a `let` variable at module scope

This is how `beforeEach` anti-patterns sneak back in:

```typescript
let sharedPage: Page; // WRONG — defeats the purpose of fixtures

test('something', async ({ authenticatedPage }) => {
  sharedPage = authenticatedPage; // storing for use outside this test
});

test('something else', async () => {
  await sharedPage.goto('/'); // sharedPage may or may not be valid here
});
```

Never do this. If another test needs the page, give it the `authenticatedPage` fixture directly.

### Pitfall 6: Forgetting that teardown runs even on test failure

This is actually a feature, not a pitfall — but newcomers are sometimes surprised. The code after `await use()` runs regardless of whether the test passed or failed. This is what makes fixture teardown reliable for cleanup. Design your teardown to be idempotent: if the entity was already deleted by the test, the `DELETE` call should handle a 404 gracefully.

```typescript
seededTodo: async ({ request }, use) => {
  const todo = await seedTodo(request);
  await use(todo);
  // This runs even if the test deleted the todo — handle 404
  const res = await request.delete(`/api/todos/${todo.id}`);
  // don't assert res.ok() here — the test may have already cleaned up
},
```

### Pitfall 7: Not exporting `expect` from your fixtures file

After creating `fixtures.ts`, developers sometimes forget to re-export `expect`. Then specs have two imports — one from your file for `test`, one from Playwright for `expect` — which works but is messy and will confuse future readers.

```typescript
// In fixtures.ts, always re-export
export { expect } from '@playwright/test';

// In specs, one import covers everything
import { test, expect } from './fixtures';
```

---

## Terms used

**Fixture** — A named, typed value (or side-effect) provisioned by the test runner before a test and cleaned up afterward. Declared as arguments to the test function.

**`test.extend()`** — The Playwright API for creating a new `test` object that includes your custom fixtures alongside the built-in ones. Returns an extended test function you import instead of the default one.

**`use()` callback** — The async function your fixture calls to hand its value to the test. Code before `await use(value)` is setup; code after is teardown. Teardown is guaranteed to run.

**Test scope** — The default fixture lifetime. The fixture is set up fresh for each test that uses it and torn down immediately after that test finishes.

**Worker scope** — A fixture lifetime where the fixture is set up once when a worker process starts and torn down when it exits. Shared across all tests running in that worker. Declared with `{ scope: 'worker' }`.

**`BrowserContext`** — Playwright's isolation unit for a browser session. Each test-scoped `context` fixture creates a fresh one — separate cookies, storage, and network state from every other test.

**Automatic fixture** — A fixture that is provisioned for every test even if the test doesn't declare it, configured with `{ auto: true }`. Useful for infrastructure that all tests need silently.

**Dependency graph** — The network of fixtures and their dependencies. The runner computes this graph and handles provisioning and teardown ordering automatically — no manual `beforeEach` nesting required.

**Worker** — A separate process that Playwright spawns to run tests in parallel. Multiple workers run concurrently; each worker runs its tests sequentially. Worker-scoped fixtures are shared within a worker but not across workers.

---

## Going deeper

With fixtures as your foundation, the next natural question is how to structure the growing collection of page interactions that your tests express. Right now your fixtures hand tests a raw `page` object; tests then do all the locating and clicking inline. As a suite grows, that duplication becomes expensive.

The next rung — **Page Object Model and Suite Structure** — shows how to wrap locators and user-meaningful actions into thin objects, wire those objects through fixtures so specs read like plain English, and identify exactly where the abstraction helps versus where it calculates the wrong level of detail. You'll take the `authenticatedPage` fixture you just built and slot a Page Object around it, keeping the test body as a sequence of readable actions instead of a sequence of selectors.
