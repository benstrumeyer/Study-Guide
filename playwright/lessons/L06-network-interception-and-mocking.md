# Network Interception and Mocking
> **Own the wire**: intercept, stub, modify, and replay HTTP traffic to make every test deterministic regardless of backend state.

**Tier:** Intermediate  ·  **Lesson handle:** Make one flaky test deterministic by intercepting its backend calls — mock a fragile third-party endpoint with route fulfillment and replay a captured HAR for the rest of the page.

---

## Intuition

Imagine you are a toll-booth operator on the only road into a city. Every car (request) must pass through your booth before it reaches its destination. You can wave a car through untouched, hand the driver a fake map (a mocked response), throw a spike strip in front of certain vehicles (abort), or quietly swap out a passenger before letting it continue (modify).

Playwright's routing system is exactly that toll booth. Before any HTTP request leaves the browser, Playwright gives your test code a chance to intercept it and decide its fate: let it through, fulfill it from a hand-crafted response, modify its headers, or kill it outright.

This matters because real backends are not reliable test infrastructure. A third-party weather API goes down. A payment processor sandbox returns 500 at 2 AM. A slow analytics endpoint adds 1.5 seconds to every page load. None of these failures are the thing your test is actually checking — yet they all cause your test to go red. Network interception lets you eliminate that entire class of flake by making your test own every response that matters.

The complementary capability is HAR replay. You record one real session against the live backend, save it as an archive file, and then play that archive back in every future test run. The real network call happens once; all subsequent runs are deterministic and instant.

---

## What's actually happening

### The routing pipeline

When you call `page.route(pattern, handler)`, Playwright registers a handler in the browser's network layer — specifically in the Chromium DevTools Protocol (CDP) network domain or its Firefox/WebKit equivalents. Before any matching request is dispatched to the network, the CDP pauses it and asks your Node process what to do.

Your handler receives a `Route` object and a `Request` object. You then call exactly one of four methods on the Route to resolve it:

| Method | Effect |
|---|---|
| `route.fulfill(options)` | Return a synthetic response; request never leaves the machine |
| `route.abort(errorCode?)` | Kill the request with a network error (`'failed'` by default) |
| `route.continue(overrides?)` | Forward to the real network, optionally with modified URL/method/headers/body |
| `route.fetch(overrides?)` then `route.fulfill(response)` | Make the real network call yourself, inspect/mutate the response, then return it |

If your handler does not call any of these, Playwright will eventually time out waiting for the request to settle, so you must always resolve the route.

### Pattern matching

The first argument to `page.route` can be:

- **A string glob** — Playwright's simplified glob syntax supports `*` (match anything within a path segment) and `**` (match across segments). Example: `'**/api/v2/weather*'`.
- **A regular expression** — `/\/api\/v2\/weather/`.
- **A predicate function** — `(url) => url.hostname.endsWith('.stripe.com')`.

Patterns are tested against the full URL. The first registered handler that matches is invoked. You can register multiple handlers; if a handler calls `route.continue()` or `route.fetch()`, subsequent handlers can still fire.

### Scope: page vs. context

`page.route` intercepts requests from that one page only. `context.route` intercepts requests from every page in that browser context. For fixtures (covered in L04), you typically attach interception to the context inside your fixture so every test in the group gets consistent behavior without repetition.

### `page.waitForResponse` and `expect(response)`

Sometimes you need to assert on what the browser actually received, not just what you sent. `page.waitForResponse(urlOrPredicate)` returns a Promise that resolves with the first matching `Response` object. Because it is a Promise, you start it *before* the action that triggers the request, then await both:

```ts
const responsePromise = page.waitForResponse('**/api/products');
await page.getByRole('button', { name: 'Load products' }).click();
const response = await responsePromise;
expect(response.status()).toBe(200);
```

Note the order: Promise created first, action second, await third. If you await the action first, the response might arrive before you start listening and you will wait forever.

### HAR files and `routeFromHAR`

An HTTP Archive (HAR) is a JSON file that captures the full request/response pairs from a browser session. A single entry in the file looks like this:

```json
{
  "log": {
    "version": "1.2",
    "entries": [
      {
        "startedDateTime": "2026-08-07T14:02:11.123Z",
        "request": {
          "method": "GET",
          "url": "https://api.myapp.com/products",
          "headers": [{ "name": "Accept", "value": "application/json" }]
        },
        "response": {
          "status": 200,
          "content": {
            "mimeType": "application/json",
            "text": "{\"items\":[{\"id\":1,\"name\":\"Widget\"}]}"
          }
        },
        "time": 143
      }
    ]
  }
}
```

Playwright can both *record* a HAR and *replay* it:

