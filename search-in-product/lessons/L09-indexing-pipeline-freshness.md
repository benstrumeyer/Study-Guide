# The Indexing Pipeline and Freshness
> Your search index is a copy of the truth, not the truth — and copies drift unless you keep feeding them.

**Tier:** 9/10 - Indexing Pipeline and Freshness | **Lesson handle:** `indexing-pipeline-freshness`

## Intuition

Every lesson so far has quietly assumed the index already has the right data in it. Postgres FTS (Lesson 4) assumed the `tsvector` column was up to date. The dedicated engine (Lesson 7) assumed its documents matched the database. Facets (Lesson 8) assumed counts reflected reality. This lesson is about the thing underneath all of that: the index is not the database. It is a second copy of a subset of your data, reshaped for fast lookup, and every second copy of anything eventually disagrees with the original unless something actively keeps them in sync.

Think of it like a restaurant's printed menu versus the kitchen's actual inventory. The menu is denormalized for the customer — grouped by category, priced, described enticingly. The walk-in fridge is normalized for the kitchen — raw ingredients, quantities, expiry dates. When the fridge runs out of salmon, the menu doesn't magically update itself. Someone has to walk over, cross it out, or the waiter has to remember to say "we're out of the salmon tonight." That lag between "the truth changed" and "the customer-facing copy reflects it" is exactly the freshness problem in search.

The reason this deserves its own lesson, separate from "how do I write a search query," is that indexing failures are silent. A ranking bug shows up immediately — bad results, users complain. A stale index shows up as: a user searches for the product they just created and it isn't there, or worse, they click a result for a listing that was deleted three days ago and land on a 404. Nobody files a ticket titled "the index is stale" — they file "search is broken," and you spend an hour in the query layer before realizing the query was fine and the document was never there.

## What's actually happening

Your system of record — usually a relational database — is normalized, transactionally consistent, and optimized for writes and point lookups. Your search index is denormalized, eventually consistent, and optimized for read-heavy, ranked, multi-field lookups. Getting data from one to the other is "indexing," and it is a pipeline with its own failure modes, independent of whether you're indexing into a Postgres `tsvector` column or into Elasticsearch.

There are three broad strategies for keeping the index current, and they trade off latency, complexity, and reliability differently.

**Dual writes.** Your application code, on every create/update/delete, writes to the database and then writes to the search index, in the same request. This is the simplest thing to build and the easiest thing to get subtly wrong. If the database write succeeds and the index write fails — network blip, engine is down, timeout — your data has now diverged and nothing tells you. Do this only for prototypes or for data where being wrong for a while is cheap, and even then wrap it with retries and, ideally, a fallback reconciliation job.

**Change Data Capture (CDC).** Instead of your application code being responsible for the second write, something reads the database's own write-ahead log (Postgres has logical replication / WAL for this; MySQL has the binlog) and streams every change as an event. A consumer (often via a tool like Debezium, or a message queue in between) turns those events into index updates. The database doesn't know or care that a search index exists — it's just being replicated to, the same way you might replicate to a read replica. This decouples the write path from the index entirely: your API request finishes as soon as the database commit finishes, and indexing happens asynchronously, downstream. CDC is more infrastructure to run, but it is the only one of the three that guarantees you never silently miss a write, because it isn't reading application intent, it's reading the log of what actually happened.

**Batch reindex.** Periodically — nightly, hourly, every five minutes — a job queries the full source table (or everything changed since the last run) and rebuilds or updates the index in bulk. This is the easiest to reason about and debug, because it's just a script you can rerun, but it means your freshest possible data is always "as of the last run." Fine for a product catalog that changes daily. Not fine for a chat search feature where users expect to find the message they sent ten seconds ago.

Most real systems use two of these together: CDC or dual-write for near-real-time updates, plus a periodic full batch reindex as a safety net that repairs any drift the streaming path missed. The batch job is your "did anything fall through the cracks" backstop — treat it as required, not optional, the same way you'd treat a reconciliation job for a payments ledger.

