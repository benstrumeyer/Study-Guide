# The Trade Lifecycle: Trade Date, Settlement Date, and the Append-Only Ledger

> A trade isn't one event, it's a chain of five or six events spread across a day and a half — and the two dates it produces (when it happened, when it becomes real money) are the single most common source of "the numbers don't match" bugs in this industry.

**Tier:** Intermediate
**Lesson handle:** model it correctly — every transaction table, every cash balance, every report needs to declare which date basis it's using, and you need to be able to say why in a design review.

## TL;DR

- A trade moves through distinct stages — order, execution/fill, allocation, confirmation, clearing, settlement — and each stage can be its own system event with its own timestamp.
- **Trade date** is when the transaction is agreed. **Settlement date** is when cash and securities actually change hands and ownership legally transfers. They are almost never the same day.
- US equities and most other broker-dealer securities settle **T+1** as of May 28, 2024 (SEC rule adopted February 2023). T+0 is discussed as a long-term industry aspiration but has **no scheduled date** — never assert one.
- Every report, balance, and API response must declare its basis explicitly: trade-date or settlement-date. Mixing them silently is the single most common source of "the numbers don't match" bugs in this domain.
- Corrections are never destructive edits. A bad trade is reversed with an equal-and-opposite entry and re-posted correctly — the ledger only ever grows.
- Financial transactions are **bitemporal**: they carry both a business-meaningful *effective date* and an immutable *entry timestamp* recording when the system actually learned about it. This is what lets you recompute "what did we believe on March 3rd" versus "what do we now know actually happened on March 3rd" — both as-issued and as-restated.
- If your transaction table has an `UPDATE` statement anywhere near it, you've probably modeled it wrong.

## Intuition

Think about mailing a check versus the check clearing. You write the check on Tuesday, hand it to your landlord, and in your mind rent is "paid" — that's Tuesday's date on the check. But your bank account doesn't actually lose the money until your landlord deposits it and the check clears, which might be Thursday or Friday. If you check your bank balance Wednesday morning, is the rent money still "yours"? Depends entirely on which question you're asking: "what have I agreed to spend" (Tuesday) or "what can I actually spend right now" (Friday). Anyone who has ever bounced a check because they spent against the wrong number has lived this bug personally.

Wealth management runs the exact same distinction, at industrial scale, on every single trade, every single day: **trade date** is "I agreed to spend it" and **settlement date** is "the money's actually gone." A portfolio can show a security as owned (trade-date basis) days before the cash to pay for it has actually left the account (settlement-date basis), and both statements are simultaneously true — they're just answering different questions. The entire discipline of this lesson is building systems that never let those two questions get confused with each other.

The second piece of intuition: imagine a bank ledger that physically cannot be erased — like a ship's log, or double-entry bookkeeping done in ink. If the captain logged the wrong heading, you don't scratch it out; you write "correction: previous entry was wrong, actual heading was X" as a *new* line, with today's date on it, referencing which old line it corrects. Anyone auditing the log later can reconstruct exactly what the crew believed at every point in time, and also reconstruct what actually happened. That's the append-only ledger, and it's non-negotiable in a regulated financial system — because "what did the system say we believed on that date" is a real, auditable, legally meaningful question that a mutable row can never answer.

## What's actually happening

### The lifecycle, stage by stage

A single retail trade — "sell 100 shares of XYZ" — is not one database row. It's a sequence of distinct business events, each of which may be captured by a different system and may carry its own timestamp:

