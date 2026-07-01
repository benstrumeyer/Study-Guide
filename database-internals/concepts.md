# Database Internals — The Layer Beneath Your ORM: The Route Up

This guide climbs from the single most important physical fact about databases — that they read pages, not rows — up to designing and diagnosing a production data tier. The rungs are deliberately ordered: you cannot reason about why the planner ignored your index (rung 5) until you understand what the index is on disk (rungs 2–4), and you cannot reason about buffer-pool thrashing (rung 9) until you understand pages (rung 1), the WAL (rung 7), and MVCC's version churn (rung 8). The goal is to turn schema and index design from cargo-cult ritual into informed decisions, and to make the database stop being a black box. It is engine-agnostic on purpose: the machinery here is common to PostgreSQL, MySQL/InnoDB, SQLite, and the LSM-backed stores. Treat it as a map, not a spec — verify any engine-specific default, threshold, or feature name in that engine's current documentation, because those shift between releases. Work the handle at each rung before climbing; if you can produce the described artifact, you own the concept, and if you cannot, you have found the exact gap worth filling.

---

## 1. [Beginner] The Page and the Row

**Cluster: storage is paged**

The foundational fact of database internals is that the engine never reads or writes a single row in isolation — it reads and writes fixed-size **pages** (often called blocks), each holding many rows. The page is the unit of I/O between disk and memory and the unit of caching. This one fact explains an enormous amount of downstream behavior: why a lookup that touches one row can still cost a full page read, why reading rows that are physically adjacent is cheap while reading scattered rows is expensive, and why the engine works so hard to keep hot pages in memory rather than re-reading them from disk. Disk I/O, not CPU, is usually the resource you are actually paying for, and I/O is denominated in pages.

Once you see the page, the difference between a full scan and an indexed lookup becomes concrete and physical rather than abstract. A full scan reads every page of the table; a lookup uses some structure to jump to just the page that holds the row. The whole rest of this ladder — indexes, the planner, the WAL, the buffer pool — is machinery built around the economics of moving pages between disk and memory as rarely as possible. Internalize the page first and everything above it has a place to attach.

**Handle:** Write a one-page explainer, with a simple diagram, showing a table as a sequence of fixed-size pages each holding several rows, and trace the page reads for (a) a full scan and (b) a single-row lookup — stating which costs more I/O and why.

---

## 2. [Beginner] What an Index Actually Is

**Cluster: a sorted side structure with a cost**

An index is not magic and it is not part of the table — it is a separate, sorted data structure holding a copy of one or more columns plus a pointer back to the full row, maintained so the engine can find rows without scanning every page. That definition carries both halves of the truth about indexes. The benefit: sorted-and-pointered data turns a full scan into a targeted jump for equality and range lookups. The cost: every index is a second structure that must be updated on every insert, update, and delete that touches its columns, so indexes are a write-amplification tax you pay continuously in exchange for read speed. An index that no query uses is pure overhead.

This rung also draws the distinction that organizes everything later: a **clustered/primary index** physically orders the table's rows by the key (the table *is* the index's leaves), while a **secondary index** is a separate structure whose pointers lead back to the clustered location. Understanding that difference is what lets you predict, before running a query, whether a given index can serve it, why a leading-wildcard `LIKE '%foo'` defeats an index while `LIKE 'foo%'` does not, and why looking up many rows through a secondary index can be slower than just scanning the table.

**Handle:** For a sample table with two indexes, write down for five queries whether each query can use an index (and which one), justify each answer from the "sorted copy plus pointer" definition, and flag which writes pay the index-maintenance tax.

---

## 3. [Novice] Inside the B-Tree

**Cluster: the read-optimized default**

The B-tree — in practice the B+tree variant, where all keys live in the leaves and the leaves are linked — is the default index structure across relational engines, and its shape explains its strengths. It is shallow and very wide: each node is a page holding many keys, so even a table of billions of rows is only a handful of levels deep, which means any single lookup costs only a handful of page reads. Internal nodes route; leaf nodes hold the sorted keys and pointers; the linked leaf level is what makes range scans cheap, because once you find the start key you simply walk leaves in order. Keeping entries sorted is the whole game, and it is also the source of the B-tree's main cost.

