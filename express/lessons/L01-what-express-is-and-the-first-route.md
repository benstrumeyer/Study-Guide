# What Express Is and the First Route
> **Thin layer, huge leverage**: Express turns Node's verbose HTTP machinery into declarative routes you can read at a glance.

**Tier:** Beginner  ·  **Lesson handle:** Stand up a running Express server with three routes (a JSON endpoint, a plain-text endpoint, and one that sets a non-200 status) and hit each one with curl or a browser, reading the actual status line and body back.

---

## Intuition

Imagine you are running a small post office. Every package that arrives needs to be routed to the right destination. Without any system, you would have to inspect every package manually, write your own sorting logic, handle every edge case yourself, and invent your own way to communicate errors back to senders. That is roughly what writing an HTTP server in raw Node.js feels like.

Now imagine the post office installs a sorting machine. You still write the rules — "packages labeled FRAGILE go here, packages for zip code 90210 go there" — but the machine handles reception, reads the labels, finds your matching rule, and routes accordingly. You only write the part that matters: the rules.

Express is that sorting machine for HTTP requests.

The rules are called **routes**. A route says: "When a request arrives using method GET at the path /hello, run this function." Express reads the incoming request, finds the first route that matches both the method and the path, and hands control to your handler function. Your handler decides what to write back.

That is the whole mental model. Everything else in Express — middleware, routers, error handlers — is an elaboration on this core idea. But if you internalize "method + path => handler," you have the foundation.

---

## What's actually happening

### Node's raw HTTP server

Node ships with a built-in `http` module. You can build a complete web server with it and zero dependencies:

```js
const http = require('http');

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello');
  } else if (req.method === 'GET' && req.url === '/about') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('About page');
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not found');
  }
});

server.listen(3000);
```

This works. But notice what you are doing manually:
- Checking `req.method` on every handler
- Checking `req.url` on every handler
- Setting `Content-Type` headers yourself
- Writing `res.writeHead` before every `res.end`
- Managing the if/else chain that grows unbounded as routes multiply

As your app grows, that single callback becomes hundreds of lines of nested conditionals. Adding a URL parameter like `/users/42` requires you to write your own string-parsing logic. There is no structure imposed — just you and a big function.

### What Express actually is

Express is a package (`npm install express`) that wraps around Node's `http.createServer`. Internally it still calls `createServer` — Express is not a replacement for Node's networking; it is a thin library on top of it.

When you call `express()`, you get back an object (conventionally named `app`) that is, at its core, a function with signature `(req, res) => void`. That function is what you hand to `http.createServer`. Express takes the incoming `req` and `res` objects from Node and decorates them with extra methods — `res.json()`, `res.send()`, `res.status()`, `req.params`, `req.query`, and many more — before running your handlers.

The routing table is a list of registered route entries. When a request arrives, Express walks that list top to bottom and runs the first entry whose method and path pattern match. If nothing matches, it falls through to a built-in 404 handler (which you can override).

### The three pieces of a route

Every Express route has three components:

1. **Method** — the HTTP verb: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, etc. You call the matching method on `app`: `app.get(...)`, `app.post(...)`, etc. There is also `app.all(...)` which matches any verb.

2. **Path** — a string (or pattern) that the URL must match. `/` matches the root. `/hello` matches exactly that path. Later you will learn that `/users/:id` matches any `/users/something` and captures `something` as a parameter — but for now, think of paths as literal strings.

3. **Handler** — a function with the signature `(req, res) => void`. You receive the request object and the response object. You must write something to `res` before returning, or the client will hang waiting for a response that never arrives.

```js
app.get('/hello', (req, res) => {
  res.send('Hello, world');
});
//   ^      ^               ^
// method  path           handler
```

### The response methods you need right now

Express decorates `res` with several convenience methods. The key ones for this lesson:

**`res.send(body)`** — Send a response body. Express infers `Content-Type` from the type of `body`. A string gets `text/html`. A Buffer gets `application/octet-stream`. You can also pass an object, but `res.json()` is more explicit for that purpose.

**`res.json(object)`** — Serialize the argument to JSON, set `Content-Type: application/json`, and send. Always use this for API endpoints returning structured data. Never use `JSON.stringify` + `res.send` manually when `res.json` exists.

**`res.status(code)`** — Set the HTTP status code. This method returns `res` itself, so you can chain it: `res.status(404).send('Not found')`. If you never call `res.status()`, Express defaults to `200 OK`.

**`res.sendStatus(code)`** — Set the status code AND send the standard reason phrase as the body in one call. `res.sendStatus(404)` sends a `404` response with the body `"Not Found"`. Useful for quick endpoints where the body content doesn't matter.

