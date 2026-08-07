# Document stores & Redis structures

> Two stores, each doing what it does best: MongoDB holds a whole order as a single JSON document so you fetch it in one read; Redis tracks spending ranks and queues jobs using its native sorted-set and list structures in microseconds.

## Intuition

**Embedding vs referencing.** Imagine a paper order form. You could staple every line-item directly onto the order sheet — one staple, all the data, one glance. That is *embedding*. Or you could keep a separate filing cabinet of items and put a reference number on the order. That is *referencing* (normalisation). Embedding is great when you always read the order and its items together. Referencing is great when items are shared across many orders and you hate duplicating them.

**Redis structures.** Redis is not just a key-value store. Think of it like a whiteboard with specialised sections: a **list** where you pin sticky-notes in a queue (LPUSH left, RPOP right = FIFO); a **sorted set** where every person has a numeric score and the board always shows them ranked — update Alice's score by 49 and she moves up automatically. O(log N) inserts, O(log N + result) range reads.

## What's actually happening

**MongoDB document model.** MongoDB stores JSON-like BSON documents in a *collection* (roughly a table without a fixed schema). This PoC stores an order as one document: the top level holds `customer`, `total`, `status`, `placedAt`, and an `items` array holding every line-item inline. No JOIN is ever needed — one `findOne` returns everything. The tradeoff: if an item's price changes, every embedded copy must be updated. For orders, that is fine — a placed order captures the price at point of sale.

**Redis sorted set (`ZSET`).** The leaderboard key holds `(member=customerName, score=cumulativeSpend)`. Each new order calls `ZADD key INCR <amount> <customer>` — atomically incrementing the existing score or creating a new entry. `ZREVRANGE key 0 9 WITHSCORES` returns the top 10 in descending order in a single round-trip. The underlying skip-list keeps members sorted at all times with O(log N) insertions.

**Redis list as a queue.** Each new order also pushes a lightweight job object onto a Redis list with `LPUSH`. A "worker" (simulated by the pop endpoint) dequeues with `RPOP` — last-in is tail, so LPUSH + RPOP = FIFO. In production you would use `BLPOP` or BullMQ for reliable at-least-once delivery with retries, but the data structure is identical.

## Walkthrough

The PoC has a Fastify backend (`server.ts`) and a React client (`Demo.tsx`) with three live panels.

**`POST /orders`** — validates the body (Zod: customer + items array). Computes total. Inserts an embedded order document into MongoDB (`insertOne`). In the same request, `LPUSH`es a job summary and `ZADD INCR`s the customer's score. Both stores are attempted independently; if one is down the other still works and the route degrades gracefully.

**`GET /orders`** — `find({}).sort({ placedAt: -1 }).limit(20)` returns the 20 most-recent embedded documents. The client renders each order with its inline items visible — the whole point of embedding is visible here: no second request needed to see the line-items.

**`GET /leaderboard`** — `ZREVRANGE … WITHSCORES` returns top-10 customers. Every order write increments the score atomically, so this is always current.

**`GET /queue` / `POST /queue/pop`** — `LRANGE` peeks the head of the list (left side = newest pushes). Pop dequeues from the tail (RPOP = FIFO), optionally updating the order's status to `processed` in MongoDB.

**Demo flow to try:** Place several random orders. Watch the leaderboard re-rank as totals accumulate. Pop jobs one by one and watch order status flip to `processed`. Hit Reset to start over. If MongoDB is down, the leaderboard and queue still work. If Redis is down, the orders still persist.

The concept callout in the UI restates the tradeoff in one sentence so it sticks.

## Tools

- **MongoDB Node.js driver (`mongodb`)** — the official driver; use `MongoClient`, `collection.insertOne`, `collection.find` with projection/sort/limit, and `createIndex` on startup. Where to use: any time you need a document store; it is the reference client for MongoDB.
- **ioredis** — the most widely-used production Redis client for Node; supports `lazyConnect`, pipelines, and Lua scripting. Use it anywhere you talk to Redis; use `ZADD INCR` for atomic score increments and `LRANGE`/`RPOP` for queues.
- **Zod** — validates and narrows untrusted request bodies in one call; the `.safeParse` form never throws and returns a typed result or a rich error. Use at every route boundary.
- **Fastify** — the HTTP layer; low-overhead, schema-first, works well with `async`/`await`. Routes return plain objects; Fastify serialises to JSON automatically.
- **MongoDB Compass** — GUI for inspecting collections, documents, and indexes. Open it and browse the `orders` collection to see the embedded structure live; use the Explain Plan tab to see index hits.
- **Redis CLI / `redis-cli`** — run `ZREVRANGE poc:nosql.L03:leaderboard 0 -1 WITHSCORES` and `LRANGE poc:nosql.L03:queue 0 -1` directly to see raw data without the UI. Fastest way to verify commands work as expected.
- **curl / HTTPie** — `curl -X POST localhost:3000/api/pocs/nosql-stores.L03/orders -d '{"customer":"Alice","items":[{"name":"Widget","qty":2,"unitPrice":9.99}]}'` to test the route in isolation.
- **Chrome DevTools → Network** — watch the three parallel GET requests on load; confirm response shapes match what the server returns, especially the embedded `items` array inside each order.
- **Docker compose (profiles `doc` + `cache`)** — `npm run up:doc` starts MongoDB, `npm run up:cache` starts Redis. Both must be running for the full demo; each panel degrades to a red banner if its service is absent.
