# Positions, Lots, and Cost Basis: Quantity Is the Easy Part

> A position tells you how many shares an account holds today; a tax lot tells you the honest, granular story of how each individual batch of those shares got there — and that story is what the IRS, the client's accountant, and your reconciliation job all actually care about.

**Tier:** Intermediate
**Lesson handle:** model it correctly.

## TL;DR

- A **position** is a summary snapshot (account + security + as-of date → quantity, market value). A **holding** in reports is usually that same snapshot enriched for display. Neither one, alone, tells you what the shares cost or when they were bought.
- Underneath every position sits one or more **tax lots** — append-only records of "this many shares, acquired on this date, at this cost, from this transaction." The position's quantity is just the sum of its open lots' quantities.
- When shares are sold, the system must decide *which lots* get relieved: **FIFO**, **LIFO**, **specific identification**, or **average cost** (funds only). If no instruction arrives in time, the broker applies a **default method**, commonly FIFO.
- **Covered securities** (acquired after the cost-basis reporting phase-in, generally after 2011) must have basis reported to the IRS and the client on **Form 1099-B**. **Non-covered securities** don't require broker-reported basis — the burden shifts to the client. Either way, unknown basis must **never silently default to zero**: that manufactures a fictitious gain.
- The **wash sale rule** disallows a tax loss when a "substantially identical" security is bought within 30 days before or after a loss sale — but brokers are only obligated to track this **within the same account, for identical CUSIPs**. Cross-account and cross-security wash sales are the client's own problem, not the system's.
- Lots need full **provenance**: which transaction created them, and which corporate action, wash-sale adjustment, or transfer touched them since. Never overwrite a lot's history — append the adjustment as a new record that references what it modified.
- Quantities and cost basis must be stored in **decimal**, not float, and must accommodate fractional shares (some platforms support hundredths or even further right of the decimal for DRIP and fractional-share investing).

## Intuition

Imagine you have a big pickle jar labeled "Acme Corp shares." Every time you buy shares, you don't just dump them into the jar and lose track — you drop in a little bag with a label: *50 shares, bought March 3rd, $42.10 each.* Buy more later, drop in another bag: *30 shares, bought June 14th, $51.00 each.*

The **jar** — how many pickles total, what they're worth today — is the position. Anyone glancing at the jar just sees "80 pickles, worth $X." That's the fast, useful summary, and it's what most reports and most trading decisions need.

