# Routing: Params, Queries, and Routers
> **Routes are more than strings**: dynamic segments, query filters, and modular routers turn a single file into a maintainable application.

**Tier:** Beginner  ·  **Lesson handle:** Build a small resource API (`/users` and `/users/:id`) where one router module owns all user routes, mounted under a prefix, with handlers that read both a path param and a query parameter and echo them back.

---

## Intuition

Think of a city's postal system. Every address has a fixed part — the street name — and a variable part — the house number. You don't design a separate mail route for every house on Oak Street; you design one route *to* Oak Street and let the number tell the carrier which door to knock on.

Express routing works exactly the same way. A static route like `/users` is Oak Street. A dynamic route like `/users/:id` is Oak Street with a house number slot. The `:id` is a placeholder, and Express fills it in from whatever the caller actually typed in the URL — `/users/42`, `/users/abc`, `/users/whatever` — and hands that captured value to your handler in `req.params.id`.

Query strings are a second, parallel addressing system. They live after the `?` in a URL and carry *filters and options*, not identity. `/users?role=admin&limit=10` is not asking for a different resource than `/users`; it is asking for the same resource with a narrower lens. Express parses that automatically and puts it in `req.query` — no extra work required.

Finally, imagine that the postal system grows from one city to ten cities. You do not want one master list that says "Oak Street is in Denver, Elm Street is in Boston, Pine Street is in…". You want each city to own its own directory, and the master system just knows which city handles which ZIP code prefix. Express routers are those city directories — self-contained modules that own a slice of the URL space, mounted under a prefix so the main app stays clean.

That three-part mental model — named params for identity, query strings for options, and routers for organization — is what this lesson builds.

---

## What's Actually Happening

### Route matching: top-to-bottom, first-match-wins

When a request arrives, Express walks through every registered route in the order you registered it. The first route whose method and path pattern both match wins. Everything after it is skipped — unless you explicitly pass control forward with `next()`, which is the subject of the next lesson.

This has a concrete consequence: **specificity does not win; position wins.** If you register a wildcard before a specific route, the wildcard consumes every request and the specific route is never reached.

```js
// WRONG order — the wildcard eats /users/stats
app.get('/users/:id',  handleById);   // matches /users/stats too!
app.get('/users/stats', handleStats); // dead code

// RIGHT order — specific first
app.get('/users/stats', handleStats); // matches /users/stats exactly
app.get('/users/:id',   handleById);  // everything else
```

Express does not rank routes by specificity. It runs them in declaration order. This is simple, predictable, and the source of a very common beginner bug — covered in Pitfalls below.

### Route parameters: `req.params`

A colon in a path segment begins a named parameter. `:id`, `:userId`, `:slug` — the name after the colon is the key Express uses when it populates `req.params`.

```
URL:     /users/42
Pattern: /users/:id
Result:  req.params = { id: '42' }
```

A few details worth internalizing:

- The captured value is **always a string**, even if the URL contains digits. `req.params.id` is `'42'`, not `42`. If you need a number, parse it: `Number(req.params.id)` or `parseInt(req.params.id, 10)`.
- You can have multiple params in one pattern: `/posts/:postId/comments/:commentId` yields `req.params = { postId: '…', commentId: '…' }`.
- A param matches exactly one path segment. It will not match a slash. `/users/:id` matches `/users/42` but not `/users/42/profile`.

There is also a wildcard syntax — `*` or the newer `(.*)` — but it matches greedily across slashes and is harder to reason about. Named params are almost always the right tool.

### Query strings: `req.query`

The query string is the part of the URL after `?`. It is a flat list of `key=value` pairs separated by `&`. Express parses it automatically (using the `qs` library internally, which supports nested structures, though flat is most common).

```
URL:     /users?role=admin&limit=10
Result:  req.query = { role: 'admin', limit: '10' }
```

Same caveat as params: **values are strings**. If you want `limit` as a number, convert it.

Query parameters are optional by nature. `req.query.role` is `undefined` if the caller did not supply it — not an error. Design your handlers to work with or without each query param, defaulting sensibly.

The conceptual distinction matters:
- **Path params** (`/users/:id`) identify *which* resource. They are mandatory parts of the URL structure.
- **Query params** (`?role=admin`) modify *how* you retrieve it. They are optional filters or options.

