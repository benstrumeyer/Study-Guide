# Confirm-Time Revalidation — the World Can Change Between Propose and Execute

> Approval grants permission to act on the state the human reviewed; the server rechecks every precondition at execute-time and refuses if anything has drifted.

**Tier:** Intermediate · **Lesson handle:** A written precondition checklist for one GEG-adjacent agent action (e.g., send rescreen invite), split into propose-time checks and execute-time checks, plus a one-paragraph description of what the human sees and what the audit log records when revalidation fails.

---

## Intuition

Picture a concert ticket. You buy it Tuesday, but the show is Friday. Between purchase and door, the venue burns down, the headliner cancels, or — in a GEG-shaped scenario — the attendee calls the box office and revokes their RSVP. Friday night you show up, ticket in hand, and expect to walk in. The door staff doesn't care what the ticket said Tuesday; they check the live guest list right now, at the door. The ticket was permission to attend contingent on the world still matching the state when it was issued. If the list changed, you don't get in. The ticket is not a blank check.

That is exactly the relationship between a human approving an agent proposal and the agent executing it. The human reviewed a snapshot: "send a rescreen invite to 47 eligible participants." They clicked Approve. Fifteen minutes later — while the approval sat in a queue, or while a senior reviewer was in a meeting — six of those 47 participants withdrew consent, one was already contacted by a parallel campaign, and one's incentive account was frozen for suspected fraud. The proposal was built on 47 eligible records. The world now has 40. Executing on 47 anyway would be a silent data violation, a duplicate contact, and a payment to a flagged account. The human who approved never intended any of that. They approved a snapshot, not a standing order.

Confirm-time revalidation is the door staff. It runs at the moment the agent reaches for the "execute" lever, re-examines every precondition the proposal was built on, and either confirms the world still matches or refuses and tells you exactly what drifted.

---

## What's actually happening

### The propose-execute gap is real and often long

When an agent assembles a proposal — a structured description of what it intends to do — it reads state from your integration estate: a participant count from the CRM, a consent status from the behavior/profile tool, a payment status from the incentives system. That read happens at propose time, T0. The human reviews the proposal at some T1. They approve at T2. The execution job kicks off at T3. In a low-traffic system T3 might follow T0 by two minutes. In a system with async approval queues, senior-review escalation, or a busy operations team, T3 might follow T0 by hours.

Every system in your glue stack — the CRM hub, the survey tool, the incentives platform, the behavior/profile store — is being written to by other actors during that gap. The survey tool is accepting new completions. The CRM is processing consent withdrawal requests that came in via the panel portal. The incentives system is running fraud checks. None of those writers know an agent proposal is pending. They do not pause for you.

### Propose-time checks vs. execute-time checks

These are two distinct layers, and confusing them is the most common mistake.

**Propose-time checks** are about eligibility and plan correctness. They answer: "Is it sensible to propose this action at all?" Examples for a rescreen invite job:
- Does each participant's record show active consent as of right now?
- Does each participant meet the rescreen eligibility criteria (prior study completed, correct demographic, not in a cooling-off window)?
- Is the total count within the batch-size limit the human will see?
- Are incentive accounts in good standing for the payment that would accompany the invite?

These checks gate the proposal. If they fail, the agent does not surface a proposal at all — it surfaces an error or a reduced-scope proposal with an explanation. The human sees "43 eligible, 4 excluded (consent not current)" before they even think about clicking Approve.

**Execute-time checks** are about drift. They answer: "Is the world still in the state the human reviewed?" They re-run a critical subset of the propose-time checks — the ones most likely to have changed, and the ones where acting on stale data would cause real harm. Examples:
- Re-verify consent status for each participant in the batch (not from cache — from the authoritative source).
- Confirm the participant has not already received this invite in another channel or concurrent job.
- Confirm the incentive account is still in good standing and the payment hasn't already been issued.
- Confirm the participant record hasn't been administratively locked or flagged since the proposal was built.

The execute-time checks do not re-run every propose-time check. Re-running expensive eligibility scoring on hundreds of records would add unacceptable latency and isn't the point. The point is to catch the changes that would make the action harmful — consent drift, duplicate issuance, flagged accounts.

### Idempotency: the second failure mode

Revalidation catches drift. Idempotency catches the other failure mode: what happens when the same approved proposal is executed more than once.

Distributed systems fail. A webhook fires twice. A retry storm hits. An operator clicks "re-run" on a failed job without understanding it partially succeeded. Without idempotency, you send 47 invites, the job crashes at invite 30, it retries from the top, and participants 1–30 receive a duplicate invite. Or the incentive payment fires twice.

The server-side handler must be idempotent: executing the same approved proposal N times produces the same outcome as executing it once. The standard mechanism is an idempotency key — a stable identifier for this proposal's execution — stored in the database on first execution. On subsequent calls with the same key, the handler returns the original result without re-executing. For payments, this is table-stakes: every serious payment API (Stripe, Tremendous, Hyperwallet) accepts an idempotency key for exactly this reason.

