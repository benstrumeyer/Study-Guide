# Idempotency keys

> A retry you can fire as many times as you like with the same effect as firing it once. The client stamps each unsafe request with a unique key; the server remembers what it did with that key and replays the original result instead of repeating the work.

## Intuition

A coat-check ticket. You hand in your coat and get ticket #42. Hand in **the same ticket** again and you get **the same coat** back — never a second coat materializes. The idempotency key is that ticket. The server keeps a stub: "key #42 → I already created charge ch_1." Present #42 again and it returns ch_1 verbatim rather than charging you twice.

## What's actually happening

Some HTTP methods are *naturally* idempotent: `GET`, `PUT`, `DELETE` produce the same end state however many times you send them. `POST` is the dangerous one — it means "create/do something new" — and that's exactly where retries hurt. The classic failure: a request **succeeds on the server** but the **response is lost** (connection drop, timeout). The client can't tell success from failure, so it retries — and without protection you get duplicate charges, duplicate orders, double sends.

An idempotency key fixes this by making the *operation* idempotent even though the method isn't. The client generates a unique key per logical operation and resends the **same** key on retries. The server keys a store on it: first time, do the work and persist `key → result`; subsequent times, return the stored result. (Related tool for safe concurrent *updates*: ETags + `If-Match`, optimistic concurrency — same family of "don't clobber/duplicate" thinking.)

## Walkthrough

A Fastify backend (`server.ts`) plus a React client visualize the duplicate-retry scenario against a real ledger.

**Server.** `POST /charge` validates the body with Zod (`{ amount > 0, idempotencyKey }`) — a malformed body returns a 400 in RFC-7807-ish shape. It holds two structures: `seen: Map<key, Charge>` (the idempotency store) and a `charges[]` ledger. Logic: if `seen.has(key)` → return the stored charge with `replayed: true`, doing **no** new work; otherwise mint `ch_N`, record it in both the store and the ledger, return `replayed: false`. `GET /state` returns the ledger total/count; `POST /reset` clears everything for repeat experiments.

**Client.** Two buttons drive the two cases:
- **Charge once** sends a fresh unique key → a new `ch_N`, `replayed: false`, ledger grows.
- **Double-fire same key (retry)** fires *two concurrent* requests with the **same** key — simulating "did it land? send again." The server processes one and replays the other. The response list tags each row `processed` vs `replayed ✓`, and the ledger panel stays at one charge.

The payoff is the ledger: double-fire a $50 key and the server total stays **$50, count 1** — not $100. That single number is the whole concept. (Verified live: double-firing key `k1` returned `ch_1 replayed:false` then `ch_1 replayed:true`, ledger `{total:50,count:1}`.)

The sequence diagram in the Diagram tab traces it: request → store miss → process + store → (timeout) → retry same key → store hit → replay.

## Tools

- **Fastify** — the HTTP server (fast, schema-first); use it to define the `/charge`, `/state`, `/reset` routes.
- **Zod** — validates *and* types the request body in one step (`{ amount>0, idempotencyKey }`); use it at the edge so the handler only ever sees trusted, parsed data.
- **`Map` (in-proc store)** — the idempotency store here for isolation; in production swap for **Redis** (`SET key result NX EX <ttl>`) or a DB table with a UNIQUE constraint on the key — same contract.
- **curl / HTTPie** — fire the same `idempotencyKey` twice from the terminal to prove the replay without the UI; the fastest way to test idempotency.
- **Chrome DevTools → Network** — inspect the two requests' payloads/responses; confirm the second returns `replayed:true` with the same `chargeId`.
- **pino (server logs)** — Fastify's logger; watch it to see one request do work and the duplicate short-circuit.
- **Postman/Insomnia or a `.http` file** — save the duplicate-request scenario to re-run idempotency checks during development.

The store is an in-process `Map` here to keep the lesson isolated — in production it's Redis or a DB table with a TTL and a uniqueness constraint on the key — but the contract is identical: same key in, same result out, work done exactly once.
