---
title: Linear — Product & Issue Management — Dictionary
tags: [linear, project-management, glossary, reference, mcp, graphql]
---

# Linear — Product & Issue Management — Dictionary

Alphabetically sorted glossary of Linear's terms of art. Each entry is a plain-language definition of 1–3 sentences with a brief example where it clarifies the concept. Plan gating and exact figures (prices, active-issue caps, rate limits) change with releases — check [linear.app/docs](https://linear.app/docs) and [linear.app/pricing](https://linear.app/pricing) for current values.

---

## A

**Agent (Linear Agent)**
An AI actor that works *inside* Linear alongside people — it can be assigned issues, `@`-mentioned in Slack/Teams to create context-aware issues, run instruction-based triage automations, or take a coding task end-to-end. Agent actions appear in the activity log as a bot actor.

**Agent session**
A unit of an agent's work in Linear, containing the observable activities (thoughts, tool calls, responses, prompts, errors) performed during one task. Sessions are how agent behavior is surfaced and reviewed.

**Archive**
A per-team store of issues no longer kept in the active backlog. Archive rules can be defined in team settings; deleted projects sit in a "recently deleted" area for 30 days before permanent deletion.

**Asks (Linear Asks)**
An intake feature that turns Slack messages, emails, and web forms into routed Linear issues, standardized with templates and required fields. Used for internal requests like bug reports, IT tickets, and feature ideas.

**Assignee**
The single person responsible for an issue. Optional, like most issue properties.

## B

**Backlog**
A workflow-state category for issues that are accepted but not yet scheduled. Each team has its own backlog and can add multiple backlog statuses; by default the first backlog status is where new issues land (unless Triage is on).

**Bot actor**
The non-human entity shown in activity feeds when a change was made by an integration, an AI agent, or an automation rather than a person.

## C

**Command menu**
The searchable action palette opened with `Cmd/Ctrl-K`. It surfaces actions contextually based on your current view or selection and is central to Linear's keyboard-first design.

**Customer Request**
A piece of customer feedback linked to a Linear issue or project, carrying the customer's exact words, company/account context, and a record of the original conversation. Lets product teams weigh real demand behind work.

**Cycle**
Linear's version of a sprint: an automated, repeating planning period (set a start date and duration; it recurs every N weeks). Cycles do not end in a release, and incomplete issues roll over automatically to the next one.

## D

**Due date**
An optional target date on an issue. Some intake flows apply automatic deadlines to communicate urgency.

**Duplicate**
A fixed workflow state applied automatically when you mark an issue as a duplicate of another; the duplicate is moved to a Canceled-type status and its attachments/customer requests merge into the canonical issue. Triggerable with `MM`.

## E

**Estimate**
An optional numeric sizing on an issue. Its honest use is forecasting: the project graph aggregates estimates to predict a completion date — not to score individual performance.

## G

**GraphQL API**
Linear's public API — the same one Linear's own clients use — for querying and mutating every entity. Mutations are observed in real time by all connected clients. Explorable via Apollo Studio; wrapped by the TypeScript SDK.

## I

**Identifier**
An issue's short handle, built from the team key plus a number, e.g. `ENG-123`. Usable directly in API mutations in place of the UUID.

**Initiative**
A high-level company goal that organizes the projects contributing to it, expressing *why* the work matters and *how* efforts connect. Can nest into sub-initiatives; presented in a workspace-level initiatives view for leadership.

**Insights**
Linear's built-in analytics/reporting: aggregate, segment, and visualize workspace data, and build custom dashboards to monitor metrics like cycle completion and bottlenecks.

**Issue**
The atomic unit of work in Linear. Belongs to exactly one team, requires only a title and status, and optionally carries priority, estimate, labels, assignee, due date, relations, and sub-issues.

## K

**Keyboard-first**
The design principle that nearly every action is reachable by keyboard — `C` to create, `Cmd/Ctrl-K` for the command menu, `G` then a key to navigate — to build muscle memory and speed.

## L

**Label**
An optional tag on issues, used to build a consistent taxonomy (by type, area, etc.) that filtering and views depend on. Over-proliferation of one-off labels undermines their value.

