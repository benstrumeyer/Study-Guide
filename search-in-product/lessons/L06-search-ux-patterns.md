# Search UX: Debounce, Highlighting, Pagination, Zero-Results
> The interface is half of search quality — a perfect backend behind a laggy, unlabeled, dead-end box still feels broken.

**Tier:** 6/10 - Search UX Patterns | **Lesson handle:** `search-ux-patterns`

## Intuition

Picture two products with the identical Postgres `tsvector` query underneath. Product A fires a request on every keystroke, races itself, occasionally flashes stale results, shows a raw `OFFSET 500` page-10 link that takes four seconds to load, and on a typo just shows a blank white box that says "No results." Product B waits a beat after you stop typing, cancels the in-flight request when you type more, underlines the words that matched, gives you a "next" button that stays fast at page 50, and on a typo says "No results for 'wireles headphones' — did you mean wireless headphones?" with three suggested categories underneath.

Same ranking algorithm. Wildly different product. Everything covered in Lessons 1-5 and 7-10 (LIKE, tokenization, Postgres FTS, BM25, dedicated engines, facets) builds the *engine*. This lesson is the *dashboard, pedals, and windshield* — the layer users actually touch, and the layer where most "our search is bad" complaints are actually UX complaints wearing a ranking-quality costume. Before you re-tune relevance, check whether the real bug is that the box is slow, the results are unreadable, or the empty state gives up on the user.

## What's actually happening

There are four separate UX subsystems bolted onto every search box, each with its own failure mode:

**1. Input handling (debounce + cancellation).** A search-as-you-type box fires a network request per keystroke by default. Type "headphones" (11 characters) and you can trigger 11 requests, arriving out of order, each one racing the others back across the network. The classic bug: you type fast, the request for "head" is slow, the request for "headphones" is fast, "headphones" results render, then "head" results arrive late and *overwrite* them. The user sees results for a query they no longer have in the box.