The idempotency key must be tied to the proposal, not to the caller's session. A key derived from `proposal_id + action_type` is stable across retries. A key derived from `timestamp + user_id` is not.

### What the human sees when revalidation fails

This is a design question that matters as much as the engineering. If the agent silently drops the drifted records and executes on the reduced set, the human never knows. Silent reduction is almost as bad as silent execution on stale data — the human approved 47 invites and 40 went out, and nobody told them.

The right behavior is a **revalidation failure notice** surfaced to the approver before execution proceeds. It names what drifted and gives the human a choice:

- "6 participants were excluded at execute-time (consent withdrawn since proposal). Proceed with 41? [Confirm / Cancel]"

This is a second, smaller human moment. It is not the same as the original approval — it is a targeted notification about changed facts. The human can confirm the reduced scope or cancel and investigate. Either decision is recorded in the audit log with the actor's identity and timestamp.

In some designs, particularly for low-stakes read-only follow-ons, the system can auto-proceed on a reduced set if the reduction is below a configured threshold (say, less than 5% drift). The threshold and the auto-proceed rule must themselves be human-configured, not agent-decided. And they must appear in the audit log.

### The GEG stakes

The Good Entertainment Group panel is Interpret's moat because it is a verified, consented, real human panel. The consent is not decorative — it is the legal and ethical foundation of every piece of research that touches a participant. COPPA exposure means any action that reaches a minor without valid current consent is not a policy violation; it is a legal event.

The rescreen scenario makes this concrete. A participant is flagged eligible for a video-rescreening study. The agent builds a proposal. The participant, between propose time and execute time, uses the panel portal to withdraw consent — maybe they are uncomfortable with the biometric component, maybe they are simply done participating. The consent withdrawal hits the CRM. If the agent executes on the stale proposal, that participant receives an invite they explicitly opted out of. The research team has now contacted a non-consenting participant. The panel record is compromised. The participant may escalate. If the participant is a minor and their guardian withdrew consent, the legal exposure is serious.

Execute-time consent revalidation is not a nice-to-have for this use case. It is the control that stands between the approval workflow and a COPPA incident.

---

## The workflow (copy this)

```
1. PROPOSE
   Agent reads state from integration estate (consent, eligibility, payment status).
   Runs propose-time checks. Excludes ineligible records with explanations.
   Assembles structured proposal: action, scope (IDs only, not PII), preconditions snapshot, timestamp.
   Proposal enters PENDING state. Human is notified.

2. HUMAN REVIEWS
   Reviewer sees proposal summary: action type, scope count, key preconditions.
   Reviewer approves or declines. Decision recorded with actor + timestamp.
   Proposal moves to APPROVED or DECLINED (terminal).

3. EXECUTE (server-side, not agent-side)
   Execution job begins. Generates idempotency key: hash(proposal_id + action_type).
   Checks idempotency store: has this key been executed? If yes, return prior result. Done.
   Runs execute-time revalidation checks (consent, duplicate-send, account status) against live data.
   If all pass: execute. Record outcome per record. Mark proposal EXECUTED.
   If any fail: surface revalidation failure notice to approver. Do NOT proceed silently.
       Approver confirms reduced scope → execute on passing records → record outcome.
       Approver cancels → mark proposal CANCELLED. Record reason.

4. AUDIT
   Every transition recorded: PROPOSED → APPROVED → EXECUTED (or CANCELLED).
   Revalidation exclusions recorded with reason codes.
   Idempotency key recorded alongside execution result.
```

The critical architectural detail: **step 3 is server-side**. The agent does not execute. The agent proposes. The server — a backend service you control, with its own database credentials, its own rate limits, its own idempotency store — is the actor that touches the integration estate. The agent is the planner. The server is the executor. This separation means the agent's compromise does not equal execution capability.

---

## Produce the artifact

Write a precondition checklist for a single GEG-adjacent agent action. Choose one action: send rescreen invite, issue incentive payment, or update a participant profile field. Your checklist must have two sections.

**Section 1 — Propose-time checks** (5–8 items). For each: what is being checked, which system is the authoritative source, and what happens if the check fails (exclude the record? abort the whole proposal? surface a warning?).

**Section 2 — Execute-time checks** (3–5 items, a subset of the above). For each: same fields, plus: how long can the cached value be trusted before you must go live? (For consent: zero — always live. For payment account status: maybe 60 seconds. State your reasoning.)

**Section 3 — Revalidation failure UX** (one paragraph). Describe exactly what the human sees when execute-time checks find drift: the message, the choice they are given, and what gets written to the audit log for each possible decision.

This artifact is the kind of document you would write before handing an agent action to an engineering team to implement. It makes the safety requirements explicit and testable.

---

## Pitfalls

