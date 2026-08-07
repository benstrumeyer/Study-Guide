# Portfolio Accounting: The Engine Room and the Overnight Cycle

> Every trade, dividend, and fee lands as two-sided entries in an accounting engine that runs once a night, in a fixed order, and refuses to call itself "done" until it agrees with an independent source — that engine, not the pretty dashboard on top of it, is the actual product.

**Tier:** Advanced **Lesson handle:** model it correctly — you should be able to sketch the nightly job graph, name the state machine for a single business date, and explain why "just rerun it" is either trivially safe or a dangerous idea depending on one design choice.

## TL;DR

- A portfolio's books follow the same double-entry logic as any accounting system: every transaction has two sides, and the sides must balance. A buy debits a security position and credits cash; nothing appears from nowhere.
- **Market value** (what a position is worth right now, using a current price) and **book value / cost basis** (what you paid) are two different numbers computed from two different lineages, and their difference is the **unrealized gain/loss** — realized only when the position is closed.
- Income (dividends, interest) doesn't wait for cash to arrive. Under **accrual accounting**, income is recognized as it's earned, tracked in an accrued-but-not-yet-received bucket, and later "settles" into cash. **Cash basis** reporting only recognizes it when cash actually lands — the two bases can legitimately disagree on the same day's numbers.
- Pricing is not a lookup, it's a subsystem: a hierarchy of price sources, fallback rules for stale or missing prices, and — critically — a permanent record of *which* price was used and *where it came from*, because that provenance is what an auditor or a reconciliation break investigation will ask for first.
- **NAV** (net asset value) is simply total assets minus total liabilities for a portfolio or fund, computed fresh each business date from the freshly-priced positions and posted cash.
- The nightly cycle is not a pile of independent jobs — it's an **ordered pipeline** (load → post transactions → apply corporate actions → price → accrue → value → reconcile → close) where each stage's output is the next stage's required input, and reconciliation is a **gate that can halt the pipeline**, not a report generated afterward.
- The unit of work is not "the portfolio" — it's **(account, business date)**. The whole design only holds together if every job is idempotent and safely rerunnable for that pair, because reruns are a daily operational reality, not an edge case.

## Intuition

Picture a restaurant that closes every night, and before it can open again the next morning, the manager has to do a full reconciliation of the till: count the cash drawer, tally every receipt, check that food cost matches what was ordered from suppliers, and confirm the register total matches the bank deposit. Nobody's allowed to leave until the numbers tie out — and if a receipt is missing, they don't shrug and open anyway; they hold everything until it's found or explained.

Portfolio accounting is that till-count, done for every single client account, every single night, forever. Except instead of one register, there are three interlocking ledgers that all have to agree: **positions** (what securities and how much cash you hold), **transactions** (everything that happened today — buys, sells, dividends, fees), and **valuations** (what it's all worth in dollars, using today's prices). The "close" each night isn't a formality — it's the gate that says "yes, these three views of reality agree with each other and with the outside world (the custodian), and only now is today's number allowed to appear on tomorrow's statement."

If you've built any batch ETL or nightly settlement job before, you already have the right mental model: a DAG of dependent jobs, a defined business date as the partition key, and a final validation step that can fail the whole run. The vocabulary is new; the shape is one you know.

## What's actually happening

### The accounting equation, applied to one account

Every account's books satisfy the same identity a company's balance sheet does:

```
Assets = Liabilities + Equity
```

For most retail wealth-management accounts, liabilities are usually zero or near it (no margin debt, no short positions), so in practice you're mostly tracking:

```
Cash + Sum(position market values) = Total account value
```

The engineering discipline that matters is **double-entry**: nothing changes one side of the books without an offsetting entry on the other side. A purchase of 100 shares of a security for $5,000 doesn't just "add a position" — it debits the position (adds 100 shares, cost basis $5,000) and credits cash (removes $5,000). A dividend doesn't just "add cash" — it credits cash and debits an income account. This isn't bookkeeping ceremony; it's what makes the system provably consistent. If your schema only ever stores "the position now has quantity X," you have no way to detect that a $5,000 debit went unmatched by a $5,000 credit somewhere — which is exactly the class of bug reconciliation exists to catch.

