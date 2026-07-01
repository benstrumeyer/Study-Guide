---
title: "Express — Node Web Framework: Dictionary"
tags: [express, node, backend, dictionary, reference]
---

# Express — Node Web Framework: Dictionary

Exhaustive, alphabetically sorted glossary of every term of art you will encounter when building with Express.js. One bolded term per entry, 1–3 sentences, with a brief inline example where it aids clarity. Version-specific limits or numbers are intentionally kept qualitative — verify current values in the official Express docs.

---

## A

**400 Bad Request**
The HTTP status code a server returns when the client's request is syntactically malformed or semantically invalid (e.g., missing a required field, wrong data type). In Express you send it with `res.status(400).json({ error: 'Invalid input' })`. It is the correct response after schema validation rejects a request body.

**401 Unauthorized**
The HTTP status code indicating the client has not provided valid credentials or has provided none at all. Despite the name, it is really about *authentication* — the server doesn't know who you are. You must include a `WWW-Authenticate` header alongside this response; Express does not add it automatically.

**403 Forbidden**
The HTTP status code returned when the server knows who the client is (authentication succeeded) but refuses to allow the action — an *authorization* failure. Example: a regular user trying to hit an admin-only endpoint gets a 403.

**app**
The object returned by calling `express()`. It holds the application's configuration, middleware stack, and route table, and exposes methods like `app.use()`, `app.get()`, `app.listen()`, and `app.set()`.

**app.delete()**
Registers a route handler for HTTP DELETE requests at a given path. Follows the same signature as `app.get()` — `app.delete('/posts/:id', handler)`.

**app.get() (route)**
Registers a route handler for HTTP GET requests at a specific path: `app.get('/users', listUsers)`. Not to be confused with `app.get(key)`, which reads an application setting.

**app.get() (setting)**
Reads a value previously stored with `app.set(key, value)`. Example: `app.get('env')` returns `'development'` or `'production'` based on `NODE_ENV`.

**app.listen()**
Binds the Express application to a TCP port and starts accepting connections. Returns a Node.js `http.Server` instance, which you can use to add WebSocket support or to close the server in tests. `app.listen(3000, () => console.log('ready'))`.

**app.locals**
An object whose properties are available to every view rendered by the app (and accessible anywhere you have the `app` reference). Useful for app-wide constants like site name or feature flags: `app.locals.appName = 'MyApp'`.

**app.param()**
Registers a callback that runs whenever a named route parameter appears in a matched route. Useful for loading a resource once and attaching it to `req` for all handlers that use that parameter, rather than repeating the lookup in every handler.

**app.post()**
Registers a route handler for HTTP POST requests. Typically used for resource creation endpoints: `app.post('/users', createUser)`.

**app.put() / app.patch()**
`app.put()` registers a handler for full-resource replacement; `app.patch()` for partial updates. The distinction is semantic — Express treats them identically at the routing layer.

**app.route()**
Returns a chainable route object for a single path so you can attach multiple HTTP verb handlers without repeating the path string: `app.route('/users').get(list).post(create)`.

**app.set()**
Stores a key-value setting in the application object, controlling built-in Express behavior. Common keys: `'trust proxy'`, `'view engine'`, `'views'`, `'x-powered-by'`.

**app.use()**
Mounts one or more middleware functions at an optional path prefix. Middleware mounted without a path prefix runs on every request. With a prefix it runs only when the request path starts with that prefix: `app.use('/api', apiRouter)`.

**architecture decision record (ADR)**
A short document that records a significant technical choice — the context, the decision made, and the consequences. In Express projects ADRs might capture choices like "we use express.Router per domain" or "we validate with Zod at the controller boundary." They live alongside code (often in a `docs/decisions/` folder) and help future contributors understand *why* the codebase looks the way it does.

**async error propagation**
Express 4 does not automatically catch errors thrown inside `async` route handlers; an unhandled promise rejection will not reach your error-handling middleware unless you explicitly call `next(err)` in a `.catch()` or wrap the handler. Express 5 (verify current docs) adds native async error handling, automatically forwarding rejected promises to `next`.

**authentication**
The process of verifying *who* a client is — typically by checking a password, token, or certificate. In Express, authentication is implemented as middleware that inspects the request (e.g., reads a JWT from the `Authorization` header) and either attaches a user identity to `req.user` or calls `next(err)` to reject the request.

