# Security Hardening and Testing
> **Defense in depth**: A production Express service layers security headers, a narrow CORS policy, and rate limiting — then proves its behavior with integration tests that drive real HTTP, including every failure mode.

**Tier:** Expert  ·  **Lesson handle:** Add helmet, a narrowly-scoped CORS policy, and a rate limiter to a service, then write an integration test suite that exercises a route through the HTTP layer including a 401 path, a 400 validation path, and a happy path — all passing.

---

## Intuition

Imagine a physical bank branch. The vault door is the most visible security control, but the branch also has: a security guard at the entrance who checks that visitors look legitimate before they even reach the teller (rate limiting); frosted glass on the windows so passers-by can't see which teller is serving whom (security headers reducing information leakage); a policy that only employees of *this* branch may access the back office, not staff from a partner bank two blocks away (CORS); and a panic button behind every teller that routes any incident to the same response team (centralized error handling from L06).

No single control stops all attacks. Each layer assumes the others might fail. That is defense in depth.

Express out of the box is a thin routing layer — it does none of this. It does not set a single security-related response header. It will accept requests from any origin. It has no concept of rate limiting. A production service must add each layer deliberately. The good news is that the ecosystem has mature, well-maintained packages for each concern, and adding them is a matter of registering middleware in the right order.

Testing is the second half of this lesson, and it is inseparable from security. A security control you haven't tested might as well not exist — you have no evidence it fires when it should, or that it doesn't fire when it shouldn't. The testing approach that matters most at this tier is **integration testing through the HTTP layer**: send a real HTTP request to the real app, read the real response, and assert on it. This is categorically different from unit-testing a helper function in isolation. It exercises your middleware pipeline, your routing, your error handlers, and your security controls all at once, which is exactly where bugs hide.

---

## What's Actually Happening

### Security headers and helmet

HTTP response headers are the primary mechanism browsers use to enforce security policies. A browser rendering your response will consult headers like `Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, and `X-Content-Type-Options` to decide what it is and isn't allowed to do with the content. If those headers are absent, the browser falls back to permissive defaults — which is what attackers count on.

`helmet` is a collection of small middleware functions, each responsible for exactly one header or header group. When you call `app.use(helmet())`, it registers sensible defaults for roughly a dozen headers simultaneously. The important ones to understand by name:

**`Content-Security-Policy` (CSP)** — tells the browser which origins are permitted to load scripts, styles, images, and other resources. A strict CSP is the primary mitigation for cross-site scripting (XSS) attacks that manage to inject a `<script>` tag: even if the attacker injects the tag, the browser refuses to execute it if the source isn't whitelisted. The default helmet CSP is fairly strict; real applications often need to tune it to allow their CDN or analytics. Verify the current defaults against the helmet docs before shipping.

**`X-Frame-Options`** (or the CSP `frame-ancestors` directive) — prevents your page from being embedded in an `<iframe>` on another origin. This is the primary mitigation for clickjacking, where an attacker layers your UI invisibly over a fake page to trick users into clicking controls they can't see.

**`X-Content-Type-Options: nosniff`** — instructs the browser not to guess the MIME type of a response if the server declared one. Without this, a browser might execute a JavaScript file served with `Content-Type: text/plain` because it "sniffed" the content and decided it looked like a script.

**`Strict-Transport-Security` (HSTS)** — tells the browser to only ever reach this origin over HTTPS for a declared duration, even if the user types `http://`. It also has a `preload` flag that allows the domain to be embedded in browser preload lists. HSTS only matters if you're serving over HTTPS; on a plain HTTP local development server it has no effect but is harmless.

**`Referrer-Policy`** — controls how much of the current URL is sent in the `Referer` header to third parties. The default `no-referrer` or `strict-origin-when-cross-origin` prevents leaking path or query information to analytics or embedded resources.

Helmet sets all of these and more with a single call. The specific defaults change between major versions, so always read the changelog when upgrading. Verify current defaults against live docs.

### CORS — same-origin policy and the preflight dance

The **same-origin policy** is a browser security rule, not an Express rule. It says: JavaScript running on `https://app.example.com` may not read the response from a `fetch()` to `https://api.other.com`, because those are different origins (different hostname). The browser blocks the read, not the request itself — the request still goes out and the server still processes it, but the browser hides the response from the JavaScript that made the call.

