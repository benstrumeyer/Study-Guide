---
title: "Linear — Product & Issue Management: CONCEPTS Ladder"
tags: [linear, project-management, issue-tracking, cycles, projects, initiatives, mcp, graphql, study-guide]
---

# Linear — Product & Issue Management: CONCEPTS Ladder

Linear is an opinionated, keyboard-first, local-first tool for tracking issues and planning product work. It is not a configurable everything-board; it makes deliberate choices about how software teams should work and encodes them as defaults, on the belief that flexible tools create chaos as teams scale. Its power comes from one coherent data model — issues roll up into cycles, projects, and initiatives — where every object is also queryable and mutable through a public GraphQL API, a TypeScript SDK, webhooks, and an official MCP server. This ladder climbs from the atomic unit (an issue moving through a workflow) to designing an agent-driven product-operations system on top of the model.

---

## 1. [Beginner] What Linear Is and the Shape of the Tool

**Cluster:** Opinionated vs. configurable software and why Linear bets on opinion; the workspace → teams → issues container hierarchy; local-first architecture (active DB in the browser, background sync, sub-50ms actions) and keyboard-first interaction (Cmd/Ctrl-K command menu, `C` to create); where Linear fits versus Jira; the per-seat pricing shape and free-tier active-issue cap at a high level.

Linear is built on a firm opinion: there should be *one really good way* to do things, because flexible software that lets everyone invent their own workflow eventually creates chaos as an organization grows. That opinion shows up as sensible defaults you rarely need to touch. Structurally, a **workspace** is the company-level container (its own URL, `linear.app/example`); it holds one or more **teams**; teams hold **issues**; and every other concept exists to group issues or to program them. Two engineering choices define the feel: it's **local-first** (your active issue database lives in the browser and syncs to the cloud in the background, so most actions resolve in tens of milliseconds rather than hundreds) and **keyboard-first** (the `Cmd/Ctrl-K` command menu and single-key shortcuts like `C` to create mean you rarely reach for the mouse). Against Jira, Linear deliberately trades deep configurability and custom fields for speed, clarity, and a curated workflow — which is why it fits engineering-led teams and is a poor fit for compliance-heavy or cross-functional-everything orgs. Pricing is per-seat with a free tier capped on active issues (verify current numbers).

**Handle:** Write a one-paragraph explanation of *why* Linear is opinionated rather than configurable, name the workspace → team → issue hierarchy, and list two kinds of team for which Linear would be the wrong tool and why.

---

## 2. [Beginner] Issues and Workflow States

**Cluster:** The issue as atomic unit; the `TEAM-123` identifier; title + status as the only required fields and why optional-everything-else is deliberate; issue properties (priority 0–4, estimate, label, assignee, due date); workflow-state categories (Triage, Backlog, Unstarted, Started, Completed, Canceled, plus automatic Duplicate); "write issues not user stories."

The **issue** is the most basic concept in Linear; almost everything else either groups issues or acts on them. Each issue belongs to exactly one team and gets an identifier built from the team key and a number (`ENG-123`). Only two things are required — a **title** and a **status** — and that minimalism is intentional: it makes issues fast to file and discourages ceremony. Optional properties include **priority** (0 = none, 1 = urgent, 2 = high, 3 = medium, 4 = low), an **estimate**, **labels**, an **assignee**, and a **due date**. As work progresses, an issue moves through ordered **workflow states**, each belonging to a category: **Triage** (optional review inbox), **Backlog**, **Unstarted** (e.g. Todo), **Started** (e.g. In Progress / In Review), **Completed** (Done), and **Canceled** — plus a fixed **Duplicate** state applied automatically when you merge duplicates. Linear's guidance, drawn from its method, is to *write issues, not user stories*: short, plain-language descriptions of a concrete task, scoped small enough that several can be finished in a week.

**Handle:** Create five issues for a real project, each with a title that names a concrete task, correct priority, and an estimate; then walk one of them through Backlog → Started → Completed and explain what each state category means.

---

## 3. [Novice] Teams, Workflows, and Triage

