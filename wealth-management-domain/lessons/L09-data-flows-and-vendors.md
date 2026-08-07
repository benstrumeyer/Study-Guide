# Data Flows, Files, and the Vendor Landscape

> Every night, a file lands. If it's late, wrong, or partial, the whole firm's numbers for the next day are provisional — this is the platform's actual heartbeat, and everything else is built around it.

**Tier:** Expert
**Lesson handle:** model the custodian file boundary correctly — know what arrives, in what shape, on what schedule, and what your ingestion code must refuse to guess.

## TL;DR

- The custodian sends files overnight (usually SFTP): positions, transactions, cash, prices, corporate actions, and account demographics/cost-basis. These files are the platform's real clock — the business day doesn't "close" until they've arrived and been reconciled against.
- Two independent views of the same truth exist by design: your book of record, built bottom-up from transactions, and the custodian's position file, sent top-down as their statement of what they hold for you. Reconciling them is not optional bookkeeping — it's the core control that catches every other error.
- Many custodian files are still fixed-width positional text: byte-offset columns, a header record, N detail records, a trailer record with control totals (row count, sum of amounts). The trailer isn't decoration — it's how you know the file wasn't truncated in transit.
- Defensive parsing means hard-failing on anything unexpected — wrong field width, control total mismatch, unknown record type — rather than coercing a bad value into something plausible-looking. A quietly wrong number is worse than a loudly missing one.
- FIX and SWIFT are not competitors. FIX handles pre-trade and trade messaging (orders, executions) in near-real-time; SWIFT handles post-trade settlement, custody, and corporate-action messaging in a batch/store-and-forward style. They cover different stages of the same lifecycle.
- The vendor landscape splits into recognizable categories — portfolio accounting/reporting, custody/clearing, CRM, trading/rebalancing, data aggregation, TAMPs — each represented by a handful of well-known names. No product in this guide is ranked or endorsed; only categories and what they do are described.
- Ingestion must be idempotent (rerunning today's file twice produces the same state, not double-counted transactions), replayable (yesterday's file can be reprocessed on demand), alerted (a missing or late file pages someone), and quarantined (a file that fails validation is set aside, not partially applied).

## Intuition

Picture a warehouse with two clipboards. Clipboard A is kept by *your* stockroom clerk, who writes down every item that comes in or goes out — a transaction log, built up entry by entry, all day, from your own operations. Clipboard B arrives once a night from the *actual owner of the warehouse* (the custodian), who does their own independent count and faxes you their tally of what's sitting on every shelf right now.

Nobody hands you a single source of truth. You get two documents that are each somebody's honest best answer, produced independently, and your job every single night is to prove they agree — shelf by shelf, box by box — before you tell any customer what they own. If Clipboard A says 100 shares of a stock and Clipboard B says 98, that is not a rounding error to shrug off; it's a signal that either a trade wasn't recorded, a corporate action wasn't applied, or someone at the custodian made a mistake. Somebody has to find out which, today, before tomorrow's number is built on top of it.

That nightly fax is the position file. The stockroom log is your transaction ledger. The reconciliation between them is the discipline this entire lesson — and honestly this entire guide — orbits.

Now scale that warehouse to every account at the firm, every night, forever, and route the fax over SFTP instead of a fax machine, and you have the custodian data feed.

## What's actually happening

### The files: what actually crosses the wire

A custodian relationship is, underneath the sales pitch, a nightly batch contract. The custodian (Schwab, Fidelity/National Financial Services, Pershing, a trust bank) sends your firm a set of files, typically once per business night, usually delivered by SFTP to a drop location, sometimes supplemented by an intraday or "as of" file for same-day activity. The recurring file types:

- **Position file** — every holding, every account, as of close of business: security identifier, quantity, market value, price used. This is Clipboard B.
- **Transaction file** — buys, sells, dividends, interest, deposits, withdrawals, fees — everything that happened in the account that day, from the custodian's point of view.
- **Cash file** — cash balances and cash activity, often reported separately from securities positions because cash sweep vehicles and settlement float have their own quirks.
- **Price file** — the custodian's or a market-data vendor's closing prices for the securities you hold, which may or may not match the price your own valuation engine would have used (see Lesson 6 on price source hierarchies).
- **Corporate action file** — splits, mergers, dividend declarations, tender offers — the events that will require you to adjust positions and cost basis (see Lesson 3).
- **Demographic / account file** — account registration data, addresses, cost basis details, sometimes advisor-of-record — the reference data that changes rarely but has to stay in sync.

