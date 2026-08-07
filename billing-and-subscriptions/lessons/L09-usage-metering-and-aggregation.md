# Usage Metering and Aggregation
> Usage-based billing turns your application into a sensor network — every event you fail to capture correctly is revenue or trust you don't get back.

**Tier:** 9/10 - Usage Meterer | **Lesson handle:** `usage-metering-and-aggregation`

## Intuition

Flat and per-seat pricing bill something you already know: a plan, a headcount. Usage-based pricing bills something that happens — an API call, a gigabyte transferred, a video transcoded, a message sent. Nobody hands you that number. You have to notice every occurrence, record it exactly once, add the occurrences up over a time window, and hand the provider a quantity it trusts enough to put on an invoice.

That's a different discipline than everything else in this guide. Lifecycle, entitlements, proration — those are about state you can re-read at any time: "what plan is this account on right now?" Usage is about *events* you can never re-read. If your server crashes half a second after a customer's API call succeeds but before you recorded the usage, that call is gone. You cannot go back and ask the customer's browser to resend it. This is the same class of problem as financial ledgers and audit logs: append-only, idempotent, reconciled — because the cost of getting it wrong is either angry customers (overcharged) or quiet revenue leakage (undercharged), and both erode trust once discovered.

The mental model: **usage metering is an ingestion pipeline with a billing system as its final consumer.** Raw events flow in continuously; you deduplicate and store them durably; you aggregate them into windows that match the provider's billing cycle; you report a single number per window per subscription item; the provider turns that number into invoice line items. Every stage between "the event happened" and "the provider has a number" is a place bugs hide, and the earlier a bug lives in that pipeline, the more customers it silently affects.

## What's actually happening

Recall from Lesson 3 (Pricing Models) that usage-based prices attach a **metered price** to a subscription item — instead of a fixed quantity, the provider expects *you* to report quantity for each billing period. Recall from Lesson 2 (The Provider Boundary) that the provider is money-truth: it computes the invoice, applies tax, handles the charge. Usage metering is the piece that sits entirely on your side of that boundary — the provider has no way to know a customer called your API 40,000 times unless you tell it.

There are three layers to get right, and they fail independently:

**1. Capture — recording that an event happened, exactly once, durably.**

An event is something like "customer X consumed 1 unit of Y at time T." The capture layer's job is to get that fact into durable storage before anything else happens — before you respond success to the customer, ideally in the same transaction or close to it. This is harder than it sounds for three reasons:

- **Retries create duplicates.** If your metering call to record usage times out but actually succeeded, and your code retries, you've now recorded the event twice. Networks don't tell you whether a timed-out request landed.
- **Concurrent requests race.** Two workers processing the same logical event (a webhook redelivery, a queue message picked up twice) can both try to record it.
- **Crashes lose events.** If you increment an in-memory counter and the process dies before flushing, that usage is gone and unrecoverable — you cannot ask "did customer X call the API in the last 30 seconds" retroactively with certainty.

The fix pattern is the same one from Lesson 7 (Webhooks and Idempotency): every usage event gets an **idempotency key** — something derived from the event itself (a request ID, a natural composite of customer+resource+timestamp+nonce) — and you store events keyed by that value with a uniqueness constraint. Recording becomes "insert if not exists" rather than "increment." A duplicate delivery of the same key is a no-op, not a double-count.

**2. Aggregation — summing raw events into a billable quantity over a window.**

Raw events are too granular and too voluminous to send to the provider one at a time (some providers explicitly design against this — batching and reporting periodic aggregates is the intended pattern, not a one-event-per-API-call pattern). You aggregate: sum, count, or take a max/high-watermark over a time window that lines up with the subscription's billing period. This is a straightforward `SUM(quantity) WHERE subscription_id = ? AND event_time BETWEEN period_start AND period_end` — except period boundaries are exactly where off-by-one bugs live. An event stamped at 23:59:59.999 must land in the correct period; an event that arrives late (network delay, retried after an outage) must still aggregate into the period it actually occurred in, not the period it happened to be *received* in. This is why you timestamp events by **occurrence time**, not **ingestion time**, and why your aggregation query is a range over occurrence time — not "whatever came in since I last aggregated."

**3. Reporting — telling the provider the number.**

