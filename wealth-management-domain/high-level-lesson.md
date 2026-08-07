# Wealth Management for Engineers — High-Level Lesson

This file is a standalone mini-course. Read it start to finish, or drop it into a voice chat and quiz yourself against it in the car. It is a domain guide for an engineer — not a finance course, not investment education, and it is never investment advice. Nothing here recommends a security, a strategy, an allocation, or a product. Where a concept brushes against "what should someone do with money," this guide stops at "here is how the system represents that decision," full stop.

## Orientation: the whole industry in three paragraphs

Wealth management is the business of managing other people's money on their behalf, and almost everything interesting about its software comes from one structural fact: the firm that gives advice is usually not the firm that holds the money. An advisor (often a Registered Investment Adviser, or RIA, bound by a fiduciary duty to act in the client's best interest) makes recommendations. A custodian — a bank or trust company like the ones clustered in Wilmington, Delaware — actually holds the cash and securities, settles the trades, and is the ultimate source of truth for "what does this account own right now." Broker-dealers sit in between, executing trades and sometimes also custodying assets. Around this core sit specialists: transfer agents who maintain the official shareholder registry for each issuer, clearing firms who handle the back-office mechanics of trade settlement, and TAMPs (turnkey asset management platforms) who package portfolio management, trading, and reporting as an outsourced service for smaller advisory firms. Nobody in this chain fully trusts anybody else's numbers, which is the whole point — every firm keeps its own books and then proves, every day, that its books agree with everyone else's.

That daily proof is the second thing to understand, and it is the engineering thesis of this entire guide: the defining technical discipline of wealth management software is reconciliation. Every night, a batch process ingests files from custodians — positions, transactions, cash movements, prices, corporate actions — and a portfolio accounting engine that has been independently posting its own transactions all day has to arrive at the same ending picture the custodian has. When it doesn't, that mismatch is called a break, and an entire operational discipline exists just to detect, categorize, investigate, and close those breaks before the business opens the next morning. A wealth management platform's architecture is essentially built backward from this requirement: everything must be provably correct, restatable, and auditable, because real client money and regulatory scrutiny are both on the line.

The third thing is that Delaware, and Wilmington specifically, is not an accident of this guide's setting — it is one of the real capitals of this industry. Delaware has built up over a century of specialized trust law, a dedicated Court of Chancery, and a deep bench of trust companies (Wilmington Trust, founded in 1903, is the anchor institution) that make it a preferred jurisdiction for administering trusts. If you take a contract in this corridor, you are working adjacent to institutions whose core product is being a trustworthy, durable holder of other people's assets for decades or generations — which is exactly the temperament the software needs to have too.

**What this means for you in a requirements meeting:** the first question worth asking at any new firm, before anything else, is "which system is the book of record for positions?" Get that answer and you understand the whole data flow. Everything else — the CRM, the reporting layer, the billing system, the document vault — is downstream of that one system, or feeds into it, or reconciles against it.

---

## Part 1 — The Industry Map: Who Holds the Money and Who Just Has Opinions About It

Start with the separation of concerns, because it explains almost every constraint you'll run into. An RIA is registered with the SEC or a state regulator under the Investment Advisers Act of 1940, and it owes clients a fiduciary duty — the highest standard in the industry, requiring the advisor to act in the client's actual best interest, not merely to sell something "suitable." RIAs typically charge a fee based on assets under management rather than commissions. A broker-dealer is a different kind of animal: it's registered with the SEC and is a FINRA member, and it executes trades for clients or for its own account. Broker-dealers historically operated under a lower "suitability" standard, though Regulation Best Interest (effective June 30, 2020, and still an active FINRA examination priority as of this writing) raised the bar for broker-dealer recommendations to retail clients without making them full fiduciaries in the RIA sense. An advisor can be dually registered as both, which is common and which is exactly the kind of detail that turns into a permissions bug if your data model assumes one role per person.

None of these advisory entities actually hold your client's cash and securities. That's the custodian's job — firms like the well-known retail/RIA custody names (Schwab, Fidelity via National Financial Services, Pershing) that keep assets in safekeeping, settle trades, and produce the daily statement of record for what an account actually contains. A trust company is a related but distinct animal: it's chartered specifically to hold fiduciary powers — acting as trustee, executor, or agent under a trust or estate — and it very often also provides custody, but its core license is the fiduciary relationship, not simply asset-holding. This is why Wilmington matters: Delaware's flexible, well-litigated trust statutes and its specialized Court of Chancery made it the jurisdiction of choice for administering complex, long-lived trusts, and Wilmington Trust and its peers built a century of institutional infrastructure around that fact.

