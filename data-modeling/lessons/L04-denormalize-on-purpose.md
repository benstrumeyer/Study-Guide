# Rung 4 — Denormalization as a Deliberate Trade

> **Denormalization is a loan, not a gift**: every duplicate you create is a debt that charges interest on every write, forever.

**Tier:** Novice  ·  **Lesson handle:** A trade note for one denormalization: the technique, the read cost removed, every write path that must now sync the copy, the sync owner, the staleness window, and whether the value is recomputable or becomes a source of truth.

---

## Intuition

Imagine your household runs on a shared grocery budget. Every week, receipts pile up — groceries, household supplies, the occasional takeout. When someone asks "how much have we spent this month?" the honest answer requires adding up every receipt in the stack. This is what a fully normalized database does: to answer "how many orders has this customer placed?", it counts the `orders` rows. The answer is always exactly right, because you're reading from a single source of truth.

Now imagine you stick a running total on the fridge. A sticky note that reads "Month total: $312." When someone asks how much you've spent, you glance at the fridge — one second, no receipt-rummaging. Fast. Convenient.

But here is where the analogy earns its keep: what happens when someone buys milk and doesn't update the sticky note? The total drifts. It still looks authoritative — it's right there on the fridge, written in pen — but it's wrong. The danger isn't that you have a sticky note. The danger is that nobody agreed who is responsible for updating it, or what you do if two people come home from separate grocery runs at the same time.

This is denormalization in a single picture. You are choosing to keep a redundant copy of a fact — a running total, a flattened name, a precomputed count — so that reads are cheap. The cost is not paid at read time. It is paid at write time, silently, every time the underlying fact changes. If your sync process is incomplete, the copy is wrong. If nobody owns the sync, it drifts. If it drifts long enough, people start trusting the copy over the source, and you've accidentally created a second source of truth that contradicts the first.

The entire skill of denormalization is not in knowing the techniques. It's in naming the interest rate before you borrow.

---

## What's actually happening

### The four denormalization techniques

There is a small, concrete set of things you can actually do when you decide to denormalize. Naming them precisely matters because each one has a different sync shape.

**Duplicated column.** You copy a column from one table into another table where it doesn't logically belong, so you can read it without a join. The classic example is storing `customer_name` and `customer_email` directly on the `orders` table, even though the canonical home for those values is the `customers` table. The benefit is immediate: a query that lists recent orders no longer needs a join to `customers` to display the customer's name. The cost is that any code path that updates a customer's name must also update every order that carries a copy of that name, or the order history will show a name that no longer matches the customer record.

**Precomputed aggregate.** You store the result of an aggregation — a count, a sum, an average — so that reads don't have to re-derive it from the underlying rows. An `orders_count` column on the `customers` table is the canonical example. Instead of `SELECT COUNT(*) FROM orders WHERE customer_id = ?`, a reader can fetch the count from the customers row directly. The cost is that every `INSERT INTO orders` and every `DELETE FROM orders` must atomically update the corresponding customer's counter, or the count will be wrong.

**Collapsed JSON child.** You take a one-to-many relationship and serialize the "many" side into a JSON or array column on the parent row. A product with multiple images might store those images as a JSON array inside the product row rather than in a separate `product_images` table. The benefit is that reading a product and all its images requires fetching one row instead of a join. The cost is that partial updates to the child set (adding one image, removing one image) require reading the entire array, modifying it, and writing it back — and any concurrent writer doing the same thing will collide unless you handle it carefully.

```json
{
  "id": 4821,
  "name": "Trail Running Shoe — Ridge 3",
  "price_cents": 12900,
  "category_id": 55,
  "images": [
    { "url": "https://cdn.example.com/4821/main.jpg", "sort_order": 0 },
    { "url": "https://cdn.example.com/4821/side.jpg", "sort_order": 1 }
  ]
}
```
*A `product_images` table collapsed into the parent row: one read fetches the product and every image together.*

**Materialized view.** You ask the database to maintain a query result as a physical table that can be indexed. The database itself is now responsible for keeping the view populated. The benefit is the view is always queryable like a regular table, potentially with its own indexes. The cost is not zero: most engines require an explicit refresh step (either triggered or scheduled), the refresh can take a lock on the view, and during the refresh window the view is either stale or unavailable depending on the engine. A materialized view is not a magic free read — it is a scheduled sync job that lives inside the database.

### The bill: every duplicate is a fact to sync forever

This is the most important thing to understand about denormalization: **the bill doesn't expire.** When you add a duplicated column, you are not making a one-time change. You are permanently adding a synchronization obligation to every write path that touches the source value — today, and in every feature you build for the rest of the system's life.

