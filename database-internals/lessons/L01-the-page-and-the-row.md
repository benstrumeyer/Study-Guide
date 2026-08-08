# The Page and the Row

> **The pallet rule**: databases never fetch a lone row from disk — they always read the whole fixed-size page the row lives in, and that single physical fact shapes every performance decision above it.

**Tier:** Beginner  ·  **Lesson handle:** A one-page explainer with a simple diagram showing a table as a sequence of fixed-size pages, tracing page reads for a full scan vs a single-row lookup and stating which costs more I/O and why.

---

## Intuition

Picture a warehouse the size of a city block. Every product in the warehouse — bolts, widgets, circuit boards, foam peanuts — sits in a standardized pallet crate. The crates are all exactly the same size: one meter by one meter, regardless of what is inside. The forklift that moves goods between the loading dock and the shelves can only lift whole crates. It has no hands. It cannot reach into crate seven and extract a single bolt. If you want one bolt, the forklift still has to pick up the entire crate, drive it to the dock, and set it down so you can rummage through it.

Now imagine you need a single circuit board, and you know it is somewhere in the warehouse but not which crate. The forklift has to pull crate after crate, carry each to the dock, wait while you check, and then return it to the shelf. Every trip is the same cost — one full crate, one full trip — whether the crate holds what you need or not. You pay for the trip in crate-moves, not in items.

This is the warehouse model of a database. The warehouse is a disk (or an SSD, or network-attached storage). The crates are **pages** — fixed-size chunks of bytes, typically somewhere in the range of a few kilobytes to tens of kilobytes depending on the engine. The bolt inside the crate is a **row**, also called a tuple. The forklift is the I/O subsystem. The rule is immutable and carved into every storage system at a level deeper than the database software itself: disk hardware, the operating system, the filesystem — all of them traffic in fixed-size blocks. The database is not inventing this constraint; it is living inside it.

Everything you will learn in this guide flows from that single rule. Every design decision — why indexes exist, why the B-tree has the shape it does, why the write-ahead log is sequential, why connection pooling matters — ultimately answers the same question: how do we read as few pages as possible, keep as many of them in memory as possible, and arrange writes to be as sequential as possible? Once you feel that question in your bones, the rest of the guide is elaboration.

---

## What's actually happening

### Pages are the unit of I/O and the unit of caching

When your database engine needs a row, it does not issue an instruction that says "read row 4,231." It issues an instruction that says "read the page at disk offset X." The operating system and the storage device do not know or care about rows. They hand back a page-sized buffer of bytes. The engine then looks inside that buffer for the row.

The same granularity applies to caching. The database keeps a pool of page-sized memory buffers — the **buffer pool** — in RAM. When the engine fetches a page from disk, it loads the whole page into one of those buffers and keeps it there. If the same page is needed again before it is evicted, the engine reads it from RAM instead of disk. The unit being cached is the page, not the row.

This has a profound implication: if your table has a thousand rows and they all fit in ten pages, a query that touches every row costs ten page reads. If that same thousand rows are scattered across eight hundred pages (because the table is very wide, or because old rows were deleted and new ones were inserted in random-free-space order), the same query costs eight hundred page reads. The row count is identical; the I/O cost is eighty times higher.

### Why I/O is the resource you actually pay for

RAM and CPU operate at speeds that are difficult to intuit because they are so fast. A CPU can execute hundreds of millions of simple operations in a second. RAM access takes tens of nanoseconds. Disk access — even on a modern SSD — takes tens of microseconds, and on a traditional spinning hard disk it can take multiple milliseconds. The gap between RAM latency and disk latency is not ten times or a hundred times. It is often measured in four to five orders of magnitude.

In practical terms: by the time your storage device has finished handing you one page that was not already in the buffer pool, the CPU could have done an enormous amount of work with data that was already in RAM. The bottleneck in a database query is almost never arithmetic. It is almost always I/O — either the time waiting for pages to come off disk, or the time spent on the memory bus moving page buffers around in RAM when the dataset is large but still fits in RAM. CPU time for parsing SQL, evaluating predicates, and computing joins is often negligible compared to the time spent waiting for pages.

