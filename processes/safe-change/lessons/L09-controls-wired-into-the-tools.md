# Controls Wired Into the Tools: The Human-Approval Gate

> Making the safe path the default — least-privilege scopes, a decline-before-execute approval gate, and an append-only audit log that captures every action for detection and for the auditor.

**Tier:** Expert · **Lesson handle:** A design sketch of a human-approval gate for one real action in Interpret's glue stack — including the diff/payload preview, affected-count, required pre-snapshot, and the append-only audit log entry it produces whether the human approves or declines.

---

## Intuition

Imagine you hired a very capable contractor to renovate a room in your house. They know what to do. They work fast. But left alone, they'll start cutting walls the moment they read the plan. You don't want a contractor with discipline — you want a contractor who physically cannot cut a load-bearing wall without first showing you a diagram and waiting for your signature. The signature isn't bureaucracy. It's a load-bearing process of its own.

That is what this lesson is about. Every lesson in this guide has taught you a discipline: read before you write, snapshot first, roll back before you roll forward, run premortems, require a second pair of eyes. Discipline is fragile. It relies on the person in the chair remembering, caring, and not being in a hurry at 4:45 on a Friday. The expert move is to stop relying on memory and wire the controls into the tooling itself. When the tool simply will not execute a destructive or participant-facing action until a human has seen the diff and said yes — you have converted a discipline into a default. Defaults survive Fridays. Disciplines don't.

For Interpret, the stakes are specific. The GEG panel contains real, consented, verified people — some minors with COPPA exposure. A script that bulk-updates consent flags, a sync job that overwrites incentive payment records, an agent that purges a cohort from the survey tool's audience list: any of these can run in under a second and produce damage that takes weeks of forensics to characterize. The approval gate is not there to slow the work down. It is there to make the dangerous 5% of actions visible before they land, while the safe 95% flows uninterrupted.

---

## What's Actually Happening

**Least privilege is the first control layer.** Before you even think about gates, you reduce the surface area every agent and script can touch. An API key that can read survey responses should not also be able to delete participants. An OAuth token that syncs incentive records should not have the scope to trigger a payment. The principle is simple: grant the minimum permissions required to do the job, and nothing more. In practice this means creating role-specific credentials in whatever SaaS tools you're integrating — a read-only reporting key, a write-scoped sync key that is never the same credential as the admin key. When an agent escapes (runs the wrong logic, gets confused by a malformed webhook payload, is fed bad input by an upstream change), least privilege limits the blast radius automatically. The agent can only do what its key allows. If it only has read, it cannot destroy.

**The approval gate is the second control layer — and the synthesis of every earlier lesson.** Here is what the gate operationalizes, each in turn:

- *Read-before-write (L03):* The gate cannot show a diff without first reading the current state. It forces the observation step.
- *Rollback-first (L04):* The gate's pre-condition is that a snapshot or rollback reference exists. It will not show the "approve" button until it can confirm the snapshot is there and verified.
- *The two-person rule (L08):* The gate is literally a two-person rule wired in. The agent proposes; the human approves. Neither alone can execute.
- *Metrics awareness (L06):* A well-built gate shows the affected-count alongside the diff — "this will modify 4,812 participant records" — because that count is the signal that tells the approver whether the proposed blast radius is expected or alarming.

The gate works by classifying every proposed action against two questions: Is it participant-facing? Is it destructive or difficult to reverse? If the answer to either is yes, the action is held. The gate renders a payload preview (what will be sent or changed), an affected-count (how many rows, records, or people), and the rollback reference (snapshot ID, backup location, or prior-state hash). A human — ideally the person who owns the relevant integration or data domain — sees all three and makes an explicit decision. The decision itself, along with the full payload and the human's identity, is written to the audit log before execution begins. If the human declines, the block is also logged. Nothing about the gate's behavior is invisible.

**The audit log is the third control layer — and the common sink.** An append-only log is a log that can be written to but not overwritten or deleted through normal application paths. It is the difference between "we can reconstruct what happened" and "we think something happened but we're not sure." Every action that flows through the gate — approved, declined, auto-executed (safe path) — produces a structured log entry: timestamp, actor (human or service identity), action type, payload hash, affected-count, rollback reference, and outcome. This log serves two audiences simultaneously: the detection audience (the on-call engineer who sees an anomalous spike in participant-record mutations at 2 a.m.) and the auditor audience (the compliance officer, the client, the regulator who needs to know what touched PII and when). Building the audit log append-only means that even if a bad actor compromises the application, they cannot erase what they did. The log tells the story regardless.

