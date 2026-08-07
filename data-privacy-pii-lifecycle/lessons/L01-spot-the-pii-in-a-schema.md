# L01 — Spot the PII in a Real Schema

## Intuition

Give two engineers the same `users` table. One sees columns: `id`, `email`, `dob`, `zip_code`, `last_login_ip`. The other sees a person: an address they can be found at, an age that narrows them out of a crowd, a location trail. The second engineer is doing the job of a privacy engineer, and it is a learnable skill, not a personality trait.

The trick is that PII does not announce itself with a column named `ssn`. Most of the damage in real breaches and real GDPR fines comes from fields nobody flagged: a `notes` free-text box, a `device_fingerprint`, an `items_purchased` array that quietly reveals someone is pregnant or HIV-positive because of what they bought. Direct identifiers are the easy 20%. Quasi-identifiers and inferred sensitive data are the hard 80%, and they're where every real incident lives.

This lesson is the "see it" skill that every other lesson in this guide depends on. You cannot map data flows (L02), scrub logs (L04), tokenize a field (L05), set a TTL (L06), or build an erasure cascade (L07) for PII you never identified in the first place. Classification is the foundation the whole lifecycle sits on.

The skill also scales differently by company stage, which is worth naming up front. At a five-person startup, this worksheet might live as a well-maintained spreadsheet an engineer updates by hand every quarter, and that's a reasonable, proportionate answer. At a scaled company with dozens of services and a data warehouse, the same worksheet has to become machine-readable metadata that drives automated enforcement — because no human can manually track sensitivity across hundreds of tables and keep it accurate. The classification *questions* in this lesson don't change with scale; the *mechanism* for keeping the answers current and enforced does. Don't over-build tooling for a five-person team, and don't under-build it for a hundred-engineer one.

The mental model to build: for every field, ask three questions in order —

1. **Does this field alone name a specific person?** → direct identifier.
2. **Does this field, combined with a couple of others, narrow the world down to one person?** → quasi-identifier.
3. **Does this field, on its own or combined, reveal something about a protected or high-harm category** — health, sexuality, religion, immigration status, precise location, biometrics, children — **even if it doesn't identify anyone by itself?** → sensitive category data.

A field can be more than one of these at once. `date_of_birth` is a quasi-identifier *and*, paired with certain other fields, can leak age-related protected status. Keep asking all three questions for every column — don't stop at the first "yes."