This is why every performance optimization in database internals is really an I/O optimization in disguise. Reducing the number of pages read is the primary lever. Keeping hot pages in the buffer pool so they are read from RAM instead of disk is the secondary lever. Making writes sequential rather than scattered is the tertiary lever. CPU savings are a distant fourth.

### Sequential I/O vs random I/O

There are two fundamentally different ways to read pages: sequentially and randomly.

Sequential I/O means reading physically adjacent pages in order — page 1, then page 2, then page 3, and so on through a contiguous run. The storage device can anticipate this pattern and prefetch: it starts reading the next page before you ask for it, because it knows you are walking forward through the file. On spinning disks, the read head is already in position. On SSDs, the firmware can optimize the internal read scheduling. The result is that the throughput for sequential reads is dramatically higher than for random reads.

Random I/O means jumping to scattered, non-adjacent pages in no particular order — page 1, then page 8,432, then page 17, then page 2,891. On a spinning disk, each jump requires physically moving the read head (a seek) and waiting for the disk to rotate to the right sector (rotational latency). These mechanical delays are large and they stack. Even on an SSD, random I/O is slower than sequential I/O because the internal controller cannot prefetch effectively and the overhead of many small requests adds up.

The practical consequence: a query that touches a thousand rows stored on a thousand scattered pages can be dramatically slower than a query that touches a thousand rows stored on ten sequential pages — even though the row count and the amount of data are exactly the same. The rows are identical; the access pattern determines whether you are doing a smooth highway drive or a thousand individual parking-lot stops.

This is why physical data layout matters. When rows that are often queried together are stored on the same pages or on adjacent pages, queries that fetch them together are fast. When rows that belong together logically are scattered physically — due to fragmentation, out-of-order inserts, or a wide schema that leaves few rows per page — queries pay extra for each scattered seek.

### Full scan vs lookup, framed in page reads

A **full scan** — sometimes called a sequential scan — reads every page of a table from the first to the last. If your table occupies N pages, a full scan costs N page reads, guaranteed, regardless of how many rows match your WHERE clause. Even if your predicate matches only one row out of a million, the engine still reads all N pages, because it has no information about which page that one row lives on. It has to check every crate in the warehouse.

A **lookup** uses some structure — an index, a hash, a primary key lookup — to jump directly to the page or pages that contain the matching rows. Instead of reading all N pages, it reads a small number of pages: perhaps just the index pages needed to find the row's location, plus the one or two data pages that hold the row itself. If the table has ten thousand pages and the lookup reads five, the lookup is two thousand times cheaper in I/O terms.

Here is the crucial nuance: lookup is not always cheaper than scan. If your query matches a large fraction of the rows in a table — say, forty percent of a million-row table — a lookup might actually be worse than a scan. Here is why: a scan reads pages sequentially, taking advantage of prefetch and contiguous reads. A lookup that needs to fetch four hundred thousand scattered rows has to jump to a different page for each row (or most rows, if the data is not clustered). Each jump is a random I/O. Four hundred thousand random I/Os can be much more expensive than the full sequential scan that reads every page once in order. This is why query planners sometimes choose a full scan even when an index exists — the math of pages-read-times-access-cost favors the scan.

The threshold between "use the index" and "scan the table" is one of the central judgments a query planner makes. You will explore it in detail in rungs 5 and 6. For now, hold this mental model: scan pays a fixed cost proportional to table size; lookup pays a variable cost that is cheap for rare rows and expensive for common rows.

### Row layout inside a page

You do not need to memorize page internals to use this guide effectively, but a high-level picture helps.

A typical database page looks like this from the outside: it is a fixed-size buffer of bytes. Inside, it has a **header** at the front that records metadata — the page's identifier, a checksum for corruption detection, some version information for the write-ahead log, and a few other housekeeping fields. After the header comes a **slot array** (sometimes called a row directory): a list of small entries, one per row, each recording the offset within the page where that row's bytes begin. The actual row data is usually packed from the back of the page toward the front, so the slot array grows forward from the header end and the row data grows backward from the tail end. The empty space between them is called **free space** or the fill gap.

