# L07 — PII-Safe Synthetic Data

## Intuition

L06 solved a shape problem: how do you generate a million rows that look and behave like production, with the right distributions and the right foreign keys pointing at the right things. This lesson solves a different problem that shows up the moment your "prod-shaped" data actually *is* prod data, or is derived from it: how do you get that realism into a laptop, a CI runner, or a staging environment without also shipping someone's home address, SSN, or diagnosis code along with it.

The naive move — "just copy prod down to staging" — is how most orgs get their PII-safe program at all. Somebody restores a prod snapshot into staging for a Friday-afternoon debugging session, staging has weaker access controls than prod, and now customer PII lives somewhere nobody was tracking it. This isn't hypothetical; it is one of the most common root causes cited in breach postmortems, and it's entirely self-inflicted — the attacker didn't need to breach prod, they only needed to breach the *copy*.

The fix isn't "never use real-shaped data." Real-shaped data is exactly what you need for load testing, bug repro, and demo environments that don't feel like a toy. The fix is a pipeline: take the real thing, strip or transform what identifies a person, and hand engineers something that behaves like prod but can't be traced back to Jane Doe. That pipeline has to make a real choice at every field — irreversibly destroy the value (anonymize), reversibly swap it for a token (pseudonymize), or partially obscure it (mask) — and it has to be honest with itself about the fact that none of these are bulletproof against a determined adversary with auxiliary data. That last part is the staff-level insight this lesson is really about: de-identification is a risk-reduction exercise, not a guarantee, and knowing when it stops being enough is as important as knowing how to do it.

## What's actually happening

**Three techniques, three different threat models.**

| Technique | What happens to the value | Reversible? | Threat it defends against |
|---|---|---|---|
| **Anonymization** | The identifying value is destroyed or generalized so it can never be mapped back to the individual | No | Someone with full DB access trying to re-identify a person |
| **Pseudonymization** | The identifying value is replaced with a token/surrogate; the mapping is kept separately, under stronger controls | Yes, with the mapping | Someone with the dataset but not the mapping (accidental exposure, engineer laptop, CI logs) |
| **Masking** | The value is partially obscured (last-4, redaction, format-preserving substitution) for *display* | Depends on method | Someone glancing at a screen or log who shouldn't see the full value |

These solve different problems and most real pipelines use all three on different columns of the same row. A `customers` table export might: anonymize `ssn` (hash-and-drop, unrecoverable), pseudonymize `customer_id` and `email` (swap for a stable fake token so joins still work across tables), and mask `phone` for a support-tooling UI (`(555) ***-1234`) while keeping the full value pseudonymized underneath.

**Why "just delete the PII columns" doesn't work.** Two reasons. First, you usually need the *shape* of the data to be realistic — a load test against a `users` table with every `email` set to `NULL` doesn't exercise your unique-index constraint, your email-validation regex, or your "duplicate email" error path. Second, and more subtly, PII isn't confined to obviously-named columns. A `notes` free-text field written by a support rep ("called Jane at her cell, confirmed DOB 4/12/1985") is PII. A `last_login_ip` is PII under GDPR. A combination of `zip_code + birth_date + gender` is famously enough to uniquely identify ~87% of the US population (Sweeney, 2000) even with no name attached at all. This is why a masking pipeline needs an explicit **PII inventory** — a column-by-column (and sometimes free-text-scanned) audit of *what counts as identifying*, not just a denylist of obvious fields like `ssn` and `email`.

**The re-identification problem.** Anonymization that looks safe in isolation can fail once combined with an adversary's side information. Classic named failure modes:

- **Linkage attack**: an "anonymized" dataset with `{zip, birthdate, gender}` intact gets joined against a public voter roll that has `{name, zip, birthdate, gender}` — the join re-identifies rows. This is the exact attack that re-identified Massachusetts Governor William Weld's health records from a "de-identified" state employee health dataset in 1997, and it's the canonical citation for why field-by-field anonymization isn't enough — you have to reason about *combinations*.
- **k-anonymity failure**: a dataset is said to be k-anonymous if every combination of quasi-identifiers (zip/age/gender-type fields) matches at least k rows. If your synthetic/anonymized dataset has a bucket of size 1 — "the only 61-year-old in zip 04240" — that row is functionally identified even with the name stripped.
- **Differencing / auxiliary-data attack**: an attacker who already knows one fact about a target (e.g., "I know my coworker's salary is somewhere in this aggregate") can use a released aggregate plus that one fact to back out other facts. This is why highly summarized data isn't automatically safe either.
- **Small-cell disclosure**: aggregated/rolled-up data (counts, averages) leaks identity when a bucket is small enough — "average tenure of Black female VPs at this 40-person company" is one person.

The staff-level habit this teaches: anonymization is not a column-level checkbox, it's a *dataset-level* risk assessment. You reason about what an attacker plausibly has access to (public records, LinkedIn, another leaked dataset) and whether your release, combined with that, narrows the population down to one person.

**Static masking vs. dynamic masking — two different points in the pipeline where this can happen.** Everything described so far is **static masking**: a batch ETL step that produces a new, physically separate, already-masked copy of the data, which is what you'd point a lower environment at. There's a second pattern, **dynamic masking**, where the underlying store still holds the real values and masking happens at query time based on who's asking — a support engineer querying prod through a role-restricted view sees `***-**-1234`, a DBA with elevated access sees the real value, and the masking logic lives in the database layer (Postgres row/column security, a proxy, or a vendor tool) rather than in an export job. Dynamic masking is the right tool when you need *one* copy of real data with *tiered* access (prod support tooling), not when you need a physically separate, safe-to-widely-distribute lower-environment dataset — for the latter, static masking is what actually gets the data out of the high-trust zone. Confusing the two is a common design mistake: teams build a dynamic-masking view over prod and believe they've solved the "give engineers a safe staging dataset" problem, when they've only solved "give support a safe read-only prod UI" — the real values are still one misconfigured role away from being visible, and the data never left the prod trust boundary at all.

**Compliance framing (not legal advice, but the vocabulary you need).** GDPR draws a real line between "pseudonymized data" (still personal data, still regulated, because the mapping exists) and "anonymized data" (no longer personal data, out of scope of the regulation — but the bar for calling something truly anonymized is high and courts/regulators have pushed back on lax claims). HIPAA gives you two accepted de-identification standards for health data: **Safe Harbor** (a specific list of 18 identifier categories that must be removed — names, geographic subdivisions smaller than a state, all dates more granular than year, etc.) and **Expert Determination** (a qualified statistician certifies the re-identification risk is "very small," using whatever method is appropriate — this is the one that actually engages with the k-anonymity/linkage problem instead of a fixed checklist). PCI-DSS has its own masking requirements specifically for cardholder data (PAN) — never store full track data, mask PAN on display to first 6 / last 4 max. You don't need to be a lawyer to build the pipeline, but you do need to know which regime governs your data so you know whether "delete these 18 things" is sufficient or whether you need an actual risk analysis. See `../privacy-compliance-law/_index.md` for the legal depth.

**Two different starting points get conflated under "synthetic data" — pick deliberately.** L06 covered generating data that never came from a real row at all (draw from a distribution, respect referential integrity, done). This lesson is mostly about the other case: taking a real prod extract and transforming it. They have different risk profiles and different costs, and a mature test-data program uses both depending on the need:

| Strategy | What it is | Realism | Residual PII risk | Cost |
|---|---|---|---|---|
| **De-identify real data** | Export real rows, run through the masking pipeline in this lesson | Very high — real distributions, real edge cases, real messiness | Nonzero — depends entirely on pipeline correctness and the re-identification analysis | Low to build, ongoing burden to keep the classification config current |
| **Fully synthetic, generated from aggregate statistics** | Never touch individual real rows; a generator is parameterized from published/approved aggregate stats (means, distributions, correlation structure) and produces rows that were never derived from any one person | High if the generator is good, but always somewhat "smoother" than reality — misses the genuinely weird edge cases real data has | Near zero, if the generator truly only saw aggregates, not raw rows | Higher upfront (building/tuning a good generator), near-zero ongoing compliance burden |
| **Fully synthetic, generated by a model trained on real rows** (GAN/LLM-based) | A model is trained directly on real PII-bearing data, then sampled to produce "new" rows | Highest realism of the synthetic options | Real — memorization risk (see Pitfalls); the model itself becomes a regulated artifact if it was trained on PII, even after the raw rows are deleted | Highest — needs its own privacy review, arguably needs differential-privacy training to be defensible |