This makes denormalization a scope-expanding decision. When you write the feature that adds it, it feels small. Six months later, a new engineer adds a bulk customer-rename tool. They write to the `customers` table — of course they do — and forget the `orders` copies entirely. Nobody told them. The copies drift. The system behaves correctly in every isolated test and breaks subtly in production.

The antidote is to make the obligation explicit at decision time, not discovery time. The trade note artifact (see below) is exactly this: a record written at the moment of the decision, stating every write path and who owns each one.

### The sync ownership spectrum

Who keeps the copies in sync? There is a spectrum of answers, each with a different risk profile.

**Application code.** The most common choice and the most fragile. Your application logic is responsible for updating the copy whenever the source changes. This works as long as every write path — every endpoint, every background job, every script, every migration — remembers to do it. The risk is the write path you forgot. Application code is the most visible ownership model (it shows up in code review) but the easiest to miss in a system that grows over time.

**Database trigger.** A trigger fires inside the database transaction that modifies the source, updating the copy in the same atomic operation. The appeal is that it is impossible to forget: any write to the source table automatically propagates. The problem is that the sync logic is now invisible to the application. Developers reading the application code see a write to one table and do not see the side effect. This makes debugging surprising, and it makes migrating away from the trigger later much harder than you'd expect. Triggers are not free: they fire on every qualifying write, including bulk operations, and they hold the transaction open while they execute.

**Scheduled job.** A background process periodically re-derives the copy from the source and writes it. This is the most explicit ownership model and the most obviously asynchronous: you have chosen a staleness window. A job that runs every five minutes means your copies are up to five minutes stale. The trade is clear and honest. The risk is that the job fails silently, or that the staleness window is longer than you thought (the job queues up behind other work), or that the job's reconciliation logic has bugs the tests don't cover.

**Materialized view refresh.** The database maintains the copy, but you must tell it when to refresh (or configure auto-refresh if your engine supports it). The staleness window is the time since the last refresh. The refresh itself can involve table-level locks or temporary unavailability of the view. This is still a sync mechanism with a cost; it is just one where the database owns the implementation.

### The key distinction: recomputable vs source of truth

Here is a distinction that determines whether a denormalization mistake is annoying or catastrophic.

A **derived value** is one that can be recomputed from other stored data. An order count is derived: if the copy drifts, you can always run `SELECT COUNT(*) FROM orders WHERE customer_id = ?` to get the right number. Drift is a staleness problem — a performance regression and a display bug, but not a data loss. You can repair it by running a reconciliation job.

A **source of truth value** is one where the duplicated copy *is* the authoritative record. Suppose you denormalize a customer's billing address onto their orders at the time of purchase — intentionally, so you preserve the address that was current at the time the order was placed. That copy is not a cache. It is the record. If someone writes code that "corrects" those copies to match the current customer address, they have destroyed the audit history. The copy became the source of truth the moment it was written, and treating it as a cache is corruption.

The distinction is conceptual, but it has mechanical consequences. For derived values: if the sync fails, run the reconciliation job, issue an alert, maybe show a stale indicator. For source-of-truth values: if the sync produces wrong data, there may be no recovery. The original value may no longer exist.

When you fill out a trade note, you must classify the value explicitly. Do not leave this implicit.

### Read/write ratio as the signal

The underlying economics of denormalization come from the read/write ratio of your access pattern. If a value is read a thousand times for every one time it changes, the cost of syncing on write is spread across a thousand reads. The per-read savings are large; the per-write overhead is paid rarely. This is where denormalization is a good trade.

If a value changes nearly as often as it is read — or more often — the sync overhead on writes accumulates quickly, and the read benefit is modest. Denormalization looks less attractive. In the extreme case, you can end up doing more total work than the join would have cost.

The read/write ratio is not a number you should invent. It is a number you should measure, or at minimum estimate from the domain: "a product's image list is set once at creation and read on every product page load" is a strong argument for collapsing it. "A user's follower count changes many times per day and is displayed once per page load" is a weaker argument — you might still denormalize it, but the math deserves scrutiny.

---

## The workflow (copy this)

This is the process to follow whenever someone proposes a denormalization, or whenever you find yourself about to add a redundant column or precomputed field.

**Step 1: Name the hot read path.**
Write down the exact query (or query shape) that is slow or expensive. Be specific: what tables does it touch, what joins does it perform, how frequently does it run? If you cannot name the query, you do not yet have a reason to denormalize.

