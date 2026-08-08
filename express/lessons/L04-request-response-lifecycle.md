# The Request/Response Lifecycle
> **One shot, one response**: a request flows through a predictable pipeline and the response is a stream you can write to exactly once — set headers, set status, send body, in that order.

**Tier:** Novice  ·  **Lesson handle:** Trace a single request end-to-end with logging at each stage, then deliberately trigger a `headers already sent` error by responding twice and explain in writing exactly where in the lifecycle it broke and why.

---

## Intuition

Picture a restaurant. A customer walks in (the HTTP request arrives). The moment they sit down, a ticket is opened — that ticket tracks the whole visit. A series of staff members interact with that ticket in order: the host checks their reservation, the waiter takes the order, the kitchen prepares it, the waiter delivers the food. The meal ends when the waiter hands over the check and the customer pays. The table is then cleared and reset.

Notice: the check is handed over exactly once. If a second waiter walks up and tries to hand over *another* check — for the same meal — chaos ensues. The customer is confused, the register is confused, and the system breaks. That's exactly what happens in Express when you try to send a response twice.

The kitchen staff don't rearrange the dining room furniture mid-service (headers before body). The waiter doesn't collect payment before the food arrives (body before status). The order matters; the one-shot constraint is absolute.

Now zoom in on the ticket. Before the food arrives, the waiter has been able to write notes on it — "allergic to nuts", "wants extra napkins". Those notes are the **headers**. Once the food is delivered, the waiter can't un-deliver it and rewrite the ticket. The body is final.

That is the mental model for this entire lesson. A request opens a ticket (the `req`/`res` pair). Middleware and route handlers are the staff acting on that ticket in registration order. The response is sent exactly once, with headers committed before any body bytes flow. Once the body starts, you cannot revise what was already sent.

---

## What's Actually Happening

### Node's `http` module underneath

Express does not implement its own TCP server. Under the hood it calls Node's `http.createServer()` and passes itself as the request listener. That listener receives two objects for every incoming TCP connection that delivers a valid HTTP request:

- `IncomingMessage` — Node's raw request object, which is a **Readable stream**. Express wraps this as `req`.
- `ServerResponse` — Node's raw response object, which is a **Writable stream**. Express wraps this as `res`.

The word "stream" here is precise and important. The response is not a buffer you fill up and then flush in one go — it is a stream of bytes that starts flowing the moment you call any method that writes headers or body. Once those bytes leave Node's internal buffer and get handed to the OS socket layer, they cannot be recalled.

### The full lifecycle, step by step

When a request arrives, here is the exact sequence:

**1. TCP connection and HTTP parsing**  
Node's HTTP parser reads the raw bytes off the socket and extracts the method, URL, HTTP version, and all headers. This happens before any of your code runs. By the time your middleware sees `req`, the headers are already parsed and available on `req.headers`, the method on `req.method`, the full URL (path + query string) on `req.url`, and so on. The body has *not* been read yet — it sits waiting in the socket's read buffer.

**2. Express receives control**  
Node calls the function you gave `http.createServer()` — which is your Express `app`. Express immediately begins its middleware stack.

**3. The middleware pipeline**  
Every middleware and route handler runs in the order you registered it. Each one receives `(req, res, next)`. When a handler calls `next()`, Express advances to the next registered function. When a handler calls any `res.*` method that ends the response, the pipeline terminates (or should — this is where bugs happen).

**4. Route matching**  
As the pipeline runs, Express checks each registered route against the incoming method and path. The first matching route handler is invoked. If no route matches and all middleware has called `next()`, Express eventually reaches its built-in final handler, which sends a 404.

**5. Response preparation — headers phase**  
Before any body bytes are written, you set response metadata. This includes:
- **Status code** via `res.status(200)` or `res.statusCode = 200`. Default is 200.
- **Headers** via `res.set('Content-Type', 'application/json')` or `res.setHeader(...)`. Express's `res.json()` sets `Content-Type: application/json` automatically.