Once you have a per-subscription-item quantity for the current billing period, you report it to the provider so it can appear on the upcoming invoice. Two common shapes: incremental ("add 500 to this period's running total") and absolute/set ("as of now, this period's total is 48,200"). They are not interchangeable — reporting an increment twice double-counts; setting an absolute value twice is safe (idempotent by construction) but requires you to have computed the correct total yourself, which means your own aggregation had better be right. Whichever shape you use, the report call itself needs the same idempotency discipline as any provider mutation: if you're not sure whether your last report landed, you need a way to find out before blindly resending.

The gap between "quantity you computed" and "quantity the provider has" is a second reconciliation problem, layered on top of the reconciliation problem in Lesson 10. It's worth previewing here because it's specific to usage: **periodically pull the provider's recorded usage for a subscription item and diff it against your own aggregate.** Drift here is silent — nobody gets an error, the invoice just quietly bills the wrong number — so it needs a proactive check, not a reactive one triggered by a complaint.

```mermaid
flowchart TD
    A[Usage event occurs<br/>e.g. API call, job processed] --> B{Idempotency key<br/>already seen?}
    B -- yes --> C[Discard — already recorded]
    B -- no --> D[Persist event durably<br/>keyed by idempotency key + occurrence time]
    D --> E[Aggregation job:<br/>sum events in current billing window]
    E --> F[Report quantity to provider<br/>for this subscription item + period]
    F --> G{Report succeeded?}
    G -- no / unknown --> H[Retry with same idempotent report,<br/>or reconcile before resending]
    G -- yes --> I[Periodically diff provider's recorded<br/>usage vs your own aggregate]
    I -- drift found --> J[Investigate: missed events,<br/>double-counts, or window misalignment]
```
**Takeaway: capture must be idempotent at the event level, aggregation must be idempotent at the window level, and reporting must be checked against the provider's own record — three separate places drift can enter.**

> **Common misconception:** "I'll just increment a counter every time the event happens, and periodically send the counter value to the provider." This conflates capture and aggregation into one lossy step. If you only ever have a counter, you cannot answer "did I already count this specific event" (no idempotency), you cannot recompute a window if you find a bug (no raw events to replay), and you cannot audit a customer's dispute ("show me what you billed me for") beyond a single number. Store the raw events; derive the counter from them, don't let the counter *be* your only record.

## The workflow (copy this)

1. **Define the billable unit precisely, in writing, before you write code.** "One API call" is ambiguous — does a failed request count? A cached response? A request that was rate-limited? Write down the exact rule (e.g., "any request that reaches the business logic, regardless of response status, counts as one unit") and treat it as a contract between engineering and whoever owns pricing. This rule is what customers will eventually read in your billing docs and dispute against.
2. **Generate an idempotency key at the point of occurrence, not at the point of recording.** The key should be derivable from the event itself — a request ID already present in your system, or a composite of (customer, resource, action, a nonce or timestamp with enough precision to be unique). If you generate the key only when the recording code runs, a retry of that code generates a *new* key and defeats the purpose.
3. **Persist the raw event synchronously, or as close to the triggering action as your latency budget allows, with a uniqueness constraint on the idempotency key.** A database unique index (or equivalent) turns "insert if not exists" into an atomic operation you don't have to hand-roll with locks.
4. **Timestamp by occurrence time.** Store when the usage happened, not when you got around to processing it. This is what lets late-arriving events aggregate into the correct billing period instead of leaking into whatever period happens to be current at ingestion time.
5. **Aggregate on a schedule that comfortably precedes the provider's invoice finalization**, not at the last possible moment. Recall from Lesson 4 that invoices move through a draft period before finalizing — usage needs to be reported while the invoice is still open. Aggregating hourly or daily (rather than only once at period end) also gives you room to catch problems before they reach a customer's bill.
6. **Report using the shape (incremental vs. absolute) that matches your aggregation strategy, and prefer absolute/set-style reporting when the provider supports it** — it tolerates a resend without special-casing "did I already send this" logic, because reporting the same total twice is a no-op by definition.
7. **Build a reconciliation check that runs independently of the reporting path**: pull what the provider actually has recorded for each subscription item, compare to your own aggregate, and alert on any mismatch above a small tolerance. Do this before a customer notices, not after.
8. **Expose the raw events (or a per-period breakdown) to support/ops tooling**, even if customers never see it directly. The first question in any usage billing dispute is "show me exactly what you counted," and a bare aggregate number cannot answer that.

