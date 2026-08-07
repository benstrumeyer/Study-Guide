---
tags: [redis, study-guide, tools]
---

# Redis: Tools

> The staff engineer's instrument panel for an in-memory, single-threaded data store — what each tool actually tells you, when to reach for it, and what it can never see.

Redis makes debugging deceptively easy and dangerously easy at the same time. Easy because the server is single-threaded and introspective — it will happily tell you what it is doing, how much memory it holds, and which command just blocked it. Dangerous because some of the most obvious tools (`KEYS`, `MONITOR`, a naive `DEBUG SLEEP`) will themselves stall the very server you are trying to diagnose. A staff engineer's edge here is knowing which instrument is safe to reach for under production load, and which one turns an investigation into a second incident.

This page assumes the vocabulary from [the concepts ladder](./concepts.md) — single-threaded execution, the keyspace, eviction, persistence, replication. If a term here is unfamiliar, that ladder is the route up.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `redis-cli` (interactive + one-shot) | "What is actually in this key / what does this command return right now?" | First contact with any instance; ad-hoc inspection; scripting checks in CI |
| `INFO` (sections) | "What is the overall health — memory, clients, persistence, replication, stats?" | The single most important first look; the vital-signs dashboard |
| `SLOWLOG` | "Which commands took too long, and how long?" | Latency complaints; hunting the one `O(N)` command hiding in a fast workload |
| `LATENCY` (history / doctor / reset) | "When did the event loop stall, and does Redis have a theory about why?" | Intermittent p99 spikes that SLOWLOG alone doesn't explain |
| `MEMORY` (usage / doctor / stats) | "Where is the RAM going, per key and in aggregate?" | Memory growth, fragmentation, choosing what to trim before an OOM |
| `MONITOR` | "What is the live command stream, verbatim?" | Last resort on a non-prod or low-traffic instance to see exactly what a client sends |
| `SCAN` family (`SCAN`/`HSCAN`/`SSCAN`/`ZSCAN`) | "What keys/fields exist matching a pattern, without blocking?" | Any keyspace audit on a live server — the safe replacement for `KEYS` |
| `OBJECT ENCODING` / `OBJECT FREQ` | "How is this value stored internally, and how hot is it?" | Memory surprises; confirming a structure fell out of its compact encoding |
| `CLIENT LIST` / `CLIENT INFO` | "Who is connected, what are they running, how much buffer are they holding?" | Connection exhaustion, a client with a huge output buffer, idle leaks |
| `redis-cli --latency` / `--latency-history` | "What is round-trip latency from *this* vantage point over time?" | Separating network/client latency from server-side latency |
| `redis-cli --bigkeys` / `--memkeys` | "Which keys are large enough to hurt?" | Sampling for the giant hash or list that skews everything |
| `--stat` | "What are ops/sec, memory, and connections doing second by second?" | A cheap live pulse during a load test or an unfolding incident |
| Keyspace notifications | "Which keys are changing/expiring, as events?" | Building event-driven flows; observing expiry behavior in situ |
| `redis-benchmark` | "What throughput/latency can this instance sustain for a given command mix?" | Capacity planning and before/after comparisons — never a substitute for real traffic |

---

## Core tools, deeply

### `redis-cli` — the universal probe

**What it is.** The reference client: an interactive REPL and a one-shot command runner against any reachable instance.

**How a staff engineer actually uses it.** Not as a place to type `GET foo`. The tutorial usage is the least of it. The real value is in the diagnostic flags that turn `redis-cli` into a purpose-built instrument without writing any code. You run `--latency` from the *same host as the application* to measure what the app actually experiences, then from a bastion to isolate whether latency is network or server. You pipe `--scan` output into shell filters to answer "how many keys match `session:*` and are any of them missing a TTL." You reach for `--bigkeys` when memory is high but you don't yet know which structure is the culprit. And you use one-shot mode inside CI and health checks so a red instance fails a deploy rather than a customer.

**One power move.** `redis-cli --scan --pattern 'prefix:*' | wc -l` gives you a live, non-blocking count of a key family on a production server — the question `KEYS` answers but must never be used to answer. Combine `--scan` with a small script that pipes each key to `MEMORY USAGE` and you get a per-family memory census without ever blocking the event loop.

**Its blind spot.** It shows you *one instance's answer to one question at one moment*. It cannot tell you about the aggregate over time, about a replica that disagrees with its primary, or about a stall that already ended. For "what happened five minutes ago" you need SLOWLOG, LATENCY history, or your external metrics — the CLI only ever speaks in the present tense.

### `INFO` — the vital signs

