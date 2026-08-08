# Replica Sets, Read/Write Concerns, and Consistency
> **Consistency is a dial, not a switch**: Production MongoDB tunes durability and availability through replica set topology, write concerns, and read concerns — not through a single fixed promise.

**Tier:** Advanced  ·  **Lesson handle:** Stand up (or simulate) a replica set, force a primary stepdown to watch a failover and election, and write a short note explaining what majority write concern plus majority read concern guarantee — and what they cost in latency.

---

## Intuition

Picture a bank with one vault and three branches. Every night the head branch (the primary) sends a courier to both satellite branches with copies of the day's ledger. Now imagine the head branch catches fire. The two satellites confer, one of them is voted the new head, and business continues — with perhaps a minute of disruption while the election happens. No data was lost because the ledger was already copied.

MongoDB's replica set is that bank. The **primary** accepts all writes. One or more **secondaries** replicate those writes asynchronously via an internal log called the **oplog**. If the primary goes down, the surviving members hold an automatic election and promote one secondary to be the new primary. Clients transparently reconnect to whoever won.

But here is where the analogy gets interesting: you get to choose *how faithfully* you need the ledger to be copied before the teller tells you "yes, your deposit went through." That choice is your **write concern**. And when you come to read the ledger, you get to choose *whose copy* you trust — and how fresh it needs to be. That choice is your **read concern** paired with a **read preference**.

Most database systems make these choices for you and call it "strong consistency." MongoDB exposes the dial because different parts of an application genuinely have different needs. Your shopping cart can tolerate reading a slightly stale price. Your payment record cannot afford to be lost. The dial lets you express that.

---

## What's Actually Happening

### The Replica Set Topology

A replica set is a group of `mongod` processes — typically three or more members — that all hold the same dataset. The odd number is intentional: elections require a simple majority, and you cannot have a tie with an odd quorum.

**The primary** is the sole writer. Every insert, update, and delete goes to the primary first. This is not optional: secondaries refuse direct write operations.

**Secondaries** consume the primary's **oplog** (operation log), a special capped collection in the `local` database that records every mutation as an idempotent operation. Each secondary pulls entries from the oplog and replays them, typically within milliseconds on a healthy network. The gap between the primary's oplog position and a secondary's position is called **replication lag**. You can observe it with `rs.status()`.

**Arbiters** are a fourth kind of member: they vote in elections but hold no data. They are a way to achieve an odd quorum without the storage cost of a full secondary. In practice they are less common than they used to be — adding a real secondary is usually preferred because arbiters cannot serve reads.

### The Oplog in Detail

The oplog lives in `local.oplog.rs`. Each entry looks roughly like:

```js
{
  ts: Timestamp(1718000000, 1),   // logical clock position
  op: "i",                         // i=insert, u=update, d=delete, c=command
  ns: "store.orders",              // namespace
  o:  { _id: ObjectId("..."), ... } // the operation payload
}
```

Secondaries keep a pointer into this log. If a secondary falls too far behind — further back than the oldest oplog entry — it enters a state called **rollback** or must be re-synced from scratch. This is why oplog size matters: a larger oplog gives you more tolerance for secondaries that fall temporarily behind.

### Elections and Failover

Elections are triggered when the primary becomes unreachable. The default timeout before members declare the primary missing is around ten seconds (the `electionTimeoutMillis` setting, verify the current default in the docs). The surviving members exchange votes using a **Raft-inspired** consensus protocol. The member with the most up-to-date oplog wins, all else being equal. Priority settings let you bias the election toward preferred members (e.g., your geographically nearest data center).

During the election — a window of a few seconds to perhaps half a minute depending on configuration and load — **no writes are accepted**. The driver buffers them and retries once the new primary is elected, provided you are using a driver version that supports retryable writes.

After the old primary recovers, it rejoins as a **secondary**, not as primary. It compares its oplog to the new primary, rolls back any writes that were not replicated before the election, and catches up.

This rollback is not data corruption — it is the system behaving correctly. It is, however, data loss if those rolled-back writes were acknowledged to the client. This is precisely what write concern is designed to control.

```mermaid
stateDiagram-v2
    [*] --> SECONDARY
    SECONDARY --> PRIMARY: wins election
    PRIMARY --> SECONDARY: steps down / unreachable
    SECONDARY --> ROLLBACK: rejoins after being deposed<br/>with unreplicated writes
    ROLLBACK --> SECONDARY: catches up to new primary
```
*A replica set member is always in exactly one of these states; only one member holds PRIMARY at a time.*