**CORS (Cross-Origin Resource Sharing)** is the mechanism by which a server opts in to relaxing that restriction. It works through headers: when a browser sends a cross-origin request, it includes an `Origin` header. If the server responds with `Access-Control-Allow-Origin: https://app.example.com`, the browser allows the JavaScript to read the response. If that header is absent or doesn't match, the browser blocks reading.

For non-trivial requests (those with custom headers, or methods other than GET/HEAD/POST with a standard content type), the browser first sends a **preflight** — an `OPTIONS` request asking the server "will you allow a real request with these parameters?" The server must respond with the appropriate `Access-Control-Allow-*` headers, or the real request is never sent. This is the mechanism that protects servers from cross-origin state-changing requests by legacy browsers that don't know about CORS.

The most dangerous CORS misconfiguration is `Access-Control-Allow-Origin: *`. This tells every browser on Earth that any origin can read your responses. For public read-only APIs this is intentional. For any API that reads or writes per-user data, it is a critical vulnerability — it allows a malicious page to make authenticated requests to your API on behalf of your logged-in users and read the results.

The `cors` npm package lets you configure allowed origins as an array, a regex, or a function that validates against an allowlist. Always configure an explicit allowlist rather than a wildcard when credentials are involved.

```js
// Narrow: only allow your specific front-end origin
app.use(cors({
  origin: 'https://app.example.com',
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Authorization', 'Content-Type'],
  credentials: true,         // allow cookies/auth headers cross-origin
  maxAge: 86400,             // cache preflight for 24 hours
}));
```

Note: `credentials: true` and `origin: '*'` cannot be used together — the CORS spec explicitly forbids it. The `cors` package enforces this.

### Rate limiting

A rate limiter counts incoming requests per client (usually identified by IP address) and rejects requests that exceed a threshold within a time window. The purpose is several-fold:

- **Brute force protection** — slows down password-guessing attacks by making each attempt cost time.
- **Credential stuffing defense** — similar to brute force but using leaked credential lists.
- **Denial-of-service mitigation** — prevents a single misbehaving client from consuming all server capacity.
- **Cost control** — in services with upstream API calls or compute-heavy endpoints, rate limiting is what keeps a single user's abuse from creating a large bill.

Rate limiting belongs at or near the edge — ideally in a reverse proxy or API gateway — but Express-level rate limiting is a valid layer within a service, especially for sensitive endpoints like `/login` or `/reset-password`.

`express-rate-limit` is the standard package. It is simple: a count of requests per windowMs, with a configurable message and status code (conventionally 429 Too Many Requests) when the limit is exceeded.

```js
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,                  // max 100 requests per window per IP
  standardHeaders: true,     // include RateLimit-* headers (RFC 6585)
  legacyHeaders: false,      // suppress X-RateLimit-* headers
});

app.use(limiter);            // apply globally
```

For sensitive endpoints, apply a tighter limiter specifically to that route rather than (or in addition to) the global limiter:

```js
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 10 });
app.post('/login', authLimiter, loginHandler);
```

Verify the current option names and defaults in the express-rate-limit docs — they have evolved across major versions.

### Proxy trust and `req.ip`

When Express runs behind a reverse proxy (nginx, an AWS load balancer, a Cloudflare edge node), the `req.ip` property by default reports the IP of the proxy, not the originating client. The real client IP arrives in the `X-Forwarded-For` header, which the proxy sets. Express only trusts that header — and uses it to populate `req.ip` — if you explicitly configure `app.set('trust proxy', ...)`.

The correct value depends on your infrastructure:

- `app.set('trust proxy', 1)` — trust one hop (the immediate reverse proxy). This is correct for a single nginx or load balancer in front of your app.
- `app.set('trust proxy', 'loopback')` — trust only requests forwarded from localhost.
- `app.set('trust proxy', false)` — the default; trust nothing, use the socket IP.

Getting this wrong in either direction has real consequences: too trusting and an attacker can spoof their IP by sending a fake `X-Forwarded-For` header and bypass a rate limiter keyed on IP; too restrictive and every request appears to come from the same proxy IP, making the rate limiter useless.

### Integration testing with supertest

The mental model shift for integration testing is this: instead of calling your handler function directly, you make an actual HTTP request to the actual app and assert on the actual HTTP response. This tests the whole pipeline — parsing, middleware, routing, validation, auth, your handler, and your error handler — in one shot.

