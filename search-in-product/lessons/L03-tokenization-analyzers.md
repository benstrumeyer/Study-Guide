# Tokenization and Analyzers
> The analyzer decides what text can ever match — get it wrong and no ranking algorithm on earth will save you.

**Tier:** 3/10 - Tokenization and Analyzers | **Lesson handle:** `tokenization-analyzers`

## Intuition

Picture a librarian who, before shelving any book, first runs it through a shredder, throws away every copy of "the" and "and," and reduces every remaining word to its root form — "running," "runs," and "ran" all become "run." Then she alphabetizes the scraps. That shredding-and-reducing process is the *only* thing the librarian ever sees. She never reads full sentences again.

Now a patron walks up and asks for a book about "the running dogs." Before she can look anything up, the patron's question has to go through the *exact same shredder* — otherwise "running" in the query and "run" in the index are two different words as far as she's concerned, and she'll shrug and say nothing matches.

That shredder is the analyzer. It is not a detail bolted onto search — it *is* the vocabulary of your search engine. Whatever survives the shredder is the only thing that can ever be found. Everything upstream of it (LIKE queries, from [Lesson 2](./L02-like-ilike-ceiling.md)) works on raw strings; everything downstream of it (Postgres FTS in Lesson 4, dedicated engines later in the ladder) works on tokens the analyzer produced. If the analyzer is wrong, no amount of clever ranking fixes it — you're ranking a search space that already excludes the answer.

## What's actually happening

An **analyzer** is a pipeline of deterministic text transformations applied to a string, producing a list of **tokens**. The classic pipeline has four stages, run in order:

1. **Tokenize** — split raw text into candidate word-like units. `"C++ programmers don't stop."` might become `["C", "programmers", "don't", "stop"]` — notice `++` already vanished and the apostrophe survived, both tokenizer-specific choices, not universal truths.
2. **Normalize** — lowercase, strip accents, fold Unicode variants so `"Café"`, `"cafe"`, and `"CAFÉ"` collapse to one form.
3. **Drop stop-words** — remove very common, low-information words (`"the"`, `"a"`, `"is"`, `"and"`) that appear in nearly every document and therefore distinguish nothing.
4. **Stem or lemmatize** — reduce inflected forms to a root: `"running"` → `"run"`, `"better"` → `"good"` (lemmatization, dictionary-aware) or `"running"` → `"run"`, `"runner"` → `"runner"` (stemming, rule-based and cruder, but cheap).

The output of this pipeline is what actually gets stored in the inverted index (Postgres calls the result a `tsvector`; other engines call it a token stream, but the concept is identical). Critically: **the same pipeline runs at index time and at query time.** If it didn't, you'd be comparing tokens produced by two different vocabularies, and matches would be essentially random. This is the single fact that makes everything else in this lesson make sense — every design choice below exists because index-time and query-time tokens must land in the same space.

```mermaid
flowchart TD
    A["Raw text: 'The Runners are Running fast!'"] --> B["Tokenize<br/>split into word units"]
    B --> C["Normalize<br/>lowercase, strip accents"]
    C --> D["Drop stop-words<br/>remove 'the', 'are'"]
    D --> E["Stem / lemmatize<br/>'runners'→'runner', 'running'→'run'"]
    E --> F["Tokens stored in index:<br/>['runner', 'run', 'fast']"]
```
**Every stage is a lossy, irreversible decision about what counts as "the same word" — and it happens identically on the query side or matching breaks.**

### Why this is language-specific

Each stage above assumes a language, and the assumption is load-bearing:

- **Stop-word lists** are per-language. English drops "the"; that list is meaningless for Mandarin, which has no articles at all.
- **Stemming/lemmatization algorithms** are per-language. The Porter stemmer is built for English morphology; it does nothing sensible applied to German compound words or Finnish's fifteen grammatical cases.
- **Tokenization itself** is language-specific in a way English speakers rarely notice, because English helpfully puts spaces between words. **Chinese, Japanese, and Thai do not.** `"我喜欢搜索"` has no whitespace to split on — a naive whitespace tokenizer would treat the entire sentence as one giant "word," which is useless. These languages need segmentation models that guess word boundaries statistically or via dictionaries (e.g., MeCab for Japanese, jieba for Chinese). If your product ships to Japan and your search still whitespace-tokenizes, Japanese users get a search box that essentially cannot find anything, because every query becomes one enormous unmatchable token.
- **German compounding** is its own edge case: `"Lebensversicherungsgesellschaft"` (life insurance company) is one unbroken word containing three meaningful sub-words. Search that on the sub-word "Versicherung" (insurance) and a naive analyzer that doesn't decompound finds nothing.

