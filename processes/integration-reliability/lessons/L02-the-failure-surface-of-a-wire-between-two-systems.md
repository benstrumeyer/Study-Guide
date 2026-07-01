# The Failure Surface — Every Way a Wire Between Two Systems Can Snap

> Catalog every way glue snaps — timeout, expired token, schema drift, rate limit, partial write, semantic corruption — and label each loud or silent.

**Tier:** Beginner · **Lesson handle:** A failure-mode table for one inventoried integration, each row tagged loud or silent

---

## Intuition

Picture the GEG panel database as a locked filing cabinet in a back office. Every SaaS tool that needs participant data — the incentives platform, the survey tool, the video-rescreening system — sends a messenger to carry a note to that cabinet and bring something back. Most of the time the messenger returns with the right document and everyone is happy. But messengers can get lost, fall asleep, return with the wrong document, or — worst of all — return smiling and empty-handed while confidently reporting "mission accomplished."

That last scenario is the one that should keep you up at night. A failure that announces itself with a loud error is a gift: you see it, you fix it, data is not yet damaged. A failure that wears the costume of success while silently corrupting or discarding records can go undetected for days. By the time someone notices that three hundred participant consent flags are wrong, the damage is already baked into every downstream system that consumed the bad data.

The goal of this lesson is to give you a precise vocabulary for every type of snap a wire between two systems can suffer, and — critically — to label each one as **loud** (it screams immediately) or **silent** (it dies quietly). Knowing which category a failure lives in tells you how urgently it needs a monitoring collar.

---

## What's actually happening

### The six core failure modes

**1. Network / timeout**

The messenger leaves, walks out into the street, and simply never comes back. No error was returned by the destination system — the connection just hung until the caller gave up. This is one of the more honest failures: the calling system usually knows something went wrong because it was waiting and the clock ran out. What it does *not* know is whether the remote system received the request and was mid-way through processing it when the timeout fired. That ambiguity — "did it get there or not?" — is what makes timeouts dangerous. A naive retry after a timeout can cause a double-write if the first request actually landed.

**Noise level:** Mostly loud. The calling system sees an exception or an error status. But if the caller silently discards the error rather than logging it, this becomes silent.

**Participant-PII consequence:** A timeout on a "sync new participant" call means a person may exist in the survey tool but not in the incentives platform. They complete a survey and no payment is triggered. That is an operational and trust incident — not a compliance breach, but it compounds into one if the missed records are never reconciled.

**2. Auth / expired token**

OAuth access tokens expire. API keys get rotated. Service accounts get their permissions scoped down mid-quarter by an admin who didn't realize three integrations depended on them. When any of these happens, the next outbound call returns a `401 Unauthorized` or `403 Forbidden`. This is a loud failure in isolation — the HTTP status is unambiguous. The silent version emerges when a scheduled sync job captures the 401, logs it to a file nobody reads, and continues silently skipping records for the next six hours until someone notices the incentives queue is empty.

**Noise level:** Loud at the HTTP layer. Silent at the operational layer if no alert is wired to auth failures.

**Participant-PII consequence:** If a token expires mid-consent-sync, some participants get their updated consent status written and others do not. You now have a split population where the data model says one thing but the source of truth says another. In a COPPA context — where a minor's parental consent must be accurately reflected — this is a compliance incident.

**3. Schema drift**

System A sends a JSON payload. System B expects a field called `participant_status`. At some point, the team maintaining System A renames it `panelist_status`. No error is thrown at the transport layer — the HTTP call returns 200. System B's parser silently skips the unknown field, or worse, falls back to a default value. This is a quintessentially silent failure. Both sides think the handshake succeeded. The data is simply wrong.

Schema drift is especially dangerous in the GEG context because a lot of the integration glue is AI-generated (Lovable, Cursor, Codex scripts). An AI script written against a vendor's API in Q1 may be subtly wrong by Q3 when the vendor quietly updated their field names. The script still runs. The tests still pass. The data silently degrades.

**Noise level:** Silent. 200 OK. No stack trace. No alert.

**Participant-PII consequence:** If a drift-affected field is a consent or eligibility flag, the downstream system is making decisions based on stale or incorrect values. This is a data-quality incident that can cross into compliance depending on the field.

**4. Rate limit (429)**