The practical default: use de-identified real data for anything that needs prod's actual messiness (load testing, complex bug repro, demo environments where "feels real" matters commercially). Reach for aggregate-parameterized fully-synthetic generation (the L06 approach) for anything that doesn't need individual-row realism — most unit/integration test fixtures, most CI seed data. Avoid training a generative model directly on raw PII unless you've explicitly signed up for the privacy review that decision requires; it's the option most likely to produce a false sense of safety ("it's synthetic, so it's fine") while carrying real residual risk.

## The workflow

A masking pipeline that turns a prod extract into a safe lower-environment dataset, end to end:

**1. Inventory the data — classify every column.**
Before writing any code, produce a spreadsheet or config that classifies every column in every table you plan to export:

| Column | Classification | Action |
|---|---|---|
| `users.email` | Direct identifier | Pseudonymize (format-preserving fake email, stable per user) |
| `users.ssn` | Direct identifier, high sensitivity | Anonymize (drop entirely, or one-way hash with no salt reuse) |
| `users.zip_code` | Quasi-identifier | Generalize (truncate to first 3 digits, or region bucket) |
| `users.birth_date` | Quasi-identifier | Generalize (year only, or age band) |
| `users.support_notes` | Free text, unscanned PII risk | Run through a PII-scrubbing NER pass or exclude from export entirely |
| `users.created_at` | Not PII | Copy as-is |
| `orders.total_amount` | Not PII (usually) | Copy as-is |
| `orders.customer_id` | Foreign key to a direct identifier | Pseudonymize with the *same* token map as `users.id` so joins survive |

This is the artifact that actually matters most — a pipeline without an up-to-date inventory rots the moment someone adds a new column to `users` and forgets it's PII. Treat the inventory as code-reviewed, version-controlled config, not a wiki page nobody updates.

**2. Choose technique per column, not globally.** Don't reach for "hash everything" as a default — it silently breaks anything downstream that expected a valid-looking value (email format validators, phone number parsers, referential joins). The decision per column:

- Needs to be joinable across tables and stay internally consistent → **pseudonymize** with a deterministic token map (same input always maps to same output, keyed by a secret salt/pepper).
- Never needs to be reconstructed and isn't needed for shape → **anonymize** (drop, null, or one-way hash).
- Needed at low precision for realistic distributions but the exact value is dangerous → **generalize** (bucket age into 5-year bands, truncate zip to region, round income to nearest $10k).
- Needed in a UI for support/debugging but full value isn't → **mask at display time**, keep full pseudonymized value in storage.
- Needed to preserve the *aggregate* distribution of a column exactly, but not any individual's specific value → **shuffle/permute** the column's real values across rows (swap `salary` between row 4 and row 900) — the column-level statistics (mean, histogram) are untouched, but no row keeps its true value, which defeats simple row-level re-identification without the generalization loss of bucketing.

```mermaid
flowchart TD
    Q1{"Needs to stay joinable<br/>across tables?"}
    Q1 -->|Yes| A1["Pseudonymize<br/>(deterministic token map)"]
    Q1 -->|No| Q2{"Is the exact value ever<br/>needed downstream?"}
    Q2 -->|No| A2["Anonymize<br/>(drop or one-way hash)"]
    Q2 -->|"Only at low precision"| A3["Generalize<br/>(bucket, truncate, round)"]
    Q2 -->|"Only for display"| A4["Mask at display time"]
    Q2 -->|"Only in aggregate"| A5["Shuffle/permute across rows"]
```
*Per-column technique choice — a global "hash everything" default skips this decision and breaks downstream validation.*