Two more roles round out the map. A transfer agent maintains the official register of who owns what for a given issuer — think of it as the source of truth for "who are our shareholders," distinct from the custodian's job of "what does this specific client account hold." A clearing firm handles the back-office settlement plumbing for broker-dealers; a "clearing broker" does this work in-house, while an "introducing broker" outsources it to a clearing firm like Pershing or National Financial Services. And a TAMP (turnkey asset management platform — Envestnet, AssetMark, and GeoWealth are recurring names in this category, described here neutrally, with no ranking implied) bundles investment management, trading and rebalancing, and reporting into an outsourced package that a smaller RIA can plug into rather than build itself.

Physically, a "wealth management platform" is a handful of cooperating systems, not one monolith: a portfolio accounting engine (the ledger of truth for positions and transactions), a CRM (client relationship and household data), a reporting layer, a trading/rebalancing engine, a billing system, and a document vault for statements and compliance records. Recognizable vendor names recur across the industry — Orion, Envestnet | Tamarac, Addepar, Black Diamond, and SS&C Advent in portfolio accounting and reporting; Redtail as a wealth-management-specific CRM — stated here as neutral, well-known category players, not endorsements or rankings.

```mermaid
flowchart LR
    Client((Client)) --> Advisor[RIA / Broker-Dealer<br/>gives advice, places trades]
    Advisor --> Custodian[(Custodian / Trust Company<br/>holds assets, settles trades)]
    Custodian --> TransferAgent[Transfer Agent<br/>issuer's shareholder registry]
    Advisor --> TAMP[TAMP<br/>outsourced mgmt/trading/reporting]
    TAMP --> Custodian
    Custodian --> ClearingFirm[Clearing Firm<br/>back-office settlement]
```
*Caption: advice and custody are structurally separate roles, and almost every integration in this industry crosses that seam.*

**What this means for the schema:** your Party/Account model needs a field for who is the book-of-record custodian for each account, separate from who the advisor of record is, separate from which system your firm treats as authoritative for positions. Conflating "who advises" with "who holds" is the single most common modeling mistake a newcomer makes, and it will surface the first time you try to answer "why doesn't our number match the custodian's."

---

## Part 2 — Clients, Accounts, and Ownership: The Model That Gets Rewritten

If there's one data model in this domain that gets whiteboarded, shipped, and then quietly rewritten within a year, it's this one. The naive version says: one client has one account. Reality immediately breaks that. A married couple might have individual accounts, a joint account, two IRAs, a trust account for their kids' education, and a small business account — and they think of themselves as one household, viewed together for reporting and billing, even though legally each account is a distinct registration with its own rules about who can act on it and who owns what.

The vocabulary that survives contact with reality separates four concepts that the naive model smashes into one. A **Party** is a person or legal entity — an individual, a trust, a corporation, an estate. An **Account** is a registration at a custodian, carrying a registration type: individual, joint tenants, an IRA variant (traditional, Roth, SEP), a trust account, a custodial account (like a UTMA/UGMA for a minor), or a corporate account. Ownership is not a single foreign key from account to party — it's a temporal, role-carrying relationship, because the same account can have an owner, a trustee, one or more beneficiaries, a custodian (in the UTMA sense, an adult managing assets for a minor), and an authorized agent who can place trades but doesn't own anything, all layered on the same account, all potentially changing over time as trustees are replaced or beneficiaries added. And a **Household** is a mutable, effective-dated business grouping that a firm defines for its own reporting and billing convenience — it is not a legal entity, and it can and will be redrawn as families divorce, remarry, or simply ask the advisor to bill things differently.

```mermaid
erDiagram
    PARTY ||--o{ ACCOUNT_PARTY : "has roles on"
    ACCOUNT ||--o{ ACCOUNT_PARTY : "has parties with roles"
    PARTY }o--o{ HOUSEHOLD : "belongs to (effective-dated)"
    ACCOUNT }o--|| CUSTODIAN : "held at"
    ACCOUNT }o--|| ADVISOR : "assigned rep of record"
```
*Caption: Party and Account are the nouns; AccountParty and Household are where the real complexity — and the real bugs — live.*

The reason this matters beyond tidiness is that ownership in this domain is an authorization surface, not just descriptive metadata. If your data model can't cleanly answer "can this person move money out of this account, and under what role," you have both a compliance problem and a UX problem — the trustee of a trust account has real, enforceable authority that a beneficiary doesn't, and a system that can't distinguish them will eventually let the wrong person do the wrong thing, or block the right person from doing something they're entitled to.

An illustrative sketch of a table shape that tends to survive:

```
Party(party_id, party_type [individual|trust|corporation|estate], legal_name, tax_id)
Account(account_id, custodian_account_number, registration_type, custodian_id, opened_date)
AccountParty(account_id, party_id, role [owner|trustee|beneficiary|custodian|authorized_agent],
             effective_start, effective_end, ownership_pct)
Household(household_id, name)
HouseholdMembership(household_id, party_id, effective_start, effective_end)
```

Notice that AccountParty and HouseholdMembership are both effective-dated, not simple joins. A trustee change, a beneficiary added at age 18, a household split after a divorce — all of these are business events that happen on a specific date, and if your table can't say "as of March 2019, who was the trustee," you cannot correctly reconstruct old statements or answer an auditor's question about who had authority when a disputed trade was placed.

**What this means for the schema:** never model account ownership as a single owner_id column. Model it as a temporal many-to-many relationship carrying a role, and treat Household as a separate, deliberately mutable grouping layered on top of legal ownership rather than a replacement for it.

---

## Part 3 — Securities, Identifiers, and Corporate Actions: What You Are Actually Storing

Every position, transaction, and price in this system points at an instrument, and instruments come in a handful of types you'll see constantly: equities, fixed income (bonds), mutual funds, ETFs, options, cash and cash equivalents, and alternatives (private funds, real estate, and similar less-liquid holdings). The interesting engineering problem isn't the type taxonomy — it's identity. The same instrument can be referred to by several different identifiers, none of which is a universal key you can just standardize on and forget.

**CUSIP** is a 9-character alphanumeric code, the traditional US/Canadian identifier, administered by CUSIP Global Services under license — it is proprietary, and redistributing CUSIP data generally requires a license, which is a real cost and compliance consideration if you're building a system that stores or displays them widely. **ISIN** is a 12-character global identifier, the dominant international standard, and for US securities it typically embeds the CUSIP within it. **SEDOL** is a 7-character identifier issued by the London Stock Exchange, mainly for UK and Irish securities. **FIGI** (Financial Instrument Global Identifier) is a 12-character identifier governed as an open standard by the Object Management Group, with Bloomberg operating the OpenFIGI service as founding sponsor — and critically, FIGI is openly licensed at no cost, which is the one clean, verifiable contrast worth remembering: FIGI is free and open where CUSIP and ISIN are proprietary and licensed. And a **ticker** is just the short symbol assigned by a listing exchange for trading purposes — it is not globally unique, the same ticker can mean different companies on different exchanges, or even the same company at different points in time after a symbol change.

The engineering consequence is that you cannot pick a "favorite" identifier and use it as your primary key for instruments. You need an effective-dated cross-reference table, because a single instrument can carry multiple identifiers simultaneously, an identifier's mapping to an instrument can change over time (tickers get reassigned after a delisting), and different upstream feeds — a custodian file, a pricing vendor, a trading counterparty — will each hand you a different identifier for the same underlying security.

```
Instrument(instrument_id, instrument_type, description, effective_start, effective_end)
InstrumentIdentifier(instrument_id, id_type [CUSIP|ISIN|SEDOL|FIGI|TICKER],
                      id_value, effective_start, effective_end)
```

Layered on top of instrument identity is the corporate action problem, which is where "just store the current state" stops working. Corporate actions come in three flavors: **mandatory** ones that apply automatically with no shareholder choice (cash dividends, stock splits and reverse splits, mergers, spin-offs, ticker changes, mandatory redemptions), **voluntary** ones requiring a shareholder election (tender offers, rights subscriptions), and **mandatory-with-choice** ones where something is definitely happening but the shareholder picks the form (a cash-or-stock dividend election). The ones that should worry you as a data modeler are the ones that retroactively rewrite history: a stock split doesn't just change today's share count, it changes the historical share count and cost-per-share for every prior lot, because performance and holdings history need to stay internally consistent across the split date. Spin-offs and mergers do something similar to cost basis, requiring an after-the-fact reallocation of what was originally paid for the security. A corrected or restated dividend is the same category of problem in miniature.

**What this means for the batch:** corporate actions can't be a simple "update position" operation — they need their own processing step in the nightly cycle, applied in a defined order, that adjusts historical lots and records exactly what adjustment was made and why, because someone will eventually ask "why did last year's cost basis on this position change" and "the corporate action engine did it" needs to be a traceable, replayable answer, not a mystery.

---

## Part 4 — Positions, Lots, and Cost Basis: Quantity Is the Easy Part