`supertest` is the standard library for this in the Node ecosystem. It wraps an Express app (or any `http.Server`) and gives you a fluent API to make requests and assert on responses without starting a listening server on a real port:

```js
import request from 'supertest';
import { app } from '../src/app.js';

const res = await request(app)
  .get('/api/users/42')
  .set('Authorization', 'Bearer valid-token')
  .expect(200)
  .expect('Content-Type', /json/);
```

`supertest` calls `app.listen(0)` internally (binding to an ephemeral port) and tears down the connection after the assertion. You don't manage the server lifecycle.

The **testing philosophy** at this tier: test the unhappy paths. Happy-path tests are table stakes. The routes where real bugs hide are:

- The 401 path: a missing or invalid token should be rejected cleanly, not cause an unhandled exception.
- The 403 path: a valid token for the wrong role should be rejected, not silently succeed.
- The 400 path: a malformed or invalid request body should return a structured validation error, not a 500.
- The 500 path: an unexpected error should be caught by your error handler and return a safe message, not leak a stack trace.
- The rate limit path: the 101st request in a window should get a 429.

If you only test the happy path, you have no evidence your error handler, your auth middleware, or your rate limiter actually work.

---

## The Workflow (copy this)

**Goal:** Take the L08 layered app structure, harden it with helmet, cors, and express-rate-limit, then write a passing integration test suite with a 200, a 400, and a 401.

### Step 1 — Install the security packages

```bash
npm install helmet cors express-rate-limit
```

If using TypeScript, also:

```bash
npm install --save-dev @types/cors
```

Helmet ships its own types. Verify this is still true for the version you install.

### Step 2 — Install the test dependencies

```bash
npm install --save-dev vitest supertest @types/supertest
```

Or use Jest if that's already in your project. The supertest API is identical regardless of the test runner.

### Step 3 — Separate app from server (if you haven't already)

This was covered in L08 and is the prerequisite for testability. Your `src/app.js` exports the configured Express app; your `src/server.js` imports it and calls `.listen()`. Integration tests import `app` directly, bypassing the listen call.

```js
// src/app.js — exports the app, never calls listen
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import { router } from './routes/items.js';
import { errorHandler } from './middleware/errorHandler.js';

export const app = express();
```

### Step 4 — Register security middleware in order

Order matters here, as in all Express middleware. Security headers should be first — before any route handler could respond without them. CORS must be before any route that serves cross-origin requests. Rate limiting should be early, before you do any expensive processing for a request you'll reject anyway.

```js
// Security headers — first
app.use(helmet());

// CORS — before routes
app.use(cors({
  origin: process.env.ALLOWED_ORIGIN ?? 'http://localhost:5173',
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Authorization', 'Content-Type'],
  credentials: true,
}));

// Rate limiting — before route handlers
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
});
app.use(limiter);

// Body parsing
app.use(express.json());

// Routes
app.use('/api/items', router);

// Error handler — always last
app.use(errorHandler);
```

### Step 5 — Write the integration tests

Create `src/__tests__/items.test.js`:

```js
import { describe, it, expect, beforeEach } from 'vitest';
import request from 'supertest';
import { app } from '../app.js';

describe('GET /api/items/:id', () => {

  it('returns 401 when no token is provided', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .expect(401);

    expect(res.body).toMatchObject({ error: expect.any(String) });
  });

  it('returns 400 when id is not a valid integer', async () => {
    const res = await request(app)
      .get('/api/items/not-a-number')
      .set('Authorization', 'Bearer valid-test-token')
      .expect(400);

    expect(res.body).toMatchObject({ error: expect.any(String) });
  });

  it('returns 200 with item data for a valid authenticated request', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .set('Authorization', 'Bearer valid-test-token')
      .expect(200)
      .expect('Content-Type', /json/);

    expect(res.body).toMatchObject({ id: 1 });
  });

  it('sets security headers on every response', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .set('Authorization', 'Bearer valid-test-token');

    // helmet sets this; its absence would be a regression
    expect(res.headers['x-content-type-options']).toBe('nosniff');
  });

});
```

### Step 6 — Add a vitest config and test script

In `package.json`:

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

Or with a vitest config file `vitest.config.js`:

```js
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'node',
  },
});
```

### Step 7 — Run and fix until all green

```bash
npm test
```

