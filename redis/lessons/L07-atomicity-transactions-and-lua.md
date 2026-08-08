# Atomicity: Transactions, Pipelining, and Lua Scripting
> **Composing operations correctly**: Redis is single-threaded, so per-command atomicity is free — but multi-step correctness requires understanding three very different tools.

**Tier:** Advanced  ·  **Lesson handle:** Implement an atomic "reserve one inventory unit if available" operation both as a WATCH/MULTI/EXEC retry loop and as a Lua script, then argue which you'd ship and why under contention.

---

## Intuition

Picture a coat-check room with exactly one attendant. Because there is only one person behind the counter, no two guests can be served simultaneously — each transaction happens one at a time, in strict order. That is Redis. Every command you send is processed completely before the next one begins. No two commands ever interleave. This is where Redis gets its per-command atomicity for free: the single-threaded model is the guarantee.

Now imagine you need to do two things in sequence: check whether a coat hook is free, then hang a coat on it. If you are the only guest, no problem — you check, you hang, done. But if fifty guests all rush the counter at the same moment, the attendant still serves them one at a time, but your "check" and your "hang" are two separate visits to the counter. Another guest's coat could go on that hook between your two trips.

This is the multi-step problem Redis presents to every application that needs to read, decide, and then write based on the result. The single-threaded model guarantees each individual command is safe, but it says nothing about what happens between commands.

Redis gives you three tools to address this:

1. **Pipelining** — Bundle multiple commands into a single network trip. Faster, but the server still executes them one by one and other clients can slip commands in between yours.
2. **MULTI/EXEC transactions** — Queue a batch of commands and execute them as an uninterruptible block. No other client's commands can land in the middle. But if your logic is wrong, Redis will not roll back.
3. **Lua scripting (EVAL/EVALSHA)** — Run arbitrary code inside the server itself. The entire script executes atomically. This is the closest Redis gets to a stored procedure.

Each tool solves a different problem. Confusing them — especially mistaking pipelining for atomicity — is one of the most common production bugs in Redis-backed systems.

---

## What's Actually Happening

### The single-threaded event loop

Redis processes commands on a single OS thread running an event loop. When a command arrives, it runs to completion before the loop picks up the next one. This means:

- `GET mykey` is atomic. Nobody can observe it half-done.
- `INCR counter` is atomic. Read-increment-write is one indivisible operation.
- `GET mykey` followed by `SET mykey newval` is **not** atomic. They are two separate events in the loop, and other clients execute between them.

The event loop is also why long-running operations are dangerous: anything that takes 50 ms blocks every other client for 50 ms. This will matter a great deal when we get to Lua.

### Pipelining: a transport optimization, not atomicity

When your application sends commands to Redis, each round trip carries latency. On a local network that might be sub-millisecond; across a data center or a cloud region it can be several milliseconds per command. If you issue 100 commands one at a time, you pay that round-trip cost 100 times.

Pipelining batches multiple commands into a single write to the socket and reads all the responses back together. From the network's perspective, it is one round trip. From the server's perspective, the commands still arrive in order and execute one at a time — interleaved with any other client's commands that happen to arrive in the same window.

```
Client A sends: GET stock:item:42
Client B sends: SET stock:item:42 0        ← arrives between A's commands
Client A sends: SET stock:item:42 <result - 1>   ← A's logic is now wrong
```

Pipelining does not prevent this. It only reduces the time between Client A's commands, making the window smaller. On a busy server it is still possible, and in a correctness-critical path "smaller window" is not the same as "no window."

**Use pipelining when:** you have a batch of independent writes or reads that do not depend on each other's results and you want to reduce round-trip overhead. Do not use it to enforce ordering guarantees between logically related commands.

### MULTI/EXEC: the transaction block

`MULTI` opens a transaction. Every subsequent command is queued, not executed — the server responds with `QUEUED` for each one. `EXEC` flushes the queue and executes all commands atomically: no other client's commands can land between them.