The practical consequence: you cannot pick one analyzer and ship it globally. A multi-language product needs a **per-language (or per-locale) analyzer**, selected and stored per document, applied consistently for that document's language at both index and query time.

### The famous edge cases

**C++ and the tokenizer that eats punctuation.** Most general-purpose tokenizers treat `+`, `#`, `.`, and similar symbols as separators, not as meaningful characters. Feed `"C++"` in and you often get the token `"C"` out — the `++` is discarded as punctuation. Now a user searching your docs site for `"C++"` gets results for the letter C, mixed with false positives, and can never search for the language itself. The same failure hits `"C#"`, `"Node.js"` (may tokenize to `"node"` + `"js"`, which is usually fine, but `.NET` can become just `"net"`, a much more common and noisy token), and `"@mentions"` or `"#hashtags"` where the symbol *is* the semantic content. Fixing this requires custom tokenizer rules (a character filter or a token pattern override) that special-case the symbols your domain actually cares about — there's no default that gets every domain right, because "is `+` meaningful" depends entirely on whether you're indexing programming docs or algebra homework.

**Stop-word swallowing.** Stop-word lists are tuned for prose, not for names, titles, or phrases where the "stop word" is actually the meaning. Classic casualties:

- `"The Who"` (the band) — strip "the" and you're searching for `"who"`, a near-useless single common word.
- `"To Be or Not to Be"` — strip "to", "or", "not" and you're left searching `"be"` twice.
- `"Vitamin A"` — "a" is almost always a stop word; strip it and you can't distinguish Vitamin A from Vitamin D in a query, or from the phrase "vitamin" alone.
- `"in-n-out"`, `"a-ha"` — brand names that are *built from* stop words.

The fix is never "remove stop-word filtering everywhere" (that reintroduces noise for genuinely common words across millions of documents) — it's scoping the stop-word list to your domain, or disabling it for specific fields (a `title` or `brand_name` field might skip stop-word removal entirely while a `body` field keeps it), or promoting exact-phrase and quoted-query handling so `"The Who"` as a quoted phrase bypasses the stop-word-stripped path.

> **Common misconception:** "Stemming and lemmatization are basically the same thing, pick whichever." They trade off differently. Stemming is a fast rule-based chop (Porter, Snowball) that can produce non-words ("universe" and "university" both stem toward "univers") and is language-mechanical, not dictionary-aware. Lemmatization uses a real dictionary/morphological analysis to produce an actual root word ("better" → "good"), is more accurate, and is slower and heavier. Most search engines default to stemming because it's cheap and good enough; reach for lemmatization when precision matters more than throughput and you can afford the cost.

> **Common misconception:** "I can change my stop-word list or swap stemmers any time, it's just config." Changing the analyzer changes what tokens exist in the index. Every document indexed under the old analyzer has old tokens; the new analyzer will tokenize incoming queries differently. The two vocabularies drift apart silently — nothing errors, results just quietly get worse — until you reindex every existing document with the new analyzer. This is your first real preview of the freshness/reindexing problem covered fully in [Lesson 9](./L09-indexing-pipeline-freshness.md): an analyzer change is a full-reindex event, not a config hot-swap.

## The workflow (copy this)

When you're setting up or debugging an analyzer for a new field or language, work in this order:

1. **Identify the field's language(s).** Single language, known at write time? Fixed per-field analyzer. Multi-language content (user-generated text, i18n product catalog)? You need a `language` column/attribute per document and an analyzer selected dynamically per row — not one global analyzer.
2. **Decide what "the same word" means for this field.** A `title` or `product_name` field usually wants light-touch normalization (lowercase, accent-folding) but *no* aggressive stemming and often *no* stop-word removal, because titles are short and every word is signal. A `body` or `description` field wants the full pipeline (stemming, stop-words) because it's long-form prose where common words really are noise.
3. **List your domain's punctuation-bearing terms.** `C++`, `C#`, `.NET`, `Node.js`, ticker symbols (`$AAPL`), hashtags, model numbers with dashes (`SN-2000`). For each one, check what the default tokenizer does to it (see step 5) and add character-filter or custom-pattern overrides for the ones that break.
4. **List your domain's stop-word casualties.** Brand names, titles, or short phrases built from common words. Either exempt the specific field from stop-word filtering, or rely on exact-phrase/quoted-query matching for these cases.
5. **Test index-time and query-time output side by side.** Run the *exact same string* through the analyzer as if it were being indexed, and again as if it were a query, and diff the token lists. They must be identical for the same input. In Postgres this means literally comparing `to_tsvector('english', text)` against `to_tsquery('english', text)` output for the same phrase (both covered mechanically in Lesson 4) — if a term survives indexing but the equivalent query strips it (or vice versa), you've found a bug before a user does.
6. **Reindex whenever the analyzer changes.** Any edit to the stop-word list, stemmer, tokenizer rules, or language mapping invalidates existing tokens. Treat it as a migration, not a config tweak.