The important rule: **call `res.status()` before you call `res.send()` or `res.json()`**. Status and headers must be written before the body. Express enforces this: calling `res.send()` flushes headers, and any subsequent call on the same request will either throw or be silently ignored. More on this in Lesson 4.

### app.listen

```js
app.listen(port, callback)
```

Under the hood, Express calls `http.createServer(app).listen(port, callback)`. The callback is optional and fires once the server is bound and ready to accept connections. Convention is to log a message there so you know the server started cleanly.

---

## The workflow (copy this)

Follow these steps exactly. Do not skip ahead.

**1. Create a project directory and enter it.**

```bash
mkdir express-first-route
cd express-first-route
```

**2. Initialize a Node project.**

```bash
npm init -y
```

This creates `package.json`. The `-y` flag accepts all defaults. You can edit the file later.

**3. Install Express.**

```bash
npm install express
```

This downloads Express and its dependencies into `node_modules/` and records the dependency in `package.json`. Check `package.json` after — you should see `"express"` under `dependencies`. Do not install it as a dev dependency (`--save-dev`); it is a runtime dependency.

**4. Create your server file.**

Create a file named `server.js` in the project root. This is where you will write your application.

**5. Write the application (see "Produce the artifact" below).**

**6. Start the server.**

```bash
node server.js
```

You should see the startup log message you wrote in the `app.listen` callback. The terminal will appear to hang — that is correct. The server is running and waiting for requests.

**7. Hit each route.**

Open a second terminal window (leave the server running). Use `curl` to test:

```bash
# Route 1 — JSON endpoint
curl -i http://localhost:3000/

# Route 2 — plain text endpoint
curl -i http://localhost:3000/hello

# Route 3 — non-200 status
curl -i http://localhost:3000/gone
```

The `-i` flag tells curl to print response headers, including the status line. Read those headers. Confirm the status code matches what your code set. Confirm `Content-Type` matches the response method you used (`application/json` vs `text/plain`).

**8. Verify with a browser (optional but recommended).**

Open `http://localhost:3000/` in your browser. Open DevTools (F12), go to the Network tab, click the request, and read the Headers panel. You will see the status code and response headers there as well. This builds the habit of inspecting what the server actually sends, not just what the browser renders.

**9. Stop the server.**

Press `Ctrl+C` in the terminal where the server is running.

---

## Produce the artifact

Fill in the skeleton below. Do not copy it blindly — read each line, understand it, then type it.

```js
// server.js

const express = require('express');

const app = express();
const PORT = 3000;

// Route 1: JSON endpoint
// GET /
// Returns a JSON object with a message and the current timestamp.
app.get('/', (req, res) => {
  res.json({
    message: 'Welcome to my Express server',
    timestamp: new Date().toISOString(),
  });
});

// Route 2: Plain-text endpoint
// GET /hello
// Returns a plain-text greeting.
app.get('/hello', (req, res) => {
  res.send('Hello, world! This is plain text.');
});

// Route 3: Non-200 status
// GET /gone
// Simulates a resource that has been permanently removed (410 Gone).
app.get('/gone', (req, res) => {
  res.status(410).json({
    error: 'Gone',
    message: 'This resource no longer exists.',
  });
});

// Start the server
app.listen(PORT, () => {
  console.log(`Server is running on http://localhost:${PORT}`);
});
```

### What each part does

**`require('express')`** — Import the Express package you installed. This gives you the `express` factory function.

**`express()`** — Call the factory to create an application instance. Conventionally stored in a variable named `app`. Each call creates a new, independent application.

**`app.get('/', handler)`** — Register a route: match `GET` requests to the path `/` and run `handler`. The handler receives `req` (the incoming request) and `res` (the outgoing response).

**`res.json({...})`** — Serialize the object to JSON, set `Content-Type: application/json; charset=utf-8`, set status 200 (the default), and send. The response is complete after this call.

**`res.send('...')`** — Send a string body. Express sets `Content-Type: text/html; charset=utf-8` by default for string arguments. If you want `text/plain` explicitly, you can set it with `res.type('text')` before calling `res.send`, or use `res.set('Content-Type', 'text/plain')`. For this exercise the distinction between `text/html` and `text/plain` is cosmetic — the browser will render it fine either way.

**`res.status(410).json({...})`** — Chain status and json. `res.status(410)` returns `res`, so `.json(...)` is called on the same response object. This is the idiomatic Express pattern.

**`app.listen(PORT, callback)`** — Bind the server to port 3000. The callback fires once the server is ready. This line must come after your routes are registered — if you call `app.listen` before registering routes, requests that arrive in the narrow window before routes are added might not match, though in practice for a local dev server this rarely matters. Still, convention puts `listen` last.

### Expected curl output

After running `curl -i http://localhost:3000/`:

