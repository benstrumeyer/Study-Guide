# Error Handling and Resource Lifecycle
> **Disciplined failure**: the difference between a service that degrades gracefully and one that leaks memory, lies in its logs, and takes your on-call engineer with it.

**Tier:** Advanced  ·  **Lesson handle:** Add a request-scoped correlation ID via `AsyncLocalStorage` that threads through async calls into every log line, plus an `AbortController`-based timeout that cancels an in-flight operation and cleans up its resources without leaking.

---

## Intuition

Imagine a hospital emergency room. When a patient arrives, they get a wristband with a unique ID. Every doctor, nurse, and lab technician who touches that patient writes that ID on every form. If something goes wrong — a blood test comes back wrong, a medication interacts badly — anyone can pull every record for that patient instantly. The wristband ID is the correlation ID. The patient's wristband is the `AsyncLocalStorage` store.

Now imagine a surgeon who starts an operation and then realizes the patient is crashing. They don't just drop the scalpel and walk out. There's a protocol: close the incision, stabilize the patient, document what happened, hand off cleanly. That protocol is resource cleanup. Without it, you leave open wounds (file handles), running monitors (timers), and unfinished business (sockets) scattered across the system.

The wristband plus the cleanup protocol — that is this lesson. Most Node developers can write async code that works when nothing goes wrong. This lesson teaches you to write code that works *correctly* when things go wrong, which in production is constantly.

---

## What's Actually Happening

### The Error Taxonomy: Operational vs. Programmer Errors

Node's error landscape splits into two categories that demand completely different responses.

**Operational errors** are expected failures at runtime: a database connection times out, a file the user asked for doesn't exist, a downstream API returns 503. These are not bugs. They are conditions your code must anticipate and handle gracefully — log them, return a meaningful response, maybe retry.

**Programmer errors** are bugs in your own code: calling `JSON.parse` on `undefined`, accessing `.length` on `null`, passing the wrong type to a function that expected a string. These should not be caught and swallowed. They should crash the process (or at least the request), because if you catch a programmer error silently, you are now running with corrupted state and you have no idea what is true anymore. The let-it-crash philosophy from Erlang applies here: a supervised restart from a known-clean state is far safer than limping forward with unknown corruption.

The practical test: "Could this happen to a perfectly correct program under realistic conditions?" If yes, it's operational. If no — if it only happens because *you* made a mistake — it's a programmer error.

### Error Subclassing and Error Codes

JavaScript's built-in `Error` class is the foundation, but raw `new Error('something went wrong')` tells the caller nothing machine-readable. You can't `catch` on it by type and you can't distinguish a "not found" from a "permission denied" without parsing the message string, which is brittle.

The right approach: subclass `Error` and add a `code` property.

```js
class AppError extends Error {
  constructor(message, code, { cause } = {}) {
    super(message, { cause }); // ES2022 cause chain
    this.name = this.constructor.name;
    this.code = code;
  }
}

class NotFoundError extends AppError {
  constructor(resource, id) {
    super(`${resource} '${id}' not found`, 'ERR_NOT_FOUND');
    this.resource = resource;
    this.id = id;
  }
}

class TimeoutError extends AppError {
  constructor(operationName) {
    super(`Operation '${operationName}' timed out`, 'ERR_TIMEOUT');
    this.operation = operationName;
  }
}
```

Key points:
- Set `this.name = this.constructor.name` so stack traces print `NotFoundError:` not `Error:`.
- Use `{ cause }` to chain errors — you wrap a low-level error with a high-level one without losing the original stack.
- Codes like `ERR_NOT_FOUND` let callers `switch(err.code)` or map HTTP status codes without string matching.

Node's own built-in errors follow this pattern: `ENOENT`, `ECONNREFUSED`, `ERR_INVALID_ARG_TYPE`. Match that convention in your own code.

### Three Propagation Paths

Node has three distinct channels through which errors travel, and you must handle all three.

**1. Synchronous throw**

The oldest path. A function throws; the caller catches it with `try/catch`. This works fine for synchronous code but is invisible across async boundaries — a throw inside a `setTimeout` callback does not propagate to the `try/catch` that set up the timer.

