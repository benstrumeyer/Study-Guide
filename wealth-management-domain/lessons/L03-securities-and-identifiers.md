# Securities, Identifiers, and Corporate Actions: What You Are Actually Storing

> A "security" isn't a name and a price — it's a bundle of overlapping, jurisdiction-owned identifiers glued to a row that periodically rewrites its own history.

**Tier:** Novice **Lesson handle:** model it correctly

## TL;DR

- The thing your system calls a "security" is really an **instrument master record** — one row per tradable thing, but that thing can be equity, fixed income, a fund, an option, cash, or an alternative asset, each with different fields that matter.
- There is no single universal ID. **CUSIP** (9-char, US/Canada, proprietary/licensed), **ISIN** (12-char, global, often wraps the CUSIP for US names), **SEDOL** (7-char, London Stock Exchange), **FIGI** (12-char, open standard, free), and **ticker** (exchange-assigned, reused over time and across venues) all coexist and none of them is "the" identifier.
- Because identifiers get reassigned, retired, and reused, you need an **effective-dated cross-reference table** keyed by identifier type + value + date range — not a single ID column on the security row.
- **Corporate actions** — splits, mergers, spin-offs, dividends, tender offers — aren't just "new data arriving." Some of them (splits, restatements) **retroactively rewrite** share counts and cost basis on positions you already reported last quarter.
- Corporate actions come in three flavors: **mandatory** (no client choice), **voluntary** (client must elect), and **mandatory-with-choice** (something happens regardless, client picks the form). Each has a different data shape and a different failure mode.
- Get the instrument identity model wrong and every downstream system — positions, performance, billing, statements — inherits the confusion silently, because nothing throws an error when two rows both think they're "AAPL."

## Intuition

Imagine a library that receives the same book from five different publishers, each stamping it with its own catalog number, none of which agree, and none of which is printed on the cover. The Library of Congress has one number. The publisher's ISBN is another. The used bookstore down the street has its own sticker. And every few years, the publisher issues a "revised edition" that quietly changes page numbers in every book already sold — including the copies sitting on your shelf. If your card catalog only has room for one identifier per book, and you picked the used bookstore's sticker because it was convenient, you have already lost.

That's a security. It isn't a string like "AAPL" — that's just the exchange's parking-lot ticket, reused for a different car whenever the old one drives away (tickers get recycled after delistings, and reused across different companies over the decades). The security has a legal, regulatory identity that several different institutions each independently register and license out, and it has a life story — splits, mergers, name changes, spin-offs — that periodically requires everyone holding the old story to rewrite it to match the new one, retroactively, because performance and cost-basis reporting have to stay internally consistent across the change.

Engineers coming from e-commerce or SaaS backgrounds have an instinct that says "give each entity one durable primary key and move on." That instinct is exactly backwards here. The identifier *is* the volatile part. The security's economic identity survives; its labels do not.

## What's actually happening

### Instrument types: not all rows are the same shape

The instrument master has to cover several fundamentally different kinds of things, and pretending they're all "a security with a price" is where a lot of schemas go wrong:

- **Equity** — common/preferred stock. Has shares outstanding, a listing exchange, dividend history.
- **Fixed income** — bonds, notes. Has a coupon rate, maturity date, accrual convention, credit rating, and a face-value-vs-market-price distinction that equities don't have.
- **Mutual fund** — priced once a day at NAV (net asset value), not continuously. No intraday price exists — a request for "current price" mid-afternoon is a category error for a mutual fund.
- **ETF** — trades intraday like an equity but wraps a fund-like basket underneath. Behaves like equity operationally, reports like a fund conceptually.
- **Option** — a contract, not an ownership stake. Has a strike, an expiration, an underlying instrument reference, and expires into either cash or delivery of the underlying — an event your model needs to represent as a lifecycle-ending corporate-action-like event even though no issuer initiated it.
- **Cash** — yes, cash is a "position" in this domain, usually modeled as a pseudo-instrument (e.g., "USD cash") so the position and valuation tables don't need a special case.
- **Alternatives** — private equity, hedge fund interests, direct real estate. Often no public identifier at all, priced infrequently (monthly/quarterly) by the manager rather than a market, and the biggest source of "we don't actually have a real-time price for this" conversations.