**authorization**
The process of deciding whether an authenticated identity is *permitted* to perform a requested action. Authorization middleware runs after authentication and checks roles, permissions, or ownership. An authorization failure returns 403 Forbidden.

---

## B

**bearer token**
An opaque or structured credential (most commonly a JWT) sent in the HTTP `Authorization` header using the scheme `Bearer <token>`. The server validates the token on every request, making this a stateless authentication mechanism — no server-side session storage required.

**body**
The payload of an HTTP request (for POST, PUT, PATCH, etc.) or response. Express does not parse the request body by default; you must add body-parsing middleware (`express.json()`, `express.urlencoded()`, etc.) to populate `req.body`.

**body parser**
A family of middleware that reads the raw request body stream, parses it according to the `Content-Type` header, and attaches the result to `req.body`. The `body-parser` npm package was once a separate dependency; its most-used functions are now built into Express as `express.json()` and `express.urlencoded()`.

---

## C

**catch-all route**
A route defined with a wildcard (`*`) or placed last in the router that matches any path not handled by earlier routes. Commonly used to return a 404 response: `app.use('*', (req, res) => res.status(404).send('Not found'))`.

**compression**
The process of shrinking response bodies (typically with gzip or Brotli) before sending them to the client. In Express this is applied via the `compression` middleware package, which checks the client's `Accept-Encoding` header and compresses eligible responses automatically. Should generally be applied at the reverse-proxy level in production for better performance.

**content negotiation**
The mechanism by which a client tells the server what response format it accepts (via the `Accept` header) and the server picks the best match. Express's `res.format()` method implements content negotiation, dispatching to different handler callbacks based on the `Accept` header.

**content-type**
An HTTP header (both request and response) that declares the media type of the body — e.g., `application/json`, `text/html`, `multipart/form-data`. Express's `express.json()` middleware only parses bodies whose `Content-Type` is `application/json`; mismatches silently leave `req.body` undefined.

**controller layer**
The layer of an Express application that receives HTTP requests, delegates business logic to the service layer, and sends HTTP responses. Controllers know about `req` and `res`; they should not contain database queries or business rules. Separating controllers from services makes each independently testable.

**CORS (Cross-Origin Resource Sharing)**
A browser security mechanism that restricts which origins can read responses from a cross-origin HTTP request. In Express the `cors` npm package adds the necessary `Access-Control-Allow-*` response headers. You configure allowed origins, methods, and headers; failing to configure CORS correctly will cause browser `fetch()` calls from other domains to be blocked.

**CSRF (Cross-Site Request Forgery)**
An attack where a malicious site tricks a logged-in user's browser into making authenticated state-changing requests to your API. Mitigated with CSRF tokens (validated on every mutating request) or the `SameSite` cookie attribute. Bearer-token-based APIs are generally not vulnerable because browsers don't auto-attach `Authorization` headers cross-origin.

---

## D

**dependency injection (DI)**
A design pattern where a function or class receives its dependencies (database connections, service instances, config) as arguments rather than importing them directly. In Express this is often done manually: a factory function returns a router after accepting its dependencies as parameters, making the router testable without real databases.

**dotenv**
A popular npm package that loads environment variables from a `.env` file into `process.env` at startup. It is a development convenience — in production, variables should be injected by the platform (Kubernetes secrets, cloud provider config). Never commit `.env` files to source control.

---

## E

**environment variables**
Key-value pairs injected into a process from the outside (shell, CI/CD pipeline, container orchestrator) and accessed in Node.js via `process.env`. In Express, environment variables configure secrets (database URLs, API keys), toggle behavior (`NODE_ENV=production`), and set ports. Hard-coding these values is a security and ops anti-pattern.

**error-handling middleware**
A middleware function with the signature `(err, req, res, next)` — four parameters instead of the usual three. Express identifies it as an error handler by arity and routes errors to it when any upstream middleware or route handler calls `next(err)`. It must be registered after all other routes and middleware.

**event loop blocking**
Occurs when a synchronous, CPU-intensive operation runs on the main thread and prevents Node.js from processing other requests. Because Node.js is single-threaded, a blocked event loop degrades every concurrent request. In Express, avoid heavy synchronous computation in request handlers; offload to worker threads or separate services.

