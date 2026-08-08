# Structuring a Real App in Layers
> **HTTP at the edges, logic in the middle**: Keep Express-specific objects out of your domain — routes orchestrate, services decide, data layers persist.

**Tier:** Advanced  ·  **Lesson handle:** Refactor a single-file app into route, service, and data layers where the service contains zero references to req/res, the app module is exported separately from the listen call, and configuration is read from the environment.

---

## Intuition

Picture a restaurant kitchen.

The waiter takes your order using the language of the dining room — "table seven wants the salmon, medium, no capers." The waiter does not know how to cook salmon. They carry the order to the pass-through window and hand it to a chef. The chef knows cooking. They don't care whether you're at table seven or sitting at the bar, whether you ordered by talking to a waiter or writing it on a slip of paper. They receive ingredients and instructions, produce food. A prep cook handles raw protein storage, knife work, mise en place — they don't care about the dining room or the final plate either.

Three roles. Three different vocabularies. Deliberately separated.

In Express, the waiter is your **route handler (controller)**. The chef is your **service**. The prep cook is your **data layer (repository)**. The rule that makes the whole system maintainable is simple: the chef never looks out into the dining room. Services never touch `req` or `res`. If your service function accepts an Express request object as a parameter, you have hired a chef who needs to see the customer's face before they'll cook. That is a coupling that will cost you later — when you try to call the same logic from a CLI script, a test runner, a message queue consumer, or a cron job, none of which have a request object.

The other two separations — app definition from server bootstrap, and configuration from code — follow from the same instinct: each piece should be usable independently, testable independently, and swappable without rewriting everything else.

---

## What's Actually Happening

### The three-layer contract

**Routes / Controllers** live in the HTTP layer. They own exactly one responsibility: translate an HTTP request into a plain function call, and translate the function's return value (or thrown error) back into an HTTP response. A controller that is doing its job well looks almost boring — read inputs, call service, send response.

```js
// routes/items.js — thin controller, nothing business-logic-shaped here
router.post('/', async (req, res, next) => {
  try {
    const item = await itemService.createItem(req.body);
    res.status(201).json(item);
  } catch (err) {
    next(err);
  }
});
```

**Services** live in the domain layer. They contain the decisions your business actually cares about: validation beyond schema, authorization rules, orchestration of multiple data operations, side effects like sending email. They speak the language of your problem domain — items, orders, users — not the language of HTTP. Their function signatures take plain values and return plain values (or throw plain errors, never HTTP errors with status codes embedded).

```js
// services/itemService.js — pure domain logic, zero HTTP vocabulary
async function createItem(data) {
  if (!data.name || data.name.trim() === '') {
    throw new Error('Item name is required');  // domain error, not HTTP 400
  }
  return itemRepository.insert({ name: data.name.trim(), createdAt: new Date() });
}
```

**Repositories / Data layers** own persistence. They translate between your domain objects and whatever storage you use — a SQL database, a document store, a file system, an external API. The rest of the app thinks in domain terms (`findById`, `insert`, `listByUser`). The repository thinks in storage terms (`SELECT`, `collection.findOne`, `fs.readFile`).

```js
// repositories/itemRepository.js — only place that knows about storage
async function insert(item) {
  const [row] = await db('items').insert(item).returning('*');
  return row;
}
```

```mermaid
flowchart TD
    Req["HTTP Request"] --> Ctrl["Controller / Route<br/>(req, res)"]
    Ctrl --> Svc["Service<br/>(plain values in/out)"]
    Svc --> Repo["Repository<br/>(storage calls)"]
    Repo --> DB[("Database")]
    Ctrl -.->|"never"| DB
    Svc -.->|"never"| Ctrl
```
*Dependencies point one way — a service never imports Express, and a repository never sees `req`/`res`.*

### App vs. server bootstrap

Every Express tutorial starts the same way:

```js
const app = express();
// ... routes ...
app.listen(3000);
```

That last line is the problem. The moment `listen` is called inside your app module, the file is no longer importable without binding a port. Your test suite now has to either fight the port, mock `listen`, or restructure everything.

The fix is a two-file split. `app.js` (or `app/index.js`) builds and exports the Express application — middleware, routes, error handlers, all wired up, but no `listen` call anywhere. `server.js` (or `index.js` at the project root) imports the app and calls `listen`. One line. That's its whole job.

