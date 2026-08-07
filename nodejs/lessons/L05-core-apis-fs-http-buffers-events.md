# Core APIs: fs, http, Buffers, and EventEmitter
> **The standard library is the skeleton key**: understand what frameworks abstract away and you can always go back to first principles.

**Tier:** Intermediate  ·  **Lesson handle:** Build a dependency-free HTTP server using only core modules that serves a file from disk with correct content-type and streaming, handles a bad path with a proper status code, and emits/consumes a custom event for request logging.

---

## Intuition

Express, Fastify, Koa are prefabricated wall panels: quick to bolt together, but when something breaks inside a wall you have no idea what is back there. Node's core APIs are the lumber, wiring, and plumbing — verbose, but every decision is exposed. Once you have built a server out of raw `http.createServer`, read a file with `fs/promises`, piped a `ReadStream` into a response, and handled the `'error'` event on a stream, you will never be confused about what Express is doing for you.

Four interlocking pieces:

1. **`fs` and `path`** — getting data off disk safely without blocking the event loop.
2. **`http`** — the raw TCP-to-JavaScript bridge for servers and clients.
3. **`Buffer`** — the truth about bytes: why a string is not bytes, and when that distinction bites.
4. **`EventEmitter`** — the publish/subscribe backbone that connects almost every Node object.

By the end you will have a single file, no npm install, that serves real files, rejects bad paths, streams content, and logs every request through a custom event.

---

## What's actually happening

### Filesystem: sync vs callback vs promises

Node ships three flavors of every filesystem operation. All call the same OS syscalls; what differs is *when your JavaScript learns the result*.

**Sync** (`fs.readFileSync`, `fs.statSync`) — your JS thread blocks until the OS returns. Fine in a CLI script. On a server, while one request waits for a 5 MB file, every other request also waits: there is one thread for your JavaScript, and the sync call occupies it entirely — the event loop cannot turn. Use sync APIs at startup (reading a config file once) or in throwaway scripts. Never in a request handler.

**Callback** (`fs.readFile`, `fs.stat`) — the call returns immediately; the OS does the I/O; when it finishes, libuv queues your callback on the event loop. This is the original Node style — ubiquitous in older code and Node's own source. It composes badly (callbacks nest) but is conceptually pure.

**`fs/promises`** — the same operations as proper Promises. The modern default: `import { readFile, stat } from 'node:fs/promises'`, pair with `async/await`, and you get linear-looking code with none of the blocking of sync and none of the callback pyramid.

There is also `fs.createReadStream` — a streaming variant that reads a file in chunks without ever loading the whole thing into memory. This becomes central when we build the HTTP server.

```mermaid
flowchart TD
    A[Need a filesystem operation] --> B{Where does it run?}
    B -->|Startup / one-off script| C[Sync: readFileSync]
    B -->|Request handler / hot path| D{File size?}
    D -->|Small, need whole content| E[fs/promises + await]
    D -->|Large or unknown, sending to a stream| F[fs.createReadStream + pipe]
    B -->|Legacy code you're reading| G[Callback style — wrap with promisify if extending]
```

**Decision rule: sync only at startup, `fs/promises` for hot-path reads, streams for anything big enough to matter.**

### Paths and `node:path`

Never concatenate paths with string addition. `'./files/' + userInput` is how you get directory traversal bugs. The `path` module normalizes separators, resolves relative segments, and extracts components:

```js
import path from 'node:path';

path.join('/var', 'www', 'index.html');   // '/var/www/index.html'
path.extname('photo.jpg');               // '.jpg'
path.basename('/var/www/index.html');    // 'index.html'
path.resolve('..', 'config.json');       // absolute from cwd
```

`path.join` is for assembling; `path.resolve` is for turning relative paths into absolute ones. Use `path.resolve` to pin your file-serving root, then verify that the resolved user-requested path still starts with that root before opening the file. That single check is the core of path-traversal defense.

### The `http` module: raw TCP, wrapped

`http.createServer(handler)` hands you a `Server` object backed by libuv's TCP listener. Each inbound connection is parsed by Node's HTTP parser (written in C). When a complete request head arrives, Node constructs an `IncomingMessage` (your `req`) and a `ServerResponse` (your `res`) and calls your handler.

Key facts that frameworks hide:

- `req` is a **readable stream**. The body has *not* arrived yet when your handler fires. You must consume it (via `req.on('data')` or piping) or drain it, or the socket stalls. GET requests with no body — fine to ignore. POST/PUT — read it or close it.
- `res` is a **writable stream**. Headers must be set before the first `res.write` or `res.end`. After that, headers are sealed.
- `res.writeHead(statusCode, headersObj)` sets status and headers in one call; or set them separately with `res.statusCode = 404` and `res.setHeader('Content-Type', 'text/plain')`.
- Until you call `res.end()`, the connection stays open. If your handler throws and you never end the response, the client hangs forever.

Making an outbound HTTP request without fetch or axios:

```js
import http from 'node:http';

const req = http.request({ host: 'example.com', path: '/', method: 'GET' }, (res) => {
  res.on('data', (chunk) => process.stdout.write(chunk));
  res.on('end', () => console.log('\ndone'));
});
req.on('error', (err) => console.error(err));
req.end(); // must call end to send the request
```

`http.get` is a shorthand that calls `req.end()` for you. For HTTPS use the `node:https` module — same API, different module.

### Buffers: bytes are not strings

JavaScript strings are UTF-16 internally. When Node reads a file or receives network bytes, there is no native JS type for raw bytes — so Node provides `Buffer`: a fixed-length view into memory allocated outside the V8 heap (a `Uint8Array` subclass under the hood).

Three ways to create one:

```js
// From a string — you must state the encoding
const b1 = Buffer.from('hello', 'utf8');

// From an array of byte values
const b2 = Buffer.from([0x48, 0x65, 0x6c, 0x6c, 0x6f]);

// Allocate zeroed memory
const b3 = Buffer.alloc(16);
```

Converting back to a string:

```js
b1.toString('utf8');   // 'hello'
b1.toString('hex');    // '68656c6c6f'
b1.toString('base64'); // 'aGVsbG8='
```

**The sharp edge:** concatenating a Buffer with `+` coerces it to a string via `.toString()` (default UTF-8). Fine for text; for binary data (images, compressed payloads, encrypted bytes) concatenate buffers properly:

```js
const chunks = [];
stream.on('data', (chunk) => chunks.push(chunk));
stream.on('end', () => {
  const full = Buffer.concat(chunks); // correct
});
```

Never do `let body = ''; stream.on('data', chunk => body += chunk)` for binary data. The implicit `.toString()` corrupts bytes that are not valid UTF-8.

`Buffer.byteLength(str, encoding)` gives you bytes, not characters — critical for the `Content-Length` header, which must count bytes.

> **Common misconception:** "`str.length` tells me how big the response body is." It counts UTF-16 code units, not bytes. `'héllo'.length` is 5 but occupies 6 bytes in UTF-8; emoji and CJK text diverge much further. `Content-Length` must be `Buffer.byteLength(str)`.

### EventEmitter: the publish/subscribe backbone

Almost every meaningful object in Node inherits from `EventEmitter` — streams, servers, sockets, child processes. Understanding it at the raw level explains why Node's internal APIs feel consistent.

```js
import { EventEmitter } from 'node:events';

const emitter = new EventEmitter();

emitter.on('greet', (name) => console.log(`Hello, ${name}`));
emitter.emit('greet', 'world'); // -> Hello, world
```

`on` registers a listener; `emit` invokes all registered listeners synchronously, in registration order, before returning. If a listener throws, the error propagates out of `emit` — it is not caught silently.

> **Common misconception:** "Events are asynchronous." `emit` is fully synchronous — every listener runs to completion before `emit` returns. The *events you receive from I/O objects* arrive asynchronously because the emit happens on a later event-loop turn, but the emitter mechanism itself is a plain synchronous function-call loop.

**`once`** — registers a listener that removes itself after firing exactly once. Useful for lifecycle events like `'connect'` or `'close'`.

**The `'error'` event contract** — if you emit `'error'` on an EventEmitter with no `'error'` listener, Node throws it as an uncaught exception and crashes the process (unless a `process.on('uncaughtException')` handler intercepts it). This is intentional: silently swallowing errors is worse than crashing. Always attach an `'error'` listener to streams and servers.

```js
const server = http.createServer(handler);
server.on('error', (err) => {
  console.error('Server error:', err);
  process.exit(1);
});
```

**Listener leaks** — by default an EventEmitter warns when more than 10 listeners are registered for a single event. This catches the common bug of registering listeners inside a loop or per-request without removing them. You can raise or disable the limit with `emitter.setMaxListeners(n)` (0 for unlimited), but the right fix is usually to remove listeners with `emitter.off(event, fn)` or `emitter.removeAllListeners(event)` when done.

