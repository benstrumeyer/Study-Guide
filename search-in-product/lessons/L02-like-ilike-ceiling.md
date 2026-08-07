# LIKE, ILIKE, and the Trigram Stopgap
> Substring matching gets you a "does this text appear" filter, not search — and pg_trgm makes that filter fuzzy without ever making it search.

**Tier:** 2/10 - LIKE and Its Ceiling | **Lesson handle:** `like-ilike-ceiling`

## Intuition

Every product with a search box that shipped in an afternoon shipped it the same way: `WHERE name ILIKE '%' || :q || '%'`. It works. You type "coff," you get "Coffee Table," you ship it, you move on. This is the correct first move — not a mistake to feel bad about. The mistake is not knowing, later, exactly why it stops being enough.

`LIKE` and its case-insensitive cousin `ILIKE` answer one question: does this pattern appear as a substring inside this column? That's it. It's a text-matching primitive, not a search system. A search system has to answer a harder question — of everything that matches, what's the best match — and `LIKE` has no opinion on that at all. It treats "the theory of relativity" and "relativity" as equally good matches for the query "relativity," because from `LIKE`'s point of view they're both just "yes, found it."

Think of `LIKE` as a flashlight and search as a librarian. The flashlight tells you whether the word is somewhere on the page. The librarian tells you which of the thousand books in the building is what you actually meant, ranks them, and tolerates you misspelling the author's name. You can build a decent product with a flashlight for a surprisingly long time — that's lesson 4's territory (Postgres full-text search) — but `LIKE` alone isn't even the flashlight with batteries that last. It's the flashlight with four specific, structural, un-patchable defects, and this lesson is about knowing exactly what they are so you can recognize the moment you've hit them.

## What's actually happening

### The four structural limits

`LIKE`/`ILIKE` do pattern matching against raw stored text, at query time, with no precomputed structure to help. That single fact produces four separate failures — not overlapping variations of one failure, four genuinely distinct problems:

**1. No ranking.** SQL's `WHERE` clause is a boolean filter. A row either matches the pattern or it doesn't; there is no third value meaning "matches pretty well." If your query "sql" matches both a document titled "SQL" and a 4,000-word article that happens to mention "sql" once in a footnote, `LIKE` returns both with equal standing. You can `ORDER BY` something afterward — `LENGTH(title)`, `created_at`, alphabetically — but that's you inventing a proxy for relevance, not the database computing one. There's no term frequency, no notion that a query term appearing in the title matters more than the same term buried in paragraph six.

**2. No index on leading wildcards.** A standard B-tree index on a text column is sorted, which means it can jump straight to entries starting with a given prefix — `WHERE name LIKE 'coff%'` can use that index efficiently, scanning only the "coff..." region of the sorted tree. But `WHERE name LIKE '%coff%'` cannot: the match could start anywhere in the string, so there's no sorted position to jump to. Postgres has to walk every row and check each one — a full sequential scan. On a table with thousands of rows this is a minor inefficiency you won't notice. On a table with millions, it's a query that takes the site down. And "search box that matches anywhere in the text" is exactly the leading-wildcard case, because users don't type from the start of the field — they type "coff" hoping to match "Local Coffee Table" not just "Coffee Table Local."

**3. No word-sense.** `LIKE` matches character sequences, not words. It doesn't know where word boundaries are, doesn't stem, doesn't understand that "running," "runs," and "ran" are forms of the same concept. Two consequences, both bad, pulling in opposite directions:
   - **False positives across word boundaries:** searching "cat" matches "con**cat**enate," "s**cat**ter," "voca**t**ional" — anything containing the raw substring, regardless of whether it's a word at all.
   - **False negatives across word forms:** searching "run" does not match a row containing only "running." A human considers those the same search intent; `LIKE` considers them unrelated strings.