These calls are cheap — they just configure an in-memory object. Nothing has been sent yet.

**6. Response body — the commit point**  
The moment you call a method that writes body data, Node flushes the status line and all headers first (this is the HTTP/1.1 contract — status line and headers come before the body), then starts streaming body bytes. Methods that trigger this:

- `res.send(body)` — sets `Content-Length`, picks a content type, sends.
- `res.json(obj)` — serializes `obj` to JSON, sets `Content-Type: application/json`, calls `res.send` internally.
- `res.end([data])` — the low-level Node method, no automatic Content-Type or Content-Length.
- `res.sendFile(path)` — pipes a file stream into the response.
- `res.redirect(url)` — sends a 3xx with a `Location` header and a small body.

**7. `res.finished` becomes `true`**  
After the body is fully sent, Node sets `res.finished = true` (the exact property name may vary by Node version — check current Node docs for the authoritative name). At this point, the response is done. The underlying socket either closes (Connection: close) or returns to a keep-alive pool.

**8. The request object lingers briefly**  
`req` and `res` are JavaScript objects — they stick around in memory until garbage collected. Any async callbacks that close over them (timers, database callbacks, event listeners) can still reference them after the response has been sent. This is a common bug source: a callback fires after `res.finished`, tries to call `res.json()`, and throws `Error: Cannot set headers after they are sent to the client`.

```mermaid
sequenceDiagram
    participant Client
    participant Express as Express App
    participant MW as Middleware Stack
    participant Route as Route Handler

    Client->>Express: GET /hello
    Express->>MW: walk pipeline in registration order
    MW->>MW: attach req.startTime, log request
    MW->>Route: next()
    Route->>Route: res.status(200)
    Route->>Client: headers, then body (res.json)
    Route-->>MW: "finish" event fires on res
```
*Status and headers commit the instant body bytes start flowing — nothing after that point can be revised.*

### Headers: the point of no return

HTTP/1.1 requires headers to precede the body. This is a wire-protocol constraint, not an Express opinion. Once Node begins writing body bytes to the socket, the headers section of the HTTP response is physically behind those bytes on the wire. There is no way to go back and insert or change a header.

Express enforces this: if you call `res.setHeader()` after any body has been written, Node throws immediately. The error message is the famous `Cannot set headers after they are sent to the client` — which is Node's error, not Express's, and which means your code attempted to transition backward in the lifecycle.

### The one-response invariant

Each `req`/`res` pair maps to exactly one HTTP response. Express does not enforce this mechanically — it is your responsibility. If you call `res.json()` and then later in the same request handling chain call `res.send()`, the second call will attempt to write to an already-finished stream. Node throws, and if you don't have an error handler, the process emits an unhandled error.

The most common scenario: a route handler that calls `res.json()` inside an `if` branch but then falls through and calls `res.send()` after the `if` block. Both execute; the second throws.

```js
// Bug: falls through when condition is true
app.get('/maybe', (req, res) => {
  if (req.query.flag) {
    res.json({ flag: true }); // sends response...
  }
  res.send('done'); // ...then this throws
});
```

The fix is always to add `return` before (or instead of calling `next()`), or to use `else`:

```js
// Fixed with return
app.get('/maybe', (req, res) => {
  if (req.query.flag) {
    return res.json({ flag: true });
  }
  res.send('done');
});
```

### Content negotiation basics

When a client sends an `Accept` header (e.g., `Accept: application/json, text/html`), it is expressing a preference for what response format it can handle. Express exposes `res.format()` for responding to this. In practice, most APIs pick one format and ignore the `Accept` header, which is valid. What matters at this rung is simply: the `Content-Type` header on the *response* tells the client what format the body is in. You set it explicitly or let Express set it via convenience methods like `res.json()`.

---

## The Workflow (Copy This)

Follow these steps in order. Each step has a verification check.

**Step 1: Initialize the project**

```bash
mkdir lifecycle-demo && cd lifecycle-demo
npm init -y
npm install express
```

