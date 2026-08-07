# Facets, Filters, and Typo Tolerance
> Filters gate the candidate set, the query ranks it, facets count it — and typo tolerance is bounded edit distance, not magic.

**Tier:** 8/10 - Facets, Filters, Typo Tolerance | **Lesson handle:** `facets-filters-typo-tolerance`

## Intuition

Walk into a hardware store and ask the clerk for "a hammer." They don't hand you a random hammer off the wall ranked by how hammer-y it is. They ask "claw or ball-peen? Under $20? Fiberglass handle?" — then they point you at the shelf, and *on that shelf* they tell you "we've got 4 claw, 2 ball-peen, 1 sledge" before you even look. That's the whole lesson in one scene: **filters** narrow which hammers are even in play, **ranking** decides the order you see them in, and **facets** are the clerk telling you the counts of what's behind each door before you open it.

Now suppose you mistype and ask for a "hamer." A good clerk doesn't blink — they know what you meant. That's typo tolerance: not psychic, just willing to accept that your query and the real word are one small edit apart.

These three features — filters, facets, typo tolerance — are the ones people actually *notice* when a search box feels good or feels broken. Nobody consciously thinks "wow, great BM25 tuning." They think "why can't I filter by color" or "why did searching 'shoos' return nothing." This lesson is about the plumbing behind both complaints.

## What's actually happening

### Filters gate, query ranks — these are two different jobs

The single most common conceptual tangle in search UIs is treating "search" and "filter" as one blob. They are not. They operate on the request in a strict order:

1. **Filter** narrows the universe of candidate documents down to the ones that satisfy hard constraints (`category = "shoes"`, `price <= 100`, `in_stock = true`). A document either passes a filter or it doesn't — there's no partial credit, no scoring involved.
2. **Query** (the relevance-ranked part — tokenized terms, BM25, whatever) then scores and orders *only the documents that survived the filter*.
3. **Facets** count how the *unfiltered-on-that-field* candidate set breaks down along other fields, so the UI can show "Brand: Nike (412), Adidas (301), New Balance (88)" as clickable next-step filters.

The reason this distinction matters practically: filters should almost never affect a document's relevance score, and relevance scoring should almost never gate whether a document is eligible. If you conflate them — say, by boosting documents that match a category instead of filtering to that category — you get a page where the top result is subtly wrong in a way nobody can explain, because "relevant" and "eligible" got merged into one fuzzy number.

```mermaid
flowchart TD
    A["User query: 'running shoes'<br/>+ filters: brand=Nike, price&lt;100"] --> B{Filter stage}
    B -->|"eliminates non-Nike,<br/>price&gt;=100"| C["Candidate set<br/>(hard boolean gate)"]
    C --> D{Rank stage}
    D -->|"BM25 / vector score<br/>on 'running shoes'"| E["Ordered results<br/>Nike Pegasus, Nike Revolution, ..."]
    C --> F{Facet stage}
    F -->|"aggregate candidate set<br/>by size, color, rating"| G["Facet counts<br/>Size 10 (34), Size 11 (29)..."]
```
**Filtering decides who's eligible, ranking decides their order, faceting counts the eligible set along other dimensions — three separate passes over the same candidate set.**

### Facets are aggregations, not a separate index

A facet is conceptually just a `GROUP BY ... COUNT(*)` over the current candidate set (the set produced *after* applying every filter except, usually, the one the facet itself represents — more on that "except" in a second). In Postgres you'd write:

```sql
SELECT brand, count(*)
FROM products
WHERE category = 'shoes' AND price < 100
GROUP BY brand
ORDER BY count(*) DESC;
```

Dedicated search engines expose this as a first-class request parameter (Elasticsearch/OpenSearch call it an "aggregation," Meilisearch and Typesense call it "facets" directly) precisely because doing it well at scale — across millions of documents, on every keystroke, alongside the actual search query — is expensive if you re-derive it from a live SQL scan each time. The engine computes facet counts off the same inverted index it uses for search, so getting "Brand: Nike (412)" back costs barely more than getting the ranked hit list back.