**What this means for the schema:** a single `Instrument` table with a shared identity/reference-data spine (identifiers, name, asset class, currency) plus asset-class-specific extension tables (`FixedIncomeDetail`, `OptionDetail`, `FundDetail`) beats one flat table with forty nullable columns, because it makes "does this instrument have a maturity date" a schema-level question instead of a null-check convention that new engineers will get wrong.

### The identifier landscape

Four identifiers show up constantly, and they are governed by different organizations with different economics:

| Identifier | Length | Scope | Issued by | Licensing |
|---|---|---|---|---|
| CUSIP | 9 chars | US & Canada | CUSIP Global Services (operated by FactSet, under agreement with the American Bankers Association) | Proprietary — redistribution generally requires a license |
| ISIN | 12 chars | Global | National numbering agencies (for US securities, typically wraps the CUSIP inside the 12 characters) | Varies by jurisdiction, generally licensed |
| SEDOL | 7 chars | UK/Ireland (and other markets) | London Stock Exchange | Licensed |
| FIGI | 12 chars | Global, open standard | Object Management Group (governance); Bloomberg operates OpenFIGI as founding sponsor | **Open — free to use and redistribute** |
| Ticker | 1-5 chars typically | Exchange-local | The listing exchange | Not an identifier standard at all — just a trading convenience |

The one clean, verifiable, engineering-relevant contrast here: **FIGI is free and open; CUSIP, ISIN, and SEDOL are proprietary and licensed.** If you're scoping a new integration and someone floats "let's just use CUSIP as our internal key," the licensing question belongs in that same meeting — redistributing CUSIP data (e.g., in an API response to a third party) can require a license from CUSIP Global Services. That's a legal/commercial conversation, not just a technical one, and it's a real reason some platforms lean on FIGI internally even when CUSIP is what the custodian file uses on the wire.

The ticker deserves its own callout because it's the one every engineer instinctively reaches for, and it's the least trustworthy of the five. Tickers are assigned per-exchange, get reused after a delisting, and the same ticker can mean two totally unrelated companies on two different exchanges, or the same company at two different points in time. "Look it up by ticker" is a demo-quality shortcut, not a production identity strategy.

**What this means for the schema:** never pick a favorite. You need to store all of them, know which system of record issued each one, and know it's normal for two of them to legitimately point at the same instrument while a third one is temporarily ambiguous during a corporate event (see below).

### Why you need a cross-reference table, not a column

Here's the part that breaks flat schemas. Identifiers are not permanent labels on an immutable thing — they get reassigned when a company changes its name, splits into two, gets acquired, or re-lists after a reorganization. A CUSIP that meant "Company A, common stock" in 2019 can, after a merger, mean something entirely different by 2023, while the *economic* security that used to hold that CUSIP now holds a new one.

If your `Instrument` table has one `CUSIP` column, one `ISIN` column, and one `Ticker` column, updating them in place when a corporate event happens **destroys the ability to correctly reprocess a transaction that was booked under the old identifier.** A trade that settled in March referencing the old CUSIP will not join cleanly against an instrument row you overwrote in June.

The fix is an **effective-dated cross-reference table**: a separate table where each row is (identifier type, identifier value, instrument surrogate key, effective start date, effective end date). The instrument itself gets a durable internal surrogate key that never changes; every external identifier is a time-boxed pointer to it.

```
InstrumentIdentifier
---------------------
instrument_id      (FK to Instrument, the durable internal key)
identifier_type    ('CUSIP' | 'ISIN' | 'SEDOL' | 'FIGI' | 'TICKER')
identifier_value
effective_start_date
effective_end_date  (nullable = currently active)
source_system       (which feed/vendor asserted this mapping)
```

A join against a transaction file now means: "find the identifier row of the right type whose value matches and whose effective range covers the transaction's trade date" — not "find the instrument whose current CUSIP column matches," which silently gives you the *wrong* instrument the moment a CUSIP gets reassigned.

**What this means for the batch:** any nightly load that resolves an incoming file's security identifier to your internal instrument key must resolve it **as of the file's business date**, using the cross-reference table's effective range — never against "whatever the identifier column says today." Get this wrong and a historical restatement run will quietly attach yesterday's trades to today's company.

### Corporate actions: the events that rewrite the past

A corporate action is any issuer-initiated event that changes the terms of a security. They fall into three categories, and the category determines what your system has to do:

- **Mandatory** — happens to every holder automatically, no election possible: cash dividends, stock splits and reverse splits, mergers, spin-offs, ticker/name changes, mandatory redemptions.
- **Voluntary** — the holder must actively elect to participate, and doing nothing is itself a valid (usually default) choice: tender offers, rights subscriptions, conversions.
- **Mandatory-with-choice** — something happens to every holder regardless, but the *form* it takes is elected: a dividend paid in cash or in additional shares, holder's choice.

Most corporate actions are additive — a dividend posts a cash credit, done. But a subset of them are **retroactive**: they require rewriting share counts or cost basis on positions that were already reported as of a prior date, because a stock split isn't "new information about tomorrow," it's "the unit you were counting in has changed, as of a specific date, and every downstream number computed in the old unit is now wrong unless restated."

The clearest cases:

- **Stock splits and reverse splits** — a 2-for-1 split doubles share count and halves per-share price and per-share cost basis for every open lot, effective the split date. If you don't adjust historical lot records, a performance report spanning the split date shows a 50% "loss" that never happened.
- **Spin-offs** — the original cost basis has to be allocated between the parent and the new spun-off security, according to a ratio the issuer publishes (often after the fact, sometimes weeks later). Until that ratio arrives, you don't actually know the cost basis of either resulting position.
- **Mergers** — similar cost-basis-allocation problem, plus the added complication that the acquired security may cease to exist entirely, requiring the old position to be closed out and a new one opened.
- **Restatements and corrections** — a corrected dividend amount, or a busted-trade correction, that requires reopening a prior business date's numbers and reissuing them.

**What this means for the schema:** corporate actions cannot be modeled as simple "apply and forget" events. Each one needs its own record with an announcement date, an ex-date, a pay/effective date, the adjustment ratio or terms, and — critically — a link from every position/lot record it touched to the corporate action that adjusted it, so that "why does this lot's cost basis not match the original purchase confirmation" has a traceable answer six months later during an audit. This is the same append-only, fully-provenanced pattern the lots lesson (L04) builds on: nothing gets silently overwritten, everything that changes a historical number records *what* changed it.

## What this means for the schema

Putting it together, a minimally sane instrument + identifier model looks like this:

```
Instrument
----------
instrument_id (PK, surrogate, durable)
asset_class          ('EQUITY' | 'FIXED_INCOME' | 'FUND' | 'ETF' | 'OPTION' | 'CASH' | 'ALTERNATIVE')
primary_name
currency
created_date

InstrumentIdentifier
---------------------
instrument_id (FK)
identifier_type      ('CUSIP' | 'ISIN' | 'SEDOL' | 'FIGI' | 'TICKER')
identifier_value
effective_start_date
effective_end_date   (nullable)
source_system

FixedIncomeDetail
-----------------
instrument_id (FK, PK)
coupon_rate
maturity_date
day_count_convention

CorporateAction
----------------
corporate_action_id (PK)
instrument_id (FK)          -- the instrument as it existed BEFORE the action
action_type          ('SPLIT' | 'REVERSE_SPLIT' | 'MERGER' | 'SPINOFF' | 'DIVIDEND_CASH' | 'DIVIDEND_STOCK' | 'TENDER_OFFER' | ...)
category             ('MANDATORY' | 'VOLUNTARY' | 'MANDATORY_WITH_CHOICE')
announcement_date
ex_date
pay_or_effective_date
terms                -- ratio, cash amount, election deadline, etc. (structure varies by action_type)
resulting_instrument_id (FK, nullable — set for spinoffs/mergers, the new instrument created)

CorporateActionAdjustment
--------------------------
corporate_action_id (FK)
position_or_lot_id (FK)      -- the record whose history this action rewrote
adjustment_type       ('SHARE_COUNT' | 'COST_BASIS')
prior_value
new_value
```

The two things worth staring at:

1. **`Instrument` never stores an identifier directly.** Every external ID lives in `InstrumentIdentifier`, effective-dated, sourced. This is the single change that prevents the "which CUSIP is authoritative" argument from ever happening in your codebase.
2. **`CorporateActionAdjustment` is the audit trail for retroactive rewrites.** Every time a split or restatement changes a number that was already reported, there's a row that says exactly what changed and why, tied back to the event that caused it. Without this table, a client asking "why did my March statement's share count change in the June restatement" has no answer except "trust us."

## The workflow (copy this)

When you're in a requirements meeting and the topic turns to instrument data, ask in this order:

