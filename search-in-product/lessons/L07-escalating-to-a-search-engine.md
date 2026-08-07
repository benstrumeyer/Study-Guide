# When Postgres FTS Stops Being Enough: Dedicated Engines
> Escalate off Postgres only for a named trigger, then pick the lightest engine that clears it.

**Tier:** 7/10 - Escalating to an Engine | **Lesson handle:** `escalating-to-a-search-engine`

## Intuition

You don't upgrade a car because it's old — you upgrade it because it can't do something you now need: tow a trailer, seat eight people, survive a highway commute. Search infrastructure is the same. Postgres full-text search (tsvector, GIN indexes, ts_rank — see Lesson 4) is a genuinely good car. It is not a starter kit you're supposed to grow out of by default. It's a durable choice that a large fraction of production search features never outgrow.

The mistake this lesson exists to prevent runs in both directions. Some teams bolt on Elasticsearch in month two because "real search needs a real search engine," and now they operate a distributed system with zero users who needed it. Other teams grind against Postgres for a year past the point where a named limitation is visibly costing them user trust or engineering time, because migrating feels expensive and nobody wants to be the one who proposes new infrastructure.

The discipline is: name the trigger before you name the tool. If you can't point to a specific capability Postgres structurally lacks — not "it might be slow someday," but a concrete gap you're hitting now — you're not ready to escalate. And once you are ready, the tool choice is not "Elasticsearch, obviously" — it's "the lightest engine that clears the trigger I named."

## What's actually happening

### Why Postgres FTS has a ceiling at all

Postgres full-text search is a real inverted index with real ranking (Lesson 4), so it's tempting to assume it can do everything a dedicated engine does, just a bit slower. That's not quite right — some gaps are architectural, not performance gaps you can index your way out of.

Postgres tsvector/tsquery matching is fundamentally exact-token matching against the lexemes your analyzer produced (Lesson 3). There is no built-in fuzzy-distance layer between the query token and the index — pg_trgm gives you trigram similarity as a bolt-on for substring/fuzzy matching (Lesson 2), but it's a separate index type with separate ranking math, not integrated into ts_rank. Dedicated search engines built typo tolerance into the core matching algorithm from day one — a query token is matched against the index allowing bounded edit distance as part of the same retrieval pass that also scores relevance. That's a difference in kind, not degree.

Faceting has a similar shape. You *can* compute facet counts in Postgres — `GROUP BY category` after your `WHERE ... @@ ...` filter — but at scale, with multiple simultaneous facet dimensions on a large result set, this becomes N extra aggregation queries per search request, each scanning or index-scanning the filtered set independently. Dedicated engines compute multi-dimensional aggregations as a native part of the query response, engineered specifically for "give me matches AND counts-by-category AND counts-by-brand in one round trip, fast, at high cardinality."

Relevance control is about surface area, not correctness. ts_rank gives you weighted fields (A–D) and a formula (Lesson 4, Lesson 5). Dedicated engines expose per-field boosting, function scoring, custom scoring plugins, learning-to-rank hooks, and query-time relevance tuning without a deploy. If your product needs a search relevance team iterating on ranking weekly, Postgres makes every iteration a migration or a stored-procedure change; a dedicated engine makes it a config change.

Load isolation and multi-node scale are operational, not conceptual. Search queries are read-heavy and bursty in a different pattern than your transactional OLTP traffic. Running both on the same Postgres primary means a search traffic spike competes with checkout for buffer cache and connections. Dedicated engines let you scale search nodes independently of your source-of-truth database, and they horizontal-shard by design once a single node's index no longer fits in memory or handles query volume.

### The five named triggers

These are the concrete, nameable reasons to escalate. Notice what's absent: "Postgres feels slow," "I read that Elasticsearch is better," "we might need this later." Those are not triggers.

1. **First-class typo tolerance** — your users routinely misspell queries (product search, people search, anything typed on mobile) and pg_trgm's bolt-on fuzzy matching isn't good enough or isn't integrated with your relevance ranking the way you need.
2. **Faceting at scale** — you need multi-dimensional filter counts (category × brand × price-range × in-stock, all at once) over a large corpus, fast, and the N-query Postgres approach is measurably too slow or too complex to maintain.
3. **Relevance control** — product/business requirements demand tunable, iterable ranking (boost by recency, boost by popularity, A/B test ranking formulas) beyond what ts_rank's weighted fields give you.
4. **Load isolation** — search query volume is large enough, or bursty enough, that it's degrading your transactional database's performance, and read replicas aren't isolating it cleanly.
5. **Multi-node scale** — your corpus or query volume has outgrown what a single Postgres instance's GIN index can serve, and you need horizontal sharding.