```js
// app.js
const express = require('express');
const app = express();
// attach middleware, routes, error handlers
module.exports = app;

// server.js
const app = require('./app');
const { PORT } = require('./config');
app.listen(PORT, () => console.log(`Listening on ${PORT}`));
```

Now your test suite can `require('./app')` and pass it directly to `supertest` — no ports involved at all.

### Configuration from the environment

Hardcoded values in source code — database connection strings, API keys, JWT secrets, port numbers, external service URLs — create at least three problems:

1. You cannot deploy to different environments (dev, staging, prod) without changing source files.
2. Secrets end up in version control.
3. Changing a value requires a code change and a redeploy rather than a config change and a restart.

The solution is the twelve-factor app principle: configuration lives in the environment, not in the code. In Node, that means `process.env`. A thin config module reads `process.env` at startup, provides defaults for non-sensitive values, and throws early if required values are missing — so you discover misconfiguration immediately at boot rather than at runtime when a request hits the broken code path.

```js
// config/index.js
module.exports = {
  PORT: process.env.PORT || 3000,
  DATABASE_URL: requireEnv('DATABASE_URL'),
  JWT_SECRET: requireEnv('JWT_SECRET'),
  NODE_ENV: process.env.NODE_ENV || 'development',
};

function requireEnv(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing required environment variable: ${name}`);
  return value;
}
```

In local development, you populate `process.env` from a `.env` file using a package like `dotenv` (which reads `.env` and sets variables before your config module runs). The `.env` file is gitignored. The `.env.example` file — with real keys, fake values — is committed and serves as documentation of what the environment needs.

### Folder-by-layer vs. folder-by-feature

Two common approaches:

**Folder-by-layer** groups all routes together, all services together, all repositories together:

```
src/
  routes/
    items.js
    users.js
  services/
    itemService.js
    userService.js
  repositories/
    itemRepository.js
    userRepository.js
```

This is simple to explain and works well for small apps. Its weakness is that a feature spans three directories — adding a new field to "items" means touching `routes/items.js`, `services/itemService.js`, and `repositories/itemRepository.js`. You navigate the entire tree for one change.

**Folder-by-feature** groups everything for one domain concept together:

```
src/
  items/
    items.router.js
    items.service.js
    items.repository.js
  users/
    users.router.js
    users.service.js
    users.repository.js
```

Changes to the "items" feature are localized to one directory. This scales better as the app grows and is increasingly the preferred pattern in the Node community. The layer separation still exists — it is expressed through file naming and import rules rather than directory hierarchy.

Either approach is valid. The important thing is consistency: pick one and enforce it. Mixed conventions are worse than either pure approach.

### Dependency injection vs. direct imports

In the examples above, services directly `require` their repository:

```js
// services/itemService.js
const itemRepository = require('../repositories/itemRepository');
```

This is **direct import (static dependency)**. It is simple and works. Its cost is that tests of `itemService` will call the real `itemRepository` unless you intercept the module system with something like `jest.mock`.

**Dependency injection** passes the dependency in as a parameter:

```js
// services/itemService.js
function makeItemService(itemRepository) {
  return {
    async createItem(data) { ... return itemRepository.insert(...); }
  };
}
module.exports = makeItemService;