Because the tree stays sorted and balanced, inserting into the middle of the key space can force a **page split** — a full leaf divides in two and the parent is updated — whereas append-only inserts at the end stay tidy and dense. This is why monotonically increasing keys are friendly and random keys cause more churn. The structure also explains composite indexes from first principles: keys are sorted by the first column, then the second within that, and so on, which is exactly why the **leftmost-prefix rule** holds — the index can serve a query only if it constrains a prefix of the key columns. The B-tree is read-optimized; the next rung shows what you trade when writes dominate.

**Handle:** Draw a small B+tree (3–4 leaves) for a sorted key set, then hand-simulate an insert that causes a leaf split and a range scan across the leaf level, narrating the page reads — and write two sentences on why a composite index obeys the leftmost-prefix rule.

---

## 4. [Novice] The LSM-Tree and the Write/Read Tradeoff

**Cluster: the write-optimized alternative**

The log-structured merge-tree is the other major index family, and the cleanest way to understand it is as the deliberate inverse of the B-tree's tradeoff. Writes do not seek into a sorted tree; they append to an in-memory **memtable** (backed by a write-ahead log for durability), and when the memtable fills it is flushed as an immutable, sorted file — an **SSTable** — to disk. New writes never modify old files; they pile up as newer sorted files, and a background process called **compaction** periodically merges files together, discarding superseded and deleted entries. This makes writes sequential and fast, which is why LSM engines power write-heavy, ingest-heavy, and time-series workloads.

The cost lives on the read and space side, and naming it precisely is the skill here. A single key may exist in several files at once, so a read may have to check multiple SSTables — **read amplification** — which is why LSM engines lean on **bloom filters** (a compact probabilistic structure that says "definitely not here" cheaply) to skip files that cannot contain the key. Superseded versions occupy space until compaction reclaims it (**space amplification**), and compaction itself consumes background I/O and CPU (**write amplification** of a different flavor). The mature mental model is not "LSM is faster" but "LSM moves the cost from write-time to read-time and background-compaction-time" — and choosing between a B-tree store and an LSM store is choosing which amplification you can afford for your workload.

**Handle:** Write a one-page comparison that traces the same workload (heavy inserts plus point lookups) through a B-tree and an LSM-tree, naming where each pays its cost (page splits vs compaction; single-tree lookup vs multi-SSTable read + bloom filter) and stating which you would choose and why.

---

## 5. [Intermediate] Reading the Query Plan

**Cluster: the cost-based optimizer made visible**

`EXPLAIN` is the window into the one component that decides how every query actually runs: the **cost-based query planner/optimizer**. The planner does not execute your SQL literally; it enumerates candidate plans — different scan methods, different join orders, different join algorithms — estimates the cost of each from table statistics, and picks the cheapest. Reading a plan means reading its tree from the leaves inward and narrating each node: a **sequential scan** reads every page, an **index scan** walks the index then fetches rows, an **index-only scan** answers from the index alone, and joins resolve via **nested loop** (cheap for small inputs), **hash join** (good for large unsorted inputs), or **merge join** (good when both inputs are already sorted), often topped by sorts and aggregations.

The single most valuable habit is comparing the planner's **estimated** row counts against the **actual** counts the execution reports. A large gap is the planner telling you its model of the data is wrong — usually stale statistics — and that is almost always more fixable than the query itself. This rung also dissolves a common frustration: the planner sometimes "ignores" an index you are sure it should use, and it is usually right to, because for a low-selectivity predicate or a tiny table a full scan is genuinely cheaper than thousands of scattered index-driven page fetches. Cost numbers are relative, not milliseconds; what matters is the proportion between nodes and the estimate-vs-actual gap.

**Handle:** Take one slow query, capture its plan with actual row counts, identify the single most expensive node and the largest estimate-vs-actual mismatch, and write a one-paragraph diagnosis naming the node, the likely cause, and the lever you would pull.

---

## 6. [Intermediate] Statistics, Selectivity, and Cardinality

**Cluster: why the planner believes what it believes**