```redis
MULTI
DECR stock:item:42
LPUSH orders:queue order-uuid-1234
EXEC
```

The responses come back as an array, one entry per queued command.

Two important things MULTI/EXEC does **not** do:

**1. It does not roll back on runtime errors.** If `DECR` succeeds but `LPUSH` fails (for example, because the key holds the wrong type), the `DECR` is already committed. The transaction is not unwound. Redis will tell you each command's result in the response array, but it is your responsibility to detect and handle failures.

**2. It cannot make decisions inside the block.** You cannot say "if the result of DECR is negative, do not execute LPUSH." The commands are queued before any of them run. You have no way to branch based on a result you have not seen yet.

This is the fundamental limitation: MULTI/EXEC is good for "execute this fixed set of commands without interruption," but it cannot implement conditional logic.

### WATCH: optimistic locking for the check-then-act pattern

`WATCH` is the mechanism that makes conditional multi-step operations possible with MULTI/EXEC. It implements optimistic locking: you tell Redis to watch one or more keys, and if any watched key is modified before you call EXEC, the entire transaction is aborted — EXEC returns nil instead of a result array.

The pattern:

```redis
WATCH stock:item:42
GET stock:item:42       ← read current value
MULTI
DECR stock:item:42
LPUSH orders:queue order-uuid-1234
EXEC                    ← returns nil if stock:item:42 changed since WATCH
```

Your application checks whether EXEC returned nil. If it did, someone else modified the key between your GET and your EXEC, and you retry the whole loop from the WATCH.

This is a **check-and-set (CAS)** pattern, and the semantics are optimistic: you assume the key probably will not be modified during your brief window, you proceed, and you only detect and retry on conflict. Under low contention this works well. Under high contention — many clients simultaneously trying to reserve the same inventory item — you get a retry storm: all clients see each other's writes, abort their transactions, and immediately try again.

`DISCARD` cancels a transaction in progress and clears any `WATCH`ed keys. Always call DISCARD on your error paths if you opened a MULTI block.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant R as Redis

    A->>R: WATCH stock:item:42
    A->>R: GET stock:item:42
    R-->>A: 10
    B->>R: SET stock:item:42 5
    R-->>B: OK
    A->>R: MULTI
    A->>R: DECR stock:item:42
    A->>R: LPUSH orders:queue order-1234
    A->>R: EXEC
    R-->>A: nil, transaction aborted
    Note over A: stock:item:42 changed since WATCH, retry from the top
```
*Client B's write between A's GET and EXEC voids A's transaction — EXEC returns nil instead of running the queued commands.*

### Lua scripting: true atomic multi-key logic

`EVAL` runs a Lua script inside Redis. While the script is executing, the event loop does not process any other commands. The script sees a consistent snapshot of the data and its writes are immediately visible to the next command after EVAL returns.

```redis
EVAL "
  local stock = tonumber(redis.call('GET', KEYS[1]))
  if stock == nil or stock <= 0 then
    return 0
  end
  redis.call('DECR', KEYS[1])
  redis.call('LPUSH', KEYS[2], ARGV[1])
  return 1
" 2 stock:item:42 orders:queue order-uuid-1234
```

The script takes two key arguments (`KEYS[1]`, `KEYS[2]`) and one additional argument (`ARGV[1]`). The separation between KEYS and ARGV is not just convention — in cluster mode, Redis uses the KEYS list to determine which slot the command belongs to, and all KEYS must map to the same slot (more on this in L09).

What you get with Lua that you cannot get with MULTI/EXEC:

- **Conditional logic**: you can read a value and branch on it.
- **Computed writes**: you can do arithmetic on values and write the result.
- **True atomicity across multiple keys**: the entire script runs without interruption.

The tradeoff: **scripts block every other client for their entire duration.** A script that takes 10 ms delays every other command by 10 ms. This is not a distributed lock — it is a global pause. Lua scripts in Redis must be fast. If your script does significant computation or iterates over large data structures, you are creating latency spikes for everyone sharing that Redis instance.

### EVALSHA: caching compiled scripts

Every time you call EVAL, Redis has to parse and compile the Lua source. For scripts called thousands of times per second, this overhead adds up.

`SCRIPT LOAD` compiles a script once and returns its SHA1 digest. `EVALSHA` then executes it by digest:

```redis
SCRIPT LOAD "return redis.call('GET', KEYS[1])"
→ "e0e1f9fabfa9d353a0970c38bcd6cf69738d617e"

