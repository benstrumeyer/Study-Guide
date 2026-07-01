# Body Parsing and Input Validation
> **Trust nothing that arrives**: Bodies don't exist until you add a parser, and parsed input is still untrusted until validated against an explicit schema at the edge of your system.

**Tier:** Intermediate  ·  **Lesson handle:** Build a POST endpoint that parses a JSON body, validates it against a schema (rejecting missing/wrong-typed fields with a clear 400 and an error list), and only reaches business logic when the input is known-good.

---

## Intuition

Imagine you run a customs checkpoint at an international border. When a truck arrives, two completely separate jobs have to happen before anything crosses through.

First, an officer inspects the cargo manifest — does the truck even have paperwork? Is it in a format we can read? This is **parsing**: turning a raw stream of bytes into a structured thing your code can work with.

Second, an inspector checks that the declared goods actually match what's allowed: are the quantities within limits, are prohibited items absent, are the required documents present and correctly filled out? This is **validation**: deciding whether the structured thing meets your rules.

These two jobs are distinct and must happen in that order. You can't validate a manifest you haven't opened yet. And having a readable manifest doesn't mean the cargo is legal.

Express hands your route handler a bare HTTP request. The body — the actual payload the client sent — arrives as a raw byte stream. By default, Express does nothing with it. If you try to read `req.body` without a parser middleware in place, you get `undefined`. The truck pulled up and you never opened the doors.

Once you add a parser (like `express.json()`), the byte stream is read, decoded, and — if it's valid JSON — attached to `req.body` as a JavaScript object. Now the truck is open and the cargo is laid out on the table.

But you still haven't checked whether the cargo is legitimate. A client can send perfectly valid JSON that describes complete nonsense: a negative age, a missing required field, a price that is actually the string `"free"`. Parsed ≠ safe. Your business logic should never have to defend itself from bad shapes — that's the validation layer's job.

The discipline this lesson instills: **parse at the top, validate at the edge, business logic only sees known-good input.**

---

## What's Actually Happening

### HTTP Bodies Are Streams

When a client sends a POST request with a JSON body, the body travels as a series of TCP packets. Node's `http` module exposes the request as a `Readable` stream — you would have to listen to `data` events and concatenate buffers yourself to get at the raw bytes. This is exactly what body parser middleware does for you, invisibly.

The parser registers a middleware that:
1. Checks the `Content-Type` header to decide whether to even attempt parsing.
2. Reads the full stream into a buffer.
3. Decodes and parses the buffer (e.g., `JSON.parse`).
4. Attaches the result to `req.body`.
5. Calls `next()` so your route handler runs.

If anything goes wrong during this process (malformed JSON, body too large), the parser calls `next(err)` with a populated error object — which routes to your error-handling middleware, not your route handler.

### Content-Type Matching

`express.json()` only activates when the request carries `Content-Type: application/json`. If the client sends the same bytes without that header — or with `Content-Type: text/plain` — the parser skips the body entirely. `req.body` remains `undefined`.

This matters in practice: when you test with `curl` or a frontend, make sure you're setting the header. When clients forget it, you get silent failures that look like "the body is empty."

`express.urlencoded()` works the same way but for the `application/x-www-form-urlencoded` content type — the format that HTML `<form>` elements submit by default. The `extended: true` option uses the `qs` library for richer nested-object support; `extended: false` uses the built-in `querystring` module. For most APIs, you'll only need `express.json()`, but any app that handles traditional HTML forms needs `urlencoded` as well.

### Multipart / File Uploads

Neither `express.json()` nor `express.urlencoded()` can handle `multipart/form-data` — the content type used when a form includes file inputs. Multipart bodies have a more complex structure (boundaries, parts, binary data). You need a dedicated library for this. `multer` is the most common choice. This lesson does not cover file uploads in depth, but the principle is the same: add the right parser for the right content type.

### Why `req.body` Is `any`

Even after parsing, Express types `req.body` as `any` (in TypeScript) or treats it as an arbitrary object. The parser did its job: it turned bytes into a JavaScript object. It made no promises about the shape of that object. A client can send `{}`, `[]`, `null`, or `{"a": {"b": {"c": [1,2,3]}}}` and the parser will happily attach all of these to `req.body`.

This is the gap that validation fills.

### Schema Validation Libraries

