# What Redis Actually Is: The Key-Value Core
> **RAM is the database**: Redis keeps your data in memory and answers commands over a socket — that one fact explains almost everything about it.

**Tier:** Beginner  ·  **Lesson handle:** Stand up a local Redis, connect with redis-cli, and build a working page-view counter using INCR plus a naming convention like `views:page:home`.

---

## Intuition

Picture a cloakroom attendant at a very busy coat check.

You walk up, hand over your coat, and say "call it `coat:alice`." The attendant tucks it on a shelf right in front of them — not in a back room, not in a filing cabinet, not on a server three floors down — just there, arm's reach away. When you come back and say "give me `coat:alice`," the attendant turns around, grabs it in under a second, and hands it back. No looking through folders. No spinning a disk. No translating your request into a query that gets parsed, planned, and executed by a cost optimizer. Just: find the label, return the thing.

That is Redis.

The "coats" are your values — text, numbers, lists, whatever. The "labels" are your keys — plain strings you invent. The entire world of Redis starts with that one concept: a key maps to a value, the server lives in RAM, and consequently the server is extremely fast.

Now stretch the analogy a bit. This particular attendant only ever works one coat at a time. There is no second window, no parallel processing. Every request goes through the same pair of hands, one at a time, in the order received. Sounds like a bottleneck — but because every operation happens in memory and typically finishes in microseconds, one pair of hands is sufficient for hundreds of thousands of requests per second. Single-threaded operation turns out to be a feature: it eliminates an entire class of race conditions that haunt multi-threaded databases.

Finally, the cloakroom has no safe deposit box overnight. If the building loses power, the coats are gone. Redis stores data in RAM, and RAM does not survive a power cut. There are ways to tell Redis to write to disk periodically — we will cover those in lesson 6 — but the default position is: "I am fast because I live in memory, and if the power goes out, you lose recent writes." Understanding that tradeoff up front is the whole point of this lesson.

---

## What's actually happening

### The architecture in one paragraph

When you start a Redis server, it opens a TCP port (by default port 6379) and begins waiting for connections. Clients connect, send text commands in a simple wire protocol called RESP (Redis Serialization Protocol), and the server reads those commands, executes them against an in-memory data store, and sends back a response — then immediately waits for the next command on that same connection. The event loop driving all of this is single-threaded for command execution (some I/O and background work do use threads, but your commands run serially). Because the data lives in RAM, the time from "command arrives" to "response sent" is typically well under a millisecond on local hardware, and often in the single-digit-microseconds range on a loopback socket.

### The key namespace

Every piece of data in Redis has a key. Keys are binary-safe strings — they can contain anything, including spaces and null bytes — but in practice everyone uses printable ASCII and adopts a naming convention using colons as separators: `user:1042:email`, `views:page:home`, `session:abc123`. There are no tables, no schemas, no databases in the relational sense. All keys from all your application subsystems share one flat namespace inside a single Redis instance (Redis does offer numbered logical databases 0–15, but this is more of a namespacing convenience than true isolation — avoid leaning on it in production).

The colon convention is purely social. Redis does not parse it or give it meaning. You choose it because it makes keys readable and keeps different features from colliding. A key named `email` for a user could mean anything; a key named `user:1042:email` is unambiguous.

### The string type

Every lesson in this series builds on one foundational type: the **string**. In Redis, "string" is a misnomer — it really means "blob of bytes up to a maximum size." You can store plain text, JSON, a serialized protobuf, or a raw integer and Redis will not complain. The value is opaque bytes as far as the storage engine is concerned.

What makes strings interesting is that Redis is clever about what it stores internally. If the value looks like an integer, Redis stores it as an actual integer rather than a character sequence. This is what makes INCR possible: Redis can atomically add one to an integer-valued key without you having to GET the value, parse it in your application, increment it, and SET it back (which would create a race condition if two clients do it simultaneously).

### The request/response model

Redis uses a simple synchronous request/response loop by default. You send a command; you wait for the reply; you send the next command. This is sometimes called the "ping-pong" model. Each round trip costs network latency — typically a fraction of a millisecond on a local network, but it adds up if you send thousands of individual commands. (Lesson 7 covers pipelining, which batches commands to amortize that cost. For now, just know the default is one-command-one-reply.)

### Why in-memory means fast

A modern SSD delivers data in the range of tens to hundreds of microseconds per random read. A rotational disk is worse by orders of magnitude. Main memory delivers data in tens of nanoseconds. Redis sits at the memory end of that spectrum. This is not a subtle difference — it is three to four orders of magnitude faster than disk at the extremes. For read-heavy workloads, the practical consequence is that a single Redis instance can serve hundreds of thousands of simple GET operations per second without breaking a sweat, while a disk-backed database doing the equivalent random reads would saturate its I/O long before that.