**express()**
The top-level factory function exported by the `express` module. Calling it creates and returns an Express application instance. `const app = express()`.

**express.json()**
Built-in middleware that parses incoming requests with `Content-Type: application/json` and populates `req.body` with the parsed JavaScript object. Equivalent to the old `bodyParser.json()`. Accepts an options object for controlling maximum body size (verify current defaults in the docs).

**express.Router()**
A factory that returns a mini Express application — a self-contained middleware and routing unit. Routers can define their own middleware and routes, then be mounted on the main app with `app.use('/prefix', router)`. Used to organize routes into separate files by domain (e.g., `usersRouter`, `ordersRouter`).

**express.static()**
Built-in middleware that serves files from a directory on disk directly as HTTP responses. `app.use(express.static('public'))` serves everything under `./public/`. Suitable for development; in production a dedicated static server (Nginx, CDN) is preferred.

**express.urlencoded()**
Built-in middleware that parses `application/x-www-form-urlencoded` bodies (the default format for HTML form submissions) and populates `req.body`. Pass `{ extended: true }` to use the `qs` library for rich nested objects, or `false` to use the built-in `querystring` module.

---

## F

**Fastify**
A Node.js web framework designed as a faster, schema-first alternative to Express. It uses JSON Schema for input validation and serialization baked in, achieves higher throughput in benchmarks, and has a plugin system with strict encapsulation. Worth evaluating when raw performance or built-in validation is a primary concern.

**favicon**
The small icon browsers request at `/favicon.ico`. Express does not serve one by default. The `serve-favicon` middleware handles this efficiently (with caching headers) to avoid a logged 404 on every browser visit.

**finalhandler**
The default handler Express uses when no middleware or route matches a request and `next()` is called with no more layers left. It sends a plain 404 response. You normally override this behavior with a catch-all route or error-handling middleware.

---

## G

**graceful shutdown**
The process of stopping an Express server cleanly — stopping acceptance of new connections, draining in-flight requests, closing database connections, then exiting. Implemented by calling `server.close(callback)` on the `http.Server` returned by `app.listen()`, typically triggered by `SIGTERM`.

---

## H

**happy path**
The test or code path that assumes everything works correctly — valid inputs, successful database calls, no network errors. Testing only the happy path is insufficient; edge cases and error paths need equal coverage.

**headers already sent**
An error (`Cannot set headers after they are sent to the client`) that occurs when code attempts to call `res.send()`, `res.json()`, or `res.setHeader()` after the response has already been flushed. Common cause: calling a response method twice in a route handler (e.g., missing a `return` before `res.json()`).