**The honest tradeoff.** A gate on every action is not the goal. A gate on every action produces alert fatigue, slows the team, and trains people to click "approve" without reading — which is worse than no gate at all because it creates the illusion of oversight without the substance. The calibration is: gate the dangerous 5%, let the safe 95% flow. The classification logic — what counts as participant-facing, what counts as destructive — is the hardest engineering decision in this lesson. Get the classification wrong in one direction and you block reads, which is useless friction. Get it wrong in the other direction and you wave through a bulk-delete because it looked like a read. Define the classification criteria explicitly, write them down, and review them after every near-miss.

---

## The Workflow (Copy This)

```
1. DEFINE the classification criteria
   - Participant-facing: any action that modifies a record tied to a real GEG member (consent, profile, payment, survey assignment, biometric data)
   - Destructive: any action that deletes, overwrites, or bulk-updates records with no trivially available undo
   - Everything else: read-only, idempotent inserts to append logs, non-participant configuration

2. ASSIGN least-privilege credentials per integration role
   - Reporting agents: read-only scopes only
   - Sync agents: write scopes scoped to their specific table/object, never admin
   - No agent shares the admin credential

3. BUILD the gate as a wrapper around the execution layer
   - Agent proposes action (structured payload, not a free-form string)
   - Gate classifies: participant-facing OR destructive?
   - If NO: execute with least-privilege credential, write to audit log, done
   - If YES:
       a. Gate reads current state (dry-run / count query)
       b. Gate verifies rollback reference exists and is recent
       c. Gate renders: diff/payload preview + affected-count + snapshot ID
       d. Gate holds — waits for human decision
       e. Human approves or declines (identity captured)
       f. Log the decision BEFORE executing
       g. If approved: execute, log outcome
       h. If declined: block, log block, done

4. MAKE the audit log append-only
   - Application can write, never delete or update rows
   - Log includes: timestamp, actor, action_type, payload_hash, affected_count, rollback_ref, outcome
   - Store in a separate data store from the application's operational tables (separate Supabase schema, a write-once S3 bucket, or a purpose-built log sink)
   - Alert on unexpected gaps or log volume anomalies

5. TUNE the classification over time
   - After every near-miss or false positive, review the criteria
   - Gate fatigue (humans approving without reading) is a signal the gate is over-classifying
   - Silent failures are a signal the gate is under-classifying
```

---

## The Approval Gate in Motion

```mermaid
flowchart TD
    A([Agent proposes action]) --> B{Destructive or\nparticipant-facing?}
    B -- No --> C[Execute with\nleast-privilege credential]
    C --> D[(Append to audit log\nactor · action · outcome)]
    B -- Yes --> E[Gate reads current state\ndry-run · count query]
    E --> F{Rollback reference\nexists and verified?}
    F -- No --> G[BLOCK: no snapshot\nLog: blocked — no rollback ref]
    F -- Yes --> H[Gate renders preview\ndiff · affected-count · snapshot ID]
    H --> I{Human decision}
    I -- Decline --> J[BLOCKED\nLog: declined by human · identity · payload hash]
    I -- Approve --> K[Execute with\nleast-privilege credential]
    K --> L[(Append to audit log\napprover · action · payload hash · outcome)]
    G --> D
    J --> D
    L --> D
```

*The audit log is the common sink for every path — approved, declined, blocked, and auto-executed — making silence itself an anomaly worth investigating.*

---

## Produce the Artifact

Design a human-approval gate for one concrete action in Interpret's glue stack. A good candidate: **bulk-update consent status for a GEG cohort** (e.g., marking 200 participants as having withdrawn consent after a COPPA review).

Your sketch must include all of the following as a written design document (prose + a simple table or structured list is fine — no need to write production code):

1. **Classification verdict.** State why this action is participant-facing and/or destructive. One sentence each.

2. **Least-privilege credential.** What scope does the executing agent need? What scope must it NOT have? Name the integration (e.g., "the CRM hub's participant-management API") and the difference between the write scope and the admin scope.

3. **Pre-gate read step.** What query or dry-run does the gate run to compute the affected-count and produce the diff preview? What does the preview show? (Example: "current_consent_status: active → proposed: withdrawn for participant IDs [list or count]")

4. **Rollback reference.** What snapshot does the gate require before it will show the "approve" button? How was it taken and where does it live?

5. **Gate UI (described, not built).** What does the human see? Three fields minimum: diff/payload, affected-count with a note if it's outside the expected range, snapshot confirmation.

