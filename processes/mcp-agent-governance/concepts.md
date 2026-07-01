# MCP & Agent Governance — Least Privilege, Human-Approval Gates & Audit

When you wire an AI agent into your integration estate, you are not adding a clever search box — you are onboarding a new actor and handing it credentials. **An agent is not a feature you add to your integration estate — it is a new actor you give credentials, and the only version of it a non-technical owner can trust near real participant PII is one that can touch the narrowest surface that does the job, can propose but never unilaterally execute anything destructive or participant-facing, and leaves an audit trail so complete that convenience never once beat it.** Every rung of this guide builds one more layer of that trust, from understanding what an agent actually is to governing an entire agent estate by design rather than by vigilance.

```mermaid
flowchart TD
    A[Agent / MCP Client] -->|calls tool| B{MCP Server}
    B -->|safe read| C[Return ID / Aggregate]
    B -->|sensitive read| D[Return PII — server-side only]
    B -->|action tool| E[Emit Proposal]
    E --> F[Human Review Gate]
    F -->|approved| G[Revalidate Preconditions]
    G -->|pass| H[Execute + Audit Log]
    G -->|fail| I[Reject — state drifted]
    F -->|declined / timed-out| J[Proposal closed — Audit Log]
    H --> K[Outcome recorded — Audit Log]
```
*Overview: every agent action flows through the MCP server, the human gate, and the audit log — never directly from model to participant data.*

---

## Rung 1 — Beginner: What an Agent Actually Is — a New Actor With Your Credentials

**Cluster: An agent is a non-human user you handed the keys to, not a smarter search box**

In the Model Context Protocol, an MCP server exposes a typed catalog of tools and resources; an MCP client — the model running inside your agent — reads that catalog, decides which tools to call, and fires them with arguments it chose. From every downstream system's perspective (your CRM, your payment platform, your survey tool), the call arrives authenticated, authorized, and indistinguishable from a human clicking a button. The governance question is therefore never "is the AI smart enough?" It is "what is this actor allowed to touch, what can it do, and who is accountable when it acts?" The agent is a principal in your security model the same way a contractor you onboarded is — except it acts at machine speed, never gets tired, never second-guesses itself, and will not spontaneously refuse an action because it feels wrong.

Ground that in Interpret's estate and the picture sharpens. The Good Entertainment Group's CRM hub sits at the center, with satellites for incentives and payments, behavior and profile data, survey tooling, customer service, and video rescreening with biometric capture. An agent wired over that estate with broad credentials — the kind Lovable or Cursor generates by default, because service-role credentials are the path of least resistance — can read every participant record, trigger a payment sweep, send emails to a minor's guardian, and delete a rescreen session. That is not an AI assistant; that is a breach waiting to happen, identical in risk profile to handing a brand-new contractor a master key to every building on day one. The rest of this guide is the responsible alternative.

**Handle:** Write a one-paragraph "actor charter" that names the agent as a principal, lists the systems it sits over (CRM hub and each satellite by name), and closes with the single sentence the non-technical owner must be able to believe about what the agent can and cannot do unilaterally.

---

## Rung 2 — Beginner: Read vs Act — the Two Tool Categories That Govern Everything

**Cluster: Tools that only look are cheap; tools that change the world or touch a person are not**

Every MCP tool in your estate falls into one of three buckets, and the bucket determines how much caution surrounds it. Safe reads return identifiers and aggregates — a panelist ID, a count of completions, a status enum — and they change nothing in the world; you can call them freely and repeatedly without consequence. Sensitive reads return PII — a home address, a phone number, a guardian email — and though they change nothing, they are not safe, because the moment PII enters the model's context window it can be logged by the provider, echoed in an error message, or used to re-identify a participant. Action tools mutate state, move money, send communications, or schedule a human interaction; they change the world and they touch real people. The naive instinct is "reads are safe, writes are not," but the correct instinct for a consented-panel agency is "safe reads are safe, sensitive reads need protection, and actions need a gate."

