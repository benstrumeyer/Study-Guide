# Error-Handling Middleware
> **Four arguments changes everything**: the arity of your middleware signature is what tells Express to route errors — not success — to that function.

**Tier:** Intermediate  ·  **Lesson handle:** Implement a single centralized error-handling middleware that catches both a thrown synchronous error and a rejected async error (forwarded via `next`), maps them to appropriate status codes, and returns a consistent JSON error shape without leaking internals.

---

## Intuition

Imagine a large hospital with dozens of departments. When something goes wrong — a supply runs out, a machine fails, a procedure has an unexpected complication — those departments don't each invent their own protocol for handling the crisis. Instead, they escalate through a defined chain and ultimately reach an emergency response team that knows exactly what to do: triage the severity, decide the response, communicate with the right people, and keep sensitive details internal.

Express error handling works the same way. Your route handlers are the departments: they focus on the happy path, doing their job, and when something breaks they escalate — by calling `next(err)` — rather than dealing with the crisis themselves. A single error-handling middleware at the end of the chain is the emergency response team. It receives every escalation, decides what kind of response to send, and ensures the client never sees a raw stack trace or an internal database error message.

The key insight that makes this work is deceptively simple: Express uses the number of arguments your middleware declares — its "arity" — to decide whether it's a normal middleware or an error handler. A normal middleware has the signature `(req, res, next)`. An error handler has the signature `(err, req, res, next)`. Same machinery, completely different routing behavior. Four arguments puts you on the error track. Three puts you on the normal track. Express inspects this at registration time, not at call time.

Once you internalize that distinction, you understand the entire error system. Everything else is consequences of that one rule.

---

## What's Actually Happening

### The four-argument signature

When you call `app.use(fn)`, Express looks at how many parameters `fn` declares. It does this by reading `fn.length` — a standard JavaScript property that tells you how many named parameters a function has in its definition.

```js
function normal(req, res, next) {}
console.log(normal.length); // 3

function errorHandler(err, req, res, next) {}
console.log(errorHandler.length); // 4
```

Express stores these two types of middleware in the same internal stack, but when routing an error it skips all middleware with `length !== 4`. When routing a normal request it skips all middleware with `length === 4`. They live in the same chain; they're just invisible to each other during normal operation.

This means your error handler **must** declare all four parameters, even if you don't use `next`. If you drop it:

```js
// BROKEN — length is 3, Express treats this as normal middleware
app.use((err, req, res) => {
  res.status(500).json({ error: err.message });
});
```

Express will never call this as an error handler. The error will fall through the stack silently, and Express's built-in default error handler will send an HTML error response (or an empty one in production). This is one of the most common and confusing bugs in Express apps.

### How errors enter the error track

There are two ways an error gets onto the error track:

**1. Calling `next(err)` with a non-falsy argument.**

Any middleware or route handler can call `next(err)` to hand an error to the next error-handling middleware in the stack. When `next` receives an argument that isn't `'route'` or `'router'` (two special string tokens Express reserves), it treats the argument as an error and skips all normal middleware until it finds a four-argument handler.

```js
app.get('/users/:id', (req, res, next) => {
  const user = db.find(req.params.id);
  if (!user) {
    const err = new Error('User not found');
    err.status = 404;
    return next(err); // error track from here
  }
  res.json(user);
});
```

**2. A synchronous throw inside a route handler or synchronous middleware.**

Express wraps synchronous middleware in a try/catch internally. If your code throws synchronously, Express catches it and routes it to the error track automatically.

```js
app.get('/boom', (req, res) => {
  throw new Error('Something blew up'); // Express catches this
});
```

**3. Async errors — the trap.**

Express does NOT automatically catch rejected promises or errors thrown inside `async` functions. This is the most important gotcha in Express error handling, and it trips up nearly every developer at some point.

```js
// THIS DOES NOT WORK — the rejection is unhandled
app.get('/async-boom', async (req, res) => {
  const data = await fetchSomething(); // if this rejects, Express never knows
  res.json(data);
});
```

When `fetchSomething()` rejects, the rejection propagates into the microtask queue as an unhandled promise rejection. Express's try/catch — which only catches synchronous throws — never sees it. The request hangs until the client times out, and Node may emit an `UnhandledPromiseRejectionWarning` (or in newer Node versions, may crash the process).

The fix is to explicitly forward the error:

```js
app.get('/async-boom', async (req, res, next) => {
  try {
    const data = await fetchSomething();
    res.json(data);
  } catch (err) {
    next(err); // manually forward to error track
  }
});
```

Or using a wrapper utility (see Pitfalls section for a cleaner pattern).

**Note:** Express 5, when it becomes stable, handles promise rejections automatically. If you're on Express 5, verify the current docs — you may not need to forward manually. But Express 4 (still dominant as of this writing) requires explicit forwarding.

```mermaid
flowchart TD
    A["Something goes wrong"] --> B{"How does it happen?"}
    B -->|"Sync throw in handler"| C["Express catches it automatically"]
    B -->|"next(err) called explicitly"| D["Forwarded to the error track"]
    B -->|"Async rejection, not awaited/caught"| E["Unhandled — request hangs<br/>(Express 4 never sees it)"]
    C --> F["Error-handling middleware<br/>(err, req, res, next)"]
    D --> F
    E -.->|"only reaches F if manually<br/>forwarded via try/catch + next(err)"| F
```
*Only two of the three paths reach the centralized error handler automatically — async rejections must be forwarded by hand.*

### The error handler placement

Your error-handling middleware must be registered **after** all your routes and normal middleware. Express processes the stack top-to-bottom. If you register the error handler before your routes, it sits above them in the stack and will never receive errors from routes registered after it.

```js
app.use(bodyParser.json());

app.get('/users', usersRouter);
app.get('/posts', postsRouter);

// Error handler must come last
app.use(errorHandler);
```

You can have multiple error handlers registered in sequence. Express passes the error through them in order, just like normal middleware. This lets you have specialized handlers (e.g., one for database errors, one for validation errors) before a catch-all. Each specialized handler calls `next(err)` if it doesn't handle the error, forwarding it to the next one.

### Operational errors vs. programmer errors

A useful distinction when building your error handler:

**Operational errors** are expected failure modes — things that happen in the normal course of operation even in a healthy system. A user requests a resource that doesn't exist (404). Input fails validation (400). A third-party API returns an error (502). These are errors you anticipated, and your error handler should map them to meaningful, specific status codes with a message the client can act on.

**Programmer errors** are bugs — things that should never happen in a correct program. Accessing a property of `undefined`. Calling a function that doesn't exist. Forgetting to await a promise. These are unexpected and indicate a defect in the code. Your error handler should catch these and return a generic 500 response — you don't want to expose the internal details of a bug to a client.

The practical way to distinguish them: attach a `status` property to errors you create deliberately.

```js
const err = new Error('Resource not found');
err.status = 404;
next(err);
```

In your error handler, check for `err.status`. If it exists, treat it as operational and use it directly. If it doesn't, treat it as a programmer error and return 500 with a generic message.

### Not leaking internals

Your error handler should never send raw stack traces or internal database errors to the client. Stack traces reveal your file structure, library names, and potentially exploitable implementation details. Database error messages can reveal schema names, query structure, or even data values.

The discipline: separate the **log** from the **response**. Log the full error (including stack trace) to your server logs or error-tracking service. Send the client only a sanitized message — either the human-readable message you attached to an operational error, or a generic "internal server error" string for programmer errors.

```js
function errorHandler(err, req, res, next) {
  // log everything
  console.error(err);

  // send nothing sensitive
  const status = err.status || 500;
  const message = err.status ? err.message : 'Internal server error';

  res.status(status).json({ error: message });
}
```

### Consistent error shape

Every error response from your API should have the same JSON structure. Consistency matters because your clients — whether that's frontend JavaScript, a mobile app, or another service — will be parsing these responses. If sometimes you return `{ error: '...' }` and sometimes `{ message: '...' }` and sometimes just a string, every client has to handle all the variations.

Pick a shape and stick to it everywhere:

```json
{
  "error": {
    "message": "User not found",
    "code": "NOT_FOUND"
  }
}
```

Or simpler:

```json
{
  "error": "User not found"
}
```

The shape is up to you — just make it consistent and document it.

---

## The Workflow (copy this)

This is the procedure for adding a centralized error-handling system to an Express app. Work through each step.

**1. Create a custom error class (optional but recommended).**

Create `errors/AppError.js`. This gives you a structured way to attach status codes to errors you create deliberately.

```js
// errors/AppError.js
class AppError extends Error {
  constructor(message, status) {
    super(message);
    this.name = 'AppError';
    this.status = status;
  }
}

module.exports = AppError;
```