The fix is two independent techniques that are often confused for one thing:
- **Debounce** delays firing the request until the user pauses typing (e.g., wait 150-300ms after the last keystroke before sending). This cuts request *volume*.
- **Request cancellation** (via `AbortController` on the client, or simply tagging each request with a sequence number and discarding responses that aren't the latest) prevents *stale* responses from clobbering fresh ones. This fixes correctness, not volume.

You need both. Debounce alone still lets a slow "he" request outrace a fast "headphones" request if the network is uneven — you must cancel or ignore out-of-order responses regardless of debounce.

**2. Autocomplete vs. search-results are different queries.** It's tempting to treat the dropdown suggestions under the search box as "the same search, just fewer results." It isn't. Autocomplete is a **prefix query** — the user typed "head" and expects "headphones," "headband," "headset" — while full search is a **term-match query** over complete, tokenized words. If you run your full-text search engine's normal analyzer on "head", it won't match a document containing only the whole word "headphones" unless you've built a dedicated prefix index (edge n-grams, a trie, or a `LIKE 'head%'`-style prefix structure — see Lesson 8 on n-grams). Conflating the two produces the common bug where autocomplete shows nothing until you finish typing a whole word.

**3. Highlighting matched terms.** Once results render, the user has to scan them to find why each one matched. Bolding or underlining the matched term(s) in the title/snippet is the single highest-leverage trust signal in a results list — it turns "the algorithm decided this" into "you can see why." Two implementation paths: dedicated engines return highlighted fragments natively (Elasticsearch/OpenSearch `highlight`, Meilisearch `_formatted`, Typesense `highlight`); with Postgres you build it yourself with `ts_headline()`, which takes the same `tsquery` used for ranking and wraps matches in your chosen markup. The trap: highlighting must run against the *same analyzed tokens* the query matched — if your query matched the stemmed root "run" inside "running," a naive substring highlighter looking for the literal string "run" in "running" will get it right by luck, but looking for "run" in "runs" and highlighting nothing (or the wrong span) is a common failure when highlighting is bolted on as a separate substring-search pass instead of reusing the tokenizer's match spans.

**4. Pagination — cursor beats OFFSET at depth.** `SELECT ... OFFSET 500 LIMIT 20` looks innocent and is a documented performance cliff: the database (or engine) still has to *compute and discard* the first 500 rows in ranked order before returning your 20, so deep pages get linearly slower as offset grows, and results can shift under you if the ranked set changes between page loads (a new document scores higher than the last item on page 3, and now every subsequent OFFSET is off by one — you see a duplicate or skip a result). Elasticsearch caps deep pagination outright (its `index.max_result_window`, default 10,000, exists specifically to stop this pattern) and pushes you toward `search_after`/scroll for depth.

The fix is **cursor-based (keyset) pagination**: instead of "give me rows 500-520," you say "give me the next 20 rows after the one ranked (score=0.83, id=4471)." The database seeks directly to that position using the same sort key instead of scanning and discarding everything before it, and because the cursor is a real value from a real row, results don't shift underneath a re-render. The UX cost is you lose "jump to page 7" — cursor pagination is inherently sequential (next/previous), which is exactly why infinite-scroll and "load more" interfaces pair naturally with it, while numbered-page UIs pair with OFFSET and accept the depth ceiling.

**5. The zero-result state is a design surface, not an error.** A blank "No results found." page is a dead end — the user typed something, got nothing, and now has to guess what to do next. Every zero-result render should actively try to route the user somewhere: spelling correction ("did you mean"), a broadened query (drop the least-selective filter, or fall back from AND to OR across terms), suggested categories or popular items, or a visible way to relax an active filter that's silently zeroing out an otherwise-good query. The last one — a filter combination that has zero matches — is worth calling out because it's often mistaken for "the search failed" when the search query matched fine and a facet filter (Lesson 8) is what zeroed it out; the fix there is showing the user *which* filter did it, not re-tuning relevance.

```mermaid
sequenceDiagram
    participant U as User (typing)
    participant C as Client
    participant S as Search backend

    U->>C: "h"
    U->>C: "he"
    U->>C: "hea"
    Note over C: debounce timer resets each keystroke
    U->>C: "head" (pause > debounce window)
    C->>S: request A: prefix query "head"
    U->>C: "headp"
    Note over C: cancel request A
    C->>S: request B: prefix query "headp"
    S-->>C: response A (arrives late, discarded)
    S-->>C: response B (rendered)
```
**Debounce limits how often you ask; cancellation guarantees you only render the answer to the question you're currently asking.**

> **Common misconception:** "Debouncing the input is enough to prevent stale results." It isn't — debounce controls *when* you send a request, not *which* response wins the race. On an uneven network, an earlier, smaller query can still return after a later, larger one. You need explicit cancellation or a monotonic sequence number to discard late arrivals, independent of debounce.

```mermaid
flowchart TD
    A[User submits a query] --> B{Any results?}
    B -- Yes --> C[Render ranked list<br/>with highlighted matches]
    B -- No --> D{Active filters?}
    D -- Yes --> E["Show which filter zeroed it out<br/>+ offer to clear it"]
    D -- No --> F{Likely typo?}
    F -- Yes --> G["Did you mean...<br/>+ auto-broadened results"]
    F -- No --> H[Show popular/related items<br/>+ category suggestions]
```
**A zero-result screen should diagnose the cause (filter, typo, or genuinely nothing) and offer a specific next step, not a blank page.**

## The workflow (copy this)

Applying these patterns to an existing search box, in order:

1. **Instrument first.** Before touching UI, confirm what's actually slow or broken: open the network tab, type a realistic query at normal speed, and count requests fired vs. requests you'd want. If you see one request per keystroke with no cancellation, that's your debounce/cancel bug, independent of anything else.
2. **Add debounce (150-300ms is a reasonable starting range, tune by feel) on the input handler**, not on the render — you still want to update the text box instantly, only the network call is delayed.
3. **Add cancellation.** Tag every outgoing request with an incrementing sequence number (or use `AbortController`); on response, discard anything that isn't the latest sequence number, regardless of arrival order.
4. **Split autocomplete from full search explicitly** — decide up front whether the dropdown hits a dedicated prefix endpoint/index or is out of scope for v1. Don't let "autocomplete" quietly become "full search with a small page size," because it will silently fail to match whole-word content on partial input.
5. **Wire up highlighting using the engine's native feature** (`ts_headline` for Postgres, `highlight` for Elasticsearch/OpenSearch/Typesense, `_formatted` for Meilisearch) rather than a hand-rolled substring search, so highlight spans always agree with what actually matched.
6. **Pick a pagination model deliberately, not by default.** If depth beyond a few hundred results is realistic and the UI is scroll/load-more, use a cursor. If the UI needs numbered jump-to-page and result sets stay shallow (a few thousand rows, tolerable OFFSET cost), OFFSET is fine — don't cursor-ify a UI that doesn't need it.
7. **Design the zero-result state last, deliberately, as its own screen** — not as a fallback string. Decide what "no results" should offer: spelling correction, filter diagnosis, or suggested content, and mock it as its own state, not an afterthought in the results component.

## Produce the artifact

Write a one-page **Search UX spec** for a real or hypothetical search box in your product. Include:

1. **Input handling table** — debounce delay chosen, cancellation mechanism, and what happens to the text box during the delay (does it show a spinner? does the previous result set stay visible or clear immediately?).
2. **Autocomplete decision** — is it in scope? If yes, name the prefix-query mechanism (edge n-gram index, engine-native prefix search, or `LIKE 'x%'` over a small denormalized table) and confirm it's a genuinely separate index/query path from full search.
3. **Highlighting** — which field(s) get highlighted, and confirm the mechanism reuses the query's match tokens (not a second substring pass).
4. **Pagination model** — OFFSET or cursor, with one sentence justifying the choice against realistic result-set depth and the UI's navigation pattern (numbered pages vs. load-more/infinite scroll).
5. **Zero-result state mock** — write the actual copy and the 2-3 fallback actions offered (spelling correction, filter-clear, suggested items), and note how the UI distinguishes "your filters zeroed this out" from "nothing matches at all."

This artifact is the thing you'd actually hand to a designer or put in a PR description — concrete choices, not principles.

## Pitfalls

- **Debouncing the render instead of the request.** If you delay updating the input box itself, typing feels laggy. Delay the network call; keep the input instant.
- **Confusing debounce with throttle.** Debounce waits for a pause; throttle fires at a fixed rate regardless of pauses. For search-as-you-type, debounce is almost always what you want — you care about the user's *final* intent, not a steady drip of intermediate ones.
- **No cancellation, "fixed" by a longer debounce.** Cranking the debounce delay up to mask race conditions makes the box feel sluggish and doesn't actually guarantee ordering under a genuinely uneven network — fix it with cancellation, not delay.
- **Autocomplete built as "full search with `LIMIT 5`."** Works fine in the demo, then fails on real content because the analyzer tokenizes on word boundaries and a partial word matches nothing until it's complete.
- **Highlighting via a second, independent substring search.** Drifts from what actually matched (stemming, synonyms, typo-tolerance all make the matched text differ from the literal query string), producing highlights that are subtly wrong or missing.
- **Deep OFFSET pagination in a product where users actually page deep** (support ticket search, admin tooling, log search) — this is where the OFFSET cost cliff and result-drift bug actually bite; low-depth consumer search rarely notices.
- **Treating zero-results as an error state to log and forget**, rather than a state to design. A search box that regularly returns zero results and offers nothing back is silently training users to stop using it.
- **Filter-caused zero-results presented identically to true zero-results.** Users blame "search is broken" when actually their own filter combination (in stock + under $20 + 5-star rating) is simply too narrow — surfacing which constraint did it turns frustration into a one-click fix.

## Terms used

- **Debounce** — delaying an action (here, firing a network request) until a pause in the triggering events (keystrokes) has elapsed.
- **Throttle** — firing an action at a capped rate regardless of how often the trigger fires; distinct from debounce.
- **Request cancellation** — aborting or discarding an in-flight/late-arriving response so it can't overwrite a more recent one; via `AbortController` or a sequence-number check.
- **Prefix query** — a query matching documents whose tokens *start with* the given text, as opposed to a full-token match; the mechanism behind autocomplete.
- **`ts_headline()`** — Postgres function that generates a highlighted excerpt from a document given the same `tsquery` used to rank it.
- **OFFSET pagination** — requesting page N by skipping (and discarding) the first N×pageSize ranked rows; cost grows with offset depth.
- **Cursor / keyset pagination** — requesting the next page by referencing the last-seen row's sort key, letting the database seek directly instead of scanning-and-discarding.
- **`search_after`** — Elasticsearch/OpenSearch's cursor-pagination mechanism, used in place of deep `from`/`size` (OFFSET-style) pagination.
- **Zero-result state** — the UI shown when a query returns no matches; treated here as a designed fallback surface, not a default error string.

## Going deeper

- Read your engine's highlighting docs directly rather than reimplementing it: Postgres `ts_headline`, Elasticsearch/OpenSearch `highlight`, Meilisearch `_formatted`/`_matchesPosition`, Typesense `highlight`.
- Look at `index.max_result_window` in Elasticsearch/OpenSearch and its interaction with `search_after` — a concrete example of an engine forcing the cursor pattern once OFFSET depth crosses a threshold.
- Compare how a few real products handle zero-results (an e-commerce search with no matches vs. a docs-site search vs. an app-store search) — notice which ones diagnose the *cause* (typo vs. filter vs. genuinely nothing) versus which just print "no results."

## Check yourself

<details><summary>Q1. Why isn't debounce alone enough to prevent stale results from overwriting fresh ones?</summary>
<p></p>
<details><summary>Answer</summary>
Debounce only controls how often requests are sent (waiting for a pause in typing) — it says nothing about the order in which responses come back. On an uneven network, an earlier, smaller-query request can still resolve after a later, larger-query request. Without explicit cancellation (AbortController or a sequence-number check to discard out-of-order responses), a late-arriving stale response can render over fresher results.
</details>
</details>

<details><summary>Q2. Why does an autocomplete dropdown often need a separate query mechanism from full search, rather than just reusing the search endpoint with a smaller page size?</summary>
<p></p>
<details><summary>Answer</summary>
Full search matches complete, analyzed tokens (after tokenization/stemming). Autocomplete needs to match on a partial word the user hasn't finished typing — a prefix query. Running a partial string through the normal token-match query typically matches nothing until the word is complete, so autocomplete needs its own prefix-oriented index or query path (edge n-grams, a trie, or a prefix-indexed structure).
</details>
</details>

<details><summary>Q3. Why does deep OFFSET pagination get slower as the page number increases, and what does cursor/keyset pagination do differently?</summary>
<p></p>
<details><summary>Answer</summary>
`OFFSET N` still requires the database or engine to compute and discard the first N ranked rows before returning the requested slice, so cost grows with N. Cursor pagination instead references the sort key of the last-seen row and seeks directly to the next position, avoiding the scan-and-discard step — at the cost of losing arbitrary "jump to page K" navigation, which is why it pairs naturally with next/previous or infinite-scroll UIs.
</details>
</details>

<details><summary>Q4. A results list is nested under a highlighting feature that does a separate substring search for the literal query text to bold matches. What's the bug this introduces, and why?</summary>
<p></p>
<details><summary>Answer</summary>
The literal query string can differ from what actually matched — stemming ("running" matching a query for "run"), synonyms, or typo-tolerance all mean the matched text isn't a literal substring of the query. A separate substring pass will miss those matches or highlight the wrong span. Highlighting should reuse the same match information the query engine produced (e.g., `ts_headline` given the same `tsquery`, or the engine's native highlight feature) rather than re-deriving matches independently.
</details>
</details>