Verify: `node_modules/express` exists.

**Step 2: Create `server.js` with lifecycle logging middleware**

Create a file called `server.js`. Paste in the full skeleton from the "Produce the Artifact" section below. Do not run it yet.

**Step 3: Read the skeleton top to bottom before running**

Trace the registration order with your finger. For each `app.use(...)` or `app.get(...)`, note what it does and when it calls `next()` or sends a response. Draw an arrow from each to the next. This mental tracing is the skill — the code reinforces it.

**Step 4: Run the server and make a clean request**

```bash
node server.js
# In a second terminal:
curl -v http://localhost:3000/hello
```

The `-v` flag on curl shows you the raw HTTP response headers before the body. Watch for: status line, all headers including `Content-Type`, blank line, then body. That sequence mirrors the lifecycle exactly.

Verify: your terminal running `server.js` should print a log line from each stage as the request flows through.

**Step 5: Trigger the double-response bug**

```bash
curl http://localhost:3000/double
```

Your server should log the error to stderr. Read the error carefully — note the stack trace. Find the line in your code where the second `res` call happens.

**Step 6: Write the explanation**

In a comment block at the bottom of `server.js`, write — in plain English — exactly which line sent the first response, which line attempted the second, what state `res` was in at each point, and why Node threw. This written explanation is the real artifact. The code just makes it concrete.

**Step 7: Fix the bug using `return`**

Modify `/double` so it sends only once. Re-run `curl http://localhost:3000/double` and confirm no error.

**Step 8: Experiment with header order**

Add a route that calls `res.setHeader('X-Custom', 'value')` *after* `res.send('body')`. Run it. Read the error. Then move the `setHeader` call before `res.send()` and confirm it works. This cements the headers-before-body constraint in muscle memory.

---

## Produce the Artifact

Here is the full skeleton. Fill in the `// TODO` comments, then extend the file with your written explanation.