A **position** is the snapshot answer to "how much of this instrument does this account hold as of this date" — a single number per account per instrument per date. That's the easy part, and honestly the part most engineers assume is the whole problem. It isn't, because underneath every position sits a layer of **tax lots** — individual purchase events, each with its own acquisition date and its own cost basis, because when you eventually sell some of a position, which specific shares you're deemed to have sold determines the taxable gain or loss, and the tax code cares.

There are a few standard **lot relief methods** for deciding which lot gets sold when you don't sell the whole position: FIFO (first-in-first-out, sell the oldest lot first), specific identification (the client or advisor explicitly designates which lot to sell), and some brokers support LIFO or other methods. If no specific instruction arrives before settlement, brokers default to a standard method — commonly FIFO, with unknown-acquisition-date shares typically treated as sold first. This default matters enormously and should never be treated as an implementation detail you can skip — it's the difference between a client owing tax on a small gain versus a large one.

Cost basis reporting also splits securities into two buckets that matter for your schema: **covered** securities, generally those acquired after 2011, for which the broker is required to report cost basis to the IRS and the taxpayer on Form 1099-B, and **non-covered** securities acquired before the applicable phase-in, where the broker isn't required to report basis at all and the burden shifts entirely to the taxpayer. The critical rule here: unknown basis must never silently default to zero in your system. A zero-cost-basis assumption manufactures a phantom gain on every unit sold, and that is exactly the kind of quiet, plausible-looking bug that turns into a client-facing tax document error.

One more nuance worth knowing cold, because it's frequently misunderstood even by people in the industry: the **wash sale rule** disallows a tax loss when a security is sold at a loss and a "substantially identical" security is bought within 30 days before or after the sale — the disallowed loss gets folded into the cost basis of the replacement shares instead of being recognized immediately. The verified, concrete detail worth remembering: brokers are only required to track and adjust wash sales within the same account and for identical CUSIPs. They do not track wash sales across different accounts belonging to the same client, and they do not track "substantially identical but not identical" securities (say, two different S&P 500 index funds) — that broader tracking obligation falls on the taxpayer, not the broker's system. If you're modeling wash sale detection, scoping it to "same account, same CUSIP" isn't a shortcut — it's the actual regulatory boundary of what the broker's system is required to do.

The data shape that survives here is an append-only lot ledger, never an update-in-place table:

```
Lot(lot_id, account_id, instrument_id, acquisition_date, original_quantity,
    remaining_quantity, cost_basis_per_share, source_transaction_id,
    adjustment_reason [null | corporate_action | wash_sale], adjusted_from_lot_id)
```

Every lot traces back to the transaction that created it, and every adjustment traces back to the corporate action or wash sale event that modified it — you never overwrite a lot's original values, you append an adjustment record and let the current state be derivable. And on precision: share quantities need fractional-share-capable decimal types (many platforms now support fractional shares down to several decimal places), and cost basis and price fields need exact decimal arithmetic, never floating point — see the floating-point guide for why binary floating point corrupts values that must round-trip exactly through arithmetic. A one-cent rounding difference here isn't cosmetic; it's a reconciliation break waiting to happen.

**What this means for the schema:** positions are a derived, recomputable view over lots, not the primary record. If you can't regenerate every historical position correctly from the lot ledger plus its adjustments, the lot ledger is wrong, not the position.

---

## Part 5 — The Trade Lifecycle: Trade Date, Settlement Date, and the Append-Only Ledger

A trade moves through a fairly standard sequence: an **order** is placed, it gets one or more **executions** (fills, possibly partial or split across venues), those fills get **allocated** to specific client accounts if the order was placed in bulk across accounts, a **confirmation** goes out, the trade goes through **clearing**, and finally it **settles** — cash and securities actually change hands and legal ownership transfers.

```mermaid
sequenceDiagram
    participant Advisor
    participant BrokerDealer as Broker-Dealer
    participant Clearing as Clearing Firm
    participant Custodian
    Advisor->>BrokerDealer: Order
    BrokerDealer->>BrokerDealer: Execution / Fill
    BrokerDealer->>Advisor: Allocation to accounts
    BrokerDealer->>Clearing: Confirmation
    Clearing->>Custodian: Clearing & Settlement (T+1)
    Custodian->>Advisor: Position/cash updated
```
*Caption: trade date is when the deal is struck; settlement date, one business day later under T+1, is when it becomes real.*

The single most important distinction in this whole lesson is **trade date versus settlement date**. Trade date is when the transaction is agreed and executed. Settlement date is when the cash and securities actually change hands and ownership legally transfers. The current US standard, following an SEC rule adopted in February 2023 with a compliance date of May 28, 2024, is **T+1**: settlement occurs one business day after trade date, for most broker-dealer securities transactions. There is ongoing industry conversation about eventually moving to same-day settlement (T+0), but as of this writing there is no scheduled date or committed timeline for that — treat T+0 as a stated aspiration, not a planned migration, and don't let anyone convince you otherwise without a citation.

