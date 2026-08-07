# Non-Production Data — The Hardest Habit to Fix

> A production copy in staging is the most normalised bad practice in the industry — the same records, behind a fraction of the promised controls, and nobody thinks of it as a decision anymore.

**Tier:** Advanced
**Lesson handle:** Prove, with a query, whether a lower environment holds real personal data.

## TL;DR

Staging, QA, and dev environments are where custody discipline goes to die, because nobody experiences them as production. They carry weaker auth, broader developer access, looser network exposure, less monitoring, and longer-lived snapshots — while frequently holding the exact same rows as the system they're supposed to be a safe rehearsal space for. GDPR treats this as a minimisation and privacy-by-design failure, not a grey area. The fix is not "be more careful with the staging refresh" — it's a technique set with correct selection criteria: masking, tokenisation, synthetic data, and subsetting, applied deliberately and documented, never assumed. Two corrections matter in 2026: masking alone is no longer treated as sufficient without subsetting and a stated justification, and "shadow data" — real identifiers leaking into logs, analytics, backups, and non-prod copies outside the environments anyone actually scoped — is an active, ongoing gap that a once-a-year review does not close.

## Intuition

Nobody sits down and decides "let's put real patient records in an environment with weaker access controls, no audit trail anyone reads, and a laptop-friendly export button." It happens by accretion. Someone needed to reproduce a bug that only showed up "with real data." Someone needed realistic volume to test a report. Someone ran a database restore from a production backup because it was the fastest way to get staging looking right, and nobody circled back to ask what that restore actually contained. Each step was locally reasonable. The aggregate is a full copy of your production custody obligations, sitting in an environment nobody built to honor them.

The tell is in how differently people *treat* the two environments while holding *the same data* in both. Production gets scoped credentials, an audit log someone occasionally reads, network restrictions, encryption at rest that was actually verified. Staging gets a shared login three people know from memory, a database port open to the office network "for convenience," a snapshot from eight months ago nobody's rotated, and a CSV export feature nobody thought to lock down because "it's just staging." The environment changed. The sensitivity of what's inside it didn't.

This lesson is about closing that gap — not by making staging as locked-down as production (that usually isn't the actual goal, and it defeats the purpose of a lower environment being cheap to work in), but by making sure staging simply doesn't hold the thing that needs that level of protection in the first place.

## What's actually happening

Three properties compound to make non-prod data the highest-probability place a real breach originates from, even though it's rarely where anyone is looking.

**Weaker everything, same payload.** Lower environments are deliberately built to be easy to reset, easy to access, and cheap to run — that's the whole point of having them. Weaker auth (often a single shared credential), broader developer access (the entire team, sometimes contractors, sometimes an external QA vendor), looser network exposure (no VPN requirement, permissive security groups), less monitoring (nobody's alerting on a SELECT against staging), and longer-lived snapshots (a restore from six months ago that nobody scheduled to expire). None of that is a mistake in isolation — it's what makes a dev environment usable. It becomes a liability only when the data inside carries production-grade sensitivity and nobody adjusted for it.

**Nobody is watching.** Production access typically has some review process attached, even if imperfect — an access request, an expiring grant, a manager who signs off. Staging access accretes silently. A contractor who left eighteen months ago may still have a login. An analyst added "just to look at one thing" never gets removed. The audit log — if one exists — sits unread, because nobody assigned ownership of reading it. This is the specific failure Spain's data protection authority (the AEPD) has published guidance on: breaches that trace back not to the production system with all its controls, but to the pre-production copy that quietly held the same data with none of them.

**The legal framing is explicit, not implicit.** GDPR Article 5 states data minimisation as a first principle — you process only what's necessary for the purpose. Article 25 requires data protection *by design and by default*, meaning the default configuration of a system (including its non-prod copies) should already minimise exposure, not rely on someone remembering to lock it down after the fact. Put together, these two articles are usually read as: **test environments must not contain unmasked personal data from real users.** If you have a real operational reason to use real data in a lower environment, the expectation is that you mask or pseudonymise it, subset it down to what you actually need, and write down *why* — not that you get a pass because it's "only staging."