**Extending EventEmitter** — the idiomatic Node pattern for a class that publishes events:

```js
class RequestLogger extends EventEmitter {
  log(req) {
    const entry = { method: req.method, url: req.url, ts: Date.now() };
    this.emit('request', entry);
  }
}
```

Consumers attach handlers with `.on('request', handler)`. The class does not need to know who is listening — decoupled by design.

---

## The workflow (copy this)

1. **Scaffold the project** — one directory, one JS file, a small `public/` folder with a test file inside.

2. **Create the logger** — extend `EventEmitter`, define a `log(req)` method that emits a `'request'` event with structured metadata. Wire up a listener that writes to `process.stdout`.

3. **Detect content type** — write a `getContentType(filePath)` helper using `path.extname` that returns a MIME string for `.html`, `.js`, `.css`, `.json`, `.png`, `.jpg`, with `'application/octet-stream'` as fallback.

4. **Pin the serve root** — use `path.resolve` to get the absolute path to `public/`. This is your trust boundary.

5. **Write the request handler** — inside `http.createServer`'s callback:
   - Resolve the requested URL to a filesystem path.
   - Check that the resolved path starts with the serve root (path traversal guard).
   - Use `fs.stat` (promises) to check if the file exists.
   - On success: `res.writeHead(200, ...)` with correct `Content-Type` and `Content-Length`, then pipe a `ReadStream`.
   - On not-found: `res.writeHead(404)` and `res.end('Not found')`.
   - On any other error: `res.writeHead(500)` and `res.end('Internal error')`.
   - Call `logger.log(req)` for every request.

6. **Attach error listeners** — on both the `Server` and every `ReadStream` you create.

7. **Listen and verify** — `server.listen(3000)`, then `curl -i http://localhost:3000/index.html` and `curl -i http://localhost:3000/missing.txt`.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as http.Server
    participant H as handleRequest
    participant FS as Filesystem

    C->>S: GET /index.html
    S->>H: req, res
    H->>H: logger.log(req) — emits 'request'
    H->>H: safePath(url) — traversal guard
    alt path escapes serve root
        H-->>C: 403 Forbidden
    else path ok
        H->>FS: stat(filePath)
        alt ENOENT
            H-->>C: 404 Not found
        else file exists
            H-->>C: writeHead(200, Content-Type, Content-Length)
            FS-->>C: createReadStream(...).pipe(res) — chunks stream out
        end
    end
```

**Every request walks the same gauntlet: log, guard the path, stat, then either an error status or headers-plus-streamed-body.**

---

## Produce the artifact

Create this directory structure:

```
file-server/
  server.mjs
  public/
    index.html
    style.css
```

`public/index.html`:

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Hello Node</title><link rel="stylesheet" href="/style.css"></head>
<body><h1>Served by raw Node</h1></body>
</html>
```

`public/style.css`:

```css
body { font-family: sans-serif; background: #f0f4f8; color: #1a202c; }
```

`server.mjs` — the full working server:

```js
import http from 'node:http';
import path from 'node:path';
import { stat, createReadStream } from 'node:fs';
import { promisify } from 'node:util';
import { EventEmitter } from 'node:events';

const statAsync = promisify(stat);

// ── 1. Request logger ──────────────────────────────────────────────────────
class RequestLogger extends EventEmitter {
  log(req) {
    this.emit('request', {
      method: req.method,
      url: req.url,
      ts: new Date().toISOString(),
    });
  }
}

const logger = new RequestLogger();
logger.on('request', ({ method, url, ts }) => {
  process.stdout.write(`[${ts}] ${method} ${url}\n`);
});

// ── 2. Content-type map ────────────────────────────────────────────────────
const MIME = {
  '.html': 'text/html; charset=utf-8',
  '.css':  'text/css; charset=utf-8',
  '.js':   'text/javascript; charset=utf-8',
  '.json': 'application/json; charset=utf-8',
  '.png':  'image/png',
  '.jpg':  'image/jpeg',
  '.svg':  'image/svg+xml',
};

function getContentType(filePath) {
  return MIME[path.extname(filePath).toLowerCase()] ?? 'application/octet-stream';
}

// ── 3. Trust boundary ──────────────────────────────────────────────────────
const SERVE_ROOT = path.resolve('public');

function safePath(url) {
  // Strip query string, decode URI components
  const urlPath = decodeURIComponent(url.split('?')[0]);
  const resolved = path.resolve(SERVE_ROOT, '.' + urlPath);

  // Path traversal guard: resolved path must be inside SERVE_ROOT
  if (!resolved.startsWith(SERVE_ROOT + path.sep) && resolved !== SERVE_ROOT) {
    return null;
  }
  return resolved;
}

// ── 4. Request handler ─────────────────────────────────────────────────────
async function handleRequest(req, res) {
  logger.log(req);

  const filePath = safePath(req.url);

  if (!filePath) {
    res.writeHead(403, { 'Content-Type': 'text/plain' });
    res.end('Forbidden');
    return;
  }

  let fileStat;
  try {
    fileStat = await statAsync(filePath);
  } catch (err) {
    if (err.code === 'ENOENT') {
      res.writeHead(404, { 'Content-Type': 'text/plain' });
      res.end('Not found');
    } else {
      res.writeHead(500, { 'Content-Type': 'text/plain' });
      res.end('Internal server error');
    }
    return;
  }

  if (!fileStat.isFile()) {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not found');
    return;
  }

  res.writeHead(200, {
    'Content-Type': getContentType(filePath),
    'Content-Length': fileStat.size,
  });

  const stream = createReadStream(filePath);
  stream.on('error', (err) => {
    // Headers already sent — can't writeHead again; just destroy
    console.error('Stream error after headers sent:', err.message);
    res.destroy(err);
  });
  stream.pipe(res);
}

// ── 5. Server ──────────────────────────────────────────────────────────────
const server = http.createServer((req, res) => {
  handleRequest(req, res).catch((err) => {
    console.error('Unhandled handler error:', err);
    if (!res.headersSent) {
      res.writeHead(500, { 'Content-Type': 'text/plain' });
    }
    res.end('Internal server error');
  });
});

server.on('error', (err) => {
  console.error('Server error:', err);
  process.exit(1);
});

server.listen(3000, () => {
  console.log(`Serving ${SERVE_ROOT} on http://localhost:3000`);
});
```

Run it:

```bash
node server.mjs
```

Test it:

```bash
# Should return 200 with HTML
curl -i http://localhost:3000/index.html

# Should return 200 with CSS
curl -i http://localhost:3000/style.css

# Should return 404
curl -i http://localhost:3000/nope.txt