Apply that taxonomy to Interpret's estate and it becomes a practical coordinate system. "How many panelists in cohort X completed the wave-3 survey?" is a safe read — return a count, done. "Pull panelist 4471's phone number" is a sensitive read — PII is moving and should never cross into model context. "Send panelist 4471 her incentive payment" is an action — it moves money, it is participant-facing, it cannot be easily undone. The danger of the agent scales exactly along that spectrum, from safe-read (near zero) to sensitive-read (moderate, must be controlled) to participant-facing action (high, must be gated). Everything downstream in this guide is calibrated friction applied to the right bucket.

**Handle:** List ten plausible agent tasks over Interpret's estate and tag the tool each would call as safe-read, sensitive-read, or action. Circle the three tasks you would least want to see execute without a human in the loop.

---

## Rung 3 — Novice: Least Privilege — the Narrowest Tool Set That Does the Job

**Cluster: Default-deny: the agent gets exactly the tools the task needs and not one more**

Least privilege for agents has a specific meaning: you do not expose the full API and rely on a system prompt to say "don't call the delete endpoint." You expose a hand-picked, minimal tool list, and everything else is simply absent — not forbidden by instruction but physically uncallable because the model's tool catalog does not contain it. This distinction matters enormously. Prompt-level restrictions are soft; the model can reason past them, a future model update can change behavior, and a jailbreak or injection can remove the guard. A tool that is absent cannot be called regardless of what the model is told or told to do. The AI-generated-glue reality at most agencies — code scaffolded in Lovable, Cursor, or Copilot using service-role credentials because that is the fastest path to working — produces the opposite of this: a broad surface that must be hardened before it can be trusted near GEG participant data.

Imagine the capability surface as a map across Interpret's domains. The Panel domain, used for record lookup and cohort queries, gets a safe-read tool that returns participant IDs and completion counts and nothing else. The Fielding domain, used for scheduling and invitations, gets propose-only action tools — the agent can draft an invite but cannot send it. The Reporting domain gets read-only aggregate tools with suppression rules baked in. The Ops domain gets a narrow set for monitoring job status. Each tool earns its place with a one-line justification: "this agent needs this tool because the task requires it, and the task cannot be done without it." Removing any tool from that list costs nothing and shrinks the breach surface. That is the design act, and it should happen before the first line of integration code is written.

**Handle:** Draw the least-privilege capability surface for one concrete agent over Interpret's estate — four domain boxes (Panel, Fielding, Reporting, Ops), the specific tools inside each, and a one-line justification per tool explaining why the agent's job requires it.

---

## Rung 4 — Novice: Keep PII Out of Model Context — IDs, Aggregates, Server-Side Assembly

**Cluster: The model reasons over identifiers and counts; PII is assembled where the model can't see it**

The single most important data-safety design move for an agent over a consented panel is this: raw PII never enters the model's context window. The model reasons over stable identifiers and aggregates — `panelist_id: 4471`, `cohort_count: 312`, `status: completed` — and when an action genuinely requires a contact detail (send a payment, deliver a rescreen invite), the MCP server assembles that payload server-side from the ID. The model says "pay panelist 4471"; the MCP server looks up the bank routing number internally and executes; the routing number never round-trips through the model. This pattern eliminates an entire class of risk: LLM provider logging, prompt injection that exfiltrates context, error messages that echo back a field value, and re-identification through composed queries. It requires that tools be designed around IDs rather than around rows — more upfront engineering than dumping a database record into context, but the gap closes fast against the alternative's exposure.

For Interpret's GEG the stakes make this non-negotiable rather than merely prudent. The panel includes real paid people whose home addresses and payment details are stored; it includes COPPA-covered minors whose guardian contact information is under regulatory protection; it includes biometric video of real faces. When the owner can honestly say to a participant, a client, or a regulator "the AI never saw your address, never saw your child's contact information, never processed your biometric data in its context" — that sentence is only true if the server-side assembly pattern was enforced at the tool layer, not promised in a system prompt. The tradeoff is real: server-side assembly means each action tool is a purpose-built function rather than a generic "call this API with these arguments," and that is more design work. That work is the correct price.

