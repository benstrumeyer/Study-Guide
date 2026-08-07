---
title: "Search in Product: Tools"
tags: [search, search-in-product, tools, full-text-search, information-retrieval, study-guide]
---

# Search in Product: Tools

> The staff engineer's instrument panel — the handful of instruments that turn "search feels bad" into a named, located, fixable fault.

Search is the rare product surface where the same three-word bug report — *"search is broken"* — can mean a sequential scan melting your database, an analyzer silently eating half the corpus, a ranker doing exactly what it was told to do (badly), or a user who typed something no one anticipated. You cannot reason your way from the symptom to the cause; the layers are too stacked and too much of the machinery is invisible. The staff move is to keep a small kit of instruments that each answer *one* precise question, and to know which one to reach for before the complaint even finishes loading. This is the instrument panel for the escalation ladder in [concepts.md](./concepts.md) — most of these tools apply at every rung, but they light up different lies at different altitudes.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **`EXPLAIN ANALYZE`** (Postgres) | Is this query using the index, or scanning every row? | Search got slow; latency scales with corpus size; you suspect the leading-wildcard `LIKE` trap |
| **Analyzer inspection** (`ts_debug`, engine `_analyze`) | What terms does my text *actually* become? What can ever match? | "It exists but search can't find it"; nothing matches; C++/US/product-code weirdness |
| **Score explain** (`ts_rank` breakdown, engine explain) | *Why* did this result rank here, and that one there? | "The ranking is wrong"; the right answer is on page 3; a bad result sits at #1 |
| **Query profiler** (engine profile, `pg_stat_statements`) | Where is the latency actually spent — retrieve, rank, aggregate, or render? | p95 is bad but you don't know which stage owns it; faceted pages crawl |
| **Offline eval harness** (golden set → NDCG/MRR) | Did my last relevance change make search better or worse *overall*? | Before/after any analyzer, synonym, boost, or engine change |
| **Search analytics** (query logs, zero-result rate, CTR) | What are users actually typing, and where are they silently failing? | Always-on; the single highest-signal, most-neglected instrument |
| **Index & alias inspection** (doc counts, mapping, lag) | Is the index healthy, complete, current, and pointed at the right place? | Freshness complaints; "I just created it and can't find it"; post-reindex |

## Core tools, deeply

### `EXPLAIN ANALYZE` — the truth about whether search touches the index

The tutorial uses `EXPLAIN` to admire a query plan. You use `EXPLAIN ANALYZE` to catch your search doing the one thing it must never do at scale: a **sequential scan**. This is the instrument that exposes the Rung 2 ceiling in cold numbers. A `LIKE '%term%'` with a leading wildcard, or a `to_tsvector(...)` computed on the fly instead of read from a stored GIN-indexed column, will show up as a `Seq Scan` whose cost climbs linearly with row count — fine in your 5,000-row dev database, a cliff in production's 5 million.

**How a staff engineer actually uses it:** you don't run it once on a fast query and nod. You run it against *production-scale* data (a restored snapshot, not a toy table), because the plan itself changes with size — Postgres will happily use a seq scan when statistics say the table is tiny and switch to the index only when it grows, so a query that "uses the index" in dev can regress silently in prod. You read three things: the scan type (`Bitmap Index Scan` on your GIN index is what you want, `Seq Scan` is the alarm), the **actual** rows-and-time versus the estimate (a wild divergence means stale statistics — run `ANALYZE`), and whether a `Sort` node is doing the ranking work in memory on a huge intermediate set.

**Power move:** when a search query mysteriously ignores your GIN index, check whether the query's analyzer configuration matches the index's. A GIN index built on `to_tsvector('english', body)` will not serve a query written as `to_tsvector('simple', body) @@ ...` — the expressions must match exactly, and `EXPLAIN` showing a seq scan on an indexed column is often this mismatch, not a missing index.

**Blind spot:** it tells you the query is *fast*, never that it is *right*. A perfectly index-accelerated query that returns garbage results looks flawless here. It measures mechanism, not relevance.

### Analyzer inspection — seeing the terms that actually exist

This is the most under-used instrument relative to how many bugs it solves, because the analysis pipeline (Rung 3) is completely invisible: your document says "C++ developer," your search for "C++" returns nothing, and there is no error anywhere — the analyzer quietly turned both sides into terms that don't meet. Analyzer inspection makes the invisible visible. In Postgres, `ts_debug('english', 'your text here')` shows you exactly how each token is classified and what lexeme it reduces to (or that a stop-word list ate it). Dedicated engines expose the same capability through an analyze endpoint that takes a string and an analyzer and returns the resulting token stream.

