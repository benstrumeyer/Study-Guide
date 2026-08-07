# HTTP verb explorer

> Every HTTP API is just envelopes traveling over a wire: a request envelope with a verb, a URL, headers, and an optional body — and a response envelope back with a status code, headers, and a body. Understanding those envelopes is the foundation everything else builds on.

## Intuition

Think of HTTP like ordering at a diner using a standardized ticket system. The **verb** is the type of order: *GET* means "bring me something", *POST* means "make me something new", *PUT* means "replace my whole plate with this", *PATCH* means "swap just the garnish", *DELETE* means "take this away." The **URL** is the table and item number. The **status code** the waiter writes back is standardized too: 2xx means "done, here you go", 4xx means "you asked for something wrong", 5xx means "we messed up in the kitchen." The **body** is the food itself and the **headers** are sticky-notes on the bag ("it's gluten-free", "here's where to find more").

## What's actually happening

An HTTP exchange is two text messages. The **request** has:

- A **method (verb)** — the semantics of the operation. The nine official verbs collapse in practice to five you'll use constantly: `GET` (safe, cacheable, no body), `POST` (create or command, not idempotent), `PUT` (full replace, idempotent), `PATCH` (partial update), `DELETE` (remove, idempotent).
- A **URL** — the identifier of the resource or collection being addressed.
- **Headers** — metadata key/value pairs: `Content-Type: application/json` tells the server what format the body is; `Accept` tells it what format you want back.
- A **body** (optional) — the payload, typically JSON for API calls.

The **response** has:

- A **status code** in one of five families: `1xx` informational (rarely seen), `2xx` success (`200 OK`, `201 Created`, `204 No Content`), `3xx` redirect, `4xx` client error (`400 Bad Request`, `404 Not Found`), `5xx` server error.
- **Headers** — metadata about the response: `Content-Type` describes the body, `Location` on a 201 points to the newly created resource, custom headers like `X-Total-Count` carry out-of-band information.
- A **body** — the response data, or empty (e.g. `204`).

The method tells the server *what to do*, the URL tells it *to what*, the status code tells the client *how it went*.

## Walkthrough

A Fastify backend (`server.ts`) runs an in-memory `items` resource — a simple map of `id → {id, name, value}` — and the React explorer fires all five verbs at it.

**Routes and their contracts:**

- `GET /items` → **200** with `{items:[...]}` plus a custom `X-Total-Count` header showing how many items exist. No body sent.
- `GET /items/:id` → **200** with the item, or **404** with an RFC-7807-style error envelope `{type, title, status, detail}` if the id doesn't exist. The 404 path is as important as the 200 — it's the standard way APIs signal "this resource doesn't exist."
- `POST /items` → **201** with the created item, plus a `Location` header pointing at the new resource's URL. The `201 Created` + `Location` combination is the HTTP-native way to announce a new resource.
- `PUT /items/:id` → **200** with the fully-replaced item. PUT means "replace the whole thing" — omit a field and it disappears. Returns **404** if the item doesn't exist.
- `PATCH /items/:id` → **200** with the item after applying only the supplied fields. PATCH means "merge this change in" — absent fields stay as-is. Returns **404** if missing.
- `DELETE /items/:id` → **204 No Content** on success (no body — that's intentional; the resource is gone). **404** if it was already gone.
- `POST /reset` → reseeds the store for re-runs.

**The explorer UI:**

Each verb card has a "Send" button. Firing one writes an entry into the history log on the right. Clicking any history entry opens the full **response inspector**: the exact status code + text, every response header as key/value pairs, and the pretty-printed response body (or "(empty — 204 No Content)" for deletes).

The things to notice:
- `POST` returns **201** not 200; the `Location` header appears in the headers panel.
- `GET /items` has `X-Total-Count` in its headers — a common pattern for pagination metadata.
- After a `DELETE`, a follow-up `GET /items/:id` for the same id returns **404** with a JSON error body, not silence.
- `PATCH` with only a `name` field leaves the `value` field intact; `PUT` with only `name` replaces the whole document so `value` becomes `null`.

**Validation** is handled by Zod on the server — a missing or empty `name` returns a **400** with a machine-readable `issues` array, not a generic 500.

## Tools

- **Fastify** — the HTTP server framework; its route DSL (`app.get`, `app.post`, etc.) maps directly to HTTP verbs, making the method-to-handler relationship explicit.
- **Zod** — validates request bodies and types them at the edge so handlers see guaranteed-clean data; a bad body returns a structured 400 instead of a runtime crash.
- **Chrome DevTools → Network panel** — the single most important debugging tool for HTTP: select any request to see its headers, payload, preview, and timing waterfall. Use it to confirm status codes, inspect custom headers like `Location` and `X-Total-Count`, and see whether a body came back.
- **curl** — fire raw requests from the terminal without a UI. `curl -s -i -X POST http://... -H 'Content-Type: application/json' -d '{"name":"x"}'` prints status + headers + body in one shot; the fastest way to test a route in isolation.
- **HTTPie / `.http` files (VS Code REST Client)** — human-readable alternatives to curl; save your verb examples as reusable snippets.
- **Browser DevTools → Application → Local Storage / Cookies** — when you later add auth headers or cookies, this panel shows what the browser is sending alongside each request.
- **`response.headers.forEach`** in the browser Fetch API — how the Demo reads response headers; note that only headers the server exposes via `Access-Control-Expose-Headers` are visible in cross-origin contexts.