The cost is equally stark: RAM is expensive per gigabyte compared to disk, and it is volatile — data disappears on power loss or process restart unless you explicitly configure persistence. Redis is not a replacement for your primary database. It is a layer that sits in front of it, answering the most frequent questions from memory so the database does not have to.

### Single-threaded command execution

One of the most disorienting facts about Redis for people coming from relational databases is that it processes commands on a single thread. There is no locking, no row-level concurrency, no MVCC. Commands execute serially, atomically, one after another. This means that `INCR views:page:home` is always safe — no two clients can interleave their reads and writes of that counter because only one command runs at a time. For the purposes of this lesson, the key insight is: operations on a single key are automatically atomic because everything is single-threaded. You do not need a transaction just to increment a counter.

---

## The workflow (copy this)

### Step 1: Install Redis locally

**On macOS with Homebrew:**
```bash
brew install redis
brew services start redis
```

**On Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install redis-server
sudo systemctl start redis-server
```

**On Windows:**
Redis does not have an official Windows build. The easiest options are:
- Use WSL2 (Windows Subsystem for Linux) and install via apt inside it.
- Run via Docker: `docker run -d -p 6379:6379 redis`

**Verify it is running:**
```bash
redis-cli ping
```
Expected output: `PONG`

If you see `PONG`, Redis is running and accepting connections.

### Step 2: Open the redis-cli REPL

```bash
redis-cli
```

You will see a prompt like `127.0.0.1:6379>`. This is the Redis command-line interface. It connects to your local Redis on port 6379 and lets you type commands interactively. Think of it as the Redis equivalent of a SQL shell.

### Step 3: Learn the five basic string commands

Type each of these at the `redis-cli` prompt and observe the response.

**SET — store a value under a key:**
```
127.0.0.1:6379> SET greeting "hello world"
OK
```

**GET — retrieve the value for a key:**
```
127.0.0.1:6379> GET greeting
"hello world"
```

**DEL — delete a key:**
```
127.0.0.1:6379> DEL greeting
(integer) 1
```
The `(integer) 1` means one key was deleted. DEL returns the count of keys actually removed.

**EXISTS — check whether a key exists:**
```
127.0.0.1:6379> EXISTS greeting
(integer) 0
```
Returns 1 if the key exists, 0 if it does not. Note that after DEL, it is gone.

**INCR — atomically increment an integer-valued key by 1:**
```
127.0.0.1:6379> SET counter 0
OK
127.0.0.1:6379> INCR counter
(integer) 1
127.0.0.1:6379> INCR counter
(integer) 2
127.0.0.1:6379> INCR counter
(integer) 3
```
INCR creates the key with value 0 if it does not exist, then increments it. So you do not even need the SET — you can just INCR a key that has never been set and it starts at 1.

**APPEND — append a string to the existing value:**
```
127.0.0.1:6379> SET name "hello"
OK
127.0.0.1:6379> APPEND name ", world"
(integer) 12
127.0.0.1:6379> GET name
"hello, world"
```
APPEND returns the new length of the string. If the key does not exist, APPEND creates it with the given value.

### Step 4: Explore the key namespace

```
127.0.0.1:6379> SET user:1:name "Alice"
OK
127.0.0.1:6379> SET user:1:email "alice@example.com"
OK
127.0.0.1:6379> SET user:2:name "Bob"
OK
127.0.0.1:6379> GET user:1:name
"Alice"
127.0.0.1:6379> GET user:2:name
"Bob"
```

Notice that Redis does not know or care that these three keys are "related." To Redis, `user:1:name`, `user:1:email`, and `user:2:name` are three completely independent keys that happen to share a naming prefix. The colon structure is entirely a convention you impose.

### Step 5: Build the page-view counter

Now put it together into something real. Imagine you have a website with two pages: a home page and an about page. You want to count how many times each has been viewed.

```
127.0.0.1:6379> INCR views:page:home
(integer) 1
127.0.0.1:6379> INCR views:page:home
(integer) 2
127.0.0.1:6379> INCR views:page:home
(integer) 3
127.0.0.1:6379> INCR views:page:about
(integer) 1
127.0.0.1:6379> GET views:page:home
"3"
127.0.0.1:6379> GET views:page:about
"1"
```

That is a production-grade page-view counter. Each time your web server handles a request for the home page, it calls `INCR views:page:home`. Each time it serves the about page, it calls `INCR views:page:about`. The keys are named by convention so that every engineer on your team can infer their purpose. The operation is atomic — even if a hundred requests arrive simultaneously, each INCR executes one at a time and the count is always accurate.

Compare this to the SQL equivalent. Naively, you might have a `page_views` table with a `count` column, and your application would:
1. Open a connection (or grab one from a pool).
2. Send `SELECT count FROM page_views WHERE page = 'home'`.
3. Wait for the disk-backed query to execute.
4. Parse the result.
5. Compute `count + 1` in application code.
6. Send `UPDATE page_views SET count = ? WHERE page = 'home'` — now you need to lock the row to avoid a race condition.
7. Wait again.
8. Close or return the connection.

With Redis: `INCR views:page:home`. One round trip. Sub-millisecond. Atomic. No race conditions. No locks you have to manage. The server does the arithmetic.

### Step 6: Check a few utility commands

```
127.0.0.1:6379> TYPE views:page:home
string

