---
title: "Search in Product: Debugging at Staff Level"
tags: [search, search-in-product, debugging, full-text-search, information-retrieval, study-guide]
---

# Search in Product: Debugging at Staff Level

> How to go from "search is broken" to a named, located fault — across a stack where nothing errors, the machinery is invisible, and the bug is often that the code did exactly what you told it.

Search debugging is uniquely disorienting because search rarely *fails*. It returns a list. The list is wrong — missing the thing the user wanted, or ordering it below junk — but there is no exception, no 500, no stack trace, no red in the logs. Every layer politely returns *something*. The analyzer transformed the text (into terms that don't match). The ranker scored the results (badly, but confidently). The index served a copy (that's three hours stale). Your job is to find, among all these things that "worked," the one that lied. This playbook is the staff-level method for doing that fast, and it maps onto the escalation ladder in [concepts.md](./concepts.md): the failure you're chasing depends heavily on which rung you're standing on.

## How this layer fails — a taxonomy

Search has a small number of characteristic failure modes, and naming them is half the diagnosis, because each points at a different instrument in [tools.md](./tools.md).

- **Analyzer mismatch (the silent recall killer).** Index-time and query-time analysis differ, or a stop-word / stemmer / accent-folding step eats a meaningful term. Symptom: "it exists but search can't find it," zero errors. The single most common real search bug, and the one people waste the most time on because they look at ranking code when the term never matched in the first place.
- **The `LIKE` latency cliff.** A leading-wildcard substring query (Rung 2) that seq-scans (Rung 4's cure is the fix). Fine forever in dev, then a corpus milestone turns search into your slowest endpoint overnight.
- **Relevance-config faults.** The ranker did exactly what it was configured to do: a field weighted wrong, a stale boost now dominating, `ts_rank`'s simpler model or BM25's length normalization behaving as designed against your intuition. Nothing is "broken"; the config is wrong.
- **Freshness / sync faults.** The index is a derived, eventually-consistent copy (Rung 9). Dual-write drift silently drops a document; CDC lag delays visibility; a batch reindex is stale between runs. Masquerades perfectly as a search bug when it's a data-pipeline bug.
- **Alias / reindex faults.** A zero-downtime reindex built a new index and the alias never flipped, or flipped to a half-built one. Search is querying yesterday's index, or an incomplete one, with total confidence.
- **Query-parsing faults.** User input becomes a `tsquery` (or engine query) that doesn't mean what they typed — an unescaped operator, a phrase that became an AND, a special character that errored the parse and silently returned nothing.
- **UX-layer faults.** The backend is perfect; the *perceived* bug is client-side (Rung 6): a race where a slow earlier response overwrites a newer one because request cancellation is missing, or debounce firing the wrong query. Users report "search shows the wrong results" and the backend logs are clean because the backend was never wrong.

## The triage sequence — the first 15 minutes

Order matters because these steps are cheap-to-expensive and because each one *excludes* whole classes of cause, so you never debug the ranker for a bug that lives in the analyzer.

1. **Reproduce with the exact query, verbatim.** Get the literal string the user typed, including case, punctuation, and trailing spaces — not your paraphrase of it. Search bugs live in the exact bytes; "headphones" reproduces fine while the user's actual "Headphones " (trailing space, or a smart-quote apostrophe) is the whole bug. Reproduce against production data, because relevance is a property of the corpus, not just the query.
2. **Decide recall or ranking — the fork that halves the problem.** Is the wanted result *missing entirely*, or *present but ranked too low*? This is the most important question in search debugging because the two failures live in completely different layers. **Missing → analyzer or index** (matchability). **Present but low → ranker config** (scoring). Ask it first and you cut the search space in half before touching a tool.
3. **If missing: run the term through the analyzer.** `ts_debug` or the engine's analyze endpoint, on both the query term and the document's field, and compare. This resolves analyzer-mismatch and stop-word/stemmer faults in one look. If the term survives analysis and *should* match but doesn't, the fault is not in search — go to step 4.
4. **If the term matches but the doc is absent: check the index copy.** Doc count vs. source of truth, indexing lag, and which index the alias points at. This catches sync drift, reindex/alias faults, and freshness lag — the "search bug" that's actually a data-pipeline bug.
5. **If present but ranked wrong: pull the score explain.** For the mis-ranked result and the one that should win, diff the breakdowns. Field weights, stale boosts, and length normalization surface here as arithmetic, not opinion.
6. **If none of that reproduces server-side: suspect the client.** Clean backend logs plus a user who swears the results were wrong points at a Rung 6 race — missing request cancellation letting a stale response win. Reproduce with network throttling and fast typing.

The discipline is that you never skip step 2. Almost every wasted search-debugging afternoon is someone tuning weights (a ranking fix) for a bug where the result was never in the candidate set (a recall fault) — or reindexing (a recall fix) for a result that was there all along, just buried.

## Localizing the fault — cutting the search space in half

The recall-vs-ranking fork is the master bisection, but there are sharper cuts within each branch.

- **Bisect the analysis pipeline stage by stage.** When a term won't match, don't guess which stage ate it — walk the pipeline: does it survive tokenization? Lowercasing? The stop-word list? The stemmer? `ts_debug` shows the whole chain at once; the stage where your term turns into something unexpected is the fault. This turns "the analyzer is wrong" into "the stop-word list is eating 'US'."
- **Bisect matching from ranking by forcing a flat score.** Query with ranking disabled or ignored — just "does this document appear in the raw match set at all?" If yes, the bug is 100% in ranking; if no, it's 100% in matching. This is the programmatic version of step 2 and it's decisive.
- **Bisect the index against the source of truth by ID.** Take the specific document that "can't be found," look it up by primary key directly in the search index (not via search — by ID). Present in the index but not in results → matching/analysis bug. Absent from the index entirely → sync/freshness bug. This one lookup cleanly separates "search can't rank it" from "search never had it."
- **Bisect config changes by time.** "Search was fine last week" plus a config-versioned analyzer/synonym/boost history (see the setup section of [tools.md](./tools.md)) lets you bisect deploys. Relevance regressions cluster hard around config changes and engine upgrades; the diff that changed the analyzer is usually the diff that broke recall.
- **Bisect the corpus by size to find the latency cliff.** If search is slow, `EXPLAIN ANALYZE` against progressively larger data snapshots finds the exact row count where the plan flips to a seq scan. That inflection point *is* the bug and tells you whether you've hit the Rung 2 ceiling.

## The hard bugs

These are the classics that eat days. Each has a signature and a cornering move.

- **The heisenbug of eventual consistency.** "I created it and search can't find it" — but by the time you investigate, the index has caught up and it's findable, so it "works on your machine." The bug is real; it's *indexing lag* (Rung 9), and it hides because the window is short. **Corner it:** stop trying to reproduce the missing state and instead *measure the lag directly* — timestamp a write, poll search for it, record the delay. If the lag is real and matters, the fix isn't in search; it's read-through-to-primary for just-written records, or a faster sync path. Never "fix" this by adding retries in the UI.
- **The prod-only ranking regression.** Relevance is a function of the whole corpus (IDF depends on how many documents contain a term), so ranking that's perfect against dev's 500 rows can be wrong against prod's 5 million — a term that's rare and discriminating in dev is common and downweighted in prod. **Corner it:** never trust relevance judged on non-prod data. Reproduce ranking bugs against a production-scale corpus, and read the score explain's IDF component specifically.
- **The stale-response race.** The user types "sony", then "sony bluetooth"; the first query is slower and its response lands *after* the second, overwriting the correct results with stale ones (Rung 6). Intermittent, timing-dependent, invisible in backend logs because both queries were answered correctly. **Corner it:** it's not a search bug, it's a missing request-cancellation / response-ordering guard on the client. Reproduce with throttled network and fast typing; fix by cancelling in-flight requests or tagging responses and dropping any that arrive out of order.
- **The analyzer-upgrade whole-corpus regression.** An engine or dictionary upgrade subtly changes stemming or tokenization, and now a slice of the corpus matches differently — recall quietly drops across many queries at once. No single query looks catastrophically broken, so no one ticket captures it; the zero-result *rate* creeps up. **Corner it:** this is why the domain-landmine analyzer fixture and the zero-result-rate alert (see [tools.md](./tools.md)) exist. Diff analyzer output for your fixture terms across the upgrade; the aggregate metric, not any single query, is your detector.
- **The synonym / boost blast radius.** A rule added to fix one query ("nyc" → "new york") silently degrades a dozen others, because relevance changes are global, not local. Feels fixed to whoever added it; quality drops for everyone else. **Corner it:** never judge a relevance rule on the query that motivated it. Run the full golden set through the eval harness before and after, and watch *which* queries regress — the blast radius is only visible in aggregate.

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves the wasted afternoon.

- **"The ranking is broken" when the result isn't in the candidate set at all.** The single most expensive false trail. It *feels* like a ranking problem (the thing isn't where I expect), so people tune weights for hours — but it was a recall/analyzer fault and no amount of ranking tuning can rank a result that was never matched. The recall-vs-ranking fork (triage step 2) exists to kill this trail.
- **"Search is slow" blamed on the engine when it's the client.** Debounce and network round-trips (Rung 6) are often where perceived latency lives. Profiling the backend shows fast queries and sends you chasing a phantom; the fix is client-side.
- **"Search is down" that's actually zero *relevant* results.** A query returning nothing feels like an outage but is often a working system correctly finding no matches — a missing synonym or an over-aggressive filter, not a failure. Check the zero-result page and the filters before you page the on-call.
- **A slow faceted page blamed on the search query.** The *query* is instant; the *aggregations* computing live facet counts (Rung 8) own the time. Optimizing the query does nothing. The profiler points at the real half.
- **"Postgres FTS can't handle our scale" as premature escalation.** Slowness that's actually a missing GIN index, a mismatched analyzer expression defeating the index, or stale statistics — not a genuine outgrowing of Postgres (Rung 7). People reach for Elasticsearch when `EXPLAIN ANALYZE` would have shown a one-line fix. Always confirm the named escalation trigger before adding a whole system.
- **A stale result blamed on the ranker.** It's not ranked wrong; it's the *old version* of the document, served from a lagging or drifted index. A freshness fault wearing a ranking costume. Look it up by ID in the index and compare to source before touching relevance.