```js
// server.js — Express Request/Response Lifecycle Demo
const express = require('express');
const app = express();

// ─── Middleware 1: Request logger ────────────────────────────────────────────
// This runs before every route. It captures the moment the request enters the
// pipeline. We log method, URL, and a timestamp.
app.use((req, res, next) => {
  req.startTime = Date.now(); // attach metadata to req for later middleware
  console.log(`[1] REQUEST IN  — ${req.method} ${req.url} at ${new Date().toISOString()}`);
  next(); // pass control to the next middleware
});

// ─── Middleware 2: Header inspector ──────────────────────────────────────────
// Logs the raw incoming headers so you can see what the client sent.
app.use((req, res, next) => {
  console.log(`[2] HEADERS IN  — accept: ${req.headers['accept'] || '(none)'}`);
  next();
});

// ─── Middleware 3: Response finish listener ───────────────────────────────────
// Attaches a 'finish' event to res. Node emits 'finish' when the response has
// been fully handed off to the OS (after the last byte is written and flushed).
// This is the definitive signal that the response lifecycle is complete.
app.use((req, res, next) => {
  res.on('finish', () => {
    const elapsed = Date.now() - req.startTime;
    console.log(`[finish] RESPONSE DONE — status: ${res.statusCode}, time: ${elapsed}ms`);
    // Note: you CANNOT call res.json() or res.send() here. The response is done.
  });
  next();
});

// ─── Route: /hello ────────────────────────────────────────────────────────────
// A clean, well-behaved route. Sets status, then sends JSON. One response, done.
app.get('/hello', (req, res) => {
  console.log('[3] ROUTE /hello — setting status and sending response');
  // TODO: set status to 200 explicitly (even though it is the default — make it visible)
  // TODO: send a JSON body: { message: 'hello world', lifecycle: 'complete' }
  res.status(200).json({ message: 'hello world', lifecycle: 'complete' });
});

// ─── Route: /headers-demo ────────────────────────────────────────────────────
// Shows that you can set arbitrary response headers before the body.
// After the body is sent, any attempt to set a header throws.
app.get('/headers-demo', (req, res) => {
  console.log('[3] ROUTE /headers-demo — setting custom headers then body');
  // TODO: set a custom header X-Lifecycle-Stage to 'headers-set'
  // TODO: set status to 202
  // TODO: send JSON body: { note: 'headers were set before this body' }
  res.set('X-Lifecycle-Stage', 'headers-set');
  res.status(202).json({ note: 'headers were set before this body' });
});

// ─── Route: /double — THE BUG ────────────────────────────────────────────────
// This route intentionally sends two responses. Study the error carefully.
app.get('/double', (req, res) => {
  console.log('[3] ROUTE /double — about to send first response');

  res.status(200).json({ first: true }); // <-- first response sent here

  console.log('[3] ROUTE /double — first response sent, res.finished is now:', res.writableEnded);

  // TODO: add a second res call below. For example:
  //   res.send('second response');
  // Then run: curl http://localhost:3000/double
  // Read the error. Then comment out the line you add here and write your explanation below.
  res.send('second response'); // <-- uncomment to see the error
});

// ─── Route: /headers-after-body — ANOTHER BUG ────────────────────────────────
// Attempts to set a header after the body has been sent.
app.get('/headers-after-body', (req, res) => {
  console.log('[3] ROUTE /headers-after-body — sending body first (wrong order)');
  res.send('body sent first');
  // TODO: try to set a header after the body. Uncomment the next line:
  // res.set('X-Too-Late', 'this will throw');
  // Then fix it by moving res.set ABOVE res.send.
});

// ─── Error-handling middleware ────────────────────────────────────────────────
// Four arguments = error handler. Express routes uncaught errors here.
// Note: we will cover error middleware in depth in L06.
app.use((err, req, res, next) => {
  console.error('[ERROR]', err.message);
  // Only send an error response if the headers have not been committed yet.
  // If they have, the response is partially sent — we can only end it cleanly.
  if (!res.headersSent) {
    res.status(500).json({ error: err.message });
  } else {
    res.end(); // close the stream; we cannot send a new response body
  }
});

// ─── Start the server ────────────────────────────────────────────────────────
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Lifecycle demo running on http://localhost:${PORT}`);
  console.log('Routes: /hello  /headers-demo  /double  /headers-after-body');
});

/*
 * ─── WRITTEN EXPLANATION (fill this in after running /double) ────────────────
 *
 * What happened on GET /double:
 *
 * [your explanation here]
 *
 * Line ___ sent the first response. At that point, res.writableEnded became true,
 * Node committed the status line and headers to the wire, and began flushing the
 * JSON body bytes through the socket.
 *
 * Line ___ attempted a second response. By this time, the response stream was
 * already finished. Node's internal check on the ServerResponse object saw that
 * res.writableEnded === true and threw:
 *
 *   Error: Cannot set headers after they are sent to the client
 *
 * This error comes from Node's http module, not Express. It is thrown because
 * HTTP/1.1 does not allow a second status line or headers section after the body
 * has already started. The TCP stream is a one-way, ordered pipe — bytes already
 * sent cannot be retracted or replaced.
 *
 * The fix is to add `return` before the first res call:
 *   return res.status(200).json({ first: true });
 * This exits the route handler immediately after sending, so the second call
 * is never reached.
 */
```

### What to observe when you run it

When you `curl -v http://localhost:3000/hello`, your server terminal should print:

```
[1] REQUEST IN  — GET /hello at 2026-06-13T...
[2] HEADERS IN  — accept: */*
[3] ROUTE /hello — setting status and sending response
[finish] RESPONSE DONE — status: 200, time: 2ms
```

The `finish` event fires *after* the route handler returns, once Node has fully flushed the response. This ordering — request in, middleware, route, finish — is the lifecycle made visible.

When you `curl http://localhost:3000/double`, your server terminal should print something like:

```
[1] REQUEST IN  — GET /double at ...
[2] HEADERS IN  — accept: */*
[3] ROUTE /double — about to send first response
[3] ROUTE /double — first response sent, res.writableEnded is now: true
[ERROR] Cannot set headers after they are sent to the client
[finish] RESPONSE DONE — status: 200, time: 3ms
```

The error handler catches the throw from the second `res` call. Because `res.headersSent` is true at that point, the error handler skips trying to send a 500 and just calls `res.end()`. The client received the *first* response (the JSON `{ first: true }`) and never knew anything went wrong — the bug is server-side only.

---

## Pitfalls

### 1. Forgetting `return` before a `res` call inside a branch

**Mistake:**
```js
app.get('/items/:id', async (req, res) => {
  const item = await db.find(req.params.id);
  if (!item) {
    res.status(404).json({ error: 'not found' }); // sends response
  }
  res.json(item); // throws — headers already sent
});
```

**Fix:** Always `return` out of the handler (or use `else`) when you send inside a branch:
```js
if (!item) {
  return res.status(404).json({ error: 'not found' });
}
res.json(item);
```

This is the single most common Express bug. Internalize it.

---

### 2. Async callbacks that fire after the response is sent

**Mistake:**
```js
app.get('/slow', (req, res) => {
  res.json({ status: 'sent' }); // response is done
  setTimeout(() => {
    res.json({ late: true }); // fires 2 seconds later — throws
  }, 2000);
});
```

The callback closes over `res`. It fires 2 seconds after the response was already sent. There is nothing Express can do to stop this — the callback is in Node's timer queue.

**Fix:** Don't initiate callbacks that touch `res` after the response is sent. Structure your code so all async work completes *before* you send:
```js
app.get('/slow', async (req, res) => {
  const result = await slowOperation(); // await first
  res.json(result); // then send once
});
```

---

### 3. Setting headers after calling `res.send` or `res.json`

**Mistake:**
```js
app.get('/thing', (req, res) => {
  res.send('body');
  res.set('X-Custom', 'value'); // throws: headers already sent
});
```

**Fix:** Set all headers before any method that writes the body:
```js
app.get('/thing', (req, res) => {
  res.set('X-Custom', 'value');
  res.send('body');
});
```