Every plan choice on the previous rung rests on numbers the planner does not measure live — it estimates them from **statistics** gathered periodically by an analyze step: how many rows the table has, a **histogram** of value distribution per column, a list of **most-common values**, and the number of distinct values. From these it computes **selectivity** (the fraction of rows a predicate keeps) and **cardinality** (the estimated row count flowing out of each node). Selectivity is the quantity that decides everything downstream: a highly selective predicate (keeps few rows) favors an index; a poorly selective one favors a scan; and selectivity is exactly why high-selectivity equality columns belong first in a composite index.

The skill at this rung is diagnosing where estimates go wrong, because that is where bad plans come from. The classic failure is **correlated columns**: the planner assumes predicates are independent and multiplies their selectivities, so two correlated conditions (a city and its postal code, say) produce a cardinality estimate orders of magnitude too low, which then drives a nested loop that should have been a hash join. The fixes follow directly from the cause — refresh statistics so they are current, create extended/multi-column statistics so the planner knows the columns are correlated, or rewrite the predicate. Understanding statistics is what lets you predict, and explain, the moment a query flips plans as a parameter or the data distribution changes.

**Handle:** Construct a query whose plan is driven by a bad cardinality estimate from correlated columns, demonstrate the wrong estimate, then fix it (refreshed or extended statistics) and show the estimate and plan change — with a short note on the selectivity math that misled the planner.

---

## 7. [Advanced] The Write-Ahead Log and Durability

**Cluster: how a commit becomes permanent**

Write-ahead logging is the mechanism that lets a database promise durability without paying for random data-page writes on every commit. The rule is in the name: before any data-page change is considered committed, a record describing that change is appended to a sequential **log** and that log is flushed to stable storage (an `fsync`). The actual data pages can then be written lazily, later, in the background. This is a profound trick — it converts many scattered random writes into one sequential append, which is the single fastest thing a storage device does, and it is why durable commits can be fast at all. On crash, **recovery** replays the log forward from the last **checkpoint** to reconstruct exactly the committed state, and checkpoints exist to bound how much log recovery must replay.

The expert move here is reasoning crisply about the **durability spectrum**, because it is a dial, not a switch. Fully synchronous commit flushes the log before acknowledging — zero data loss, highest latency. **Group commit** amortizes one flush across many concurrent transactions to claw back throughput. Asynchronous or relaxed-flush modes acknowledge before the flush completes — lower latency, but a defined data-loss window if the machine dies. To reason about this honestly you must know where durability can leak: the `fsync` call, the OS page cache, and the disk's own volatile write cache are three distinct places a "written" byte can still be lost, and a durability claim is only as strong as the weakest link in that chain. This is also the rung that makes the LSM write path (rung 4) click — its memtable is durable precisely because of a WAL.

**Handle:** Write a one-page durability brief for a service: diagram the path of a committed change from WAL append → fsync → lazy data-page write → checkpoint, and state which commit mode (synchronous / group / async) you would choose, the data-loss window it accepts, and the latency it buys.

---

## 8. [Advanced] MVCC and How Isolation Is Implemented

**Cluster: snapshots, versions, and the anomalies**

Multi-version concurrency control is the mechanism behind how modern databases give many transactions a consistent view of the data without readers and writers blocking each other. The core idea is that a write does not overwrite a row — it creates a **new version** of it, tagged with the transaction that made it, while the old version lingers for anyone still entitled to see it. Each transaction operates against a **snapshot**: a consistent picture of which versions were committed as of a chosen instant. From this single mechanism the SQL **isolation levels** fall out as policies over snapshots and locks — read committed takes a fresh snapshot per statement, repeatable read / **snapshot isolation** holds one snapshot for the whole transaction, and serializable adds detection or locking to forbid the anomalies snapshot isolation still permits.

Mastery at this rung means mapping each isolation level to the specific **anomaly** it prevents and giving a concrete example of each: dirty read (seeing uncommitted data), non-repeatable read (a row changes underfoot), phantom (new rows appear in a re-run range), and the subtle **write skew** (two transactions each read an overlapping set and update disjoint parts based on what they read, producing a state neither would allow alone) that only serializable fully prevents. The other half is the cost: every superseded version is garbage that must be reclaimed — **vacuum**, purge, or undo-log cleanup depending on the engine — or it bloats storage and slows scans, exactly as the page and buffer-pool rungs predict. And serialization failures under the strictest level are a normal retry concern, not a bug to be feared.