**4. No typo tolerance.** `LIKE` is exact-character matching (modulo case with `ILIKE`). "hte" does not match "the." One transposed letter and the query returns nothing. There is no fuzzy leeway built in — you get exactly the substring you asked for, or nothing.

None of these four are bugs you can fix with a cleverer query. They're consequences of what `LIKE` fundamentally is: a runtime string-scan operator with no precomputed index of word positions, no linguistic awareness, and no scoring model. You cannot `ORDER BY` your way to relevance ranking, you cannot rewrite `%term%` into something index-friendly without changing what it matches, and you cannot bolt stemming or typo tolerance onto a substring operator without replacing the operator.

```mermaid
flowchart TD
    Q["User query arrives"] --> P{"Wildcard position?"}
    P -->|"'term%' — trailing only"| BT["B-tree index usable\nfast prefix scan"]
    P -->|"'%term%' — leading wildcard"| SEQ["No B-tree index usable\nfull sequential scan"]
    SEQ --> TRGM{"pg_trgm index present?"}
    TRGM -->|yes| GIN["GIN/GiST trigram index\nfast, but fuzzy-substring only\nstill no ranking, no stemming"]
    TRGM -->|no| SLOW["Scans every row\ndegrades as table grows"]
```
**Takeaway: only trailing wildcards get a free ride on a normal index — leading wildcards need a trigram index just to stay fast, and even then you haven't gained ranking or word-sense.**

### pg_trgm: a real patch, for one specific problem

Postgres ships an extension, `pg_trgm`, that breaks every string into overlapping three-character sequences ("trigrams"). "coffee" becomes trigrams like `  c`, ` co`, `cof`, `off`, `ffe`, `fee`, `ee ` (padding included). Two strings are considered similar if they share a lot of trigrams. This buys you two real things:

- **A queryable index for leading-wildcard `LIKE`.** A GIN (or GiST) index built with `pg_trgm` can accelerate `LIKE '%term%'` queries — Postgres can look up which rows contain the relevant trigrams instead of scanning every row. This is a genuine, meaningful fix for structural limit #2.
- **Fuzzy/typo-tolerant matching via similarity.** `pg_trgm` gives you a `similarity()` function and a `%` operator that return how alike two strings are based on shared-trigram overlap, rather than requiring an exact substring match. "relativty" and "relativity" share most of their trigrams, so they score as similar even though they're not character-identical. This is a real answer to structural limit #4 — it gives you typo tolerance where plain `LIKE` gives you none.

That's genuinely useful, and it's why `pg_trgm` shows up constantly in production Postgres schemas for things like "fuzzy match against a list of company names" or "autocomplete-ish lookups on a moderately sized table." It is not a toy.

But look at what it doesn't touch. Trigram similarity is still a character-overlap score, not a relevance score — it doesn't know that a match in a title matters more than a match in a footnote, doesn't do term-frequency weighting, and gives no way to combine "how similar is this string" with "how important is this field." It's still working on raw, unanalyzed text — no tokenization, no stemming, no stop-word handling — so "running" and "run" only look similar to `pg_trgm` because they share letters, not because it understands they're the same word; meanwhile two totally unrelated words that happen to share several three-letter chunks (say "scatter" and "matter") will register as more similar than they should. It patches limits #2 and #4. It leaves limits #1 and #3 completely untouched.

> **Common misconception:** "We added a trigram index and now our search is fast and fuzzy, so we've basically got real search." Fast and fuzzy is not the same as ranked and language-aware. `pg_trgm` is a similarity metric on raw byte sequences bolted onto the same `WHERE`-clause filtering model as `LIKE`. There is still no scoring model that weighs term importance, still no understanding of word forms or stop words, and results still come back as a filtered set you then have to order yourself. It's a better patch on the same ceiling — not a way through it.

