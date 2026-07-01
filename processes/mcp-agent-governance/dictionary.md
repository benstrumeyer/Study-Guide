# MCP & Agent Governance — Least Privilege, Human-Approval Gates & Audit — Dictionary

Every term used across this guide, defined in plain English with the GEG panel and Interpret's integration estate in mind.

### Action tool
A tool that mutates state, moves money, or contacts a person — sending a payment through an incentives platform, emailing a panelist a rescreen invite, or flipping a consent flag. This category always earns a human-approval gate before execution because the effect reaches the real world and, in many cases, a real panelist.

### AI-generated glue
Integration code produced by tools like Lovable, Base44, Cursor, Copilot, or Codex that wires the SaaS estate together — connecting the CRM hub to incentives, survey, and behavior platforms via REST, webhooks, and ETL jobs. This code often runs under broad service-role credentials and must be audited and hardened rather than trusted as-is.

### Append-only
A storage property where records can be added but never edited or deleted. An append-only audit log cannot be quietly rewritten by the actor it records, which is what makes it trustworthy as the ground truth for governance.

### Audit log
The append-only, agent-immutable record of every proposal, decision, execution, and outcome in the system. The audit log is what makes trust possible: it lets an operations owner answer "what did the agent do, who approved it, and what happened?" without relying on the agent's own account.

### Calibrated friction
The design principle of spending control where harm is possible and near-zero where it is not. Heavy review on participant-facing or destructive actions, lightweight or no gate on aggregate reads — so governance doesn't become the enemy of getting work done.

### Capability surface
The total set of tools and access an agent actually has at runtime. Least privilege is the ongoing work of shrinking the capability surface to exactly what the agent's job requires, with everything else absent rather than merely discouraged.

### COPPA exposure
Legal risk arising from handling personal data belonging to minors. In the GEG panel context, where some participants may be under 13, COPPA exposure raises the stakes on keeping PII out of the model's context window and gating any agent action that could contact a minor or their guardian.

### Confirm-time revalidation
Rechecking, at the moment of execution, the preconditions the proposal was built on — consent still valid, count still matches, participant not already paid — and refusing to act if the world has drifted since the human gave approval. Prevents approving a proposal based on stale facts.

### Decline-before-execute
The Shellphone/PanelOps principle that a human can stop an agent action before it happens, not merely review a record of it afterward. The agent proposes; the human decides; execution only proceeds on explicit approval.

### Default-deny
The access posture where nothing is available to an agent unless explicitly granted. An unneeded tool is simply not exposed on the MCP server, so it cannot be called — not merely noted as off-limits.

### GEG (Good Entertainment Group)
Interpret's managed, consented, verified human research panel — real paid people whose PII, biometric video, and survey responses are the company's core sensitive asset and the reason all these governance controls exist.

### Human-approval gate
The control point where an agent, instead of acting, emits a structured proposal that a human must explicitly approve or decline before execution proceeds. The gate is the operational equivalent of "four eyes on anything that touches a person or moves money."

### Idempotency
The property that running an approved action a second time produces the same result without double-paying or double-sending. An idempotent payment call is safe to retry on network failure; a non-idempotent one can send two payments if retried carelessly.

### Info-leak-safe error
An error message returned to an external caller that is generic — it never echoes the lookup key, confirms the existence of a record, or reveals internal state. Full diagnostic detail is written only to the audit log, not surfaced to the requester, to prevent probing attacks.

### Least privilege
Giving an agent the narrowest set of tools and the narrowest data access that lets it do its job, with everything else absent. In practice: if the agent only needs to read panel counts by demographic, it should not have a tool that can read individual contact records.

### MCP (Model Context Protocol)
A protocol by which a model or agent (the client) discovers and calls typed tools and resources exposed by an MCP server. The protocol defines the governance surface — every tool the agent can see is a deliberate exposure decision, and every tool it cannot see simply does not exist from its perspective.

### MCP client / agent
The model-driven actor that decides which exposed tools to call and with what arguments. An agent is a new, non-human principal in the system — it acts under credentials, generates proposals, and must be governed like any other actor, not treated as a smarter search box.

### MCP server
The process that exposes a defined set of tools and resources to an agent and enforces what each tool actually does. Least privilege, gating logic, PII filtering, and audit writes are all implemented here — the server is the enforcement layer, not the model.

### Minimum cohort size
A server-side floor on how small a group an aggregate result may describe. If a demographic slice narrows to fewer than, say, five people, the server refuses to return the count, preventing the result from functioning as a de facto named individual.

