# Performance and Reporting: One Number, Every Screen

> The client statement, the advisor's dashboard, the compliance archive, and the CRM widget all show "your return." They'd better show the *same* return — and the only reliable way to guarantee that is to stop letting four systems calculate it four times.

**Tier:** Advanced
**Lesson handle:** model it correctly

## TL;DR

- **Time-weighted return (TWR)** measures how well the *manager* did, stripped of the effect of when the client added or withdrew cash. **Money-weighted return (IRR)** measures what the *client actually experienced*, cash flows and all. Neither is "the" return — they answer different questions, and this is measurement mechanics, not investment advice.
- A benchmark (an index like a bond or equity index) is not a number you compute — it's **licensed reference data** you receive, store, and apply as-of a date, just like a security price.
- **Attribution** decomposes a return into "what mix did we hold" (allocation) vs. "how did each holding do" (selection) — conceptually simple, computationally exacting, and entirely dependent on having correct daily positions and returns underneath it.
- **GIPS** is a *voluntary* CFA Institute framework. Nobody is forced to claim compliance — but once a firm claims it, GIPS imposes concrete, auditable obligations on your code: defined composites, specific calculation methodologies, mandatory disclosures, and records that must survive a third-party verifier.
- The client statement is the quarterly (often monthly) rendered document — the ground truth the client actually reads, and the thing regulators and clients alike will hold you to months or years later.
- The architectural fix for "the same number must be identical everywhere" is: **compute once per business date into an immutable, versioned results table**, and make every UI, PDF, and API a read-only consumer of that table. Never let two code paths compute the same return.

## Intuition

Imagine two friends invest in the same mutual fund on the same day. Friend A puts in $10,000 and leaves it alone for a year. Friend B also puts in $10,000, but three months in — right before the fund dips 20% — panics and adds another $10,000 "to average down," then rides the recovery.

At the end of the year, both friends' account statements show a personal return number, and those numbers will *differ*, even though they held the identical fund the identical days. Friend B's timing of extra cash relative to the market's dip changed their personal, dollar-weighted experience. Meanwhile, the fund itself — the manager's actual skill in picking stocks — performed exactly the same for both of them; it doesn't know or care whose money is whose.

That's the whole tension of this lesson in one story. There are two entirely legitimate, entirely different numbers:

1. **"How good was the manager?"** — answered by stripping out the effect of client cash flows entirely. This is **time-weighted return**.
2. **"How good was my experience?"** — answered by including exactly how much money was in the account and when. This is **money-weighted return**, almost always computed as an **IRR (internal rate of return)**.

A firm that reports only one of these to a client, or worse, silently swaps between them screen to screen, is going to have a client on the phone insisting "your website says I made 8% but my statement says 3%," and being *right* to be confused, because it might genuinely say both, correctly, for different reasons. Your job as the engineer is not to decide which number is "true" — both are true answers to different questions — your job is to make sure each surface labels which one it's showing, and every surface that claims to be the *same* one shows an identical figure to the last decimal place.

## What's actually happening

### Time-weighted return (TWR): the manager's report card

TWR answers "if a client had simply left their money in from day one with no additions or withdrawals, and reinvested everything, what compound growth rate would that be?" It does this by breaking the period into sub-periods bounded by every external cash flow (deposit or withdrawal), computing the return within each sub-period, and geometrically linking (chain-multiplying) those sub-period returns together.

Conceptually:

```
sub-period return = (ending value − net cash flow − beginning value) / beginning value
TWR (whole period) = [(1 + r1) × (1 + r2) × ... × (1 + rn)] − 1
```

Because each sub-period return is computed on the value that existed *before* a flow arrives, a big deposit right before a market dip does not drag down the manager's reported performance — it's mathematically walled off. This is precisely why GIPS-style composite reporting and most "how did this strategy perform" comparisons use TWR: it's the only fair way to compare one manager's skill against another's or against a benchmark, because none of them can control when clients move money.