### Write Concern: How Durable Is "Acknowledged"?

Write concern answers: *how many members must confirm a write before the driver gets an OK back?*

```js
db.orders.insertOne(
  { item: "widget", qty: 100 },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
)
```

The `w` field is the key:

| Value | Meaning |
|---|---|
| `0` | Fire and forget. The driver does not wait for any acknowledgment. Data can be lost even if nothing crashes. |
| `1` | The default. The primary has received and written the data to memory. A crash before the oplog flushes loses it. |
| `2`, `3`, etc. | At least that many members (including the primary) have acknowledged. |
| `"majority"` | More than half the voting members have applied the write. This is the durability guarantee you usually want in production. |

The `j` field controls **journaling**: `j: true` means the primary must flush the write to its on-disk journal before acknowledging. Without journaling, an acknowledged write lives only in memory and can be lost on a hard crash. With `w: "majority"`, `j: true` effectively means a majority of nodes have committed the write to disk.

`wtimeout` is a safety valve: if acknowledgment does not arrive within the timeout window, the driver returns an error. Critically, **the write may still have succeeded** — the timeout means the client gave up waiting, not that the data was not written. You must handle this ambiguity in application code.

**The cost:** `w: "majority"` adds a round-trip of replication latency to every write. On a LAN this is usually one to five milliseconds extra. Across data centers it can be tens of milliseconds. For high-throughput write paths this matters.

### Read Concern: Which Data Can You See?

Read concern answers: *how current and how committed must the data be before the driver returns it?*

```js
db.orders.findOne(
  { _id: orderId },
  { readConcern: { level: "majority" } }
)
```

| Level | Meaning |
|---|---|
| `"local"` | The default. Returns whatever the queried member has in memory, whether or not it has been replicated. On a secondary this can include data that was never majority-committed. |
| `"available"` | Like `local` but without consistency guarantees even for sharded clusters. Rarely the right choice. |
| `"majority"` | Returns only data that has been acknowledged by a majority of the replica set. Prevents reading data that could be rolled back. |
| `"linearizable"` | Strongest option. Guarantees that the read reflects all majority-committed writes that completed before the read started. Only valid against the primary. Adds significant latency because the primary must confirm its leadership before responding. |
| `"snapshot"` | Used inside multi-document transactions. Provides a consistent snapshot of majority-committed data at transaction start time. |

The practical starting point for most production reads is `"majority"`: you will not read data that might be rolled back, and the performance cost is acceptable. Reserve `"linearizable"` for rare cases where you need read-your-own-writes across multiple sessions and cannot tolerate any lag.

### Read Preference: Which Member Do You Read From?

Read preference is a separate but related concept. It answers: *which member do I send the read to?*

| Mode | Meaning |
|---|---|
| `primary` | All reads go to the primary. The default. Strongest consistency when paired with `"local"` read concern. |
| `primaryPreferred` | Go to the primary if available, fall back to secondary. |
| `secondary` | Always read from a secondary. Useful for analytics queries that you want off the primary. |
| `secondaryPreferred` | Prefer a secondary, fall back to primary. |
| `nearest` | Route to the member with the lowest network latency. Good for globally distributed reads. |

**The critical misunderstanding to avoid:** reading from a secondary with `readConcern: "local"` is not the same as reading stale data. `"local"` means "whatever this member has" — and if the secondary is a few hundred milliseconds behind the primary, you might read data that is slightly stale *and* could be rolled back. Using `readConcern: "majority"` on a secondary fixes the rollback risk but does not fix staleness: the secondary still returns committed data as of its current oplog position.

### The Majority Guarantee, Precisely Stated

When you combine `writeConcern: { w: "majority" }` on writes with `readConcern: { level: "majority" }` on reads:

- **You will never read data that was not committed by a majority.** Rolled-back writes are invisible.
- **You will see all majority-committed writes that happened before your read** — as long as you read from the primary.

This is sometimes called **causal consistency** when paired with a session that tracks operation times. Without causal sessions, a read from a secondary might still miss a very recent majority-committed write because that secondary has not yet applied it.

**What majority concerns do not give you:**
- Zero-latency writes. Majority acknowledgment requires a replication round-trip.
- Real-time reads from secondaries. A secondary might be seconds behind.
- Immunity to network partitions. During an election window, writes are blocked.

---

## The Workflow (Copy This)