### Model context (context window)
Everything the model can currently see — instructions, prior conversation, tool results. Anything placed in the context window can be logged, echoed in a response, or leaked in a prompt-injection attack, which is why raw PII must never be passed through it.

### One-way door
An action that cannot be meaningfully undone once taken: a payment sent, an email delivered, a biometric record permanently deleted. One-way doors earn the heaviest review cadence and the most explicit rollback analysis before execution.

### PanelOps
The pitched product applying least-privilege tool definitions, a human-approval gate, and a full audit log to agents operating over a research-panel estate like Interpret's GEG. Its differentiator is decline-before-execute: the human can stop the agent, not just review what it did.

### Participant-facing action
Any agent action that reaches a real panelist — sending a payment, emailing a rescreen invitation, updating a consent record. Always gated because it touches a real person, and in the GEG context may touch a minor or someone with biometric data on file.

### PII (personally identifiable information)
Data that identifies a real person: name, address, phone number, bank account details, biometric video, and combinations of fields that together identify someone. The GEG panel's core sensitive asset; the reason PII must stay out of the model's context window.

### Precondition
A fact the proposal assumed was true when it was built — consent is valid, the target count is 1,200, the participant has not already been paid. Preconditions must be revalidated at execute-time via confirm-time revalidation before the action proceeds.

### Principal / actor
Any entity that acts in a system under credentials — a human user, a background service, or an agent. Governance asks what each principal may touch, under what conditions, and who is accountable when something goes wrong.

### Proposal
The structured object an agent emits instead of acting directly. A proposal states what action it wants to take, to whom (by opaque ID, not name), why, and the rendered human-readable effect — the artifact the human reviews before approving or declining.

### Proposal lifecycle
The state machine a proposal moves through: pending → approved or declined or timed-out → (if approved) executing → succeeded or failed or rolled-back. Every transition is written to the audit log.

### Re-identification
Recovering a specific person's identity from output that was supposed to be anonymous — for example, by requesting a demographic aggregate narrow enough to describe only one person, or by combining a confirming error message with other known data. Small-cell suppression and info-leak-safe errors both defend against this.

### Rollback path
The planned, recorded procedure for undoing an executed action — reversing a status flag, issuing a refund via the incentives API, restoring a soft-deleted record. Defined before execution as part of rollback-first thinking; the absence of a rollback path is a signal that the action may be a one-way door.

### Safe read
A tool that returns non-personal, non-sensitive information — IDs, record counts, status enums, aggregate statistics with suppression applied — and changes no state. The cheapest, lowest-caution category; rarely needs a human gate.

### Sensitive read
A tool that returns PII, even though it changes no state. Dangerous because it pulls personal data into the model's context window, where it can be logged, echoed, or leaked. Sensitive reads require PII filtering at the server boundary or server-side assembly to keep raw data out of context.

### Server-side assembly
The pattern of resolving a participant ID to a full contact record, assembling a payment payload, or constructing an email body inside the MCP server — so PII reaches the action endpoint without ever passing through the model's context window.

### Service-role credential
A broad, high-privilege key commonly generated by AI-assisted integration tools (Lovable, Supabase, Base44) that grants access far wider than any single agent task requires. The exact surface that must be audited and narrowed to least privilege before an agent is put into production.

### Small-cell suppression
The server-side rule that refuses to return aggregate results describing fewer than a minimum number of people, preventing a count-of-one from functioning as a named individual. Enforced inside the MCP server, not left to the calling model to respect.

### Soft delete with retention
Re-architecting a destructive delete action so the record is marked deleted and held for a retention window rather than immediately erased. Turns a one-way door into a two-way door: the record can be restored if the action was a mistake, and the deletion is visible in the audit log.

### Timeout / auto-decline
A proposal that nobody approves within a configured window expires automatically rather than lingering indefinitely as a live, executable action. Prevents a backlog of stale approvals from becoming a security surface.

### Tool
A single typed action or query the agent can invoke through the MCP server — for example, `get_panel_count_by_demographic`, `lookup_participant_status`, or `send_incentive_payment`. Tools are classified as safe-read, sensitive-read, or action, and that classification drives how much governance surrounds them.

### Two-way door
An action that can be cheaply reversed — a status flag flipped back, a draft held rather than sent. Two-way doors can move faster through the approval process because the cost of a mistake is low and recoverable.