**Local-first**
Linear's architecture choice of keeping the active issue database in the browser and syncing to the cloud in the background, yielding sub-50ms responsiveness for most actions.

## M

**MCP server (Linear)**
The official Model Context Protocol server at `https://mcp.linear.app/mcp` — a centrally hosted, authenticated remote server using OAuth 2.1 with dynamic client registration over Streamable HTTP — that lets AI clients find, create, and update issues, projects, and comments.

**Milestone**
A marker of a meaningful stage of completion inside a project. Issues are assigned to milestones so you can filter by them and see how close a stage is to done.

**My Issues**
A built-in curated set of views showing issues assigned to you (most relevant first), issues you created, and issues you're subscribed to.

## P

**Priority**
An optional issue property on a fixed scale: 0 = none, 1 = urgent, 2 = high, 3 = medium, 4 = low. In the API, unprioritized issues sort last.

**Project**
A unit of work with a clear, time-bound outcome (e.g. a feature launch), comprising issues and optional documents, with its own page, progress graph, health updates, and a named lead. An issue belongs to at most one project; projects can span teams.

**Project status**
The lifecycle stage of a *project* (distinct from issue workflow states), grouped by type: backlog, planned, started, paused, completed, canceled. Names and colors are customizable per workspace.

**Project update**
A posted status on a project capturing its health (on-track / at-risk / off-track) plus a written note, used to keep stakeholders aligned asynchronously.

## R

**Relation**
A typed link between issues — blocked/blocking, related, or duplicate — used to model dependencies and connections.

**Roadmap**
A time-oriented view of projects and initiatives that connects strategy to timelines; leadership uses it to spot dependencies and forecast completion from historical data.

**Rollover**
The automatic movement of incomplete issues from a finished cycle into the next one, so unfinished work is never lost or manually re-planned.

## S

**SDK (TypeScript)**
Linear's official client library exposing the GraphQL schema with full typing; the recommended way to read and mutate data programmatically.

**SLA (issue SLA)**
A time-bound service-level commitment on issues (e.g. respond/resolve within X), used to enforce urgency on intake. Available on higher plans.

**Sub-issue**
A child issue used to decompose a larger task into finishable pieces; also the workaround for associating work with more than one project.

**Sub-team**
A team nested under a parent team that can inherit settings such as workflow, cycles, or labels, keeping related groups aligned while working independently.

**Status (workflow state)**
The stage an issue is in. Statuses are ordered per team and grouped into categories: Triage, Backlog, Unstarted, Started, Completed, Canceled (plus the automatic Duplicate). Required on every issue.

## T

**Team**
The real unit of configuration: a group that owns its issues, workflow states, cycles, labels, and archive. Teams can nest as parent/sub-teams. Issues always belong to exactly one team.

**Triage**
An optional per-team review inbox where incoming issues (from integrations, from other teams, or filed into triage) wait to be reviewed, labeled, prioritized, and routed before entering the backlog. Navigate with `G` then `T`.

**Triage Automations**
Instruction-based actions carried out by Linear Agent on issues in the triage queue (e.g. translate, attach relevant docs, add context). Higher-plan feature.

**Triage Intelligence**
LLM analysis of each new triage issue against existing ones to suggest assignee/label/team and surface likely duplicates or related issues. Higher-plan feature.

**Triage responsibility**
A rotating ownership schedule for monitoring incoming triage issues (the "goalie"), optionally driven by a PagerDuty/Opsgenie/Incident.io schedule.

**Triage rules**
Condition-based routing that automatically directs incoming issues to the right team or assignee.

## V

**View**
A saved set of filters over issues. Views are dynamic — issues appear when they match and leave when they don't — and can be scoped to you, a team, or the whole workspace.

## W

**Webhook**
An HTTP(S) push notification Linear sends when data is created or updated, signed with HMAC-SHA256 in the `Linear-Signature` header (verify with a timing-safe comparison). Admin permissions required; the preferred alternative to polling.

**Workflow**
The ordered set of statuses an issue moves through, defined per team. Best kept to ~5–7 states with clear entry/exit criteria.

**Workspace**
The company-level container for all teams, issues, and settings, with its own URL (`linear.app/example`). Called "Organization" in the API. A user can belong to multiple workspaces.