Any one of these, on its own, is a legitimate reason to escalate. None of them is "we're a real company now, we need real search."

> **Common misconception:** "We'll need a dedicated search engine eventually, so let's build on Elasticsearch from day one and save ourselves a migration." This inverts the cost. Elasticsearch/OpenSearch requires you to operate a distributed JVM cluster, manage shard/replica topology, handle cluster health and split-brain scenarios, and keep a second datastore in sync with your source of truth — all before you have a single user who needed typo tolerance or faceting at scale. The migration from Postgres FTS to a dedicated engine, when you actually hit a trigger, is a well-trodden path (Lesson 9 covers reindexing without downtime). Paying the operational tax for years on the chance you'll need it is usually the worse trade.

### Picking the lightest engine that clears the trigger

"Dedicated search engine" is not one tool. Once you've named your trigger, the choice among engines is about which one clears that specific bar with the least operational weight, not about picking the most famous name.

```mermaid
flowchart TD
    A["Named trigger?"] -->|"No named trigger"| B["Stay on Postgres FTS"]
    A -->|"Yes"| C{"What's the dominant trigger?"}
    C -->|"Fast to stand up,\nsingle binary,\ngood defaults"| D["Meilisearch or Typesense"]
    C -->|"Complex aggregations,\nlog/analytics overlap,\nexisting JVM/Elastic skills"| E["Elasticsearch or OpenSearch"]
    C -->|"Want zero ops,\nwilling to pay + send data\nto a third party"| F["Managed: Algolia"]
    D --> G["Confirm: does it clear\nthe named trigger?"]
    E --> G
    F --> G
    G -->|"No"| C
    G -->|"Yes"| H["Plan the migration\n(Lesson 9: dual-write/CDC,\nalias swap)"]
```
**Take the trigger to the decision, not the other way around — and confirm the chosen engine actually clears it before committing.**

A rough shape of the landscape, held qualitatively (exact feature parity shifts release to release, so verify current docs before committing):

| Engine | Operational shape | Strong fit when | Watch out for |
|---|---|---|---|
| **Elasticsearch / OpenSearch** | Distributed JVM cluster, you run and tune it (or use a managed offering) | You need deep aggregations, log/analytics overlap, maximum relevance-tuning surface, existing team expertise | Real operational weight — cluster sizing, JVM heap tuning, shard strategy are jobs in themselves |
| **Meilisearch** | Single binary, fast to deploy, typo tolerance and good ranking out of the box | You want engine-grade UX fast (typo tolerance, instant search) without a cluster to run | Smaller ecosystem than Elastic; check current docs for aggregation depth vs. your faceting needs |
| **Typesense** | Single binary, typo-tolerant, built for instant/as-you-type search | Similar profile to Meilisearch — fast setup, good defaults, simpler ops than Elastic | Same category caveat — verify faceting/scale ceilings against your actual trigger |
| **Algolia** | Fully managed SaaS, you send it data and query an API | You want zero infrastructure ops and are fine with a hosted, usage-priced third party | Recurring cost scales with usage; your data leaves your infrastructure — check this against compliance needs |

The pattern across the three lighter options (Meilisearch, Typesense, Algolia) is that they were built search-first, with typo tolerance and fast setup as the point, not a bolt-on. Elasticsearch/OpenSearch were built as general-purpose distributed document stores with search as the flagship use case, which gives them more surface area (aggregations, analytics workloads) at the cost of more to operate. If your trigger is purely "we need real typo tolerance and facets, fast, without a JVM cluster," reaching for Elasticsearch first is usually over-provisioning the same way reaching for any engine before you had a trigger was.

## The workflow (copy this)