## The principle, stated precisely

**A lower environment earns the right to hold data shaped like production only if it holds data that isn't actually anyone's — masked, tokenised, synthetic, or a justified, documented, minimised subset of the real thing.**

What this rules out:

- Restoring a raw production backup into staging "to save time," with no masking step in between.
- Treating "we masked the obvious columns" (name, email) as done, while account numbers, free-text notes, or derived fields still carry real information.
- Letting a masking step lapse after the first setup — a refresh script that copies production and forgets to re-run the mask.
- Copying the full production volume into a lower environment when a representative subset would answer the same testing question.
- Assuming a "non-prod" label on an environment changes what obligations apply to the data inside it. The obligation follows the data, not the environment name.

## The workflow (copy this)

1. **State the actual need.** What is this lower environment for — reproducing a bug, load-testing a query, training a model, letting QA click through a flow? The need determines how much fidelity you actually require, which determines how aggressively you can strip real information without breaking the exercise.
2. **Default to synthetic or masked, not real.** Ask "can this be done with fake data?" before asking "how do we protect the real data?" Most functional and UI testing needs realistic shape, not real content.
3. **If real-shaped data is required, subset first.** Reduce volume before you touch sensitivity — a thousand representative rows test a join as well as ten million do, and every row you don't copy is a row you never have to protect, mask, or account for later.
4. **Mask or pseudonymise what remains, deliberately, per column.** Not "mask the columns that look sensitive" — enumerate every column that identifies a person or could combine with others to do so, and apply a documented technique to each one.
5. **Document the justification.** If any real (even masked) data is used, write down why synthetic data wasn't sufficient, what was masked and how, and who approved the exception. This is the artifact a regulator or an internal audit will ask for.
6. **Set an expiry on the copy.** A staging refresh is not a one-time event — schedule when this copy gets rotated, and don't let a working masking pipeline quietly become "the pipeline we ran once in 2024."
7. **Scan the result before calling it done.** Run a sensitivity scan against the lower environment as a release gate, not a one-time audit — see below.

```mermaid
flowchart TD
    A["Production data"] --> B{"Is real-shaped data actually needed?"}
    B -- "No" --> C["Generate synthetic data"]
    B -- "Yes" --> D["Subset: reduce volume to what's needed"]
    D --> E["Mask / pseudonymise every identifying column"]
    E --> F["Document: what, why, who approved"]
    C --> G["Non-production environment"]
    F --> G
    G --> H["Scheduled scan for unmasked sensitive patterns"]
    H -- "clean" --> I["Environment stays in use"]
    H -- "hit found" --> J["Treat as incident: contain, mask, re-scan"]
```
*The path real data has to earn before it's allowed into a lower environment — and the recurring check that keeps it honest.*

## Choosing the right technique

Four techniques exist, and picking the wrong one for the job is its own failure mode.

**Masking / obfuscation** — irreversible substitution of realistic-looking fake values for real ones (a fake name that still looks like a name, an account number that still passes a format check). This is the right default for non-production data, precisely *because* it's irreversible — you're not supposed to be able to get the real value back from a staging database, and if you could, it wasn't really masked.

**Tokenisation** — replacing an identifier with a token that maps back to the real value via a vault, under access control. This is reversible by design, which makes it wrong for most non-prod use (if staging can de-tokenise, staging holds the real data in every way that matters) but correct for the specific case of payment card numbers, where PCI DSS treats tokenisation as the standard scope-reduction mechanism: a system that only ever touches the token, with no path to the vault and no ability to affect the cardholder data environment, can be considered out of PCI scope entirely.