The daily-valuation industry practice (built on the nightly cycle from the previous lesson) makes this tractable: if you already value every account every business day, you effectively have a sub-period boundary every single day, and true daily TWR-linking becomes a matter of geometric linking daily returns rather than hunting for cash-flow dates. Firms that don't value daily fall back on cruder approximations (like the Modified Dietz method, which weights cash flows by the fraction of the period they were invested) — a compromise that's fine to recognize by name if it comes up, but not something the guide needs to derive here.

### Money-weighted return (IRR): the client's report card

IRR answers "given every dollar I actually put in, every dollar I actually took out, and what it's worth today, what single constant rate of return makes all of that consistent?" It is the same IRR concept used to evaluate a loan or a project: find the discount rate `r` such that the net present value of all cash flows equals zero.

```
0 = CF0/(1+r)^0 + CF1/(1+r)^t1 + CF2/(1+r)^t2 + ... + CFn/(1+r)^tn
```

where `CF0` is the ending value (or beginning, sign-flipped depending on convention), and each subsequent `CFi` is an actual deposit or withdrawal at time `ti`. This is exactly the number that answers "was my personal financial decision-making, including *when* I added or pulled money, a good one" — which is why it shows up on client-facing statements as "your personal rate of return," separate from any fund or composite performance number.

**Neither number is advice. Both are pure arithmetic outputs of a well-defined calculation given a set of dated cash flows and valuations** — stated here strictly as measurement mechanics, because it is easy for a report to *read* as a recommendation ("your return was low, you should have invested differently") when in fact it is simply describing what happened.

### Benchmarks: reference data, not homework

A benchmark — an index like a broad bond index or equity index — exists so a client or advisor can ask "was 6% good?" The answer requires something to compare against, and that something is licensed. Index providers compute and publish their own values; you do not recompute an index from constituent prices yourself. You receive an index level (and sometimes a total-return series that includes reinvested dividends) as a daily feed, keyed to a date, exactly the way you receive a security price.

**What this means for the schema:** an index is, structurally, almost identical to an instrument — it needs an identifier, an effective-dated price/level history, and a defined "as of" convention (a benchmark for June 30 published on July 1 still needs to know which business date it represents). A benchmark that has been rebased, discontinued, or replaced by a successor index needs the same historical cross-reference discipline as a corporate-action-adjusted security (see [L03](./L03-securities-and-identifiers.md)) — you cannot silently splice two index histories together without recording that a splice happened.

```
BenchmarkSeries
  benchmark_id        (FK -> Benchmark)
  as_of_date
  level                decimal
  is_total_return      bool     -- includes reinvested income, or price-only
  source_vendor
  received_at
```

A portfolio's "blended benchmark" (say, a weighted mix of a stock index and a bond index, matching a target allocation) is itself a derived series computed from two or more licensed inputs on a defined weighting schedule — which means it inherits an obligation to record the weights and the rebalancing schedule for the blend, or a client statement showing "you beat your benchmark" is unauditable six months later.

### Attribution: explaining the "why" behind the return

Once you can compute a portfolio's return and a benchmark's return, the natural next question is "why did we beat (or lag) it?" **Attribution** decomposes the difference into effects — commonly:

- **Allocation effect**: did we overweight or underweight a sector/asset class that itself did well or poorly, independent of what we picked within it?
- **Selection effect**: within a given sector/asset class, did the specific securities we picked beat or lag the sector's own benchmark segment?

This is presented here at a conceptual level deliberately — the math (Brinson-style attribution models and their variants) gets intricate fast, and the point for an engineer is narrower: **attribution is only as trustworthy as the position-level returns and sector/category classifications underneath it.** If your security master (L03) doesn't reliably classify every holding into the same sector taxonomy the benchmark uses, attribution numbers will not tie out, and no amount of correct arithmetic fixes a bad classification join.

