---
title: "L10 — Agents, MCP, and Agent-Driven Product Operations"
tier: Master
lesson_handle: "Connect the official Linear MCP server to a client and drive a real workflow through it end-to-end — create an issue, move it through states, comment, associate it with a project. Then write a one-page operating model for an agent-legible workspace: the ownership, label, cycle, and project-to-initiative conventions that keep the data coherent, plus the allowlist and least-privilege scope rules you'd enforce on agent access — and one concrete example of a question an agent could answer correctly because the model is coherent, and would answer wrongly if it weren't."
tags: [linear, project-management, master, mcp, agents, linear-agent, governance]
series: linear-product-issue-management
rung: 10
---

# Agents, MCP, and Agent-Driven Product Operations

> **Coherence is the moat**: agents reason only as well as your data model lets them. Give them good tools *and* a coherent model — and govern their access — and Linear becomes partly self-driving.

**Tier:** Master · **Lesson handle:** Connect the official Linear MCP server to a client and drive a real workflow through it end-to-end — create an issue, move it through states, comment, associate it with a project. Then write a one-page operating model for an agent-legible workspace: the ownership, label, cycle, and project-to-initiative conventions that keep the data coherent, plus the allowlist and least-privilege scope rules you'd enforce on agent access — and one concrete example of a question an agent could answer correctly because the model is coherent, and would answer wrongly if it weren't.

---

## Intuition

Give a brilliant new operations hire read/write access to your systems on day one. If your systems are clean — clear ownership, consistent labels, real deadlines, work that ladders up to goals — they're productive immediately, because the data tells a coherent story they can act on. If your systems are a mess — unowned tickets, inconsistent tags, projects floating free of any goal — that same brilliant hire produces confident, wrong summaries, because they're reasoning over noise. The hire's talent was never the bottleneck. The legibility of your data was.

An AI agent is exactly that hire, at scale and without the human's ability to sense when something's off. So the master rung has two halves that must both be true: the agent needs **good tools** (the MCP server, Linear Agent), and your **model has to be coherent** enough to reason over. Everything you did in Levels 3–7 to make the workspace good for humans is precisely what makes it safe and useful to point an agent at — and then you add **governance** so power doesn't become risk.

---

## What's Actually Happening

### The official MCP server

Linear ships an **official MCP server** at `https://mcp.linear.app/mcp`. It's a centrally hosted, authenticated *remote* server following the authenticated-remote-MCP spec: authentication is **OAuth 2.1 with dynamic client registration**, transport is **Streamable HTTP**, and you connect to it natively from clients like Claude, Cursor, and Codex (or via the `mcp-remote` shim for clients that don't yet speak remote MCP). Its tools **find, create, and update** objects in Linear — issues, projects, comments — with the surface expanding over time.

The important consequence of OAuth-scoped auth: the agent acts *as a real Linear principal* with real permissions, and its actions appear in history as a **bot actor**, giving you an audit trail that distinguishes agent changes from human ones. (For enterprise, MCP auth can be managed through your Okta/SAML identity provider with allowlists.) Because the MCP server sits on the same API from L09, everything the agent does behaves identically to a human doing it in the app.

```mermaid
sequenceDiagram
    participant Client
    participant MCP as Linear MCP Server
    participant API as Linear API

    Client->>MCP: connect over Streamable HTTP
    MCP-->>Client: registration required
    Client->>MCP: dynamic client registration
    Client->>MCP: OAuth 2.1 authorization request
    MCP-->>Client: access token
    Client->>MCP: call tool, create issue
    MCP->>API: issueCreate mutation
    API-->>MCP: issue created
    MCP-->>Client: tool result
    Note over API: change appears as a bot actor<br/>in issue history
```

*The agent authenticates as a real Linear principal — its mutations are indistinguishable from a human's except for the bot-actor attribution.*

### Linear Agent, sessions, and bot actors

Beyond raw MCP, **Linear Agent** puts agents *inside* the product. They run in agent **sessions** whose activities — thoughts, tool calls (actions), responses, prompts, errors, elicitation requests — are observable and attributed to the user who initiated them. Agents can be `@`-mentioned in Slack/Teams to create context-aware issues, and can be handed an entire issue to take end-to-end as a **coding session**, with **Code Intelligence** producing structural diffs you review and merge inside Linear. Linear Agent can itself connect to *other* MCP servers to pull external context into its Linear workflows — investigating issues, drafting specs and updates — which admins gate with allowlists.