**Handle:** Choose one participant-facing action tool — for example, "send rescreen invite." Write its contract: what identifiers go in as arguments, what the MCP server looks up internally without returning to the model, what the model receives back as confirmation, and a one-line statement proving no PII crossed the model boundary.

---

## Rung 5 — Intermediate: The Human-Approval Gate — Propose, Review, Approve/Decline, Execute, Audit

**Cluster: The agent proposes; a human disposes; nothing destructive or participant-facing fires unattended**

The human-approval gate is the thesis of responsible agent design stated as a mechanism: for any action tool that is destructive or participant-facing, the agent does not execute — it emits a structured proposal, and execution is blocked until a human reviews and explicitly approves or declines. The loop has five steps and they must all be present: propose (agent emits a structured record of what it wants to do, to whom by ID, why, and the human-readable effect); review (a human reads the proposal in a UI that renders the effect clearly); approve or decline (a single explicit decision, not an implicit timeout); execute (the MCP server acts on the approved proposal, atomically); audit (the full cycle is recorded immutably). Skipping or collapsing any step returns you to "agent acts unilaterally," which is precisely the breach-waiting-to-happen you are trying to prevent. The gate is what converts the agent from a liability into a tool the non-technical owner can trust.

In Interpret's estate the gate fires on the actions that matter most: sending 1,200 incentive payments after a survey wave closes, emailing a rescreen invitation to a minor's guardian, deleting a panelist record that was created in error. Safe reads and aggregate reports flow without a gate — calibrated friction, not friction everywhere, because friction applied uniformly teaches people to click through it without reading. The owner is the protagonist of the gate story. She does not need to understand how the MCP server works internally. She needs to see a proposal that renders the effect in plain language ("send $15 Visa to 1,200 panelists in cohort Wave-3-Q2, estimated cost $18,000"), make a decision in five seconds, and know that nothing fires until she does. That is how a non-technical owner stays in control of an agent she did not build and cannot inspect.

**Handle:** Write the proposal schema for one destructive action — for example, "bulk incentive payment sweep." Include every field a human needs to make an approve/decline decision in five seconds: action type, affected count, affected IDs (or cohort identifier), human-readable effect, estimated cost or consequence, expiry time, and the agent's stated reason. Add a note on what must not appear in the schema (raw PII).

---

## Rung 6 — Intermediate: Confirm-Time Revalidation — the World Can Change Between Propose and Execute

**Cluster: Approval is permission to act on the state you reviewed, not a blank check on stale facts**

There is a gap between the moment an agent emits a proposal and the moment a human approves it and the MCP server executes. That gap can be seconds; it can be hours if the approver is in a meeting. During that gap the world moves. A panelist may have withdrawn consent. The cohort count may have changed because three people failed a quality check. A payment may have already gone out through a parallel workflow. An agent that executes on the state captured at propose-time — without checking again — is acting on stale facts that the human never reviewed and never approved. Confirm-time revalidation means the MCP server, at the moment of execution, reruns the precondition checks the proposal was built on. If any precondition has drifted, execution refuses and returns a clear reason; the human must re-review. Idempotency is the companion discipline: a proposal that is approved and then retried (due to a network error, an impatient double-click) must not produce a duplicate effect — the server must recognize it as already executed.

For the GEG the stakes of skipping revalidation are not abstract. A panelist who withdrew consent between proposal and approval should never receive a rescreen invitation — delivering one is a consent violation, and if the panelist is a minor it may be a COPPA violation. A payment that already went out through an automated fallback path should not go out again from the approved proposal. The tradeoff is that revalidation means the action can fail at approval time, after the human has already reviewed and clicked approve — which feels worse than failing early but is categorically safer than executing on facts the approver never saw. The failure message the approver receives should name exactly which precondition drifted so she can re-evaluate with current state, not be left guessing.

**Handle:** For one proposal type — for example, "send rescreen invite to cohort" — list the preconditions captured at propose-time (consent status, guardian email present, cohort still qualifies) and the exact revalidation checks run at execute-time. Write the two-sentence message shown to the approver when revalidation fails, naming the drifted precondition without leaking PII.

---

## Rung 7 — Advanced: Rollback Paths and the Proposal Lifecycle State Machine