The reason this matters as a distinction: `pg_trgm` is worth reaching for when your actual problem is "our exact-substring matching has no typo tolerance and/or our leading-wildcard queries are slow," and nothing more than that. If your actual problem is "results aren't ordered by how good the match is" or "'running' should match 'run'," a trigram index will not solve it, no matter how you tune it — because those aren't trigram problems, they're the absence of tokenization and a relevance model, which is a different lesson (Postgres full-text search, and the tokenization pipeline underneath it).

## The workflow (copy this)

This is less a build-this-feature workflow and more a diagnostic sequence — how to tell, honestly, whether you're still inside `LIKE`'s ceiling or need to climb.

1. **Write down what your search box currently does.** Literally find the query. If it's `WHERE col ILIKE '%' || $1 || '%'` (or several such clauses `OR`'d together), you're on this rung.
2. **Check for the ranking symptom.** Do users complain that "the result I want is on page 3" or "irrelevant stuff shows up before the obvious match"? That's structural limit #1 — no amount of indexing fixes it, because the problem isn't speed, it's that nothing is scoring the matches.
3. **Check for the performance symptom.** Run `EXPLAIN ANALYZE` on your search query against production-sized data. If you see `Seq Scan` on a leading-wildcard `ILIKE`, that's limit #2, and it will get worse — linearly — as the table grows.
4. **Check for the word-sense symptom.** Search "shoe" and see if it fails to return rows containing only "shoes" or "running shoe." Search "cat" and see if it returns junk containing "concatenate." That's limit #3.
5. **Check for the typo symptom.** Deliberately misspell a known-good query by one character and see if you get zero results. That's limit #4.
6. **Decide the patch vs. the climb.** If the only symptom present is #2 and/or #4 — slow leading-wildcard queries, or no typo leeway — `pg_trgm` is the right, proportionate fix, and you should reach for it before reaching for anything heavier. If #1 or #3 is present — no relevance ordering, or word-sense failures — `pg_trgm` will not help, and the honest next step is Postgres full-text search (`tsvector`/`tsquery`), which is the next rung up and still adds zero new infrastructure.
7. **Don't skip rungs preemptively.** If none of the four symptoms are actually hurting anyone yet — small table, forgiving users, low query volume — it is completely reasonable to stay on `LIKE`/`ILIKE` a while longer. The ceiling only matters once you've hit it.

```mermaid
flowchart TD
    S["Symptom check"] --> R{"No ranking / bad order?"}
    R -->|yes| FTS["Climb to Postgres full-text search\n(tsvector / tsquery / ts_rank)"]
    R -->|no| W{"Word-sense failures?\n('run' misses 'running')"}
    W -->|yes| FTS
    W -->|no| SLOW{"Slow leading-wildcard\nLIKE queries?"}
    SLOW -->|yes| TRGM["Add pg_trgm GIN index"]
    SLOW -->|no| TYPO{"Need typo tolerance?"}
    TYPO -->|yes| TRGM
    TYPO -->|no| STAY["Stay on plain LIKE / ILIKE"]
```
**Takeaway: ranking and word-sense problems mean climb to full-text search; speed and typo problems on an otherwise-fine substring match mean pg_trgm is enough.**

## Produce the artifact

Build the diagnostic table for your own search box — this is the artifact, and it's what you'd hand to a teammate to justify (or defer) a change.

| Structural limit | Symptom you'd observe | Does `pg_trgm` fix it? | What actually fixes it |
|---|---|---|---|
| No ranking | Best match isn't first; irrelevant rows outrank obvious ones | No | Postgres full-text search (`ts_rank`) or a dedicated engine (BM25) |
| No index on leading wildcards | `EXPLAIN ANALYZE` shows `Seq Scan`; query time grows with table size | Yes — GIN/GiST trigram index | `pg_trgm` index, or full-text search's inverted index |
| No word-sense | "run" doesn't match "running"; "cat" matches "concatenate" | No (trigram similarity ≠ tokenization/stemming) | Postgres full-text search (has a stemming dictionary) |
| No typo tolerance | One misspelled letter returns zero results | Yes — `similarity()` / `%` operator | `pg_trgm`, or a dedicated engine's built-in fuzzy matching |