Why does this distinction matter so much to you as an engineer? Because every report, every cash balance, and every position snapshot has to declare which basis it's using, and mixing them silently produces exactly the kind of intermittent, maddening bug this domain is famous for: a trade executed today on trade-date basis already affects "what does this account hold," but the cash for it hasn't moved yet on a settlement-date basis, so a naive system that mixes the two bases will show impossible states — spending cash that hasn't arrived, or a position that both is and isn't there depending on which query touched it.

Trades occasionally need to be canceled or corrected — wrong price, wrong quantity, wrong account. The pattern that survives here is universal to this domain and worth internalizing early: never overwrite a posted transaction. Instead, post a reversing entry that cancels the original, then post a corrected replacement, both timestamped as of when the correction was actually made, while the effective (business) date can be backdated to when the trade should have been recorded. This is why the transaction ledger is bitemporal: every row carries both an effective date (the business reality it represents) and an entry timestamp (when the system actually recorded it). That combination is what lets you truthfully answer two different questions that people will absolutely ask you: "what did we believe on March 5th" (as-issued) and "what do we now know to be true as of March 5th" (as-restated) — and both answers need to be reconstructable from the ledger, not just the current best guess.

```
Transaction(transaction_id, account_id, instrument_id, transaction_type,
            trade_date, settlement_date, quantity, price,
            effective_date, entry_timestamp,
            reverses_transaction_id [nullable])
```

**What this means for the batch:** a correction is two new rows, never a mutation of an old one, and any report or balance calculation must explicitly declare "as of what entry_timestamp" it's evaluating, or it silently becomes non-reproducible the moment someone issues a correction.

---

## Part 6 — Portfolio Accounting: The Engine Room and the Overnight Cycle

Portfolio accounting applies a familiar idea — every transaction has two sides — to a portfolio ledger: a purchase debits cash and credits a position, a dividend credits cash and reduces an accrual, and so on. Two numbers matter constantly: **market value**, what a position is worth right now at current prices, and **book value** (or cost basis), what was actually paid for it — the difference is unrealized gain or loss, "unrealized" because nothing has been sold yet to lock it in.

