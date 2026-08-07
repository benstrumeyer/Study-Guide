# API versioning

> You can't un-deploy a contract. Once clients depend on a shape, changing it breaks them — versioning is how you evolve an API without that collateral damage.

## Intuition

Picture a coffee shop menu. When you replace "small/medium/large" with "8 oz / 12 oz / 16 oz," your long-time regulars who say "give me a small" still need to be served — you can't shout "that word is deprecated!" and turn them away. You keep accepting the old vocabulary for a while, put a sign up that says "we're switching to ounces in six months," and eventually retire the old terms.

API versioning is the same move. The old client is saying "give me a small." The server honours it, whispers "you should learn the new words soon," and eventually stops listening. The new client speaks the right language from day one.

## What's actually happening

The moment you rename, split, or remove a field in a JSON response, every client that reads that field breaks. You can't push the fix to all clients simultaneously — some are mobile apps, some are third-party integrations, some belong to teams you don't control. So you **keep the old shape alive behind a version boundary** while new clients adopt the new one.

There are three common ways to express the version boundary:

**URL prefix** (`/v1/users`, `/v2/users`) — the version is in the path. Every request is unambiguous without any special headers. Easy to route in nginx, easy to bookmark, easy to see in logs. The downside: URLs are supposed to identify resources, not representations — purists argue the user resource is the same resource regardless of version. In practice, URL versioning is the most widely used strategy and the easiest to reason about.

**Version header** (`Accept-Version: 1`) — the URL stays stable (`/users`), the version is in a custom request header. Keeps URLs clean but means clients must set a header on every call and reverse-proxies must inspect headers to route traffic.

**Content negotiation** (`Accept: application/vnd.company.user.v2+json`) — uses the standard `Accept` / `Content-Type` HTTP negotiation mechanism. Closest to HTTP's original intent. Verbose but semantically correct; used in the GitHub API (which accepts `application/vnd.github.v3+json`).

**Deprecation signaling** is done via three response headers on every v1 response:
- `Deprecation: <date>` — when the deprecation decision was made (RFC 8594).
- `Sunset: <date>` — when the endpoint will stop responding (RFC 8594). Clients can parse this and alert on-call engineers automatically.
- `Link: </v2/users>; rel="successor-version"` — machine-readable pointer to the replacement.

These headers give a migration runway without ambiguity about the deadline.

## Walkthrough

A Fastify server (`server.ts`) holds a seeded "users" resource. The v1 shape has a single `name` string; v2 splits it into `firstName` + `lastName` and adds `createdAt`. That rename is the breaking change the versioning strategy has to absorb.

**Three strategies, all live:**

1. **URL prefix** — `GET /v1/users` returns the v1 shape + deprecation headers. `GET /v2/users` returns v2, no deprecation headers.
2. **Header** — `GET /users` with `Accept-Version: 1` returns v1 (+ deprecation headers); `Accept-Version: 2` returns v2.
3. **Content negotiation** — `GET /users/negotiate` with `Accept: application/vnd.poc.user.v1+json` returns v1; `…v2+json` returns v2 with the matching `Content-Type`.

**POST is versioned too.** `POST /v1/users` accepts `{ name, email }`, splits `name` into parts internally, and saves it as a v2 record — so the two versions share one data store. This is the canonical "translation layer" pattern: v1 handlers adapt old inputs to the canonical model and old outputs from it.

**The demo** lets you pick any strategy + version and fires a real fetch. The response-header panel lights up amber when deprecation headers are present and shows the exact `Deprecation`, `Sunset`, and `Link` values. The user list changes shape between v1 and v2 — amber tags for v1 rows, violet for v2.

The schema-diff panel at the bottom makes the breaking change explicit: `name` → `firstName + lastName` is why v1 cannot simply die; it has to coexist.

**Reset** restores the seeded three users so you can re-run POST experiments without drift.

## Tools

- **Fastify** — the HTTP server; each version strategy is a different set of routes all registered under the same `FastifyInstance`. The `reply.header(k, v)` API sets the `Deprecation`, `Sunset`, and `Link` headers.
- **Zod** — validates v1 and v2 request bodies separately (`BodyV1`, `BodyV2`), giving different required fields per version without shared-schema gymnastics.
- **curl** — the fastest way to probe headers: `curl -sI http://localhost:3000/api/pocs/api-design.L05/v1/users` shows deprecation headers; add `-H "Accept-Version: 1"` to test the header strategy.
- **Chrome DevTools → Network** — inspect response headers live; look for `deprecation`, `sunset`, and `link` on v1 calls versus their absence on v2.
- **Postman / `.http` files** — save both v1 and v2 requests side-by-side to confirm the strategy works as you refactor; the per-request header control makes content-negotiation tests easy.
- **RFC 8594** — the spec behind `Deprecation` and `Sunset` headers; worth reading to understand what date semantics are expected and how clients should handle the `Sunset` date programmatically.
- **pino (server logs)** — Fastify's built-in structured logger; add a `deprecationWarning` field on v1 handler log lines to give server-side visibility into which callers are still on the old version.