Each of these can arrive as a separate file, sent on its own schedule, sometimes with its own retry/backfill process if it's late. A production ingestion pipeline is really N small pipelines, one per file type, each with its own expected arrival window and its own alert if that window is missed.

**What this means for the batch:** the nightly cycle described in Lesson 6 (load, post, apply corporate actions, price, accrue, value, reconcile, close) cannot start meaningfully until the relevant custodian files for that business date have arrived and passed validation. A batch schedule that doesn't have an explicit "wait for file, alert if absent" gate at the front is a batch schedule that will silently run on stale or missing data eventually.

### Building the book of record and reconciling it

Your firm's book of record — the positions and transactions your own systems believe are true — is usually built bottom-up: transaction by transaction, applying each buy, sell, transfer, corporate action, and cash movement to a running position. That's Clipboard A. It is entirely possible, through a missed transaction feed, a timing difference, a corporate action applied on the wrong date, or a genuine custodian error, for Clipboard A to diverge from Clipboard B (the position file the custodian actually sends).

The reconciliation is the act of comparing the two, security by security, account by account, and treating any mismatch (in quantity, and separately in market value) as a **break** that must be investigated and resolved, not silently overwritten by whichever number arrived more recently. Lesson 10 covers the break lifecycle in full engineering depth; here what matters is that this file boundary — custodian position file vs. internally derived position — is *the* recurring reconciliation your platform will run, every night, for the life of the firm.

**What this means for the batch:** never let the position file silently *become* the book of record by direct overwrite. Store both views, keyed identically (account, security, business date), diff them, and only close the business day once the diff is empty or every non-empty line has an assigned, tracked break.

### Fixed-width files: the format that refuses to die

Despite decades of XML, JSON, and now emerging ISO 20022 messaging, a meaningful share of custodian position and transaction files — especially from older custody and clearing platforms — are still delivered as **fixed-width positional text files**. Every field occupies a fixed byte range regardless of its actual content length; there are no delimiters. The structure is typically:

- **Header record** — one line, usually record type `"H"` or similar, carrying the file date, custodian identifier, and sometimes a file sequence number.
- **Detail records** — one line per position/transaction, record type `"D"`, with account number, security identifier, quantity, price, and amount fields all sitting at fixed byte offsets.
- **Trailer record** — one line, record type `"T"`, carrying a **control total**: usually a count of detail records and a sum of one or more amount fields (e.g., total market value, or total shares).