127.0.0.1:6379> OBJECT ENCODING views:page:home
"int"
```

`TYPE` tells you what Redis data type a key holds. `OBJECT ENCODING` reveals the internal representation — because the value is an integer, Redis stores it as `int` rather than a raw byte string, which is what makes INCR efficient.

```
127.0.0.1:6379> DBSIZE
(integer) 6
```

`DBSIZE` tells you how many keys exist in the current logical database. Useful for sanity checks in development.

---

## Produce the artifact

Here is the skeleton of a minimal Node.js page-view counter. Fill in the connection details for your environment and run it.

```javascript
// page-view-counter.js
// Dependencies: npm install redis
// Run: node page-view-counter.js

const { createClient } = require('redis');

async function main() {
  const client = createClient({ url: 'redis://localhost:6379' });

  client.on('error', (err) => console.error('Redis client error', err));
  await client.connect();

  // Simulate three page views on the home page
  const pageName = 'home';
  const key = `views:page:${pageName}`;

  const view1 = await client.incr(key);
  const view2 = await client.incr(key);
  const view3 = await client.incr(key);

  console.log(`View counts after three visits: ${view1}, ${view2}, ${view3}`);

  // Read the final count
  const totalViews = await client.get(key);
  console.log(`Total views for "${pageName}": ${totalViews}`);

  // Check that the key exists
  const exists = await client.exists(key);
  console.log(`Key "${key}" exists: ${exists === 1}`);

  await client.disconnect();
}