This workflow uses a locally simulated three-node replica set with `mongod` processes on different ports. If you have access to Atlas or another managed service, the concepts translate directly — use the Atlas UI to observe member states and trigger a stepdown there.

### Step 1 — Create Data Directories

```bash
mkdir -p /tmp/rs/rs0 /tmp/rs/rs1 /tmp/rs/rs2
```

### Step 2 — Launch Three mongod Instances

Open three separate terminal windows. Each runs one member on a different port, all joined to the same replica set named `"rs0"`.

```bash
# Terminal 1 — member on port 27017
mongod --replSet rs0 --port 27017 --dbpath /tmp/rs/rs0 \
       --bind_ip localhost --logpath /tmp/rs/rs0.log

# Terminal 2 — member on port 27018
mongod --replSet rs0 --port 27018 --dbpath /tmp/rs/rs1 \
       --bind_ip localhost --logpath /tmp/rs/rs1.log

# Terminal 3 — member on port 27019
mongod --replSet rs0 --port 27019 --dbpath /tmp/rs/rs2 \
       --bind_ip localhost --logpath /tmp/rs/rs2.log
```

### Step 3 — Initialize the Replica Set

Connect to the first member with `mongosh` and initialize:

```js
mongosh --port 27017

rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
})
```

Wait a few seconds, then run:

```js
rs.status()
```

You will see one member with `stateStr: "PRIMARY"` and two with `"SECONDARY"`. Note which port won the initial election.

### Step 4 — Write Data with Majority Write Concern

From the primary's `mongosh` session, insert some documents and observe the acknowledgment:

```js
use store

// Default write concern (w:1) — fast but less durable
db.orders.insertOne({ item: "laptop", qty: 1, status: "pending" })

// Majority write concern — durable across a replica-set majority
db.orders.insertOne(
  { item: "keyboard", qty: 2, status: "pending" },
  { writeConcern: { w: "majority", j: true } }
)

// Read with majority read concern — only committed data
db.orders.find(
  {},
  { readConcern: { level: "majority" } }
).toArray()
```

### Step 5 — Observe Replication Lag

Still on the primary:

```js
// Check oplog positions and lag for each member
rs.printSecondaryReplicationInfo()
```

You will see each secondary's sync position and how far it lags behind the primary. On a local machine this should be milliseconds.

### Step 6 — Force a Primary Stepdown

This is the moment. From the primary's `mongosh` session:

```js
// Tell this primary to step down and trigger an election.
// The argument is the number of seconds it will avoid being elected primary again.
rs.stepDown(60)
```

You will see the connection drop — the shell may print a connection error. That is expected: the node you were connected to just demoted itself.

### Step 7 — Observe the Election

Reconnect to the replica set using the connection string that covers all three hosts:

```js
// Exit current shell, then:
mongosh "mongodb://localhost:27017,localhost:27018,localhost:27019/?replicaSet=rs0"
```

Run `rs.status()` again. A different member is now primary. Note that the old primary is listed as `SECONDARY`. The election happened automatically, and you had to do nothing except wait.

### Step 8 — Verify Data Survived

```js
use store
db.orders.find({}).toArray()
```

Both documents are present. The majority-written document was guaranteed to have reached at least two of three members before acknowledgment, so it could not have been lost in the election. The `w:1` document was also likely replicated by the time of the failover, but that was luck, not a guarantee.

### Step 9 — Test Read Preferences

Open a second `mongosh` connection explicitly to a secondary port (whichever is now secondary after the election):

```js
mongosh --port 27019  // adjust to whichever port is now secondary

// This will fail — secondaries refuse writes
use store
db.orders.insertOne({ item: "test" })
// MongoServerError: not primary

// This works — reading from secondary with explicit preference
db.orders.find({}).readPref("secondary").toArray()
```

### Step 10 — Restore and Clean Up

Let the stepped-down member rejoin naturally (it will within the 60-second window). Run `rs.status()` and confirm all three members are healthy again. When done with the exercise:

```bash
# Kill all three mongod processes and clean up data directories
kill $(lsof -ti:27017,27018,27019)
rm -rf /tmp/rs
```

---

## Produce the Artifact

Write a short durability note — one to two paragraphs — as if you are documenting the consistency model for a new teammate joining your team. Fill in the blanks:

```
## Consistency Model: Orders Collection

Writes to `store.orders` use writeConcern `{ w: "majority", j: true }`.

This means: ___________________________________________________
_______________________________________________________________.

If the primary crashes immediately after an acknowledgment, the data is
[safe / not safe] because ______________________________________.

Reads use readConcern `{ level: "majority" }`.

This means: ___________________________________________________
_______________________________________________________________.

The tradeoff we accept: ________________________________________.

We do NOT use w:"1" for orders because _________________________.
We do NOT use readConcern:"linearizable" for orders because ______.
```

**Reference answer** (resist peeking until you have written your own):

> Writes to `store.orders` use `{ w: "majority", j: true }`. This means at least two of three replica set members (more than half the voting members) must have applied and journaled the write before the driver receives an OK. If the primary crashes immediately after an acknowledgment, the data is **safe** because at least one secondary already holds a durable copy, so the incoming primary after the election will have it. Reads use `readConcern: "majority"`, which means only data confirmed by a majority is ever returned — you will never read a write that could be rolled back during a failover. The tradeoff: every write waits for one extra replication round-trip (a few milliseconds on a LAN, potentially tens of milliseconds across data centers), and reads on secondaries may be slightly stale but will never surface uncommitted data. We do not use `w: 1` for orders because a crash between primary acknowledgment and replication would silently lose the record. We do not use `readConcern: "linearizable"` for orders because it requires a primary leadership confirmation on every read and is noticeably slower — majority concern is sufficient for our needs.

---

## Pitfalls

### Pitfall 1: Assuming w:1 Is Safe Because "Nothing Ever Crashes"

**Mistake:** Setting `w: 1` (or no write concern at all) on critical data paths because the environment feels stable.

**Fix:** Hardware fails, networks partition, and operators make mistakes. For any data where loss is unacceptable, `w: "majority"` is the correct default. Reserve `w: 1` or `w: 0` for high-throughput, low-value writes like analytics events where occasional loss is acceptable.

### Pitfall 2: Reading from Secondaries Without Understanding What You Get

**Mistake:** Adding `readPreference: "secondary"` to reduce primary load, then being surprised when reads return stale or rolled-back data.

**Fix:** Always pair secondary reads with `readConcern: "majority"` if you cannot tolerate reading rolled-back writes. And accept that secondary reads may be seconds behind the primary if the secondary is under load. For time-sensitive data, read from the primary.

### Pitfall 3: Treating wtimeout Errors as Write Failures

**Mistake:** When a write times out (the driver waited `wtimeout` milliseconds and got no confirmation), treating it as a confirmed failure and not the write.

**Fix:** A `wtimeout` error means the client gave up waiting — not that the write failed. The write may have succeeded on the primary and may still be replicating. Before retrying, read back the document to check if it exists. Or use a unique `_id` or idempotent update so that retrying is safe regardless.

### Pitfall 4: Two-Member Replica Sets (or Replica Set + Arbiter With Two Data Members)

**Mistake:** Running a two-member replica set expecting high availability.

**Fix:** A two-member set cannot elect a new primary if one member goes down — neither can reach a majority of two. You need at least three members, or two data-bearing members plus an arbiter. Even the arbiter configuration has subtleties: check current MongoDB documentation for the recommended configuration for your version, as recommendations have evolved.

### Pitfall 5: Ignoring Replication Lag Under Write Load

**Mistake:** Assuming secondaries are always nearly current. Under sustained write load, secondaries can fall significantly behind.

**Fix:** Monitor replication lag (visible in `rs.printSecondaryReplicationInfo()` and in Atlas metrics). Alert if lag exceeds a threshold meaningful to your application. If a secondary is routinely far behind, investigate its hardware, network, or oplog size. A lagging secondary still participates in `w: "majority"` writes — it just means the majority acknowledgment waits for the two fastest members, not necessarily all of them.

### Pitfall 6: Confusing Read Concern and Read Preference

**Mistake:** Thinking that `readPreference: "primary"` means strong consistency, or that `readConcern: "majority"` alone is sufficient when reading from a secondary.

**Fix:** These are orthogonal controls. Read preference chooses *which member* to query. Read concern chooses *what data* that member returns. For the strongest guarantees, use `readPreference: "primary"` together with `readConcern: "majority"`. Reading from a secondary with `readConcern: "majority"` avoids rolled-back writes but still serves potentially stale data.

### Pitfall 7: Forcing Stepdown During a Critical Write Window

**Mistake:** Using `rs.stepDown()` in production without understanding that writes will be blocked for the duration of the election.