```mermaid
flowchart TD
    A["Write happens: create/update/delete in source DB"] --> B{How does the index find out?}
    B -->|"App code writes both"| C["Dual write"]
    B -->|"Reads the DB's replication log"| D["CDC (e.g. Debezium on WAL/binlog)"]
    B -->|"Scheduled job re-queries source"| E["Batch reindex"]
    C --> F["Index updated (fast, but can silently drop on partial failure)"]
    D --> G["Index updated (async, decoupled, durable — no missed writes)"]
    E --> H["Index rebuilt/patched (simple, but freshness = job interval)"]
    F --> I["Freshness gap between write and searchable"]
    G --> I
    H --> I
```
**Caption: three different pipes feed the same eventually-consistent index — the pipe you pick trades write-path simplicity against how silently it can drop data.**

Whichever pipeline you choose, you now own two properties you didn't have to think about with a plain database query: **indexing lag** (how long between "the write happened" and "the write is searchable") and **invalidation** (how you make sure deleted or updated data actually disappears or updates in the index, not just fails to get re-added). Invalidation is the more commonly missed of the two. It's intuitive to remember "index the new thing." It's much less intuitive to remember "when this row gets deleted, I need an explicit delete-by-id call against the index" — because nothing about deleting a row from Postgres automatically tells a separate system in a different process to remove a document. If your CDC or dual-write path doesn't explicitly handle deletes as their own event type, you get ghost results: things that show up in search but 404 when clicked, forever, until the next full reindex.

> **Common misconception:** "The search index and the database will basically always agree, so I don't need to think about staleness." In steady state under CDC with good delivery guarantees, the gap is often sub-second and genuinely feels invisible. But "basically always" is doing a lot of work in that sentence — the failure mode isn't drift you notice, it's drift you don't: a delete event lost during a deploy, a partial batch job that errored out halfway through, a dual write where the index call timed out silently. The index being stale is a when, not an if. The question is whether you have a mechanism to detect and repair it before a user does.

The second half of this lesson's territory is **zero-downtime reindexing** — what happens when you need to rebuild the whole index from scratch. This comes up more often than people expect: you changed your analyzer (Lesson 3), you added a new field, you migrated engines, you found systemic corruption. You cannot do this in place safely, because half the index would be in the old shape and half in the new shape while the rebuild runs, and live queries hitting it mid-rebuild would get inconsistent results.

The standard pattern, and the one dedicated engines are built around, is **build beside, then swap**:

```mermaid
sequenceDiagram
    participant Source as Source DB
    participant New as New index (v2)
    participant Alias as Search alias "products"
    participant Old as Old index (v1)
    participant App as Application

    Note over Alias,Old: Alias "products" currently points to v1
    App->>Alias: queries go here, unaffected
    Source->>New: bulk reindex all documents into v2
    Note over New: v2 built fully in background,<br/>zero impact on live traffic
    Source->>New: catch up on writes that happened during the build (CDC/delta)
    New-->>App: v2 verified (doc counts, spot-check queries)
    Alias->>New: atomic alias repoint: "products" now points to v2
    App->>New: queries now hit v2, no downtime, no dropped requests
    Old-->>Old: v1 kept briefly, then deleted
```
**Caption: you never mutate the live index in place — you build the replacement fully, verify it, then flip a pointer.**

The key primitive making this safe is that the thing your application queries is a stable name (an *alias*, in Elasticsearch/OpenSearch terms; Meilisearch and Typesense have their own equivalents like swapping index names) rather than the physical index itself. The application never hardcodes "index v2" — it always queries "products," and "products" is a pointer that gets repointed atomically once the new build is verified. This is the search-world version of blue-green deployment, and it's the reason dedicated engines earn their keep over a bare Postgres table for this specific concern: reindexing a `tsvector` column in place on a live table is riskier, because you're doing an `UPDATE` against production rows rather than building an entirely separate, disposable copy.

## The workflow (copy this)

A concrete decision sequence for standing up or auditing an indexing pipeline:

1. **Name your source of truth.** One table, or one well-defined join, is the canonical origin for every field in the index. If two systems can both "own" a field, indexing will eventually get inconsistent — pick one.
2. **Pick your sync mechanism** based on how fresh results need to be:
   - Sub-second required (chat, live inventory) → CDC, no batch-only fallback tolerance.
   - Seconds-to-minutes acceptable (product search, ticket search) → CDC or dual-write, plus a batch reconciliation job.
   - Minutes-to-hours fine (catalogs, docs sites, analytics dashboards) → batch reindex alone is often enough; don't build CDC you don't need.