Most SaaS APIs publish a rate limit — a ceiling on how many requests per second, per minute, or per day you can make. When a bulk sync job or a burst of webhook deliveries exceeds that ceiling, the API returns `429 Too Many Requests`. Whether this is loud or silent depends entirely on how the caller handles it. If the caller logs the 429 and throws an exception, it's loud. If the caller was written to skip on any non-200 response and move to the next record, hundreds of participant records are silently dropped during the burst.

**Noise level:** Loud at HTTP. Silent if the calling code swallows the status code.

**Participant-PII consequence:** Skipped records during a bulk sync mean participants are missing from downstream systems. In practice, this ranges from missed incentive payments (operational) to a participant being enrolled in a research session they no longer qualify for (integrity and potential COPPA exposure if eligibility depended on age-gate logic).

**5. Partial write**

A write operation covers multiple steps — create a participant record, attach their consent document, add them to a cohort — and the process crashes after step one. The participant now exists in a half-formed state: record present, consent absent, cohort membership absent. No error was thrown; the first step succeeded. The system looks healthy from the outside. This is the "partial write" mode, and it is silent by default because the success of step one masks the failure of steps two and three.

This failure is common in AI-generated glue scripts that issue multiple sequential API calls without a rollback strategy. Each call is individually correct; the failure is in the gap between them.

**Noise level:** Silent. The first write returned 201 Created.

**Participant-PII consequence:** A participant with a record but no consent document may be treated as having consented or as having a blank consent status depending on the downstream system's default behavior. Both are wrong, and neither is safe.

**6. Semantic corruption**

This is the nightmare. All six HTTP calls return 200. All data arrives. The field names match. But the *meaning* of the data has been inverted by a mapping error.

The canonical example: an AI-generated sync script is asked to map a participant's opt-out flag from System A's schema to System B's schema. System A stores `opted_out: true` to mean the participant has withdrawn consent. System B uses a field called `active_consent` that is `true` when consent is granted. The script, reading the field names and guessing at semantics, maps `opted_out: true` → `active_consent: true`. Consent is now inverted for every participant who has withdrawn. No error. No 500. No alert. Just a flipped boolean, silently baked into thousands of records.

Semantic corruption is uniquely dangerous because it is the failure mode that humans are worst at detecting. Everything *looks* like it worked. The only signal is a data audit that catches the inversion — and those audits only happen if someone thought to run them.

**Noise level:** Completely silent. Success-shaped in every observable metric.

**Participant-PII consequence:** Catastrophic. An inverted consent flag means participants who withdrew from research continue to be used. This is a direct regulatory and legal incident, not merely operational.

---

### Loud vs silent: the real distinction

The distinction is not whether a failure *can* produce an error. It is whether the error is **surfaced to a human or an alert before data damage compounds.**

A 500 that is logged to a file no one reads is functionally silent. A schema mismatch that causes a validation library to raise an exception *and* page the on-call engineer is functionally loud. The "loudness" of a failure is a property of your monitoring stack, not just the HTTP status code.

This means the question to ask for every failure mode is not "does it produce an error?" but "does anyone find out about it within minutes?"

---

### Why silent failures are the real outage

An integration that drops 10% of records silently for three days has caused more total damage than one that crashes loudly on minute one. The loud failure stops immediately; the damage surface is bounded. The silent failure compounds: every downstream system that ingested the bad data now contains it. Every report generated from that data is wrong. Every decision made using those reports is wrong. Unwinding a three-day silent failure is not a quick fix — it is a data-reconciliation project that takes weeks.

In a research-panel context, the blast radius of a silent failure includes consent records, eligibility data, payment records, and potentially biometric data linkage. These are not records you can casually re-sync. Each one has a paper trail, an audit expectation, and possibly a regulatory obligation.

---

## The workflow (copy this)

Use this process to map a single integration's failure surface before you build monitoring for it.

**Step 1 — Name the integration.**
Pick one wire: for example, "GEG CRM → Incentives Platform: new-participant sync."

**Step 2 — Walk the request lifecycle.**
Trace every network hop, every authentication check, every field that gets mapped, every write that happens on the destination side.

**Step 3 — Ask "what breaks here?" at each hop.**
For each step, run through the six failure modes: network/timeout, auth/expired token, schema drift, rate limit, partial write, semantic corruption. If any mode is plausible at this step, record it.

**Step 4 — Label loud or silent.**
For each identified failure, ask: "If this happened right now, would anyone know within fifteen minutes?" If yes, label loud. If no, label silent.