**2. Promise rejection**

The modern async path. A promise that rejects without a handler eventually triggers the `unhandledRejection` process event. Before Node had this event, unhandled rejections were silently swallowed — a source of many mysterious "nothing happened" bugs. Today Node prints a warning and, depending on your Node version and flags, may crash the process. Check current Node docs for the default behavior; it has evolved over major versions.

The key rule: every promise chain must end in a `.catch()` or be `await`-ed inside a `try/catch`. There is no acceptable "I'll handle it later."

**3. Emitted `'error'` event**

Streams, `EventEmitter`s, and many core APIs emit errors as events rather than throwing or rejecting. If no `'error'` listener is attached when the event fires, Node throws the error synchronously — which will crash your process or surface as an `uncaughtException`. The fix is always the same: attach a `'error'` listener before you start using the emitter.

```js
const stream = fs.createReadStream('/some/file');
stream.on('error', (err) => {
  logger.error({ err }, 'Stream read failed');
  // clean up downstream, respond with error, etc.
});
```

### `unhandledRejection` and `uncaughtException`

These two process-level events are your last line of defense — and also where many developers make their biggest mistake.

```js
process.on('unhandledRejection', (reason, promise) => {
  logger.fatal({ err: reason }, 'Unhandled promise rejection — crashing');
  process.exit(1);
});

process.on('uncaughtException', (err) => {
  logger.fatal({ err }, 'Uncaught exception — crashing');
  process.exit(1);
});
```

The common mistake is to use these handlers to *swallow* errors and keep running:

```js
// DO NOT DO THIS
process.on('uncaughtException', (err) => {
  console.error('Oops:', err);
  // carry on — this is broken
});
```

After an `uncaughtException`, the process is in an unknown state. Promises may be in a corrupted resolution queue. Objects may have partially mutated. The only safe response is to log, flush your log buffer if it's async, and exit. A process manager (systemd, PM2, Kubernetes) will restart you from a clean state.

Think of it this way: `uncaughtException` is not a recovery mechanism. It is a last-chance logger. Treat it accordingly.

### `try/finally` for Resource Cleanup

The `finally` block runs whether the `try` block succeeds or throws. This makes it the correct place to put cleanup code for resources acquired in the `try` block.

```js
let fileHandle;
try {
  fileHandle = await fs.promises.open('/tmp/data.bin', 'r');
  const stats = await fileHandle.stat();
  const buf = Buffer.alloc(stats.size);
  await fileHandle.read(buf, 0, stats.size, 0);
  return processBuffer(buf);
} finally {
  await fileHandle?.close(); // runs even if processBuffer throws
}
```

The `?.` optional chaining handles the case where `open` itself failed before `fileHandle` was assigned. Without the `finally`, a throw in `processBuffer` would leave the file descriptor open forever — until either the process exits or you exhaust your OS file descriptor limit, whichever comes first.

### `AbortController` and `AbortSignal`

`AbortController` is the standard mechanism for cancelling in-flight asynchronous work. Introduced for `fetch` in browsers, it landed in Node's core and is now woven into `fs`, `http`, `child_process`, and most modern Node APIs.

The pattern:

```js
const controller = new AbortController();
const { signal } = controller;

// Later, to cancel:
controller.abort(new TimeoutError('fetchUser'));

// In the callee, check for cancellation:
async function fetchUser(userId, { signal } = {}) {
  signal?.throwIfAborted(); // synchronous check at entry

  const response = await fetch(`https://api.example.com/users/${userId}`, {
    signal, // native fetch understands AbortSignal
  });
  return response.json();
}
```

`signal.throwIfAborted()` throws an `AbortError` (a `DOMException` with `name === 'AbortError'`) if the signal has already been aborted. You can pass a custom reason to `controller.abort(reason)` — that reason becomes the error thrown.

For timeouts specifically, `AbortSignal.timeout(ms)` is a convenient shorthand:

```js
const signal = AbortSignal.timeout(5000); // aborts after 5 seconds, no controller needed
const data = await fetch(url, { signal });
```

### Combining Signals

Sometimes you need an operation to be cancellable *either* by a timeout *or* by explicit user cancellation. `AbortSignal.any()` composes multiple signals into one that aborts when the first of its inputs aborts:

```js
const userController = new AbortController();
const timeoutSignal = AbortSignal.timeout(10_000);
const combined = AbortSignal.any([userController.signal, timeoutSignal]);