A schema is a machine-readable description of what valid input looks like: which fields are required, what type each field must be, what constraints (min/max, pattern, enum values) apply. A validation library compares `req.body` against the schema and returns either "ok" or a structured list of exactly what failed.

The two most common choices in the Express ecosystem:

**Zod** — TypeScript-first, schema doubles as a type declaration, `.parse()` throws on failure and returns the correctly-typed value on success. Very popular for TypeScript projects because validation and static typing are unified in one definition.

**Joi** — older, widely used, JavaScript-friendly, rich API, returns validation result as `{ error, value }`. Still broadly used in existing codebases.

Both follow the same pattern: define a schema outside your route, call the validation function inside your route (or in a middleware), handle failure before business logic runs. This lesson uses Joi for its explicit `{ error, value }` return style, which makes the fail-fast pattern very visible — but the concepts transfer directly to Zod.

### Failing Fast with Structured 400s

A `400 Bad Request` response should be *actionable*. "Bad request" alone tells the client nothing. A good 400 response includes:
- The HTTP status code 400.
- A human-readable `message` summarizing the problem.
- A machine-readable `errors` array, one entry per violated field, each entry naming the field and describing what was wrong.

This lets client developers (or your own frontend) surface specific field errors to users rather than a generic "something went wrong" toast.

Returning a useful error list is not a courtesy — it's part of the contract of a public-facing API.

### Sanitizing vs. Validating

These two words are sometimes used interchangeably, but they mean different things:

**Validating** — checking whether input meets your rules. If it doesn't, reject it. Nothing is mutated.

**Sanitizing** — transforming input to remove or escape dangerous content. Examples: trimming whitespace from a username, stripping HTML tags from a comment field, lowercasing an email address before storing it.

Both can happen at the validation layer. Joi's `.trim()` and `.lowercase()` modifiers on string schemas are sanitization steps applied during validation. The key principle: do this at the boundary, once, before the value travels anywhere else in your codebase. Business logic should receive the already-clean value.

---

## The Workflow (copy this)

Follow these steps in order. Each has a verification.

**1. Initialize your project and install dependencies.**

```bash
mkdir body-validation-demo && cd body-validation-demo
npm init -y
npm install express joi
```

Verify: `node_modules/express` and `node_modules/joi` both exist.

**2. Create `app.js` and wire up `express.json()`.**

```js
const express = require('express');
const app = express();

app.use(express.json());

module.exports = app;
```

Verify: no errors when you `require('./app')` in Node.

**3. Define your validation schema.**

Decide what a valid request body looks like before writing any route logic. Write the schema first, then write the route that depends on it.

```js
const Joi = require('joi');

const createUserSchema = Joi.object({
  name: Joi.string().trim().min(2).max(100).required(),
  email: Joi.string().email().lowercase().required(),
  age: Joi.number().integer().min(0).max(150).required(),
  role: Joi.string().valid('admin', 'editor', 'viewer').default('viewer'),
});
```

Verify: you can call `createUserSchema.validate({ name: 'Alice', email: 'alice@example.com', age: 30 })` and get back `{ error: undefined, value: { name: 'Alice', ... } }`.

**4. Write a reusable `validate` middleware factory.**

This function takes a schema and returns a middleware. The middleware validates `req.body`, sends a structured 400 on failure, and calls `next()` on success — attaching the cleaned value back to `req.body` so downstream handlers get the sanitized version.

```js
function validate(schema) {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body, {
      abortEarly: false,   // collect ALL errors, not just the first
      stripUnknown: true,  // remove fields not in the schema
    });

    if (error) {
      return res.status(400).json({
        message: 'Validation failed',
        errors: error.details.map((d) => ({
          field: d.path.join('.'),
          message: d.message,
        })),
      });
    }

    req.body = value; // replace with the sanitized, type-coerced value
    next();
  };
}
```

Verify: call `validate(someSchema)` and confirm it returns a function with three parameters.

**5. Wire the route with the middleware.**

```js
app.post('/users', validate(createUserSchema), (req, res) => {
  // req.body is now known-good.
  // In real code, you would call a service here.
  const { name, email, age, role } = req.body;
  res.status(201).json({
    message: 'User created',
    user: { name, email, age, role },
  });
});
```