EVALSHA e0e1f9fabfa9d353a0970c38bcd6cf69738d617e 1 mykey
```

In practice, your application should attempt EVALSHA first, catch the `NOSCRIPT` error (which means the script is not cached, usually after a Redis restart or flush), and fall back to EVAL. Many Redis client libraries handle this automatically.

### Redis Functions (the modern alternative)

Redis introduced a Functions API as a more structured replacement for raw EVAL. Functions are named, belong to libraries, and survive `SCRIPT FLUSH`. For new code on a recent Redis version, Functions are worth evaluating. The underlying execution model is the same — Lua, single-threaded, blocking — but the operational story (deployment, replication, persistence of the script itself) is cleaner. This lesson focuses on EVAL/EVALSHA because you will encounter it in existing systems; check the current Redis documentation for the Functions API.

---

## The Workflow (copy this)

This workflow builds the inventory reservation operation twice.

### Step 1: Set up the test state

```redis
SET stock:item:42 10
```

### Step 2: Implement with WATCH/MULTI/EXEC

Write this as application code (shown in pseudocode; translate to your language):

```
function reserve_with_watch(redis_conn, item_id, order_id):
  key = "stock:" + item_id
  queue_key = "orders:queue"

  MAX_RETRIES = 10
  for attempt in 1..MAX_RETRIES:
    redis_conn.WATCH(key)
    stock = int(redis_conn.GET(key) or 0)

    if stock <= 0:
      redis_conn.UNWATCH()
      return "OUT_OF_STOCK"

    pipeline = redis_conn.MULTI()
    pipeline.DECR(key)
    pipeline.LPUSH(queue_key, order_id)
    result = pipeline.EXEC()

    if result is not nil:          # transaction succeeded
      return "RESERVED"
    # else: key changed under us, retry

  return "RETRY_LIMIT_EXCEEDED"
```

Test it from redis-cli:

```redis
WATCH stock:item:42
GET stock:item:42
MULTI
DECR stock:item:42
LPUSH orders:queue "order-test-001"
EXEC
```

Then verify:

```redis
GET stock:item:42        # should be 9
LRANGE orders:queue 0 -1 # should contain order-test-001
```

Simulate a conflict: open two redis-cli sessions. In session A, run WATCH and GET. Before running MULTI/EXEC in A, modify the key from session B with `SET stock:item:42 5`. Now run MULTI/EXEC in A — EXEC will return nil.

### Step 3: Implement with Lua

```lua
-- reserve.lua
local key    = KEYS[1]   -- e.g. "stock:item:42"
local queue  = KEYS[2]   -- e.g. "orders:queue"
local order  = ARGV[1]   -- e.g. "order-uuid-1234"

local stock = tonumber(redis.call('GET', key))

if stock == nil or stock <= 0 then
  return 0   -- out of stock
end

redis.call('DECR', key)
redis.call('LPUSH', queue, order)
return 1     -- reserved
```

Load and call it:

```redis
EVAL "
local key   = KEYS[1]
local queue = KEYS[2]
local order = ARGV[1]
local stock = tonumber(redis.call('GET', key))
if stock == nil or stock <= 0 then return 0 end
redis.call('DECR', key)
redis.call('LPUSH', queue, order)
return 1
" 2 stock:item:42 orders:queue "order-uuid-5678"
```

Or load first, then call by SHA:

```redis
SCRIPT LOAD "local key=KEYS[1];local queue=KEYS[2];local order=ARGV[1];local stock=tonumber(redis.call('GET',key));if stock==nil or stock<=0 then return 0 end;redis.call('DECR',key);redis.call('LPUSH',queue,order);return 1"
# → returns sha1 string