Fill this in with your own real queries and real `EXPLAIN ANALYZE` output before deciding anything. The table is the argument — "here's which of the four boxes are actually red for us" is a much stronger case for (or against) a change than a vague "search feels bad."

## Pitfalls

- **Reaching for Elasticsearch because `LIKE` is slow.** Slow leading-wildcard `LIKE` on a table with an index-friendly fix (`pg_trgm`) is not a reason to stand up a whole new search infrastructure. Match the fix to the actual symptom.
- **Reaching for `pg_trgm` to fix ranking.** It has a `similarity()` score, and it's tempting to `ORDER BY similarity(col, query) DESC` and call it "relevance ranking." It isn't — it's string-overlap ranking, with no term-frequency or field-weighting concept behind it, and it will misrank plenty of genuinely-relevant results that just don't share many three-letter chunks with the query.
- **Not indexing at all and blaming `LIKE` itself.** Sometimes the actual bug is a missing trigram index on a leading-wildcard query, not some inherent unfixable slowness. Check `EXPLAIN ANALYZE` before concluding you need a bigger system.
- **Assuming `ILIKE` is just `LIKE` with different casing rules and otherwise identical.** True as far as it goes, but worth stating: `ILIKE`'s case-insensitivity doesn't touch any of the four structural limits. It's a convenience, not a capability upgrade.
- **Treating trigram similarity thresholds as free lunch.** `pg_trgm`'s `%` operator and `set_limit()` similarity threshold need tuning per-dataset — too loose and you get noisy fuzzy matches, too tight and typo tolerance disappears. It's not zero-configuration.
- **Forgetting the index still needs the pattern to use a supported operator.** `pg_trgm` accelerates `LIKE`/`ILIKE` and its own similarity operators; it doesn't automatically make arbitrary text predicates fast. If your query uses `LOWER(col) LIKE ...` instead of `ILIKE`, make sure the index actually matches the expression you're filtering on.

## Terms used

- **`LIKE` / `ILIKE`** — SQL pattern-matching operators; `ILIKE` is the case-insensitive variant. Support `%` (any sequence of characters) and `_` (any single character) wildcards.
- **Leading wildcard** — a `%` at the start of the pattern (`'%term%'` or `'%term'`), meaning the match can start anywhere in the string. Defeats standard B-tree index range scans.
- **B-tree index** — Postgres's default index type; sorted, so it can efficiently jump to a prefix but cannot help with "contains this substring anywhere."
- **Sequential scan (`Seq Scan`)** — Postgres reading every row in a table to evaluate a condition, because no index can narrow the search. Visible in `EXPLAIN ANALYZE` output.
- **`pg_trgm`** — a Postgres extension that decomposes strings into overlapping 3-character trigrams and provides similarity scoring and indexable fuzzy/substring matching on top of them.
- **GIN / GiST index** — the two index types `pg_trgm` can build on a trigram-enabled column; GIN is generally faster to query and slower to update, GiST the reverse.
- **`similarity()` / `%` operator** — `pg_trgm` functions/operators that score or filter by trigram overlap between two strings, giving typo-tolerant matching.
- **Relevance ranking** — ordering results by how well they match a query, using signals like term frequency and field importance; the thing `LIKE` and `pg_trgm` both structurally lack (covered starting lesson 4).
- **Word-sense / stemming** — understanding that different inflected forms of a word ("run"/"running"/"ran") represent the same underlying term; requires tokenization and a linguistic dictionary, which `LIKE` and trigram matching don't have.

## Going deeper

- Postgres docs on the `pg_trgm` extension — worth reading the actual `similarity()`/`word_similarity()` distinction and the `%`/`<->` operators before using it in production.
- `EXPLAIN ANALYZE` on your own `LIKE` queries at real data volume — the single best way to confirm whether limit #2 is actually hurting you, rather than guessing.
- Lesson 4 in this ladder, Postgres Full-Text Search, is the direct next step once you've confirmed the symptom is ranking or word-sense, not speed or typos.
- Lesson 3, Tokenization and Analyzers, explains *why* `pg_trgm` can never solve the word-sense problem — it operates on raw characters, never on tokens.

