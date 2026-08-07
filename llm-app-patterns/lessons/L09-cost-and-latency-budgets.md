# Cost & Latency Budgets
> Set a per-request cost and latency budget, then hit it with model tiering, prompt caching, batching, and token discipline.

**Tier:** 9/10 - Expert | **Lesson handle:** `cost-and-latency-budgets`

## Intuition

Every earlier lesson in this ladder treated "make a model call" as the atomic unit of work. This lesson treats it as a *line item*. Once your feature ships, someone — a founder, a finance person, your own dashboard — is going to ask two questions you can't dodge with vibes: "how much does one request cost?" and "how long does the user wait?" If you don't have a number for those, you don't have a production LLM feature, you have a demo that hasn't been billed for yet.

The shift in mindset is from "does the LLM call work" to "does the LLM call work *inside a budget I set on purpose*." A budget is not a hope ("hopefully this stays cheap") or an accident (whatever the default model happens to cost). It's a number you write down before you build — "$0.02 per request, p95 under 3 seconds" — and then you architect toward it using four levers: which model answers the request (tiering), whether you can avoid re-paying for context you've already sent (caching), whether the request needs to happen right now or can wait (batching), and how many tokens you're actually spending versus how many you need to (token discipline).

The reason this is the *expert* rung and not something you bolt on later: it changes the shape of the system. A single-model, no-cache, always-synchronous design cannot retrofit into a budget-aware one without touching your prompt structure, your routing logic, and often your product's latency contract with users. Budgets are a design constraint, not a cost-cutting patch.

## What's actually happening

Every dollar and every millisecond in an LLM feature comes from one of four places, and each has its own lever.

**1. Model tiering — you're not stuck with one model.** Anthropic ships models in a deliberate price/capability ladder: a fast, cheap tier for simple, high-volume work; a balanced mid tier for most product surfaces; and a top tier for the hardest reasoning and longest-horizon agentic work. As of this writing the rough shape (check the Models API for current numbers, since these move) is roughly a 5x spread between the cheapest and most capable widely-used tiers, and a further step up for the frontier tier above that. The core insight: **not every call in your product needs the same model.** A classification step, an intent router, a "does this input look like spam" gate — these are exactly the kind of narrow, well-specified task a cheap, fast model handles at near-parity with an expensive one. Save the expensive model for the step where quality differences actually show up in the output the user sees.

**2. Prompt caching — stop paying full price for the same context twice.** If your system prompt, your tool definitions, or a large piece of retrieved context is byte-identical across requests (or across turns in one conversation), the API can cache the processed form of that prefix and charge you a fraction of the input price to reuse it, instead of full price to reprocess it every time. This is the single highest-leverage lever available to you if your application has *any* repeated structure — and almost every production LLM feature does: the same system prompt on every call, the same tool schema, the same retrieved knowledge base chunk reused across many user turns.

**3. Batching — not every request needs an answer right now.** If the human isn't staring at a spinner waiting for this specific output — nightly report generation, bulk classification of a backlog, embedding a corpus — you can submit it asynchronously at a steep discount in exchange for a completion window measured in minutes to hours instead of seconds. This is pure architecture: batching only works for requests you can decouple from a synchronous user-facing turn.

**4. Token discipline — every token in and out is billed, so stop sending and generating tokens you don't need.** This is the boring, unglamorous lever, and it's usually where the biggest single-request savings hide: trimming retrieved context to what's actually relevant (cross-link the retrieval lesson), capping `max_tokens` to what the task needs instead of leaving it wide open, choosing a lower reasoning-effort setting for tasks that don't need deep deliberation, and not re-sending conversation history you could compact or drop.

None of these levers work in isolation. A cheap model reading an uncached 20,000-token system prompt on every call can cost more than an expensive model reading a cached one. The budget is the thing that forces you to reason about all four levers together instead of reaching for whichever one is top of mind.