**How a staff engineer actually uses it:** you run the *same* string through the analyzer for both the index side and the query side and compare, because the golden rule is that the two must be identical and the classic bug is that they aren't. When a user reports "search can't find X," your first move isn't to read code — it's to run X through the analyzer and see whether the term you expect even survives. Half the time the answer is right there: the stop-word list swallowed the meaningful token, the stemmer mangled a domain word, or an accent-folding step you forgot collapsed two things that should stay distinct.

**Power move:** keep a tiny fixture list of your domain's known analyzer landmines — product codes, "C#", "US", "Node.js", hyphenated SKUs — and run them through the analyzer as a check *every time you change analyzer config or upgrade the engine*. Analyzer behavior shifts under version upgrades, and this fixture catches a whole-corpus regression before your users do.

**Blind spot:** it shows you what a term becomes, not whether users search for that term at all, and not how results rank once they match. It explains *matchability*, full stop.

### Score explain — why this result sits where it does

"The ranking is wrong" is the most common and least actionable search complaint, and score explain is how you make it actionable. Every serious ranker can tell you *why* it scored a document the way it did. `ts_rank` / `ts_rank_cd` let you select the rank value alongside results so you can see the numbers. Dedicated engines go further, returning a full scoring breakdown — the per-term contributions, the IDF, the length normalization, the boosts — that maps directly onto the BM25 levers from Rung 5.

**How a staff engineer actually uses it:** when a user says the wrong thing ranks first, you pull the explain for *both* the result that's wrongly on top and the result that should be, and you diff the breakdowns. Usually the story is immediate and unglamorous: the bad result matched in a field you weighted A when you meant D, or a boost you added months ago for one use case is now dominating, or the "wrong" result is short and BM25's length normalization is doing exactly what it should while your intuition disagrees. The explain turns an argument about taste into an inspection of arithmetic.

**Power move:** when you're tuning weights or boosts, don't eyeball the result list — it's confirmation-bias bait. Pull explains for a fixed handful of your golden queries before and after the change and watch the *numbers* move. You'll catch the boost that fixed one query by quietly wrecking five others.

**Blind spot:** it explains the score under the *current* config perfectly, which means it will confidently justify a ranking that's bad because the config is bad. It answers "why this order given these rules," never "are these the right rules." Pair it with the eval harness.

### Query profiler — locating the latency

When p95 search latency is bad, the profiler answers the only question that matters: *which stage?* Retrieval, ranking, aggregation for facets, or rendering. Dedicated engines expose a per-query profile that times each internal phase; on Postgres, `pg_stat_statements` aggregates execution stats across all search queries so you can see which query shapes dominate total time, and per-query timing plus `EXPLAIN ANALYZE` localizes within one.

**How a staff engineer actually uses it:** you resist the reflex to "add a cache" before you know where time goes. Faceted search pages (Rung 8) are the classic case — the query is instant and the *aggregations* computing live facet counts over a large filtered set are the whole cost, which points at a completely different fix (pre-computed facets, a lighter aggregation, or the escalation trigger that says this workload has outgrown Postgres). The profiler stops you from optimizing the fast half.

**Power move:** profile the *slow* queries specifically, not the average. Search latency distributions are brutally long-tailed — the mean looks fine while the users typing rare multi-term queries with deep pagination are having a terrible time. Capture the actual slow production queries from your analytics and profile *those*.

**Blind spot:** it sees the time inside the engine. It's blind to the debounce, request cancellation, and network round-trips on the client (Rung 6), which is often where the *perceived* slowness actually lives.

### Offline eval harness — the only honest before/after

Every relevance change feels like an improvement to the person who made it, because they tested it on the one query that motivated it. The eval harness is the discipline that replaces that feeling with a number. You maintain a **golden query set** — real queries paired with their known-good results — and compute **NDCG** and **MRR** (Rung 10) across the whole set before and after any change. This is the instrument that separates relevance engineering from relevance guessing.

**How a staff engineer actually uses it:** you treat the golden set as a test suite for relevance and gate changes on it. The move isn't to chase a higher aggregate score blindly — it's to watch *which* queries regress. A synonym rule or analyzer tweak that lifts the average while tanking three specific queries is usually a bad trade you'd never have seen from the average alone. The harness turns "I think this is better" into "NDCG up 4 points, two queries regressed, here's why that's acceptable."

**Power move:** seed the golden set from your search analytics, not your imagination — take the actual top queries and the actual zero-result queries, and judge those. A golden set built from real traffic protects the searches that actually happen; one built from a whiteboard protects hypotheticals.

**Blind spot:** it's only as good as the judgments in it, it goes stale as the corpus and user intent drift, and it measures aggregate relevance, not the live behavioral truth of whether users click. It's the offline half; analytics is the online half.

### Search analytics — what users actually do and where they fail