```mermaid
flowchart TD
    Start["New field or language to support"] --> Q1{"Known single language?"}
    Q1 -->|Yes| Fixed["Fixed per-field analyzer"]
    Q1 -->|No, multi-language content| Dyn["Per-document language attribute<br/>+ dynamic analyzer selection"]
    Fixed --> Sig{"Is every word signal?<br/>(titles, names, codes)"}
    Dyn --> Sig
    Sig -->|Yes| Light["Light pipeline:<br/>normalize only, skip stemming/stop-words"]
    Sig -->|No, long-form prose| Full["Full pipeline:<br/>tokenize, normalize, stop-words, stem"]
    Light --> Test["Diff index-time vs query-time tokens<br/>for the same test string"]
    Full --> Test
    Test --> Reindex["Any analyzer change → full reindex"]
```
**The field's content shape (short/identifying vs. long/prose) decides how aggressive the pipeline should be — one global analyzer is a smell.**

## Produce the artifact

Build a small **analyzer test table** for your product — a checklist you run before shipping any analyzer change. You don't need a real database for this; it's a design artifact you fill in by hand or with a quick script, and it becomes your regression test once you do wire it to Postgres or an engine.

| Input string | Field | Expected tokens (your call) | Actual tokens (test it) | Pass? |
|---|---|---|---|---|
| `"C++ developers"` | body | `c++`, `develop` (or similar) | | |
| `"The Who tickets"` | title | `the`, `who`, `ticket` (stop-words kept for title) | | |
| `"Café Münster"` | body | `cafe`, `munster` | | |
| `"running vs runners"` | body | `run`, `run` (stemmed to same root) | | |
| `"Vitamin A deficiency"` | body | decide: keep "a" or accept loss | | |
| `"我喜欢搜索"` (if you support Chinese/Japanese) | body | segmented multi-token, not one blob | | |

Fill the "Expected" column *before* you look at what your analyzer actually does — that's the point. Then run each string through your real pipeline (Postgres `to_tsvector`, or your engine's analyze/`_analyze` API) and fill "Actual." Any mismatch is a decision you need to make consciously (accept the loss, add an override, or exempt the field) rather than discover in production when a user can't find "The Who."

## Pitfalls

- **Changing the analyzer without reindexing.** Old documents keep old tokens; new queries use new tokens. Results silently degrade with no error to alert you. Always reindex after any analyzer change (Lesson 9 covers the zero-downtime version of this).
- **One global analyzer for a multi-language product.** English stop-words and an English stemmer applied to French or Japanese content doesn't just under-perform, it can actively break matching (Japanese with no segmentation at all).
- **Over-aggressive stemming/stop-words on identifying fields.** Product names, titles, SKUs, and brand names are exactly the fields where you want *less* normalization, not more — every character can be the difference between two products.
- **Assuming punctuation is always noise.** `C++`, `C#`, `$`, `#hashtag` — treat these case by case; test what your tokenizer actually does to your domain's real vocabulary instead of trusting the default.
- **Testing only the happy path.** If you only ever type plain lowercase English into your own search box during development, you will never notice the Café/C++/Vitamin A/Japanese failures until a real user hits them.
- **Confusing stemming with spelling correction.** Stemming reduces *inflected forms of a correctly spelled word* to a root. It does nothing for a genuine typo (`"resturant"`). Typo tolerance is a separate mechanism (fuzzy matching / edit distance), covered when we reach [Lesson 8](./L08-facets-filters-typo-tolerance.md) — don't expect the analyzer to fix misspellings.

## Terms used