EVALSHA <sha1> 2 stock:item:42 orders:queue "order-uuid-9999"
```

Verify:

```redis
GET stock:item:42
LRANGE orders:queue 0 -1
```

### Step 4: Stress test both approaches mentally

Run ten concurrent reservations against a stock of 1. With WATCH/MULTI/EXEC, nine of the ten will conflict and retry. With Lua, the first script to execute wins, the rest return 0 immediately — no retry, no thundering herd.

---

## Produce the Artifact

Below is the skeleton to fill in for your own language. Replace the `TODO` comments.

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# ── APPROACH 1: WATCH / MULTI / EXEC ──────────────────────────────────────────

def reserve_watch(item_id: str, order_id: str, max_retries: int = 10) -> str:
    stock_key = f"stock:{item_id}"
    queue_key = "orders:queue"

    for attempt in range(max_retries):
        with r.pipeline() as pipe:
            try:
                pipe.watch(stock_key)

                stock = pipe.get(stock_key)
                stock = int(stock) if stock is not None else 0

                if stock <= 0:
                    pipe.unwatch()
                    return "OUT_OF_STOCK"

                pipe.multi()          # open transaction
                pipe.decr(stock_key)
                pipe.lpush(queue_key, order_id)
                pipe.execute()        # returns list of results, or raises WatchError
                return "RESERVED"

            except redis.WatchError:
                continue             # key changed, retry

    return "RETRY_LIMIT_EXCEEDED"


# ── APPROACH 2: LUA SCRIPT ────────────────────────────────────────────────────

RESERVE_SCRIPT = """
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock == nil or stock <= 0 then
  return 0
end
redis.call('DECR', KEYS[1])
redis.call('LPUSH', KEYS[2], ARGV[1])
return 1
"""

# Load once at startup; store sha for reuse
_reserve_sha = None

def _get_reserve_sha() -> str:
    global _reserve_sha
    if _reserve_sha is None:
        _reserve_sha = r.script_load(RESERVE_SCRIPT)
    return _reserve_sha

def reserve_lua(item_id: str, order_id: str) -> str:
    stock_key = f"stock:{item_id}"
    queue_key = "orders:queue"

    try:
        result = r.evalsha(_get_reserve_sha(), 2, stock_key, queue_key, order_id)
    except redis.exceptions.NoScriptError:
        # Script not cached (restart/flush), reload and retry
        _reserve_sha = None
        result = r.evalsha(_get_reserve_sha(), 2, stock_key, queue_key, order_id)

    return "RESERVED" if result == 1 else "OUT_OF_STOCK"


# ── SETUP + SMOKE TEST ────────────────────────────────────────────────────────

if __name__ == "__main__":
    r.set("stock:item:42", 3)
    r.delete("orders:queue")

    for i in range(5):
        order_id = f"order-{i:04d}"
        status_watch = reserve_watch("item:42", f"watch-{order_id}")
        status_lua   = reserve_lua("item:42", f"lua-{order_id}")
        print(f"order {i}: watch={status_watch}  lua={status_lua}")

    print("Remaining stock:", r.get("stock:item:42"))
    print("Queue:", r.lrange("orders:queue", 0, -1))
```

Fill in `TODO` sections for your language of choice, and swap in realistic item and order identifiers from your actual domain.

---

## Pitfalls

### Pitfall 1: Treating pipelining as a transaction

**Mistake:** Batching a read and a conditional write in a pipeline and assuming they execute together.

```python
pipe = r.pipeline()
pipe.get("stock:item:42")
pipe.decr("stock:item:42")
pipe.execute()           # NOT atomic — other commands can land between these
```

**Fix:** Pipelining is a network optimization. Use MULTI/EXEC or Lua for atomicity. If you need the result of the GET to decide whether to DECR, you cannot use a pipeline for both.