Income doesn't arrive continuously in real life, but accounting needs to represent it continuously, which is what **accruals** are for: interest and dividends are earned day by day even though they're paid periodically, so the system accrues a daily estimate of income owed and true it up when the actual payment lands. This creates a real choice point — **cash basis** reporting (recognize income only when actually received) versus **accrual basis** reporting (recognize income as it's earned) — and which one a given report or statement uses needs to be explicit, the same way trade date versus settlement date needs to be explicit.

Valuation deserves its own subsystem, not just a "price lookup." Prices come from multiple sources with a defined hierarchy (a primary pricing vendor, a fallback vendor, a manual override for illiquid or alternative assets), and any given day a price might be stale (last available, not today's) or simply missing. The system needs to record which price was actually used for a given valuation and where it came from — not just the number — because when a reconciliation break traces back to "the market value doesn't match," the first diagnostic question is always "was this priced off the same source, the same day, as the other side."

All of this feeds into computing **NAV** (net asset value) — total assets minus liabilities, the bottom-line worth of the portfolio — and drives income and expense posting for the period.

The nightly batch cycle is the physical manifestation of all of this, and it runs in a strict order for a reason: **load** the day's incoming data (custodian files, trades, prices), **post** transactions to the ledger, **apply corporate actions** (which must happen before pricing, since a split changes the share count that gets priced), **price** all positions, **accrue** income, **value** the portfolio (compute market value, book value, NAV), **reconcile** against the custodian's independent view, and **close** the business date. Reconciliation here is not a report generated afterward for someone to glance at — it is a **gate**: if the firm's independently-computed book of record doesn't match the custodian's file within tolerance, that business date does not close, and everything downstream (billing, performance, client statements) that depends on a closed business date has to wait.

```mermaid
flowchart TD
    A[Load: custodian files, trades, prices] --> B[Post transactions]
    B --> C[Apply corporate actions]
    C --> D[Price positions]
    D --> E[Accrue income]
    E --> F[Value portfolio: MV, book value, NAV]
    F --> G{Reconcile vs custodian}
    G -- match within tolerance --> H[Close business date]
    G -- break --> I[Break queue: does not close]
```
*Caption: reconciliation is a gate in this pipeline, not a report generated after the fact.*

Two engineering properties matter enormously for this cycle. First, **idempotent reruns**: a batch step will fail and need to be rerun — a network blip, a bad price feed, a server restart — and rerunning it must produce exactly the same result, not double-post transactions or double-apply a corporate action. Second, the unit of work is **per-account, per-business-date state**: the cycle needs to track, discretely, which accounts have successfully completed which steps for which business date, so a failure in one account's corporate action processing doesn't silently corrupt or block a thousand unrelated accounts, and a rerun can resume exactly where it left off rather than reprocessing everything.

**What this means for the schema:** every batch step needs an idempotency key (typically account + business_date + step_name), and "business date" needs to be a first-class column on nearly everything, not an assumption derived from a timestamp — the batch runs at 2am but represents yesterday's business date, and every downstream number needs to be unambiguous about which one it's stamped with.

---

## Part 7 — Performance and Reporting: One Number, Every Screen

Performance measurement answers "how did this portfolio do," but there are two honestly different questions hiding inside that one word, and this domain has two honestly different answers. **Time-weighted return** measures how well the portfolio's holdings performed, independent of when money was added or withdrawn — it isolates the investment decisions themselves. **Money-weighted return** (also called IRR, internal rate of return) measures the client's actual dollar experience, which is affected by the timing and size of their deposits and withdrawals. Neither is "the real number" — they answer different questions, and describing them as measurement mechanics (not as advice about which is better) is the honest framing: a manager's skill is usually evaluated time-weighted, while a client's lived experience of their account is money-weighted.

**Benchmarks and indices** are reference data that has to be licensed and treated with the same rigor as instrument identifiers — an index's composition changes over time, so a benchmark comparison needs an effective-dated reference, not a single static snapshot. Attribution — breaking down a return into "how much came from this sector, this security, this decision" — sits conceptually on top of this, decomposing the same time-weighted return into its contributing pieces.

**GIPS** (Global Investment Performance Standards) is worth knowing about even though it's voluntary: it's an ethical framework, administered by the CFA Institute, for calculating and presenting investment performance so that prospective clients can compare firms on an apples-to-apples basis. The 2020 edition is the current one, and firms across roughly fifty markets claim compliance with it. Claiming GIPS compliance is not a marketing checkbox — it imposes real obligations on your code and your records: specific calculation methodologies, specific disclosure requirements, and specific record-retention practices that your reporting engine needs to be built to support if your firm claims it.

The recurring client-facing artifact is the **statement**, typically produced on a quarterly cycle (with many firms also offering more frequent online views), and the architectural problem this domain runs into constantly is "the same performance number needs to be identical everywhere it's shown" — on the advisor's dashboard, on the client's mobile app, on the printed quarterly statement. The fix that survives is to compute performance once per business date into an immutable, versioned results table, and have every surface — dashboard, app, PDF generator — read from that same table rather than recomputing it independently with slightly different logic or slightly different data timing. Rendered statements themselves get archived as documents of record — the exact PDF that was sent to a client needs to be retrievable years later, independent of whatever the current reporting engine would produce if asked to regenerate it today.

```
PerformanceResult(account_id, business_date, period_type, calc_version,
                   time_weighted_return, money_weighted_return, computed_at)
```

**What this means for the schema:** performance is not a live query — it's a batch-computed, versioned, append-only fact table keyed by account and business date, and every consumer reads from it rather than recomputing, which is the only way to guarantee the number on the phone matches the number on the printed statement mailed the same week.

---

## Part 8 — Fees, Billing, and Revenue: The Quietest Precision Requirement in the Codebase

Advisory fees are usually structured as a percentage of assets under management, but the shapes vary in ways that matter to your billing engine: a **flat** rate applied to the whole balance, a **tiered schedule with breakpoints** (say, one rate on the first tier of assets, a lower rate on the next tier, and so on), or a **blended** rate that's been pre-negotiated as a single effective percentage. The critical distinction the client agreement decides, and which your billing code must respect exactly: in a tiered schedule, does each tier's rate apply only to the marginal dollars within that tier, or does the whole balance get billed at whatever the top tier's rate works out to as a blended average? Getting this backwards doesn't just misbill by a rounding error — it can misbill by a meaningfully different dollar amount.

Firms bill either **in advance** (charging for the upcoming period based on current assets) or **in arrears** (charging after the period, based on how things stood). The valuation basis compounds this choice: billing can be based on the account's **period-end balance** or its **average daily balance** over the period — and average daily balance billing directly couples your billing engine's correctness to the correctness of every single day's close in the nightly cycle, because a wrong valuation on any one day pollutes the whole period's average.

Households complicate billing the way they complicate everything else: fees often get calculated once at the household level (aggregating balances across a family's accounts to hit better breakpoints) and then need to be allocated back down to the individual accounts that actually get charged, pro-rata to each account's share of the household total. This is where a genuinely important, easy-to-get-wrong requirement shows up: the pro-rata allocation needs an explicit rounding rule — commonly a **largest-remainder method** — so that the individually rounded per-account fees sum to exactly the household total fee, penny for penny, rather than being off by a cent due to independent rounding. A client noticing their statement's line items don't sum to the total is a trust-eroding bug, not a cosmetic one.

Accounts also open and close mid-period, or change fee schedules mid-period, which requires **mid-period prorating** — computing a partial-period fee based on the fraction of days the account was actually subject to a given schedule. And **fee netting and advisor payout** — how much of the collected fee actually goes to the advisor who services that account, versus the firm — depends on effective-dated advisor assignments, the same temporal pattern you saw with account ownership: an advisor reassignment needs to know, as of any given billing period, who was actually assigned.

The non-negotiable durability requirement across all of this: an invoice generated eighteen months ago needs to be exactly reproducible today, which means you store the inputs and the fee schedule *version* that were used at the time, not just the resulting dollar figure and a pointer to "whatever the current fee schedule says."

```
FeeSchedule(schedule_id, version, tier_definitions_json, marginal_or_blended, effective_start, effective_end)
BilledFee(bill_id, household_id, account_id, period_start, period_end,
          schedule_id, schedule_version, valuation_basis, gross_fee, allocated_fee, computed_at)
```

**What this means for the schema:** decimal arithmetic everywhere, no exceptions — this is the one corner of the whole domain where a floating-point rounding artifact turns directly into a wrong dollar amount on a client's bill, which is the single fastest way to erode trust in a wealth management platform.

---

## Part 9 — Data Flows, Files, and the Vendor Landscape

If the nightly batch cycle is the engine room, the custodian feed is its heartbeat. Every business day, custodians send files — by SFTP, typically overnight — covering positions, transactions, cash movements, prices, corporate actions, and demographic/cost-basis data. Your firm's job is to independently build its own book of record from the transaction stream throughout the day, and then reconcile that independently-built picture against the custodian's position file when it lands — proving, every single day, that two separately derived views of reality agree.

These files are frequently **fixed-width, positional formats** — not JSON, not even CSV — structured with a header record, a series of detail records, and a trailer record carrying control totals (a count of records, a sum of some key figure) that the receiving system checks against what it actually parsed. This is defensive parsing by design: the file format expects you to hard-fail the whole file if the control totals don't match what you counted, rather than silently accepting a truncated or corrupted file and coercing whatever partial data you got into your system. A file that arrives short by one record and gets processed anyway is exactly how a reconciliation break becomes a mystery three weeks later instead of an alert the next morning.

Two messaging standards show up constantly and are worth knowing at a conceptual level, because they cover different stages of the trade lifecycle and get confused for competitors when they're actually complementary. **FIX** (Financial Information eXchange) is the real-time, pre-trade-and-trade protocol — orders, executions, quotes — moving at high volume between brokers, venues, and counterparties. **SWIFT** operates downstream of that, in the post-trade world: settlement instructions, custody and asset-servicing messages, corporate action notifications, typically in more of a batch or store-and-forward pattern rather than FIX's real-time order routing. Think of FIX as covering "the deal is happening right now" and SWIFT as covering "now let's actually settle and service what was agreed."

The system categories you'll encounter, stated neutrally with no ranking implied: **portfolio accounting and reporting** (Orion, Envestnet | Tamarac, Addepar, Black Diamond, SS&C Advent are recurring names), **custody and clearing** (Schwab, Fidelity/National Financial Services, Pershing), **CRM** (Redtail is the wealth-management-specific recurring name), **trading and rebalancing** (often integrated into the portfolio accounting platforms named above), **data aggregation** (Addepar is particularly associated with aggregating complex and alternative holdings), and **TAMPs** (Envestnet, AssetMark, GeoWealth). None of these names should be read as an endorsement or a market-share claim — they're the recognizable, well-established players you'll hear referenced in a requirements meeting.

The engineering discipline that ties this whole part together: ingestion needs to be **idempotent** (reprocessing the same file twice must not double-post anything), **replayable** (you can re-run a historical file against a fixed system state to debug a discrepancy), **alerted** (a missing or malformed file triggers a human-visible alert, not a silent skip), and **quarantined** (a file that fails its control-total check gets set aside for investigation, not partially applied).

**What this means for the batch:** treat every incoming custodian file as untrusted input with a cryptographic-strength expectation of completeness — verify the trailer control totals before you touch a single detail record, and design the failure mode to be "stop and alert," never "do your best and move on."

---

## Part 10 — Engineering Judgment in a Regulated Shop

Everything in this guide has been building to one idea: reconciliation is the core discipline of this industry, and understanding it deeply is what separates an engineer who's read about wealth management from one who's actually useful in the role. The mechanical shape of a reconciliation is always the same: two independently derived views of the same reality, a match key that lets you pair up corresponding records between them, a configured and audited tolerance (a fraction of a cent might be acceptable rounding noise; a dollar is not), and — when things don't match — a **break lifecycle**: detect the discrepancy, categorize it (timing difference, pricing difference, a missed corporate action, genuine data error), assign it to someone responsible, investigate it, resolve it with a documented root cause, and close it. A mature shop tracks break volume and aging the way a software shop tracks open bugs, because an unexplained break sitting open for a week is a red flag at exactly the level a stakeholder cares about.

This is also why "eventually consistent" — a perfectly respectable default in a lot of distributed systems work — is the wrong instinct here for anything touching a cash balance or a position. The industry default is to design for **detectability over availability**: it's acceptable, even preferred, for a system to refuse to show a number (or to flag it as unreconciled) rather than show a plausible-looking number that might be wrong. A stale-but-labeled-stale balance is fine; a fresh-looking but silently-wrong balance is a trust failure waiting to happen.

Auditability runs through everything, described here qualitatively rather than with specific numbers, because retention periods and thresholds genuinely do change and any specific figure you memorize today risks being stale tomorrow: broker-dealers and RIAs are subject to books-and-records obligations under the Exchange Act and the Advisers Act respectively, requiring firms to retain records sufficient to reconstruct their business activity for regulatory examination — the exact retention periods are the kind of detail you check against current regulatory guidance rather than assert from memory. The regulatory landscape above the code includes the fiduciary duty RIAs owe under the Advisers Act, Regulation Best Interest for broker-dealers (in force since June 30, 2020, and still an active FINRA exam priority), Form ADV (the disclosure filing RIAs make — Part 1 structured firm data, Part 2 a narrative brochure disclosing fees and conflicts), and KYC/AML obligations under the Bank Secrecy Act framework — again, described conceptually here rather than with specific thresholds, which change and should be checked against current guidance rather than assumed.

PII discipline in this domain is elevated even by general software standards, because the data includes tax identifiers, account numbers, and full financial pictures of real people, and firms maintain **information barriers** — deliberate restrictions on who inside the firm can see non-public information about a given client or a pending corporate transaction, enforced in both process and, where it matters, in the access-control model of the systems themselves.

Practically, this all shapes how change gets made in these shops: expect real **change control** (deployments reviewed and approved, not shipped ad hoc), **masked lower environments** (test and staging environments use synthetic or de-identified data, never real client PII), and a deliberate avoidance of releasing changes around **month-end and quarter-end**, because that's exactly when statement generation, billing, and performance reporting are running under the most load and the least tolerance for a new bug.

**How to be genuinely useful in month one, with zero prior wealth management experience:** ask "which system is the book of record" on day one. Ask what the current open reconciliation breaks look like and how they get triaged — that conversation alone will teach you more about the real architecture than a week of documentation. Volunteer for anything touching the nightly batch cycle, because that's where the domain's real constraints live, and where your general distributed-systems instincts (idempotency, replayability, clear failure modes) translate directly and are immediately valuable, even without industry-specific knowledge.

---

## How to talk about this honestly on a call

You don't have wealth management experience, and the honest, confident way to say that is neither to inflate it nor to apologize for it. Something like: "I don't have direct wealth management industry experience, but I've studied how the data actually works in this space — the reason positions, transactions, and custodian files all have to reconcile every night, why cost basis is tracked at the lot level rather than the position level, why trade date and settlement date have to be kept separate everywhere. I understand the shape of the problem, and I know the specific vocabulary I'd need to map onto your systems in the first few weeks." That sentence does three things at once: it's truthful about the gap, it demonstrates you didn't just skim a glossary, and it gives the interviewer something concrete to probe — which is exactly what you want, because this guide has given you real depth to stand on if they do.

If they ask a follow-up you don't know — a specific vendor's API quirk, a specific regulatory citation — the same honest instinct applies: say what you know for certain (the general mechanism), flag what you'd verify before relying on it (the specific number or citation), and don't fill the gap with a confident guess. That instinct — "I know the shape, I'd check the specific number before I'd bet code on it" — is itself a signal of exactly the engineering judgment this industry needs, because it's the same discipline this whole guide has been describing: never assert a specific figure you haven't verified, and design your system, and your answers, so that being wrong is detectable rather than silent.