Read failures as specifications. A 401 test failing with a 200 means your auth middleware isn't running or isn't rejecting the case you expected. A 400 test failing with a 500 means your validation is throwing instead of returning a structured error.

---

## Produce the Artifact

Below is a complete, runnable skeleton. Fill in your actual domain logic and token validation. Everything else is wired up.

```
project/
├── src/
│   ├── app.js               # security middleware + routes, exported
│   ├── server.js            # calls app.listen(), not imported by tests
│   ├── middleware/
│   │   ├── auth.js          # validates Authorization header, sets req.user
│   │   └── errorHandler.js  # four-arg error handler (from L06)
│   ├── routes/
│   │   └── items.js         # /api/items router with param validation
│   ├── services/
│   │   └── itemsService.js  # business logic, no req/res (from L08)
│   └── __tests__/
│       └── items.test.js    # integration tests
└── package.json
```

**`src/app.js`**

```js
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import { router as itemsRouter } from './routes/items.js';
import { errorHandler } from './middleware/errorHandler.js';

export const app = express();

// 1. Security headers
app.use(helmet());

// 2. CORS — configure origin from environment; never wildcard with credentials
app.use(cors({
  origin: process.env.ALLOWED_ORIGIN ?? 'http://localhost:5173',
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Authorization', 'Content-Type'],
  credentials: true,
}));

// 3. Rate limiting — applied before any route handling
app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
}));

// 4. Body parsing
app.use(express.json());

// 5. Routes
app.use('/api/items', itemsRouter);

// 6. Error handler — must be last
app.use(errorHandler);
```

**`src/server.js`**

```js
import { app } from './app.js';

const PORT = process.env.PORT ?? 3000;
app.listen(PORT, () => console.log(`Listening on ${PORT}`));
```

**`src/middleware/auth.js`**

```js
// Minimal token auth — replace with real JWT verification in production
export function requireAuth(req, res, next) {
  const header = req.headers['authorization'];
  if (!header || !header.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing or malformed token' });
  }

  const token = header.slice(7);

  // In production: verify and decode the JWT here
  // For this skeleton, accept a fixed test token
  if (token !== 'valid-test-token') {
    return res.status(401).json({ error: 'Invalid token' });
  }

  req.user = { id: 1, role: 'user' }; // decoded from the token in production
  next();
}
```

**`src/routes/items.js`**

```js
import { Router } from 'express';
import { requireAuth } from '../middleware/auth.js';
import { getItemById } from '../services/itemsService.js';

export const router = Router();

router.get('/:id', requireAuth, async (req, res, next) => {
  const id = parseInt(req.params.id, 10);
  if (isNaN(id)) {
    return res.status(400).json({ error: 'id must be an integer' });
  }

  try {
    const item = await getItemById(id);
    if (!item) return res.status(404).json({ error: 'Not found' });
    res.json(item);
  } catch (err) {
    next(err); // forward unexpected errors to the error handler
  }
});
```

**`src/services/itemsService.js`**

```js
// In-memory stub — replace with database calls
const items = [
  { id: 1, name: 'Widget', price: 9.99 },
  { id: 2, name: 'Gadget', price: 19.99 },
];

export async function getItemById(id) {
  return items.find(item => item.id === id) ?? null;
}
```

**`src/middleware/errorHandler.js`**

```js
// Four-argument signature — Express recognizes this as the error handler
export function errorHandler(err, req, res, next) {
  console.error(err); // log internally, never leak to client

  const status = err.status ?? 500;
  const message = status < 500 ? err.message : 'Internal server error';

  res.status(status).json({ error: message });
}
```

**`src/__tests__/items.test.js`**

```js
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { app } from '../app.js';

describe('GET /api/items/:id', () => {

  it('401 — missing Authorization header', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .expect(401);

    expect(res.body.error).toBeTruthy();
  });

  it('401 — invalid token', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .set('Authorization', 'Bearer wrong-token')
      .expect(401);

    expect(res.body.error).toBeTruthy();
  });

  it('400 — non-integer id', async () => {
    const res = await request(app)
      .get('/api/items/banana')
      .set('Authorization', 'Bearer valid-test-token')
      .expect(400);

    expect(res.body.error).toMatch(/integer/i);
  });

  it('200 — valid token and valid id', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .set('Authorization', 'Bearer valid-test-token')
      .expect(200);

    expect(res.body).toMatchObject({ id: 1, name: 'Widget' });
  });

  it('404 — valid token but item does not exist', async () => {
    const res = await request(app)
      .get('/api/items/999')
      .set('Authorization', 'Bearer valid-test-token')
      .expect(404);

    expect(res.body.error).toBeTruthy();
  });

  it('has x-content-type-options: nosniff on every response', async () => {
    const res = await request(app)
      .get('/api/items/1')
      .set('Authorization', 'Bearer valid-test-token');

    expect(res.headers['x-content-type-options']).toBe('nosniff');
  });

});
```

