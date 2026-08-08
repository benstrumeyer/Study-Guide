# Persistence: RDB Snapshots and AOF Logs
> **Durability on a RAM budget**: Redis can survive a crash — but the guarantees are bounded, and you must choose them deliberately.

**Tier:** Intermediate  ·  **Lesson handle:** Run an instance with RDB only, kill it mid-flight and observe the data loss window, then switch on AOF with `everysec` and repeat — quantify the difference in worst-case data loss and document the throughput cost.

---

## Intuition

Redis lives in RAM. RAM forgets everything the moment power disappears. That statement sounds fatal for any serious workload, but Redis has shipped persistence mechanisms for years, and most production deployments use at least one of them. The question is not *whether* Redis can persist but *how much loss* you are willing to tolerate and *at what throughput cost*.

Here is the sharpest analogy for the two mechanisms:

**RDB (Redis Database file) is like a photograph.** Every so often, someone walks into the room and takes a photograph of every object on every shelf. The photo is compact and self-contained. If the room burns down, you restore from the last photo. Everything that changed *after the shutter clicked* is gone. The older the photo, the more you lose.

**AOF (Append-Only File) is like a running journal.** Every command that mutates state gets written to the end of a logbook. If the room burns down, you restore by replaying every page from the beginning. The journal can be almost perfectly current — the last entry might be one second old, or even less — but it is verbose and slow to replay on a large dataset.

Neither mechanism is a WAL-backed relational database. PostgreSQL flushes a write-ahead log to disk *before* telling the client the transaction committed; the client knows the data is durable before the acknowledgement arrives. Redis, in its default and most common configurations, acknowledges writes to the client *before* fsync completes. The gap between acknowledgement and guaranteed durability is the window in which a crash causes data loss. How wide that window is depends entirely on which persistence mode you configured.

Understanding persistence in Redis is really about understanding that gap and making an explicit, informed choice about its size.

---

## What's Actually Happening

### RDB: Fork, Snapshot, Done

When Redis produces an RDB file it uses a Unix `fork()` call to create a child process that is an exact copy of the parent's memory. The child writes the snapshot to disk while the parent continues serving clients. This sounds like a miracle — the parent never pauses — but the miracle has a cost.

**Copy-on-write (CoW)** is what makes fork safe. The OS marks every memory page as shared between parent and child. When the parent writes to a page (which it does constantly, because clients keep sending commands), the OS copies that page before the parent modifies it, so the child's view of memory stays frozen at the moment of the fork. The child sees a consistent snapshot. The parent sees the real data.

The CoW cost shows up in two ways:

1. **Memory spikes.** In the worst case — every page written during the snapshot — the working set doubles. On a 10 GB dataset with a write-heavy workload, you can briefly need 20 GB of physical memory. If the OS runs out of memory, the OOM killer visits Redis. You can lose the entire dataset.

2. **Latency spikes on the fork itself.** The `fork()` call itself takes time proportional to the process's virtual memory size because the kernel must copy the page table. On a heavily loaded, memory-rich instance this can pause the parent for tens to hundreds of milliseconds. This is the `fork` latency you see in `INFO stats` under `latest_fork_usec`.

RDB files are triggered in three ways:

- **`BGSAVE`** — you send this command manually; Redis forks and writes in the background.
- **`SAVE`** — synchronous, blocking; never use in production.
- **`save` config directives** — automatic background saves triggered when a threshold of writes accumulates within a time window.

The `save` directives in `redis.conf` look like:

```
save 3600 1       # save if at least 1 key changed in the last 3600 seconds
save 300 100      # save if at least 100 keys changed in the last 300 seconds
save 60 10000     # save if at least 10000 keys changed in the last 60 seconds
```

Multiple lines stack as OR conditions: Redis saves when *any* threshold is satisfied. In practice, a write-heavy production system will typically trigger on the sixty-second rule. The data-loss window is therefore up to sixty seconds of mutations — every write between the last snapshot and the crash disappears.

To **disable RDB entirely**, comment out all `save` lines or add `save ""`.

The RDB file is a compact binary format. It stores the key-value pairs directly, not the commands that produced them. On restart, Redis loads the file into memory in one pass. Restoring even a multi-gigabyte RDB is typically faster than replaying a comparable AOF log.

---

### AOF: The Append-Only Log

AOF records every write command as it arrives in RESP (Redis Serialization Protocol) text format and appends it to a file. On restart, Redis replays the file from the beginning to reconstruct state.

The critical configuration knob is `appendfsync`, which controls when the OS is asked to flush the write buffer to the physical disk:

| Policy | Meaning | Worst-case data loss | Throughput impact |
|---|---|---|---|
| `always` | `fsync` after every command | 0 (one command at most) | Severe — each write waits for disk |
| `everysec` | `fsync` once per second, in background | ~1 second of writes | Moderate — background thread pays the cost |
| `no` | Let the OS decide when to flush | Up to OS flush interval (often 30 s) | None — Redis never calls fsync |

**`always`** is almost never the right choice. The throughput collapse is dramatic: a spinning disk might handle a few hundred `fsync` calls per second; a 10,000 req/s Redis instance running `appendfsync always` will fall to hundreds of req/s.

**`everysec`** is the pragmatic default for most teams. A background thread calls `fsync` once per second. In the one-second window between fsyncs, the data sits in the OS page cache. A crash during that window loses at most one second of writes. For the vast majority of use cases — caches, session stores, leaderboards, rate limiters — this is an acceptable tradeoff.

**`no`** essentially delegates durability to the OS. This is appropriate only when you are using AOF primarily to speed up restart (replaying an in-sync log is faster than cold loading from an RDB under some workloads) and you accept OS-level flush intervals for your durability guarantee.

#### AOF Rewrite (Compaction)

AOF files grow without bound. A key that was SET a million times has a million lines in the log, but only the last SET matters for reconstruction. AOF rewrite (compaction) addresses this: Redis forks a child process that walks the current dataset in memory and writes a minimal, equivalent log. The parent continues appending to a rewrite buffer during this process; when the child finishes, the parent atomically replaces the old AOF with the new compact one and appends the buffered commands.

Rewrite is triggered by:
- `BGREWRITEAOF` command (manual)
- Automatic trigger when the AOF file grows beyond `auto-aof-rewrite-min-size` and has grown by more than `auto-aof-rewrite-percentage` since the last rewrite.

Rewrite carries the same fork + CoW cost as RDB. On a large, write-heavy instance you can have both an RDB background save and an AOF rewrite in flight simultaneously — two forked children, potentially doubling memory twice over. Redis will refuse to run both simultaneously (it queues the second one), but you still need to plan memory headroom for the one that runs.

---

### Using Both Together

Redis can run RDB and AOF simultaneously. When both are enabled and Redis restarts, **it uses the AOF file** (because AOF is more current). RDB serves as a warm backup: if the AOF file is corrupted, you can fall back to the RDB. This combination is the most common production configuration:

```
# redis.conf — both enabled
save 900 1
save 300 10
save 60 10000

appendonly yes
appendfsync everysec
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

This gives you:
- Up to one second of data loss (governed by AOF `everysec`)
- A compact binary recovery file (RDB) that can be copied off-box for point-in-time backups
- Reasonably fast restart (AOF replay is bounded by rewrite keeping the file trim)

---

### Restart and Restore Semantics

When Redis starts:

1. If AOF is enabled and the AOF file exists, Redis loads from AOF (replaying every command).
2. If AOF is disabled but an RDB file exists, Redis loads from RDB.
3. If neither exists, Redis starts with an empty dataset.

```mermaid
flowchart TD
    Start["Redis process starts"] --> Q1{"AOF enabled and<br/>AOF file exists?"}
    Q1 -->|Yes| AOFLoad["Load from AOF<br/>(replay every command)"]
    Q1 -->|No| Q2{"RDB file exists?"}
    Q2 -->|Yes| RDBLoad["Load from RDB<br/>(one-pass snapshot load)"]
    Q2 -->|No| Empty["Start with empty dataset"]
```
*AOF wins over RDB whenever both are present, because it is always the more current record.*

AOF replay is sequential and single-threaded. A large, unrewritten AOF can take minutes to replay. This is why `auto-aof-rewrite` matters for production: a well-tuned instance keeps the AOF lean enough that restarts are fast.

If the AOF file is *partially written* at the end (the write was interrupted mid-command by a crash), Redis detects the truncation. With `aof-use-rdb-preamble yes` (the default in recent Redis versions), the AOF file begins with an embedded RDB snapshot followed by only the incremental command log since the last rewrite — this makes both the rewrite and the replay faster.

---

## The Workflow (Copy This)

This procedure walks you through observing data loss with RDB-only, then measuring the improvement from AOF.

### Phase 1: RDB-Only Baseline

**Step 1 — Start Redis with RDB-only config.**

Create a working directory and a minimal config:

```bash
mkdir /tmp/redis-durability && cd /tmp/redis-durability