1. **"What's our source of truth for the instrument master — is it built in-house, or licensed from a vendor (e.g., through the custodian feed)?"** This tells you whether you're building identity resolution or consuming someone else's.
2. **"Which identifier does each upstream feed use to reference a security?"** Custodian files, pricing feeds, and trading systems often each default to a different one (CUSIP is common on US custodian files; FIGI shows up more in newer, vendor-neutral integrations).
3. **"Do we need to store more than one identifier per instrument, and do we need history on identifier changes?"** If the answer is "we just need the ticker for display," push back gently — that's fine for a UI label, not fine for a join key.
4. **"How do we currently detect and process corporate actions — what feed or vendor tells us one happened, and how much lead time do we get between announcement and effective date?"** This surfaces whether the firm has a real corporate-action processing step or is relying on positions just "showing up different" after the custodian applies the split themselves.
5. **"When a split or restatement happens, do we adjust historical lots in place, or do we version them?"** The answer tells you immediately whether cost-basis history is trustworthy or whether there's a known gap.
6. **"What happens to an open option position at expiration — is that modeled as a corporate action, a trade, or something else?"** A good proxy question for how deep the instrument model actually goes.

## Produce the artifact

**Illustrative glossary card** — the kind of thing worth keeping next to your desk for the first month:

| Term | One-line meaning | Where it bites you if wrong |
|---|---|---|
| CUSIP | 9-char proprietary US/Canada security ID | Redistributing it without a license; treating it as permanent |
| ISIN | 12-char global ID, often CUSIP-in-a-wrapper for US names | Assuming it's derivable by formula for non-US names |
| SEDOL | 7-char UK/Ireland-issued ID | Confusing it for a global ID when working non-US positions |
| FIGI | 12-char open, free, OMG-governed ID | Underusing it when licensing cost is actually the constraint elsewhere |
| Ticker | Exchange-assigned trading symbol, not globally unique | Using it as a join key across systems or time |
| Ex-date | First date a security trades without the dividend/right attached | Booking the dividend on the wrong side of the ex-date |
| Mandatory action | No client election; applies to all holders | Building an "opt out" flow that shouldn't exist |
| Voluntary action | Client must elect; inaction is itself a valid choice | Forgetting that "no response" needs a defined default behavior |

**Illustrative ER sketch** (Mermaid — one small piece worth drawing by hand):

```mermaid
erDiagram
    INSTRUMENT ||--o{ INSTRUMENT_IDENTIFIER : "has (effective-dated)"
    INSTRUMENT ||--o| FIXED_INCOME_DETAIL : "extends (if bond)"
    INSTRUMENT ||--o{ CORPORATE_ACTION : "subject of"
    CORPORATE_ACTION ||--o{ CORPORATE_ACTION_ADJUSTMENT : "produces"
    CORPORATE_ACTION_ADJUSTMENT }o--|| POSITION_LOT : "rewrites"
```
*Caption: identity lives in a time-boxed side table; corporate actions are first-class events with a traceable adjustment trail, not silent overwrites.*

## Pitfalls

- **Picking one identifier as "the" key.** Every identifier type is a partial view, licensed by a different organization, with its own reassignment rules. Store all of them you receive.
- **Treating tickers as stable.** They're recycled. A historical query keyed on ticker alone will eventually return the wrong company.
- **Overwriting the identifier column on a corporate event.** This is the single most common way a firm loses the ability to correctly reprocess a historical file after a merger or renaming.
- **Applying a split as a simple "multiply shares, divide price" script with no adjustment record.** It works until an auditor or a client statement dispute asks "why did this change," and there's no row that says why.
- **Ignoring the announcement-date-to-effective-date gap.** Corporate actions are usually announced before they take effect, sometimes with an election window (voluntary actions). A system that only reacts on the effective date has no way to represent "this is pending" or to give a client a deadline to elect.
- **Assuming alternatives and private assets fit the same identifier scheme.** Many have no CUSIP/ISIN/FIGI at all — the instrument master needs to tolerate a null identifier gracefully rather than requiring one.
- **Modeling option expiration as "nothing happens."** It's a lifecycle-ending event that needs the same kind of explicit record-keeping as a corporate action, even though no issuer triggered it.

## Common misconception

> "The ticker is basically the primary key for a stock — CUSIP and ISIN are just extra fields we can ignore unless a report specifically asks for them."

In practice the ticker is the least reliable of the identifiers precisely because it's the most exchange-local and the most frequently reused. CUSIP/ISIN/SEDOL/FIGI each have narrower, more stable governance — but even they get reassigned across corporate events, which is why the real fix isn't "pick a better single ID," it's "store all of them, effective-dated, pointing at a durable internal key that never changes."