**2. Throw or forward errors from your routes.**

In route handlers, use `throw` for synchronous errors (Express catches these) or `next(err)` for both synchronous and async:

```js
const AppError = require('./errors/AppError');

// Synchronous — Express catches the throw automatically
app.get('/sync-error', (req, res) => {
  throw new AppError('Something broke synchronously', 400);
});

// Async — you must forward with next(err)
app.get('/async-error', async (req, res, next) => {
  try {
    await someAsyncOperation();
    res.json({ ok: true });
  } catch (err) {
    next(err);
  }
});
```

**3. Add a 404 catch-all route before the error handler.**

Any request that falls through all your routes without matching should get a 404, not a silent hang. Register a normal middleware after all your routes to create a 404 error and pass it forward:

```js
// After all routes, before the error handler
app.use((req, res, next) => {
  const err = new AppError(`Route not found: ${req.method} ${req.path}`, 404);
  next(err);
});
```

**4. Register the error-handling middleware last.**

Create `middleware/errorHandler.js`:

```js
// middleware/errorHandler.js
function errorHandler(err, req, res, next) {
  // Log the full error for debugging/monitoring
  console.error(`[${new Date().toISOString()}] ERROR:`, err);

  // Determine status and message
  const status = err.status || 500;
  const message = err.status
    ? err.message            // operational: safe to expose
    : 'Internal server error'; // programmer error: hide internals

  res.status(status).json({ error: message });
}

module.exports = errorHandler;
```

Register it at the bottom of your `app.js`, after routes and after the 404 catch-all:

```js
const errorHandler = require('./middleware/errorHandler');

// ... all your routes ...

// 404 catch-all
app.use((req, res, next) => {
  next(new AppError('Not found', 404));
});

// Error handler — must be last
app.use(errorHandler);
```

**5. Test all three paths: sync throw, async forward, and 404.**

Use curl or a tool like Postman:

```bash
# Sync error
curl http://localhost:3000/sync-error
# → {"error":"Something broke synchronously"}  status 400

# Async error
curl http://localhost:3000/async-error
# → {"error":"Internal server error"}  status 500  (or whatever your async op throws)

# 404
curl http://localhost:3000/does-not-exist
# → {"error":"Not found"}  status 404
```

Verify the response shape is identical across all three. Verify that no stack trace appears in the response body (only in your server logs).

---

## Produce the Artifact

Build a self-contained Express app that demonstrates all three failure modes being funneled into one consistent error handler. This is your proof that the system works.

```
project/
  errors/
    AppError.js
  middleware/
    errorHandler.js
  routes/
    demo.js
  app.js
  server.js
```

**`errors/AppError.js`**

```js
class AppError extends Error {
  constructor(message, status) {
    super(message);
    this.name = 'AppError';
    this.status = status;
  }
}

module.exports = AppError;
```

**`middleware/errorHandler.js`**

```js
function errorHandler(err, req, res, next) {
  console.error(`[ERROR] ${err.stack || err.message}`);

  const status = err.status || 500;
  const message = err.status ? err.message : 'Internal server error';

  res.status(status).json({ error: message });
}

module.exports = errorHandler;
```

**`routes/demo.js`**

```js
const express = require('express');
const router = express.Router();
const AppError = require('../errors/AppError');

// Route 1: Synchronous throw
// Express catches this automatically because it's a synchronous throw.
router.get('/sync-error', (req, res) => {
  throw new AppError('Intentional sync error', 400);
});

// Route 2: Async error forwarded via next(err)
// Must be forwarded manually — Express does NOT catch async rejections in v4.
router.get('/async-error', async (req, res, next) => {
  try {
    await Promise.reject(new Error('Async operation failed'));
  } catch (err) {
    // Wrap it so we control the status
    next(new AppError('Async operation failed', 502));
  }
});

// Route 3: Happy path — proves non-error routes still work
router.get('/ok', (req, res) => {
  res.json({ message: 'Everything is fine' });
});

// Route 4: Simulates a programmer error (unintended, no status attached)
// The error handler should return 500 with a generic message.
router.get('/programmer-error', (req, res) => {
  const obj = null;
  // Accessing a property on null throws a TypeError — a programmer error
  res.json({ value: obj.property });
});

module.exports = router;
```

**`app.js`**

