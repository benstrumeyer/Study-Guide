# The Middleware Model and Order
> **The pipeline mental model**: Everything in Express is middleware — an ordered chain of functions where each one decides whether to keep the request moving or stop it cold.

**Tier:** Novice  ·  **Lesson handle:** Build a logger and a timer middleware, wire them in a deliberate order, pass data through `req`, then break things on purpose by reordering and by forgetting `next()`.

---

## Intuition

Picture a request as a letter travelling down an assembly line. Each station on the line is a worker (a middleware function). The worker picks up the letter, does something useful — stamps a timestamp, checks a signature, opens the envelope and reads the contents — and then either:

- passes the letter to the next station by calling `next()`, or
- decides the letter stops here and writes a reply back to the sender.

The workers don't communicate by shouting across the room. They leave sticky notes directly on the letter. The next worker down the line peels off whatever note the previous one left and uses it.

Three things follow inescapably from this analogy:

1. **Order is everything.** A worker can only read notes left by workers upstream of them. A logger placed after the business logic never sees what the business logic did.
2. **Forgetting `next()` hangs the request.** The letter just sits on the station. The sender waits forever. There is no timeout built into Express itself.
3. **Multiple middlewares can cooperate without knowing about each other**, as long as they agree on which sticky note fields to use — that is, which properties they attach to `req`.

This is the whole middleware model. Everything else is an application of these three points.

---

## What's actually happening

### The function signature

A middleware function has exactly this shape:

```js
function myMiddleware(req, res, next) {
  // do something
  next(); // or res.send(...) to end the pipeline
}
```

`req` and `res` are the same objects Express created when the HTTP connection arrived. They persist across the entire pipeline for a given request — mutations you make to `req` in one middleware are visible in every subsequent middleware for that same request. That is how the sticky-note trick works.

`next` is a function Express gives you. Calling it with no arguments means "I am done; hand control to the next registered middleware." Calling it with an argument — `next(err)` — means "something went wrong; skip to the nearest error handler." (Error handlers are covered in L06.)

### Registration is linear

Express builds an internal stack as you call `app.use()` and `app.get()` (or any HTTP-method shorthand). When a request arrives, Express walks that stack from top to bottom, testing each entry to see whether its path pattern matches the incoming URL. The first match that does not skip itself (i.e., the first middleware whose path prefix fits) gets control. When it calls `next()`, Express continues the walk from where it left off.

```
app.use(A)       ← registered first; runs first
app.use(B)       ← registered second; runs second (if A calls next)
app.get('/x', C) ← only runs if path is /x and A and B both called next
```

The stack is a snapshot of the order in which you wrote `app.use` and `app.get` calls in your source file. There is no magic reordering. This is deliberately simple.

### Where middleware lives

Express recognises three attachment points:

| Level | How you register it | Scope |
|---|---|---|
| **Application-level** | `app.use(fn)` | Every request that reaches the app |
| **Router-level** | `router.use(fn)` | Every request that goes through that router |
| **Route-level** | `app.get('/path', fn1, fn2, handler)` | Only requests to that exact route |

Route-level middleware is passed as additional arguments to the route definition, before the final handler. This makes it easy to apply auth or validation to specific endpoints without a global `if` branch.

### Mounting a router

A Router is a mini-app. You can attach its own middleware chain to it, then mount it onto the parent app at a prefix:

```js
const router = express.Router();
router.use(routerScopedLogger);
router.get('/', listItems);
app.use('/items', router);
```

Requests to `/items` and `/items/42` flow through `routerScopedLogger` before reaching the router's route handlers, but requests to `/users` never touch it. This scoping is what lets you grow a codebase without turning `app.js` into a wall of middleware.

### Short-circuiting

A middleware ends the pipeline by sending a response — `res.send()`, `res.json()`, `res.redirect()`, etc. — without calling `next()`. This is called short-circuiting. It is the correct pattern for an auth guard:

```js
function requireAuth(req, res, next) {
  if (!req.headers.authorization) {
    res.status(401).json({ error: 'Unauthorized' });
    return; // do NOT call next() — the response is done
  }
  next();
}
```

Notice the explicit `return` after sending the response. Without it, the function continues executing. If the next line calls `next()`, you have a double-invocation: the response is already sent, and now Express tries to hand control to the next middleware, which will likely try to send another response. Node will throw a "headers already sent" error. The `return` is not optional.

```mermaid
flowchart TD
    A["Request arrives"] --> B["requireAuth middleware"]
    B --> C{"Authorization header present?"}
    C -->|"No"| D["res.status(401).json(...)<br/>then return — next() never called"]
    C -->|"Yes"| E["next()"]
    E --> F["Route handler runs"]
    D --> G["Pipeline stops here"]
    F --> H["Response sent"]
```
*Short-circuiting ends the pipeline by sending a response instead of calling `next()`.*

---

## The workflow (copy this)

Do these steps in order. Each builds on the last.

**1. Scaffold the project.**

```
mkdir express-middleware-demo
cd express-middleware-demo
npm init -y
npm install express
touch app.js
```

**2. Write the request-logger middleware.**

Add this to `app.js`. A logger should run before everything else, so it records every request regardless of what happens next.

```js
const express = require('express');
const app = express();

// --- Middleware 1: Logger ---
// Logs the method and path of every incoming request.
// Must call next() or nothing else will ever run.
function requestLogger(req, res, next) {
  console.log(`[LOG]  ${req.method} ${req.path}`);
  next();
}
```

**3. Write the request-timer middleware.**

The timer needs to know when the request arrived. It records a start time on `req`, then listens for the response's `finish` event to calculate elapsed time. It cannot calculate elapsed time at the moment it first runs — the response hasn't been sent yet.

```js
// --- Middleware 2: Timer ---
// Attaches req.startTime, then logs elapsed ms when the response finishes.
function requestTimer(req, res, next) {
  req.startTime = Date.now(); // attach data for downstream handlers

  res.on('finish', () => {
    const elapsed = Date.now() - req.startTime;
    console.log(`[TIME] ${req.method} ${req.path} → ${res.statusCode} (${elapsed}ms)`);
  });

  next(); // must call next — the timer itself does not end the request
}
```

The `res.on('finish', ...)` pattern is the standard way to measure response time in Express. The `finish` event fires once the response has been fully handed off to the OS networking stack.

**4. Write a route handler that consumes `req.startTime`.**

```js
// --- Route: GET /hello ---
app.get('/hello', (req, res) => {
  // req.startTime was attached by requestTimer upstream
  const waited = Date.now() - req.startTime;
  res.json({
    message: 'Hello!',
    startTime: req.startTime,
    msSinceStart: waited,
  });
});
```

This demonstrates that `req.startTime` is readable in the route handler because the timer middleware ran first and attached it to the shared `req` object.

**5. Register middleware in the correct order, then start the server.**

```js
// Registration order = execution order.
// Logger and timer run before any route.
app.use(requestLogger);
app.use(requestTimer);

// Route registered after middleware, so the pipeline is:
//   requestLogger → requestTimer → route handler
app.get('/hello', (req, res) => {
  const waited = Date.now() - req.startTime;
  res.json({
    message: 'Hello!',
    startTime: req.startTime,
    msSinceStart: waited,
  });
});

app.listen(3000, () => console.log('Listening on http://localhost:3000'));
```

**6. Run it and observe the output.**

```
node app.js
```

In another terminal:

```
curl http://localhost:3000/hello
```

Expected console output (order matters — both lines should appear):

```
[LOG]  GET /hello
[TIME] GET /hello → 200 (2ms)
```

Expected JSON response body:

```json
{
  "message": "Hello!",
  "startTime": 1718227200123,
  "msSinceStart": 1
}
```

**7. Break it deliberately — experiment A: swap the middleware order.**

Move `app.use(requestTimer)` before `app.use(requestLogger)`:

```js
app.use(requestTimer);   // now runs first
app.use(requestLogger);  // now runs second
```