Run with `npm test`. All six assertions should be green against this skeleton.

---

## Pitfalls

### 1. Registering helmet after a route

**Mistake:** Mounting routes before `app.use(helmet())`.

```js
// Wrong — the /api/public route will never get security headers
app.get('/api/public', publicHandler);
app.use(helmet());
```

**Fix:** Helmet must be the first `app.use()` call, before any route registration.

---

### 2. Using `origin: '*'` with `credentials: true`

**Mistake:**

```js
app.use(cors({ origin: '*', credentials: true }));
```

The CORS spec forbids this combination. Browsers will reject the response; the `cors` package may also warn or throw. Worse, if a browser somehow accepts it, you've allowed any origin to make authenticated requests to your API.

**Fix:** Always specify an explicit origin (or a validation function) when `credentials: true`.

---

### 3. Forgetting `trust proxy` when behind a load balancer

**Mistake:** Deploying behind nginx or a cloud load balancer without `app.set('trust proxy', 1)`. Your rate limiter keys on `req.ip`, which equals the proxy's IP — so every user shares the same counter and the first N requests exhaust the budget.

**Fix:** Set `trust proxy` to the number of hops in your infrastructure. Verify the right value in the Express and express-rate-limit docs for your deployment.

---

### 4. Calling `app.listen()` in the app module

**Mistake:** Having `app.listen(3000)` inside `app.js`, which is also imported by tests. Every `import` in a test spins up a real server on port 3000, and if you run more than one test file, you get `EADDRINUSE`.

**Fix:** The app module exports only the configured `app` object. The `server.js` entry point calls `.listen()`. Tests import `app.js`, never `server.js`.

---

### 5. Only testing the happy path

**Mistake:** Writing one test: `it('returns item data')`. This gives you coverage numbers but not confidence. Your auth middleware, your validation logic, and your error handler are entirely untested.

**Fix:** For every route, write at minimum: one test for missing auth (401), one for invalid input (400), one for the success case (200), and one for a resource that doesn't exist (404). Add a test that triggers your generic error handler by causing an unexpected error and asserting on the 500 response shape.

---

### 6. Hardcoding tokens in tests instead of extracting them

**Mistake:** Scattering `'Bearer valid-test-token'` across 20 test files. When you change the test token or switch to a real JWT fixture, you change it in 20 places.

**Fix:** Extract test fixtures into a shared `__tests__/helpers.js` file:

```js
export const VALID_TOKEN = 'Bearer valid-test-token';
export const authed = (req) => req.set('Authorization', VALID_TOKEN);
```

Then `await authed(request(app).get('/api/items/1')).expect(200)`.

---

### 7. Asserting on the wrong status code for auth vs authorization

**Mistake:** Returning 403 for a missing token, or 401 for a valid token with insufficient permissions.

**Fix:** The HTTP spec is clear. 401 means "I don't know who you are — authenticate first." 403 means "I know who you are, and you're not allowed." A missing or invalid token is always 401. A valid token for a user who lacks the required role is always 403. Test both.

---

### 8. Letting the CSP break your own front-end

**Mistake:** Shipping helmet's default CSP to production and discovering your own JavaScript or styles are blocked because they load from a CDN not in the allowlist.

**Fix:** Test your front-end against the CSP before shipping. Tune the policy explicitly rather than disabling it:

```js
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", 'https://cdn.example.com'],
      styleSrc: ["'self'", "'unsafe-inline'"],  // only if truly required
    },
  },
}));
```

Prefer `nonce`-based CSP over `'unsafe-inline'` when possible. Verify current helmet CSP API in the helmet docs — directive names and the configuration shape have changed across major versions.

---

### 9. Not testing the `Content-Type` on error responses

