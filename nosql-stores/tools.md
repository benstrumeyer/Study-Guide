# NoSQL Stores: Tools

> The staff engineer's instrument panel for running five different data-structure families at once — the tools that answer "is the store lying to me, is it lagging, or is my key wrong?" before the incident makes you guess.

Running polyglot persistence means you never debug "the database." You debug *a specific store, at a specific layer,* with a tool built for that store's failure grammar. A `redis-cli MONITOR` tells you nothing about a DynamoDB hot partition; `nodetool tablestats` is useless when OpenSearch relevance ranking looks wrong. The staff move is knowing which panel to walk up to first, and having wired the gauges in *before* the pager goes off. This page is that panel.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `redis-cli` (`GET`/`SET`/`TTL`/`MONITOR`/`KEYS`) | "Is this key actually in the cache, with the TTL I think, and who is touching it?" | Cache hit/miss mysteries, TTL-eviction surprises, verifying server state independent of the app |
| MongoDB Compass | "Do my documents actually have the shape my code assumes?" | Schema drift, embedding-vs-referencing regret, checking whether an index is even used |
| `nodetool` (esp. `tablestats`) | "Is my data spread across partitions, or is one node on fire?" | Wide-column hot partitions, uneven partition-key distribution, node-level health |
| `cassandra-stress` | "Will this key design hold up under real write volume?" | Pre-production load validation of a partition/clustering key choice |
| OpenSearch Dashboards → Dev Tools (`GET /index/_search`, `_mapping`) | "Why did *this* document rank there, and is my field even analyzed the way I think?" | Relevance surprises, mapping mismatches, hand-crafting a query before it goes in code |
| ClickHouse `EXPLAIN pipeline` + `clickhouse-benchmark` | "Is my query actually reading one column, or scanning the whole table?" | Column-pruning verification, OLAP query that's mysteriously slow |
| AWS CLI (`dynamodb scan`) + DynamoDB Local | "What does the second store *really* contain right now?" | Confirming cross-store divergence, testing the outbox relay without touching prod AWS |
| `psql` | "Is the system of record correct, and did the outbox row actually commit?" | Verifying the authoritative source before you blame the projection |
| BullMQ Board / Bull-Board | "Is the pipeline draining, or is the worker wedged?" | Read-model lag, stuck/failed jobs between source store and projection |
| Structured server logs (pino) | "When exactly did the transaction commit vs. when did the relay run?" | Ordering questions across stores, reconstructing the timeline of a dual-write |
| Chrome DevTools → Network | "Is the cache actually faster, and what did the store return over the wire?" | Confirming a hit is really a hit, inspecting diverged/queued flags from the frontend |

## Core tools, deeply

### `redis-cli` — the truth serum for the cache layer

**What it is.** A direct line into the key-value store, bypassing your application entirely. `SET key value EX 60` writes with a 60-second TTL; `GET key` reads; `TTL key` tells you the seconds remaining; `MONITOR` streams every command the server is receiving in real time; `KEYS pattern` enumerates matching keys.

**How a staff engineer actually uses it.** Not to poke values — to *arbitrate*. When the app says "cache miss" and the dashboard says "hit rate 94%," someone is wrong, and the app's own logs can't referee because they're the thing under suspicion. You open `redis-cli` on the real server, `GET` the exact key the app claims it wrote, and check `TTL`. Nine times out of ten you discover the app is composing a slightly different key than it reads (a trailing tenant ID, a serialized-differently timestamp), or the TTL is far shorter than the freshness contract promised. Then you run `MONITOR` for ten seconds during live traffic and *watch* the real keys stream by — this instantly reveals key-shape drift that no amount of code reading will, because you see the literal bytes the app sends.

**One power move.** Run `MONITOR` on a canary node during a suspected thundering-herd and watch for a burst of identical `GET`s on the same key followed by identical `SET`s — that visual signature *is* a cache stampede (many requests missing simultaneously, all recomputing, all writing back). You don't infer it from latency graphs; you see it happen.

**Blind spot.** `MONITOR` shows you commands, not *causes*. It cannot tell you why the key expired — whether TTL elapsed, `maxmemory` eviction kicked it out under pressure, or the app deleted it. And running `KEYS *` against a large production instance is itself a hazard: it's O(N) and blocks the single-threaded server. `redis-cli` shows you the present; it has no memory of what the key held five minutes ago.

### MongoDB Compass — the schema-drift microscope

**What it is.** A GUI over document collections that lets you browse records, sample schemas, and inspect/explain index usage.

**How a staff engineer actually uses it.** Document stores let every record have a different shape — that's the feature and the trap. The tutorial uses Compass to browse pretty JSON. The staff engineer uses its schema-sampling view to catch **schema drift**: a field that's a string in 98% of documents and a number in the other 2%, or an embedded array that some older records simply don't have. That 2% is what throws the null-pointer in production at 3 a.m. The other real use is the explain-plan view — confirming that a query you *think* hits a secondary index is actually hitting it, not silently doing a collection scan because the index doesn't cover the sort.

**One power move.** Before a migration that assumes a field exists, use the schema view to get the *actual* presence percentage of that field across the live collection. If it's not 100%, your migration needs a backfill or a default — you've just turned a future incident into a code review comment.