// wiring in app.js
const itemRepository = require('./repositories/itemRepository');
const itemService = makeItemService(itemRepository);
```

With DI, your tests can pass a fake repository with no module system tricks:

```js
const fakeRepo = { insert: jest.fn().mockResolvedValue({ id: 1, name: 'test' }) };
const service = makeItemService(fakeRepo);
```

DI adds a small amount of wiring boilerplate. For most mid-size Express apps, direct imports with jest mocking are fine. DI becomes clearly worth it when you have many collaborators, when you need to swap implementations (in-memory vs. SQL for tests), or when you want to make dependencies explicit in function signatures as a form of documentation. Neither is universally right — choose deliberately.

---

## The Workflow (copy this)

This procedure converts a typical single-file Express app into a layered architecture. Follow the steps in order; each step leaves the app in a working state.

**1. Identify the starting point.**

You have a working (or nearly working) single-file app. It has routes, some logic, maybe direct `db` calls, and an `app.listen` at the bottom. Before touching anything, make sure you can start it and hit one route successfully. This is your baseline.

**2. Create the folder skeleton.**

```
mkdir -p src/config src/routes src/services src/repositories
touch src/config/index.js
touch src/app.js
touch server.js
```

**3. Extract configuration.**

Move all hardcoded values and `process.env` reads into `src/config/index.js`. Use the `requireEnv` pattern for secrets. Add `require('dotenv').config()` at the very top of `server.js` (before any other `require` that reads config). Create `.env` with local values and add it to `.gitignore`. Create `.env.example` with the same keys and placeholder values and commit it.

**4. Extract the data layer.**

Find every database call in your monolith (every `db.query(...)`, `Model.find(...)`, etc.) and move them into `src/repositories/`. Name functions after their intent — `findById`, `insert`, `listAll`, `update`, `remove`. Return plain objects, never Express responses. Verify: your repository files should have zero references to `req`, `res`, `next`, or `express`.

**5. Extract the service layer.**

Find every block of logic that is not purely "translate HTTP to function call" or "read/write storage." Move it into `src/services/`. Each service function accepts plain values (strings, numbers, plain objects) and returns plain values or throws plain errors. Wire the service to the repository via direct import or DI. Verify: your service files should have zero references to `req`, `res`, `next`, `express`, or HTTP status codes.

**6. Create route files.**

For each resource in your app, create `src/routes/<resource>.js`. In each file, create an Express Router, add route handlers that are now thin: read from `req`, call the service, send via `res`, forward errors with `next(err)`. Export the router.

**7. Build `src/app.js`.**

This file creates the Express app, attaches global middleware (body parsers, logging, etc.), mounts each router, and attaches the error-handling middleware. It does **not** call `app.listen`. It exports `app`.

```js
const express = require('express');
const itemsRouter = require('./routes/items');
const errorHandler = require('./middleware/errorHandler');

const app = express();
app.use(express.json());
app.use('/items', itemsRouter);
app.use(errorHandler);

module.exports = app;
```

**8. Build `server.js`.**

```js
require('dotenv').config();
const app = require('./src/app');
const { PORT } = require('./src/config');

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**9. Verify.**

Start the server: `node server.js`. Hit every route you had before. Behavior should be identical to the monolith. Then write (or run) a test that imports `app` directly — no `listen` needed — and confirm tests pass without binding a port.

**10. Audit the layer boundaries.**

Run a quick grep:

```bash
grep -r "req\." src/services/
grep -r "res\." src/services/
grep -r "status(" src/services/
```

If you get hits, you have leaked HTTP into the domain. Fix them before moving on.

---

## Produce the Artifact

Below is the target folder structure and the key files you need to produce. The domain is a simple "tasks" API with create, list, and delete operations. Fill in the marked sections.

```
my-app/
  .env                        # gitignored — local secrets
  .env.example                # committed — documents required vars
  server.js                   # only calls app.listen
  src/
    app.js                    # express setup, no listen
    config/
      index.js                # reads process.env, throws on missing
    routes/
      tasks.js                # thin router/controller
    services/
      taskService.js          # domain logic, zero HTTP
    repositories/
      taskRepository.js       # storage calls only
    middleware/
      errorHandler.js         # four-arg error middleware
```

### `.env.example`

```
PORT=3000
DATABASE_URL=postgres://localhost:5432/myapp
```

### `src/config/index.js`

```js
function requireEnv(name) {
  const val = process.env[name];
  if (!val) throw new Error(`Missing environment variable: ${name}`);
  return val;
}

module.exports = {
  PORT: parseInt(process.env.PORT || '3000', 10),
  DATABASE_URL: requireEnv('DATABASE_URL'),
  NODE_ENV: process.env.NODE_ENV || 'development',
};
```

### `src/repositories/taskRepository.js`

```js
// In a real app, import your db client here.
// For this exercise, use an in-memory store to keep it runnable without a DB.
const tasks = new Map();
let nextId = 1;

async function insert(task) {
  const id = nextId++;
  const record = { id, ...task, createdAt: new Date() };
  tasks.set(id, record);
  return record;
}

async function listAll() {
  return Array.from(tasks.values());
}

async function findById(id) {
  return tasks.get(id) ?? null;
}

async function remove(id) {
  const existed = tasks.has(id);
  tasks.delete(id);
  return existed;
}

module.exports = { insert, listAll, findById, remove };
```