```mermaid
flowchart TD
    A[Incoming request] --> B{Can this wait<br/>minutes to hours?}
    B -- Yes --> C[Batch API<br/>~50% off, async]
    B -- No, needs sync response --> D{Is this step<br/>simple/narrow?}
    D -- Yes --> E[Cheap/fast tier model]
    D -- No, needs deep reasoning --> F[Capable tier model]
    E --> G{Repeated prefix<br/>across calls?}
    F --> G
    G -- Yes --> H[Cache it — pay ~0.1x on reuse]
    G -- No --> I[Send as-is]
    H --> J[Set max_tokens + effort<br/>to what the task needs]
    I --> J
    J --> K[Request within budget]
```
**Takeaway: every request passes through four independent yes/no decisions — sync vs. batch, cheap vs. capable, cacheable vs. not, tight vs. loose token settings — and the budget is what forces you to answer all four on purpose.**

> **Common misconception:** "Prompt caching makes the expensive model roughly as cheap as the cheap model, so I don't need to bother with tiering." Caching only discounts the *shared prefix* — your system prompt, tool definitions, retrieved static context. It does nothing for the *variable* part of the request (the user's actual message, the model's actual output), and it does nothing for the fact that a more capable model's per-token price is higher across the board, cached or not. Caching and tiering are separate, additive levers. Skipping tiering because you cached the system prompt leaves real money on the table on every single request's uncached tokens.

## The workflow (copy this)

1. **Write the budget down before you build.** One line: "$X per request at p95, Y seconds latency at p95." If you can't state this, you don't have a target — go get one from whoever owns the product economics. A support-ticket triage feature and a real-time coding assistant have wildly different budgets; don't guess.
2. **Profile the request path.** For each LLM call in the feature, list: which model, roughly how many input/output tokens, is it on the synchronous user-facing path or can it be deferred, and does it share a prefix with other calls (system prompt, tools, retrieved docs).
3. **Assign the cheapest model tier that meets the quality bar for each call, not for the feature as a whole.** A multi-step pipeline (extract → classify → summarize) can mix tiers freely — this is normal, not a compromise. Verify quality at the cheap tier with real evals before committing; don't assume, measure.
4. **Identify every repeated prefix and add a cache breakpoint.** System prompt, tool schemas, retrieved reference material that's stable across many calls — cross-link the streaming and retrieval lessons for where these prefixes come from. Verify you're actually getting cache hits (see below) — a silent cache miss is a common failure mode and it costs you the *write* premium with none of the *read* discount.
5. **Move anything that doesn't need a synchronous answer to the batch path.** Ask literally: "does a human need this specific output in the next few seconds?" If not, it's a batching candidate.
6. **Set `max_tokens` and reasoning effort deliberately per call, not to a default you copy-pasted.** A classification call that returns one word does not need a max_tokens of 8000 with high effort. Right-size both to the task.
7. **Instrument cost and latency per request** (cross-link the observability lesson) so the budget is a number you check, not a number you assumed.
8. **Re-measure after every change.** Tiering, caching, and effort settings all shift quality as well as cost — the goal is the budget *and* the bar, not the budget instead of the bar.

## Produce the artifact

Take one real (or realistic) multi-step LLM feature you're building or maintaining, and produce a **cost and latency budget sheet** — a short table, one row per LLM call in the pipeline:

| Call | Model tier | Sync or batch | Cacheable prefix? | Est. input tokens (cached / uncached) | Est. output tokens | max_tokens set | Est. cost/request | Est. latency |
|---|---|---|---|---|---|---|---|---|
| Intent router | cheap | sync | yes (system prompt) | 50 / 300 | 20 | 100 | $0.0003 | ~0.3s |
| Retrieval-grounded answer | mid | sync | yes (system + retrieved doc) | 200 / 1200 | 400 | 800 | $0.005 | ~2s |
| Nightly digest summarization | mid | **batch** | yes (system prompt) | 100 / 5000 | 600 | 1000 | $0.004 (50% off) | N/A (async) |

