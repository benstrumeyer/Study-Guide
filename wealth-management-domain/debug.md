---
title: "Debugging Wealth Management Systems: The Break-Resolution Playbook"
---

# Debugging Wealth Management Systems: The Break-Resolution Playbook

In most domains, "debugging" means a stack trace or a failing test. In wealth management, it usually means something quieter and more consequential: **two systems that are each running correctly, according to their own logic, disagree about a number that is going on a client's statement tomorrow morning.** Nothing threw an exception. Nothing crashed. The custodian's file says 1,200 shares. Your accounting engine says 1,150. Both pipelines ran green.

This is the file for that job. It assumes you already know the shape of the data (see [`concepts.md`](./concepts.md) and the lesson spine, especially [`L06-portfolio-accounting.md`](./lessons/L06-portfolio-accounting.md) and [`L09-data-flows-and-vendors.md`](./lessons/L09-data-flows-and-vendors.md)) and now needs to know: when a break lands in the morning queue, what do you actually do?

Everything below is illustrative. No specific vendor file layout, rule citation, or retention period is asserted as current fact — where a real number matters, verify it against your firm's own source of truth before you rely on it.

---

## Failure taxonomy — the classes of break

Each entry gives the **signature** — the pattern you'd actually see in a report or a query result — so you can pattern-match a real break against this list in the first sixty seconds.

**Position quantity break**
Signature: `SUM(quantity)` for an account+security differs between your book of record and the custodian file, and the difference is a round or near-round number of shares (not a fraction, not a price-shaped number). Often traces to a missed or duplicated transaction, a corporate action ratio applied on one side only, or a transfer-in/transfer-out that posted on one side and not the other.

**Market value break — price vs. quantity vs. both**
Signature: quantities match exactly, but `quantity × price` doesn't. Isolate immediately: if quantity matches and value doesn't, it's a **price** problem (stale price, wrong price source, wrong as-of date). If quantity doesn't match, the value break is downstream noise — fix the quantity break first, don't chase the value number.

**Cash break**
Signature: ending cash balance differs; the diagnostic move is a roll-forward: `opening + inflows − outflows = closing`. Almost always one specific transaction category (dividend, fee, trade settlement) that's missing, duplicated, or dated wrong on one side.

**Missing transaction**
Signature: a transaction exists on the custodian file or in the trading system but never landed in the accounting ledger. Silent until the position or cash break surfaces days later. Usually an ingestion failure that didn't hard-fail (see [`L09-data-flows-and-vendors.md`](./lessons/L09-data-flows-and-vendors.md) on why parsing should hard-fail rather than coerce).

**Duplicate transaction**
Signature: the same trade posted twice — a file re-sent after a retry, an idempotency key that wasn't enforced, or a manual correction that stacked on top of an automated re-feed instead of replacing it. Position and cash breaks in the same direction, same magnitude, same day.

**An as-of/backdated trade that silently rewrote history**
Signature: numbers you reconciled clean yesterday are wrong *today* for a **prior** business date, and nobody touched the code. Someone books a trade with an effective/trade date in the past. Every report and reconciliation for every date since then is now stale unless it's recomputed. This is the break that makes engineers doubt their own memory — "I *know* this reconciled." It did. Then the past changed.

**Corporate action not applied, or applied twice**
Signature: a split-adjusted or merger-adjusted position is off by a clean ratio (2:1, 3:2, a merger exchange ratio) on one side, or a dividend/split effect shows up twice, once from an automated feed and once from a manual entry.

**Cost basis mismatch**
Signature: quantities and market values agree, but unrealized gain/loss doesn't. Traces to lot relief method disagreement (see [`L04-positions-lots-cost-basis.md`](./lessons/L04-positions-lots-cost-basis.md)) — one system relieved FIFO, the other used specific ID or average cost, or a wash-sale adjustment was applied on one side and not the other.

**Accrual timing difference**
Signature: income or expense line differs by exactly one day's accrual, or by an amount that's a clean per-diem fraction of a known coupon/dividend. Cash-basis vs. accrual-basis reporting disagreeing, correctly, about a real timing distinction — often a false trail, not a bug (see below).

**FX or rounding difference**
Signature: differences are consistently small (fractions of a cent to a few cents) and don't grow with position size in a way that matches a real economic event. Look for float arithmetic, mismatched rounding rules (round-half-up vs. banker's rounding), or an FX rate captured at a different snapshot time on each side.

