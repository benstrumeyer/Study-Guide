# Fees, Billing, and Revenue: The Quietest Precision Requirement in the Codebase

> The performance report can be off by a rounding hair and nobody calls; the invoice can't be off by a penny or the phone rings.

**Tier:** Advanced
**Lesson handle:** model it correctly

## TL;DR

- Advisory fees are usually a percentage of assets under management (AUM), calculated per a **fee schedule** attached to the client agreement — flat rate, tiered with breakpoints, or blended, and the agreement decides whether tiers are marginal or blended.
- Fees are billed **in advance** or **in arrears**, over a **valuation basis** that is either the account's value on one snapshot date (period-end) or the **average daily balance** across the period — the latter means the fee calculation literally cannot run correctly until every day in the period closed clean in the nightly cycle.
- **Householding** lets a family bill as one aggregated pool to hit better breakpoints, then the household-level fee must be allocated back down to individual accounts pro-rata — and the allocation must sum to the penny, which forces an explicit **largest-remainder rounding rule**, not "round each one and hope."
- Accounts that open, close, or change agreements mid-period need **mid-period prorating** — a partial-period fee, not a full one.
- The advisor doesn't receive the client's gross fee; there's a **netting and payout** step, and payout depends on knowing which advisor was assigned to that account *on that date*, which only works if advisor assignment is itself effective-dated.
- Every invoice must be **exactly reproducible eighteen months later** — for an audit, a client dispute, or a regulator — which means storing the schedule version and every input value used, not just the final number.
- `decimal` (or an equivalent fixed-point type), never `float`/`double`, for every rate, balance, and fee amount in this subsystem, with no exceptions.

## Intuition

Picture a wedding caterer who bills per head, but the guest count keeps changing until the day before the event, some guests belong to two family tables and the families want one combined invoice split fairly between them, and the caterer's contract with each family specifies a different per-head rate depending on how many guests that family brings. Now imagine the caterer's boss takes a cut of every invoice, but only for the days they were actually assigned to that family — because the roster changed mid-season.

That's advisory billing. The "guest count" is a client's asset balance, which moves every single day. The "combined invoice split fairly" is householding and pro-rata allocation. The "per-head rate depending on how many guests" is a tiered fee schedule with breakpoints. And the "boss's cut, only for the days assigned" is advisor payout tied to effective-dated assignments.

None of this is conceptually hard. What makes it unforgiving is that it's *arithmetic performed on money, done automatically, at scale, that produces a document a client can hold up and dispute line by line.* A performance report can carry an acceptable rounding tolerance because it's an analytical statement. An invoice cannot, because it's a bill. That asymmetry — same underlying math, wildly different tolerance for error — is the whole reason this rung exists as its own lesson.

## What's actually happening

### The fee schedule: flat, tiered, blended

A **fee schedule** is a contractual rate table attached to a client agreement (or a household, or a strategy/model). The simplest form is **flat**: one rate applied to the whole balance, e.g. "1.00% annualized on the account's average daily balance."

The more interesting form is **tiered with breakpoints**: the rate decreases as assets grow, at defined dollar thresholds ("breakpoints"). Illustrative example only — actual rates and breakpoints are set contractually and vary firm to firm:

| Tier | Balance range | Rate (annualized) |
|---|---|---|
| 1 | $0 – $1,000,000 | 1.00% |
| 2 | $1,000,000.01 – $5,000,000 | 0.75% |
| 3 | above $5,000,000 | 0.50% |

The critical modeling question — the one that separates an engineer who's done this before from one who hasn't — is: **does the account agreement apply the tier rate marginally or as a blended (all-in) rate?**

- **Marginal (like a tax bracket):** each dollar is charged the rate for the tier it falls in. A $2,000,000 account pays 1.00% on the first $1M and 0.75% on the next $1M — an effective blended rate somewhere between 0.75% and 1.00%.
- **Blended/cliff (all-or-nothing):** the tier that the *total balance* lands in sets the rate for the *entire* balance. That same $2,000,000 account, if it falls in "tier 2," pays 0.75% on the whole $2,000,000 — not just the portion above $1M.