**What it is.** A single command that dumps grouped server state: `server`, `clients`, `memory`, `persistence`, `stats`, `replication`, `keyspace`, and more. You can request one section at a time.

**How a staff engineer actually uses it.** As the *first* command on any unfamiliar or unhealthy instance, before forming a hypothesis. You are reading a small number of load-bearing lines and ignoring the rest: `used_memory` vs. `used_memory_rss` and `mem_fragmentation_ratio` (is RAM being wasted to fragmentation?); `evicted_keys` and `keyspace_hits`/`keyspace_misses` (is this behaving like a cache or thrashing like an overfull one?); `rdb_last_bgsave_status` and `aof_last_write_status` (did the last persistence attempt actually succeed?); `connected_clients` and `blocked_clients`; `master_link_status` and `master_last_io_seconds_ago` on a replica (is replication actually flowing?); `instantaneous_ops_per_sec` as a live pulse. The skill is pattern-matching a handful of numbers into a shape — "cache under memory pressure," "replica falling behind," "persistence silently failing" — in under a minute.

**One power move.** Track `keyspace_hits` / (`keyspace_hits` + `keyspace_misses`) as your true cache hit rate and alert on it. A sudden hit-rate collapse is often the *earliest* and clearest signal of a stampede, a bad deploy that changed key names, or an eviction policy quietly dropping hot data — visible here long before latency graphs move.

**Its blind spot.** `INFO` is a snapshot of counters, most of them monotonic since start or since last reset. It tells you the *state and the totals*, not the *distribution or the timeline*. A perfect-looking `INFO` can hide a 200ms stall that happened between two polls. Pair it with LATENCY and SLOWLOG for the time dimension.

### `SLOWLOG` — the latency confessional

**What it is.** An in-memory ring buffer of commands whose execution time exceeded a configurable threshold, with the timestamp, duration, arguments, and client for each.

**How a staff engineer actually uses it.** SLOWLOG is where you catch the single expensive command that a fast average is hiding. Because Redis is single-threaded, one `O(N)` command — an `HGETALL` on a hash that grew to a million fields, a `SMEMBERS` on a huge set, a `LRANGE 0 -1`, an unbounded `ZRANGEBYSCORE` — doesn't just make *that* request slow, it makes *every other client* wait behind it. You set the threshold low enough to catch these but high enough not to log everything, then read the log looking not for the slowest single entry but for the *repeating* one: the command shape that shows up over and over is the systemic problem. Crucially, the duration recorded is pure command execution — it excludes network and the time the request spent queued — so a command in SLOWLOG is genuinely doing expensive work on the CPU, not just slow to arrive.

**One power move.** When a p99 spike is reported, `SLOWLOG GET` and immediately look at the *arguments*, not just the command name. `HGETALL user:42` being slow is not a Redis problem — it is a data-modeling problem: someone let a single hash grow unbounded. SLOWLOG turns "Redis is slow" into "this specific key outgrew its access pattern," which is a fix you can actually ship.

**Its blind spot.** It only captures time *inside* command execution. A stall caused by something outside the command path — a fork for `BGSAVE`, a big AOF rewrite, swap, a slow client draining a huge output buffer — will hurt every client's latency yet leave SLOWLOG nearly empty. When latency is bad but SLOWLOG is clean, the cause is almost always one of those out-of-band events, and LATENCY is your next stop.

### `LATENCY` (history / doctor / reset) — the event-loop stall detector

**What it is.** Redis's built-in latency monitoring: it samples spikes on the event loop, tags them by likely cause (fork, expire cycle, command, AOF, and so on), and `LATENCY DOCTOR` renders a human-readable analysis with suggestions.

**How a staff engineer actually uses it.** This is the tool for the class of problem SLOWLOG can't see — the periodic, correlated stall where "everything got slow for 300ms and then recovered." You enable latency monitoring with a threshold, let it run across the window when spikes happen, then read the history to see *what Redis itself blames*. When the spikes line up with fork events, you now suspect persistence (a big RDB snapshot or AOF rewrite on a large dataset copying pages under copy-on-write); when they line up with expire cycles, you suspect a wave of TTLs firing at once. `LATENCY DOCTOR` is genuinely useful as a second opinion because it encodes the maintainers' knowledge of what typically causes each spike type.

**One power move.** Correlate LATENCY spike timestamps against your persistence schedule and your TTL expiry pattern. A huge fraction of "mysterious periodic Redis latency" resolves to either fork-time on snapshots or a synchronized expiry stampede from setting the same TTL on millions of keys created in the same burst — both of which LATENCY will time-stamp for you and neither of which SLOWLOG will show.