**Cluster:** Teams as the real unit of configuration (own issues, workflow, cycles, labels, archive); parent/sub-teams and inherited settings; customizing a team workflow (5–7 states, clear entry/exit); Triage as the intake inbox; triage responsibility ("goalie"), triage rules, and intake from integrations.

A **team** is where configuration actually lives: each team owns its issues, its workflow states, its cycles, its labels, and its own archive, and teams can be nested as parent and **sub-teams** that inherit settings like workflow or cycles. When you customize a workflow, the practical advice is 5–7 states with clear entry and exit criteria — enough to reflect reality, few enough to stay legible. **Triage** is an optional but high-value feature: a dedicated review inbox where issues land when they're created by an integration (Slack, Sentry), filed directly into triage, or created by someone outside the team. It gives you a moment to review, label, prioritize, and route work *before* it enters the backlog, rather than letting unvetted tickets pile up in the real workflow. **Triage responsibility** assigns a rotating owner (Linear's teams call this the "goalie") — optionally driven by a PagerDuty/Opsgenie/Incident.io schedule — so someone is always accountable for intake, and **triage rules** can auto-route by conditions. On higher plans, Triage Intelligence and Triage Automations layer LLM-based suggestion and instruction-driven actions on top.

**Handle:** Turn on Triage for one team, set a workflow of 5–7 states with named entry/exit criteria, and configure triage responsibility (rotation or notification); then route three incoming issues from triage into the backlog with the right labels.

---

## 4. [Novice] Cycles — the Execution Rhythm

**Cluster:** Cycles as automated, repeating sprints; start date + duration recurring every N weeks; cycles do not end in a release; automatic rollover of incomplete issues; workload and completion stats; planning to capacity; folding bugs into cycles; the momentum principle.

**Cycles** are Linear's take on sprints, with a deliberate twist: they're automated and repeating. You set a start date and a duration and they recur every N weeks (two weeks is the most common), rather than being hand-created each time. Crucially, a cycle *does not end in a release* — it's a rhythm for focus, not a delivery gate. Issues you don't finish **roll over automatically** to the next cycle, and Linear shows estimated workload and percent-completion so you can see whether you over-committed. The discipline is to plan cycles to a realistic capacity and let unfinished work flow forward, rather than cramming; to include bugs and small fixes as part of the cycle rather than treating them as a separate track; and to keep issues small enough that several get marked Done each week, because visible progress is what sustains momentum. Cycles differ from projects in that they're a recurring schedule with no thematic grouping, where projects are intentionally curated around an outcome.

**Handle:** Configure a 2-week cycle for a team, plan it to a defensible capacity using estimates, run it for one iteration, and then write a short retro on your completion percentage and what rolled over — and why.

---

## 5. [Intermediate] Projects and Milestones

**Cluster:** Projects as time-bound work with a clear outcome; the project lead, brief, and spec; start/target dates at a granularity matching certainty; one-project-per-issue; cross-team projects; milestones as stages; project updates and health; the estimate-driven project graph.