## Produce the artifact

Design the usage event schema and the aggregation query for a single billable metric in your system (pick something concrete: "API requests," "GB processed," "seats-active-days," whatever fits your product). Produce:

- **The event record shape** — every field you'd store per raw usage event, and which field is the idempotency key.
- **The aggregation query** (pseudocode or real SQL) that sums events into a billing-period quantity, explicit about which timestamp field it filters on and why.
- **The reporting call**, stated as: what shape (incremental or absolute), what triggers it, what happens if it fails partway.
- **The reconciliation check**, stated as: what you compare, on what cadence, what the alert threshold is.

A minimal worked example for "API requests," to calibrate scope — not a template to copy verbatim:

```
usage_events table:
  id                  (internal PK, not the idempotency key)
  idempotency_key     (unique index) — the upstream request_id
  subscription_item_id
  quantity            (1, for a per-request metric)
  occurred_at          (timestamp — when the request was served)
  recorded_at          (timestamp — when this row was inserted, for debugging only)

Aggregation (run hourly, re-run idempotently for the current open period):
  SELECT subscription_item_id, SUM(quantity) AS total
  FROM usage_events
  WHERE occurred_at >= period_start AND occurred_at < period_end
  GROUP BY subscription_item_id;

Reporting: absolute/set-style — "set this subscription item's usage
for the current period to `total`" — sent after each aggregation run.
Safe to resend; last write for a given period wins.

Reconciliation (daily): pull provider's current recorded usage per
subscription item, diff against last local aggregation run's `total`.
Alert if |provider_value - local_value| > 0 for any item whose period
hasn't closed yet — no tolerance, because absolute reporting means any
difference indicates a bug, not rounding.
```

## Pitfalls

- **Counting at the wrong layer.** Incrementing a counter in application code that runs on every retry of a request (rather than once per successfully-served request) silently inflates usage. Decide whether retries-of-your-own-code should count before you write the increment.
- **Using ingestion time instead of occurrence time.** A burst of late-arriving events (after a queue backup, a downstream outage) all stamped "now" will pile into the wrong billing period and produce a spike that doesn't match what the customer actually did.
- **No idempotency key, "unique enough" composite keys.** A composite of (customer_id, timestamp-to-the-second) looks unique until two events for the same customer legitimately happen in the same second — then real usage silently vanishes as a false duplicate.
- **Aggregating only once, right before period close.** This leaves no time to catch a bug before it reaches an invoice, and it means a processing failure at that single critical moment has no earlier successful run to fall back on.
- **Reporting incremental deltas without idempotent delivery.** If "add 500" can be delivered more than once because you weren't sure the first attempt landed, you will double-bill customers under exactly the conditions (network flakiness, timeouts) that make idempotency matter everywhere else in this guide.
- **Treating the provider's number as automatically correct.** The provider only knows what you reported. If your aggregation was wrong, the provider will faithfully bill the wrong number — the provider being "money-truth" for *charging* doesn't make it truth for *usage*, because usage truth originates in your system.
- **No raw-event retention, or retention shorter than your dispute window.** When a customer disputes a bill weeks later, "we only kept the aggregate" means you cannot show your work.
- **Metering something the pricing model doesn't actually price.** Teams sometimes build elaborate metering for a dimension marketing later decides not to charge for, or price a dimension nobody built metering for. Confirm the priced unit and the metered unit are the literal same thing before either team builds.

## Terms used

