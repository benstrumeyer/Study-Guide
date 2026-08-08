# L07 — Auth and Session Reuse
> **Login once, run forever**: a setup project authenticates and serializes storageState so every downstream test starts already signed in — no per-test re-authentication, no flake from overloaded login endpoints.

**Tier:** Advanced  ·  **Lesson handle:** Build a setup project that logs in once and writes storageState, wire the main projects to depend on it, and prove the test suite never re-authenticates per test.

---

## Intuition

Imagine your test suite is a group of contractors arriving at a building site every morning. Without session reuse, each contractor walks up to the security desk, fills out a paper form, waits for a badge, and only then walks to their workbench. Multiply that by a hundred contractors and a slow security desk, and half your morning is consumed before anyone lifts a tool.

Session reuse is the equivalent of one contractor — the site manager — arriving first, completing all the paperwork, and leaving a laminated badge at each bench before anyone else shows up. Every contractor walks straight to their bench. The security desk is visited exactly once, no matter how many contractors there are.

In Playwright terms:
- The **setup project** is the site manager. It runs before any test project, drives the real login flow, and writes the resulting browser state — cookies, `localStorage`, `sessionStorage` — to a JSON file on disk.
- Each **test project** picks up that JSON file and hands it to every new browser context it creates, so those contexts start the session already authenticated.
- **storageState** is the laminated badge: a portable snapshot of everything the browser knows that proves "this user is logged in."

The key insight is that this is a *project-level* concern, not a test-level one. You wire it once in `playwright.config.ts` and individual tests never think about login at all.

---

## What's actually happening

### storageState: what it captures

When you call `await page.context().storageState({ path: 'playwright/.auth/user.json' })`, Playwright serializes three things into a JSON file:

1. **Cookies** — every cookie set on the browser context, including HttpOnly and Secure cookies that JavaScript cannot read but the browser sends with every request. Session tokens stored in cookies live here.
2. **`localStorage`** — per-origin key/value pairs. Many SPAs store JWTs or session identifiers here after login.
3. **`sessionStorage`** — per-origin, per-tab pairs. Less common for auth tokens but captured anyway.

The resulting file looks roughly like:

```json
{
  "cookies": [
    {
      "name": "session",
      "value": "eyJhb...",
      "domain": "app.example.com",
      "path": "/",
      "expires": 1780000000,
      "httpOnly": true,
      "secure": true,
      "sameSite": "Lax"
    }
  ],
  "origins": [
    {
      "origin": "https://app.example.com",
      "localStorage": [
        { "name": "authToken", "value": "eyJhb..." }
      ]
    }
  ]
}
```

When a new `BrowserContext` is created with `storageState: 'playwright/.auth/user.json'`, Playwright replays all of this into the fresh context before any navigation happens. The server sees an incoming request with the right cookies attached and considers the user already authenticated — no login page, no redirect.

### Why each test still gets a fresh context

This is the part that trips people up. Reusing storageState does **not** mean reusing the same browser context across tests. Playwright's isolation guarantee from L04 (each test gets its own `BrowserContext`) is preserved. What changes is only what that fresh context is *initialized with*. The setup project writes the file once; every new context reads that file as its starting point. Network state, page history, form state, and everything else is still fresh per test.

### The project-dependency model

Playwright's config has a `projects` array. Each entry is a project: a named bundle of settings and a glob of test files. Projects can declare `dependencies: ['some other project name']`. When Playwright sees a dependency, it:

1. Runs the dependency project first (and fully, including retries).
2. Only proceeds to the dependent project if the dependency passed.
3. Shows both projects in the HTML report, giving you a clear failure trace if setup itself fails.

This is the critical advantage over the older `globalSetup` function approach. A `globalSetup` function runs in a separate Node process with no Playwright test runner scaffolding — its failures appear as an opaque error before any test starts, it cannot be retried with `--last-failed`, it does not appear in the HTML report as a named step, and it cannot itself use `test`/`expect` primitives. A setup *project* is a real Playwright project: its test appears in the report, it retries like any other test, and `--last-failed` can re-run it if it was the thing that broke.