These produce materially different invoices from the identical balance and the identical schedule, and **the client agreement — not a system default, not an assumption — decides which one applies.** This is the single most common place a fee engine goes wrong: someone builds "the tax-bracket way" because it feels more intuitive, and it's simply not what half the agreements say.

### Billing in advance vs. in arrears

- **In advance:** the fee for the upcoming period is billed at the start of that period, based on the balance as of the prior period-end (or an average from the prior period). If the client terminates mid-period, the unearned portion must be refunded.
- **In arrears:** the fee for a period is billed after that period closes, based on what actually happened during it. No refund mechanic needed for termination, but the firm collects later.

Either way, the engineering shape is the same: a **billing period** (commonly quarterly) with a defined start and end, a **valuation basis**, and a **rate** applied to a **balance** to produce a **fee amount**.

### Valuation basis: period-end vs. average daily balance

This is where the fee engine stops being "read one number, multiply" and starts depending on the correctness of every prior night's close.

- **Period-end (spot) balance:** take the account's market value as of one date (e.g., the last business day of the quarter) and apply the rate. Simple — one number, one lookup.
- **Average daily balance (ADB):** sum the account's end-of-day market value for *every business day in the period* and divide by the number of days. This smooths out the effect of a single volatile day, and it is common precisely because a client shouldn't be billed a fee based on a market value that happened to spike or crash on the one snapshot day.

ADB is where the coupling to Lesson 6's overnight cycle becomes load-bearing rather than incidental. If even one business day in the quarter has a bad valuation — a missed price, a late-posted transaction reprocessed after the fact, an unreconciled position — the average is wrong, and *every downstream number derived from it is wrong*: the fee, the payout, the invoice, and the reconciliation between the firm's books and the custodian's cash movement when the fee is actually deducted from the account.

> **What this means for the batch:** a fee run cannot be idempotent or trustworthy unless the daily valuation history it draws from is itself locked and reconciled for every day in the period. The fee-calculation job should either read from an already-reconciled valuation table (see Lesson 6) or refuse to run until the period's daily valuations are all marked "closed." Recomputing a fee against a since-corrected daily valuation is exactly the kind of silent restatement that erodes trust in the whole platform.

### Householding and pro-rata allocation