**Synthetic data generation** — building a statistically representative dataset that was never derived from any real person's row. This is the right choice when even masked real data carries too much risk to move at all — the emerging default for feeding data into AI/ML training pipelines, where you often need volume and statistical shape but have no legitimate reason to touch a real identity.

**Subsetting** — reducing the *volume* of data copied, independent of masking. This is the step teams skip, because it doesn't feel like a security control — it feels like a storage optimisation. Treat it as a control anyway: every row you don't copy into a lower environment is a row that can never leak from that environment, be forgotten in a stale snapshot, or show up in someone's screen share eighteen months from now.

Real commercial tooling exists in this space as evidence the category is mature, not as an endorsement of any vendor's specific claims: Tonic.ai and Synthesized focus on masking and synthetic generation for dev/test/ML pipelines; DATPROF and Broadcom's Test Data Manager combine masking, synthetic data, subsetting, and provisioning workflows. Don't take a vendor's marketing copy as a substitute for verifying what a chosen tool actually does to your specific columns.

## How you prove you held it

A principle nobody can check is decoration. Here's what "we don't have real personal data unmasked in a lower environment" looks like as something you can actually verify, rather than something you hope is true.

**Query the environment directly for shapes that look like real PII.** Don't ask the team "did we mask it" — ask the database.

```sql
-- Postgres: does staging contain values that look like real emails,
-- where a masked email should follow a synthetic pattern instead?
SELECT COUNT(*) AS suspect_rows
FROM customers
WHERE email ~ '^[a-zA-Z0-9._%+-]+@(gmail|yahoo|outlook|hotmail)\.com$'
  AND email !~ '^synthetic_';
-- A non-zero count on a masked/synthetic environment is a finding, not a footnote.
```

```sql
-- Check whether a column that should be tokenised for PCI scope
-- still contains values matching a real PAN shape (basic Luhn-length check,
-- not a substitute for a proper PAN detector, but enough to flag a review)
SELECT COUNT(*) AS suspect_pans
FROM payment_records
WHERE LENGTH(REGEXP_REPLACE(card_number, '[^0-9]', '', 'g')) BETWEEN 13 AND 19
  AND card_number !~ '^tok_';
```

**Run a sensitivity scan as a scheduled job, not a one-off audit.** Point a pattern scanner (custom regex sweep, or a vendor tool if you have one) at every table in the lower environment and fail the build, or page someone, if it finds a hit. This is the direct answer to shadow data: the problem isn't that nobody ever checked, it's that nobody checks *continuously*, so a re-introduced leak between the annual review dates goes unnoticed for months.

**Diff the masking config against the schema.** When a new column gets added to a production table, the masking pipeline needs to be told about it explicitly — otherwise a refresh silently copies the new column unmasked. A checkable artifact: a script that compares the live schema's column list against the masking config's column list and fails if there's a column in one and not the other.

**Keep the documented justification as a real file, not a Slack message.** For any lower environment holding real (even masked) data, there should be a short document: what's masked, what technique, who approved using real data instead of synthetic, and when this copy is due for refresh or deletion. If you can't produce this document on request, you don't actually have a masking policy — you have a masking habit that happened once.

## Produce the artifact

Take one lower environment you have access to right now — staging, QA, a local dev database seeded from a production dump — and run this:

1. List every table that could plausibly hold personal data (names, emails, account identifiers, health or financial fields).
2. For each, run a targeted query similar to the ones above, tuned to what that table actually stores, checking for values that look like real (not masked/synthetic) data.
3. Record the result: table, column, suspect row count, and — if the count is non-zero — whether that's a known, justified exception (documented) or an actual gap.
4. If it's a gap, don't quietly fix it and move on. Report it the way any other custody finding gets reported (see the next lesson on exceeding your custody) — because "I found unmasked PII in staging and fixed it myself" without telling anyone is exactly the kind of quiet remediation that principle argues against.

The deliverable is the query results and the finding, not a clean bill of health assumed in advance.