<details><summary>Q5. A user applies three filters and gets zero results. What should the empty state do differently than a true "nothing matches this query" zero-result state?</summary>
<p></p>
<details><summary>Answer</summary>
It should diagnose that the filters — not the underlying search query — caused the empty set, and tell the user which constraint(s) to relax, ideally with a one-click way to clear a specific filter. Presenting it identically to a genuine no-matches state reads as "search is broken" when the fix is simply loosening an overly narrow filter combination.
</details>
</details>

## TL;DR

| Pattern | What it solves | Key implementation detail |
|---|---|---|
| Debounce | Too many requests per keystroke | Delay firing on the network call, not the input render |
| Cancellation | Stale/out-of-order responses overwriting fresh ones | `AbortController` or sequence numbers; independent of debounce |
| Autocomplete as prefix query | Partial-word input matching nothing | Separate prefix index/query path from full search |
| Highlighting | User can't see why a result matched | Reuse the query's match tokens (`ts_headline`, engine-native `highlight`) — don't re-derive with a second substring search |
| OFFSET pagination | Simple numbered pages | Cost grows with depth; can drift if ranked set changes mid-browse |
| Cursor/keyset pagination | Deep pagination performance and stability | Seeks from last-seen sort key; pairs with next/previous or infinite scroll, not jump-to-page |
| Zero-result state | Dead-end UX on no matches | Diagnose cause (typo, filter, or genuine nothing) and offer a specific next action |
| Filter-caused zero-results | Misread as "search is broken" | Show which filter zeroed it out, offer one-click clear |