**The subtlety that trips people up: multi-select facets need one exclusion per facet field.** If a user has already checked "Brand: Nike," and you show them the "Size" facet, you filter by brand=Nike when computing size counts (so the counts reflect only Nike shoes) — but when you show them the "Brand" facet itself, you *don't* filter by brand (otherwise, after selecting Nike, the Brand facet would only ever show Nike, and the user could never see or click Adidas to switch). Each facet is computed against "all filters except the one this facet represents." This is sometimes called facet exclusion or "and-with-or-within-field, and-across-fields," and if you don't implement it, your facet UI slowly collapses to only ever showing what's already selected — a real bug that ships in real products.

> **Common misconception:** "Facets are just filters shown as a sidebar." No — a filter is a constraint you apply; a facet is a *count* that helps the user decide which constraint to apply next. Every facet value is a potential filter, but the facet's job is arithmetic (how many?), not gating (which ones?). Conflating them is how you end up with a "Brand" dropdown that has no counts and no idea which brands even exist in the current result set.

### Typo tolerance: bounded edit distance, not fuzzy magic

Recall from Lesson 2 that `LIKE`/`ILIKE` have zero typo tolerance — a single wrong letter and the row doesn't match, full stop. Recall from Lesson 4 that Postgres full-text search's stemming (run/running/ran → same lexeme) is *not* typo tolerance either — stemming handles legitimate word variants, not misspellings. Dedicated search engines add a distinct mechanism on top: **bounded Levenshtein edit distance**.

Levenshtein distance between two strings is the minimum number of single-character edits (insertions, deletions, substitutions) needed to turn one string into another. "hamer" → "hammer" is 1 edit (insert one `m`). "kitten" → "sitting" is 3 edits. Every search engine with typo tolerance is, underneath, asking: *is the edit distance between the query term and this indexed term small enough to count as a match?*

The word "bounded" is doing real work in that sentence. If you allowed unlimited edit distance, every query would eventually match every word — "hamer" is only 4 edits from "banana." So engines cap the allowed distance, and — this is the part worth actually understanding, not just memorizing — **they scale the cap to word length**, because a fixed edit-distance-of-1 rule is too strict for long words (a real typo in a 12-letter word is more likely to be 2 characters off) and a fixed edit-distance-of-2 is too loose for short words (a 3-letter word only 2 edits from the query is basically a different word — "cat" and "cap" are 1 edit apart, but "cat" is 2 edits from half the dictionary). Typesense and Elasticsearch's `fuzziness` both use this scaled-to-length approach explicitly — short words (roughly 1–4 characters) get zero tolerance, medium words get one edit, longer words get two edits. The exact thresholds are configuration you tune per engine, not a universal constant, so don't memorize specific numbers — memorize the *shape* of the rule: short words need exact or near-exact matches or every three-letter word collides with every other one; long words can absorb a real typo or two and still clearly mean one thing.

```mermaid
flowchart TD
    Q["Query term: 'hamer'"] --> L{"Word length check"}
    L -->|"short word (~1-4 chars)"| Z["0 edits allowed<br/>(exact match only)"]
    L -->|"medium word (~5-8 chars)"| O["1 edit allowed"]
    L -->|"long word (9+ chars)"| T["2 edits allowed"]
    O --> M{"Levenshtein distance<br/>to candidate terms &lt;= 1?"}
    M -->|"'hammer': distance 1"| Y["Match — surfaced as a hit"]
    M -->|"'banana': distance 5"| N["No match"]
```
**Typo tolerance is Levenshtein edit distance capped by a threshold that grows with word length, not unlimited fuzziness.**

Typo tolerance is normally implemented efficiently via a structure like a Levenshtein automaton or BK-tree over the term dictionary, so the engine doesn't literally compute edit distance against every indexed term at query time — but the *mental model* of "small bounded edit distance" is accurate and is what you should be able to explain in an interview or a design doc.

### The other three tools in the same drawer: synonyms, prefix search, n-grams

Typo tolerance handles *misspellings* of a word the user already had in mind. Three adjacent-but-distinct problems get solved by different mechanisms, and knowing which is which prevents you from reaching for the wrong tool:

- **Synonyms** handle a user typing a *different, correct* word than the one in your documents — "sneakers" should find documents that only say "shoes." This is a configured mapping (a synonym list or graph), not an edit-distance calculation — "sneakers" and "shoes" are unrelated by edit distance; they're semantically related. You maintain this list by hand (or generate candidates and curate), tuned to your domain's vocabulary.
- **Prefix search** handles the *incomplete* word case — the user has typed "runn" and hasn't finished typing "running" yet. This is what powers autocomplete-as-you-type (see Lesson 6): match any indexed term that starts with the query string. It's a different data structure concern (a prefix-friendly index, e.g. an edge n-gram field or a trie) from typo tolerance, and mixing them up is a common bug — a query box that only does prefix matching will fail on a genuine misspelling, and one that only does typo tolerance will feel laggy or wrong on partial words because "runn" has small edit distance to lots of unrelated short words.
- **N-grams** are a general substring-indexing technique — break "hammer" into overlapping chunks ("ham," "amm," "mme," "mer" for trigrams) and index those chunks. This is the same core idea as `pg_trgm` from Lesson 2, and dedicated engines use n-gram fields for a similar purpose: enabling substring or infix matching (finding "mer" inside "hammer") that a plain tokenized index can't do, since a tokenized index only knows whole tokens.

None of these four — typo tolerance, synonyms, prefix search, n-grams — subsumes the others. A production search box that "just works" typically layers several: prefix matching while the user is still typing, typo tolerance on the completed query, a synonym list for domain vocabulary gaps, and occasionally n-gram substring matching for cases like product SKUs or codes where users search on partial internal strings.

## The workflow (copy this)

A concrete sequence for adding facets, filters, and typo tolerance to a search feature, in the order you should actually build them:

1. **Enumerate your filter fields first, before touching ranking.** List every field users need to constrain by (category, price range, in-stock, date range, rating). These are almost always structured/categorical fields, not free text — they belong in your document schema as filterable/keyword fields, not analyzed text fields.
2. **Mark those fields as filterable (and facetable) in your engine's schema.** In Elasticsearch/OpenSearch this typically means a `keyword` sub-field alongside the analyzed `text` field. In Meilisearch and Typesense you explicitly declare `filterableAttributes`/`facetable` fields in the index settings. This is a schema-time decision, not a query-time one — you can't facet on a field you didn't configure for it.
3. **Wire filters into the query as a hard boolean gate**, separate from the scored query clause (Elasticsearch: `bool.filter`; most engines have an equivalent non-scoring filter clause). Verify that toggling a filter changes *which* results appear, not just their score.
4. **Add facet/aggregation requests alongside the search query**, and confirm counts update correctly as other filters are applied — this is where you implement per-facet exclusion (each facet counted against all filters except its own field).
5. **Turn on typo tolerance** with the engine's default or a first-pass length-scaled setting, and sanity-check it against your actual vocabulary — domain jargon, brand names, and SKUs often need typo tolerance *disabled* per-field (you don't want "iPad" fuzzy-matching to "iPod").
6. **Layer prefix search for the autocomplete path** (if you have one) as a separate query mode from the full-typo-tolerant search, per Lesson 6.
7. **Build a starter synonym list** from real query logs — search your logs for zero-result queries and check whether any of them are a synonym gap versus a genuine miss.
8. **Load-test facet counts specifically.** Aggregations are often the most expensive part of a search request at scale; verify facet latency under realistic candidate-set sizes, not just on a small dev dataset.

## Produce the artifact

Design the filter/facet/typo-tolerance contract for one real search screen you know (an internal tool, a past project, a hypothetical e-commerce category page — pick something concrete). Write out:

1. **Filter fields**: name each field, its type (categorical / range / boolean), and whether it's single-select or multi-select.
2. **Facet fields**: which of the above also need counts shown in the UI, and for each multi-select one, confirm in writing which filters get excluded when computing that facet's counts (the exclusion rule from above).
3. **Typo tolerance policy**: which text fields get typo tolerance on, which are exact-match-only (and why — usually SKUs, codes, or exact-brand fields), and a rough sense of your length-scaled thresholds.
4. **One worked query**: pick a plausible user action (e.g., "user searches 'runing shose', then clicks Brand: Nike, then clicks Size: 10") and trace it through filter → rank → facet exactly like the flowchart above, writing the actual candidate-set narrowing at each step.