### `express.Router()`: mountable sub-applications

`express.Router()` creates a mini-Express application that has its own route and middleware stack. You build routes on it exactly as you would on `app`, then export it and mount it on the main `app` with `app.use('/prefix', router)`.

```js
// users.router.js
const router = express.Router();
router.get('/',    listUsers);   // handles GET /users
router.get('/:id', getUser);    // handles GET /users/:id
module.exports = router;

// app.js
const usersRouter = require('./users.router');
app.use('/users', usersRouter);
```

When the router handles its routes, path patterns are written *relative to the mount point*. The router does not know or care that it is mounted under `/users`; it just sees `/` and `/:id`. Express combines the mount prefix with the router's pattern at runtime.

This separation has three practical benefits:

1. **The main file stays short.** `app.js` becomes a list of mounts, not a list of every route.
2. **Modules are portable.** You can move a router to a different prefix by changing one `app.use` call.
3. **Teams can work in parallel.** A users router and an orders router can be developed independently without editing the same file.

---

## The Workflow (copy this)

Follow these steps in order. Each step has a verification you can run immediately.

**1. Initialize the project**

```bash
mkdir routing-demo && cd routing-demo
npm init -y
npm install express
```

Verify: `node_modules/express` exists.

**2. Create the file structure**

```
routing-demo/
  app.js          ← main entry point
  routes/
    users.js      ← users router module
```

```bash
mkdir routes
touch app.js routes/users.js
```

**3. Build the users router**

Open `routes/users.js` and write:

```js
const express = require('express');
const router = express.Router();

// GET /users?role=<role>
// Lists all users, optionally filtered by role
router.get('/', (req, res) => {
  const { role } = req.query;

  if (role) {
    return res.json({ message: `Listing users with role: ${role}` });
  }

  res.json({ message: 'Listing all users' });
});

// GET /users/stats
// Must come BEFORE /:id — see Pitfalls
router.get('/stats', (req, res) => {
  res.json({ totalUsers: 42, activeUsers: 37 });
});

// GET /users/:id?verbose=true
// Returns a single user by id
router.get('/:id', (req, res) => {
  const { id } = req.params;
  const verbose = req.query.verbose === 'true';

  const response = { id, name: `User ${id}` };

  if (verbose) {
    response.email = `user${id}@example.com`;
    response.createdAt = '2024-01-15';
  }

  res.json(response);
});

module.exports = router;
```

**4. Build the main app**

Open `app.js` and write:

```js
const express = require('express');
const usersRouter = require('./routes/users');

const app = express();

// Mount the users router under /users
// The router's '/' becomes /users
// The router's '/:id' becomes /users/:id
app.use('/users', usersRouter);

// Fallback for unknown routes
app.use((req, res) => {
  res.status(404).json({ error: `No route for ${req.method} ${req.url}` });
});

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

**5. Start the server and verify each route**

```bash
node app.js
```

In a second terminal, run these `curl` commands one at a time and observe the responses:

```bash
# List all users
curl http://localhost:3000/users
# {"message":"Listing all users"}

# Filter by role
curl "http://localhost:3000/users?role=admin"
# {"message":"Listing users with role: admin"}

# Stats endpoint (specific, registered before /:id)
curl http://localhost:3000/users/stats
# {"totalUsers":42,"activeUsers":37}

# Single user by id
curl http://localhost:3000/users/99
# {"id":"99","name":"User 99"}

# Single user — verbose mode via query param
curl "http://localhost:3000/users/99?verbose=true"
# {"id":"99","name":"User 99","email":"user99@example.com","createdAt":"2024-01-15"}

# Unknown route — hits the fallback
curl http://localhost:3000/orders
# {"error":"No route for GET /orders"}
```

Every response should match the comments above. If any do not, re-check step 3 for typos before continuing.

**6. Add a second router to prove modularity**

Create `routes/orders.js`:

```js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
  res.json({ message: 'Listing all orders' });
});

router.get('/:orderId', (req, res) => {
  res.json({ orderId: req.params.orderId });
});

module.exports = router;
```

Add two lines to `app.js` (before the fallback):

```js
const ordersRouter = require('./routes/orders');
app.use('/orders', ordersRouter);
```

Restart and verify:

```bash
curl http://localhost:3000/orders
# {"message":"Listing all orders"}