### `src/services/taskService.js`

```js
// RULE: no req, res, or HTTP status codes anywhere in this file.
const taskRepository = require('../repositories/taskRepository');

async function createTask(data) {
  // Domain validation — not schema validation, but business rules
  if (!data || typeof data.title !== 'string' || data.title.trim() === '') {
    throw Object.assign(new Error('Task title is required'), { code: 'VALIDATION_ERROR' });
  }
  return taskRepository.insert({ title: data.title.trim() });
}

async function getAllTasks() {
  return taskRepository.listAll();
}

async function deleteTask(id) {
  const numericId = parseInt(id, 10);
  if (isNaN(numericId)) {
    throw Object.assign(new Error('Invalid task id'), { code: 'VALIDATION_ERROR' });
  }
  const deleted = await taskRepository.remove(numericId);
  if (!deleted) {
    throw Object.assign(new Error(`Task ${id} not found`), { code: 'NOT_FOUND' });
  }
}

module.exports = { createTask, getAllTasks, deleteTask };
```

### `src/routes/tasks.js`

```js
const { Router } = require('express');
const taskService = require('../services/taskService');

const router = Router();

router.get('/', async (req, res, next) => {
  try {
    const tasks = await taskService.getAllTasks();
    res.json(tasks);
  } catch (err) {
    next(err);
  }
});

router.post('/', async (req, res, next) => {
  try {
    const task = await taskService.createTask(req.body);
    res.status(201).json(task);
  } catch (err) {
    next(err);
  }
});

router.delete('/:id', async (req, res, next) => {
  try {
    await taskService.deleteTask(req.params.id);
    res.status(204).end();
  } catch (err) {
    next(err);
  }
});

module.exports = router;
```

### `src/middleware/errorHandler.js`

```js
// Maps domain error codes to HTTP status codes — this translation lives in HTTP layer
const STATUS_MAP = {
  VALIDATION_ERROR: 400,
  NOT_FOUND: 404,
  UNAUTHORIZED: 401,
  FORBIDDEN: 403,
};

// eslint-disable-next-line no-unused-vars
function errorHandler(err, req, res, next) {
  const status = STATUS_MAP[err.code] || 500;
  const body = {
    error: err.message || 'Internal server error',
    ...(process.env.NODE_ENV !== 'production' && { stack: err.stack }),
  };
  res.status(status).json(body);
}

module.exports = errorHandler;
```

### `src/app.js`

```js
const express = require('express');
const tasksRouter = require('./routes/tasks');
const errorHandler = require('./middleware/errorHandler');

const app = express();

app.use(express.json());

app.get('/health', (req, res) => res.json({ status: 'ok' }));
app.use('/tasks', tasksRouter);

// Error handler must be last
app.use(errorHandler);

module.exports = app;
```

### `server.js`

```js
// Load env vars before any other require reads process.env
require('dotenv').config();

const app = require('./src/app');
const { PORT } = require('./src/config');

app.listen(PORT, () => {
  console.log(`Tasks API listening on http://localhost:${PORT}`);
});
```

### Manual verification

```bash
# Start
node server.js

# Create a task
curl -s -X POST http://localhost:3000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"write tests"}' | jq

# List
curl -s http://localhost:3000/tasks | jq

# Delete (use the id from create)
curl -s -X DELETE http://localhost:3000/tasks/1

# Trigger a validation error
curl -s -X POST http://localhost:3000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":""}' | jq
# Should return {"error":"Task title is required"} with 400

# Trigger a not-found error
curl -s -X DELETE http://localhost:3000/tasks/999 | jq
# Should return {"error":"Task 999 not found"} with 404
```

### The testability payoff

Because `app.js` exports the app without calling `listen`, you can write integration tests that drive real HTTP without binding a port:

```js
// tests/tasks.test.js (Jest + supertest)
const request = require('supertest');
const app = require('../src/app');