**Step 2: Choose the technique.**
From the four options — duplicated column, precomputed aggregate, collapsed JSON child, materialized view — pick the one that addresses the hot read path with the smallest sync surface. Simpler sync is worth more than marginal read performance.

**Step 3: Enumerate every write path.**
Go through the codebase and list every place that writes to the source value. Do not rely on memory. Use search. "Every place that inserts, updates, or deletes an order row." Include background jobs, migration scripts, admin tooling, bulk import utilities, cascade effects from related deletes. The list is almost always longer than you expect.

**Step 4: Assign an owner for each write path.**
For each write path, decide: application code, trigger, scheduled job, or materialized view refresh? Write it down. If "application code," name the service or module responsible. Vague ownership ("the backend") is not ownership.

**Step 5: State the staleness window.**
What is the maximum time between the source changing and the copy reflecting that change? For application code executed in the same transaction: zero (or as close as your transaction guarantees allow). For a scheduled job running every five minutes: up to five minutes. Be honest. "Eventually" is not a staleness window.

**Step 6: Classify the value.**
Is this a derived value (recomputable from the source at any time) or does the copy become a source of truth (the value at this point in time, which cannot later be reconstructed from the current source)? Write the classification explicitly.

**Step 7: Write the trade note.**
Produce the artifact (see below) before writing the code. The trade note is the decision record. If you skip the note, you skip the discipline.

**Step 8: Add the sync to the definition of done.**
Before the pull request merges, every write path identified in step 3 must have the sync implemented and tested. A test that writes to the source and then reads the copy is not optional.

---

## Produce the artifact

The trade note is a short structured record, written in the PR description or in a decisions log alongside the code. It does not need to be long. It needs to be complete.

```
## Denormalization Trade Note

### Read cost removed
[Describe the query or read path this eliminates or speeds up.
Be specific: what join is gone, what aggregation is pre-done?]

### Technique
[ ] Duplicated column
[ ] Precomputed aggregate
[ ] Collapsed JSON child
[ ] Materialized view

Source table/column: _______________
Copy table/column:   _______________

### Write paths that must sync the copy

| Write path                        | Owner (app code / trigger / job / mat. view) | Sync implemented? |
|-----------------------------------|----------------------------------------------|-------------------|
| [e.g. POST /orders — new order]   | Application code — OrderService              | [ ]               |
| [e.g. DELETE /orders/:id]         | Application code — OrderService              | [ ]               |
| [e.g. Bulk import job]            | Scheduled job — nightly-import               | [ ]               |
| [e.g. Cascade delete from users]  | Database trigger on orders                   | [ ]               |

### Staleness window
[Maximum time between source change and copy reflecting it.
E.g. "Zero — synced in same transaction" or "Up to 5 minutes — scheduled job".]

### Value classification
[ ] Derived — recomputable from source data at any time; drift is a stale cache
[ ] Source of truth — the copy is authoritative for this point-in-time value;
    drift is silent corruption

### Read/write ratio estimate
Reads per write: [e.g. ~500:1 based on order frequency vs display frequency]

### Rollback plan
[How do you undo this if the sync proves too burdensome?
E.g. "Remove column, revert to join — reads degrade gracefully."]
```

Fill in every field. If you cannot fill in the write-paths table completely, the denormalization is not ready to implement.

---

## Pitfalls

**Pitfall 1: Denormalizing without naming the sync owner.**
The tell: the trade note (or the mental equivalent) says "we'll keep this in sync" without specifying who "we" is or how. The column gets added, reads get faster, and six months later a batch job writes to the source table, the copy doesn't update, and the mismatch is discovered in a customer complaint.
Fix: The trade note requires a named owner for every write path before the code ships. "Application code" is acceptable; "someone" is not.

**Pitfall 2: Duplicating a value that should stay derived.**
The tell: you add a `total_order_value` column to the `customers` table, and then a new engineer writes a pricing correction script that updates `order_line_items` without touching the customer total. The copy drifts — but because it was never classified as derived, nobody knows to run reconciliation.
Fix: Classify the value in the trade note at decision time. If it's derived, document the reconciliation query that repairs drift. If it's a source of truth, never treat it as recomputable.

**Pitfall 3: Forgetting a write path so copies drift.**
The tell: the sync works perfectly through the main application flow and breaks only through a rarely-used admin panel, a bulk import utility, or a direct SQL migration. These paths don't hit the application-level sync code.
Fix: Enumerate write paths by searching the codebase, not by memory. Include scripts, jobs, and any path that writes SQL directly. Add an integration test that exercises the forgot-able path and asserts the copy is updated.