> "Once we apply a stock split, the old data was just wrong — we should update it in place to reflect the new share count."

The old data wasn't wrong; it was correct as of the date it was reported. A statement issued in February, before a March split, correctly showed the pre-split share count for February. What needs to happen is a **new, dated adjustment record** applied going forward from the split date, with the historical record preserved and the fact of the restatement made traceable — not a silent in-place rewrite that makes it look like nothing ever happened.

## Check yourself

<details><summary>Why can't you use CUSIP as your internal primary key for an instrument?</summary>
Because CUSIPs get reassigned across corporate events (mergers, restatements) and are a licensed, proprietary identifier — tying your internal key to it means a corporate event can force you to change your own primary key, and it complicates any downstream redistribution of that ID. Instead, keep a durable internal surrogate key and map external identifiers to it through a time-boxed cross-reference table.
</details>

<details><summary>What's the one clearly verified difference in how CUSIP/ISIN/SEDOL are licensed versus how FIGI is licensed?</summary>
CUSIP, ISIN, and SEDOL are proprietary/licensed identifiers issued by commercial or exchange bodies (CUSIP Global Services/FactSet, national numbering agencies, and the London Stock Exchange respectively); FIGI is an open standard governed by the Object Management Group and is free to use and redistribute, with Bloomberg operating the OpenFIGI service as founding sponsor.
</details>

<details><summary>Give an example of a mandatory corporate action, a voluntary one, and a mandatory-with-choice one.</summary>
Mandatory: a cash dividend or a stock split — applies to every holder automatically. Voluntary: a tender offer or rights subscription — the holder must actively elect to participate. Mandatory-with-choice: a dividend that every holder receives, but where each holder chooses whether to receive it as cash or as additional shares.
</details>

<details><summary>Why does a stock split require a retroactive adjustment rather than just being recorded as a new transaction on the split date?</summary>
Because the split changes the *unit* shares are counted in, effective the split date — every prior lot's share count and per-share cost basis computed in the old unit becomes inconsistent with post-split reporting unless it's restated. Recording it only as a forward transaction would leave historical performance and cost-basis reports showing a spurious loss or gain across the split date.
</details>

<details><summary>Why is an effective-dated cross-reference table safer than a single identifier column on the instrument record?</summary>
Because identifiers get reassigned over time (a CUSIP can mean a different company after a merger), a single mutable column loses the ability to correctly resolve historical transactions that referenced the identifier under its old meaning. An effective-dated table lets you resolve "what did this identifier point to as of this business date" correctly for any point in history.
</details>

<details><summary>Why can't a mutual fund have an "intraday price" the way an equity does?</summary>
Mutual funds are priced once per business day at NAV (net asset value), computed after market close from the value of the fund's underlying holdings — there is no continuous market-driven intraday price the way there is for an exchange-traded equity or ETF. A request for a mutual fund's "current price" mid-session is asking for something that doesn't exist yet that day.
</details>

## Terms used

- CUSIP — see [../dictionary.md](../dictionary.md)
- ISIN — see [../dictionary.md](../dictionary.md)
- SEDOL — see [../dictionary.md](../dictionary.md)
- FIGI — see [../dictionary.md](../dictionary.md)
- Corporate action — see [../dictionary.md](../dictionary.md)
- Ex-date — see [../dictionary.md](../dictionary.md)
- NAV (net asset value) — see [../dictionary.md](../dictionary.md)
- Cost basis — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L02-clients-accounts-ownership.md](./L02-clients-accounts-ownership.md) — the account/ownership model this instrument model plugs into.
- [L04-positions-lots-cost-basis.md](./L04-positions-lots-cost-basis.md) — the tax-lot layer beneath positions, and how corporate action adjustments propagate into lot-level cost basis.
- [L06-portfolio-accounting.md](./L06-portfolio-accounting.md) — where corporate action application sits in the ordered nightly cycle.
- [L09-data-flows-and-vendors.md](./L09-data-flows-and-vendors.md) — how corporate action files actually arrive from custodians and vendors.
- [../../data-modeling/_index.md](../../data-modeling/_index.md) — general principles behind effective-dated reference tables and durable surrogate keys.
- [../../floating-point/_index.md](../../floating-point/_index.md) — why share-count and price adjustments from splits must stay in exact decimal arithmetic, not floating point.
