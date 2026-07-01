# Rollback Paths and the Proposal Lifecycle State Machine

> Every proposal has a tracked terminal status and every approved action carries a planned way back — or an explicit statement that there is none.

**Tier:** Advanced · **Lesson handle:** A proposal-lifecycle diagram for your own integration estate with each action labelled two-way door, one-way door (mitigated), or one-way door (irreversible — escalate review), plus a rollback entry in the audit schema for every two-way and mitigated action.

---

## Intuition

Picture a city building permit. A contractor submits a proposal to demolish an interior wall. The permit office reviews it, approves it, and the contractor tears out the wall. Now suppose, an hour after the drywall hits the dumpster, someone discovers the wall was load-bearing. The permit office cannot un-approve the permit and the wall cannot un-fall. What could have prevented this? Not more approvals — the approval happened. What was missing was someone asking, before the sledgehammer swung, "if this is wrong, how do we put the wall back?" If the answer was "we can't," that question should have escalated the review, required a structural engineer's sign-off, or prompted the contractor to redesign the job so the wall was temporarily shored before demo.

Agent actions inside an integration estate work exactly the same way. The human-approval gate (L05) and confirm-time revalidation (L06) get you through the approval honestly. This lesson is about what happens in the three minutes after approval lands and the three days after execution completes. Specifically: every proposal needs a tracked, terminal status so nothing lingers as a live grenade; and every action that can be reversed needs its reversal path planned and recorded before the action fires, not discovered afterward when everyone is panicking.

This is not defensive coding for its own sake. For the interviewer who owns Interpret's integration and PII estate, the scariest scenario is not a failed API call — failed calls are visible. The scariest scenario is an agent that sent a payment, emailed a participant guardian, or deleted a biometric record, and nobody knows if the right thing happened or has any path to recover if it didn't. Rollback thinking is how you make "nobody knows" structurally impossible.

---

## What's actually happening

### The proposal lifecycle

A proposal is not just a message the agent sends. It is a record with a status that must move to a terminal state or the system is broken. Here is the full lifecycle, in state-machine terms:

```mermaid
stateDiagram-v2
    [*] --> Pending : agent creates proposal

    Pending --> Approved : human approves within window
    Pending --> Declined : human declines
    Pending --> TimedOut : approval window elapses

    Approved --> Revalidating : executor begins precondition check
    Revalidating --> Executed : preconditions hold
    Revalidating --> RevalidationFailed : preconditions drifted

    Executed --> Succeeded : action confirmed OK
    Executed --> Failed : action errors out
    Executed --> RolledBack : rollback invoked

    Declined --> [*]
    TimedOut --> [*]
    RevalidationFailed --> [*]
    Succeeded --> [*]
    Failed --> [*]
    RolledBack --> [*]
```

*Every path through the lifecycle terminates. No proposal can linger in Pending indefinitely, and no execution can hang in Executed without a confirmed outcome.*

Notice what this diagram enforces by structure: there is no path from Pending that loops back to Pending. There is no path from Executed that can go back to Approved. Every terminal state — Declined, TimedOut, RevalidationFailed, Succeeded, Failed, RolledBack — is a dead end in the best sense. The proposal is done, and the audit log records why.

### Timeouts are not a failure mode — they are safety

An un-approved proposal that just sits there is a live grenade. If the approver goes on vacation, loses their phone, or simply forgets, what happens? Without a timeout, the answer is "nothing — it waits forever." That means the agent's proposed action could fire days later when the context has completely changed. Worse, an attacker who gains access to the approval interface could approve a stale proposal from two weeks ago and trigger an action that was contextually safe then but is dangerous now.

The correct design is: every proposal is created with an explicit expiry. When the clock elapses, the system transitions the proposal to TimedOut, writes a terminal audit entry, and the executor will refuse to run it even if someone approves it afterward. The approval window should be calibrated to the action's urgency — a routine incentive disbursement might have a 4-hour window; a bulk participant status change might have a 30-minute window because the research schedule is moving fast. What the window must never be is "infinite."

### Two-way doors and one-way doors

Jeff Bezos's two-way / one-way door framing maps directly onto agent action design. A two-way door is a decision you can walk back through. A one-way door is a decision you cannot — or that would require significant cost and external coordination to partially reverse.

In the Interpret integration estate, examples shake out roughly like this:

**Two-way doors (plan rollback freely):**
- Toggling a participant's panel eligibility flag in the CRM
- Moving a participant from one segment cohort to another
- Updating a profile field (ethnicity, income bracket) that came from a survey response
- Enabling or disabling a webhook subscription

**One-way doors (mitigated — re-architect for reversibility):**
- Sending an incentive payment — mitigated by a "hold-then-release" pattern where the payment is staged and releasable but not yet settled
- Creating an outreach record (email queued but not sent) — mitigated by a send-queue that can be cancelled before delivery
- Writing a new consent record — mitigated by soft-delete with a retention window before hard purge