**Householding** lets related accounts (a couple's individual accounts, a trust, a joint account, a UTMA for the kid) be billed as one aggregated pool against a single fee schedule — usually so the combined balance reaches a better breakpoint than any account would alone. The household-level calculation produces one total fee. That total then has to be **allocated back down** to the individual accounts, because each account still needs its own line-item fee (for its own statement, its own custodian debit, its own advisor payout attribution).

The natural approach — allocate **pro-rata by each account's share of the household's total balance** — is straightforward until you try to make the parts sum exactly to the whole in cents, which floating-point-style naive rounding will not reliably do.

**Illustrative worked example.** Household fee: $1,000.00 (already computed against the household's blended/tiered schedule). Three accounts with these balance shares:

| Account | Balance share | Raw allocated fee | Rounded (naive) |
|---|---|---|---|
| A | 33.33% | $333.30 | $333.30 |
| B | 33.34% | $333.40 | $333.40 |
| C | 33.33% | $333.30 | $333.30 |
| **Total** | 100.00% | $1,000.00 | **$999.00** |

Naive per-line rounding just lost a dollar. On a fee run across thousands of households, this shows up as a permanent, unexplainable reconciliation break between "sum of account-level fees billed" and "sum of household-level fees calculated" — a break with no transaction behind it, just an artifact of arithmetic, which is exactly the kind of break that erodes confidence in the whole ledger because nobody can point to a cause.

The standard fix is the **largest-remainder method**: compute each account's exact fractional share, round every line down (truncate) to the cent, sum the truncated lines, then distribute the leftover pennies one at a time to the accounts with the largest truncated remainders, until the total matches exactly.

> **What this means for the schema:** the allocation step is not "multiply and round" — it is a two-pass algorithm (compute exact shares, then distribute remainder pennies deterministically) that must be run as one unit and produce a set of account-level fees that provably sums to the household total, every time, with the same result if rerun on the same inputs.

### Mid-period prorating

An account that opens on day 40 of a 90-day quarter, or terminates on day 60, doesn't owe a full-period fee — it owes a fee scaled to the fraction of the period it was actually billable. The proration factor is typically `(billable days in period) / (total days in period)`, applied to whatever the full-period fee would have been. This interacts with everything above: a household that gains or loses a member mid-quarter needs its household-level calculation and its pro-rata allocation to both account for the fact that not every member account was present for the whole period.

### Fee netting and advisor payout

The client's advisory fee and the advisor's payout are related but distinct numbers. The firm typically retains a portion (the platform/firm cut) and pays the advisor a **payout rate** against the fee generated by their book of clients — described here purely as a system-modeling fact, not as any specific compensation structure.

The dependency that trips engineers up: payout must be calculated against **whichever advisor was assigned to that account during the period the fee covers** — not whichever advisor is assigned *today*. Advisors get reassigned, go on leave, split books when they leave the firm, or take over a departing colleague's clients. If "advisor for this account" is a single mutable field on the account row, an advisor change made today silently rewrites who gets credit for a fee period that already closed months ago. This is the same effective-dating discipline from Lesson 2's `AccountParty` model, applied to compensation instead of ownership — and it's a place where getting it wrong doesn't just misreport a chart, it misroutes real money to the wrong person.

### Reproducing an eighteen-month-old invoice

A client, an auditor, or a regulator can ask "show me exactly how you got to $1,247.83 on the invoice from six quarters ago." The system must be able to answer with the *original* schedule, the *original* balances, and the *original* rounding result — not a recalculation using today's schedule version or today's (possibly since-corrected) balance history.

That requirement, worked backward, is what forces the schema decisions in the next section: fee schedules must be versioned and effective-dated, and every invoice must store a durable snapshot of every input it used, not just the resulting total.

## What this means for the schema

The fee subsystem needs to answer, permanently, for any invoice: *which schedule version, which balances, which allocation, which rounding remainder, produced this number?* An illustrative entity sketch:

```mermaid
erDiagram
    FEE_SCHEDULE ||--o{ FEE_SCHEDULE_TIER : "has tiers"
    FEE_SCHEDULE ||--o{ FEE_SCHEDULE_VERSION : "versioned as"
    HOUSEHOLD ||--o{ ACCOUNT : "aggregates"
    FEE_SCHEDULE_VERSION ||--o{ BILLING_RUN : "used by"
    BILLING_RUN ||--o{ INVOICE_LINE : "produces"
    ACCOUNT ||--o{ INVOICE_LINE : "billed on"
    ACCOUNT ||--o{ ACCOUNT_ADVISOR_ASSIGNMENT : "assigned, effective-dated"
    INVOICE_LINE ||--o{ ADVISOR_PAYOUT_LINE : "generates"

    FEE_SCHEDULE_VERSION {
        uuid schedule_version_id PK
        uuid schedule_id FK
        date effective_from
        date effective_to
        string tier_mode "marginal or blended"
        string valuation_basis "period_end or avg_daily_balance"
        string billing_timing "advance or arrears"
    }
    BILLING_RUN {
        uuid billing_run_id PK
        date period_start
        date period_end
        uuid schedule_version_id FK
        timestamp run_timestamp
        string status "draft, posted, void"
    }
    INVOICE_LINE {
        uuid invoice_line_id PK
        uuid billing_run_id FK
        uuid account_id FK
        uuid household_id FK "nullable"
        decimal input_balance_used
        decimal proration_factor
        decimal allocated_fee_amount
        decimal remainder_pennies_applied
        string rounding_method "e.g. largest_remainder"
    }
    ACCOUNT_ADVISOR_ASSIGNMENT {
        uuid assignment_id PK
        uuid account_id FK
        uuid advisor_id FK
        date effective_from
        date effective_to
    }
```

*One-line caption: a fee schedule is versioned and effective-dated, a billing run pins one version and one period, and each invoice line stores every input it needs to be reproduced exactly, forever.*

A few points this sketch is trying to make concrete:

- **`FEE_SCHEDULE_VERSION`, not `FEE_SCHEDULE`, is what a billing run points to.** Schedules change over a client relationship (renegotiated rate, new breakpoint structure). A new version gets a new row and an `effective_from`/`effective_to` window; the old version is never edited in place. An eighteen-month-old invoice's `billing_run` points at the schedule version that was actually in force then.
- **`INVOICE_LINE` stores the inputs, not just the output.** `input_balance_used` (the ADB or period-end value actually applied), `proration_factor`, and `remainder_pennies_applied` are what let someone reconstruct the calculation without trusting that today's balance history still matches what it was at billing time. This is the fee-domain equivalent of Lesson 7's "compute once, store the result, never recompute" principle — but here it's not just the result that's frozen, it's the inputs too, because the *inputs themselves* (balances) can legitimately be restated later for unrelated reasons (a corrected corporate action, a late trade), and the invoice must not silently follow that restatement.
- **`ACCOUNT_ADVISOR_ASSIGNMENT` is effective-dated**, exactly like `AccountParty` in Lesson 2. Advisor payout for a billing run joins against the assignment row whose `effective_from`/`effective_to` window contains the *billing period*, not against "the advisor field on the account today."
- **Every money column is `decimal`** (fixed-point), never a floating-point type. This is not a style preference — floating-point binary representation cannot exactly represent most decimal fractions (see the [floating-point guide](../../floating-point/_index.md) for the underlying reason), and a fee engine that used `double` for rates or balances would produce allocation totals that don't sum to the household fee even *before* any rounding-rule question comes up, compounding the largest-remainder problem with a second, harder-to-diagnose source of drift.

## The workflow (copy this)

Questions to ask, roughly in this order, when a portfolio operations analyst or product owner describes a billing requirement:

1. **"Is this schedule flat, tiered, or blended — and for the tiered case, is it marginal or does the whole balance get the rate of whatever tier it lands in?"** Get this in writing from the agreement, don't infer it.
2. **"In advance or in arrears?"** And if in advance: "what's the refund mechanic if the client terminates mid-period?"
3. **"What's the valuation basis — a single snapshot date, or average daily balance?"** If it's ADB: "what happens if a day in the period has to be restated after the fact — does the fee get recalculated, and if so, is there a defined re-bill or credit process?"
4. **"Is this account ever billed as part of a household? What determines household membership, and does membership have its own effective-dated history?"**
5. **"When a household fee gets allocated back to member accounts, what's the rounding rule?"** If the answer is "just round it," push back gently and describe the largest-remainder approach — this is the one place where naming the actual mechanism up front saves a production incident later.
6. **"How is advisor payout calculated, and does it use the advisor assigned as of the billing period, or the advisor assigned today?"**
7. **"If a client disputes an invoice from a year and a half ago, what do we show them — do we recompute today, or replay the original inputs?"** The answer needs to be "replay," and if it isn't yet, that's the schema gap to flag.
8. **"Where does the fee actually get collected — deducted from the account by the custodian, invoiced separately, or netted against something else?"** This determines whether there's a corresponding cash transaction to reconcile against the custodian file (Lesson 9).

## Produce the artifact

**Deliverable: a glossary of the terms this rung introduces**, phrased the way a portfolio operations analyst would actually say them in a meeting — useful to have open during a requirements conversation.

| Term | What it means when someone says it out loud |
|---|---|
| Fee schedule | The contractual rate table — could be flat, tiered, or blended — attached to an account, household, or model. |
| Breakpoint | The dollar threshold where the rate changes in a tiered schedule. |
| Marginal tiering | Each tier's rate applies only to the slice of balance inside that tier (tax-bracket style). |
| Blended/cliff tiering | The tier the total balance falls into sets the rate for the whole balance. |
| Valuation basis | Which balance number the fee is calculated against: period-end spot, or average daily balance. |
| ADB | Average daily balance — the sum of daily end-of-day values divided by the number of days in the period. |
| Billed in advance / in arrears | Whether the fee for a period is charged before it starts or after it ends. |
| Householding | Aggregating related accounts to bill (and hit breakpoints) as one combined pool. |
| Pro-rata allocation | Splitting a household-level fee back down to member accounts by balance share. |
| Largest-remainder method | The specific rounding rule that guarantees allocated fee lines sum exactly to the total being allocated. |
| Proration | Scaling a fee to a partial period for an account that opened or closed mid-period. |
| Fee netting | Reconciling gross fee revenue against the firm's retained share and the advisor's payout share. |
| Payout | What the firm pays the advisor for the fee revenue attributed to their book, for the period they were assigned. |
| Schedule version | A specific, effective-dated snapshot of a fee schedule's terms, so past invoices can be tied to the terms that were actually in force. |

## Pitfalls

- **Assuming marginal tiering by default.** It feels more "fair" and more familiar (income tax works this way), so engineers build it that way without checking the agreement — and quietly overbill or underbill every tiered client on a blended schedule.
- **Rounding each allocation line independently** instead of using a remainder-distribution method, so household allocations don't sum to the household total — a permanent, unexplainable reconciliation break.
- **Treating "advisor for this account" as a single mutable field.** This silently reassigns historical payout credit whenever an advisor changes, with no audit trail of who was actually credited for a given period.
- **Recomputing old invoices against current data** instead of storing the original inputs — so a client dispute six months later produces a *different* number than the original invoice, which is worse than an error, because it looks like the firm is changing its story.
- **Using floating-point types for rates or fee amounts.** Even before the rounding-rule question, this introduces silent drift that makes "sum of parts equals the whole" fail for reasons that have nothing to do with the intended business rule.
- **Computing average daily balance from a valuation history that isn't yet reconciled/closed for every day in the period.** The fee run becomes a downstream consumer of unreliable data and nobody notices until a client's fee looks obviously wrong.
- **Ignoring proration for mid-period account opens/closes**, or worse, prorating linearly against calendar days when the agreement specifies business days — a small discrepancy per account that becomes a real audit finding in aggregate.
- **Not versioning the fee schedule at all**, and instead editing the one schedule row in place — which means there is no record of what the schedule said last quarter, only what it says today.

## Common misconception

> "It's just balance times rate — how hard can billing be?"

The multiplication is trivial. The requirement that the result be reproducible eighteen months later, allocate to the penny across a household, respect an effective-dated advisor assignment, and depend correctly on a valuation history that must already be reconciled for every day in the period — that's the actual system. The math is the easy 5%; the temporal and aggregation discipline around it is the hard 95%.

> "Rounding differences are too small to matter — just round each line and move on."

A rounding difference isn't cosmetic in this domain — it's a reconciliation break with no underlying cause, which is precisely the kind of break (see Lesson 10) that's hardest to explain to an auditor because there's no transaction to point to, just an artifact of how the code rounded.

## Check yourself

<details><summary>A tiered fee schedule has a $1M breakpoint at 1.00% and above-$1M at 0.75%. An account has $2M. Under a marginal schedule, roughly what's the effective blended rate? Under a blended/cliff schedule, what's the rate?</summary>

Marginal: $10,000 (1.00% on first $1M) + $7,500 (0.75% on next $1M) = $17,500 on $2M, an effective rate of 0.875%. Blended/cliff: the whole $2M falls in the "above $1M" tier, so the whole balance is charged 0.75% — a flat $15,000. Same schedule, same balance, materially different invoices — which is exactly why the agreement, not the engineer, must decide which mode applies.
</details>

<details><summary>Why does average daily balance billing depend on the correctness of the entire overnight cycle for every day in the period, not just the last day?</summary>

ADB is computed by summing each day's end-of-day market value across the whole period and dividing by the number of days. If any single day's valuation was wrong — a missed price, a late-posted transaction, an unreconciled position — the average, and therefore the fee, is wrong. Unlike a period-end/spot basis, which only depends on one date being correct, ADB is only as trustworthy as the least-reliable day in the whole billing period.
</details>

<details><summary>A household's total fee is $1,000.00 split across three accounts by balance share. Why can't you just round each account's share to the nearest cent independently?</summary>

Independent rounding of each line can leave the sum a few cents off from the household total (e.g., three roughly-equal thirds each rounding down can total $999.00 instead of $1,000.00). Because the accounts collectively must be billed exactly the household total — the parts have to sum to the whole — a deterministic remainder-distribution rule (the largest-remainder method: truncate every line, then hand out the leftover pennies to the largest remainders) is needed instead of naive per-line rounding.
</details>

<details><summary>Why should "advisor for this account" be an effective-dated relationship instead of a single mutable field?</summary>

Advisor payout for a billing period must be calculated against whoever was actually assigned to that account during that period — not whoever holds the assignment today. If the assignment is a single mutable field, reassigning an advisor today silently rewrites who gets credited for fee periods that already closed, misrouting compensation with no audit trail of the change.
</details>

<details><summary>What has to be stored on an invoice line so that an eighteen-month-old invoice can be exactly reproduced, and why isn't storing the final fee amount enough?</summary>

The schedule version actually in force, the input balance used (the exact ADB or period-end figure applied), the proration factor, and the rounding/remainder result all need to be stored alongside the final amount. Storing only the total isn't enough because balances can legitimately be restated later for unrelated reasons (a corrected corporate action, a late-posted trade) and the fee schedule itself can be renegotiated — so recalculating "fresh" against current data would silently produce a different number than what the client was actually billed.
</details>

<details><summary>Why is `decimal` (not `float`/`double`) non-negotiable for every rate, balance, and fee amount in this subsystem?</summary>

Binary floating-point cannot exactly represent most decimal fractions, so arithmetic on rates and balances using `float`/`double` introduces small representation errors. In a subsystem where "the parts must sum exactly to the whole" is already a hard requirement (household allocation), floating-point drift adds a second, harder-to-diagnose source of exactly the kind of penny-level mismatch that shows up as an unexplainable reconciliation break.
</details>

## Terms used

- Fee schedule, breakpoint, marginal/blended tiering — see [../dictionary.md](../dictionary.md)
- Average daily balance (ADB), billed in advance/arrears — see [../dictionary.md](../dictionary.md)
- Householding, pro-rata allocation, largest-remainder method — see [../dictionary.md](../dictionary.md)
- Proration, fee netting, advisor payout — see [../dictionary.md](../dictionary.md)
- Effective-dated relationship, schedule version — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L02-clients-accounts-ownership.md](./L02-clients-accounts-ownership.md) — the effective-dated `AccountParty` pattern that advisor assignment reuses.
- [L06-portfolio-accounting.md](./L06-portfolio-accounting.md) — the nightly cycle and valuation subsystem that average-daily-balance billing depends on being correct.
- [L07-performance-and-reporting.md](./L07-performance-and-reporting.md) — the sibling "compute once, store the result" discipline, applied here to invoice inputs rather than performance numbers.
- [L09-data-flows-and-vendors.md](./L09-data-flows-and-vendors.md) — where the actual fee deduction shows up as a cash movement to reconcile against the custodian file.
- [L10-engineering-judgment.md](./L10-engineering-judgment.md) — reconciliation breaks and their lifecycle, including the "no underlying transaction, just a rounding artifact" category this lesson describes.
- [../../floating-point/_index.md](../../floating-point/_index.md) — why decimal/fixed-point types are mandatory for money math.
- [../../billing-and-subscriptions/_index.md](../../billing-and-subscriptions/_index.md) — general billing-system patterns (proration, invoicing, versioned pricing) that transfer directly to this domain.