On intake, **Triage Intelligence** analyzes each new issue against your history to suggest assignee/label/team and flag duplicates, and **Triage Automations** carry out instruction-based actions on the triage queue via Linear Agent. These are the agentic extensions of the manual triage you built at L03.

```json
{
  "sessionId": "session-8821",
  "issue": "ENG-501",
  "initiatedBy": "priya@example.com",
  "actor": { "type": "bot", "name": "Linear Agent" },
  "activities": [
    { "type": "thought",  "text": "Reproducing the timeout in payments webhook" },
    { "type": "action",   "tool": "issueUpdate", "input": { "stateId": "started" } },
    { "type": "response", "text": "Opened PR #482 fixing the retry logic" }
  ]
}
```

*Every agent action is attributed to the user who initiated the session — the trail that lets you tell agent changes from human ones.*

### The part everyone skips: model coherence

Here is the through-line of this entire ladder, stated plainly: **agents reason only as well as your data model lets them.** Explicit ownership, a clean and consistent **label** taxonomy (L06), real **cycle** boundaries with issues actually planned into them (L04), and **projects** connected to **initiatives** (L05, L07) are not tidiness for its own sake — they are the *preconditions* for AI being useful instead of noisy.

The blunt version: *if your execution data is fragmented, AI summaries will summarize confusion.* A question like "how is this initiative tracking?" only has a real answer if the initiative → project → cycle → issue chain is genuinely wired up. Ask it against a workspace where projects float free of initiatives and half the active work isn't in any cycle, and the agent will still produce a fluent, authoritative-sounding paragraph — it will just be wrong, and you won't be able to tell. So the highest-leverage work at this level is often *not* prompting; it's the model design from Levels 3–7 that makes the model machine-legible. Clean systems are what let AI be useful rather than noisy — messy workflows don't become intelligent just because a model sits on top of them.

### Governance: power without danger

Because an MCP-connected agent acts with real permissions, you design its access deliberately. Use workspace-level **MCP permissions and allowlists** to control which servers and actions are available. Scope agent access to **least privilege**: read-only where reads suffice; write access only to the teams/projects it should touch; exclude destructive tools (delete) unless truly needed. Prefer **per-agent, per-environment credentials** over shared long-lived keys, so access can be scoped and revoked centrally. And lean on the **bot-actor audit trail** and agent-session logs to review what ran, when, and on whose behalf. The goal is the same one that runs through the whole tool: make the fast path also the safe path, so people and agents move quickly without creating chaos.

### Delegating a scoped issue

The capstone workflow: take a well-scoped issue (small, concrete, with clear acceptance — exactly the L02 habit) and delegate it end-to-end to a coding agent. The agent picks it up in a session, does the work, opens a PR, and Code Intelligence gives you a structural diff to review and merge — with the GitHub integration (L08) flipping the issue to Done. Notice this only works because the issue was scoped small and the surrounding model is coherent; a vague, giant issue in a messy workspace is not something you can safely hand off.

---

## The Workflow (Copy This)

Operating Linear as a human+agent system:

**1. Connect the official MCP server.** `https://mcp.linear.app/mcp` via OAuth from your client; confirm the agent shows as a bot actor in history.

**2. Drive a real workflow through it.** Create an issue, move it through states, comment, associate it with a project — verifying it behaves exactly like a human action.

**3. Audit the model for coherence.** Ownership set? Labels consistent? Active issues in cycles? Projects tied to initiatives? Fix gaps before trusting agent summaries.

**4. Delegate a scoped issue.** Hand a small, concrete issue to a coding agent end-to-end; review the structural diff; let the integration close it.

**5. Govern access.** Set allowlists; scope least-privilege (read-only where possible; writes only where needed; no destructive tools by default); per-agent credentials.

**6. Review the audit trail.** Use bot-actor history and session logs to verify agent actions periodically.

---

## Produce the Artifact

Drive Linear via MCP, then write the operating model.