## When to stop debugging — mitigate first, preserve evidence

Search degradation is rarely a hard outage, which tempts endless root-causing while users quietly suffer. The staff judgment is to separate *stabilize* from *diagnose* and do them in that order when users are hurting.

**Stabilize first when:** the zero-result rate spiked after a deploy, a relevance change made quality visibly worse for many users, or a reindex went wrong. In all three the fastest cure is a **rollback**, and search has an unusually clean one: if you've kept the previous index alive (Rung 9's build-beside-and-swap pattern), **flip the alias back** — search returns to the last-good state in one atomic operation while you investigate at leisure. Likewise, roll back an analyzer/synonym/boost config change rather than forward-fixing it under pressure. Mitigation over root-cause is not defeat; it's the recognition that a live user-facing quality regression is an incident, and incidents are stopped first and explained second.

**Keep root-causing when:** the fault is narrow (one query, one document), there's no user-visible fire, or the cause is already localized and a forward fix is as fast as a rollback. A single mis-ranked query does not justify an alias flip.

**Preserve evidence while you stabilize** — the discipline that lets rollback *not* destroy your ability to learn:
- Before flipping the alias back, **snapshot the doc count, mapping/analyzer config, and a few score explains from the bad index.** Once you repoint the alias, the broken state is still physically there — don't delete that index until you've root-caused. It's your only copy of the crime scene.
- **Capture the exact failing queries from analytics** before the traffic pattern moves on. The user who found the bug won't file a second ticket.
- **Record the config version / deploy SHA** that was live during the regression, so the bisect (localizing, above) has a fixed endpoint.

The whole point: because search fails silently and its state is transient (lag catches up, the corpus shifts, the alias moves), the evidence evaporates faster than in most systems. A staff engineer stabilizes fast *and* freezes a snapshot of the failure in the same motion, so mitigation buys calm without buying amnesia.

## See also

- [tools.md](./tools.md) — the instruments each triage step reaches for, and the setup that makes silent failures audible
- [concepts.md](./concepts.md) — the escalation ladder and the terminology every failure mode is named against
- [../query-optimization/_index.md](../query-optimization/_index.md) — for the `EXPLAIN ANALYZE`, index-usage, and seq-scan-cliff half of search performance
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline these domain-specific moves specialize
- [../llm-app-patterns/_index.md](../llm-app-patterns/_index.md) — when the same retrieval spine feeds an LLM instead of a human, and the failure modes shift to faithfulness (Rung 10's RAG boundary)