1. **Order** — the instruction is created (client directs the advisor, or the advisor/portfolio manager decides as part of a rebalance). Not yet executed; can still be cancelled.
2. **Execution / fill** — the order actually trades on a venue or against a market maker. A single order can produce multiple **fills** at different prices and times (a 10,000-share block order might fill in fifty pieces across a morning). The average of the fills becomes the execution price for the order.
3. **Allocation** — when an order was placed in bulk (a "block trade" covering many client accounts at once, common for a portfolio manager rebalancing 200 accounts identically), the aggregate fill has to be allocated down to each individual account, typically pro-rata by intended size, sometimes with rounding rules for odd lots.
4. **Confirmation** — the broker-dealer sends a trade confirmation (a "confirm") to the custodian and often the client, formally stating what was bought/sold, at what price, on what date. This is the legally significant "this trade happened" record.
5. **Clearing** — the clearing firm (see [L01](./L01-industry-map.md)) matches the buy side and sell side of the trade, nets obligations, and prepares the actual exchange of cash and securities.
6. **Settlement** — cash and securities actually move. Ownership legally transfers. The custodian's books update to reflect the new position and the new cash balance.

This whole chain — for most US securities today — spans from **trade date (T)** to **settlement date (T+1)**: one business day. Trade date is stage 2 (execution); settlement date is stage 6.

**What this means for the batch:** a portfolio accounting system isn't just recording "trade happened." It has to be able to represent an order that's been executed but not yet settled — a real, valid, in-flight state that lasts at minimum a full business day, every single day, for every trading account in the firm.

### T+1 as the current standard, T+0 as an aspiration — not a date

The SEC adopted rules in February 2023 shortening the standard settlement cycle for most broker-dealer securities transactions from T+2 to **T+1**, with a compliance date of **May 28, 2024**. That transition has already happened; T+1 is the standard as of this writing. It is worth internalizing that this cycle has moved before (T+3 → T+2 in 2017, T+2 → T+1 in 2024) and there is active industry conversation about moving further to **T+0** (same-day settlement) — but that conversation has **no adopted rule and no compliance date**. Treat T+0 the way you'd treat "eventually we might" in a product roadmap: real intent, zero schedule. Never write code, a report, or a conversation-turn answer that asserts a T+0 date — because there isn't one, and inventing one is exactly the kind of fabrication this guide is built to avoid.

**What this means for the schema:** whatever field or constant represents "the settlement cycle" should be configuration, not a hardcoded assumption baked into date arithmetic. It has changed twice in less than a decade, applies differently by instrument type (options and government securities have historically had different cycles than equities), and will likely change again on a timeline nobody can predict. A `SettlementCycleDays` value per instrument-type, versioned by effective date, ages far better than `settlementDate = tradeDate.AddBusinessDays(1)` sprinkled through the codebase.

### Why "which date basis?" is the load-bearing question

Once you accept that a trade produces two dates, every single downstream number has to pick one:

- **A position or holdings report** can be asked "what do I own as of trade date" (I've agreed to buy it, it's mine in spirit and for performance-measurement purposes) or "as of settlement date" (it's actually, legally, mine — this is what a custodian statement typically reflects for cash purposes).
- **A cash balance** is the sharpest version of this problem. If a client sells $50,000 of stock today (trade date), can they spend that $50,000 tomorrow? No — not until settlement date, one business day later. A system that shows "available cash" on a trade-date basis will let an advisor believe money is spendable a day before it legally is, which is exactly how you get a bounced wire or an overdraft.
- **Performance and return calculations** (see [L07](./L07-performance-and-reporting.md)) are conventionally done on a trade-date basis, because performance is meant to measure the manager's decisions, not the custodian's settlement mechanics — a decision made today should count today, not two days later when the paperwork clears.
- **Reconciliation against the custodian file** (see [L09](./L09-data-flows-and-vendors.md)) is often the place these two bases collide hardest, because the custodian's authoritative position file is generally organized around settled positions, while the firm's own books may be carrying trade-date positions intraday.

None of these choices is "wrong" — trade-date accounting and settlement-date accounting are both legitimate, standard conventions, used for different purposes. The bug isn't picking one. The bug is a system where two screens, or a screen and a report, silently disagree about which one they picked, and nobody can tell by looking at either of them.

**What this means for the schema:** every date-bearing balance, snapshot, or report has to carry an explicit basis indicator — not an implicit convention buried in a comment or a wiki page. A column or API field genuinely named `Basis: TradeDate | SettlementDate` is not over-engineering here; it is the one piece of self-documentation that prevents the most common bug in the entire domain.

### Corrections: reverse and re-post, never overwrite

Say a trade was booked as "buy 100 shares" when the confirm actually says 1,000 shares — a fat-finger, a mis-transmitted allocation, whatever. The instinct of an engineer coming from a typical CRUD background is to find the row and `UPDATE quantity = 1000`. That instinct is wrong in this domain, for reasons that are structural, not stylistic:

- **Auditability.** A regulator, a client, or an internal auditor needs to be able to answer "what did the system show on the day this happened, and what does it show now, and who changed it and when." An overwritten row destroys the first half of that question permanently.
- **Reconciliation stability.** If yesterday's end-of-day reconciliation passed with the wrong quantity, and you silently overwrite it today, you've invalidated a reconciliation that was already signed off as correct — with no trace that it happened.
- **Downstream dependents.** Performance figures, accruals, and billing calculations for every day between the bad post and the discovery of the error may have already been computed and (in some cases) reported to a client. Overwriting the source row doesn't retroactively fix numbers that were derived from it and already left the building.

The standard fix is: **post a reversing entry, then post the correct entry** — both as new, dated transactions.

```
Original (wrong):  BUY  100 shares XYZ  @ $50.00   trade-date 2026-08-03
Reversal:          SELL 100 shares XYZ  @ $50.00   trade-date 2026-08-05  [reverses txn #4471]
Correction:         BUY 1000 shares XYZ  @ $50.00   trade-date 2026-08-05  [as-of trade-date 2026-08-03]
```

Notice the correction entry carries **two dates**: the entry date (when the correction was actually made — Aug 5th) and the *as-of* or effective date it's correcting (Aug 3rd, the original trade date). This is called an "as-of trade" or "as-of correction" in the industry, and it's the concrete mechanism that lets a system honestly say both "here's what we believed on August 3rd" and "here's what we now know is true, restated for August 3rd."

**What this means for the schema:** a transaction/ledger table should have no update path for economic fields (quantity, price, amount) after posting. The only legitimate "edit" operation is inserting a new reversing row plus a new correcting row, both referencing the original transaction's ID. If your ORM or migration tooling makes `UPDATE` the path of least resistance, that's a sign the abstraction is fighting the domain.

### Bitemporal transactions: two independent clocks

Every transaction in this domain genuinely needs two separate timestamps, tracking two separate questions:

- **Effective date (a.k.a. business date)** — the date the event is true *in the business world*: when the trade actually happened, when the dividend was actually paid, when the correction's effect actually applies. This is "as-of" time.
- **Entry timestamp (a.k.a. system date, or "knowledge date")** — the moment the system actually recorded the row, immutable once written. This is "as-of when we found out" time.

These two clocks are usually identical (you post today's trade today) but they diverge constantly, and the divergence is exactly what corrections, late-arriving custodian files, and corporate-action restatements produce. A dividend corrected six weeks after the fact has an effective date six weeks in the past and an entry timestamp of today. A late trade confirm that arrives a day after the trade actually happened has an effective (trade) date of yesterday and an entry timestamp of today.

This is what "bitemporal" means in this domain, and it's what makes two distinct, both-legitimate questions answerable from the same table:

- **"As-issued"**: what did we report/believe as of close-of-business on date X, using only the data we had entered by that point? (Query: effective_date <= X AND entry_timestamp <= X's close.)
- **"As-restated"**: what do we now know, with the benefit of hindsight and every correction since, actually happened as of date X? (Query: effective_date <= X, entry_timestamp <= now.)

Both are real, legally meaningful answers a firm may be asked to produce — an as-issued client statement is what the client actually saw and relied on; an as-restated number is what an auditor or a corrected tax document needs to show. A single-timestamp table cannot answer both. A bitemporal table can, and can do it forever, for any historical date, without special-casing.

**What this means for the schema:** two non-nullable date/timestamp columns on every transaction row, neither of which is ever mutated after insert:

```sql
CREATE TABLE transaction (
    transaction_id      BIGINT PRIMARY KEY,
    account_id          BIGINT NOT NULL,
    security_id         BIGINT NOT NULL,
    transaction_type     VARCHAR(20) NOT NULL,      -- BUY, SELL, DIV, FEE, REVERSAL, ...
    trade_date           DATE NOT NULL,               -- effective / business date
    settlement_date       DATE NOT NULL,
    entry_timestamp       TIMESTAMP NOT NULL,           -- immutable, set once at insert
    quantity             DECIMAL(28,10) NOT NULL,
    price                DECIMAL(19,8),
    amount               DECIMAL(19,4) NOT NULL,
    reverses_txn_id       BIGINT NULL REFERENCES transaction(transaction_id),
    as_of_effective_date  DATE NULL,                    -- populated only on corrections
    source                VARCHAR(30) NOT NULL           -- custodian feed, manual, corporate action, etc.
);
```

No `updated_at`. No `UPDATE` grants on economic columns in production. `reverses_txn_id` is how a correction chain is threaded back to what it fixes; `as_of_effective_date` is how a correction posted today declares which historical business date it's actually restating.

## What this means for the schema

Pulling the whole lesson together, the shape that survives contact with a real requirements meeting has three structural properties, all of which trace directly back to the mechanics above:

1. **Every transaction row is append-only and carries two dates plus one timestamp**: `trade_date` (the effective/business date the economic event pertains to), `settlement_date` (when cash/securities actually move), and `entry_timestamp` (when the system learned about it, immutable). Corrections thread through `reverses_txn_id` and, where relevant, `as_of_effective_date`.
2. **Every derived balance or report declares its basis explicitly** — a `Basis` field or equivalent, not an implicit convention. A "cash available" screen, a "positions as of" report, and a performance calculation are legitimately allowed to use different bases from each other; they are never allowed to be ambiguous about which one they're using.
3. **Position and balance state at any historical date is always a computed projection over the transaction ledger, never a separately mutated snapshot of truth.** (Lesson [L06](./L06-portfolio-accounting.md) covers how that nightly computation actually runs — the load/post/value/reconcile cycle — but the *reason* it can safely rerun idempotently for any business date is precisely because the ledger beneath it never gets mutated in place.)

```mermaid
flowchart LR
    A[Order placed] --> B[Execution / Fill]
    B --> C[Allocation to accounts]
    C --> D[Confirmation]
    D --> E[Clearing]
    E --> F[Settlement T+1]
    B -.trade date.-> G((( )))
    F -.settlement date.-> G
```
*Caption: one trade produces two dates that live a business day apart — everything downstream must say which one it means.*

## The workflow (copy this)

When a requirements conversation turns to trade processing, corrections, or "why don't these two reports match," ask, in this order:

1. **"Is this field trade-date or settlement-date?"** — for literally any balance, position count, or report figure being discussed. If the answer is "I'm not sure" or "does it matter?", that's the bug, right there, before a line of code is written.
2. **"What happens when a trade gets corrected after the fact — is there an existing table, or does someone update the original row?"** — this tells you immediately whether you're inheriting a clean append-only model or a mutable one you'll need to migrate.
3. **"Do we need to be able to answer 'what did we report on date X' versus 'what do we now know was true on date X'?"** — if yes (and in a regulated shop, the honest answer is almost always yes, even if nobody's needed it yet), you need the second timestamp, not just the first.
4. **"Where does the settlement cycle length live — is it hardcoded, or configurable per instrument type and effective date?"** — given the cycle has changed twice in under a decade, this reveals whether the existing system will survive the next change gracefully or require a scramble.
5. **"When a block trade gets allocated across many accounts, what's the rounding rule, and where does the remainder go?"** — a real, concrete allocation question that shows you understand stage 3 isn't trivial.
6. **"What's the reconciliation point between our trade-date books and the custodian's settlement-date file?"** — sets up the connection to [L09](./L09-data-flows-and-vendors.md) and signals you already know the custodian file is the ground truth for settled state.

## Produce the artifact

An illustrative worked reconciliation, showing why the two bases diverge for exactly one business day and how a correction two days later gets threaded through cleanly. All figures are invented for illustration only.

**Scenario:** Account 8842 buys 500 shares of a security on Monday, Aug 3, 2026 (trade date). Settlement is one business day later, Wednesday Aug 5 (T+1, skipping the assumption of no holiday). On Thursday Aug 6, the firm discovers the fill was actually 550 shares, not 500, and posts a correction.

| transaction_id | type | trade_date | settlement_date | entry_timestamp | qty | reverses_txn_id | as_of_effective_date |
|---|---|---|---|---|---|---|---|
| 5001 | BUY | 2026-08-03 | 2026-08-05 | 2026-08-03 16:02:11 | 500 | — | — |
| 5002 | REVERSAL | 2026-08-06 | 2026-08-06 | 2026-08-06 09:14:47 | -500 | 5001 | 2026-08-03 |
| 5003 | BUY | 2026-08-06 | 2026-08-06 | 2026-08-06 09:14:52 | 550 | — | 2026-08-03 |

Reading this table out loud in a design review is the actual skill this lesson is teaching: "the original buy posted Monday for settlement Wednesday; on Thursday we reversed it and re-posted the correct quantity, both dated Thursday for entry purposes but tagged as restating the Monday trade date — so an as-issued report pulled Tuesday still correctly shows 500 shares, and an as-restated report pulled today correctly shows 550, and neither number required deleting or editing anything."

## Pitfalls

- **Treating trade date and settlement date as interchangeable "the date of the trade."** They answer different questions and diverge by design, not by accident, for at least one business day on every single trade.
- **Building a cash-available balance on trade-date basis.** This is the single most consequential version of the basis-mixing bug — it tells a client or advisor money is spendable before it legally is.
- **`UPDATE`-ing a transaction row to "fix" a bad trade.** Breaks auditability, invalidates prior reconciliations silently, and leaves no trace a correction ever happened.
- **Hardcoding the settlement cycle as a fixed number of days in application code.** It has changed twice in under a decade (T+3→T+2 in 2017, T+2→T+1 in 2024) and differs by instrument type.
- **Only storing one timestamp per transaction.** Without a separate immutable entry timestamp, you cannot distinguish "what we believed then" from "what we know now" — a distinction auditors and clients both legitimately ask for.
- **Assuming an order and a fill are the same event.** A single order can produce many fills at different prices; if your model can't represent a partially filled order, you'll misrepresent the actual execution price and the allocation math downstream.
- **Silently rounding allocation remainders without a documented rule.** When a block trade is allocated pro-rata across many accounts, fractional shares have to go somewhere by a defined, auditable rule — not wherever the floating-point arithmetic happens to land. (See [../../floating-point/_index.md](../../floating-point/_index.md) — this is exactly the kind of context where float imprecision becomes a real reconciliation break, not just a rounding curiosity.)
- **Asserting a T+0 date.** There isn't one. State it as an aspiration only.

## Common misconception

> "Trade date and settlement date are basically the same thing — settlement is just when the paperwork catches up."

Settlement isn't paperwork catching up; it's the actual legal moment ownership transfers and cash becomes spendable. Until settlement, a "position" you show on trade-date basis is a legitimate accounting convention, not yet a legally settled fact — and a system that blurs that distinction can tell a client they can spend money they don't yet legally have.

> "Once T+1 rolled out, T+0 is obviously next and coming soon."

Industry commentary around the T+1 rollout explicitly noted that a further move to same-day settlement isn't achievable with current technology and process maturity across the whole ecosystem. It's a stated long-term aspiration with no adopted rule and no compliance date — treat it exactly that way in any document you write.

> "If a trade was booked wrong, the cleanest fix is to just correct the row — nobody needs to see the mistake."

The mistake, and the fact that it was caught and fixed, is itself part of the auditable record. Reversing and re-posting preserves that history; overwriting destroys it.

## Check yourself

<details><summary>What's the difference between trade date and settlement date, and why can't a cash-available balance safely use trade-date basis?</summary>

Trade date is when the transaction is executed/agreed; settlement date is when cash and securities actually change hands and ownership legally transfers, currently one business day later (T+1) for most US broker-dealer securities. A cash-available balance on trade-date basis would show money as spendable before it's legally settled — which can lead a client or advisor to spend money that hasn't actually arrived yet.
</details>

<details><summary>Why is T+0 unsafe to mention as a scheduled or upcoming state in a document you're writing?</summary>

No SEC rule or industry compliance date has been adopted for a further move to same-day settlement; it has only been discussed as a long-term aspiration, with industry commentary around the T+1 rollout explicitly noting current technology/process isn't ready for it. Asserting a date would be fabrication.
</details>

<details><summary>A trade was booked with the wrong quantity. What's the correct fix, and what would go wrong if you just updated the row?</summary>

Post a reversing entry (equal and opposite of the original) and then a correcting entry with the right quantity, both new rows referencing the original transaction, with the correction tagged with an as-of effective date matching what it's restating. Updating the row directly would destroy the audit trail, silently invalidate any prior reconciliation that had already passed with the wrong number, and leave no trace that an error occurred or was fixed.
</details>

<details><summary>What are the two separate timestamps a bitemporal transaction needs, and what question does each one let you answer?</summary>

Effective date (trade date / business date) — the date the event is true in the business world — lets you answer "what happened, as of business date X." Entry timestamp — the immutable moment the system actually recorded the row — lets you answer "what did we know/report as of calendar date X," distinguishing as-issued figures from as-restated ones after later corrections.
</details>

<details><summary>Name three distinct stages between "order" and "settlement" in the trade lifecycle, and say what each one does.</summary>

Any three of: execution/fill (the order actually trades, possibly across multiple partial fills); allocation (a bulk/block trade's aggregate fill gets divided down to individual client accounts, typically pro-rata); confirmation (the broker-dealer sends a formal trade confirm to the custodian/client); clearing (the clearing firm matches buy and sell sides and nets obligations ahead of settlement).
</details>

<details><summary>Why should the settlement cycle length (e.g., "T+1") live in configuration rather than be hardcoded as date-arithmetic in application code?</summary>

The standard cycle has changed twice in under a decade (T+3→T+2 in 2017, T+2→T+1 in 2024) and can differ by instrument type; hardcoding it means every future regulatory change requires hunting down scattered arithmetic instead of updating one configured, effective-dated value.
</details>

## Terms used

- Trade date — see [../dictionary.md](../dictionary.md)
- Settlement date — see [../dictionary.md](../dictionary.md)
- T+1 — see [../dictionary.md](../dictionary.md)
- Order, fill, allocation, confirmation, clearing — see [../dictionary.md](../dictionary.md)
- Bitemporal — see [../dictionary.md](../dictionary.md)
- As-of trade / as-of correction — see [../dictionary.md](../dictionary.md)
- Append-only ledger — see [../dictionary.md](../dictionary.md)
- Book of record — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01-industry-map.md](./L01-industry-map.md) — where custodians and clearing firms sit relative to the trade lifecycle described here.
- [L04-positions-lots-cost-basis.md](./L04-positions-lots-cost-basis.md) — how a settled trade becomes a tax lot, one layer beneath the position.
- [L06-portfolio-accounting.md](./L06-portfolio-accounting.md) — the nightly cycle that turns this append-only ledger into daily positions, valuations, and reconciliations.
- [L09-data-flows-and-vendors.md](./L09-data-flows-and-vendors.md) — the custodian file as the settlement-date ground truth this lesson's trade-date books must reconcile against.
- [L10-engineering-judgment.md](./L10-engineering-judgment.md) — reconciliation as the core discipline, and why "eventually consistent" is the wrong default for a cash balance.
- [../../floating-point/_index.md](../../floating-point/_index.md) — precision and rounding-rule discipline, directly relevant to allocation remainders and quantity/price fields.
- [../../data-modeling/_index.md](../../data-modeling/_index.md) — general principles behind append-only, bitemporal transaction design.