**One-way doors (irreversible — escalate review):**
- Delivering an email or SMS to a participant or guardian (the message is in their inbox; you cannot un-ring that bell)
- Processing a payment that settles immediately with no hold mechanism
- Hard-deleting a biometric video record from Interpret's video rescreening tool

The discipline here is naming these categories at design time, not at incident time. When the agent's tool manifest is being built, each tool gets tagged. The governance layer uses those tags to route proposals: two-way-door actions can follow the standard approval window; one-way-door mitigated actions get a longer window and a more explicit review checklist; one-way-door irreversible actions get elevated to a named human approver (not just any operator), a mandatory second read, and a pre-execution confirmation that no alternative reversible approach exists.

### Rollback-first design

For every two-way-door action the agent can propose, the rollback is not something you think about when it fails — it is specified before the tool is ever called in production.

In practice this means the proposal record in your database has a `rollback_plan` field that is populated at proposal-creation time, before the human even sees it. If the agent cannot populate that field — because the action is irreversible — that fact is itself the rollback plan: `"rollback_plan": "none — one-way door. Requires elevated approval."` That is not a failure. That is the system being honest, which is the deliverable.

When a Succeeded proposal is later found to have had unintended effects, the operator opens the audit record, reads the rollback plan, and executes it — potentially by creating a new inverse proposal and running it through the same approval lifecycle. The audit trail from the original proposal is attached. The rollback itself becomes a new auditable event.

### Soft-delete and payment holds as re-architecture for reversibility

One of the highest-leverage things a systems director can do is push vendors and internal tooling toward reversible primitives before an agent ever touches them.

For data records, this means **soft-delete**: instead of `DELETE FROM participants WHERE id = ?`, the schema has an `archived_at` timestamp and a `hard_delete_after` timestamp. The agent can propose a soft-delete (two-way door: restore by clearing `archived_at`). Hard deletes are a separate, scheduled, human-reviewed purge job — never an agent-callable tool.

For payments, if the incentive platform supports a "hold" or "escrow" primitive, use it. The agent proposes "hold $15 incentive for participant P-4421." A human approves. The hold is placed. A second, separate proposal — "release hold for participant P-4421" — fires after the research team confirms delivery. If the first proposal's context was wrong, the hold is cancelled, not reversed. The participant's payment never left the escrow bucket.

These patterns do not eliminate one-way doors. They convert some of them into two-way doors. The ones that remain genuinely irreversible — sending an email, making a statement to a guardian, a biometric record deletion that ran through its retention window — those earn the scrutiny they deserve, and the audit record reflects that elevated scrutiny.

---

## The workflow (copy this)

**At tool-definition time:**
1. Tag each tool as `two-way`, `one-way-mitigated`, or `one-way-irreversible`.
2. For `one-way-mitigated` tools, document the mitigation (hold pattern, soft-delete, queue-cancel window).
3. For `one-way-irreversible` tools, document why re-architecting to reversible was not feasible, and assign an elevated-approver requirement.

**At proposal-creation time (agent side):**
1. Agent creates proposal record with: `id`, `status: pending`, `expires_at` (now + configured window), `tool`, `parameters`, `rollback_plan` (populated or `"none — one-way door"`), `created_by: agent-id`, `created_at`.
2. Proposal is surfaced to the approver interface.

**At approval-window expiry (system side):**
1. A scheduled job (or database trigger) finds all proposals where `status = pending AND expires_at < now()`.
2. Transitions them to `status: timed_out`, writes terminal audit entry.
3. Executor refuses to act on any proposal not in `approved` status.

**At execution time:**
1. Revalidate preconditions (L06). If they drift, transition to `revalidation_failed` — terminal.
2. Execute the action. Transition to `executed`.
3. Confirm outcome (API response, webhook echo, downstream state check). Transition to `succeeded` or `failed`.
4. If rollback is invoked (operator decision, automated failure policy), execute the rollback plan, transition to `rolled_back`, write rollback audit entry referencing the original proposal id.

---

## Produce the artifact

Map every tool in one of your agent's current (or planned) tool manifests against the three door categories. For each tool, write a one-sentence rollback plan or a one-sentence statement that no rollback exists. Then draw the proposal-lifecycle state machine for your estate — you can use the diagram above as a base — annotating which terminal states are reachable from each tool category. Confirm that no path through your diagram leaves a proposal in a non-terminal state indefinitely.

If your estate does not yet have agent tooling, use the GEG panel as the substrate: map the five most likely agent actions (eligibility toggle, segment move, incentive hold, outreach queue, biometric soft-delete) through the framework.

---

## Pitfalls

**Treating "approved" as a blank check.** Approval is permission to act on the state that existed when the human reviewed the proposal. It is not permission to act on whatever state exists when the executor finally runs, which may be minutes or hours later. Revalidation (L06) is the guard; rollback planning is the safety net.