Or chain everything into a single expression (Express's res methods return `res` for chaining):
```js
res.set('X-Custom', 'value').status(200).send('body');
```

---

### 4. Calling `next()` after sending a response

**Mistake:**
```js
app.get('/oops', (req, res, next) => {
  res.json({ ok: true });
  next(); // passes control forward even though response is sent
});

app.use((req, res, next) => {
  // If this middleware also calls res.something(), it throws
  res.send('this will blow up');
});
```

**Fix:** Never call `next()` after sending a response. The convention is: either send *or* call `next()`, never both:
```js
app.get('/oops', (req, res, next) => {
  return res.json({ ok: true }); // return exits the function; next is never called
});
```

---

### 5. Confusing `res.headersSent` and `res.writableEnded`

These are two related but distinct flags:

- `res.headersSent` (Express adds this as a convenience; Node's `ServerResponse` also has it) — becomes `true` the moment the first byte of the response is written, because headers are always the first bytes. If this is `true`, you cannot add or change headers.
- `res.writableEnded` (Node's `Writable` stream property) — becomes `true` when `res.end()` has been called. The stream may not have fully flushed yet.
- `res.finished` — historically this meant the response was fully flushed. The exact semantics have changed across Node versions; always check current Node docs for the authoritative definition.

For guarding against double-response in an error handler, `res.headersSent` is the most reliable check:
```js
app.use((err, req, res, next) => {
  if (res.headersSent) {
    return res.end(); // can't send a new response; just close
  }
  res.status(500).json({ error: 'internal error' });
});
```

---

### 6. Treating the response as synchronous when the route is async

**Mistake:** forgetting `await` in an async route:
```js
app.get('/data', async (req, res) => {
  const data = fetchData(); // missing await — returns a Promise, not data
  res.json(data); // sends [object Promise]
});
```

**Fix:** always `await` async operations before using their result:
```js
const data = await fetchData();
res.json(data);
```

---

## Terms Used

**IncomingMessage**  
Node's built-in request class, a Readable stream. Express wraps it as `req`. Contains parsed headers, method, URL, and provides the body as a stream of chunks.

**ServerResponse**  
Node's built-in response class, a Writable stream. Express wraps it as `res`. You write status, headers, and body to it. Once written, bytes flow to the OS socket and cannot be recalled.

**Middleware pipeline**  
The ordered list of functions Express calls for each request. Each function receives `(req, res, next)` and either calls `next()` to continue or sends a response to stop.

**One-response invariant**  
The rule that exactly one HTTP response must be sent per request. Sending two responses is a protocol violation and causes Node to throw.

**`res.headersSent`**  
A boolean property on the response object. Becomes `true` the moment the first response byte is written (since headers are always first). A reliable guard for "can I still set headers?".

**`res.writableEnded`**  
A boolean property (from Node's Writable stream) that becomes `true` when `res.end()` has been called, signaling no more data will be written. The underlying I/O may not be fully flushed yet.

**`finish` event**  
An event emitted on `res` when the response is fully flushed to the underlying socket and the OS has taken ownership of the bytes. The definitive end of the response lifecycle.

**`res.status(code)`**  
Express method that sets the HTTP status code. Returns `res` for chaining. Must be called before any body-writing method.

**`res.set(name, value)`**  
Express method (alias: `res.header`) that sets a response header. Must be called before any body-writing method.

**`res.json(obj)`**  
Express method that serializes `obj` to JSON, sets `Content-Type: application/json`, computes `Content-Length`, and calls `res.end()`. Ends the response.

**`res.send(body)`**  
Express method that sets `Content-Type` based on the body type (string → text/html, Buffer → application/octet-stream, etc.), sets `Content-Length`, and ends the response.

**`res.end([data])`**  
Node's low-level method on `ServerResponse`. Finalizes the response. Express's higher-level methods ultimately call this. Accepts optional trailing data.

**Content negotiation**  
The process where a client signals acceptable response formats via the `Accept` header and the server picks the best matching format. Express's `res.format()` handles this. For most APIs a fixed format is chosen and the `Accept` header is ignored.

**`return res.*`**  
The idiom of prepending `return` to any `res` call inside a conditional, ensuring the function exits immediately after sending and no subsequent code runs.

---

## Going Deeper

**What to study next:**

1. **Node.js streams** — `req` is a Readable, `res` is a Writable. Understanding streams explains why you can pipe a file directly into a response (`fs.createReadStream(path).pipe(res)`) and why headers must precede body. Node's stream documentation is the canonical source.

2. **HTTP/1.1 framing** — Read RFC 7230 (or the updated RFC 9110/9112 series) on the structure of an HTTP message. The status-line → headers → blank line → body framing is why the lifecycle is ordered the way it is. Express is a thin translation layer over this wire format.

3. **Chunked transfer encoding** — When `Content-Length` is unknown in advance (e.g., streaming a database cursor), HTTP uses chunked transfer encoding. `res.write()` lets you stream body chunks before calling `res.end()`. This is still one response — just delivered in pieces.

4. **`res.locals`** — A per-request scratchpad on the response object, idiomatic in Express for sharing data between middleware (like the current user) without monkey-patching `req`. Preferable to arbitrary properties on `req` for response-phase data.

5. **HTTP/2** — The lifecycle is conceptually the same but the wire format changes: headers are compressed (HPACK), responses can be pushed, and the "one response per request" model still holds per stream.

**Bridge to the next rung (L05 — Body Parsing and Input Validation):**

In this lesson, you saw that the request body is *not* automatically parsed — it sits in the socket's read buffer waiting. L05 is entirely about that problem: adding body-parsing middleware (like `express.json()`) that reads the Readable stream on `req`, assembles the chunks, parses the result, and attaches it to `req.body`. Once you have a parsed body, the next question is trust — and that is where schema validation at the edge of your system comes in.