// Now cancelling userController OR hitting 10s will abort the operation
const result = await doWork(combined);
```

Verify current Node docs for when `AbortSignal.any()` was stabilized before depending on it in older environments.

### `AsyncLocalStorage` for Request-Scoped Context

This is one of the most underused and most powerful features in Node's core. `AsyncLocalStorage` (part of the `node:async_hooks` module) stores a value that propagates automatically through the entire async call tree rooted at a given entry point — without threading the value through every function signature.

Think of it as a magic backpack. When a request comes in, you put a correlation ID in the backpack. Every async function that runs as a descendant of that request handler can reach into the backpack and read the ID, even if it's ten layers deep in a library that knows nothing about your request context.

```js
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

// One singleton, shared across your whole app
export const requestContext = new AsyncLocalStorage();

// Middleware: establish context at request entry
function contextMiddleware(req, res, next) {
  const correlationId = req.headers['x-correlation-id'] ?? randomUUID();
  requestContext.run({ correlationId }, next);
}

// Logger: reads context without being passed it
function log(level, message, extra = {}) {
  const ctx = requestContext.getStore();
  const entry = {
    level,
    message,
    correlationId: ctx?.correlationId ?? 'no-context',
    timestamp: new Date().toISOString(),
    ...extra,
  };
  process.stdout.write(JSON.stringify(entry) + '\n');
}
```

The magic: `requestContext.run(store, fn)` executes `fn` with `store` as the active store. Every async operation initiated within `fn` — including awaited promises, timers, and I/O callbacks — inherits that store. When you call `requestContext.getStore()` from anywhere inside that tree, you get the same `{ correlationId }` object.

This is implemented via Node's async context tracking (formerly async hooks, now stabilized as `AsyncLocalStorage`). The runtime tracks the "async context" of each callback and restores it when the callback fires. You pay a small performance cost to enable this tracking, but for most I/O-bound services the cost is negligible compared to the observability gain. Measure it in your specific workload if you are concerned.

---

## The Workflow (Copy This)

Here is the complete procedure for adding correlation IDs and abort-based timeouts to a Node HTTP server. Follow it step by step.

**Step 1: Set up the context store**

Create `src/context.js`:

```js
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

export const requestContext = new AsyncLocalStorage();

export function getCurrentContext() {
  return requestContext.getStore() ?? {};
}

export function wrapWithContext(fn, extraContext = {}) {
  const correlationId = randomUUID();
  return () => requestContext.run({ correlationId, ...extraContext }, fn);
}
```

**Step 2: Set up a structured logger that reads from context**

Create `src/logger.js`:

```js
import { getCurrentContext } from './context.js';

function write(level, message, data = {}) {
  const { correlationId } = getCurrentContext();
  process.stdout.write(JSON.stringify({
    level,
    message,
    correlationId: correlationId ?? 'no-context',
    timestamp: new Date().toISOString(),
    ...data,
  }) + '\n');
}

export const logger = {
  info:  (msg, data) => write('info',  msg, data),
  warn:  (msg, data) => write('warn',  msg, data),
  error: (msg, data) => write('error', msg, data),
  fatal: (msg, data) => write('fatal', msg, data),
};
```

**Step 3: Define your error classes**

Create `src/errors.js`:

```js
export class AppError extends Error {
  constructor(message, code, { cause, statusCode = 500 } = {}) {
    super(message, { cause });
    this.name = this.constructor.name;
    this.code = code;
    this.statusCode = statusCode;
  }
}