cat > rdb-only.conf <<EOF
port 6399
save 60 1
appendonly no
dir /tmp/redis-durability
dbfilename dump.rdb
loglevel notice
EOF

redis-server rdb-only.conf &
```

**Step 2 — Populate data and record a baseline.**

```bash
redis-cli -p 6399 SET checkpoint "before-crash"
redis-cli -p 6399 BGSAVE          # force a snapshot now
redis-cli -p 6399 LASTSAVE        # note the timestamp
sleep 2                           # let BGSAVE complete
```

**Step 3 — Write more data, then crash before the next snapshot.**

```bash
# Write 10,000 keys rapidly — this all happens after the last BGSAVE
for i in $(seq 1 10000); do
  redis-cli -p 6399 SET "key:$i" "value-$i" > /dev/null
done

redis-cli -p 6399 DBSIZE          # should show ~10001 keys

# Simulate an unclean crash (kill -9 bypasses graceful shutdown)
kill -9 $(redis-cli -p 6399 DEBUG SLEEP 0 && cat /tmp/redis-durability/redis.pid 2>/dev/null || pgrep -f "redis-server.*6399")
```

**Step 4 — Restart and measure the loss.**

```bash
redis-server rdb-only.conf &
sleep 1
redis-cli -p 6399 DBSIZE          # how many keys survived?
redis-cli -p 6399 GET "key:9999"  # nil if that write was lost
redis-cli -p 6399 GET checkpoint  # "before-crash" — this one survived (it was in the snapshot)
```

Every key written after the last `BGSAVE` is gone. In this test the loss window was however many seconds elapsed between the forced `BGSAVE` and the kill. In production with automatic `save 60 1` and no manual `BGSAVE`, the maximum loss is 60 seconds of writes.

**Step 5 — Stop and clean up.**

```bash
redis-cli -p 6399 SHUTDOWN NOSAVE
rm /tmp/redis-durability/dump.rdb
```

---

### Phase 2: AOF with `everysec`

**Step 6 — Start Redis with AOF enabled.**

```bash
cat > aof-everysec.conf <<EOF
port 6399
save ""                            # disable RDB
appendonly yes
appendfsync everysec
dir /tmp/redis-durability
appendfilename appendonly.aof
loglevel notice
EOF

redis-server aof-everysec.conf &
```

**Step 7 — Repeat the same write pattern.**

```bash
for i in $(seq 1 10000); do
  redis-cli -p 6399 SET "key:$i" "value-$i" > /dev/null
done

redis-cli -p 6399 DBSIZE

kill -9 $(pgrep -f "redis-server.*6399")
```

**Step 8 — Restart and measure.**

```bash
redis-server aof-everysec.conf &
sleep 2                            # AOF replay takes a moment
redis-cli -p 6399 DBSIZE          # should be 10000 or very close
redis-cli -p 6399 GET "key:9999"  # likely present
```

With `everysec`, you lose at most one second of writes — roughly the commands that arrived in the OS write buffer when the crash happened. In a tight loop writing 10,000 keys sequentially, you might lose the last hundred to a few hundred keys at worst.

**Step 9 — Measure throughput cost.**

```bash
# Benchmark with AOF everysec
redis-benchmark -p 6399 -t set -n 100000 -q

# Stop, switch to appendfsync no, restart, benchmark again
redis-cli -p 6399 CONFIG SET appendfsync no
redis-benchmark -p 6399 -t set -n 100000 -q
```

You will see a noticeable throughput increase with `no` — the OS is never asked to flush. The `everysec` overhead varies by hardware, but expect anywhere from a few percent to 20-30% reduction compared to `no` on IO-bound systems. On NVMe storage the gap narrows considerably.

**Step 10 — Enable both RDB and AOF and observe coexistence.**

```bash
redis-cli -p 6399 CONFIG SET save "60 1"
redis-cli -p 6399 CONFIG SET appendonly yes
redis-cli -p 6399 CONFIG SET appendfsync everysec
redis-cli -p 6399 BGREWRITEAOF    # compact the AOF now
redis-cli -p 6399 INFO persistence  # read the output carefully
```

The `INFO persistence` output tells you:
- `rdb_last_bgsave_status` — whether the last snapshot succeeded
- `aof_enabled` — 1 if AOF is on
- `aof_current_size` — bytes in the current AOF file
- `aof_rewrite_in_progress` — 1 during a background rewrite
- `aof_last_rewrite_duration_sec` — how long the last rewrite took

---

## Produce the Artifact

Below is a commented `redis.conf` snippet for a production instance that needs durability without the cost of `always`:

```conf
# ── Persistence config for a session/state store ──────────────────────────────
#
# Goal: survive crashes with at most ~1 second of data loss.
# Use case: user sessions, real-time counters — not financial transactions.

