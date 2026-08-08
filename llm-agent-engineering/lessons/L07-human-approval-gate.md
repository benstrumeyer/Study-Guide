# L07 — The Human-Approval Gate & Safe Autonomy

> **The governing principle**: an agent that can act autonomously is an agent that can make mistakes autonomously — at machine speed, at machine scale. Human-in-the-loop is not a concession to weakness; it is the architecture of responsible autonomy.

**Tier:** Advanced · **Lesson handle:** Add an approval gate to your L06 agent for any write tool; log every proposed action with the agent's stated reasoning before waiting for approval.

---

## Intuition

When you give a junior engineer access to production, you do not give them unrestricted deploy access on their first day. You give them read access everywhere, write access to staging, and deploy access after a lead reviews the diff. The permission scope is proportional to demonstrated trustworthiness and the blast radius of errors.

The same principle applies to agents. An agent that has been granted permission to read, write, send, delete, and execute is an agent that can do all of those things wrong — at the speed of an API call, repeatedly, potentially before a human notices. The correct default is minimal permission, with expansion gated on trust.

This is not a temporary stance until models get better. Models will get better at reasoning, but they will also be used on more consequential tasks with larger blast radii. The approval gate is a structural pattern, not a workaround for current model limitations.

---

## What's Actually Happening

### The Minimal Permission Principle

Every agent deployment should answer these questions:

1. What is the minimum set of tools this agent needs to accomplish its specific task?
2. Of those tools, which ones have side effects (write, send, delete, charge)?
3. Which side-effecting tools can be made read-only for this task?
4. Which remaining side-effecting tools require human review before execution?

For a panel company context: an agent that helps a researcher find respondents for a study needs `search_respondents` and `get_respondent_profile` (read-only). It does not need `update_respondent_status`, `send_invitation_email`, or `delete_respondent`. Those belong to a different, more privileged agent with different approval requirements.

Permission scoping is the most effective safety measure because it prevents harm structurally, not by hoping the model reasons correctly.

### Risk Tiering

Not every action warrants the same level of review. A practical tiering:

**Tier 0 — Auto-approve**: Read-only operations with no PII exposure and no state change. No interruption required.
- Examples: search, lookup, calculate, retrieve public data

**Tier 1 — Log and auto-approve**: Operations that write to internal, reversible state. Logged for audit but not interrupted.
- Examples: create a draft, save a note, write to a temp file

**Tier 2 — Require human approval**: Operations that affect external parties, write to production data, or are difficult to reverse.
- Examples: send an email, update a user record, post to an API

**Tier 3 — Require senior approval and two-party confirmation**: Operations that are irreversible, expensive, or affect many records.
- Examples: bulk delete, charge a payment method, revoke API access, send to 10,000 users

This tiering should be encoded in your tool registry, not left to the model's judgment.

### The Approval Gate Pattern

The gate sits between the model's tool-call request and your code's execution of it:

```
Model emits tool call:
  {name: "send_invitation_email", args: {respondent_id: "r_042", study_id: "s_007"}}

Gate evaluates tier:
  "send_invitation_email" is Tier 2 → requires approval

Gate presents to human:
  PROPOSED ACTION
  Tool: send_invitation_email
  Respondent: r_042 (Jane Doe, j.doe@example.com)
  Study: s_007 (Q4 Consumer Behavior)
  Agent's reasoning: "Respondent r_042 matches all study criteria..."
  [APPROVE] [REJECT] [MODIFY]

On APPROVE: execute the tool, inject result
On REJECT: inject "Action rejected by user. Reason: [optional reason]" as tool result
On MODIFY: let user adjust arguments before executing
```

The approval UI should always show:
- The exact action being proposed
- The agent's stated reasoning (not just the function name)
- The affected entities in human-readable form
- A clear approve/reject/modify interface

```mermaid
sequenceDiagram
    participant Model as LLM
    participant Gate as Approval Gate
    participant Human as Approver
    participant Tool as Side-Effecting Tool

    Model->>Gate: propose tool call + reasoning
    Gate->>Gate: look up risk tier
    alt Tier 0-1, auto-approve
        Gate->>Tool: execute
    else Tier 2-3, needs review
        Gate->>Human: show action, reasoning, entities
        Human-->>Gate: approve, reject, or modify
        Gate->>Tool: execute if approved
    end
    Tool-->>Model: result, or rejection reason
```