1. **Write down the trigger, not the vibe.** One sentence: "Users search product names and consistently mistype them; pg_trgm fuzzy matches but ranks garbage above real matches" is a trigger. "Search feels slow" is not — profile it first; it might be a missing GIN index or an N+1 query, not a Postgres ceiling.
2. **Confirm it's structural, not a Postgres misconfiguration.** Check: right GIN index in place? Query actually using the index (`EXPLAIN ANALYZE`)? Weighted tsvector fields tuned (Lesson 4)? A lot of "Postgres can't do this" turns out to be "Postgres isn't set up correctly for this."
3. **Match the trigger to the table above.** Pick the lightest engine whose stated strengths cover your named trigger. Resist matching to the most popular engine.
4. **Prototype against production-shaped data, not a demo dataset.** Load a real slice of your corpus, run your real queries, check that the trigger is actually cleared — typo tolerance behaves the way you need, facet counts return fast enough, relevance is tunable the way your product needs.
5. **Plan the sync strategy before you migrate, not after.** The new engine needs a way to stay current with your source of truth — dual-write, CDC, or batch reindex (Lesson 9). Decide this as part of the tool choice, not as a surprise afterward.
6. **Migrate incrementally with a fallback.** Build the new index beside Postgres, run both in parallel, compare result quality, then cut over — ideally behind a feature flag so you can roll back to Postgres FTS if the new engine underperforms in production.

## Produce the artifact

Write a one-page **escalation decision record** for a real or hypothetical search feature you're responsible for. Structure:

1. **Current state** — what you're running today (Postgres FTS, or LIKE, or nothing).
2. **The trigger** — one of the five named triggers, stated as a concrete, observed problem (not a hypothetical). Include evidence: a metric, a support ticket pattern, a query log observation.
3. **Why it's structural** — one paragraph explaining why this isn't a Postgres tuning problem (reference `EXPLAIN ANALYZE` output or a specific missing capability).
4. **Candidate engines** — 2-3 engines from the table, each with one sentence on how it clears the trigger and one sentence on its operational cost to you specifically.
5. **Recommendation** — the lightest engine that clears the trigger, and the one thing you'd validate in a prototype before committing.

If you don't have a real search feature to reason about, use this scenario: an e-commerce product catalog of 200K SKUs, users frequently misspell brand names, and the product team wants faceted filtering by category/brand/price-band with counts, all under 100ms.

## Pitfalls

- **Escalating on a hunch instead of a trigger.** "We're scaling, we should probably move to Elasticsearch" is not a decision, it's an anxiety. Make the trigger concrete before touching infrastructure.
- **Treating "dedicated search engine" as one tool.** Defaulting to Elasticsearch because it's the name everyone knows, when your actual trigger (typo tolerance, fast setup) is better served by Meilisearch or Typesense with far less operational weight.
- **Skipping the "is this actually a Postgres misconfiguration" check.** Missing GIN index, unweighted tsvector, sequential scan hiding in the query plan — diagnose before you conclude Postgres can't do it.
- **Migrating relevance behavior along with infrastructure and being surprised when rankings change.** A new engine's default BM25-style ranking (Lesson 5) will not reproduce your tuned ts_rank weights out of the box; plan to re-tune, don't assume parity.
- **No sync strategy at migration time.** Standing up a new engine's index once, as a one-time export, and discovering weeks later it's silently stale because nothing kept it current (Lesson 9 covers this properly).
- **No fallback path.** Cutting over fully before validating the new engine in production traffic, with no way to roll back to the Postgres path if the new engine underperforms or misbehaves.
- **Choosing a managed SaaS engine (Algolia) without checking data residency/compliance requirements** — your search data now lives on a third party's infrastructure.

## Terms used

- **tsvector / tsquery** — Postgres's full-text search types; see Lesson 4.
- **GIN index** — the index type Postgres uses to make tsvector lookups fast; see Lesson 4.
- **pg_trgm** — Postgres's trigram-similarity extension, a fuzzy-matching bolt-on distinct from full-text search; see Lesson 2.
- **ts_rank** — Postgres's built-in relevance scoring function for tsvector/tsquery matches; see Lesson 4.
- **BM25** — the ranking algorithm most dedicated engines use by default, refining TF-IDF with term-frequency saturation and length normalization; see Lesson 5.
- **Facet / faceted search** — filter dimensions shown alongside results with live counts (e.g., category, brand, price range); covered in depth in Lesson 8.
- **Typo tolerance** — matching queries to index terms within a bounded edit distance, built into a dedicated engine's core matcher; covered in depth in Lesson 8.
- **Load isolation** — running search query traffic on infrastructure separate from your transactional (OLTP) database so each doesn't degrade the other.
- **CDC (change data capture)** — a mechanism for streaming source-of-truth database changes into a search index to keep it current; see Lesson 9.
- **Shard / sharding** — splitting a search index across multiple nodes so no single node has to hold or serve the entire corpus.

## Going deeper