```
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
...

{"message":"Welcome to my Express server","timestamp":"2026-06-13T..."}
```

After running `curl -i http://localhost:3000/gone`:

```
HTTP/1.1 410 Gone
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
...

{"error":"Gone","message":"This resource no longer exists."}
```

Those status lines — `200 OK`, `410 Gone` — are the proof. If you see them, your routes work.

### Stretch: add a fourth route yourself

Before moving on, add a route at `GET /health` that returns a JSON object `{ status: 'ok' }` with status `200`. Then test it with curl. This is a common real-world pattern used by load balancers and monitoring systems to check that a service is alive. Writing it yourself rather than just reading it cements the pattern.

---

## Pitfalls

### Pitfall 1: `Cannot GET /` — you forgot to register a route for that path

**Symptom:** curl returns `404 Not Found` with the body `Cannot GET /`.

**Cause:** Express's built-in 404 handler fired because no registered route matched. Common reasons: you registered `app.get('/hello')` but forgot `app.get('/')`, or there is a typo in the path string (`/Helo` instead of `/hello`).

**Fix:** Check that the path string in your `app.get(...)` call exactly matches the URL you are requesting, including case. Paths are case-sensitive by default.

---

### Pitfall 2: The server starts but immediately exits

**Symptom:** You run `node server.js` and the process exits right away with no error.

**Cause:** You forgot to call `app.listen`. Without it, Node runs your file top to bottom, registers the routes (which is just adding entries to an in-memory list), then exits because there is nothing keeping the event loop alive.

**Fix:** Make sure `app.listen(PORT, callback)` is present and is being called. It is what tells Node to keep the process alive and accept connections.

---

### Pitfall 3: `Error: listen EADDRINUSE :::3000`

**Symptom:** The server fails to start with a message about the address already being in use.

**Cause:** Something else is already listening on port 3000 — possibly a previous run of your server that you did not stop, or another application.

**Fix:** Stop the other process. On macOS/Linux: `lsof -ti :3000 | xargs kill`. On Windows: `netstat -ano | findstr :3000` to find the PID, then `taskkill /PID <pid> /F`. Alternatively, change `PORT` in your file to `3001` or another free port.

---

### Pitfall 4: Calling `res.send()` twice — the double-response bug

**Symptom:** The server logs an error like `Cannot set headers after they are sent to the client` or `ERR_HTTP_HEADERS_SENT`.

**Cause:** Your handler called a response method more than once on the same request. For example:

```js
app.get('/oops', (req, res) => {
  res.send('First response');
  res.send('Second response'); // This throws
});
```

Node's HTTP layer only allows you to write headers and status once. The first `res.send()` commits and sends the response. The second one tries to set headers that are already sent.

**Fix:** Make sure each code path through your handler calls exactly one response method and then returns. Guard with early returns:

```js
app.get('/safe', (req, res) => {
  if (someCondition) {
    res.status(400).send('Bad');
    return; // <-- critical: stop execution here
  }
  res.send('Good');
});
```

This is one of the most common beginner bugs in Express. Internalizing it now saves you hours later.

---

### Pitfall 5: Confusing `res.send()` and `res.json()` for objects

**Symptom:** You pass an object to `res.send(myObject)` and receive `[object Object]` as the body.

**Cause:** `res.send()` stringifies objects using JavaScript's default `.toString()`, which produces `[object Object]`. It does not JSON-serialize them.

**Fix:** Use `res.json(myObject)` whenever you are sending structured data. Reserve `res.send()` for strings, Buffers, and cases where you are explicitly handling the serialization yourself.

---

### Pitfall 6: `require('express')` fails with `Cannot find module 'express'`

**Symptom:** The server throws this error immediately on startup.

**Cause:** You forgot to run `npm install express`, or you created `server.js` outside the directory where you ran `npm install`, so the `node_modules/` folder is not accessible.

**Fix:** Make sure you are in the project directory (the one containing `package.json` and `node_modules/`) and that `npm install express` has been run there. Run `ls node_modules | grep express` (or `dir node_modules` on Windows) to verify the package is present.

---

### Pitfall 7: Route order matters (even though it is not obvious yet)

**Symptom:** A route that you expected to match is being skipped or not responding correctly.

**Cause:** Express matches routes top to bottom and stops at the first match. If you have two routes that could both match a request, the one registered first wins.