export class NotFoundError extends AppError {
  constructor(resource, id) {
    super(`${resource} '${id}' not found`, 'ERR_NOT_FOUND', { statusCode: 404 });
    this.resource = resource;
    this.id = id;
  }
}

export class TimeoutError extends AppError {
  constructor(operation) {
    super(`'${operation}' timed out`, 'ERR_TIMEOUT', { statusCode: 504 });
    this.operation = operation;
  }
}

export class UpstreamError extends AppError {
  constructor(message, cause) {
    super(message, 'ERR_UPSTREAM', { cause, statusCode: 502 });
  }
}

export function isAbortError(err) {
  return err?.name === 'AbortError' || err?.code === 'ABORT_ERR';
}
```

**Step 4: Write an `AbortController`-based fetch with timeout**

Create `src/upstream.js`:

```js
import { logger } from './logger.js';
import { TimeoutError, UpstreamError, isAbortError } from './errors.js';

/**
 * Fetch with a timeout. Cleans up the AbortController when done.
 * @param {string} url
 * @param {{ timeoutMs?: number, signal?: AbortSignal }} options
 */
export async function fetchWithTimeout(url, { timeoutMs = 5000, signal: callerSignal } = {}) {
  // Compose caller's signal with our timeout signal
  const timeoutSignal = AbortSignal.timeout(timeoutMs);
  const signal = callerSignal
    ? AbortSignal.any([callerSignal, timeoutSignal])
    : timeoutSignal;

  logger.info('Fetching upstream', { url, timeoutMs });

  let response;
  try {
    response = await fetch(url, { signal });
  } catch (err) {
    if (isAbortError(err)) {
      // Distinguish timeout from explicit cancel
      if (timeoutSignal.aborted) {
        throw new TimeoutError(`fetch(${url})`);
      }
      // Caller cancelled — rethrow as-is; let caller handle it
      throw err;
    }
    throw new UpstreamError(`Upstream fetch failed: ${err.message}`, err);
  }

  if (!response.ok) {
    throw new UpstreamError(
      `Upstream returned ${response.status} for ${url}`,
    );
  }

  return response.json();
}
```

**Step 5: Write the request handler with context middleware**

Create `src/server.js`:

```js
import http from 'node:http';
import { randomUUID } from 'node:crypto';
import { requestContext } from './context.js';
import { logger } from './logger.js';
import { fetchWithTimeout } from './upstream.js';
import { AppError, NotFoundError } from './errors.js';

function contextMiddleware(req, res, next) {
  const correlationId = req.headers['x-correlation-id'] ?? randomUUID();
  res.setHeader('x-correlation-id', correlationId); // echo it back
  requestContext.run({ correlationId, method: req.method, path: req.url }, next);
}

async function handleRequest(req, res) {
  const start = Date.now();
  logger.info('Request received');

  // Set up per-request abort on client disconnect
  const controller = new AbortController();
  req.on('close', () => {
    if (!res.headersSent) {
      logger.warn('Client disconnected, aborting');
      controller.abort(new Error('Client disconnected'));
    }
  });

  try {
    const url = new URL(req.url, 'http://localhost');
    const id = url.searchParams.get('id');

    if (!id) throw new NotFoundError('param', 'id');

    const data = await fetchWithTimeout(
      `https://jsonplaceholder.typicode.com/todos/${id}`,
      { timeoutMs: 4000, signal: controller.signal },
    );

    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify(data));
    logger.info('Request complete', { durationMs: Date.now() - start, status: 200 });
  } catch (err) {
    const status = err instanceof AppError ? err.statusCode : 500;
    const body = JSON.stringify({ error: err.message, code: err.code ?? 'ERR_INTERNAL' });

    if (!res.headersSent) {
      res.writeHead(status, { 'content-type': 'application/json' });
      res.end(body);
    }

    logger.error('Request failed', {
      err: { message: err.message, code: err.code, name: err.name },
      durationMs: Date.now() - start,
      status,
    });
  }
}

const server = http.createServer((req, res) => {
  contextMiddleware(req, res, () => handleRequest(req, res));
});