**What this means for the schema:** attribution needs, at minimum, a security-to-sector mapping that is itself effective-dated (companies change sectors; index providers periodically reclassify), and a stored breakdown per period, per level (allocation/selection/interaction), that references exactly which benchmark version and which sector taxonomy vintage were used — because a re-run six months later with an updated sector map would silently produce a different attribution table for the same historical quarter otherwise.

### GIPS: what "voluntary" actually obligates you to build

The **Global Investment Performance Standards (GIPS)**, administered by the **CFA Institute**, are a voluntary ethical framework — no regulator requires a firm to claim compliance. But once a firm chooses to say "GIPS compliant" anywhere in a pitch book or on a website, that claim is not just marketing — it commits the firm (and by extension, your systems) to specific, auditable obligations. The current edition referenced as in effect is the **2020 GIPS Standards**, covering GIPS for Firms, GIPS for Asset Owners, and GIPS for Verifiers, and CFA Institute states the standards are claimed by firms across roughly fifty markets globally.

For an engineer, GIPS compliance translates into concrete build requirements, not vibes:

- **Composites**: a "composite" is a defined, documented grouping of actual, fee-paying discretionary portfolios that share a strategy (e.g., "all core fixed income accounts over $1M"). Composite membership rules must be written down, applied consistently, and *every account that meets the definition must be included* — you cannot cherry-pick which accounts go into a composite's track record. This is a data-modeling obligation: you need an explicit, effective-dated `CompositeMembership` concept, not an ad-hoc report filter decided at query time.
- **Calculation methodology**: GIPS specifies how returns must be calculated (time-weighted at the composite level, asset-weighted or equal-weighted aggregation of accounts into the composite, minimum valuation frequency) — meaning the calculation logic itself becomes a compliance artifact, not just a feature.
- **Required disclosures**: composite creation date, the specific benchmark used, the number of portfolios and total assets in the composite, dispersion measures across accounts within it, and more — each of these is a stored, reproducible number, not prose written once and forgotten.
- **Verification**: many GIPS-claiming firms engage an independent third-party verifier, which means your composite construction rules and calculation history must be able to survive an external audit years after the fact — the same "prove it happened" discipline that runs through this entire domain.

**The engineering takeaway:** whether or not a given firm claims GIPS, the discipline GIPS demands — a documented, auditable, non-cherry-picked, reproducible performance calculation — is simply good architecture. Treat "could a verifier reconstruct this number from stored inputs alone, without asking a human what they meant" as your internal bar even on non-GIPS work.

### The client statement and the quarterly cycle

For most retail and many institutional relationships, the **client statement** — typically produced monthly or quarterly — is the actual document of record the client reads, keeps, and (if a dispute ever arises) hands to a lawyer or regulator. It bundles a period's ending positions, transactions, income received, fees charged, and one or more performance figures (often both the account's TWR/IRR and a relevant benchmark), rendered as a formatted PDF (or increasingly, a rendered web view) and typically archived to a document vault.

**Why this matters architecturally**: a statement is a *snapshot in time*, generated at a defined point (end of quarter, plus some settle-out days to let month-end pricing and reconciliation finish) and then frozen. If the statement is regenerated live every time someone views it — recomputing return figures from current data — a late correction to a June transaction discovered in August will silently change what the March-quarter statement now shows, with no record that a change occurred. That is precisely the trap this lesson's core architecture fix exists to prevent.

## What this means for the schema

The single most important sentence in this lesson: **"the same number must be identical everywhere" is not a UI consistency problem, it's a data architecture problem, and it has exactly one correct fix.**

The wrong shape — the one that produces the "my dashboard says 8%, my statement says 6%" support ticket — is letting the CRM widget, the client portal, the PDF renderer, and the advisor's spreadsheet export each independently query positions and transactions and calculate a return on the fly. Four code paths, four rounding conventions, four chances to disagree, and zero record of *which* calculation produced the number a client is now disputing.

The right shape: compute performance **once per account, per business date**, write it into an **immutable, versioned results table**, and make every downstream surface a dumb reader of that table.