Each row contains the actual column values, along with some per-row metadata. Under MVCC — a concurrency mechanism you will study in rung 8 — each row version also carries transaction identifiers that record which transaction created it and which one (if any) deleted it.

Why does this matter? Row width directly controls how many rows fit on a page. If each row is 100 bytes and your pages are 8,192 bytes, you can fit roughly eighty rows per page (less, accounting for headers and the slot array). If each row is 800 bytes, you fit roughly ten rows per page. A full scan of a table with one million rows costs roughly twelve thousand pages in the first case and one hundred thousand pages in the second case. The query is the same; the table has the same row count; but the I/O cost differs by almost an order of magnitude because of row width.

The header-then-slot-array-then-row-data shape described above looks roughly like this if you laid it out as a struct:

```c
struct PageHeader {
    uint32_t page_id;
    uint32_t checksum;
    uint64_t lsn;          // last WAL record that touched this page
    uint16_t slot_count;
    uint16_t free_space_start;
    uint16_t free_space_end;
};

struct SlotEntry {
    uint16_t row_offset;   // byte offset of the row within the page
    uint16_t row_length;
};

// page bytes = PageHeader | SlotEntry[slot_count] (grows forward)
//              ... free space ...
//              row bytes (grows backward from the tail)
```

Nobody hand-rolls this in application code, but seeing the fields named — a checksum, an LSN, a slot array of offsets — makes "the engine reads a page and looks inside it for the row" a concrete lookup rather than a metaphor.

This means schema decisions — adding columns, using wide text fields instead of identifiers, storing blobs inline instead of as external references — are performance decisions. Every byte you add to a row reduces the number of rows per page and increases the scan cost of the table.

### A preview: the buffer pool