Illustrative layout (for modeling purposes only — every custodian's actual spec differs and must be read from their file-layout document, not guessed):

```
Record Type  Positions 1-1
File Date    Positions 2-9    (YYYYMMDD)
Account #    Positions 10-19
CUSIP        Positions 20-28
Quantity     Positions 29-43  (signed, implied 4 decimals)
Price        Positions 44-53  (implied 4 decimals)
Market Value Positions 54-68  (signed, implied 2 decimals)
```

Two details matter enormously here and are exactly the kind of thing that separates an engineer who's done this before from one who hasn't:

1. **Implied decimals.** Numeric fields are frequently stored as plain digit strings with an *assumed* decimal position that is documented, not encoded — `"0001250000"` might mean `125.0000` shares if the spec says "4 implied decimals," and parsing it as a plain integer is a silent, catastrophic bug. This is a direct cousin of the floating-point precision discipline covered generally in ../../floating-point/_index.md — the fix here is the same: never touch these values with binary floating point; parse straight into a decimal type using the documented scale.
2. **The trailer is a checksum, not a footer.** If the detail record count in the trailer doesn't match the number of detail lines actually read, or the summed amount doesn't match the sum you computed while parsing, the file is corrupt or truncated — full stop. This is your first and cheapest reconciliation, running before a single record is posted anywhere.

**Defensive parsing** in this context means: validate the header's file date matches the business date you expect, validate every detail record's record-type byte and expected field widths, validate the trailer's control totals against what you actually parsed, and on *any* mismatch — hard-fail the file into quarantine rather than posting a partial or best-guess result. An engineer's instinct from web-app work is often to be lenient — trim whitespace, coerce blanks to zero, skip malformed rows and keep going. In this domain that instinct is actively dangerous: a coerced zero balance or a silently skipped transaction is a reconciliation break that won't surface until days later, wearing a disguise.

**What this means for the schema:** a parsed file needs its own audit record, independent of the positions/transactions it produced —

```
FileIngestion
  file_ingestion_id   PK
  custodian_id
  file_type            (position | transaction | cash | price | corp_action | demographic)
  business_date
  received_at
  file_name
  detail_record_count  -- as parsed
  control_total_amount -- as parsed
  header_control_count -- as declared in trailer
  header_control_amount
  validation_status    (pending | passed | failed | quarantined)
  processed_at
  reprocessed_of        -- FK to a prior FileIngestion, nullable, for replay
```

That table is small, but it is what lets someone answer "did last Tuesday's position file for Custodian X actually load, and did its totals check out?" six months later without archaeology.

### FIX and SWIFT: two protocols, two stages, not a rivalry

It's a common early mistake to treat FIX and SWIFT as competing standards, or to assume one has "won." They don't overlap in scope:

- **FIX (Financial Information eXchange)** is the de facto standard for **pre-trade and trade** messaging: quotes, orders, executions, allocations — the fast, high-volume, often real-time conversation between a firm and a broker or a trading venue. This is the world of Lesson 5's order/execution/fill sequence.
- **SWIFT** is used for **post-trade** processes: settlement instructions, custody and asset-servicing messaging, corporate-action notifications, cross-border payment instructions. It operates in more of a batch, store-and-forward paradigm — closer in spirit to the overnight file exchange this lesson is about than to FIX's real-time order routing.

```mermaid
sequenceDiagram
    participant Advisor as Advisor / OMS
    participant Broker as Broker / Venue
    participant Custodian as Custodian
    participant Platform as Wealth Platform

    Advisor->>Broker: FIX: New Order
    Broker->>Broker: Execution
    Broker->>Advisor: FIX: Execution Report (fill)
    Broker->>Custodian: SWIFT: Settlement instruction
    Custodian->>Custodian: Settle trade (T+1)
    Custodian-->>Platform: Overnight file: transaction + position + cash
    Platform->>Platform: Reconcile, post, value, close business date
```
*Trade lifecycle across messaging stages: FIX owns execution, SWIFT owns settlement instruction, the custodian's overnight file is what your platform actually ingests.*

**What this means for the schema:** if your firm is on the receiving end of this chain (as most wealth platforms are), you will rarely touch FIX or SWIFT messages directly — those live at the broker, custodian, and clearing-firm layer. What you touch is the *output* of that chain: the custodian's overnight file. But understanding that the file's contents (a settled trade, a corporate action notice) were themselves produced by a SWIFT message upstream explains why the file arrives when it does, and why a trade that executed today doesn't show up as *settled* cash until T+1 (Lesson 5).

### The vendor landscape, by category

Firms in this space assemble their platform from named products in a handful of recurring categories. This list is descriptive only — no ranking, no market-share claim, no endorsement; it exists so that when a name comes up in a requirements meeting, you know what kind of system it is and roughly what job it does.

| Category | What it does | Names that recur in the industry |
|---|---|---|
| Portfolio accounting / performance reporting | The engine of record for positions, transactions, valuation, and performance calculation (Lessons 6–7) | Orion (Orion Advisor Tech), Envestnet \| Tamarac, Addepar, Black Diamond, SS&C Advent |
| Custody and clearing | Holds client assets, settles trades, is the source of the overnight position/transaction files this lesson describes | Charles Schwab, Fidelity (National Financial Services), Pershing |
| CRM | Client relationship data, household structure, contact history, workflow/tasks | Redtail; general-purpose CRMs (e.g., Salesforce Financial Services Cloud) also operate in this space |
| Trading / rebalancing | Generates and executes trade orders to bring accounts toward target allocations, tax-aware trading | Offered as integrated modules within platforms like Tamarac and Orion; standalone rebalancing tools also exist in the category |
| Data aggregation | Pulls together held-away and alternative-asset data for a unified client view | Addepar is specifically associated with this |
| TAMP (Turnkey Asset Management Platform) | Packaged outsourced investment management, trading, and reporting service for RIAs, usually billed as an AUM fee | Envestnet, AssetMark, GeoWealth |

A given firm's actual architecture is a set of choices from this table, integrated (or not) with each other — and a huge share of the integration pain, and therefore the reconciliation work, exists precisely at the seams between products from different vendors in different categories. When you hear "we're moving from vendor A to vendor B for portfolio accounting," the engineering question that matters is: what changes about the file formats, the file schedule, and the reconciliation rules at every seam this system touches?

**What this means for the schema:** model the custodian, the portfolio accounting system, and any TAMP or CRM as distinct system identities in your reference data — not as an assumed single upstream. A `CustodianAccount` mapping table (external account number at the custodian ↔ internal account ID) and a `FileSourceSystem` reference table are what let you onboard a second custodian, or replace a vendor, without a rewrite.

## What this means for the schema

The reconciliation triangle described above — book of record, custodian position file, and the audit trail that ties them together — has a concrete relational shape. This is the section that earns its keep:

```
CustodianAccount
  custodian_account_id  PK
  account_id            FK -> Account (your internal account record)
  custodian_id          FK -> Custodian
  external_account_number   -- the custodian's own account number
  effective_start_date
  effective_end_date      -- nullable; accounts get re-papered/renumbered

FileIngestion
  file_ingestion_id     PK
  custodian_id
  file_type
  business_date
  validation_status
  detail_record_count
  control_total_amount
  received_at
  processed_at

PositionSnapshot            -- Clipboard B: the custodian's stated truth
  position_snapshot_id  PK
  custodian_account_id  FK
  security_id           FK
  business_date
  quantity               DECIMAL
  market_value           DECIMAL
  price_used              DECIMAL
  source_file_ingestion_id FK -> FileIngestion

InternalPosition            -- Clipboard A: derived bottom-up from transactions
  internal_position_id  PK
  account_id            FK
  security_id            FK
  business_date
  quantity                DECIMAL
  market_value            DECIMAL

ReconciliationBreak
  break_id              PK
  account_id
  security_id
  business_date
  field                  (quantity | market_value)
  internal_value          DECIMAL
  custodian_value          DECIMAL
  variance                 DECIMAL
  status                  (open | investigating | resolved | accepted_tolerance)
  resolved_at
  resolution_note
```

A few choices in this sketch are deliberate and worth naming out loud:

- `PositionSnapshot` and `InternalPosition` are **two separate tables**, not one table with a "source" flag. They are produced by different processes at different times and must never be allowed to overwrite each other — the whole point is to diff them, not merge them.
- `ReconciliationBreak` is append-only and keyed by business date, so "was there a break on account 4471 on July 14th, and how was it resolved" is answerable forever, which matters for audit (Lesson 10).
- `FileIngestion` exists independently of the positions it produced, so a bad file can be identified and reprocessed (Lesson's "replayable" requirement) without losing the record that the *first* attempt happened and what its totals were.
- Everything numeric is `DECIMAL`, never a binary float — the same discipline as Lessons 4, 6, and 8, and detailed generally in ../../floating-point/_index.md. A file ingestion pipeline that parses an implied-decimal fixed-width field into a `double` is planting a reconciliation break that will go off at an unpredictable time.

## The workflow (copy this)

When a requirements conversation turns to "we're bringing on Custodian X" or "we're adding a new data feed," ask, in this order:

1. **What file types will this custodian send, and on what schedule?** Position, transaction, cash, price, corporate action, demographic — get the actual file-layout specs, not a verbal summary.
2. **What's the delivery mechanism and expected arrival window?** SFTP drop, push vs. pull, what time zone, what happens if the file is late — is there an SLA, and who gets alerted?
3. **What's the file format, precisely?** Fixed-width, delimited, XML? If fixed-width, get the byte-offset spec and the implied-decimal scale for every numeric field. Do not infer this from a sample file.
4. **What are the header/trailer control totals, and what do they cover?** Record count only, or also a summed amount field? This is your first validation gate.
5. **What is the reconciliation key?** Custodian account number to internal account, security identifier convention used in the file (Lesson 3's identifier problem resurfaces here immediately), and what precision/tolerance counts as "matched" versus "a break."
6. **What happens on a validation failure?** Is the whole file quarantined, or can valid records post while invalid ones are held? (Strong default: quarantine the whole file — partial posting from a file that failed its own control total is a much harder bug to reason about later.)
7. **Is ingestion idempotent and replayable?** If this exact file is re-delivered, or if we need to reprocess yesterday's file after a fix, does the pipeline produce the same end state without duplicating transactions?
8. **Which vendor category does this system belong to, and what does it own vs. what do we own?** Is Custodian X also supplying the price file, or does pricing come from a separate market-data vendor? Getting this boundary wrong is how firms end up with two different "correct" prices for the same security on the same day.

## Produce the artifact

A reconciliation query sketch, illustrative only — the shape to bring into a design conversation, not production SQL:

```sql
-- Illustrative: find quantity breaks between the custodian's stated
-- position and our internally derived position, for one business date.
SELECT
    p.account_id,
    p.security_id,
    i.quantity   AS internal_quantity,
    p.quantity   AS custodian_quantity,
    i.quantity - p.quantity AS variance
FROM InternalPosition i
JOIN CustodianAccount ca
    ON ca.account_id = i.account_id
JOIN PositionSnapshot p
    ON p.custodian_account_id = ca.custodian_account_id
    AND p.security_id = i.security_id
    AND p.business_date = i.business_date
WHERE i.business_date = @business_date
  AND ABS(i.quantity - p.quantity) > @tolerance
ORDER BY ABS(i.quantity - p.quantity) DESC;
```

Note what this query does *not* do: it doesn't try to guess which side is right, and it doesn't silently take the custodian's number as authoritative. It surfaces the variance and stops — the human-and-process break lifecycle from Lesson 10 takes it from there. Also note the `LEFT JOIN` this illustrative query is missing on purpose: a security present in `InternalPosition` with no matching row in `PositionSnapshot` (or vice versa) is itself a break — "we think we hold something the custodian doesn't show, or they show something we don't know about" — and a production version of this query needs a full outer join to catch that case too.

## Pitfalls

- **Letting the position file overwrite the book of record directly.** This makes every custodian data error instantly become your own error, invisibly, and destroys the one control (the diff) that would have caught it.
- **Coercing bad data instead of failing the file.** Treating a blank amount field as zero, or a malformed date as "skip this row," turns a loud, cheap-to-fix problem into a quiet, expensive one.
- **Parsing implied-decimal fixed-width fields into binary floats.** A one-character misread of the decimal scale silently misstates every quantity and dollar amount in the file.
- **Assuming file schedules are uniform across custodians.** Different custodians send different file sets on different schedules with different SLAs; a pipeline hardcoded around one custodian's timing breaks the moment a second custodian is onboarded.
- **Treating FIX and SWIFT as if one replaces the other.** They cover different lifecycle stages; a design that expects "the trade data" to arrive over a single protocol has misunderstood the pipeline.
- **Non-idempotent ingestion.** If reprocessing a file (because it was resent, or because you fixed a bug and need to replay it) can double-post transactions, every operational incident becomes a data-corruption incident.
- **No alerting on a missing file.** A custodian file that simply doesn't arrive is not a rare event; without an explicit "expected by this time, page someone if absent" check, the first sign of trouble is a client seeing a stale statement.
- **Assuming a vendor name implies a specific market position.** Vendor selection and market share shift; describe what a system does, not how big a player it is — the latter goes stale and reads as an endorsement you didn't intend.

## Common misconception

> "The custodian's file is the single source of truth — we just load it and we're done."

The custodian's file is *a* source of truth about what the custodian believes it holds on your behalf. It is not automatically correct, and it is not automatically your firm's book of record. The engineering discipline of this entire domain exists specifically because two independently-produced, both-plausible views of the same reality routinely diverge by small amounts, and someone has to reconcile them every day rather than pick one and trust it blindly.

> "Fixed-width files are a legacy format we can just modernize away."

Some custodians and counterparties have modernized to XML or JSON delivery, and ISO 20022 migration is an ongoing industry-wide effort for SWIFT messaging — but plenty of production custodian feeds, at real firms, today, are still fixed-width positional text, and a platform engineer entering this space should expect to parse them, not assume they're extinct.

## Check yourself

<details><summary>Why can't the custodian's overnight position file simply replace your internal position table each night?</summary>
Because they are two independently derived views of the same reality, and the entire point of having both is to diff them and catch discrepancies. If one overwrites the other, you lose the ability to detect the very errors — missed transactions, corporate-action misapplication, custodian-side mistakes — that reconciliation exists to surface.
</details>

<details><summary>What is a control total in a fixed-width file, and why is it checked before any record is posted?</summary>
A control total is a count (and often a summed amount) declared in the file's trailer record, stating how many detail records the file contains and what they should sum to. Checking it before posting confirms the file wasn't truncated or corrupted in transit — it's the cheapest, earliest validation gate in the pipeline.
</details>

<details><summary>What does "defensive parsing" mean in this context, and what should happen when a field doesn't match its expected format?</summary>
It means the parser hard-fails and quarantines the whole file rather than coercing an unexpected value (blank, wrong width, wrong type) into a plausible-looking default. A loudly failed file is recoverable; a silently miscoerced value becomes an undetected reconciliation break.
</details>

<details><summary>Why is an implied-decimal numeric field in a fixed-width file a precision risk, and what's the correct way to parse it?</summary>
The field is stored as a plain digit string with an assumed (documented, not encoded) decimal position — misreading that scale silently misstates every value. Parse it directly into a decimal type using the documented scale; never round-trip it through binary floating point.
</details>

<details><summary>What's the difference in role between FIX and SWIFT in the trade-to-settlement lifecycle?</summary>
FIX handles pre-trade and trade messaging — orders, quotes, executions — in a fast, often real-time exchange between firms, brokers, and venues. SWIFT handles post-trade processes — settlement instructions, custody and asset-servicing messaging, corporate-action notices — in a more batch-oriented, store-and-forward style. They are complementary stages of one lifecycle, not competing standards.
</details>

<details><summary>Name the four ingestion properties this lesson insists on, and what each one prevents.</summary>
Idempotent (rerunning a file doesn't double-post), replayable (a prior business date's file can be reprocessed on demand), alerted (a missing or late file pages someone instead of silently passing), and quarantined (a file that fails validation is set aside whole, not partially applied).
</details>

## Terms used

- Custodian — see ../dictionary.md
- Book of record — see ../dictionary.md
- Reconciliation break — see ../dictionary.md
- Fixed-width file / control total — see ../dictionary.md
- FIX protocol — see ../dictionary.md
- SWIFT messaging — see ../dictionary.md
- TAMP — see ../dictionary.md
- Idempotent ingestion — see ../dictionary.md

## Going deeper

- [L06-portfolio-accounting.md](./L06-portfolio-accounting.md) — the nightly cycle these files feed into, and reconciliation as a gate rather than a report
- [L05-trade-lifecycle-settlement.md](./L05-trade-lifecycle-settlement.md) — the trade-date/settlement-date mechanics that explain why files arrive on the schedule they do
- [L03-securities-and-identifiers.md](./L03-securities-and-identifiers.md) — the identifier cross-reference problem that resurfaces the moment two systems' files must be matched
- [L10-engineering-judgment.md](./L10-engineering-judgment.md) — the full break lifecycle (detect, categorize, assign, investigate, resolve, close) this lesson's reconciliation table feeds into
- [../../floating-point/_index.md](../../floating-point/_index.md) — the precision discipline behind decimal parsing of implied-decimal fixed-width fields
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — general batch/file-ingestion pipeline patterns this lesson specializes for the custodian-feed case
- [../../message-queues/_index.md](../../message-queues/_index.md) — idempotency and replay patterns generalized beyond file-based ingestion