```
PerformanceResult
  result_id            PK
  account_id           FK
  business_date
  period_type          -- MTD, QTD, YTD, since-inception, trailing-12mo, custom
  return_type          -- TWR | IRR
  return_value         decimal(18,10)
  benchmark_id         FK (nullable)
  benchmark_return     decimal(18,10) (nullable)
  calc_engine_version   -- e.g. "perf-calc-v3.4.1"
  methodology_version  -- e.g. "GIPS-2020-composite-v2" or internal label
  input_snapshot_id     FK -> ValuationSnapshot / PositionSnapshot used
  computed_at           timestamp
  superseded_by         FK -> PerformanceResult (nullable, self-referential)
  is_current            bool
```

Key properties this table must have, each tied directly to a failure mode seen above:

- **Immutable rows.** A result, once written, is never edited in place. If June's transaction correction changes March's return, you write a *new* `PerformanceResult` row for the March period with a later `computed_at`, and mark the old row `superseded_by` the new one. The old row still exists — because the statement that already went out the door referenced it, and you must be able to show, on demand, exactly what number a client saw on a given date, even after a correction.
- **Versioned methodology.** `calc_engine_version` and `methodology_version` are not decoration — they are how you answer "why did this number change" and "was this GIPS-consistent at the time" months later, and they are exactly the kind of field a GIPS verifier or an internal auditor will ask for.
- **One writer.** Exactly one batch process (part of, or immediately downstream of, the nightly cycle from [L06](./L06-portfolio-accounting.md)) computes and writes these rows, per account, per business date, once reconciliation has closed. Every other system — client portal, CRM, advisor dashboard, statement renderer — reads from this table and *never* recomputes. This is the same "book of record" discipline from L01 applied to performance instead of positions.
- **Rendered statements are archived separately, as documents.** The statement itself (a generated PDF or equivalent) is not regenerated on demand from live data when someone clicks "view my Q2 statement" six months later — it is rendered once at period-close from the frozen `PerformanceResult` (and position/transaction) snapshot for that date, and the *rendered document itself* is archived, unchanged, in a document vault. The document and the underlying numbers are both frozen; "regenerate" and "restate" become an explicit new event, not an implicit side effect of a page reload.

```
StatementDocument
  document_id          PK
  account_id           FK
  period_end_date
  generated_at
  performance_result_ids   -- which PerformanceResult rows were rendered
  document_type         -- quarterly, monthly, ad hoc
  storage_uri           -- immutable blob/document vault reference
  is_restatement         bool
  supersedes_document_id  FK (nullable)
```

## The workflow (copy this)

When a requirements conversation turns to "the performance page" or "the statement," ask, in this order:

1. **"Which return — TWR or money-weighted/IRR — and is that labeled on the screen?"** If nobody can answer instantly, that's the first thing to fix, because it means two screens might already disagree without anyone noticing.
2. **"Where does this number come from — is it read from a stored results table, or computed live on this screen?"** If the answer is "computed live," ask what happens when two live-computing screens are queried a second apart during a nightly recalculation window.
3. **"What's the business date and period this return covers, and is that the *closed* business date from the nightly cycle, or today's still-open one?"** (Ties directly back to L06 — you cannot report a final performance number for a business date that hasn't reconciled and closed yet.)
4. **"Which benchmark, which version, and as of what date?"** — surfaces whether benchmark data is being pulled fresh each time (bad) or from a stored, dated series (good).
5. **"If a firm claims GIPS here, what's the composite definition, and can I see the membership rule as a stored, queryable thing rather than a spreadsheet someone maintains by hand?"**
6. **"When a correction hits a prior period, what actually happens to the old statement and the old return number — do we restate, and is the old version still retrievable?"**

## Produce the artifact

**A one-page decision table you'd actually pin above your desk** — the kind of artifact that turns "which return is this" from a 20-minute Slack thread into a lookup:

| Question being answered | Return type | Cash flows included? | Typical audience | Typical cadence |
|---|---|---|---|---|
| "How skilled is the manager/strategy?" | Time-weighted (TWR) | Excluded (walled off at each flow) | Composite/strategy comparisons, GIPS reporting | Daily-linked, reported monthly/quarterly |
| "What did I, personally, actually earn?" | Money-weighted (IRR) | Included, dated | Client statement, "your personal return" | Since-inception or period IRR |
| "Did we beat the market?" | TWR vs. benchmark TWR/total-return | Excluded on both sides | Advisor/composite reporting | Matches TWR cadence |
| "Why did we beat/lag the benchmark?" | Attribution (allocation + selection) | N/A — decomposition of the TWR gap | Advisor commentary, sophisticated clients | Typically quarterly |

Alongside it, sketch the **one-writer diagram** for the results table, because it's the artifact that will actually prevent the "two numbers" bug:

```mermaid
flowchart LR
    NC["Nightly cycle closes\nbusiness date (L06)"] --> PC["Performance calc engine\n(single writer)"]
    PC --> PR[("PerformanceResult\ntable — immutable, versioned")]
    PR --> PORTAL["Client portal"]
    PR --> CRM["Advisor CRM widget"]
    PR --> STMT["Statement renderer"]
    STMT --> DOC[("StatementDocument\narchive — frozen")]
    PR -.correction arrives.-> PC
```
*One engine writes performance once per closed business date; every surface reads the same immutable row, and statements freeze into an archived document.*

## Pitfalls

- **Computing return live on every screen.** The instant a second code path calculates the "same" return, you will eventually get two different numbers from rounding order, a stale price, or a slightly different period boundary — and you'll get the support ticket, not the root cause.
- **Confusing TWR and IRR and presenting one as if it answers both questions.** A client who added cash right before a rally will have an IRR that looks (correctly) fantastic, and a manager whose TWR looks merely average — reporting only the IRR and calling it "fund performance" overstates the manager's skill.
- **Treating a benchmark as something you compute from constituent data yourself** rather than licensed reference data you receive and store dated — leads to a benchmark return that silently drifts from what the index provider itself would report.
- **Splicing a discontinued or rebased index history without recording the splice** — six months later nobody can explain why the "5-year benchmark return" jumped on a date with no market event.
- **Regenerating a past statement from live data** instead of from the frozen inputs used at the time — a later correction silently rewrites history with no audit trail of what the client actually saw.
- **Building a "composite" as a live SQL filter** (`WHERE strategy = 'core fixed income'`) instead of an explicit, effective-dated membership table — this cannot survive a GIPS verifier asking "prove no account was excluded that should have been included," because a live filter has no memory of who was excluded and when.
- **Ignoring precision and rounding order.** A return computed by multiplying sub-period factors in a different order, or rounding intermediate values instead of only the final figure, can differ in the last decimal — which is a real reconciliation break, not a display quirk (see [../../floating-point/_index.md](../../floating-point/_index.md) and the decimal-precision theme running through L04/L06).

## Common misconception

> "The account's return is just (ending value − beginning value) / beginning value — why do we need two different formulas and a whole results table for that?"

That simple formula silently blends manager performance and client cash-flow timing into one number that answers *neither* question cleanly, and it breaks entirely the moment money moves in or out mid-period. TWR and IRR both exist specifically because that naive formula gives a wrong answer to both "how good was the manager" and "what did the client experience" as soon as a single deposit or withdrawal happens.

> "GIPS is just a marketing badge — it doesn't actually change what we build."

Claiming it means composite membership, calculation methodology, and disclosures all become things a third-party verifier can and will check against your stored data years later — it is a records and reproducibility obligation wearing a marketing badge, not the other way around.

## Check yourself

<details><summary>A client calls angry that the portal shows 9% but their PDF statement shows 4% for the same quarter. What are the two most likely legitimate (non-bug) explanations, and what's the one bug explanation you'd rule out first?</summary>

Legitimate: (1) the portal is showing TWR (manager/strategy performance, cash-flow-neutral) while the statement shows the client's personal money-weighted/IRR return, and the client had a large cash flow mid-quarter that makes these genuinely diverge; (2) the two figures cover different periods (e.g., one is QTD as of today's still-open business date, the other is the last *closed* quarter). Bug to rule out first: two different code paths computed "the same" return type over "the same" period and disagree — check whether both are reading the same row from a single results table.
</details>