The database does not re-read a page from disk every time it is needed. It maintains a region of RAM called the **buffer pool** (sometimes called the page cache, though that term is also used for the operating system's own file cache). When the engine reads a page from disk, it loads it into a buffer pool slot and pins it there. If the same page is requested again while it is still in the pool, the engine returns the in-memory copy without touching disk.

The buffer pool is the single most important performance lever in a running database. A workload where most queries hit pages that are already in the buffer pool is almost entirely a memory-speed operation. A workload where most queries hit pages that are not in the buffer pool — because the working set is larger than RAM, or because access is too scattered and random for the pool to warm effectively — is I/O-bound and much slower.

You will study the buffer pool in depth in rung 9. For now, know it exists and know that its job is to make page reads fast by keeping hot pages in RAM. When you hear "the database is I/O-bound," it usually means the buffer pool hit ratio is low — the engine is reading too many pages from disk that it does not have cached.

---

## The workflow (copy this)

Use this five-step process whenever you want to reason about the I/O cost of a query before running it.

**Step 1 — Find the page size for your engine.**
Different engines have different default page sizes, and some allow it to be configured per table or tablespace. Knowing the page size is the starting point. (You will find instructions for looking this up in "Going deeper" below.)

**Step 2 — Estimate the row width.**
Look at the table's schema. Add up the typical byte sizes of all columns — integers are typically 4 or 8 bytes, timestamps are typically 8 bytes, short strings are their character count plus overhead, and so on. Be approximate; you want an order-of-magnitude estimate, not an exact number. Include row header overhead, which is usually a few tens of bytes.

**Step 3 — Estimate rows per page.**
Divide the usable page size (page size minus page header, typically a few percent) by your estimated row width. Round down. This gives you an approximation of how many rows fit on one page.

**Step 4 — Estimate the total page count for the table.**
Divide the row count of the table by the rows-per-page from step 3. The result is roughly how many pages the table occupies on disk. You can also find this directly from the engine's catalog in most databases.

**Step 5 — Reason about the query.**

- If the query has no selective WHERE clause, or its predicate matches most of the table, the engine will likely do a full scan: it reads approximately all the table's pages. Cost = page count.
- If the query has a highly selective WHERE clause (matching a tiny fraction of rows) and an index exists for it, the engine can do a lookup: it reads a small number of index pages plus the data pages for the matched rows. Cost = small, often logarithmic in the table size.
- If the query is somewhere in between, the planner will make a judgment call. The point where it switches from scan to lookup depends on the selectivity and the data layout — topics for rungs 5 and 6.

Write down your estimate. Then run the query with EXPLAIN (or EXPLAIN ANALYZE, or the equivalent for your engine) and compare the planner's page-read estimate to yours. The process of building and checking these estimates is how intuition about database performance develops.

---

## Produce the artifact

Below is a template for the one-page explainer with diagram that constitutes this lesson's handle. Fill in the bracketed fields for your specific table. You can produce this as a comment in a design document, a section in a runbook, or a hand-drawn sketch — the format matters less than the reasoning.

```
TABLE: [table name]
ROW COUNT (approximate): [N rows]
SCHEMA WIDTH (estimated): [bytes per row]
ENGINE PAGE SIZE: [bytes]

ESTIMATED ROWS PER PAGE: [page size / row width, rounded down]
ESTIMATED TABLE PAGE COUNT: [row count / rows per page]

DIAGRAM:
  ┌──────────────────────────────────────────────────────────┐
  │  Table on disk: [table name]                             │
  │                                                          │
  │  [Page 1]  [Page 2]  [Page 3]  ...  [Page N]            │
  │  ┌──────┐  ┌──────┐  ┌──────┐       ┌──────┐            │
  │  │ r1   │  │ r4   │  │ r7   │       │ r?   │            │
  │  │ r2   │  │ r5   │  │ r8   │       │ r?   │            │
  │  │ r3   │  │ r6   │  │ r9   │       │ r?   │            │
  │  └──────┘  └──────┘  └──────┘       └──────┘            │
  └──────────────────────────────────────────────────────────┘

FULL SCAN:
  - Reads all [N] pages from Page 1 to Page N, sequentially.
  - Cost: [N] page reads regardless of how many rows match.
  - Pattern: sequential I/O — prefetch-friendly, constant cost.

SINGLE-ROW LOOKUP (with index):
  - Reads [small number, e.g. 3-5] pages: index pages + 1 data page.
  - Cost: approximately log(N) page reads (index traversal) + 1 data page.
  - Pattern: a few random I/Os — cheap for rare rows, expensive if repeated
    at scale for many rows.

WHICH COSTS MORE I/O?
  Full scan: [N] pages.
  Lookup: ~[log(N) + 1] pages.
  Winner for a single rare row: lookup.
  Winner if matching >~[threshold]% of rows: full scan.

WHY:
  The engine cannot read a single row from disk. It must read the entire
  page the row lives in. A full scan reads every page once, sequentially.
  A lookup reads a small number of pages, but each is a random seek.
  The crossover point depends on selectivity and data layout.
```

---

## Pitfalls

**Pitfall 1: Assuming SELECT touches one row of I/O**
The tell: a developer looks at a query that returns one row and concludes it "can't be slow — it only fetches one row." They are surprised when it takes seconds.
Fix: reframe the question. The question is never "how many rows does the query return?" It is "how many pages does the engine read to find those rows?" A query returning one row from a full scan of a million-row table still reads every page of that table.

**Pitfall 2: Ignoring row width when estimating cost**
The tell: two tables are both described as having "a million rows," so an engineer treats them as equally expensive to scan. One table has narrow rows (a few columns of integers); the other has wide rows (dozens of columns, long text fields). The scans take dramatically different amounts of time.
Fix: always convert row count to page count before reasoning about scan cost. Row count is the logical view; page count is the physical cost. Wide tables with few rows per page are expensive to scan even when the row count looks modest.

**Pitfall 3: Confusing logical row count with physical page count**
The tell: someone runs `SELECT COUNT(*)` and gets back fifty thousand rows, then assumes the table is small and scans are cheap. But the table has been through many updates and deletions, dead row versions are scattered through the pages (under MVCC), and the live rows are spread thinly across far more pages than the row count implies.
Fix: look at the actual page count or table size in bytes, not just the row count. Dead versions, fill factor settings, and fragmentation can make a fifty-thousand-row table occupy as many pages as a much larger one.

**Pitfall 4: Equating index presence with cheap access**
The tell: "we have an index on that column, so the query must be fast." The query matches thirty percent of the table. The planner ignores the index and does a full scan. The developer thinks the index is broken.
Fix: indexes only reduce I/O when selectivity is high enough that a lookup reads fewer pages than a scan. For low-selectivity predicates (matching many rows), the scattered random I/Os of following index pointers to data pages costs more than a straightforward sequential scan. Index presence is a necessary but not sufficient condition for a lookup to be used.

**Pitfall 5: Thinking SSD makes random I/O free**
The tell: "we moved to SSD, so we don't need to worry about random I/O anymore." The workload involves thousands of single-row lookups per second scattered across a large table. Performance is still disappointing.
Fix: SSDs are dramatically faster than spinning disks for random I/O, but they are not as fast as RAM, and they are still slower than sequential I/O at high throughput. The cost asymmetry between sequential and random I/O still exists on SSD; it is smaller but not gone. More importantly, if the working set fits in RAM, moving from spinning disk to SSD gives modest benefit — the real gain comes from fitting more of the working set in the buffer pool so disk is rarely touched at all. SSD narrows the gap; it does not close it.

**Pitfall 6: Treating page size as a constant across all engines and configurations**
The tell: an engineer reads a performance tip calibrated to one engine's default page size and applies the same intuition to a different engine or a different configuration of the same engine, without checking whether the page size is the same.
Fix: page size is a physical fact that varies by engine, version, and sometimes by table. Before reasoning about rows per page or scan cost, confirm the actual page size in your environment. Most engines expose this through their catalog or configuration variables.

---

## Terms used

- **Page (block)**: The fixed-size unit of storage and I/O. The database reads and writes pages, not individual rows. All disk traffic, all buffer pool management, and all I/O cost accounting happens in pages.

- **Row / tuple**: A single record stored inside a page. One page typically holds many rows. Under MVCC, a logical row may have multiple physical versions stored as separate row records.

- **Sequential vs random I/O**: Reading physically adjacent pages in order (sequential — cheap, prefetch-friendly, high throughput) versus jumping to scattered non-adjacent pages (random — expensive, no prefetch benefit, lower throughput). The core cost asymmetry of any storage device.

- **Full scan (sequential scan)**: Reading every page of a table from first to last to satisfy a query. Cost is proportional to the total number of pages in the table, regardless of how many rows match.

- **Lookup**: Using a structure (an index, a primary key mechanism) to jump directly to the page or pages that hold the wanted rows, rather than reading all pages. Cost is much lower than a full scan when selectivity is high.

- **Buffer pool / page cache**: The database's in-memory region that holds recently accessed pages so they can be reused without re-reading from disk. When a page is found in the buffer pool, the read costs RAM latency rather than disk latency — orders of magnitude faster.

---

## Going deeper

**Read:**
- If you have access to your database engine's documentation, look up its storage page format. PostgreSQL calls its unit a "page" and documents it in the internals chapter of the official manual. MySQL InnoDB calls it a "page" too, documented under InnoDB architecture. Understanding what your specific engine puts in a page header will make the abstract concrete.
- Any introductory chapter of a database textbook that covers the "storage and buffer management" layer will reinforce this lesson. The chapter does not need to be from a modern text — the physics of disk I/O and page-based storage has been stable for decades.

**Practice:**
- Find a table in a database you have access to. Use the engine's catalog query to find the table's on-disk size in bytes and divide by the page size to get the page count. Then look at the row count. Do the math: how many rows per page? Does that match your estimate based on the schema width?
- Run `EXPLAIN` (PostgreSQL, MySQL) or `EXPLAIN QUERY PLAN` (SQLite) on a full table scan and on a single-row primary key lookup against the same table. Look at the estimated row counts and cost numbers. Try to map the planner's output back to your page-count estimate.
- If your engine supports it, turn on I/O statistics for a session and count the actual page reads for a scan versus a lookup. The empirical number anchors the intuition.

**Bridge to Rung 2 — What an Index Actually Is:**
Now that you understand pages, the natural question is: how do you avoid reading every page? The answer is an index — a separate, sorted side copy of one or more columns with a pointer back to the row's page. Rung 2 explains exactly what an index is physically, what it costs to maintain on every write, and why it allows the engine to jump directly to the page holding a matching row instead of reading them all.