# Should return 403 (path traversal attempt)
# --path-as-is stops curl from normalizing the ../ away before sending
curl -i --path-as-is http://localhost:3000/../server.mjs
```

Watch the terminal — every request prints a structured log line emitted through your `RequestLogger`.

### What this artifact demonstrates

| Feature | Where in the code |
|---|---|
| `fs.stat` via promisify | `statAsync(filePath)` |
| `fs.createReadStream` | `createReadStream(filePath)` |
| Path traversal guard | `safePath()` |
| `Content-Type` from extension | `getContentType()` |
| `Content-Length` from stat | `fileStat.size` |
| Streaming response (no full-file load) | `stream.pipe(res)` |
| Proper 404 / 403 / 500 status codes | `res.writeHead(...)` |
| `EventEmitter` subclass | `RequestLogger extends EventEmitter` |
| `'error'` listener on stream | `stream.on('error', ...)` |
| `'error'` listener on server | `server.on('error', ...)` |

---

## Pitfalls

### 1. Using `readFileSync` in a request handler

```js
// WRONG — blocks the event loop for every request
const data = fs.readFileSync(filePath);
res.end(data);
```

Fix: use `fs/promises` or `createReadStream`. The sync version stalls every other in-flight request while the OS reads the file.

### 2. Forgetting `res.end()`

```js
// WRONG — client hangs, TCP connection never closes
res.writeHead(200);
res.write('<h1>Hello</h1>');
// forgot res.end()
```

Fix: always call `res.end()`, even if the body is empty. If an error in the handler prevents you from reaching it, wrap the handler in a `.catch()` that ends the response (as in the artifact above).

### 3. Setting headers after the first write

```js
// WRONG — throws: "Cannot set headers after they are sent"
res.write('some data');
res.setHeader('Content-Type', 'text/plain'); // too late
```

Fix: all `setHeader`, `writeHead`, `statusCode`, `statusMessage` calls must happen before the first `write` or `end`.

### 4. Concatenating binary data with `+=`

```js
// WRONG for anything that might not be valid UTF-8
let body = '';
req.on('data', (chunk) => { body += chunk; }); // implicit toString()
```

Fix: collect chunks into an array and use `Buffer.concat`:

```js
const chunks = [];
req.on('data', (chunk) => chunks.push(chunk));
req.on('end', () => {
  const body = Buffer.concat(chunks);
  // Now parse: JSON.parse(body.toString('utf8')) or pass to your parser
});
```

### 5. Using `Content-Length` with a string body

```js
// WRONG — string length is characters, not bytes
res.setHeader('Content-Length', body.length);
```

Fix: use `Buffer.byteLength`:

```js
const buf = Buffer.from(body, 'utf8');
res.setHeader('Content-Length', buf.byteLength);
res.end(buf);
```

For multi-byte characters (emoji, CJK text) the difference between `.length` and `.byteLength` can be significant.

### 6. Ignoring the `'error'` event on streams

```js
// WRONG — if the file is deleted mid-read, this throws an uncaught exception
const stream = fs.createReadStream(filePath);
stream.pipe(res);
```

Fix: always attach an `'error'` handler before piping:

```js
const stream = fs.createReadStream(filePath);
stream.on('error', (err) => {
  console.error(err);
  res.destroy(err);
});
stream.pipe(res);
```

### 7. Listener leaks

```js
// WRONG — registers a new listener on every request, never cleans up
server.on('request', (req, res) => {
  someEmitter.on('data', processData); // leaks on every request
});
```

Fix: attach long-lived listeners once at startup, or use `once` for single-fire events, or remove them with `emitter.off(event, fn)` when done.

### 8. Skipping the path traversal guard

A URL like `/../../../etc/passwd` can escape your serve root if you blindly join the URL to the root directory. Always resolve to an absolute path and verify the result starts with your serve root.

### 9. Using `http` for HTTPS requests

```js
// WRONG — modern Node throws ERR_INVALID_PROTOCOL
import http from 'node:http';
http.get('https://api.example.com/data', ...);
```

Fix: import `https` for HTTPS URLs. Same API, different module. Or use the built-in `fetch` (available in recent Node versions) which handles both transparently.

---

## Terms used

**`fs/promises`** — the Promise-based variant of Node's filesystem module. Same operations as callback-style `fs`, but returning Promises compatible with `async/await`.

**`fs.createReadStream`** — creates a readable stream that reads a file incrementally in chunks rather than loading it entirely into memory. Essential for serving large files.

**`path.resolve`** — converts a sequence of path segments into an absolute path, starting from the current working directory when no absolute segment is given.

**`path.join`** — joins path segments using the platform separator without resolving to an absolute path.

**`IncomingMessage`** — the `req` object in an `http` handler. A readable stream representing the inbound request: method, URL, headers, and body.

**`ServerResponse`** — the `res` object in an `http` handler. A writable stream used to send the response: status, headers, and body.

**`Buffer`** — Node's type for raw binary data, built on `Uint8Array`. Stores bytes outside the V8 heap, with encoding-aware string conversion methods.

**`Buffer.byteLength`** — the number of bytes a string occupies in a given encoding. Not the same as `.length`, which counts code units.

**`Buffer.concat`** — merges an array of `Buffer` objects into one. The correct way to accumulate streamed binary data.

**`EventEmitter`** — the base class in `node:events` for objects that publish named events. Listeners register with `.on(event, fn)`, fire once with `.once(event, fn)`, and are removed with `.off(event, fn)`. `emit(event, ...args)` is synchronous.

**`'error'` event contract** — the Node convention that emitting `'error'` with no registered `'error'` listener throws an uncaught exception. Always attach an `'error'` handler to streams, servers, and sockets.

**Listener leak** — listeners added to an `EventEmitter` repeatedly without removal, eventually triggering Node's `MaxListenersExceededWarning` (default threshold: 10).

**`promisify`** — a `node:util` utility that wraps a Node-style callback function `(err, result) => void` and returns a Promise-returning version.

**`pipe`** — the readable stream method that connects a readable source to a writable destination, automatically managing flow control (backpressure). See rung 6 for the deep treatment.

**`writeHead`** — the `ServerResponse` method that sets status code and headers in a single call. Must be called before any body data is written.

**MIME type** — a two-part identifier like `text/html` or `image/png` that tells the client how to interpret a response body. Sent via the `Content-Type` header.

**Path traversal** — an attack where a URL contains `..` segments that, when joined to a serve root, resolve outside it. Mitigated by resolving to an absolute path and checking that it starts with the root.

---

## Going deeper

You have now spoken HTTP at the socket level, handled files without loading them fully into memory, and wired up structured event-driven logging — no npm install required. Threads to pull on:

**`fs/promises` in full** — richer methods than `stat` and `readFile`: `readdir`, `mkdir`, `rename`, `copyFile`, `watch`. Build a file-watcher that emits events through an `EventEmitter` whenever a directory changes.

**`http.ClientRequest` and agents** — Node's HTTP client pools TCP connections via `http.Agent`. Understanding keep-alive pooling explains why `Connection: keep-alive` matters for service-to-service calls and why leaking requests (never calling `req.end()`) exhausts the pool.

**Content negotiation** — add an `Accept` header parser so your server serves JSON or HTML depending on what the client requests. This exercises header parsing and teaches you what Express's `res.format` does internally.

**The `net` module** — one level below `http`. Creating a raw TCP server with `net.createServer` and speaking a line-based protocol over it cements the understanding that HTTP is just text over TCP.

**Rung 6 — Streams and Backpressure** — you used `stream.pipe(res)` here without fully understanding what happens when the client reads slower than the disk produces. Rung 6 covers the `drain` event, `highWaterMark`, and why ignoring backpressure eventually fills RAM. The pipe you wrote is correct, but you do not yet know *why* — rung 6 fixes that.

---

## Check yourself

1. Why is `fs.readFileSync` acceptable at startup but not inside a request handler?
2. `req` and `res` in an `http` handler are both streams — which kind is each, and what does that imply about the request body when your handler first runs?
3. You accumulate a POST body with `body += chunk`. When does this silently corrupt data, and what is the correct pattern?
4. What happens if a stream emits `'error'` and nothing is listening? Why did Node choose that behavior?
5. In `safePath()`, why is resolving to an absolute path and checking `startsWith(SERVE_ROOT)` sufficient to block `/../../etc/passwd`?

<details><summary>Answers</summary>

1. At startup nothing else is running, so blocking is harmless and the code is simpler. In a request handler, the sync call occupies the single JS thread, so *every* concurrent request stalls until the OS returns — the event loop cannot turn.
2. `req` is a readable stream, `res` is a writable stream. The handler fires when the request *head* has been parsed — the body has not arrived yet and must be consumed via `'data'` events or piping.
3. It corrupts data whenever chunks are not valid UTF-8 (binary uploads, images, compressed payloads), because `+=` implicitly calls `.toString('utf8')` on each chunk — and a multi-byte character split across a chunk boundary is mangled. Correct pattern: push chunks into an array and `Buffer.concat(chunks)` on `'end'`.
4. Node throws it as an uncaught exception and crashes the process (unless `process.on('uncaughtException')` intercepts). Deliberate design: silently swallowing errors is worse than crashing loudly.
5. `path.resolve` collapses all `..` segments into a canonical absolute path. If the canonical result still begins with the serve root (plus a separator), no amount of `..` trickery in the original URL can point outside it; anything that escaped resolves to a path failing the prefix check.

</details>

---

## TL;DR

- Three `fs` flavors, same syscalls: **sync** (startup/scripts only), **callback** (legacy), **`fs/promises`** (default for new code); `createReadStream` for anything big.
- Never string-concat paths — `path.join`/`path.resolve`, and pin a serve root with `resolve` + `startsWith` prefix check to block traversal.
- `req` is a readable stream (body arrives later), `res` is a writable stream (headers sealed at first write); nothing finishes until `res.end()`.
- `Buffer` is raw bytes outside the V8 heap; accumulate binary with `Buffer.concat(chunks)`, never `+=`.
- `Content-Length` counts bytes: use `Buffer.byteLength`, not `.length`.
- `emit` is synchronous, in registration order — event *delivery* from I/O is async, the emitter is not.
- An `'error'` event with no listener crashes the process — attach `'error'` handlers to every stream, server, and socket.
- More than 10 listeners on one event triggers a leak warning; attach long-lived listeners once, use `once` for single-fire, `off` to clean up.
- `http` and `https` are separate modules with the same API; built-in `fetch` handles both.
- Everything Express does — routing, MIME types, static serving, error pages — is a thin layer over exactly these primitives.