A quick lookup table for the data types that show up in almost every schema:

| Data type | Typical technique | Why |
|---|---|---|
| Email | Pseudonymize (format-preserving) | Needs to stay a valid, joinable, unique-per-user email |
| Phone number | Pseudonymize (format-preserving) or mask | Format-preserving if code parses it; mask if only ever displayed |
| SSN / national ID | Anonymize (drop) | Almost never needed downstream at all; highest sensitivity |
| Credit card / PAN | Anonymize or tokenize via PCI-approved tokenization service | Never handle real PANs in lower environments, full stop |
| Name | Pseudonymize (swap for a fake-but-plausible name, stable per person) | Needed for UI realism; never needs to resolve back without the map |
| Street address | Anonymize or generalize to city/region | Full street address rarely needed for test purposes |
| Date of birth | Generalize (year, or age band) | Exact DOB is a strong quasi-identifier; year is usually enough |
| Salary / income | Generalize (round) or shuffle | Preserve distribution shape without exact-value linkage |
| IP address | Anonymize (drop last octet, or drop entirely) | Regulated as personal data under GDPR |
| Free text (notes, feedback) | Exclude or NER-scrub | Can't be reliably classified by column name alone |

**3. Build (or use) the transformation.** For structured PII, format-preserving fake generation keeps downstream validation happy:

```python
import hashlib
import hmac

PEPPER = get_secret("pii-pipeline-pepper")  # never checked into git

def pseudonymize_email(real_email: str) -> str:
    """Deterministic: same real email always maps to same fake email,
    so joins and 'find this user across environments' still work."""
    digest = hmac.new(PEPPER, real_email.lower().encode(), hashlib.sha256).hexdigest()
    return f"user_{digest[:12]}@example.test"

def generalize_zip(real_zip: str) -> str:
    return real_zip[:3] + "XX"   # 94107 -> 941XX

def generalize_birthdate(real_dob: date) -> int:
    return real_dob.year         # drop month/day entirely

def anonymize_ssn(real_ssn: str) -> None:
    return None                  # not needed downstream at all, just drop it
```

The key property: `pseudonymize_email` is a keyed HMAC, not a raw hash. A raw `sha256(email)` is trivially reversible for common emails via rainbow table / dictionary attack — you just hash every email in a leaked breach corpus and look for matches. Keying it with a secret pepper that's stored separately (secrets manager, not the pipeline repo) is what makes it pseudonymization rather than "anonymization that isn't."

**4. Handle free text separately — it's the leak most pipelines miss.** Structured columns are easy to enumerate; a `notes`, `description`, or `comments` field is where a support rep pastes a customer's phone number, or a `feedback` field where a user types their own address. Options in order of effort/accuracy:

- Exclude the column from lower-environment exports entirely (simplest, often the right call for genuinely free-form fields).
- Run a PII-detection/NER pass (regexes for phone/SSN/email patterns, or a library like Microsoft Presidio) and redact matches before export.
- Replace with lorem-ipsum-style synthetic text generated to match length/word-count distribution (loses realism but is fully safe).

**5. Validate referential integrity survived.** After pseudonymization, re-run the same referential-integrity checks from L06: every `orders.customer_id` still resolves to a `users.id` in the output set, because the token map was applied consistently. This is the step people skip and then spend a day debugging why staging has 40% orphaned orders.

**6. Run a re-identification risk pass, not just a "did we hash the obvious fields" check.** For the quasi-identifiers you kept (zip, age band, gender, employer), check the minimum bucket size in the *output* dataset — pick a k (5 is a common floor) and verify every combination of retained quasi-identifiers has at least k matching rows. If a bucket is smaller than k, generalize further (wider zip truncation, wider age band) until it clears the bar.

Worked example: say the output dataset retains `zip3`, `birth_year`, and `gender` on 50,000 rows.

```sql
SELECT zip3, birth_year, gender, COUNT(*) AS bucket_size
FROM deidentified_users
GROUP BY zip3, birth_year, gender
ORDER BY bucket_size ASC
LIMIT 10;
```