**Step 5 — Identify the PII consequence.**
For each failure, name the specific participant data that is at risk and whether the consequence is cosmetic (fixable, no breach), operational (missed payment, wrong cohort), or compliance (consent integrity, COPPA, regulatory exposure).

**Step 6 — Rank by silent + high-consequence.**
Failures that are both silent and compliance-level are your first monitoring targets. Build the table.

---

## Produce the artifact

Create a failure-mode table for one integration you can name from Interpret's estate (or a plausible representative integration you have visibility into). The table must have these columns:

| Failure mode | Where in the lifecycle it occurs | Loud or silent today | If silent — why nobody knows | Participant-PII consequence | Severity |
|---|---|---|---|---|---|

Minimum six rows — one per failure mode. Fill every cell honestly. "Silent — no alert configured" is a valid and important answer. The point of this table is not to look good; it is to make invisible risk visible.

---

## Pitfalls

**Confusing "it returned 200" with "it worked."**
A 200 means the HTTP transaction completed. It says nothing about whether the data was correct, complete, or faithfully mapped. Treat 200 as "message received" and nothing more.

**Assuming the AI-generated script got the semantics right.**
Scripts generated by Lovable, Cursor, or Codex are excellent at getting the transport layer correct. They are poor at understanding the business meaning of fields. Any field that encodes consent, eligibility, or status deserves a human-authored mapping test, not AI inference.

**Labeling everything "loud" because errors are theoretically logged.**
Logged-but-unread is silent. Ask whether an alert fires and reaches a human. If the answer is "you'd have to check the logs," it is silent.

**Forgetting partial writes exist.**
Partial writes are the most common failure mode in multi-step integrations and the one most often missing from failure analyses. Every time you see a sequence of API calls without a compensating rollback or a completion flag, you are looking at a partial-write risk.

**Treating schema drift as a one-time risk.**
Vendor APIs change. AI-generated glue does not automatically update when they do. Schema drift is a recurring risk that requires periodic re-validation, not a box you check once during setup.

---

## Terms used

**Failure mode** — A specific category of way an integration can fail, characterized by its cause, its detectability, and its consequence.

**Loud failure** — A failure that surfaces an error or alert that reaches a human or monitoring system quickly enough to bound the damage.

**Silent failure** — A failure that produces no visible error, or whose error is logged but never surfaced, allowing data damage to compound undetected.

**Network timeout** — The condition where a connection attempt or in-flight request exceeds the caller's wait budget and is abandoned, leaving the outcome of the remote operation ambiguous.

**Auth / expired token** — A failure caused by invalid, expired, or revoked credentials, resulting in a 401 or 403 response from the remote system.

**Schema drift** — The condition where the structure or field names of a payload no longer match what the receiving system expects, causing silent data loss or default-value substitution.

**Rate limit (429)** — An API's enforcement of a maximum request rate, returning HTTP 429 when exceeded; dangerous when the caller silently skips rather than queuing and retrying.

**Partial write** — A multi-step write operation that succeeds on some steps and fails on others, leaving the destination record in a half-formed state with no external error signal.

**Semantic corruption** — A failure where data arrives structurally intact but with its meaning inverted or distorted by a mapping error, producing wrong values with no error indicator.

**Consent flag** — A boolean or enumerated field encoding a participant's agreement to be contacted, enrolled, or used in research; one of the highest-stakes fields in a panel integration because errors cross into regulatory territory.

**PII consequence** — The specific impact on personally identifiable information if a failure mode fires; ranges from cosmetic (no real harm) to operational (missed payment) to compliance (regulatory or legal exposure).

---

## Going deeper

Once you have built the failure-mode table, the next questions are:

- **Which silent failures can be made loud with a schema-validation layer at the integration boundary?** (Rung 7 covers this in the context of ETL and bulk sync.)
- **Which partial-write risks can be eliminated by making the write idempotent and atomic?** (Rung 4 covers idempotency; Rung 6 covers dead-letter queues as a safety net.)
- **How do you prove that every record that should have arrived actually did?** (Rung 8 covers reconciliation and lineage.)
- **For semantic corruption specifically: how do you write a test that catches a consent-flag inversion before it ships?** The answer is a mapping test — a small test fixture that feeds known inputs through the field-mapping logic and asserts known outputs. AI-generated scripts should have these written by a human and run in CI.

The throughline bears repeating: **every integration is guilty until monitored.** The failure-mode table you produce in this lesson is the first step toward making that monitoring real.
