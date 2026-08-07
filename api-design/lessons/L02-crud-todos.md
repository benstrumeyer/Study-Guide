# CRUD routes & input validation

> Four operations, one resource, every response code exactly right — that's the entire foundation of REST API design.

## Intuition

Think of a corkboard with sticky notes. You can **read** the board (GET), **pin a new note** (POST — and the board tells you exactly where it's pinned), **edit a note** in place (PATCH), or **tear one off** (DELETE). If you try to edit or tear a note that isn't there, the board tells you "no note at that spot" — it doesn't silently succeed. That's what correct status codes do: every outcome gets its own signal.

## What's actually happening

HTTP defines a small vocabulary of **methods** (GET, POST, PATCH, DELETE) and a numeric **status code** system. Together they tell the caller *what happened*, without parsing the response body. The rules:

- **GET** — read, never mutate, safe to retry. Returns **200 OK**.
- **POST** — create a new resource. Returns **201 Created** plus a `Location` header pointing at the new resource's URL. Using 200 here is wrong — the caller can't tell whether something was created.
- **PATCH** — partial update; only send the fields you want to change. Returns **200 OK** with the updated resource (or **404** if the id doesn't exist).
- **DELETE** — remove. Returns **204 No Content** (no body needed — the resource is gone). Returns **404** if it never existed.

**Route params, query strings, and bodies** carry different semantics. `/todos/:id` (route param) identifies *which* resource. `?completed=false` (query param) filters or paginates *a collection*. A JSON body carries the *payload* for creates and updates. Mixing these up is the most common beginner mistake.

**Input validation with Zod** is the first line of defense. Before your handler touches the data, `safeParse` either gives you a fully-typed, guaranteed-valid value or a structured error you can return as a 400. One Zod call replaces an `if`-forest and buys you TypeScript types for free.

## Walkthrough

A Fastify backend (`server.ts`) holds a `Map<number, Todo>` as the in-memory store and exposes five routes under `/api/pocs/api-design.L02`.

**POST /todos** — validates `{ title: string (1–200 chars) }` with Zod. A bad body returns `400` with a structured error listing the Zod issues. A valid body mints a new todo (auto-incrementing `id`, `completed: false`, ISO `createdAt`), stores it, and replies `201` with a `Location: /api/pocs/api-design.L02/todos/:id` header.

**GET /todos** — returns the full list. Accepts an optional `?completed=true|false` query param (validated with Zod's `.transform()`) to filter by state. No param → all todos.

**GET /todos/:id** — looks up the id in the Map. Hit → `200` with the todo. Miss → `404` with an RFC-7807-shaped error: `{ type, title, status, detail }`.

**PATCH /todos/:id** — validates `{ title?, completed? }` (both optional so you can change just one field). Merges the patch onto the existing record with spread (`{ ...todo, ...patch }`). Returns `200` with the updated todo or `404` if not found.

**DELETE /todos/:id** — removes the record. Returns `204` (no body) on success, `404` if the id was never there.

**Client (Demo.tsx)** — an interactive todo list that fires real fetch calls. Each click shows up in the **HTTP log** on the right with method, path, and status code color-coded. The filter tabs (all / active / done) show how `?completed=` query params work. The "DELETE /todos/9999" button deliberately triggers a 404 so you can see the error shape. Double-clicking a title opens an inline edit that fires PATCH.

The **status-code cheat sheet** in the bottom-right panel is always visible — check the log against it to internalize which code goes with which operation.

## Tools

- **Fastify** — the HTTP server; handles routing, plugin lifecycle, and serialization. Register routes with `app.get`, `app.post`, `app.patch`, `app.delete` and Fastify dispatches by method + path.
- **Zod** — validates and types request bodies and query params at the boundary. Use `safeParse` when you want to return a structured 400; use `parse` when a thrown exception is fine.
- **`reply.code(N)`** — sets the response status in Fastify. Without this call, Fastify defaults to 200; you must call it for 201, 204, and 4xx responses.
- **`reply.header('Location', url)`** — attaches the `Location` header on 201 responses so the caller knows exactly where the new resource lives without parsing the body.
- **Chrome DevTools → Network panel** — inspect every request's method, URL, status, request body, and response headers (especially `Location`). The fastest way to see whether your routes are returning the right codes.
- **curl / HTTPie** — fire raw requests from the terminal: `curl -X DELETE localhost:4000/api/pocs/api-design.L02/todos/9999 -v` lets you see the 404 body and headers without a browser.
- **TypeScript generics on Fastify routes** — `app.get<{ Params: { id: string } }>('/todos/:id', ...)` tells TypeScript the shape of `req.params`; without this, it's `unknown` and you lose autocomplete and type safety.