6. **Audit log entry.** Write out a single example log row — every field — for both the "approved" and "declined" paths.

7. **Classification edge case.** Identify one action in the same integration that would NOT trigger the gate (safe path) and explain why. This tests that you have not over-gated.

---

## Pitfalls

**Approval theater.** The gate shows a wall of JSON that a non-technical approver cannot parse, so they click approve to make it go away. The gate must render human-readable diffs — field names the owner recognizes, counts in plain English ("200 participants"), not raw UUIDs. If the approver cannot understand the preview, the gate is useless.

**Gating the reads.** If your classification logic accidentally captures read-only queries, you have broken the team's workflow for no safety gain. Reads must flow freely. Only mutations and participant-facing actions are held.

**Orphaned approvals.** The human approves, the execution fails (network timeout, downstream API error), and nobody notices because the audit log says "approved" but the action never completed. The log must capture the outcome separately from the approval — "approved + executed successfully" and "approved + execution failed" are different log entries.

**Stale rollback references.** The gate checks that a snapshot exists but not that it is recent. A two-week-old snapshot passes the gate check, the action runs, and the rollback restores a state that is two weeks out of date — which may be worse than the problem you were fixing. Gate the recency of the snapshot, not just its existence. Define "recent" for your data's rate of change.

**The bypass hatch.** Engineers, under deadline pressure, add a flag to skip the gate ("--force", "--no-approval"). Once the hatch exists, it will be used in the wrong moment. If you must build an emergency bypass, require two-factor authentication and make the bypass itself a highly visible log entry that triggers an alert.

**Alert fatigue from over-classification.** If the gate fires on 40% of actions, people stop reading approvals. Tune aggressively. The gate should feel rare and meaningful — a signal that something consequential is about to happen, not background noise.

---

## Terms Used

**Least privilege** — The principle that a credential, agent, or process is granted only the minimum permissions needed to perform its specific function, and nothing beyond that.

**Approval gate** — A control point in an automated workflow where the system holds execution of a classified action until a named human has reviewed the proposed change and made an explicit decision to proceed or block.

**Decline-before-execute** — The default posture of the approval gate: the action is blocked until approved, not executed until blocked. Inaction is safe; action requires affirmative consent.

**Append-only audit log** — A log where records can be added but not modified or deleted through normal application paths, ensuring a tamper-evident history of every action.

**Payload preview** — The gate's rendering of what the action will actually do — the specific fields, values, and records that will change — shown to the human approver before execution.

**Affected-count** — The number of records, participants, or objects that the proposed action will touch, surfaced at the gate to make blast radius concrete and visible.

**Rollback reference** — A pointer to the verified snapshot, backup, or prior-state record that the team can use to undo the action if execution produces unexpected results.

**Classification criteria** — The explicit, written rules that determine whether a proposed action is routed through the gate (participant-facing or destructive) or executed directly (safe path).

**Alert fatigue** — The condition where an alert or gate fires so frequently that the human recipients stop reading carefully and begin dismissing them reflexively, defeating the control's purpose.

**Scope** — The set of permissions attached to an API credential or OAuth token; limiting scope to what is needed is the mechanical implementation of least privilege.

---

## Going Deeper

The approval gate described here is the architectural pattern behind the PanelOps pitch: least-privilege agent tool access plus a human-approval gate before any participant-facing or destructive action plus a full audit log. It is also the same pattern that mature financial systems use for wire transfer approval, that healthcare systems use for bulk patient-record updates, and that cloud infrastructure teams use for production database migrations. The pattern is not new. What is new, in the context of AI-generated glue code, is that it becomes load-bearing: when an LLM agent can propose and execute actions across five integrated SaaS tools in seconds, the approval gate is no longer a nice-to-have safety layer. It is the difference between "AI makes us faster" and "AI makes us faster at creating undetected damage."

For Interpret's specific context, the most important tuning work is defining "participant-facing" precisely enough that the GEG's consent, payment, and biometric data are always gated, while the background sync jobs that refresh non-PII configuration data flow freely. That definition will evolve as the integration estate grows. Treat it as a living document, review it after every incident or near-miss, and version-control it alongside the gate code.

The audit log's second superpower — beyond detection — is that it makes the system legible to the people who own the data without requiring them to read code. When the operations leader who owns the GEG can open the audit log and see, in plain language, every action that touched a participant record in the last 30 days — who approved it, what it changed, whether it succeeded — she has operational visibility without needing a developer to explain it. That is the outcome this entire guide has been building toward: not a safer developer experience, but a system that the data's owners can trust and verify independently.