But the **bags** are where the real information lives. When you finally sell 40 pickles, someone has to decide *which bags* those 40 come out of, because the March bag and the June bag have different costs, and the difference between what you paid and what you sold for is what determines the tax bill. Grab from the March bag (bought lower) and you realize a bigger gain than if you grab from the June bag (bought higher, closer to today's price). Grab from whichever bag was designated in advance ("specific identification") and you get exactly the outcome the client's accountant planned for.

This is the whole lesson in miniature: **the jar is the position, the bags are the tax lots, and "which bag do we grab from" is lot relief.** Nothing about wealth management engineering is more common, more granular, or more silently important than getting the bags right — because the jar's total is trivial arithmetic, but every bag has its own life story (bought when, from what transaction, adjusted by what corporate action), and losing that story is how firms end up issuing tax documents to clients that are just wrong.

## What's actually happening

### Position vs. holding: two views of the same pile

A **position** is the accounting system's core summary record: for a given account, a given security, and a given business date, how many units are held and what they're worth. It's a derived, point-in-time fact — recomputed (or rolled forward) every night as part of the overnight batch (see [L06](./L06-portfolio-accounting.md)).

A **holding**, in most platforms, is the same underlying fact shaped for presentation — enriched with things like sector, asset class, or account-level allocation percentage, and often what a reporting or CRM system reads rather than what the accounting engine writes. The distinction matters less for the math and more for the architecture question you should always be asking: *which table is the book of record, and which tables are read-only derivatives of it?* (This is the same "book of record" question from [L01](./L01-industry-map.md), now applied one level down, at the position rather than the platform.)

Neither the position nor the holding record, by itself, answers "what did we pay for these shares?" For that you have to go one layer deeper.

### Tax lots: the layer beneath the position

A **tax lot** is the atomic unit of ownership history: a specific quantity of a specific security, acquired at a specific time, at a specific cost, through a specific transaction. A position's quantity is the sum of the open (unsold) lots for that account/security. A position's cost basis, if you report one, is the sum of those lots' costs.

Lots are created by:
- A **buy transaction** (the ordinary case — one buy, one new lot).
- A **transfer-in** from another custodian or account (the lot's cost basis and acquisition date are supposed to travel with the transfer, but "supposed to" is doing a lot of work here — this is a classic source of the "unknown basis" problem below).
- A **corporate action** that creates new shares from old ones — a stock split adjusts existing lots' quantity and per-share cost; a spin-off creates a *new* lot in the spun-off security, with cost basis allocated out of the parent lot according to an IRS-published allocation ratio (see [L03](./L03-securities-and-identifiers.md) for the corporate-action taxonomy).
- A **wash sale adjustment** (below), which doesn't create a lot from nothing but bumps the cost basis of a *replacement* lot upward by the amount of a disallowed loss.

Lots are closed (fully or partially) by a **sell transaction**, which requires the system to pick which lot(s) to relieve.

### Lot relief methods

When an account sells some but not all of its shares in a security, the system must choose which lots to draw down. The common methods:

- **FIFO (first-in, first-out)** — sell the oldest lots first. This is the most common **default** method when no other instruction is on file, and unknown-acquisition-date shares are typically treated as sold first under this default.
- **LIFO (last-in, first-out)** — sell the newest lots first. Some brokers support it as an election.
- **Specific identification ("Spec ID")** — the client or advisor explicitly designates which lot(s) to sell, usually to manage the tax outcome (e.g., harvesting a loss from a specific high-cost lot). This requires the instruction to arrive *before or at* the time of the trade — a late instruction can't retroactively change which lot was already relieved.
- **Average cost** — used for mutual funds (and some DRIP programs): instead of tracking each lot's cost individually for sale purposes, the system computes a single average cost per share across all open lots and relieves at that average. Note this is a *reporting/relief* simplification — the underlying lots with their individual acquisition dates may still exist for holding-period (short-term vs. long-term) purposes.

**The engineering point:** lot relief is not a UI nicety, it's a deterministic function applied at the moment of trade settlement, and it must be auditable after the fact — given a sell transaction, you must be able to reproduce exactly which lot(s) it drew from and why. If the relief method changes (client submits a late Spec ID instruction, or the account's default method changes), that's a new event with its own timestamp, not a retroactive rewrite of last month's tax lot report.

### Covered vs. non-covered securities, and the sin of basis-equals-zero

The IRS's broker cost-basis reporting rules split securities into two buckets, generally by *when* they were acquired relative to the applicable phase-in:

- **Covered securities** — the broker is required to track and report cost basis to both the IRS and the client, on **Form 1099-B**, when the position is sold.
- **Non-covered securities** — the broker has no obligation to report basis. The taxpayer (client) is on the hook for knowing and reporting their own cost basis.

The critical engineering rule that falls out of this: **when a system does not know a lot's cost basis, it must record that basis as unknown — never as zero.** Zero is not "no data," zero is an affirmative (and almost always false) claim that the shares were acquired for free, which manufactures a fictitious 100%-of-proceeds capital gain the moment they're sold. This is the single most consequential-if-you-get-it-wrong fact in this lesson, and it recurs constantly in the real-world scenario that creates unknown basis: an **account transfer** where the receiving custodian's data feed doesn't carry (or doesn't successfully carry) the original acquisition date and cost from the sending custodian. Your system needs an explicit "basis not available" state, distinguishable from a real zero-cost lot (which can genuinely happen, e.g., certain gifted or demutualization shares), and it needs a 1099-B field that reflects "basis not reported" rather than fabricating a number.

### The wash sale rule — and its real, narrower scope

The **wash sale rule** disallows a taxpayer from claiming a tax loss on a sale if they buy a "substantially identical" security within 30 days before or after the loss sale. Instead of vanishing, the disallowed loss gets added to the cost basis of the replacement shares (and the holding period can carry over too) — the loss isn't destroyed, it's deferred and folded into the new lot's cost.

The verified, and frequently misunderstood, nuance: **brokers are only required to track and adjust wash sales within the same account, for identical CUSIPs.** They do not — and are not required to — track:
- Wash sales that span **different accounts** at the same firm (e.g., a loss sold in a taxable account, replaced 10 days later in an IRA at the same household).
- Wash sales across **"substantially identical" but not identical securities** (e.g., a mutual fund and the ETF that tracks the same index — that's a substantially-identical judgment call the IRS makes, not a CUSIP match a broker's system can automate).

This means your system's wash-sale detection logic has a clean, narrow, and fully automatable scope (same account, same CUSIP, 30-day window), and an equally clean **non-scope** that must not be silently assumed away: the client's own tax preparer is responsible for catching the cross-account and substantially-identical cases. If a requirements conversation asks you to "handle wash sales," the very next question is "within the account/CUSIP scope the broker is responsible for, or the broader scope only the client's accountant can see?" — because building the broader case is a materially different (and much fuzzier) product.

### Provenance: why lots are append-only

Every lot-affecting event — the original purchase, a corporate-action adjustment, a wash-sale cost bump, a partial-lot sale — should be its own row, referencing what created it and what it modified, never an in-place edit to an existing lot's fields. This is the same append-only, reverse-and-repost discipline covered in depth for transactions generally in [L05](./L05-trade-lifecycle-settlement.md); tax lots are simply the place where that discipline matters most, because a tax lot's history *is* its legal justification for a number that ends up on a government form.

Concretely: if a stock split changes a lot's quantity and per-share cost, don't UPDATE the lot row — write a new lot-adjustment record that references the original lot and the corporate action that caused it, and derive the lot's *current* state by folding the adjustment onto the original. If an auditor (or the client's accountant, or the IRS) asks "why does this lot show a cost basis of $51.00 instead of the $42.10 I paid," the answer needs to be a traceable chain of records, not a shrug.

### Decimal precision and fractional shares

Share quantities and per-share costs must be stored as **decimal** types, never floating point (see [../../floating-point/_index.md](../../floating-point/_index.md) for why binary floating point silently corrupts values that must be exact). Beyond the ordinary "don't use float for money" rule, this domain has a second wrinkle: **fractional shares**. Dividend reinvestment (DRIP) and fractional-share investing programs routinely produce quantities like `12.734891` shares, not just `12.00`. Your quantity column needs enough decimal precision to hold that (a common practice is 6+ decimal places for quantity, versus 2-4 for currency amounts), and every downstream calculation — market value, cost basis, relief math — has to preserve that precision through to the final rounding step, not truncate early. An early truncation of a fractional-share quantity is exactly the kind of tiny discrepancy that turns into a reconciliation break two systems downstream.

## What this means for the schema

The core relationship: one **Position** (a derived, as-of summary) is backed by many **TaxLot** rows, and each TaxLot's history is built from an append-only chain of **LotEvent** rows.

```mermaid
erDiagram
    ACCOUNT ||--o{ POSITION : "holds (as-of business date)"
    POSITION ||--o{ TAX_LOT : "summarized-from (open lots)"
    TAX_LOT ||--o{ LOT_EVENT : "history built from"
    TRANSACTION ||--o{ LOT_EVENT : "originates"
    CORPORATE_ACTION ||--o{ LOT_EVENT : "adjusts"

    POSITION {
        uuid account_id
        uuid security_id
        date business_date
        decimal quantity
        decimal market_value
    }
    TAX_LOT {
        uuid lot_id
        uuid account_id
        uuid security_id
        date acquisition_date
        decimal original_quantity
        decimal remaining_quantity
        decimal cost_basis_total
        string basis_status "known | unknown | non_covered"
        boolean covered_security
        uuid opening_transaction_id
    }
    LOT_EVENT {
        uuid event_id
        uuid lot_id
        string event_type "open | partial_close | split_adjust | spinoff_alloc | wash_sale_adjust"
        timestamp entered_at
        uuid source_transaction_id
        uuid source_corporate_action_id
        decimal quantity_delta
        decimal cost_basis_delta
        string note
    }
```

A few things worth calling out about this shape:

- **`Position.quantity` is a computed/rolled-forward number**, but its *source of truth* is `SUM(TAX_LOT.remaining_quantity)` for that account/security. If those two numbers ever disagree, that disagreement is itself a reconciliation break worth alerting on — not a value to just silently recompute over.
- **`basis_status` is a first-class field, not an inferred one.** `unknown` must be a distinct, queryable state from a real `0.00` cost basis. Any report or 1099-B generation logic that reads cost basis should have to explicitly handle the `unknown` case (e.g., render "basis not reported" rather than a dollar figure) — make it impossible to accidentally coalesce `unknown` to `0`.
- **`LOT_EVENT` is append-only and typed.** `event_type` tells you *why* the lot changed shape; `source_transaction_id` / `source_corporate_action_id` tell you *what* caused it. A lot's current state (remaining quantity, current cost basis) is a fold over its events, not a mutable field you overwrite.
- **Wash sale adjustments are their own event type**, scoped explicitly to same-account/same-CUSIP matches, which keeps the automatable case cleanly separated in the data model from anything a human tax preparer would have to catch by hand.
- **`covered_security` and `acquisition_date` travel with the lot**, because they're what determines 1099-B reporting obligations and whether a gain is short-term or long-term — both of which are questions asked *per lot*, not per position.

## The workflow (copy this)

When a requirements conversation turns to positions, holdings, or cost basis, ask in this order:

1. **"Is this a position-level or lot-level requirement?"** — Many features (rebalancing, most reporting, most billing) only need position-level quantity and market value. Don't build lot-level plumbing for a feature that never needed it.
2. **"Where does this account's lots come from — organic trading here, or a transfer-in?"** — Transfers are where unknown basis is born. If transfers are in scope, the very next question is what the "unknown basis" state looks like on this platform and whether it already exists.
3. **"What's this account's default lot relief method, and where does a client's Spec ID instruction get captured, and by when relative to trade date?"** — This determines whether relief is a same-day deterministic function or something that can be revised up until a deadline.
4. **"Are we asked to detect wash sales, and if so, within what scope?"** — Confirm it's the same-account/same-CUSIP scope brokers are actually obligated to handle, not an open-ended "catch every wash sale" ask that quietly expands into tax-advice territory.
5. **"How does a corporate action touch existing lots here — do we adjust in place, or append an adjustment event?"** — If the existing system does in-place updates, that's worth flagging as a gap, not silently replicating.
6. **"What precision does quantity need — whole shares only, or fractional (DRIP, fractional investing)?"** — Changes your column types and your rounding rules immediately.

## Produce the artifact

A short, concrete deliverable: a reconciliation query sketch that checks a position's rolled-up quantity against the sum of its open lots — the exact kind of check that should run every night as part of the reconciliation gate (see [L06](./L06-portfolio-accounting.md) and [L10](./L10-engineering-judgment.md)).

```sql
-- Illustrative only: position-vs-lots reconciliation check
-- Flags any account/security where the rolled-up position quantity
-- disagrees with the sum of remaining tax-lot quantity.
SELECT
    p.account_id,
    p.security_id,
    p.business_date,
    p.quantity                       AS position_quantity,
    SUM(l.remaining_quantity)        AS lot_sum_quantity,
    p.quantity - SUM(l.remaining_quantity) AS break_amount
FROM position p
JOIN tax_lot l
    ON l.account_id = p.account_id
   AND l.security_id = p.security_id
   AND l.remaining_quantity > 0
WHERE p.business_date = @business_date
GROUP BY p.account_id, p.security_id, p.business_date, p.quantity
HAVING p.quantity <> SUM(l.remaining_quantity);
```

Alongside it, a one-line glossary entry worth keeping in your own notes for the requirements meeting:

> "Lot relief" = which specific batch of shares we're selling from. "Basis" = what we paid for it. "Covered" = broker must report basis to the IRS. "Wash sale" = a disallowed loss because you rebought fast — and we only catch it if it's the same account, same CUSIP.

## Pitfalls

- **Coalescing unknown cost basis to zero.** The single most damaging default value in this domain — it manufactures phantom gains and produces an incorrect 1099-B.
- **Updating a tax lot's cost or quantity in place** instead of appending an event. This destroys the audit trail an accountant or auditor will eventually ask for.
- **Assuming FIFO is universal.** It's a common default, not a law of nature — the account's actual election (and any late-but-valid Spec ID instruction) has to be respected.
- **Treating wash sale detection as a fully general tax feature.** Building (or worse, silently claiming to build) cross-account or substantially-identical-security detection when the real scope is same-account/same-CUSIP is both extra unbounded work and a misrepresentation of what the system actually catches.
- **Using floating point for quantity or cost basis**, or truncating fractional-share precision early in a calculation chain — both produce small, silent discrepancies that surface downstream as reconciliation breaks nobody can explain.
- **Forgetting that a stock split or spin-off must retroactively touch existing lots**, not just create a new transaction — if the lot model can't represent "this old lot's cost basis was reallocated," the corporate action can't be booked correctly (see [L03](./L03-securities-and-identifiers.md)).
- **Not distinguishing position from holding-for-display.** Treating a report-layer "holding" table as if it were the book of record invites the two to drift silently out of sync.

## Common misconception

> "The broker/system tracks all wash sales for the client automatically, so we don't need to worry about it beyond flagging same-CUSIP trades."

Brokers are only obligated to track wash sales within the same account for identical CUSIPs. Anything broader — different accounts, "substantially identical" but non-identical securities (like an index fund and the ETF tracking the same index) — is outside the broker's automated obligation and falls to the taxpayer's own tax preparer. A system that implies full wash-sale coverage beyond that scope is overpromising.

> "If we don't know the cost basis, zero is a safe placeholder until we get better data."

Zero is never safe here — it's an affirmative false claim that the shares cost nothing, and it flows straight into gain calculations and tax documents. "Unknown" must be its own explicit state.

## Check yourself

<details><summary>1. Why do both a "position" table and a "tax lot" table need to exist — what does one have that the other doesn't?</summary>
The position is a fast, summary snapshot of quantity/value as of a date — good for reports, trading, and most day-to-day needs. It has no memory of individual purchase dates or costs. The tax lot is where acquisition date, cost, and holding-period information live, granular enough to compute gain/loss correctly and support relief-method decisions. Position quantity should equal the sum of open lot quantities, but the lot table carries information the position table structurally cannot.
</details>

<details><summary>2. A client sells 40 shares of a security they've bought in three separate batches over the years, with no specific-lot instruction on file. Which lot(s) get relieved, and why?</summary>
Absent a timely specific-identification instruction, the broker applies its default relief method — commonly FIFO, so the oldest lot(s) get relieved first (and, notably, lots with unknown acquisition dates are typically treated as sold first under this default too).
</details>

<details><summary>3. Why must "unknown cost basis" never be represented as zero?</summary>
A zero cost basis is a specific, affirmative claim that the shares were acquired for free. If the real basis is simply unrecorded (e.g., lost in a custodian transfer), defaulting to zero manufactures a fictitious full-proceeds gain when the shares sell, misreporting to both the client and, for covered securities, the IRS via Form 1099-B. "Unknown" needs to be its own distinguishable status.
</details>

<details><summary>4. What exactly does the wash sale rule require a broker's system to track, and what is explicitly outside that scope?</summary>
Brokers are required to track and adjust wash sales only within the same account and only for identical CUSIPs, within the 30-day-before/after window. Wash sales spanning different accounts (even at the same firm/household) or involving "substantially identical" but non-identical securities are outside the broker's tracking obligation and are the taxpayer's own responsibility.
</details>

<details><summary>5. A stock split occurs on a security an account has held across two lots purchased at different times. How should the system record the effect on those lots?</summary>
As a new lot-event (e.g., a `split_adjust` record) referencing the corporate action and each affected lot, adjusting quantity and per-share cost — not as an in-place edit to the existing lot rows. The lot's current state is derived by folding this event onto its prior history, preserving the append-only audit trail.
</details>

<details><summary>6. Why does share quantity typically need more decimal precision than a currency amount, and what's the risk of truncating it early?</summary>
Dividend reinvestment (DRIP) and fractional-share investing can produce quantities like 12.734891 shares — well beyond the 2 decimal places usually sufficient for currency. Truncating that precision early in a calculation chain (market value, cost basis, lot relief) introduces small errors that compound and typically surface later as an unexplained reconciliation break.
</details>

## Terms used

- Position — see [../dictionary.md](../dictionary.md)
- Holding — see [../dictionary.md](../dictionary.md)
- Tax lot — see [../dictionary.md](../dictionary.md)
- Lot relief method (FIFO / LIFO / Spec ID / average cost) — see [../dictionary.md](../dictionary.md)
- Covered / non-covered security — see [../dictionary.md](../dictionary.md)
- Form 1099-B — see [../dictionary.md](../dictionary.md)
- Wash sale rule — see [../dictionary.md](../dictionary.md)
- Cost basis — see [../dictionary.md](../dictionary.md)
- Corporate action — see [../dictionary.md](../dictionary.md)
- Book of record — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01-industry-map.md](./L01-industry-map.md) — the "which system is the book of record" question this lesson answers at the position level.
- [L03-securities-and-identifiers.md](./L03-securities-and-identifiers.md) — corporate actions in depth, including the retroactive ones that create lot-adjustment events.
- [L05-trade-lifecycle-settlement.md](./L05-trade-lifecycle-settlement.md) — the append-only, reverse-and-repost transaction discipline that tax lots follow at a finer grain.
- [L06-portfolio-accounting.md](./L06-portfolio-accounting.md) — where the position-vs-lots reconciliation check fits into the nightly cycle.
- [L10-engineering-judgment.md](./L10-engineering-judgment.md) — reconciliation as the core discipline this whole lesson is in service of.
- [../../floating-point/_index.md](../../floating-point/_index.md) — why decimal, not float, for every quantity and cost figure in this lesson.
- [../../domain-driven-design/_index.md](../../domain-driven-design/_index.md) — modeling append-only event histories like the lot-event chain here.