Re-run and hit `/hello`. The behaviour is almost identical — both still run — because neither depends on the other. But now try moving the logger *after* the route:

```js
app.use(requestTimer);
app.get('/hello', ...);  // route is here
app.use(requestLogger);  // logger registered AFTER the route
```

Hit `/hello`. The `[LOG]` line never appears. The route handler ends the request before the logger ever gets control. This is the order-matters lesson made visceral.

Restore the correct order before the next experiment.

**8. Break it deliberately — experiment B: forget `next()` in the timer.**

Comment out the `next()` call inside `requestTimer`:

```js
function requestTimer(req, res, next) {
  req.startTime = Date.now();
  res.on('finish', () => { /* ... */ });
  // next(); ← commented out
}
```

Hit `/hello`. The browser or curl hangs indefinitely. The terminal shows `[LOG]` from the logger (which did call `next()`), but nothing else. The timer swallowed the request. Uncomment `next()` to fix it.

**9. Add a router-scoped middleware to see scoping in action.**

```js
const itemsRouter = express.Router();

// This logger only runs for /items routes
itemsRouter.use((req, res, next) => {
  console.log(`[ITEMS] handling ${req.path}`);
  next();
});

itemsRouter.get('/', (req, res) => res.json({ items: [] }));
itemsRouter.get('/:id', (req, res) => res.json({ id: req.params.id }));

app.use('/items', itemsRouter);
```

Hit `/items` and `/items/42`. The `[ITEMS]` log appears. Hit `/hello`. It does not appear. The router-level middleware is scoped to its mount point.

---

## Produce the artifact

Here is the complete `app.js` with every experiment baked in but clearly delineated. Copy it, run it, and work through the experiments described above.

```js
// app.js — Express Middleware Model Demo
// Run: node app.js
// Test: curl http://localhost:3000/hello
//       curl http://localhost:3000/items
//       curl http://localhost:3000/items/42

const express = require('express');
const app = express();

// ─── Application-level middleware ───────────────────────────────────────────

function requestLogger(req, res, next) {
  console.log(`[LOG]  ${req.method} ${req.path}`);
  next(); // pass control to the next middleware
}

function requestTimer(req, res, next) {
  req.startTime = Date.now(); // attach data to req for downstream use

  res.on('finish', () => {
    const elapsed = Date.now() - req.startTime;
    console.log(`[TIME] ${req.method} ${req.path} → ${res.statusCode} (${elapsed}ms)`);
  });

  next(); // this MUST be called — the timer does not end the request
}

// Order of registration = order of execution.
// Swap these two lines and re-run to observe that order does not matter here.
// Move either one below the routes and observe that it stops seeing route responses.
app.use(requestLogger);
app.use(requestTimer);

// ─── Application-level route ─────────────────────────────────────────────────

app.get('/hello', (req, res) => {
  // req.startTime was set by requestTimer, which ran before us
  const waited = Date.now() - req.startTime;
  res.json({
    message: 'Hello!',
    startTime: req.startTime,
    msSinceStart: waited,
  });
});

// ─── Router with router-level middleware ─────────────────────────────────────

const itemsRouter = express.Router();

// Only runs for requests routed to /items
itemsRouter.use((req, res, next) => {
  console.log(`[ITEMS] scoped middleware, path segment: ${req.path}`);
  next();
});

itemsRouter.get('/', (req, res) => {
  res.json({ items: ['apple', 'banana', 'cherry'] });
});

itemsRouter.get('/:id', (req, res) => {
  res.json({ id: req.params.id, startTime: req.startTime }); // startTime from app-level timer
});

app.use('/items', itemsRouter);

// ─── Catch-all for unmatched routes ──────────────────────────────────────────

app.use((req, res) => {
  res.status(404).json({ error: 'Not found' });
});

// ─── Boot ─────────────────────────────────────────────────────────────────────

app.listen(3000, () => {
  console.log('Listening on http://localhost:3000');
  console.log('Try: curl http://localhost:3000/hello');
  console.log('Try: curl http://localhost:3000/items');
  console.log('Try: curl http://localhost:3000/items/42');
});
```

