Wealth Management Domain. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/high-level-lesson.md)
5. [Industry Map](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L01-industry-map.md)
6. [Clients Accounts Ownership](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L02-clients-accounts-ownership.md)
7. [Securities And Identifiers](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L03-securities-and-identifiers.md)
8. [Positions Lots Cost Basis](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L04-positions-lots-cost-basis.md)
9. [Trade Lifecycle Settlement](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L05-trade-lifecycle-settlement.md)
10. [Portfolio Accounting](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L06-portfolio-accounting.md)
11. [Performance And Reporting](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L07-performance-and-reporting.md)
12. [Fees Billing Revenue](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L08-fees-billing-revenue.md)
13. [Data Flows And Vendors](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L09-data-flows-and-vendors.md)
14. [Engineering Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/lessons/L10-engineering-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/wealth-management-domain/dictionary.md)


Part 1. Index.

Wealth Management for Engineers.

This is a domain guide for an engineer with no finance background who has just joined (or is about to join) a wealth management team, the kind of shop that runs portfolio accounting, custody feeds, billing, and client reporting for advisors and their clients. It is not investment advice, it recommends no securities or strategies, and it has nothing to say about markets. It exists to teach the nouns, the data shapes, and the operational rhythm well enough that you can read an unfamiliar codebase in this domain and know what it's protecting against.

The engineering thesis running through all ten lessons: everything of consequence in this domain traces back to reconciliation, two independently derived views of the truth (a custodian's file vs. your own ledger, a report vs. the accounting engine) compared, tolerance checked, and either matched or turned into an investigated break. The overnight cycle is the batch spine that makes that possible: a strict, per business date, idempotent sequence of load becomes post becomes price becomes accrue becomes value becomes reconcile becomes close. And the audit trail, append only, bitemporal, never overwritten, is what lets any number from any prior date be reproduced exactly, which is the actual meaning of "books and records" in a regulated shop.

Start here./dictionary.md, the highest value file here: a flat glossary of every term you'll hit in your first month (CUSIP, NAV, T+1, GIPS, wash sale, householding.) with plain definitions, so you can look a term up in five seconds instead of hunting through lessons./rubric.md, how to self check whether you actually understand a concept, not just recognize the term./concepts.md, the small set of load bearing ideas (reconciliation, bitemporal data, business date as unit of work) restated at a glance./high level lesson.md, the one page version of the whole guide, for a skim before a meeting./tools.md, the vendor and system categories you'll hear named in standups./debug.md, how to triage the recurring failure classes (trade date/settlement date mixups, stale prices, reconciliation breaks) when something looks wrong.

The ladder.

Companion guides./data modeling/ index.md, the party/account/role and bitemporal patterns here are specific applications of general data modeling technique./sql server/ index.md, many portfolio accounting engines are built on SQL Server; useful for the storage layer under L04 and L06.
relational databases, normalization and temporal table fundamentals behind the account/party/lot models./data engineering warehousing/ index.md, the overnight custodian file ingestion in L09 is a batch ETL pipeline in miniature./reporting and analytics backend/ index.md, the "compute once, read everywhere" results table pattern in L07 is a general reporting backend discipline./billing and subscriptions/ index.md, advisory fee billing in L08 shares proration, rounding, and invoice reproducibility concerns with subscription billing./floating point/ index.md, why decimal, not float, is non negotiable for cost basis, NAV, and fees throughout this domain./time clocks timezones/ index.md, trade date vs. settlement date vs. business date in L05 and L06 is this guide's version of the clocks and timezones problem./background jobs/ index.md, the nightly cycle in L06 is a scheduled, idempotent, per key batch job at heart./privacy compliance law/ index.md, PII discipline, information barriers, and books and records obligations touched on in L10.


Part 2. Rubric.

Rubric, Wealth Management for Engineers.

A self rating instrument, levels 1, 10, mapped to the ten rungs in concepts.md.

How to use it. Domain knowledge does not show up in a code review; it shows up in a meeting. So every level here is anchored to a behavioural observable, something you either can or cannot do in front of a portfolio operations analyst, a compliance officer, or a whiteboard, unaided and without stalling. Rate yourself at the highest level where you clear the observable cleanly. If you have to look something up mid sentence, you are not at that level yet.

Honest calibration note. Levels 1, 3 are reachable in a weekend of reading. Levels 4, 6 need contact with a real book of record. Levels 7, 9 come from shipping in the domain. Level 10 comes from having been on the hook when the batch didn't finish.

Scope reminder. This rubric measures domain and systems understanding only. Nothing in it assesses, or requires, the ability to give investment advice, which is out of scope for the guide and for the role.

Level 1, Oriented.

Can, unaided: Say what a wealth management firm does and name the three roles that are never the same party, the advisor who instructs, the custodian who holds, and the platform that records. Read a job description in the sector without needing a glossary open.

Cannot yet: Distinguish an RIA from a broker dealer, or say who a trust company is. Explain where any given number on a client statement comes from.

Observable: In a kickoff meeting, follows a conversation about "the custodian feed" without silently assuming it means an internal service.

Level 2, Knows the Map.

Can, unaided: Draw the industry flow on a whiteboard, RIA, broker dealer, custodian, clearing firm, transfer agent, trust company, TAMP, with the money and instructions pointing the right way. State why Wilmington is a trust and custody centre in terms of Delaware trust law and the Court of Chancery. Ask "which system is the book of record for positions?" as a first question.

Cannot yet: Model account ownership. Say what arrives in the nightly file.

Observable: Correctly places the employer's own product inside the industry diagram, unprompted, on day two.

Level 3, Models Ownership and Instruments.

Can, unaided: Sketch a Party / Account / AccountParty / Household model with roles and effective dates, and defend it against "why not just an OwnerId?" Name the common registration types and why a trust account is not a person's account. Explain why identifiers need a cross reference table rather than a favourite, and name the licensing distinction between CUSIP/ISIN and FIGI.

Cannot yet: Reason about tax lots. Anticipate what a corporate action does to history.

Observable: In a data model review, catches a proposed Account.OwnerId column and explains the joint account and trust cases before the analyst has to.

Level 4, Understands Lots and Basis.

Can, unaided: Distinguish a position from a holding snapshot and say why both tables exist. Walk a partial sale through FIFO and through specific identification and produce different realized gains. State what a wash sale is, and, the sharp bit, that brokers are only required to track it within the same account for identical CUSIPs. Explain why unknown cost basis must be displayed as unknown, never as zero.

Cannot yet: Reason about accruals or the valuation chain. Predict which batch step a break came from.

Observable: When a product owner asks for household wide wash sale tracking, immediately flags that this exceeds what the custodian file provides and asks where the data would come from, rather than estimating the ticket.

Level 5, Fluent in the Trade Lifecycle.

Can, unaided: Name the stages from order to settlement. State that T+1 is the current US standard and that settlement is one business day after trade date, and decline to assert a T+0 date because none is scheduled. Explain the as of trade and why transactions are append only with both an effective date and an entry timestamp.

Cannot yet: Design the overnight cycle. Explain the difference between time weighted and money weighted return.

Observable: Asks "is that trade date or settlement date?" in a requirements meeting, without being prompted, before the spec is written, and can say what breaks if the two are mixed on one screen.

Level 6, Reads the Engine Room.

Can, unaided: Trace a dividend from declaration through accrual, payment, cash posting, and its effect on market value and on income. Distinguish market value from book value, cash basis from accrual basis. Explain why a price source hierarchy exists and why every valuation must record the price it used and where it came from. Name the ordered steps of a nightly cycle and say which one is a gate rather than a report.

Cannot yet: Own the correctness of a reporting surface. Design a fee schedule engine.

Observable: Diagnoses "the screen and the statement disagree" as a price source or as of time question rather than an arithmetic bug, and asks for the price provenance record first.

Level 7, Owns a Reporting Surface.

Can, unaided: Explain time weighted vs money weighted return to a non technical stakeholder, including why each is the honest answer to a different question, without implying either is a recommendation. Describe GIPS accurately as a voluntary CFA Institute standards regime (2020 edition current) and say what claiming compliance implies for record retention and methodology. Architect "one number everywhere", computed once per business date into an immutable, versioned results table that every surface reads.

Cannot yet: Build billing to audit standard. Own an inbound vendor integration.

Observable: In a design review, rejects a proposal that recomputes returns per request, and explains the failure in terms of a client seeing two different numbers in the same afternoon.

Level 8, Builds to Audit Standard.

Can, unaided: Implement a tiered fee schedule and know to ask whether the agreement specifies marginal tier or blended rate application. Handle advance vs arrears, average daily balance vs period end, householded breakpoints with pro rata allocation whose parts sum exactly to the whole, and mid period prorating. Store every fee with its inputs and schedule version so an eighteen month old invoice is reproducible. Insist on decimal in every money path and explain the failure mode with reference to floating point.

Cannot yet: Design a reconciliation from scratch. Navigate change control and compliance constraints without hand holding.

Observable: Volunteers, before writing code, that the largest remainder allocation and rounding rule is a business decision needing sign off, and gets it in writing.

Level 9, Owns the Pipeline.

Can, unaided: Read an unfamiliar fixed width custodian layout, identify record types, as of date, and control totals, and specify which fields must hard fail the file rather than coerce. Design idempotent, replayable file loading keyed on custodian/type/business date/sequence, with non arrival alerting and quarantine. Describe FIX as pre trade/trade and SWIFT as post trade messaging, correctly, as complementary stages. Name the vendor categories and the recognizable systems in each, neutrally, with no ranking and no market share claims.

Cannot yet: Set reconciliation tolerance policy or lead break resolution design. Be the person others ask about the domain.

Observable: When told the 2am file arrived at 6am, describes exactly which downstream steps are blocked and what operations will see, from memory, without opening the runbook.

Level 10, Domain Engineer.

Can, unaided: Design a reconciliation end to end, the two independently derived sources, the match key, the tolerance and its justification, the break record and its categories, the routing, and the closure workflow, and argue the tolerance in front of operations. Explain why "eventually consistent" is the wrong default for a cash balance and why refusing to publish unbalanced books is correct behaviour. Work inside books and records, fiduciary/Reg BI, KYC/AML, and PII constraints while correctly refusing to quote a retention period or threshold from memory. Plan releases around month end and quarter end cycles as a matter of course.

Cannot yet: (Nothing in this guide's scope. Beyond here lies firm specific and product specific depth, and specialist areas such as alternatives, derivatives, and multi currency, which have their own operational literatures.)

Observable: Is the person in the design review who asks "what does operations see at 7am when this fails?", and the room recognises it as the right question. Junior engineers bring domain questions here before they bring them to the business analyst, and the answers hold up.

Quick self check.

If you can do all of the following without notes, you are functioning at Level 5 or above and are safe in a requirements meeting:
Distinguish trade date from settlement date, and state the current T+1 standard without inventing a T+0 date.
Say who holds the assets and who merely instructs.
Explain why the transaction table is append only.
Name what a break is and who owns it.
Say why cost basis is decimal, provenanced, and sometimes legitimately unknown.


Part 3. Concepts.

Concepts, Wealth Management for Engineers.
What this guide is. A domain map for a working engineer who is about to build or maintain software inside a wealth management firm. It explains what the nouns mean and what each one implies for your schema, your batch, and your reconciliation.
What this guide is not. It is not investment education and it is not investment advice. Nothing here recommends a security, a strategy, an allocation, a product, or a provider. Where a concept could be misread as advice, it is described strictly for the purpose of modeling data and systems. Vendors are named descriptively, as systems you will meet, with no ranking or endorsement.
Regulation moves. Specific rules, thresholds, and retention periods change. Where this guide states a specific, it is one that was verified; everywhere else it describes the mechanism and tells you to check the current source. Never quote a rule number from memory in a requirements meeting.

The engineering thesis.

Most software domains are about producing a result. This one is about proving a result.

The defining technical discipline in wealth management is reconciliation: demonstrating, every single business day, that two systems which ought to agree actually do agree, your book of record against the custodian's, your positions against your transactions, your cash ledger against the cash the bank says is there, and having a defined, auditable process for the cases where they don't. Those cases are called breaks, and a firm is judged more by how it handles breaks than by how few it has.

Three structures fall out of that and dominate every architectural decision you will make:
The overnight batch cycle. Files arrive from custodians and market data providers in a window overnight. They are loaded, posted, valued, reconciled, and the books are closed, before advisors log in and before statements run. The window is not negotiable. It is the hardest real time constraint in a domain that has no real time UI requirements at all.
The position / transaction / valuation triangle. Positions must be derivable from transactions. Valuations must be explainable from positions and prices. If any leg of that triangle is maintained independently rather than derived, the triangle stops closing and you will spend your career reconciling your own system to itself.
The audit trail. Financial records are append only in practice. You do not update a transaction; you reverse it and re post it. You do not fix yesterday; you post an as of correction that is visible as a correction. "Last write wins" is a data loss bug here, not a concurrency strategy.

An engineer who internalizes those three things is immediately more useful to a wealth management team than one who knows more about distributed systems. In fact the distributed systems instinct, favor availability, accept eventual consistency, reconcile later, is often exactly the wrong instinct, because "reconcile later" is already a staffed operational department with a service level agreement, and your job is to give it less work, not more.

A fourth theme runs through every rung: precision is correctness. Money is decimal, never binary floating point. Share quantities carry fractional precision that varies by instrument type. Rounding rules are business rules, not implementation details, because a one cent rounding difference between your system and the custodian's is a reconciliation break and someone will open a ticket about it. See floating point for why, and treat any double in a money path as a defect.

Companion guides. This guide is domain knowledge; it deliberately does not teach the engineering craft it leans on. For the modeling work in Rungs 02, 04, read alongside data modeling and domain driven design. For the storage and query side of a book of record, relational databases, sql server, and query optimization. For the overnight cycle itself, background jobs, data engineering and warehousing, and reporting and analytics backend. For fee calculation, billing and subscriptions. For the regulated shop realities in Rung 10, privacy and compliance law, data privacy and PII lifecycle, authorization, and incident response.

How to use the ladder. Rungs 01, 03 are vocabulary and shape, you can read them in an evening and stop being lost in a meeting. Rungs 04, 06 are where the real modeling difficulty lives and deserve slow reading. Rungs 07, 09 are the surfaces the business actually sees and buys. Rung 10 is judgment, and is the one that makes you a colleague rather than a contractor.

Rung 01, Beginner The Industry Map: Who Holds the Money and Who Just Has Opinions About It.

Cluster: Registered investment advisers (RIAs), broker dealers, custodians, trust banks and trust companies, asset managers, TAMPs, transfer agents, clearing firms, and the direction that money, securities, and instructions actually flow between them. Why Wilmington, Delaware is a trust and custody centre. What a "wealth management platform" is physically made of.

Handle: Draw the flow on a whiteboard from memory, advisor instructs, custodian holds and settles, clearing firm clears, transfer agent registers, your platform records and reports, and correctly place your employer's system inside it. When someone in a meeting says "we'll get that from the custodian," you should already know whether that is plausible.

The single most clarifying distinction in the whole industry is between the party that holds the assets and the party that advises on them. An RIA is a firm registered under the Investment Advisers Act of 1940 (or its state equivalent), owes clients a fiduciary duty, and typically charges a fee, often based on assets under management, rather than commissions. It generally does not hold client money. A custodian does: it keeps cash and securities in safekeeping, settles trades, maintains the record of ownership, and produces statements. The separation is deliberate and structural, the advisor can instruct but not abscond. Names you will meet on the custody side include Schwab, Fidelity (National Financial Services), and Pershing (part of BNY); several of them also act as clearing firms, handling back office clearing and settlement on behalf of broker dealers. A broker dealer is SEC registered and a FINRA member and executes transactions for clients or for its own account. A transfer agent is a separate regulated role again: it maintains the issuer's official register of holders and processes transfers and distributions. A TAMP (turnkey asset management platform) is an outsourced bundle, portfolio construction, trading and rebalancing, performance reporting, tax management, sold to advisory firms and billed as a fee; Envestnet, AssetMark, and GeoWealth are named examples of the category. A trust company is chartered specifically for fiduciary powers: it can act as trustee or executor, and often provides custody too.

Wilmington's concentration is not an accident of geography. Delaware has a long established and sophisticated body of trust law, a specialized Court of Chancery that hears these disputes with real expertise, and a legislature that has kept trust structures flexible and durable. That legal infrastructure, plus more than a century of institutional history in the city, produced a dense local supply of trust and corporate services expertise, the same dynamic that made Delaware the default corporate charter jurisdiction. If you are contracting into a Wilmington shop, expect trust accounts and fiduciary registrations to be first class citizens of the data model rather than an edge case bolted on later.

What this means for the schema. A "wealth management platform" is rarely one system. It is a portfolio accounting engine (the book of record), a CRM, a reporting/statement generator, a trading and rebalancing tool, a billing module, and a document vault, stitched together by nightly file transfers. Your first architectural question at any new firm is not "what's the stack," it is "which system is the book of record for positions, and which one is downstream of it?" Every integration bug you will chase for the next year is a disagreement about that answer.

Rung 02, Novice Clients, Accounts, and Ownership: The Model That Gets Rewritten.

Cluster: Households, clients, legal entities, account registrations (individual, joint, IRA and its variants, trust, custodial, corporate), beneficial ownership, advisors and reps of record, and why "one client, one account" is a schema with a twelve month shelf life.

Handle: Model a family, two spouses, a joint account, two IRAs, a revocable trust, and a custodial account for a minor, such that the billing module, the statement generator, and the performance report can each ask their own question of it without a special case. Then explain to an operations analyst why the account registration is a different thing from the client.

The naive model is. It dies on contact with reality. A joint account has two owners. A trust account is owned by the trust, a legal entity, whose trustee may be a trust company and whose beneficiaries are people who do not own it. A custodial account is registered to a minor but controlled by an adult until an age of majority that varies. An IRA is owned by one person but has named beneficiaries who matter enormously at exactly one moment. And the firm bills, reports, and thinks in households, a grouping that is a business construct, not a legal one, and that changes when people marry, divorce, or die.

The shape that survives is roughly: a Party (person or legal entity) with a type; an Account with a registration type that encodes the legal form of ownership; and an explicit AccountParty relationship table carrying a role, owner, joint owner, trustee, beneficiary, custodian, authorized agent, interested party, plus effective dating. Households sit above accounts as a separate, mutable grouping with its own effective dates, because a household is what you bill and report on, and it must be reconstructible as of a past date when someone asks why last quarter's invoice looked different.

What this means for the schema. Ownership is a temporal many to many with roles. Bake that in on day one; retrofitting it means rewriting billing, reporting, and entitlements simultaneously. It is also an authorization problem, who may see an account is derived from these same relationships, so this table is security critical, not just descriptive (see authorization and multi tenancy).

Rung 03, Novice Securities and Instruments: What You Are Actually Storing.

Cluster: Instrument types (equity, fixed income, mutual fund, ETF, option, cash, alternatives), identifiers (CUSIP, ISIN, SEDOL, ticker, FIGI), the instrument master, and corporate actions as the mechanism that mutates history.

Handle: Explain to an analyst why you are building a cross reference table instead of picking one identifier, and name the licensing reason CUSIP cannot simply be splashed across a public facing API.

An instrument master is the reference data table every other table points at. Its hard problem is identity. A ticker is assigned by a listing exchange for trading convenience and is emphatically not a stable global key, the same symbol can mean different companies at different times or on different exchanges. A CUSIP is a 9 character identifier for US and Canadian securities, administered by CUSIP Global Services; critically for you, it is proprietary and licensed, so redistributing it generally requires a licence, a fact that will surface as a legal constraint on your API design, not a technical one. An ISIN is the 12 character global standard, country prefixed, and for US securities typically embeds the CUSIP. A SEDOL is a 7 character identifier issued by the London Stock Exchange for UK/Irish and other securities. FIGI is a 12 character open standard governed by the Object Management Group, with Bloomberg operating the OpenFIGI service as founding sponsor; its distinguishing practical property is that it is openly licensed at no cost, unlike CUSIP and ISIN.

So: no favourite. You need Instrument with an internal surrogate key, and. Effective dating is not optional, because identifiers change, tickers are reassigned, CUSIPs change on reorganisation, and a report run for last year must resolve last year's identifier.

Corporate actions are the reason this rung is harder than it looks. They divide into mandatory actions that apply automatically (cash dividends, stock splits and reverse splits, mergers, spin offs, name and ticker changes, mandatory redemptions), voluntary actions where the holder must elect (tender offers, rights subscriptions, conversions), and mandatory with choice (a cash or stock dividend election). The engineering sting is that some of them rewrite history: a stock split changes the share count on every past position record if you want holdings history and per share performance to remain coherent, and spin offs and mergers require allocating historical cost basis after the fact.

What this means for the batch. Corporate action processing is a distinct nightly step with its own ordering constraints, it must run after prices load and before valuation, and a missed or late arriving action produces a position break the next morning that looks like a data feed failure but isn't. Model actions as their own auditable records with an applied/unapplied state, never as an in place UPDATE to positions, or you will never be able to answer "why did this number change?"

Rung 04, Intermediate Positions, Lots, and Cost Basis: Quantity Is the Easy Part.

Cluster: Tax lots, lot relief methods (FIFO, LIFO, specific identification, average cost), wash sales, realized vs unrealized gain, the difference between a position and a holding snapshot, and why cost basis generates more support tickets than anything else in the industry.

Handle: Given a sequence of buys and a partial sale, produce the resulting lots and realized gain under FIFO and under specific identification, and explain out loud why the two answers differ and why the client cares.

A position is "this account holds this instrument, this quantity, right now." A holding snapshot is "as of this date, this account held this." They are different tables with different lifetimes, and conflating them is the classic first mistake, you cannot regenerate a March statement from a table that only knows today.

Underneath the position sits the tax lot: each acquisition creates a lot with its own quantity, acquisition date, and cost. When you sell part of a position, which lot you sold determines the realized gain and its holding period, and that is a choice, governed by the lot relief method. FIFO sells the oldest lots first. Specific identification lets the client or advisor designate the lot, and is the reason your API needs to accept a lot designation on the sell instruction with a deadline attached. Some brokers support LIFO or other methods; average cost is common for mutual funds. Absent a timely specific lot instruction, brokers apply a default method, commonly FIFO, with shares of unknown acquisition date typically going first.

Brokers report cost basis to the IRS and the taxpayer on Form 1099 B for covered securities, broadly, those acquired after the phase in that began in 2011. For non covered securities the broker is not required to report basis and the burden sits with the taxpayer, which is why real production data contains positions with a null or "unknown" basis that must be displayed honestly rather than defaulted to zero. Defaulting unknown basis to zero is a real bug with a real tax consequence.

The wash sale rule disallows a loss when a security is sold at a loss and a substantially identical security is bought within 30 days before or after the sale; the disallowed loss is added to the replacement shares' basis. The verified nuance that matters to your design: brokers are only required to track and adjust wash sales within the same account and for identical CUSIPs. They do not track them across a client's other accounts or across merely "substantially identical" securities, that broader tracking is the taxpayer's own responsibility. If a product owner asks you to "just do wash sales across the household," you now know that you are being asked to build something beyond what the custodian file will tell you, and you should say so.

What this means for the schema. Lots are append only records with adjustments posted as further records, never mutated. Quantities are decimal with generous fractional scale (fractional shares are ordinary now, and mutual funds have always carried three or more decimals). Cost is decimal money. And every lot needs provenance: which transaction created it, which corporate action adjusted it, which wash sale adjusted it. When a client disputes a gain figure, and they will, that provenance chain is the answer. Precision rules here are the same ones described in floating point, and the consequences are audited.

Rung 05, Intermediate The Transaction and Trade Lifecycle: Trade Date, Settlement Date, and the Append Only Ledger.

Cluster: Order, execution, allocation, confirmation, clearing, settlement, the T+1 standard, trade date vs settlement date, cancels and corrections (the "as of" trade), and why transactions are append only in any system that survives an audit.

Handle: In a requirements meeting, correctly ask "is that report trade date or settlement date?" before anyone else does, and be able to say what breaks if you get it wrong.

An order is placed, executed (possibly in several fills at different prices), allocated across accounts if it was blocked, confirmed, cleared, and finally settled, the moment cash and securities actually change hands and ownership legally transfers. The trade date is when the transaction is executed and agreed; the settlement date is when it lands. The current US standard is T+1: settlement occurs one business day after trade date. The SEC adopted the shortening from T+2 in February 2023 with a compliance date of May 28, 2024, and T+1 remains the standard. A move to T+0 is discussed as a long term aspiration; there is no scheduled date for it and you should not assert one.

That one day gap is the source of an entire genus of bugs. Between trade date and settlement date, the position exists on one basis and not the other, and the cash is committed but not moved. So every position, every cash balance, and every report is either trade date basis or settlement date basis, and it must say which. Performance reporting typically runs trade date; cash availability for the next trade is often settlement date. A screen that mixes them silently is not wrong once, it is wrong intermittently, which is worse.

The same trade lands in your book twice, on two different dates, on two different bases.

Trades get cancelled and corrected. The industry mechanism is the as of trade: a correction posted today that is effective as of an earlier date. It does not overwrite the original, it reverses and re posts, leaving both visible. This is why the transaction table is append only, why every row carries both an effective date and a posted/entry timestamp (bitemporal, in the textbook sense), and why any "edit transaction" screen is a design smell.

What this means for the schema. Transaction rows are immutable. Corrections are new rows with a link to what they reverse. Everything downstream, positions, lots, performance, fees, must be recomputable from the transaction stream as of any date, because an as of correction posted in April can change your March numbers, and your March statement must be reproducible both as originally issued and as restated. If your architecture cannot express that, it will not pass an audit.

Rung 06, Advanced Portfolio Accounting: The Engine Room.

Cluster: The accounting equation applied to a portfolio, market value vs book value, accruals (income, interest, dividends), cash vs accrual reporting, valuation and pricing sources, NAV, income and expense posting, and how the overnight cycle produces a set of books that balance.

Handle: Trace a single dividend from the corporate action announcement through accrual, payment, cash posting, and its effect on both market value and performance, and be able to say at which step the books must balance.

A portfolio is a small set of books. Every transaction has two sides: buying a security decreases cash and increases a position; a dividend increases cash and is recorded as income, not as a change in cost. Book value (or cost basis) is what you paid; market value is quantity times price today; the difference is unrealized gain. Accruals capture economics that have been earned but not yet paid, a bond's interest accrues daily, a declared dividend accrues between ex date and pay date, so a portfolio's value on accrual basis differs from its value on cash basis, and reports must state which they use. NAV is the net asset value of the whole portfolio: assets, less liabilities, valued at a point in time.

Valuation depends entirely on the price source, and pricing is a first class subsystem, not a lookup. Prices come from market data vendors and custodian files on a schedule, they arrive stale or missing, they have hierarchies of preference (primary vendor, fallback vendor, custodian, last known), and every valuation must record which price it used and where it came from. "The market value on the screen doesn't match the statement" is nearly always a price source or as of time disagreement, not an arithmetic error.

The nightly cycle. Note that reconciliation is a gate, not a report.

What this means for the batch. The cycle has a strict dependency order, a hard finish time, and a required idempotency property: reruns after a fix must produce identical results, because operations will fix a file at 4am and rerun. Each step needs a recorded state (loaded / posted / valued / reconciled / closed) per account per business date, so a partial failure resumes rather than restarts. This is orchestration work, see background jobs and resilience and failure handling, and the business date, not the wall clock, is the unit of work. Time zones and business day calendars deserve deliberate attention; see time, clocks, and timezones.

Rung 07, Advanced Performance and Reporting: One Number, Every Screen.

Cluster: Time weighted vs money weighted (IRR) return and when each is the honest answer, benchmarks and indices, attribution at a high level, GIPS as a standards regime, the client statement and the quarterly reporting cycle, and the deceptively hard engineering of making the same number appear identically everywhere.

Handle: Explain to an analyst, without notes, why the advisor's performance number and the client's "how did I actually do" number can legitimately differ, and which one belongs on which report.

There are two honest ways to measure return and they answer different questions. Time weighted return removes the effect of cash flowing in and out, so it measures how the investment decisions performed regardless of when the client added or withdrew money, it is the fair way to compare a manager against a benchmark or another manager. Money weighted return (an internal rate of return) includes the timing and size of those flows, so it measures what the client's actual money experienced. Neither is "right"; they answer different questions, and a report that does not label which it used is misleading by omission. This is a description of measurement mechanics, not a recommendation about how to invest.

Benchmarks are indices used for comparison, and the engineering surprise is that benchmark data is licensed reference data with its own vendor feeds, its own effective dating, and its own rebalancing conventions. Attribution decomposes the difference between a portfolio's return and its benchmark's into contributing factors; at your level, know that it exists, that it is calculation heavy, and that it is extremely sensitive to the same underlying data quality problems as everything else.

GIPS, the Global Investment Performance Standards, administered by CFA Institute, is a voluntary ethical framework for calculating and presenting investment performance so that prospective clients can compare firms on a like for like basis. The 2020 edition is the current one, covering GIPS for Firms, Asset Owners, and Verifiers, and firms across roughly fifty markets claim compliance. If your firm claims GIPS compliance, that claim reaches into your code: composite construction, calculation methodology, and the retention of supporting records become requirements with a verifier who will ask to see them.

The hardest engineering problem on this rung is banal and brutal: the same number must be identical on the advisor dashboard, the client portal, the quarterly PDF, and the ad hoc export. That fails when return calculation lives in four places, or when rounding happens at different stages, or when one surface reads a live table and another reads last night's snapshot. The fix is architectural: performance is computed once per business date into an immutable results table, and every surface reads that table. See reporting and analytics backend.

What this means for the schema. Store computed returns, don't recompute them per request, and store them keyed by entity, period, method, and calculation version, so that when the methodology changes you can reproduce what was published before the change. Statements are documents of record: archive the rendered artifact, not just the inputs.

Rung 08, Advanced Fees, Billing, and Revenue: The Quietest Precision Requirement in the Codebase.

Cluster: Advisory fee schedules (tiered, breakpoints, flat, blended), billing in advance vs arrears, average daily balance vs period end valuation, householding and fee aggregation, fee netting and advisor payout.

Handle: Given a tiered schedule and a household of four accounts, compute a quarterly fee two ways, blended and marginal tier, and explain to an operations analyst which one the firm's agreements actually specify.

Advisory fees are usually a percentage of assets under management, applied on a schedule. A schedule may be flat, or tiered by asset level with breakpoints. The subtlety that generates the most rework: a tiered schedule can be applied marginally (each band's rate applies only to the assets in that band) or as a blended/effective rate (crossing a breakpoint applies the lower rate to the whole balance). These give different answers. The client agreement decides which, and the agreement is a PDF in a vault that nobody has read since onboarding.

Then: advance or arrears, billed at the start of the period for the coming quarter, or at the end for the period just finished. Valuation basis, period end market value, or average daily balance, which requires you to have a valuation for every single business day and therefore couples billing tightly to the correctness of the nightly cycle. Householding, accounts aggregated so the household's combined balance determines the breakpoint, then the fee allocated back down to accounts pro rata, which is where rounding must be handled explicitly so that the allocated parts sum exactly to the whole. Prorating for accounts opened or closed mid period. Fee netting and payout, the firm's revenue split with the advisor or rep of record, which depends on the advisor assignment history from Rung 02 and is the reason that assignment table needed effective dates.

What this means for the schema. Everything is decimal, allocation is a deliberate largest remainder or explicit residual algorithm rather than naive rounding, and every calculated fee stores its inputs and its schedule version, the balance used, the days counted, the rate applied, the schedule identifier as of that date. When a client disputes an invoice eighteen months later, you must reproduce the calculation exactly, including a schedule that has since been amended. Billing is also the module where a silent one cent error is not a rounding curiosity but a regulatory finding. The mechanics rhyme with billing and subscriptions, with a far lower tolerance for drift.

Rung 09, Expert Data Flows, Files, and the Vendor Landscape.

Cluster: The custodian data feed as the platform's heartbeat, the daily file cycle and its contents, market data vendors, fixed format and positional files that predate the web, FIX and SWIFT conceptually, and the categories of system an engineer will meet, described factually and vendor neutrally.

Handle: Read an unfamiliar fixed width custodian file layout and identify the record types, the as of date, and the fields your loader must reject on rather than coerce. Then name which downstream step blocks if that file is late.

The custodian file is the heartbeat. Overnight, per custodian, you receive some combination of: a position file (what the custodian says each account holds), a transaction file (what happened yesterday), a cash/balance file, a price file, a corporate action file, and periodically account demographic and cost basis files. Your book of record is built from transactions; the position file is what you reconcile against. That is the whole game, two independently derived views of the same truth, compared daily.

These files are frequently fixed width positional formats with header/detail/trailer records and control totals, designed decades ago for mainframe transfer, delivered over SFTP on a schedule. Do not be snobbish about this: the control totals and record counts in the trailer are a checksum discipline that many modern JSON APIs lack. Parse defensively, a field that fails to parse must fail the file, not silently become zero, because a zero quantity that loads cleanly is far more dangerous than a file that refuses to load.

FIX (Financial Information eXchange) is the de facto global standard for pre trade and trade messaging, orders, quotes, executions, real time, high volume, broker to broker and broker to venue. SWIFT carries post trade traffic: settlement instructions, cross border payments, custody and asset servicing messages, corporate action notifications, in a store and forward paradigm. They are complementary stages of one lifecycle, not competitors. (SWIFT securities messaging has historically used ISO 15022 with an industry wide ISO 20022 migration under way; do not quote a specific migration deadline without checking a current primary source.)

The system categories, named neutrally and without ranking: portfolio accounting and performance reporting (Orion, Envestnet Tamarac, Addepar, Black Diamond, SS&C Advent); custody and clearing (Schwab, Fidelity/NFS, Pershing); CRM (Redtail is the wealth specific recurring name; Salesforce Financial Services Cloud is a common general purpose entrant); trading and rebalancing, often integrated into the accounting platforms; data aggregation and analytics, where Addepar positions specifically around complex and alternative holdings; and TAMPs (Envestnet, AssetMark, GeoWealth). Know these as names you will hear, not as options you would recommend. Avoid market share claims, the public numbers are vendor sourced and unreliable.

What this means for the batch. Every inbound file needs: an expected arrival SLA with alerting on non arrival, checksum/control total validation, idempotent loading keyed on (custodian, file type, business date, sequence), quarantine for rejects rather than partial application, and a replay path. Late files are the normal case, not the exception, and your pipeline design is judged on how gracefully it degrades when the 2am file shows up at 6am. See message queues and data engineering and warehousing.

Rung 10, Master Engineering Judgment in a Regulated Shop.

Cluster: Reconciliation as the core discipline, the break resolution workflow, the batch window as an immutable constraint, correctness culture and why "eventually consistent" is often the wrong answer, auditability and books and records obligations, PII and material non public information, change control, and how to be genuinely useful in your first month.

Handle: Design a reconciliation for a new data flow end to end, what two sources are compared, on what key, with what tolerance, producing what break record, routed to whom, closed how, and defend the tolerance number. Then, in review, be the person who asks "what does operations see at 7am when this fails?"

Reconciliation is a comparison between two independently derived views: your positions vs the custodian's positions, your cash vs the custodian's cash, your transactions vs theirs. A mismatch is a break. A break has a lifecycle, detected, categorised (timing, pricing, missing transaction, corporate action not applied, quantity mismatch, rounding), assigned, investigated, resolved with a documented cause, closed. Aged breaks are a management metric. Note the implication: your system's job is not to be always right, it is to surface disagreement fast, explain it richly, and make resolution cheap. A reconciliation that reports "1,412 breaks" is worthless; one that reports "1,398 timing differences from an unsettled trade, 14 genuine" is a working system. Tolerances are business decisions, a sub penny cash difference may be auto closed, a single share never is, and they must be configured and audited, not hardcoded.

This is where the distributed systems instinct must be held in check. Eventual consistency is fine for a marketing page and wrong for a cash balance that an advisor is about to trade against. The domain's answer to inconsistency is not "it will converge" but "it is a break, it is visible, and someone owns it." Design for detectability over availability: a system that refuses to publish an unbalanced set of books is behaving correctly.

Regulated shop realities you should walk in already respecting. Firms are subject to books and records obligations, broker dealers under the Exchange Act, RIAs under the Advisers Act, requiring retention of records in prescribed forms; do not quote retention periods from memory, ask compliance, because the specifics matter and change. RIAs owe clients a fiduciary duty under the Advisers Act, the highest legal standard, with duties of care and loyalty; broker dealers are subject to Regulation Best Interest (compliance date June 30, 2020, still in force and an active FINRA examination priority) requiring them to act in a retail customer's best interest when making a recommendation. Form ADV, Part 1 structured data, Part 2 the narrative brochure disclosing fees and conflicts, is the RIA's public disclosure and is often a source of truth for what your fee module is allowed to do. KYC/AML obligations exist under the Bank Secrecy Act framework; describe them qualitatively and never invent a threshold. Client data is dense PII, names, addresses, tax identifiers, account numbers, balances, so logging discipline matters (see data privacy and PII lifecycle), and where the firm touches non public information about issuers, information barriers are a real access control requirement, not a policy poster.

Change control is heavier than you are used to and mostly for good reasons: segregation of duties, no production data in lower environments without masking (see test data management), documented approvals, and releases scheduled around the month end and quarter end reporting cycles, you do not deploy the billing module during quarterly billing. Write it down; design docs and ADRs and engineering communication are load bearing skills here because your reasoning may be read by an auditor years later.

How to be useful in month one. Learn the nightly cycle before you learn the codebase, get someone to walk you through last night's run, including a break. Sit with an operations analyst for a morning; they are the real users and they will hand you your backlog. Ask "trade date or settlement date?" and "which system is the book of record?" until you know the answers by heart. When you find a discrepancy, do not fix it quietly, the fact that it existed is itself information the business needs. And carry the humility that the fifty year old fixed width file and the append only ledger are not legacy cruft; they are the accumulated scar tissue of an industry that learned, expensively, that being able to prove what happened matters more than being fast.


Part 4. High Level Lesson.

Wealth Management for Engineers, High Level Lesson.

This file is a standalone mini course. Read it start to finish, or drop it into a voice chat and quiz yourself against it in the car. It is a domain guide for an engineer, not a finance course, not investment education, and it is never investment advice. Nothing here recommends a security, a strategy, an allocation, or a product. Where a concept brushes against "what should someone do with money," this guide stops at "here is how the system represents that decision," full stop.

Orientation: the whole industry in three paragraphs.

Wealth management is the business of managing other people's money on their behalf, and almost everything interesting about its software comes from one structural fact: the firm that gives advice is usually not the firm that holds the money. An advisor (often a Registered Investment Adviser, or RIA, bound by a fiduciary duty to act in the client's best interest) makes recommendations. A custodian, a bank or trust company like the ones clustered in Wilmington, Delaware, actually holds the cash and securities, settles the trades, and is the ultimate source of truth for "what does this account own right now." Broker dealers sit in between, executing trades and sometimes also custodying assets. Around this core sit specialists: transfer agents who maintain the official shareholder registry for each issuer, clearing firms who handle the back office mechanics of trade settlement, and TAMPs (turnkey asset management platforms) who package portfolio management, trading, and reporting as an outsourced service for smaller advisory firms. Nobody in this chain fully trusts anybody else's numbers, which is the whole point, every firm keeps its own books and then proves, every day, that its books agree with everyone else's.

That daily proof is the second thing to understand, and it is the engineering thesis of this entire guide: the defining technical discipline of wealth management software is reconciliation. Every night, a batch process ingests files from custodians, positions, transactions, cash movements, prices, corporate actions, and a portfolio accounting engine that has been independently posting its own transactions all day has to arrive at the same ending picture the custodian has. When it doesn't, that mismatch is called a break, and an entire operational discipline exists just to detect, categorize, investigate, and close those breaks before the business opens the next morning. A wealth management platform's architecture is essentially built backward from this requirement: everything must be provably correct, restatable, and auditable, because real client money and regulatory scrutiny are both on the line.

The third thing is that Delaware, and Wilmington specifically, is not an accident of this guide's setting, it is one of the real capitals of this industry. Delaware has built up over a century of specialized trust law, a dedicated Court of Chancery, and a deep bench of trust companies (Wilmington Trust, founded in 1903, is the anchor institution) that make it a preferred jurisdiction for administering trusts. If you take a contract in this corridor, you are working adjacent to institutions whose core product is being a trustworthy, durable holder of other people's assets for decades or generations, which is exactly the temperament the software needs to have too.

What this means for you in a requirements meeting: the first question worth asking at any new firm, before anything else, is "which system is the book of record for positions?" Get that answer and you understand the whole data flow. Everything else, the CRM, the reporting layer, the billing system, the document vault, is downstream of that one system, or feeds into it, or reconciles against it.

Part 1, The Industry Map: Who Holds the Money and Who Just Has Opinions About It.

Start with the separation of concerns, because it explains almost every constraint you'll run into. An RIA is registered with the SEC or a state regulator under the Investment Advisers Act of 1940, and it owes clients a fiduciary duty, the highest standard in the industry, requiring the advisor to act in the client's actual best interest, not merely to sell something "suitable." RIAs typically charge a fee based on assets under management rather than commissions. A broker dealer is a different kind of animal: it's registered with the SEC and is a FINRA member, and it executes trades for clients or for its own account. Broker dealers historically operated under a lower "suitability" standard, though Regulation Best Interest (effective June 30, 2020, and still an active FINRA examination priority as of this writing) raised the bar for broker dealer recommendations to retail clients without making them full fiduciaries in the RIA sense. An advisor can be dually registered as both, which is common and which is exactly the kind of detail that turns into a permissions bug if your data model assumes one role per person.

None of these advisory entities actually hold your client's cash and securities. That's the custodian's job, firms like the well known retail/RIA custody names (Schwab, Fidelity via National Financial Services, Pershing) that keep assets in safekeeping, settle trades, and produce the daily statement of record for what an account actually contains. A trust company is a related but distinct animal: it's chartered specifically to hold fiduciary powers, acting as trustee, executor, or agent under a trust or estate, and it very often also provides custody, but its core license is the fiduciary relationship, not simply asset holding. This is why Wilmington matters: Delaware's flexible, well litigated trust statutes and its specialized Court of Chancery made it the jurisdiction of choice for administering complex, long lived trusts, and Wilmington Trust and its peers built a century of institutional infrastructure around that fact.

Two more roles round out the map. A transfer agent maintains the official register of who owns what for a given issuer, think of it as the source of truth for "who are our shareholders," distinct from the custodian's job of "what does this specific client account hold." A clearing firm handles the back office settlement plumbing for broker dealers; a "clearing broker" does this work in house, while an "introducing broker" outsources it to a clearing firm like Pershing or National Financial Services. And a TAMP (turnkey asset management platform, Envestnet, AssetMark, and GeoWealth are recurring names in this category, described here neutrally, with no ranking implied) bundles investment management, trading and rebalancing, and reporting into an outsourced package that a smaller RIA can plug into rather than build itself.

Physically, a "wealth management platform" is a handful of cooperating systems, not one monolith: a portfolio accounting engine (the ledger of truth for positions and transactions), a CRM (client relationship and household data), a reporting layer, a trading/rebalancing engine, a billing system, and a document vault for statements and compliance records. Recognizable vendor names recur across the industry, Orion, Envestnet Tamarac, Addepar, Black Diamond, and SS&C Advent in portfolio accounting and reporting; Redtail as a wealth management specific CRM, stated here as neutral, well known category players, not endorsements or rankings.

Caption: advice and custody are structurally separate roles, and almost every integration in this industry crosses that seam.

What this means for the schema: your Party/Account model needs a field for who is the book of record custodian for each account, separate from who the advisor of record is, separate from which system your firm treats as authoritative for positions. Conflating "who advises" with "who holds" is the single most common modeling mistake a newcomer makes, and it will surface the first time you try to answer "why doesn't our number match the custodian's."

Part 2, Clients, Accounts, and Ownership: The Model That Gets Rewritten.

If there's one data model in this domain that gets whiteboarded, shipped, and then quietly rewritten within a year, it's this one. The naive version says: one client has one account. Reality immediately breaks that. A married couple might have individual accounts, a joint account, two IRAs, a trust account for their kids' education, and a small business account, and they think of themselves as one household, viewed together for reporting and billing, even though legally each account is a distinct registration with its own rules about who can act on it and who owns what.

The vocabulary that survives contact with reality separates four concepts that the naive model smashes into one. A Party is a person or legal entity, an individual, a trust, a corporation, an estate. An Account is a registration at a custodian, carrying a registration type: individual, joint tenants, an IRA variant (traditional, Roth, SEP), a trust account, a custodial account (like a UTMA/UGMA for a minor), or a corporate account. Ownership is not a single foreign key from account to party, it's a temporal, role carrying relationship, because the same account can have an owner, a trustee, one or more beneficiaries, a custodian (in the UTMA sense, an adult managing assets for a minor), and an authorized agent who can place trades but doesn't own anything, all layered on the same account, all potentially changing over time as trustees are replaced or beneficiaries added. And a Household is a mutable, effective dated business grouping that a firm defines for its own reporting and billing convenience, it is not a legal entity, and it can and will be redrawn as families divorce, remarry, or simply ask the advisor to bill things differently.

Caption: Party and Account are the nouns; AccountParty and Household are where the real complexity, and the real bugs, live.

The reason this matters beyond tidiness is that ownership in this domain is an authorization surface, not just descriptive metadata. If your data model can't cleanly answer "can this person move money out of this account, and under what role," you have both a compliance problem and a UX problem, the trustee of a trust account has real, enforceable authority that a beneficiary doesn't, and a system that can't distinguish them will eventually let the wrong person do the wrong thing, or block the right person from doing something they're entitled to.

An illustrative sketch of a table shape that tends to survive:

Notice that AccountParty and HouseholdMembership are both effective dated, not simple joins. A trustee change, a beneficiary added at age 18, a household split after a divorce, all of these are business events that happen on a specific date, and if your table can't say "as of March 2019, who was the trustee," you cannot correctly reconstruct old statements or answer an auditor's question about who had authority when a disputed trade was placed.

What this means for the schema: never model account ownership as a single owner id column. Model it as a temporal many to many relationship carrying a role, and treat Household as a separate, deliberately mutable grouping layered on top of legal ownership rather than a replacement for it.

Part 3, Securities, Identifiers, and Corporate Actions: What You Are Actually Storing.

Every position, transaction, and price in this system points at an instrument, and instruments come in a handful of types you'll see constantly: equities, fixed income (bonds), mutual funds, ETFs, options, cash and cash equivalents, and alternatives (private funds, real estate, and similar less liquid holdings). The interesting engineering problem isn't the type taxonomy, it's identity. The same instrument can be referred to by several different identifiers, none of which is a universal key you can just standardize on and forget.

CUSIP is a 9 character alphanumeric code, the traditional US/Canadian identifier, administered by CUSIP Global Services under license, it is proprietary, and redistributing CUSIP data generally requires a license, which is a real cost and compliance consideration if you're building a system that stores or displays them widely. ISIN is a 12 character global identifier, the dominant international standard, and for US securities it typically embeds the CUSIP within it. SEDOL is a 7 character identifier issued by the London Stock Exchange, mainly for UK and Irish securities. FIGI (Financial Instrument Global Identifier) is a 12 character identifier governed as an open standard by the Object Management Group, with Bloomberg operating the OpenFIGI service as founding sponsor, and critically, FIGI is openly licensed at no cost, which is the one clean, verifiable contrast worth remembering: FIGI is free and open where CUSIP and ISIN are proprietary and licensed. And a ticker is just the short symbol assigned by a listing exchange for trading purposes, it is not globally unique, the same ticker can mean different companies on different exchanges, or even the same company at different points in time after a symbol change.

The engineering consequence is that you cannot pick a "favorite" identifier and use it as your primary key for instruments. You need an effective dated cross reference table, because a single instrument can carry multiple identifiers simultaneously, an identifier's mapping to an instrument can change over time (tickers get reassigned after a delisting), and different upstream feeds, a custodian file, a pricing vendor, a trading counterparty, will each hand you a different identifier for the same underlying security.

Layered on top of instrument identity is the corporate action problem, which is where "just store the current state" stops working. Corporate actions come in three flavors: mandatory ones that apply automatically with no shareholder choice (cash dividends, stock splits and reverse splits, mergers, spin offs, ticker changes, mandatory redemptions), voluntary ones requiring a shareholder election (tender offers, rights subscriptions), and mandatory with choice ones where something is definitely happening but the shareholder picks the form (a cash or stock dividend election). The ones that should worry you as a data modeler are the ones that retroactively rewrite history: a stock split doesn't just change today's share count, it changes the historical share count and cost per share for every prior lot, because performance and holdings history need to stay internally consistent across the split date. Spin offs and mergers do something similar to cost basis, requiring an after the fact reallocation of what was originally paid for the security. A corrected or restated dividend is the same category of problem in miniature.

What this means for the batch: corporate actions can't be a simple "update position" operation, they need their own processing step in the nightly cycle, applied in a defined order, that adjusts historical lots and records exactly what adjustment was made and why, because someone will eventually ask "why did last year's cost basis on this position change" and "the corporate action engine did it" needs to be a traceable, replayable answer, not a mystery.

Part 4, Positions, Lots, and Cost Basis: Quantity Is the Easy Part.

A position is the snapshot answer to "how much of this instrument does this account hold as of this date", a single number per account per instrument per date. That's the easy part, and honestly the part most engineers assume is the whole problem. It isn't, because underneath every position sits a layer of tax lots, individual purchase events, each with its own acquisition date and its own cost basis, because when you eventually sell some of a position, which specific shares you're deemed to have sold determines the taxable gain or loss, and the tax code cares.

There are a few standard lot relief methods for deciding which lot gets sold when you don't sell the whole position: FIFO (first in first out, sell the oldest lot first), specific identification (the client or advisor explicitly designates which lot to sell), and some brokers support LIFO or other methods. If no specific instruction arrives before settlement, brokers default to a standard method, commonly FIFO, with unknown acquisition date shares typically treated as sold first. This default matters enormously and should never be treated as an implementation detail you can skip, it's the difference between a client owing tax on a small gain versus a large one.

Cost basis reporting also splits securities into two buckets that matter for your schema: covered securities, generally those acquired after 2011, for which the broker is required to report cost basis to the IRS and the taxpayer on Form 1099 B, and non covered securities acquired before the applicable phase in, where the broker isn't required to report basis at all and the burden shifts entirely to the taxpayer. The critical rule here: unknown basis must never silently default to zero in your system. A zero cost basis assumption manufactures a phantom gain on every unit sold, and that is exactly the kind of quiet, plausible looking bug that turns into a client facing tax document error.

One more nuance worth knowing cold, because it's frequently misunderstood even by people in the industry: the wash sale rule disallows a tax loss when a security is sold at a loss and a "substantially identical" security is bought within 30 days before or after the sale, the disallowed loss gets folded into the cost basis of the replacement shares instead of being recognized immediately. The verified, concrete detail worth remembering: brokers are only required to track and adjust wash sales within the same account and for identical CUSIPs. They do not track wash sales across different accounts belonging to the same client, and they do not track "substantially identical but not identical" securities (say, two different S&P 500 index funds), that broader tracking obligation falls on the taxpayer, not the broker's system. If you're modeling wash sale detection, scoping it to "same account, same CUSIP" isn't a shortcut, it's the actual regulatory boundary of what the broker's system is required to do.

The data shape that survives here is an append only lot ledger, never an update in place table:

Every lot traces back to the transaction that created it, and every adjustment traces back to the corporate action or wash sale event that modified it, you never overwrite a lot's original values, you append an adjustment record and let the current state be derivable. And on precision: share quantities need fractional share capable decimal types (many platforms now support fractional shares down to several decimal places), and cost basis and price fields need exact decimal arithmetic, never floating point, see the floating point guide for why binary floating point corrupts values that must round trip exactly through arithmetic. A one cent rounding difference here isn't cosmetic; it's a reconciliation break waiting to happen.

What this means for the schema: positions are a derived, recomputable view over lots, not the primary record. If you can't regenerate every historical position correctly from the lot ledger plus its adjustments, the lot ledger is wrong, not the position.

Part 5, The Trade Lifecycle: Trade Date, Settlement Date, and the Append Only Ledger.

A trade moves through a fairly standard sequence: an order is placed, it gets one or more executions (fills, possibly partial or split across venues), those fills get allocated to specific client accounts if the order was placed in bulk across accounts, a confirmation goes out, the trade goes through clearing, and finally it settles, cash and securities actually change hands and legal ownership transfers.

Caption: trade date is when the deal is struck; settlement date, one business day later under T+1, is when it becomes real.

The single most important distinction in this whole lesson is trade date versus settlement date. Trade date is when the transaction is agreed and executed. Settlement date is when the cash and securities actually change hands and ownership legally transfers. The current US standard, following an SEC rule adopted in February 2023 with a compliance date of May 28, 2024, is T+1: settlement occurs one business day after trade date, for most broker dealer securities transactions. There is ongoing industry conversation about eventually moving to same day settlement (T+0), but as of this writing there is no scheduled date or committed timeline for that, treat T+0 as a stated aspiration, not a planned migration, and don't let anyone convince you otherwise without a citation.

Why does this distinction matter so much to you as an engineer? Because every report, every cash balance, and every position snapshot has to declare which basis it's using, and mixing them silently produces exactly the kind of intermittent, maddening bug this domain is famous for: a trade executed today on trade date basis already affects "what does this account hold," but the cash for it hasn't moved yet on a settlement date basis, so a naive system that mixes the two bases will show impossible states, spending cash that hasn't arrived, or a position that both is and isn't there depending on which query touched it.

Trades occasionally need to be canceled or corrected, wrong price, wrong quantity, wrong account. The pattern that survives here is universal to this domain and worth internalizing early: never overwrite a posted transaction. Instead, post a reversing entry that cancels the original, then post a corrected replacement, both timestamped as of when the correction was actually made, while the effective (business) date can be backdated to when the trade should have been recorded. This is why the transaction ledger is bitemporal: every row carries both an effective date (the business reality it represents) and an entry timestamp (when the system actually recorded it). That combination is what lets you truthfully answer two different questions that people will absolutely ask you: "what did we believe on March 5th" (as issued) and "what do we now know to be true as of March 5th" (as restated), and both answers need to be reconstructable from the ledger, not just the current best guess.

What this means for the batch: a correction is two new rows, never a mutation of an old one, and any report or balance calculation must explicitly declare "as of what entry timestamp" it's evaluating, or it silently becomes non reproducible the moment someone issues a correction.

Part 6, Portfolio Accounting: The Engine Room and the Overnight Cycle.

Portfolio accounting applies a familiar idea, every transaction has two sides, to a portfolio ledger: a purchase debits cash and credits a position, a dividend credits cash and reduces an accrual, and so on. Two numbers matter constantly: market value, what a position is worth right now at current prices, and book value (or cost basis), what was actually paid for it, the difference is unrealized gain or loss, "unrealized" because nothing has been sold yet to lock it in.

Income doesn't arrive continuously in real life, but accounting needs to represent it continuously, which is what accruals are for: interest and dividends are earned day by day even though they're paid periodically, so the system accrues a daily estimate of income owed and true it up when the actual payment lands. This creates a real choice point, cash basis reporting (recognize income only when actually received) versus accrual basis reporting (recognize income as it's earned), and which one a given report or statement uses needs to be explicit, the same way trade date versus settlement date needs to be explicit.

Valuation deserves its own subsystem, not just a "price lookup." Prices come from multiple sources with a defined hierarchy (a primary pricing vendor, a fallback vendor, a manual override for illiquid or alternative assets), and any given day a price might be stale (last available, not today's) or simply missing. The system needs to record which price was actually used for a given valuation and where it came from, not just the number, because when a reconciliation break traces back to "the market value doesn't match," the first diagnostic question is always "was this priced off the same source, the same day, as the other side."

All of this feeds into computing NAV (net asset value), total assets minus liabilities, the bottom line worth of the portfolio, and drives income and expense posting for the period.

The nightly batch cycle is the physical manifestation of all of this, and it runs in a strict order for a reason: load the day's incoming data (custodian files, trades, prices), post transactions to the ledger, apply corporate actions (which must happen before pricing, since a split changes the share count that gets priced), price all positions, accrue income, value the portfolio (compute market value, book value, NAV), reconcile against the custodian's independent view, and close the business date. Reconciliation here is not a report generated afterward for someone to glance at, it is a gate: if the firm's independently computed book of record doesn't match the custodian's file within tolerance, that business date does not close, and everything downstream (billing, performance, client statements) that depends on a closed business date has to wait.

Caption: reconciliation is a gate in this pipeline, not a report generated after the fact.

Two engineering properties matter enormously for this cycle. First, idempotent reruns: a batch step will fail and need to be rerun, a network blip, a bad price feed, a server restart, and rerunning it must produce exactly the same result, not double post transactions or double apply a corporate action. Second, the unit of work is per account, per business date state: the cycle needs to track, discretely, which accounts have successfully completed which steps for which business date, so a failure in one account's corporate action processing doesn't silently corrupt or block a thousand unrelated accounts, and a rerun can resume exactly where it left off rather than reprocessing everything.

What this means for the schema: every batch step needs an idempotency key (typically account + business date + step name), and "business date" needs to be a first class column on nearly everything, not an assumption derived from a timestamp, the batch runs at 2am but represents yesterday's business date, and every downstream number needs to be unambiguous about which one it's stamped with.

Part 7, Performance and Reporting: One Number, Every Screen.

Performance measurement answers "how did this portfolio do," but there are two honestly different questions hiding inside that one word, and this domain has two honestly different answers. Time weighted return measures how well the portfolio's holdings performed, independent of when money was added or withdrawn, it isolates the investment decisions themselves. Money weighted return (also called IRR, internal rate of return) measures the client's actual dollar experience, which is affected by the timing and size of their deposits and withdrawals. Neither is "the real number", they answer different questions, and describing them as measurement mechanics (not as advice about which is better) is the honest framing: a manager's skill is usually evaluated time weighted, while a client's lived experience of their account is money weighted.

Benchmarks and indices are reference data that has to be licensed and treated with the same rigor as instrument identifiers, an index's composition changes over time, so a benchmark comparison needs an effective dated reference, not a single static snapshot. Attribution, breaking down a return into "how much came from this sector, this security, this decision", sits conceptually on top of this, decomposing the same time weighted return into its contributing pieces.

GIPS (Global Investment Performance Standards) is worth knowing about even though it's voluntary: it's an ethical framework, administered by the CFA Institute, for calculating and presenting investment performance so that prospective clients can compare firms on an apples to apples basis. The 2020 edition is the current one, and firms across roughly fifty markets claim compliance with it. Claiming GIPS compliance is not a marketing checkbox, it imposes real obligations on your code and your records: specific calculation methodologies, specific disclosure requirements, and specific record retention practices that your reporting engine needs to be built to support if your firm claims it.

The recurring client facing artifact is the statement, typically produced on a quarterly cycle (with many firms also offering more frequent online views), and the architectural problem this domain runs into constantly is "the same performance number needs to be identical everywhere it's shown", on the advisor's dashboard, on the client's mobile app, on the printed quarterly statement. The fix that survives is to compute performance once per business date into an immutable, versioned results table, and have every surface, dashboard, app, PDF generator, read from that same table rather than recomputing it independently with slightly different logic or slightly different data timing. Rendered statements themselves get archived as documents of record, the exact PDF that was sent to a client needs to be retrievable years later, independent of whatever the current reporting engine would produce if asked to regenerate it today.

What this means for the schema: performance is not a live query, it's a batch computed, versioned, append only fact table keyed by account and business date, and every consumer reads from it rather than recomputing, which is the only way to guarantee the number on the phone matches the number on the printed statement mailed the same week.

Part 8, Fees, Billing, and Revenue: The Quietest Precision Requirement in the Codebase.

Advisory fees are usually structured as a percentage of assets under management, but the shapes vary in ways that matter to your billing engine: a flat rate applied to the whole balance, a tiered schedule with breakpoints (say, one rate on the first tier of assets, a lower rate on the next tier, and so on), or a blended rate that's been pre negotiated as a single effective percentage. The critical distinction the client agreement decides, and which your billing code must respect exactly: in a tiered schedule, does each tier's rate apply only to the marginal dollars within that tier, or does the whole balance get billed at whatever the top tier's rate works out to as a blended average? Getting this backwards doesn't just misbill by a rounding error, it can misbill by a meaningfully different dollar amount.

Firms bill either in advance (charging for the upcoming period based on current assets) or in arrears (charging after the period, based on how things stood). The valuation basis compounds this choice: billing can be based on the account's period end balance or its average daily balance over the period, and average daily balance billing directly couples your billing engine's correctness to the correctness of every single day's close in the nightly cycle, because a wrong valuation on any one day pollutes the whole period's average.

Households complicate billing the way they complicate everything else: fees often get calculated once at the household level (aggregating balances across a family's accounts to hit better breakpoints) and then need to be allocated back down to the individual accounts that actually get charged, pro rata to each account's share of the household total. This is where a genuinely important, easy to get wrong requirement shows up: the pro rata allocation needs an explicit rounding rule, commonly a largest remainder method, so that the individually rounded per account fees sum to exactly the household total fee, penny for penny, rather than being off by a cent due to independent rounding. A client noticing their statement's line items don't sum to the total is a trust eroding bug, not a cosmetic one.

Accounts also open and close mid period, or change fee schedules mid period, which requires mid period prorating, computing a partial period fee based on the fraction of days the account was actually subject to a given schedule. And fee netting and advisor payout, how much of the collected fee actually goes to the advisor who services that account, versus the firm, depends on effective dated advisor assignments, the same temporal pattern you saw with account ownership: an advisor reassignment needs to know, as of any given billing period, who was actually assigned.

The non negotiable durability requirement across all of this: an invoice generated eighteen months ago needs to be exactly reproducible today, which means you store the inputs and the fee schedule version that were used at the time, not just the resulting dollar figure and a pointer to "whatever the current fee schedule says."

What this means for the schema: decimal arithmetic everywhere, no exceptions, this is the one corner of the whole domain where a floating point rounding artifact turns directly into a wrong dollar amount on a client's bill, which is the single fastest way to erode trust in a wealth management platform.

Part 9, Data Flows, Files, and the Vendor Landscape.

If the nightly batch cycle is the engine room, the custodian feed is its heartbeat. Every business day, custodians send files, by SFTP, typically overnight, covering positions, transactions, cash movements, prices, corporate actions, and demographic/cost basis data. Your firm's job is to independently build its own book of record from the transaction stream throughout the day, and then reconcile that independently built picture against the custodian's position file when it lands, proving, every single day, that two separately derived views of reality agree.

These files are frequently fixed width, positional formats, not JSON, not even CSV, structured with a header record, a series of detail records, and a trailer record carrying control totals (a count of records, a sum of some key figure) that the receiving system checks against what it actually parsed. This is defensive parsing by design: the file format expects you to hard fail the whole file if the control totals don't match what you counted, rather than silently accepting a truncated or corrupted file and coercing whatever partial data you got into your system. A file that arrives short by one record and gets processed anyway is exactly how a reconciliation break becomes a mystery three weeks later instead of an alert the next morning.

Two messaging standards show up constantly and are worth knowing at a conceptual level, because they cover different stages of the trade lifecycle and get confused for competitors when they're actually complementary. FIX (Financial Information eXchange) is the real time, pre trade and trade protocol, orders, executions, quotes, moving at high volume between brokers, venues, and counterparties. SWIFT operates downstream of that, in the post trade world: settlement instructions, custody and asset servicing messages, corporate action notifications, typically in more of a batch or store and forward pattern rather than FIX's real time order routing. Think of FIX as covering "the deal is happening right now" and SWIFT as covering "now let's actually settle and service what was agreed."

The system categories you'll encounter, stated neutrally with no ranking implied: portfolio accounting and reporting (Orion, Envestnet Tamarac, Addepar, Black Diamond, SS&C Advent are recurring names), custody and clearing (Schwab, Fidelity/National Financial Services, Pershing), CRM (Redtail is the wealth management specific recurring name), trading and rebalancing (often integrated into the portfolio accounting platforms named above), data aggregation (Addepar is particularly associated with aggregating complex and alternative holdings), and TAMPs (Envestnet, AssetMark, GeoWealth). None of these names should be read as an endorsement or a market share claim, they're the recognizable, well established players you'll hear referenced in a requirements meeting.

The engineering discipline that ties this whole part together: ingestion needs to be idempotent (reprocessing the same file twice must not double post anything), replayable (you can re run a historical file against a fixed system state to debug a discrepancy), alerted (a missing or malformed file triggers a human visible alert, not a silent skip), and quarantined (a file that fails its control total check gets set aside for investigation, not partially applied).

What this means for the batch: treat every incoming custodian file as untrusted input with a cryptographic strength expectation of completeness, verify the trailer control totals before you touch a single detail record, and design the failure mode to be "stop and alert," never "do your best and move on."

Part 10, Engineering Judgment in a Regulated Shop.

Everything in this guide has been building to one idea: reconciliation is the core discipline of this industry, and understanding it deeply is what separates an engineer who's read about wealth management from one who's actually useful in the role. The mechanical shape of a reconciliation is always the same: two independently derived views of the same reality, a match key that lets you pair up corresponding records between them, a configured and audited tolerance (a fraction of a cent might be acceptable rounding noise; a dollar is not), and, when things don't match, a break lifecycle: detect the discrepancy, categorize it (timing difference, pricing difference, a missed corporate action, genuine data error), assign it to someone responsible, investigate it, resolve it with a documented root cause, and close it. A mature shop tracks break volume and aging the way a software shop tracks open bugs, because an unexplained break sitting open for a week is a red flag at exactly the level a stakeholder cares about.

This is also why "eventually consistent", a perfectly respectable default in a lot of distributed systems work, is the wrong instinct here for anything touching a cash balance or a position. The industry default is to design for detectability over availability: it's acceptable, even preferred, for a system to refuse to show a number (or to flag it as unreconciled) rather than show a plausible looking number that might be wrong. A stale but labeled stale balance is fine; a fresh looking but silently wrong balance is a trust failure waiting to happen.

Auditability runs through everything, described here qualitatively rather than with specific numbers, because retention periods and thresholds genuinely do change and any specific figure you memorize today risks being stale tomorrow: broker dealers and RIAs are subject to books and records obligations under the Exchange Act and the Advisers Act respectively, requiring firms to retain records sufficient to reconstruct their business activity for regulatory examination, the exact retention periods are the kind of detail you check against current regulatory guidance rather than assert from memory. The regulatory landscape above the code includes the fiduciary duty RIAs owe under the Advisers Act, Regulation Best Interest for broker dealers (in force since June 30, 2020, and still an active FINRA exam priority), Form ADV (the disclosure filing RIAs make, Part 1 structured firm data, Part 2 a narrative brochure disclosing fees and conflicts), and KYC/AML obligations under the Bank Secrecy Act framework, again, described conceptually here rather than with specific thresholds, which change and should be checked against current guidance rather than assumed.

PII discipline in this domain is elevated even by general software standards, because the data includes tax identifiers, account numbers, and full financial pictures of real people, and firms maintain information barriers, deliberate restrictions on who inside the firm can see non public information about a given client or a pending corporate transaction, enforced in both process and, where it matters, in the access control model of the systems themselves.

Practically, this all shapes how change gets made in these shops: expect real change control (deployments reviewed and approved, not shipped ad hoc), masked lower environments (test and staging environments use synthetic or de identified data, never real client PII), and a deliberate avoidance of releasing changes around month end and quarter end, because that's exactly when statement generation, billing, and performance reporting are running under the most load and the least tolerance for a new bug.

How to be genuinely useful in month one, with zero prior wealth management experience: ask "which system is the book of record" on day one. Ask what the current open reconciliation breaks look like and how they get triaged, that conversation alone will teach you more about the real architecture than a week of documentation. Volunteer for anything touching the nightly batch cycle, because that's where the domain's real constraints live, and where your general distributed systems instincts (idempotency, replayability, clear failure modes) translate directly and are immediately valuable, even without industry specific knowledge.

How to talk about this honestly on a call.

You don't have wealth management experience, and the honest, confident way to say that is neither to inflate it nor to apologize for it. Something like: "I don't have direct wealth management industry experience, but I've studied how the data actually works in this space, the reason positions, transactions, and custodian files all have to reconcile every night, why cost basis is tracked at the lot level rather than the position level, why trade date and settlement date have to be kept separate everywhere. I understand the shape of the problem, and I know the specific vocabulary I'd need to map onto your systems in the first few weeks." That sentence does three things at once: it's truthful about the gap, it demonstrates you didn't just skim a glossary, and it gives the interviewer something concrete to probe, which is exactly what you want, because this guide has given you real depth to stand on if they do.

If they ask a follow up you don't know, a specific vendor's API quirk, a specific regulatory citation, the same honest instinct applies: say what you know for certain (the general mechanism), flag what you'd verify before relying on it (the specific number or citation), and don't fill the gap with a confident guess. That instinct, "I know the shape, I'd check the specific number before I'd bet code on it", is itself a signal of exactly the engineering judgment this industry needs, because it's the same discipline this whole guide has been describing: never assert a specific figure you haven't verified, and design your system, and your answers, so that being wrong is detectable rather than silent.


Part 5. Industry Map.

The Industry Map: Who Holds the Money and Who Just Has Opinions About It.
Wealth management splits into two jobs that are legally, physically, and technically kept apart: deciding what to do with the money, and holding the money. Nearly every system boundary in this industry exists to keep that separation honest.

Tier: Beginner
Lesson handle: be able to name every player on the whiteboard in a requirements meeting, say what system of record each one implies, and ask "which system is the book of record for positions?" before anyone else in the room does.

TL;DR.
Wealth management firms are built around a hard separation: advisors decide, custodians hold. This isn't a style choice, it's regulatory architecture (the RIA/broker dealer world runs on it), and it shapes every integration you'll touch.
The core roles you need cold: RIA, broker dealer, custodian, trust company, asset manager, TAMP, transfer agent, clearing firm. Each one owns a different slice of data and a different obligation.
Custodians hold the assets and are the ultimate source of truth for what's actually there. Everything else, CRM, portfolio accounting, reporting, is a derived view that must reconcile back to the custodian, daily, forever.
Wilmington, Delaware is a trust and custody hub because of a century of accumulated legal infrastructure (a specialized Court of Chancery, favorable and flexible trust statutes) plus institutional history dating to firms like Wilmington Trust (founded 1903), not an accident of geography.
A "wealth management platform" is not one app. It's a federation of systems, portfolio accounting engine, CRM, reporting, trading/rebalancing, billing, document vault, usually from different vendors, glued together by nightly files.
The first question at any new firm is: which system is the book of record for positions? Get that wrong and every other answer you build is wrong underneath it.
This lesson describes industry structure and system architecture for engineering purposes only. Nothing here is investment advice, and no product, provider, or strategy is recommended.

Intuition.

Imagine a very expensive storage unit facility. You don't manage the units yourself, you hire a property manager to decide who moves in, negotiate rent, and plan renovations. But the property manager never touches your stuff directly and never holds the keys to the physical gate. A separate security company holds the master keys, controls the gate, and keeps the only authoritative log of what's actually inside each unit. If the property manager's spreadsheet says you have 40 boxes in unit 12 but the security company's gate log says 38, the security company's log wins, because they're the ones who can literally open the door and count.

That's wealth management. The advisor (RIA or broker dealer) is the property manager: makes recommendations, does the paperwork, talks to you on the phone. The custodian is the security company: physically (well, electronically) holds the cash and securities, is the only party who can actually move them, and keeps the ledger everyone else's numbers have to match. A trust company is a specialized security company that can also legally act as the owner on your behalf in certain fiduciary roles (trustee, executor), a level of authority beyond simple safekeeping. An asset manager is more like the architect who designs what should go inside the units at a large scale, sold as a packaged plan (a fund) rather than negotiated unit by unit. A TAMP is a franchise in a box: it hands a small property management company an entire back office, the paperwork systems, the renovation crews, the reporting, so they don't have to build all of it themselves.

The engineering lesson buried in that analogy: you will constantly be tempted to treat the advisor's system as truth, because that's the system with the nice UI and the CRM notes and the client relationship. It is not truth. The custodian's ledger is truth. Everything you build has to defer to that, explicitly, in the data model.

What's actually happening.

The separation of advice from custody.

At the center of US wealth management is a structural rule, not a convention: the firm that advises on your money is, by design, usually not the same firm that holds your money. Two regulated categories give the advice:
RIA (Registered Investment Adviser), registered with the SEC or a state securities regulator under the Investment Advisers Act of 1940 (or a state equivalent). An RIA acts as a fiduciary, legally obligated to act in the client's best interest, and typically charges a fee (often a percentage of assets under management) rather than earning commission on trades.
Broker dealer (BD), registered with the SEC and a member of FINRA. A BD executes securities transactions for clients and historically operated under a "suitability" standard rather than a full fiduciary one. Since Regulation Best Interest (Reg BI), effective June 30, 2020 and still an active FINRA examination priority as of 2026, broker dealers must act in a retail customer's best interest when recommending a securities transaction, account type, or investment strategy, a meaningfully higher bar than the old suitability rule, though industry commentary continues to debate whether it fully equals RIA level fiduciary duty. (We'll come back to Reg BI and the ADV form in L10, on regulated shop engineering judgment; for this lesson, just know the labels and that they imply different duty of care obligations baked into workflow, disclosure, and audit requirements.)

Neither of those categories, on their own, holds anything. That's a separate job:
Custodian, holds client cash and securities in safekeeping, settles trades, and maintains the authoritative record of ownership and holdings. Retail/RIA custody names you'll hear repeatedly: Schwab, Fidelity, Pershing. A custodian is not making investment decisions; it's the vault, the settlement engine, and the record book.
Trust company, a chartered entity (state or federally chartered) whose core license is fiduciary and trust powers: it can act as trustee, executor, or in similar fiduciary capacities, and it very often also provides custody as part of that role. The distinguishing feature versus a plain custodian is legal authority to act as a fiduciary owner on behalf of, not just to safekeep.

Two more roles round out the map, both narrower and easy to conflate with the others:
Transfer agent, maintains the official register of who owns a given security, on behalf of the issuer (the company or fund itself), and processes ownership transfers and dividend/distribution payments. This is a different job from custody: a custodian holds assets on behalf of your client; a transfer agent maintains the record of ownership on behalf of the issuing company or fund. You'll meet the transfer agent's data most concretely in mutual fund and alternative investment recordkeeping, where the custodian's position feed and the transfer agent's shareholder register both have to agree.
Clearing firm, handles the back office clearing and settlement of trades on behalf of broker dealers. A broker dealer that outsources this function is an "introducing broker"; the firm doing the clearing (e.g., Pershing, National Financial Services) is the "clearing broker." Clearing and custody functions overlap heavily in practice, several of the same firms show up in both lists, but the role being played (clearing a trade vs. custodying an asset) is conceptually distinct.

Asset managers and TAMPs, who builds what gets held.
Asset manager, a firm that builds and manages investment products (mutual funds, ETFs, separately managed accounts) that advisors then select for clients. An asset manager typically never touches a specific client's custody relationship; it manufactures the product, the custodian holds the client's position in that product.
TAMP (Turnkey Asset Management Platform), a packaged, outsourced service that bundles investment management, portfolio construction, trading/rebalancing, performance reporting, and tax management, usually billed as an AUM based fee, aimed at RIAs who don't want to build all of that machinery themselves. Named examples that recur consistently in industry sources: Envestnet, AssetMark, GeoWealth. A TAMP integrates with custodians and clearing firms to actually move assets and execute trades, it is a layer on top of custody, not a replacement for it.

None of the vendor names above are endorsements or rankings, they're offered purely so you recognize the vocabulary when it appears in a requirements meeting or an integration spec.

Why Wilmington, Delaware specifically.

Delaware, and Wilmington in particular, became a trust and custody center for reasons that are legal infrastructure reasons, not incidental ones:
A long standing, sophisticated body of trust law, including favorable and flexible statutory treatment for trust structures.
A specialized Court of Chancery, a court built specifically for business and fiduciary disputes, giving trust and corporate matters faster, more predictable, more expert adjudication than a general civil court.
Over a century of accumulated institutional history and expertise, Wilmington Trust, founded in 1903, is a concrete anchor point for how long this concentration has been building.

This is the same underlying dynamic that made Delaware the dominant U.S. corporate charter jurisdiction generally: legal predictability and specialized courts attract institutions, institutions attract professional service firms (lawyers, trust officers, fund administrators), and that concentration compounds over decades. If you're building software for a firm headquartered in Wilmington, this history is why trust account registrations, fiduciary role modeling, and multi generational account structures show up constantly in the requirements, trust business isn't a side case here, it's core business. (This lesson deliberately doesn't cite specific statute names or sections, the legal/historical rationale above is well established, but statute level detail wasn't verified for this guide and shouldn't be asserted from memory.)

What a "wealth management platform" is actually made of.

Here's the part that surprises engineers coming from a single product SaaS background: there is essentially never one system called "the wealth management platform." It's a federation of specialized systems, frequently from different vendors, that pass data to each other mostly in batch files, overnight. The recognizable categories:
Portfolio accounting engine, the system of record for transactions, positions, valuations, and performance calculations. This is the ledger; everything downstream reads from it. (Named category players that recur in industry sources: Orion, Envestnet Tamarac, Addepar, Black Diamond, SS&C Advent, listed here neutrally, with no ranking implied.)
CRM, client relationships, meeting notes, household structure, communication history. (Redtail is a wealth management specific name that recurs in sources; general purpose CRMs like Salesforce also appear in this space.)
Reporting, client facing statements and performance presentations, which may live inside the portfolio accounting engine or as a separate rendering layer reading from it.
Trading / rebalancing, generates orders to bring actual holdings in line with a target model, sends them to the custodian or clearing firm for execution.
Billing, computes advisory fees off of valuations (we cover this in depth in L08) and often lives as its own module because the rounding and proration rules are genuinely gnarly.
Document vault, stores signed account paperwork, statements, trade confirmations, tax documents, frequently a separate compliance driven system with its own retention rules.

These systems are stitched together mostly by custodian files landing overnight (positions, transactions, cash, prices, the subject of L09) and by the portfolio accounting engine's own nightly processing cycle (L06). The unglamorous truth: the "platform" is really a nightly ETL pipeline with a CRM bolted on the front and a PDF generator bolted on the back.

What this means for the batch: almost none of these systems talk to each other in real time. Design instincts imported from consumer SaaS, "just call the other service's API and get a synchronous answer", routinely fail here, because the source of truth for a given business date often doesn't exist until the overnight cycle finishes reconciling it. Don't assume same day sync is available just because it would be convenient.

The first question at any new firm.

Given all of the above, here's the single most valuable question you can ask walking into a new wealth management engineering job, before you write a line of code:

"Which system is the book of record for positions?"

The honest answer is almost never simple. It might be:
The custodian's file, full stop, the portfolio accounting engine is just a cached, enriched copy.
The portfolio accounting engine, built from transactions and reconciled against the custodian file daily, meaning it can legitimately diverge from the custodian for hours until reconciliation runs and either confirms agreement or raises a break.
Two different answers depending on account type (e.g., custodied assets follow the custodian; alternative/illiquid assets that have no custodian feed are manually maintained and are the book of record because nothing else has the data).

Whichever it is, that answer determines: what your API layer is allowed to treat as "live," what "as of" means on every screen, and where a reconciliation break gets raised when two systems disagree. Get this wrong at the start and you'll build features on top of a number that quietly isn't authoritative, which is the single most expensive mistake to unwind later, because by the time it surfaces, dozens of screens and reports have been built assuming it was.

Caption: advice and custody are separate legal roles; nearly every arrow above ends at "reconciles to the custodian."

What this means for the schema.

The industry map lesson has one big, concrete data modeling consequence: your entity model needs a first class notion of "which party plays which role, for which asset, under which legal capacity", and it needs to distinguish the party who decided from the party who holds.

A naive schema conflates "advisor firm" and "custodian" into a single institution table, or worse, hardcodes an assumption that your own portfolio accounting system's numbers are ground truth. Neither survives contact with a real firm.

An illustrative (not exhaustive, see L02 for the full account/ownership model) sketch of the core distinction to carry from day one:

The two fields worth pausing on:
firm role as an enum, not free text. You will be asked, constantly, "who can we show this data to," "who is allowed to place a trade here," "who is the fiduciary of record for this account." Every one of those questions is answerable by joining through firm role and relationship type, but only if the distinction between "advises" and "holds" is structural, not something buried in a firm's display name.
is book of record for forces the "which system is truth" conversation into the schema itself, rather than leaving it as tribal knowledge that new engineers have to be told in a hallway. If a report needs a position number, it should be able to trace, programmatically, which firm's feed that number is sourced from and treated as authoritative.

Effective dating on AccountFirmRelationship matters more than it looks. Advisors change firms, custodians get replaced during a firm wide conversion, trustees get appointed and removed. If this relationship isn't temporal, you cannot correctly answer "who was the advisor of record on this account last March", which is exactly the kind of question that shows up in an audit or a client dispute. This is the same discipline you'll see recur in L02 (household/account modeling), L05 (bitemporal transactions), and L07 ("compute once, versioned, immutable").

The workflow (copy this).

When you land in a requirements conversation at a new wealth management shop, or even just reading an unfamiliar system for the first time, work through these questions in this order:
"Which firm(s) are we? RIA, broker dealer, both (a 'dual registrant'), custodian, trust company, or a TAMP/vendor serving one of those?" This tells you what regulatory obligations and what data ownership boundaries apply to your own system.
"Which system is the book of record for positions?" Ask this before you ask about the schema, the API, or the UI. It will save you weeks.
"When our numbers and the custodian's numbers disagree, what happens? Who sees it, and how fast?" This is the reconciliation question, and the answer tells you whether reconciliation is a real, gated process or an afterthought (a strong signal about the maturity of the shop's engineering culture).
"For account types with no custodian feed, trusts holding real estate, private funds, closely held business interests, who is the book of record, and how does that data get in?" These are the accounts where "the custodian is truth" breaks down, because there is no custodian feed at all, and you find out fast whether the team has thought this through.
"Which of these systems (portfolio accounting, CRM, reporting, trading, billing, document vault) exist here, and which vendor, if any, provides each one?" This tells you the integration surface you're actually going to be working against, and which ones talk to each other only via nightly file.
"Do we operate as a custodian/trust company ourselves, or only as an advisor sending instructions to someone else's custody platform?" This is the single biggest determinant of whether you'll ever be writing code that actually moves money and securities, versus code that only requests that someone else move them.

Produce the artifact.

Build a one page glossary card, the kind you'd tape to your monitor in week one, mapping each role to (a) what it legally does, (b) what data it's authoritative for, and (c) what to never assume about it. Example starter (extend this as you learn your specific firm's setup):

Keep this card open during your first month of design conversations. Every time a term shows up that isn't on it, add a row.

Pitfalls.
Treating your own portfolio accounting engine as ground truth by default. It's a derived, reconciled copy in most shops. Design every "as of" field and every discrepancy handling path assuming it can be temporarily wrong.
Collapsing "custodian" and "clearing firm" into one concept because the same company (e.g., Pershing) often plays both roles. They're different jobs even when co located in one firm, a clearing relationship is about a broker dealer's trade settlement; a custody relationship is about asset safekeeping for the end client.
Assuming every account has a custodian feed. Trusts holding real estate, closely held business interests, and other alternative assets frequently have no electronic feed at all, someone is manually keying valuations, and your schema needs to represent "manually maintained, no external reconciliation source" as a legitimate, first class state, not an error case.
Treating advisor firm and custodian firm relationships as static. Advisors move firms, firms get acquired, custodial relationships get renegotiated during platform conversions. If AccountFirmRelationship isn't effective dated, historical questions (audits, disputes, "who was responsible in March") become unanswerable.
Conflating "fiduciary" with "does more paperwork." Fiduciary duty (RIA, trust company acting as trustee) is a specific, elevated legal standard with real audit and disclosure consequences (see L10), it isn't just a marketing distinction, and systems serving fiduciary roles often need stricter change control and documentation trails than systems serving suitability standard relationships.
Assuming vendor market position from a single article. Don't build integration priority or architecture decisions around claimed market share rankings among portfolio accounting vendors, those claims are frequently vendor adjacent and unverifiable; ask the firm which vendor they actually run.

Common misconception.
"The advisor's system has the real numbers, the custodian is just where the money technically sits, like a bank account behind the scenes."

Backwards. The custodian's ledger is the legally authoritative record of what is actually owned; the advisor's system (however slick its UI) is a derived, reconciled view that must match it, or a break gets raised. If you build assuming the reverse, you'll eventually ship a feature that trusts a number the industry itself doesn't trust until it's reconciled.
"A trust company is basically just a bank with a fancier name."

A trust company's defining feature is chartered fiduciary authority, the legal power to act as trustee or executor, standing in the owner's shoes for certain decisions, which is a different, higher stakes capacity than simply holding assets in custody. Many trust companies also provide custody, but the fiduciary capacity piece is the distinguishing license, not an optional extra.

Check yourself.

What's the structural difference between an RIA and a broker dealer, and why does it matter for how their software gets designed?
An RIA is a fiduciary (Investment Advisers Act) obligated to act in the client's best interest; a broker dealer executes trades and, since Reg BI (compliance date June 30, 2020), must act in the client's best interest when making a recommendation, a higher bar than the old suitability standard, though the two aren't universally agreed to be equivalent. This affects disclosure requirements, audit trails, and how strictly recommendation logic and its documentation need to be tracked in the system.

Name three things a custodian is authoritative for, and one thing it is not.
Authoritative for: cash and security positions, settled transactions, official record of ownership. Not authoritative for: investment recommendations/advice, or (typically) assets with no custodian feed at all, such as many alternative/illiquid holdings.

Why is Wilmington, Delaware specifically a trust and custody hub, in verifiable terms (not vague "business friendly" hand waving)?
A long standing, flexible body of Delaware trust law; a specialized Court of Chancery providing expert, predictable adjudication of trust and fiduciary disputes; and over a century of accumulated institutional history and expertise, anchored concretely by firms like Wilmington Trust (founded 1903). This is the same legal infrastructure dynamic that made Delaware the dominant corporate charter jurisdiction generally.

List the six plus system categories that make up a "wealth management platform" and say, for each, what it is the system of record for.
Portfolio accounting engine (transactions/positions/valuations/performance); CRM (client relationship data, household/communication history); reporting (client statements, often reads from portfolio accounting); trading/rebalancing (orders to align holdings to a model); billing (fee calculation off valuations); document vault (signed paperwork, confirms, tax docs, often with its own retention rules).

What is the single most important question to ask on day one at a new wealth management firm, and why does the order matter?
"Which system is the book of record for positions?" It matters first because every other architectural decision, what "as of" means, what counts as an error vs. an expected temporary divergence, where reconciliation breaks get raised, depends on knowing which system's numbers are allowed to be treated as ground truth.

Why shouldn't "custodian" and "clearing firm" be modeled as the same role even when one company plays both?
They represent different legal/functional jobs: custody is asset safekeeping on behalf of the end client; clearing is back office trade settlement on behalf of a broker dealer. The same firm (e.g., Pershing) commonly does both, but a schema that merges them loses the ability to correctly represent a firm that does only one, or an account where those two functions are split across two different companies.

Terms used.
RIA, see./dictionary.md
Broker dealer, see./dictionary.md
Custodian, see./dictionary.md
Trust company, see./dictionary.md
Asset manager, see./dictionary.md
TAMP, see./dictionary.md
Transfer agent, see./dictionary.md
Clearing firm, see./dictionary.md
Reg BI (Regulation Best Interest), see./dictionary.md
Book of record, see./dictionary.md
Fiduciary duty, see./dictionary.md

Going deeper.
Next rung./L02 clients accounts ownership.md, how households, clients, legal entities, and account registrations actually get modeled, and why "one client, one account" always dies.
The nightly file heartbeat referenced above is covered in full in./L09 data flows and vendors.md.
The overnight portfolio accounting cycle and reconciliation as a gate are covered in./L06 portfolio accounting.md.
The regulatory landscape (Reg BI, Advisers Act fiduciary duty, Form ADV, KYC/AML) gets a full treatment in./L10 engineering judgment.md.
For general effective dated relationship modeling patterns beyond this domain, see././data modeling/ index.md and././domain driven design/ index.md.


Part 6. Clients Accounts Ownership.

Clients, Accounts, and Ownership: The Model That Gets Rewritten.
The relationship between a person and a pile of money is not "belongs to." It's a set of roles, each with a start date, an end date, and a specific set of things it authorizes.

Tier: Novice
Lesson handle: model it correctly.

TL;DR.
"One client, one account" is the schema every new engineer in this domain writes first, and it is wrong within a year, real households have joint accounts, trusts, custodial accounts for kids, and multiple advisors.
The durable shape separates three concerns: Party (a person or legal entity), Account (a registration with a custodian, holding assets), and AccountParty (a temporal join table carrying a role, owner, trustee, beneficiary, custodian, authorized agent).
Household is not a table you join accounts to by a foreign key and forget, it's a mutable, effective dated grouping that changes when people marry, divorce, or a kid turns 18.
Registration type (individual, joint tenants, IRA, trust, custodial/UTMA, corporate) determines which roles are even legal on an account, and drives tax treatment downstream.
Ownership in this domain is not a description field, it's an authorization surface: it answers "who is allowed to see this, instruct on this, and be paid from this," and it changes over time without ever losing the old answer.
The single most common new engineer mistake is modeling roles as columns (owner id, trustee id) instead of rows in a temporal relationship table, it works for the demo and breaks the first time a trustee changes.
Every role assignment needs a start date and often an end date; "who was the trustee of this account on March 3, 2023" is a real question auditors and compliance ask.

Intuition.

Picture a house. Naively you'd model it as, one house, one owner, done. But real houses have a deed with multiple names on it, a mortgage lender with a lien, a property manager who can authorize repairs but doesn't own it, and maybe a trust that technically holds title while a family member lives there. The deed office doesn't store "owner" as a single field, it stores a registry of interests, each with its own legal character, and that registry changes over time (someone refinances, someone dies, someone is added to the deed).

A wealth management account is the financial version of that house. It is never just "Bob's account." It might be:
Bob and his wife Carol's joint brokerage account (both can trade, both own the assets).
An IRA legally owned solely by Bob (Carol has no ownership interest, even though they're married and it shows up on the same household statement).
A trust account where Bob is the trustee, he can instruct trades and is legally responsible for it, but the beneficiaries are his kids, who own the economic benefit but can't touch the account.
A custodial account (UTMA) where Bob is the custodian for his minor daughter, who is the actual owner, until she turns 18 or 21 depending on the state, at which point the account's whole registration changes character.

Every one of these is a different shape of "who's involved and what can they do," and your schema needs to represent all of them without a special case per registration type. That's the whole lesson: stop modeling "who owns this" as an attribute, and start modeling it as a set of time boxed relationships.

What's actually happening.

The four building blocks.

Party. In industry vocabulary a "party" is any legal person who can be a party to a relationship, an individual human, or a legal entity (a trust, a corporation, an estate). This is a standard modeling pattern borrowed from broader business systems (see Party modeling in relational databases if that pattern is new to you) and it matters here because a trust is not a person but needs to be addressed, mailed statements, and screened for KYC/AML just like one. Treat "individual" and "legal entity" as two subtypes of the same superclass, because both can hold roles on an account.

Account. The account is the actual container of assets held at a custodian, it has a custodian account number, a registration type, and eventually positions, transactions, and a cash balance. The registration type is not cosmetic, it is the legal character of the account and it determines what's even possible. Common registration types you'll see on a whiteboard:

AccountParty (the relationship). This is the join between Party and Account, and it is the piece almost every new engineer underbuilds. It is not a foreign key on the account row, it's its own table, with a role (owner, trustee, beneficiary, custodian, authorized agent, power of attorney) and effective dates. The same person can hold different roles on different accounts, and different roles on the same account over time (a successor trustee steps in after the original trustee dies; the account doesn't get recreated, the relationship changes).

Household. A household is a business defined grouping of accounts and parties for reporting, billing, and advisory purposes, not a legal or custodial concept at all (the custodian doesn't know or care about your household grouping; it's internal to the advisory firm's books). It is deliberately loose: a household might include a married couple's joint account, each spouse's individual IRA, a trust they set up, and their college age kid's custodial account, all billed and reported together even though legally they're unrelated registrations. Households are also mutable and effective dated, a divorce splits a household into two, a re marriage merges two into one, and every one of those transitions has a date, because the firm needs to answer "what was in the Smith household as of last quarter's statement" even after the split.

What this means for the schema: if you take away one sentence from this lesson, it's this, ownership is a relationship with a lifespan, not an attribute with a value. Every place you're tempted to write owner id on the account table, stop and ask "could there be more than one, could it change, and will someone need to ask who it was as of a past date?" In this domain the answer is almost always yes.

Why "one client, one account" dies.

New engineers (and no shame in this, it's the obvious first cut) usually start with:

This survives approximately the first sprint. Then someone asks for a joint account (two clients, one account, foreign key breaks), then a trust account (the trustee isn't the "client" in any normal sense, and the beneficiaries need to show up on statements even though they don't have login credentials), then a household rollup for billing (a fee schedule that spans five accounts owned by three different legal parties), then a change of trustee mid year (the old model has no way to say "who was the trustee before June" without destroying history), then a custodial account transitioning to adult ownership at age 18 without ever closing and reopening the account (the underlying account number and its transaction history must persist, only the roles change).

Every one of these forces a migration if you started with owner id. If you start with Party / Account / AccountParty(role, effective dates) / Household, all of them are just new rows, not new columns or new tables.

Roles as an authorization surface, not a description.

The reason this matters more here than in, say, a typical CRUD app is that in wealth management, a role isn't just informational, it directly gates what the system will let happen. An "owner" role authorizes withdrawals and trade instructions and receiving 1099 tax forms. A "trustee" role authorizes trading and distributions per the trust document, but the trustee is not the tax owner, the beneficiaries usually are, for tax purposes, depending on trust type. A "beneficiary" role, before the owner's death, typically authorizes nothing operationally, they may not even be able to see the account, but it matters enormously for what happens on a death event. An "authorized agent" or "power of attorney" role lets someone instruct trades on an account they don't own at all.

If your system encodes ownership only as a description (a name printed on a statement) rather than as an actual authorization check ("does this party, in this role, on this date, have the right to do X"), you will eventually build a feature, trade entry, document access, a client portal login, that either lets the wrong person do something or blocks the right person. This is exactly the kind of thing that shows up as a finding in an internal audit, not a runtime crash, it fails silently until someone reviews access.

What this means for the schema.

Here is the shape that survives, as an illustrative entity sketch, column names and types are illustrative, not a spec:

A few design decisions in this sketch worth calling out explicitly:

AccountParty rows are never updated in place, they're closed and a new one is opened. When a trustee changes, you don't. You set end date on the old trustee's row and insert a new row for the new trustee with its own effective date. This is the same append preserving discipline you'll see for tax lots and transactions elsewhere in this guide, see Positions, Lots, and Cost Basis, the domain wide instinct is: don't destroy the historical answer to "what was true on date X."

Registration type constrains which roles are legal, and that's a business rule, not just documentation. An IRA cannot have a joint owner role, the tax code doesn't allow joint IRA ownership, so if your validation layer doesn't enforce that, someone will eventually create a joint IRA in the UI and it'll be a mess to unwind. This is exactly the kind of domain invariant that belongs in the write path, not just in a training doc, see Authorization for how to structure "this role is invalid on this entity type" checks generally.

Household membership is many to many and time boxed, not a foreign key on Account. An account can move between households (a divorce splits a joint household into two individual ones; the joint account itself might get split too, into two new accounts, or retitled). If Household were a single household id column on Account, you'd lose the ability to answer "which household was this account in when the Q2 statement was generated."

Ownership percentage matters for economics, role does not imply percentage. A joint account is often 50/50, but not always, some joint registrations allow unequal ownership splits for tax purposes, and beneficiary designations on a trust can be unequal (60% to one child, 40% to another). Don't assume means "100% of one owner", model the percentage as a separate field, and validate that the percentages of parties in an economic ownership role sum to 100% as of any given date.

The workflow (copy this).

When you're in a requirements meeting and someone starts describing "the client" or "the account owner," here's the order of questions that will make you sound like you've done this before:
"Is this a person or a legal entity?", establishes whether you're dealing with a Party that's an individual or a trust/corporation, which changes what fields even apply (date of birth vs. formation date, SSN vs. EIN).
"What's the registration type?", this single answer tells you the legal shape of the account and which roles are even possible. Ask it before you ask who the owner is.
"Who holds which role, and since when?", don't accept "the owner is Bob" as a complete answer. Ask whether there are joint owners, trustees, beneficiaries, or an authorized agent, and whether any of those relationships have an end date already on the books (a scheduled trustee succession, a beneficiary who turns 18 next year).
"Does this account belong to a household, and could that household change?", surfaces whether you need household level billing/reporting logic, and whether the household grouping itself needs its own history.
"What does this role authorize, specifically?", for any new feature (trade entry, statement access, a portal login), ask explicitly which roles are allowed to trigger it. Don't infer from "they're on the account."
"If this role changes, what happens to history?", ask whether past statements, past authorizations, and past reports need to reflect the old role holder as of their date, or whether it's acceptable to only ever show current state. In this domain, it's almost never acceptable to only show current state.

Produce the artifact.

Two artifacts worth having in your back pocket for this rung:

1. An ER sketch (Mermaid) of the core shape, to sanity check against whatever the firm's actual platform does:

Caption: Party and Account never touch directly, every ownership fact is a time boxed AccountParty row, and Household is a separate time boxed grouping over both.

2. A glossary of the roles, worth keeping next to your desk in month one, because the same word means different things in different mouths (a "client" to a rep of record may mean "whoever I talk to," which is not the same as "party with an owner role"):
Owner, legal and economic title holder; authorizes trading, withdrawals, receives tax documents.
Joint owner, co owner with full rights (commonly with rights of survivorship); each joint owner can typically act unilaterally.
Trustee, controls a trust account per the trust document; authorizes trades and distributions; not usually the tax owner.
Beneficiary, has an economic interest (present, in a trust, or contingent, on death of an owner); typically no operational authority while the owner/trustee is active.
Custodian (of a custodial account), controls the account on behalf of a minor owner until majority; distinct from the custodian (the bank/broker holding the assets), same word, two meanings, always disambiguate in conversation.
Authorized agent / power of attorney, granted operational authority (trading, sometimes withdrawals) without ownership.
Advisor / rep of record, not a Party role at all in the ownership sense; a separate relationship (Account to Employee) recording who at the firm services the account, used for billing/payout, not for asset ownership.

Pitfalls.
Modeling roles as columns. owner id, trustee id, beneficiary id on the account row. Works for the demo, breaks the moment there are two joint owners or a role change, and forces a schema migration under pressure instead of an INSERT.
Forgetting effective dating on the relationship, not just the account. Even engineers who correctly build an AccountParty join table often skip effective date/end date on it, because it "isn't needed yet." It's needed the first time compliance asks "who was authorized on this account on the date of this disputed trade."
Treating Household as a single foreign key. This silently prevents an account from ever changing households and destroys the ability to reconstruct a past household's composition, a real problem when a prior quarter's consolidated statement gets questioned.
Conflating "custodian" (a role on a custodial account) with "the custodian" (the bank/broker holding assets, discussed in L01). The word overloads in normal conversation constantly; disambiguate explicitly in your data model with distinct table/field names.
Assuming registration type is static. A custodial account transitions to full individual ownership at majority; a revocable trust can become irrevocable at the grantor's death; these are real, scheduled or event driven registration changes, not edge cases to punt on.
Skipping validation that role sets match registration type. If your write path lets someone attach a joint owner role to an IRA account, you've modeled the tables right but not the invariant, and the invariant is the part compliance actually cares about.
Assuming ownership percentages always sum cleanly. Rounding a set of unequal trust beneficiary percentages can itself produce a reconciliation style break if the stored percentages don't sum to exactly 100.000%, the same largest remainder discipline used in fee proration (see Fees, Billing, and Revenue) applies here too.

Common misconception.
"The account has one owner, and everyone else listed on it (trustee, beneficiary, joint holder) is just extra info I can bolt on as nullable columns."

This is the single most common wrong belief new engineers bring in, and it's understandable, most consumer apps really do have one owner per resource. In wealth management, the roles aren't extra info; they are independently meaningful legal facts, each authorizing different things, each with its own timeline, and the account can easily have zero, one, or several parties in the same role simultaneously (multiple co trustees, multiple joint owners, multiple beneficiaries with unequal splits).
"Household is just a way to group accounts by last name for a prettier statement."

Household is a business grouping used for real operational purposes, aggregated billing (see L08), consolidated reporting, and advisor assignment, and because it drives money calculations (fee proration across a household), getting its membership and its history wrong isn't a cosmetic bug, it's a billing bug.

Check yourself.

Why does "one client, one account" reliably break within a year of a real implementation?
Because real accounts have joint owners, trusts with trustees and beneficiaries, custodial accounts with a custodian and a minor owner, and roles that change over time (trustee succession, a minor reaching majority). A single owner id foreign key can express none of these without either losing history or forcing a schema migration each time a new case shows up.

What's the difference between a trustee and a beneficiary, in terms of what each role authorizes?
A trustee has operational control, they can authorize trades and distributions per the trust document, but is typically not the tax owner. A beneficiary has an economic interest in the account's assets but typically no operational authority while the trust is active; their role becomes operationally relevant mainly at a triggering event like the grantor's death.

Why does the AccountParty relationship need effective date and end date, rather than just being updated in place when a role changes?
Because the firm needs to be able to answer "who was authorized on this account as of a specific past date", for audit, dispute resolution, and compliance purposes. Updating the row in place destroys that historical answer; closing the old row and opening a new one preserves it.

Why is Household modeled as its own time boxed many to many relationship rather than a foreign key on Account?
Because household membership changes over time (divorce splits a household, remarriage merges two) and because Households need to be reconstructable as of a past date for statement or billing questions. A single foreign key on Account can only represent the current household, permanently losing prior composition.

Why can't an IRA have a joint owner role, and what does that imply for your validation layer?
IRAs are single owner by law (a tax code constraint on retirement accounts), so a joint owner is legally impossible regardless of what the UI allows. This means registration type must actively constrain which roles are valid on an account, that constraint belongs in the write path validation, not just in documentation, or the system will let someone create an invalid registration.

Why does an unequal split of ownership or beneficiary percentages (e.g., 60/40) need the same rounding discipline discussed elsewhere in this guide for fee billing?
Because stored percentages that don't sum to exactly 100.000% (due to rounding) can themselves become a reconciliation style break, the same largest remainder style discipline used to make prorated fees sum exactly to the total applies to ownership/beneficiary splits, so the parts add up to the whole.

Terms used.
Party, see./dictionary.md
Account / registration type, see./dictionary.md
AccountParty / role (owner, trustee, beneficiary, custodian, authorized agent), see./dictionary.md
Household, see./dictionary.md
JTWROS (joint tenants with rights of survivorship), see./dictionary.md
UTMA/UGMA (custodial account), see./dictionary.md
Rep of record / advisor of record, see./dictionary.md
Effective dated / temporal relationship, see./dictionary.md

Going deeper.
L01, The Industry Map: who holds accounts (custodians) versus who advises on them, and why that separation matters for who even gets to record an AccountParty role.
L03, Securities, Identifiers, and Corporate Actions: the next layer down, what the account actually holds, and its own identity problem.
L04, Positions, Lots, and Cost Basis: the same append only, never overwrite discipline applied to tax lots instead of ownership roles.
L08, Fees, Billing, and Revenue: why household composition and effective dated advisor assignment directly drive fee proration correctness.
L10, Engineering Judgment in a Regulated Shop: PII discipline and information barriers, which build directly on knowing exactly who is authorized to see what././data modeling/ index.md: the general Party/Role/Relationship pattern this lesson specializes, if you want the underlying pattern in the abstract././domain driven design/ index.md: modeling roles and relationships as first class domain concepts rather than incidental columns.


Part 7. Securities And Identifiers.

Securities, Identifiers, and Corporate Actions: What You Are Actually Storing.
A "security" isn't a name and a price, it's a bundle of overlapping, jurisdiction owned identifiers glued to a row that periodically rewrites its own history.

Tier: Novice Lesson handle: model it correctly

TL;DR.
The thing your system calls a "security" is really an instrument master record, one row per tradable thing, but that thing can be equity, fixed income, a fund, an option, cash, or an alternative asset, each with different fields that matter.
There is no single universal ID. CUSIP (9 char, US/Canada, proprietary/licensed), ISIN (12 char, global, often wraps the CUSIP for US names), SEDOL (7 char, London Stock Exchange), FIGI (12 char, open standard, free), and ticker (exchange assigned, reused over time and across venues) all coexist and none of them is "the" identifier.
Because identifiers get reassigned, retired, and reused, you need an effective dated cross reference table keyed by identifier type + value + date range, not a single ID column on the security row.
Corporate actions, splits, mergers, spin offs, dividends, tender offers, aren't just "new data arriving." Some of them (splits, restatements) retroactively rewrite share counts and cost basis on positions you already reported last quarter.
Corporate actions come in three flavors: mandatory (no client choice), voluntary (client must elect), and mandatory with choice (something happens regardless, client picks the form). Each has a different data shape and a different failure mode.
Get the instrument identity model wrong and every downstream system, positions, performance, billing, statements, inherits the confusion silently, because nothing throws an error when two rows both think they're "AAPL."

Intuition.

Imagine a library that receives the same book from five different publishers, each stamping it with its own catalog number, none of which agree, and none of which is printed on the cover. The Library of Congress has one number. The publisher's ISBN is another. The used bookstore down the street has its own sticker. And every few years, the publisher issues a "revised edition" that quietly changes page numbers in every book already sold, including the copies sitting on your shelf. If your card catalog only has room for one identifier per book, and you picked the used bookstore's sticker because it was convenient, you have already lost.

That's a security. It isn't a string like "AAPL", that's just the exchange's parking lot ticket, reused for a different car whenever the old one drives away (tickers get recycled after delistings, and reused across different companies over the decades). The security has a legal, regulatory identity that several different institutions each independently register and license out, and it has a life story, splits, mergers, name changes, spin offs, that periodically requires everyone holding the old story to rewrite it to match the new one, retroactively, because performance and cost basis reporting have to stay internally consistent across the change.

Engineers coming from e commerce or SaaS backgrounds have an instinct that says "give each entity one durable primary key and move on." That instinct is exactly backwards here. The identifier is the volatile part. The security's economic identity survives; its labels do not.

What's actually happening.

Instrument types: not all rows are the same shape.

The instrument master has to cover several fundamentally different kinds of things, and pretending they're all "a security with a price" is where a lot of schemas go wrong:
Equity, common/preferred stock. Has shares outstanding, a listing exchange, dividend history.
Fixed income, bonds, notes. Has a coupon rate, maturity date, accrual convention, credit rating, and a face value vs market price distinction that equities don't have.
Mutual fund, priced once a day at NAV (net asset value), not continuously. No intraday price exists, a request for "current price" mid afternoon is a category error for a mutual fund.
ETF, trades intraday like an equity but wraps a fund like basket underneath. Behaves like equity operationally, reports like a fund conceptually.
Option, a contract, not an ownership stake. Has a strike, an expiration, an underlying instrument reference, and expires into either cash or delivery of the underlying, an event your model needs to represent as a lifecycle ending corporate action like event even though no issuer initiated it.
Cash, yes, cash is a "position" in this domain, usually modeled as a pseudo instrument (e.g., "USD cash") so the position and valuation tables don't need a special case.
Alternatives, private equity, hedge fund interests, direct real estate. Often no public identifier at all, priced infrequently (monthly/quarterly) by the manager rather than a market, and the biggest source of "we don't actually have a real time price for this" conversations.

What this means for the schema: a single Instrument table with a shared identity/reference data spine (identifiers, name, asset class, currency) plus asset class specific extension tables (FixedIncomeDetail, OptionDetail, FundDetail) beats one flat table with forty nullable columns, because it makes "does this instrument have a maturity date" a schema level question instead of a null check convention that new engineers will get wrong.

The identifier landscape.

Four identifiers show up constantly, and they are governed by different organizations with different economics:

The one clean, verifiable, engineering relevant contrast here: FIGI is free and open; CUSIP, ISIN, and SEDOL are proprietary and licensed. If you're scoping a new integration and someone floats "let's just use CUSIP as our internal key," the licensing question belongs in that same meeting, redistributing CUSIP data (e.g., in an API response to a third party) can require a license from CUSIP Global Services. That's a legal/commercial conversation, not just a technical one, and it's a real reason some platforms lean on FIGI internally even when CUSIP is what the custodian file uses on the wire.

The ticker deserves its own callout because it's the one every engineer instinctively reaches for, and it's the least trustworthy of the five. Tickers are assigned per exchange, get reused after a delisting, and the same ticker can mean two totally unrelated companies on two different exchanges, or the same company at two different points in time. "Look it up by ticker" is a demo quality shortcut, not a production identity strategy.

What this means for the schema: never pick a favorite. You need to store all of them, know which system of record issued each one, and know it's normal for two of them to legitimately point at the same instrument while a third one is temporarily ambiguous during a corporate event (see below).

Why you need a cross reference table, not a column.

Here's the part that breaks flat schemas. Identifiers are not permanent labels on an immutable thing, they get reassigned when a company changes its name, splits into two, gets acquired, or re lists after a reorganization. A CUSIP that meant "Company A, common stock" in 2019 can, after a merger, mean something entirely different by 2023, while the economic security that used to hold that CUSIP now holds a new one.

If your Instrument table has one CUSIP column, one ISIN column, and one Ticker column, updating them in place when a corporate event happens destroys the ability to correctly reprocess a transaction that was booked under the old identifier. A trade that settled in March referencing the old CUSIP will not join cleanly against an instrument row you overwrote in June.

The fix is an effective dated cross reference table: a separate table where each row is (identifier type, identifier value, instrument surrogate key, effective start date, effective end date). The instrument itself gets a durable internal surrogate key that never changes; every external identifier is a time boxed pointer to it.

A join against a transaction file now means: "find the identifier row of the right type whose value matches and whose effective range covers the transaction's trade date", not "find the instrument whose current CUSIP column matches," which silently gives you the wrong instrument the moment a CUSIP gets reassigned.

What this means for the batch: any nightly load that resolves an incoming file's security identifier to your internal instrument key must resolve it as of the file's business date, using the cross reference table's effective range, never against "whatever the identifier column says today." Get this wrong and a historical restatement run will quietly attach yesterday's trades to today's company.

Corporate actions: the events that rewrite the past.

A corporate action is any issuer initiated event that changes the terms of a security. They fall into three categories, and the category determines what your system has to do:
Mandatory, happens to every holder automatically, no election possible: cash dividends, stock splits and reverse splits, mergers, spin offs, ticker/name changes, mandatory redemptions.
Voluntary, the holder must actively elect to participate, and doing nothing is itself a valid (usually default) choice: tender offers, rights subscriptions, conversions.
Mandatory with choice, something happens to every holder regardless, but the form it takes is elected: a dividend paid in cash or in additional shares, holder's choice.

Most corporate actions are additive, a dividend posts a cash credit, done. But a subset of them are retroactive: they require rewriting share counts or cost basis on positions that were already reported as of a prior date, because a stock split isn't "new information about tomorrow," it's "the unit you were counting in has changed, as of a specific date, and every downstream number computed in the old unit is now wrong unless restated."

The clearest cases:
Stock splits and reverse splits, a 2 for 1 split doubles share count and halves per share price and per share cost basis for every open lot, effective the split date. If you don't adjust historical lot records, a performance report spanning the split date shows a 50% "loss" that never happened.
Spin offs, the original cost basis has to be allocated between the parent and the new spun off security, according to a ratio the issuer publishes (often after the fact, sometimes weeks later). Until that ratio arrives, you don't actually know the cost basis of either resulting position.
Mergers, similar cost basis allocation problem, plus the added complication that the acquired security may cease to exist entirely, requiring the old position to be closed out and a new one opened.
Restatements and corrections, a corrected dividend amount, or a busted trade correction, that requires reopening a prior business date's numbers and reissuing them.

What this means for the schema: corporate actions cannot be modeled as simple "apply and forget" events. Each one needs its own record with an announcement date, an ex date, a pay/effective date, the adjustment ratio or terms, and, critically, a link from every position/lot record it touched to the corporate action that adjusted it, so that "why does this lot's cost basis not match the original purchase confirmation" has a traceable answer six months later during an audit. This is the same append only, fully provenanced pattern the lots lesson (L04) builds on: nothing gets silently overwritten, everything that changes a historical number records what changed it.

What this means for the schema.

Putting it together, a minimally sane instrument + identifier model looks like this:

The two things worth staring at:
Instrument never stores an identifier directly. Every external ID lives in InstrumentIdentifier, effective dated, sourced. This is the single change that prevents the "which CUSIP is authoritative" argument from ever happening in your codebase.
CorporateActionAdjustment is the audit trail for retroactive rewrites. Every time a split or restatement changes a number that was already reported, there's a row that says exactly what changed and why, tied back to the event that caused it. Without this table, a client asking "why did my March statement's share count change in the June restatement" has no answer except "trust us."

The workflow (copy this).

When you're in a requirements meeting and the topic turns to instrument data, ask in this order:
"What's our source of truth for the instrument master, is it built in house, or licensed from a vendor (e.g., through the custodian feed)?" This tells you whether you're building identity resolution or consuming someone else's.
"Which identifier does each upstream feed use to reference a security?" Custodian files, pricing feeds, and trading systems often each default to a different one (CUSIP is common on US custodian files; FIGI shows up more in newer, vendor neutral integrations).
"Do we need to store more than one identifier per instrument, and do we need history on identifier changes?" If the answer is "we just need the ticker for display," push back gently, that's fine for a UI label, not fine for a join key.
"How do we currently detect and process corporate actions, what feed or vendor tells us one happened, and how much lead time do we get between announcement and effective date?" This surfaces whether the firm has a real corporate action processing step or is relying on positions just "showing up different" after the custodian applies the split themselves.
"When a split or restatement happens, do we adjust historical lots in place, or do we version them?" The answer tells you immediately whether cost basis history is trustworthy or whether there's a known gap.
"What happens to an open option position at expiration, is that modeled as a corporate action, a trade, or something else?" A good proxy question for how deep the instrument model actually goes.

Produce the artifact.

Illustrative glossary card, the kind of thing worth keeping next to your desk for the first month:

Illustrative ER sketch (Mermaid, one small piece worth drawing by hand):

Caption: identity lives in a time boxed side table; corporate actions are first class events with a traceable adjustment trail, not silent overwrites.

Pitfalls.
Picking one identifier as "the" key. Every identifier type is a partial view, licensed by a different organization, with its own reassignment rules. Store all of them you receive.
Treating tickers as stable. They're recycled. A historical query keyed on ticker alone will eventually return the wrong company.
Overwriting the identifier column on a corporate event. This is the single most common way a firm loses the ability to correctly reprocess a historical file after a merger or renaming.
Applying a split as a simple "multiply shares, divide price" script with no adjustment record. It works until an auditor or a client statement dispute asks "why did this change," and there's no row that says why.
Ignoring the announcement date to effective date gap. Corporate actions are usually announced before they take effect, sometimes with an election window (voluntary actions). A system that only reacts on the effective date has no way to represent "this is pending" or to give a client a deadline to elect.
Assuming alternatives and private assets fit the same identifier scheme. Many have no CUSIP/ISIN/FIGI at all, the instrument master needs to tolerate a null identifier gracefully rather than requiring one.
Modeling option expiration as "nothing happens." It's a lifecycle ending event that needs the same kind of explicit record keeping as a corporate action, even though no issuer triggered it.

Common misconception.
"The ticker is basically the primary key for a stock, CUSIP and ISIN are just extra fields we can ignore unless a report specifically asks for them."

In practice the ticker is the least reliable of the identifiers precisely because it's the most exchange local and the most frequently reused. CUSIP/ISIN/SEDOL/FIGI each have narrower, more stable governance, but even they get reassigned across corporate events, which is why the real fix isn't "pick a better single ID," it's "store all of them, effective dated, pointing at a durable internal key that never changes."
"Once we apply a stock split, the old data was just wrong, we should update it in place to reflect the new share count."

The old data wasn't wrong; it was correct as of the date it was reported. A statement issued in February, before a March split, correctly showed the pre split share count for February. What needs to happen is a new, dated adjustment record applied going forward from the split date, with the historical record preserved and the fact of the restatement made traceable, not a silent in place rewrite that makes it look like nothing ever happened.

Check yourself.

Why can't you use CUSIP as your internal primary key for an instrument?
Because CUSIPs get reassigned across corporate events (mergers, restatements) and are a licensed, proprietary identifier, tying your internal key to it means a corporate event can force you to change your own primary key, and it complicates any downstream redistribution of that ID. Instead, keep a durable internal surrogate key and map external identifiers to it through a time boxed cross reference table.

What's the one clearly verified difference in how CUSIP/ISIN/SEDOL are licensed versus how FIGI is licensed?
CUSIP, ISIN, and SEDOL are proprietary/licensed identifiers issued by commercial or exchange bodies (CUSIP Global Services/FactSet, national numbering agencies, and the London Stock Exchange respectively); FIGI is an open standard governed by the Object Management Group and is free to use and redistribute, with Bloomberg operating the OpenFIGI service as founding sponsor.

Give an example of a mandatory corporate action, a voluntary one, and a mandatory with choice one.
Mandatory: a cash dividend or a stock split, applies to every holder automatically. Voluntary: a tender offer or rights subscription, the holder must actively elect to participate. Mandatory with choice: a dividend that every holder receives, but where each holder chooses whether to receive it as cash or as additional shares.

Why does a stock split require a retroactive adjustment rather than just being recorded as a new transaction on the split date?
Because the split changes the unit shares are counted in, effective the split date, every prior lot's share count and per share cost basis computed in the old unit becomes inconsistent with post split reporting unless it's restated. Recording it only as a forward transaction would leave historical performance and cost basis reports showing a spurious loss or gain across the split date.

Why is an effective dated cross reference table safer than a single identifier column on the instrument record?
Because identifiers get reassigned over time (a CUSIP can mean a different company after a merger), a single mutable column loses the ability to correctly resolve historical transactions that referenced the identifier under its old meaning. An effective dated table lets you resolve "what did this identifier point to as of this business date" correctly for any point in history.

Why can't a mutual fund have an "intraday price" the way an equity does?
Mutual funds are priced once per business day at NAV (net asset value), computed after market close from the value of the fund's underlying holdings, there is no continuous market driven intraday price the way there is for an exchange traded equity or ETF. A request for a mutual fund's "current price" mid session is asking for something that doesn't exist yet that day.

Terms used.
CUSIP, see./dictionary.md
ISIN, see./dictionary.md
SEDOL, see./dictionary.md
FIGI, see./dictionary.md
Corporate action, see./dictionary.md
Ex date, see./dictionary.md
NAV (net asset value), see./dictionary.md
Cost basis, see./dictionary.md

Going deeper.
L02 clients accounts ownership.md, the account/ownership model this instrument model plugs into.
L04 positions lots cost basis.md, the tax lot layer beneath positions, and how corporate action adjustments propagate into lot level cost basis.
L06 portfolio accounting.md, where corporate action application sits in the ordered nightly cycle.
L09 data flows and vendors.md, how corporate action files actually arrive from custodians and vendors././data modeling/ index.md, general principles behind effective dated reference tables and durable surrogate keys././floating point/ index.md, why share count and price adjustments from splits must stay in exact decimal arithmetic, not floating point.


Part 8. Positions Lots Cost Basis.

Positions, Lots, and Cost Basis: Quantity Is the Easy Part.
A position tells you how many shares an account holds today; a tax lot tells you the honest, granular story of how each individual batch of those shares got there, and that story is what the IRS, the client's accountant, and your reconciliation job all actually care about.

Tier: Intermediate
Lesson handle: model it correctly.

TL;DR.
A position is a summary snapshot (account + security + as of date becomes quantity, market value). A holding in reports is usually that same snapshot enriched for display. Neither one, alone, tells you what the shares cost or when they were bought.
Underneath every position sits one or more tax lots, append only records of "this many shares, acquired on this date, at this cost, from this transaction." The position's quantity is just the sum of its open lots' quantities.
When shares are sold, the system must decide which lots get relieved: FIFO, LIFO, specific identification, or average cost (funds only). If no instruction arrives in time, the broker applies a default method, commonly FIFO.
Covered securities (acquired after the cost basis reporting phase in, generally after 2011) must have basis reported to the IRS and the client on Form 1099 B. Non covered securities don't require broker reported basis, the burden shifts to the client. Either way, unknown basis must never silently default to zero: that manufactures a fictitious gain.
The wash sale rule disallows a tax loss when a "substantially identical" security is bought within 30 days before or after a loss sale, but brokers are only obligated to track this within the same account, for identical CUSIPs. Cross account and cross security wash sales are the client's own problem, not the system's.
Lots need full provenance: which transaction created them, and which corporate action, wash sale adjustment, or transfer touched them since. Never overwrite a lot's history, append the adjustment as a new record that references what it modified.
Quantities and cost basis must be stored in decimal, not float, and must accommodate fractional shares (some platforms support hundredths or even further right of the decimal for DRIP and fractional share investing).

Intuition.

Imagine you have a big pickle jar labeled "Acme Corp shares." Every time you buy shares, you don't just dump them into the jar and lose track, you drop in a little bag with a label: 50 shares, bought March 3rd, $42.10 each. Buy more later, drop in another bag: 30 shares, bought June 14th, $51.00 each.

The jar, how many pickles total, what they're worth today, is the position. Anyone glancing at the jar just sees "80 pickles, worth $X." That's the fast, useful summary, and it's what most reports and most trading decisions need.

But the bags are where the real information lives. When you finally sell 40 pickles, someone has to decide which bags those 40 come out of, because the March bag and the June bag have different costs, and the difference between what you paid and what you sold for is what determines the tax bill. Grab from the March bag (bought lower) and you realize a bigger gain than if you grab from the June bag (bought higher, closer to today's price). Grab from whichever bag was designated in advance ("specific identification") and you get exactly the outcome the client's accountant planned for.

This is the whole lesson in miniature: the jar is the position, the bags are the tax lots, and "which bag do we grab from" is lot relief. Nothing about wealth management engineering is more common, more granular, or more silently important than getting the bags right, because the jar's total is trivial arithmetic, but every bag has its own life story (bought when, from what transaction, adjusted by what corporate action), and losing that story is how firms end up issuing tax documents to clients that are just wrong.

What's actually happening.

Position vs. holding: two views of the same pile.

A position is the accounting system's core summary record: for a given account, a given security, and a given business date, how many units are held and what they're worth. It's a derived, point in time fact, recomputed (or rolled forward) every night as part of the overnight batch (see L06).

A holding, in most platforms, is the same underlying fact shaped for presentation, enriched with things like sector, asset class, or account level allocation percentage, and often what a reporting or CRM system reads rather than what the accounting engine writes. The distinction matters less for the math and more for the architecture question you should always be asking: which table is the book of record, and which tables are read only derivatives of it? (This is the same "book of record" question from L01, now applied one level down, at the position rather than the platform.)

Neither the position nor the holding record, by itself, answers "what did we pay for these shares?" For that you have to go one layer deeper.

Tax lots: the layer beneath the position.

A tax lot is the atomic unit of ownership history: a specific quantity of a specific security, acquired at a specific time, at a specific cost, through a specific transaction. A position's quantity is the sum of the open (unsold) lots for that account/security. A position's cost basis, if you report one, is the sum of those lots' costs.

Lots are created by:
A buy transaction (the ordinary case, one buy, one new lot).
A transfer in from another custodian or account (the lot's cost basis and acquisition date are supposed to travel with the transfer, but "supposed to" is doing a lot of work here, this is a classic source of the "unknown basis" problem below).
A corporate action that creates new shares from old ones, a stock split adjusts existing lots' quantity and per share cost; a spin off creates a new lot in the spun off security, with cost basis allocated out of the parent lot according to an IRS published allocation ratio (see L03 for the corporate action taxonomy).
A wash sale adjustment (below), which doesn't create a lot from nothing but bumps the cost basis of a replacement lot upward by the amount of a disallowed loss.

Lots are closed (fully or partially) by a sell transaction, which requires the system to pick which lot(s) to relieve.

Lot relief methods.

When an account sells some but not all of its shares in a security, the system must choose which lots to draw down. The common methods:
FIFO (first in, first out), sell the oldest lots first. This is the most common default method when no other instruction is on file, and unknown acquisition date shares are typically treated as sold first under this default.
LIFO (last in, first out), sell the newest lots first. Some brokers support it as an election.
Specific identification ("Spec ID"), the client or advisor explicitly designates which lot(s) to sell, usually to manage the tax outcome (e.g., harvesting a loss from a specific high cost lot). This requires the instruction to arrive before or at the time of the trade, a late instruction can't retroactively change which lot was already relieved.
Average cost, used for mutual funds (and some DRIP programs): instead of tracking each lot's cost individually for sale purposes, the system computes a single average cost per share across all open lots and relieves at that average. Note this is a reporting/relief simplification, the underlying lots with their individual acquisition dates may still exist for holding period (short term vs. long term) purposes.

The engineering point: lot relief is not a UI nicety, it's a deterministic function applied at the moment of trade settlement, and it must be auditable after the fact, given a sell transaction, you must be able to reproduce exactly which lot(s) it drew from and why. If the relief method changes (client submits a late Spec ID instruction, or the account's default method changes), that's a new event with its own timestamp, not a retroactive rewrite of last month's tax lot report.

Covered vs. non covered securities, and the sin of basis equals zero.

The IRS's broker cost basis reporting rules split securities into two buckets, generally by when they were acquired relative to the applicable phase in:
Covered securities, the broker is required to track and report cost basis to both the IRS and the client, on Form 1099 B, when the position is sold.
Non covered securities, the broker has no obligation to report basis. The taxpayer (client) is on the hook for knowing and reporting their own cost basis.

The critical engineering rule that falls out of this: when a system does not know a lot's cost basis, it must record that basis as unknown, never as zero. Zero is not "no data," zero is an affirmative (and almost always false) claim that the shares were acquired for free, which manufactures a fictitious 100% of proceeds capital gain the moment they're sold. This is the single most consequential if you get it wrong fact in this lesson, and it recurs constantly in the real world scenario that creates unknown basis: an account transfer where the receiving custodian's data feed doesn't carry (or doesn't successfully carry) the original acquisition date and cost from the sending custodian. Your system needs an explicit "basis not available" state, distinguishable from a real zero cost lot (which can genuinely happen, e.g., certain gifted or demutualization shares), and it needs a 1099 B field that reflects "basis not reported" rather than fabricating a number.

The wash sale rule, and its real, narrower scope.

The wash sale rule disallows a taxpayer from claiming a tax loss on a sale if they buy a "substantially identical" security within 30 days before or after the loss sale. Instead of vanishing, the disallowed loss gets added to the cost basis of the replacement shares (and the holding period can carry over too), the loss isn't destroyed, it's deferred and folded into the new lot's cost.

The verified, and frequently misunderstood, nuance: brokers are only required to track and adjust wash sales within the same account, for identical CUSIPs. They do not, and are not required to, track:
Wash sales that span different accounts at the same firm (e.g., a loss sold in a taxable account, replaced 10 days later in an IRA at the same household).
Wash sales across "substantially identical" but not identical securities (e.g., a mutual fund and the ETF that tracks the same index, that's a substantially identical judgment call the IRS makes, not a CUSIP match a broker's system can automate).

This means your system's wash sale detection logic has a clean, narrow, and fully automatable scope (same account, same CUSIP, 30 day window), and an equally clean non scope that must not be silently assumed away: the client's own tax preparer is responsible for catching the cross account and substantially identical cases. If a requirements conversation asks you to "handle wash sales," the very next question is "within the account/CUSIP scope the broker is responsible for, or the broader scope only the client's accountant can see?", because building the broader case is a materially different (and much fuzzier) product.

Provenance: why lots are append only.

Every lot affecting event, the original purchase, a corporate action adjustment, a wash sale cost bump, a partial lot sale, should be its own row, referencing what created it and what it modified, never an in place edit to an existing lot's fields. This is the same append only, reverse and repost discipline covered in depth for transactions generally in L05; tax lots are simply the place where that discipline matters most, because a tax lot's history is its legal justification for a number that ends up on a government form.

Concretely: if a stock split changes a lot's quantity and per share cost, don't UPDATE the lot row, write a new lot adjustment record that references the original lot and the corporate action that caused it, and derive the lot's current state by folding the adjustment onto the original. If an auditor (or the client's accountant, or the IRS) asks "why does this lot show a cost basis of $51.00 instead of the $42.10 I paid," the answer needs to be a traceable chain of records, not a shrug.

Decimal precision and fractional shares.

Share quantities and per share costs must be stored as decimal types, never floating point (see././floating point/ index.md for why binary floating point silently corrupts values that must be exact). Beyond the ordinary "don't use float for money" rule, this domain has a second wrinkle: fractional shares. Dividend reinvestment (DRIP) and fractional share investing programs routinely produce quantities like shares, not just. Your quantity column needs enough decimal precision to hold that (a common practice is 6+ decimal places for quantity, versus 2 4 for currency amounts), and every downstream calculation, market value, cost basis, relief math, has to preserve that precision through to the final rounding step, not truncate early. An early truncation of a fractional share quantity is exactly the kind of tiny discrepancy that turns into a reconciliation break two systems downstream.

What this means for the schema.

The core relationship: one Position (a derived, as of summary) is backed by many TaxLot rows, and each TaxLot's history is built from an append only chain of LotEvent rows.

A few things worth calling out about this shape:
Position.quantity is a computed/rolled forward number, but its source of truth is for that account/security. If those two numbers ever disagree, that disagreement is itself a reconciliation break worth alerting on, not a value to just silently recompute over.
basis status is a first class field, not an inferred one. unknown must be a distinct, queryable state from a real cost basis. Any report or 1099 B generation logic that reads cost basis should have to explicitly handle the unknown case (e.g., render "basis not reported" rather than a dollar figure), make it impossible to accidentally coalesce unknown to.
LOT EVENT is append only and typed. event type tells you why the lot changed shape; source transaction id / source corporate action id tell you what caused it. A lot's current state (remaining quantity, current cost basis) is a fold over its events, not a mutable field you overwrite.
Wash sale adjustments are their own event type, scoped explicitly to same account/same CUSIP matches, which keeps the automatable case cleanly separated in the data model from anything a human tax preparer would have to catch by hand.
covered security and acquisition date travel with the lot, because they're what determines 1099 B reporting obligations and whether a gain is short term or long term, both of which are questions asked per lot, not per position.

The workflow (copy this).

When a requirements conversation turns to positions, holdings, or cost basis, ask in this order:
"Is this a position level or lot level requirement?", Many features (rebalancing, most reporting, most billing) only need position level quantity and market value. Don't build lot level plumbing for a feature that never needed it.
"Where does this account's lots come from, organic trading here, or a transfer in?", Transfers are where unknown basis is born. If transfers are in scope, the very next question is what the "unknown basis" state looks like on this platform and whether it already exists.
"What's this account's default lot relief method, and where does a client's Spec ID instruction get captured, and by when relative to trade date?", This determines whether relief is a same day deterministic function or something that can be revised up until a deadline.
"Are we asked to detect wash sales, and if so, within what scope?", Confirm it's the same account/same CUSIP scope brokers are actually obligated to handle, not an open ended "catch every wash sale" ask that quietly expands into tax advice territory.
"How does a corporate action touch existing lots here, do we adjust in place, or append an adjustment event?", If the existing system does in place updates, that's worth flagging as a gap, not silently replicating.
"What precision does quantity need, whole shares only, or fractional (DRIP, fractional investing)?", Changes your column types and your rounding rules immediately.

Produce the artifact.

A short, concrete deliverable: a reconciliation query sketch that checks a position's rolled up quantity against the sum of its open lots, the exact kind of check that should run every night as part of the reconciliation gate (see L06 and L10).

Alongside it, a one line glossary entry worth keeping in your own notes for the requirements meeting:
"Lot relief" = which specific batch of shares we're selling from. "Basis" = what we paid for it. "Covered" = broker must report basis to the IRS. "Wash sale" = a disallowed loss because you rebought fast, and we only catch it if it's the same account, same CUSIP.

Pitfalls.
Coalescing unknown cost basis to zero. The single most damaging default value in this domain, it manufactures phantom gains and produces an incorrect 1099 B.
Updating a tax lot's cost or quantity in place instead of appending an event. This destroys the audit trail an accountant or auditor will eventually ask for.
Assuming FIFO is universal. It's a common default, not a law of nature, the account's actual election (and any late but valid Spec ID instruction) has to be respected.
Treating wash sale detection as a fully general tax feature. Building (or worse, silently claiming to build) cross account or substantially identical security detection when the real scope is same account/same CUSIP is both extra unbounded work and a misrepresentation of what the system actually catches.
Using floating point for quantity or cost basis, or truncating fractional share precision early in a calculation chain, both produce small, silent discrepancies that surface downstream as reconciliation breaks nobody can explain.
Forgetting that a stock split or spin off must retroactively touch existing lots, not just create a new transaction, if the lot model can't represent "this old lot's cost basis was reallocated," the corporate action can't be booked correctly (see L03).
Not distinguishing position from holding for display. Treating a report layer "holding" table as if it were the book of record invites the two to drift silently out of sync.

Common misconception.
"The broker/system tracks all wash sales for the client automatically, so we don't need to worry about it beyond flagging same CUSIP trades."

Brokers are only obligated to track wash sales within the same account for identical CUSIPs. Anything broader, different accounts, "substantially identical" but non identical securities (like an index fund and the ETF tracking the same index), is outside the broker's automated obligation and falls to the taxpayer's own tax preparer. A system that implies full wash sale coverage beyond that scope is overpromising.
"If we don't know the cost basis, zero is a safe placeholder until we get better data."

Zero is never safe here, it's an affirmative false claim that the shares cost nothing, and it flows straight into gain calculations and tax documents. "Unknown" must be its own explicit state.

Check yourself.
Why do both a "position" table and a "tax lot" table need to exist, what does one have that the other doesn't?
The position is a fast, summary snapshot of quantity/value as of a date, good for reports, trading, and most day to day needs. It has no memory of individual purchase dates or costs. The tax lot is where acquisition date, cost, and holding period information live, granular enough to compute gain/loss correctly and support relief method decisions. Position quantity should equal the sum of open lot quantities, but the lot table carries information the position table structurally cannot.
A client sells 40 shares of a security they've bought in three separate batches over the years, with no specific lot instruction on file. Which lot(s) get relieved, and why?
Absent a timely specific identification instruction, the broker applies its default relief method, commonly FIFO, so the oldest lot(s) get relieved first (and, notably, lots with unknown acquisition dates are typically treated as sold first under this default too).
Why must "unknown cost basis" never be represented as zero?
A zero cost basis is a specific, affirmative claim that the shares were acquired for free. If the real basis is simply unrecorded (e.g., lost in a custodian transfer), defaulting to zero manufactures a fictitious full proceeds gain when the shares sell, misreporting to both the client and, for covered securities, the IRS via Form 1099 B. "Unknown" needs to be its own distinguishable status.
What exactly does the wash sale rule require a broker's system to track, and what is explicitly outside that scope?
Brokers are required to track and adjust wash sales only within the same account and only for identical CUSIPs, within the 30 day before/after window. Wash sales spanning different accounts (even at the same firm/household) or involving "substantially identical" but non identical securities are outside the broker's tracking obligation and are the taxpayer's own responsibility.
A stock split occurs on a security an account has held across two lots purchased at different times. How should the system record the effect on those lots?
As a new lot event (e.g., a split adjust record) referencing the corporate action and each affected lot, adjusting quantity and per share cost, not as an in place edit to the existing lot rows. The lot's current state is derived by folding this event onto its prior history, preserving the append only audit trail.
Why does share quantity typically need more decimal precision than a currency amount, and what's the risk of truncating it early?
Dividend reinvestment (DRIP) and fractional share investing can produce quantities like 12.734891 shares, well beyond the 2 decimal places usually sufficient for currency. Truncating that precision early in a calculation chain (market value, cost basis, lot relief) introduces small errors that compound and typically surface later as an unexplained reconciliation break.

Terms used.
Position, see./dictionary.md
Holding, see./dictionary.md
Tax lot, see./dictionary.md
Lot relief method (FIFO / LIFO / Spec ID / average cost), see./dictionary.md
Covered / non covered security, see./dictionary.md
Form 1099 B, see./dictionary.md
Wash sale rule, see./dictionary.md
Cost basis, see./dictionary.md
Corporate action, see./dictionary.md
Book of record, see./dictionary.md

Going deeper.
L01 industry map.md, the "which system is the book of record" question this lesson answers at the position level.
L03 securities and identifiers.md, corporate actions in depth, including the retroactive ones that create lot adjustment events.
L05 trade lifecycle settlement.md, the append only, reverse and repost transaction discipline that tax lots follow at a finer grain.
L06 portfolio accounting.md, where the position vs lots reconciliation check fits into the nightly cycle.
L10 engineering judgment.md, reconciliation as the core discipline this whole lesson is in service of././floating point/ index.md, why decimal, not float, for every quantity and cost figure in this lesson././domain driven design/ index.md, modeling append only event histories like the lot event chain here.


Part 9. Trade Lifecycle Settlement.

The Trade Lifecycle: Trade Date, Settlement Date, and the Append Only Ledger.
A trade isn't one event, it's a chain of five or six events spread across a day and a half, and the two dates it produces (when it happened, when it becomes real money) are the single most common source of "the numbers don't match" bugs in this industry.

Tier: Intermediate
Lesson handle: model it correctly, every transaction table, every cash balance, every report needs to declare which date basis it's using, and you need to be able to say why in a design review.

TL;DR.
A trade moves through distinct stages, order, execution/fill, allocation, confirmation, clearing, settlement, and each stage can be its own system event with its own timestamp.
Trade date is when the transaction is agreed. Settlement date is when cash and securities actually change hands and ownership legally transfers. They are almost never the same day.
US equities and most other broker dealer securities settle T+1 as of May 28, 2024 (SEC rule adopted February 2023). T+0 is discussed as a long term industry aspiration but has no scheduled date, never assert one.
Every report, balance, and API response must declare its basis explicitly: trade date or settlement date. Mixing them silently is the single most common source of "the numbers don't match" bugs in this domain.
Corrections are never destructive edits. A bad trade is reversed with an equal and opposite entry and re posted correctly, the ledger only ever grows.
Financial transactions are bitemporal: they carry both a business meaningful effective date and an immutable entry timestamp recording when the system actually learned about it. This is what lets you recompute "what did we believe on March 3rd" versus "what do we now know actually happened on March 3rd", both as issued and as restated.
If your transaction table has an UPDATE statement anywhere near it, you've probably modeled it wrong.

Intuition.

Think about mailing a check versus the check clearing. You write the check on Tuesday, hand it to your landlord, and in your mind rent is "paid", that's Tuesday's date on the check. But your bank account doesn't actually lose the money until your landlord deposits it and the check clears, which might be Thursday or Friday. If you check your bank balance Wednesday morning, is the rent money still "yours"? Depends entirely on which question you're asking: "what have I agreed to spend" (Tuesday) or "what can I actually spend right now" (Friday). Anyone who has ever bounced a check because they spent against the wrong number has lived this bug personally.

Wealth management runs the exact same distinction, at industrial scale, on every single trade, every single day: trade date is "I agreed to spend it" and settlement date is "the money's actually gone." A portfolio can show a security as owned (trade date basis) days before the cash to pay for it has actually left the account (settlement date basis), and both statements are simultaneously true, they're just answering different questions. The entire discipline of this lesson is building systems that never let those two questions get confused with each other.

The second piece of intuition: imagine a bank ledger that physically cannot be erased, like a ship's log, or double entry bookkeeping done in ink. If the captain logged the wrong heading, you don't scratch it out; you write "correction: previous entry was wrong, actual heading was X" as a new line, with today's date on it, referencing which old line it corrects. Anyone auditing the log later can reconstruct exactly what the crew believed at every point in time, and also reconstruct what actually happened. That's the append only ledger, and it's non negotiable in a regulated financial system, because "what did the system say we believed on that date" is a real, auditable, legally meaningful question that a mutable row can never answer.

What's actually happening.

The lifecycle, stage by stage.

A single retail trade, "sell 100 shares of XYZ", is not one database row. It's a sequence of distinct business events, each of which may be captured by a different system and may carry its own timestamp:
Order, the instruction is created (client directs the advisor, or the advisor/portfolio manager decides as part of a rebalance). Not yet executed; can still be cancelled.
Execution / fill, the order actually trades on a venue or against a market maker. A single order can produce multiple fills at different prices and times (a 10,000 share block order might fill in fifty pieces across a morning). The average of the fills becomes the execution price for the order.
Allocation, when an order was placed in bulk (a "block trade" covering many client accounts at once, common for a portfolio manager rebalancing 200 accounts identically), the aggregate fill has to be allocated down to each individual account, typically pro rata by intended size, sometimes with rounding rules for odd lots.
Confirmation, the broker dealer sends a trade confirmation (a "confirm") to the custodian and often the client, formally stating what was bought/sold, at what price, on what date. This is the legally significant "this trade happened" record.
Clearing, the clearing firm (see L01) matches the buy side and sell side of the trade, nets obligations, and prepares the actual exchange of cash and securities.
Settlement, cash and securities actually move. Ownership legally transfers. The custodian's books update to reflect the new position and the new cash balance.

This whole chain, for most US securities today, spans from trade date (T) to settlement date (T+1): one business day. Trade date is stage 2 (execution); settlement date is stage 6.

What this means for the batch: a portfolio accounting system isn't just recording "trade happened." It has to be able to represent an order that's been executed but not yet settled, a real, valid, in flight state that lasts at minimum a full business day, every single day, for every trading account in the firm.

T+1 as the current standard, T+0 as an aspiration, not a date.

The SEC adopted rules in February 2023 shortening the standard settlement cycle for most broker dealer securities transactions from T+2 to T+1, with a compliance date of May 28, 2024. That transition has already happened; T+1 is the standard as of this writing. It is worth internalizing that this cycle has moved before (T+3 becomes T+2 in 2017, T+2 becomes T+1 in 2024) and there is active industry conversation about moving further to T+0 (same day settlement), but that conversation has no adopted rule and no compliance date. Treat T+0 the way you'd treat "eventually we might" in a product roadmap: real intent, zero schedule. Never write code, a report, or a conversation turn answer that asserts a T+0 date, because there isn't one, and inventing one is exactly the kind of fabrication this guide is built to avoid.

What this means for the schema: whatever field or constant represents "the settlement cycle" should be configuration, not a hardcoded assumption baked into date arithmetic. It has changed twice in less than a decade, applies differently by instrument type (options and government securities have historically had different cycles than equities), and will likely change again on a timeline nobody can predict. A SettlementCycleDays value per instrument type, versioned by effective date, ages far better than sprinkled through the codebase.

Why "which date basis?" is the load bearing question.

Once you accept that a trade produces two dates, every single downstream number has to pick one:
A position or holdings report can be asked "what do I own as of trade date" (I've agreed to buy it, it's mine in spirit and for performance measurement purposes) or "as of settlement date" (it's actually, legally, mine, this is what a custodian statement typically reflects for cash purposes).
A cash balance is the sharpest version of this problem. If a client sells $50,000 of stock today (trade date), can they spend that $50,000 tomorrow? No, not until settlement date, one business day later. A system that shows "available cash" on a trade date basis will let an advisor believe money is spendable a day before it legally is, which is exactly how you get a bounced wire or an overdraft.
Performance and return calculations (see L07) are conventionally done on a trade date basis, because performance is meant to measure the manager's decisions, not the custodian's settlement mechanics, a decision made today should count today, not two days later when the paperwork clears.
Reconciliation against the custodian file (see L09) is often the place these two bases collide hardest, because the custodian's authoritative position file is generally organized around settled positions, while the firm's own books may be carrying trade date positions intraday.

None of these choices is "wrong", trade date accounting and settlement date accounting are both legitimate, standard conventions, used for different purposes. The bug isn't picking one. The bug is a system where two screens, or a screen and a report, silently disagree about which one they picked, and nobody can tell by looking at either of them.

What this means for the schema: every date bearing balance, snapshot, or report has to carry an explicit basis indicator, not an implicit convention buried in a comment or a wiki page. A column or API field genuinely named is not over engineering here; it is the one piece of self documentation that prevents the most common bug in the entire domain.

Corrections: reverse and re post, never overwrite.

Say a trade was booked as "buy 100 shares" when the confirm actually says 1,000 shares, a fat finger, a mis transmitted allocation, whatever. The instinct of an engineer coming from a typical CRUD background is to find the row and. That instinct is wrong in this domain, for reasons that are structural, not stylistic:
Auditability. A regulator, a client, or an internal auditor needs to be able to answer "what did the system show on the day this happened, and what does it show now, and who changed it and when." An overwritten row destroys the first half of that question permanently.
Reconciliation stability. If yesterday's end of day reconciliation passed with the wrong quantity, and you silently overwrite it today, you've invalidated a reconciliation that was already signed off as correct, with no trace that it happened.
Downstream dependents. Performance figures, accruals, and billing calculations for every day between the bad post and the discovery of the error may have already been computed and (in some cases) reported to a client. Overwriting the source row doesn't retroactively fix numbers that were derived from it and already left the building.

The standard fix is: post a reversing entry, then post the correct entry, both as new, dated transactions.

Notice the correction entry carries two dates: the entry date (when the correction was actually made, Aug 5th) and the as of or effective date it's correcting (Aug 3rd, the original trade date). This is called an "as of trade" or "as of correction" in the industry, and it's the concrete mechanism that lets a system honestly say both "here's what we believed on August 3rd" and "here's what we now know is true, restated for August 3rd."

What this means for the schema: a transaction/ledger table should have no update path for economic fields (quantity, price, amount) after posting. The only legitimate "edit" operation is inserting a new reversing row plus a new correcting row, both referencing the original transaction's ID. If your ORM or migration tooling makes UPDATE the path of least resistance, that's a sign the abstraction is fighting the domain.

Bitemporal transactions: two independent clocks.

Every transaction in this domain genuinely needs two separate timestamps, tracking two separate questions:
Effective date (a.k.a. business date), the date the event is true in the business world: when the trade actually happened, when the dividend was actually paid, when the correction's effect actually applies. This is "as of" time.
Entry timestamp (a.k.a. system date, or "knowledge date"), the moment the system actually recorded the row, immutable once written. This is "as of when we found out" time.

These two clocks are usually identical (you post today's trade today) but they diverge constantly, and the divergence is exactly what corrections, late arriving custodian files, and corporate action restatements produce. A dividend corrected six weeks after the fact has an effective date six weeks in the past and an entry timestamp of today. A late trade confirm that arrives a day after the trade actually happened has an effective (trade) date of yesterday and an entry timestamp of today.

This is what "bitemporal" means in this domain, and it's what makes two distinct, both legitimate questions answerable from the same table:
"As issued": what did we report/believe as of close of business on date X, using only the data we had entered by that point? (Query: effective date = X AND entry timestamp = X's close.)
"As restated": what do we now know, with the benefit of hindsight and every correction since, actually happened as of date X? (Query: effective date = X, entry timestamp = now.)

Both are real, legally meaningful answers a firm may be asked to produce, an as issued client statement is what the client actually saw and relied on; an as restated number is what an auditor or a corrected tax document needs to show. A single timestamp table cannot answer both. A bitemporal table can, and can do it forever, for any historical date, without special casing.

What this means for the schema: two non nullable date/timestamp columns on every transaction row, neither of which is ever mutated after insert:

No updated at. No UPDATE grants on economic columns in production. reverses txn id is how a correction chain is threaded back to what it fixes; as of effective date is how a correction posted today declares which historical business date it's actually restating.

What this means for the schema.

Pulling the whole lesson together, the shape that survives contact with a real requirements meeting has three structural properties, all of which trace directly back to the mechanics above:
Every transaction row is append only and carries two dates plus one timestamp: trade date (the effective/business date the economic event pertains to), settlement date (when cash/securities actually move), and entry timestamp (when the system learned about it, immutable). Corrections thread through reverses txn id and, where relevant, as of effective date.
Every derived balance or report declares its basis explicitly, a Basis field or equivalent, not an implicit convention. A "cash available" screen, a "positions as of" report, and a performance calculation are legitimately allowed to use different bases from each other; they are never allowed to be ambiguous about which one they're using.
Position and balance state at any historical date is always a computed projection over the transaction ledger, never a separately mutated snapshot of truth. (Lesson L06 covers how that nightly computation actually runs, the load/post/value/reconcile cycle, but the reason it can safely rerun idempotently for any business date is precisely because the ledger beneath it never gets mutated in place.)

Caption: one trade produces two dates that live a business day apart, everything downstream must say which one it means.

The workflow (copy this).

When a requirements conversation turns to trade processing, corrections, or "why don't these two reports match," ask, in this order:
"Is this field trade date or settlement date?", for literally any balance, position count, or report figure being discussed. If the answer is "I'm not sure" or "does it matter?", that's the bug, right there, before a line of code is written.
"What happens when a trade gets corrected after the fact, is there an existing table, or does someone update the original row?", this tells you immediately whether you're inheriting a clean append only model or a mutable one you'll need to migrate.
"Do we need to be able to answer 'what did we report on date X' versus 'what do we now know was true on date X'?", if yes (and in a regulated shop, the honest answer is almost always yes, even if nobody's needed it yet), you need the second timestamp, not just the first.
"Where does the settlement cycle length live, is it hardcoded, or configurable per instrument type and effective date?", given the cycle has changed twice in under a decade, this reveals whether the existing system will survive the next change gracefully or require a scramble.
"When a block trade gets allocated across many accounts, what's the rounding rule, and where does the remainder go?", a real, concrete allocation question that shows you understand stage 3 isn't trivial.
"What's the reconciliation point between our trade date books and the custodian's settlement date file?", sets up the connection to L09 and signals you already know the custodian file is the ground truth for settled state.

Produce the artifact.

An illustrative worked reconciliation, showing why the two bases diverge for exactly one business day and how a correction two days later gets threaded through cleanly. All figures are invented for illustration only.

Scenario: Account 8842 buys 500 shares of a security on Monday, Aug 3, 2026 (trade date). Settlement is one business day later, Wednesday Aug 5 (T+1, skipping the assumption of no holiday). On Thursday Aug 6, the firm discovers the fill was actually 550 shares, not 500, and posts a correction.

Reading this table out loud in a design review is the actual skill this lesson is teaching: "the original buy posted Monday for settlement Wednesday; on Thursday we reversed it and re posted the correct quantity, both dated Thursday for entry purposes but tagged as restating the Monday trade date, so an as issued report pulled Tuesday still correctly shows 500 shares, and an as restated report pulled today correctly shows 550, and neither number required deleting or editing anything."

Pitfalls.
Treating trade date and settlement date as interchangeable "the date of the trade." They answer different questions and diverge by design, not by accident, for at least one business day on every single trade.
Building a cash available balance on trade date basis. This is the single most consequential version of the basis mixing bug, it tells a client or advisor money is spendable before it legally is.
UPDATE ing a transaction row to "fix" a bad trade. Breaks auditability, invalidates prior reconciliations silently, and leaves no trace a correction ever happened.
Hardcoding the settlement cycle as a fixed number of days in application code. It has changed twice in under a decade (T+3 becomes T+2 in 2017, T+2 becomes T+1 in 2024) and differs by instrument type.
Only storing one timestamp per transaction. Without a separate immutable entry timestamp, you cannot distinguish "what we believed then" from "what we know now", a distinction auditors and clients both legitimately ask for.
Assuming an order and a fill are the same event. A single order can produce many fills at different prices; if your model can't represent a partially filled order, you'll misrepresent the actual execution price and the allocation math downstream.
Silently rounding allocation remainders without a documented rule. When a block trade is allocated pro rata across many accounts, fractional shares have to go somewhere by a defined, auditable rule, not wherever the floating point arithmetic happens to land. (See././floating point/ index.md, this is exactly the kind of context where float imprecision becomes a real reconciliation break, not just a rounding curiosity.)
Asserting a T+0 date. There isn't one. State it as an aspiration only.

Common misconception.
"Trade date and settlement date are basically the same thing, settlement is just when the paperwork catches up."

Settlement isn't paperwork catching up; it's the actual legal moment ownership transfers and cash becomes spendable. Until settlement, a "position" you show on trade date basis is a legitimate accounting convention, not yet a legally settled fact, and a system that blurs that distinction can tell a client they can spend money they don't yet legally have.
"Once T+1 rolled out, T+0 is obviously next and coming soon."

Industry commentary around the T+1 rollout explicitly noted that a further move to same day settlement isn't achievable with current technology and process maturity across the whole ecosystem. It's a stated long term aspiration with no adopted rule and no compliance date, treat it exactly that way in any document you write.
"If a trade was booked wrong, the cleanest fix is to just correct the row, nobody needs to see the mistake."

The mistake, and the fact that it was caught and fixed, is itself part of the auditable record. Reversing and re posting preserves that history; overwriting destroys it.

Check yourself.

What's the difference between trade date and settlement date, and why can't a cash available balance safely use trade date basis?

Trade date is when the transaction is executed/agreed; settlement date is when cash and securities actually change hands and ownership legally transfers, currently one business day later (T+1) for most US broker dealer securities. A cash available balance on trade date basis would show money as spendable before it's legally settled, which can lead a client or advisor to spend money that hasn't actually arrived yet.

Why is T+0 unsafe to mention as a scheduled or upcoming state in a document you're writing?

No SEC rule or industry compliance date has been adopted for a further move to same day settlement; it has only been discussed as a long term aspiration, with industry commentary around the T+1 rollout explicitly noting current technology/process isn't ready for it. Asserting a date would be fabrication.

A trade was booked with the wrong quantity. What's the correct fix, and what would go wrong if you just updated the row?

Post a reversing entry (equal and opposite of the original) and then a correcting entry with the right quantity, both new rows referencing the original transaction, with the correction tagged with an as of effective date matching what it's restating. Updating the row directly would destroy the audit trail, silently invalidate any prior reconciliation that had already passed with the wrong number, and leave no trace that an error occurred or was fixed.

What are the two separate timestamps a bitemporal transaction needs, and what question does each one let you answer?

Effective date (trade date / business date), the date the event is true in the business world, lets you answer "what happened, as of business date X." Entry timestamp, the immutable moment the system actually recorded the row, lets you answer "what did we know/report as of calendar date X," distinguishing as issued figures from as restated ones after later corrections.

Name three distinct stages between "order" and "settlement" in the trade lifecycle, and say what each one does.

Any three of: execution/fill (the order actually trades, possibly across multiple partial fills); allocation (a bulk/block trade's aggregate fill gets divided down to individual client accounts, typically pro rata); confirmation (the broker dealer sends a formal trade confirm to the custodian/client); clearing (the clearing firm matches buy and sell sides and nets obligations ahead of settlement).

Why should the settlement cycle length (e.g., "T+1") live in configuration rather than be hardcoded as date arithmetic in application code?

The standard cycle has changed twice in under a decade (T+3 becomes T+2 in 2017, T+2 becomes T+1 in 2024) and can differ by instrument type; hardcoding it means every future regulatory change requires hunting down scattered arithmetic instead of updating one configured, effective dated value.

Terms used.
Trade date, see./dictionary.md
Settlement date, see./dictionary.md
T+1, see./dictionary.md
Order, fill, allocation, confirmation, clearing, see./dictionary.md
Bitemporal, see./dictionary.md
As of trade / as of correction, see./dictionary.md
Append only ledger, see./dictionary.md
Book of record, see./dictionary.md

Going deeper.
L01 industry map.md, where custodians and clearing firms sit relative to the trade lifecycle described here.
L04 positions lots cost basis.md, how a settled trade becomes a tax lot, one layer beneath the position.
L06 portfolio accounting.md, the nightly cycle that turns this append only ledger into daily positions, valuations, and reconciliations.
L09 data flows and vendors.md, the custodian file as the settlement date ground truth this lesson's trade date books must reconcile against.
L10 engineering judgment.md, reconciliation as the core discipline, and why "eventually consistent" is the wrong default for a cash balance././floating point/ index.md, precision and rounding rule discipline, directly relevant to allocation remainders and quantity/price fields././data modeling/ index.md, general principles behind append only, bitemporal transaction design.


Part 10. Portfolio Accounting.

Portfolio Accounting: The Engine Room and the Overnight Cycle.
Every trade, dividend, and fee lands as two sided entries in an accounting engine that runs once a night, in a fixed order, and refuses to call itself "done" until it agrees with an independent source, that engine, not the pretty dashboard on top of it, is the actual product.

Tier: Advanced Lesson handle: model it correctly, you should be able to sketch the nightly job graph, name the state machine for a single business date, and explain why "just rerun it" is either trivially safe or a dangerous idea depending on one design choice.

TL;DR.
A portfolio's books follow the same double entry logic as any accounting system: every transaction has two sides, and the sides must balance. A buy debits a security position and credits cash; nothing appears from nowhere.
Market value (what a position is worth right now, using a current price) and book value / cost basis (what you paid) are two different numbers computed from two different lineages, and their difference is the unrealized gain/loss, realized only when the position is closed.
Income (dividends, interest) doesn't wait for cash to arrive. Under accrual accounting, income is recognized as it's earned, tracked in an accrued but not yet received bucket, and later "settles" into cash. Cash basis reporting only recognizes it when cash actually lands, the two bases can legitimately disagree on the same day's numbers.
Pricing is not a lookup, it's a subsystem: a hierarchy of price sources, fallback rules for stale or missing prices, and, critically, a permanent record of which price was used and where it came from, because that provenance is what an auditor or a reconciliation break investigation will ask for first.
NAV (net asset value) is simply total assets minus total liabilities for a portfolio or fund, computed fresh each business date from the freshly priced positions and posted cash.
The nightly cycle is not a pile of independent jobs, it's an ordered pipeline (load becomes post transactions becomes apply corporate actions becomes price becomes accrue becomes value becomes reconcile becomes close) where each stage's output is the next stage's required input, and reconciliation is a gate that can halt the pipeline, not a report generated afterward.
The unit of work is not "the portfolio", it's (account, business date). The whole design only holds together if every job is idempotent and safely rerunnable for that pair, because reruns are a daily operational reality, not an edge case.

Intuition.

Picture a restaurant that closes every night, and before it can open again the next morning, the manager has to do a full reconciliation of the till: count the cash drawer, tally every receipt, check that food cost matches what was ordered from suppliers, and confirm the register total matches the bank deposit. Nobody's allowed to leave until the numbers tie out, and if a receipt is missing, they don't shrug and open anyway; they hold everything until it's found or explained.

Portfolio accounting is that till count, done for every single client account, every single night, forever. Except instead of one register, there are three interlocking ledgers that all have to agree: positions (what securities and how much cash you hold), transactions (everything that happened today, buys, sells, dividends, fees), and valuations (what it's all worth in dollars, using today's prices). The "close" each night isn't a formality, it's the gate that says "yes, these three views of reality agree with each other and with the outside world (the custodian), and only now is today's number allowed to appear on tomorrow's statement."

If you've built any batch ETL or nightly settlement job before, you already have the right mental model: a DAG of dependent jobs, a defined business date as the partition key, and a final validation step that can fail the whole run. The vocabulary is new; the shape is one you know.

What's actually happening.

The accounting equation, applied to one account.

Every account's books satisfy the same identity a company's balance sheet does:

For most retail wealth management accounts, liabilities are usually zero or near it (no margin debt, no short positions), so in practice you're mostly tracking:

The engineering discipline that matters is double entry: nothing changes one side of the books without an offsetting entry on the other side. A purchase of 100 shares of a security for $5,000 doesn't just "add a position", it debits the position (adds 100 shares, cost basis $5,000) and credits cash (removes $5,000). A dividend doesn't just "add cash", it credits cash and debits an income account. This isn't bookkeeping ceremony; it's what makes the system provably consistent. If your schema only ever stores "the position now has quantity X," you have no way to detect that a $5,000 debit went unmatched by a $5,000 credit somewhere, which is exactly the class of bug reconciliation exists to catch.

Market value vs. book value vs. unrealized gain.

Three numbers live on every position row, and they answer three different questions:
Book value / cost basis, what did we actually pay for this, including any adjustments from corporate actions or wash sales (see L04)? This changes only when transactions or qualifying corporate actions occur.
Market value, what is this worth right now, using today's price? This changes every single day the market is open, even if you never trade.
Unrealized gain/loss. It's called "unrealized" because nothing has actually been sold; it's a paper number that becomes "realized" (and tax relevant) only when the position is closed, at which point it graduates from a valuation calculation to an actual transaction.

This is illustrative, not advice: a position bought for $5,000 that is now quoted at $5,800 shows a $800 unrealized gain. That gain exists purely as a function of "cost basis" (a transaction derived fact) and "current price" (a pricing subsystem fact), two numbers with entirely different lineages that happen to get subtracted on a report.

What this means for the schema: cost basis lives with the transaction/lot history (append only, per L04); market value is recomputed, not stored as an independent source of truth forever, it's derived nightly from and should always be reproducible by rerunning that multiplication with the price that was recorded for that date. If your position value table can't tell you which price row produced a given market value, you've lost the ability to explain any number on a client statement.

Accruals: income doesn't wait for cash.

Interest and dividends are typically declared before they're paid. A bond might accrue interest daily even though it only pays out semiannually; a dividend has an ex date, a record date, and a pay date, and the cash doesn't move until the pay date. If your system only recognized income when cash physically arrived, an account's daily value would show artificial cliffs, flat for weeks, then a jump on payment day, which misrepresents what the client actually owned day to day.

Accrual basis accounting solves this by recognizing income as it's earned: each business date, an accrual job adds a small amount to an "accrued income receivable" bucket, increasing the account's total value smoothly, even though no cash has moved. On the pay date, that accrued balance is reversed and replaced with an actual cash transaction.

Cash basis accounting is the simpler, blunter cousin: income counts only when cash lands. Some reports genuinely want cash basis numbers (e.g., "how much cash is actually sitting in this account today, spendable"); most performance and valuation reporting wants accrual basis, because it reflects economic reality rather than payment timing noise.

What this means for the schema: you need an explicit accrued income ledger, separate from settled cash, with its own daily accrual and reversal lifecycle, not a single "cash balance" column. A schema that conflates the two will, sooner or later, either double count income (once as an accrual, again as cash, with no reversal) or silently understate an account's true value between dividend dates.

Valuation as a subsystem, not a lookup.

"Get today's price for this security" sounds like a SELECT. In practice it's a small subsystem with real failure modes, because a portfolio accounting engine has to price potentially thousands of instruments, some liquid and exchange traded, some thinly traded, some not traded at all that day, every single night, with no human in the loop, and it has to do so defensibly, because every price feeds directly into a client's statement.

That means:
A price source hierarchy. A primary vendor feed is tried first; if it has no price for an instrument (or an implausible one), the engine falls back to a secondary source, then perhaps a matrix priced or evaluated price (common for bonds that don't trade daily), and only as a last resort carries forward a prior day's price marked as stale.
Stale and missing prices are first class states, not null. A position priced from yesterday's stale price must be flagged as such everywhere it's used, on the client statement, in the valuation record, and especially in reconciliation, because a break that's "explained" by a stale price is a very different problem than an unexplained break.
Provenance is mandatory. For every priced position, the record must capture which price was used (the actual numeric value), which source it came from (vendor/feed name), and whether it was flagged (stale, manually overridden, evaluated/matrix priced). This is the single most commonly under modeled fact in a naive schema, and it's the first thing an auditor or a break investigation analyst asks for.

What this means for the schema: a price table is not. It's closer to. Anything less and you cannot answer "why does this client's statement show this number" six months later, which is precisely the question a books and records obligation exists to make sure you can answer.

NAV.

Net Asset Value (NAV) is the same idea as the accounting equation, expressed as a single headline number: total assets minus total liabilities, computed fresh for a given business date once positions are priced and cash is posted. For a simple individual account this is just "market value of everything plus cash." For a pooled vehicle (a fund with many investors), NAV is usually expressed per share/per unit, dividing the total by shares outstanding, described here purely as a computation, not as guidance on any fund or product.

Income and expense posting.

Beyond trading activity, the ledger has to post the "housekeeping" entries: dividend and interest income (as accruals, then as settled cash on pay date), advisory fees and other expenses (debited from cash, covered in depth in L08), and any adjustments from corporate actions (L03) or corrections (L05). Each of these is still a two sided entry, an expense debit needs a cash credit, an income credit needs an accrued receivable debit, and each needs its own transaction type so that a statement can group and label them correctly rather than lumping everything into an undifferentiated "other."

The ordered nightly cycle.

This is the part that makes portfolio accounting an engineering discipline rather than a spreadsheet exercise: the nightly processing isn't a bag of jobs that happen to run around the same time, it's a strict pipeline where each stage depends on the output of the one before it.

Caption: the nightly cycle for a single business date, each stage feeds the next, and reconciliation is a gate that can stop an account date from closing.

Why the order matters: you cannot price a position that hasn't been posted yet (you don't know the quantity). You cannot value an account before corporate actions are applied (a 2 for 1 split that isn't yet reflected will double every downstream number). You cannot accrue income sensibly before the day's transactions (which might include today's dividend receipt) are posted. And you must not let anything reach "close", the point at which a business date's numbers become the frozen, reportable truth, before reconciliation has actually run and passed.

Reconciliation as a gate, not a report.

This is the load bearing idea for the whole guide, and it earns its place at the center of this lesson. A naive design treats reconciliation as something you run after the numbers are final, to produce a report someone reads later. The correct design treats it as a gate inside the pipeline: the internally computed position/value for an account cannot be marked "closed" (i.e., safe to report, safe to bill against, safe to build tomorrow's opening balances from) until it has been checked against an independent second view, typically the custodian's own position and cash file for the same business date, and found to match within configured tolerances.

If it doesn't match, the correct behavior is not "close it anyway and flag it for review." It's to hold that specific account at that specific business date in an open/unreconciled state, raise it to a break queue for investigation (detect becomes categorize becomes assign becomes investigate becomes resolve becomes close, developed further in L10), and let every other account that did reconcile proceed to close normally. One bad account should never block or corrupt a thousand good ones, and one bad account should never silently get treated as good just because the batch needs to finish on schedule.

Idempotent reruns and the (account, business date) unit of work.

Nightly batches fail. Feeds arrive late, a job crashes halfway through, a price vendor has an outage. In every one of those cases, the operational answer has to be "rerun the job for that business date", not "manually patch the database." That only works if every stage of the pipeline is idempotent: running the "post transactions" job twice for the same business date must produce the same end state as running it once, not double post everything. This is usually achieved by keying entries on and making the posting logic a set based upsert rather than a blind append, or by having each stage fully recompute its output for that key rather than incrementally mutating state.

The natural consequence is that the unit of work is, not "the whole portfolio" or "the whole firm." State, posted, priced, accrued, valued, reconciled, closed, is tracked per account per business date, which is exactly why a single account can be held open in a break queue while ten thousand others close on schedule, and why last Tuesday's numbers for one account can be recomputed in isolation without touching anything else.

What this means for the batch: design the job scheduler and the status tracking around a state row from day one. If status lives only at the "batch run" level, you lose the ability to represent "everything closed except these 12 accounts," and you'll be tempted to either block the whole close or silently ship the whole close, both wrong.

What this means for the schema.

The core entities this lesson adds on top of the position/lot/transaction model from L04 L05:

A few deliberate choices worth calling out:
Position is a snapshot per business date, not a mutable "current state" row. This is what lets you answer "what did this account look like on the 14th" without replaying every transaction from account inception, and it's what a reconciliation break investigation needs in order to compare "our value on date D" against "the custodian's value on date D" without ambiguity about which D is meant.
PriceRecord carries provenance as non optional fields. source and is stale aren't nice to haves; a market value computed from a price row with no source is a number nobody can defend under audit.
AccrualLedger is separate from Position/cash, with its own reversal lifecycle, so income recognized today under accrual basis can be distinguished from cash actually received, the two ledger split described above.
BatchStageStatus is keyed on, which is what makes idempotent reruns and per account holds possible. Without this granularity, "rerun the pricing stage for account 4821 on August 4th because the vendor feed was corrected" isn't a targeted operation, it's "rerun everything and hope."
ReconciliationResult records the difference, not just a boolean. A one cent rounding difference and a thousand dollar missing transaction difference are both "not matched," but they demand entirely different responses, see L10 for the break lifecycle this feeds into. Note also that all monetary and quantity columns here are decimal, never floating point, a rounding difference that shouldn't exist absolutely will exist if these are stored as floats, and it will look exactly like a real reconciliation break. See././floating point/ index.md for why.

The workflow (copy this).

When you're in a requirements or design conversation about anything touching valuation, accruals, or the nightly cycle, this is the order to ask questions in:
"What system is the book of record for positions, and what's the independent second view we reconcile against?", If nobody can answer this crisply, the reconciliation gate has no second leg to stand on.
"What's the business date for this data, and does everyone downstream agree on what business date means here?", Trade date vs. settlement date confusion (L05) shows up again here as valuation date confusion.
"What's the price source hierarchy for this instrument type, and what happens on a missing price?", Get the fallback chain in writing; "we just use yesterday's price" is a legitimate answer only if it's explicit and flagged, not a silent default.
"Is this number reported on a cash basis or an accrual basis, and does the requester know which one they're asking for?", This single question resolves an enormous number of "the numbers don't match" support tickets before they're filed.
"What happens to an account that fails reconciliation, does it block the batch, or does it get isolated?", This tells you whether the org actually treats reconciliation as a gate or just as a report, which tells you a lot about how mature the platform is.
"If we need to rerun last Tuesday's valuation for one account, what's the blast radius?", If the honest answer is "we'd have to rerun the whole firm's batch," that's a idempotency/unit of work gap worth flagging early.
"Who is notified when a reconciliation break occurs, and what's the SLA before it must be resolved?", Establishes whether break handling (L10) is a designed process or an ad hoc scramble.

Produce the artifact.

Illustrative deliverable, a one page "nightly cycle contract" for a requirements doc, stating the invariant every stage must honor:

Writing one of these per stage, even five bullet points each, before implementation starts is a small artifact that prevents the single most common nightly batch bug: a downstream stage silently consuming a partially complete upstream stage's output.

Pitfalls.
Treating market value as a stored fact instead of a derived, reproducible calculation. If you can't regenerate a historical market value from the price record and the position quantity that produced it, you have no audit trail, only an assertion.
Conflating cash basis and accrual basis numbers on the same report without labeling which is which. They will legitimately differ; the bug is presenting one as if it's the other.
Defaulting a missing price to zero, or silently carrying forward a stale price without flagging it. Both corrupt the valuation and, worse, corrupt reconciliation, because the break will look like a custodian discrepancy rather than what it actually is, a pricing source gap.
Making reconciliation an end of pipeline report instead of an in pipeline gate. If "closed" and "reconciled" aren't the same state transition, someone will eventually build downstream reporting or billing on numbers that were never actually confirmed to agree with the custodian.
Building batch status at the level of "the whole run" instead of. This makes partial holds and targeted reruns impossible and creates enormous pressure to either block everyone or ship everyone, regardless of individual account health.
Non idempotent posting logic, a "post transactions" job that blindly appends rather than upserting on a stable transaction key will double every position and every cash balance on a rerun, which is exactly when you most need the rerun to be safe (i.e., right after a failure, under pressure).
Storing money and share quantities as floating point. A rounding difference between two floating point computations of the same "true" value will manifest as a reconciliation break with no real underlying cause, burning break investigation time on an artifact of the storage type rather than an actual discrepancy.

Common misconception.
"The nightly batch either finishes or it doesn't, if it finishes, the numbers are right."

A batch can finish, in the sense that every job exits with a zero status code, while some accounts sit in an unreconciled or stale priced state that a naive design never surfaces as a failure. "The batch ran" and "the numbers are trustworthy" are different claims, and only the reconciliation gate, explicitly wired to block downstream close, billing, and reporting for the accounts that didn't pass, makes the second claim true.
"Unrealized gain is basically the same thing as profit."

Unrealized gain is a valuation snapshot, not a settled economic outcome, it depends entirely on the specific price used at that moment, changes every time a new price is posted, and has no tax or cash consequence until (if ever) the position is actually sold. This is stated here purely as a system modeling distinction, not as commentary on any investment decision.

Check yourself.
Why is "unrealized gain" recomputed nightly rather than stored and incrementally updated?

Because it's derived from two independently changing inputs, book value (from the transaction/lot ledger) and market value (from the pricing subsystem, itself derived from ). Recomputing it fresh each business date from those two source of truth values guarantees it's always reproducible and auditable; incrementally updating a stored "gain" field risks it drifting out of sync with either input.
What's the difference between cash basis and accrual basis reporting, and why can they legitimately disagree on the same day?

Cash basis recognizes income only when cash physically settles (e.g., on a dividend's pay date); accrual basis recognizes income as it's earned, smoothing it into the account value day by day via an accrual ledger, then reversing the accrual when cash actually lands. They disagree between the accrual start and the pay date by design, this is not a bug, it's two different valid answers to two different questions.
Name three fields a PriceRecord needs beyond, and explain why each matters for reconciliation.

source (which vendor/feed the price came from, needed to explain a break's origin), is stale (whether this is a carried forward prior price rather than a fresh one, a stale price break is a different category from a data quality break), and priced at/override fields (when it was resolved and whether a human overrode it, needed to reconstruct exactly what happened on a given night for audit purposes).
Why should reconciliation be a gate inside the pipeline rather than a report generated after the batch completes?

Because if it's only a report, nothing stops unreconciled numbers from being marked "closed" and flowing into billing, client statements, or tomorrow's opening balances before anyone has confirmed they actually match the custodian's independent view. As a gate, an account date that fails reconciliation is held open and routed to a break queue, while every account that did reconcile proceeds normally, preventing a single bad account from either corrupting or blocking the whole close.
Why must the unit of work for batch state be rather than "the whole nightly run"?

Because reconciliation breaks and reruns are inherently per account events, one account's price feed being late or its custodian numbers disagreeing shouldn't require holding or rerunning every other account. Tracking state at the grain is what makes "998 accounts closed, 2 held in the break queue" a representable and operationally sane state, rather than an all or nothing batch outcome.
Why is a non idempotent "post transactions" job especially dangerous, given how nightly batches actually fail in production?

Because the operational response to a mid batch failure is almost always "rerun the job," and that's precisely the moment a non idempotent posting job, one that appends rather than upserts on a stable key, will double post every transaction that already succeeded before the crash, corrupting positions and cash balances in a way that then surfaces as a confusing wave of reconciliation breaks rather than an obvious duplicate data bug.

Terms used.
Accrual basis, cash basis, see./dictionary.md
Book value / cost basis, market value, unrealized gain/loss, see./dictionary.md
Business date, see./dictionary.md
NAV (Net Asset Value), see./dictionary.md
Price source hierarchy, stale price, see./dictionary.md
Reconciliation, reconciliation break, see./dictionary.md
Idempotent, see./dictionary.md

Going deeper./L04 positions lots cost basis.md, the lot level cost basis that book value is built from./L05 trade lifecycle settlement.md, trade date vs. settlement date, and the append only ledger this lesson's postings feed from./L07 performance and reporting.md, how the NAV and valuation results computed here become the single number every client facing surface reports./L08 fees billing revenue.md, how billing depends on the nightly cycle's valuation being correct and on time./L09 data flows and vendors.md, the custodian file this lesson's reconciliation stage checks against./L10 engineering judgment.md, the full break lifecycle (detect, categorize, assign, investigate, resolve, close) that a reconciliation gate feeds into././floating point/ index.md, why every monetary and quantity field in this lesson's schema must be decimal, not float././background jobs/ index.md, general patterns for ordered, idempotent, rerunnable batch pipelines././data modeling/ index.md, snapshot vs current state modeling, applied here to the Position table


Part 11. Performance And Reporting.

Performance and Reporting: One Number, Every Screen.
The client statement, the advisor's dashboard, the compliance archive, and the CRM widget all show "your return." They'd better show the same return, and the only reliable way to guarantee that is to stop letting four systems calculate it four times.

Tier: Advanced
Lesson handle: model it correctly

TL;DR.
Time weighted return (TWR) measures how well the manager did, stripped of the effect of when the client added or withdrew cash. Money weighted return (IRR) measures what the client actually experienced, cash flows and all. Neither is "the" return, they answer different questions, and this is measurement mechanics, not investment advice.
A benchmark (an index like a bond or equity index) is not a number you compute, it's licensed reference data you receive, store, and apply as of a date, just like a security price.
Attribution decomposes a return into "what mix did we hold" (allocation) vs. "how did each holding do" (selection), conceptually simple, computationally exacting, and entirely dependent on having correct daily positions and returns underneath it.
GIPS is a voluntary CFA Institute framework. Nobody is forced to claim compliance, but once a firm claims it, GIPS imposes concrete, auditable obligations on your code: defined composites, specific calculation methodologies, mandatory disclosures, and records that must survive a third party verifier.
The client statement is the quarterly (often monthly) rendered document, the ground truth the client actually reads, and the thing regulators and clients alike will hold you to months or years later.
The architectural fix for "the same number must be identical everywhere" is: compute once per business date into an immutable, versioned results table, and make every UI, PDF, and API a read only consumer of that table. Never let two code paths compute the same return.

Intuition.

Imagine two friends invest in the same mutual fund on the same day. Friend A puts in $10,000 and leaves it alone for a year. Friend B also puts in $10,000, but three months in, right before the fund dips 20%, panics and adds another $10,000 "to average down," then rides the recovery.

At the end of the year, both friends' account statements show a personal return number, and those numbers will differ, even though they held the identical fund the identical days. Friend B's timing of extra cash relative to the market's dip changed their personal, dollar weighted experience. Meanwhile, the fund itself, the manager's actual skill in picking stocks, performed exactly the same for both of them; it doesn't know or care whose money is whose.

That's the whole tension of this lesson in one story. There are two entirely legitimate, entirely different numbers:
"How good was the manager?", answered by stripping out the effect of client cash flows entirely. This is time weighted return.
"How good was my experience?", answered by including exactly how much money was in the account and when. This is money weighted return, almost always computed as an IRR (internal rate of return).

A firm that reports only one of these to a client, or worse, silently swaps between them screen to screen, is going to have a client on the phone insisting "your website says I made 8% but my statement says 3%," and being right to be confused, because it might genuinely say both, correctly, for different reasons. Your job as the engineer is not to decide which number is "true", both are true answers to different questions, your job is to make sure each surface labels which one it's showing, and every surface that claims to be the same one shows an identical figure to the last decimal place.

What's actually happening.

Time weighted return (TWR): the manager's report card.

TWR answers "if a client had simply left their money in from day one with no additions or withdrawals, and reinvested everything, what compound growth rate would that be?" It does this by breaking the period into sub periods bounded by every external cash flow (deposit or withdrawal), computing the return within each sub period, and geometrically linking (chain multiplying) those sub period returns together.

Conceptually:

Because each sub period return is computed on the value that existed before a flow arrives, a big deposit right before a market dip does not drag down the manager's reported performance, it's mathematically walled off. This is precisely why GIPS style composite reporting and most "how did this strategy perform" comparisons use TWR: it's the only fair way to compare one manager's skill against another's or against a benchmark, because none of them can control when clients move money.

The daily valuation industry practice (built on the nightly cycle from the previous lesson) makes this tractable: if you already value every account every business day, you effectively have a sub period boundary every single day, and true daily TWR linking becomes a matter of geometric linking daily returns rather than hunting for cash flow dates. Firms that don't value daily fall back on cruder approximations (like the Modified Dietz method, which weights cash flows by the fraction of the period they were invested), a compromise that's fine to recognize by name if it comes up, but not something the guide needs to derive here.

Money weighted return (IRR): the client's report card.

IRR answers "given every dollar I actually put in, every dollar I actually took out, and what it's worth today, what single constant rate of return makes all of that consistent?" It is the same IRR concept used to evaluate a loan or a project: find the discount rate r such that the net present value of all cash flows equals zero.

where CF0 is the ending value (or beginning, sign flipped depending on convention), and each subsequent CFi is an actual deposit or withdrawal at time ti. This is exactly the number that answers "was my personal financial decision making, including when I added or pulled money, a good one", which is why it shows up on client facing statements as "your personal rate of return," separate from any fund or composite performance number.

Neither number is advice. Both are pure arithmetic outputs of a well defined calculation given a set of dated cash flows and valuations, stated here strictly as measurement mechanics, because it is easy for a report to read as a recommendation ("your return was low, you should have invested differently") when in fact it is simply describing what happened.

Benchmarks: reference data, not homework.

A benchmark, an index like a broad bond index or equity index, exists so a client or advisor can ask "was 6% good?" The answer requires something to compare against, and that something is licensed. Index providers compute and publish their own values; you do not recompute an index from constituent prices yourself. You receive an index level (and sometimes a total return series that includes reinvested dividends) as a daily feed, keyed to a date, exactly the way you receive a security price.

What this means for the schema: an index is, structurally, almost identical to an instrument, it needs an identifier, an effective dated price/level history, and a defined "as of" convention (a benchmark for June 30 published on July 1 still needs to know which business date it represents). A benchmark that has been rebased, discontinued, or replaced by a successor index needs the same historical cross reference discipline as a corporate action adjusted security (see L03), you cannot silently splice two index histories together without recording that a splice happened.

A portfolio's "blended benchmark" (say, a weighted mix of a stock index and a bond index, matching a target allocation) is itself a derived series computed from two or more licensed inputs on a defined weighting schedule, which means it inherits an obligation to record the weights and the rebalancing schedule for the blend, or a client statement showing "you beat your benchmark" is unauditable six months later.

Attribution: explaining the "why" behind the return.

Once you can compute a portfolio's return and a benchmark's return, the natural next question is "why did we beat (or lag) it?" Attribution decomposes the difference into effects, commonly:
Allocation effect: did we overweight or underweight a sector/asset class that itself did well or poorly, independent of what we picked within it?
Selection effect: within a given sector/asset class, did the specific securities we picked beat or lag the sector's own benchmark segment?

This is presented here at a conceptual level deliberately, the math (Brinson style attribution models and their variants) gets intricate fast, and the point for an engineer is narrower: attribution is only as trustworthy as the position level returns and sector/category classifications underneath it. If your security master (L03) doesn't reliably classify every holding into the same sector taxonomy the benchmark uses, attribution numbers will not tie out, and no amount of correct arithmetic fixes a bad classification join.

What this means for the schema: attribution needs, at minimum, a security to sector mapping that is itself effective dated (companies change sectors; index providers periodically reclassify), and a stored breakdown per period, per level (allocation/selection/interaction), that references exactly which benchmark version and which sector taxonomy vintage were used, because a re run six months later with an updated sector map would silently produce a different attribution table for the same historical quarter otherwise.

GIPS: what "voluntary" actually obligates you to build.

The Global Investment Performance Standards (GIPS), administered by the CFA Institute, are a voluntary ethical framework, no regulator requires a firm to claim compliance. But once a firm chooses to say "GIPS compliant" anywhere in a pitch book or on a website, that claim is not just marketing, it commits the firm (and by extension, your systems) to specific, auditable obligations. The current edition referenced as in effect is the 2020 GIPS Standards, covering GIPS for Firms, GIPS for Asset Owners, and GIPS for Verifiers, and CFA Institute states the standards are claimed by firms across roughly fifty markets globally.

For an engineer, GIPS compliance translates into concrete build requirements, not vibes:
Composites: a "composite" is a defined, documented grouping of actual, fee paying discretionary portfolios that share a strategy (e.g., "all core fixed income accounts over $1M"). Composite membership rules must be written down, applied consistently, and every account that meets the definition must be included, you cannot cherry pick which accounts go into a composite's track record. This is a data modeling obligation: you need an explicit, effective dated CompositeMembership concept, not an ad hoc report filter decided at query time.
Calculation methodology: GIPS specifies how returns must be calculated (time weighted at the composite level, asset weighted or equal weighted aggregation of accounts into the composite, minimum valuation frequency), meaning the calculation logic itself becomes a compliance artifact, not just a feature.
Required disclosures: composite creation date, the specific benchmark used, the number of portfolios and total assets in the composite, dispersion measures across accounts within it, and more, each of these is a stored, reproducible number, not prose written once and forgotten.
Verification: many GIPS claiming firms engage an independent third party verifier, which means your composite construction rules and calculation history must be able to survive an external audit years after the fact, the same "prove it happened" discipline that runs through this entire domain.

The engineering takeaway: whether or not a given firm claims GIPS, the discipline GIPS demands, a documented, auditable, non cherry picked, reproducible performance calculation, is simply good architecture. Treat "could a verifier reconstruct this number from stored inputs alone, without asking a human what they meant" as your internal bar even on non GIPS work.

The client statement and the quarterly cycle.

For most retail and many institutional relationships, the client statement, typically produced monthly or quarterly, is the actual document of record the client reads, keeps, and (if a dispute ever arises) hands to a lawyer or regulator. It bundles a period's ending positions, transactions, income received, fees charged, and one or more performance figures (often both the account's TWR/IRR and a relevant benchmark), rendered as a formatted PDF (or increasingly, a rendered web view) and typically archived to a document vault.

Why this matters architecturally: a statement is a snapshot in time, generated at a defined point (end of quarter, plus some settle out days to let month end pricing and reconciliation finish) and then frozen. If the statement is regenerated live every time someone views it, recomputing return figures from current data, a late correction to a June transaction discovered in August will silently change what the March quarter statement now shows, with no record that a change occurred. That is precisely the trap this lesson's core architecture fix exists to prevent.

What this means for the schema.

The single most important sentence in this lesson: "the same number must be identical everywhere" is not a UI consistency problem, it's a data architecture problem, and it has exactly one correct fix.

The wrong shape, the one that produces the "my dashboard says 8%, my statement says 6%" support ticket, is letting the CRM widget, the client portal, the PDF renderer, and the advisor's spreadsheet export each independently query positions and transactions and calculate a return on the fly. Four code paths, four rounding conventions, four chances to disagree, and zero record of which calculation produced the number a client is now disputing.

The right shape: compute performance once per account, per business date, write it into an immutable, versioned results table, and make every downstream surface a dumb reader of that table.

Key properties this table must have, each tied directly to a failure mode seen above:
Immutable rows. A result, once written, is never edited in place. If June's transaction correction changes March's return, you write a new PerformanceResult row for the March period with a later computed at, and mark the old row superseded by the new one. The old row still exists, because the statement that already went out the door referenced it, and you must be able to show, on demand, exactly what number a client saw on a given date, even after a correction.
Versioned methodology. calc engine version and methodology version are not decoration, they are how you answer "why did this number change" and "was this GIPS consistent at the time" months later, and they are exactly the kind of field a GIPS verifier or an internal auditor will ask for.
One writer. Exactly one batch process (part of, or immediately downstream of, the nightly cycle from L06) computes and writes these rows, per account, per business date, once reconciliation has closed. Every other system, client portal, CRM, advisor dashboard, statement renderer, reads from this table and never recomputes. This is the same "book of record" discipline from L01 applied to performance instead of positions.
Rendered statements are archived separately, as documents. The statement itself (a generated PDF or equivalent) is not regenerated on demand from live data when someone clicks "view my Q2 statement" six months later, it is rendered once at period close from the frozen PerformanceResult (and position/transaction) snapshot for that date, and the rendered document itself is archived, unchanged, in a document vault. The document and the underlying numbers are both frozen; "regenerate" and "restate" become an explicit new event, not an implicit side effect of a page reload.

The workflow (copy this).

When a requirements conversation turns to "the performance page" or "the statement," ask, in this order:
"Which return, TWR or money weighted/IRR, and is that labeled on the screen?" If nobody can answer instantly, that's the first thing to fix, because it means two screens might already disagree without anyone noticing.
"Where does this number come from, is it read from a stored results table, or computed live on this screen?" If the answer is "computed live," ask what happens when two live computing screens are queried a second apart during a nightly recalculation window.
"What's the business date and period this return covers, and is that the closed business date from the nightly cycle, or today's still open one?" (Ties directly back to L06, you cannot report a final performance number for a business date that hasn't reconciled and closed yet.)
"Which benchmark, which version, and as of what date?", surfaces whether benchmark data is being pulled fresh each time (bad) or from a stored, dated series (good).
"If a firm claims GIPS here, what's the composite definition, and can I see the membership rule as a stored, queryable thing rather than a spreadsheet someone maintains by hand?"
"When a correction hits a prior period, what actually happens to the old statement and the old return number, do we restate, and is the old version still retrievable?"

Produce the artifact.

A one page decision table you'd actually pin above your desk, the kind of artifact that turns "which return is this" from a 20 minute Slack thread into a lookup:

Alongside it, sketch the one writer diagram for the results table, because it's the artifact that will actually prevent the "two numbers" bug:

One engine writes performance once per closed business date; every surface reads the same immutable row, and statements freeze into an archived document.

Pitfalls.
Computing return live on every screen. The instant a second code path calculates the "same" return, you will eventually get two different numbers from rounding order, a stale price, or a slightly different period boundary, and you'll get the support ticket, not the root cause.
Confusing TWR and IRR and presenting one as if it answers both questions. A client who added cash right before a rally will have an IRR that looks (correctly) fantastic, and a manager whose TWR looks merely average, reporting only the IRR and calling it "fund performance" overstates the manager's skill.
Treating a benchmark as something you compute from constituent data yourself rather than licensed reference data you receive and store dated, leads to a benchmark return that silently drifts from what the index provider itself would report.
Splicing a discontinued or rebased index history without recording the splice, six months later nobody can explain why the "5 year benchmark return" jumped on a date with no market event.
Regenerating a past statement from live data instead of from the frozen inputs used at the time, a later correction silently rewrites history with no audit trail of what the client actually saw.
Building a "composite" as a live SQL filter  instead of an explicit, effective dated membership table, this cannot survive a GIPS verifier asking "prove no account was excluded that should have been included," because a live filter has no memory of who was excluded and when.
Ignoring precision and rounding order. A return computed by multiplying sub period factors in a different order, or rounding intermediate values instead of only the final figure, can differ in the last decimal, which is a real reconciliation break, not a display quirk (see././floating point/ index.md and the decimal precision theme running through L04/L06).

Common misconception.
"The account's return is just (ending value − beginning value) / beginning value, why do we need two different formulas and a whole results table for that?"

That simple formula silently blends manager performance and client cash flow timing into one number that answers neither question cleanly, and it breaks entirely the moment money moves in or out mid period. TWR and IRR both exist specifically because that naive formula gives a wrong answer to both "how good was the manager" and "what did the client experience" as soon as a single deposit or withdrawal happens.
"GIPS is just a marketing badge, it doesn't actually change what we build."

Claiming it means composite membership, calculation methodology, and disclosures all become things a third party verifier can and will check against your stored data years later, it is a records and reproducibility obligation wearing a marketing badge, not the other way around.

Check yourself.

A client calls angry that the portal shows 9% but their PDF statement shows 4% for the same quarter. What are the two most likely legitimate (non bug) explanations, and what's the one bug explanation you'd rule out first?

Legitimate: (1) the portal is showing TWR (manager/strategy performance, cash flow neutral) while the statement shows the client's personal money weighted/IRR return, and the client had a large cash flow mid quarter that makes these genuinely diverge; (2) the two figures cover different periods (e.g., one is QTD as of today's still open business date, the other is the last closed quarter). Bug to rule out first: two different code paths computed "the same" return type over "the same" period and disagree, check whether both are reading the same row from a single results table.

Why can't you just recompute an index/benchmark return from its constituent securities' prices, which you already store?

The benchmark provider's published level/return is the licensed, authoritative reference value, it may include methodology details (rebalancing dates, weighting conventions, corporate action treatment) you don't have visibility into or aren't licensed to replicate, and recomputing it yourself would produce a number that silently diverges from what the client's benchmark line item is supposed to represent, with no way to explain the gap.

What's the concrete data modeling difference between a composite built as a live SQL filter versus one built to survive a GIPS verifier?

A live filter re evaluates "which accounts are in the core fixed income composite" at query time based on current account attributes, with no memory of past membership. A GIPS survivable composite has an explicit, effective dated CompositeMembership table recording exactly which accounts were members on which dates, so a verifier can reconstruct, for any historical date, precisely which accounts should have been included, and confirm none were quietly dropped to flatter the track record.

Why does the architecture call for an immutable, versioned PerformanceResult table instead of just recalculating on read with caching?

Caching on read still has one underlying calculation, but nothing stops a cache invalidation, a code deploy, or a late correction from silently changing what "Q1's return" means after a statement referencing it has already gone to a client. An immutable, versioned table means the exact number shown on a given date is permanently retrievable, corrections produce new superseding rows rather than silent overwrites, and every consumer, cached or not, is provably reading the one calculation, not a snapshot of it that might drift.

A correction to a March transaction is discovered in August. What should NOT happen to the March client statement that already went out?

It should not be silently regenerated in place from live data so that the number the client already saw quietly changes with no trace. Instead, a new PerformanceResult (and, if warranted, a new StatementDocument marked as a restatement) should be created, referencing and superseding the original, while the original frozen document remains retrievable exactly as the client saw it.

Terms used.
Time weighted return (TWR), see./dictionary.md
Money weighted return / IRR, see./dictionary.md
Benchmark / index, see./dictionary.md
Attribution (allocation / selection effect), see./dictionary.md
GIPS (Global Investment Performance Standards), see./dictionary.md
Composite, see./dictionary.md
Business date, see./dictionary.md
Statement of record, see./dictionary.md

Going deeper.
L06 portfolio accounting.md, the nightly cycle and business date close that this lesson's calculations depend on being finished and reconciled first.
L08 fees billing revenue.md, the other quarterly cycle, precision obsessed sibling: fee calculation shares the same "compute once, store the inputs, make it reproducible months later" discipline.
L10 engineering judgment.md, reconciliation as the core discipline and books and records obligations that make an immutable results table non negotiable, not just tidy././floating point/ index.md, decimal precision and rounding order discipline behind "the same number must be identical everywhere."././reporting and analytics backend/ index.md, general patterns for compute once, read many reporting architectures beyond this domain././data modeling/ index.md, general treatment of effective dated, versioned, immutable history table design.


Part 12. Fees Billing Revenue.

Fees, Billing, and Revenue: The Quietest Precision Requirement in the Codebase.
The performance report can be off by a rounding hair and nobody calls; the invoice can't be off by a penny or the phone rings.

Tier: Advanced
Lesson handle: model it correctly

TL;DR.
Advisory fees are usually a percentage of assets under management (AUM), calculated per a fee schedule attached to the client agreement, flat rate, tiered with breakpoints, or blended, and the agreement decides whether tiers are marginal or blended.
Fees are billed in advance or in arrears, over a valuation basis that is either the account's value on one snapshot date (period end) or the average daily balance across the period, the latter means the fee calculation literally cannot run correctly until every day in the period closed clean in the nightly cycle.
Householding lets a family bill as one aggregated pool to hit better breakpoints, then the household level fee must be allocated back down to individual accounts pro rata, and the allocation must sum to the penny, which forces an explicit largest remainder rounding rule, not "round each one and hope."
Accounts that open, close, or change agreements mid period need mid period prorating, a partial period fee, not a full one.
The advisor doesn't receive the client's gross fee; there's a netting and payout step, and payout depends on knowing which advisor was assigned to that account on that date, which only works if advisor assignment is itself effective dated.
Every invoice must be exactly reproducible eighteen months later, for an audit, a client dispute, or a regulator, which means storing the schedule version and every input value used, not just the final number.
decimal (or an equivalent fixed point type), never float/double, for every rate, balance, and fee amount in this subsystem, with no exceptions.

Intuition.

Picture a wedding caterer who bills per head, but the guest count keeps changing until the day before the event, some guests belong to two family tables and the families want one combined invoice split fairly between them, and the caterer's contract with each family specifies a different per head rate depending on how many guests that family brings. Now imagine the caterer's boss takes a cut of every invoice, but only for the days they were actually assigned to that family, because the roster changed mid season.

That's advisory billing. The "guest count" is a client's asset balance, which moves every single day. The "combined invoice split fairly" is householding and pro rata allocation. The "per head rate depending on how many guests" is a tiered fee schedule with breakpoints. And the "boss's cut, only for the days assigned" is advisor payout tied to effective dated assignments.

None of this is conceptually hard. What makes it unforgiving is that it's arithmetic performed on money, done automatically, at scale, that produces a document a client can hold up and dispute line by line. A performance report can carry an acceptable rounding tolerance because it's an analytical statement. An invoice cannot, because it's a bill. That asymmetry, same underlying math, wildly different tolerance for error, is the whole reason this rung exists as its own lesson.

What's actually happening.

The fee schedule: flat, tiered, blended.

A fee schedule is a contractual rate table attached to a client agreement (or a household, or a strategy/model). The simplest form is flat: one rate applied to the whole balance, e.g. "1.00% annualized on the account's average daily balance."

The more interesting form is tiered with breakpoints: the rate decreases as assets grow, at defined dollar thresholds ("breakpoints"). Illustrative example only, actual rates and breakpoints are set contractually and vary firm to firm:

The critical modeling question, the one that separates an engineer who's done this before from one who hasn't, is: does the account agreement apply the tier rate marginally or as a blended (all in) rate?
Marginal (like a tax bracket): each dollar is charged the rate for the tier it falls in. A $2,000,000 account pays 1.00% on the first $1M and 0.75% on the next $1M, an effective blended rate somewhere between 0.75% and 1.00%.
Blended/cliff (all or nothing): the tier that the total balance lands in sets the rate for the entire balance. That same $2,000,000 account, if it falls in "tier 2," pays 0.75% on the whole $2,000,000, not just the portion above $1M.

These produce materially different invoices from the identical balance and the identical schedule, and the client agreement, not a system default, not an assumption, decides which one applies. This is the single most common place a fee engine goes wrong: someone builds "the tax bracket way" because it feels more intuitive, and it's simply not what half the agreements say.

Billing in advance vs. in arrears.
In advance: the fee for the upcoming period is billed at the start of that period, based on the balance as of the prior period end (or an average from the prior period). If the client terminates mid period, the unearned portion must be refunded.
In arrears: the fee for a period is billed after that period closes, based on what actually happened during it. No refund mechanic needed for termination, but the firm collects later.

Either way, the engineering shape is the same: a billing period (commonly quarterly) with a defined start and end, a valuation basis, and a rate applied to a balance to produce a fee amount.

Valuation basis: period end vs. average daily balance.

This is where the fee engine stops being "read one number, multiply" and starts depending on the correctness of every prior night's close.
Period end (spot) balance: take the account's market value as of one date (e.g., the last business day of the quarter) and apply the rate. Simple, one number, one lookup.
Average daily balance (ADB): sum the account's end of day market value for every business day in the period and divide by the number of days. This smooths out the effect of a single volatile day, and it is common precisely because a client shouldn't be billed a fee based on a market value that happened to spike or crash on the one snapshot day.

ADB is where the coupling to Lesson 6's overnight cycle becomes load bearing rather than incidental. If even one business day in the quarter has a bad valuation, a missed price, a late posted transaction reprocessed after the fact, an unreconciled position, the average is wrong, and every downstream number derived from it is wrong: the fee, the payout, the invoice, and the reconciliation between the firm's books and the custodian's cash movement when the fee is actually deducted from the account.
What this means for the batch: a fee run cannot be idempotent or trustworthy unless the daily valuation history it draws from is itself locked and reconciled for every day in the period. The fee calculation job should either read from an already reconciled valuation table (see Lesson 6) or refuse to run until the period's daily valuations are all marked "closed." Recomputing a fee against a since corrected daily valuation is exactly the kind of silent restatement that erodes trust in the whole platform.

Householding and pro rata allocation.

Householding lets related accounts (a couple's individual accounts, a trust, a joint account, a UTMA for the kid) be billed as one aggregated pool against a single fee schedule, usually so the combined balance reaches a better breakpoint than any account would alone. The household level calculation produces one total fee. That total then has to be allocated back down to the individual accounts, because each account still needs its own line item fee (for its own statement, its own custodian debit, its own advisor payout attribution).

The natural approach, allocate pro rata by each account's share of the household's total balance, is straightforward until you try to make the parts sum exactly to the whole in cents, which floating point style naive rounding will not reliably do.

Illustrative worked example. Household fee: $1,000.00 (already computed against the household's blended/tiered schedule). Three accounts with these balance shares:

Naive per line rounding just lost a dollar. On a fee run across thousands of households, this shows up as a permanent, unexplainable reconciliation break between "sum of account level fees billed" and "sum of household level fees calculated", a break with no transaction behind it, just an artifact of arithmetic, which is exactly the kind of break that erodes confidence in the whole ledger because nobody can point to a cause.

The standard fix is the largest remainder method: compute each account's exact fractional share, round every line down (truncate) to the cent, sum the truncated lines, then distribute the leftover pennies one at a time to the accounts with the largest truncated remainders, until the total matches exactly.
What this means for the schema: the allocation step is not "multiply and round", it is a two pass algorithm (compute exact shares, then distribute remainder pennies deterministically) that must be run as one unit and produce a set of account level fees that provably sums to the household total, every time, with the same result if rerun on the same inputs.

Mid period prorating.

An account that opens on day 40 of a 90 day quarter, or terminates on day 60, doesn't owe a full period fee, it owes a fee scaled to the fraction of the period it was actually billable. The proration factor is typically, applied to whatever the full period fee would have been. This interacts with everything above: a household that gains or loses a member mid quarter needs its household level calculation and its pro rata allocation to both account for the fact that not every member account was present for the whole period.

Fee netting and advisor payout.

The client's advisory fee and the advisor's payout are related but distinct numbers. The firm typically retains a portion (the platform/firm cut) and pays the advisor a payout rate against the fee generated by their book of clients, described here purely as a system modeling fact, not as any specific compensation structure.

The dependency that trips engineers up: payout must be calculated against whichever advisor was assigned to that account during the period the fee covers, not whichever advisor is assigned today. Advisors get reassigned, go on leave, split books when they leave the firm, or take over a departing colleague's clients. If "advisor for this account" is a single mutable field on the account row, an advisor change made today silently rewrites who gets credit for a fee period that already closed months ago. This is the same effective dating discipline from Lesson 2's AccountParty model, applied to compensation instead of ownership, and it's a place where getting it wrong doesn't just misreport a chart, it misroutes real money to the wrong person.

Reproducing an eighteen month old invoice.

A client, an auditor, or a regulator can ask "show me exactly how you got to $1,247.83 on the invoice from six quarters ago." The system must be able to answer with the original schedule, the original balances, and the original rounding result, not a recalculation using today's schedule version or today's (possibly since corrected) balance history.

That requirement, worked backward, is what forces the schema decisions in the next section: fee schedules must be versioned and effective dated, and every invoice must store a durable snapshot of every input it used, not just the resulting total.

What this means for the schema.

The fee subsystem needs to answer, permanently, for any invoice: which schedule version, which balances, which allocation, which rounding remainder, produced this number? An illustrative entity sketch:

One line caption: a fee schedule is versioned and effective dated, a billing run pins one version and one period, and each invoice line stores every input it needs to be reproduced exactly, forever.

A few points this sketch is trying to make concrete:
FEE SCHEDULE VERSION, not FEE SCHEDULE, is what a billing run points to. Schedules change over a client relationship (renegotiated rate, new breakpoint structure). A new version gets a new row and an effective from/effective to window; the old version is never edited in place. An eighteen month old invoice's billing run points at the schedule version that was actually in force then.
INVOICE LINE stores the inputs, not just the output. input balance used (the ADB or period end value actually applied), proration factor, and remainder pennies applied are what let someone reconstruct the calculation without trusting that today's balance history still matches what it was at billing time. This is the fee domain equivalent of Lesson 7's "compute once, store the result, never recompute" principle, but here it's not just the result that's frozen, it's the inputs too, because the inputs themselves (balances) can legitimately be restated later for unrelated reasons (a corrected corporate action, a late trade), and the invoice must not silently follow that restatement.
ACCOUNT ADVISOR ASSIGNMENT is effective dated, exactly like AccountParty in Lesson 2. Advisor payout for a billing run joins against the assignment row whose effective from/effective to window contains the billing period, not against "the advisor field on the account today."
Every money column is decimal (fixed point), never a floating point type. This is not a style preference, floating point binary representation cannot exactly represent most decimal fractions (see the floating point guide for the underlying reason), and a fee engine that used double for rates or balances would produce allocation totals that don't sum to the household fee even before any rounding rule question comes up, compounding the largest remainder problem with a second, harder to diagnose source of drift.

The workflow (copy this).

Questions to ask, roughly in this order, when a portfolio operations analyst or product owner describes a billing requirement:
"Is this schedule flat, tiered, or blended, and for the tiered case, is it marginal or does the whole balance get the rate of whatever tier it lands in?" Get this in writing from the agreement, don't infer it.
"In advance or in arrears?" And if in advance: "what's the refund mechanic if the client terminates mid period?"
"What's the valuation basis, a single snapshot date, or average daily balance?" If it's ADB: "what happens if a day in the period has to be restated after the fact, does the fee get recalculated, and if so, is there a defined re bill or credit process?"
"Is this account ever billed as part of a household? What determines household membership, and does membership have its own effective dated history?"
"When a household fee gets allocated back to member accounts, what's the rounding rule?" If the answer is "just round it," push back gently and describe the largest remainder approach, this is the one place where naming the actual mechanism up front saves a production incident later.
"How is advisor payout calculated, and does it use the advisor assigned as of the billing period, or the advisor assigned today?"
"If a client disputes an invoice from a year and a half ago, what do we show them, do we recompute today, or replay the original inputs?" The answer needs to be "replay," and if it isn't yet, that's the schema gap to flag.
"Where does the fee actually get collected, deducted from the account by the custodian, invoiced separately, or netted against something else?" This determines whether there's a corresponding cash transaction to reconcile against the custodian file (Lesson 9).

Produce the artifact.

Deliverable: a glossary of the terms this rung introduces, phrased the way a portfolio operations analyst would actually say them in a meeting, useful to have open during a requirements conversation.

Pitfalls.
Assuming marginal tiering by default. It feels more "fair" and more familiar (income tax works this way), so engineers build it that way without checking the agreement, and quietly overbill or underbill every tiered client on a blended schedule.
Rounding each allocation line independently instead of using a remainder distribution method, so household allocations don't sum to the household total, a permanent, unexplainable reconciliation break.
Treating "advisor for this account" as a single mutable field. This silently reassigns historical payout credit whenever an advisor changes, with no audit trail of who was actually credited for a given period.
Recomputing old invoices against current data instead of storing the original inputs, so a client dispute six months later produces a different number than the original invoice, which is worse than an error, because it looks like the firm is changing its story.
Using floating point types for rates or fee amounts. Even before the rounding rule question, this introduces silent drift that makes "sum of parts equals the whole" fail for reasons that have nothing to do with the intended business rule.
Computing average daily balance from a valuation history that isn't yet reconciled/closed for every day in the period. The fee run becomes a downstream consumer of unreliable data and nobody notices until a client's fee looks obviously wrong.
Ignoring proration for mid period account opens/closes, or worse, prorating linearly against calendar days when the agreement specifies business days, a small discrepancy per account that becomes a real audit finding in aggregate.
Not versioning the fee schedule at all, and instead editing the one schedule row in place, which means there is no record of what the schedule said last quarter, only what it says today.

Common misconception.
"It's just balance times rate, how hard can billing be?"

The multiplication is trivial. The requirement that the result be reproducible eighteen months later, allocate to the penny across a household, respect an effective dated advisor assignment, and depend correctly on a valuation history that must already be reconciled for every day in the period, that's the actual system. The math is the easy 5%; the temporal and aggregation discipline around it is the hard 95%.
"Rounding differences are too small to matter, just round each line and move on."

A rounding difference isn't cosmetic in this domain, it's a reconciliation break with no underlying cause, which is precisely the kind of break (see Lesson 10) that's hardest to explain to an auditor because there's no transaction to point to, just an artifact of how the code rounded.

Check yourself.

A tiered fee schedule has a $1M breakpoint at 1.00% and above $1M at 0.75%. An account has $2M. Under a marginal schedule, roughly what's the effective blended rate? Under a blended/cliff schedule, what's the rate?

Marginal: $10,000 (1.00% on first $1M) + $7,500 (0.75% on next $1M) = $17,500 on $2M, an effective rate of 0.875%. Blended/cliff: the whole $2M falls in the "above $1M" tier, so the whole balance is charged 0.75%, a flat $15,000. Same schedule, same balance, materially different invoices, which is exactly why the agreement, not the engineer, must decide which mode applies.

Why does average daily balance billing depend on the correctness of the entire overnight cycle for every day in the period, not just the last day?

ADB is computed by summing each day's end of day market value across the whole period and dividing by the number of days. If any single day's valuation was wrong, a missed price, a late posted transaction, an unreconciled position, the average, and therefore the fee, is wrong. Unlike a period end/spot basis, which only depends on one date being correct, ADB is only as trustworthy as the least reliable day in the whole billing period.

A household's total fee is $1,000.00 split across three accounts by balance share. Why can't you just round each account's share to the nearest cent independently?

Independent rounding of each line can leave the sum a few cents off from the household total (e.g., three roughly equal thirds each rounding down can total $999.00 instead of $1,000.00). Because the accounts collectively must be billed exactly the household total, the parts have to sum to the whole, a deterministic remainder distribution rule (the largest remainder method: truncate every line, then hand out the leftover pennies to the largest remainders) is needed instead of naive per line rounding.

Why should "advisor for this account" be an effective dated relationship instead of a single mutable field?

Advisor payout for a billing period must be calculated against whoever was actually assigned to that account during that period, not whoever holds the assignment today. If the assignment is a single mutable field, reassigning an advisor today silently rewrites who gets credited for fee periods that already closed, misrouting compensation with no audit trail of the change.

What has to be stored on an invoice line so that an eighteen month old invoice can be exactly reproduced, and why isn't storing the final fee amount enough?

The schedule version actually in force, the input balance used (the exact ADB or period end figure applied), the proration factor, and the rounding/remainder result all need to be stored alongside the final amount. Storing only the total isn't enough because balances can legitimately be restated later for unrelated reasons (a corrected corporate action, a late posted trade) and the fee schedule itself can be renegotiated, so recalculating "fresh" against current data would silently produce a different number than what the client was actually billed.

Why is decimal (not float/double) non negotiable for every rate, balance, and fee amount in this subsystem?

Binary floating point cannot exactly represent most decimal fractions, so arithmetic on rates and balances using float/double introduces small representation errors. In a subsystem where "the parts must sum exactly to the whole" is already a hard requirement (household allocation), floating point drift adds a second, harder to diagnose source of exactly the kind of penny level mismatch that shows up as an unexplainable reconciliation break.

Terms used.
Fee schedule, breakpoint, marginal/blended tiering, see./dictionary.md
Average daily balance (ADB), billed in advance/arrears, see./dictionary.md
Householding, pro rata allocation, largest remainder method, see./dictionary.md
Proration, fee netting, advisor payout, see./dictionary.md
Effective dated relationship, schedule version, see./dictionary.md

Going deeper.
L02 clients accounts ownership.md, the effective dated AccountParty pattern that advisor assignment reuses.
L06 portfolio accounting.md, the nightly cycle and valuation subsystem that average daily balance billing depends on being correct.
L07 performance and reporting.md, the sibling "compute once, store the result" discipline, applied here to invoice inputs rather than performance numbers.
L09 data flows and vendors.md, where the actual fee deduction shows up as a cash movement to reconcile against the custodian file.
L10 engineering judgment.md, reconciliation breaks and their lifecycle, including the "no underlying transaction, just a rounding artifact" category this lesson describes././floating point/ index.md, why decimal/fixed point types are mandatory for money math././billing and subscriptions/ index.md, general billing system patterns (proration, invoicing, versioned pricing) that transfer directly to this domain.


Part 13. Data Flows And Vendors.

Data Flows, Files, and the Vendor Landscape.
Every night, a file lands. If it's late, wrong, or partial, the whole firm's numbers for the next day are provisional, this is the platform's actual heartbeat, and everything else is built around it.

Tier: Expert
Lesson handle: model the custodian file boundary correctly, know what arrives, in what shape, on what schedule, and what your ingestion code must refuse to guess.

TL;DR.
The custodian sends files overnight (usually SFTP): positions, transactions, cash, prices, corporate actions, and account demographics/cost basis. These files are the platform's real clock, the business day doesn't "close" until they've arrived and been reconciled against.
Two independent views of the same truth exist by design: your book of record, built bottom up from transactions, and the custodian's position file, sent top down as their statement of what they hold for you. Reconciling them is not optional bookkeeping, it's the core control that catches every other error.
Many custodian files are still fixed width positional text: byte offset columns, a header record, N detail records, a trailer record with control totals (row count, sum of amounts). The trailer isn't decoration, it's how you know the file wasn't truncated in transit.
Defensive parsing means hard failing on anything unexpected, wrong field width, control total mismatch, unknown record type, rather than coercing a bad value into something plausible looking. A quietly wrong number is worse than a loudly missing one.
FIX and SWIFT are not competitors. FIX handles pre trade and trade messaging (orders, executions) in near real time; SWIFT handles post trade settlement, custody, and corporate action messaging in a batch/store and forward style. They cover different stages of the same lifecycle.
The vendor landscape splits into recognizable categories, portfolio accounting/reporting, custody/clearing, CRM, trading/rebalancing, data aggregation, TAMPs, each represented by a handful of well known names. No product in this guide is ranked or endorsed; only categories and what they do are described.
Ingestion must be idempotent (rerunning today's file twice produces the same state, not double counted transactions), replayable (yesterday's file can be reprocessed on demand), alerted (a missing or late file pages someone), and quarantined (a file that fails validation is set aside, not partially applied).

Intuition.

Picture a warehouse with two clipboards. Clipboard A is kept by your stockroom clerk, who writes down every item that comes in or goes out, a transaction log, built up entry by entry, all day, from your own operations. Clipboard B arrives once a night from the actual owner of the warehouse (the custodian), who does their own independent count and faxes you their tally of what's sitting on every shelf right now.

Nobody hands you a single source of truth. You get two documents that are each somebody's honest best answer, produced independently, and your job every single night is to prove they agree, shelf by shelf, box by box, before you tell any customer what they own. If Clipboard A says 100 shares of a stock and Clipboard B says 98, that is not a rounding error to shrug off; it's a signal that either a trade wasn't recorded, a corporate action wasn't applied, or someone at the custodian made a mistake. Somebody has to find out which, today, before tomorrow's number is built on top of it.

That nightly fax is the position file. The stockroom log is your transaction ledger. The reconciliation between them is the discipline this entire lesson, and honestly this entire guide, orbits.

Now scale that warehouse to every account at the firm, every night, forever, and route the fax over SFTP instead of a fax machine, and you have the custodian data feed.

What's actually happening.

The files: what actually crosses the wire.

A custodian relationship is, underneath the sales pitch, a nightly batch contract. The custodian (Schwab, Fidelity/National Financial Services, Pershing, a trust bank) sends your firm a set of files, typically once per business night, usually delivered by SFTP to a drop location, sometimes supplemented by an intraday or "as of" file for same day activity. The recurring file types:
Position file, every holding, every account, as of close of business: security identifier, quantity, market value, price used. This is Clipboard B.
Transaction file, buys, sells, dividends, interest, deposits, withdrawals, fees, everything that happened in the account that day, from the custodian's point of view.
Cash file, cash balances and cash activity, often reported separately from securities positions because cash sweep vehicles and settlement float have their own quirks.
Price file, the custodian's or a market data vendor's closing prices for the securities you hold, which may or may not match the price your own valuation engine would have used (see Lesson 6 on price source hierarchies).
Corporate action file, splits, mergers, dividend declarations, tender offers, the events that will require you to adjust positions and cost basis (see Lesson 3).
Demographic / account file, account registration data, addresses, cost basis details, sometimes advisor of record, the reference data that changes rarely but has to stay in sync.

Each of these can arrive as a separate file, sent on its own schedule, sometimes with its own retry/backfill process if it's late. A production ingestion pipeline is really N small pipelines, one per file type, each with its own expected arrival window and its own alert if that window is missed.

What this means for the batch: the nightly cycle described in Lesson 6 (load, post, apply corporate actions, price, accrue, value, reconcile, close) cannot start meaningfully until the relevant custodian files for that business date have arrived and passed validation. A batch schedule that doesn't have an explicit "wait for file, alert if absent" gate at the front is a batch schedule that will silently run on stale or missing data eventually.

Building the book of record and reconciling it.

Your firm's book of record, the positions and transactions your own systems believe are true, is usually built bottom up: transaction by transaction, applying each buy, sell, transfer, corporate action, and cash movement to a running position. That's Clipboard A. It is entirely possible, through a missed transaction feed, a timing difference, a corporate action applied on the wrong date, or a genuine custodian error, for Clipboard A to diverge from Clipboard B (the position file the custodian actually sends).

The reconciliation is the act of comparing the two, security by security, account by account, and treating any mismatch (in quantity, and separately in market value) as a break that must be investigated and resolved, not silently overwritten by whichever number arrived more recently. Lesson 10 covers the break lifecycle in full engineering depth; here what matters is that this file boundary, custodian position file vs. internally derived position, is the recurring reconciliation your platform will run, every night, for the life of the firm.

What this means for the batch: never let the position file silently become the book of record by direct overwrite. Store both views, keyed identically (account, security, business date), diff them, and only close the business day once the diff is empty or every non empty line has an assigned, tracked break.

Fixed width files: the format that refuses to die.

Despite decades of XML, JSON, and now emerging ISO 20022 messaging, a meaningful share of custodian position and transaction files, especially from older custody and clearing platforms, are still delivered as fixed width positional text files. Every field occupies a fixed byte range regardless of its actual content length; there are no delimiters. The structure is typically:
Header record, one line, usually record type or similar, carrying the file date, custodian identifier, and sometimes a file sequence number.
Detail records, one line per position/transaction, record type, with account number, security identifier, quantity, price, and amount fields all sitting at fixed byte offsets.
Trailer record, one line, record type, carrying a control total: usually a count of detail records and a sum of one or more amount fields (e.g., total market value, or total shares).

Illustrative layout (for modeling purposes only, every custodian's actual spec differs and must be read from their file layout document, not guessed):

Two details matter enormously here and are exactly the kind of thing that separates an engineer who's done this before from one who hasn't:
Implied decimals. Numeric fields are frequently stored as plain digit strings with an assumed decimal position that is documented, not encoded, might mean shares if the spec says "4 implied decimals," and parsing it as a plain integer is a silent, catastrophic bug. This is a direct cousin of the floating point precision discipline covered generally in././floating point/ index.md, the fix here is the same: never touch these values with binary floating point; parse straight into a decimal type using the documented scale.
The trailer is a checksum, not a footer. If the detail record count in the trailer doesn't match the number of detail lines actually read, or the summed amount doesn't match the sum you computed while parsing, the file is corrupt or truncated, full stop. This is your first and cheapest reconciliation, running before a single record is posted anywhere.

Defensive parsing in this context means: validate the header's file date matches the business date you expect, validate every detail record's record type byte and expected field widths, validate the trailer's control totals against what you actually parsed, and on any mismatch, hard fail the file into quarantine rather than posting a partial or best guess result. An engineer's instinct from web app work is often to be lenient, trim whitespace, coerce blanks to zero, skip malformed rows and keep going. In this domain that instinct is actively dangerous: a coerced zero balance or a silently skipped transaction is a reconciliation break that won't surface until days later, wearing a disguise.

What this means for the schema: a parsed file needs its own audit record, independent of the positions/transactions it produced, That table is small, but it is what lets someone answer "did last Tuesday's position file for Custodian X actually load, and did its totals check out?" six months later without archaeology.

FIX and SWIFT: two protocols, two stages, not a rivalry.

It's a common early mistake to treat FIX and SWIFT as competing standards, or to assume one has "won." They don't overlap in scope:
FIX (Financial Information eXchange) is the de facto standard for pre trade and trade messaging: quotes, orders, executions, allocations, the fast, high volume, often real time conversation between a firm and a broker or a trading venue. This is the world of Lesson 5's order/execution/fill sequence.
SWIFT is used for post trade processes: settlement instructions, custody and asset servicing messaging, corporate action notifications, cross border payment instructions. It operates in more of a batch, store and forward paradigm, closer in spirit to the overnight file exchange this lesson is about than to FIX's real time order routing.

Trade lifecycle across messaging stages: FIX owns execution, SWIFT owns settlement instruction, the custodian's overnight file is what your platform actually ingests.

What this means for the schema: if your firm is on the receiving end of this chain (as most wealth platforms are), you will rarely touch FIX or SWIFT messages directly, those live at the broker, custodian, and clearing firm layer. What you touch is the output of that chain: the custodian's overnight file. But understanding that the file's contents (a settled trade, a corporate action notice) were themselves produced by a SWIFT message upstream explains why the file arrives when it does, and why a trade that executed today doesn't show up as settled cash until T+1 (Lesson 5).

The vendor landscape, by category.

Firms in this space assemble their platform from named products in a handful of recurring categories. This list is descriptive only, no ranking, no market share claim, no endorsement; it exists so that when a name comes up in a requirements meeting, you know what kind of system it is and roughly what job it does.

A given firm's actual architecture is a set of choices from this table, integrated (or not) with each other, and a huge share of the integration pain, and therefore the reconciliation work, exists precisely at the seams between products from different vendors in different categories. When you hear "we're moving from vendor A to vendor B for portfolio accounting," the engineering question that matters is: what changes about the file formats, the file schedule, and the reconciliation rules at every seam this system touches?

What this means for the schema: model the custodian, the portfolio accounting system, and any TAMP or CRM as distinct system identities in your reference data, not as an assumed single upstream. A CustodianAccount mapping table (external account number at the custodian and internal account ID) and a FileSourceSystem reference table are what let you onboard a second custodian, or replace a vendor, without a rewrite.

What this means for the schema.

The reconciliation triangle described above, book of record, custodian position file, and the audit trail that ties them together, has a concrete relational shape. This is the section that earns its keep:

A few choices in this sketch are deliberate and worth naming out loud:
PositionSnapshot and InternalPosition are two separate tables, not one table with a "source" flag. They are produced by different processes at different times and must never be allowed to overwrite each other, the whole point is to diff them, not merge them.
ReconciliationBreak is append only and keyed by business date, so "was there a break on account 4471 on July 14th, and how was it resolved" is answerable forever, which matters for audit (Lesson 10).
FileIngestion exists independently of the positions it produced, so a bad file can be identified and reprocessed (Lesson's "replayable" requirement) without losing the record that the first attempt happened and what its totals were.
Everything numeric is DECIMAL, never a binary float, the same discipline as Lessons 4, 6, and 8, and detailed generally in././floating point/ index.md. A file ingestion pipeline that parses an implied decimal fixed width field into a double is planting a reconciliation break that will go off at an unpredictable time.

The workflow (copy this).

When a requirements conversation turns to "we're bringing on Custodian X" or "we're adding a new data feed," ask, in this order:
What file types will this custodian send, and on what schedule? Position, transaction, cash, price, corporate action, demographic, get the actual file layout specs, not a verbal summary.
What's the delivery mechanism and expected arrival window? SFTP drop, push vs. pull, what time zone, what happens if the file is late, is there an SLA, and who gets alerted?
What's the file format, precisely? Fixed width, delimited, XML? If fixed width, get the byte offset spec and the implied decimal scale for every numeric field. Do not infer this from a sample file.
What are the header/trailer control totals, and what do they cover? Record count only, or also a summed amount field? This is your first validation gate.
What is the reconciliation key? Custodian account number to internal account, security identifier convention used in the file (Lesson 3's identifier problem resurfaces here immediately), and what precision/tolerance counts as "matched" versus "a break."
What happens on a validation failure? Is the whole file quarantined, or can valid records post while invalid ones are held? (Strong default: quarantine the whole file, partial posting from a file that failed its own control total is a much harder bug to reason about later.)
Is ingestion idempotent and replayable? If this exact file is re delivered, or if we need to reprocess yesterday's file after a fix, does the pipeline produce the same end state without duplicating transactions?
Which vendor category does this system belong to, and what does it own vs. what do we own? Is Custodian X also supplying the price file, or does pricing come from a separate market data vendor? Getting this boundary wrong is how firms end up with two different "correct" prices for the same security on the same day.

Produce the artifact.

A reconciliation query sketch, illustrative only, the shape to bring into a design conversation, not production SQL:

Note what this query does not do: it doesn't try to guess which side is right, and it doesn't silently take the custodian's number as authoritative. It surfaces the variance and stops, the human and process break lifecycle from Lesson 10 takes it from there. Also note the this illustrative query is missing on purpose: a security present in InternalPosition with no matching row in PositionSnapshot (or vice versa) is itself a break, "we think we hold something the custodian doesn't show, or they show something we don't know about", and a production version of this query needs a full outer join to catch that case too.

Pitfalls.
Letting the position file overwrite the book of record directly. This makes every custodian data error instantly become your own error, invisibly, and destroys the one control (the diff) that would have caught it.
Coercing bad data instead of failing the file. Treating a blank amount field as zero, or a malformed date as "skip this row," turns a loud, cheap to fix problem into a quiet, expensive one.
Parsing implied decimal fixed width fields into binary floats. A one character misread of the decimal scale silently misstates every quantity and dollar amount in the file.
Assuming file schedules are uniform across custodians. Different custodians send different file sets on different schedules with different SLAs; a pipeline hardcoded around one custodian's timing breaks the moment a second custodian is onboarded.
Treating FIX and SWIFT as if one replaces the other. They cover different lifecycle stages; a design that expects "the trade data" to arrive over a single protocol has misunderstood the pipeline.
Non idempotent ingestion. If reprocessing a file (because it was resent, or because you fixed a bug and need to replay it) can double post transactions, every operational incident becomes a data corruption incident.
No alerting on a missing file. A custodian file that simply doesn't arrive is not a rare event; without an explicit "expected by this time, page someone if absent" check, the first sign of trouble is a client seeing a stale statement.
Assuming a vendor name implies a specific market position. Vendor selection and market share shift; describe what a system does, not how big a player it is, the latter goes stale and reads as an endorsement you didn't intend.

Common misconception.
"The custodian's file is the single source of truth, we just load it and we're done."

The custodian's file is a source of truth about what the custodian believes it holds on your behalf. It is not automatically correct, and it is not automatically your firm's book of record. The engineering discipline of this entire domain exists specifically because two independently produced, both plausible views of the same reality routinely diverge by small amounts, and someone has to reconcile them every day rather than pick one and trust it blindly.
"Fixed width files are a legacy format we can just modernize away."

Some custodians and counterparties have modernized to XML or JSON delivery, and ISO 20022 migration is an ongoing industry wide effort for SWIFT messaging, but plenty of production custodian feeds, at real firms, today, are still fixed width positional text, and a platform engineer entering this space should expect to parse them, not assume they're extinct.

Check yourself.

Why can't the custodian's overnight position file simply replace your internal position table each night?
Because they are two independently derived views of the same reality, and the entire point of having both is to diff them and catch discrepancies. If one overwrites the other, you lose the ability to detect the very errors, missed transactions, corporate action misapplication, custodian side mistakes, that reconciliation exists to surface.

What is a control total in a fixed width file, and why is it checked before any record is posted?
A control total is a count (and often a summed amount) declared in the file's trailer record, stating how many detail records the file contains and what they should sum to. Checking it before posting confirms the file wasn't truncated or corrupted in transit, it's the cheapest, earliest validation gate in the pipeline.

What does "defensive parsing" mean in this context, and what should happen when a field doesn't match its expected format?
It means the parser hard fails and quarantines the whole file rather than coercing an unexpected value (blank, wrong width, wrong type) into a plausible looking default. A loudly failed file is recoverable; a silently miscoerced value becomes an undetected reconciliation break.

Why is an implied decimal numeric field in a fixed width file a precision risk, and what's the correct way to parse it?
The field is stored as a plain digit string with an assumed (documented, not encoded) decimal position, misreading that scale silently misstates every value. Parse it directly into a decimal type using the documented scale; never round trip it through binary floating point.

What's the difference in role between FIX and SWIFT in the trade to settlement lifecycle?
FIX handles pre trade and trade messaging, orders, quotes, executions, in a fast, often real time exchange between firms, brokers, and venues. SWIFT handles post trade processes, settlement instructions, custody and asset servicing messaging, corporate action notices, in a more batch oriented, store and forward style. They are complementary stages of one lifecycle, not competing standards.

Name the four ingestion properties this lesson insists on, and what each one prevents.
Idempotent (rerunning a file doesn't double post), replayable (a prior business date's file can be reprocessed on demand), alerted (a missing or late file pages someone instead of silently passing), and quarantined (a file that fails validation is set aside whole, not partially applied).

Terms used.
Custodian, see./dictionary.md
Book of record, see./dictionary.md
Reconciliation break, see./dictionary.md
Fixed width file / control total, see./dictionary.md
FIX protocol, see./dictionary.md
SWIFT messaging, see./dictionary.md
TAMP, see./dictionary.md
Idempotent ingestion, see./dictionary.md

Going deeper.
L06 portfolio accounting.md, the nightly cycle these files feed into, and reconciliation as a gate rather than a report
L05 trade lifecycle settlement.md, the trade date/settlement date mechanics that explain why files arrive on the schedule they do
L03 securities and identifiers.md, the identifier cross reference problem that resurfaces the moment two systems' files must be matched
L10 engineering judgment.md, the full break lifecycle (detect, categorize, assign, investigate, resolve, close) this lesson's reconciliation table feeds into././floating point/ index.md, the precision discipline behind decimal parsing of implied decimal fixed width fields././data engineering warehousing/ index.md, general batch/file ingestion pipeline patterns this lesson specializes for the custodian feed case././message queues/ index.md, idempotency and replay patterns generalized beyond file based ingestion


Part 14. Engineering Judgment.

Engineering Judgment in a Regulated Shop.
The whole industry runs on a simple, unforgiving question asked every single night: do these two numbers agree, and if not, why not, who's fixing it, and can you prove it later?

Tier: Master
Lesson handle: explain it back accurately, you should be able to describe, to a portfolio operations analyst, how a break gets caught, categorized, and closed, and why "eventually consistent" is the wrong instinct for a cash balance.

TL;DR.
Reconciliation, not the UI, not the API, not the algorithm, is the core technical discipline of this industry. Everything else is built to feed it or survive its gate.
A reconciliation is two independently derived views of the same fact, joined on a match key, compared within a tolerance, and every disagreement (a "break") gets a documented lifecycle: detect, categorize, assign, investigate, resolve, close.
Design for detectability, not just availability. A system that silently drifts and never alerts anyone is worse than one that goes down loudly. Uptime dashboards measure the wrong thing here.
"Eventually consistent" as a default is a category error for a cash balance or a position, the industry's whole audit posture assumes that at any queried point in time, the number is either correct and final or explicitly marked as pending/estimated. Silent, undated convergence has no place in a ledger.
Regulation shapes the technical requirements directly: books and records rules mean immutable, retrievable history; fiduciary duty and Reg BI shape what recommendations code is allowed to surface and to whom; KYC/AML shapes onboarding data flows; none of this is optional "compliance theater", it's functional spec.
PII and non public information (NPI) discipline is not generic privacy hygiene, it includes information barriers between roles that legally must not see certain data, which is a data access control requirement, not just an encryption requirement.
Change control in these shops exists because a bad release during a valuation or billing window can misstate money that clients see on a statement, this is why deploys freeze around month end and quarter end and lower environments run on masked (not real) client data.
Your best month one move is not writing code, it's finding out what the reconciliation reports currently say, and asking to shadow a break investigation.

Intuition.

Picture a busy restaurant kitchen at 11pm doing the till. The register says $4,213.50 changed hands today. The manager separately counts the cash drawer, the credit card terminal batch, and the tabs marked "comped." If those three don't sum to $4,213.50, nobody shrugs and says "close enough, it'll even out tomorrow." Somebody stays until it's found, a transposed digit, a comped meal that was never rung in, a card that settled at the wrong terminal. The discrepancy isn't rounded away. It's isolated, named, and either fixed or logged as "why we're $4 short and here's the note explaining it, signed."

Wealth management runs that till count, every night, across every account, for every dollar and every share, at institutional scale, and it's not just conscientiousness, it's the law. The custodian (who actually holds the cash and securities) and the portfolio accounting system (who tracks what should be there based on every transaction it has ever recorded) are two separate ledgers kept by two separate organizations. They must agree. When they don't, that gap is called a break, and the firm has to be able to show, months or years later, exactly when it was found, what it was, and how it got fixed. Nobody is allowed to just wait and see if it disappears.

What this means for you as an engineer: almost every feature you touch, trade capture, pricing, billing, reporting, exists either to produce one side of a reconciliation, or to consume its output. If you don't know which reconciliation your table feeds, you don't yet understand what you built.

What's actually happening.

The shape of a reconciliation.

A reconciliation always has the same four ingredients:
Two independently derived views of the same underlying fact, e.g., the portfolio accounting system's computed position for account A, instrument B, as of business date D, versus the custodian's reported holding for the same triple. "Independently derived" is the whole point: if both numbers come from the same calculation, comparing them proves nothing. One side is usually internal (built up transaction by transaction inside the firm's own book of record) and the other is external (reported by a counterparty, the custodian, a sub advisor, a pricing vendor).
A match key, the set of fields that identifies "the same fact" on both sides, so record X on one side is compared to record Y on the other and not to something unrelated. For positions this is typically (account identifier, security identifier, business date). Getting the match key wrong, using the wrong security identifier standard, see L03, or a stale account mapping table, silently corrupts the whole reconciliation by comparing the wrong pairs, or worse, produces phantom breaks that are actually just mismatched keys.
A tolerance, reconciliations rarely require bit for bit equality. A share quantity break might tolerate zero difference (shares are fungible and countable exactly); a market value break might tolerate a small dollar and cents variance driven by rounding or a stale price tick; a cash break usually tolerates none at all, because cash has no "approximately." Tolerances must be configured, not hardcoded, and every change to a tolerance is itself an event someone should be able to audit, "why did the acceptable variance widen from $0.01 to $1.00 in March?" is a question compliance will eventually ask, and "an engineer typed a bigger number to make the alerts stop" is the answer nobody wants to give.
A break lifecycle, the process a mismatch goes through from being noticed to being closed:
Detect, the comparison job runs (usually as part of the nightly cycle, see L06) and flags any pair outside tolerance.
Categorize, is this a timing difference (a trade settled today but the custodian file cut off before it posted), a data error (wrong CUSIP mapping), a pricing difference, a corporate action processing gap, or a genuine loss/error?
Assign, a named person or team owns the investigation. Not "the system." A person.
Investigate, someone traces the transaction history on both sides back to the divergence point.
Resolve with documented cause, the break is closed only once there's a stated reason, not just a matching number. A break that "goes away" on its own next night without an explanation is a red flag, not a relief, it usually means the underlying cause is still there and will recur.
Close, the resolution and its cause are recorded, timestamped, and retained.

A reconciliation system that only does step 1 (compares numbers and shows a diff) hasn't built the discipline, it's built a spreadsheet. The lifecycle, the ownership, and the audit trail are the actual engineering deliverable.

Detectability over availability.

Most system design training optimizes for uptime and graceful degradation: if a downstream service is slow, cache the last good value and keep serving; if a write fails, retry silently in the background; if two replicas disagree, let the read path pick one and move on. All of that instinct is dangerous here, because in this domain a stale or wrong number that looks fine is far more damaging than an outage.

The industry's actual priority order is:
Never silently show a wrong or stale number as if it were current and correct.
Fail loudly and specifically, flag positions as stale, mark values as "priced as of date/time, not current," or block a nightly cycle from closing (see L06) rather than let it complete on bad data.
Then, and only then, worry about availability and smooth degradation.

This inverts the usual "five nines" instinct. A cash balance that's unavailable (system down, try again in ten minutes) is an inconvenience. A cash balance that's available but silently wrong, because a reconciliation break was swallowed, or a batch partially completed and served through, can mean a client makes a decision, or a fee gets billed, off a number that was never true. Reconciliation gates exist specifically to convert the second failure mode into the first one: better the report doesn't run tonight than the report runs and lies.

What this means for the batch: reconciliation should be a gate, not a downstream report. If the nightly cycle's post valuation reconciliation step finds unexplained breaks over the configured tolerance, the correct default behavior is to halt the cycle (or halt that account's processing) and alert a human, not to publish statements, run billing, or open trading for the next day on unreconciled numbers.

Eventually consistent is the wrong default for a cash balance.

"Eventually consistent" is a fine default when the cost of a stale read is low and bounded (a social feed showing a like count that's a few seconds behind). It is the wrong default when:
The number is used to make a real financial decision (can the client withdraw this cash today?).
The number will be billed on, statemented, or reported to a regulator.
There is no natural "it converges eventually" backstop, an incorrect cash balance doesn't self heal, it has to be actively found and fixed via the break process above.

That doesn't mean every system component must be synchronously consistent at all times, it means the domain draws a hard line between provisional/pending and settled/final, and every screen and API response must make that state explicit rather than blend it away. A pending trade's effect on cash is fine to show as "pending" alongside "settled" cash. What's not fine is silently netting them into one number and calling it current, with no way to tell which regime it's in.

What this means for the schema: any balance or position field should carry (or be derivable from) an explicit status, reconciled/unreconciled, as of business date, and whether it reflects trade date or settlement date activity (see L05). "Just show the number" is never a complete requirement in this domain; "show the number, and show what regime it's in" is.

The break lifecycle: two independent views, a match key, a tolerance gate, and a human owned investigation trail.

Books and records and auditability.

Regulated firms are subject to books and records obligations under the Exchange Act (for broker dealers) and the Investment Advisers Act (for RIAs), the specifics of which records and how long are legal questions for compliance and counsel, not something to encode from memory or from a blog post, and this guide deliberately does not quote a retention period, because getting that number wrong in a design doc is worse than leaving it blank. What's safe and useful to internalize architecturally is the shape of the obligation:
Records must be retrievable, not just retained, a firm that technically kept the data but can't reconstruct "what did this client's statement say as of this date, and why" in a reasonable timeframe is functionally non compliant even if no bytes were deleted.
History must be reconstructable as it was believed to be at the time, and separately, as it was later corrected, this is exactly the bitemporal pattern from L05: effective date plus entry timestamp, so a restatement doesn't erase what was originally reported.
Immutability of the record of what happened is the target, not immutability of "the truth", corrections are made by appending a reversal and a new entry, never by editing history in place, precisely so an examiner can see both the original and the correction.

What this means for the schema: never build an UPDATE in place path for anything that has ever been reported to a client or a regulator. If you find yourself writing, stop, you almost certainly want an append only correcting entry with a pointer back to what it corrects, the same discipline as append only tax lots in L04.

The regulatory layer, conceptually.

You do not need to become a compliance officer, but you need enough of the shape to model data and permissions correctly and to not ask a naive question in a requirements meeting.
Fiduciary duty (Investment Advisers Act of 1940). RIAs owe clients the highest standard of care, duties of loyalty and care, meaning recommendations must be in the client's best interest and conflicts of interest must be disclosed. Architecturally this shows up as: conflict of interest flags need to be modelable and disclosable (e.g., "this account holds a proprietary fund the firm also earns a fee on" needs to be a queryable fact, not just a footnote in a PDF).
Regulation Best Interest (Reg BI). A separate, SEC level standard that applies to broker dealers making recommendations to retail customers, with a compliance date of June 30, 2020, and, confirmed by FINRA's 2026 exam priorities materials, still an active examination focus as of 2026. The engineering relevant point: if a broker dealer's system generates or surfaces a recommendation (an account type, a rollover suggestion, a strategy), the system needs to be able to show what basis the recommendation was made on and to whom it was shown, this is fundamentally an audit trail requirement on recommendation logic, not just on trade execution.
Form ADV. The disclosure document RIAs file with the SEC/state regulators, Part 1 is structured firm data, Part 2 is the narrative brochure disclosing fees, conflicts, and business practices. If you're building anything that touches fee schedules or conflicts (see L08), know that the numbers you store may need to trace back to what's publicly disclosed in the firm's ADV, a fee schedule in the system that silently diverges from the disclosed one is a compliance problem, not just a data quality one.
KYC/AML under the Bank Secrecy Act framework. Firms must know who their customers are and screen for money laundering risk at onboarding and on an ongoing basis. Described only at this conceptual level deliberately, specific thresholds and rule citations are compliance/legal territory, not something to hardcode from memory. What's stable and useful: this is why account opening workflows collect and retain identity documentation, why there's a distinct "client identity verification" step separate from "account registration" in the onboarding flow (tying back to the Party model in L02), and why that data has its own retention and access rules distinct from ordinary account data.

None of the above is something you'll implement wholesale, it's context so that when a business analyst says "this needs to go through KYC re verification" or "compliance flagged this as a Reg BI disclosure gap," you understand which layer of the system they mean and don't waste the meeting asking what the acronym stands for.

PII, NPI, and information barriers.

Two related but distinct concerns:
PII (personally identifiable information), the standard privacy concern: SSNs, addresses, dates of birth, account numbers. Same discipline as any regulated consumer data system (see the privacy compliance law and data privacy pii lifecycle guides linked below), encryption at rest and in transit, minimized exposure in logs, masked in lower environments (more below).
NPI (non public information) and information barriers, a wealth management specific wrinkle. Certain employees (e.g., research analysts who may have advance knowledge of a firm's own trading intentions, or staff with access to material non public information about a client relationship) must be structurally prevented from seeing or acting on information available to a different part of the firm. This is sometimes called a "Chinese wall" or "ethical wall." Architecturally this is not a UI hiding problem, it's an authorization boundary that needs to be enforced at the data access layer (row level or attribute level access control), because the risk isn't an ugly screen, it's a person with a role on one side of the wall being able to query their way to information they are legally barred from having, regardless of what the UI shows them.

What this means for the schema: if the requirements mention "some users should never see X," the first question is whether that's an ordinary UI permission (fine to gate in the presentation layer) or an information barrier requirement (must be enforced in the data layer, ideally with an audit log of who queried what, because the barrier itself may need to be provable to a regulator later). Ask which one it is before you build it, see the workflow below.

Change control, masked environments, and the release calendar.

Two operational habits that surprise engineers coming from consumer software:
Lower environments are masked, not real. Dev, test, and staging environments should never contain real client PII or real account balances, not because someone might casually look, but because a lower environment typically has weaker access controls, more people with access, and less audit rigor than production, and a books and records grade audit trail generally does not exist for what happens in staging. Test data should be synthetic or masked/tokenized from production, with the same shape (same distributions, same edge cases: negative cash, corporate action adjusted lots, multi currency accounts) but no real identities or real dollar amounts tied to real people.
Deploys avoid month end and quarter end. The nightly cycle (see L06) that computes positions and valuations, the performance numbers (see L07), and the fee billing run (see L08) are all at their highest stakes right around period boundaries, that's when statements go out, quarterly performance gets reported, and fees get billed. A bug introduced by a release during that window doesn't just break a feature, it can misstate a number a client sees on paper, which is a much harder thing to quietly fix than a UI glitch. Firms typically define change freeze windows around these dates, and any change that must go in during a freeze goes through a heavier, explicitly approved emergency change process rather than the normal pipeline.

What this means for you: when planning any change to pricing, accounting, billing, or reporting logic, the first question is "what does the release calendar look like, and are we inside a freeze window", not "when can I ship this." Asking that question in month one is itself a strong signal that you understand the domain.

What this means for the schema.

The reconciliation discipline needs first class modeling, not an ad hoc comparison script. A minimal illustrative shape:

Key modeling decisions this shape enforces:
tolerance applied is captured per run, not looked up live. If tolerances are configurable, you need to know what tolerance was actually in effect when a given break was raised or auto matched, even if the configuration changes later, otherwise you can't answer "why didn't this get flagged in March" six months from now.
resolution cause is required before status can become closed. The database (or the application layer enforcing it) should make it structurally impossible to close a break with no stated reason, this is the difference between a real reconciliation process and a dashboard that just stops showing red numbers.
ReconciliationBreak rows are append only. A correction to a break record is a new row referencing the old one, not an UPDATE, same discipline as append only tax lots (L04) and reversal based trade corrections (L05).
match key is explicit and versioned in spirit, because match key logic (which fields, which identifier standard) can itself change, and a break that "appeared" after a match key change is a different animal from a genuine new discrepancy.

The workflow (copy this).

When you're dropped into a requirements or design conversation involving anything that touches money, positions, or client data, ask, roughly in this order:
"What's the book of record for this number, and what's it being reconciled against?" Every important number has a counterpart it must agree with. If nobody in the room can answer this, that's the actual requirement hiding under the feature request.
"What's the match key, and what's the tolerance?" Get specific, which fields, what unit, what threshold, and is it configurable or hardcoded today.
"What happens today when this doesn't match, who gets told, and what do they do?" If the answer is "nothing, it just doesn't happen" or "someone notices eventually," that's a gap, not a non issue.
"Is this number final or provisional, and how does the UI/API communicate that?" If the answer is "we just show the latest value," push on whether that's actually acceptable for this particular number (cash almost always needs the distinction; some analytics may not).
"Does this touch NPI or an information barrier?" If yes, confirm whether the access control needs to be enforced at the data layer, not just hidden in the UI, and whether querying it needs to be logged.
"Where does this land in the release calendar, is there a freeze window I need to plan around?" Ask this before estimating, not after a broken deploy during month end.
"If this number is wrong six months from now, how would we find out, and how would we reconstruct what happened?" This is the books and records question in plain language, it tests whether your design supports the audit trail the firm is legally obligated to be able to produce.

Produce the artifact.

Build a one page break lifecycle glossary you'd actually hand a new teammate, the terms this specific team uses, mapped to the general concepts above (fill in the left column with your firm's actual vocabulary once you learn it; the right column is the durable concept):

Filling in that left column accurately in your first two weeks, by attending a break review meeting and asking what each internal term maps to, is a more valuable early deliverable than any code you'll ship in that time.

Pitfalls.
Treating a reconciliation as a report instead of a gate. If breaks are surfaced after the numbers are already published to clients or used to bill fees, the reconciliation caught the problem too late to matter.
Hardcoding tolerances in application code. Tolerances change, need to be auditable, and often differ by account type or asset class, they belong in configuration with a change history, not a magic number in a comparison function.
Auto closing or auto suppressing recurring breaks. A break that recurs every night and gets silently auto matched because "it's always off by the same amount" is not resolved, it's a standing, undiagnosed error that's been normalized. It needs a documented cause like any other break, even if the fix is "known issue, ticket filed."
Confusing UI level hiding with an information barrier. Restricting NPI by hiding a field in a component, while the underlying API or query layer still returns it to anyone with the right session, is not an information barrier, it's a false sense of one, and it will not survive a regulatory exam or a curious engineer with API access.
Building "eventually consistent" caching into cash or position balances by default. Import the instinct from consumer scale distributed systems and this is where it bites hardest, asynchronous replication that "catches up" without an explicit pending/settled distinction reads, to this domain, as an unexplained temporary wrong answer.
Testing and staging with real client data, lightly obfuscated. "We just changed the names" is not masking; if the account numbers, balances, and transaction history are real, it's production data with different labels, and it inherits production's compliance obligations without production's controls.
Shipping accounting, pricing, or billing changes without checking the release calendar. A perfectly correct fix, deployed during a month end freeze without the heavier approval process, can look procedurally identical to an unreviewed change if something goes wrong afterward.
Assuming "no error in the logs" means the numbers are right. The entire premise of reconciliation is that individually correct looking components (a good trade feed, a working pricing job, a clean batch run) can still produce a wrong aggregate. Absence of exceptions is not evidence of correctness in this domain, only a passing reconciliation is.

Common misconception.
"If nothing threw an error and the batch completed successfully, the numbers must be right."

Wrong, a clean run only means every step executed without an exception. It says nothing about whether the custodian's independent view agrees with what your system computed. That agreement is a separate, deliberate check, and it's the one that's actually load bearing for whether the client's statement is correct.
"Eventual consistency is always the more resilient design; strict consistency is old fashioned."

Wrong for this domain's ledger of record data. Resilience here means the system can tell you, at any moment, precisely which numbers are final and which are provisional, never means it silently converges to an answer that was wrong in the meantime with no record that it was ever wrong.
"Compliance requirements are the legal team's problem, not something that should shape the schema."

Wrong, fiduciary duty, Reg BI, and books and records obligations directly determine what must be immutable, what must be retrievable and by when, and what data a given role is legally allowed to see. These are functional requirements with a regulatory citation attached, not a separate layer bolted on afterward.

Check yourself.

What are the four required ingredients of a reconciliation, and why does "two independently derived views" matter specifically?
Two independently derived views of the same fact, a match key, a configured/audited tolerance, and a break lifecycle (detect, categorize, assign, investigate, resolve with documented cause, close). Independence matters because comparing two numbers that both came from the same calculation proves nothing, the comparison only has value if a divergence would reveal a real error in one side or the other.

Why is "detectability over availability" a better design priority than "five nines uptime" for this domain?
Because a silently wrong but available number (e.g., a stale or unreconciled balance served as if current) can cause a real financial decision or a misstated client statement, which is harder to undo than an outage. The system should fail loudly and specifically (block the cycle, flag as stale/pending) rather than smoothly serve a number that hasn't been proven correct.

Why is "eventually consistent" the wrong default for a cash balance specifically?
Because cash balances are used for real decisions and reporting, and unlike many consumer systems there's no self healing convergence, an incorrect cash figure doesn't resolve itself, it requires an active break investigation. The domain instead uses an explicit pending/settled distinction rather than blending states together and hoping they converge.

What's the difference between an ordinary UI permission and an information barrier requirement, and why does it matter for where you enforce it?
An ordinary UI permission just controls what's shown on screen and can be enforced in the presentation layer. An information barrier (for NPI, restricted lists, etc.) is a legal requirement that certain people never access certain data regardless of interface, it must be enforced at the data access/authorization layer, ideally with query level audit logging, because a UI only restriction can be bypassed via direct API or query access.

Why shouldn't you hardcode a books and records retention period into a design doc from memory?
Because the specific retention periods and rule citations are legal/compliance determinations that change and vary by record type and regulator, and getting them wrong in a design artifact creates a false sense of compliance. The safe architectural target is qualitative: retrievable, reconstructable (as originally reported and as later corrected), and immutable in the sense of never editing history in place, the exact numbers should come from compliance, not from an engineer's recollection.

Why do firms avoid releasing changes to accounting, pricing, or billing logic around month end and quarter end?
Because those windows are when the nightly cycle's output gets used for statements, performance reporting, and fee billing, the highest stakes moment for those numbers to be correct. A bug introduced right before or during that window risks misstating figures that go out to clients on record, which is far costlier to unwind than a bug in a quieter period, so firms define change freeze windows and require heavier approval for anything that must go in during one.

Terms used.
Reconciliation, break, match key, tolerance, see./dictionary.md
Book of record, see./dictionary.md
Fiduciary duty, Regulation Best Interest, Form ADV, KYC/AML, see./dictionary.md
PII, NPI, information barrier, see./dictionary.md
Change freeze, masked environment, see./dictionary.md

Going deeper.
L06, Portfolio Accounting: The Engine Room and the Overnight Cycle, where the reconciliation gate sits in the nightly batch.
L09, Data Flows, Files, and the Vendor Landscape, the custodian file that supplies one of the two independent views.
L05, The Trade Lifecycle: Trade Date, Settlement Date, and the Append Only Ledger, the append only, bitemporal discipline that underlies auditability.
L08, Fees, Billing, and Revenue, why billing runs are especially sensitive to release timing.
Companion guides././data privacy pii lifecycle/ index.md././authorization/ index.md././incident response/ index.md././zero downtime operations/ index.md././floating point/ index.md././risk management/ index.md


Part 15. Debug.

Debugging Wealth Management Systems: The Break Resolution Playbook.

In most domains, "debugging" means a stack trace or a failing test. In wealth management, it usually means something quieter and more consequential: two systems that are each running correctly, according to their own logic, disagree about a number that is going on a client's statement tomorrow morning. Nothing threw an exception. Nothing crashed. The custodian's file says 1,200 shares. Your accounting engine says 1,150. Both pipelines ran green.

This is the file for that job. It assumes you already know the shape of the data (see concepts.md and the lesson spine, especially (./lessons/L06 portfolio accounting.md) and (./lessons/L09 data flows and vendors.md)) and now needs to know: when a break lands in the morning queue, what do you actually do?

Everything below is illustrative. No specific vendor file layout, rule citation, or retention period is asserted as current fact, where a real number matters, verify it against your firm's own source of truth before you rely on it.

Failure taxonomy, the classes of break.

Each entry gives the signature, the pattern you'd actually see in a report or a query result, so you can pattern match a real break against this list in the first sixty seconds.

Position quantity break
Signature: for an account+security differs between your book of record and the custodian file, and the difference is a round or near round number of shares (not a fraction, not a price shaped number). Often traces to a missed or duplicated transaction, a corporate action ratio applied on one side only, or a transfer in/transfer out that posted on one side and not the other.

Market value break, price vs. quantity vs. both
Signature: quantities match exactly, but doesn't. Isolate immediately: if quantity matches and value doesn't, it's a price problem (stale price, wrong price source, wrong as of date). If quantity doesn't match, the value break is downstream noise, fix the quantity break first, don't chase the value number.

Cash break
Signature: ending cash balance differs; the diagnostic move is a roll forward. Almost always one specific transaction category (dividend, fee, trade settlement) that's missing, duplicated, or dated wrong on one side.

Missing transaction
Signature: a transaction exists on the custodian file or in the trading system but never landed in the accounting ledger. Silent until the position or cash break surfaces days later. Usually an ingestion failure that didn't hard fail (see (./lessons/L09 data flows and vendors.md) on why parsing should hard fail rather than coerce).

Duplicate transaction
Signature: the same trade posted twice, a file re sent after a retry, an idempotency key that wasn't enforced, or a manual correction that stacked on top of an automated re feed instead of replacing it. Position and cash breaks in the same direction, same magnitude, same day.

An as of/backdated trade that silently rewrote history
Signature: numbers you reconciled clean yesterday are wrong today for a prior business date, and nobody touched the code. Someone books a trade with an effective/trade date in the past. Every report and reconciliation for every date since then is now stale unless it's recomputed. This is the break that makes engineers doubt their own memory, "I know this reconciled." It did. Then the past changed.

Corporate action not applied, or applied twice
Signature: a split adjusted or merger adjusted position is off by a clean ratio (2:1, 3:2, a merger exchange ratio) on one side, or a dividend/split effect shows up twice, once from an automated feed and once from a manual entry.

Cost basis mismatch
Signature: quantities and market values agree, but unrealized gain/loss doesn't. Traces to lot relief method disagreement (see (./lessons/L04 positions lots cost basis.md)), one system relieved FIFO, the other used specific ID or average cost, or a wash sale adjustment was applied on one side and not the other.

Accrual timing difference
Signature: income or expense line differs by exactly one day's accrual, or by an amount that's a clean per diem fraction of a known coupon/dividend. Cash basis vs. accrual basis reporting disagreeing, correctly, about a real timing distinction, often a false trail, not a bug (see below).

FX or rounding difference
Signature: differences are consistently small (fractions of a cent to a few cents) and don't grow with position size in a way that matches a real economic event. Look for float arithmetic, mismatched rounding rules (round half up vs. banker's rounding), or an FX rate captured at a different snapshot time on each side.

A file that did not arrive
Signature: yesterday's numbers are stale, today's report looks exactly like yesterday's for a given account or the whole custodian relationship. Not a calculation bug at all; it's an operational failure in the ingestion pipeline.

A file that arrived twice
Signature: looks identical to duplicate transaction, but at the file level, every transaction in the file is duplicated, control totals for the day don't match, or a whole day's file was replayed by an SFTP retry or a manual re drop.

Stale price
Signature: a security's market value didn't move on a day the market clearly did, or a price is present but visibly out of range (a $40 stock priced at $4,000, a decimal shift bug in the price feed, not a market event).

Trade date vs. settlement date basis mismatch between two reports
Signature: a specific transaction is "in" one report and "out" of the other, and the gap is exactly the settlement window (T+1). Almost always not a bug, see False trails below.

What this means for the batch: every one of these signatures is detectable mechanically, a quantity difference, a value difference, a clean ratio, a one day timing gap. That's the whole argument for reconciliation as an automated gate rather than a human eyeballing a report: the signatures are regular enough to alert on, categorize, and even auto triage before a person ever sees them.

Triage sequence.

When a break lands in the morning queue, work it in this order, don't skip to "fix the number."
Is this a real break, or a timing/basis difference? This is the single most important question you'll ask all day. Before touching data: what basis is each report on (trade date vs. settlement date, cash vs. accrual, pending vs. posted)? If the two sides are answering different questions honestly, there is no bug, see False trails.
Confirm both inputs actually ran. Did the custodian file arrive, in full, with control totals matching? Did the overnight batch complete all its stages for this business date without error? A break downstream of a partial run isn't a data bug, it's an incomplete run, reprocess before you diagnose.
Classify by taxonomy. Match the signature (quantity vs. value vs. cash; clean ratio vs. arbitrary amount; single transaction vs. whole file) against the list above. This tells you where to look before you look anywhere.
Localize. Narrow from "this account has a break" to "this account, this security, this transaction, this date" (next section).
Determine root cause and categorize it (missing txn, duplicate, timing, corporate action, price, FX/rounding, other), this categorization is what feeds the audit trail and the break lifecycle metrics your ops team tracks.
Fix at the source, never by editing the output. If the ledger is wrong, post a correcting entry with its own audit trail; don't UPDATE a balance. If the custodian's file was wrong, that's an escalation (see When it is not yours), not a local patch.
Re run reconciliation to confirm the break is actually closed, not "the number I was staring at now matches," the whole comparison for that account/date.

What this means for the schema: step 1 is only answerable quickly if every table and every report declares its basis, a basis or date type column, not tribal knowledge in someone's head about what a given report "always does."

Localization and bisection.

The standard move is: compare source to target at three granularities, narrowing each time.
By account. Run the position/value reconciliation account by account for the business date. Which accounts break? If it's one account, look for something specific to that account (a manual trade, a registration change, an account level fee). If it's every account at one custodian, look upstream, a file problem, a corporate action affecting a widely held security, a batch stage that failed for that custodian's load.
By security. Within a broken account, which security? If it's one CUSIP across many accounts, strongly suspect a corporate action, a price feed problem, or an identifier cross reference issue (see (./lessons/L03 securities and identifiers.md)), the wrong instrument is being priced or matched.
By transaction type and date. Within a broken account+security, which transactions posted, on which date, trade date or settle date? Walk the transaction history day by day until the point where source and target diverge, that's your root cause date.

This is bisection in the same spirit as a binary search over commits: each step should roughly halve the search space, not just add more query output to stare at.

What this means for the schema: localization only works fast if positions, transactions, and lots all carry the keys you need to slice by, account id, security id (via a stable internal ID, not a raw ticker), business date, trade date, settlement date, and a source system tag. If any of those is missing or inconsistent, bisection turns into an afternoon of manual cross referencing.

The reconciliation queries.

All illustrative T SQL. Real schemas vary; the shapes are the point.

Position quantity by account/security

Note the: a row that's NULL on one side isn't a quantity mismatch, it's a missing position entirely, that's a different root cause and should be triaged separately from a quantity that's merely wrong.

Market value with tolerance

Tolerances are a deliberate, audited configuration choice, not an ad hoc "close enough", see (./lessons/L10 engineering judgment.md).

Cash balance roll forward

Transaction count and sum by day (file level control check)

What this means for the batch: these four comparisons, position, value, cash, and file level control totals, are the reconciliation gate described in (./lessons/L06 portfolio accounting.md). They should run automatically, every business date, before anything downstream (statements, billing) is allowed to proceed. Debugging a break by hand is what happens when the gate didn't run, or ran and was ignored.

The hard ones.

These are the breaks that eat days, because the signature looks like something simpler than it is.

A rounding difference that compounds over a month. A half cent difference per transaction is invisible on day one. By day twenty it's a dollar, and by month end it's a client visible discrepancy on a statement. The fix is never "round the final number", it's finding which system rounds at a different point in the calculation (per share vs. per transaction vs. per day) and aligning the rounding rule, not just the output.

Average cost method applied where specific ID was intended. Looks exactly like a normal cost basis mismatch, but the quantities and market values are identical on both sides, only unrealized gain/loss differs, and by an amount that doesn't match any single lot. Root cause is usually a missing or late specific lot instruction that caused the system (or the broker) to fall back to its default method. See the wash sale/lot relief nuances in (./lessons/L04 positions lots cost basis.md).

A corporate action processed by the custodian on a different day than by the accounting system. For one or two days, the position or basis is correct on both sides but for different dates, this self heals the day both systems catch up, which is exactly why it's dangerous: if you "fix" it on day one, you'll create a new break on day two when the other side catches up and now overshoots.

A decimal/float precision bug in a quantity field. Shows up as a market value break that's tiny, doesn't match any FX or rounding pattern, and reproduces consistently for one specific instrument (often a fractional share ETF position or a bond quoted in 32nds). The actual bug is almost always a float/double column or variable somewhere in the chain instead of a fixed precision decimal type. See (./floating point/ index.md), this is the canonical case for why money and quantity fields cannot be binary floating point.

A time zone bug that dates a trade to the wrong business day. A trade executed at 11:58 PM Eastern gets stamped with a UTC date that's already tomorrow, or a batch process running in UTC treats a 6:00 PM trade as belonging to the next business date. The signature is a transaction that's "off by one day" everywhere it appears, position, cash, and any performance calculation that spans the boundary. Every trade date and business date field needs an explicit, consistently applied time zone and market close convention, not "whatever the server's clock says."

A reversal and rebook that double counts. The correct pattern for fixing a bad trade is: reverse the original (a real, dated, auditable entry) and re post the correct version, never overwrite (see (./lessons/L05 trade lifecycle settlement.md)). The bug version: someone reverses the trade but the re post either duplicates the reversal or re uses the original's identifiers such that a downstream aggregation counts both the reversal and the original as live. Signature: a position or cash break that's exactly 2x a known transaction amount.

What this means for the schema: almost every hard one above is preventable by three schema disciplines: decimal types for anything money or quantity shaped, an explicit, stored time zone and business date convention (never inferred from server clock), and append only transaction history where corrections are new rows, never in place edits.

False trails: the single most common wasted day in the domain.

Before you spend an hour convinced something is broken, check whether it's actually one of these, all legitimate, all correct, all look exactly like bugs to someone who doesn't know to check first:
Trade date vs. settlement date. A trade executed today won't appear in a settlement date cash balance until T+1. Two reports on different bases will legitimately disagree for that window. Always ask "what basis is each report on?" before diagnosing.
Cash basis vs. accrual basis. An accrued but unpaid dividend shows up in one report and not the other, correctly, because they're answering different questions about the same event.
Pending vs. posted. A transaction that's been submitted but not yet confirmed/settled will appear in a "pending activity" view and not in the confirmed ledger, that's the system working, not failing.
Different as of times on the same nominal date. A price or FX rate snapshotted at market close on one system and at a batch run time a few hours later on another can differ slightly for a genuinely volatile instrument, with no bug involved.

The discipline that prevents wasted days: before opening a single query, write down what basis each side of the comparison is on. If they're different and the difference matches the expected gap (one settlement cycle, one accrual period), close the ticket as "not a break" with that explanation in the audit trail, that's a legitimate, documented resolution, not giving up.

What this means for the schema: this entire class of false trail only exists because a basis (trade/settle, cash/accrual, pending/posted) wasn't captured explicitly and consistently on every report and every balance. Make the basis a first class, queryable column, not a fact buried in a report's title or a wiki page.

Money precision.

A "rounding difference" is not a cosmetic issue in this domain, it is a real, auditable reconciliation break, because someone's statement and someone's bill are computed from these numbers. A few concrete rules:
Decimal, never binary float, for any money or quantity field, all the way through the pipeline, not just at the final display layer. A value that's exact in the database but gets cast to double in a service layer for "just a calculation" can reintroduce the exact bug a decimal column was chosen to prevent.
Share quantities need fractional precision, not just money. Fractional share investing and mutual fund quantities routinely carry several decimal places; truncating or rounding a quantity prematurely creates a position break that looks like a missing transaction bug.
Rounding rules must be explicit and consistent across every system that touches the number, round half up vs. banker's rounding vs. truncation are all defensible choices, but only one of them can be "the" rule for a given calculation, and every downstream system must apply the same one.
A half cent is a real problem because it compounds: across thousands of accounts, over a month of daily compounding, an "invisible" per transaction rounding choice becomes a client visible, auditable discrepancy, see The hard ones above.

See (./floating point/ index.md) for the general engineering treatment of why floating point is unsafe for money, and treat every occurrence of a float/double in a money or quantity path in this domain as a defect until proven otherwise.

Working the break with operations.

The person who reports a break is usually a portfolio operations analyst, not another engineer. What makes you useful to them:
Bring the basis question, not just the number. "Is this trade date or settlement date on both sides?" is often the single question that resolves the ticket in five minutes instead of an afternoon.
Ask for, or independently pull, both sides of the comparison, don't take one system's number as ground truth. The whole point of reconciliation is that neither side is presumed correct until proven so.
Close a break with an audit trail, not a silent UPDATE. A proper close records: what the break was, which system was wrong, the root cause category (missing txn, duplicate, timing, corporate action, price, FX/rounding, other), who investigated, and the corrective entry (if any) with its own timestamp and reference back to the break. This is what an examiner or an auditor will ask to see six months later, not the corrected number, the trail that shows how it got corrected.
Distinguish "fixed" from "explained." A false trail (see above) is legitimately closed by documenting the basis difference, you don't need to change any data to close that ticket correctly.
Give a plain English one line summary the analyst can put in their own break log: "Missing dividend transaction for account X, security Y, posted late by the custodian; booked and reconciled clean for date." They will thank you for this far more than for the query that found it.

What this means for the batch: the break lifecycle itself, detect, categorize, assign, investigate, resolve with documented cause, close, should be a modeled process with its own status field and history, not a Slack thread. See (./lessons/L10 engineering judgment.md) for the full lifecycle treatment.

When it is not yours.

Some breaks are correctly diagnosed as not your system's bug, the custodian's file, or a vendor's feed, is wrong. Escalating well matters as much as diagnosing well.
Confirm it's genuinely external first. Re check your own ingestion, parsing, and posting logic before escalating, a parsing bug that silently coerces a bad value looks identical to "the custodian sent bad data" until you've ruled your own code out.
What the custodian or vendor will ask for, typically: the exact file (name, date, control totals), the exact account and security identifiers involved, the specific field and expected vs actual values, and the business date in question. Have this assembled before you call, not while you're on the call.
Expect a slower timeline. External corrections often require the vendor to re issue a corrected file or post an adjusting entry on their side, which then has to flow back through your own ingestion and reconciliation again, don't promise operations a same day fix for a break that isn't yours to fix.
Track it as an open break, not a closed one, until the correction actually lands and reconciles clean. "The custodian confirmed it's their error" is progress, not closure.

What this means for the batch: ingestion for external breaks should support a documented "known discrepancy, pending vendor correction" state that suppresses re alerting on the same break every night without hiding it from the audit trail, the alternative is either alert fatigue (the same break pages someone every night for a week) or a suppressed break silently going unnoticed once someone mutes it.

See also.
concepts.md, the vocabulary underlying every break signature above
dictionary.md, quick term lookup
(./lessons/L04 positions lots cost basis.md), lot relief methods and cost basis, the root of most basis mismatches
(./lessons/L05 trade lifecycle settlement.md), trade date vs. settlement date, reversal and rebook
(./lessons/L06 portfolio accounting.md), the overnight cycle and reconciliation as a gate
(./lessons/L09 data flows and vendors.md), custodian files, control totals, defensive parsing
(./lessons/L10 engineering judgment.md), the break lifecycle and reconciliation as the core discipline
(./floating point/ index.md), why money and quantity fields must be decimal, never binary float
(./time clocks timezones/ index.md), the general treatment of time zone and business date bugs
(./data engineering warehousing/ index.md), file ingestion, control totals, and defensive parsing patterns in general


Part 16. Tools.

Tools & Systems: What You'll Actually Touch.

This is not a finance course and nothing here is investment advice, it's a map of the systems, files, and tools you'll be handed in month one, described neutrally, so you can be productive fast.

The system landscape at a glance.

Every wealth management shop is really a federation of systems that each own one slice of the truth and disagree with each other just often enough to need a reconciliation process. Here are the categories you'll meet, with well known, neutrally named examples in each, no rankings, no endorsements, no pricing.

Recognizable product names you'll hear, stated factually and without ranking: portfolio accounting/reporting platforms such as Orion, Envestnet Tamarac, Addepar, Black Diamond, and SS&C Advent; custody platforms such as Charles Schwab, Fidelity (National Financial Services), and Pershing; CRM tools such as Redtail and Salesforce Financial Services Cloud; rebalancing/trading tools built into Orion and Tamarac, plus standalone tools in the category; TAMPs such as Envestnet, AssetMark, and GeoWealth. Any given firm typically has one of each category, sometimes two mid migration, and the migration itself is usually the reason you were hired.

What this means for the batch: your first week's real question isn't "which of these is best", it's "which one is the book of record for positions here, and which ones are just consumers of it." Every integration you build either feeds that book of record or reads from it downstream. Get the direction of truth backwards and you'll spend months debugging phantom discrepancies.

The data you will be handed.

The heartbeat of the whole industry is a set of files that land overnight, usually by SFTP, from the custodian. You will spend more time understanding these files than any API in the stack.
Position file, every account's holdings as of last night's close: security identifier, quantity, market value, and often accrued income. This is what you reconcile your derived book of record against.
Transaction file, buys, sells, dividends, interest, transfers, fees, the events that happened yesterday. This is what your accounting engine posts to build up positions from scratch (see L06).
Cash file, cash balances and cash movements per account.
Price file, closing prices per security, often with a source flag; this feeds valuation.
Corporate action file, splits, mergers, spin offs, dividend declarations, the events that can retroactively rewrite position history (see L03).
Demographic / cost basis file, client and account reference data, and cost basis details for covered vs. non covered lots (see L04).

Alongside custodian files: market data feeds (independent pricing, used to cross check or fill gaps), benchmark/index data (licensed reference series for performance comparison), and corporate action data services (sometimes a separate vendor from the custodian, for cross verification).

Format reality: many of these are still fixed width positional files, a header record, a run of detail records, a trailer record with control totals (record count, sum of amounts). This isn't legacy laziness; it's stability. A fixed width layout doesn't silently reinterpret a delimiter that shows up inside a field, and the trailer's control totals give you a cheap, mandatory integrity check before you trust a single row. Defensive parsing means: verify the trailer totals before processing anything, and hard fail the whole file if they don't match, never coerce, skip, or guess your way past a malformed record.

What arrives late, wrong, or twice: custodian files occasionally arrive after your batch window, arrive with a stale price or a missing corporate action, or (because SFTP delivery isn't exactly once by nature) arrive as a duplicate drop. Production ingestion has to be idempotent (reprocessing the same file is a no op), replayable (you can rerun a specific business date), alerted (someone finds out immediately, not at quarter end), and able to quarantine a bad file rather than partially apply it. See L09 for the full ingestion discipline.

What this means for the schema: every table populated from an overnight file should carry a source file id, the business date it represents, and an ingestion timestamp, not just the data itself. When a break shows up three weeks later, "which file, which run, when" is the first question you'll be asked, and your schema should answer it without archaeology.

The engineer's toolbox.

None of this requires exotic tooling. What it requires is fluency in a few boring tools, used the way this industry actually uses them.

A SQL client against the accounting database.
Power move: you will spend most debugging hours here, joining positions to transactions to prices to figure out why yesterday's market value doesn't match today's expectation. Get comfortable with window functions for running balances and lag/lead comparisons across business dates.
Blind spot: the accounting database is rarely the only truth, it's one side of a reconciliation. A query that "looks right" against this database alone tells you nothing about whether it agrees with the custodian file.

A real file diff tool (not just diff).
Power move: comparing today's custodian position file against yesterday's, or your derived positions against the custodian's file, line by line, field by field. A columnar/structured diff (or a quick script that parses fixed width fields before diffing) beats raw text diff, which chokes on fixed width files where a single shifted byte cascades into thousands of false differences.
Blind spot: a diff tells you that something changed, not why, a diff showing a changed quantity could be a real trade, a corporate action, or a bug, and only the transaction history tells you which.

A spreadsheet.
Power move: genuinely, operations and portfolio analysts run large parts of their daily reconciliation and break investigation in spreadsheets, and you need to be able to meet them there, export a query result, pivot it the way they would, and speak their language when a break shows up. This is also usually the fastest way to sanity check a small sample by hand before you trust an automated process.
Blind spot: spreadsheets round, silently coerce types, and lose precision on large numbers, never let a spreadsheet be the system of record, only a working surface.

A decimal safe scratch environment.
Power move: whatever language you reach for, a REPL, a notebook, a quick script, force it to use a decimal/arbitrary precision type, not floating point, the moment money or share quantities are involved. This habit catches rounding rule bugs before they reach production. See././floating point/ index.md for why float is categorically wrong here.
Blind spot: it's easy to prototype in float "just to check the shape of the logic" and forget to swap to decimal before the real implementation, treat that swap as non optional, not a nice to have.

File format inspection tools (hex viewer, fixed width layout parser).
Power move: when a file fails to parse, you need to see the raw bytes, a hex viewer catches an unexpected line ending, an encoding mismatch, or a field that's one character too wide, all invisible in a normal text editor.
Blind spot: this only helps once you already suspect a format problem; if the file parses cleanly but is semantically wrong (right shape, wrong values), no amount of byte level inspection will show you that, you need the control totals and the reconciliation.

Scheduler/orchestrator visibility.
Power move: whatever runs the nightly cycle (a workflow orchestrator, a job scheduler, a cron like system), you need read access to its history, which step ran, in what order, how long it took, and where it failed last night, because the batch is the spine of the whole operation (see L06) and most "the numbers are wrong" tickets start with "did last night's job actually finish."
Blind spot: a green "success" status only means the job didn't throw an exception, it says nothing about whether the reconciliation step it ran actually passed, which is why reconciliation must be a gate in the pipeline, not a status flag you trust blindly.

Reconciliation query templates.
Power move: a saved, parameterized query (or small set of them) that joins your book of record to the custodian's file on a match key (account, security, business date) and reports differences above a configured tolerance, built once, run every day, and the first thing you reach for when anything looks off.
Blind spot: a reconciliation query is only as good as its match key and tolerance configuration, too loose and real breaks slip through, too tight and you drown in noise from ordinary rounding. Tuning this is itself a skill, not a one time setup.

Setup that pays rent.

A short list of things worth building in your first weeks, because they pay back every week after:
A reconciliation query template, as above, parameterized by business date, account, and security, comparing your derived positions/transactions to the custodian file, with a documented tolerance and a clear "break" output format.
A glossary of this firm's local term usage. Every shop in this industry uses the same words slightly differently, what one calls a "household" another calls a "relationship," what one calls "settled cash" another scopes differently. Capturing your firm's specific dialect in the first month, before it becomes invisible to you, is one of the highest leverage things a new engineer can do. Keep it separate from the industry wide dictionary.md, this one is local and firm specific.
A data dictionary of the custodian file layout, field by field, with type, meaning, and any known quirks (which fields are sometimes blank, which codes are firm specific overrides). This turns "why did the parser choke" from an archaeology exercise into a lookup.
A known breaks log, a running record of reconciliation breaks you've seen, their root cause once found, and how they were resolved. Breaks repeat more than you'd expect (the same corporate action edge case, the same late file), and a log turns "we've seen this before" into a five minute fix instead of a re investigation.

See also./data modeling/ index.md, the general discipline behind the Party/Account/AccountParty shapes in L02./data engineering warehousing/ index.md, for the aggregation/warehouse category and general file ingestion patterns./floating point/ index.md, why decimal, not float, for every money and quantity value in this domain./background jobs/ index.md, general patterns behind the nightly batch cycle in L06./reading codebases/ index.md, useful when your first task is figuring out which system is the book of record


Part 17. Dictionary.

Wealth Management for Engineers, Dictionary.

This is the file to keep open during a requirements call. It is not a finance course and it is not investment advice, it never recommends a security, strategy, or allocation. It is the vocabulary of the industry's systems, described so you can model the data correctly and ask the question that shows you get it. Where a term has a consequence for a schema, a batch job, or a reconciliation, the entry ends with an Engineering note. Terms are grouped by domain area and alphabetical within each group. See concepts.md for the connected narrative and L01 onward for the full lesson spine.

Industry structure & roles.

Asset Manager.

A firm that manages investment portfolios or pooled funds (mutual funds, ETFs, hedge funds) on behalf of investors, distinct from the advisor who sits in front of the end client. Asset managers create the products; RIAs and broker dealers distribute and advise on them. Engineering note: in your data model, an asset manager is usually just an attribute of an instrument (the fund's manager of record), not a party with an account relationship to your client.

Broker Dealer (BD).

A firm registered with the SEC and a FINRA member that executes securities transactions for clients or its own account; historically held to a "suitability" standard, now also subject to Regulation Best Interest for retail recommendations. Broker dealers can act as introducing brokers (outsourcing clearing) or clearing brokers (doing it themselves). Engineering note: whether your firm is a BD or an RIA changes which compliance checks and disclosures your system must enforce at trade time.

Clearing Firm.

A firm that handles the back office clearing and settlement of trades on behalf of broker dealers, the plumbing between "we agreed to trade" and "ownership and cash actually moved." An introducing broker outsources this function to a clearing firm; a clearing broker does it in house. Pershing and National Financial Services are recognizable names in this category. Engineering note: the clearing firm is often the actual source of your settled trade and cash movement data, arriving as a distinct feed from the custodian's position file.

Custodian.

The entity that holds client cash and securities in safekeeping, separate from the advisor, and handles trade settlement, the legal record of ownership, and account level reporting. Schwab, Fidelity, and Pershing are recognizable retail/RIA custodian names. The structural separation of "who advises" from "who holds" is a foundational safeguard in the industry, it is why an advisor typically cannot simply move client money. Engineering note: the custodian's nightly file is very often the other independently derived view your books of record reconciliation is checked against, see L09.

RIA (Registered Investment Adviser).

A firm registered with the SEC or a state securities regulator under the Investment Advisers Act of 1940 (or a state equivalent) that acts as a fiduciary and typically charges asset based or flat fees rather than commissions. The fiduciary duty, the legal requirement to act in the client's best interest, is the RIA's defining regulatory posture. Engineering note: RIA fee models are usually the ones driving the billing engine in L08, AUM based, tiered, billed in advance or arrears.

TAMP (Turnkey Asset Management Platform).

A packaged, outsourced service that bundles investment management, portfolio construction, trading/rebalancing, and performance reporting for RIAs, typically billed as an AUM fee on top of what the RIA charges its own clients. Envestnet, AssetMark, and GeoWealth are recognizable names in this category. Engineering note: if your firm is a TAMP, you are simultaneously downstream of a custodian feed and upstream of a reporting feed to the RIAs you serve, you sit in the middle of two reconciliation chains, not one.

Transfer Agent.

The entity that maintains the official register of security holders for an issuer, who owns what, how ownership transfers, and who gets dividend/distribution payments. This is a distinct regulated role from custody or brokerage. Engineering note: the transfer agent's record is the ultimate legal source of truth for mutual fund and some direct registered share ownership, separate from whatever your platform's position table says.

Trust Company.

A state or federally chartered entity whose core license is fiduciary/trust powers, it can act as trustee, executor, or in other fiduciary capacities, and often also provides custody. This is distinct from an ordinary bank, whose core license is deposit taking and lending. Wilmington, Delaware's concentration of trust companies traces to Delaware's sophisticated trust law, its specialized Court of Chancery, and a century plus institutional history (Wilmington Trust, founded 1903). Engineering note: a trust account registration (see Trust below) usually carries more required parties, grantor, trustee(s), beneficiary(ies), than an individual account, and your Party/Account model has to carry all of them with roles, not just a single owner.

Clients, accounts & registrations.

Account.

The unit that holds positions and cash and that trades and reports are scoped to. An account has a registration type (see below) that determines its legal ownership structure and tax treatment. Engineering note: account, not client, is almost always the correct unit of work for position, transaction, and valuation processing, see Household below for why "client" is the wrong grain.

AccountParty.

The temporal, role carrying relationship between a Party and an Account, the join table that says this person or entity has this role on this account, effective this date range. Roles include owner, joint owner, trustee, beneficiary, custodian, and authorized agent (someone with trading authority but no ownership). Engineering note: this relationship must be effective dated, not a fixed foreign key, trustees change, beneficiaries are added, powers of attorney expire, and your history has to show who was authorized to do what on any past date, not just today. It is also your authorization surface: "can this person view or trade this account" is answered by querying AccountParty as of now, not by checking whether they're "the owner."

Authorized Agent.

A party granted authority (often via power of attorney) to act on an account, commonly to trade or view, without being an owner or beneficiary. Engineering note: authorization must be modeled as its own role with its own effective dates and its own scope (view only vs. trading), never inferred from ownership.

Beneficial Ownership.

The economic interest in an account or asset, as distinct from the party whose name is on the legal registration (record ownership). A trust's beneficiary has beneficial ownership of trust assets even though the trustee holds legal title. Engineering note: reporting and tax documents sometimes need to reflect the beneficial owner rather than the account's registered owner, plan for both to be queryable from the same AccountParty structure.

Corporate/Entity Account.

An account registered to a legal entity (corporation, partnership, LLC) rather than a natural person, requiring documentation of the entity's authorized signers. Engineering note: the "owner" of a corporate account is itself a Party record of type Legal Entity, and its own AccountParty rows record which humans are authorized on its behalf, the model is recursive, not a special case.

Custodial Account.

An account (commonly under UTMA/UGMA statutes) held by a custodian party for the benefit of a minor, who becomes the outright owner at a statutory age. Engineering note: the custodian for a minor role must be distinguishable in your AccountParty roles from a "custodian" in the institutional custody sense (see Custodian above), same word, two completely different meanings, and confusing them in code or conversation is an easy tell that you're new.

Household.

A mutable, effective dated business grouping of related clients (typically a family) used for aggregated reporting and fee billing, but not itself a legal or custodial entity. Households are added to and split apart as families change. Engineering note: household must be modeled as a grouping of accounts or parties with its own effective dating, never as a foreign key on Account, a rigid "one household per account" column is the single most common data model that gets rewritten within the first year, per L02.

IRA (Individual Retirement Account).

A tax advantaged retirement account registration type in the US, with variants (Traditional, Roth, SEP, SIMPLE) that differ in contribution rules and tax treatment. Engineering note: IRA variants are registration type metadata on the Account, driving both contribution limit validation and 1099 R/5498 tax document generation, not a separate account entity.

Joint Account.

An account registration owned by two or more parties, commonly with rights of survivorship, meaning ownership passes automatically to the surviving owner(s) rather than through probate. Engineering note: joint ownership means two plus AccountParty rows with role "owner" and equal (or specified) standing, both of whom need independent authorization checks, not one owner plus a linked "secondary."

Party.

An abstract entity, a natural person or a legal entity (trust, corporation, partnership), that can hold roles on accounts. Modeling Party as its own table, separate from Account, is what lets the same underlying model represent an individual, a trust, and a corporation without three separate schemas. Engineering note: this is the shape that survives, per L02:

Registration Type.

The legal ownership category of an account, individual, joint, IRA (and its variants), trust, custodial, corporate, that determines which parties and roles are required and how the account is taxed. Engineering note: registration type should drive validation rules (which AccountParty roles are required or forbidden) via configuration, not via a hardcoded switch statement per type, because new registration types appear over time.

Rep of Record.

The advisor or registered representative officially assigned to an account for compensation and servicing purposes, distinct from any other advisor who might also interact with the client. Engineering note: rep of record must be effective dated on the account (advisors change, teams reorganize) because fee billing and payout calculations in L08 depend on knowing who was rep of record on each historical business date, not just today.

Trust.

A legal arrangement in which a grantor transfers assets to a trustee to hold and manage for the benefit of one or more beneficiaries, governed by a trust document and (for many US trusts of institutional scale) often administered under favorable trust law jurisdictions like Delaware. Engineering note: a trust account typically needs grantor, trustee(s) (who may change), and beneficiary(ies) (who may have partial or contingent interests) all represented as distinct AccountParty roles with their own effective dates, this is usually the registration type that most stresses a naive account ownership model.

Instruments & identifiers.

Corporate Action.

An event initiated by an issuer that affects an outstanding security and, depending on type, may require or invite a shareholder response. See Mandatory, Voluntary, and Mandatory with Choice below. Engineering note: corporate actions are the reason position history is not simply append only from trades, some of them (splits, restatements) require going back and adjusting historical share counts and cost basis, which is why lots need full provenance of what adjusted them (see Tax Lot in the next section).

CUSIP.

A 9 character alphanumeric identifier for US and Canadian securities, assigned and administered by CUSIP Global Services (operated by FactSet under agreement with the American Bankers Association). It is a licensed, proprietary identifier, redistributing CUSIP data generally requires a license. Engineering note: because it's licensed, some vendor feeds substitute or mask CUSIPs; never assume it's freely available to display or export without checking your firm's licensing terms.

ETF (Exchange Traded Fund).

A fund that holds a basket of securities and trades on an exchange like a single equity, with intraday pricing (unlike a mutual fund, priced once daily). Engineering note: ETFs need the same identifier, pricing, and corporate action handling as equities, but the fund's own name and category still need to flow from the instrument master, not be inferred from the ticker.

FIGI (Financial Instrument Global Identifier).

A 12 character identifier, an open standard governed by the Object Management Group, with Bloomberg operating the OpenFIGI service as founding sponsor. Unlike CUSIP and ISIN, FIGI is openly licensed at no cost. Engineering note: FIGI is the identifier you can freely embed in open source tooling, test fixtures, or documentation without a licensing conversation, CUSIP and ISIN generally are not.

Instrument Master.

The system of record for every security a firm can hold or trade, storing type, identifiers, and static/reference attributes (maturity, coupon, share class, etc.), independent of any position or price. Engineering note: the instrument master should be a shared reference table keyed by an internal surrogate ID, with all external identifiers (CUSIP, ISIN, SEDOL, FIGI, ticker) hanging off it via a cross reference table, never let position or transaction rows carry a "favorite" identifier directly, because that identifier can change.

Instrument Types.

The broad categories a position or transaction can be in: equity, fixed income (bonds), mutual fund, ETF, option, cash, and alternatives (private equity, real estate, hedge funds, etc.). Engineering note: each type has materially different pricing, valuation, and corporate action logic, so instrument type is usually a discriminator driving which subsystem handles a given security, not just a display label.

ISIN (International Securities Identification Number).

A 12 character identifier, the dominant global standard, incorporating a country code plus (for US securities) typically the CUSIP embedded within it, issued via national numbering agencies. Engineering note: because a US ISIN typically contains the CUSIP, a naive parser can be tempted to derive one from the other, resist that and keep both as independently maintained cross reference rows, since the containment relationship isn't guaranteed for every jurisdiction.

Mandatory Corporate Action.

A corporate action applied automatically with no shareholder choice: cash dividends, stock splits and reverse splits, mergers, spin offs, ticker or name changes, and mandatory redemptions. Engineering note: these must process without any human election step in the batch, but splits, spin offs, and mergers are exactly the ones that retroactively rewrite historical share counts and cost basis allocations, see Tax Lot.

Mandatory with Choice Corporate Action.

A corporate action that is compulsory but lets the shareholder choose the form of the outcome, most commonly a cash or stock dividend election. Engineering note: unlike a pure mandatory action, this needs an election capture step with a deadline and a default outcome if no election arrives, structurally closer to Voluntary below than to Mandatory.

Mutual Fund.

A pooled investment vehicle priced once per day at its net asset value (NAV) per share, as opposed to an ETF's continuous intraday pricing. Engineering note: mutual fund positions typically settle and price on a different cycle than equities, and your valuation subsystem needs to know which pricing cadence applies per instrument type.

SEDOL (Stock Exchange Daily Official List).

A 7 character identifier for UK, Irish, and other securities, issued by the London Stock Exchange. Engineering note: if your firm holds any non US securities, expect SEDOL to show up in vendor feeds alongside CUSIP/ISIN, your cross reference table needs to accommodate all of them per instrument, not assume US only identifiers.

Ticker.

A short alphanumeric symbol assigned by the listing exchange for trading purposes. Unlike CUSIP, ISIN, SEDOL, or FIGI, a ticker is not globally unique, the same ticker can mean different companies on different exchanges, or the same company at different times. Engineering note: never use ticker as a primary or foreign key for an instrument; it is a display convenience and a search aid, sourced from the effective dated cross reference table like every other identifier.

Voluntary Corporate Action.

A corporate action requiring an active shareholder election to participate: tender offers, rights subscriptions, optional stock/cash dividend elections, and conversions. No action means no participation (or a defined default, often "do nothing"). Engineering note: voluntary actions need an explicit election workflow with an audit trail of what was elected and when, silently defaulting a client's intent is a compliance problem, not just a UX one.

Positions, lots & cost basis.

Average Cost.

A lot relief method that treats all shares of a security as fungible for cost basis purposes, using the average purchase price across all lots rather than tracking specific lots individually. Engineering note: average cost changes your data model's shape, you can track it as a single running aggregate per position rather than per lot, but you lose the ability to selectively harvest specific lots, so make sure the account's actual relief method is stored and honored, not assumed.

Basis Reporting (Form 1099 B).

The IRS requirement that brokers report cost basis to both the IRS and the taxpayer, for "covered securities," on Form 1099 B. Engineering note: basis reporting obligations are per security type and per acquisition date rules baked into your lot records, see Covered vs. Non Covered Security below.

Cost Basis.

The original value of a security position for tax purposes, used to calculate gain or loss on sale; it can be adjusted over time by corporate actions, wash sales, and reinvested distributions. Engineering note: cost basis lives at the tax lot level, not the position level, and must never silently default to zero when unknown, an unknown basis is a distinct, explicitly flagged state (see Unknown/Uncovered Basis below), because zero basis overstates gain and understates the client's tax liability.

Covered vs. Non Covered Security.

A "covered" security is one acquired after the IRS's broker cost basis reporting rules took effect (generally securities acquired after 2011, with instrument type specific phase ins), for which the broker must report basis on Form 1099 B. A "non covered" security was acquired before the applicable phase in, and the broker isn't required to report its basis, the burden shifts to the taxpayer. Engineering note: every lot needs a covered/non covered flag driven by acquisition date and instrument type, because it changes both what your system is obligated to report and what "unknown basis" means downstream.

FIFO (First In, First Out).

A lot relief method that treats the earliest acquired shares as the ones sold first. It is the common broker default when no specific lot instruction arrives in time. Engineering note: FIFO must be applied deterministically and be reproducible after the fact, if a report recomputes which lot was sold, it must get the identical answer today that it got the day the trade posted.

Lot Relief Method.

The rule that determines which specific tax lot(s) are considered sold when a partial position is sold: FIFO, LIFO, Specific Identification, or Average Cost. The method can be set per account or per trade instruction, with a broker default (commonly FIFO) applying when no timely instruction arrives. Engineering note: the relief method must be stored as an explicit, queryable setting per account (and overridable per trade), not inferred, it changes which lot(s) get closed and therefore the realized gain/loss reported.

LIFO (Last In, First Out).

A lot relief method that treats the most recently acquired shares as the ones sold first; less commonly the default, but supported by some brokers as an election. Engineering note: same reproducibility requirement as FIFO, the method used for a historical sale must be retrievable and re derivable, not just its resulting number.

Position.

A snapshot of how much of a given security (and cash) an account holds as of a point in time, the aggregate, not the individual purchase history beneath it. Engineering note: a position table is typically a derived, business date keyed snapshot computed from the transaction ledger and lots underneath it, not itself the source of truth, see Holding vs. Position below.

Holding vs. Position Snapshot.

Two related but distinct tables that commonly coexist: a "position" (the current, live aggregate quantity per security per account) and a "holding snapshot" (an immutable, dated record of what the position was as of a specific historical business date, used for reporting and reconciliation). Engineering note: you need both, a mutable current state table for live operations, and an append only, business date keyed snapshot table so that "what did this account hold on March 31" can always be answered exactly, even after later corrections.

Specific Identification (Spec ID).

A lot relief method in which the client or advisor explicitly designates which lot(s) are being sold at the time of the trade, typically to manage the resulting gain or loss. Engineering note: Spec ID requires the trade instruction itself to carry a lot reference (or set of them with quantities), which then flows into the settlement and tax lot closing process, it's the one relief method that can't be computed after the fact from quantity alone.

Tax Lot.

A record of a specific acquisition of shares, quantity, acquisition date, and cost basis, that sits beneath the position as the actual unit tracked for tax purposes. A single position is typically made up of multiple lots acquired at different times and prices. Engineering note: lots should be append only with full provenance, which transaction created the lot, and which corporate action or wash sale adjustment modified it, so that a lot's current state is always explainable by walking its history, never a value edited in place.

Unknown/Uncovered Basis.

The explicit state recorded when a security's cost basis cannot be determined (commonly for non covered securities transferred in from elsewhere without basis information). Engineering note: this must be a distinct, nullable but flagged state in the schema, never coerced to zero, because a system that defaults unknown basis to zero silently manufactures phantom capital gains.

Wash Sale.

An IRS rule disallowing a tax loss when a security is sold at a loss and a "substantially identical" security is repurchased within 30 days before or after the sale; the disallowed loss is added to the cost basis of the replacement shares rather than lost. Verified nuance: brokers are only required to track and adjust wash sales within the same account and for identical CUSIPs, cross account tracking and "substantially identical but not identical" securities are the taxpayer's own responsibility, not the broker's system's. Engineering note: your wash sale detection logic should be explicitly scoped to same account, same CUSIP matches, implementing broader detection is technically defensible but goes beyond what the industry standard broker system actually guarantees, and claiming to do more than that without saying so is a support ticket generator.

Transactions & the trade lifecycle.

Allocation.

The process of dividing a single block trade execution across the multiple underlying accounts it was intended for, typically pro rata by pre specified target amounts. Engineering note: allocation is where a single execution record fans out into per account transaction rows, the rounding remainders from that fan out are themselves a small reconciliation problem, foreshadowing the same largest remainder logic used in fee billing (L08).

As Of Trade / Reversal and Re Post.

The pattern for correcting a previously posted transaction: never edit the original row in place; instead post a reversing entry and a corrected replacement entry, both timestamped with when the correction was made ("as of" the original effective date). Engineering note: this is the core discipline that makes an accounting ledger auditable, an UPDATE or DELETE on a posted transaction row should be treated as a code smell, not a normal operation.

Bitemporal Transaction.

A transaction record carrying two independent time dimensions: the effective date (the business date the transaction pertains to) and the entry timestamp (when it was actually recorded in the system, which may be later, e.g., a late arriving correction). Engineering note: bitemporality is what lets you recompute "what did we believe the numbers were as of March 31, as reported on April 2" versus "what do we now know the true numbers for March 31 were, after a later correction", both are legitimate, different questions, and a single timestamp column can't answer both.

Cancel/Correct.

The operational category covering trade cancellations and corrections, always implemented via the as of/reversal pattern above rather than mutating history. Engineering note: a cancel and correct workflow needs its own audit fields (who corrected it, when, and the stated reason) distinct from the original trade's fields.

Clearing.

The post trade process (performed by a clearing firm) of reconciling and confirming the details of a trade between counterparties before settlement occurs. Engineering note: clearing sits between execution and settlement in your lifecycle model, a trade can be "cleared" but not yet "settled," and your transaction status field should be able to represent that distinct state.

Confirmation (Confirm).

The formal notice sent to a client (or between broker dealers) documenting the details of an executed trade, security, quantity, price, trade date, settlement date. Engineering note: the confirm is often a generated, archived document distinct from the underlying transaction row, treat it as a document of record output of the trade lifecycle, not the trade's data source.

Execution / Fill.

The actual completion of an order (in whole or in part) at a specific price and quantity; a single order can produce multiple fills. Engineering note: if your firm handles order routing at all, fills are the raw events an allocation step later aggregates into account level transactions, don't conflate "order" and "fill" as the same entity.

Order.

An instruction to buy or sell a security, not yet executed. Engineering note: an order is pre transaction, it belongs to the trading/rebalancing subsystem, and should not appear in the position or transaction ledger until it produces a fill.

Settlement.

The point at which cash and securities actually change hands and legal ownership transfers, distinct from and later than trade date. Engineering note: settlement date is what actually moves the custodian's cash and position records, your batch and cash balance logic must know which basis (trade date or settlement date) a given number is reported on, because mixing the two inside one calculation is a classic source of intermittent, hard to reproduce bugs.

T+1.

The current US standard settlement cycle: settlement occurs one business day after trade date, for most broker dealer securities transactions. The SEC adopted this rule in February 2023 with a compliance date of May 28, 2024, shortening the prior T+2 standard. Do not assume or state a scheduled move to T+0, as of this guide, that is described in industry commentary only as a long term aspiration with no adopted rule or compliance date. Engineering note: every report, cash balance, and position calculation must declare whether it's stated on a trade date or settlement date basis, and T+1 makes the gap between the two shorter but does not make it disappear, a batch or report that silently assumes same day settlement will be wrong.

Trade Date.

The date a transaction is executed and agreed, as distinct from settlement date when ownership and cash actually transfer. Engineering note: trade date is usually what drives realized gain/loss recognition and order of operations logic, while settlement date drives cash availability, conflating the two in a single "transaction date" column is the most common trade lifecycle modeling mistake.

The trade lifecycle from instruction to settled position, trade date happens early, settlement date happens one business day later.

Portfolio accounting.

Accrual.

The recognition of income (interest, dividends) as it is earned, before it is actually received in cash, as opposed to cash basis accounting, which recognizes it only on receipt. Engineering note: accruals require a scheduled, dated liability posted ahead of the actual cash receipt, and the nightly batch needs an accrual step distinct from the eventual cash posting step, or income will be double counted or missed on the day it's actually paid.

Accrual Basis vs. Cash Basis Reporting.

Two conventions for when income appears in reporting: accrual basis recognizes it as earned; cash basis recognizes it only when received. Engineering note: a report or statement must declare which basis it uses, the same way a transaction must declare trade date vs. settlement date basis, mixing bases within one calculation produces numbers that don't reconcile to either convention.

Book Value.

The recorded cost basis value of a position, as opposed to its current market value; the difference between the two is unrealized gain or loss. Engineering note: book value tracks with cost basis and its own lot level adjustments, while market value is recomputed daily from the valuation subsystem, they are two independently maintained numbers that happen to be compared, not one derived from the other.

Idempotent Rerun.

The property that rerunning a batch process for a given business date produces the same result as the first run, with no duplicated postings or double counted accruals. Engineering note: every step in the nightly cycle needs to be safe to rerun, keyed by (account, business date, step) so a partial failure and retry doesn't double post income or duplicate a valuation.

Market Value.

The current worth of a position, computed as quantity times the latest available price (or a model price for illiquid/alternative assets). Engineering note: market value is only as trustworthy as the price behind it, every market value should be traceable to which price was used, from which source, as of when (see Price Source Hierarchy below).

NAV (Net Asset Value).

The per share value of a fund, computed as (total assets − total liabilities) ÷ shares outstanding; for mutual funds, calculated once per business day, typically after market close. Engineering note: NAV calculation is itself a small version of the whole portfolio accounting problem (assets, liabilities, valuation) scaled to a fund level, if your firm services funds as well as accounts, expect a parallel NAV batch alongside the account level valuation batch.

Nightly Cycle (Overnight Batch).

The ordered sequence of processing steps a portfolio accounting system runs each business day, typically: load (ingest custodian files), post (apply transactions), apply corporate actions, price (fetch and apply valuations), accrue (post income), value (compute market values and NAV), reconcile (compare against the custodian's independent view), and close (finalize the business date). Engineering note: reconciliation belongs in this sequence as a gate that can block the close, not as a report generated after the fact, see L10 and the Reconciliation entry below. The batch should be scoped per account, per business date, so a single account's failure doesn't halt the whole firm's close.

Price Source Hierarchy.

The configured, ordered list of price sources a valuation subsystem tries for a given security (e.g., primary exchange feed, then a secondary vendor, then a manually entered price), used when the preferred source is stale or missing. Engineering note: every valued position should record which price and which source was actually used, not just the resulting market value, an unexplained price is an unauditable one, and "stale price" and "missing price" are distinct states that both need explicit handling, not silent fallback to a prior day's number without flagging it as stale.

Reconciliation (as an accounting gate).

The daily comparison of the firm's internally derived books (built from transactions and corporate actions) against an independent source (the custodian's position file) to confirm they agree, with any disagreement (a "break") categorized and resolved rather than ignored. Engineering note: see the dedicated Reconciliation entry under Operations below, this is the single most important discipline in the whole guide, and it deserves to gate the nightly close rather than trail behind it as an after the fact audit.

Unrealized Gain/Loss.

The difference between a position's current market value and its book value (cost basis), representing a gain or loss that has not yet been realized through a sale. Engineering note: unrealized gain is recomputed every valuation cycle from two independently tracked numbers (market value and book value), it is a derived, not stored, quantity, and should never itself be treated as an authoritative source for a later calculation.

Performance & reporting.

Attribution.

The analysis of which decisions or factors (security selection, sector allocation, timing) contributed to a portfolio's performance relative to a benchmark, described here purely as a measurement and reporting mechanism, not as investment guidance. Engineering note: attribution calculations depend on having a stable, versioned benchmark and a stable, versioned set of portfolio holdings for the period, if either is recomputed differently later, attribution numbers must be reproducible from the same versioned inputs that produced the original report.

Benchmark.

A published index or reference return series (e.g., a market index) that a portfolio's performance is compared against, licensed from an index provider and updated on the provider's own schedule. Engineering note: benchmark data is externally licensed, effective dated reference data, structurally similar to a security's price history, store it with its own source and as of provenance, the same discipline as instrument pricing.

Client Statement.

The periodic (commonly quarterly) formal report sent to a client summarizing holdings, transactions, and performance for the period. Engineering note: the rendered statement, once generated, should be archived as an immutable document of record, regenerating "the same" statement later from live data and expecting it to match exactly is not safe unless every underlying number was itself versioned and immutable.

GIPS (Global Investment Performance Standards).

A voluntary, ethical framework for calculating and presenting investment performance, administered by the CFA Institute, intended to let prospective clients compare performance across firms on a like for like basis. The 2020 edition is the current standard referenced by CFA Institute materials, covering GIPS for Firms, GIPS for Asset Owners, and GIPS for Verifiers; compliance is voluntarily claimed by firms across roughly fifty markets (exact firm counts vary by source and should not be quoted precisely without checking a primary CFA Institute page). Engineering note: claiming GIPS compliance imposes real code and record keeping requirements, specific calculation methodologies, disclosure completeness, and multi year record retention, so if your firm claims it, performance calculation logic and its supporting records need to be built to survive an external verifier's audit, not just to look right on a screen.

IRR (Internal Rate of Return) / Money Weighted Return.

A performance measure that accounts for the timing and size of cash flows into and out of a portfolio, answering "what was the actual return experienced given when money moved," as opposed to time weighted return, which isolates the manager's decisions from client cash flow timing. Described here purely as measurement mechanics, never as a judgment on which number is "better." Engineering note: IRR calculation requires a complete, correctly signed cash flow history for the account, every contribution and withdrawal, not just position snapshots, so it depends on the transaction ledger, not the position table, being complete and correctly dated.

Performance Results Table (compute once pattern).

The architectural fix for "the same performance number must be identical on every screen": performance is computed once per business date into an immutable, versioned results table, and every surface (statement, portal, advisor dashboard) reads from that table rather than recomputing independently. Engineering note: this is the direct performance reporting analogue of the position/valuation snapshot pattern, compute once, store immutably, version it, and let every downstream consumer be a reader, never a re calculator.

TWR (Time Weighted Return).

A performance measure that removes the effect of the timing and size of external cash flows, isolating the return attributable to the investment decisions themselves over the period, the standard measure for evaluating a manager's own performance, as distinct from money weighted return (IRR), which reflects the client's actual experience. Described here purely as measurement mechanics. Engineering note: TWR requires sub period returns to be geometrically linked across every date a cash flow occurred, which means your performance calculation needs position and cash flow data at daily (or finer) granularity, not just period start and period end snapshots.

Fees & billing.

Advisory Fee Schedule.

The structure that determines how much a client is charged for advisory services, flat, tiered with breakpoints (different rates apply to different portions of assets), or blended (a single effective rate computed across tiers). Engineering note: the fee schedule that produced a historical invoice must be stored and versioned alongside the invoice itself, not just referenced by a current, mutable schedule, see Reproducible Invoice below.

Billed in Advance vs. in Arrears.

Whether a period's advisory fee is charged before the period begins (in advance, based on the prior period's ending value) or after it ends (in arrears, based on the period's own activity). Engineering note: billing basis changes which valuation date's numbers feed the fee calculation, and mixing conventions across accounts in the same household requires the billing engine to track the convention per account, not assume one globally.

Blended Rate.

The single effective fee rate produced by applying a tiered schedule's breakpoints across a total balance, as opposed to a marginal tier calculation where only the portion of assets in each tier is charged at that tier's rate. Which one applies is a term of the specific client agreement, not a system default. Engineering note: the client agreement, not a system default, decides marginal vs. blended, so this must be a stored, per agreement setting, checked at calculation time.

Fee Netting.

The process of subtracting advisory fees from a client's cash balance and routing the resulting amounts to the appropriate parties (the firm, the advisor's payout). Engineering note: fee netting is downstream of and dependent on effective dated advisor assignments (Rep of Record), an advisor change mid period means the payout split for that period may itself need to be prorated.

Householding / Fee Aggregation.

Combining multiple accounts' balances (via the Household grouping) to compute a single breakpoint eligible total, then allocating the resulting fee back down to the individual accounts proportionally. Engineering note: the pro rata allocation back to accounts must use an explicit rounding rule (see Largest Remainder Rounding below) so the individually billed amounts sum exactly to the household total, a rounding gap here is a reconciliation break, not a cosmetic issue.

Largest Remainder Rounding.

A defined rounding method for allocating a total (a fee, a corporate action payout) across multiple parts such that each part is rounded individually but the parts are guaranteed to sum exactly to the original total, by assigning the leftover cent(s) to the part(s) with the largest fractional remainder. Engineering note: without an explicit rule like this, naive per account rounding of a pro rata split will not sum to the household total, and that penny (or cent) discrepancy becomes an unexplained reconciliation break, pick and document the rule once, apply it everywhere money is split.

Mid Period Prorating.

Adjusting a fee calculation for an account that was opened, closed, or changed schedule partway through a billing period, so the charge reflects only the applicable portion of the period. Engineering note: prorating logic needs the account's exact effective dates within the period, which is another reason account and schedule effective dating can't be an afterthought.

Reproducible Invoice.

The requirement that a historical invoice, once generated, can be recomputed exactly from stored inputs, the fee schedule version in effect, the valuation basis used, the balances on the relevant dates, even months or years later. Engineering note: store the fee schedule version (not just a foreign key to a schedule that might later change) alongside every invoice, along with the specific valuation numbers used, so an eighteen month old invoice can be defended and reproduced exactly if a client or regulator asks.

Valuation Basis (Billing).

Whether a fee is computed on the account's period end balance or its average daily balance over the period. Average daily balance is more common in institutional agreements and directly couples the fee calculation's correctness to the nightly valuation cycle running correctly every single day of the period, not just on the period boundary. Engineering note: average daily balance billing means a single missed or wrong valuation day anywhere in the period corrupts the fee calculation for that whole period, this is one of the sharpest illustrations in the whole domain of why the nightly cycle's reconciliation gate matters.

Data, files & interchange.

Control Total.

A summary figure (record count, total dollar amount) included in a file's header or trailer record that the receiving system checks against the actual detail records processed, to detect truncation or corruption. Engineering note: parsing a fixed width or delimited feed should validate the control total before accepting any of the detail records, a file that fails its control total check should hard fail the whole load, not silently process the records it managed to parse.

Custodian Feed.

The set of files (position, transaction, cash, price, corporate action, demographic/cost basis) a custodian sends a firm, typically overnight via SFTP, forming the "heartbeat" of the daily processing cycle. Engineering note: the custodian feed is usually the independently derived view your internally built books of record are reconciled against every day, see L09 and the Reconciliation entry below.

DTC (Depository Trust Company).

A central securities depository that holds securities in electronic "street name" form and handles book entry transfer of ownership between its participant firms, removing the need to physically move paper certificates. Engineering note: DTC eligible securities settle via electronic book entry, which is the mechanism underlying most modern equity settlement, you generally don't need to model physical certificates unless your firm handles unusual legacy holdings.

Fixed Width File.

A file format in which each field occupies a fixed number of character positions rather than being delimited by a separator, common in legacy custodian and mainframe originated feeds; typically structured with header, detail, and trailer record types. Engineering note: defensive parsing of a fixed width file means validating field length and type per position and hard failing on a mismatch, never silently truncating or coercing a malformed field, because a coerced garbage value in a position or price field is a worse failure mode than a loud crash.

FIX (Financial Information eXchange).

The de facto global standard protocol for pre trade and trade communication, orders, executions, quotes, used broker to broker and broker to venue in real time and at high volume. Engineering note: FIX and SWIFT are complementary stages of one pipeline, not competitors, FIX covers the trading step, SWIFT covers what happens after the trade, in L09.

NSCC (National Securities Clearing Corporation).

A subsidiary of DTCC that provides clearing, settlement, and central counterparty services for most US equity, corporate bond, and municipal bond trades, netting trades across its members to reduce the number of individual movements required. Engineering note: netting means your settled trade data from the custodian may already reflect a netted position rather than every individual execution, useful context when a settlement number doesn't obviously match a specific trade you see elsewhere.

Quarantine (Ingestion).

The practice of routing a file or record that fails validation into a held, non processed state with an alert, rather than either rejecting it silently or forcing it through. Engineering note: ingestion should be idempotent and replayable (safe to reprocess a corrected file for the same business date) and alerted (a human is notified) whenever a file is quarantined, silent partial processing of a bad file is how small data errors become large reconciliation breaks days later.

SWIFT.

A messaging network and message standard body used for post trade processes, settlement instructions, cross border payments, custody and asset servicing messaging, and corporate action notifications, operating in a batch/store and forward paradigm rather than FIX's real time order routing. Engineering note: if your firm exchanges data with custodians or clearing firms internationally, SWIFT messages (historically ISO 15022, with an industry wide migration toward ISO 20022 in progress) are the likely format for settlement and corporate action notifications, distinct from the FIX messages used earlier in the trade lifecycle.

Regulation & compliance.

ADV (Form ADV).

The disclosure form RIAs file with the SEC or state regulators, consisting of Part 1 (structured firm data) and Part 2 (a narrative brochure disclosing fees, conflicts of interest, and business practices). Engineering note: Form ADV content (fee schedules, conflicts) should be consistent with what your billing engine actually charges, a mismatch between the disclosed fee schedule and the system's actual calculation is a compliance finding waiting to happen.

AML (Anti Money Laundering).

The set of obligations, under the Bank Secrecy Act framework, requiring financial institutions to monitor for and report suspicious activity that could indicate money laundering. Specific rule citations and dollar thresholds vary and should be checked against current regulatory guidance rather than assumed. Engineering note: AML monitoring typically needs transaction pattern analysis and reporting hooks distinct from the core accounting pipeline, a system boundary, not a bolt on field.

BSA (Bank Secrecy Act) Framework.

The underlying federal statutory framework beneath KYC and AML obligations for financial institutions, enforced with FINRA/SEC oversight and FinCEN rulemaking. Engineering note: described here only at a conceptual level, do not hardcode specific BSA thresholds or rule numbers into business logic from memory; treat them as configuration values that must be sourced from current compliance guidance.

Books and Records Obligations.

Recordkeeping requirements under the Exchange Act (for broker dealers) and the Advisers Act (for RIAs) governing what must be retained and for how long. Specific retention periods are not asserted in this guide and should be confirmed against current regulatory text rather than assumed. Engineering note: the practical implication for engineers is that historical records, trades, statements, communications, need durable, non destructive storage and a retrieval path that survives system migrations; treat "we can still produce this record" as a requirement that outlives any particular application's lifetime.

FINRA (Financial Industry Regulatory Authority).

The self regulatory organization (SRO), operating under SEC oversight, that writes and enforces conduct rules for broker dealers and their registered representatives. Engineering note: FINRA rule changes are a recurring source of new reporting or disclosure requirements on broker dealer platforms, treat compliance rule references in requirements documents as living regulatory dependencies, not one time features.

Fiduciary Duty.

The legal standard applying to RIAs under the Investment Advisers Act of 1940, requiring the firm to act in the client's best interest with duties of care and loyalty, the highest standard of client facing legal obligation in the industry. Engineering note: described here as a regulatory concept, not as guidance about what serves any client's interest, the engineering implication is that systems must be able to demonstrate the process behind a recommendation or action was followed, not just that an outcome occurred.

KYC (Know Your Customer).

The requirement for financial institutions to verify a client's identity and understand the nature of their financial activity, forming the foundation for AML monitoring. Engineering note: KYC data (identity verification, source of funds information) typically needs its own access controls and retention rules distinct from ordinary account data, given its sensitivity.

MNPI (Material Non Public Information).

Non public information about a company or security that could affect its price if disclosed, subject to information barrier ("Chinese wall") controls to prevent misuse. Engineering note: any system that could expose research, order flow, or advisor communications across a firm's internal barriers needs explicit access segmentation modeled around MNPI boundaries, this is an authorization design problem, not just a data classification label.

Reg BI (Regulation Best Interest).

An SEC rule for broker dealers, with a compliance date of June 30, 2020, remaining in force as of this guide, requiring broker dealers to act in a retail customer's best interest when recommending a securities transaction, investment strategy, or account type, a higher standard than the prior suitability standard. It continues to be an active FINRA examination priority. Engineering note: Reg BI implies systems supporting broker dealer recommendations need to capture and retain the basis for a recommendation (what information was considered, what alternatives existed) as part of the audit trail, not just the recommendation's outcome.

SEC (Securities and Exchange Commission).

The primary federal regulator of US securities markets, investment advisers (under the Investment Advisers Act of 1940), investment companies, and broker dealers (via oversight of FINRA). Engineering note: SEC rule changes (like the T+1 settlement shift) are the kind of external, scheduled regulatory event that can force a hard compliance date deadline onto a batch or settlement system, treat "which regulator's compliance date is this" as a standard requirements gathering question.

Operations & reconciliation.

Audit Trail.

The complete, retained record of what happened, when, and by what process or person, every posting, correction, election, and system action traceable after the fact. Engineering note: an audit trail is a design property, not a feature you add later, it requires append only history (never overwriting a posted record) and capturing who/what/when on every mutation from day one.

Break.

A detected discrepancy between two independently derived views of the same fact (most commonly, the internally computed books vs. the custodian's file) that must be categorized, investigated, and resolved with a documented cause before being closed. Engineering note: a break lifecycle needs its own workflow states (detected, categorized, assigned, investigating, resolved with cause, closed), a break that's merely "made to go away" without a recorded cause is a control failure waiting to recur.

Change Control.

The formal process governing how and when changes are deployed to a regulated production system, commonly including restrictions around sensitive periods like month end and quarter end when billing, statements, and performance calculations are running. Engineering note: expect release windows to be constrained by the business calendar (no deploys during month end close) as much as by any technical readiness criterion, this is worth confirming explicitly in your first weeks at a new firm.

Detectability over Availability.

A design priority, common in regulated financial systems, that favors a system loudly failing or refusing to proceed when it detects a problem over one that stays "available" by masking or guessing past the problem. Engineering note: "eventually consistent" is frequently the wrong default here, a cash balance or position that is briefly wrong but silently self corrects later is worse than one that is unavailable while flagged as under investigation, because a wrong number can be acted on before it corrects.

Information Barrier ("Chinese Wall").

An internal control separating groups within a firm (e.g., research from trading, or across accounts holding non public information) to prevent the misuse of material non public information. Engineering note: see MNPI above, this is the access control mechanism that enforces it in practice.

Masked Lower Environment.

A non production environment (dev, test, staging) in which real client data has been anonymized or replaced with synthetic equivalents, used so that development and testing don't expose real PII or account data. Engineering note: in a regulated shop, expect production data access to be tightly restricted, and expect to build and validate against masked or synthetic data as the norm, not the exception.

PII Discipline.

The set of practices controlling how personally identifiable information is stored, accessed, and transmitted, typically layered on top of ordinary application security. Engineering note: client tax IDs, account numbers, and identity verification data generally warrant stricter access logging and encryption at rest treatment than ordinary application data, treat PII fields as a distinct classification in your schema, not an implicit property of "being in the clients table."

Reconciliation.

The process of comparing two independently derived views of the same fact, most centrally, the firm's internally built books (from transactions and corporate actions) against the custodian's independently reported position file, using a defined match key and configured, audited tolerances, to confirm they agree or to surface a break where they don't. This is the defining technical discipline of the industry: everything else (the batch cycle, the position/transaction/valuation triangle, the audit trail) exists in service of being able to prove, every single day, that two systems that should agree do agree. Engineering note: reconciliation should be a gate, not a report, it belongs inside the nightly cycle, able to block a business date's close, with a documented break lifecycle (detect, categorize, assign, investigate, resolve with cause, close) rather than a downstream dashboard nobody's obligated to act on. See L10 for the full treatment.

Two independently derived views compared at a match key, agreement closes the day, disagreement opens a break.