## Check yourself

1. A user searches "photograph" and gets zero results, even though a row contains the text "photography." Which structural limit is this, and would `pg_trgm` fix it?
2. Your search query is `WHERE title ILIKE '%' || $1 || '%'` and `EXPLAIN ANALYZE` shows a sequential scan on a 2-million-row table. Name two different fixes and what each one actually buys you.
3. A teammate says "we added `pg_trgm`, so now our search has relevance ranking." What's wrong with that claim?
4. Why can a B-tree index accelerate `LIKE 'term%'` but not `LIKE '%term%'`?
5. You misspell "recieve" instead of "receive" in a search box backed by plain `ILIKE`. What happens, and which extension would change that outcome?

<details><summary>Answers</summary>

1. This is the word-sense limit (#3) — "photograph" and "photography" are different strings, and stemming would be needed to connect them. `pg_trgm` would likely still fail here too, or at best return it as a low-confidence fuzzy match, because it works on character overlap, not linguistic word forms — trigram similarity isn't the same mechanism as stemming, even though the strings do share many trigrams. The dependable fix is a stemming-aware system, i.e., full-text search.
2. (a) Add a `pg_trgm` GIN index on the column, which lets Postgres use the trigram index instead of scanning every row — fixes the speed symptom (limit #2) without changing ranking or word-sense behavior. (b) Move to Postgres full-text search with a `tsvector`/GIN index, which also fixes the speed problem but additionally gives tokenization, stemming, and `ts_rank` relevance ordering — a strictly bigger fix, appropriate if ranking/word-sense problems exist too.
3. `pg_trgm`'s `similarity()` score measures shared-trigram overlap between raw strings — it has no concept of term frequency, field weighting, or which match is "more relevant" in a search-quality sense. Ordering by similarity is ordering by string-likeness, not by relevance; two very different phrases can share little overlap despite being the intended match, and vice versa.
4. A B-tree index is built as a sorted structure, so a query anchored at the start of the string (`'term%'`) can binary-search to the right region and scan forward from there. A query with the wildcard first (`'%term%'`) has no fixed starting position to search from — the match could begin at any character offset — so the sort order gives Postgres no way to narrow the search, forcing a full scan.
5. Plain `ILIKE` does exact-character substring matching, so "recieve" would not match rows containing "receive" — zero results. `pg_trgm`'s `similarity()`/`%` operator, by contrast, scores based on shared trigrams between the two strings, so "recieve" and "receive" (which share most of their trigrams) would register as similar enough to match under a reasonable threshold.

</details>

## TL;DR

- `LIKE`/`ILIKE` are boolean substring-match operators, not search — no ranking, no relevance model.
- Four structural limits, each independent: no ranking, no index on leading wildcards, no word-sense, no typo tolerance.
- A B-tree index accelerates `'term%'` (trailing wildcard) but not `'%term%'` (leading wildcard) — the latter forces a full sequential scan.
- `pg_trgm` breaks strings into 3-character trigrams, enabling an indexable fuzzy/substring match via GIN or GiST.
- `pg_trgm` genuinely fixes two of the four limits: slow leading-wildcard queries (indexability) and typo intolerance (similarity scoring).
- `pg_trgm` fixes zero of the other two: it has no relevance-ranking model and no tokenization/stemming, so word-sense and ranking problems survive it unchanged.
- Diagnose before you patch: run `EXPLAIN ANALYZE`, check for word-form misses, check for bad ordering — match the fix to the actual symptom.
- If the symptom is ranking or word-sense, the honest next step is Postgres full-text search (lesson 4), not a heavier trigram configuration.