# RDB: keep as a point-in-time backup and for fast cold restarts.
save 3600 1       # hourly if any write
save 300 100      # every 5 min if 100+ writes
save 60 10000     # every minute if 10k+ writes

# Use a separate dir so dump.rdb and appendonly.aof coexist clearly.
dir /var/lib/redis
dbfilename dump.rdb

# AOF: primary durability mechanism.
appendonly yes
appendfilename "appendonly.aof"

# fsync policy: one second of exposure in exchange for normal throughput.
appendfsync everysec

# Do not pause AOF writes during a background rewrite.
# Setting to yes halves worst-case loss during rewrite at the cost of
# one extra fsync stall per rewrite. Leave no for write-heavy workloads.
no-appendfsync-on-rewrite no

# Auto-rewrite when the AOF doubles in size and exceeds 64 MB.
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# RDB+AOF hybrid format: the AOF starts with an embedded RDB snapshot,
# making both rewrite and replay faster.
aof-use-rdb-preamble yes
# ─────────────────────────────────────────────────────────────────────────────
```

**Your task:** Fill in the blanks for your specific context:

1. What is the maximum data loss your use case tolerates? Map it to an `appendfsync` policy.
2. What is your available memory headroom? Is it at least 50% of your working set for CoW safety during BGSAVE?
3. Where does the RDB file go for off-instance backup? Add a cron to copy it to S3 or equivalent.
4. What alert will fire if `rdb_last_bgsave_status` becomes `err` or `aof_last_bgrewrite_status` becomes `err`? Add it to your monitoring.

---

## Pitfalls

### 1. Assuming "appendonly yes" means no data loss

`appendfsync everysec` still loses up to one second. `appendfsync no` can lose 30+ seconds (whatever the OS page cache holds). Only `appendfsync always` approaches zero-loss, and it trades throughput for that guarantee. Be explicit with your team about which policy is running.

**Fix:** Document your `appendfsync` setting next to the data-loss SLA for every Redis instance. Review it when the use case changes.

---

### 2. Running out of memory during BGSAVE or AOF rewrite

The CoW mechanism means memory consumption can spike toward double the working set when a write-heavy workload runs during a background save. On a system with no headroom, the OOM killer may terminate Redis.

**Fix:** Provision at least 1.5x your peak working set as physical RAM. Monitor `mem_allocator_active` and `used_memory_rss` under `INFO memory`. Set `maxmemory` below physical RAM so you retain OS overhead. Never run an eviction policy of `noeviction` on an instance where CoW spikes can push you over physical RAM.

---

### 3. Ignoring the fork latency spike

The `fork()` call pauses Redis proportionally to virtual memory size. On a large instance (many gigabytes) this can be hundreds of milliseconds — long enough to trigger client timeouts.

**Fix:** Monitor `latest_fork_usec` via `INFO stats`. If it climbs into the tens of milliseconds, investigate whether you can reduce the working set, move to a replica for BGSAVE, or use Redis's replica-based persistence pattern (below).

---

### 4. Using SAVE instead of BGSAVE in production

`SAVE` is synchronous. It blocks the main thread and refuses all client commands until the snapshot completes. For any non-trivial dataset this is a multi-second or even multi-minute outage.

**Fix:** Never call `SAVE` in production scripts. Always use `BGSAVE`. Tooling that calls `SAVE` (older versions of some backup scripts) should be updated.

---

### 5. Letting the AOF grow without rewrite

An unrewritten AOF that has accumulated weeks of mutations will replay slowly on restart — potentially for many minutes on a large dataset. This extends your recovery time objective (RTO) severely.

**Fix:** Ensure `auto-aof-rewrite-percentage` and `auto-aof-rewrite-min-size` are configured. Check `aof_current_size` regularly. If it is large relative to `used_memory`, trigger a manual `BGREWRITEAOF`.

---

### 6. Treating an AOF truncation error as data corruption and deleting the file

After a crash, Redis may refuse to start because the AOF file ends with a partial write. The default behavior with `aof-load-truncated yes` is to accept the truncated file (discarding the partial command at the end). With `aof-load-truncated no`, Redis refuses to start and asks you to intervene manually.

**Fix:** Keep `aof-load-truncated yes` for most workloads. If you need strict integrity, set it to `no` and add runbook steps for the `redis-check-aof --fix` recovery tool.

---

### 7. Offloading persistence to a replica without understanding the failure modes

A common pattern is to disable persistence on the primary (for maximum throughput) and enable it on a replica. This is valid — but if the primary crashes and the replica has not replicated all writes yet, those writes are lost. If Sentinel promotes the replica, you may also get a split-brain period where clients still write to the old primary.

**Fix:** Understand your replication lag (`master_repl_offset` vs `slave_repl_offset` in `INFO replication`). Use this pattern only when you accept the replication-lag loss window, and ensure Sentinel is configured to demote the crashed primary from DNS before clients reconnect.

---

### 8. Confusing "Redis persisted it" with "Redis durably committed it"

After `SET foo bar`, Redis replies `+OK`. At that moment, the command may be in the AOF write buffer in OS memory, not yet fsynced. A power outage at that instant loses the write even though Redis returned success.

**Fix:** This is not a bug; it is the design. Match your `appendfsync` policy to your durability requirement. If a specific operation absolutely cannot be lost, use `appendfsync always` or accept a stronger tool (a relational database with synchronous WAL flush).

---

## Terms Used

**RDB (Redis Database file)**
A compact binary snapshot of the entire dataset at a point in time. Produced by a forked child process. Fast to restore; lossy between snapshots.

**AOF (Append-Only File)**
A sequential log of every write command in RESP text format. Replayed on restart to reconstruct state. More current than RDB; slower to restore on large datasets without rewrite.

**BGSAVE**
The command that triggers a background RDB snapshot by forking a child process. The parent continues serving clients while the child writes.

**fork()**
A Unix system call that creates an exact copy of the calling process. Redis uses it to produce a consistent in-memory snapshot without blocking clients.

**Copy-on-write (CoW)**
The OS mechanism that allows the parent and child processes to share memory pages after a fork until either one modifies a page, at which point the OS makes a private copy. Enables non-blocking snapshots but causes memory spikes under write pressure.

**appendfsync**
The redis.conf setting that controls how often Redis calls `fsync()` on the AOF write buffer. Values: `always`, `everysec`, `no`.

**fsync()**
A system call that flushes OS page-cache writes to durable storage. The cost of `fsync()` dominates the throughput penalty of `appendfsync always`.

**AOF rewrite (BGREWRITEAOF)**
A background compaction of the AOF file. Redis forks a child that walks the current dataset and writes a minimal equivalent log, then atomically replaces the old AOF.

**aof-use-rdb-preamble**
A config flag that stores the AOF in a hybrid format: an embedded RDB snapshot at the head, followed by only the incremental command log since the last rewrite. Speeds up both rewrite and replay.

**LASTSAVE**
A Redis command that returns the Unix timestamp of the last successful RDB save. Useful for computing the current data-loss window.

**OOM killer**
The Linux out-of-memory killer, which terminates processes when physical memory is exhausted. A primary danger during BGSAVE CoW spikes on under-provisioned instances.

**RTO (Recovery Time Objective)**
The maximum acceptable time to restore service after a failure. AOF replay time and RDB load time directly affect RTO.

**RPO (Recovery Point Objective)**
The maximum acceptable age of recovered data after a failure — i.e., how much data loss is tolerable. `appendfsync` policy is the primary RPO control in Redis.

---

## Going Deeper

**What to study next:**

- **Replica-based persistence:** Run persistence on a replica rather than the primary to eliminate the fork-latency tax from the write-critical path. Read the Redis replication documentation to understand `WAIT` and the replication offset, which let you reason precisely about how stale the replica can be.

- **`redis-check-rdb` and `redis-check-aof`:** Command-line tools bundled with Redis for inspecting and repairing damaged persistence files. Know these exist before you need them in an incident.

- **Backup cadence vs. eviction interaction:** Lessons 3 and 5 established that keys expire and are evicted. An RDB snapshot taken after aggressive eviction may not contain all the data you think it does. Audit your eviction policy alongside your backup cadence.

- **Cloud-managed Redis and persistence:** Services like ElastiCache, Redis Cloud, and Upstash handle persistence differently (some require specific tiers for AOF, some disable it entirely on certain instance types). Verify persistence behavior explicitly in managed environments; do not assume it mirrors a self-hosted configuration.

**Bridge to Lesson 7 — Atomicity: Transactions, Pipelining, and Lua Scripting:**

You now understand that Redis serializes all commands through a single thread and that persistence is a background concern separate from command execution. Lesson 7 builds on the single-threaded model to explain what "atomic" actually means when you need to compose multiple commands into one indivisible unit — and why pipelining, `MULTI/EXEC`, and Lua scripts are three very different answers to that problem.