One more habit worth building early: the terminology shifts slightly by regulation, and staff-level engineers keep the mapping straight instead of using the terms interchangeably. HIPAA in the US calls its protected set "PHI" (Protected Health Information) and defines 18 specific identifiers. GDPR calls its protected set "special category data" (Article 9). CCPA/CPRA calls its protected set "sensitive personal information." They overlap heavily but aren't identical — CCPA's list includes precise geolocation and financial account credentials, which GDPR's Article 9 list doesn't explicitly name (GDPR protects those through the general "personal data" umbrella instead, with different — usually lighter — obligations than special-category data). When you tag a field "sensitive," know *which* regime made it sensitive, because that determines which obligations attach (e.g., HIPAA's minimum-necessary rule, GDPR's explicit-consent requirement for Article 9 processing, CCPA's opt-out-of-sale requirement for sensitive PI).

## What's actually happening

**Direct identifiers** single out one human being with no help from other data: full name, email address, phone number, government ID number, precise home address, a live photo. If you can hand this field alone to a stranger and they can find the person, it's direct.

**Quasi-identifiers (QIs)** don't identify anyone by themselves, but combine to. This is the part engineers consistently underrate. The canonical result here is Latanya Sweeney's 1997 re-identification study: **87% of the U.S. population is uniquely identifiable from just three fields — 5-digit ZIP code, birth date, and sex.** None of those three fields looks dangerous in isolation. Together they're a fingerprint. This is why "we stripped the name and email, so it's anonymized" is one of the most common false claims in privacy incident postmortems — the dataset is *pseudonymous* at best, not anonymous, if quasi-identifiers survive.

Common QIs that hide in ordinary schemas: ZIP/postal code, date of birth or precise age, gender, IP address, device fingerprint, employer, job title, last-login timestamp, exact GPS coordinates, browser/user-agent string, and even purchase timestamps at fine granularity (transaction-time correlation attacks are a real de-anonymization technique against "anonymized" datasets).

**Sensitive category data** is the tier regulators single out for extra protection regardless of whether it identifies anyone. GDPR Article 9 calls these "special categories": racial or ethnic origin, political opinions, religious or philosophical beliefs, trade union membership, genetic data, biometric data used for unique identification, health data, and data concerning a person's sex life or sexual orientation. CCPA/CPRA's "sensitive personal information" list overlaps but adds: SSN/government ID, precise geolocation, financial account credentials, and contents of mail/email/text messages. Children's data (under COPPA in the US, under-16 consent rules under GDPR) gets its own elevated bar independent of category.

The trap: sensitive category data is very often **inferred, not stored explicitly**. Nobody has a `religion` column, but `items_purchased` containing a prayer rug and halal certification products infers it. Nobody stores `pregnant: true`, but a spike in folic acid and maternity-wear orders infers it (this is essentially the real 2012 Target pregnancy-prediction incident). Classification has to look past the schema's literal field names to what the data — alone or joined — actually reveals.

**Worked example: why quasi-identifiers are not "safe."** Suppose a company ships an "anonymized" analytics export of `users` with `full_name` and `email` stripped, but `postal_code`, `date_of_birth`, and `gender` left in because "those aren't PII, they're demographics." Sweeney's study measured that this exact three-field combination uniquely identifies 87% of the U.S. population when cross-referenced against public voter-registration records — which is precisely how she re-identified the Governor of Massachusetts's medical records from a "de-identified" state employee health dataset in 1997. The lesson isn't "never store ZIP+DOB+gender" — it's that a field's risk is contextual: `zip_code` alone in a `shipping` table used only for logistics is low-tier, but the *same field* joined against `date_of_birth` and `gender` in an export is a re-identification vector and should be tiered and gated accordingly. This is why classification has to consider fields in combination, not purely in isolation — a worksheet that scores each field once and never revisits combinations will systematically under-tier exports and joins.

**A second common inference trap:** `support_tickets.category = "billing"` plus `orders.items_purchased` containing a specific prescription-adjacent product plus a `subject` line mentioning a pharmacy name is enough for a support agent (or an attacker who compromises the support tool) to infer a health condition, even though no single field in any table says so. Sensitive-category inference risk compounds across tables, not just within one — which is exactly the problem L02 (data mapping) picks up where this lesson leaves off.

**Three lenses can disagree on the same field, and staff-level judgment is knowing which one wins.** A legal reading of GDPR might say `device_fingerprint` is a borderline case — arguably not "personal data" if it can't be tied back to an individual without disproportionate effort. A technical reading says it's high-entropy and functionally unique per device, so it behaves exactly like a direct identifier in every system that touches it. A business-risk reading says: if this field leaked in a breach next to `user_id`, would it be embarrassing or reportable? For fields like this, default to the *stricter* reading — the cost of over-tiering a field (a little extra access friction) is far smaller than the cost of under-tiering one (a breach notification, a regulator inquiry, or a DSAR you can't actually fulfill because you didn't know the field existed).

**Why classification is the first move, not a formality:** every downstream privacy control reads from this tagging. Access control (L08) gates by tier. Retention (L06) sets TTLs by tier and purpose. The erasure cascade (L07) needs to know which tables even contain personal data to walk. DSAR fulfillment (L09) needs a field-level map to know what "give the user their data" actually returns. If classification is wrong or incomplete, every control built on top of it silently under-protects real people. This is also usually the first artifact a DPIA (Data Protection Impact Assessment, L10) or an auditor asks for — "show me your data inventory with sensitivity tags" is a standard first question in a SOC 2 or GDPR audit.

**Data minimization intuition** falls straight out of doing this exercise honestly. Once you've tagged `date_of_birth` as a quasi-identifier that also enables age-discrimination risk, the next question is automatic: *do we need the exact date, or just "is this user 18+"?* Most schemas were designed by someone optimizing for "might be useful someday," not "what does this purpose actually require." Classification is the moment you notice that and can push back — this is purpose limitation in practice, not just policy language.

## The workflow

1. **Inventory every table and every field.** Not just "the users table" — every table that could contain personal data, including logs, analytics events, support systems, and denormalized read models. Missing a table here means every later control (retention, erasure, access) has a blind spot.
2. **For each field, run the three-question test** from the Intuition section: direct? quasi? sensitive category? Don't stop at "no" on question one — quasi-identifiers and sensitive inference are where the real risk is.
3. **Check free-text and blob fields separately.** `notes`, `body`, `comments`, `description`, `attachment_url` fields don't have a fixed shape, so they can't be classified by column name alone — assume "may contain PII" until proven otherwise, because humans paste SSNs, medical details, and other people's information into free text constantly. For fields at real scale, this is where you bring in a content-scanning tool rather than eyeballing samples — Microsoft Presidio, AWS Macie, and Google Cloud DLP all do pattern- and NER-based detection of names, SSNs, card numbers, and health terms inside free text and can flag what fraction of rows in a `body` column actually contain something sensitive. Treat their output as a distribution to review, not a guarantee — these tools miss context-dependent PII (a first name with no surname, a nickname, an internal case number that maps to a person only inside your own system) and staff-level review still has to close that gap.
4. **Check for derived/inferred sensitive data.** Look at fields that are individually boring but jointly revealing: purchase history, search history, app usage patterns, category tags. Ask "if I stared at this column for a customer, what would I learn about them that they didn't type in directly?"
5. **Assign a sensitivity tier** using a small, fixed scale (see table below) — not a free-text description. A fixed enum is what makes this machine-enforceable later (access policies, DLP rules, log scrubbers all need to key off a small set of values).
6. **Attach a retention hint** per field or per table: what's the shortest time this data is needed for its stated purpose, and what event should trigger deletion (account closure, N days after ticket resolution, end of subscription, etc.)? This is a hint, not a full policy — L06 turns it into an enforced TTL.
7. **Review with someone outside engineering** — legal, compliance, or a privacy lead — before treating the classification as final. Engineers are good at spotting technical identifiers and consistently miss regulatory categories (union membership, immigration status, biometric-adjacent fields) that aren't obvious from a schema alone. If your org has a Data Protection Officer (GDPR mandates one for certain organizations) or a formal privacy/compliance function, this review is their sign-off, not a courtesy CC — they carry the regulatory liability if the classification is wrong, and they often know about jurisdiction-specific quirks (e.g., a field that's unremarkable under CCPA but is "special category" the moment an EU user's record is in the same table) that no engineering read of the schema would surface.
8. **Re-run this on every schema migration.** Classification is a snapshot, not a one-time task — a new column added six months from now is exactly the kind of thing that ships unclassified and unprotected. (L02 covers keeping the map current as data flows change; this lesson is about doing the classification pass correctly the first time.)

**A quick decision table** for step 5, so tiering doesn't come down to gut feel:

| If the field is... | ...then tier is |
|---|---|
| A direct identifier (name, email, phone, exact address, government ID) | 2 (or 3 if also financial/health-adjacent) |
| A quasi-identifier used alone for a narrow operational purpose (e.g., `postal_code` for shipping only) | 2 |
| Two or more quasi-identifiers available together in the same table or export | 2, but flag the *combination* as re-identifying — treat the export/join as Tier 3 even if individual fields are Tier 2 |
| Special-category data under GDPR Art. 9 or CCPA "sensitive personal information," explicit or inferred | 3 |
| Free text / blob with no fixed shape (notes, body, attachments, screenshots) | 3 by default, until content-scanned and proven otherwise |
| Security credential (password hash, session token, API key) | 3 — not "personal data" in the strict legal sense, but same blast radius, same controls |
| Pure operational/business metadata with no link to an individual (`total_amount`, `category`, `created_at` on a non-personal record) | 0 or 1 |

Once a field is scored, encode it somewhere machine-readable — a classification worksheet that only lives in a spreadsheet gets stale within a quarter. A common pattern is column-level metadata in whatever data catalog or transformation tool you already run, e.g. as `dbt` model metadata:

```yaml
# models/staging/stg_users.yml
models:
  - name: stg_users
    columns:
      - name: email
        meta:
          pii: true
          identifier_type: direct
          sensitivity_tier: 2
          retention_hint: "delete on account deletion"
      - name: date_of_birth
        meta:
          pii: true
          identifier_type: quasi
          sensitivity_tier: 2
          retention_hint: "store is_adult bool instead if purpose allows"
      - name: postal_code
        meta:
          pii: true
          identifier_type: quasi
          sensitivity_tier: 2
          retention_hint: "tie to account lifetime"
          combines_with: [date_of_birth, gender]   # flags re-identification risk explicitly
```

The exact tool doesn't matter (data catalog, dbt meta, a schema-registry annotation, even a well-maintained spreadsheet with CI checks) — what matters is that `sensitivity_tier` becomes a queryable attribute other systems can key off of: a log scrubber that redacts every Tier 3 field by name, an access-control policy that requires elevated role for Tier 3 reads, a retention job that expires Tier 2/3 fields per their hint. Classification that lives only in people's heads or a one-time Google Doc decays within months.

## Produce the artifact

The artifact is a field-level data-classification worksheet over a small production-like schema: `users`, `orders`, `support_tickets`. Every row is one field. Nothing gets skipped, including boring-looking metadata — that's usually where the quasi-identifiers hide.

Before the worksheet, one concrete illustration of why `support_tickets.body` can't be classified from its column name alone. A realistic ticket body:

> "Hi, I'm locked out of my account. My email on file is jdoe1990@gmail.com but I think I originally signed up with my work email j.doe@acmehealth.org. Also wanted to flag — the delivery address needs to change because I moved into hospice care at 44 Elm St and my daughter Sarah (555-0148) is handling my account now."

One free-text field, one paragraph, and it contains: two email addresses (one revealing an employer in the healthcare sector — a quasi-identifier that narrows industry and possibly triggers HIPAA-adjacent handling if `acmehealth.org` is itself a covered entity), a physical address, a third party's name and phone number who isn't even the account holder, and an explicit health-status disclosure ("hospice care") that is special-category data under GDPR Art. 9 with no `health_status` column anywhere in the schema. This single row would be scored Tier 3 by the worksheet below — and it's exactly the kind of row that a schema-only, column-name-based classification pass would completely miss, because `support_tickets.body` just says `TEXT`.

Now the field-level worksheet:

**Sensitivity tier scale used below:**

| Tier | Name | Meaning |
|---|---|---|
| 0 | Public | No harm if exposed (e.g., product category names) |
| 1 | Internal | Low-sensitivity operational data, not personal on its own |
| 2 | Confidential PII | Direct or quasi-identifier; harmful if leaked, not "special category" |
| 3 | Restricted / Sensitive | Special-category data, financial credentials, precise location, children's data, or free text presumed to contain any of the above |

### `users`

| Field | Type | Identifier type | Tier | Example | Retention hint | Notes |
|---|---|---|---|---|---|---|
| `id` | uuid | None (internal key) | 1 | `a1b2...` | Lifetime of account + FK integrity | Safe to use as join key in de-identified exports |
| `email` | string | Direct | 2 | `j.doe@mail.com` | Delete/anonymize on account deletion | Primary login + comms identifier |
| `full_name` | string | Direct | 2 | `Jane Doe` | Delete on account deletion | |
| `password_hash` | string | Not PII, but Restricted (security credential) | 3 | `$2b$12$...` | Delete on account deletion | Classify alongside PII controls even though it isn't "personal data" in the strict sense — same blast radius |
| `phone_number` | string | Direct | 2 | `+1-555-0100` | Delete on account deletion | Also a 2FA factor — check downstream 2FA dependency before deleting |
| `date_of_birth` | date | Quasi (+ enables age-based sensitive inference) | 2 | `1990-04-12` | Retain only if purpose requires (age-gating); else store `is_adult: bool` instead | Classic minimization target — see Pitfalls |
| `gender` | enum/string | Quasi (sometimes Sensitive, jurisdiction-dependent) | 2–3 | `female` | Delete on account deletion; never required unless purpose-justified | Optional field — audit whether it's actually used anywhere |
| `postal_code` | string | Quasi | 2 | `94107` | Tie to account lifetime | With DOB + gender = re-identification per Sweeney '97 |
| `shipping_default_address` | string | Direct | 2 | `123 Main St` | Delete on account deletion | |
| `last_login_ip` | string | Quasi (also "personal data" under GDPR per CJEU) | 2 | `203.0.113.4` | Short TTL — 30–90 days, not lifetime | Frequently over-retained; audit-log use case rarely needs IP forever |
| `device_fingerprint` | string | Quasi (can approach Direct at high entropy) | 2 | hash string | Short TTL, fraud-signal driven | Treat like an identifier even though it "isn't a name" |
| `marketing_opt_in` | bool | None alone, but paired with email becomes a consent record | 1 | `true` | Retain as long as email retained; version on change | Feeds L03 (consent as data model) |
| `stripe_customer_id` | string | Direct (reversible via vendor) | 2 | `cus_Nxxx` | Delete/unlink on account deletion | Pseudonymous-looking token that a support agent or the vendor can reverse — treat as direct, not anonymous |
| `avatar_url` | string (blob ref) | Direct if photo shows a face | 2 | image URL | Delete on account deletion | Images are PII too — don't let "it's a URL, not text" excuse it |
| `sso_provider_id` | string | Direct (via vendor lookup) | 2 | `google-oauth2\|10938...` | Delete/unlink on account deletion | Same reversible-pseudonym issue as `stripe_customer_id` — the IdP can map it back to a real identity |
| `two_factor_secret` | string (encrypted) | Not PII, but Restricted (security credential) | 3 | encrypted blob | Delete on account deletion or 2FA reset | Same reasoning as `password_hash` — classify by blast radius, not legal definition |
| `preferred_language` | string | Usually None; Quasi in a small user base | 1 | `en-US` | Lifetime | Innocuous at large scale; in a small or geographically narrow user base this can narrow down national origin — re-tier if your population is small enough for it to matter |
| `created_at` | timestamp | None alone | 0 | `2023-01-04T...` | Lifetime | Low risk in isolation |

### `orders`

| Field | Type | Identifier type | Tier | Example | Retention hint | Notes |
|---|---|---|---|---|---|---|
| `id` | uuid | None | 1 | — | Financial retention rules apply (often 7 yrs) | Retention here is often *longer* than user PII, driven by tax/accounting law, not privacy law — flag the conflict for L06/L07 |
| `user_id` | FK | Direct (via join) | 2 | — | Tied to order retention, not user retention | This is exactly the field the erasure cascade (L07) has to walk |
| `shipping_address` | string | Direct | 2 | `123 Main St` | Same as financial retention window | |
| `billing_address` | string | Direct | 2 | — | Same as financial retention window | |
| `payment_method_last4` | string | Quasi / financial-sensitive | 3 | `4242` | Match card-network/PCI retention rules | Full PAN should never live here at all — that's a PCI-DSS violation, not just a privacy one |
| `items_purchased` | array | **Sensitive by inference** | 3 | `["prenatal vitamins", "pregnancy test"]` | Standard order retention | The Target pregnancy-prediction pattern — flag any product taxonomy that maps to health/religion/sexuality |
| `ip_address` | string | Quasi | 2 | — | Short TTL, fraud-signal driven | Duplicate of `users.last_login_ip` risk — same rules |
| `discount_code` | string | None alone | 0 | `WELCOME10` | Standard order retention | Low risk unless the code is tied to a narrow, identifying campaign (e.g., a code emailed to one specific person) |
| `refund_reason` | text (free text) | Presume PII/Sensitive until scanned | 3 | "customer said item made them ill" | Same as `body` in support_tickets | Same free-text trap as ticket bodies — customers explain refund reasons in ways that leak health/financial context |
| `total_amount` | decimal | None alone | 0 | `$42.50` | Standard order retention | Low risk unless joined with identity + used for profiling |

### `support_tickets`

| Field | Type | Identifier type | Tier | Example | Retention hint | Notes |
|---|---|---|---|---|---|---|
| `id` | uuid | None | 1 | — | Ticket-lifecycle retention | |
| `user_id` | FK | Direct (via join) | 2 | — | Tied to ticket retention | |
| `subject` | string (free text) | **Presume PII until scanned** | 3 | "Can't access my account, my SSN is..." | Short TTL post-resolution unless legal hold | Users paste anything into subject lines |
| `body` | text (free text) | **Presume PII/Sensitive until scanned** | 3 | full conversation text | 90 days–1 yr post-resolution, then archive/redact | Highest-risk field in the whole schema — see Pitfalls |
| `agent_notes` | text (free text) | Presume Sensitive | 3 | internal judgment calls | Same as body | Can contain agent speculation about health, mental state, etc. — treat as Restricted even though it's "internal" |
| `attached_screenshot_url` | blob ref | Presume PII (may contain other screens/faces/documents) | 3 | image URL | Same as body | Users attach screenshots that leak far more than the bug they meant to show |
| `assigned_agent_id` | FK | Direct, but identifies an *employee*, not a customer | 2 | — | Standard employment-record retention | Easy to forget that employee PII is in scope too — same classification discipline applies internally |
| `channel` | enum | None | 0 | `email` / `chat` / `phone` | Lifetime | |
| `category` | enum | None | 0 | `billing` | Lifetime | |
| `satisfaction_score` | int | None | 0 | `4` | Lifetime | |
| `resolved_at` | timestamp | None | 0 | — | Drives the TTL clock for `body`/`agent_notes` | This field is the retention *trigger*, not just metadata — feeds L06 directly |

## Pitfalls

- **"We removed the name, so it's anonymous."** Removing direct identifiers leaves quasi-identifiers behind. `postal_code` + `date_of_birth` + `gender` re-identifies 87% of the U.S. population (Sweeney, 1997). Call this *pseudonymized*, not *anonymized* — the distinction matters legally and practically (L05 covers exactly this gap).
- **Treating free-text fields as "just notes."** `support_tickets.body` is the single riskiest field in most real schemas because it has no fixed shape — customers paste SSNs, medical history, and even other customers' information into it. Column-name-based classification tools (most automated PII scanners) miss this unless they actually scan content, not just schema.
- **Missing inferred/derived sensitive data.** `items_purchased`, `search_history`, and `content_watched` fields look like harmless commerce data but can reveal health status, religion, sexual orientation, or pregnancy — special categories under GDPR Art. 9 — without a single explicit "sensitive" column existing. Classification has to ask "what does this reveal," not just "what does this store."
- **Ignoring operational metadata.** IP addresses, device fingerprints, and user-agent strings feel like "just logs," but under GDPR and CCPA they're personal data, and they're exactly the fields that survive naive de-identification because engineers don't think of them as PII.
- **Classifying at the table level instead of the field level.** "The `orders` table is PII" is true but useless — `total_amount` and `id` don't need the same controls as `shipping_address`. Field-level tiers are what make access control (L08) and log scrubbing (L04) actually enforceable.
- **Forgetting reversible pseudonyms.** `stripe_customer_id` looks like an opaque token, but Stripe (the vendor) or a support agent with vendor-dashboard access can reverse it to a real identity. Anything reversible by *any* party in your trust boundary should be classified as if it were direct.
- **Skipping vendor-joined and denormalized copies.** A field classified correctly in the source-of-truth table often gets copied into an analytics warehouse, a search index, or a third-party CRM with no classification carried along. This lesson's worksheet is only useful if it's re-applied everywhere the field physically lives — which is the subject of L02.
- **No retention hint means no expiry, ever.** A field with a sensitivity tier but no retention hint typically defaults to "keep forever" in practice, because nobody owns the deletion decision. Every Tier 2/3 field needs a hint, even a rough one, or it silently becomes permanent liability.
- **One-time classification.** Schemas drift. A column added in a migration six months from now ships with no tier, no retention hint, and no access gate unless classification is re-run as a standing practice, not a one-off audit.
- **Forgetting backups, replicas, and CDC streams.** A field correctly classified and access-gated in the primary database is often copied wholesale into nightly backups, read replicas, and change-data-capture streams feeding a message queue (see the sibling guide on message queues) with none of the same access controls. Classification has to travel with the data, not stay pinned to the primary table — this is the seed of L02's data-mapping exercise.
- **Trusting a scanner's field-name heuristics blindly.** Automated PII discovery tools are good at flagging `email`, `ssn`, `phone` by column name and bad at flagging `notes`, `misc_data`, or a poorly-named `x1` column that turns out to hold a national ID number. Treat automated scans as a first pass to be verified by someone who reads the actual data, not a final answer.
- **Conflating "not PII" with "no controls needed."** `password_hash` isn't personal data in the strict GDPR/CCPA sense, but a leak is just as damaging as a PII leak — classify security credentials into the same tiering system even though they technically sit outside the legal definition, so they don't fall through the gap between the privacy program and the security program.
- **Under-tiering because "we're a B2B company, not consumer."** B2B schemas still hold employee and contact PII — names, work emails, direct-dial numbers of the people at customer companies — and B2B contracts increasingly carry the same DPA obligations as B2C ones (see the sibling lesson on vendor governance). "We don't sell to consumers" is not a reason to skip this exercise.

## Terms used

- **PII (Personally Identifiable Information):** Any data that identifies, or could reasonably be used to identify, a specific individual, directly or in combination with other data.
- **Direct identifier:** A field that names a specific individual by itself (name, email, government ID, exact phone number).
- **Quasi-identifier (QI):** A field that doesn't identify anyone alone but narrows the population down when combined with other QIs (ZIP code, DOB, gender, IP address).
- **Sensitive category data (special category / sensitive personal information):** Data revealing race, ethnicity, religion, health, sexuality, political opinion, union membership, genetic/biometric data, precise geolocation, financial credentials, or children's data — protected by regulation regardless of identifiability.
- **Re-identification:** The act of combining quasi-identifiers (or joining an "anonymized" dataset with an external one) to recover a specific individual's identity.
- **k-anonymity:** A dataset property where every combination of quasi-identifier values is shared by at least *k* records, so no individual is uniquely singled out — a common (if imperfect) target when de-identifying data for analytics or sharing.
- **Data minimization:** The principle of collecting and retaining only the data a stated purpose actually requires — nothing "for later."
- **Purpose limitation:** The principle that data collected for one stated purpose shouldn't be silently repurposed for another without new lawful basis or consent.
- **Sensitivity tier:** A fixed, small enum (e.g., 0–3) assigned per field that drives downstream access control, logging, and retention policy — the machine-enforceable output of classification.
- **Retention hint:** A first-pass, per-field note on how long data should live and what event should trigger its deletion; the input to a fully enforced TTL system (L06).
- **Inferred/derived PII:** Sensitive information that isn't stored explicitly but can be deduced from other, individually-innocuous fields (e.g., pregnancy inferred from purchase history).
- **PHI (Protected Health Information):** HIPAA's term for its protected data set — 18 specific identifier types tied to health records, relevant whenever a schema touches health-adjacent data even outside a formal healthcare product.
- **Special category data:** GDPR Article 9's term for the sensitive-category list (race/ethnicity, religion, health, sexuality, political opinion, union membership, genetic/biometric data) — processing it requires a stronger lawful basis than ordinary personal data.
- **Sensitive personal information (SPI):** CCPA/CPRA's term for its protected list — overlaps with GDPR's special categories but also includes precise geolocation, financial account credentials, and government ID numbers; triggers a consumer right to limit use.
- **DPIA (Data Protection Impact Assessment):** A formal risk assessment GDPR requires before processing that's likely high-risk to individuals; a completed field-level classification worksheet is typically the first input a DPIA asks for (covered at the org level in L10).
- **Free-text presumption:** The working rule that any field with no fixed shape (notes, comments, message bodies, transcripts) should default to "may contain PII/sensitive data" until content-scanned, rather than being cleared by its column name alone.

## Going deeper

- Sibling lessons in this guide:
  - [[./L02-draw-the-data-map.md]] — trace where these classified fields actually live and flow once you leave the single schema (warehouses, vendors, logs)
  - [[./L03-consent-as-a-data-model.md]] — model `marketing_opt_in` and similar fields as versioned, auditable consent state
  - [[./L04-keep-pii-out-of-logs.md]] — stop Tier 2/3 fields identified here from leaking into logs and traces
  - [[./L05-tokenize-pseudonymize-hash.md]] — the concrete techniques for de-identifying the direct/quasi identifiers tagged here
  - [[./L06-retention-as-ttl.md]] — turn the retention hints in this worksheet into enforced, automated expiry
  - [[./L07-the-erasure-cascade.md]] — use the FK relationships noted here (`orders.user_id`, `support_tickets.user_id`) to build dependency-ordered deletion
  - [[./L08-gate-access-to-pii.md]] — use the sensitivity tiers here to drive least-privilege access policy
  - [[./L09-serve-a-dsar-end-to-end.md]] — this worksheet is the field-level map a DSAR export has to walk
  - [[./L10-govern-the-pii-lifecycle.md]] — how DPIAs and privacy-by-design formalize this classification step at an org level
- Related corpus guides: [[../privacy-compliance-law/_index.md]] for the GDPR/CCPA legal basis behind these tiers, [[../data-modeling/_index.md]] for schema design fundamentals, [[../threat-modeling/_index.md]] for reasoning about who could realistically re-identify this data and how, [[../database-internals/_index.md]] for how storage engines affect what "delete" actually means later in this lifecycle, [[../owasp-top-10/_index.md]] for how under-classified sensitive data shows up as an OWASP "sensitive data exposure" finding, [[../design-docs-adrs/_index.md]] for how to write up a classification decision so it survives the next reorg.
- External anchors worth knowing by name, not just by citation: Latanya Sweeney's "k-Anonymity: A Model for Protecting Privacy" (2002) and her earlier Massachusetts Group Insurance Commission re-identification (1997) are the canonical proof that quasi-identifiers alone re-identify people. GDPR Article 4(1) defines "personal data" and Article 9 defines "special categories." CCPA/CPRA §1798.140 defines "sensitive personal information." NIST's Privacy Framework and ISO/IEC 27701 are the standard reference frameworks if your org is building a formal data governance program around this classification work rather than a one-off pass.
- A practical closing note: this lesson produces a worksheet, but the worksheet is only valuable if someone owns keeping it current. In most orgs that's either a data governance function, a privacy engineering team, or — in a small company — whichever engineer touches the schema most, with a lightweight review gate on every migration. Decide who owns it before the exercise, or the artifact you just built starts decaying the day after you build it.