**No expiry on the proposal.** A proposal without a timeout is a loaded weapon in a drawer. Someone will eventually open the drawer. Set the expiry at creation time and enforce it with a process that runs outside the approval flow — not as part of it.

**Planning rollback after execution fails.** "We'll figure out how to undo it if something goes wrong" is not a rollback plan. By the time something goes wrong, the people who understood the system best are under pressure, the context has changed, and the audit record has a gap where the rollback plan should be. Populate `rollback_plan` before the human approves, not after the executor errors.

**Soft-delete without a hard-delete schedule.** Soft-delete buys you reversibility within a window. If that window is never enforced — if records just accumulate with `archived_at` set and `hard_delete_after` forever in the future — you have created a compliance liability. The retention schedule must be real and must run.

**Labelling everything "two-way door" to avoid scrutiny.** The categories are honest assessments, not negotiating positions. If an action is genuinely irreversible, calling it mitigated does not make it mitigated. The label is for the human approver's benefit; gaming it erodes the trust the entire gate is built on.

**Rollback actions that themselves have no rollback.** If the rollback for "move participant to segment B" is "move them back to segment A," that inverse action goes through the approval lifecycle too. It is not an operator escape hatch that bypasses the gate. The rollback is a new proposal, reviewed by a human, with its own terminal status.

---

## Terms used

**Proposal lifecycle** — The sequence of states a proposed agent action moves through, from creation to a terminal outcome. No proposal is complete until it reaches a terminal state.

**Terminal state** — A state the proposal cannot leave. Declined, TimedOut, RevalidationFailed, Succeeded, Failed, and RolledBack are all terminal. Pending, Approved, Revalidating, and Executed are transient.

**Approval window / timeout** — The bounded time period during which a Pending proposal can be approved. When the window elapses without approval, the proposal automatically transitions to TimedOut. This prevents stale proposals from becoming live grenades.

**Two-way door** — An action whose effect can be reversed through a subsequent inverse action without external coordination or material loss. Eligibility flag toggles, segment moves, profile field updates.

**One-way door (mitigated)** — An action that is irreversible in its raw form but has been re-architected to introduce a reversibility window. Payment holds, send-queues, soft-deletes.

**One-way door (irreversible)** — An action whose effect cannot be undone once executed — a delivered email, a settled payment, a biometric record purged past its retention window. These earn elevated review and must be explicitly named as irreversible in the proposal record.

**Rollback plan** — The specific inverse action, its parameters, and the conditions under which it should be invoked, recorded in the proposal at creation time. For irreversible actions, the rollback plan is the explicit statement that no rollback exists.

**Soft-delete** — A deletion pattern where a record is marked archived (and given a `hard_delete_after` timestamp) rather than physically removed. Converts a one-way door into a two-way door within the retention window.

**Payment hold** — A platform primitive where funds are reserved but not settled, allowing cancellation before release. Converts a one-way payment disbursement into a two-way-door mitigated action.

**RolledBack (terminal state)** — The state a proposal reaches when its execution was succeeded or failed and an operator subsequently invoked the rollback plan. The rollback itself is a new auditable event, referenced by the original proposal id.

**Revalidation** — The precondition check run between Approved and Executed that confirms the world still matches the state the human reviewed. If it drifts, the proposal reaches RevalidationFailed and no action fires.

---

## Going deeper

The state-machine framing here is deliberately strict. In practice, your proposal storage might be a Supabase table with a `status` column and a `CHECK` constraint that only allows valid transitions — a lightweight way to enforce the machine at the database layer rather than trusting application code to do it correctly under load or error conditions.

For the Interpret estate specifically, the most important design conversation to have early is which of the GEG panel's five or six core mutation operations are genuinely re-archivable as two-way-door mitigated. Biometric records are the hardest case: GDPR/CCPA right-to-erasure creates genuine pressure to hard-delete, which is irreversible. The resolution is not to make hard-delete agent-callable — it is to keep hard-delete as a scheduled, human-reviewed purge job, and to give the agent only soft-delete as a tool. The compliance obligation and the safety obligation are not in conflict if the architecture separates the two operations.

On payment reversibility: most incentive platforms used in the panel research space do have hold/release or pre-authorization primitives — they are just not always exposed or used. Surfacing this conversation with the vendor, and using those primitives, is worth the integration effort because it converts what would otherwise be an irreversible agent action into a mitigated one, reducing the scrutiny burden on every future proposal of that type.

Finally, rollback plans should be tested, not just written. A quarterly runbook drill where an operator actually executes a rollback against a staging environment — starting from the audit record, following the rollback plan, confirming the inverse state — is the only way to know the plan is real. A rollback plan that has never been run is a hypothesis, not a safety net.