describe('POST /tasks', () => {
  it('creates a task and returns 201', async () => {
    const res = await request(app)
      .post('/tasks')
      .send({ title: 'buy milk' });
    expect(res.status).toBe(201);
    expect(res.body.title).toBe('buy milk');
    expect(res.body.id).toBeDefined();
  });

  it('returns 400 for empty title', async () => {
    const res = await request(app)
      .post('/tasks')
      .send({ title: '' });
    expect(res.status).toBe(400);
  });
});
```

No mock server. No `beforeAll(done => server.listen(..., done))`. No `afterAll(done => server.close(done))`. Supertest handles it internally because you gave it the app function, not a listening server.

---

## Pitfalls

### Pitfall 1: Leaking `req`/`res` into services

**Symptom:** Your service function signature includes a parameter named `req`, or the function calls `res.json(...)` or throws objects with `.status` properties.

**Why it hurts:** The service is now coupled to HTTP. You cannot call it from a background job, a test, a CLI, or a different framework without constructing a fake request object.

**Fix:** Services receive plain values (strings, numbers, plain objects, arrays). If a service needs something that lives on `req`, the controller extracts it first:

```js
// Wrong
async function createTask(req) {
  const title = req.body.title;
  const userId = req.user.id;  // from auth middleware
  ...
}

// Right
async function createTask(title, userId) { ... }

// In the controller:
await taskService.createTask(req.body.title, req.user.id);
```

### Pitfall 2: Calling `app.listen` inside `app.js`

**Symptom:** Your test suite prints "Listening on port 3000" when running, tests occasionally fail with `EADDRINUSE`, or you have to stub `listen` to avoid port binding.

**Fix:** Move `app.listen` to `server.js`. `app.js` exports only the configured app instance. This is a one-time refactor that pays dividends forever.

### Pitfall 3: Reading `process.env` at call time instead of startup

**Symptom:** Code like `const secret = process.env.JWT_SECRET` scattered throughout service files, read lazily inside functions.

**Why it hurts:** Misconfiguration is invisible until the code path executes — which might be rare. You can serve traffic for hours on a broken config.

**Fix:** Centralize all `process.env` access in `src/config/index.js`. Throw immediately on startup for required values. Every other file imports from config, not from `process.env` directly.

```js
// Wrong — scattered, lazy, silent on missing
function signToken(payload) {
  return jwt.sign(payload, process.env.JWT_SECRET);  // silent undefined
}