If the smallest bucket returned is `1` — one row with `zip3=041, birth_year=1965, gender=F` — that row is, for practical purposes, identified: an attacker who knows (or can guess) those three facts about a target has just found their exact record, income history, order history, everything else in the row included. The fix isn't to touch the *name* column, which is already gone — it's to widen `zip3` to a 2-digit region or `birth_year` to a 5-year band until every bucket clears the k floor. Re-run the query after each change; this is iterative, not a one-shot transform. This is the difference between "we removed names" and "we actually reduced re-identification risk," and it's the check most masking pipelines never implement because it requires thinking about the dataset as a whole, not column by column.

**7. Gate the pipeline in CI, not just run it manually once.** The inventory config and the transformation code should live in the repo and run as part of the environment-refresh job (see L09), so a new PII column added to the schema either gets auto-classified or fails the build until someone classifies it. An unclassified new column defaulting to "copy as-is" is the failure mode that causes real incidents.

## Produce the artifact

Two things, matched to the two failure modes this lesson exists to prevent (shipping PII, and mis-classifying what counts as PII):

**A. The masking pipeline** — a runnable script/config, e.g. `scripts/deidentify.py` plus `config/pii_classification.yaml`, that takes a prod extract and produces a lower-environment-safe extract. Minimum shape:

```yaml
# config/pii_classification.yaml
users:
  id:            { class: quasi_identifier, action: pseudonymize, group: user_token }
  email:         { class: direct_identifier, action: pseudonymize, group: user_token }
  ssn:           { class: direct_identifier, action: drop }
  zip_code:      { class: quasi_identifier, action: generalize, method: zip3 }
  birth_date:    { class: quasi_identifier, action: generalize, method: year_only }
  support_notes: { class: free_text, action: exclude }
  created_at:    { class: none, action: copy }

orders:
  id:            { class: none, action: copy }
  customer_id:   { class: direct_identifier, action: pseudonymize, group: user_token }
  total_amount:  { class: none, action: copy }
```