```mermaid
sequenceDiagram
    participant Setup as setup project
    participant File as user.json
    participant Chromium as chromium project
    participant Server as App server

    Setup->>Server: POST credentials to the login form
    Server-->>Setup: Set-Cookie session token
    Setup->>File: write storageState (cookies, localStorage)
    Note over Setup,File: setup project passes, dependency satisfied
    Chromium->>File: read storageState for each new context
    Chromium->>Server: request with replayed cookies attached
    Server-->>Chromium: already authenticated, no redirect to login
```
*The setup project runs once and writes state to disk; every downstream project reads that file instead of driving the login UI.*

### The `teardown` property

A setup project can declare `teardown: 'name of teardown project'`. The teardown project runs after all dependent projects have finished — including after any failures. It is the right place to delete test data created during setup (e.g., a test user account created via API), revoke tokens, or reset database seed state. The teardown project is skipped only if setup itself never started (e.g., it was skipped with `--no-deps`).

---

## The workflow (copy this)

### Step 1 — Create the auth directory and add it to .gitignore

```bash
mkdir -p playwright/.auth
echo "playwright/.auth/" >> .gitignore
```

Never commit storageState files. They contain real session tokens. Treat them exactly like `.env` files.

### Step 2 — Write the setup test file

Create `tests/auth.setup.ts`:

```typescript
import { test as setup, expect } from '@playwright/test';
import path from 'path';

// Centralize the path so config and setup agree on it
export const USER_AUTH_FILE = path.join('playwright', '.auth', 'user.json');

setup('authenticate as user', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();

  // Wait for a reliable post-login indicator before serializing state.
  // Waiting for the URL is the simplest and most reliable signal — it means
  // all the redirect hops are done and cookies have been set by the server.
  await page.waitForURL('/dashboard');

  // Belt-and-suspenders: assert something that only appears when logged in
  await expect(page.getByRole('navigation').getByText('My Account')).toBeVisible();

  // Serialize everything: cookies, localStorage, sessionStorage
  await page.context().storageState({ path: USER_AUTH_FILE });
});
```

Three things worth noting:
- `test as setup` is just an alias for readability. It is the same `test` function from `@playwright/test`, renamed to make the file's purpose obvious at a glance.
- `process.env.TEST_USER_EMAIL` — credentials come from environment variables, never hardcoded. In CI, inject them as secrets.
- The `waitForURL` + visibility assertion before the `storageState` call is important. If you serialize too early — before the final redirect completes — you may capture a partial state where the session cookie has not yet been set.

### Step 3 — Wire the config

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import { USER_AUTH_FILE } from './tests/auth.setup';

export default defineConfig({
  testDir: './tests',
  use: {
    baseURL: 'https://app.example.com',
    trace: 'on-first-retry',
  },
  projects: [
    // ── 1. Setup project ──────────────────────────────────────────────
    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/,
      // teardown runs after all dependents finish, even on failure
      teardown: 'cleanup',
    },

    // ── 2. Teardown project ───────────────────────────────────────────
    {
      name: 'cleanup',
      testMatch: /auth\.teardown\.ts/,
    },

    // ── 3. Test projects — all depend on setup ────────────────────────
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        storageState: USER_AUTH_FILE,
      },
      dependencies: ['setup'],
    },
    {
      name: 'firefox',
      use: {
        ...devices['Desktop Firefox'],
        storageState: USER_AUTH_FILE,
      },
      dependencies: ['setup'],
    },
  ],
});
```

The `storageState` key in `use` is the global default for every context created by that project. Individual tests can override it (you will see how in the multi-role section below).

### Step 4 — Write a minimal teardown (optional but recommended)

```typescript
// tests/auth.teardown.ts
import { test as teardown } from '@playwright/test';