```js
const express = require('express');
const demoRouter = require('./routes/demo');
const errorHandler = require('./middleware/errorHandler');
const AppError = require('./errors/AppError');

const app = express();

app.use(express.json());

// Mount routes
app.use('/demo', demoRouter);

// 404 catch-all — must come after all routes
app.use((req, res, next) => {
  next(new AppError(`Route not found: ${req.method} ${req.path}`, 404));
});

// Centralized error handler — must be last
app.use(errorHandler);

module.exports = app;
```

**`server.js`**

```js
const app = require('./app');

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server listening on port ${PORT}`);
});
```

**Verification checklist:**

Run the server (`node server.js`) and test each endpoint. Every response must have the shape `{ "error": "..." }` and nothing else in the body.

| Endpoint | Expected status | Expected body |
|---|---|---|
| `GET /demo/ok` | 200 | `{"message":"Everything is fine"}` |
| `GET /demo/sync-error` | 400 | `{"error":"Intentional sync error"}` |
| `GET /demo/async-error` | 502 | `{"error":"Async operation failed"}` |
| `GET /demo/programmer-error` | 500 | `{"error":"Internal server error"}` |
| `GET /anything-else` | 404 | `{"error":"Route not found: GET /anything-else"}` |

For the programmer error route, confirm that the stack trace appears in your server terminal logs but NOT in the HTTP response body. That's the leak-prevention working.

---

## Pitfalls

### Pitfall 1: Dropping `next` from the error handler signature

```js
// BROKEN — length is 3
app.use((err, req, res) => {
  res.status(500).json({ error: err.message });
});
```

Express checks `fn.length`. Three parameters means normal middleware. This function will never receive errors. You'll get Express's default error handler instead (which may send HTML or an empty response).

**Fix:** Always declare all four parameters, even if you don't use `next`.

```js
// CORRECT — length is 4
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

### Pitfall 2: Forgetting to forward async errors

```js
// BROKEN in Express 4
app.get('/data', async (req, res) => {
  const data = await db.query('SELECT ...');  // if this rejects, request hangs
  res.json(data);
});
```

If the promise rejects, Express never knows. The request hangs, and you may see `UnhandledPromiseRejectionWarning` in your logs.

**Fix:** Wrap async route handlers in try/catch and call `next(err)`.

```js
app.get('/data', async (req, res, next) => {
  try {
    const data = await db.query('SELECT ...');
    res.json(data);
  } catch (err) {
    next(err);
  }
});
```

**Alternatively**, write a wrapper utility to avoid repetitive try/catch boilerplate:

```js
// utils/asyncHandler.js
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

module.exports = asyncHandler;

// Usage
const asyncHandler = require('./utils/asyncHandler');

app.get('/data', asyncHandler(async (req, res) => {
  const data = await db.query('SELECT ...');
  res.json(data);
  // Any rejection is automatically caught and passed to next(err)
}));
```

This pattern eliminates the try/catch from every async route. The wrapper catches the rejection and calls `next` with the error. It's a clean, idiomatic Express pattern.

### Pitfall 3: Registering the error handler before routes

```js
app.use(errorHandler); // WRONG POSITION

app.get('/users', usersHandler);
app.get('/posts', postsHandler);
```

Express processes middleware top-to-bottom. An error handler registered before routes can never receive errors thrown by those routes — the routes haven't been registered yet when Express builds the chain.

**Fix:** Always register the error handler after all routes and normal middleware.

```js
app.get('/users', usersHandler);
app.get('/posts', postsHandler);

app.use(errorHandler); // CORRECT: last in the chain
```

### Pitfall 4: Sending two responses

```js
app.get('/users/:id', (req, res, next) => {
  const user = db.find(req.params.id);
  if (!user) {
    res.status(404).json({ error: 'Not found' }); // sends a response
    next(new Error('Not found')); // also tries to send via error handler
  }
  res.json(user);
});
```

This sends two responses: one directly, one via the error handler. Node will throw a "headers already sent" error.

**Fix:** Use `return` after sending a response or calling `next`.

```js
app.get('/users/:id', (req, res, next) => {
  const user = db.find(req.params.id);
  if (!user) {
    return next(new AppError('Not found', 404)); // return stops execution
  }
  res.json(user);
});
```

### Pitfall 5: Leaking stack traces in production