// Right — config throws at boot if missing
const { JWT_SECRET } = require('../config');
function signToken(payload) {
  return jwt.sign(payload, JWT_SECRET);
}
```

### Pitfall 4: Fat controllers that sneak logic into routes

**Symptom:** Your route file has conditionals, calculations, or multi-step workflows that don't look like "translate HTTP to function call."

**Why it hurts:** Logic that belongs in the service is now untestable without HTTP infrastructure, and it will be duplicated when a second entry point (cron, queue, CLI) needs the same behavior.

**Fix:** Ask: "Would I need to change this code if I replaced Express with Fastify?" If yes, it belongs in the service. Route handlers should look almost mechanical — read, call, respond.

### Pitfall 5: HTTP status codes appearing in service errors

**Symptom:** Service throws `{ status: 404, message: 'Not found' }` or a custom class with a `.statusCode` property.

**Why it hurts:** This is a subtler version of pitfall 1. The service now knows about HTTP, just expressed differently.

**Fix:** Services throw domain errors with a semantic `code` property (`NOT_FOUND`, `VALIDATION_ERROR`, `UNAUTHORIZED`). The error handler middleware — which lives in the HTTP layer — maps codes to status numbers. The service stays unaware of HTTP.

### Pitfall 6: Skipping the repository layer for "simple" apps

**Symptom:** Service functions contain direct database calls — `db.query('SELECT ...')` — reasoning that the repository is "just extra indirection."

**Why it hurts:** When the day comes to swap ORMs, switch databases, or add a cache layer, every service needs surgery instead of just the repository. When you want to write a unit test for the service, you have to mock the database driver rather than a simple repository interface.

**Fix:** Even if the repository is initially just a thin pass-through, create it. The indirection costs almost nothing to write and the decoupling costs a lot to add retroactively.

### Pitfall 7: Folder structure inconsistency mid-project

**Symptom:** Half the features are folder-by-layer, half are folder-by-feature because the team disagreed or someone just copied a StackOverflow example.

**Fix:** Decide on one convention before writing the second feature and document it in your project README or a lightweight ADR. Inconsistency is always worse than either pure convention.

---

## Terms Used

**Controller** — A route handler whose only job is translating between HTTP (req/res) and domain function calls. Sometimes called a "thin controller" to emphasize that it should contain no business logic.

**Service** — A framework-agnostic function or module that contains business logic. Never imports from Express or accepts req/res. Returns plain values and throws plain errors.

**Repository** — A module that encapsulates all data access for one resource. Its public interface speaks in domain terms; its implementation speaks in storage terms. Allows the rest of the app to be storage-agnostic.

**Data layer** — The set of repositories in an application; the persistence boundary of the system.

**Domain layer** — The set of services and the domain objects they work with. The "business logic" of the application, independent of any framework or protocol.

**HTTP layer** — Routes, controllers, middleware, and the Express app setup — everything that speaks HTTP vocabulary.

**App/server split** — The pattern of exporting the configured Express app from one module (`app.js`) and calling `listen` from a separate entry point (`server.js`), enabling the app to be imported into tests without binding a port.

**Twelve-factor config** — A methodology from the twelve-factor app principles stating that configuration should be stored in the environment, not in code.

**`requireEnv`** — A small utility function that reads a required environment variable and throws at startup if it is missing, surfacing misconfiguration immediately rather than lazily.

**Dependency injection (DI)** — Passing a collaborator object as a parameter rather than importing it directly, making it easy to substitute fakes in tests.

**Static dependency** — Importing a collaborator directly with `require`. Simple but makes the dependency harder to substitute in tests.

**Folder-by-layer** — A project structure where all files of the same type (routes, services, repositories) live in the same directory, grouped by their architectural role.

**Folder-by-feature** — A project structure where all files for one domain concept (tasks, users, orders) live in the same directory, grouped by what they do rather than how they do it.

**Domain error code** — A string constant on an error object (`err.code = 'NOT_FOUND'`) that expresses a business-level failure mode without embedding HTTP concepts. Translated to HTTP status codes in the error handler middleware.

**Supertest** — A Node.js testing library that accepts an Express app (or a function) and creates an in-process HTTP server for each test, allowing real HTTP request/response testing without managing a listening port.

---

## Going Deeper

**Validate at the boundary (L05 revisited).** Now that you have a clean architecture, revisit body parsing and validation from L05. The right home for schema validation (Zod, Joi, express-validator) is the route/controller layer — validate before calling the service so the service receives already-clean data. Some teams put validation in a dedicated middleware that runs before the controller; others put it inline. Either is fine as long as it happens before the service call, not inside it.

**Error handling revisited (L06 revisited).** Your error handler now has a more interesting job: it maps domain error codes to HTTP statuses. Audit it for completeness — do all codes map? What happens for an unmapped code? Should you log different things for 4xx vs 5xx?

**Testing this architecture.** The layered structure makes three kinds of tests natural: unit tests for services (with a fake repository), unit tests for repositories (with a test database), and integration tests for routes (with supertest driving the full app). Each layer is independently testable. Study the supertest documentation and explore how to structure a test suite that gives you fast feedback at each layer.

**Environment management tooling.** Look into `dotenv-safe` (validates that `.env` matches `.env.example`) and `envalid` (typed, documented environment validation) as more robust alternatives to hand-rolled `requireEnv`.

**Dependency injection frameworks.** If your app grows to dozens of services with complex interdependencies, manual DI wiring becomes tedious. Look into lightweight DI containers in the Node ecosystem — tools like `awilix` or `tsyringe` (if you move to TypeScript). They automate the wiring while preserving the testability benefits of explicit injection.

**TypeScript and this pattern.** This layered architecture maps naturally to TypeScript: repositories return typed domain objects, services accept and return typed values, controllers have typed request bodies (via generics or zod inference). L09 (security hardening and testing) will push you further into the discipline of typed, tested, hardened Express services.

> **Bridge to L09:** A well-structured app is a prerequisite for good security and good tests — you cannot meaningfully test what you cannot import, and you cannot harden what is tangled together. The next rung takes the clean architecture you built here and adds defense in depth: security headers, CORS policy, rate limiting, and a test suite that covers the unhappy paths where real vulnerabilities live.