## Pitfalls

- **Masking the obvious columns and stopping.** Name and email are the columns everyone remembers. Free-text fields (support notes, clinical notes, memo lines), foreign-key-joined data that re-identifies someone through combination, and derived/calculated fields (an age computed from a masked-but-still-real birthdate) are the ones that get missed.
- **A masking pipeline that isn't re-run on every refresh.** It gets built once, works, and then someone changes the refresh script to "just restore the latest backup" for speed, quietly dropping the mask step. Treat the masking step as part of the refresh, not an optional extra stage.
- **Confusing "masked" with "anonymised" for compliance purposes.** They are not the same claim, and the difference is legally load-bearing — see the note below.
- **Treating a single annual scope review as sufficient.** Shadow data — PII or PANs that drift into logs, analytics warehouses, backup archives, or non-prod copies outside your intentionally scoped systems — accumulates continuously. PCI DSS 4.0.1 requires ongoing scope validation (with requirements phasing in through 2025–2026), not a once-a-year checkbox; the same logic applies to GDPR minimisation even where no formal annual-review requirement exists.
- **Skipping subsetting because masking feels like "enough."** Current guidance treats masking without volume reduction as necessary but not sufficient — a smaller masked dataset is a smaller blast radius even if the mask itself is later found to be imperfect.
- **Letting synthetic data quietly get replaced by "just a small sample of the real thing" under deadline pressure**, because the synthetic generator didn't produce realistic-enough edge cases. If synthetic data isn't good enough, that's a signal to invest in a better generator or fall back to masked-and-subsetted real data through the proper process — not to grab a raw sample "just this once."

## Common misconception

> "We masked it, so it's anonymised — GDPR doesn't apply to this copy anymore."

This conflates two legally distinct states. **Pseudonymisation** (GDPR Art. 4(5)) — which is what most masking and all tokenisation actually is — replaces identifiers with something that *can*, in principle, be reversed or re-linked given additional information (a mapping table, a vault, a masking seed). Pseudonymised data **remains personal data**, fully in scope for GDPR. Only **true anonymisation** — irreversible, with no key or method that could plausibly re-link it to a person — takes data outside GDPR's scope entirely. Several EU supervisory authorities have taken enforcement action against organisations that labelled data "anonymised" when re-identification was still technically feasible. If your masking process could theoretically be reversed by someone with the right access or the right auxiliary dataset, call it pseudonymised and keep treating it as personal data — don't let the word "masked" do the legal work of "anonymised."

> "It's just staging, nobody's going to look."

The AEPD's published guidance on dev/pre-production breaches exists precisely because this assumption is common and wrong. Lower environments are frequently *more* exposed than production, not less — broader access, weaker monitoring, longer-lived copies — while holding data that carries the same obligations. The environment's informality is the risk, not a mitigant.

## Check yourself

<details>
<summary>1. Your team masks name and email before copying production data to staging, but leaves the clinical notes field untouched because "it's unstructured, hard to mask." What's the gap, and what would you do about it?</summary>

Unstructured free-text fields routinely contain names, dates, and identifying details even when structured columns are masked — a clinical note that says "patient reports symptoms began after her daughter's wedding on the 14th" re-identifies someone even with the name column scrubbed. The options are: exclude the field from non-prod copies entirely, replace it with synthetic placeholder text, or run it through a redaction/NLP-based scrubber and treat the result as unverified until spot-checked. "Hard to mask" is a reason to invest more, not a reason to skip it.
</details>

<details>
<summary>2. A colleague says "we tokenised the card numbers in the analytics warehouse, so that system is out of PCI scope." What's missing from that claim?</summary>

Tokenisation only removes a system from PCI scope if that system has no ability to de-tokenise (no access to the vault) and no ability to impact the cardholder data environment. If the analytics warehouse's service account can call the detokenisation API, or if the warehouse can influence the CDE in some way, it's still in scope regardless of the token substitution. Scope reduction is a property of access and capability, not just of what column format the data sits in.
</details>