3. **Handle deletes and updates explicitly**, not just creates. Write down, for every table feeding the index: what happens to the index document on delete, and what happens on update (is it a full document replace, or a partial field patch?).
4. **Add a reconciliation job** that periodically diffs index document counts (and ideally checksums or a sample of field values) against the source and re-syncs mismatches. This is your safety net against every silent-failure mode above.
5. **Build the alias-swap path before you need it.** Don't wait until the first analyzer change forces you to invent zero-downtime reindexing under pressure. Stand up the "build new index, verify, swap alias, delete old" script as part of initial setup.
6. **Instrument lag.** Track time-between-write-and-searchable as a real metric, not a vibe. If you don't measure it, "the index feels behind" is unfalsifiable in an incident.

## Produce the artifact

Write a one-page **indexing runbook** for a real or hypothetical feature (e.g., "listings search" for a marketplace app). It should answer, in your own words, without hedging:

- What is the source of truth table(s)?
- Which sync mechanism did you pick (dual-write / CDC / batch) and why, given the freshness requirement you named?
- What happens, step by step, when a row is deleted in the source? Trace it all the way to "document removed from index."
- What is your reconciliation job's cadence and what does it check?
- Sketch (in words or a quick diagram) your alias-swap reindex procedure: what gets built where, what gets verified, what flips, what gets cleaned up.

If you can't answer the delete-path question crisply, that's the real gap in most home-grown search setups — go fix that one first.

## Pitfalls