<details><summary>Why can't you just recompute an index/benchmark return from its constituent securities' prices, which you already store?</summary>

The benchmark provider's published level/return is the licensed, authoritative reference value — it may include methodology details (rebalancing dates, weighting conventions, corporate action treatment) you don't have visibility into or aren't licensed to replicate, and recomputing it yourself would produce a number that silently diverges from what the client's benchmark line item is supposed to represent, with no way to explain the gap.
</details>

<details><summary>What's the concrete data-modeling difference between a composite built as a live SQL filter versus one built to survive a GIPS verifier?</summary>

A live filter re-evaluates "which accounts are in the core fixed-income composite" at query time based on current account attributes, with no memory of past membership. A GIPS-survivable composite has an explicit, effective-dated `CompositeMembership` table recording exactly which accounts were members on which dates, so a verifier can reconstruct, for any historical date, precisely which accounts should have been included — and confirm none were quietly dropped to flatter the track record.
</details>

<details><summary>Why does the architecture call for an immutable, versioned PerformanceResult table instead of just recalculating on read with caching?</summary>

Caching-on-read still has one underlying calculation, but nothing stops a cache invalidation, a code deploy, or a late correction from silently changing what "Q1's return" means after a statement referencing it has already gone to a client. An immutable, versioned table means the exact number shown on a given date is permanently retrievable, corrections produce new superseding rows rather than silent overwrites, and every consumer — cached or not — is provably reading the one calculation, not a snapshot of it that might drift.
</details>

<details><summary>A correction to a March transaction is discovered in August. What should NOT happen to the March client statement that already went out?</summary>

It should not be silently regenerated in place from live data so that the number the client already saw quietly changes with no trace. Instead, a new PerformanceResult (and, if warranted, a new StatementDocument marked as a restatement) should be created, referencing and superseding the original, while the original frozen document remains retrievable exactly as the client saw it.
</details>

## Terms used

- Time-weighted return (TWR) — see [../dictionary.md](../dictionary.md)
- Money-weighted return / IRR — see [../dictionary.md](../dictionary.md)
- Benchmark / index — see [../dictionary.md](../dictionary.md)
- Attribution (allocation / selection effect) — see [../dictionary.md](../dictionary.md)
- GIPS (Global Investment Performance Standards) — see [../dictionary.md](../dictionary.md)
- Composite — see [../dictionary.md](../dictionary.md)
- Business date — see [../dictionary.md](../dictionary.md)
- Statement of record — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L06-portfolio-accounting.md](./L06-portfolio-accounting.md) — the nightly cycle and business-date close that this lesson's calculations depend on being finished and reconciled first.
- [L08-fees-billing-revenue.md](./L08-fees-billing-revenue.md) — the other quarterly-cycle, precision-obsessed sibling: fee calculation shares the same "compute once, store the inputs, make it reproducible months later" discipline.
- [L10-engineering-judgment.md](./L10-engineering-judgment.md) — reconciliation as the core discipline and books-and-records obligations that make an immutable results table non-negotiable, not just tidy.
- [../../floating-point/_index.md](../../floating-point/_index.md) — decimal precision and rounding-order discipline behind "the same number must be identical everywhere."
- [../../reporting-and-analytics-backend/_index.md](../../reporting-and-analytics-backend/_index.md) — general patterns for compute-once, read-many reporting architectures beyond this domain.
- [../../data-modeling/_index.md](../../data-modeling/_index.md) — general treatment of effective-dated, versioned, immutable-history table design.
