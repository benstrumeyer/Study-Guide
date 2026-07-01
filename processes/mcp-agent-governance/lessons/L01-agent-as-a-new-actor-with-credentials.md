# What an Agent Actually Is — a New Actor With Your Credentials

> An MCP agent is a non-human principal you onboard into your integration estate with real credentials, and governance starts by naming it as such.

**Tier:** Beginner · **Lesson handle:** A one-page "agent onboarding card" that names your agent, lists every system it holds credentials to, states who owns it, and records the date it was provisioned — treated exactly like an employee's access record.

---

## Intuition

Imagine you hire a contractor to reorganize your filing room. You hand her a master key, write her name on the sign-in sheet, and then go to lunch. While you are gone she has access to the cabinet that holds participant consent forms, the one with payment records, and the one with sensitive video-screening notes — because the master key opens all of them. You did not mean for her to touch any of that. You just needed her to sort the survey folders. But you gave her the key, and the key does not know intent.

An AI agent sitting over your integration estate is that contractor. Except she never tires, she never goes to lunch, she can open every cabinet simultaneously, and she can act in milliseconds without asking anyone. If you hand her a master key — API credentials scoped to "everything" — you have not added a smart assistant to your stack. You have added a new actor whose blast radius is the entire stack, and whose actions you will have no record of unless you built that in deliberately.

The reassuring framing — "it is just software, it is just a language model" — is the most dangerous framing available. Software principals are still principals. They authenticate, they authorize, they act. The question governance asks is not "how smart is it?" but "what can it touch, what can it change, and who answers for what it does?"

---

## What's actually happening

**How MCP works at the governance level.** The Model Context Protocol is an open standard that lets a language model interact with external systems through a structured interface. On one side you have an MCP server: a process that wraps your real systems — your CRM, your incentives platform, your survey tool — and exposes a typed catalog of tools and resources. A tool is a callable action with a name, a description, and a schema for its arguments. A resource is a readable artifact. On the other side you have an MCP client — the model runtime — that receives the catalog, decides which tool to call and with what arguments, and fires the call.

Critically: the server runs with credentials your team provisioned. When the client calls `send_incentive_payment(participant_id, amount)`, that call goes out under whatever API key or OAuth token the server was configured with. The model does not "have" credentials in the sense that a human has a password. But the server process it talks to does, and those credentials are as real as any employee's login. Every action the agent takes is an authenticated action against your live systems.

**The estate the agent would sit over.** Interpret's integration stack is a hub-and-satellite arrangement: a CRM at the center, with roughly five connected platforms orbiting it — incentives and payments (real money moving to real participants), behavior and profile data (longitudinal PII), survey tools (active research sessions), customer-service tooling (direct participant communication), and video rescreening with biometric data (the most sensitive surface of all). An agent given broad credentials over this estate can read anyone's profile, trigger a payment, send a message, and pull a biometric screening record. Not because it was designed to do those things together. But because nothing stopped it.

**The principal framing is not metaphor — it is the engineering reality.** In access-control systems, a "principal" is any entity that can authenticate and be granted permissions: a human user, a service account, an API key holder. An MCP agent is a principal. It has an identity (the credentials the server runs under), a set of granted permissions (whatever those credentials allow on each downstream system), and an action history (whatever your logging captures — which, if you did not build it, is nothing). When you deploy an agent without naming it as a principal and treating it accordingly, you skip the entire governance ceremony you would apply to any other new actor: scoping its access, assigning an owner, recording its provisioning date, and defining how its access gets revoked.

**The master-key-on-day-one failure mode.** The most common mistake when deploying a first agent is using existing admin credentials because they are already set up and "it is just for testing." Testing becomes production slowly, then all at once. The agent that was provisioned with admin-scoped credentials to make the demo work is the agent that is running six months later with the same credentials, touching participant PII, and generating no audit trail. The breach — whether from a prompt-injection attack that hijacks the agent's behavior, a bug in the tool schema that causes unintended calls, or a runaway retry loop that fires a bulk action — was not an AI problem. It was an access-control problem that was present from day one.

**Accountability and the audit gap.** When something goes wrong in a human-operated system, the first question is: who did this, when, and why? The access logs, the application logs, the email trail — these answer the question. When an agent acts and you have no per-action log tied to a named agent identity, you cannot answer any part of that question. You know something changed. You do not know which tool was called, with what arguments, in response to what input, approved by whom. That gap is not a technical limitation of agents. It is a governance choice, and it is the wrong one.

**What the non-technical owner needs to hear.** The person who owns Interpret's integration estate — the vendor relationships, the API keys, the participant data agreements, the PII — does not need to understand MCP's wire protocol. She needs to hear one thing clearly: "An agent in your stack is a new employee with credentials. We will onboard it the same way we onboard anyone: narrow access, named owner, documented scope, and a record of everything it does. I will not hand it a master key and call it an assistant."

That reframe — agent as new hire, not as feature — is the foundation every other lesson in this guide builds on.

---

## The workflow (copy this)

When you provision any MCP agent, run through this sequence before the agent touches a live system.

**1. Name the principal.** Give the agent a stable, unique identity string. Not "the agent" or "AI assistant" — a specific name like `panelops-agent-v1` or `geg-survey-assistant`. This name will appear in every credential it holds and every audit log it writes.

**2. List every system it touches.** Write down each MCP server it connects to and what real downstream system that server wraps. For Interpret's estate this might be: CRM hub, incentives/payments API, behavior-profile database, survey orchestration tool, customer-service platform, and video-rescreening service. Each entry in the list is a system where the agent will authenticate as a real principal.