*The gate branches on risk tier before the tool ever runs — the human is only interrupted for Tier 2+.*

Some hosted agent platforms build this in directly. On Claude's Managed Agents, marking a tool `always_ask` is enough to get the pause-and-wait behavior for free:

```json
{"type": "agent_toolset_20260401", "configs": [
  {"name": "bash", "permission_policy": {"type": "always_ask"}}
]}
```

The session goes idle until you send back a decision, keyed to the tool-use event:

```json
{"type": "user.tool_confirmation", "tool_use_id": "sevt_abc123", "result": "allow"}
```

### Calibrating Interruption Rate

The hardest design problem in human-in-the-loop systems is calibration. Too many interruptions and the agent is useless — you might as well do the work yourself. Too few and meaningful actions slip through unreviewed.

Practical calibration strategies:

**Action specificity**: Be precise about what triggers approval. "Any write operation" is too broad and annoying. "Any operation that sends to an external party or deletes data" is concrete and meaningful.

**Preview and batch**: Instead of interrupting for each individual action, let the agent plan a full sequence of actions and present the plan for a single approval. "I will send invitations to these 5 respondents. Approve?" One approval covers five actions.

**Confidence-gated autonomy**: If the model's confidence in an action is high (it has seen exactly this situation before, the action is well within its training), auto-approve. If confidence is low or the situation is novel, require approval.

**Graduated autonomy**: Start with all writes requiring approval. As you build confidence in the agent's behavior on a specific task class, move that class to Tier 1 (log-and-auto-approve). Document the evidence that justified the promotion.

### Audit Logs

Every side-effecting action — whether auto-approved or human-approved — should be logged with:
- Timestamp
- Agent ID and task ID
- Tool name and exact arguments
- The agent's stated reasoning at the time
- Who approved (agent-auto / human username / system rule)
- The result

This log is not optional. It is how you:
- Debug failures
- Demonstrate compliance
- Train the tiering system on real data
- Provide an undo trail for reversible actions

For a panel company handling respondent PII, audit logs are a compliance requirement, not a nicety.

### Kill Switches

Every agent system needs a mechanism to immediately halt all running agents:

- **Per-agent**: Revoke the agent's API key or queue access
- **Per-task-type**: Disable a class of operations (e.g., "suspend all email sends")
- **Global**: Shut down the inference service entirely

Kill switches should be operable by a non-engineer (a trust-and-safety operator, a founder) without touching code. A Slack command, a dashboard toggle, or a feature flag in a config system are all valid implementations.

Test your kill switch before you need it. A kill switch that has never been tested is a kill switch you cannot trust.

### Agentic Systems and PII

Agents that process personal data (respondent profiles, survey responses, user accounts) carry data handling obligations:

- Do not pass raw PII into tool descriptions or model reasoning unless necessary
- Anonymize or pseudonymize data in tool results before injecting into context
- Log access to PII, not just the action taken
- Apply the minimum-necessary principle: if the agent needs to "send to respondent r_042," the model does not need to see r_042's full profile in context

This is especially important because model context windows can be logged and retained by API providers unless you have negotiated otherwise.

---

## The Workflow

**Step 1: Enumerate all tools and assign tiers.**
For every tool in your system, assign a risk tier (0–3) based on reversibility, blast radius, and whether it affects external parties.

**Step 2: Implement the gate.**
In your tool execution dispatcher, before running any Tier 2+ tool, route to the approval flow.

**Step 3: Design the approval UI.**
What does the approver see? Ensure: tool name in human-readable form, the agent's reasoning, affected entities in plain language, approve/reject/modify options.

**Step 4: Implement audit logging.**
Log every action (approved, rejected, auto-approved) with timestamp, actor, tool, arguments, and result.

**Step 5: Implement and test the kill switch.**
Actually test it. Verify that triggering it stops all in-progress agent runs within your SLA.