This artifact is the thing you'd actually hand to an engineer implementing the index schema — if it doesn't say "filterable" vs "facetable" vs "typo-tolerant" per field explicitly, it's not done.

## Pitfalls

- **Filtering by boosting instead of gating.** Adding a score boost for `category = X` instead of a hard filter means off-category results can still leak onto page one if their text relevance is high enough. If a filter is supposed to be a hard constraint, implement it as one.
- **Forgetting per-facet exclusion.** Without it, multi-select facet UIs devolve into "once you pick one value, you can never see or pick a different one" — a real, ship-blocking bug, not a theoretical edge case.
- **Faceting on unconfigured or high-cardinality fields.** Faceting on a field with millions of distinct values (e.g., raw user IDs) is both computationally expensive and useless to show a human — facets are for fields with a human-scannable number of buckets.
- **Applying typo tolerance uniformly across all fields.** Turning it on for SKUs, model numbers, or exact codes creates false matches ("iPad" ~ "iPod," "SKU-1023" ~ "SKU-1024") that are worse than a zero-result page, because they look confidently wrong instead of honestly empty.
- **Treating typo tolerance as a substitute for synonyms.** "Sneakers" is not a typo of "shoes" — no edit-distance threshold will ever bridge that gap. If a zero-result query is a vocabulary mismatch, not a spelling mismatch, you need a synonym list, and adding it to a fuzziness config will do nothing.
- **Using a fixed edit-distance threshold regardless of word length.** Distance-1 tolerance on a long word barely helps (real typos on long words are often 2+ edits); distance-2 tolerance on a 3-letter word makes it match half your vocabulary. Scale the threshold to length.
- **Computing facet counts from a separately-filtered query than the one that produced the results.** If your facet aggregation and your main search query drift out of sync (different filter sets applied), you get a UI where the facet counts don't add up to the visible result count — a small bug that erodes trust fast because users *do* notice arithmetic that doesn't check out.

## Terms used

- **Filter** — a hard boolean constraint on the candidate document set; a document either passes or is excluded, with no effect on ranking score.
- **Facet** — an aggregation (count) of the candidate set grouped by a field's values, shown in the UI as clickable next-step filter options with counts.
- **Facet exclusion** — the rule that a given facet's counts are computed against all active filters *except* the filter on that facet's own field, so multi-select facets remain selectable after one value is chosen.
- **Aggregation** — the search-engine term (especially in Elasticsearch/OpenSearch) for the `GROUP BY`-like computation that produces facet counts.
- **Levenshtein distance** — the minimum number of single-character insertions, deletions, or substitutions needed to turn one string into another; the standard metric behind typo tolerance.
- **Fuzziness / typo tolerance** — a search feature that matches query terms to indexed terms within a bounded Levenshtein distance, typically scaled to word length.
- **Synonym** — a configured mapping between distinct, correctly-spelled words considered equivalent for matching purposes (e.g., "sneakers" ↔ "shoes"); unrelated to edit distance.
- **Prefix search** — matching indexed terms that begin with the query string, used for autocomplete/type-ahead rather than for completed, possibly misspelled queries.
- **N-gram** — a substring-indexing technique that breaks terms into overlapping fixed-length character chunks to enable substring/infix matching; the same underlying idea as `pg_trgm` (Lesson 2).
- **Candidate set** — the subset of documents that survived all applied filters, which the ranking stage then scores and orders and the facet stage then counts.
- **Keyword field** — a schema-level designation (notably in Elasticsearch/OpenSearch) for a field indexed as an exact, unanalyzed value, typically required for filtering and faceting as opposed to the tokenized `text` field used for relevance-ranked search.

## Going deeper