main().catch(console.error);
```

Expected output (assuming this is the first run after a fresh Redis start):
```
View counts after three visits: 1, 2, 3
Total views for "home": 3
Key "views:page:home" exists: true
```

If you run it a second time without restarting Redis, the counts will continue from where they left off — which is exactly the behavior you want in production.

**Extend the artifact:** Add a second page (`about`), record five views for it, then print a summary of all page views. You will notice you need to know the key names ahead of time to retrieve them — there is no built-in "list all counters" that is efficient at scale. We will address that in lesson 3 when we cover SCAN.

---

## Pitfalls

### Pitfall 1: Using KEYS * in production

At some point you will want to see "all the keys." Redis has a command for this: `KEYS *`. Run it in development and it works great. Run it in production against a Redis instance with millions of keys and you will block every other client for potentially seconds while Redis iterates the entire keyspace.

`KEYS` is a O(N) scan of the whole keyspace, and because Redis is single-threaded, nothing else can run while it executes.

**The fix:** Use `SCAN` instead, which iterates in small batches without blocking. We cover SCAN in lesson 3. For now, avoid `KEYS *` outside of local development.

### Pitfall 2: Treating Redis as a durable primary store

"I stored it in Redis" does not mean "it is safely persisted." By default, if your Redis process restarts, any keys written since the last snapshot or AOF flush are gone. Developers sometimes discover this the hard way after a deployment restart clears their "database."

**The fix:** Know what you are using Redis for. If the data is a cache, losing it on restart is acceptable — your application falls back to the source of truth. If the data must survive restarts (session tokens, counters you cannot reconstruct), configure persistence explicitly. Lesson 6 covers how.

### Pitfall 3: INCRing a non-integer key

If a key's value is not an integer (or is empty), INCR fails.

```
127.0.0.1:6379> SET mykey "not-a-number"
OK
127.0.0.1:6379> INCR mykey
(error) ERR value is not an integer or out of range
```

**The fix:** Use INCR only on keys that either do not exist yet (Redis will initialize to 0) or whose values are integer strings. If you are mixing use cases on a key — sometimes a counter, sometimes a string — step back and use separate keys.

### Pitfall 4: Assuming colons have special meaning

The naming convention `views:page:home` is just a string. Redis does not parse it, does not create hierarchies from it, and does not let you do `GET views:page:*` to retrieve all page views. The colons are cosmetic.

**The fix:** Embrace the convention for readability, but remember that retrieving all keys matching a pattern requires SCAN (lesson 3) or a separate index — for example, a Set that tracks known page names. Plan your access patterns before you design your key schema.

### Pitfall 5: Opening a new connection per command

In the Node.js example above, we create one client and reuse it for all three INCR calls. A common mistake in web frameworks is to create a new Redis connection for every HTTP request. Connections are not free — the TCP handshake plus the auth round trip add latency, and Redis has a connection limit.

**The fix:** Create a single Redis client (or a small connection pool) at application startup and share it across requests. Almost every Redis client library has a pooling mechanism or recommends a singleton pattern.

### Pitfall 6: Ignoring the memory cost of many small keys

Every key in Redis has overhead beyond the value itself — the key string, internal metadata, and the hash table entry. If you store millions of tiny values as individual keys, the per-key overhead can dominate your memory footprint.

**The fix:** For high-cardinality data (e.g., a value per user), consider the Hash type (lesson 2) which packs many field-value pairs into a single key more efficiently. For now, just be aware that "more keys" does not mean "proportional more memory for values" — there is overhead on each side.

---

## Terms used

**Key** — A binary-safe string that names a piece of data in Redis. All keys share one flat namespace. The colon-separated naming convention (`user:1:name`) is a community standard, not a Redis feature.

**Value** — The data stored at a key. For the string type, this is an arbitrary blob of bytes up to a generous size limit. Check current documentation for exact limits.

**String type** — Redis's foundational and most versatile data type. Despite the name, it stores arbitrary bytes. Redis internally represents integer-valued strings as actual integers to enable atomic arithmetic.

**RESP (Redis Serialization Protocol)** — The text-based wire protocol Redis uses for all client-server communication. You rarely interact with it directly; client libraries handle serialization for you.

**redis-cli** — The official command-line client that ships with Redis. Opens an interactive REPL against a running Redis server.

**INCR** — An atomic command that increments the integer value of a key by 1, creating the key at 0 before incrementing if it does not exist. Returns the new value.

**APPEND** — Appends a string to an existing key's value (or creates the key). Returns the new string length.

**DEL** — Deletes one or more keys. Returns the count of keys actually removed.

**EXISTS** — Returns 1 if the key exists, 0 if it does not. Can accept multiple keys and returns the count of existing ones.

**DBSIZE** — Returns the number of keys in the currently selected logical database.

**TYPE** — Returns the Redis data type of a value stored at a key: `string`, `list`, `set`, `zset`, `hash`, or `stream`.

**Single-threaded execution** — Redis processes one command at a time on a single thread. This makes individual commands atomic and eliminates most concurrency bugs, at the cost of one long command blocking all others.

**Volatile memory / RAM** — The medium where Redis stores all data. Extremely fast (nanosecond access) but lost on power cycle or process restart without persistence configuration.

**Persistence** — The mechanism by which Redis optionally writes data to disk so it survives restarts. Covered in lesson 6.

**Flat namespace** — Redis has no tables, schemas, or hierarchical structure for keys. Every key exists at the same level. Organization is entirely a matter of naming convention.

**Logical database** — Redis supports numbered "databases" (0 through 15 by default) within a single instance, selectable with the `SELECT` command. They share the same process and memory — avoid using them as a substitute for true isolation.

---

## Going deeper

You now have the foundation: Redis is an in-memory key-value server, keys are a flat namespace of strings, the string type is the simplest and most atomic building block, and speed comes directly from RAM at the cost of durability.

The natural next question is: what do you do when a plain string is not the right shape for your data? Tracking a page-view count with a single integer key is clean. Storing a user's profile — name, email, signup date, plan — as individual string keys works but feels awkward. Modeling a leaderboard with scores as string keys and sorting them in application code is slow and error-prone.

**Lesson 2** answers exactly this: it introduces the four remaining core data structures — Hashes, Lists, Sets, and Sorted Sets — and teaches you to match the shape of your data to the structure that makes the access pattern trivially cheap. Where this lesson showed you the fast lane for a single atomic value, lesson 2 shows you the fast lanes for collections.

Before moving on, make sure you can answer these without looking:

1. Why does INCR avoid the race condition that `GET → add 1 → SET` creates?
2. If you restart your Redis server right now, will your `views:page:home` counter survive? Why or why not?
3. What does the colon in `views:page:home` mean to Redis?
4. Why is `KEYS *` dangerous in production?

If any of those trip you up, reread the relevant section before proceeding. The answers are load-bearing for everything that follows.