**Cluster: Every approved action carries a planned way back, and every proposal has a tracked, terminal status**

A proposal is not a note — it is a record with an explicit lifecycle, and every proposal must eventually reach a terminal state. Model it as a state machine: a new proposal enters `pending`; a human decision moves it to `approved` or `declined`; an un-acted proposal that passes its expiry auto-transitions to `timed_out`; an approved proposal that executes reaches `executed`; the executed action then resolves to `succeeded`, `failed`, or `rolled_back`. No proposal lingers in `pending` forever, because a perpetually pending proposal is a live grenade — approved at some future moment under conditions nobody checked. The timeout is not a convenience feature; it is a safety property. The state machine is what makes the audit log coherent: every transition is stamped with actor, timestamp, and reason, so the full history of a proposal is reconstructable from the log alone.

Rollback-first thinking asks, before any action executes: if this goes wrong, what is the undo path, and is it part of the plan? Some actions are two-way doors. A participant status flag that was set to `invited` can be set back to `eligible`; a survey wave that was marked `closed` can be reopened if the action was caught quickly. Two-way doors can carry a concrete rollback procedure in the proposal, and the audit records when rollback was invoked and by whom. Other actions are one-way doors: a payment sent via ACH cannot be recalled without a separate dispute process; an email delivered to a guardian's inbox cannot be undelivered; a biometric session record permanently deleted is gone. For one-way doors the approval gate is the last line of defense — there is no software fix after the door closes. Honest design names which actions are one-way at proposal time, rather than discovering it during an incident. Where possible, re-architect toward reversibility: soft-delete with a retention window instead of hard delete; payment hold-then-release instead of immediate transfer.

**Handle:** Draw the proposal lifecycle state machine (nodes for each state, labeled transitions). For two action types in Interpret's estate — one that is reversible (e.g., resetting a panelist's survey eligibility flag) and one that is one-way (e.g., sending a payment) — write the rollback procedure or the explicit statement that none exists and name what compensates for its absence.

---

## Rung 8 — Advanced: The Audit Log as Non-Negotiable — Convenience Never Beats a Clean Trail

**Cluster: Every proposal, decision, execution, and outcome is recorded immutably, by actor, forever**

The audit log is the ground truth that makes every other control in this guide trustworthy rather than theoretical. It records, in an append-only store the agent itself cannot edit: who proposed the action (agent identifier, model version, session ID); what was proposed (action type, cohort or entity ID, estimated effect); who approved or declined (human actor, role, timestamp); on what state (the snapshot of preconditions at propose-time and at revalidation); what executed (the exact tool call and arguments); and what the outcome was (succeeded, failed, rolled back, and any error code). The cultural rule is unambiguous: convenience never beats a clean audit trail. Any shortcut that lets an action bypass the log — a "quick" tool that skips the proposal step for small actions, a debug bypass for the dev environment that creeps into production — is forbidden, regardless of how much friction it eliminates, because the friction it eliminates is the accountability the owner depends on.

For an agency whose moat is a consented, verified human panel, the audit log is not a compliance checkbox — it is the answer to the hardest questions. When a participant or their guardian asks "why did your system contact my child last Tuesday," the log is either the clean answer or the silence that precedes a crisis. When a client asks "how do I know the incentive payments were authorized and not automated without review," the log is the proof. When a regulator asks "who approved the rescreen sessions that collected biometric data from minors in April," the log is the defense. The tradeoff is real: comprehensive auditing has storage cost, and the log itself is a PII risk — it must record actions on IDs, not raw contact details. The log contains `panelist_id: 4471`, `action: payment_sent`, `amount: 15.00`, `approved_by: ops_lead@interpret.com` — never the home address the server looked up internally.

**Handle:** Design the audit record schema for a full propose → approve → execute → outcome cycle. List every field with its type and a one-line description. Close with one explicitly stated rule: the single category of data that must never appear in an audit record, and why.

---

## Rung 9 — Expert: Info-Leak-Safe Errors and Defeating Re-Identification

**Cluster: Errors, messages, and aggregates must not become a side channel that re-identifies a participant**

