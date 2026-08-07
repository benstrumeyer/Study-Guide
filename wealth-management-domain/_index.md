# Wealth Management for Engineers

This is a domain guide for an engineer with no finance background who has just joined (or is about to join) a wealth-management team — the kind of shop that runs portfolio accounting, custody feeds, billing, and client reporting for advisors and their clients. It is not investment advice, it recommends no securities or strategies, and it has nothing to say about markets. It exists to teach the nouns, the data shapes, and the operational rhythm well enough that you can read an unfamiliar codebase in this domain and know what it's protecting against.

The engineering thesis running through all ten lessons: everything of consequence in this domain traces back to **reconciliation** — two independently derived views of the truth (a custodian's file vs. your own ledger, a report vs. the accounting engine) compared, tolerance-checked, and either matched or turned into an investigated break. The **overnight cycle** is the batch spine that makes that possible: a strict, per-business-date, idempotent sequence of load → post → price → accrue → value → reconcile → close. And the **audit trail** — append-only, bitemporal, never overwritten — is what lets any number from any prior date be reproduced exactly, which is the actual meaning of "books and records" in a regulated shop.

## Start here

- [./dictionary.md](./dictionary.md) — the highest-value file here: a flat glossary of every term you'll hit in your first month (CUSIP, NAV, T+1, GIPS, wash sale, householding...) with plain definitions, so you can look a term up in five seconds instead of hunting through lessons.
- [./rubric.md](./rubric.md) — how to self-check whether you actually understand a concept, not just recognize the term.
- [./concepts.md](./concepts.md) — the small set of load-bearing ideas (reconciliation, bitemporal data, business date as unit of work) restated at a glance.
- [./high-level-lesson.md](./high-level-lesson.md) — the one-page version of the whole guide, for a skim before a meeting.
- [./tools.md](./tools.md) — the vendor and system categories you'll hear named in standups.
- [./debug.md](./debug.md) — how to triage the recurring failure classes (trade-date/settlement-date mixups, stale prices, reconciliation breaks) when something looks wrong.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [L01 — The Industry Map](./lessons/L01-industry-map.md) | Beginner | Name the players (RIA, broker-dealer, custodian, trust bank, TAMP) and know which system is the book of record for positions at any new firm. |
| [L02 — Clients, Accounts, and Ownership](./lessons/L02-clients-accounts-ownership.md) | Novice | Model households, accounts, registrations, and ownership roles without the "one client, one account" trap. |
| [L03 — Securities and Identifiers](./lessons/L03-securities-and-identifiers.md) | Novice | Distinguish CUSIP/ISIN/SEDOL/FIGI/ticker and design an effective-dated instrument cross-reference instead of picking a favorite identifier. |
| [L04 — Positions, Lots, and Cost Basis](./lessons/L04-positions-lots-cost-basis.md) | Intermediate | Explain tax lots, relief methods, covered/non-covered basis, and why lots must be append-only with full provenance. |
| [L05 — The Trade Lifecycle](./lessons/L05-trade-lifecycle-settlement.md) | Intermediate | Trace order → execution → allocation → settlement, keep trade date and settlement date straight, and correct trades via reversal, never overwrite. |
| [L06 — Portfolio Accounting](./lessons/L06-portfolio-accounting.md) | Advanced | Walk the nightly cycle end to end and explain why reconciliation is a gate, not a report. |
| [L07 — Performance and Reporting](./lessons/L07-performance-and-reporting.md) | Advanced | Explain time-weighted vs. money-weighted return, and design a compute-once results table so every screen agrees. |
| [L08 — Fees, Billing, and Revenue](./lessons/L08-fees-billing-revenue.md) | Advanced | Implement tiered/blended fee schedules, pro-rata householding with largest-remainder rounding, and reproducible historical invoices. |
| [L09 — Data Flows, Files, and the Vendor Landscape](./lessons/L09-data-flows-and-vendors.md) | Expert | Parse fixed-width custodian files defensively and place FIX and SWIFT correctly in the pre-trade/post-trade pipeline. |
| [L10 — Engineering Judgment in a Regulated Shop](./lessons/L10-engineering-judgment.md) | Master | Design a full reconciliation and break-lifecycle process and reason about regulatory obligations (Reg BI, Advisers Act, KYC/AML) at a conceptual level. |

## Companion guides

- [../data-modeling/_index.md](../data-modeling/_index.md) — the party/account/role and bitemporal patterns here are specific applications of general data-modeling technique.
- [../sql-server/_index.md](../sql-server/_index.md) — many portfolio accounting engines are built on SQL Server; useful for the storage layer under L04 and L06.
- [relational-databases](../relational-databases/_index.md) — normalization and temporal-table fundamentals behind the account/party/lot models.
- [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) — the overnight custodian-file ingestion in L09 is a batch ETL pipeline in miniature.
- [../reporting-and-analytics-backend/_index.md](../reporting-and-analytics-backend/_index.md) — the "compute once, read everywhere" results-table pattern in L07 is a general reporting-backend discipline.
- [../billing-and-subscriptions/_index.md](../billing-and-subscriptions/_index.md) — advisory fee billing in L08 shares proration, rounding, and invoice-reproducibility concerns with subscription billing.
- [../floating-point/_index.md](../floating-point/_index.md) — why decimal, not float, is non-negotiable for cost basis, NAV, and fees throughout this domain.
- [../time-clocks-timezones/_index.md](../time-clocks-timezones/_index.md) — trade date vs. settlement date vs. business date in L05 and L06 is this guide's version of the clocks-and-timezones problem.
- [../background-jobs/_index.md](../background-jobs/_index.md) — the nightly cycle in L06 is a scheduled, idempotent, per-key batch job at heart.
- [../privacy-compliance-law/_index.md](../privacy-compliance-law/_index.md) — PII discipline, information barriers, and books-and-records obligations touched on in L10.