**Trusting the proposal's snapshot at execute-time.** The proposal document contains a snapshot of preconditions as of propose time. It is tempting to read that snapshot rather than re-query live data, because it is faster and the data is right there. This is the exact mistake revalidation exists to prevent. The snapshot is for the human's review. The live query is for execution safety. They are different reads with different purposes.

**Silent reduction.** Dropping drifted records without telling the approver is nearly as dangerous as proceeding on stale data. The human approved a specific scope. If scope changes at execute-time, the human must know. Silent reduction is a transparency failure that erodes trust in the approval workflow over time — eventually approvers stop reading proposals carefully because they assume "the system handles edge cases." That assumption is how things go wrong at scale.

**Idempotency keys scoped too broadly.** If your idempotency key is `action_type` alone, then the second "send rescreen invites" job — a legitimately new batch — gets mistaken for a duplicate and silently skipped. Keys must be scoped to the specific proposal instance: `hash(proposal_id + action_type)` or similar. Broad keys cause missed executions. Narrow-but-wrong keys (e.g., `timestamp`) cause duplicate executions. Get the key scope right.

**Revalidation only on the happy path.** It is common to implement revalidation for the primary execution path but forget it on retry paths ("the job failed, let me re-run it from the beginning"). Retries must hit the idempotency check first, then revalidation. Without idempotency on the retry path, a partial execution that failed midway gets re-run from the top and duplicates the completed portion.

**Making revalidation failure a hard crash.** If execute-time checks find one drifted record in a batch of 50, the right response is almost never "abort the entire batch." It is "exclude the drifted record, tell the human, proceed with the 49." Crashing the whole job on any drift is operationally disruptive and teaches operators to work around the safety check rather than through it.

**Not recording revalidation exclusions in the audit log.** The audit log must capture not just what was done but what was excluded and why. An auditor reviewing a rescreen campaign needs to know that 6 participants were excluded at execute-time due to consent withdrawal — not just that 41 invites were sent. The exclusions are as important as the executions.

---

## Terms used

**Propose-execute gap** — The interval between when an agent reads state to build a proposal and when the approved proposal is executed. The gap is always nonzero; in async approval workflows it can be hours.

**Propose-time check** — A precondition check run when the agent assembles a proposal. Gates whether the proposal is surfaced at all, and what scope it covers.

**Execute-time check (revalidation)** — A re-run of critical precondition checks at the moment of execution, against live data, to detect drift since the proposal was built.

**Drift** — Any change to the state the proposal was built on that occurred during the propose-execute gap. Examples: consent withdrawn, record edited, payment already issued.

**Idempotency** — The property of an operation where executing it N times produces the same result as executing it once. Prevents duplicate side effects on retries.

**Idempotency key** — A stable, unique identifier tied to a specific proposal execution, stored on first run. Subsequent runs with the same key return the prior result without re-executing.

**Revalidation failure notice** — The message surfaced to the approver when execute-time checks find drift. Must name what drifted and give the human a choice (proceed with reduced scope or cancel).

**Snapshot (proposal)** — The point-in-time state captured in the proposal document when it was built. Used for human review. Must not be used in place of live data for execute-time checks.

**Consent withdrawal** — A participant's request to remove their consent to be contacted or to participate in research. In the GEG context, must be honored immediately; any subsequent contact without re-obtained consent is a compliance event.

**Silent reduction** — Executing on a reduced scope after revalidation failures without notifying the approver. An antipattern that degrades trust in the approval workflow.

---

## Going deeper

The core concept here is **optimistic concurrency control** applied to a human-in-the-loop workflow. Optimistic concurrency — reading state, doing work, checking at commit time whether the state is still valid — is a well-understood pattern in database transactions (the classic compare-and-swap). What makes the agent case interesting is that the "commit time" check involves a human decision in the middle, which stretches the optimistic window from milliseconds to potentially hours.

If you want to understand the database analogy precisely: the proposal is the read; the human approval is the business-logic phase; execute-time revalidation is the final `WHERE` clause in an `UPDATE ... WHERE state = 'expected_value'`; a mismatch is a conflict, not a hard error, and you surface it rather than silently aborting.

For the idempotency pattern, Stripe's API design documentation (publicly available) is the canonical reference. Their treatment of idempotency keys for payment endpoints translates directly to any agent action that touches money — which in the GEG estate means every incentive disbursement.

For the consent-as-precondition framing: the legal framework here is not just good engineering hygiene. COPPA (Children's Online Privacy Protection Act) and general TCPA (Telephone Consumer Protection Act) principles in the US treat consent as a live, revocable fact, not a historical record. A system that acts on cached consent is not compliant. Execute-time consent revalidation against the authoritative source is the technical implementation of the legal requirement.

The deeper architectural lesson is about where trust lives. The human approved a proposal. That approval is trust granted for a specific, bounded action on a specific, observed state. It is not trust granted in the abstract to the agent. Confirm-time revalidation is the mechanism that enforces that specificity — it holds the execution to the exact terms of the approval, and refuses when those terms no longer hold. That is what makes the approval workflow meaningful rather than ceremonial.