**Blind spot.** Compass samples. On a huge collection it does not read every document, so a rare malformed shape can hide below the sampling threshold. It shows you what the documents *are*, never *why* they diverged — whether an old app version wrote them, a partial migration stopped halfway, or two services disagree on the schema.

### `nodetool` — the wide-column node-health stethoscope

**What it is.** Cassandra's cluster admin CLI. `nodetool tablestats` reports per-table storage and, critically, signals of how data is distributed across partitions.

**How a staff engineer actually uses it.** The characteristic wide-column failure is the **hot partition**: a partition key with too little cardinality routes a disproportionate share of reads/writes to one node while the rest of the cluster idles. You reach for `tablestats` to see partition size distribution — a partition orders of magnitude larger than the median is your smoking gun. This is a design bug (bad key choice) surfacing as an operational one (one node's latency spiking), and `nodetool` is where you connect the two.

**One power move.** When one node's latency is an outlier, check partition-size stats on *that node's* tables rather than assuming hardware. A skewed max-partition-size next to a small mean tells you the problem is your key model, not the box — and no amount of adding nodes will fix a key that hashes everything to one place.

**Blind spot.** `nodetool` sees the cluster's physical reality, not your query intent. It'll show you a hot partition but won't tell you which application code path created the key. And it's node-local in flavor — you often need to look across several nodes to see the whole skew.

### OpenSearch Dashboards Dev Tools — the relevance debugger

**What it is.** An in-browser console for hand-issuing queries against the search index: `GET /index/_search` to run a query and see scored hits, `GET /index/_mapping` to see how each field is typed and analyzed.

**How a staff engineer actually uses it.** Search bugs are rarely "no results" — they're "the *wrong* results ranked first," and that's a relevance problem, not a plumbing one. You reproduce the exact user query in Dev Tools and read the returned `_score` values, then check `_mapping` to confirm the field is analyzed the way you assumed (a `keyword` field is exact-match only; a `text` field is tokenized and scored). Half of all "search is broken" tickets resolve the moment you see the mapping and realize the field was never analyzed for full-text at all.

**One power move.** Ask the engine to *explain itself*: an OpenSearch search request can return a per-document scoring breakdown showing how term frequency and field weighting combined into the final score. Turn that on for the one document that's ranking wrong and you stop guessing about relevance — the engine hands you the arithmetic. (If you're unsure of the exact request flag, start from the `_search` request in Dev Tools and add the explain option there rather than guessing at syntax in application code.)

**Blind spot.** Dev Tools shows you *this* index's current state and scoring. It cannot tell you that the index is stale — that the document you're searching for was written to the source store 30 seconds ago and the pipeline hasn't projected it yet. A "missing" result in search is often a *lag* problem living in the worker, not a *query* problem living in the index. (See [the read-model pipeline lesson](./lessons/L10-unified-read-model.md).)

### ClickHouse `EXPLAIN pipeline` + `clickhouse-benchmark` — the column-pruning verifier

**What it is.** `EXPLAIN pipeline` shows how a query executes and which columns it reads; `clickhouse-benchmark` measures actual query timing under repetition.

**How a staff engineer actually uses it.** The entire value proposition of columnar storage is that a query touching three columns reads only three columns off disk. The failure mode is a query that *looks* narrow but forces a wide read — a `SELECT *`, an unindexed filter, a function that defeats the sort key. You use `EXPLAIN` to confirm the query reads only the columns you intended, then `clickhouse-benchmark` to prove the pruning translates into real wall-clock savings. Reasoning about it on paper is not enough; you verify the disk actually skipped the data.

**One power move.** When an OLAP query is slow, `EXPLAIN` it *before* touching indexes or hardware. If it's reading columns your `SELECT` never names, the fix is your query, not the cluster — and it costs nothing.

**Blind spot.** These tools reason about a single query's execution. They won't tell you the query is slow because of *write*-side pressure — a merge storm from too many small inserted batches — which is an operational condition, not a query-plan property. Columnar stores punish row-at-a-time writes; the benchmark of one read won't reveal that your ingestion pattern is the real problem.

### `psql` + AWS CLI (`dynamodb scan`) — the two-source arbiters

**What they are.** Direct clients into the two stores that most often disagree: `psql` into the Postgres system of record, `aws dynamodb scan` (against real AWS or DynamoDB Local) into the projected/replicated store.

**How a staff engineer actually uses them.** When two stores are supposed to hold the same data and a user reports "I saved it but it's gone," you do not debug the app — you query *both stores directly* and compare counts. `psql` confirms the authoritative row committed (and whether its outbox event row committed alongside it, in the same transaction); the AWS CLI confirms whether the second store received it. The gap between those two answers is the entire diagnosis: if Postgres has it and DynamoDB doesn't, you have a relay problem or a dual-write casualty, not a data-loss-in-Postgres problem. (This is the machinery of [the outbox lesson](./lessons/L08-outbox-dual-write.md).)

**One power move.** Query the outbox table directly for rows where the relayed marker is still null and ordered newest-first — that queue length *is* your replication-lag gauge, readable in one line without any dashboard. A growing count means the relay is behind or dead.

