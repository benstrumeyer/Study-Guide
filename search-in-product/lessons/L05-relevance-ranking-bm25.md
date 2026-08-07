# Relevance Ranking: BM25 Qualitatively
> Rare terms matter more than common ones, more of a term helps less each time, and short documents shouldn't win just for being short.

**Tier:** 5/10 - Relevance Ranking (BM25) | **Lesson handle:** `relevance-ranking-bm25`

## Intuition

Go back to Lesson 4. You wrote a Postgres full-text query, got back five rows, and `ts_rank` put them in some order. You probably didn't ask why that order. You trusted it, the way you trust a spell-checker. This lesson is about opening that box.

Here's the question every ranking function has to answer, for every document, for every query: **how much does this document deserve to be near the top?**

There's no ground truth for this. Nobody labeled the "correct" order. So ranking functions work from proxies — signals in the text itself that correlate with relevance. Three ideas do almost all of the work, and once you have them, you can look at any search result order and explain *why*, not just accept it:

1. **Rare words are more informative than common words.** If you search "the annual report," the word "the" tells the ranker nothing — it's in every document. The word "annual" narrows things down a little. If your corpus happens to have a rare technical term, that word is doing most of the identifying work. A good ranking function weights matches by how surprising they are.

2. **The fifth occurrence of a word matters less than the first.** A document that says "python" once is clearly about Python-adjacent content. A document that says "python" fifty times isn't fifty times more about Python — it's probably a word-stuffed spam page, or a document with an oddity, or just long. Relevance from term frequency should have diminishing returns, not linear returns.

3. **A term match in a 20-word tweet means more than the same match in a 20,000-word manual.** If you don't correct for document length, long documents win by accident — they contain more words, so they're statistically more likely to contain your search term multiple times, with nothing to do with being more relevant.

TF-IDF encodes idea 1 (and a naive version of idea 2). BM25 is TF-IDF's fix for ideas 2 and 3 — it's the same instinct, made rigorous. Everything below is unpacking those three sentences.

## What's actually happening

### TF-IDF: the starting point

**TF** stands for term frequency — how many times a query term appears in this document. Bare term frequency says "more mentions = more relevant," which is directionally right and also exactly the flaw in idea 2 above: it's unbounded and linear.

**IDF** stands for inverse document frequency — a per-term weight computed from the whole corpus, not from any one document. The idea: count how many documents in the entire indexed collection contain this term. If the term appears in almost everything ("the," "report," "system"), it gets a low weight, because it's not helping distinguish this document from any other. If the term appears in only a handful of documents, it gets a high weight, because a match on it is a strong signal. This is idea 1, made computable.

TF-IDF for a document, given a query, is roughly: for each query term, multiply its raw term frequency in this document by its corpus-wide IDF, then sum across query terms. Documents with more occurrences of rarer terms score higher.

This was genuinely good for its era, and it's not obsolete — Postgres's `ts_rank` is a TF-IDF-family function, and it works fine for a huge share of real products, as you saw in Lesson 4. But TF-IDF has two specific defects, and BM25 exists to fix exactly those two:

- **Term frequency is unbounded.** Ten occurrences of a rare term scores roughly twice as much as five occurrences. In practice, going from one occurrence to two is a meaningful jump in relevance; going from thirty to thirty-one tells you almost nothing new. Raw TF doesn't know that.
- **No length correction.** Long documents accumulate term occurrences just by having more words, with no relevance implied. TF-IDF (in its plain form) doesn't discount for that.

### BM25: TF-IDF with two corrections

BM25 (the name is short for "Best Match 25," a label from a 1990s series of experimental ranking formulas — not worth memorizing, but it explains why the name looks arbitrary) keeps IDF basically as-is and replaces raw TF with a **saturating** version, then divides that by a **length-normalization** factor.

**Term-frequency saturation.** Instead of scoring term frequency linearly, BM25 runs it through a curve that rises quickly at first and then flattens out. The first occurrence of a query term in a document is worth a lot. The second is worth less than the first. By the time you're at the eighth or tenth occurrence, each additional one is worth almost nothing. This matches how humans actually judge relevance — you decide "yes, this document is about that topic" pretty quickly, and further repetition doesn't change your mind much. It also directly defangs keyword-stuffing: repeating a term 50 times instead of 5 barely moves the score.