teardown('revoke test session', async ({ request }) => {
  // Hit your app's logout endpoint to invalidate the server-side session,
  // so the token in playwright/.auth/user.json cannot be replayed later.
  await request.post('/api/logout');
});
```

If your app uses stateless JWTs that expire on their own, you can leave this file empty or omit the teardown key entirely. If your app issues long-lived server-side sessions, revoking them here is good hygiene.

### Step 5 — Verify it works

Run the full suite once:

```bash
npx playwright test
```

Open the HTML report:

```bash
npx playwright show-report
```

You should see a "setup" project entry at the top with a single test named "authenticate as user". All other projects should follow. No test inside those projects should navigate to `/login` or fill in credentials — if one does, your `storageState` is not wired correctly.

To prove login never happens during tests, add a temporary network assertion:

```typescript
// in any test, temporarily:
page.on('request', req => {
  if (req.url().includes('/login')) throw new Error('Should not visit login!');
});
```

Remove it once satisfied.

---

## Produce the artifact

Here is the complete skeleton for a two-role app. Copy it, fill in the placeholders, and delete the roles you don't need.

### File layout

```
playwright/
  .auth/           ← gitignored; created at runtime
    admin.json
    user.json
tests/
  auth.setup.ts
  auth.teardown.ts
  admin/
    admin-dashboard.spec.ts
  user/
    user-profile.spec.ts
playwright.config.ts
```

### `tests/auth.setup.ts`

```typescript
import { test as setup, expect } from '@playwright/test';
import path from 'path';

export const ADMIN_AUTH_FILE = path.join('playwright', '.auth', 'admin.json');
export const USER_AUTH_FILE  = path.join('playwright', '.auth', 'user.json');

setup('authenticate as admin', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.ADMIN_EMAIL!);
  await page.getByLabel('Password').fill(process.env.ADMIN_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('/admin/dashboard');
  await expect(page.getByText('Admin Console')).toBeVisible();
  await page.context().storageState({ path: ADMIN_AUTH_FILE });
});

setup('authenticate as user', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('/dashboard');
  await expect(page.getByText('Welcome back')).toBeVisible();
  await page.context().storageState({ path: USER_AUTH_FILE });
});
```

Both `setup()` calls run in the same project. Because they are independent, Playwright can run them in parallel (subject to your worker count), halving setup time.

### `playwright.config.ts`

```typescript
import { defineConfig, devices } from '@playwright/test';
import { ADMIN_AUTH_FILE, USER_AUTH_FILE } from './tests/auth.setup';

export default defineConfig({
  testDir: './tests',
  use: { baseURL: 'https://app.example.com' },

  projects: [
    // Setup — runs first; teardown runs last
    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/,
      teardown: 'cleanup',
    },
    {
      name: 'cleanup',
      testMatch: /auth\.teardown\.ts/,
    },

    // Admin-facing tests
    {
      name: 'admin-chromium',
      testDir: './tests/admin',
      use: {
        ...devices['Desktop Chrome'],
        storageState: ADMIN_AUTH_FILE,
      },
      dependencies: ['setup'],
    },

    // User-facing tests
    {
      name: 'user-chromium',
      testDir: './tests/user',
      use: {
        ...devices['Desktop Chrome'],
        storageState: USER_AUTH_FILE,
      },
      dependencies: ['setup'],
    },
  ],
});
```

### Per-test role override

When a single spec file needs to test multiple roles in different `describe` blocks, override `storageState` locally:

```typescript
// tests/mixed/permissions.spec.ts
import { test, expect } from '@playwright/test';
import { ADMIN_AUTH_FILE, USER_AUTH_FILE } from '../auth.setup';

test.describe('admin sees delete button', () => {
  test.use({ storageState: ADMIN_AUTH_FILE });

  test('delete button is visible', async ({ page }) => {
    await page.goto('/items/42');
    await expect(page.getByRole('button', { name: 'Delete' })).toBeVisible();
  });
});