---

### Pitfall 2: Assuming MULTI/EXEC rolls back on error

**Mistake:** Catching an EXEC failure and assuming the partially-executed transaction was undone.

```redis
MULTI
DECR stock:item:42       ← this succeeds
LPUSH stock:item:42 foo  ← this fails (wrong type)
EXEC
# stock:item:42 was decremented. The LPUSH failure did not undo it.
```

**Fix:** Understand that MULTI/EXEC has no rollback. Syntax errors (commands misspelled before EXEC) cause the whole transaction to be discarded. Runtime errors (wrong type, etc.) cause only that command to fail; the others run. Design your command sequences so partial execution is safe, or use Lua where you can handle errors yourself.

---

### Pitfall 3: WATCH/MULTI/EXEC retry storms under high contention

**Mistake:** Using WATCH-based optimistic locking for a key that many clients contest simultaneously.

Under high contention, most clients will have their transactions aborted. Each retry re-reads the key and tries again, creating a feedback loop where contention causes retries which cause more contention. This is a thundering herd in slow motion.

**Fix:** For correctness-critical operations on hot keys (flash sales, limited inventory), prefer a Lua script. The script executes without the possibility of a conflict abort — the first caller wins, the rest immediately learn the result. No retries needed.

---

### Pitfall 4: Writing long or slow Lua scripts

**Mistake:** Doing expensive computation inside a Lua script — iterating over thousands of keys, making many redis.call() invocations in a loop, or doing heavy string processing.

```lua
-- BAD: iterates over a potentially huge set
local members = redis.call('SMEMBERS', KEYS[1])
for _, v in ipairs(members) do
  redis.call('SET', 'processed:' .. v, 1)  -- O(n) blocking calls
end
```

**Fix:** Keep scripts short and bounded. If you need to process a large set, do it in application code with SCAN and pipeline individual writes. If a script must iterate, ensure the data size is hard-capped. As a rule of thumb, a Lua script should complete in single-digit milliseconds at most.

---

### Pitfall 5: Forgetting UNWATCH after a read-only decision

**Mistake:** Calling WATCH, reading the key, deciding not to proceed, but forgetting to call UNWATCH. The watch stays active on the connection until EXEC or DISCARD is called, or the connection is closed. If your connection is pooled and reused, the next user of that connection inherits a stale watch.

**Fix:** Always call `UNWATCH` (or `DISCARD` if inside a MULTI block) when aborting early. Many Redis client libraries expose a pipeline context manager that handles this automatically — use it.

---

### Pitfall 6: Using WATCH across separate connections in a pool

**Mistake:** Calling WATCH on one connection from the pool, then performing the subsequent GET and MULTI/EXEC on a different pooled connection.

WATCH is connection-scoped. The watch state lives on the socket. If your connection pool hands you a different connection between WATCH and EXEC, the WATCH did nothing.

**Fix:** Pin the entire WATCH → GET → MULTI/EXEC sequence to a single connection. Most client libraries offer a pipeline or watch context that does this; use that rather than calling commands on the pool directly.

---

### Pitfall 7: EVALSHA without a NOSCRIPT fallback

**Mistake:** Caching the SHA at application startup and calling EVALSHA forever, never handling `NOSCRIPT`.

Redis clears its script cache on restart and when `SCRIPT FLUSH` is called. If you only ever call EVALSHA, you will get `NOSCRIPT` errors after any of these events and your application will break.

**Fix:** Catch `NOSCRIPT` errors, fall back to EVAL (which also reloads the script into cache), and update your stored SHA. The code skeleton above shows this pattern.

---

### Pitfall 8: Mixing KEYS and ARGV incorrectly in cluster mode

**Mistake:** Putting key names in ARGV, or putting non-key arguments in KEYS.

In cluster mode, Redis uses the KEYS list to determine which slot the script must run on. If your actual keys are in ARGV, Redis cannot validate slot locality and may route the command to the wrong node, causing errors.