There's a tuning knob buried in this curve, conventionally called **k1**, that controls how fast the curve saturates — a higher k1 lets term frequency keep mattering over a wider range before flattening; a lower k1 flattens almost immediately. You will see this parameter exposed in every engine that implements BM25 (Elasticsearch, OpenSearch, Typesense, Meilisearch all expose some form of it), and the default values are reasonable for most text. Don't touch it until you have a concrete, observed ranking problem it would fix — this is a "know it exists" knob, not a "tune it on day one" knob.

**Length normalization.** BM25 compares each document's length to the average document length across the corpus, and it discounts the term-frequency score for documents that are longer than average. A term appearing 3 times in a 50-word document is a much stronger signal than the same term appearing 3 times in a 5,000-word document, and BM25's normalization reflects that directly. There's a second tuning knob here, conventionally **b**, that controls how aggressively length is penalized — `b=0` means no length correction at all, `b=1` means full correction. Same advice as k1: know it's there, don't touch it without a reason.

Put together, qualitatively: **BM25 score ≈ sum over query terms of (IDF of that term) × (saturating function of how often the term appears in this document, discounted by how long this document is relative to the corpus average).**

That's the whole idea. No formula memorization required — if you can explain those three components (IDF weighting, saturating TF, length normalization) and *why* each one exists, you can reason about any ranking behavior you see in a search engine, including the weird ones.

### Why dedicated engines "just rank better"

This is the part of the ladder story that Lesson 4 promised to explain. Postgres's `ts_rank` is TF-IDF-family — it accounts for term frequency and document weighting (the A/B/C/D field weights from Lesson 4), but it does not do BM25-style saturation or corpus-relative length normalization out of the box. That's not a Postgres bug; `tsvector`/`tsquery` were built as a general text-matching facility bolted onto a relational database, not as a ranking-first engine.

Elasticsearch, OpenSearch, Typesense, and Meilisearch, by contrast, were built around BM25 (or a close variant) as the *default*, load-bearing ranking algorithm from day one. That's the concrete, mechanical reason "dedicated engines rank better out of the box" — it isn't vague marketing, it's this specific formula being the default instead of something you'd have to hand-roll on top of `ts_rank`. It's also not the only reason to escalate (Lesson 7 covers the full trigger list: typo tolerance, faceting at scale, load isolation), but it's the reason specifically about *ranking quality*.

### What ranking is not

Ranking functions like BM25 score **lexical match** — they know a query term appears in a document, how often, and how rare that term is corpus-wide. They know nothing about meaning. "Laptop" and "notebook computer" share no terms, so BM25 gives them zero credit for being about the same thing. That gap is exactly what Lesson 10's vector/semantic search closes. Keep BM25 and semantic similarity mentally separate: BM25 answers "how well do these words match," semantic search answers "how similar are these meanings." Hybrid search (also Lesson 10) combines both because they catch different failures.

```mermaid
flowchart TD
    Q["Query terms"] --> A["For each term: look up IDF\n(rare terms weighted higher)"]
    A --> B["For each term: measure TF in this doc,\nrun through saturating curve\n(1st occurrence counts most)"]
    B --> C["Discount by document length\nvs. corpus average\n(long docs don't win for free)"]
    C --> D["Sum weighted, saturated,\nlength-normalized term scores"]
    D --> E["BM25 score for this document"]
```
**A document's score is IDF-weighted, saturating term frequency, discounted for document length — three corrections stacked, not one number.**

## The workflow (copy this)

You will basically never implement BM25 math by hand — every engine that matters ships it as the default. What you *will* do, constantly, is diagnose ranking behavior. Here's the repeatable process:

1. **Notice a ranking surprise.** A document you expected near the top is buried, or a document with one incidental keyword mention is beating a document that's clearly about the topic.
2. **Check term frequency in the surprising documents.** Is the top-ranked "wrong" document repeating the query term many times? That's a saturation question — but remember saturation should *suppress* repetition, so if repetition is still winning, check whether saturation is actually enabled/tuned for this engine, or whether you're looking at plain TF-IDF (like default `ts_rank`) instead.
3. **Check document length.** Is the surprising winner unusually short or the surprising loser unusually long? That's a length-normalization question. Plain TF-IDF systems (Postgres `ts_rank` without care) are especially prone to long documents under- or over-performing.
4. **Check term rarity (IDF).** Is the query term common across your whole corpus (low IDF, shouldn't dominate) or rare (high IDF, should dominate)? If a common word is dominating the score, something's off with how IDF is being computed — or you're on a ranking function that doesn't use IDF properly.
5. **Only then reach for tuning knobs (k1, b) or field boosts** — and only if the diagnosis in steps 2-4 points at a specific, named cause. Tuning without a diagnosed cause is superstition.

## Produce the artifact

Build a small, concrete demonstration you can point to — this is the artifact for this lesson, and it doubles as an intuition check.

Take three short "documents" (a few sentences each) about overlapping topics, where one document repeats your target query term many times (stuffed), one uses it once naturally, and one is much longer than the other two but only mentions the term once. Run the same query against:

- Plain substring/LIKE count of term occurrences (Lesson 2's world — no ranking at all, everything is a match or not)
- Postgres `ts_rank` over `tsvector` (Lesson 4's world)
- A BM25-based engine — Elasticsearch, OpenSearch, Meilisearch, or Typesense, whichever you have (or can spin up) easiest

Compare the three orderings. You should be able to explain, term by term, *why* each system ranked the stuffed document, the natural document, and the long document the way it did — using only the vocabulary from this lesson (IDF, TF saturation, length normalization). If you can narrate all three orderings without hand-waving, you've internalized the lesson. If Elasticsearch/OpenSearch/Meilisearch/Typesense isn't available to you right now, it's fine to reason through the expected BM25 ordering qualitatively instead of running it — the goal is the explanation, not the infrastructure.

## Pitfalls

- **Treating BM25 as a black box you never need to explain.** The entire point of this lesson is that you can narrate any ranking outcome using three ideas. If you catch yourself saying "the algorithm decided," you've skipped the reasoning.
- **Memorizing the formula instead of the shape.** Interviewers and code reviews care whether you understand *why* saturation and length normalization exist, not whether you can recite the exact BM25 equation with k1 and b symbols. Know the shape: rare terms weighted up, repeated terms diminishing, long documents discounted.
- **Assuming Postgres `ts_rank` is "basically BM25."** It's TF-IDF-family, not BM25. It doesn't get saturation or corpus-relative length normalization by default. This is a real, specific gap — not a nitpick — and it's the mechanical reason engines rank better out of the box.
- **Confusing "rare" with "important."** IDF rewards statistical rarity across the corpus, not semantic importance. A typo or a rare-but-irrelevant word can get an inflated weight. This is a known BM25 blind spot, not a bug in your implementation.
- **Tuning k1/b speculatively.** These knobs feel like levers you should pull when ranking "feels off," but pulling them without a diagnosed cause (see the workflow above) usually just moves the problem around. Diagnose first.
- **Expecting BM25 to understand synonyms or meaning.** It won't — "car" and "automobile" are unrelated tokens to BM25. That's not this lesson's problem to solve; it's Lesson 10's (semantic/hybrid search).

> **Common misconception:** "BM25 is what makes dedicated search engines fast." No — speed comes from the indexing and query-execution architecture (inverted indexes, sharding, in-memory structures), which Postgres also has in its own form. BM25 is purely about *ranking quality* — putting the right documents higher in the list. A search engine can be BM25-ranked and slow, or LIKE-matched and fast. Don't conflate the two axes.

> **Common misconception:** "More occurrences of my search term should always rank a document higher." This is true only up to a point, and BM25 deliberately blunts it past that point. A document repeating your term 40 times is not necessarily 40 times more relevant than one mentioning it once — it might be spam, boilerplate, or an unusually long page. Saturation exists specifically to stop reflexive term-stuffing from winning.

## Terms used

- **TF-IDF (Term Frequency-Inverse Document Frequency):** A scoring approach that weights term matches by how rare the term is across the whole corpus (IDF) and how often it appears in this document (TF), with raw TF used unmodified.
- **Term frequency (TF):** The raw count of how many times a query term appears in a given document.
- **Inverse document frequency (IDF):** A per-term, corpus-wide weight that goes up as a term appears in fewer documents (rarer = more informative) and down as it appears in more documents (common = less informative).
- **BM25:** A ranking function that refines TF-IDF with two corrections — term-frequency saturation and document-length normalization — and is the default ranking algorithm in most dedicated search engines.
- **Term-frequency saturation:** The property that additional occurrences of a query term contribute diminishing amounts to a document's score, rather than contributing linearly.
- **Length normalization:** Discounting a document's term-frequency score relative to how much longer it is than the average document in the corpus, so long documents don't win purely by containing more words.
- **k1:** BM25's tuning parameter controlling how quickly term-frequency saturation kicks in.
- **b:** BM25's tuning parameter controlling how strongly document length is penalized (0 = no penalty, 1 = full penalty).
- **`ts_rank`:** Postgres's built-in ranking function for `tsvector`/`tsquery` results; TF-IDF-family, not BM25.
- **Relevance ranking:** The general problem of ordering matched documents by how well they satisfy the query — distinct from *matching* (deciding whether a document qualifies at all).

## Going deeper

- The original BM25 lineage comes out of the Okapi information-retrieval experiments from the 1990s — worth knowing the formula has decades of empirical grounding behind it, not worth memorizing the citation.
- Elasticsearch and OpenSearch both document their BM25 similarity implementation and the k1/b defaults in their official docs — read those if you're about to tune a production relevance problem, rather than guessing.
- Lesson 4 (Postgres Full-Text Search) is the direct prerequisite for the "why doesn't `ts_rank` already do this" thread in this lesson.
- Lesson 7 (Escalating to an Engine) picks up "dedicated engines rank better" as one of several named escalation triggers — this lesson gave you the mechanical reason for that specific one.
- Lesson 10 (Semantic, Hybrid, and Architecture) is where you'll learn what BM25 structurally *can't* do (meaning-based matching) and how hybrid search compensates.

## Check yourself

1. A document mentions your search term once. A second, much longer document mentions it three times. Under plain TF-IDF, which tends to score higher, and why might that be the wrong outcome? How does BM25's length normalization change the comparison?
2. Explain term-frequency saturation to someone who's never heard the phrase, using the keyword-stuffing example.
3. Why does IDF give more weight to rare terms? What's a case where this backfires (rewards a word that isn't actually important)?
4. Why does Postgres's `ts_rank` not automatically give you BM25-quality ranking, even though it also does full-text search?
5. What can BM25 never do, no matter how well-tuned it is, that a later rung of this ladder solves?

<details><summary>Answers</summary>

1. Under plain TF-IDF, the longer document mentioning the term three times likely scores higher, because raw TF is unbounded and length isn't discounted — but that's likely the wrong call, since three mentions in a much longer document is a weaker density signal than one mention in a short, focused document. BM25's length normalization discounts the longer document's score relative to the corpus-average length, correcting (partially) for this.
2. Saturation means each additional occurrence of a term contributes less than the one before it. The first mention of "python" tells you a lot; the tenth tells you almost nothing new. So a document that stuffs the word "python" 50 times doesn't score 50x — it scores only modestly more than a document that mentions it 3-4 times, which defeats keyword-stuffing as a ranking-gaming strategy.
3. IDF gives more weight to rare terms because a rare term's presence is more informative — it narrows down which documents could possibly be relevant, whereas a common term like "the" appears everywhere and tells you nothing. It can backfire when a term is rare but irrelevant — a typo, a proper noun that happens to appear once, or an OCR artifact — since IDF only measures corpus-wide statistical rarity, not actual importance to the query's intent.
4. `ts_rank` is TF-IDF-family: it weights by term frequency and document field weighting (A/B/C/D), but it doesn't apply BM25-style term-frequency saturation or corpus-relative document-length normalization by default. Those two corrections are specifically what BM25 adds, and they're why dedicated engines built around BM25 rank better out of the box.
5. BM25 can never match on meaning rather than exact/stemmed terms — it has no notion that "car" and "automobile" (or "laptop" and "notebook computer") refer to the same thing. Semantic/vector search (Lesson 10) solves that by matching on meaning instead of literal term overlap, and hybrid search combines both.

</details>

## TL;DR

- TF-IDF weights term matches by rarity (IDF) and raw frequency (TF); it's the starting point, and it's what Postgres's `ts_rank` implements.
- BM25 = TF-IDF plus two corrections: **term-frequency saturation** (diminishing returns per extra occurrence, defeats keyword-stuffing) and **length normalization** (long documents don't win just for having more words).
- IDF rewards statistical rarity across the corpus, not semantic importance — that's a known blind spot, not a bug.
- `k1` tunes how fast saturation kicks in; `b` tunes how strongly length is penalized. Know they exist; don't tune blind — diagnose first.
- Postgres `ts_rank` is TF-IDF-family, not BM25 — this is the concrete, mechanical reason dedicated engines "rank better out of the box."
- BM25 ranks by lexical/term match only — it has zero notion of meaning. That gap is what semantic/vector search (Lesson 10) exists to close.
- If you can narrate why any specific document beat any other specific document using IDF + saturation + length normalization, you've learned this lesson — the formula itself is secondary to that explanatory power.