Verify: the route handler contains no validation logic — it only uses `req.body`.

**6. Start the server in `server.js`.**

```js
const app = require('./app');
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Listening on http://localhost:${PORT}`);
});
```

Verify: `node server.js` starts without errors.

**7. Test the happy path.**

```bash
curl -s -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "ALICE@EXAMPLE.COM", "age": 30}' | jq
```

Expected response — notice the email was lowercased by the schema's `.lowercase()`:

```json
{
  "message": "User created",
  "user": {
    "name": "Alice",
    "email": "alice@example.com",
    "age": 30,
    "role": "viewer"
  }
}
```

**8. Test the failure path — missing fields.**

```bash
curl -s -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Al"}' | jq
```

Expected response:

```json
{
  "message": "Validation failed",
  "errors": [
    { "field": "name", "message": "\"name\" length must be at least 2 characters long" },
    { "field": "email", "message": "\"email\" is required" },
    { "field": "age", "message": "\"age\" is required" }
  ]
}
```

**9. Test the failure path — wrong types.**

```bash
curl -s -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "not-an-email", "age": "thirty"}' | jq
```

Expected response:

```json
{
  "message": "Validation failed",
  "errors": [
    { "field": "email", "message": "\"email\" must be a valid email" },
    { "field": "age", "message": "\"age\" must be a number" }
  ]
}
```

**10. Test with a missing Content-Type.**

```bash
curl -s -X POST http://localhost:3000/users \
  -d '{"name": "Alice", "email": "alice@example.com", "age": 30}' | jq
```

Without `Content-Type: application/json`, `express.json()` never runs. `req.body` is `undefined`. Your validation middleware receives `undefined`, which fails every required-field check. The 400 fires before business logic. This is the correct behavior — but knowing *why* saves you debugging time.

---

## Produce the Artifact

Here is the complete, working file layout. Start from scratch with just this:

**`app.js`**

```js
const express = require('express');
const Joi = require('joi');

const app = express();

// 1. Parse JSON bodies
app.use(express.json());

// 2. Schema definition — the contract for POST /users
const createUserSchema = Joi.object({
  name: Joi.string().trim().min(2).max(100).required(),
  email: Joi.string().email().lowercase().required(),
  age: Joi.number().integer().min(0).max(150).required(),
  role: Joi.string().valid('admin', 'editor', 'viewer').default('viewer'),
});

// 3. Reusable validation middleware factory
function validate(schema) {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body, {
      abortEarly: false,
      stripUnknown: true,
    });

    if (error) {
      return res.status(400).json({
        message: 'Validation failed',
        errors: error.details.map((d) => ({
          field: d.path.join('.'),
          message: d.message,
        })),
      });
    }

    req.body = value;
    next();
  };
}

// 4. Route — only reaches this handler when input is known-good
app.post('/users', validate(createUserSchema), (req, res) => {
  const { name, email, age, role } = req.body;
  res.status(201).json({
    message: 'User created',
    user: { name, email, age, role },
  });
});

// 5. Catch-all for routes that don't exist
app.use((req, res) => {
  res.status(404).json({ message: 'Not found' });
});

module.exports = app;
```

**`server.js`**

```js
const app = require('./app');
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Listening on http://localhost:${PORT}`));
```

**`package.json`** (the only scripts you need):

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  }
}
```

Run `npm run dev` and leave it running while you test. The `--watch` flag (available in modern Node without extra packages) restarts the server on file changes.

### Extend the artifact

Once the base works, try each of these:

**A. Add a second endpoint with a different schema.**

```js
const createProductSchema = Joi.object({
  title: Joi.string().trim().min(1).max(200).required(),
  priceInCents: Joi.number().integer().min(0).required(),
  inStock: Joi.boolean().default(true),
});

app.post('/products', validate(createProductSchema), (req, res) => {
  res.status(201).json({ message: 'Product created', product: req.body });
});
```

Notice how the `validate` factory makes adding a second validated endpoint trivial — you define a schema and pass it in. No copy-pasting of error-handling logic.

**B. Demonstrate `stripUnknown`.**

Send a request with an extra field that is not in the schema:

```bash
curl -s -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com", "age": 30, "isAdmin": true}' | jq
```

The response `user` object will not include `isAdmin`. The `stripUnknown: true` option removed it. This is important: you never want unknown fields to silently flow into your business logic or database.