- Elasticsearch/OpenSearch: read up on **`bool` query filter context vs. query context** and the **`terms`/`range`/`date_histogram` aggregations** — this is the concrete API surface for everything in this lesson.
- Meilisearch and Typesense docs on `filterableAttributes`/`facetable` fields and their `typo_tolerance`/`num_typos` settings are worth skimming side by side — the same three concepts (filter, facet, typo tolerance), expressed as much simpler config than Elasticsearch's DSL, which makes the underlying model easier to see clearly.
- Look up **Levenshtein automaton** or **BK-tree** if you want the "how is this fast at scale" answer beyond the conceptual model given here — these are the standard data structures that make bounded-edit-distance lookups efficient over large term dictionaries instead of brute-force comparison.
- pg_trgm (Lesson 2) remains a legitimate way to get *some* typo tolerance inside Postgres without a dedicated engine — worth re-reading that lesson's ceiling section with this lesson's vocabulary in mind, now that you know what "real" typo tolerance looks like for comparison.

## Check yourself

1. A user selects "Brand: Nike" then looks at the "Size" facet. What filters should be applied when computing the Size facet's counts? What about when computing the Brand facet's own counts?
2. Why is a fixed edit-distance-of-2 threshold a bad idea for typo tolerance across all word lengths? Give a concrete example of it going wrong on a short word.
3. A user searches "sneakers" and gets zero results, even though your catalog has plenty of items tagged "shoes." Is this a typo-tolerance problem? What would actually fix it?
4. Why should filters generally be implemented as a non-scoring gate rather than a ranking boost?
5. Name the four distinct mechanisms discussed for handling imperfect or incomplete query terms, and in one sentence each, say what problem each one solves that the others don't.

<details><summary>Answers</summary>

1. For the Size facet: apply the Brand=Nike filter (so counts reflect only Nike shoes) plus any other active filters. For the Brand facet itself: do *not* apply the Brand filter (compute it against all other active filters, but not Brand), so the user can still see and switch to Adidas, New Balance, etc. — this is facet exclusion.
2. A fixed distance-of-2 threshold lets very short words match a huge number of unrelated words — e.g., "cat" (3 letters) is within edit distance 2 of "car," "bat," "cot," "cap," "at," "eat," and many more, causing irrelevant matches. Thresholds need to scale up with word length instead.
3. No — it's a vocabulary/synonym problem, not a misspelling. "Sneakers" and "shoes" have a large Levenshtein distance and are unrelated by edit distance; no typo-tolerance threshold would bridge them. The fix is a synonym mapping between "sneakers" and "shoes."
4. Because a filter is meant to be a hard constraint (in the category or not), and if it's expressed as a score boost instead, a document that fails the "constraint" can still rank highly and appear in results if its text relevance is high enough — breaking the guarantee that filtered-out means excluded.
5. Typo tolerance (bounded edit distance) — fixes accidental misspellings of a word the user meant. Synonyms — fixes a different, correctly-spelled word than what's in the documents. Prefix search — matches an incomplete word the user hasn't finished typing (autocomplete). N-grams — enable substring/infix matching inside a term that a whole-token index can't do.

</details>

## TL;DR

- **Filters gate** (hard boolean constraint on the candidate set), **the query ranks** (scores and orders only what survived the filter), **facets count** (aggregate the candidate set by field, powering the next filter click) — three separate passes, don't conflate them.
- Multi-select facets need **per-facet exclusion**: each facet's counts are computed against every active filter *except* the one on that facet's own field, or the UI collapses to only showing what's already selected.
- Typo tolerance = **bounded Levenshtein edit distance**, scaled to word length — short words get little or no tolerance, longer words can absorb one or two real edits.
- Typo tolerance, synonyms, prefix search, and n-grams solve four *different* problems (misspelling, vocabulary mismatch, incomplete word, substring match) — none substitutes for another.
- Disable typo tolerance on exact-match fields (SKUs, codes, brand names) where a fuzzy hit is worse than an honest miss.
- Facet/filter fields must be configured as filterable/facetable in the schema at index time — you can't facet on a field you didn't set up for it.
- A search UI feels "good" or "broken" mostly on these three features — nobody consciously notices good BM25 tuning, everyone notices a facet that won't let them switch brands or a search box that chokes on one typo.