If you keep exactly one instrument always-on, keep this one. Query logs plus a few derived metrics — **zero-result rate**, click-through rate, top queries, top *zero-result* queries — are the highest-signal, cheapest, most-neglected tool in the whole domain. They tell you the truth the other instruments can't: what real humans type, and where they silently give up. A large fraction of searches return nothing (Rung 6), and this is the only place you'll ever see which ones.

**How a staff engineer actually uses it:** the top-zero-result-queries report is a prioritized backlog handed to you for free. Users repeatedly searching a term that returns nothing is either a missing synonym, an analyzer eating the term, or a genuine catalog gap — and the frequency tells you exactly what to fix first. You also watch zero-result *rate* as a health metric that moves when you break something: a deploy that quietly changed the analyzer shows up as a zero-result spike hours before anyone files a ticket.

**Power move:** instrument the *click position* of results users choose, not just that they clicked. If users consistently click result #4, your ranker is systematically wrong in a measurable direction, and that signal can feed reranking. Clicks are the online relevance judgment the eval harness approximates offline.

**Blind spot:** it's pure behavior with no explanation — it tells you *that* a query fails, never *why*. It hands the "what" to the analyzer inspector and the score explainer to turn into a "why."

### Index & alias inspection — is the copy honest and current

Once search lives in a dedicated engine (Rung 7+), the index is a denormalized, eventually-consistent *copy* (Rung 9), and this instrument answers whether that copy is complete, fresh, and live. You inspect document counts against the source of truth (a mismatch means indexing dropped writes), the current mapping/schema and analyzer config, indexing lag, and — critically — which physical index the serving **alias** actually points at.

**How a staff engineer actually uses it:** on any freshness complaint ("I created it, search can't find it"), you check doc count and lag *before* touching ranking or analysis, because a fault in the sync pipeline masquerades perfectly as a search bug. After a zero-downtime reindex, you verify the alias flipped to the new index and the doc count matches before you celebrate — a reindex that built a perfect new index and forgot to swap the alias is a silent no-op.

**Power move:** continuously reconcile source-of-truth row count against index doc count and alert on drift. Dual-write drift (Rung 9) is invisible until a user hits the one missing document; a standing count-diff turns a mystery incident into a dashboard you already watch.

**Blind spot:** it verifies the index *exists and is current*. It says nothing about whether the analyzer and ranker operating on that healthy index produce good results.

## Choosing under pressure — which instrument first

- **"Search is slow."** → `EXPLAIN ANALYZE` (or the engine profiler) first. Confirm index usage and locate the stage before you touch anything. Never cache before you profile.
- **"It exists but search can't find it."** → Analyzer inspection first — run the term through the analyzer on both sides. If the term survives and still doesn't match, *then* check index doc count and lag (the sync pipeline, not search, may have dropped it).
- **"The ranking is wrong / bad result at the top."** → Score explain on the offending pair first, to see the arithmetic. Then confirm any fix against the eval harness, because "fixing" one query usually breaks others.
- **"Search quality is generally bad and I don't know where to start."** → Search analytics first. Top zero-result queries and click positions turn a vague vibe into a ranked, specific worklist.

## Setup that pays rent

The incident is not the time to add logging — and search's failures are exactly the kind you cannot reconstruct after the fact, because a bad ranking leaves no stack trace and a swallowed term throws no error. Instrument *before* you need it:

- **Log every query, its result count, and the clicked position** from day one. This single stream powers zero-result rate, CTR, click-position, and your golden set. Retrofitting it after a quality complaint means you're blind for exactly the window you most need sight.
- **Stand up the golden-set eval harness before your first relevance change, not after your first regression.** Even ten judged queries beats zero. Without it, every tuning change is a coin flip you can't score.
- **Alert on zero-result rate and (in a dedicated engine) on index-vs-source doc-count drift and indexing lag.** These are your early-warning system for analyzer regressions and sync-pipeline failures — the two classes of bug that are otherwise invisible until a user trips over them.
- **Pin and version-control your analyzer configuration and keep a fixture of domain landmine terms** (product codes, "C++", "US", hyphenated SKUs) that you run through the analyzer on every config change or engine upgrade. Analyzer behavior drifts under upgrades, and this fixture is a whole-corpus-regression tripwire.
- **Keep `EXPLAIN ANALYZE` runnable against production-scale data**, via a restored snapshot. Query plans change with corpus size, so a plan validated only against dev data is a plan you haven't actually validated.

The pattern across all five: search fails *silently*, so the staff move is to manufacture the signals — query logs, eval scores, drift alerts, analyzer tripwires — that make the silence audible before it becomes an incident. For turning those signals into a diagnosis under fire, see [debug.md](./debug.md).