- Read Postgres's own full-text search documentation section on limitations to see what the maintainers themselves consider out of scope for tsvector/tsquery.
- Read the "when to use Elasticsearch" or equivalent architecture-decision guidance published by each engine vendor (Elastic, Meilisearch, Typesense, Algolia) — compare how each frames its own sweet spot; vendors are unreliable on their competitors' weaknesses but reasonably honest about their own target use case.
- If you operate a production Postgres search feature, run `EXPLAIN ANALYZE` on your slowest real search query before ever reading another word about Elasticsearch. Most "we need to escalate" conversations should start there.
- Lesson 9 (Indexing Pipeline and Freshness) is the direct sequel to this lesson — read it before you actually migrate, since the sync strategy is where most engine migrations quietly fail.

## Check yourself

<details>
<summary>Questions</summary>

1. Name the five triggers that justify escalating off Postgres FTS to a dedicated search engine. What do they have in common structurally?
2. A teammate says "we should move to Elasticsearch because our product is getting more popular." Is this a valid trigger? What would you ask them to find out?
3. Why doesn't pg_trgm give Postgres the same typo tolerance a dedicated engine has, even though both involve fuzzy matching?
4. You've confirmed a real trigger: you need fast multi-dimensional facet counts over 5 million documents. Walk through how you'd choose between Elasticsearch and Meilisearch for this specific trigger.
5. What's the first thing you should verify before concluding Postgres "can't handle" your search workload?

</summary>
<details>
<summary>Answers</summary>

1. First-class typo tolerance, faceting at scale, relevance control, load isolation, multi-node scale. In common: each is a structural gap — something Postgres FTS's architecture doesn't do natively (typo tolerance, deep aggregations, pluggable ranking) or an operational ceiling (single-node capacity, shared load with OLTP traffic) — not a performance tweak you can index your way past.
2. Not on its own — "getting more popular" is not a named capability gap. Ask: which specific thing is failing or about to fail? Slow queries (profile them — might be a missing index)? Users complaining about typo handling? Facet queries timing out? Search traffic competing with checkout for database resources? Popularity might eventually produce a real trigger (load isolation, multi-node scale) but you need the concrete symptom, not the growth narrative.
3. pg_trgm is a separate, bolt-on index type with its own similarity scoring, not integrated into the tsvector/tsquery/ts_rank pipeline — so you can't get fuzzy matching and weighted relevance ranking in the same scored query the way dedicated engines do, where bounded-edit-distance matching is built into the core retrieval-and-scoring pass from the start.
4. Both can technically do it, but check operational cost against the trigger: Meilisearch is a single binary, fast to deploy, and built with facets/typo-tolerance as core features — likely enough if your needs are "counts by a few dimensions, fast, no cluster to run." Elasticsearch offers deeper, more flexible aggregation capabilities and would be justified if your faceting needs go beyond straightforward count-by-dimension into complex nested aggregations, or if you have existing Elastic expertise/infrastructure. The decision is: does Meilisearch's aggregation depth clear your specific 5M-document, multi-dimension bar? Prototype before assuming you need Elastic's extra weight.
5. Run `EXPLAIN ANALYZE` on the actual slow query — confirm the right GIN index exists and is being used, and that your tsvector fields are properly weighted (Lesson 4). Most perceived Postgres search ceilings turn out to be a missing index or an unoptimized query, not a structural limitation.

</details>
</details>

## TL;DR

- Escalate off Postgres FTS only for a **named trigger**: typo tolerance, faceting at scale, relevance control, load isolation, or multi-node scale — never for a vibe.
- Before concluding Postgres "can't do it," check that it's actually configured right (`EXPLAIN ANALYZE`, correct GIN index, weighted tsvector fields).
- pg_trgm fuzzy matching is a bolt-on, not integrated relevance-aware typo tolerance — that's a structural, not tunable, gap.
- Faceting at scale in Postgres means N extra aggregation queries; dedicated engines compute multi-dimensional facets natively.
- "Dedicated search engine" is not one tool — Elasticsearch/OpenSearch, Meilisearch, Typesense, and managed Algolia have different operational weights; pick the lightest one that clears your specific trigger.
- Elasticsearch/OpenSearch: most power and surface area, most operational weight (distributed JVM cluster).
- Meilisearch/Typesense: fast single-binary setup, typo tolerance and facets built in from the start, lighter ops.
- Algolia: zero infrastructure, usage-based cost, your data leaves your infrastructure — check compliance fit.
- Plan the sync strategy (dual-write, CDC, batch reindex — Lesson 9) as part of the tool decision, not after migrating.
- Migrate incrementally with a fallback path; don't cut over fully before validating the new engine against production-shaped data and queries.