// Process-level safety nets — last resort, not normal flow
process.on('unhandledRejection', (reason) => {
  logger.fatal('Unhandled rejection', { err: String(reason) });
  process.exit(1);
});

process.on('uncaughtException', (err) => {
  logger.fatal('Uncaught exception', { err: { message: err.message, stack: err.stack } });
  process.exit(1);
});

const PORT = process.env.PORT ?? 3000;
server.listen(PORT, () => {
  logger.info(`Server listening on port ${PORT}`);
});
```

**Step 6: Test the correlation flow**

```bash
# Normal request — watch correlationId appear in every log line
curl -s "http://localhost:3000/?id=1" | jq .

# Timeout — set an artificially short timeout and hit a slow endpoint
# (modify timeoutMs to 1 for a quick demo)

# Missing param — triggers NotFoundError
curl -s "http://localhost:3000/" | jq .

# Pass your own correlation ID
curl -s -H "x-correlation-id: my-trace-123" "http://localhost:3000/?id=2" | jq .
# Every log line for this request will show correlationId: "my-trace-123"
```

---

## Produce the Artifact

Here is the complete, annotated version of the core pattern to keep and adapt. Think of this as your reference card.

```js
// ─── context.js ───────────────────────────────────────────────────────────────
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

export const store = new AsyncLocalStorage();
export const getCtx = () => store.getStore() ?? {};

// ─── errors.js ────────────────────────────────────────────────────────────────
export class AppError extends Error {
  constructor(msg, code, { cause, statusCode = 500 } = {}) {
    super(msg, { cause });
    this.name = this.constructor.name;
    this.code = code;
    this.statusCode = statusCode;
  }
}
// Subclass for each domain error: NotFoundError, TimeoutError, ValidationError…

// ─── logger.js ────────────────────────────────────────────────────────────────
import { getCtx } from './context.js';

const log = (level, msg, data = {}) =>
  process.stdout.write(JSON.stringify({
    level, msg,
    correlationId: getCtx().correlationId ?? '-',
    ts: new Date().toISOString(),
    ...data,
  }) + '\n');

export const logger = {
  info:  (m, d) => log('info',  m, d),
  error: (m, d) => log('error', m, d),
  fatal: (m, d) => log('fatal', m, d),
};

// ─── handler.js ───────────────────────────────────────────────────────────────
// The full lifecycle in one place:
// 1. Establish context at the boundary (request entry)
// 2. Set up abort on disconnect
// 3. Delegate with timeout + abort signal
// 4. In finally: close any owned resources
// 5. In catch: map error type → HTTP status; never swallow
// 6. Process-level events: log and exit, never continue

async function handler(req, res) {
  const controller = new AbortController();
  req.on('close', () => controller.abort());

  let ownedHandle; // any resource we open
  try {
    ownedHandle = await openSomething();
    const result = await doWork(ownedHandle, { signal: controller.signal });
    respond(res, 200, result);
  } catch (err) {
    const status = err instanceof AppError ? err.statusCode : 500;
    respond(res, status, { error: err.message });
    logger.error('Handler failed', { err });
  } finally {
    await ownedHandle?.close?.(); // always runs
  }
}
```

---

## Pitfalls

### Pitfall 1: Catching and swallowing errors

```js
// BAD
try {
  await doRiskyThing();
} catch (err) {
  // shhh, don't tell anyone
}

// GOOD — at minimum, log it with context
try {
  await doRiskyThing();
} catch (err) {
  logger.error('doRiskyThing failed', { err });
  throw err; // re-throw unless you have a real recovery plan
}
```

Swallowing errors is the single most common source of "mysterious no-op" bugs. A function silently failed, the caller assumed success, and now your database has phantom records or your cache has stale data. Every `catch` block must either recover meaningfully or propagate.

### Pitfall 2: Forgetting to attach an `'error'` listener

```js
// BAD — if the stream errors, Node throws uncaughtException
const stream = fs.createReadStream(path);
stream.pipe(res);