A perfectly gated, least-privilege agent with server-side PII assembly can still leak through its exits. Error messages are the most common channel: "no panelist found with email ending in @example.com" confirms the lookup key format; "payment already sent to account ending 4471" confirms a value; a verbose stack trace exposes table names, column names, and query parameters that a sophisticated attacker — or an accidental paste into a Slack channel — can use to map the data model. Info-leak-safe error design has two rules: external messages are generic ("the action could not be completed — contact your administrator"), and detail goes only into the audit log where access is controlled. The lookup key is never echoed back. Re-identification through aggregates is the subtler channel: a "group by guardian state, count" that returns a cell of one tells you exactly which participant lives there; a cohort filter narrow enough to resolve to an individual is a de-anonymization, not a query. Small-cell suppression means any aggregate cell below a minimum count (commonly five or ten) is returned as "<minimum" rather than its true value, and queries that would narrow to an individual are rejected at the tool layer.

For the GEG these are not abstract privacy niceties. Biometric data and minor participant data mean re-identification is a COPPA and consent exposure, not merely an embarrassment. The agent is a particularly dangerous re-identification vector because it composes queries the tool designer never anticipated — a researcher asking "how many panelists in the 13–15 age bracket in the Pacific Northwest completed the gaming survey" may be legitimate analysis that resolves to a cell of two, and the server, not the prompt, must catch and suppress it. The honest tradeoff: suppression makes some legitimate analyst questions unanswerable at the individual or near-individual level, and that is the correct price. The researcher gets "fewer than 5" and must accept it, because the alternative is a system that can be interrogated into re-identifying a child.

**Handle:** Take one realistic agent query — for example, "count panelists aged 13–15 who completed the Wave-3 gaming survey in a specific metro area." Write the leaky error response and the leak-safe error response side by side. Write the leaky aggregate result and the suppressed aggregate result side by side. For each leaky version, name the re-identification it enables.

---

## Rung 10 — Master: Governing the Agent Estate — Making It Trustworthy by Design, Not by Vigilance

**Cluster: Safety is wired into the platform so the agent is trustworthy by default, and the owner can prove it**

Governing one agent is a configuration problem. Governing an estate of agents — each with its own tool set, each potentially scaffolded by a different AI coding tool at a different point in the agency's history — is an architecture problem. The controls built up across rungs 1 through 9 (least privilege, no-PII context, approval gate, confirm-time revalidation, rollback planning, immutable audit, leak-safe errors, suppression) must be platform properties enforced by the MCP layer itself, not conventions each tool author remembers to follow. That means: every tool registered with the MCP server inherits the gate requirement for action tools, inherits the audit hooks, inherits the suppression rules — by default, with no opt-out path. Adding a new tool does not require the author to remember eight safety rules; the platform enforces them. The safe path is the only path. This is the PanelOps / Shellphone differentiator stated plainly: least-privilege agent tool access, a human-approval gate before any participant-facing or destructive action, and a full audit log — productized into the platform rather than promised in a README.

The owner's argument closes the loop. She can stand in front of a GEG participant, a client, a regulator, or her own conscience and say five things she can prove. One: the AI never saw PII — server-side assembly and ID-only context make it structurally impossible. Two: the AI never acted on a participant without a human signing off — the gate is enforced at the platform level, not the prompt level. Three: every decision is on record — the immutable audit log with actor, timestamp, and outcome. Four: approvals are made on current facts — confirm-time revalidation ensures the world hadn't moved between proposal and execution. Five: the controls are not heroism — they are wired in, so they hold even when the team changes, the AI model updates, or a new contractor scaffolds a new tool in Cursor. The cost defense writes itself: a single leaked minor's contact information, a single unauthorized biometric session, a single unintended bulk payment to the wrong cohort costs more in trust, regulatory exposure, and panel attrition than the engineering investment to build this correctly. Trust is a system property, not a personal promise.

**Handle:** Write the one-page governance brief that an Interpret operations owner could hand a client or auditor. State the five guarantees, name the platform mechanism that enforces each one (not the person responsible for remembering it), and close with a single sentence that explains why the controls hold even when the team turns over.
