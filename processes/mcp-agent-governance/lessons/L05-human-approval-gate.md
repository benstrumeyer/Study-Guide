# The Human-Approval Gate — Propose, Review, Approve/Decline, Execute, Audit

> For anything destructive or participant-facing the agent proposes and a human disposes — decline-before-execute is the whole thesis.

**Tier:** Intermediate · **Lesson handle:** A written proposal template (what, to whom by ID, why, rendered human-readable effect) plus a two-column decision log showing one approved and one declined action, with audit entries for both outcomes.

---

## Intuition

Imagine you hired a new contractor and gave them a key card to your office. Smart contractor. Efficient. But you didn't give them a scope of work — you just said "handle things." One afternoon, while you're in a client call, they decide the filing cabinet labelled "GEG Participants — PII" looks disorganized and starts reorganizing it. They mean well. But you never said yes. You didn't even know it was happening. And if something goes missing, you can't prove whether they touched it or not.

That is exactly what an unguarded AI agent does. It has credentials. It can reach your CRM, your incentives platform, your survey tool. When an analyst asks it to "send the follow-up incentive to the wave-two completers," the agent, without a gate, just... does it. It fires API calls. It moves money. It emails real people. The analyst assumed it would ask first. It did not.

The human-approval gate is the structural fix. It converts the agent from an actor into a drafter. The agent still does the reasoning — it figures out which participants qualify, what amount they're owed, why, and exactly what API call it would make. But it stops there and surfaces a structured proposal. A human — specifically, the person who owns the vendor relationship and the participant data — reads that proposal and decides: yes, do it, or no, don't. Only after an explicit approval does anything execute. This is the PanelOps and Shellphone "decline-before-execute" principle, and it is not a UX nicety. It is the only architecture that makes an AI agent safe to run near real, consented, COPPA-adjacent participant PII without hiring a full-time auditor to watch it.

The key insight is that the gate is not friction for its own sake. It is calibrated friction. Safe reads — pulling aggregate counts, generating reports, looking up a participant's survey status by ID — flow freely. The gate only activates on the class of actions that could harm a person, move money, modify a record, or trigger a participant-facing communication. That calibration is what makes the system usable rather than just safe.

---

## What's actually happening

### The five-step loop

Every guarded action travels through five discrete phases. They are not optional and they are not reorderable.

**Propose.** The analyst makes a natural-language request ("send wave-two incentives"). The agent translates this into a concrete, structured action: tool name, parameters, the set of participant IDs it will affect, the dollar amount, the delivery method. It renders this in plain English so a non-technical reader can understand it without reading JSON. It does not execute. It emits a proposal object and blocks.

**Human reviews.** The proposal arrives at the human approver — the operations owner, the person whose name is on the vendor contracts. She reads it. The proposal must be self-contained: it cannot require her to trust the agent's own summary, look something up elsewhere, or understand the agent's internals. Everything she needs to make the decision is right there. She can approve or decline in seconds.

**Approve or decline.** She clicks one button, or types a decision, or sends a signal through whatever interface the gate exposes. This is an explicit, deliberate act. There is no "approve by default after 10 minutes." Silence is not consent.

**Execute.** On approval, the MCP server — not the agent, not the model — executes the action. The server has the credentials. It assembles any PII it needs server-side (the model never saw the actual email addresses — only IDs). It makes the API calls. If anything fails mid-execution, the failure is recorded but the approval is not silently retried. A failure is a new event requiring attention.

**Audit.** Every branch of every proposal writes to the audit log: the proposal itself, who reviewed it, the decision, the timestamp, and the outcome. A declined proposal writes to the log. A failed execution writes to the log. Nothing is ephemeral.

### The proposal as a contract