test.describe('user does not see delete button', () => {
  test.use({ storageState: USER_AUTH_FILE });

  test('delete button is hidden', async ({ page }) => {
    await page.goto('/items/42');
    await expect(page.getByRole('button', { name: 'Delete' })).toBeHidden();
  });
});
```

`test.use()` inside a `describe` applies only to that block. The project-level default still applies to every test that does not override it.

---

## Pitfalls

### 1. Serializing too early

**Symptom:** Tests start logged out even though setup "passed."

**Cause:** `storageState()` was called before the login redirect completed, so the session cookie had not yet been set by the server.

**Fix:** Always wait for a URL or a UI element that only appears after login is fully complete before calling `storageState`. `await page.waitForURL('/dashboard')` is the most reliable signal because it waits for the full navigation including all redirect hops.

---

### 2. Committing storageState files to source control

**Symptom:** CI works, but anyone who pulls the repo has a stale session that may still be valid.

**Cause:** `playwright/.auth/` is not in `.gitignore`.

**Fix:** Add the directory to `.gitignore` on the first day. If you have already committed it, remove the files and add the gitignore entry in one commit.

---

### 3. storageState wired in config but tests still log in manually

**Symptom:** The login page appears mid-run. Test time is not reduced.

**Cause:** The test (or a fixture) calls `browser.newContext()` directly without passing `storageState`. Any context created with `browser.newContext()` ignores the project-level default because that default is applied only by the runner-managed context.

**Fix:** Never call `browser.newContext()` in tests that need an authenticated session. Use the runner-provided `page` fixture, which inherits the project-level `use.storageState`. If you need a custom context, pass the storageState explicitly:

```typescript
const context = await browser.newContext({
  storageState: USER_AUTH_FILE,
});
```

---

### 4. Token expiry between setup and test execution

**Symptom:** Tests pass locally but fail in CI on long runs; errors look like "session expired" or a redirect to `/login`.

**Cause:** The storageState file was written at the start of the run. By the time slow tests execute, the session token has expired.

**Fix options:**
- Ensure your test environment uses long-lived sessions (a CI-only configuration flag on the server). This is the simplest fix.
- If the session uses a refresh-token mechanism, add a `beforeEach` hook in a base fixture that calls your app's token-refresh endpoint via `request` API before each test.
- If you cannot extend session lifetime, re-authenticate per worker using a worker-scoped fixture (see below).

---

### 5. Using globalSetup instead of a setup project

**Symptom:** Setup failures are hard to debug. `--last-failed` does not re-run setup. The HTML report shows no setup step.

**Cause:** The legacy `globalSetup` function was used.

**Fix:** Migrate to a setup project. The effort is minimal — it is mostly moving the same Playwright code into a `test()` call and adding the project entry to config. The payoff is full observability: setup appears in the report, retries work, and `--last-failed` re-runs it.

---

### 6. Worker-scope auth for very long suites

**Context:** In an extremely long suite where tokens expire mid-run, per-test context reuse of a single file is insufficient.

**Fix:** Create a worker-scoped fixture that authenticates once per worker process rather than once per suite. This is more expensive than suite-level setup but cheaper than per-test login:

```typescript
// fixtures.ts
import { test as base, expect } from '@playwright/test';
import path from 'path';

// Worker-scoped: each worker authenticates once and reuses the state
// for all tests that run in that worker.
export const test = base.extend<{}, { workerStorageState: string }>({
  workerStorageState: [async ({ browser }, use) => {
    const id = test.info().parallelIndex;
    const fileName = path.resolve(`playwright/.auth/worker-${id}.json`);

    const page = await browser.newPage();
    await page.goto('/login');
    await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
    await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
    await page.getByRole('button', { name: 'Sign in' }).click();
    await page.waitForURL('/dashboard');
    await page.context().storageState({ path: fileName });
    await page.close();

    await use(fileName);
  }, { scope: 'worker' }],

  // Per-test: pick up the worker's state file for each new context
  storageState: async ({ workerStorageState }, use) => {
    await use(workerStorageState);
  },
});
```

Each worker logs in once, writes its own state file, and all tests in that worker reuse it. This is the right tool only when token lifetime is genuinely shorter than a full worker's test run. For most apps, project-level setup is sufficient.

---

### 7. The .auth/ directory does not exist at runtime

**Symptom:** `storageState` call throws `ENOENT: no such file or directory`.

**Cause:** The directory `playwright/.auth/` was not created before the setup test ran.

**Fix:** Create the directory in the setup test, or add it as part of your project bootstrap:

```typescript
import fs from 'fs';
import path from 'path';