**Fix:** Use stepdown for deliberate maintenance (rolling upgrades, planned primary migration). Ensure your application uses retryable writes so the driver transparently retries buffered writes against the new primary. Retryable writes are enabled by default in current driver versions but worth verifying in your connection string (`retryWrites=true`).

---

## Terms Used

**Replica set**
A group of `mongod` processes that maintain the same dataset. Provides redundancy and automatic failover. Typically three or more members with an odd count to enable majority elections.

**Primary**
The sole replica set member that accepts write operations. All writes enter the system here and are recorded in the oplog.

**Secondary**
A replica set member that replicates the primary's oplog and maintains a copy of the data. Can serve reads when explicitly directed. Participates in elections.

**Arbiter**
A replica set member that votes in elections but stores no data. Used to achieve an odd quorum without the storage cost of a full secondary.

**Oplog** (operation log)
A special capped collection (`local.oplog.rs`) on each member that records every write operation as an idempotent entry. Secondaries replay this log to stay current.

**Replication lag**
The gap, measured in time or oplog entries, between the primary's current oplog position and a secondary's applied position. A lagging secondary is serving slightly stale data.

**Election**
The process by which replica set members choose a new primary when the current primary becomes unreachable. Uses a Raft-inspired majority-vote protocol.

**Rollback**
When a newly elected primary discovers that the old primary had writes that were never replicated to a majority, those writes are rolled back — removed from the dataset. They end up in a rollback directory for manual recovery if needed.

**Write concern (`writeConcern`)**
The acknowledgment guarantee requested for a write operation. Controls how many members must confirm the write before the driver returns. Key values: `w: 0` (no ack), `w: 1` (primary only), `w: "majority"` (majority of voting members).

**Journaling (`j: true`)**
A write concern option that requires the write to be flushed to the on-disk journal (not just memory) before acknowledgment. Protects against data loss on hard crashes.

**`wtimeout`**
The maximum time in milliseconds the driver waits for write concern acknowledgment. A timeout is not a write failure — the write may have succeeded.

**Read concern (`readConcern`)**
Controls which data a read operation can return based on how committed that data is. Key levels: `"local"` (whatever the member has), `"majority"` (data committed by a majority, cannot be rolled back), `"linearizable"` (strongest; reflects all completed majority writes).

**Read preference**
Controls which replica set member the driver routes a read to. Options: `primary`, `primaryPreferred`, `secondary`, `secondaryPreferred`, `nearest`. Orthogonal to read concern.

**Causal consistency**
A consistency model where operations within a session are guaranteed to observe the effects of previous operations in that session, even across members. Achieved in MongoDB through sessions and `afterClusterTime` tracking.

**Retryable writes**
A driver feature (enabled by default in current versions) that automatically retries certain write operations on transient network errors or primary elections, exactly once, without risk of duplication.

**`rs.stepDown()`**
A command that instructs the current primary to relinquish the role and trigger an election. Takes a number of seconds the member should avoid re-election.

**`rs.status()`**
A command that returns the current state of all replica set members: their oplog positions, states (`PRIMARY`, `SECONDARY`, `ARBITER`, etc.), and health.

---

## Going Deeper

**Deeper on this rung:**
- Read the official documentation on replica set elections and `electionTimeoutMillis` — the exact timing behavior has been refined across versions.
- Explore **causal sessions** (`session.advanceClusterTime()`) if you need read-your-own-writes guarantees across different database connections.
- Study **oplog sizing**: understand how to calculate the right oplog window for your write rate and acceptable secondary lag before your oplog rolls over.
- Experiment with **priority and votes**: set `priority: 0` on a member to prevent it from becoming primary (useful for a reporting replica in a remote data center).
- Try `rs.printReplicationInfo()` on the primary to see how long your current oplog window is in hours.

**Bridge to the next rung — Atomicity and Multi-Document Transactions (L08):**

You now understand that a single-document write on MongoDB is atomic by default, and that replica sets protect that write's durability. The next question is: what happens when a business operation must touch *multiple documents* — like transferring money between two accounts — and all of those touches must either succeed together or not at all? L08 addresses exactly this: when a single-document atomic write is not enough, how multi-document transactions work, what they cost (hint: they interact with everything you just learned about write and read concerns), and — crucially — how a thoughtful schema redesign can often eliminate the need for a transaction in the first place.

---

*Check the official MongoDB documentation for current defaults on `electionTimeoutMillis`, recommended oplog sizes, and the exact behavior of `w: "majority"` in PSA (primary-secondary-arbiter) configurations, as recommendations evolve across major releases.*