**Handle:** Build a two-transaction scenario that exhibits write skew under snapshot isolation, show that the strictest isolation level detects and aborts one transaction, and write the application-side retry loop — plus a sentence on which engine mechanism reclaims the old row versions afterward.

---

## 9. [Expert] The Buffer Pool and Memory Hierarchy

**Cluster: the database's working memory**

The **buffer pool** (page cache) is where every page the database touches actually lives while in use — a large region of RAM holding hot pages so that repeat access never goes to disk. Its **hit ratio** — the fraction of page requests served from memory — is, more than any single query tweak, what determines whether a workload is memory-bound (fast) or I/O-bound (slow). Pages are admitted on access and evicted under pressure by an LRU-like policy, so the buffer pool is constantly betting on what you will touch next. This rung is where the whole ladder converges: the page (rung 1) is the unit it caches, the index (rungs 2–4) determines how many pages a query touches, the planner (rungs 5–6) is choosing plans partly on what it expects to be cached, the WAL (rung 7) imposes an ordering rule on it, and MVCC's version churn (rung 8) is part of what fills it.

The expert synthesis is the **WAL ordering rule** and what it implies: a modified ("dirty") page cannot be evicted or written to its data file until the log record describing that change is already durable — write-ahead, always. This couples the buffer pool, the WAL, and the **checkpoint** (which forces dirty pages out to bound recovery) into one interacting system, and explains stalls that no single query can account for. You must also understand the *other* memory pool: sort and hash operations get a working-memory budget, and when an operation exceeds it the data **spills to disk**, turning an in-memory plan into an I/O-bound one — visible in the plan and the stats. Diagnosing a thrashing buffer pool (collapsing hit ratio, eviction storms, checkpoint-driven I/O spikes) from its symptoms is the capstone skill before architecture.

**Handle:** Read the cache-hit and I/O statistics for a real or seeded workload, state whether it is memory-bound or I/O-bound and why, and identify one operation that is (or would) spill to disk — then write two sentences on how the WAL ordering rule constrains when its dirty pages can be flushed.

---

## 10. [Master] Connection Pooling and Production Data-Tier Architecture

**Cluster: synthesizing the stack under load**

The final rung is where internals become architecture. It starts from a fact that surprises many engineers: a database **connection** is expensive in its own right — a dedicated backend process or thread, its own memory, its own cached plans and session state — so connection *count*, independent of query cost, is one of the most common things that topples a production database. The remedy is a deliberate **connection-pooling** layer, and choosing its mode is a real tradeoff: **session pooling** keeps a server connection for a client's whole session (safe, but limits concurrency), while **transaction pooling** lends a server connection only for the duration of a transaction (far higher concurrency, but it breaks features that assume a stable session — prepared statements, session variables, advisory locks). Naming what each mode breaks is the difference between configuring a pooler and cargo-culting one.

But the true mastery handle is synthesis: holding the whole stack at once — pages and I/O economics, B-tree versus LSM amplification, the cost-based planner and the statistics that feed it, WAL and the durability spectrum, MVCC and version garbage collection, the buffer pool and spill-to-disk — and using it to make defensible schema, index, and topology decisions, and to diagnose incidents that cross all those layers simultaneously. A real production incident is rarely "a slow query"; it is a long-running transaction holding back version cleanup, which bloats the heap, which collapses the buffer-pool hit ratio, which makes the planner's now-stale estimates pick worse plans, under a connection storm the pooler was misconfigured to allow. The master can walk that chain in both directions, and reaches for the current engine documentation to confirm any version-specific limit before betting on it.

**Handle:** Design and defend the data tier for a high-read, high-write service in a one-page architecture note: the pooling layer and mode (with what it breaks), index/storage-engine choices justified from amplification tradeoffs, a durability mode with its data-loss window, and a walked-through example incident that spans at least three internal layers.