setup('authenticate as user', async ({ page }) => {
  fs.mkdirSync(path.dirname(USER_AUTH_FILE), { recursive: true });
  // ... rest of login steps
  await page.context().storageState({ path: USER_AUTH_FILE });
});
```

---

## Terms used

**storageState**
A Playwright API (`page.context().storageState({ path })`) that serializes the current browser context's cookies, `localStorage`, and `sessionStorage` to a JSON file. When passed to a new context as `storageState: '/path/to/file.json'`, Playwright replays all of it into the new context before any navigation. This is the mechanism that makes session reuse possible.

**setup project**
A Playwright project whose sole job is to run before other projects and produce a side-effect (typically, a storageState file). Declared like any other project in `playwright.config.ts`, it becomes visible in the HTML report and participates in the normal retry and failure-tracking machinery of the runner.

**project dependency (`dependencies`)**
A config-level declaration on a project: `dependencies: ['setup']`. The runner guarantees that the named project completes successfully before the declaring project starts. If the dependency fails, the dependent project is skipped entirely.

**teardown project (`teardown`)**
A named project attached to a setup project via `teardown: 'cleanup'`. It runs after all projects that depend on the setup project have finished — regardless of whether they passed or failed — and is used to revoke tokens, delete test data, or reset server-side state.

**worker-scoped fixture**
A fixture declared with `{ scope: 'worker' }` that Playwright instantiates once per worker process and shares across all tests running in that worker. Used for auth when per-suite session reuse is insufficient due to short token lifetimes.

**`test as setup`**
A TypeScript import alias (`import { test as setup } from '@playwright/test'`) that gives the standard `test` function a more readable name inside setup files. It is the same function — the alias is purely cosmetic.

**`testMatch`**
A project-level config option that overrides `testDir` for a specific project, selecting tests by regex or glob. Used to point a setup project at exactly one file (e.g., `/auth\.setup\.ts/`) without interfering with other projects' test discovery.

**`--no-deps`**
A CLI flag that tells Playwright to skip project dependencies and run a project in isolation. Useful when iterating on tests without needing to re-run setup, provided a valid storageState file already exists on disk from a previous run.

---

## Going deeper

The mechanism explored in this lesson — one authenticated session shared across many tests — generalizes into a broader principle: **compute expensive preconditions once and cache the result**. Session state is the most common example, but the same pattern applies to seeding a database, provisioning cloud resources, or building a compiled artifact.

Three threads worth pulling on:

**Multi-app architectures.** If your suite tests multiple subdomains or apps under different origins, `storageState` captures per-origin `localStorage` automatically. But cookies are domain-scoped, so a session on `admin.example.com` is not automatically present on `app.example.com`. You may need separate setup tests per origin, or a single setup test that navigates to each origin before serializing.

**API-driven authentication.** Browser-driven login (filling the form) is the safest approach because it exercises the exact flow your users experience. But for suites with many roles, it can be slow. An alternative is to authenticate via the API directly — POST to `/api/login`, get the session cookie in the response, and set it on the context with `context.addCookies()`. This skips the UI entirely and is orders of magnitude faster, at the cost of not exercising the login page. Check your app's API to see if this is feasible.

**OTP and SSO flows.** If your login requires a one-time password or goes through an external SSO provider (OAuth, SAML), you need to intercept the OTP delivery channel or use a test-only bypass. Playwright's `page.route()` (covered in L06) can mock the OTP verification endpoint in your setup test. For external SSO, most providers offer a test-mode URL or an API token you can exchange for a session directly.

**What comes next.** L08 — Parallelism, Sharding, and CI Integration — picks up exactly where session reuse leaves off. A fast, authenticated suite is only as valuable as the pipeline it runs in. The next rung shows you how to split that suite across multiple CI machines, collect per-shard reports, merge them into one, and tune workers and retries so the pipeline stays green under the kind of load that exposes every assumption you made about isolation.