Driving script applies the `action` per column, uses the `group` field to make sure the same real value maps to the same fake token everywhere it appears (that's what keeps `users.id` and `orders.customer_id` joinable post-transform), and fails loudly if it encounters a column in the source schema that isn't listed in the config at all (the "new column defaults to safe" gate from step 7).

**B. The PII audit checklist** — a short, reusable document (e.g. `docs/pii-audit-checklist.md`) used every time a new table or a new environment-refresh is set up:

```markdown
# PII Audit Checklist — run before adding any table/column to a lower-env export

- [ ] Every column in the source table is listed in pii_classification.yaml
- [ ] Direct identifiers (name, email, phone, SSN, address, DOB, account numbers,
      device IDs, IP address) are pseudonymized or dropped — never copied as-is
- [ ] Quasi-identifiers (zip, age/DOB, gender, employer, job title) are generalized
      or included in the k-anonymity check below
- [ ] Free-text fields (notes, comments, descriptions, support tickets) are
      excluded or passed through a PII-scrubbing pass — not copied verbatim
- [ ] Foreign keys referencing a pseudonymized column use the same token group,
      and post-transform referential integrity has been verified
- [ ] k-anonymity check run on retained quasi-identifier combinations
      (minimum bucket size >= k, k = ___)
- [ ] Pepper/salt used for pseudonymization is stored in the secrets manager,
      not in the pipeline repo, and is rotated on a defined schedule
- [ ] Regulatory regime identified (GDPR / HIPAA Safe Harbor / HIPAA Expert
      Determination / PCI-DSS / none) and the corresponding required
      identifier list has been checked off explicitly
- [ ] Output dataset spot-checked by a human against 5-10 rows for anything
      that "reads like" a real person
- [ ] Pipeline runs in CI on every schema change, not just manually
```

Either artifact is acceptable as the deliverable for this lesson; together they cover both "how do we transform the data" and "how do we know we didn't miss a column."

## Pitfalls

- **Treating pseudonymization as anonymization.** If the mapping table exists anywhere — even in a "secure" secrets store — the data is still personal data under GDPR and still in scope for breach-notification obligations if the mapping leaks too. Don't tell compliance "we anonymized it" when what you built is reversible.
- **Unsalted or globally-reused hashing.** `sha256(email)` with no secret key is a lookup, not a protection — anyone with a common breach-corpus wordlist reverses it in seconds. Always HMAC with a secret pepper stored outside the pipeline repo.
- **Forgetting free-text fields.** Structured-column pipelines feel complete and aren't — `notes`, `description`, `feedback`, `error_message` columns routinely contain names, phone numbers, and addresses typed by a human, and a column-classification pass that only looks at column *names* will wave them through as "not PII" because the column itself is generically named.
- **Quasi-identifier blindness.** Believing you're safe because you stripped name/SSN/email while leaving zip+birthdate+gender intact. This combination re-identifies a large fraction of the population on its own — treat it as a first-class threat, not an edge case.
- **Small-population datasets.** A masking pipeline tuned for a 10-million-row consumer dataset does not transfer to a 200-employee B2B tool's internal analytics — in small populations, even a single retained quasi-identifier field can be enough to re-identify someone. k-anonymity checks matter more, not less, as the row count shrinks.
- **Prod-to-staging copies that skip the pipeline "just this once."** The Friday-afternoon-debugging scenario from the intro. If there's any manual bypass path for engineers to restore a raw prod snapshot into a lower environment, that bypass *is* your actual PII exposure surface, regardless of how good the pipeline is. Lock the bypass down (see L09 for environment-parity controls) rather than relying on discipline.
- **No process for schema drift.** A new column added to `users` next sprint isn't automatically covered by last quarter's classification config. Without a CI gate that fails on unclassified columns, the pipeline silently regresses to "copy as-is" for anything new — which is worse than no pipeline, because it creates false confidence.
- **Confusing masking with security.** Masking a PAN to `****-****-****-1234` in a UI is a display control, not encryption. If the full value sits unencrypted in the underlying store and access controls are weak, masking the display did nothing for the actual exposure risk. Masking protects against shoulder-surfing and log-scraping, not against a compromised database.
- **Synthetic-from-scratch data that accidentally reproduces a real person.** If a generative model (see L06 and Going Deeper below) was trained on real PII and generates synthetic rows, there's a nonzero chance it memorizes and regurgitates a real training example verbatim, especially for rare/outlier rows. This is a known failure mode of naive GAN/LLM-based synthetic data generation and is exactly why differential privacy exists — it bounds this risk mathematically instead of hoping the model generalizes rather than memorizes.
- **Logs and error traces bypassing the pipeline entirely.** The masking pipeline governs the dataset export, but a stack trace that includes a raw SQL query with a real customer's email in a `WHERE` clause, captured by an APM tool in a lower environment, leaked the exact same PII the pipeline was built to prevent. If lower environments run against masked data but still send full-fidelity logs/traces to a shared observability tool, verify that tool isn't itself becoming an unmasked PII store.
- **Assuming "internal only" lowers the bar.** Staging and demo environments often have looser access controls than prod on the theory that "only engineers can see it." Engineers, contractors, and demo audiences are still people the data subject didn't consent to be seen by, and internal exposure is still a reportable incident under most breach-notification rules if the data is identifiable. The masking bar doesn't move because the audience is internal.

## Terms used

- **Anonymization** — irreversibly transforming or removing data such that it can no longer be linked back to an individual, even by the org that holds it.
- **Pseudonymization** — replacing an identifier with a token/surrogate, where a separate, more tightly controlled mapping can reverse it. Still considered personal data under most privacy regimes.
- **Data masking** — obscuring part or all of a value for display or lower-trust use (e.g., `***-**-1234`), while the underlying full value may still exist elsewhere.
- **Direct identifier** — a field that alone identifies a specific person (name, SSN, email, phone).
- **Quasi-identifier** — a field that doesn't identify someone alone but narrows the population significantly in combination with others (zip, birthdate, gender, employer).
- **Re-identification / linkage attack** — reconstructing someone's identity from "de-identified" data by joining it against an auxiliary dataset that shares quasi-identifiers.
- **k-anonymity** — a dataset property where every combination of quasi-identifiers is shared by at least k records, so no individual is uniquely singled out.
- **Differential privacy** — a mathematical framework for releasing aggregate statistics (or generating synthetic data) with a provable, tunable bound on how much any single individual's presence in the dataset can affect the output — protects against re-identification even by an adversary with unbounded auxiliary data.
- **Safe Harbor (HIPAA)** — a fixed checklist of 18 identifier categories that must be removed for health data to be considered de-identified without further analysis.
- **Expert Determination (HIPAA)** — an alternative HIPAA de-identification path where a qualified statistician formally certifies the re-identification risk is very small, allowing more nuanced handling than the Safe Harbor list.
- **Format-preserving transformation** — replacing a value with a fake one that keeps the same shape/type (a fake email still looks like an email, a fake phone number still parses), so downstream validation and code paths behave normally.
- **PII inventory / classification** — the column-by-column (and free-text-aware) audit of what in a dataset counts as identifying, and what action (anonymize/pseudonymize/mask/generalize/copy) applies to each.
- **Static masking** — a batch process that produces a new, physically separate, already-masked copy of a dataset.
- **Dynamic masking** — masking applied at query time based on the requester's role, while the underlying store still holds the real values (e.g., a restricted DB view or proxy).
- **Shuffling / permutation** — reassigning real column values across rows so the column-level distribution is preserved exactly but no row retains its true original value.

## Going deeper

- **Sweeney, L. (2000), "Simple Demographics Often Identify People Uniquely"** — the paper establishing that zip+birthdate+gender uniquely identifies ~87% of the US population; the foundational citation for why quasi-identifier combinations matter more than any single field.
- **The Massachusetts Governor Weld re-identification (1997)** — Latanya Sweeney's classic linkage-attack demonstration against a "de-identified" state employee health dataset, joined against public voter rolls. Good concrete story to cite when explaining linkage attacks to a skeptical stakeholder.
- **NIST SP 800-188, "De-Identifying Government Datasets"** — a practical, vendor-neutral guide covering direct/quasi-identifier classification, k-anonymity, and risk-based de-identification decisions; more operational than the HIPAA/GDPR legal text.
- **Microsoft Presidio** — open-source PII detection and anonymization toolkit (NER-based), useful for the free-text scrubbing step in the pipeline above.
- **PostgreSQL Anonymizer extension** — an in-database static/dynamic masking extension for Postgres; a concrete look at how the static-vs-dynamic distinction above gets implemented at the database layer.
- **Tonic.ai / Delphix** — commercial test-data-management platforms built specifically around this lesson's problem (masking pipelines, referential-integrity-preserving pseudonymization, subsetting); worth a look before building a bespoke pipeline for a large multi-team org (ties into L10).
- **Google Cloud DLP API / AWS Macie** — managed PII-detection services that can scan structured and free-text data for identifier patterns at scale, an alternative to a self-hosted Presidio pass in step 4.
- **Differential privacy in practice** — Apple's and the US Census Bureau's public writeups of applying differential privacy at scale (Census used it for 2020 data releases) are the most accessible real-world case studies of the "aggregate/synthetic release with provable privacy bound" approach referenced in Pitfalls.
- **`../privacy-compliance-law/_index.md`** — the legal depth on GDPR personal-data scope, HIPAA de-identification standards, and PCI-DSS masking requirements referenced throughout this lesson.
- **`../secrets-management/_index.md`** — where the pseudonymization pepper/salt actually lives and how it should be rotated; this lesson assumes that infrastructure exists.
- **`./L06-synthetic-data-at-scale.md`** — the generation side of this pipeline: distribution fidelity and referential integrity for the rows this lesson then de-identifies.
- **`./L09-test-data-across-environments.md`** — where the "no manual bypass of the masking pipeline" control actually gets enforced as part of environment refresh cadence.
- **`./L10-test-data-as-organizational-platform.md`** — where PII classification config graduates from a per-project YAML file to an org-wide standard enforced across every team's data pipelines.