Run through these verifications before moving on:

- [ ] `curl /hello` returns JSON with `startTime` and `msSinceStart` populated.
- [ ] Console shows `[LOG]` before `[TIME]` for every request.
- [ ] `curl /items/42` shows `[ITEMS]` in the console but `curl /hello` does not.
- [ ] Commenting out `next()` in `requestTimer` causes `curl /hello` to hang.
- [ ] Moving `app.use(requestLogger)` to after the `/hello` route causes `[LOG]` to disappear for `/hello` requests.
- [ ] `curl /nonexistent` returns `{"error":"Not found"}` with status 404.

---

## Pitfalls

### Pitfall 1: Forgetting `next()` and wondering why the request hangs

**Symptom:** The browser spins forever. The server logs show the middleware ran but nothing after it did.

**Cause:** A middleware that neither calls `next()` nor sends a response has consumed the request with no way out.

**Fix:** Every middleware must do exactly one of two things before it returns: call `next()` or send a response. There is no third option.

```js
// Wrong — neither sends nor continues
function broken(req, res, next) {
  console.log('I ran!');
  // oops, nothing here
}

// Right — always continues (or ends the response)
function fixed(req, res, next) {
  console.log('I ran!');
  next();
}
```

### Pitfall 2: Calling `next()` after sending a response

**Symptom:** Node prints `Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent to the client`.

**Cause:** You sent a response (`res.json(...)`) and then kept executing, hitting a `next()` or another `res.send()`.

**Fix:** Always `return` immediately after sending a response.

```js
// Wrong
function guard(req, res, next) {
  if (!req.headers.authorization) {
    res.status(401).json({ error: 'Unauthorized' });
    // execution continues! next() below will be called anyway
  }
  next();
}

// Right
function guard(req, res, next) {
  if (!req.headers.authorization) {
    res.status(401).json({ error: 'Unauthorized' });
    return; // stop here
  }
  next();
}
```

### Pitfall 3: Registering middleware after routes and expecting it to run for those routes

**Symptom:** Your middleware never runs, or only runs for some routes.

**Cause:** Express walks the stack top-to-bottom. If a route handler is registered before a middleware and that route handler sends a response without calling `next()`, the middleware never sees those requests.

**Fix:** Register global middleware (logging, timing, body parsing, auth) before the routes that depend on them.

```js
// Wrong — logger comes after the route it should log
app.get('/hello', handler);
app.use(requestLogger); // never runs for /hello

// Right
app.use(requestLogger);
app.get('/hello', handler);
```

### Pitfall 4: Mutating `req` with a property name that collides with Express internals

**Symptom:** Subtle bugs where a property seems to have the wrong value, or Express behaves unexpectedly.

**Cause:** Express already uses many `req` properties (`req.path`, `req.method`, `req.params`, `req.query`, `req.body`, `req.headers`, etc.). If you attach a property with the same name, you shadow the original.

**Fix:** Use a unique namespace for your own properties. A common convention is a prefix or an object:

```js
// Risky — 'body' and 'user' are already used by express/passport
req.body = myThing;
req.user = myThing;

// Safer for custom data
req.app.locals.something = ...; // for app-wide data, not request-scoped
req.context = { startTime: Date.now(), requestId: uuid() }; // grouped under a namespace
```

For `startTime` in this lesson it is fine because Express does not define `req.startTime`. But in general, prefer a namespace object on `req` for anything you invent.

### Pitfall 5: Thinking route handlers are different from middleware

**Symptom:** Conceptual confusion about what `app.get('/hello', handler)` actually is.

**Cause:** Route handlers feel special because they end the request, but they are just middleware functions that happen to always (or usually) send a response instead of calling `next()`.

**Fix:** Internalise that a route handler is `(req, res, next) => { ... }` — the same signature. It can call `next()` if it wants. You can chain multiple handlers on one route:

```js
app.get('/hello', validateInput, checkCache, fetchAndRespond);
```

Each of those three functions is a middleware. They run left-to-right. The first one that sends a response wins; the others are short-circuited.

### Pitfall 6: Relying on `req.startTime` without knowing whether the timer middleware is registered

**Symptom:** `req.startTime` is `undefined` in a handler; `Date.now() - req.startTime` gives `NaN`.

**Cause:** You added a route but forgot to register the timer middleware above it, or you moved the route above `app.use(requestTimer)`.

**Fix:** If a piece of data on `req` is required by a handler, make the middleware that produces it a hard dependency — either register it globally before all routes, or include it as an inline middleware argument on the specific route:

```js
// Inline route-level middleware — explicit dependency, no guessing
app.get('/hello', requestTimer, (req, res) => {
  res.json({ msSinceStart: Date.now() - req.startTime });
});
```

---

## Terms used

**Middleware**
Any function with the signature `(req, res, next)` registered with Express. This includes loggers, auth guards, body parsers, and route handlers. Everything in Express is middleware.

**Pipeline**
The ordered sequence of middleware functions that a given request flows through. Express walks the pipeline top-to-bottom, passing control from one function to the next via `next()`.

**`next()`**
The third argument to a middleware function. Calling it with no arguments advances the request to the next middleware in the pipeline. Calling it with an argument (e.g., `next(err)`) routes to the nearest error-handling middleware.

**Short-circuiting**
When a middleware sends a response and does not call `next()`, stopping the pipeline at that point. Used intentionally in auth guards, rate limiters, and anywhere you need to stop a request from reaching its intended handler.

**Application-level middleware**
Middleware registered on the `app` object with `app.use()` or an HTTP-method shorthand. Runs for every matching request that reaches the app.

**Router-level middleware**
Middleware registered on an `express.Router()` instance. Scoped to requests routed through that router.

**Route-level middleware**
Middleware passed as arguments in a route definition (`app.get('/path', mw1, mw2, handler)`). Runs only for that specific route.

**`req` (request object)**
The first argument to every middleware. Represents the incoming HTTP request. Persists across the entire pipeline for a given request; properties attached in one middleware are readable in all downstream middleware.

**`res` (response object)**
The second argument to every middleware. Represents the outgoing HTTP response. You can call response methods (`res.json()`, `res.send()`, `res.status()`) on it exactly once per request.

**`res.on('finish', ...)`**
An event listener that fires when the response has been fully handed off to the OS networking layer. The standard pattern for measuring response time, because you cannot know elapsed time at the moment a middleware first runs.

**Registration order**
The sequence in which `app.use()` and route-definition calls appear in your source file. Express respects this order exactly when building the pipeline stack.

**Mounting**
Attaching a Router to an app (or to another Router) at a specific path prefix using `app.use('/prefix', router)`. Requests with URLs starting with that prefix flow into the router.

---

## Going deeper

The middleware model you have built here is the foundation for every concept that follows in this curriculum.

**Immediate next step — L04, The Request/Response Lifecycle:** Now that you understand the pipeline, the next lesson goes one level deeper into what `req` and `res` actually are — streams with an explicit write order (set headers, set status, send body, done). You will see why you can send a response exactly once, what happens when you try to send twice, and how to make the lifecycle visible so that "headers already sent" bugs become predictable rather than mysterious.

**For further exploration now:**

- Read the [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) to see the official taxonomy and more examples of path-scoped `app.use('/path', fn)`.
- Try writing a middleware that sets a unique `req.requestId` using a simple counter or a UUID library, then include that ID in every log line from the logger. This is how production request tracing works.
- Try writing a middleware that reads an `X-Request-Start` header (sent by some load balancers) and falls back to `Date.now()` for `req.startTime`. This makes your timer accurate even when the load balancer is the one accepting the TCP connection.
- Look up how popular npm packages like `morgan` (HTTP logging) and `response-time` implement the same patterns you just built by hand. Reading their source is instructive.