**Step 6: Define the autonomy graduation criteria.**
For which action classes would you move from Tier 2 to Tier 1? What evidence would justify that move? Write this down before any autonomous operation starts.

---

## Produce the Artifact

```markdown
## Approval Gate Design Document

**Agent:** [name and purpose]

### Tool Risk Tiers
| Tool | Tier | Rationale |
|------|------|----------|
| search_respondents | 0 | Read-only, no PII in results |
| send_invitation_email | 2 | Affects external party, hard to unsend |
| ... | | |

### Approval UI Description
[Describe what an approver sees for a Tier 2 action. Include a mock.]

### Audit Log Schema
| Field | Description |
|-------|------------|
| timestamp | ISO 8601 |
| agent_id | ... |
| tool_name | ... |
| arguments | JSON |
| reasoning | Model's stated thought before the action |
| approved_by | auto / username |
| result | ... |

### Kill Switch
[How it is triggered, by whom, what it stops, and when you last tested it]

### Autonomy Graduation Criteria
[What would need to be true to promote a Tier 2 tool to Tier 1 for this agent]
```

---

## Pitfalls

**Pitfall 1: Treating approval gates as a temporary workaround.**
The tell: "We'll add approvals for now and remove them once the model improves." Approval gates are permanent architectural features, not scaffolding. The blast radius of actions grows as agents are trusted with more consequential tasks; the gate scales with it. Fix: design approval gates as first-class features with their own UI, logging, and ops.

---

**Pitfall 2: Showing only the tool name, not the reasoning.**
The tell: the approval prompt says "send_invitation_email. Approve?" The approver has no context. They approve everything, which makes the gate useless. Fix: always include the agent's reasoning in the approval prompt. The approver should understand why the agent wants to do this.

---

**Pitfall 3: Too many interruptions.**
The tell: approvers start rubber-stamping everything because the approval rate is 200/day and each one takes 2 seconds. The gate becomes a compliance checkbox, not a safety mechanism. Fix: move routine, low-risk actions to auto-approve with logging. Reserve interruptions for genuinely consequential decisions.

---

**Pitfall 4: No kill switch.**
The tell: an agent gets into a bad state and you have to deploy a code change to stop it, which takes 15 minutes and affects other running agents. Fix: build and test the kill switch before the first production run.

---

**Pitfall 5: PII in the agent's reasoning context.**
The tell: the agent sees full respondent records (name, email, phone, survey responses) in context even when all it needs is the respondent ID. This context can be logged by API providers. Fix: pass only the minimum data the agent needs. Use IDs in context; resolve to PII only at the point of execution.

---

## Terms Used

- **Approval gate**: A checkpoint that pauses agent execution before a side-effecting action, pending human or policy review.
- **Risk tier**: A category (0–3) assigned to each tool based on reversibility, blast radius, and external impact, determining the approval policy.
- **Audit log**: A durable, tamper-evident record of every agent action: what was proposed, who approved, what happened.
- **Kill switch**: A mechanism to immediately halt all running agents, operable without a code deployment.
- **Graduated autonomy**: A process for expanding an agent's auto-approve scope as evidence of reliable behavior accumulates.
- **Blast radius**: The scope of harm if an agent action turns out to be wrong or malicious.
- **Minimal permission**: The principle that agents should have access only to the tools they need for their specific task.

---

## Going Deeper

**Read:** [MCP & Agent Governance](../../processes/mcp-agent-governance/_index.md) for the protocol-level implementation of tool permissions in multi-agent systems.

**Practice:** Audit an existing agent (yours or a demo). List every tool it has access to. For each, assign a risk tier. Identify any tools it has that it does not actually need.

**Practice:** Design a "shadow mode" run: run the agent against real data but route all Tier 2+ actions to a log instead of executing them. Review the log. Does the agent propose sensible actions? Are there surprises?

**Bridge to L08 — Evals:**
You now have an agent that acts safely. The next question is: does it act correctly? Approval gates prevent bad actions; evals measure whether the actions taken are good ones. L08 covers how to build offline and online eval systems for LLM-powered features.