- **Dual write with no reconciliation.** The single most common production bug in search systems: app writes to DB, tries to write to index, index call fails or times out, nobody notices for weeks until a customer says "I can't find the thing I just made."
- **Forgetting deletes.** Creates and updates get remembered because they're the "happy path" you test. Deletes get forgotten because deleting things isn't what you demo. Explicitly test: create, verify searchable, delete, verify gone.
- **Reindexing in place on a live index.** Mutating the production index while queries are hitting it produces a window of inconsistent, sometimes duplicated, sometimes half-updated results. Always build beside and swap.
- **Conflating "indexed" with "committed."** If your dual-write or CDC path acknowledges success before the index has actually made the document queryable (some engines have their own internal refresh interval — Elasticsearch's near-real-time refresh being the classic example), a test that checks "did indexing succeed" immediately after a write can pass while a search immediately after still returns nothing. This isn't a bug, it's a design tradeoff in the engine — know your engine's refresh/commit interval instead of assuming instant visibility.
- **No lag metric.** Teams that don't instrument time-to-searchable find out about freshness problems from users, not dashboards.
- **Batch job with no idempotency.** If a batch reindex job dies halfway through and you rerun it, make sure re-running is safe (upserts, not blind appends) or you'll get duplicates or partial corruption compounding on itself.
- **Alias never introduced.** If your application queries a hardcoded physical index name, you've made every future reindex a coordinated, riskier migration instead of an atomic pointer flip. Introduce the alias on day one even if you only ever have one index behind it.

## Terms used

- **Source of truth** — the canonical system (usually the primary database) whose data is authoritative; the index is always downstream of it.
- **Denormalized** — data reshaped and duplicated for fast reads (e.g., a search document containing a product's name, category, and seller name inline) rather than kept in separate normalized tables joined at query time.
- **Eventually consistent** — a guarantee that the index will reflect a source change *eventually*, not immediately; the gap is the indexing lag.
- **Dual write** — application code writes to both the database and the search index within the same operation.
- **CDC (Change Data Capture)** — capturing every row-level change from a database's own replication/write-ahead log and streaming it downstream, independent of application code.
- **WAL (Write-Ahead Log)** — Postgres's internal durable log of every change, which CDC tools like logical replication or Debezium read from.
- **Batch reindex** — a scheduled job that re-queries the source and rebuilds or patches the index in bulk, on an interval rather than per-write.
- **Indexing lag** — the time between a write landing in the source of truth and that write becoming visible in search results.
- **Invalidation** — ensuring deleted or updated source data is correctly removed or updated in the index, not just that new data gets added.
- **Alias** — a stable, application-facing pointer name that can be atomically repointed from one physical index to another, used to achieve zero-downtime reindexing.
- **Reconciliation job** — a periodic process that compares index state against source-of-truth state and repairs drift.
- **Refresh interval** — an engine-specific delay between a document being written and it becoming visible to search queries (distinct from indexing lag from the source database — this is lag *inside* the engine itself).

## Going deeper

- Read your specific engine's documentation on refresh/commit semantics (e.g., Elasticsearch's index refresh interval) — this governs whether "written" means "instantly searchable" or "searchable after up to N seconds," and it's a real, engine-specific number worth knowing rather than assuming.
- Look at Debezium's documentation for a concrete, widely used open-source CDC implementation over Postgres/MySQL logs if you want to see this pattern implemented rather than described.
- Read up on the alias/index-swap pattern in whichever engine you use (Elasticsearch and OpenSearch call it "aliases"; check the equivalent primitive in Meilisearch or Typesense) before you need your first zero-downtime reindex under pressure.

## Check yourself

<details>
<summary>Questions</summary>

1. Why is dual-write the riskiest of the three sync strategies, specifically — what failure mode does it have that CDC doesn't?
2. A user deletes a listing and it still shows up in search results, but clicking it 404s. Which pipeline stage most likely failed, and why does this failure tend to go unnoticed?
3. Why can't you safely reindex a live search index in place, and what primitive lets you avoid doing so?
4. Give an example of a feature where batch reindexing alone is an appropriate freshness strategy, and one where it clearly is not. What's the deciding factor?
5. What's the difference between "indexing lag" and an engine's "refresh interval," and why does conflating them lead to false confidence about freshness?

</summary>
<details>
<summary>Answers</summary>

1. In dual-write, the application is responsible for both writes in one request; if the database write succeeds but the index write fails (timeout, engine down), nothing automatically retries or flags it — the two copies silently diverge. CDC doesn't have this failure mode because it reads the database's own committed log after the fact, so it can't miss a committed write; it can only lag behind it.
2. The invalidation/delete path failed — either the delete event was never sent to the index (dual-write call failed or wasn't wired for deletes) or a CDC consumer dropped a delete event. This goes unnoticed because delete paths are rarely tested as rigorously as create paths — teams test "can I find what I just made" far more often than "is what I just deleted actually gone."
3. Because queries are actively hitting the index while it's being rebuilt, and the index would be in an inconsistent mixed old/new state mid-rebuild, producing incorrect or duplicated results for live users. The alias (a stable pointer that can be atomically repointed from the old physical index to a fully-built, verified new one) lets you avoid ever exposing that in-between state.
4. Appropriate: a product catalog or documentation site where content changes daily or less and users don't expect to search for something the instant it's created. Inappropriate: a chat search feature or live inventory view where users expect near-instant searchability of things they just did. The deciding factor is the acceptable gap between "the write happened" and "the write is searchable," driven by user expectation.
5. Indexing lag is the delay between a source-of-truth write and the document existing in the index pipeline at all (network/CDC/batch delay). Refresh interval is a delay internal to the search engine itself between a document being written to the index and that engine making it visible to queries, even once it's fully arrived. Conflating them means a system can look "instant" by CDC/dual-write metrics while still returning stale results because the engine hasn't refreshed yet — or vice versa, you tune away refresh-interval lag and still have unaddressed CDC lag upstream.

</details>
</details>

## TL;DR

| Concept | Takeaway |
|---|---|
| Index vs. source | The index is a denormalized, eventually-consistent copy — never the truth itself |
| Dual write | Simplest, riskiest — app-owned second write can silently fail with no built-in retry |
| CDC | Reads the DB's own replication log; decoupled, async, can't silently miss a committed write |
| Batch reindex | Simple and safe to reason about, but freshness = job interval; good backstop even alongside CDC |
| Indexing lag | Time from write to searchable — instrument it, don't guess it |
| Invalidation | Deletes/updates need explicit handling — the most commonly missed failure mode |
| Reconciliation job | Periodic diff-and-repair between index and source; your safety net against silent drift |
| Zero-downtime reindex | Build the new index beside the old one, verify, then atomically swap an alias — never mutate live |
| Refresh interval | Engine-internal visibility delay, distinct from indexing lag — know your engine's number |