**Recording:**
```ts
// In your test or a dedicated recording script:
await page.routeFromHAR('fixtures/my-page.har', { update: true });
await page.goto('https://example.com/dashboard');
// Navigate around — all requests are recorded to the HAR file.
```

Setting `update: true` tells Playwright to actually make real network requests and save them into the HAR file rather than replay from it. Run this once, commit the HAR, then remove the flag.

**Replaying:**
```ts
await page.routeFromHAR('fixtures/my-page.har');
await page.goto('https://example.com/dashboard');
// All matching requests are served from the HAR; no real network calls happen.
```

You can also call `context.routeFromHAR` to apply the replay to all pages in the context.

**Important caveat:** Playwright does not intercept requests handled by a Service Worker when HAR replay is active. The recommendation is to disable Service Workers in your browser context when using HAR or route-based interception:

```ts
const context = await browser.newContext({
  serviceWorkers: 'block',
});
```

---

## The workflow (copy this)

**Goal:** take one test that is flaky because it depends on a fragile third-party endpoint, and make it deterministic using route fulfillment and HAR replay.

1. **Identify the fragile network calls.** Open your app in a real browser and open DevTools → Network. Filter by XHR/Fetch. Note the exact URLs that your page calls — especially any third-party domains you do not control.

2. **Separate calls into two buckets:**
   - *Must mock directly* — third-party endpoints you cannot record reliably (rate-limited, require production keys, return non-deterministic data like current weather or live stock prices).
   - *Safe to record once* — your own API or a stable test backend you can hit during the recording session.

3. **Write a route handler for the "must mock" bucket.** Add it before your page navigation:
   ```ts
   await page.route('**/api.thirdparty.com/v1/**', async (route) => {
     await route.fulfill({
       status: 200,
       contentType: 'application/json',
       body: JSON.stringify({ temperature: 72, unit: 'F' }),
     });
   });
   ```

4. **Record a HAR for the "safe to record" bucket.** Create a recording script or a special `update: true` test:
   ```ts
   test('record HAR', async ({ page }) => {
     await page.routeFromHAR('e2e/fixtures/dashboard.har', {
       update: true,
       url: '**/api.myapp.com/**', // only record calls matching this pattern
     });
     await page.goto('/dashboard');
     // Perform all interactions whose network calls you want captured.
   });
   ```
   Run this test once with real network access. Commit `dashboard.har` to version control. Remove or skip the recording test.

5. **Wire both into your real test:**
   ```ts
   test('dashboard loads correctly', async ({ page }) => {
     // 1. Mock the fragile third-party endpoint
     await page.route('**/api.thirdparty.com/**', (route) =>
       route.fulfill({
         status: 200,
         contentType: 'application/json',
         body: JSON.stringify({ temperature: 72, unit: 'F' }),
       })
     );

     // 2. Replay recorded traffic for your own API
     await page.routeFromHAR('e2e/fixtures/dashboard.har', {
       url: '**/api.myapp.com/**',
     });

     // 3. Navigate and assert
     await page.goto('/dashboard');
     await expect(page.getByTestId('weather-widget')).toContainText('72°F');
     await expect(page.getByRole('table')).toBeVisible();
   });
   ```

6. **Verify no real network calls escape.** Run with `DEBUG=pw:api` and inspect the console for unhandled requests. Or register a catch-all at the end of your setup that fails loudly:
   ```ts
   // In a fixture or beforeEach — register AFTER your specific routes:
   await page.route('**/*', (route) => {
     console.warn('UNHANDLED REQUEST:', route.request().url());
     route.continue(); // or route.abort() to enforce strict isolation
   });
   ```

7. **Assert on responses when needed.** If your test needs to verify what the browser received (not just the UI outcome), use `waitForResponse`:
   ```ts
   const responsePromise = page.waitForResponse('**/api.myapp.com/products');
   await page.getByRole('button', { name: 'Refresh' }).click();
   const response = await responsePromise;
   expect(response.status()).toBe(200);
   const body = await response.json();
   expect(body.items).toHaveLength(10);
   ```

---

## Produce the artifact

Below is a complete, runnable test file demonstrating all four route-handling modes. Copy this into `e2e/network-interception.spec.ts` in a project scaffolded with `npm init playwright@latest`.