**3. Assign a human owner.** One named person is accountable for this agent's behavior. Not a team, not "engineering" — a person. If the agent does something unexpected at 2 a.m., this is the person who gets the alert and answers the question.

**4. Scope credentials to the minimum.** For each system in the list, provision credentials that grant only the permissions the agent's defined tasks require. Not admin. Not "read everything." The narrowest surface that does the job. This is the subject of Rung 3, but the principle belongs at provisioning time.

**5. Record the onboarding.** Write down: agent name, owner, provisioning date, each system with its credential type and scope, and the expected expiry or review date for those credentials. This is the onboarding card — the artifact you produce in this lesson.

**6. Define the off-boarding path.** Before the agent is live, know how you revoke every credential it holds. An agent whose access you cannot cleanly revoke is an agent you cannot safely shut down.

---

## Produce the artifact

Create a one-page "agent onboarding card" in whatever format your team uses for access records — a row in a spreadsheet, a Notion page, a markdown file, a ticket. It must contain:

- **Agent name:** a unique identifier (not "AI assistant")
- **Owner:** one named human
- **Provisioning date:** when it went live
- **Connected systems:** for each downstream platform: system name, credential type (API key / OAuth service account / etc.), permission scope (read-only? which endpoints?), and the credential's expiry or next-review date
- **Off-boarding procedure:** the exact steps to revoke access to each system
- **Change log:** a field you will append to any time the agent's credentials or scope changes

If you are in the interview and asked to demonstrate this thinking, sketch this card on paper or in a shared doc and walk through each field. The point is not the format — it is that you are treating the agent as a named, accountable principal rather than an ambient capability.

---

## Pitfalls

**"We will tighten the scope later."** You will not. The pressure to ship means the admin-scoped credentials from the prototype stay in production. Scope the credentials before the first live call, not after.

**Using a shared service account.** If the agent shares credentials with a human operator or another process, you cannot distinguish the agent's actions from theirs in the logs. The agent must have its own identity. Always.

**Treating "it is just a model" as a safety argument.** The model does not act; the server does. The server holds real credentials and calls real APIs. The model's intelligence or alignment is not a substitute for access controls.

**Skipping the off-boarding definition.** If you cannot revoke the agent's access in under five minutes, you do not have control of the agent. Define the revocation path before the agent goes live, not when something is on fire.

**No named owner.** "The team owns it" means no one owns it. One human name goes on the onboarding card. That person is accountable for what the agent does.

**Provisioning directly against production.** Stand up a sandbox that mirrors real system schemas but uses synthetic data. Validate tool schemas, argument handling, and error behavior there first. The first time an agent calls a real endpoint with real participant data should not also be the first time you find out the schema was wrong.

---

## Terms used

**MCP (Model Context Protocol):** An open standard for connecting language model runtimes to external tools and data sources. The server exposes a typed catalog of tools; the client (the model) selects and calls them.

**MCP server:** The process that wraps a real downstream system and exposes its capabilities as typed tools and resources. It runs with credentials your team provisioned.

**MCP client:** The model runtime that receives the tool catalog and decides which tools to call. In practice this is the agent runtime (Claude, GPT-4o, or similar running in an agentic loop).

**Tool:** A callable action exposed by an MCP server, defined by a name, a natural-language description the model uses to decide when to call it, and a JSON Schema for its arguments.

**Principal:** Any entity that can authenticate to a system and be granted permissions — a human user, a service account, an API key holder, or an MCP agent.

**Service account:** A non-human identity provisioned specifically for a software process. An MCP agent should run under its own service account, not a shared or human-owner account.

**Credential scope:** The set of permissions attached to a credential — which endpoints it can call, which operations (read / write / delete) it can perform, which data it can access. Narrowing scope is the primary lever of least-privilege access control.

**Blast radius:** The maximum damage an actor can do given the credentials it holds. A master-key-scoped agent has a blast radius equal to your entire integration estate.

**Audit trail:** A tamper-evident, per-action record of who did what, when, and with what inputs and outputs. For an agent, this means logging every tool call, the arguments it was called with, the identity of the agent, and the outcome.

**Onboarding card:** The governance artifact that records a new principal's identity, owner, access scope, and off-boarding procedure — applied here to an agent the same way it would be applied to a human employee.

---

## Going deeper

The next lesson (L02 — Read vs Act) builds directly on this one by showing that tools are not a homogeneous set: read-only tools and action tools carry fundamentally different risk profiles, and the governance policies for each are different. Once you have named the agent as a principal, the next question is: what is it actually allowed to do?

For the deeper engineering picture of how MCP authentication works — how servers validate client identity, how OAuth scopes map to tool permissions, how you can enforce that a given model runtime only calls tools its scope permits — the MCP specification and reference implementations are the right starting point. The governance principles in this guide do not depend on a specific implementation, but understanding the wire-level protocol helps you spot gaps where a permissive server configuration can undermine the scoping you intend.

If you are thinking about how this applies to Interpret's estate specifically: the most sensitive surfaces (video rescreening/biometric data, incentives/payments with real money) are the ones where an over-scoped agent credential causes the most damage. Start the onboarding card exercise there — not because those systems will be connected first, but because defining the minimum credential scope for the highest-risk surface trains exactly the right instinct for the rest.

The throughline for this entire guide is worth restating here at the beginning: **an agent is not a feature you add to your integration estate — it is a new actor you give credentials, and the only version of it a non-technical owner can trust near real participant PII is one that can touch the narrowest surface that does the job, can propose but never unilaterally execute anything destructive or participant-facing, and leaves an audit trail so complete that convenience never once beat it.** Everything that follows in this guide is a concrete mechanism for making that sentence true.