**C. Handle the case where `req.body` itself is not an object.**

A client could send a valid JSON body that is not an object — for example, a plain number or an array. Add this guard before calling `schema.validate`:

```js
function validate(schema) {
  return (req, res, next) => {
    if (typeof req.body !== 'object' || req.body === null || Array.isArray(req.body)) {
      return res.status(400).json({
        message: 'Request body must be a JSON object',
        errors: [],
      });
    }
    // ... rest of validation
  };
}
```

---

## Pitfalls

### 1. Forgetting `express.json()` entirely

**Symptom:** `req.body` is `undefined`. Validation fails all required-field checks even when you sent the fields.

**Fix:** Add `app.use(express.json())` before any route that reads `req.body`. Order matters — this is middleware, and it runs in registration order. If you add it after the route, it never runs before the handler.

### 2. Sending the request without `Content-Type: application/json`

**Symptom:** Same as above — `req.body` is `undefined` — but only in manual tests with tools like curl. The route works fine from Postman because Postman sets the header automatically when you choose "raw JSON."

**Fix:** Always set `Content-Type: application/json` when testing JSON endpoints manually. In curl: `-H "Content-Type: application/json"`. In fetch: `headers: { 'Content-Type': 'application/json' }`.

### 3. Using `abortEarly: true` (the Joi default)

**Symptom:** The 400 response only includes one error even when the client sent multiple invalid fields.

**Fix:** Pass `{ abortEarly: false }` to `schema.validate()`. The Joi default stops at the first error to save work; for user-facing APIs you always want the full list.

### 4. Not replacing `req.body` with the validated value

**Symptom:** Sanitization (`.trim()`, `.lowercase()`, `.default()`) has no visible effect on the data your route handler uses.

**Fix:** After validation succeeds, do `req.body = value;` before calling `next()`. Joi's `validate()` returns the transformed value in `value`, but it does not mutate `req.body` itself. If you skip this step, your handler uses the original, un-sanitized `req.body`.

### 5. Putting validation logic inside the route handler

**Symptom:** Every route handler has 15 lines of if-statements checking fields. Adding a new endpoint means copy-pasting the validation boilerplate.

**Fix:** Extract validation into a factory middleware (as shown above). Your route handler becomes a pure expression of "do the thing with known-good data." This is the difference between validation as an afterthought and validation as a disciplined layer.

### 6. Silently swallowing unknown fields

**Symptom:** A client sends `{ ..., isAdmin: true }` and your code accidentally reads `req.body.isAdmin` somewhere downstream. A privilege escalation bug exists silently.

**Fix:** Always use `stripUnknown: true` (Joi) or `.strict()` / `.passthrough()` awareness (Zod). Your schema defines the contract; anything outside the contract should not cross the boundary.

### 7. Responding with a 500 when the body is unparseable JSON

**Symptom:** A client sends `{"name": "Alice"` (truncated, invalid JSON). Express's JSON parser calls `next(err)` with a `SyntaxError`. If you have no error-handling middleware, Express responds with a 500 and a stack trace.