**Mistake:** Your error handler sends `res.json(...)` but a bug in a previous middleware calls `res.send('something')` first, doubling the response. Tests that only check the status code miss this.

**Fix:** Assert on `Content-Type: application/json` for every response that should be JSON, not just the happy path.

---

### 10. Using the in-memory store for rate limiting in production

The default `express-rate-limit` in-memory store is fine for single-process development but resets on each restart and isn't shared across multiple Node processes or pods. In production on multiple instances, use a shared store backed by Redis (the `rate-limit-redis` package) so all instances count against the same bucket per IP.

---

## Terms Used

**Helmet** — A collection of Express middleware that sets HTTP security headers. Each sub-middleware sets one or more headers; calling `helmet()` activates them all with sane defaults.

**Content Security Policy (CSP)** — An HTTP response header that instructs browsers which sources may load scripts, styles, images, and other resources. The primary mitigation for XSS that injects external scripts.

**X-Frame-Options / frame-ancestors** — Header (and its CSP equivalent) that prevents your pages from being embedded in `<iframe>` elements on other origins. Mitigates clickjacking.

**HSTS (HTTP Strict Transport Security)** — A header that tells browsers to connect to this origin only over HTTPS for a specified duration.

**Same-origin policy** — A browser rule preventing JavaScript on one origin from reading responses from a different origin. Origin = scheme + hostname + port.

**CORS (Cross-Origin Resource Sharing)** — The mechanism by which a server opts in to relaxing the same-origin policy for specific origins, via `Access-Control-Allow-*` response headers.

**Preflight request** — An `OPTIONS` HTTP request the browser sends before a non-simple cross-origin request to ask the server whether the real request is allowed.

**Rate limiting** — Counting requests per client within a time window and rejecting (429) those that exceed a threshold. Mitigates brute force, credential stuffing, and DoS.

**`trust proxy`** — An Express app setting that configures how many forwarding hops to trust for `X-Forwarded-For` and related headers. Required for correct `req.ip` behind a reverse proxy.

**Integration test** — A test that exercises the system through the full request/response pipeline, as opposed to a unit test that calls a function directly. Catches bugs that live in the wiring between layers.

**Supertest** — A Node.js library that wraps an Express app and provides a fluent API for making HTTP requests and asserting on responses without binding to a port.

**Happy path** — The test case where all inputs are valid and the system succeeds. Necessary but not sufficient; unhappy paths are where security bugs hide.

**Unhappy path** — A test case where something goes wrong: invalid input, missing auth, insufficient permissions, unexpected error. These are the cases that must be explicitly tested.

**401 Unauthorized** — HTTP status indicating the request lacks valid authentication credentials. The name is historically misleading; it means "unauthenticated."

**403 Forbidden** — HTTP status indicating the request is authenticated but the authenticated user is not permitted to perform the requested action. This is true authorization failure.

**429 Too Many Requests** — HTTP status returned by a rate limiter when a client exceeds the allowed request rate.

---

## Going Deeper

With a hardened, tested service in hand, the next natural questions are: Is Express still the right choice at this scale and team size? Are there architectural patterns — schema-first serialization, structured dependency injection, native TypeScript support — that Fastify or NestJS handle better than Express? And how do you profile and protect the event loop when your service is handling real production load?

**What to study next:**

- **The helmet docs** — Read the full list of headers helmet sets and what each one does. Understand when you need to tune the CSP versus accepting defaults.
- **The OWASP Top 10** — Security headers and rate limiting address specific attack classes. The OWASP Top 10 gives you the broader threat landscape every web developer should know.
- **JWT verification** — The `requireAuth` stub in this lesson accepts a hardcoded token. Learn `jsonwebtoken` or `jose` for real RS256/HS256 verification, and understand token expiry, rotation, and the revocation problem.
- **Redis-backed rate limiting** — `rate-limit-redis` for multi-instance deployments.
- **Supertest + Vitest/Jest patterns** — `beforeAll` / `afterAll` lifecycle hooks for seeding test data, `describe.each` for parameterized cases, and factory functions for test fixtures.

**Bridge to L10:** You've proven your service is secure and tested. The final rung asks the bigger question: is Express still the right tool? You'll learn to profile Express under load, reason about when its lack of structure becomes a liability, and write an architect-level ADR that honestly compares it to Fastify and NestJS — verifying any performance claims against current benchmarks.