<details>
<summary>3. Your masking pipeline was built two years ago and has run unattended since. What's the specific failure mode you should check for first?</summary>

Schema drift: new columns added to the production table since the pipeline was built are not in the masking config, so a refresh copies them straight through unmasked. Check by diffing the live schema's column list against the masking config's covered-column list — any column present in one and not the other is a live gap.
</details>

<details>
<summary>4. Someone argues synthetic data is always safer than masked real data, so you should never use masked real data in non-prod. When would masked-and-subsetted real data still be the right call?</summary>

When the testing need genuinely requires statistical properties, edge cases, or realistic messiness that a synthetic generator doesn't yet reproduce faithfully — a data-quality bug that only reveals itself against real-world irregularities, for instance. In that case, masked-and-subsetted real data used with a documented justification is the correct, defensible choice — the goal is minimising exposure while still solving the actual engineering problem, not dogmatically avoiding real data regardless of cost.
</details>

<details>
<summary>5. How would you check, right now, whether shadow data exists in your systems — PII or PANs sitting somewhere nobody scoped?</summary>

Scan beyond the systems everyone already thinks of as "holding the data": application logs (does a request log ever print a full request body containing PII?), analytics/BI tables built from joins against sensitive tables, backup archives of non-prod environments, and any CSV/export artifacts generated for one-off reports. A recurring pattern-matching scan across all of these — not just the primary production and staging databases — is what catches shadow data; a review scoped only to the "known" systems, by definition, misses it.
</details>

<details>
<summary>6. Your staging refresh restores from the latest production backup weekly, and masking runs as a separate step afterward. What's the failure window, and how would you close it?</summary>

Between the restore completing and the masking step finishing, staging briefly holds fully unmasked production data — and if the masking step fails silently (crashes, times out, errors on a new column) without blocking the environment from being marked "ready," staging can be left holding real data indefinitely while everyone believes it's masked. Close it by making masking a hard gate: the refresh pipeline should not mark the environment usable, and ideally should not open it to broader staging-level access, until the masking step has completed and been verified (e.g., the same sensitivity-scan query from this lesson, run as a post-step check) with a clean result.
</details>

## Terms used

Masking, tokenisation, pseudonymisation, anonymisation, subsetting, synthetic data, PII, PAN, PCI scope, shadow data — see the [dictionary](../dictionary.md) for precise definitions.

## Going deeper

- [`../secrets-management/_index.md`](../../secrets-management/_index.md) — this lesson covers non-prod *data*; the credentials that would grant access to it are covered there, and in this guide's own [Secret Custody](./L07-secret-custody.md) lesson.
- [`../../test-data-management/_index.md`](../../test-data-management/_index.md) — the operational discipline of building and maintaining test data pipelines; this lesson covers the custody obligation that discipline has to satisfy, not the tooling mechanics.
- [`../../environments/_index.md`](../../environments/_index.md) — how lower environments are structured and isolated generally; this lesson is specifically about what data should and shouldn't be allowed to live in them.
- [`../../privacy-compliance-law/_index.md`](../../privacy-compliance-law/_index.md) — the fuller legal treatment of GDPR Art. 5/25 and related regimes; this lesson only pulls the two hooks directly relevant to non-prod copies.
- [`../../data-privacy-pii-lifecycle/_index.md`](../../data-privacy-pii-lifecycle/_index.md) — what counts as PII and how it moves through its lifecycle broadly; this lesson assumes that grounding and focuses on one specific stage of exposure.
- Previous lesson: [Secret Custody](./L07-secret-custody.md) · Next lesson: [When It Goes Wrong](./L09-when-it-goes-wrong.md)

*This is engineering guidance, not legal advice. Consult qualified counsel for how these regimes apply to your specific systems and jurisdiction.*