**Blind spot.** A `scan` is a point-in-time snapshot and, on a large table, an expensive one. Neither tool tells you *ordering* across the two stores — whether Postgres committed before or after the crash — only the current end state. For "when did what happen," you need the logs, not the row counts.

### BullMQ Board / Bull-Board + structured logs (pino) — the pipeline's flight recorder

**What they are.** Bull-Board is a UI over the Redis-backed job queue showing pending / active / completed / failed jobs. Pino emits structured JSON server logs you can grep and correlate.

**How a staff engineer actually uses them.** The read-model pipeline (source store → bus → worker → projection) fails silently: writes still succeed, but the projection stops updating because the worker wedged or jobs are piling up failed. Bull-Board is where you *see* that — a rising pending count or a stack of failed jobs is the lag made visible. The structured logs are where you reconstruct *ordering*: the exact millisecond a Postgres transaction committed versus when the relay processed it, which is the only way to reason about a race between two stores.

**One power move.** When the projection is stale, check the failed-jobs tab *first*, before touching the search index. A cluster of failures with the same error is the root cause; the empty search result is just the symptom two hops downstream.

**Blind spot.** The queue UI shows job *state*, not job *correctness* — a job can complete successfully while writing a wrong document because the join query returned stale data. "Completed" is not "correct." And logs only record what you chose to log; an un-instrumented commit is invisible no matter how carefully you read.

## Choosing under pressure — which tool first

- **"The cache is serving stale / missing data."** Start at `redis-cli`: `GET` the exact key and check `TTL`. Confirm the key *shape* with a short `MONITOR` before you suspect logic. Cross-check with DevTools Network only to confirm the app is even calling the cache. Most of these are key-composition or TTL bugs, visible in seconds directly in the store.

- **"One store has data the other doesn't" (cross-store divergence).** Two clients, side by side: `psql` on the source, AWS CLI `scan` on the target, compare counts. Then check the outbox queue length and Bull-Board's failed tab. You are localizing to *one hop* — commit, relay, or projection — not debugging the whole app. (Grounded in [outbox/dual-write](./lessons/L08-outbox-dual-write.md) and [the read-model pipeline](./lessons/L10-unified-read-model.md).)

- **"Search results are wrong or missing."** Split the question first: *missing* usually means lag (check the worker/queue), *wrong-order* means relevance (open Dev Tools, read `_score` and `_mapping`). Reaching for the search console when the real problem is a wedged worker is the classic wasted hour.

- **"One node / one partition is on fire in the wide-column store."** `nodetool tablestats` on the hot node, look at partition-size skew. This is a key-design diagnosis wearing an ops costume; the tool that reveals it is the cluster admin CLI, not your APM.

## Setup that pays rent

The incident is not the time to add logging. Wire these before you need them:

- **Emit the composed cache key in your logs on every miss.** The single most common cache bug is read-key ≠ write-key, and it's trivial to catch if the key is in the log and agonizing if it isn't. Log the key, the TTL you set, and hit/miss — cheaply, structured.

- **Make replication lag a standing gauge, not an investigation.** The count of un-relayed outbox rows (relayed-marker null) is your lag, readable with one `psql` query. Put it on a dashboard *now* so "is the pipeline behind?" is a glance, not a forensic dig. Same for queue depth in Bull-Board.

- **Log commit and relay timestamps in a correlatable form.** Give each business write an ID that flows into the outbox event and into the worker's logs (pino makes this natural). When two stores disagree, you'll reconstruct the timeline in minutes instead of guessing at ordering.

- **Pin service-liveness flags into your health endpoint.** The lesson demos model this well: a `pgOk` / `busOk` / `searchOk` flag per dependency, surfaced on a status route. When a store is down, you want the app to *say so* (with the fix hint) rather than fail deep in a handler with a stack trace that blames the wrong layer.

- **Stand up local emulators (DynamoDB Local, Docker-Compose Redis/Postgres/OpenSearch) as first-class dev infra.** Being able to reproduce a hot partition or a forced dual-write failure locally — the way the PoCs do with a fault toggle — means you debug the *pattern* on your laptop instead of in prod. The staff move is that the failure is reproducible on demand, not only when AWS throttles you.

- **Verify column pruning at build time for hot OLAP queries.** Bake an `EXPLAIN pipeline` check into review for any dashboard query expected to scan large tables. Catching a `SELECT *` that defeats columnar storage in review costs a comment; catching it in prod costs a query-cost spike.

The through-line: every one of these turns a future guessing game into a present-tense fact. That's the whole discipline — instrument the seams *between* stores before the seams are what's on fire.

## See also

- [./debug.md](./debug.md) — the debugging playbook that puts these instruments to work
- [./high-level-lesson.md](./high-level-lesson.md) — the ten-level overview and shared vocabulary for this guide
- [Caching](../caching/_index.md) — deeper on cache freshness, invalidation, and stampede control
- [Distributed systems](../distributed-systems/_index.md) — the consistency and replication theory under these stores
- [Message queues](../message-queues/_index.md) — the bus layer behind the read-model pipeline