**A file that did not arrive**
Signature: yesterday's numbers are stale — today's report looks exactly like yesterday's for a given account or the whole custodian relationship. Not a calculation bug at all; it's an operational failure in the ingestion pipeline.

**A file that arrived twice**
Signature: looks identical to duplicate transaction, but at the file level — every transaction in the file is duplicated, control totals for the day don't match, or a whole day's file was replayed by an SFTP retry or a manual re-drop.

**Stale price**
Signature: a security's market value didn't move on a day the market clearly did, or a price is present but visibly out of range (a $40 stock priced at $4,000 — a decimal-shift bug in the price feed, not a market event).

**Trade-date vs. settlement-date basis mismatch between two reports**
Signature: a specific transaction is "in" one report and "out" of the other, and the gap is exactly the settlement window (T+1). Almost always not a bug — see [False trails](#false-trails-the-single-most-common-wasted-day-in-the-domain) below.

**What this means for the batch:** every one of these signatures is detectable mechanically — a quantity difference, a value difference, a clean ratio, a one-day timing gap. That's the whole argument for reconciliation as an automated gate rather than a human eyeballing a report: the signatures are regular enough to alert on, categorize, and even auto-triage before a person ever sees them.

---

## Triage sequence

When a break lands in the morning queue, work it in this order — don't skip to "fix the number."

1. **Is this a real break, or a timing/basis difference?** This is the single most important question you'll ask all day. Before touching data: what basis is each report on (trade date vs. settlement date, cash vs. accrual, pending vs. posted)? If the two sides are answering different questions honestly, there is no bug — see [False trails](#false-trails-the-single-most-common-wasted-day-in-the-domain).
2. **Confirm both inputs actually ran.** Did the custodian file arrive, in full, with control totals matching? Did the overnight batch complete all its stages for this business date without error? A break downstream of a partial run isn't a data bug, it's an incomplete run — reprocess before you diagnose.
3. **Classify by taxonomy.** Match the signature (quantity vs. value vs. cash; clean ratio vs. arbitrary amount; single transaction vs. whole-file) against the list above. This tells you *where* to look before you look anywhere.
4. **Localize.** Narrow from "this account has a break" to "this account, this security, this transaction, this date" (next section).
5. **Determine root cause and categorize it** (missing txn, duplicate, timing, corporate action, price, FX/rounding, other) — this categorization is what feeds the audit trail and the break-lifecycle metrics your ops team tracks.
6. **Fix at the source, never by editing the output.** If the ledger is wrong, post a correcting entry with its own audit trail; don't `UPDATE` a balance. If the custodian's file was wrong, that's an escalation (see [When it is not yours](#when-it-is-not-yours)), not a local patch.
7. **Re-run reconciliation to confirm the break is actually closed** — not "the number I was staring at now matches," the *whole* comparison for that account/date.

**What this means for the schema:** step 1 is only answerable quickly if every table and every report *declares its basis* — a `basis` or `date_type` column, not tribal knowledge in someone's head about what a given report "always does."

---

## Localization and bisection

The standard move is: **compare source to target at three granularities**, narrowing each time.

1. **By account.** Run the position/value reconciliation account-by-account for the business date. Which accounts break? If it's one account, look for something specific to that account (a manual trade, a registration change, an account-level fee). If it's every account at one custodian, look upstream — a file problem, a corporate action affecting a widely-held security, a batch stage that failed for that custodian's load.
2. **By security.** Within a broken account, which security? If it's one CUSIP across many accounts, strongly suspect a corporate action, a price feed problem, or an identifier cross-reference issue (see [`L03-securities-and-identifiers.md`](./lessons/L03-securities-and-identifiers.md)) — the wrong instrument is being priced or matched.
3. **By transaction type and date.** Within a broken account+security, which transactions posted, on which date, trade date or settle date? Walk the transaction history day by day until the point where source and target diverge — that's your root-cause date.

This is bisection in the same spirit as a binary search over commits: each step should roughly halve the search space, not just add more query output to stare at.

**What this means for the schema:** localization only works fast if positions, transactions, and lots all carry the keys you need to slice by — `account_id`, `security_id` (via a stable internal ID, not a raw ticker), `business_date`, `trade_date`, `settlement_date`, and a `source_system` tag. If any of those is missing or inconsistent, bisection turns into an afternoon of manual cross-referencing.

---

## The reconciliation queries

All illustrative T-SQL. Real schemas vary; the shapes are the point.

**Position quantity by account/security**

```sql
-- ILLUSTRATIVE: compare book-of-record positions to custodian file positions
SELECT
    b.account_id,
    b.security_id,
    b.quantity  AS book_qty,
    c.quantity  AS custodian_qty,
    b.quantity - c.quantity AS qty_break
FROM   book_of_record_position AS b
FULL OUTER JOIN custodian_position_file AS c
       ON b.account_id = c.account_id
      AND b.security_id = c.security_id
      AND b.business_date = c.business_date
WHERE  b.business_date = @asOfDate
  AND  ISNULL(b.quantity, 0) <> ISNULL(c.quantity, 0);
```

Note the `FULL OUTER JOIN`: a row that's `NULL` on one side isn't a quantity mismatch, it's a **missing position entirely** — that's a different root cause and should be triaged separately from a quantity that's merely wrong.

**Market value with tolerance**

```sql
-- ILLUSTRATIVE: flag value breaks beyond a configured tolerance, not zero
SELECT
    b.account_id,
    b.security_id,
    b.market_value  AS book_mv,
    c.market_value  AS custodian_mv,
    ABS(b.market_value - c.market_value) AS mv_break
FROM   book_of_record_position AS b
JOIN   custodian_position_file  AS c
       ON b.account_id = c.account_id
      AND b.security_id = c.security_id
      AND b.business_date = c.business_date
WHERE  b.business_date = @asOfDate
  AND  ABS(b.market_value - c.market_value) > @toleranceAmount;  -- e.g. 0.01 per share-equivalent, firm-configured
```

Tolerances are a deliberate, audited configuration choice, not an ad-hoc "close enough" — see [`L10-engineering-judgment.md`](./lessons/L10-engineering-judgment.md).

**Cash balance roll-forward**

```sql
-- ILLUSTRATIVE: does opening + activity = closing, independent of the custodian file?
SELECT
    account_id,
    opening_balance
      + SUM(CASE WHEN txn_type IN ('DIVIDEND','INTEREST','DEPOSIT') THEN amount ELSE 0 END)
      - SUM(CASE WHEN txn_type IN ('FEE','WITHDRAWAL','TRADE_SETTLE_DEBIT') THEN amount ELSE 0 END)
      AS computed_closing,
    closing_balance AS reported_closing
FROM   cash_activity
WHERE  business_date = @asOfDate
GROUP BY account_id, opening_balance, closing_balance
HAVING opening_balance
       + SUM(CASE WHEN txn_type IN ('DIVIDEND','INTEREST','DEPOSIT') THEN amount ELSE 0 END)
       - SUM(CASE WHEN txn_type IN ('FEE','WITHDRAWAL','TRADE_SETTLE_DEBIT') THEN amount ELSE 0 END)
       <> closing_balance;
```

**Transaction count and sum by day (file-level control check)**

```sql
-- ILLUSTRATIVE: does what you ingested match the file's own control totals?
SELECT
    business_date,
    COUNT(*)      AS txn_count,
    SUM(amount)   AS txn_sum
FROM   ingested_transactions
WHERE  source_file_id = @fileId
GROUP BY business_date;
-- Compare against the trailer record's declared count/sum for that file.
-- A mismatch here means the FILE is suspect before you've looked at a single business rule.
```

**What this means for the batch:** these four comparisons — position, value, cash, and file-level control totals — are the reconciliation gate described in [`L06-portfolio-accounting.md`](./lessons/L06-portfolio-accounting.md). They should run automatically, every business date, before anything downstream (statements, billing) is allowed to proceed. Debugging a break by hand is what happens when the gate didn't run, or ran and was ignored.

---

## The hard ones

These are the breaks that eat days, because the signature looks like something simpler than it is.

**A rounding difference that compounds over a month.** A half-cent difference per transaction is invisible on day one. By day twenty it's a dollar, and by month-end it's a client-visible discrepancy on a statement. The fix is never "round the final number" — it's finding which system rounds at a different point in the calculation (per-share vs. per-transaction vs. per-day) and aligning the rounding *rule*, not just the *output*.

**Average-cost method applied where specific-ID was intended.** Looks exactly like a normal cost-basis mismatch, but the quantities and market values are identical on both sides — only unrealized gain/loss differs, and by an amount that doesn't match any single lot. Root cause is usually a missing or late specific-lot instruction that caused the system (or the broker) to fall back to its default method. See the wash-sale/lot-relief nuances in [`L04-positions-lots-cost-basis.md`](./lessons/L04-positions-lots-cost-basis.md).

**A corporate action processed by the custodian on a different day than by the accounting system.** For one or two days, the position or basis is *correct on both sides but for different dates* — this self-heals the day both systems catch up, which is exactly why it's dangerous: if you "fix" it on day one, you'll create a new break on day two when the other side catches up and now overshoots.

**A decimal/float precision bug in a quantity field.** Shows up as a market value break that's tiny, doesn't match any FX or rounding pattern, and reproduces consistently for one specific instrument (often a fractional-share ETF position or a bond quoted in 32nds). The actual bug is almost always a `float`/`double` column or variable somewhere in the chain instead of a fixed-precision decimal type. See [`../floating-point/_index.md`](../floating-point/_index.md) — this is the canonical case for why money and quantity fields cannot be binary floating point.

**A time-zone bug that dates a trade to the wrong business day.** A trade executed at 11:58 PM Eastern gets stamped with a UTC date that's already tomorrow, or a batch process running in UTC treats a 6:00 PM trade as belonging to the next business date. The signature is a transaction that's "off by one day" everywhere it appears — position, cash, and any performance calculation that spans the boundary. Every trade date and business date field needs an explicit, consistently-applied time zone and market-close convention, not "whatever the server's clock says."

**A reversal-and-rebook that double-counts.** The correct pattern for fixing a bad trade is: reverse the original (a real, dated, auditable entry) and re-post the correct version — never overwrite (see [`L05-trade-lifecycle-settlement.md`](./lessons/L05-trade-lifecycle-settlement.md)). The bug version: someone reverses the trade but the re-post either duplicates the reversal or re-uses the original's identifiers such that a downstream aggregation counts both the reversal and the original as live. Signature: a position or cash break that's exactly 2x a known transaction amount.

**What this means for the schema:** almost every hard one above is preventable by three schema disciplines: decimal types for anything money- or quantity-shaped, an explicit, stored time zone and business-date convention (never inferred from server clock), and append-only transaction history where corrections are new rows, never in-place edits.

---

## False trails: the single most common wasted day in the domain

Before you spend an hour convinced something is broken, check whether it's actually one of these — all legitimate, all correct, all look exactly like bugs to someone who doesn't know to check first:

- **Trade date vs. settlement date.** A trade executed today won't appear in a settlement-date cash balance until T+1. Two reports on different bases will legitimately disagree for that window. Always ask "what basis is each report on?" before diagnosing.
- **Cash basis vs. accrual basis.** An accrued-but-unpaid dividend shows up in one report and not the other, correctly, because they're answering different questions about the same event.
- **Pending vs. posted.** A transaction that's been submitted but not yet confirmed/settled will appear in a "pending activity" view and not in the confirmed ledger — that's the system working, not failing.
- **Different as-of times on the same nominal date.** A price or FX rate snapshotted at market close on one system and at a batch-run time a few hours later on another can differ slightly for a genuinely volatile instrument, with no bug involved.

The discipline that prevents wasted days: **before opening a single query, write down what basis each side of the comparison is on.** If they're different and the difference matches the expected gap (one settlement cycle, one accrual period), close the ticket as "not a break" with that explanation in the audit trail — that's a legitimate, documented resolution, not giving up.

**What this means for the schema:** this entire class of false trail only exists because a `basis` (trade/settle, cash/accrual, pending/posted) wasn't captured explicitly and consistently on every report and every balance. Make the basis a first-class, queryable column, not a fact buried in a report's title or a wiki page.

---

## Money precision

A "rounding difference" is not a cosmetic issue in this domain — it is a real, auditable reconciliation break, because someone's statement and someone's bill are computed from these numbers. A few concrete rules:

- **Decimal, never binary float**, for any money or quantity field, all the way through the pipeline — not just at the final display layer. A value that's exact in the database but gets cast to `double` in a service layer for "just a calculation" can reintroduce the exact bug a decimal column was chosen to prevent.
- **Share quantities need fractional precision**, not just money. Fractional-share investing and mutual fund quantities routinely carry several decimal places; truncating or rounding a quantity prematurely creates a position break that looks like a missing-transaction bug.
- **Rounding rules must be explicit and consistent** across every system that touches the number — round-half-up vs. banker's rounding vs. truncation are all defensible choices, but only one of them can be "the" rule for a given calculation, and every downstream system must apply the same one.
- **A half-cent is a real problem** because it compounds: across thousands of accounts, over a month of daily compounding, an "invisible" per-transaction rounding choice becomes a client-visible, auditable discrepancy — see [The hard ones](#the-hard-ones) above.

See [`../floating-point/_index.md`](../floating-point/_index.md) for the general engineering treatment of why floating point is unsafe for money, and treat every occurrence of a `float`/`double` in a money or quantity path in this domain as a defect until proven otherwise.

---

## Working the break with operations

The person who reports a break is usually a portfolio operations analyst, not another engineer. What makes you useful to them:

- **Bring the basis question, not just the number.** "Is this trade-date or settlement-date on both sides?" is often the single question that resolves the ticket in five minutes instead of an afternoon.
- **Ask for, or independently pull, both sides of the comparison** — don't take one system's number as ground truth. The whole point of reconciliation is that neither side is presumed correct until proven so.
- **Close a break with an audit trail, not a silent `UPDATE`.** A proper close records: what the break was, which system was wrong, the root cause category (missing txn, duplicate, timing, corporate action, price, FX/rounding, other), who investigated, and the corrective entry (if any) with its own timestamp and reference back to the break. This is what an examiner or an auditor will ask to see six months later — not the corrected number, the *trail* that shows how it got corrected.
- **Distinguish "fixed" from "explained."** A false trail (see above) is legitimately closed by documenting the basis difference — you don't need to change any data to close that ticket correctly.
- **Give a plain-English one-line summary** the analyst can put in their own break log: "Missing dividend transaction for account X, security Y, posted late by the custodian; booked and reconciled clean for [date]." They will thank you for this far more than for the query that found it.

**What this means for the batch:** the break lifecycle itself — detect, categorize, assign, investigate, resolve with documented cause, close — should be a modeled process with its own status field and history, not a Slack thread. See [`L10-engineering-judgment.md`](./lessons/L10-engineering-judgment.md) for the full lifecycle treatment.

---

## When it is not yours

Some breaks are correctly diagnosed as *not your system's bug* — the custodian's file, or a vendor's feed, is wrong. Escalating well matters as much as diagnosing well.

- **Confirm it's genuinely external first.** Re-check your own ingestion, parsing, and posting logic before escalating — a parsing bug that silently coerces a bad value looks identical to "the custodian sent bad data" until you've ruled your own code out.
- **What the custodian or vendor will ask for**, typically: the exact file (name, date, control totals), the exact account and security identifiers involved, the specific field and expected-vs-actual values, and the business date in question. Have this assembled before you call, not while you're on the call.
- **Expect a slower timeline.** External corrections often require the vendor to re-issue a corrected file or post an adjusting entry on their side, which then has to flow back through your own ingestion and reconciliation again — don't promise operations a same-day fix for a break that isn't yours to fix.
- **Track it as an open break, not a closed one, until the correction actually lands and reconciles clean.** "The custodian confirmed it's their error" is progress, not closure.

**What this means for the batch:** ingestion for external breaks should support a documented "known discrepancy, pending vendor correction" state that suppresses re-alerting on the same break every night without hiding it from the audit trail — the alternative is either alert fatigue (the same break pages someone every night for a week) or a suppressed break silently going unnoticed once someone mutes it.

---

## See also

- [`concepts.md`](./concepts.md) — the vocabulary underlying every break signature above
- [`dictionary.md`](./dictionary.md) — quick term lookup
- [`L04-positions-lots-cost-basis.md`](./lessons/L04-positions-lots-cost-basis.md) — lot relief methods and cost basis, the root of most basis mismatches
- [`L05-trade-lifecycle-settlement.md`](./lessons/L05-trade-lifecycle-settlement.md) — trade date vs. settlement date, reversal-and-rebook
- [`L06-portfolio-accounting.md`](./lessons/L06-portfolio-accounting.md) — the overnight cycle and reconciliation as a gate
- [`L09-data-flows-and-vendors.md`](./lessons/L09-data-flows-and-vendors.md) — custodian files, control totals, defensive parsing
- [`L10-engineering-judgment.md`](./lessons/L10-engineering-judgment.md) — the break lifecycle and reconciliation as the core discipline
- [`../floating-point/_index.md`](../floating-point/_index.md) — why money and quantity fields must be decimal, never binary float
- [`../time-clocks-timezones/_index.md`](../time-clocks-timezones/_index.md) — the general treatment of time-zone and business-date bugs
- [`../data-engineering-warehousing/_index.md`](../data-engineering-warehousing/_index.md) — file ingestion, control totals, and defensive parsing patterns in general