// GOOD
const stream = fs.createReadStream(path);
stream.on('error', (err) => {
  logger.error('Stream error', { err });
  if (!res.headersSent) res.writeHead(500).end('Internal error');
});
stream.pipe(res);
```

Any `EventEmitter` that might emit `'error'` — streams, sockets, child processes — needs a listener *before* you start using it.

### Pitfall 3: Misidentifying the error type

```js
// BAD — treating a programmer error as operational
catch (err) {
  if (err.message.includes('Cannot read properties of undefined')) {
    return res.status(400).json({ error: 'Bad request' }); // lying to the caller
  }
}

// GOOD — let programmer errors crash; only catch operational ones
catch (err) {
  if (err instanceof NotFoundError) {
    return res.status(404).json({ error: err.message });
  }
  // Anything else is unexpected — log and 500
  logger.error('Unexpected error', { err });
  return res.status(500).json({ error: 'Internal server error' });
}
```

Catching `TypeError` or `ReferenceError` inside a request handler and returning a 4xx means you're sending a success-ish response from a broken code path. Your monitoring shows "no errors" while your users get garbage data.

### Pitfall 4: `AbortController` not cleaning up its resources

```js
// BAD — timer from AbortSignal.timeout leaks until GC (minor but accumulates)
// Actually, AbortSignal.timeout is self-managing — this is fine.
// But if you create your own timer to call controller.abort(), clear it:

// BAD
const controller = new AbortController();
setTimeout(() => controller.abort(), 5000);
// If the operation completes in 1s, the timer still runs at 5s (harmless but wasteful)

// GOOD — clear the timer on success
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 5000);
try {
  const result = await doWork({ signal: controller.signal });
  return result;
} finally {
  clearTimeout(timer); // always clears
}
```

For the most common case (timeout on a single operation), prefer `AbortSignal.timeout()` which handles this automatically.

### Pitfall 5: `AsyncLocalStorage` store mutation across requests

```js
// BAD — mutating the shared store object mid-request
const ctx = requestContext.getStore();
ctx.userId = await fetchUserId(); // modifies the store in-place

// If two requests share a store reference (they don't, but this is still confusing),
// or if you accidentally pass the store object around manually, mutation causes bugs.

// GOOD — treat the store as read-only; put initial data in on entry
requestContext.run({ correlationId, userId: null }, async () => {
  // Fetch userId and pass it explicitly to functions that need it
  const userId = await fetchUserId();
  await doWork(userId, { signal }); // pass as argument, not via store mutation
});
```

The store is for ambient context that doesn't change during a request — correlation IDs, trace parents, auth principals resolved at entry. It is not a mutable scratchpad. If you find yourself mutating the store mid-flight, pass values as function arguments instead.

### Pitfall 6: Using `uncaughtException` to stay alive

```js
// DANGER — don't do this
process.on('uncaughtException', (err) => {
  console.error('Error caught, continuing:', err.message);
  // Process keeps running in unknown state
});
```

The V8 and Node runtime do not guarantee that the heap, the event loop queue, or any object state is valid after an uncaught exception. You may be running with a promise queue that will never drain, or a mutex that is permanently locked, or a partially written buffer. Staying alive here is not resilience — it's running blindfolded.

### Pitfall 7: Not propagating `AbortSignal` into nested calls

```js
// BAD — signal stops at the top-level fetch, but nested DB query runs forever
async function processRequest(userId, { signal }) {
  const user = await fetch(`/users/${userId}`, { signal }); // cancelled properly
  const orders = await db.query('SELECT * FROM orders WHERE user_id = ?', [userId]);
  // ^ db.query has no idea the request was cancelled
}