Where cycles are *when*, **projects** are *what and why toward a deliverable*. A project groups issues toward a specific, time-bound outcome — a feature launch — and has its own page, description, progress graph, and update feed. Each project should have a named **lead** responsible for writing the brief/spec and driving delivery; other members collaborate on the brief and then write their own issues. Choose **start and target dates** at a granularity that matches your actual certainty (a quarter or half-year early on, a precise day once it's imminent) rather than faking precision. An issue belongs to at most **one project** at a time (a workaround for shared work is sub-issues assigned to different projects), and projects can be shared across multiple **teams**. Inside a project, **milestones** mark meaningful stages of completion you can filter and track against. **Project updates** carry a health signal (on-track / at-risk / off-track) plus a written note, which is how you keep stakeholders aligned asynchronously instead of in a status meeting. The project graph forecasts a completion date from the aggregate of issue **estimates** — which is the honest use of estimates: forecasting, not individual performance scoring.

**Handle:** Create a real project with a lead, a one-paragraph brief, start/target dates at appropriate granularity, and 2–3 milestones; add issues, assign estimates, and post a project update with a health status justified by the progress graph.

---

## 6. [Intermediate] Views, Filters, Labels, and Relations

**Cluster:** Views as dynamic saved filters; My Issues; view scope (personal/team/workspace); label taxonomy; issue relations (blocked/blocking, related, duplicate); sub-issues; bulk actions and the command menu.

Most of Linear's flexibility lives not in configuration but in **views** — saved sets of filters over the same underlying issues. Views are *dynamic*: an issue shows up the moment it matches the filter and disappears when it stops matching, so a view like "my team's urgent, unstarted bugs" always reflects the live state. Standard views (Backlog, Active, All, **My Issues**) come built in; you create custom ones from any filter and scope their visibility to just you, a team, or the whole workspace. Good filtering depends on a disciplined **label** taxonomy — a consistent set (by type, area, and so on) rather than a sprawl of one-off tags. **Relations** let you model how work connects: mark issues **blocked/blocking**, **related**, or **duplicate**, and use **sub-issues** to decompose a large task into finishable pieces. Because the model is clean, **bulk actions** are powerful — select all (`Cmd/Ctrl-A`), then relabel, reassign, or restatus hundreds of issues at once — and the **command menu** (`Cmd/Ctrl-K`) exposes every action contextually.

**Handle:** Design a label taxonomy for one team, build two saved views (one personal, one team-scoped) from filters, and use relations plus sub-issues to model one genuinely blocked piece of work end-to-end.

---

## 7. [Advanced] Initiatives, Roadmaps, and Continuous Planning

**Cluster:** Initiatives grouping projects under company goals; sub-initiatives; the workspace roadmap/initiatives view; tracing a feature initiative → project → cycle → issue; connecting strategy to execution without a separately-maintained deck.

**Initiatives** sit above projects: they express the company's high-level goals and organize the projects that contribute to them, answering not just *what* is being shipped but *why it matters* and *how multiple efforts connect*. An initiative holds a curated list of projects and can nest into **sub-initiatives** for larger, multi-phase efforts, and the workspace-level initiatives/roadmap view gives leadership a single place to see goals and their progress. The payoff of the whole hierarchy is that a single piece of work carries meaning at every altitude at once: a feature lives as an **initiative** (the goal), decomposes into one or more **projects** (the deliverables), whose **issues** get planned into **cycles** (the execution). Because it's one connected model rather than a roadmap deck that has to be manually reconciled against the tracker, "in progress" means something concrete — a team is actually moving scoped issues through a real cycle — and strategy stays honestly linked to execution.

**Handle:** Model one real company goal as an initiative containing 2+ projects, then trace a single feature all the way down to its issues in a cycle and write the one-sentence "why" that connects the issue back up to the initiative.

---

## 8. [Advanced] Integrations, Intake, and Automation

**Cluster:** GitHub/GitLab branch-and-PR status automation; Slack, Sentry, Figma; Customer Requests and support integrations (Intercom, Zendesk, Front, Salesforce); Linear Asks; issue SLAs; automating status to avoid "managing tickets"; the close-the-loop workflow.

Linear's strong opinion is that you should *not* be manually managing ticket status — integrations and automations should do it. The **GitHub/GitLab** integration is the canonical example: copy an issue's git branch name and the integration moves it to In Progress, then advances it as the PR is drafted, opened, reviewed, and merged, finally marking it Done. Feedback flows in through **support integrations** — Intercom, Zendesk, Front, Salesforce — which create or link Linear issues directly from a support tool, and **Customer Requests** attach the customer's exact words, company data, and the original conversation to an issue or project so product can weigh demand. **Linear Asks** turns Slack messages, emails, and web forms into routed issues for internal requests. On higher plans, **issue SLAs**, triage rules, and triage responsibility make intake scalable. The whole system is designed to *close the loop*: a customer report becomes an issue, the PR merges, the GitHub integration flips the issue to Done, and that signals support to notify the customer — no manual status-chasing anywhere in the chain.

**Handle:** Wire the GitHub (or GitLab) integration to one team so a branch/PR drives issue status automatically, connect one intake path (a support integration or Linear Asks), and document the close-the-loop flow from incoming report to customer notification.

---

## 9. [Expert] The GraphQL API, SDK, and Webhooks

**Cluster:** The public GraphQL API (the same one Linear's clients use); the `viewer` query and team-scoped access; `issueCreate`/`issueUpdate` with `stateId`; default-state behavior; the 3-minute creation window; server-side filtering and pagination; rate limits; the TypeScript SDK; webhooks (HMAC-SHA256, `Linear-Signature`, admin-only).

Everything you can do in the UI, you can do through Linear's **public GraphQL API** — it's literally the same API Linear's own applications use, so mutations you make are observed in real time by every client. The idiomatic entry point is the `viewer` query (who am I), then resolving a **team** (most objects are team-scoped), then reading or creating issues under it. The two mutations you'll use most are `issueCreate` and `issueUpdate`; when you set status you pass a `stateId`, and if you *don't* specify one on create, the issue defaults to the team's first **Backlog** state — or **Triage** if the team has triage enabled. A subtle rule worth knowing: property changes in roughly the first **3 minutes** are treated as part of creation and won't clutter the activity log. For performance and to avoid rate-limiting, **filter and paginate server-side** (order by recently-updated and page through) rather than fetching everything and filtering in code, and never poll per-issue. The **TypeScript SDK** wraps all of this with strong typing and is the recommended client. For reacting to change, register a **webhook** instead of polling: Linear pushes an HTTP POST on create/update, signed with **HMAC-SHA256** in the `Linear-Signature` header (verify it with a timing-safe comparison), and webhook management requires admin permissions.

**Handle:** Using the API or SDK, authenticate, resolve a team, create an issue programmatically, then update its state via `stateId`; separately, stand up a webhook endpoint that verifies the `Linear-Signature` and reacts to one issue event in real time.

---

## 10. [Master] Agents, MCP, and Agent-Driven Product Operations

**Cluster:** The official Linear MCP server (`https://mcp.linear.app/mcp`, OAuth 2.1 + dynamic client registration, Streamable HTTP) and its tool surface; Linear Agent, agent sessions, and bot actors; Triage Intelligence/Automations and Code Intelligence; delegating scoped issues to coding agents; designing a coherent model so agents can reason over it; governing agent access with allowlists and least privilege.

The top rung is running Linear as a system that humans and agents operate together. The official **MCP server** (`https://mcp.linear.app/mcp`) is a centrally hosted, authenticated remote server using **OAuth 2.1 with dynamic client registration** over **Streamable HTTP**, connectable natively from Claude, Cursor, and other clients; its tools find, create, and update issues, projects, and comments (with more added over time). **Linear Agent** brings agents *inside* Linear — they appear as **bot actors** in the activity log, run in agent **sessions**, can be `@`-mentioned in Slack/Teams to create context-aware issues, and can even take an entire issue end-to-end via a coding session, with **Code Intelligence** giving structural diffs for review. **Triage Intelligence** suggests assignees/labels/duplicates on incoming issues, and **Triage Automations** run instruction-based actions on the triage queue. The deepest lesson at this level isn't a feature — it's that agents reason only as well as your **data model** lets them: explicit ownership, a clean label taxonomy, real cycle boundaries, and projects connected to initiatives are what make AI summaries and automations trustworthy. Fragmented execution data produces confident, useless output — "if your execution data is fragmented, AI summaries will summarize confusion." So the master-level work is dual: keep the model coherent, and **govern** agent access with workspace allowlists and least-privilege scopes so automation is powerful without being dangerous.

**Handle:** Connect the official Linear MCP server to a client and drive a real workflow through it (create an issue, move it, comment); then write a one-page "operating model" describing the label/ownership/cycle conventions that keep your workspace legible to an agent, plus the allowlist/scope rules you'd enforce on agent access.

---