**Pitfall 4: Treating a materialized view as free.**
The tell: "We'll just use a materialized view — the database handles it." Yes, the database handles the data storage. It does not handle the refresh frequency, the lock behavior during refresh, the monitoring of refresh failures, or the staleness window that refresh lag creates. Materialized view refreshes can be expensive and can contend with live traffic.
Fix: Treat a materialized view like a scheduled job that happens to live inside the database. Specify when it refreshes, measure how long the refresh takes, monitor for failures, and understand whether reads during refresh return the old snapshot or block.

**Pitfall 5: Letting a cache silently become the source of truth.**
The tell: the precomputed aggregate column was originally understood to be a cache. Over time, nobody remembers this. New features read from the copy without fallback. The underlying rows that would allow recomputation are cleaned up in a retention job. Now the copy is the only source — but it still has the bug that caused stale values, and there is no way to recompute the correct answer.
Fix: When you classify a value as derived, enforce it architecturally. Keep the source rows (or at minimum the reconciliation query) alive as long as the copy exists. Document the derivation formula in the trade note so any future engineer can run it.

**Pitfall 6: Syncing in application code without transactional atomicity.**
The tell: the application writes the source table, commits, and then updates the copy in a second statement. If the process crashes between the two operations, the source is updated but the copy is not. This window is usually small — but it exists, and it's real.
Fix: Either put both writes inside the same database transaction (so both commit or both roll back together), or use a scheduled job that reconciles periodically so the window is bounded and self-healing. Understand which you have chosen and state it in the staleness window field of the trade note.

---

## Terms used

- **Denormalization** — deliberately duplicating or precomputing data to make reads cheaper, at the cost of keeping copies in sync.

- **Access pattern** — the set of queries (reads and writes) a feature actually issues against the schema.

- **Read/write ratio** — how often data is read versus written; the main signal for how far to denormalize.

- **Precomputed aggregate** — a stored running total or count maintained to avoid recomputing it on every read.

- **Materialized view** — a stored, query-derived table the database refreshes, trading freshness and refresh cost for fast reads.

- **Derived value** — a value computable from other stored data; safe to recompute, so drift is merely a stale cache.

- **Source of truth** — the authoritative copy of a fact; a duplicated value that becomes one means drift is silent corruption.

- **Staleness window** — the period during which a denormalized copy or cache may lag behind its source.

- **Workload** — the aggregate of access patterns and their frequencies, including the read/write ratio.

- **Normalization** — arranging data so each fact lives in exactly one place, removing redundancy form by form.

- **Update anomaly** — when the same fact stored in multiple places is changed in one and not the others, causing contradiction. This is exactly the failure mode of a mis-synced denormalization.

- **Aggregate** — a cluster of data that changes together, shares one consistency requirement, and is owned by one transaction. Introduced here as the concept bridged to in rung 5.

- **Aggregate boundary** — the line separating what belongs inside one aggregate from data better kept separate. The shape of your denormalization often follows aggregate boundaries — or violates them.

---

## Going deeper

**Read:**
Rung 3 (the lesson you just completed) covered the N+1 problem and the motivation for denormalization: access patterns that join too much or aggregate too often. If you haven't read it, the motivation section here will feel abstract.

For the mechanics of precomputed aggregates and the transactional discipline required to keep them consistent, any serious treatment of database internals will cover counter tables and the races they create. The key insight to look for: two concurrent inserts both incrementing the same counter without locking will produce a count that is less than reality.

**Practice:**
Take an existing schema you own — a personal project, a work service, a toy schema. Identify one read that either (a) joins three or more tables or (b) aggregates over a large set. Write a trade note for the denormalization that would eliminate that cost. Fill in every field, including the write paths table. Do not implement anything yet. Just write the note. See whether you can complete the write-paths table from memory, and then go search the codebase to find out what you missed.

**Bridge to Rung 5 — Relational vs Document, and the Aggregate Boundary:**
Rung 5 introduces the concept of the aggregate: a cluster of data that lives and changes together. The aggregate boundary turns out to be the most principled guide to denormalization. When you collapse a JSON child into its parent row, you are making a claim: "these things change together as a unit." If that claim is true, the collapsed form is coherent and sync is cheap — the aggregate is written atomically. If that claim is false — if the children change independently, frequently, and concurrently — the collapse creates the exact write-contention and sync problems this lesson described.

In rung 5 you will learn to choose between a relational schema and a document schema by asking: what is my unit of change? The answer to that question is also the best answer to "which denormalizations are safe?" Everything this lesson called "sync obligation" becomes easier when you model around aggregates rather than across them.