// GOOD — thread the signal through
async function processRequest(userId, { signal }) {
  const user = await fetch(`/users/${userId}`, { signal });
  const orders = await db.query(
    'SELECT * FROM orders WHERE user_id = ?',
    [userId],
    { signal }, // pass to every cancellable operation
  );
}
```

Cancellation is only as deep as you thread it. Every async operation that supports `signal` should receive it.

---

## Terms Used

**Operational error** — A failure that can happen to correct code under real-world conditions (network timeout, file not found). Should be caught and handled gracefully.

**Programmer error** — A bug in your code (null dereference, wrong type). Should crash the process; do not catch and continue.

**Error subclassing** — Creating named `Error` subclasses with a `code` property so callers can distinguish error types without parsing message strings.

**Error cause** — The `{ cause }` option on `Error` constructor (ES2022) that chains a lower-level error to a higher-level wrapper, preserving the full diagnostic chain.

**`unhandledRejection`** — A process event fired when a promise rejects with no `.catch()` handler. The correct response is to log and exit.

**`uncaughtException`** — A process event fired when a synchronous throw escapes all try/catch handlers. The correct response is to log and exit. Not a recovery mechanism.

**`try/finally`** — A JavaScript control structure where the `finally` block always executes, whether or not the `try` block threw. Used to guarantee resource cleanup.

**`AbortController`** — An object that exposes an `abort()` method and a corresponding `AbortSignal`. Calling `abort()` signals all operations receiving the signal to cancel.

**`AbortSignal`** — A read-only signal object passed to async operations. Operations check it via `signal.throwIfAborted()` or listen to `signal.addEventListener('abort', ...)`.

**`AbortSignal.timeout(ms)`** — A static factory that creates a signal that automatically aborts after `ms` milliseconds, without needing to manage a controller or timer manually.

**`AbortSignal.any(signals)`** — A static factory that creates a signal that aborts when any of its input signals aborts.

**`AsyncLocalStorage`** — A Node core API (from `node:async_hooks`) that stores a value which propagates automatically through the async call tree rooted at a `run()` call.

**Correlation ID** — A unique identifier attached to a request at its entry point and included in every log line generated during that request, enabling you to reconstruct the full history of a single request from logs.

**Resource lifecycle** — The paired operations of acquiring a resource (file handle, socket, timer, DB connection) and releasing it. A correct program releases every resource it acquires, even in error paths.

**Let-it-crash** — The philosophy, originating in Erlang/OTP, that a process in an unknown-corrupt state should exit cleanly so a supervisor can restart it from a known-clean state, rather than trying to recover in-place.

**`error` event** — The special event name on Node `EventEmitter`s that throws synchronously as an uncaught exception if no listener is attached when it fires.

**Backpressure** — (See L06) Covered in the previous lesson; AbortController interacts with streams through their `signal` option, aborting both the read and any downstream processing.

---

## Going Deeper

The mechanisms in this lesson compose with each other and with the rest of Node's architecture:

- **Streams + AbortSignal** — Node's `pipeline()` utility accepts a signal; aborting it destroys all streams in the pipeline and calls `destroy()` on each, releasing their file descriptors. This is the right way to cancel a large file download mid-flight.

- **OpenTelemetry** — `AsyncLocalStorage` is exactly the mechanism OpenTelemetry's Node SDK uses internally to propagate trace context (the W3C `traceparent` header) through async call trees. Once you understand `AsyncLocalStorage`, OTel's context propagation model is no longer magic.

- **Graceful shutdown** — The next rung (L08) covers worker threads and cluster. Those lessons assume you can shut down a Node process cleanly — which requires the error and resource-lifecycle discipline from this lesson. A process that leaks handles cannot exit cleanly; `server.close()` will hang because open sockets keep the event loop alive.

- **`using` and explicit resource management** — A TC39 proposal (at Stage 3 as of this writing; verify current status) adds `using` and `await using` keywords that call a resource's `[Symbol.dispose]` / `[Symbol.asyncDispose]` method automatically on block exit, replacing `try/finally` boilerplate for resources that implement the protocol. Worth watching; Node has been adding support progressively.

- **Structured concurrency** — Libraries like `effet` and patterns borrowed from Python's `anyio` bring group-based cancellation (cancel all children when the parent is cancelled) to JavaScript. The AbortSignal primitives in this lesson are the foundation that makes those patterns possible.

**Bridge to the next rung:** Once your request lifecycle is clean — resources released, errors propagated, context threaded — you are ready to ask the next question: *what do you do when your single event loop is not enough?* L08 answers that with worker threads, cluster, and child processes.