A well-formed proposal has a specific anatomy. It must answer: what action is being requested, against which participants (by stable IDs, not names), what the rendered human-readable effect is ("send $15 Tango card to 47 participants from wave-two cohort"), why the agent believes this is correct (what rule or analyst instruction triggered this), and what is irreversible about it. The irreversibility field matters: "send email" is harder to undo than "mark record as pending." The human should know what they're committing to before they approve.

The proposal must not contain raw PII. Names, emails, phone numbers do not travel through the model or appear in the proposal text. The proposal says "47 participants matching filter: wave=2, status=complete, incentive_status=unpaid" and lists their opaque IDs. The MCP server holds the mapping. When execution is approved, the server resolves IDs to contact details server-side and makes the calls. This is the boundary: the model reasons over identifiers and counts, PII is assembled where the model cannot see it.

### Calibrated friction: what goes through the gate and what does not

Not every tool call needs a human in the loop. Read-only tools — fetch participant count by cohort, get a survey completion rate, pull a wave's aggregate demographic breakdown — are safe to execute immediately. They cannot harm anyone. They do not touch participant-facing systems. They do not move money. Gating them would make the system unusable without adding safety.

The gate activates on the class of actions that share at least one of these properties: they modify a record, they trigger outbound communication to a participant, they move or commit funds, they delete or archive data, or they involve data that, if leaked, would embarrass or harm someone. The rule is not "gate everything" — it is "default-allow reads, default-gate writes and participant-facing actions." This is the same instinct as least-privilege, applied to runtime behavior rather than tool provisioning.

### The non-technical owner is the human at the gate

This architecture is designed specifically for the person who owns the integration estate but does not read code. She does not need to understand how the agent constructed the proposal, what API it is calling, or what OAuth token it will use. She needs to understand what will happen in the real world if she clicks approve. The proposal's job is to make that legible in plain English. Her job is to apply business judgment: does this match what was authorized, is the scope right, does the timing make sense, does something feel off? Those are not technical questions. They are operational questions she is already qualified to answer.

This is the actual differentiator. Most "AI + integrations" pitches put the human in a position of trusting the agent's own summary and hoping it did the reasoning correctly. The gate inverts that: the agent does the reasoning and presents it, but the human signs off. The agent drafts; the human signs. The agent cannot unilaterally execute anything in the guarded category, regardless of how confident it is.

---

## The workflow (copy this)

```
1. Analyst submits request (natural language)
2. Agent resolves request to a structured action plan
3. Agent calls the guarded tool on the MCP server
4. MCP server:
   a. Classifies action as read (unguarded) or act (guarded)
   b. For reads: executes immediately, logs, returns result
   c. For acts: constructs proposal object, persists to proposal store, returns PENDING
5. Gate surfaces proposal to human approver (UI, Slack, email — any channel with auth)
6. Human approver reviews proposal (no PII in proposal; IDs + rendered effect only)
7. Human approver submits decision: APPROVE or DECLINE
8. MCP server receives decision:
   a. APPROVE: re-validates state (see L06), assembles PII server-side, executes, records outcome
   b. DECLINE: records decline with reason, nothing executes
9. Audit log receives a record for every branch (proposal created, decision made, outcome)
10. Agent receives result and relays to analyst (approved+executed / declined / failed)
```

### The sequence, end to end