curl http://localhost:3000/orders/XYZ-001
# {"orderId":"XYZ-001"}
```

Notice that you added a complete second resource without touching the users router at all. The main file now has exactly two mount lines and will scale to ten resources without growing unmanageable.

---

## Produce the Artifact

The deliverable is a working three-file Express application with the structure shown below. Fill in any sections marked `// TODO` before calling it done.

**`app.js`** — mounts routers, no route logic here

```js
const express = require('express');
const usersRouter  = require('./routes/users');
const ordersRouter = require('./routes/orders');

const app = express();

app.use('/users',  usersRouter);
app.use('/orders', ordersRouter);

// 404 fallback
app.use((req, res) => {
  res.status(404).json({ error: `No route for ${req.method} ${req.url}` });
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

**`routes/users.js`** — owns everything under `/users`

```js
const express = require('express');
const router  = express.Router();

// GET /users           — list (optional ?role= filter)
// GET /users/stats     — aggregate, must precede /:id
// GET /users/:id       — single resource (optional ?verbose=true)

router.get('/', (req, res) => {
  const { role } = req.query;
  res.json(role
    ? { message: `Listing users with role: ${role}` }
    : { message: 'Listing all users' }
  );
});

router.get('/stats', (req, res) => {
  res.json({ totalUsers: 42, activeUsers: 37 });
});

router.get('/:id', (req, res) => {
  const { id } = req.params;
  const verbose = req.query.verbose === 'true';
  const user = { id, name: `User ${id}` };
  if (verbose) {
    user.email = `user${id}@example.com`;
    user.createdAt = '2024-01-15';
  }
  res.json(user);
});

module.exports = router;
```

**`routes/orders.js`** — owns everything under `/orders`

```js
const express = require('express');
const router  = express.Router();

router.get('/', (req, res) => {
  res.json({ message: 'Listing all orders' });
});

router.get('/:orderId', (req, res) => {
  res.json({ orderId: req.params.orderId });
});

module.exports = router;
```

**Self-check checklist before moving on:**

- [ ] `GET /users` returns a list message
- [ ] `GET /users?role=admin` returns a role-filtered message
- [ ] `GET /users/stats` returns aggregate numbers (not a user with id "stats")
- [ ] `GET /users/42` returns `{ id: "42", name: "User 42" }`
- [ ] `GET /users/42?verbose=true` returns the extended user object
- [ ] `GET /orders` and `GET /orders/XYZ` both work
- [ ] `GET /unknown` returns a 404 JSON error

---

## Pitfalls

### 1. Wildcard param swallowing a specific route

**Symptom:** `GET /users/stats` returns `{ id: "stats", name: "User stats" }` instead of the stats object.

**Cause:** `/:id` was registered before `/stats`. Express matched it first because `:id` accepts any single segment — including the literal string "stats".

**Fix:** Register all literal (static) routes before parameterized ones within the same router.

```js
// CORRECT
router.get('/stats', handleStats);  // specific first
router.get('/:id',   handleById);   // param second

// WRONG
router.get('/:id',   handleById);   // eats /stats
router.get('/stats', handleStats);  // never reached
```

This is the single most common Express routing mistake. When in doubt, ask: "Could this literal string also be a valid value for my param?" If yes, the static route must come first.

### 2. Forgetting that params and query values are strings

**Symptom:** A comparison like `req.params.id === 42` always fails, or arithmetic on `req.query.limit` produces `NaN`.

**Cause:** Everything coming out of `req.params` and `req.query` is a string. `'42' === 42` is `false` in JavaScript.

**Fix:** Parse explicitly before using numerically.

```js
const id    = parseInt(req.params.id, 10);
const limit = parseInt(req.query.limit, 10) || 20; // default to 20
```

Use `Number.isNaN(id)` after parsing to detect invalid inputs early, rather than letting a bad value propagate silently.

### 3. Mounting the router at the wrong path prefix

**Symptom:** `GET /users/42` returns 404, but `GET /users//42` works, or routes under the router double-up the prefix.

**Cause:** The most common version of this is writing the mount prefix in the router itself *and* in `app.use`, so the effective path becomes `/users/users/:id`.