**helmet**
An npm middleware collection that sets security-related HTTP response headers (`Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, etc.) to sensible defaults. Apply it early in the middleware stack: `app.use(helmet())`. It does not protect against all vulnerabilities but eliminates common browser-exploitable misconfigurations.

**HTTP method (verb)**
The semantic action a client wants to perform: GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (remove), OPTIONS (preflight), HEAD (metadata only). Express exposes a method on `app` for each verb.

---

## I

**injection**
A class of attack where untrusted user input is interpreted as code or commands — SQL injection, NoSQL injection, command injection, LDAP injection. Prevented by using parameterized queries or an ORM (SQL), validating/sanitizing inputs, and never concatenating user data into command strings.

**input sanitization**
Transforming or stripping dangerous characters from user input before using it in queries, templates, or command execution. Distinct from validation (which rejects bad input) — sanitization attempts to make bad input safe. Both are often applied: validate first, then sanitize before storage or rendering.

**integration test**
A test that exercises multiple real components working together — typically an HTTP request against a running Express app connected to a real (or in-memory) database. Integration tests catch issues that unit tests miss (routing misconfiguration, middleware order, ORM query bugs). `supertest` is the standard library for HTTP-level integration tests in Express.

---

## J

**JWT (JSON Web Token)**
A compact, URL-safe token format consisting of three Base64URL-encoded parts: header (algorithm), payload (claims), and signature. Used as a stateless authentication credential — the server issues a signed token; clients include it in subsequent requests as a bearer token. The server verifies the signature without consulting a session store. Sensitive data should not be stored in the payload; it is encoded, not encrypted.

---

## L

**layered architecture**
An architectural style that separates an Express application into horizontal layers — typically routing/controller, service, and repository/data-access — where each layer only knows about the layer directly below it. This separation limits the blast radius of changes and keeps business logic independent of HTTP and database details.

**logging middleware**
Middleware that records details of each request and response (method, path, status code, duration) for observability. `morgan` is the most widely used Express logging middleware. In production, structured (JSON) logging is preferred so log aggregators can parse and query entries.

---

## M

**middleware**
A function with the signature `(req, res, next)` that Express invokes in sequence for each incoming request. Middleware can read or mutate `req`/`res`, end the request-response cycle, or pass control to the next function by calling `next()`. Everything in Express — routing, parsing, authentication — is implemented as middleware.

**middleware stack**
The ordered list of middleware functions that Express executes for a given request. Order is determined by the sequence of `app.use()` and route registration calls. A request flows through the stack top-to-bottom until a handler sends a response or an error is forwarded.

**morgan**
A popular HTTP request logging middleware for Express. It supports predefined formats (`'combined'`, `'dev'`) and custom tokens. Mount it early so it logs all requests: `app.use(morgan('dev'))`.

**multer**
A middleware for handling `multipart/form-data` requests, primarily used for file uploads. It parses the multipart body and makes uploaded files available on `req.file` (single) or `req.files` (multiple).

---

## N

**NestJS**
A TypeScript-first Node.js framework that can run on top of Express (or Fastify). It adds opinionated structure — modules, controllers, providers, decorators — inspired by Angular. It solves Express's lack of architectural conventions at the cost of a steeper learning curve and more boilerplate.

**next()**
The third argument passed to every middleware function. Calling `next()` without arguments passes control to the next middleware or route handler in the stack. Calling `next(err)` with an error argument skips all regular middleware and jumps to the nearest error-handling middleware.

**next('route')**
A special string argument to `next()` that skips the remaining handlers on the *current* route and passes control to the next matching route. Only valid inside route handlers defined with `app.METHOD()` or `router.METHOD()`.

---

## O

**operational error**
An expected, recoverable error that arises from external conditions — a database connection failure, a file not found, an invalid user input. Operational errors should be caught, logged appropriately, and returned to the client as a meaningful HTTP error response. Contrast with *programmer errors* (bugs), which typically warrant crashing the process.

**OPTIONS request**
An HTTP request browsers send automatically before a cross-origin request to ask the server what methods and headers it permits. Known as a *preflight request*. Express itself does not respond to OPTIONS; the `cors` middleware handles this transparently.

---

## P

**path parameter**
See *route parameter*.

**port**
The TCP port number the server listens on, specified in `app.listen(port)`. Conventionally read from `process.env.PORT` so the deployment environment can control it without code changes.

**preflight request**
An HTTP OPTIONS request that a browser sends before a cross-origin request with non-simple methods or headers, to verify the server permits the actual request. The server must respond with appropriate `Access-Control-*` headers. The `cors` middleware handles preflight responses automatically.

**programmer error**
A bug in the code — a `TypeError`, calling a function with wrong arguments, accessing a property on `undefined`. Unlike operational errors, programmer errors should not be caught and swallowed; they indicate the program is in an undefined state and it is usually safest to crash and restart.

---

## Q

**query string**
The portion of a URL after the `?` character, containing key-value pairs: `/search?q=express&page=2`. Express parses query strings automatically and exposes them as `req.query` — an object with string or array values. No extra middleware is needed.

---

## R

**rate limiting**
Restricting how many requests a client (identified by IP, user ID, or API key) can make within a time window. Prevents abuse, brute-force attacks, and denial-of-service. The `express-rate-limit` package adds rate limiting as middleware; it can use in-memory storage for single-instance apps or a shared store (Redis) for multi-instance deployments.

**repository pattern**
An abstraction layer that encapsulates all data-access logic (database queries, ORM calls) behind a defined interface. Application and service code calls repository methods like `userRepository.findById(id)` without knowing whether the data comes from PostgreSQL, MongoDB, or a test fixture. This makes it easy to swap databases or mock persistence in tests.

**req (request object)**
The first argument to every Express middleware and route handler. It extends Node's `http.IncomingMessage` and adds Express-specific properties: `req.params`, `req.query`, `req.body`, `req.headers`, `req.cookies`, `req.user`, `req.method`, `req.path`, `req.ip`. It represents the incoming HTTP request.

**req.app**
A reference to the Express `app` instance, accessible from inside middleware and route handlers via `req.app`. Useful for accessing app settings (`req.app.get('env')`) without passing the app object explicitly.

**req.body**
An object containing the parsed request body, populated by body-parsing middleware. It is `undefined` until a parser like `express.json()` or `express.urlencoded()` runs. Always validate `req.body` before use — it comes from untrusted client input.

**req.cookies**
An object containing cookies parsed from the `Cookie` request header. Requires the `cookie-parser` middleware to be mounted; without it, `req.cookies` is `undefined`.

**req.headers**
An object containing all HTTP request headers, keyed by lowercase header name. Example: `req.headers['content-type']`, `req.headers['authorization']`.

**req.ip**
The IP address of the remote client. When running behind a reverse proxy, this will be the proxy's IP unless `trust proxy` is configured correctly — see *trust proxy*.

**req.params**
An object containing named route parameter values extracted from the URL path. For a route defined as `/users/:id`, a request to `/users/42` gives `req.params.id === '42'`. Values are always strings.

**req.path**
The path portion of the request URL, without the query string. For `/search?q=foo`, `req.path` is `'/search'`.

**req.query**
An object containing parsed query string parameters. For `/search?q=express&page=2`, `req.query` is `{ q: 'express', page: '2' }`. Values are strings or arrays of strings.

**req.user**
A convention (not built into Express) for attaching the authenticated user object to the request. Authentication middleware (Passport, a custom JWT verifier) sets `req.user` after verifying credentials; downstream handlers and authorization middleware read from it.

**res (response object)**
The second argument to every Express middleware and route handler. It extends Node's `http.ServerResponse` and adds Express methods: `res.send()`, `res.json()`, `res.status()`, `res.redirect()`, `res.render()`, `res.set()`, etc. It represents the outgoing HTTP response.

**res.json()**
Sends a JSON response. Automatically sets `Content-Type: application/json`, serializes the argument with `JSON.stringify()`, and ends the response. Equivalent to calling `res.send()` with an object, but more explicit.

**res.locals**
An object scoped to a single request-response cycle. Middleware can attach data here (e.g., the current user) and it is available in later middleware and view templates for that request without polluting `req`.

**res.redirect()**
Sends an HTTP redirect response (default status 302, or specify 301/307/308 as the first argument). `res.redirect('/login')` sends a `Location` header pointing to `/login`.

**res.render()**
Renders a view template using the configured template engine and sends the HTML response. Requires `app.set('view engine', ...)` to be configured. `res.render('index', { title: 'Home' })`.

**res.send()**
Sends an HTTP response. Accepts a string (sets `Content-Type: text/html`), a Buffer, or an object (auto-serializes to JSON). Ends the response; do not call any response method after it.

**res.sendFile()**
Sends a file as the response, with appropriate `Content-Type` inferred from the file extension. Requires an absolute path or a `root` option. Handles range requests and caching headers automatically.

**res.set()**
Sets one or more response headers. Alias: `res.header()`. Example: `res.set('X-Request-Id', id)`.

**res.status()**
Sets the HTTP status code of the response. It returns `res` for chaining: `res.status(404).json({ error: 'Not found' })`. Calling it alone does not send the response.

**request lifecycle**
The end-to-end journey of an HTTP request through an Express application: the request arrives on the TCP socket, Node.js parses the HTTP message, Express matches the URL and method against registered routes, runs the middleware stack in order (global middleware, then router middleware, then route handlers), a handler sends a response, and Express ends the cycle. Errors at any stage jump to error-handling middleware.

**route**
A combination of an HTTP method, a URL path pattern, and one or more handler functions. `app.get('/users/:id', getUser)` is a route. Express tests routes in registration order and invokes the first match.

**route handler**
A middleware function attached to a specific route that is responsible for producing the HTTP response. Unlike general middleware, a route handler is the intended termination point of the request lifecycle for that route — it calls `res.json()`, `res.send()`, etc., rather than `next()`.

**route parameter**
A named segment in a route path prefixed with `:`, which Express captures from the actual URL and exposes on `req.params`. `/posts/:postId/comments/:commentId` captures two parameters. Always treat them as untrusted strings — validate and sanitize before use.

**router-level middleware**
Middleware attached to a `Router` instance via `router.use()` instead of `app.use()`. It only runs for requests handled by that router, enabling per-domain middleware stacks (e.g., authentication only on the `/api` router).

---

## S

**same-origin policy**
A browser security rule that prevents JavaScript on one origin (scheme + host + port) from reading responses from a different origin. It does not block requests — it blocks the browser from exposing the response to the script. CORS headers relax this policy in a controlled way.

**schema validation**
Checking that incoming data (request body, query params, route params) conforms to a defined structure — required fields, correct types, value ranges, string formats. Libraries like Zod, Joi, and Yup are commonly used in Express applications. Schema validation should happen at the controller boundary, before data reaches the service layer.

**secure cookie flags**
Attributes on HTTP Set-Cookie headers that harden session cookies against attack: `HttpOnly` (prevents JavaScript access, mitigating XSS theft), `Secure` (only sent over HTTPS), `SameSite=Strict` or `Lax` (mitigates CSRF). Set these explicitly; Express's `cookie-parser` and session libraries accept options for all three.

**service layer**
The layer of an Express application that contains business logic — orchestrating operations, applying rules, calling repositories. Services are plain JavaScript/TypeScript classes or functions that accept data (not `req`/`res`) and return data or throw domain errors. Keeping business logic in services makes it reusable and independently testable.

**session cookie**
A cookie that stores a session identifier (not session data). The server maintains a session store (in-memory, Redis, database) keyed by this ID. On each request, the session middleware reads the cookie, looks up the session, and attaches session data to `req.session`. This is a stateful authentication mechanism — scaling horizontally requires a shared session store.

**stack trace leakage**
Exposing the full Node.js stack trace in HTTP error responses. Stack traces reveal file paths, library names, and code structure — information that aids attackers. In production, error-handling middleware should return a generic message to the client and log the full trace internally only.

**streaming response**
A response where data is sent incrementally as it becomes available, rather than buffered in memory and sent all at once. In Express, you can pipe a Node.js `Readable` stream directly to `res` (which is a `Writable`). Useful for large file downloads, server-sent events, or AI token streaming.

**supertest**
An npm library for testing HTTP servers without binding to a real port. It wraps your Express app with a test HTTP agent, letting you write assertions like `await request(app).get('/users').expect(200).expect('Content-Type', /json/)`. The standard tool for Express integration tests.

---

## T

**template engine**
A library that renders HTML from a template file and a data object. Express supports many engines (Pug, EJS, Handlebars, Nunjucks) via `app.set('view engine', name)`. Mainly used in server-rendered applications; API-only Express apps typically skip template engines and return JSON.

**trust proxy**
An Express application setting (`app.set('trust proxy', value)`) that controls how Express interprets the `X-Forwarded-For` and `X-Forwarded-Proto` headers set by reverse proxies (Nginx, load balancers). Enabling it makes `req.ip` return the real client IP instead of the proxy's. Disable or configure precisely to avoid IP spoofing.

---

## U

**unit test**
A test that exercises a single function or module in isolation, with all dependencies replaced by mocks or stubs. In Express, unit tests typically cover service functions and utility helpers — not the routing or HTTP layer, which is better covered by integration tests.

---

## V

**validation error**
An error produced when incoming data fails schema or business-rule validation. Should result in a 400 Bad Request response with a clear message describing which fields are invalid. Never return a raw validation library error object directly — normalize it to a consistent error shape.

---

## W

**wildcard route**
A route using `*` to match any path segment or the entire path. Used sparingly — most often as a final catch-all 404 handler or to support client-side routing in single-page applications (serving `index.html` for any unmatched path).

---

## X

**XSS (Cross-Site Scripting)**
An attack where an attacker injects malicious JavaScript into content that other users' browsers execute. Prevented in Express applications by: escaping all user-supplied content before rendering it in HTML (handled by template engines), setting a strict `Content-Security-Policy` header (via helmet), and marking session cookies `HttpOnly` so scripts cannot steal them.

---

## Z

**zero-downtime deployment**
A deployment strategy where the server is updated without dropping any in-flight requests, typically achieved by running multiple instances behind a load balancer, deploying to instances one at a time, and using graceful shutdown. Express itself is stateless enough to support this; shared state (sessions, caches) must live in external stores.