```
# Agent-Driven Operating Model

## MCP drive (proof)
Connected [client] to https://mcp.linear.app/mcp via OAuth. Actions taken:
created [ENG-__], moved to [state], commented, associated with project [__].
Appeared in history as bot actor? [yes]

## Coherence conventions (what keeps the model agent-legible)
- Ownership: [every active issue has an assignee; every project a lead]
- Labels: [dimensions + values, applied at triage/creation]
- Cycles: [active work is planned into cycles, not floating]
- Strategy chain: [every project under an initiative]

## Governance rules
- Allowlist: [which MCP servers/actions]
- Least privilege: [read-only where __; write only to teams/projects __; no delete]
- Credentials: [per-agent, per-environment; central revocation]

## Coherence in action
A question an agent answers CORRECTLY because the model is coherent:
"______" — works because [the chain/labels/ownership are real].
The SAME question answered WRONGLY if the model were fragmented: because
[projects float free / issues aren't in cycles / labels inconsistent], the agent
would [confidently summarize confusion].
```

---

## Pitfalls

**Pitfall 1: Pointing agents at a messy model.** Expecting good AI output from fragmented data — unowned issues, inconsistent labels, projects not tied to initiatives.

*Fix*: Fix coherence first (Levels 3–7). Clean model, then agents — not the reverse.

**Pitfall 2: Trusting fluent output.** Agent summaries always sound authoritative; over a broken model they're confidently wrong and hard to catch.

*Fix*: Validate the chain the summary depends on; treat coherence as the precondition for trust.

**Pitfall 3: Over-privileged agents.** Granting broad write/delete access because it's convenient.

*Fix*: Least privilege — read-only where possible, writes scoped, destructive tools excluded by default.

**Pitfall 4: Shared long-lived credentials.** One key across agents/environments defeats scoping and revocation.

*Fix*: Per-agent, per-environment credentials with central allowlists and revocation.

**Pitfall 5: Delegating vague, giant issues.** Handing an agent an under-scoped issue in a messy context produces unreviewable, wrong work.

*Fix*: Delegate only small, concrete, well-scoped issues (the L02 habit) with clear acceptance.

**Pitfall 6: Ignoring the audit trail.** Not reviewing what agents did because it "just works."

*Fix*: Periodically review bot-actor history and session logs; the trail exists to be used.

---

## Terms Used

**MCP server (Linear)**: Official Model Context Protocol server at `https://mcp.linear.app/mcp`; OAuth 2.1 + dynamic client registration over Streamable HTTP; lets AI clients find/create/update issues, projects, comments.

**Linear Agent**: An AI actor working inside Linear — assignable, `@`-mentionable, able to run triage automations or take a coding task end-to-end.

**Agent session**: One unit of an agent's work, containing observable activities (thoughts, actions, responses, errors) attributed to the initiating user.

**Bot actor**: The non-human entity shown in history when a change was made by an integration, agent, or automation — the agent audit trail.

**Code Intelligence**: Structural diffs of human and agent code output, reviewable and mergeable inside Linear.

**Triage Intelligence / Automations**: LLM suggestions/duplicate detection, and instruction-based agent actions, on the triage queue.

**Model coherence**: The property — explicit ownership, consistent labels, real cycles, projects tied to initiatives — that makes the workspace legible enough for agents to reason correctly.

**Least privilege / allowlist**: Governance controls scoping agent access to only the servers, actions, and teams/projects it needs.

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's "MCP server" doc for the exact connection/auth steps and current tool list, and the Linear Agent / changelog entries on MCP support and Code Intelligence.
- Connect the MCP server to your own client and run the drive-a-workflow exercise for real.

**What you're not ready for yet — or rather, what's next:**
- This is the top rung of the ladder. From here, depth comes from *practice*: keep the model coherent as it grows, expand agent responsibilities cautiously, and revisit governance as the tool surface expands.

**Closing the loop back to L01:** The whole ladder rhymes with where it started. Linear's founding bet was that *one coherent, opinionated way of working* beats infinite flexibility — and at this rung you see the deepest reason why. Coherence isn't just nicer for humans; it's the substrate that lets agents be useful at all. The clean model you were taught to build for people turns out to be the exact thing that makes the system partly self-driving. Everything connects.