**Fix:** The router's routes should be written relative to the mount point. If you mount with `app.use('/users', router)`, the router writes `'/'` for the list and `'/:id'` for a single item — never `'/users'` or `'/users/:id'` inside the router.

```js
// app.js
app.use('/users', usersRouter);   // prefix declared here once

// routes/users.js
router.get('/',    listUsers);    // effective: GET /users
router.get('/:id', getUser);     // effective: GET /users/:id
// NOT: router.get('/users/:id', ...)  <-- would be GET /users/users/:id
```

### 4. Ignoring that `req.query` values can be arrays

**Symptom:** When a caller sends `?tag=js&tag=node`, your handler gets `[ 'js', 'node' ]` for `req.query.tag` instead of a single string.

**Cause:** `qs` (the query parser Express uses) turns repeated keys into arrays. This is correct behavior, but it surprises handlers that assume a string.

**Fix:** Defensively normalize before use.

```js
const tags = [].concat(req.query.tag || []);
// Always an array: [], ['js'], or ['js', 'node']
```

### 5. Trying to use a router before requiring it

**Symptom:** `Cannot read properties of undefined (reading 'get')` when calling `router.get(...)`.

**Cause:** You wrote `const router = express.Router` (missing the call parentheses) instead of `const router = express.Router()`.

**Fix:** Always include the invocation parentheses. `express.Router` is a factory function; calling it produces the router object.

### 6. Forgetting `module.exports` on the router file

**Symptom:** `app.use('/users', usersRouter)` silently does nothing, and all `/users` requests hit the 404 fallback.

**Cause:** The router file defines the router but never exports it. `require('./routes/users')` returns an empty object.

**Fix:** The last line of every router file must be:

```js
module.exports = router;
```

Make this a habit: write the export line immediately after `const router = express.Router()`, then fill in the routes between them.

---

## Terms Used

**Route parameter** — A named placeholder in a URL path pattern, prefixed with a colon (`:id`). Express captures the matching URL segment and makes it available as `req.params[name]`.

**`req.params`** — An object populated by Express with all named route parameters captured from the URL path. Values are always strings.

**Query string** — The portion of a URL after `?`, containing zero or more `key=value` pairs separated by `&`. Example: `?role=admin&limit=10`.

**`req.query`** — An object populated by Express with all key-value pairs parsed from the query string. Values are always strings (or arrays of strings for repeated keys).

**Static segment** — A literal, fixed portion of a URL path, such as `/users` or `/stats`. Must match exactly.

**Dynamic segment** — A parameterized portion of a URL path, written with a colon prefix (`:id`). Matches any single path segment.

**Route matching order** — Express evaluates registered routes in the order they were added. The first matching route wins; later routes are skipped unless `next()` is called.

**`express.Router()`** — A factory function that creates an isolated router instance with its own route stack. Behaves like a mini Express application that can be mounted onto a parent app.

**Mount point** — The path prefix supplied to `app.use(prefix, router)` that prefixes all of the router's routes. The router's own patterns are written relative to this prefix.

**`app.use(path, router)`** — Mounts a router (or any middleware) under a given path prefix. All requests whose URL starts with that prefix are forwarded to the router for handling.

**Fallback route** — A catch-all `app.use` handler registered last that handles any request not matched by earlier routes. Typically returns a 404 response.

---

## Going Deeper

With routing solid, the natural next question is: "What happens between the moment a request arrives and the moment my route handler runs?" The answer is middleware — and the insight is that your route handler *is* middleware, just the last one in the chain. Lesson 3 (The Middleware Model and Order) unpacks that pipeline in full, explaining how `next()` passes control forward, how order determines behavior, and how to build reusable middleware that cooperates through the `req` object. Everything you learned about routing order here will feel like a special case of the broader rule you learn there.

Before moving on, spend time with:

- **Express docs on routing** — the official guide covers regex params, router-level middleware, and `router.param()` hooks not covered here. The specifics of what syntax is supported can vary by version, so verify against current docs.
- **REST conventions** — the URLs you route to should follow conventions your callers can predict. The canonical REST URL shape (`/resources`, `/resources/:id`, `/resources/:id/sub-resources`) gives you a decision rule for when to use params vs nested paths vs query strings.
- **`router.route(path)`** — a chaining API that groups all HTTP methods for one path together, reducing repetition when a path handles `GET`, `POST`, and `DELETE`.
