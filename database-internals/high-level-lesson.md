# Database Internals — The Layer Beneath Your ORM

This is a standalone mini-course on what a database actually does under your queries — engine-agnostic, covering PostgreSQL, MySQL/InnoDB, SQLite, and LSM-backed stores alike. It climbs ten levels from the single physical fact that databases read pages, not rows, up to designing and diagnosing a production data tier. The order is deliberate: you can't reason about why the planner ignored your index (level 5) until you know what the index is on disk (levels 2–4); you can't diagnose buffer-pool thrashing (level 9) until you understand pages, the write-ahead log, and MVCC's version churn. By the end you'll be able to turn schema and index design from cargo-cult ritual into informed decisions, read an EXPLAIN plan like a diagnosis instead of a wall of text, and trace a real production incident across multiple internal layers at once.

Because this spans multiple engines, treat specific defaults, thresholds, and feature names as things to verify against your actual engine's current documentation — those shift between versions. The mechanism-level reasoning here is stable; the numbers are not.

**How to use this lesson:** Read it top to bottom once, out loud if you like — each level builds on the last. Then use it as a reference: when you hit a real slow query or a production incident, come back to the relevant level and walk its "prove it" exercise against your actual system. Ask me follow-up questions on anything that doesn't click — that's what the rest of this chat is for.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | The Page and the Row — storage is paged; I/O and caching happen in pages, not rows |
| 2 | Beginner | What an Index Actually Is — a sorted side copy with a pointer back, and a write-time cost |
| 3 | Novice | Inside the B-Tree — the shallow, wide, read-optimized default index structure |
| 4 | Novice | The LSM-Tree and the Write/Read Tradeoff — the write-optimized alternative |
| 5 | Intermediate | Reading the Query Plan — the cost-based optimizer made visible |
| 6 | Intermediate | Statistics, Selectivity, and Cardinality — why the planner believes what it believes |
| 7 | Advanced | The Write-Ahead Log and Durability — how a commit becomes permanent |
| 8 | Advanced | MVCC and How Isolation Is Implemented — snapshots, versions, and the anomalies |
| 9 | Expert | The Buffer Pool and Memory Hierarchy — the database's working memory |
| 10 | Master | Connection Pooling and Production Data-Tier Architecture — synthesizing the stack under load |

---

## Level 1 — The Page and the Row

**Capability:** You can explain that a database never reads "a row" — it reads a fixed-size **page** (block) holding many rows, and derive from that fact why I/O, not CPU, is what you're paying for.

**Concepts in this cluster:** pages as the unit of I/O and caching; disk I/O vs CPU/RAM latency gap; sequential vs random I/O; full scan vs lookup framed in page reads; row layout inside a page and why row width matters; the buffer pool previewed.

**Teaching**

Think of a warehouse where every item, no matter how small, ships in identical pallet crates. The forklift can't reach into a crate for one bolt — it moves whole crates. That's the fundamental constraint underneath every database: the engine reads and writes fixed-size **pages** (commonly 4–16 KB), never individual rows. The operating system and storage device don't know what a "row" is; they hand back page-sized buffers. This is why a query returning exactly one row from a million-row table can still be slow — the real question is never "how many rows does this touch?" but "how many pages does it read?"

The reason this matters so much is the latency gap between RAM and disk. CPU executes hundreds of millions of ops/sec; RAM access is tens of nanoseconds; disk (even SSD) is tens of microseconds, spinning disk multiple milliseconds — four to five orders of magnitude slower than RAM. Query time is almost always dominated by waiting for pages, not by computing anything. Every optimization in this guide is really an I/O optimization in disguise.

Not all I/O costs the same: **sequential I/O** (reading physically adjacent pages in order) lets the storage device prefetch and is dramatically cheaper than **random I/O** (jumping to scattered pages), which pays a seek/rotational or controller-overhead cost per jump. A query touching a thousand rows on ten adjacent pages is a highway drive; the same thousand rows scattered across a thousand pages is a thousand parking-lot stops — same data, wildly different cost.

This gives you the physical difference between a **full scan** (reads every page of the table, cost = N pages, regardless of match count) and a **lookup** (uses a structure to jump to just the relevant pages, cost ≈ small and often logarithmic in table size). But lookup isn't always cheaper: if a predicate matches a large fraction of rows, following scattered pointers can cost more in random I/O than one sequential pass over everything — this crossover is exactly what the query planner (level 5) is computing.

Inside a page: a header (page ID, checksum, WAL-related version info), a slot array recording each row's offset, and row data packed from the tail backward. Row width directly determines rows-per-page, so schema decisions — wide text columns, inline blobs — are quietly performance decisions: doubling row width can nearly double scan cost for the same row count.

Finally, the **buffer pool** (page cache) is the RAM region holding hot pages so repeated access avoids disk entirely — previewed here, covered in depth at level 9. A workload where most reads hit the buffer pool is memory-speed; one that doesn't is I/O-bound, and no query rewrite fixes that on its own.