```js
app.use((err, req, res, next) => {
  res.status(500).json({
    error: err.message,
    stack: err.stack // NEVER do this in production
  });
});
```

Stack traces expose file paths, library names, and line numbers. A malicious actor can use this to understand your system and craft targeted attacks.

**Fix:** Only include stack traces in development mode, never in production.

```js
app.use((err, req, res, next) => {
  console.error(err.stack); // always log server-side

  const status = err.status || 500;
  const body = { error: err.status ? err.message : 'Internal server error' };

  if (process.env.NODE_ENV === 'development') {
    body.stack = err.stack; // only in dev, never in prod
  }

  res.status(status).json(body);
});
```

### Pitfall 6: Calling `next(err)` inside the error handler accidentally enters a loop

If you call `next(err)` inside your error handler, Express will look for the next error handler in the chain. If there isn't one, the default handler takes over. If you accidentally do this in a loop (error handler calls next(err) which finds the same error handler again), you'll get infinite recursion.

**Fix:** Only call `next(err)` in an error handler if you genuinely want to pass the error to a downstream error handler. In a catch-all error handler, always terminate by sending a response.

### Pitfall 7: Arrow functions and `.length`

Arrow functions without explicit parameter lists in some transpilation or minification pipelines can have their `.length` altered. This is a rare issue, but if you're running a heavily transpiled or minified build and your error handler stops working, check that `yourErrorHandler.length === 4` at runtime.

**Fix:** Use named function declarations or double-check the function length in your startup logs if you suspect transpilation issues.

---

## Terms Used

**Error-handling middleware**: A middleware function with the signature `(err, req, res, next)` — four parameters. Express routes errors to these functions, skipping them during normal request processing.

**`next(err)`**: Calling Express's `next` function with a non-falsy, non-special argument. This signals Express to skip all normal middleware and route handlers and find the next error-handling middleware.

**Arity**: The number of parameters a function declares. JavaScript's `Function.length` property holds this value. Express uses arity to distinguish error handlers (length 4) from normal middleware (length 3 or fewer).

**Operational error**: An expected failure in a running system — invalid input, a missing resource, a downstream service being unavailable. These are anticipated and should produce specific, meaningful error responses.

**Programmer error**: A bug — code that behaves incorrectly due to a defect. Accessing `undefined`, calling non-existent functions, logic mistakes. These should produce generic 500 responses that don't expose internals.

**Unhandled promise rejection**: A Promise that rejects with no `.catch()` or `try/catch await` to handle it. In Express 4, this means the error is never forwarded to Express's error track. In modern Node, unhandled rejections may crash the process.

**Error leaking**: Including sensitive information (stack traces, database error messages, internal paths) in HTTP response bodies. A security risk that exposes implementation details.

**Catch-all 404 middleware**: A normal `(req, res, next)` middleware registered after all routes that creates and forwards a 404 error for any request that fell through all defined routes.

**`asyncHandler` wrapper**: A utility higher-order function that wraps an async route handler and automatically forwards any rejection to `next`, eliminating the need for manual try/catch in every async route.

**`AppError`**: A convention — a custom Error subclass with a `status` property — that distinguishes deliberately created operational errors from unexpected programmer errors by the presence of a status code.

---

## Going Deeper

With centralized error handling established, you've secured the failure paths. The next natural question is: who sent this request, and are they allowed to do what they're asking?

**Study next:**

- **JSON Web Tokens (JWT)**: The stateless token format used in most modern APIs for authentication. Understanding the structure (header, payload, signature) and verification step is prerequisite to L07.
- **HTTP 401 vs 403**: Know the exact semantic difference — 401 means "I don't know who you are," 403 means "I know who you are but you can't do this." Many APIs get this wrong, and L07 builds on the distinction.
- **Express middleware composition**: Review L03 (The Middleware Model) if the idea of auth as "just middleware that sets `req.user`" feels abstract. Auth is the most important application of middleware composition in a real app.

**Bridge to L07 — Auth Patterns: Sessions and Tokens:** Everything you've built in L06 — the centralized error handler, the `AppError` class, the `next(err)` discipline — becomes the foundation of auth middleware. When a JWT is missing or invalid, you call `next(new AppError('Unauthorized', 401))`. When a user lacks permission, you call `next(new AppError('Forbidden', 403))`. Auth is just another middleware that either sets `req.user` and calls `next()`, or calls `next(err)` — and now you know exactly where that error goes.