```mermaid
sequenceDiagram
    participant Analyst
    participant Agent as Agent (MCP client)
    participant Server as MCP Server (scoped tool)
    participant Approver as Human Approver (owner)
    participant Audit as Audit Log

    Analyst->>Agent: "Send wave-two incentives"
    Agent->>Server: call send_incentives(cohort=wave2, status=complete)

    alt Safe read (unguarded)
        Agent->>Server: call get_completion_count(cohort=wave2)
        Server-->>Agent: {count: 47}
        Server->>Audit: LOG read | tool=get_completion_count | result=count:47
        Agent-->>Analyst: "47 participants completed wave two"
    else Guarded act
        Server-->>Agent: PROPOSAL_PENDING {id: "prop-8821", effect: "Send $15 Tango card to 47 participants [IDs omitted]", reason: "wave=2 complete incentive_status=unpaid", irreversible: true}
        Agent-->>Analyst: "Proposal created — awaiting your approval"
        Server->>Approver: Surface proposal prop-8821 (rendered plain-English, no PII)
        Server->>Audit: LOG proposal_created | id=prop-8821 | tool=send_incentives

        alt Approved
            Approver->>Server: APPROVE prop-8821
            Server->>Audit: LOG decision | id=prop-8821 | decision=APPROVE | by=owner@interpret.com
            Server->>Server: Resolve IDs to contact details (server-side, PII never leaves)
            Server->>Server: Execute API calls to incentives platform
            Server->>Audit: LOG outcome | id=prop-8821 | status=SUCCESS | affected=47
            Server-->>Agent: {status: "executed", affected: 47}
            Agent-->>Analyst: "Incentives sent to 47 participants"
        else Declined
            Approver->>Server: DECLINE prop-8821 reason="wrong wave, check filter"
            Server->>Audit: LOG decision | id=prop-8821 | decision=DECLINE | reason="wrong wave, check filter"
            Server-->>Agent: {status: "declined", reason: "wrong wave, check filter"}
            Agent-->>Analyst: "Proposal declined: wrong wave, check filter"
        end
    end
```

*Every branch — approved, declined, and safe reads — terminates in an Audit Log write. PII is assembled server-side only on execution, never exposed to the model or the proposal surface.*

---

## Produce the artifact

Write two documents:

**1. A proposal template** (fill it in for a realistic Interpret scenario — e.g., sending a follow-up screening invite to 23 participants in a specific cohort):

```
PROPOSAL ID: prop-XXXX
ACTION: [tool name in plain English]
SCOPE: [N participants, described by filter — no names, no emails]
PARTICIPANT IDs: [list of opaque IDs]
RENDERED EFFECT: [one sentence a non-technical reader can evaluate, e.g., "Send screening invite email to 23 participants in the Q3-Gaming cohort who completed wave 1 but have not yet been invited to wave 2"]
TRIGGERED BY: [analyst request or rule that caused this]
IRREVERSIBLE: [yes/no — explain why]
WHAT HAPPENS IF YOU APPROVE: [concrete outcome]
WHAT HAPPENS IF YOU DECLINE: [nothing executes; proposal logged as declined]
```

**2. A two-row decision log** showing one approved and one declined action, each with the corresponding audit entry (timestamp, decision, actor, outcome or decline reason).

The template and log together should demonstrate that a non-technical owner could review a proposal, make the right call, and know what the audit trail proves — without reading any code.

---

## Pitfalls

**Approval by exhaustion.** If the gate fires on every action including harmless reads, the human approver learns to approve reflexively without reading. The gate loses all value. Calibrate aggressively: only the actions that meet the harm criteria get gated. Protect the approver's attention by spending it only when it matters.

**Proposals that require trust in the agent's summary.** A proposal that says "send incentives to the right participants" is useless. The human cannot verify it. A good proposal shows the filter logic, the count, and the IDs. If the filter is wrong, a careful reviewer can catch it. If the proposal hides the filter, all they can do is guess.

**No expiry on proposals.** A proposal approved two days after it was created may execute against a different world than the one it described. Proposals must expire. If the approver misses the window, the proposal lapses and the analyst re-submits. See L06 for confirm-time revalidation — expiry is the first line of defense; revalidation at execution time is the second.

**Decline without a reason.** A decline that says "declined" and nothing else wastes the loop. The analyst doesn't know what was wrong, the audit log doesn't capture the reasoning, and the same bad proposal may get re-submitted. Require a reason field on declines. Make it easy to fill in.

**The approver is also the analyst.** If the same person who requested the action is also the one approving it, the gate provides no independent check. In a small team this is sometimes unavoidable, but it should be flagged in the audit log and reviewed periodically. The gate's value is in the separation of requester and approver.