**Its blind spot.** It measures stalls *the Redis process observed on its own event loop*. It cannot see latency that lives in the network, the client library, connection pool contention, or DNS. If `redis-cli --latency` from the app host is bad but Redis's own LATENCY history is clean, the problem is between the app and Redis, not inside Redis.

### `MEMORY` (usage / doctor / stats) — the RAM accountant

**What it is.** A family for memory introspection: `MEMORY USAGE <key>` estimates the bytes a specific key consumes including overhead, `MEMORY STATS` breaks down allocation by category, and `MEMORY DOCTOR` flags likely problems.

**How a staff engineer actually uses it.** When memory is climbing toward `maxmemory`, the question is never "how much RAM are we using" (INFO answered that) but "*what* is using it and *can I trim it*." You sample with `--bigkeys` or `--memkeys` to find the fat keys, then `MEMORY USAGE` the suspects to confirm. The staff insight is that Redis overhead is per-key: a million tiny keys can cost more in bookkeeping than a few large values, and `MEMORY DOCTOR` will often point at exactly that. You also watch `mem_fragmentation_ratio` — a ratio well above 1 means the OS has handed Redis far more RSS than it is logically using, which is a fragmentation problem with different remedies than "too much data."

**One power move.** Before an anticipated memory crunch, run a `--scan`-driven `MEMORY USAGE` census per key-prefix to build a memory budget by feature. When pressure hits, you already know which prefix to shorten TTLs on or evict, instead of discovering your data model live during an OOM.

**Its blind spot.** `MEMORY USAGE` is an *estimate*, and on large aggregate types it samples rather than walking every element, so it can undercount a pathological structure. And no memory tool explains *why* a key got big — that a producer stopped trimming a stream, or a set is accumulating members that are never removed. Memory tools find the fat key; only the code and the access pattern explain how it got fat.

### `MONITOR` — the firehose (handle with care)

**What it is.** A debugging stream that echoes *every command* the server processes, in real time, to your client.

**How a staff engineer actually uses it.** Sparingly, and almost never on a busy production primary. Its legitimate use is on a staging instance or a quiet replica when you need ground truth about *exactly* what a client library is sending — the serialization, the argument order, the surprise `SELECT` or `AUTH` or extra round-trip your ORM inserts. When a client "isn't doing what the code says," MONITOR settles the argument in seconds.

**One power move.** Point an application integration test at a dedicated Redis, run one user flow, and capture the MONITOR stream: it becomes a precise, reviewable record of every command that flow generates — perfect for catching an N+1 pattern where the app fires a hundred `GET`s it could have batched with one `MGET` or a pipeline.

**Its blind spot — and its danger.** MONITOR imposes real overhead: the server must format and ship every command to your connection, which on a high-throughput instance can measurably slow the whole server and flood your terminal into uselessness. It is an observation that changes the system. On a hot production box it can itself become the incident. Treat it as a scalpel for quiet instances, never as a monitoring strategy.

### `SCAN` family — the safe keyspace walk

**What it is.** Cursor-based iterators (`SCAN` over the keyspace, `HSCAN`/`SSCAN`/`ZSCAN` over big aggregate values) that return a slice of results plus a cursor to resume, so you never hold the server for the full traversal.

**How a staff engineer actually uses it.** As the categorical replacement for `KEYS` and for any operation that would otherwise touch a whole large collection at once. Because the single thread is sacred, walking a million-key namespace or a million-field hash *must* be chunked, and SCAN's cursor is how you do it without a multi-hundred-millisecond stall that freezes every other client. You accept SCAN's contract in return: it guarantees keys present for the whole scan are returned and won't return a key twice within one full pass, but a live keyspace means you may miss keys created mid-scan or see churn — which is the correct tradeoff for a system that must stay responsive.

**One power move.** Any maintenance job — mass-expiring stale keys, migrating a naming scheme, auditing for keys missing a TTL — should be SCAN-driven with a bounded `COUNT` hint and a small sleep between batches, so cleanup never competes with production traffic for the event loop. This is the difference between a background chore and a self-inflicted outage.

**Its blind spot.** SCAN gives you keys, not a consistent snapshot. You cannot reason about the keyspace as it existed at one instant, and you cannot trust a count derived from SCAN to be exact on a mutating server. For "how many keys total" trust `INFO keyspace`; use SCAN for "which keys, roughly, matching this shape."

---

## Choosing under pressure

The instinct to reach for the *interesting* tool is the enemy under load. Match the tool to the symptom:

- **"Redis is slow / latency is up."** Start with `INFO` (is memory near `maxmemory`, are evictions climbing, is a replica lagging, did persistence just fire?). Then `SLOWLOG GET` — is one command shape eating the thread? If SLOWLOG is clean, go to `LATENCY HISTORY` / `LATENCY DOCTOR` — the cause is out-of-band (fork, expiry wave, AOF). Only after that do you measure round-trip with `redis-cli --latency` to rule in/out the network. The order matters: it moves from cheapest and most likely (a fat command, memory pressure) to subtler out-of-band stalls, and finally to the network — so you don't blame the wire for a `HGETALL`.

- **"Memory is climbing / we're about to OOM."** `INFO memory` for the shape (real growth vs. fragmentation — check `mem_fragmentation_ratio`). Then `--bigkeys`/`--memkeys` to find the fat keys, `MEMORY USAGE` to confirm, `MEMORY DOCTOR` for a second opinion. Decide: trim TTLs, evict a prefix, or fix the producer that stopped trimming. Reaching for eviction-policy changes first is a mistake — understand *what* is growing before you change *how* Redis discards.

- **"The cache isn't helping / backend load spiked."** Compute hit rate from `INFO stats` (`keyspace_hits` vs. `keyspace_misses`). A collapsed hit rate points at a stampede on an expired hot key, a deploy that renamed keys, or eviction dropping hot data — three very different fixes. This is your fastest route from a backend symptom to a Redis root cause. See [the caching guide](../caching/_index.md) for the mitigation patterns.

- **"A client is misbehaving / connections are exhausted."** `CLIENT LIST` to see who is connected, what each is running, and — critically — output-buffer sizes. A single slow consumer with a ballooning output buffer (common with Pub/Sub or a huge reply) can pin memory and latency. On a quiet instance, `MONITOR` for one flow to see the exact command stream. Never `MONITOR` the hot primary to chase this.

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. Everything below is configured *before* you need it, so the data already exists when the pager goes off.

- **Turn on SLOWLOG with a deliberate threshold, and export it.** A SLOWLOG you read for the first time during an incident only holds the last few entries in its ring buffer — often already overwritten by the flood. Scrape it into your metrics/log pipeline continuously so you have history, and set the threshold low enough to catch genuine offenders without logging every command.

- **Enable latency monitoring in the baseline config.** LATENCY only records spikes above its threshold while monitoring is on. Enable it as standard config on every instance so the fork stalls and expiry waves are already time-stamped when you go looking, instead of you enabling it and then waiting for the problem to recur.

- **Alert on the derived signals, not just the raw ones.** Cache hit rate (from `keyspace_hits`/`keyspace_misses`), eviction rate (`evicted_keys` delta), replica lag (`master_last_io_seconds_ago`), memory headroom against `maxmemory`, and persistence success (`rdb_last_bgsave_status`, `aof_last_write_status`). These are the numbers that turn silent degradation into a page. A failing background save that nobody alerts on is a data-loss incident waiting for the next restart. Pipe latency percentiles and these counters into your platform — see [SRE reliability engineering](../sre-reliability-engineering/_index.md) for how these become SLOs.

- **Standardize a key-naming convention and enforce TTL discipline.** Colon-delimited namespaces (`feature:entity:id`) are what make `--scan --pattern` audits, per-prefix memory censuses, and targeted eviction possible at all. A keyspace without a convention is a keyspace you cannot instrument. Equally, an audit job that flags keys *missing* a TTL catches the unbounded-growth bug before it becomes an OOM.

- **Keep a quiet instance you can safely `MONITOR`.** Because the most powerful command-level tool is too dangerous for the hot primary, having a replica or staging instance that mirrors real client behavior means you can use MONITOR and heavy sampling freely when you need ground truth.

- **Know your persistence and fork cost in advance.** Measure how long a `BGSAVE` fork stalls the event loop on your actual dataset size *before* production, so that when LATENCY blames fork during an incident you already know whether that is normal for your data volume or a regression. This ties directly into [the persistence lesson](./lessons/L06-persistence-rdb-and-aof.md).

---

## See also
- [Debugging at staff level](./debug.md) — the playbook that uses these instruments
- [Concepts ladder](./concepts.md) — the route up, rung by rung
- [Caching patterns lesson](./lessons/L04-caching-patterns-and-stampede-control.md) — hit rate, stampedes, and what the tools reveal
- [Memory & eviction lesson](./lessons/L05-memory-management-and-eviction.md) — reading `INFO memory` and `MEMORY` output in context
- [Caching (guide)](../caching/_index.md) · [SRE reliability engineering](../sre-reliability-engineering/_index.md) · [Debugging (guide)](../debugging/_index.md)