```ts
import { test, expect } from '@playwright/test';
import path from 'path';

// ---------------------------------------------------------------------------
// 1. FULFILLMENT — synthetic response, no real network call
// ---------------------------------------------------------------------------
test('fulfillment: mock a third-party weather API', async ({ page }) => {
  await page.route('**/api.weather.example.com/**', (route) =>
    route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ city: 'Denver', temp: 72, unit: 'F' }),
    })
  );

  await page.goto('/weather-widget'); // your local dev server
  await expect(page.getByTestId('city-name')).toHaveText('Denver');
  await expect(page.getByTestId('temperature')).toHaveText('72°F');
});

// ---------------------------------------------------------------------------
// 2. ABORT — block an analytics tracker to keep the test clean
// ---------------------------------------------------------------------------
test('abort: block analytics requests', async ({ page }) => {
  await page.route(/analytics\.example\.com/, (route) => route.abort());

  await page.goto('/');
  // Page loads normally; analytics pings just die silently.
  await expect(page.getByRole('heading', { level: 1 })).toBeVisible();
});

// ---------------------------------------------------------------------------
// 3. MODIFY RESPONSE — fetch the real response, tweak a field, return it
// ---------------------------------------------------------------------------
test('modify: inject an extra product into the API response', async ({ page }) => {
  await page.route('**/api/products', async (route) => {
    // Make the real call
    const response = await route.fetch();
    const body = await response.json();

    // Inject a synthetic entry
    body.items.push({ id: 'TEST-999', name: 'Synthetic Widget', price: 0.01 });

    await route.fulfill({
      response,          // reuse status/headers from the real response
      body: JSON.stringify(body),
    });
  });

  await page.goto('/products');
  await expect(page.getByText('Synthetic Widget')).toBeVisible();
});

// ---------------------------------------------------------------------------
// 4. MODIFY REQUEST HEADERS — add an auth token before forwarding
// ---------------------------------------------------------------------------
test('continue: add auth header to every API call', async ({ page }) => {
  await page.route('**/api/**', async (route) => {
    await route.continue({
      headers: {
        ...route.request().headers(),
        Authorization: 'Bearer test-token-abc123',
      },
    });
  });

  await page.goto('/profile');
  await expect(page.getByTestId('profile-name')).toBeVisible();
});

// ---------------------------------------------------------------------------
// 5. HAR REPLAY — serve recorded traffic; run once with update:true to record
// ---------------------------------------------------------------------------
test('HAR replay: dashboard renders from recorded traffic', async ({ page }) => {
  const harPath = path.join(__dirname, 'fixtures', 'dashboard.har');

  // Remove the update:true flag after recording once:
  // await page.routeFromHAR(harPath, { update: true });
  await page.routeFromHAR(harPath, {
    url: '**/api.myapp.com/**',
    // notFound: 'abort' — will abort requests not in the HAR (strict mode)
    // notFound: 'fallback' — will pass through to network (default)
  });

  await page.goto('/dashboard');
  await expect(page.getByRole('table')).toBeVisible();
});

// ---------------------------------------------------------------------------
// 6. waitForResponse — assert on what the browser actually received
// ---------------------------------------------------------------------------
test('waitForResponse: verify server returns 200 and correct payload', async ({ page }) => {
  await page.goto('/products');

  const responsePromise = page.waitForResponse('**/api/products');
  await page.getByRole('button', { name: 'Load more' }).click();
  const response = await responsePromise;

  expect(response.status()).toBe(200);
  const body = await response.json();
  expect(body.items.length).toBeGreaterThan(0);
});
```

**Supporting fixture skeleton** — put this in `e2e/fixtures/index.ts` to attach mock routes to every test in a suite without repetition:

```ts
import { test as base } from '@playwright/test';

type MockOptions = {
  mockWeatherApi: boolean;
};

export const test = base.extend<MockOptions>({
  mockWeatherApi: [false, { option: true }],

  page: async ({ page, mockWeatherApi }, use) => {
    if (mockWeatherApi) {
      await page.route('**/api.weather.example.com/**', (route) =>
        route.fulfill({
          status: 200,
          contentType: 'application/json',
          body: JSON.stringify({ city: 'Denver', temp: 72, unit: 'F' }),
        })
      );
    }
    await use(page);
  },
});

export { expect } from '@playwright/test';
```

---

## Pitfalls

### Registering the handler after the navigation

```ts
// WRONG — the request may have already fired before the handler is set
await page.goto('/dashboard');
await page.route('**/api/data', (route) => route.fulfill({ ... }));
```

Always call `page.route` (and `page.routeFromHAR`) *before* the action that triggers the request — typically before `page.goto`.

### Awaiting `waitForResponse` after the triggering action

```ts
// WRONG — response may arrive before you start listening
await page.getByRole('button', { name: 'Load' }).click();
const response = await page.waitForResponse('**/api/products'); // race condition
```

Always create the Promise first, then perform the action:

```ts
// CORRECT
const responsePromise = page.waitForResponse('**/api/products');
await page.getByRole('button', { name: 'Load' }).click();
const response = await responsePromise;
```

### Forgetting to resolve the route

Every route handler must call `fulfill`, `abort`, `continue`, or `fetch`+`fulfill`. If you build a conditional handler and only call one of those in some branches, the hanging branch will cause the test to time out:

```ts
// WRONG — falls through without resolving if condition is false
await page.route('**/api/**', (route) => {
  if (route.request().method() === 'POST') {
    route.fulfill({ status: 201, body: '{}' });
  }
  // GET requests hang forever
});

// CORRECT
await page.route('**/api/**', (route) => {
  if (route.request().method() === 'POST') {
    route.fulfill({ status: 201, body: '{}' });
  } else {
    route.continue();
  }
});
```

### Service Workers silently stealing requests

If your app uses a Service Worker for caching (common in PWAs), the Service Worker intercepts requests before they reach Playwright's CDP layer. Your `page.route` handlers will never see those requests.

Fix: set `serviceWorkers: 'block'` on the browser context. This is especially important when using HAR replay.

```ts
// In playwright.config.ts
use: {
  serviceWorkers: 'block',
}
```

### Stale HAR files causing mysterious 404s

A HAR captures the exact URLs, query strings, and request bodies that were made during recording. If your API evolves — new required query parameters, versioned endpoints, changed payloads — the HAR will silently not match, and depending on your `notFound` setting either the request falls through to the network (potentially calling a real endpoint you didn't want) or it aborts and the page renders broken content.

Strategies:
- Set `notFound: 'abort'` during CI to get a loud failure when the HAR is stale rather than a silent pass.
- Re-record the HAR whenever you intentionally change API contracts.
- Use URL-scoped HAR replay (the `url` option on `routeFromHAR`) so you only capture the calls you care about.

### Mocking too much — testing your mock, not your code

Route fulfillment with hand-written JSON is a sharp tool. If you mock every API call, your test proves only that your UI renders a specific hard-coded payload correctly. It tells you nothing about whether your real backend returns that shape.

The discipline: mock *at the boundary of what you control*. Third-party services you cannot own: mock freely. Your own APIs: run them (or a contract-tested fake) in CI, and reserve HAR replay for local speed or environments where the real backend is unavailable.

---

## Terms used

**`page.route(pattern, handler)`** — registers a network interception handler for all requests whose URL matches the pattern. The handler receives a `Route` and `Request` object.

**`context.route(pattern, handler)`** — same as `page.route` but scoped to all pages in the `BrowserContext`.

**`route.fulfill(options)`** — resolves the intercepted request by returning a synthetic HTTP response. The request never reaches the network.

**`route.abort(errorCode?)`** — cancels the request with a network error. Default error is `'failed'`; other codes include `'timedout'`, `'blockedbyclient'`.

**`route.continue(overrides?)`** — forwards the request to the real network, optionally overriding the URL, method, headers, or body.

**`route.fetch(overrides?)`** — performs the real network call and returns a `Response` object without immediately resolving the route. Use this when you need to inspect or mutate the response before fulfilling.

**`page.waitForResponse(urlOrPredicate)`** — returns a Promise that resolves with the first `Response` matching the URL or predicate. Must be created before the action that triggers the request.

**HAR (HTTP Archive)** — a JSON-based file format that records full request/response pairs from a browser session, including headers, bodies, timings, and cookies.

**`page.routeFromHAR(path, options?)`** — serves matching requests from a HAR file instead of the network. With `update: true`, records real traffic into the HAR file rather than replaying it.

**`context.routeFromHAR(path, options?)`** — same as `page.routeFromHAR` but applies to all pages in the context.

**`notFound` option** — controls what `routeFromHAR` does when a request does not match any entry in the HAR: `'abort'` kills the request (strict mode, good for CI), `'fallback'` passes through to the real network (default, good for recording partial sessions).

**`serviceWorkers: 'block'`** — a browser context option that prevents Service Workers from registering, ensuring all network requests are visible to Playwright's interception layer.

---

## Going deeper

**What to study next:**

- **Playwright Mock APIs docs** (`playwright.dev/docs/mock`) — the official guide covers HAR recording in the CLI (`npx playwright open --save-har`), which lets you record a HAR without writing any test code.
- **`BrowserContext.route` vs `Page.route` scoping** — experiment with context-level routes inside fixtures (covered in L04) to share mock configurations across all tests in a suite without repeating setup.
- **Request interception performance** — intercepting every request with a broad `'**/*'` pattern has overhead; narrow your patterns to only the URLs you need to control.
- **Postman / WireMock for contract testing** — if you want stronger guarantees than HAR replay, look at contract testing tools that validate request/response shapes against a shared schema.

**Bridge to L07 — Auth and Session Reuse:** Now that you can intercept and mock network calls, you have all the tools needed to make *authentication* deterministic too. L07 shows how to run a login flow once, serialize the resulting cookies and localStorage into a `storageState` file, and replay that authenticated session into every downstream test — no login form, no network round-trip, no flake from auth servers.