Then write one paragraph per row justifying the model tier and the sync/batch choice — "why not the cheap model here" or "why not batch this." Total the per-request cost across the synchronous path (batch calls don't count against your live-request budget) and compare it to your stated target from Step 1 of the workflow. If it doesn't fit, the sheet tells you exactly which row to attack first — usually the biggest uncached-token count or the most expensive model tier assigned to the least demanding task.

## Pitfalls

- **Tiering the whole feature instead of tiering each call.** "This feature uses the capable model" is a decision made once and never revisited, even as the feature grows steps that don't need it. Tier per call.
- **Caching the wrong part of the prompt.** Caching is a *prefix* match — if you put user-specific or timestamped content before your stable system prompt and tool list, you invalidate the cache on every single request and get zero benefit while still paying the write premium. Stable content first, volatile content last (cross-link the streaming lesson's discussion of request shape).
- **Never checking whether you're actually getting cache hits.** A cache miss is silent — no error, just full price. If you don't check the cache-usage fields on the response, you can ship a caching "optimization" that's actually contributing to your bill, not saving it.
- **Batching something the user is waiting on.** Batch completion windows are measured in minutes to hours with no hard guarantee of sub-second turnaround — if a human is looking at a spinner, that request is not a batching candidate, full stop.
- **Leaving `max_tokens` at a huge default "just in case."** `max_tokens` doesn't cost you anything if the model stops early — but a needlessly high value paired with a task that tends to ramble, or a high reasoning-effort setting on a task that doesn't need deep deliberation, quietly inflates both cost and latency on every call.
- **Optimizing cost while ignoring the quality bar.** A cheaper model or lower effort setting that produces output your users bounce off of isn't cheaper — it's cost-shifted onto support tickets, re-prompts, and churn. Budgets and quality bars are set together, not cost-first.
- **Treating the budget as a one-time exercise.** Model pricing changes, your traffic mix changes, your prompts grow. A budget sheet from six months ago is a historical document, not a current constraint — re-measure on a cadence.

## Terms used

- **Model tiering** — routing different calls (or different requests) to different model tiers based on task difficulty, so you pay premium pricing only where premium capability is actually needed.
- **Prompt caching** — reusing the processed form of a repeated prompt prefix across requests, billed at a steep discount on read versus a premium on the initial write.
- **Cache hit / cache read** — a request where the API found and reused a previously cached prefix; billed at a fraction of normal input price.
- **Cache write** — the cost of writing a new prefix into the cache for the first time (or after it expires); billed at a premium over normal input price, paid back only if the prefix gets reused.
- **Batch processing / Batch API** — an asynchronous request path that trades a completion window of minutes to hours for a substantial discount versus synchronous pricing.
- **Token discipline** — the practice of deliberately bounding input tokens (trimmed context), output tokens (`max_tokens`), and reasoning depth (effort setting) to what a specific task actually requires.
- **Reasoning effort** — a request-level control over how much internal deliberation a model does before answering; higher effort generally costs more tokens and latency in exchange for more thorough reasoning.
- **p95 latency** — the response time below which 95% of requests complete; a more honest latency target than an average, since averages hide the slow tail users actually notice.
- **Cost per request** — the fully-loaded token cost (input + output, cached and uncached, across every call in a pipeline) of serving one end-user request.

## Going deeper

- Cross-link [L02-streaming-responses](./L02-streaming-responses.md) — streaming doesn't reduce cost, but it changes how latency budgets are experienced by the user (time-to-first-token vs. total completion time), which changes what "fits the budget" means.
- Cross-link [L04-retrieval-integration](./L04-retrieval-integration.md) — retrieval is one of the biggest sources of avoidable input tokens; the token budget you set there directly feeds the cost budget here.
- Cross-link [L06-the-agent-loop](./L06-the-agent-loop.md) — agentic loops with many steps are exactly where a per-step token/cost ceiling (a task-level budget the model paces itself against) matters most, since an unbounded loop has an unbounded bill.
- Cross-link [L10-observability-and-routing](./L10-observability-and-routing.md) — this lesson tells you *how* to hit a budget with static choices made at design time; that lesson tells you how to make those choices dynamically, in real time, per request, based on live cost, latency, and availability signals.
- Read your provider's live model and pricing documentation before finalizing any budget sheet — per-token prices and available tiers change, and a budget built on stale numbers is a budget built on a guess.

## Check yourself

1. Why can prompt caching and model tiering both be in place and you still miss your cost budget?
2. You have a three-step pipeline: extract structured fields from a document, classify the document type, and write a one-paragraph human-readable summary. Which step is the best candidate for the cheapest model tier, and why?
3. What's the difference between a cache *write* and a cache *read*, cost-wise, and why does that difference mean cache placement matters more than "just add cache_control everywhere"?
4. Your nightly digest job processes 10,000 documents and nobody is watching it run. What's the single biggest lever available to you that isn't available to a live chat feature?
5. What's wrong with setting a budget once at project kickoff and never revisiting it?

<details>
<summary>Answers</summary>

1. Because caching only discounts the *shared, repeated prefix* of a prompt (system prompt, tools, stable context) — it does nothing for the variable per-request tokens (the user's message, the model's output), and tiering only controls *which model* you pay for, not *how many tokens* you send it. A feature can have both levers correctly applied and still miss budget if the uncached, variable portion of each request is simply too large — that's a token-discipline problem, the fourth lever, and it's independent of the other two.
2. Field extraction and classification are narrow, well-specified tasks with a clear right answer — exactly what a cheap, fast model tier handles at near-parity with an expensive one, so long as you verify with real evals. The summary-writing step is the one where output quality (tone, coherence, judgment about what's worth including) is more likely to visibly differ by model tier, so it's the better candidate to keep on a more capable tier if quality checks show a gap.
3. A cache write costs a premium over normal input price and only pays for itself if the prefix gets reused later; a cache read costs a small fraction of normal input price. This means a cache breakpoint placed on content that changes on every request (e.g. after a timestamp or user-specific field) pays the write premium on every single call and never earns the read discount back — worse than no caching at all. Placement — stable content first, before the breakpoint — is what makes caching pay off, not the mere presence of a cache marker.
4. Batching. Nobody is waiting on a synchronous response, so the entire job can move to the asynchronous batch path and collect a substantial discount in exchange for a completion window of minutes to hours instead of seconds — a lever that's simply unavailable to a live chat feature where a human is watching the response arrive.
5. Model pricing, your own prompt sizes, your traffic mix, and even the model you're calling all change over time — a budget sheet built once and never checked again silently drifts out of date, and by the time someone notices the bill is wrong, the gap between the assumed and actual budget may have been compounding for months.

</details>

## TL;DR

- A cost/latency budget is a number you write down before you build ("$X/request, Y seconds p95"), not something you discover after the invoice arrives.
- Four independent levers, used together: **model tiering** (cheap model for narrow tasks, capable model where quality actually differs), **prompt caching** (pay full price once for a repeated prefix, a fraction on every reuse), **batching** (async work that doesn't need a synchronous answer earns a steep discount), **token discipline** (trim input, cap `max_tokens`, right-size reasoning effort).
- Caching is a *prefix match* — stable content first, volatile content last, or you pay the write premium with none of the read discount.
- Batching is for work nobody is watching in real time; if a human has a spinner up, it's not a batching candidate.
- Tier per call in a pipeline, not per feature — a multi-step pipeline mixing cheap and capable models is normal, not a compromise.
- Cost optimization that tanks quality isn't optimization — it's cost shifted onto support tickets and churn. Set the budget and the quality bar together.
- Re-measure on a cadence — pricing, prompt sizes, and traffic mix all drift, and a stale budget sheet is a guess wearing a table's clothing.