**Fix:** Always put key names in KEYS and everything else in ARGV, even in standalone mode. This makes your scripts cluster-safe from the start. All KEYS must map to the same hash slot; use hash tags (e.g., `{item:42}:stock` and `{item:42}:orders`) to force co-location when needed.

---

## Terms Used

**Pipelining**
Batching multiple Redis commands into a single network write to reduce round-trip overhead. A transport optimization only; does not provide atomicity between commands.

**MULTI / EXEC**
The Redis transaction primitives. MULTI opens a transaction block; subsequent commands are queued with `QUEUED` responses. EXEC executes all queued commands as an uninterruptible block. No rollback on runtime errors.

**DISCARD**
Cancels an open MULTI block and clears all watched keys on the connection. The safe exit path when aborting a transaction.

**WATCH**
Optimistic locking primitive. Tells Redis to monitor one or more keys; if any watched key is modified before EXEC, the transaction is aborted and EXEC returns nil.

**Check-and-set (CAS)**
A concurrency pattern: read a value, compute a new value, write it back only if the original has not changed. WATCH enables CAS on Redis keys.

**WatchError (client-side)**
The exception most Redis client libraries raise when EXEC returns nil due to a WATCH conflict. The signal to retry the loop.

**Optimistic locking**
A concurrency strategy that assumes conflicts are rare, proceeds without holding a lock, and detects and retries on conflict. Contrasted with pessimistic locking (hold a lock before reading).

**EVAL**
Execute a Lua script inside the Redis server. Takes the script source, the number of key arguments, the key arguments (KEYS), and any additional arguments (ARGV). The script runs atomically.

**EVALSHA**
Execute a previously loaded Lua script by its SHA1 digest, avoiding repeated parse and compile overhead.

**SCRIPT LOAD**
Compile a Lua script and cache it in Redis's script cache, returning the SHA1 digest for use with EVALSHA.

**NOSCRIPT**
The error Redis returns from EVALSHA when the requested script is not in the cache. Triggers the EVAL fallback.

**redis.call() vs redis.pcall()**
Inside a Lua script, `redis.call()` raises a Lua error on Redis command failure (propagating it as a script error). `redis.pcall()` returns the error as a Lua table, letting you handle it inside the script.

**Redis Functions**
A newer Redis feature providing named, library-organized Lua entry points that persist across restarts. The operational successor to raw EVAL/EVALSHA for new deployments.

**Hash tag**
A substring of a Redis key enclosed in `{}` (e.g., `{item:42}:stock`). Redis Cluster uses only the hash-tagged portion to compute the key's slot, enabling multiple keys to be forced to the same slot.

**Single-threaded event loop**
Redis's core execution model: one thread processes commands sequentially. Provides per-command atomicity for free but means any blocking operation (slow script, KEYS, etc.) delays all clients.

---

## Going Deeper

**Understand the limits of what you built.** The Lua script above is correct for a single Redis instance. On a Redis Cluster, the DECR key and the LPUSH key must live in the same hash slot, which requires deliberate key naming (hash tags). On failover, a script that has been ACKed but whose writes have not yet replicated to the new primary can be lost — the same persistence tradeoff from L06 applies here.

**Study next:**
- The Redis Lua scripting reference in the official documentation — especially the difference between `redis.call` and `redis.pcall`, the error-handling semantics, and the debugging tools.
- Redis Functions (the `FUNCTION LOAD` / `FCALL` API) for structured script management.
- The `OBJECT ENCODING` command — understanding how Redis stores your keys internally helps you predict where Lua scripts will be fast versus where they will be doing expensive encoding conversions.

**Bridge to L08:** Now that you can compose operations correctly on a single node, the next rung asks what happens when Redis needs to move data between producers and consumers across time — messaging. L08 covers Pub/Sub (fire-and-forget) and Streams (durable, at-least-once delivery with consumer groups), and the central question of when Redis Streams is genuinely enough versus when the workload actually wants a dedicated broker.