**Fix:** Add an error-handling middleware (four-argument form: `(err, req, res, next)`). Check for `err.type === 'entity.parse.failed'` (the property set by Express's body parser on JSON syntax errors) and respond with a 400. L06 covers error-handling middleware in full — this is a preview of why it matters.

```js
// Put this AFTER all routes
app.use((err, req, res, next) => {
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ message: 'Invalid JSON in request body' });
  }
  // Fall through to other error handling
  next(err);
});
```

### 8. Validating query parameters with `req.body`

**Symptom:** You call your validation function but it never fires because the client sent data as query parameters, not a body.

**Fix:** Query parameters live on `req.query`, not `req.body`. They are always strings (even if you type `?age=30`, `req.query.age` is `"30"`). You can validate `req.query` with the same schema approach — Joi's `.coerce()` or Zod's `.coerce` can auto-convert strings to numbers — but treat them as a separate input stream from the body.

---

## Terms Used

**Body parser** — Middleware that reads the raw HTTP request stream, decodes and parses it (e.g., as JSON or URL-encoded form data), and attaches the result to `req.body`.

**`express.json()`** — Built-in Express middleware that parses requests with `Content-Type: application/json`. Returns the parsed JavaScript value on `req.body`.

**`express.urlencoded()`** — Built-in Express middleware that parses requests with `Content-Type: application/x-www-form-urlencoded`, the format submitted by HTML forms.

**`Content-Type`** — An HTTP request header that tells the server what format the body is in. Body parsers use this header to decide whether to attempt parsing.

**Schema** — A machine-readable description of the expected structure and constraints of a data object: which fields exist, their types, and any rules (min/max, patterns, allowed values).

**Validation** — The act of comparing input data against a schema and returning either a clean pass or a list of violations. Does not mutate data.

**Sanitization** — Transforming input to remove or normalize problematic content (trimming whitespace, lowercasing, stripping tags). Often done as part of the validation step.

**`abortEarly`** — A Joi validation option. When `false`, collects all schema violations before returning; when `true` (default), stops at the first violation.

**`stripUnknown`** — A Joi validation option. When `true`, fields present in the input but absent from the schema are silently removed from the returned value.

**Fail fast** — The principle of rejecting invalid input as early as possible in the request lifecycle, before it can reach business logic or persistence layers.

**Middleware factory** — A function that accepts configuration (like a schema) and returns a middleware function. This is how `validate(schema)` works — calling it produces a middleware tailored to that specific schema.

**`multipart/form-data`** — A content type used when a form includes file inputs. Cannot be parsed by `express.json()` or `express.urlencoded()`; requires a dedicated library such as `multer`.

**Joi** — A popular Node.js schema description and validation library. Schemas are built using a fluent API; validation returns `{ error, value }`.

**Zod** — A TypeScript-first schema validation library where the schema definition also serves as a TypeScript type. `.parse()` throws on failure; `.safeParse()` returns `{ success, data, error }`.

**400 Bad Request** — The HTTP status code for "the client sent something we understood but cannot process because it violates our rules." The correct status for validation failures.

**`SyntaxError` (body parse)** — The error thrown by `JSON.parse` when the body is not valid JSON. Express's body parser forwards this as `err.type === 'entity.parse.failed'`.

---

## Going Deeper

**Zod as an alternative to Joi.** If you are working in TypeScript, Zod is worth learning specifically. Its killer feature is that the same schema that validates `req.body` at runtime also gives you a static TypeScript type. You write the schema once and get both compile-time safety and runtime enforcement. Read the Zod docs — `z.infer<typeof schema>` is the key pattern.

**Validation as a separate middleware vs. inline.** The factory pattern shown here is one approach. Some teams use a dedicated library like `express-validator`, which attaches validation rules directly to route definitions using a chain syntax. Others use a schema-based request validation library like `celebrate` (which wraps Joi specifically for Express). All follow the same fundamental pipeline — parse, validate, handle error or proceed — just with different ergonomics. Pick the one that fits your team's style.

**Handling nested objects and arrays.** The schema shown here validates a flat object. Joi (and Zod) can validate arbitrarily nested structures: `Joi.object({ address: Joi.object({ street: Joi.string().required(), zip: Joi.string().pattern(/^\d{5}$/).required() }) })`. The error path in `d.path` will reflect nesting: `['address', 'zip']`, which `.join('.')` turns into `"address.zip"` — a useful field reference for client-side error display.

**Validating path params and query strings.** `req.params` and `req.query` are also untrusted input. The same schema approach applies — just validate the right `req.*` object. Remember that `req.query` values are always strings; use Joi's type coercion or Zod's `z.coerce` to convert them.

**The relationship between parsing and error-handling middleware.** When `express.json()` encounters malformed JSON, it forwards an error via `next(err)` rather than calling your route handler. That error only reaches a properly shaped error-handling middleware — the four-argument form `(err, req, res, next)`. Without one, Express's default handler responds with a 500 and possibly a stack trace. L06 covers error-handling middleware in full and closes this gap — it is the natural next step after establishing a validated boundary here.

> **Bridge to L06:** You now have a disciplined input boundary that rejects bad data before it enters your system. The next rung asks: what happens to errors that *do* make it past that boundary — unexpected failures in business logic, database errors, unhandled promise rejections? L06 builds the centralized error-handling layer that catches everything Express routes through `next(err)` and turns it into a consistent, safe response — including the body-parse errors you saw in Pitfall #7.