- **Analyzer** — the full pipeline (tokenize → normalize → stop-words → stem/lemmatize) that converts raw text into searchable tokens.
- **Tokenizer** — the specific stage that splits raw text into candidate word units; language- and rule-dependent.
- **Normalization** — lowercasing and Unicode/accent-folding so equivalent forms of a word collapse to one token.
- **Stop-words** — very common, low-information words removed to reduce index noise and improve signal.
- **Stemming** — fast, rule-based reduction of a word to an approximate root (may not be a real word).
- **Lemmatization** — dictionary/morphology-aware reduction of a word to its true dictionary root; slower, more accurate.
- **Token** — the final unit of text stored in the index and matched against at query time.
- **Segmentation** — word-boundary detection for languages without whitespace between words (Chinese, Japanese, Thai).
- **Character filter** — a pre-tokenization rule that rewrites specific characters or patterns (used to rescue things like `C++` from being shredded).

## Going deeper

- Read your database's or engine's analyzer documentation for the *exact* default stop-word list and stemmer it ships with for your primary language — defaults vary between systems and even between versions, and "English" analyzers are not all identical.
- If you support any language without whitespace-delimited words (Chinese, Japanese, Korean, Thai), research the segmentation library your chosen engine integrates with (this is usually a plugin or extension, not built in) before you assume search "just works" for that locale.
- Look at how your current system tokenizes your own product's ten most important short strings (brand name, top product names, any acronyms you use in-house) — this is the fastest way to find your own C++ problem before a customer does.

## Check yourself

1. Why must the analyzer run identically at index time and query time? What breaks if it doesn't?
2. A user searches your docs site for `"C++"` and gets irrelevant results about the letter C. What's the likely root cause, and where in the pipeline does it happen?
3. Why can't you use one global analyzer configuration for a product that supports English, German, and Japanese?
4. What's the practical difference between stemming and lemmatization, and when would you choose the heavier one?
5. You just changed your stop-word list to stop swallowing "The Who." Is your work done? Why or why not?

<details><summary>Answers</summary>

1. Tokens are only comparable if they came from the same transformation. If indexing produces `"run"` from `"running"` but the query-time analyzer is different and produces `"running"` unchanged, the two will never match even though a human considers them the same word. The analyzer effectively defines the vocabulary the whole search system operates in — it must be one consistent vocabulary on both sides.
2. The default tokenizer almost certainly treats `+` as punctuation/a separator and discards it, turning `"C++"` into the token `"C"` at index time (and likely at query time too, which is why it "matches" but matches the wrong thing — every document containing a lone letter C). The fix is a custom tokenizer rule or character filter that preserves `+` for this kind of term.
3. Stop-word lists, stemmers, and even tokenization strategy (segmentation vs. whitespace-splitting) are language-specific. English stop-words mean nothing applied to German; an English stemmer mangles German compounds; and neither an English nor German tokenizer will correctly split Japanese text, which has no whitespace between words at all. You need per-language (or per-document) analyzer selection, not one global setting.
4. Stemming is a fast, rule-based, mechanical chop that can produce non-dictionary fragments (both "universe" and "university" can stem toward "univers"); lemmatization uses real morphological/dictionary knowledge to produce an actual root word and is more accurate but slower and heavier. Choose lemmatization when match precision matters more than raw throughput/cost, and you can afford the extra processing.
5. No — you also need to reindex every existing document with the new analyzer. Old documents still hold tokens produced by the pre-change pipeline; only new writes will reflect the new stop-word list until a reindex brings everything onto the same vocabulary.

</details>

## TL;DR

- The analyzer (tokenize → normalize → drop stop-words → stem/lemmatize) decides the entire vocabulary search can ever match against — get it wrong and no ranking algorithm can compensate.
- It must run **identically** at index time and query time, or index tokens and query tokens live in different vocabularies and silently stop matching.
- Every stage is language-specific: stop-word lists, stemmers, and even tokenization itself (Chinese/Japanese/Thai need segmentation, not whitespace-splitting) vary per language.
- `C++`, `C#`, `.NET`, hashtags, and similar punctuation-bearing terms are commonly shredded by default tokenizers — test your domain's real vocabulary, don't trust defaults.
- Stop-word lists swallow meaning in names and titles ("The Who," "Vitamin A," "To Be or Not to Be") — scope stop-word removal per field, don't apply it globally.
- Stemming is cheap and rule-based (can produce non-words); lemmatization is dictionary-accurate and slower — pick based on whether precision or throughput matters more.
- Identifying fields (titles, product names, SKUs) usually want a lighter pipeline than long-form prose fields — one global analyzer for every field is a smell.
- Stemming is not spelling correction — typo tolerance is a separate mechanism, covered later in the ladder.
- Any analyzer change (stop-words, stemmer, tokenizer rules, language mapping) invalidates existing index tokens and requires a full reindex — it is a migration, not a config hot-swap.