**Silent execution on "technical" actions.** Teams sometimes decide that "technical" actions like schema migrations or webhook reconfiguration don't need the gate because they're not participant-facing. Wrong. A misconfigured webhook can silently drop incentive confirmations. A schema change can break the ETL that feeds participant status. These are operational risks that the owner cares about. Technical actions that touch integration plumbing belong in the gate too.

---

## Terms used

**Proposal** — A structured, human-readable description of an action the agent wants to take, including scope, effect, and participant IDs, emitted before any execution occurs.

**Proposal ID** — A stable, unique identifier for a specific proposal. Referenced in the audit log through its entire lifecycle: created, reviewed, decided, executed or declined.

**PENDING** — The status of a proposal after it has been emitted and before the human approver has made a decision.

**Approve / Decline** — The two terminal decisions a human approver can make on a proposal. Approve triggers execution; Decline records the refusal and stops the action.

**Guarded action** — Any tool call that modifies data, triggers participant-facing communication, moves funds, or has irreversible effects. Requires a proposal and human approval before execution.

**Unguarded action** — A safe read-only tool call (aggregate counts, status checks, report generation) that executes immediately without a proposal.

**Calibrated friction** — The design principle that the gate should fire on guarded actions only, not all actions, so the human approver's attention is spent where it matters and the system remains usable.

**Server-side assembly** — The practice of resolving opaque participant IDs to actual PII (emails, names) only inside the MCP server, at execution time, after approval, so the model and the proposal surface never see raw PII.

**Proposal expiry** — A time limit after which an unactioned proposal lapses and cannot be approved. Prevents stale approvals from executing against changed state.

**Decline reason** — A required field on a declined proposal capturing why the approver said no. Recorded in the audit log and returned to the agent.

**Audit log** — An append-only record of every proposal lifecycle event: creation, decision, execution outcome, or decline. Written on every branch, including declines and failures.

---

## Going deeper

The gate pattern described here is isomorphic to code review in software engineering: a developer (the agent) proposes a change, a reviewer (the human approver) inspects it, and only after approval does it merge (execute). The analogy is useful for explaining the pattern to technical stakeholders, but it has a sharper edge in the PII context: unlike a bad code merge, sending an email to the wrong 200 participants cannot be reverted by a git command.

Think carefully about the proposal surface's attack surface. The proposal is shown to a human approver, which means it is rendered in some UI. If the proposal can contain attacker-controlled text (e.g., from a field the agent read from a participant record), it could display misleading information to the approver — a form of prompt injection at the review surface. Proposals should be constructed from trusted internal data (IDs, filter parameters, counts) rather than passed-through free text from external sources.

Consider what "explicit approval" means in your implementation. A Slack message with a thumbs-up reaction is not explicit approval — it is ambiguous, repudiable, and hard to log cleanly. A signed action with a user identity token, a timestamp, and a proposal ID, written to the audit log via an authenticated POST, is explicit approval. The channel matters less than the authentication and the log fidelity.

For teams running multiple agents across multiple tools (incentives, CRM, survey, video rescreening), the gate should be centralized, not per-agent. If each agent has its own approval UX, the owner is managing five different inboxes and five different audit logs. A single proposal inbox and a single audit log, keyed by proposal ID and tagged by agent and tool, is operationally tractable. It also means a single place to look when something goes wrong — which is the only place the owner wants to look.

The gate is most valuable not when it catches bad actions (though it will), but when it builds the evidence base that no bad actions occurred. The audit log of declined proposals is as important as the log of executed ones. When a regulator, a client, or an internal auditor asks "did your agent ever send communications to unqualified participants?" the answer is not "we trust the agent" — it is "here are every proposal it submitted in that category, here is every decision, and here is every execution record. Nothing executed without a human sign-off." That is the operational posture the owner needs to be able to defend. The gate makes it possible.