- **Usage event** — a single discrete occurrence of the billable action, captured with enough detail to be counted exactly once.
- **Idempotency key** — a value derived from the event itself that lets a duplicate delivery or duplicate processing attempt be recognized and discarded rather than double-counted. Same concept as in Lesson 7, applied to usage capture instead of webhook handling.
- **Occurrence time vs. ingestion time** — when the usage actually happened, versus when your system got around to recording or processing it; aggregation must filter on occurrence time to assign late-arriving events to the correct billing period.
- **Aggregation window** — the time span (typically matching the subscription's current billing period, see Lesson 4) over which raw events are summed into a single billable quantity.
- **Billable quantity** — the single number, per subscription item per period, that you report to the provider and that the provider turns into an invoice line item.
- **Incremental vs. absolute (set-style) usage reporting** — two shapes for telling the provider a quantity: "add N to what you have" (not naturally idempotent — resending double-counts) versus "the total for this period is now N" (naturally idempotent — resending is a no-op).
- **Metered price** — recall from Lesson 3: a price object where quantity is supplied by usage reporting rather than fixed at subscription time.
- **Reconciliation (usage-scoped)** — comparing your own aggregated usage against what the provider has actually recorded for a subscription item, to catch drift between the two before it reaches a customer's invoice. A specific case of the broader reconcile-provider-with-your-own-DB problem covered fully in Lesson 10.

## Going deeper

- Look at how your specific provider's usage/metering API is documented — the exact terminology (e.g., "meter events," "usage records") and whether it supports absolute or only incremental reporting varies, and that detail should drive your reporting-shape decision in step 6 of the workflow.
- Read about **event sourcing** as a general pattern — usage metering is a domain-specific instance of "derive current state by replaying an append-only log of facts," and the tradeoffs (storage growth, replay cost, snapshotting) generalize.
- Study how your provider represents **usage that arrives after an invoice has already been finalized** for that period — late events are inevitable at scale, and the handling (next-period rollover, credit note, rejected) is a policy decision your business needs to make explicitly, not one you should back into by accident.

## Check yourself

<details>
<summary>1. Why is timestamping usage events by occurrence time rather than ingestion time critical for correct aggregation?</summary>
Because aggregation queries filter events into billing periods by timestamp. If events are stamped by when they were processed rather than when they actually happened, a delayed batch of events (from a queue backup, retry, or outage) gets misassigned to whatever period is current at processing time instead of the period it actually occurred in — corrupting both periods' totals.
</details>

<details>
<summary>2. Why doesn't "insert if not exists on a unique idempotency key" fully solve duplicate counting if the key is generated inside the retry-prone code path?</summary>
If the key itself is regenerated each time the recording code runs (e.g., a fresh random ID or a low-precision timestamp), then a retry produces a *different* key for the same logical event, so the uniqueness constraint never fires and the duplicate slips through. The key must be derived from something stable about the event itself, generated once at the point of occurrence.
</details>

<details>
<summary>3. What's the practical difference between incremental and absolute (set-style) usage reporting, and why does it matter for idempotency?</summary>
Incremental reporting says "add N to the current total" — resending the same report after an uncertain delivery double-counts, because the provider has no way to know the second call is a repeat. Absolute reporting says "the total for this period is now N" — resending is safe because the same value simply overwrites itself, making the report idempotent by construction.
</details>

<details>
<summary>4. Why should raw usage events be retained rather than only keeping the aggregated total?</summary>
Aggregates can't be audited or recomputed. If a customer disputes a bill, or a bug is later found in the aggregation logic, raw events are what let you show exactly what was counted and re-run corrected aggregation — a bare running total gives you nothing to fall back on.
</details>

<details>
<summary>5. Why is a proactive reconciliation check (comparing your aggregate against the provider's recorded usage) necessary even if capture and reporting both look correct?</summary>
Drift between your system and the provider's is silent by nature — no error is thrown when your reported number is wrong, the invoice simply reflects the wrong quantity. Without a periodic, independent diff against what the provider actually has on record, the first sign of a metering bug is often a customer complaint after they've already been billed incorrectly.
</details>

## TL;DR

- Usage metering is a three-stage pipeline: **capture** (record each event exactly once), **aggregate** (sum into billing-period windows), **report** (hand the provider a trusted quantity).
- Give every usage event an idempotency key derived from the event itself, generated once at occurrence — not regenerated on retry.
- Timestamp by **occurrence time**; aggregation must filter on occurrence time so late-arriving events land in the correct billing period, not whatever period is current at processing time.
- Persist raw events with a uniqueness constraint — don't let a bare counter be your only record; you need it for audits, disputes, and replay after bugs.
- Aggregate on a recurring schedule well before invoice finalization, not once at the last moment.
- Prefer absolute/set-style reporting over incremental deltas when the provider supports it — it's idempotent by construction; incremental reporting double-counts on resend.
- The provider is money-truth for charging, not for usage — usage truth originates in your system, and the provider only knows what you reported.
- Build a standing reconciliation check that diffs your aggregate against the provider's recorded usage; drift is silent until someone's invoice is wrong.
- Define the exact billable unit in writing before writing any capture code — ambiguity here becomes a pricing dispute later.