### Market value vs. book value vs. unrealized gain

Three numbers live on every position row, and they answer three different questions:

- **Book value / cost basis** — what did we actually pay for this, including any adjustments from corporate actions or wash sales (see L04)? This changes only when transactions or qualifying corporate actions occur.
- **Market value** — what is this worth *right now*, using today's price? This changes every single day the market is open, even if you never trade.
- **Unrealized gain/loss** — `market value − book value`. It's called "unrealized" because nothing has actually been sold; it's a paper number that becomes "realized" (and tax-relevant) only when the position is closed, at which point it graduates from a valuation calculation to an actual transaction.

This is illustrative, not advice: a position bought for $5,000 that is now quoted at $5,800 shows a $800 unrealized gain. That gain exists purely as a function of "cost basis" (a transaction-derived fact) and "current price" (a pricing-subsystem fact) — two numbers with entirely different lineages that happen to get subtracted on a report.

**What this means for the schema:** cost basis lives with the transaction/lot history (append-only, per L04); market value is *recomputed*, not stored as an independent source of truth forever — it's derived nightly from `quantity × price` and should always be reproducible by rerunning that multiplication with the price that was recorded for that date. If your `position_value` table can't tell you which price row produced a given market value, you've lost the ability to explain any number on a client statement.

### Accruals: income doesn't wait for cash

Interest and dividends are typically *declared* before they're *paid*. A bond might accrue interest daily even though it only pays out semiannually; a dividend has an ex-date, a record date, and a pay date, and the cash doesn't move until the pay date. If your system only recognized income when cash physically arrived, an account's daily value would show artificial cliffs — flat for weeks, then a jump on payment day — which misrepresents what the client actually owned day to day.

**Accrual-basis accounting** solves this by recognizing income as it's earned: each business date, an accrual job adds a small amount to an "accrued income receivable" bucket, increasing the account's total value smoothly, even though no cash has moved. On the pay date, that accrued balance is reversed and replaced with an actual cash transaction.

**Cash-basis accounting** is the simpler, blunter cousin: income counts only when cash lands. Some reports genuinely want cash-basis numbers (e.g., "how much cash is actually sitting in this account today, spendable"); most performance and valuation reporting wants accrual-basis, because it reflects economic reality rather than payment-timing noise.

**What this means for the schema:** you need an explicit accrued-income ledger, separate from settled cash, with its own daily accrual-and-reversal lifecycle — not a single "cash balance" column. A schema that conflates the two will, sooner or later, either double-count income (once as an accrual, again as cash, with no reversal) or silently understate an account's true value between dividend dates.

### Valuation as a subsystem, not a lookup

"Get today's price for this security" sounds like a `SELECT`. In practice it's a small subsystem with real failure modes, because a portfolio accounting engine has to price potentially thousands of instruments — some liquid and exchange-traded, some thinly traded, some not traded at all that day — every single night, with no human in the loop, and it has to do so *defensibly*, because every price feeds directly into a client's statement.

That means:

- **A price source hierarchy.** A primary vendor feed is tried first; if it has no price for an instrument (or an implausible one), the engine falls back to a secondary source, then perhaps a matrix-priced or evaluated price (common for bonds that don't trade daily), and only as a last resort carries forward a prior day's price marked as **stale**.
- **Stale and missing prices are first-class states, not null.** A position priced from yesterday's stale price must be flagged as such everywhere it's used — on the client statement, in the valuation record, and especially in reconciliation, because a break that's "explained" by a stale price is a very different problem than an unexplained break.
- **Provenance is mandatory.** For every priced position, the record must capture *which* price was used (the actual numeric value), *which source* it came from (vendor/feed name), and *whether* it was flagged (stale, manually overridden, evaluated/matrix-priced). This is the single most commonly under-modeled fact in a naive schema, and it's the first thing an auditor or a break-investigation analyst asks for.

**What this means for the schema:** a `price` table is not `(security_id, date, price)`. It's closer to `(security_id, business_date, price, source, priced_at_timestamp, is_stale, override_flag, override_reason)`. Anything less and you cannot answer "why does this client's statement show this number" six months later — which is precisely the question a books-and-records obligation exists to make sure you *can* answer.

### NAV

**Net Asset Value (NAV)** is the same idea as the accounting equation, expressed as a single headline number: total assets minus total liabilities, computed fresh for a given business date once positions are priced and cash is posted. For a simple individual account this is just "market value of everything plus cash." For a pooled vehicle (a fund with many investors), NAV is usually expressed per-share/per-unit, dividing the total by shares outstanding — described here purely as a computation, not as guidance on any fund or product.

### Income and expense posting

Beyond trading activity, the ledger has to post the "housekeeping" entries: dividend and interest income (as accruals, then as settled cash on pay date), advisory fees and other expenses (debited from cash, covered in depth in L08), and any adjustments from corporate actions (L03) or corrections (L05). Each of these is still a two-sided entry — an expense debit needs a cash credit, an income credit needs an accrued-receivable debit — and each needs its own transaction type so that a statement can group and label them correctly rather than lumping everything into an undifferentiated "other."

### The ordered nightly cycle

This is the part that makes portfolio accounting an *engineering* discipline rather than a spreadsheet exercise: the nightly processing isn't a bag of jobs that happen to run around the same time, it's a strict pipeline where each stage depends on the output of the one before it.

```mermaid
flowchart TD
    A["Load — custodian & internal\nfeeds land for business date D"] --> B["Post transactions —\napply today's trades, cash\nmovements to positions"]
    B --> C["Apply corporate actions —\nsplits, mergers, elections\nfor effective date D"]
    C --> D["Price — resolve today's\nprice per instrument via\nsource hierarchy"]
    D --> E["Accrue — roll forward\nincome/interest accruals"]
    E --> F["Value — compute market\nvalue, unrealized gain, NAV\nper account"]
    F --> G{"Reconcile — do our\nnumbers match the\ncustodian's independent view?"}
    G -- break found --> H["Halt / quarantine account-date;\nraise to break queue"]
    G -- clean --> I["Close — business date D\nmarked final for these accounts"]
```
*Caption: the nightly cycle for a single business date — each stage feeds the next, and reconciliation is a gate that can stop an account-date from closing.*

Why the order matters: you cannot price a position that hasn't been posted yet (you don't know the quantity). You cannot value an account before corporate actions are applied (a 2-for-1 split that isn't yet reflected will double every downstream number). You cannot accrue income sensibly before the day's transactions (which might include today's dividend receipt) are posted. And you must not let anything reach "close" — the point at which a business date's numbers become the frozen, reportable truth — before reconciliation has actually run and passed.

### Reconciliation as a gate, not a report

This is the load-bearing idea for the whole guide, and it earns its place at the center of this lesson. A naive design treats reconciliation as something you run *after* the numbers are final, to produce a report someone reads later. The correct design treats it as a **gate inside the pipeline**: the internally-computed position/value for an account cannot be marked "closed" (i.e., safe to report, safe to bill against, safe to build tomorrow's opening balances from) until it has been checked against an independent second view — typically the custodian's own position and cash file for the same business date — and found to match within configured tolerances.

If it doesn't match, the correct behavior is **not** "close it anyway and flag it for review." It's to hold that specific account at that specific business date in an open/unreconciled state, raise it to a break queue for investigation (detect → categorize → assign → investigate → resolve → close, developed further in L10), and let every other account that *did* reconcile proceed to close normally. One bad account should never block or corrupt a thousand good ones, and one bad account should never *silently* get treated as good just because the batch needs to finish on schedule.

### Idempotent reruns and the (account, business date) unit of work

Nightly batches fail. Feeds arrive late, a job crashes halfway through, a price vendor has an outage. In every one of those cases, the operational answer has to be "rerun the job for that business date" — not "manually patch the database." That only works if every stage of the pipeline is **idempotent**: running the "post transactions" job twice for the same business date must produce the same end state as running it once, not double-post everything. This is usually achieved by keying entries on `(account_id, business_date, transaction_id)` and making the posting logic a set-based upsert rather than a blind append, or by having each stage fully recompute its output for that key rather than incrementally mutating state.

The natural consequence is that the **unit of work is `(account, business_date)`**, not "the whole portfolio" or "the whole firm." State — posted, priced, accrued, valued, reconciled, closed — is tracked per account per business date, which is exactly why a single account can be held open in a break queue while ten thousand others close on schedule, and why last Tuesday's numbers for one account can be recomputed in isolation without touching anything else.

**What this means for the batch:** design the job scheduler and the status tracking around a `(account_id, business_date)` state row from day one. If status lives only at the "batch run" level, you lose the ability to represent "everything closed except these 12 accounts," and you'll be tempted to either block the whole close or silently ship the whole close — both wrong.

## What this means for the schema

The core entities this lesson adds on top of the position/lot/transaction model from L04-L05:

```
Account            (from L02)
Position           (account_id, security_id, business_date, quantity, book_value, market_value, unrealized_gain)
PriceRecord        (security_id, business_date, price, source, priced_at, is_stale, override_flag, override_reason)
AccrualLedger      (account_id, security_id, business_date, accrual_type[interest|dividend],
                    accrued_amount, cumulative_accrued, reversal_date)
ValuationRun       (account_id, business_date, nav, total_market_value, total_cash, computed_at, run_id)
BatchStageStatus   (account_id, business_date, stage[loaded|posted|corp_actions_applied|
                    priced|accrued|valued|reconciled|closed], status[pending|complete|failed|held],
                    updated_at)
ReconciliationResult (account_id, business_date, internal_value, external_value, difference,
                    tolerance, status[matched|break], break_id)
```

A few deliberate choices worth calling out:

- **`Position` is a snapshot per business date, not a mutable "current state" row.** This is what lets you answer "what did this account look like on the 14th" without replaying every transaction from account inception — and it's what a reconciliation break investigation needs in order to compare "our value on date D" against "the custodian's value on date D" without ambiguity about which D is meant.
- **`PriceRecord` carries provenance as non-optional fields.** `source` and `is_stale` aren't nice-to-haves; a `market_value` computed from a price row with no source is a number nobody can defend under audit.
- **`AccrualLedger` is separate from `Position`/cash**, with its own reversal lifecycle, so income recognized today under accrual basis can be distinguished from cash actually received — the two-ledger split described above.
- **`BatchStageStatus` is keyed on `(account_id, business_date, stage)`**, which is what makes idempotent reruns and per-account holds possible. Without this granularity, "rerun the pricing stage for account 4821 on August 4th because the vendor feed was corrected" isn't a targeted operation — it's "rerun everything and hope."
- **`ReconciliationResult` records the *difference*, not just a boolean.** A one-cent rounding difference and a thousand-dollar missing-transaction difference are both "not matched," but they demand entirely different responses — see L10 for the break lifecycle this feeds into. Note also that all monetary and quantity columns here are `decimal`, never floating point — a rounding difference that shouldn't exist absolutely will exist if these are stored as floats, and it will look exactly like a real reconciliation break. See [../../floating-point/_index.md](../../floating-point/_index.md) for why.

## The workflow (copy this)

When you're in a requirements or design conversation about anything touching valuation, accruals, or the nightly cycle, this is the order to ask questions in:

1. **"What system is the book of record for positions, and what's the independent second view we reconcile against?"** — If nobody can answer this crisply, the reconciliation gate has no second leg to stand on.
2. **"What's the business date for this data, and does everyone downstream agree on what business date means here?"** — Trade date vs. settlement date confusion (L05) shows up again here as valuation-date confusion.
3. **"What's the price source hierarchy for this instrument type, and what happens on a missing price?"** — Get the fallback chain in writing; "we just use yesterday's price" is a legitimate answer only if it's explicit and flagged, not a silent default.
4. **"Is this number reported on a cash basis or an accrual basis, and does the requester know which one they're asking for?"** — This single question resolves an enormous number of "the numbers don't match" support tickets before they're filed.
5. **"What happens to an account that fails reconciliation — does it block the batch, or does it get isolated?"** — This tells you whether the org actually treats reconciliation as a gate or just as a report, which tells you a lot about how mature the platform is.
6. **"If we need to rerun last Tuesday's valuation for one account, what's the blast radius?"** — If the honest answer is "we'd have to rerun the whole firm's batch," that's a idempotency/unit-of-work gap worth flagging early.
7. **"Who is notified when a reconciliation break occurs, and what's the SLA before it must be resolved?"** — Establishes whether break handling (L10) is a designed process or an ad hoc scramble.

## Produce the artifact

**Illustrative deliverable — a one-page "nightly cycle contract" for a requirements doc**, stating the invariant every stage must honor:

```
Stage: Price
Input required: posted positions for (account, business_date) with corp actions applied
Output produced: PriceRecord rows for every security held that business_date
Idempotency contract: rerunning for the same (security, business_date) overwrites
    the prior PriceRecord for that key; does not append a duplicate
Failure behavior: if no price resolves through the full source hierarchy, the
    security is marked is_stale=true using last-known price, and the owning
    account-date is flagged for review (not silently valued as if priced normally)
Downstream dependency: Accrue and Value stages must not start for an
    account-date until Price has reached status=complete for every security
    held in that account on that date
```

Writing one of these per stage — even five bullet points each — before implementation starts is a small artifact that prevents the single most common nightly-batch bug: a downstream stage silently consuming a partially-complete upstream stage's output.

## Pitfalls

- **Treating market value as a stored fact instead of a derived, reproducible calculation.** If you can't regenerate a historical market value from the price record and the position quantity that produced it, you have no audit trail — only an assertion.
- **Conflating cash-basis and accrual-basis numbers on the same report without labeling which is which.** They will legitimately differ; the bug is presenting one as if it's the other.
- **Defaulting a missing price to zero, or silently carrying forward a stale price without flagging it.** Both corrupt the valuation and, worse, corrupt reconciliation, because the break will look like a custodian discrepancy rather than what it actually is — a pricing-source gap.
- **Making reconciliation an end-of-pipeline report instead of an in-pipeline gate.** If "closed" and "reconciled" aren't the same state transition, someone will eventually build downstream reporting or billing on numbers that were never actually confirmed to agree with the custodian.
- **Building batch status at the level of "the whole run" instead of `(account, business_date)`.** This makes partial holds and targeted reruns impossible and creates enormous pressure to either block everyone or ship everyone, regardless of individual account health.
- **Non-idempotent posting logic** — a "post transactions" job that blindly appends rather than upserting on a stable transaction key will double every position and every cash balance on a rerun, which is exactly when you most need the rerun to be safe (i.e., right after a failure, under pressure).
- **Storing money and share quantities as floating point.** A rounding difference between two floating-point computations of the same "true" value will manifest as a reconciliation break with no real underlying cause — burning break-investigation time on an artifact of the storage type rather than an actual discrepancy.

## Common misconception

> "The nightly batch either finishes or it doesn't — if it finishes, the numbers are right."

A batch can finish, in the sense that every job exits with a zero status code, while some accounts sit in an unreconciled or stale-priced state that a naive design never surfaces as a failure. "The batch ran" and "the numbers are trustworthy" are different claims, and only the reconciliation gate — explicitly wired to block downstream close, billing, and reporting for the accounts that didn't pass — makes the second claim true.

> "Unrealized gain is basically the same thing as profit."

Unrealized gain is a valuation snapshot, not a settled economic outcome — it depends entirely on the specific price used at that moment, changes every time a new price is posted, and has no tax or cash consequence until (if ever) the position is actually sold. This is stated here purely as a system-modeling distinction, not as commentary on any investment decision.

## Check yourself

<details><summary>1. Why is "unrealized gain" recomputed nightly rather than stored and incrementally updated?</summary>

Because it's derived from two independently-changing inputs — book value (from the transaction/lot ledger) and market value (from the pricing subsystem, itself derived from `quantity × today's price`). Recomputing it fresh each business date from those two source-of-truth values guarantees it's always reproducible and auditable; incrementally updating a stored "gain" field risks it drifting out of sync with either input.
</details>

<details><summary>2. What's the difference between cash-basis and accrual-basis reporting, and why can they legitimately disagree on the same day?</summary>

Cash-basis recognizes income only when cash physically settles (e.g., on a dividend's pay date); accrual-basis recognizes income as it's earned, smoothing it into the account value day by day via an accrual ledger, then reversing the accrual when cash actually lands. They disagree between the accrual start and the pay date by design — this is not a bug, it's two different valid answers to two different questions.
</details>

<details><summary>3. Name three fields a `PriceRecord` needs beyond `(security_id, date, price)`, and explain why each matters for reconciliation.</summary>

`source` (which vendor/feed the price came from — needed to explain a break's origin), `is_stale` (whether this is a carried-forward prior price rather than a fresh one — a stale-price break is a different category from a data-quality break), and `priced_at`/override fields (when it was resolved and whether a human overrode it — needed to reconstruct exactly what happened on a given night for audit purposes).
</details>

<details><summary>4. Why should reconciliation be a gate inside the pipeline rather than a report generated after the batch completes?</summary>

Because if it's only a report, nothing stops unreconciled numbers from being marked "closed" and flowing into billing, client statements, or tomorrow's opening balances before anyone has confirmed they actually match the custodian's independent view. As a gate, an account-date that fails reconciliation is held open and routed to a break queue, while every account that did reconcile proceeds normally — preventing a single bad account from either corrupting or blocking the whole close.
</details>

<details><summary>5. Why must the unit of work for batch state be `(account, business_date)` rather than "the whole nightly run"?</summary>

Because reconciliation breaks and reruns are inherently per-account events — one account's price feed being late or its custodian numbers disagreeing shouldn't require holding or rerunning every other account. Tracking state at the `(account, business_date)` grain is what makes "998 accounts closed, 2 held in the break queue" a representable and operationally sane state, rather than an all-or-nothing batch outcome.
</details>

<details><summary>6. Why is a non-idempotent "post transactions" job especially dangerous, given how nightly batches actually fail in production?</summary>

Because the operational response to a mid-batch failure is almost always "rerun the job," and that's precisely the moment a non-idempotent posting job — one that appends rather than upserts on a stable key — will double-post every transaction that already succeeded before the crash, corrupting positions and cash balances in a way that then surfaces as a confusing wave of reconciliation breaks rather than an obvious duplicate-data bug.
</details>

## Terms used

- Accrual basis, cash basis — see [../dictionary.md](../dictionary.md)
- Book value / cost basis, market value, unrealized gain/loss — see [../dictionary.md](../dictionary.md)
- Business date — see [../dictionary.md](../dictionary.md)
- NAV (Net Asset Value) — see [../dictionary.md](../dictionary.md)
- Price source hierarchy, stale price — see [../dictionary.md](../dictionary.md)
- Reconciliation, reconciliation break — see [../dictionary.md](../dictionary.md)
- Idempotent — see [../dictionary.md](../dictionary.md)

## Going deeper

- [./L04-positions-lots-cost-basis.md](./L04-positions-lots-cost-basis.md) — the lot-level cost basis that book value is built from
- [./L05-trade-lifecycle-settlement.md](./L05-trade-lifecycle-settlement.md) — trade date vs. settlement date, and the append-only ledger this lesson's postings feed from
- [./L07-performance-and-reporting.md](./L07-performance-and-reporting.md) — how the NAV and valuation results computed here become the single number every client-facing surface reports
- [./L08-fees-billing-revenue.md](./L08-fees-billing-revenue.md) — how billing depends on the nightly cycle's valuation being correct and on time
- [./L09-data-flows-and-vendors.md](./L09-data-flows-and-vendors.md) — the custodian file this lesson's reconciliation stage checks against
- [./L10-engineering-judgment.md](./L10-engineering-judgment.md) — the full break lifecycle (detect, categorize, assign, investigate, resolve, close) that a reconciliation gate feeds into
- [../../floating-point/_index.md](../../floating-point/_index.md) — why every monetary and quantity field in this lesson's schema must be decimal, not float
- [../../background-jobs/_index.md](../../background-jobs/_index.md) — general patterns for ordered, idempotent, rerunnable batch pipelines
- [../../data-modeling/_index.md](../../data-modeling/_index.md) — snapshot-vs-current-state modeling, applied here to the `Position` table