**Note:** This lesson only uses distinct, non-overlapping paths, so you will not hit this in the artifact above. But keep it in the back of your mind — it is the central topic of Lesson 3, and developers who do not internalize it produce bugs that are very hard to diagnose.

---

## Terms used

**Express** — A minimal, unopinionated Node.js web framework that provides routing, middleware support, and HTTP utility methods on top of Node's built-in `http` module. It does not impose a folder structure or architectural pattern.

**Route** — A declaration that maps an HTTP method and a URL path to a handler function. When a request matches, Express runs the handler.

**Handler** — A function with the signature `(req, res) => void` (and optionally `next`, covered in Lesson 3). It receives the decorated request and response objects and is responsible for sending exactly one response.

**`app`** — The Express application instance returned by calling `express()`. It is itself a function that can be passed to `http.createServer`. It holds the routing table and middleware stack.

**`req`** (request) — The first argument to a handler. An enhanced version of Node's `http.IncomingMessage`, decorated by Express with additional properties like `req.params`, `req.query`, and `req.body` (the last one requires a parser, covered in Lesson 5).

**`res`** (response) — The second argument to a handler. An enhanced version of Node's `http.ServerResponse`, decorated by Express with `res.json()`, `res.send()`, `res.status()`, `res.redirect()`, and more.

**`res.send(body)`** — Send the HTTP response body. Infers `Content-Type` from the argument type. Finalizes the response.

**`res.json(object)`** — JSON-serialize the argument, set `Content-Type: application/json`, and send. Finalizes the response.

**`res.status(code)`** — Set the HTTP status code. Returns `res` for chaining. Must be called before `res.send()` or `res.json()`.

**`res.sendStatus(code)`** — Set the status code and send the standard status text as the body in a single call.

**`app.listen(port, callback)`** — Start the HTTP server and bind it to the given port. The optional callback fires when the server is ready to accept connections.

**HTTP status code** — A three-digit number in the response that communicates the outcome of the request. `200` means success. `404` means not found. `410` means the resource is permanently gone. `500` means internal server error. The full list is standardized in RFC 9110; check MDN or the RFC for authoritative definitions.

**`Content-Type`** — An HTTP response header that tells the client what format the body is in. `application/json` signals structured JSON data. `text/plain` signals unformatted text. `text/html` signals HTML markup. Clients use this header to decide how to parse and display the body.

**Port** — A number (0–65535) that identifies a specific network endpoint on a machine. HTTP conventionally uses port 80; HTTPS uses 443. During development you pick an unprivileged port like 3000, 8080, or similar to avoid requiring administrator privileges.

**`node_modules/`** — The directory where `npm install` places downloaded packages and their dependencies. You should never commit this directory to version control; add it to `.gitignore`.

**Event loop** — Node.js's concurrency model: a single-threaded loop that picks up and handles asynchronous events (network I/O, timers, etc.). `app.listen` registers a network listener that keeps the event loop alive, which is why the process does not exit.

---

## Going deeper

You now understand Express's foundational abstraction: routes are method + path => handler, and `app` is just a function wrapping Node's HTTP server. You can stand up a server, declare routes, and confirm they respond correctly.

Here is what to study next, in order:

**Immediately useful:** The Express docs on [Basic Routing](https://expressjs.com/en/starter/basic-routing.html) and [Response methods](https://expressjs.com/en/4x/api.html#res). Skim the full list of `res` methods — you will recognize what you used here and discover what you will need later (`res.redirect`, `res.download`, `res.set`, etc.). Verify the docs match the version you installed.

**Deepen your Node mental model:** Read through Node's `http` module docs. Try writing the same three endpoints using raw `http.createServer` with no Express. The tedium you experience is precisely what Express eliminates.

**Practice extension:**
- Add a `POST /echo` route that — for now — ignores the request body and returns `{ received: true }`. (You cannot actually read the body yet; that is Lesson 5. But registering a POST route and hitting it with `curl -X POST http://localhost:3000/echo` is good practice.)
- Change the port to an environment variable: `const PORT = process.env.PORT || 3000`. This is how real applications read configuration, and it sets up a concept you will formalize in Lesson 8.

**Bridge to Lesson 2:** Your three routes all use literal, static paths. Real applications need dynamic paths — `/users/42`, `/products/abc-123`, `/posts/2026-01-15` — where part of the path is a variable. Lesson 2 covers URL parameters (`req.params`), query strings (`req.query`), and how to carve a growing app into self-contained Router modules so a single `server.js` file does not become unmanageable. The foundation you built here — method, path, handler — is exactly what you will extend there.