**Common pitfalls:** assuming a SELECT returning one row is automatically cheap (it isn't if it triggers a full scan); ignoring row width when comparing "million-row tables" (page count, not row count, is the real cost driver); confusing logical row count with physical page count (dead versions/fragmentation can bloat page count independent of row count); assuming index presence guarantees cheap access (it doesn't — selectivity decides); believing SSDs make random I/O irrelevant (they narrow the gap, they don't close it).

**Prove it:** Write a one-page explainer with a diagram showing a table as a sequence of fixed-size pages, and trace page reads for (a) a full scan and (b) a single-row lookup — state which costs more I/O and why.

---

## Level 2 — What an Index Actually Is

**Capability:** You can explain an index as a separate, sorted, maintained data structure — and predict, from that definition alone, whether a given query can use it.

**Concepts in this cluster:** index as sorted copy + pointer; write amplification / the maintenance tax; clustered/primary vs secondary index; why leading-wildcard LIKE defeats an index; covering indexes / index-only scans; selectivity previewed.

**Teaching**

A back-of-book index has four properties worth internalizing: it's sorted (enabling binary search instead of linear scan), it's a copy (just enough to point you to the real content), it's separate (a parallel structure layered on the body), and it's maintained (every edition change means re-indexing). A database index is exactly this, materialized in storage: a sorted copy of one or more columns, each entry carrying a **pointer** back to the full row. Query on an indexed column and the engine jumps to the matching index entry instead of scanning every page.

Sorting is the entire source of power: a sorted list of ten million values needs ~23 comparisons; unsorted needs ~5 million on average. For equality predicates this gives you binary search; for range predicates it's even more valuable, because all rows in a range are physically adjacent in the index — find the left boundary, read forward, stop at the right boundary.

The cost is **write amplification**: every INSERT/UPDATE/DELETE that touches an indexed column must also update the index. Five indexes on a table mean one logical write triggers up to six physical writes. An index that no query ever uses is pure overhead — it slows every write, consumes space, and returns nothing.

The organizing distinction: a **clustered/primary index** physically orders the table by its key — the leaves of the index *are* the table (MySQL InnoDB: every table has exactly one; PostgreSQL: tables are heap-organized by default, no true clustered index). A **secondary index** is everything else — a sorted copy pointing back to the clustered location (often via the primary key). Following a secondary index means two lookups: index → pointer → clustered structure. For one row this is negligible; for ten thousand rows via scattered pointers, it can cost more than a straightforward scan — one reason the planner sometimes bypasses an index for low-selectivity predicates.

This same "sorted-prefix" logic explains why `LIKE 'foo%'` can use an index but `LIKE '%foo'` cannot: a prefix search constrains the leading part of the sort key, so matches cluster together; a suffix search has no leading structure to exploit — matches are scattered throughout the sorted order.

A **covering index** (enabling an **index-only scan**) stores every column a query needs, so the engine never touches the table at all — powerful for read-heavy workloads, at the cost of maintaining more columns on every write.

**Common pitfalls:** indexing every column "just in case" (name the specific query each index serves, or drop it); assuming more indexes = faster reads (only true for the leading-prefix predicates that actually match); forgetting indexes slow writes (check index count when write latency investigations stall); leading wildcards defeating LIKE queries; expecting secondary indexes to stay cheap at large result-set sizes; blindly indexing low-cardinality (boolean/status) columns.

**Prove it:** For a sample table with two indexes, write down for five queries whether each can use an index (and which), justified from the sorted-copy-plus-pointer definition, and flag which writes pay the maintenance tax.

---

## Level 3 — Inside the B-Tree

**Capability:** You can describe the B+tree's shallow, wide, balanced shape and derive the leftmost-prefix rule from the structure itself, not as a memorized rule.

**Concepts in this cluster:** B-tree vs B+tree; shallow/wide shape and fanout; the balanced invariant; linked-leaf range scans; page splits and write cost; monotonic vs random keys; composite indexes and the leftmost-prefix rule from first principles; why B-trees are read-optimized.

**Teaching**

Picture a library catalog: tall guide cards (routing information only) sit above rows of drawers (the actual sorted index cards), and the drawers are physically linked in order so once you find one you can flip forward through all the rest without going back to the guide cards. That's a **B+tree** — the variant virtually every relational database actually implements. All keys and row pointers live exclusively in **leaf nodes**; **internal nodes** hold only routing keys. Leaves are linked in sorted order, which is what makes range scans cheap: descend once, then walk the leaf chain sequentially with no backtracking.

The shape is deliberately shallow and wide. Each node is one page, and a page holds hundreds to thousands of entries — this is the node's **fanout**. A tree of height 3–4 can index billions of rows because fanout compounds multiplicatively per level. Height grows logarithmically with row count, not linearly — doubling the table rarely adds a tree level. The tree is **balanced**: every leaf sits at the same depth, so every lookup costs exactly the same number of page reads (tree height + 1), with no worst-case lopsided branch.

Range scans: descend root-to-leaf to find the start key (H page reads), then walk the linked leaf chain forward, following next-page pointers, until past the range endpoint. After the initial descent this is sequential I/O — cheap, prefetch-friendly. This is why B-trees are the relational default: they're built for exactly the range-heavy predicate shapes SQL workloads produce.

The write-side cost: inserting into a full leaf triggers a **page split** — the leaf divides roughly in half, and the middle key is promoted to the parent as a new routing entry. If the parent is also full, the split cascades upward, and in the extreme case the root splits, growing the tree by one level (the only way height increases). **Random-order inserts** (e.g., random UUID primary keys) scatter across the whole key space, hitting near-full leaves constantly and causing chronic split churn and fragmented, half-full pages. **Monotonically increasing keys** (sequences, ordered timestamps) always insert at the rightmost leaf, filling pages densely and splitting only once per fill — far friendlier to the structure.

**Composite indexes** are just B-trees whose key is a tuple, sorted by the first column, then the second within equal first-column values, and so on. This directly explains the **leftmost-prefix rule**: a query constraining the leading column (or leading columns) can navigate to a contiguous leaf range; a query constraining only a later column finds its matches scattered across the entire leaf chain, with no contiguous range to jump to — equivalent cost to a full scan of the index. A subtler corollary: a *range* predicate on an early column allows using that column as an access predicate, but it turns any later column into a filter-only predicate (checked per-row, not used for navigation), because sort order within that range isn't globally maintained across different values of the earlier column.

**Common pitfalls:** assuming any composite-index column order serves any query on those columns (only leading-prefix matches do); expecting a leading-wildcard LIKE to use a B-tree; random UUID primary keys causing split churn and bloated indexes; over-wide composite indexes shrinking fanout and inflating tree height; assuming index height scales linearly with row count (it's logarithmic); ignoring the cumulative write-maintenance cost of many indexes on one table.

**Prove it:** Draw a small B+tree (3–4 leaves), hand-simulate an insert that causes a leaf split and a range scan across the leaf level narrating the page reads, and write two sentences on why a composite index obeys the leftmost-prefix rule.

---

## Level 4 — The LSM-Tree and the Write/Read Tradeoff

**Capability:** You can explain the LSM-tree as the deliberate inverse of the B-tree's tradeoff, and reason about engine choice as "which amplification can this workload afford," not "which engine is faster."

**Concepts in this cluster:** memtable + WAL write path; SSTables and immutability; compaction (size-tiered vs leveled); the three amplifications (write, read, space); bloom filters; tombstones; when LSM suits a workload vs hurts it.

**Teaching**

Contrast a busy warehouse dock (pallets stacked roughly sorted, reorganized later by a night crew) with the B-tree librarian who files every card immediately in its correct drawer. The dock is the LSM-tree; the librarian is the B-tree. The dock is faster to receive; the filing cabinet is faster to retrieve a single card — and the dock's hidden cost is the night crew.

On write, an LSM engine appends the change to a **write-ahead log** (sequential, cheap, crash-safety only) and inserts it into an in-memory sorted **memtable** (a skip list or balanced tree). No reads, no page splits, no pointer updates — just one sequential append and one in-memory insert. When the memtable hits a size threshold, it's marked immutable, a fresh memtable takes over, and a background thread flushes the old one to disk as an **SSTable** (Sorted String Table) — an immutable, sorted file. Updates and deletes never modify existing files; an update is a newer-versioned entry, and a delete is a **tombstone** marker. The same logical key can therefore exist in the memtable and in several SSTables simultaneously; the newest wins.

**Compaction** is the background process that merges SSTables, discards superseded versions and satisfied tombstones, and produces fewer, cleaner files. Two families: **size-tiered** (merge similarly-sized files when enough accumulate — cheap writes, higher space amplification) and **leveled** (discrete non-overlapping levels L0, L1, L2… — cheaper, more predictable reads, higher write amplification as data cascades through levels). Neither is objectively better; they optimize for different amplification budgets.

This gives you the **three amplifications**, the core vocabulary of LSM tuning: **write amplification** (ratio of physical bytes written to logical bytes the app sent — compaction rewrites data multiple times over its life); **read amplification** (how many files a point lookup must check — worst case, every SSTable level); **space amplification** (ratio of disk bytes to live logical bytes — superseded versions and tombstones inflate this until compaction runs). You can optimize for any two; the third suffers.

**Bloom filters** attack read amplification for point lookups: a compact probabilistic structure per SSTable that answers "definitely not here" with zero false negatives (rare false positives cost a wasted file read). Crucially, bloom filters do **not** help range scans — a range query must touch every SSTable whose key range could overlap, regardless of filters, which is why LSM engines are weaker for range-heavy workloads than for point lookups.

LSM shines for write-heavy ingest, time-series/append-only patterns (monotonic keys keep hot data in small recent files), and workloads where write throughput matters more than read tail latency. It hurts for range-heavy reads, low point-lookup tail-latency SLAs, and read-heavy-rarely-written data (where the ongoing compaction tax is pure waste with no offsetting benefit).

The reframe that matters: it's not "is LSM faster," it's "which amplification can this workload afford." B-tree pays organization cost at write time (splits); LSM pays a small cost now plus a deferred sort-and-merge cost later (compaction), with reads paying an ongoing cost proportional to how un-compacted the data currently is.

**Common pitfalls:** choosing LSM purely because "writes are faster" without checking the read pattern (range scans suffer); ignoring compaction I/O in capacity planning (it competes for I/O bandwidth just like foreground queries); assuming bloom filters help range scans (they don't); forgetting tombstones occupy space and slow reads until compaction runs; treating write throughput as free (the hot path is cheap, but compaction has a throughput ceiling — exceed it and SSTables pile up); assuming all "LSM-backed" systems behave identically (compaction strategy, filter config, and level sizing vary enormously by implementation).

**Prove it:** Write a one-page comparison tracing the same workload (heavy inserts + point lookups) through a B-tree and an LSM-tree, naming where each pays its cost (page splits vs compaction; single-tree lookup vs multi-SSTable read + bloom filter), and state which you'd choose and why.

---

## Level 5 — Reading the Query Plan

**Capability:** You can read an EXPLAIN tree leaves-inward, narrate each node, and diagnose a slow query by comparing estimated vs actual row counts rather than guessing at the SQL.

**Concepts in this cluster:** cost-based optimizer; plan tree read leaves-inward; scan node types (sequential, index, index-only, bitmap); join strategies (nested loop, hash, merge); sorts/aggregates/limits; estimated vs actual rows as the key diagnostic; cost units are relative, not time; why the planner correctly ignores an index.

**Teaching**

SQL describes *what* you want; the **query planner/optimizer** decides *how* to get it — enumerating candidate physical plans (different scan methods, join orders, join algorithms), estimating each one's cost from table statistics, and picking the cheapest. EXPLAIN shows you the chosen plan. The planner isn't dumb when it's wrong — it's working from imperfect information (level 6 covers exactly where that information comes from).

Read the plan tree from the **leaves inward**: leaf nodes produce raw rows from storage; each parent consumes its children's output and transforms it; the root is the final result. This matches the actual execution order.

Scan node types: **sequential scan** reads every page in storage order — cheap per-page, right choice when a large fraction of rows match (or no index exists) because it avoids scattered random fetches. **Index scan** walks the index then fetches each matching row from the heap — one random I/O per fetch, so it wins only when few rows match. **Index-only scan** answers entirely from the index because it covers every needed column — no heap touch at all. **Bitmap scan** (some engines) is a middle ground: scan the index to build an in-memory bitmap of matching heap pages, then fetch those pages in storage order — batches random access into something closer to sequential, useful for moderate-selectivity predicates.

Join strategies: **nested loop** probes the inner input once per outer row — cheap when the outer input is small or the inner has a usable index, catastrophic if both sides are large and unindexed. **Hash join** builds an in-memory hash table on the smaller ("build") side and streams the larger side through it — good for large unsorted inputs, but the build side must fit in working memory or it spills to disk. **Merge join** zippers two already-sorted inputs in one linear pass — very efficient, but requires that sortedness to already exist (from an index or a prior sort), or you're paying for the sort just to enable the merge.

**Sort** nodes are O(N log N) and need the whole input in memory or they spill; **aggregate** nodes are either sort-based or hash-based; **limit** nodes can let the planner push work downward (top-N sort, or favoring nested loop's immediate-row-emission over hash join's build-then-emit).

The single most valuable habit: compare **estimated vs actual row counts** at every node (only available from an executing EXPLAIN variant — EXPLAIN ANALYZE in PostgreSQL/MySQL). A node estimating 100 rows that produces 100,000 means every decision above it in the tree was made on a false premise — a join strategy cheap at 100 rows can be catastrophic at 100,000. The *magnitude* of the estimate-vs-actual gap matters more than the raw cost number, because a wrong estimate means the whole plan shape may be wrong, not just slow.

**Cost units are relative, not time** — dimensionless numbers calibrated to "cost of one sequential page read," useful only as ratios between candidate plans or between nodes, never as milliseconds. What you can usefully read: the root's total cost (planner's overall expense estimate), the proportion of cost at each node (where work concentrates — find the dominant node before optimizing anything), and startup-cost-vs-total-cost gaps (latency profile — hash join has high startup, low increment; nested loop is the reverse).

Why the planner correctly "ignores" an index: for a low-selectivity predicate (keeps a large fraction of rows), a sequential scan's cheap linear I/O beats an index scan's many scattered random heap fetches. The crossover point (roughly 5–20% of rows, engine- and hardware-dependent) is exactly what selectivity (level 6) determines. If estimated and actual rows are close and the planner still chose a scan, trust it — the fix is elsewhere.

**Common pitfalls:** reading cost as milliseconds (it has no time dimension — use actual EXPLAIN ANALYZE timing instead); assuming an unused index proves the planner is broken (check selectivity first); optimizing a node that's a small fraction of total cost; ignoring the estimate-vs-actual gap and jumping straight to index/query changes; running plan-only EXPLAIN instead of the executing variant (you need actual counts to diagnose); micro-tuning before checking whether statistics are simply stale.

**Prove it:** Take one slow query, capture its plan with actual row counts, identify the single most expensive node and the largest estimate-vs-actual mismatch, and write a one-paragraph diagnosis naming the node, the likely cause, and the lever you'd pull.

---

## Level 6 — Statistics, Selectivity, and Cardinality

**Capability:** You can explain where the planner's row estimates come from, and diagnose the classic correlated-columns failure that produces catastrophically wrong cardinality.

**Concepts in this cluster:** statistics gathered periodically (analyze); histograms, most-common-values, n-distinct; selectivity and cardinality; how composite-index ordering connects to selectivity; the independence assumption and correlated-column failures; fixes (refresh, extended statistics, rewrite); stale statistics and plan flips; parameter-sensitive plans and data skew.

**Teaching**

The planner is like a GPS navigator working from a months-old map: its routing logic is sound, but every estimate depends on **statistics** gathered periodically (an ANALYZE / UPDATE STATISTICS step), not measured live. Between runs, the map is frozen even as the underlying data moves.

Statistics store roughly four things per column: **row count** (baseline for every selectivity-to-cardinality conversion); a **histogram** (bucketed value-distribution summary, used to estimate what fraction of rows a range predicate keeps); **most-common values / MCV** (explicit frequency list for the most frequent values, so skewed distributions get accurate treatment instead of being smeared across histogram buckets); and **n-distinct** (estimated distinct value count, central to join and GROUP BY cardinality estimation).

**Selectivity** is the fraction of rows a predicate is estimated to keep (0 to 1 — lower means more selective, i.e., filters out more). It drives two critical decisions: index scan vs full scan (high selectivity favors the index; low selectivity favors the scan, with the crossover usually 5–20% of rows), and join order/strategy (a wrongly-estimated small cardinality on one side of a join can drive the planner into a nested loop that then chokes on unexpectedly large actual row counts). **Cardinality** is the estimated row count flowing out of any plan node — computed as `total_rows × selectivity` for a simple scan, and compounding through joins. This is also *why* high-selectivity columns belong first in a composite index: a highly selective leading column narrows the index scan to very few pages before any secondary filtering even begins.

The classic, systematic failure is the **independence assumption**: when a WHERE clause has multiple predicates, the planner multiplies their selectivities by default, assuming they're statistically unrelated. For genuinely correlated columns — city and postal code, country and state, product category and subcategory — this assumption is false, and multiplying selectivities under-estimates cardinality by orders of magnitude (a worked example: 0.03 × 0.0001 might estimate 30 rows on a 10M-row table when the true joint match is 800 — a 27x under-estimate). That under-estimate can drive the planner into a nested loop expecting 30 probes that actually runs 800, or starve a hash join's memory budget, forcing a spill. This failure is predictable and everywhere real data has hierarchical or functionally-dependent columns.

Fixes follow directly from the cause: **refresh statistics** first (verify they're not simply stale after a bulk load — a common and cheap first check); **create extended/multi-column statistics** (`CREATE STATISTICS ... ON col_a, col_b`, then re-ANALYZE) so the planner captures the joint distribution and stops multiplying blindly — this is the direct fix for genuine correlation; **rewrite the predicate** to drop a redundant correlated condition; or, as a last resort, an engine-specific hint (a workaround, not a root-cause fix, and it goes stale if the data distribution shifts).

**Stale statistics and plan flips**: a query that's been fast for months can suddenly slow down overnight with no code change, because the underlying data distribution shifted (bulk load, archival delete, seasonal spike) and the planner's frozen statistics now suggest a different — wrong — plan. The diagnostic signature is always the same: a large estimate-vs-actual divergence in EXPLAIN ANALYZE.

**Parameter-sensitive plans / data skew**: a single compiled plan for a parameterized query can be right for one parameter value and badly wrong for another when the column is heavily skewed (e.g., `status = 'active'` matching 80% of rows vs `status = 'cancelled'` matching 0.1%) — no single plan is optimal across that whole distribution, and different engines handle this with varying sophistication (generic estimates, re-optimization triggers, or parameter-specific plans).

**Common pitfalls:** never refreshing statistics after bulk loads (bake ANALYZE into ETL pipelines); assuming predicate independence across obviously correlated columns; trusting plan stability blindly after a data-distribution shift; over-indexing instead of fixing the underlying bad estimate; ignoring skew in parameterized queries that are fast in testing but slow for specific production values; assuming statistics reflect a full scan rather than a bounded sample (rare values and precise histogram boundaries can be under-represented at the default sample size).

**Prove it:** Construct a query whose plan is driven by a bad cardinality estimate from correlated columns, demonstrate the wrong estimate, then fix it via refreshed or extended statistics and show the estimate and plan change, with a short note on the selectivity math that misled the planner.

---

## Level 7 — The Write-Ahead Log and Durability

**Capability:** You can explain WAL from first principles, reason precisely about the durability spectrum, and name every place a "durable" write can quietly leak.

**Concepts in this cluster:** the WAL rule; sequential vs random write cost; LSNs; crash recovery (redo/undo, checkpoints as the recovery-time dial); the durability spectrum (synchronous / group / async commit); where durability leaks (OS page cache, disk write cache, virtualization, filesystems); WAL's relationship to the LSM memtable; replication vs durability.

**Teaching**

Picture a ship's navigator: every course change is logged and sealed in a waterproof chest *before* the helm actually turns — if the ship wrecks, a salvage crew can replay the log to reconstruct exactly what happened, even though the ship's actual position was never recorded anywhere durable. The **WAL rule** is this exact discipline: before a transaction's commit is acknowledged, its log records must be appended to a sequential **write-ahead log** and flushed (`fsync`) to durable storage. The data pages themselves can then be written lazily, later, in the background, in whatever order is convenient.

This is transformative because of the sequential-vs-random cost asymmetry: without WAL, committing a transaction touching many scattered pages would mean many random writes at commit time. WAL collapses all of that into one sequential append — the log never seeks backward. Data pages get flushed later in bulk, in background, in an order optimized for sequential I/O — turning the worst-case write pattern (many small random writes, right now) into a best-case one (few large sequential writes, whenever convenient).

Every WAL record carries a monotonically increasing **LSN (log sequence number)** — the database's internal clock. Every dirty buffer-pool page tracks the LSN of its most recent modifying record; this bookkeeping is what makes recovery possible and what old log segments can be safely truncated once a checkpoint confirms.

**Crash recovery** doesn't trust the data files as-is. It finds the most recent **checkpoint** (a WAL record certifying "all dirty pages through LSN X are flushed"), then **redoes** — replays every logged change forward from that point, safely idempotent even for already-current pages — then **undoes** — rolls back any transaction that was still in-flight at crash time, using the before-images stored in the log. (This redo-then-undo structure is the ARIES algorithm.) If a transaction's commit was acknowledged without its log actually being flushed, recovery has no record of it and it's permanently lost — not a recovery failure, but the direct consequence of whatever durability mode was chosen.

**Checkpoints** are the recovery-time dial: without them, recovery would replay the WAL from the beginning of time. Frequent checkpoints bound recovery time but create I/O spikes (a burst of dirty-page flushing competing with live queries); infrequent checkpoints smooth I/O but grow worst-case recovery time. Most engines spread checkpoint work continuously rather than stopping the world.

The **durability spectrum** is a dial, not a binary. **Synchronous commit**: append, fsync, wait, then acknowledge — zero data loss, highest per-transaction latency (an fsync is typically milliseconds). **Group commit**: batch several concurrent transactions' log records into one fsync before acknowledging any — amortizes the fsync cost across transactions with *no* loosening of the durability guarantee, and is the standard high-throughput OLTP strategy. **Asynchronous commit**: acknowledge immediately, flush later on a timer — near-memory-write latency, but a defined **data-loss window** equal to the flush interval if the machine dies before that flush.

Where durability actually leaks, layer by layer: the **OS page cache** buffers a `write()` call in volatile kernel memory — `fsync` is what forces it through, and without an explicit fsync a "successful" write is not durable. The **disk write cache** — a volatile buffer inside the storage device itself — can acknowledge a write as complete before it's actually on stable media (the "lying drive" problem); production storage needs write caches disabled or battery-backed. **Virtualized/cloud storage** adds another hop whose guarantees you must verify from the provider's documentation, not assume. **Filesystem** mount options (e.g., `nobarrier`) can silently disable the write-barrier semantics fsync relies on. The conclusion: "I call fsync" is necessary but not sufficient — the whole chain has to hold.

This is also where the LSM-tree's memtable (level 4) clicks into place: a memtable alone is volatile and would lose data on crash, so LSM engines maintain their own WAL exactly like B-tree engines do — append to WAL, then apply to memtable, flush acknowledged only after the WAL fsync.

Finally: **replication is not a substitute for durability**. Synchronous replication extends the durability boundary across machines (commit waits for a replica ack) at the cost of network round-trip latency. Asynchronous replication offers no durability guarantee beyond local storage — if the primary crashes before shipping a change, that change is lost even with a perfectly fsync'd local WAL. "We have a replica" is not "we have zero data loss."

**Common pitfalls:** assuming a successful commit return means durable when async commit is enabled (test with an actual crash, not a clean shutdown); ignoring the disk write cache / lying-drive problem; never checkpointing (unbounded recovery time); checkpointing too aggressively (I/O spikes hurting p99 latency); confusing the crash-recovery WAL with a separate replication/binary log; treating asynchronous replication as a durability guarantee.

**Prove it:** Write a one-page durability brief diagramming a committed change from WAL append → fsync → lazy data-page write → checkpoint, and state which commit mode you'd choose, the data-loss window it accepts, and the latency it buys.

---

## Level 8 — MVCC and How Isolation Is Implemented

**Capability:** You can explain MVCC as the mechanism behind non-blocking concurrency, map every SQL isolation level to the specific anomaly it prevents, and reason precisely about write skew — the one anomaly only serializable isolation stops.

**Concepts in this cluster:** row versions and the version lifecycle; snapshots and visibility; isolation levels as snapshot policies; the four anomalies (dirty read, non-repeatable read, phantom, write skew); serialization failures as a retry protocol; version garbage collection cost; explicit locks (FOR UPDATE) coexisting with MVCC.

**Teaching**

Picture a shared document where every edit creates an entirely new dated revision rather than overwriting the old one — anyone reading gets the coherent revision that existed when they opened it, never a half-written intermediate state, and old revisions get pruned only once nobody's still reading them. That's **MVCC**: a write never overwrites a row in place — it creates a new **row version** tagged with the creating transaction's ID, while the old version (tagged as superseded) lingers for any reader still entitled to see it. Because readers only ever look at already-committed old versions, readers never block writers and writers never block readers — locking is reserved for the narrower job of stopping two writers touching the same row simultaneously.

A **snapshot** is a transaction's answer to "which committed versions are visible to me?" — computed from which transaction IDs were in-flight (and the highest ID issued) at snapshot time. A version is visible only if its creating transaction committed before the snapshot was taken and no other committed-before-snapshot transaction has superseded it.

**Isolation levels are policies over how fresh and how long-lived that snapshot is.** **Read committed** — cheapest, most common default — refreshes the snapshot at the start of *each statement*, so a transaction's two SELECTs a second apart can see different data. It prevents dirty reads but allows non-repeatable reads. **Repeatable read / snapshot isolation** takes one snapshot for the *whole transaction* — every query sees the same consistent point-in-time view — preventing dirty reads and non-repeatable reads, and (in most engines) phantoms too, but not write skew. **Serializable** — the strictest level — adds real conflict detection on top (serializable snapshot isolation or predicate locking), aborting one of two conflicting transactions rather than letting both commit; it's the only level that prevents write skew.

Walk the four anomalies concretely. **Dirty read**: reading another transaction's uncommitted write — MVCC prevents this at every level above read-uncommitted, since a snapshot only ever contains committed versions. **Non-repeatable read**: re-reading the same row within a transaction and getting a different value because another transaction committed a change in between — read committed permits this (it refreshes per statement); repeatable read and up prevent it. **Phantom**: re-running the same range query and seeing new rows that another transaction inserted and committed in between — snapshot isolation's frozen snapshot naturally prevents this in most implementations. **Write skew** is the subtle one and the reason serializable exists: two transactions each read an overlapping set (e.g., "how many doctors are on call?"), each independently concludes it's safe to act, and each writes to a *disjoint* part of that set (their own row) — neither write conflicts at the row level, both commit, and the combined result (zero doctors on call) violates an invariant neither transaction alone would have permitted. Snapshot isolation cannot see this because it only checks for row-level conflicts; only serializable's cross-transaction dependency detection catches it.

**Serialization failures are a protocol, not a bug.** When serializable detects a would-be-non-serializable outcome, it aborts one transaction with a specific error (PostgreSQL: SQLSTATE 40001). The correct — expected — response is an application-side retry from the start of the transaction, ideally with exponential backoff and a retry cap. Treat repeated failures as a contention signal to investigate, not evidence the database misbehaved; treat their total absence under a serializable workload as a sign the isolation level may not be doing anything (very low contention, or you're accidentally running at a lower level).

**Version cleanup is the hidden, growing cost.** Old versions occupy page space; sequential scans must examine and skip dead versions even though they can't return them; bloated pages consume more buffer-pool RAM for the same live data (connecting straight to level 9). The engine's cleanup process (PostgreSQL: VACUUM/autovacuum; InnoDB: the purge thread on the undo log; SQL Server: version-store cleanup) can only reclaim a version once *no* active transaction's snapshot still needs it — which means the single oldest active transaction in the whole database sets the horizon. A forgotten long-running transaction (a report, an idle connection) can stall cleanup indefinitely, silently accumulating "garbage" that later shows up as mysterious scan slowdowns.

Explicit row locks (`SELECT ... FOR UPDATE`) coexist with MVCC for exactly the case where you need to serialize a read-then-write decision (read a balance, compute a new one, write it back) without paying for full serializable isolation everywhere.

**Common pitfalls:** assuming repeatable read prevents write skew (it doesn't — only serializable does; audit every "read an aggregate, then write based on it" pattern); treating serialization failures as bugs instead of building a retry loop; ignoring version-cleanup bloat until it's a crisis (monitor dead-tuple counts / history-list-length as first-class metrics); holding transactions open far longer than necessary (commit early and often; run long reports on a replica); assuming higher isolation is free (abort/retry overhead under contention is real — choose the lowest level that actually protects your invariants); confusing "snapshot isolation" with true serializability (they are not the same thing, regardless of what an engine's docs happen to label them).

**Prove it:** Build a two-transaction scenario that exhibits write skew under snapshot isolation, show that serializable isolation detects and aborts one transaction, write the application-side retry loop, and note which engine mechanism reclaims the old row versions afterward.

---

## Level 9 — The Buffer Pool and Memory Hierarchy

**Capability:** You can read hit-ratio and I/O statistics to determine whether a workload is memory-bound or I/O-bound, and reason through the WAL ordering rule that couples the buffer pool to the write-ahead log.

**Concepts in this cluster:** buffer pool as managed cache; eviction and LRU-family policies; hit ratio and the memory-bound/I/O-bound divide; how every prior level converges here; the WAL ordering rule; checkpoints' interaction with the pool; working memory for sorts/hashes and spill-to-disk; connection memory pressure previewed; diagnosing a thrashing pool.

**Teaching**

Picture a chef with a small countertop (finite RAM) backed by a vast pantry (disk). Ingredients already on the counter are instant to grab; anything else is a pantry trip — thousands of times slower. The **buffer pool** (page cache) is that countertop: a configured region of RAM the engine controls directly (`shared_buffers` in PostgreSQL, `innodb_buffer_pool_size` in InnoDB), holding every page recently touched. It's the *authoritative* copy of any page currently being modified — the on-disk version lags until flushed.

Pages are found via an in-memory lookup table mapping (file, block) to a RAM slot. On a hit, return the in-memory copy in microseconds. On a miss, evict something (flushing it first if dirty) and read from disk. **Eviction** follows an LRU-family policy — pure least-recently-used, or real-world approximations (PostgreSQL's clock-sweep, InnoDB's young/old sublist split that resists "scan pollution" from a single large scan flushing all hot pages at once).

The **hit ratio** — fraction of page requests served from the pool without touching disk — is the single most diagnostic number in the whole system. Near 99%+: the workload is **memory-bound** (CPU/RAM-limited, fast, the good regime). Dropping into the 80s or below: **I/O-bound** — disk latency now dominates, and no query rewrite or index tweak changes that arithmetic if the real problem is that the working set exceeds the pool size. Distinguishing "I/O-bound because of a genuinely oversized working set" from "I/O-bound because of an avoidable full scan or missing index" is the actual diagnostic skill.

This level is where the whole ladder converges. Level 1's pages are what's cached here. Levels 2–4's indexes determine how many pages a query touches — a five-page index lookup stays warm easily; a fifty-thousand-page full scan evicts everything else (scan pollution). Levels 5–6's planner decisions are partly bets about I/O cost, and a bad cardinality estimate means more pages get touched than expected, adding eviction pressure. Level 7's WAL interacts through a rule with its own name.

**The WAL ordering rule**: a dirty page cannot be written to its data file until the WAL record describing that modification is already durable on disk — no exceptions. The reason is crash-recovery integrity: if a dirty page reached disk before its log record, and the machine crashed, the data file would contain a change recovery has no way to know about or undo. Each dirty page tracks the LSN of its last modification; before evicting a dirty page, the engine must confirm the WAL has been flushed at least to that LSN — flushing the WAL first if not. This is why a sudden memory crunch forcing many evictions can trigger WAL write spikes that look, at first glance, unrelated to any specific query.

**Checkpoints** bound recovery time by periodically flushing all dirty pages and recording the flush point in the WAL — but this flush is itself I/O-intensive, and on a busy write-heavy system it produces latency spikes invisible in any single query's EXPLAIN output. A classic misdiagnosis: a query looks efficient in isolation, yet its latency is actually checkpoint I/O washing over the shared disk subsystem — the fix is checkpoint tuning (spreading the flush over a longer window), not query optimization.

Beyond the buffer pool, a separate **working memory** budget (`work_mem` in PostgreSQL, sort/join buffer sizes elsewhere) is allocated per sort or hash operation. Within budget, the operation runs entirely in RAM. Exceed it and the operation **spills to disk** — writing and re-merging intermediate sorted runs or hash partitions, an order of magnitude slower, and invisible in a plan's basic cost estimate (visible only in "Sort Method: external merge," temp-file-write counters, or similar signals). Spills also contend for the same disk I/O bandwidth the buffer pool needs, indirectly degrading hit ratio elsewhere.

Each **connection** consumes memory beyond its share of working memory — stack space, per-connection caches, authentication state — so connection count directly competes with the buffer pool for the same finite RAM (this is the bridge to level 10: many systems are RAM-constrained by connection count, not by data volume).

**Diagnosing a thrashing pool**: watch for a collapsing hit ratio under load, eviction-rate spikes correlating with disk read I/O, checkpoint-driven write spikes correlating with latency across all query types (not one specific query), elevated temp-file/spill activity, and confirm with OS-level disk utilization. The root cause is usually one of: working set genuinely exceeds pool size (fix: more RAM, better indexes, archiving); scan pollution from a large scan (fix: smarter eviction, a covering index, off-peak scheduling); checkpoint-driven write pressure (fix: checkpoint tuning); spill from insufficient working memory (fix: raise the budget carefully, or shrink the operation's input); or connection count crowding the pool (fix: pooling — level 10).

**Common pitfalls:** sizing the buffer pool to nearly all available RAM (starves working memory and connection overhead — leave real headroom); ignoring spill-to-disk because the plan "looks fine" at the cost-number level (always request buffer/temp-file detail in EXPLAIN); assuming more RAM fixes what's actually a missing-index problem (a full scan of a huge table evicts hot pages regardless of pool size until the scan itself is eliminated); reading hit ratio during cold-start warmup (meaningless — measure at steady state); blaming individual queries for checkpoint-driven cross-the-board latency spikes; forgetting the OS page cache can be double-caching underneath the buffer pool depending on the engine's I/O path.

**Prove it:** Read the cache-hit and I/O statistics for a real or seeded workload, state whether it's memory-bound or I/O-bound and why, identify one operation that is (or would be) spilling to disk, and write two sentences on how the WAL ordering rule constrains when its dirty pages can be flushed.

---

## Level 10 — Connection Pooling and Production Data-Tier Architecture

**Capability:** You can design a connection-pooling layer with an explicit tradeoff, and synthesize every prior layer to make defensible schema/index/topology decisions and diagnose incidents that cross layers simultaneously.

**Concepts in this cluster:** why connections are expensive; the pooler as multiplexer; session vs transaction pooling and what each breaks; read replicas and replication lag; synthesizing the whole stack; the cross-layer incident walk.

**Teaching**

A restaurant with twelve burners and a policy of "every diner gets a personal waiter who stands there all night, whether ordering or not" seats at most twelve parties before the thirteenth waits — even though most waiters are idle most of the time. A **connection** to the database is exactly this expensive: the server typically spawns a dedicated backend process or thread per connection, with its own memory (working memory, catalog caches, plan caches), its own OS-level resources (file descriptors, scheduler slots), and its own cached session state (prepared statements, session variables). Connection *count*, independent of activity, is one of the most common things that topples a production database — a database at its connection ceiling refuses new connections even if every existing one is idle.

A **connection pooler** sits between application servers and the database, letting many cheap client-side connections multiplex onto a much smaller set of real server connections. Pool size should track the database's actual useful concurrency (roughly proportional to CPU cores for CPU-bound work, a bit higher for I/O-wait), not the raw max-connections ceiling — a pool of 20–30 real connections often outperforms 200 fighting over the same scheduler slots.

The pooling-mode choice is a real, breakable tradeoff. **Session pooling** holds a server connection for a client's entire session — safe (all session state persists) but limits multiplexing, since idle clients still occupy a connection. **Transaction pooling** lends a server connection only for one transaction's duration, then returns it immediately — vastly higher multiplexing, but it breaks anything that assumes a stable session across transaction boundaries: **prepared statements** (the cached plan from a `PREPARE` in one transaction is invisible on the next physical connection), **session variables** (`SET` commands and search paths reset between transactions unless the pooler runs an explicit reset script), and **advisory locks** (explicitly session-scoped — transaction pooling silently releases them at transaction end, which is a correctness bug, not just a performance surprise, if the application relies on them for distributed coordination). The practical rule: start with transaction pooling for concurrency, then audit for these three anti-patterns and fall back to session pooling only where genuinely needed.

**Read replicas** stream a change feed from the primary (typically WAL-derived) and serve read traffic, freeing the primary's I/O and buffer-pool capacity for writes. The invariant to hold onto: replicas are not strongly consistent — there is always **replication lag**, typically sub-second under async replication but never zero and capable of growing under load. Synchronous replication (primary waits for replica ack before acknowledging the client) closes the data-loss window at the cost of write latency; asynchronous is the common default, trading a small consistency window for speed. A write followed immediately by a read routed to a lagging replica can return stale or missing data — the routing rule (which reads must hit the primary) has to be explicit, not a blanket "reads go to replicas."

**Synthesizing the whole stack** is the actual master-level skill — holding all nine prior levels in mind simultaneously and letting them constrain each other in one architecture decision. Storage engine choice (levels 3–4): write-heavy + read-latency-tolerant favors LSM, accepting write/read amplification for sequential-write throughput; read-heavy + infrequent writes favors B-tree. Index design (levels 2–3, 6): every index is a write multiplier — name the query it serves, its rough selectivity, and its write cost, and drop any that don't earn their keep. Durability mode (level 7): name the WAL flush setting and its data-loss window explicitly — a financial ledger and a replayable ingestion pipeline belong at opposite ends of the dial. Buffer pool sizing (level 9): the hot working set should fit, and connection count directly competes with the pool for the same RAM. MVCC and version GC (level 8): a long-running transaction pins old versions, which bloats the heap, which shrinks effective buffer-pool capacity, which is the seed of the canonical cross-layer incident.

**The cross-layer incident, walked in both directions.** Forward: a 40-minute analytics transaction holds an MVCC snapshot from its start (level 8) → version GC can't reclaim anything newer than that horizon → dead row versions accumulate in a frequently-updated table, bloating its heap (levels 1/8) → the buffer pool, sized for the old working set, now can't hold the enlarged one, and hit ratio collapses (level 9) → statistics gathered before the bloat now under- or over-estimate page/row counts, so the planner picks worse plans and estimated-vs-actual gaps widen (levels 5–6) → slower queries hold connections longer → the pooler's queue grows, timeouts trigger retries, retries multiply demand, and if the pool ceiling is too close to the database's hard limit, new connections are refused outright (level 10) — surfacing to users as opaque "database unavailable" errors even though every individual query is technically correct. Backward, diagnosing from the alert: connection timeouts and high queue depth → check whether connections are mostly waiting, not executing (they are) → check EXPLAIN for estimate-vs-actual divergence on a hot table (present) → check that table's heap size (grown) → check autovacuum/purge status (blocked) → check for long-running transactions (found: the analytics job). The fix operates at multiple layers at once: kill or re-architect the long transaction into shorter chunks, force a statistics refresh after cleanup runs, and tune the pool ceiling so a degraded database doesn't spiral into a retry storm.

**Common pitfalls:** no pooler at all, so connection count scales linearly with app-server count straight into the database's wall; enabling transaction pooling without auditing for prepared-statement/session-variable/advisory-lock dependencies; sizing the pool to match max-connections instead of the database's real useful concurrency; treating read replicas as strongly consistent (post-write reads that need freshness must route to the primary, explicitly); choosing an engine or index set without naming the amplification tradeoff out loud; diagnosing incidents one layer at a time instead of walking the full chain (the fix that "worked" often just delays recurrence in a different form).

**Prove it:** Design and defend the data tier for a high-read, high-write service in a one-page architecture note: the pooling layer and mode (with what it breaks), index/storage-engine choices justified from amplification tradeoffs, a durability mode with its data-loss window, and a walked-through example incident spanning at least three internal layers.

---

## Glossary

- **Advisory lock** — an application-level lock tied to a database session; transaction-mode pooling silently releases it between transactions, which can break code that relies on it.
- **Analyze (statistics gathering)** — the operation that samples a table and refreshes catalog statistics; without it, the planner works from stale data.
- **B-tree / B+tree** — the default balanced, sorted index family; in the B+tree variant, all keys and pointers live in linked leaf nodes, making range scans cheap.
- **Balanced tree** — every root-to-leaf path is the same length, so every lookup costs the same number of page reads.
- **Bloom filter** — a probabilistic per-SSTable structure answering "definitely not here" with no false negatives, cutting LSM read amplification for point lookups (not range scans).
- **Buffer pool / page cache** — the engine's in-memory region caching hot pages; the authoritative copy of any page currently being modified.
- **Cardinality** — the estimated row count flowing out of a plan node.
- **Checkpoint** — a periodic flush of all dirty pages plus a WAL marker, bounding how much log crash recovery must replay.
- **Clustered / primary index** — an index whose leaves *are* the table, physically ordered by key.
- **Commit modes (synchronous / group / async)** — points on the durability-vs-latency spectrum; synchronous has zero loss window, group commit amortizes fsync across concurrent transactions with no loss window, async trades a defined loss window for lower latency.
- **Composite index** — a multi-column index sorted by the first column, then the second within ties, and so on; governed by the leftmost-prefix rule.
- **Connection** — a client session, typically backed by a dedicated server process/thread with its own memory and cached session state; expensive to hold open.
- **Connection pool** — a layer multiplexing many client connections onto a smaller set of real server connections.
- **Cost units** — the planner's dimensionless, relative cost numbers; meaningful only as ratios, never as time.
- **Cost-based optimization** — choosing the cheapest estimated plan among candidates, using statistics.
- **Covering index / index-only scan** — an index holding every column a query needs, letting the engine skip the table entirely.
- **Crash recovery** — replaying the WAL forward from the last checkpoint (redo) then rolling back uncommitted transactions (undo).
- **Cross-layer incident** — a failure whose root cause chains through multiple internal layers (e.g., a long transaction → version bloat → hit-ratio collapse → bad plans → connection storm).
- **Data skew** — uneven value distribution that makes a single selectivity estimate wrong for specific parameter values.
- **Data-loss window** — the span of recently committed work that could be lost under a relaxed durability mode.
- **Dirty page** — a modified page in the buffer pool not yet flushed to its data file.
- **Dirty read** — reading another transaction's uncommitted write; prevented by read committed and above.
- **Disk write cache** — a volatile buffer inside the storage device that can falsely acknowledge a write as durable.
- **Durability** — the guarantee a committed transaction survives a crash; a spectrum, not a binary.
- **Estimated vs actual rows** — the planner's predicted vs the executor's actual row count at a node; a large gap signals a bad statistical model.
- **Eviction** — removing a page from the buffer pool under memory pressure, per an LRU-like policy.
- **Extended / multi-column statistics** — catalog entries capturing joint column distributions, fixing the independence-assumption failure for correlated columns.
- **Fanout** — the number of child pointers per B-tree internal node; high fanout keeps the tree shallow.
- **fsync** — the system call forcing OS-buffered writes through to durable storage.
- **Full scan (sequential scan)** — reading every page of a table; cost proportional to table size regardless of match count.
- **Hash join** — build a hash table on the smaller input, probe with the larger; good for large unsorted inputs; spills if the build side exceeds working memory.
- **Histogram** — a bucketed per-column value-distribution summary used to estimate range-predicate selectivity.
- **Hit ratio** — fraction of page requests served from the buffer pool without disk I/O; the key memory-bound/I/O-bound signal.
- **Independence assumption** — the planner's default (often wrong) assumption that predicates on different columns are uncorrelated, multiplying their selectivities.
- **Index** — a separate sorted structure holding column copies plus a pointer back to the row, letting the engine skip a full scan.
- **Index scan** — walk an index, then fetch each matching row from the heap; each fetch may be random I/O.
- **Internal / leaf node** — B-tree routing nodes (no data) vs leaf nodes (hold the actual keys and pointers, linked in order).
- **Isolation level** — a policy on which concurrency anomalies a transaction may observe: read committed, repeatable read/snapshot isolation, serializable.
- **Leftmost-prefix rule** — a composite index serves a query only if the query constrains a leading prefix of its columns, in order.
- **Lookup** — using an index to navigate directly to matching pages, cost proportional to tree height plus matches, not table size.
- **LRU** — least-recently-used, the classic buffer-pool eviction heuristic (usually approximated).
- **LSM-tree** — a write-optimized index family: memtable → immutable SSTables → background compaction.
- **Memtable** — the in-memory sorted buffer where LSM writes land first, backed by a WAL for durability.
- **Merge join** — merge two already-sorted inputs in one linear pass; efficient only when both sides are pre-sorted.
- **Memory-bound vs I/O-bound** — whether a workload's limiting resource is CPU/RAM (hit ratio high) or disk (hit ratio low, working set exceeds pool).
- **Most-common values (MCV)** — a stored list of a column's most frequent values and their frequencies, for accurate skewed-distribution estimates.
- **MVCC** — writes create new row versions instead of overwriting; readers see a consistent snapshot; readers and writers never block each other.
- **N-distinct** — the estimated number of distinct values in a column, used in join and GROUP BY cardinality estimation.
- **Nested loop join** — probe the inner input once per outer row; cheap for small/indexed inner inputs, expensive otherwise.
- **Non-repeatable read** — a row changes value between two reads within one transaction; prevented by repeatable read and above.
- **OS page cache** — the kernel's own file-data cache; a write can sit here, unflushed, until fsync forces it through.
- **Page (block)** — the fixed-size unit of I/O and caching; the engine never reads or writes a single row.
- **Page split** — a full B-tree leaf divides in two on insert; can cascade upward, occasionally growing the tree by a level.
- **Phantom** — new rows appear on a re-run range query within a transaction; serializable prevents it reliably.
- **Plan tree** — the EXPLAIN operator tree; read leaves-inward, rows flow upward to the root.
- **Pointer / row id** — the reference in an index entry locating the full row (physical address or primary key value).
- **Prepared statement** — a parsed/planned/cached query tied to a session; broken by transaction-mode pooling.
- **Query planner / optimizer** — enumerates candidate plans, estimates cost from statistics, picks the cheapest.
- **Read amplification** — extra read work from having to check multiple locations (SSTables) for one key.
- **Read committed** — fresh snapshot per statement; prevents dirty reads, allows non-repeatable reads.
- **Read replica** — a copy receiving a change stream from the primary to serve reads, at the cost of replication lag.
- **Redo** — re-applying logged changes during recovery to bring pages to their committed state.
- **Repeatable read / snapshot isolation** — one snapshot for the whole transaction; prevents non-repeatable reads (and usually phantoms); does not prevent write skew.
- **Replication lag** — the delay between a primary commit and its visibility on a replica.
- **Row / tuple** — a single record; under MVCC, one logical row may have multiple physical versions.
- **Row version** — one physical copy of a row created by a write under MVCC, tagged with its creating (and superseding) transaction IDs.
- **Secondary index** — any non-clustered index; points back to the clustered structure, incurring maintenance cost and a possible second lookup.
- **Selectivity** — the fraction of rows a predicate is estimated to keep; low selectivity favors scans, high selectivity favors indexes.
- **Serializable** — the strictest isolation level; detects/aborts conflicting transactions to prevent all anomalies including write skew.
- **Serialization failure** — the expected abort-and-retry error under serializable isolation when a conflict is detected.
- **Session pooling** — one server connection per client session for its whole duration; safe, limited multiplexing.
- **Snapshot** — a consistent view of which committed row versions were visible as of a given instant.
- **Space amplification** — ratio of on-disk bytes to live logical data bytes; shrinks after compaction/vacuum.
- **Spill to disk** — a sort/hash operation exceeding its working-memory budget, writing and re-reading temp files.
- **SSTable** — an immutable sorted file produced by flushing an LSM memtable.
- **Statistics** — periodic summaries (row counts, histograms, MCVs, n-distinct) the planner uses for every cost estimate.
- **Tombstone** — a marker recording a deletion in an LSM SSTable, since the file can't be edited in place.
- **Transaction pooling** — a server connection leased only for one transaction's duration; high multiplexing, breaks session-scoped features.
- **Version garbage collection (vacuum / purge / undo cleanup)** — reclaiming MVCC row versions no longer needed by any active snapshot.
- **WAL ordering rule** — a dirty page cannot be flushed to disk until its WAL record is already durable.
- **Working memory (sort/hash memory)** — the per-operation RAM budget for sorts and hash joins; exceeding it triggers a spill.
- **Write amplification** — the ratio of total physical bytes written to the original logical write size, from index maintenance and/or LSM compaction.
- **Write-ahead log (WAL)** — a sequential append-only log of changes, flushed durable before commit acknowledgment, enabling lazy data-page writes and crash recovery.
- **Write skew** — two transactions each read an overlapping set and write disjoint parts, producing a joint state neither alone would allow; only serializable prevents it.
