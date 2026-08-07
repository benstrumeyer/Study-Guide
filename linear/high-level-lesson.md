# Linear — Product & Issue Management: The Full Ladder

Linear is an opinionated, keyboard-first, local-first tool for tracking issues and planning product work. Three layers, always: **the atomic layer** (issues, and the workflow states they move through — everything else exists to group or program these), **the organizing layer** (teams, triage, cycles, projects, milestones, initiatives, and views — how work is structured, planned, and made visible), and **the programmable layer** (the GraphQL API, the TypeScript SDK, webhooks, the MCP server, and Linear Agent — how humans *and* agents take actions on the model). After level 10 you will be able to file issues that are a pleasure to work, configure a team's workflow and triage, run cycles and projects with honest forecasting, connect execution to strategy through initiatives, automate status so nobody manages tickets, drive the whole model through the GraphQL API, and design an agent-driven product-operations system on top of it. The ten levels build cumulatively: every higher rung rests on the coherence of the model built in the ones before it.

**How to use this lesson:** Read it top to bottom once for the whole arc, then treat each Level section as a reference you return to when you're actually doing that thing. This file is self-contained — nothing here requires any other document — and is designed to be read aloud and discussed conversationally. Ask questions as you go; each level ends with a hands-on "Prove it" artifact that would demonstrate real mastery of that rung. A running theme worth holding onto: Linear's power is not configurability, it's *coherence* — one clean data model that both people and agents can reason over.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | What Linear is and the shape of the tool |
| 2 | Beginner | Issues and workflow states |
| 3 | Novice | Teams, workflows, and Triage |
| 4 | Novice | Cycles — the execution rhythm |
| 5 | Intermediate | Projects and milestones |
| 6 | Intermediate | Views, filters, labels, and relations |
| 7 | Advanced | Initiatives, roadmaps, and continuous planning |
| 8 | Advanced | Integrations, intake, and automation |
| 9 | Expert | The GraphQL API, SDK, and webhooks |
| 10 | Master | Agents, MCP, and agent-driven product operations |

---

## Level 1 — What Linear Is and the Shape of the Tool

**Capability:** Explain why Linear is opinionated rather than configurable, name the container hierarchy, describe the two architectural bets that define its feel, and place it correctly against alternatives.

**Cluster:** opinionated vs. flexible software; workspace → teams → issues; local-first architecture; keyboard-first interaction; Linear vs. Jira; the pricing shape at a high level.

**Teaching**

Start with the philosophy, because it explains every design decision downstream. Linear is built on a firm, almost stubborn opinion: there should be *one really good way* to do things. The founders — who came from Airbnb, Coinbase, and Uber — watched flexible productivity tools let every team invent its own workflow, which felt empowering at ten people and became chaos at two hundred. So Linear deliberately narrows the space of choices and ships strong defaults. This is the single most important thing to internalize: when Linear won't let you do something the way your old tool did, that's usually intentional, not a missing feature. The correct move is almost always to adopt the default rather than fight it.

Structurally there are three nested containers. A **workspace** is the company-level root — it has its own URL in the form `linear.app/example`, and it holds everything. Inside it live **teams**, which are the real unit of organization and configuration. Inside teams live **issues**, the atomic unit of work. Every other concept you'll learn — cycles, projects, initiatives, views, labels — exists either to *group* issues or to *program* them. If you keep that mental map (workspace holds teams, teams hold issues, everything else groups or acts on issues), you'll never be lost.

Two engineering choices define how Linear *feels*, and both are worth understanding because they shape how you should use it. First, it's **local-first**: your active issue database is stored in the browser and synced to the cloud in the background, so the vast majority of actions resolve in tens of milliseconds rather than the hundreds-to-thousands you'd see in a server-round-trip tool. For someone touching their tracker fifty-plus times a day, that latency difference compounds into a completely different working relationship with the tool — you stop dreading it. Second, it's **keyboard-first**: nearly every action has a shortcut (`C` to create an issue, `Cmd/Ctrl-K` to open the command menu, `G` then a letter to navigate), so power users triage and plan without touching the mouse. These aren't cosmetic; they're the reason Linear-native teams move the way they do.

Placed against **Jira**, Linear is the opposite trade. Jira exists because some organizations genuinely need deep configurability — custom fields, approval workflows, compliance and audit trails, per-team divergent processes. Linear refuses most of that on purpose, trading configurability for speed, clarity, and a curated workflow. That makes it an excellent fit for engineering-led product teams of roughly 5–100 and a poor fit for marketing, sales, ops, or heavily regulated enterprise work. Knowing where it *doesn't* fit is part of understanding it. Pricing is per-seat, with a genuinely usable free tier that's capped on active issues rather than on people; specific prices, caps, and which features are gated to Business/Enterprise all change, so treat any number you remember as needing verification.

**Prove it:** Write a one-paragraph explanation of why Linear is opinionated rather than configurable, name the workspace → team → issue hierarchy, describe local-first and keyboard-first in your own words, and list two kinds of team for which Linear would be the wrong choice and why.

---

## Level 2 — Issues and Workflow States

**Capability:** File issues the Linear way (minimal, concrete, scoped small), read every issue property, and move an issue correctly through its workflow-state categories.

**Cluster:** the issue as atomic unit; the `TEAM-123` identifier; required vs. optional fields; priority/estimate/label/assignee/due date; workflow-state categories; "write issues not user stories."

**Teaching**

The **issue** is the most basic concept in Linear, and almost everything else is scaffolding around it. Each issue belongs to exactly one **team** and receives an identifier assembled from the team's key and an incrementing number — `ENG-123`, `DESIGN-45`. That identifier is not decoration: it's how you reference the issue in commits, in conversation, and directly in API calls (you can pass `ENG-123` to a mutation instead of the UUID).

Only two fields are required: a **title** and a **status**. Everything else is optional, and that minimalism is a deliberate design stance — the easier it is to capture a thought as an issue, the less real work slips through the cracks. The optional properties are worth knowing precisely. **Priority** is a fixed five-point scale: 0 is no priority, 1 is urgent, 2 is high, 3 is medium, 4 is low (and in the API, unprioritized issues sort last). An **estimate** is an optional numeric size — hold the honest use of it in mind from the start: it exists to *forecast*, not to grade individuals. **Labels** are tags you'll use to build a filterable taxonomy. An **assignee** is the single person responsible. A **due date** is an optional target. There are also **relations** and **sub-issues**, which get their own treatment at Level 6.

As work progresses, an issue moves through **workflow states**, which are ordered per team and grouped into a small set of fixed *categories*. The categories are: **Triage** (an optional review inbox — Level 3), **Backlog** (accepted but unscheduled), **Unstarted** (scheduled, not begun — commonly a "Todo" status), **Started** (in flight — commonly "In Progress" and "In Review"), **Completed** (done), and **Canceled** (abandoned, won't-fix, couldn't-reproduce). There's also a special fixed **Duplicate** state, applied automatically when you mark an issue as a duplicate of another, which moves it to a Canceled-type status and merges its attachments into the canonical issue. The category is what carries the meaning; the individual status names within a category are yours to customize. This distinction matters enormously at the programmable layers — automations, the API, and agents key off the *category type* (backlog, started, completed…), not the display name, so "In Review" and "Ready to Merge" can both be Started states that tools treat identically.

Finally, the cultural rule that makes Linear issues good: **write issues, not user stories.** Linear's own method treats the "As a user, I want… so that…" template as an anti-pattern. Write a short, plain-language description of a concrete task, and scope it small enough that several issues can be finished in a single week. Large issues are demotivating because progress is invisible; small ones produce the steady drumbeat of things marked Done that sustains a team's momentum. When a task is scoped small, its diff is small, which makes review easy too — the small-issue habit pays off all the way down the pipeline.

**Prove it:** Create five issues for a real project, each titled as a concrete action, with correct priority and an estimate; then walk one of them through Backlog → Started → Completed, and explain in plain language what each state *category* signifies and why category matters more than status name.

---

## Level 3 — Teams, Workflows, and Triage

**Capability:** Treat the team as the unit of configuration, customize a workflow sensibly, and run Triage with clear ownership so incoming work is reviewed before it pollutes the backlog.

**Cluster:** teams as configuration boundary; parent/sub-teams and inheritance; workflow customization (5–7 states, entry/exit criteria); Triage as intake inbox; triage responsibility ("goalie"); triage rules and integration intake.

**Teaching**

Beginners think of Linear as issues; the leap to novice is realizing that the **team** is where the system actually lives. A team owns its own issues, its own set of workflow states, its own cycles, its own labels, and its own archive. Two teams in the same workspace can have entirely different workflows. Teams can also nest: a **parent team** can have **sub-teams** that inherit settings like workflow configuration, cycles, or labels, which lets related groups stay aligned while still operating independently where they need to. Because every issue belongs to exactly one team, "which team owns this?" is the first routing question for any piece of work.

When you customize a team's **workflow**, the hard-won guidance is 5–7 states with clear entry and exit criteria for each. Fewer than that and the states don't reflect reality; more and the board becomes illegible and nobody agrees what each column means. A representative setup (Linear's own product team uses something like this) is: Backlog category — *Icebox*, *Backlog*; Unstarted — *Todo*; Started — *In Progress*, *In Review*, *Ready to Merge*; Completed — *Done*; Canceled — *Canceled*, *Won't Fix*, *Could Not Reproduce*. Notice several statuses can share one category. You also set a **default status** for newly created issues (the first Backlog status unless you change it, or Triage if enabled).

**Triage** is the feature that separates teams who drown in tickets from teams who don't. It's a dedicated review **inbox** for a team, and issues land there in specific circumstances: when they're created by an integration (a bug from Sentry, a request from Slack), when a member of *another* team files them into your team, or when someone deliberately creates them in triage. The point is to give you a deliberate moment to review, label, prioritize, deduplicate, and route each incoming issue *before* it enters your real backlog — so unvetted noise never mixes with planned work. From the triage queue you can accept an issue into the backlog, decline it (moves it to Canceled with an optional explanatory comment), mark it a duplicate (`MM`), or snooze it to resurface later. You can even require that a priority be set before an issue is allowed to leave triage.

The organizational glue is **triage responsibility**: a rotating schedule of who's on point for monitoring the queue. Linear's teams call this person the "goalie," and engineers or PMs rotate through it weekly. You can drive the rotation off a PagerDuty, Opsgenie, Rootly, or Incident.io schedule, or run a custom one through the opened-up API, and the current owner is visible to anyone creating an issue. On top of this, **triage rules** auto-route incoming issues by conditions (customer name, source, keywords), and on higher plans **Triage Intelligence** uses an LLM to suggest assignee/label/team and surface likely duplicates, while **Triage Automations** run instruction-based actions (translate, attach a relevant doc, add context) via Linear Agent. Even without the paid intelligence, plain Triage plus a named goalie is one of the highest-leverage habits a team can adopt.

**Prove it:** Enable Triage for one team, define a 5–7 state workflow with written entry/exit criteria, set a default status, and configure triage responsibility (a rotation or at least notifications). Then process three incoming issues from the queue — one accepted into the backlog with labels, one declined with a reason, one snoozed — and explain each decision.

---

## Level 4 — Cycles: The Execution Rhythm

**Capability:** Run cycles as an automated, sustainable cadence rather than a delivery deadline, plan to real capacity, and use rollover and completion data honestly.

**Cluster:** cycles as automated repeating sprints; start date + duration; cycles don't end in a release; automatic rollover; workload/completion stats; capacity planning; bugs in cycles; the momentum principle.

**Teaching**

**Cycles** are Linear's answer to sprints, and the difference is philosophical as much as mechanical. A cycle is **automated and repeating**: you set a start day and a duration once, and cycles recur every N weeks forever — you don't hand-create "Sprint 47." Two weeks is the most common length, and Linear's own guidance is that two weeks is the sweet spot: short enough to keep other priorities in view, long enough to build something substantial. Cycles belong to a team (and can be inherited by sub-teams).

The most important thing to understand — and the thing that most distinguishes cycles from Scrum sprints — is that **a cycle does not end in a release**. It is a *rhythm for focus*, not a delivery gate. Nothing ships because a cycle ended; work ships when it's done. This reframing matters because it removes the pathological pressure to cram a cycle full and declare victory. Reinforcing that, **incomplete issues roll over automatically** to the next cycle. You never lose unfinished work and you never manually re-plan it; it simply flows forward. Linear shows you estimated **workload** and **percent completion** so you can see, honestly, whether you over-committed.

Given all that, cycle discipline is mostly about restraint and inclusion. Plan to a *realistic* capacity based on estimates and let unfinished items roll rather than overloading. **Include bugs and small fixes inside the cycle** rather than treating them as a separate, invisible track — all software has more bugs than you can fix, and pretending they live outside the cycle just makes the cycle's numbers lie. And keep issues small enough that several get marked Done each week, because the felt experience of steady completion is what actually sustains a team; the goal, in Linear's words, is healthy momentum, not a sprint to the finish. A cycle is *when* work happens on a recurring schedule with no thematic grouping — which is exactly what distinguishes it from a project, the subject of the next level, which groups work thematically around an outcome.

**Prove it:** Configure a 2-week cycle for a team, plan it to a capacity you can defend using estimates (including some bug work), run it for one iteration, then write a short retro: your completion percentage, what rolled over, and whether your capacity assumption held — with one concrete adjustment for next cycle.

---

## Level 5 — Projects and Milestones

**Capability:** Use projects for outcome-oriented, time-bound work with a real owner and honest forecasting, and structure them with milestones and health updates.

**Cluster:** projects as outcome + deadline; the lead, brief, and spec; start/target dates at certainty-appropriate granularity; one-project-per-issue; cross-team projects; milestones; project updates and health; the estimate-driven project graph; project statuses.

**Teaching**

If a cycle is *when*, a **project** is *what, and toward what outcome*. A project groups issues (and optional documents) around a specific, time-bound deliverable — the launch of a feature — and comes with its own overview page, description, progress graph, milestone list, and update feed. The mental model Linear pushes is that a feature should *start* as a project tied to a business outcome, with the problem and scope boundary defined up front, and only then get broken into issues.

Every project should have a named **lead** who is responsible for writing the brief/spec and for general execution; teammates collaborate on the brief, divide the areas of work, and then write their own issues. This "one owner who writes the brief and delivery" rule is a load-bearing part of the method — unowned projects drift. The brief itself should be short: Linear's practice is a concise project brief plus well-formed issues, not a giant spec, on the theory that if issue quality is high the team can move fast with less ceremony.

Dates are handled with a nice bit of realism. You set a **start date** and a **target date**, but you choose them at a *granularity that matches your certainty*: a year, half-year, quarter, month, or precise day. Early on you say "Q3"; as it gets imminent you tighten to a day. This lets you plan honestly instead of inventing false precision. An issue can belong to **at most one project** at a time (the sanctioned workaround for genuinely shared work is to create sub-issues and assign each to a different project), and a single project can be **shared across multiple teams**, which is how cross-functional launches are modeled — when more than one team is involved the project view splits into per-team tabs.

Inside a project, **milestones** mark meaningful stages of completion; you assign issues to milestones and can then filter and track progress against each stage. **Project updates** are short posted statuses that each carry a **health** signal — on-track, at-risk, or off-track — plus a written note, and they're the mechanism for keeping stakeholders aligned *asynchronously*, replacing the weekly status meeting. The project's **progress graph** forecasts a completion date from the *aggregate of issue estimates* — which is the honest, intended use of estimates surfacing again: as a forecasting input for the project, never as a per-person performance proxy. (Projects also have their own lifecycle **statuses** — backlog, planned, started, paused, completed, canceled — distinct from the workflow states that issues move through.)

**Prove it:** Create a real project with a named lead, a one-paragraph brief, start/target dates at appropriate granularity, and 2–3 milestones. Add issues with estimates, then post a project update whose health status you can justify by pointing at the progress graph — and note what the graph forecasts for completion versus your target date.

---

## Level 6 — Views, Filters, Labels, and Relations

**Capability:** Bend Linear to your needs through dynamic saved views and a disciplined label taxonomy, and model dependencies and decomposition with relations and sub-issues.

**Cluster:** views as dynamic saved filters; My Issues; view scope; label taxonomy; relations (blocked/blocking, related, duplicate); sub-issues; bulk actions; the command menu.

**Teaching**

Here's the resolution to an apparent paradox: Linear is opinionated and low-configuration, yet it flexes to fit many teams. The flexibility lives not in settings but in **views** — saved sets of filters over the same underlying issues. The critical property is that views are **dynamic**: an issue appears in a view the moment it matches the filter and vanishes the moment it stops matching. A view like "my team's urgent, unstarted bugs" is therefore always live and self-maintaining; you never curate it by hand. Standard views ship built-in (Backlog, Active, All, and the personal **My Issues** collection of assigned/created/subscribed issues), and you can save any filter as a custom view, scoping its visibility to just yourself, a team, or the whole workspace. Custom views can even be scoped down inside a single project as tabs.

Good filtering depends entirely on clean inputs, which is why **labels** graduate from "nice to have" to "load-bearing" at this level. A disciplined taxonomy — a consistent, shared set of labels organized by dimension (type, area, and so on) — is what makes a view like "all frontend bugs" possible. The failure mode is label sprawl: dozens of one-off tags nobody filters on, which is both noise and a signal that the taxonomy was never designed. Fewer, well-chosen, consistently-applied labels beat a large ad-hoc pile.

**Relations** let you model how work connects. You can mark an issue **blocked** by or **blocking** another (dependencies), **related** to another (soft connection), or **duplicate** of another (merges attachments and cancels the duplicate). **Sub-issues** decompose a large task into finishable child pieces — the same mechanism that doubles as the workaround for associating one logical effort with multiple projects. Modeling blockers explicitly is what lets you later ask an agent or a view "what's blocked and why," which only works if the relations were captured in the first place.

Because the data model is clean and uniform, **bulk actions** are unusually powerful: select many issues (`Cmd/Ctrl-A` selects all in a view), then relabel, reassign, restatus, or move them to a cycle or project in one motion. And the **command menu** (`Cmd/Ctrl-K`) exposes every one of these actions contextually, which is why experienced users can reorganize hundreds of issues faster than someone else can drag three. This is also the level where the payoff of the earlier discipline becomes tangible: the small, well-labeled, well-related issues you were taught to write are exactly what make views, bulk edits, and (later) agent reasoning work.

**Prove it:** Design a label taxonomy for one team (name the dimensions and the values under each). Build two saved views from filters — one personal, one team-scoped — and confirm they update as issue state changes. Then take one genuinely blocked piece of work and model it fully with a blocking relation and sub-issues, and describe the view you'd use to monitor blocked work.

---

## Level 7 — Initiatives, Roadmaps, and Continuous Planning

**Capability:** Connect execution to strategy by grouping projects under initiatives, and trace any feature from company goal down to a live issue in a cycle.

**Cluster:** initiatives as company goals grouping projects; sub-initiatives; the workspace initiatives/roadmap view; the initiative → project → cycle → issue chain; strategy connected to execution without a separate deck.

**Teaching**

**Initiatives** are the layer above projects, and they answer a different question. Issues answer "what am I doing right now," cycles answer "what are we doing this fortnight," projects answer "what deliverable are we shipping" — initiatives answer "**why does this work matter**, and how do multiple efforts connect toward a company goal." An initiative organizes a curated set of **projects** that contribute to one high-level objective, and it can nest into **sub-initiatives** so a large strategic area can be broken into smaller ones that still roll up. There's a workspace-level initiatives view (and roadmap views) built for exactly this altitude — leadership can see the goals, the projects under each, their health, and their timelines in one place, group by start/target date, and spot dependencies.

The reason the whole hierarchy is worth the effort is that it makes a single piece of work carry meaning at **every altitude simultaneously**, in one connected model rather than four tools that have to be manually reconciled. Concretely, a feature exists as an **initiative** (the strategic goal), decomposes into one or more **projects** (the deliverables, each with a lead and a brief), whose **issues** get planned into **cycles** (the execution rhythm) and worked to Done. Because it's one model, "in progress" means something you can verify: a roadmap item is in progress not because someone mentioned it in a meeting, but because a team is demonstrably moving scoped issues through a real cycle. That's the essence of *continuous planning* in Linear — strategy stays honestly and mechanically linked to execution, and a PM can convert live execution data into stakeholder language without maintaining a separate slide deck that's out of date the moment it's made.

This connectedness is also the setup for everything in Levels 9 and 10. The reason a clean initiative → project → cycle → issue chain matters so much is that it's what lets automated reporting and AI actually be trustworthy: when the hierarchy is real, an agent asked "how's initiative X going?" can answer from live, coherent data. When it's fragmented — projects not tied to initiatives, issues not in cycles, ownership unclear — any summary layered on top just launders the confusion.

**Prove it:** Model one real company goal as an initiative containing at least two projects. Trace a single feature all the way down — initiative → project → the issues planned into a cycle — and write the one-sentence "why" that connects a specific issue back up to the initiative. Then describe what the roadmap view tells a leader that the project view alone does not.

---

## Level 8 — Integrations, Intake, and Automation

**Capability:** Wire Linear so that status maintains itself and work flows in from where it's actually reported, and design a close-the-loop pipeline from customer feedback to notification.

**Cluster:** GitHub/GitLab status automation; Slack, Sentry, Figma; Customer Requests and support integrations; Linear Asks; issue SLAs; automating away ticket-management; the close-the-loop workflow.

**Teaching**

Linear's strong opinion at this level is that **you should not be manually managing ticket status** — the hidden cost of software development is the constant disruption of updating tasks, and integrations exist to eliminate it. The canonical example is the **GitHub/GitLab** integration. You copy an issue's auto-generated git branch name, and from then on the issue moves itself: opening a branch/PR flips it to In Progress, review moves it to In Review, and merging the PR marks it Done. Nobody drags a card. Other integrations feed the same loop: **Sentry** creates issues from errors, **Slack**/Microsoft Teams create issues from conversations (and, with Linear Agent, `@`-mentioning Linear drafts a context-aware issue), and **Figma** links designs.

The other half is **intake** — getting work in from where it's genuinely reported rather than expecting reporters to come to Linear. **Support integrations** (Intercom, Zendesk, Front, Salesforce) let a support agent create or link a Linear issue directly from their support tool, and **Customer Requests** attach the customer's exact words, their company/account context, and a record of the original conversation to a Linear issue or project — so the product team can see *how much* real demand sits behind a request, not just that it exists. For internal work, **Linear Asks** turns Slack messages, emails, and web forms into routed issues with standardized templates and minimal required fields, so a bug report or IT ticket becomes a well-formed issue in one step. On higher plans, **issue SLAs** put a clock on time-sensitive work, and triage rules plus triage responsibility (Level 3) make the whole intake funnel scalable.

Put together, these compose into a **close-the-loop** system, which is the artifact to aim for. A customer writes in through Intercom; the support agent files it, and a template routes bugs to the engineering triage queue and feature requests to the product triage queue, with a first pass at duplicate detection. The triage goalie for the week reviews it — takes it, assigns it, or attaches it to the right project. An engineer builds the fix and merges the PR; the GitHub integration marks the issue Done; and *that* status change signals support to close the loop with the original customer. The key insight is that the value isn't any single integration — it's wiring the handoffs so information funnels in consistently and status propagates out automatically, so no human spends their day chasing state.

**Prove it:** Wire the GitHub or GitLab integration to one team so branch/PR activity drives issue status with no manual moves. Connect one intake path (a support integration, or Linear Asks). Then document the full close-the-loop flow for a real report — from where it enters, through triage and build, to the automated Done and the customer notification — and name the one place a human decision is actually required.

---

## Level 9 — The GraphQL API, SDK, and Webhooks

**Capability:** Read and mutate Linear programmatically through its GraphQL API and SDK, and react to change in real time with signed webhooks rather than polling.

**Cluster:** the public GraphQL API; the `viewer` query and team-scoped access; `issueCreate`/`issueUpdate` and `stateId`; default-state behavior; the 3-minute creation window; server-side filtering and pagination; rate limits; the TypeScript SDK; webhooks and signature verification.

**Teaching**

Everything you can do in the Linear UI, you can do through its **public GraphQL API** — and crucially it is *the same API Linear's own applications use*, so any mutation you make is observed in real time by every connected client, exactly as if a person had done it in the app. This is what makes the programmable layer trustworthy: there's no second-class "integration API" that behaves differently.

The idiomatic shape of API work is a small ladder. Start with the **`viewer`** query to establish who you're authenticated as. Because most objects are **team-scoped**, resolve the **team** you want to operate on next (get its id). Then read or mutate issues under it. The two mutations you'll reach for constantly are **`issueCreate`** and **`issueUpdate`**. When you set an issue's status you pass a **`stateId`** (the id of a workflow state). Two behaviors are worth committing to memory: if you create an issue *without* specifying a state, it defaults to the team's first **Backlog** state — or the **Triage** state if that team has triage enabled; and property changes made in roughly the **first three minutes** after creation are treated as part of the creation event and won't appear as separate entries in the activity log, which keeps programmatic setup from spamming the history. You can address issues in mutations by either their UUID or their human identifier (`ENG-123`).

The discipline that separates a robust integration from one that gets rate-limited is doing work **server-side**. Filter in your GraphQL query rather than fetching everything and filtering in code; **paginate** properly (order by most-recently-updated and page forward with cursors); and never poll each issue individually — there's essentially never a good reason to, and it's the fastest way to get throttled. The recommended client is the official **TypeScript SDK**, which exposes the full schema with strong typing so your reads and mutations are checked at compile time; the raw schema is also explorable in Apollo Studio without logging in.

For staying current, prefer **webhooks** over polling. A webhook is an HTTP(S) push Linear sends the moment an issue, comment, project, or other resource is created or updated — often within milliseconds — and the payload includes the changed object and the previous values of changed properties. Two operational must-knows: creating and managing webhooks requires **admin** permissions, and every payload is signed with **HMAC-SHA256**, delivered in the **`Linear-Signature`** header (lowercase hex over the raw request body). You *must* verify it, and you must verify it with a **timing-safe comparison** — ordinary string equality leaks information through timing and is a real vulnerability. Webhooks are how you trigger CI, sync to another system, or (next level) wake an agent, without hammering the API.

**Prove it:** Using the API or the TypeScript SDK, authenticate, resolve a team, create an issue programmatically, then update its state by passing a `stateId`. Separately, stand up a webhook endpoint that verifies the `Linear-Signature` with a timing-safe comparison and reacts to one issue event in real time — and explain why you filtered/paginated server-side rather than in code.

---

## Level 10 — Agents, MCP, and Agent-Driven Product Operations

**Capability:** Operate Linear as a system humans and agents share — drive it through the MCP server, delegate work to agents, and design the model and governance so that automation is powerful, trustworthy, and safe.

**Cluster:** the official Linear MCP server (URL, OAuth 2.1 + dynamic client registration, Streamable HTTP) and its tool surface; Linear Agent, agent sessions, bot actors; Triage Intelligence/Automations; Code Intelligence and coding sessions; delegating scoped issues to agents; designing a coherent model for AI; governing access with allowlists and least privilege.

**Teaching**

The master rung is not a feature you toggle — it's running Linear as an operating system that people and agents drive together, which is exactly the posture you're in when you work *through* MCP rather than clicking the UI. Two things have to be true at once: the agent needs good tools, and the underlying model has to be coherent enough for those tools to reason over. Get both right and Linear becomes genuinely self-driving in places; get the tools without the coherence and you get confident nonsense.

The tooling. Linear ships an **official MCP server** at `https://mcp.linear.app/mcp`. It's a centrally hosted, authenticated *remote* server that follows the authenticated-remote-MCP spec: authentication is **OAuth 2.1 with dynamic client registration**, transport is **Streamable HTTP**, and you can connect to it natively from clients like Claude, Cursor, Codex, and others (or via the `mcp-remote` shim for clients that don't yet speak remote MCP). Its tools **find, create, and update** objects in Linear — issues, projects, comments — with the surface expanding over time. Because auth is OAuth-scoped to a real Linear identity, the agent acts *as* a principal with real permissions, and its actions show up in history as a **bot actor**, so there's an audit trail distinguishing agent changes from human ones. Beyond raw MCP, **Linear Agent** puts agents inside the product: they run in **agent sessions** (whose activities — thoughts, tool calls, responses, errors — are observable), can be `@`-mentioned in Slack/Teams to create context-aware issues, and can be handed an entire issue to take end-to-end as a **coding session**, with **Code Intelligence** producing structural diffs you review and merge inside Linear. On the intake side, **Triage Intelligence** analyzes each new issue against your history to suggest assignee/label/team and flag duplicates, and **Triage Automations** carry out instruction-based actions on the triage queue. Linear Agent can itself connect to *other* MCP servers, pulling external context into its Linear workflows — and admins gate that with allowlists.

The coherence. This is the part people skip and shouldn't, and it's the through-line of this entire ladder. Agents reason only as well as your **data model** lets them. Explicit ownership, a clean and consistent **label** taxonomy, real **cycle** boundaries, issues actually planned into cycles, and **projects** connected to **initiatives** — these are not tidiness for its own sake; they are the preconditions for AI being useful instead of noisy. The blunt way to say it: *if your execution data is fragmented, AI summaries will summarize confusion.* A "how is this initiative tracking?" question only has a real answer if the initiative → project → cycle → issue chain is genuinely wired up. So the highest-leverage work at this level is often *not* prompting — it's the model design from Levels 3–7 that makes the model legible to a machine. Everything you did to make the workspace good for humans is what makes it safe to point an agent at.

The governance. Precisely because an MCP-connected agent can act with real permissions, you design its access deliberately. Use workspace-level **MCP permissions and allowlists** to control which servers and actions are available; scope agent access to **least privilege** (read-only where reads suffice; write access only to the teams/projects it should touch); prefer per-agent, per-environment credentials over shared long-lived keys; and lean on the **bot-actor audit trail** and agent-session logs to review what ran, when, and on whose behalf. The goal is the same one that runs through the whole tool: a system where the fast path is also the safe path, so both people and agents can move quickly without creating chaos.

**Prove it:** Connect the official Linear MCP server to a client and drive a real workflow through it end-to-end — create an issue, move it through states, comment, associate it with a project. Then write a one-page *operating model* for an agent-legible workspace: the ownership, label, cycle, and project-to-initiative conventions that keep the data coherent, plus the allowlist and least-privilege scope rules you'd enforce on agent access — and one concrete example of a question an agent could answer correctly *because* the model is coherent, and would answer wrongly if it weren't.

---

## Glossary

**Agent (Linear Agent)** — An AI actor that works inside Linear: assignable, `@`-mentionable, able to run triage automations or take a coding task end-to-end; its actions appear as a bot actor.

**Agent session** — One unit of an agent's work, containing the observable activities performed during a task.

**Archive** — Per-team store of inactive issues; deleted projects are recoverable for 30 days.

**Asks (Linear Asks)** — Intake that turns Slack messages, emails, and web forms into routed, templated issues for internal requests.

**Assignee** — The single person responsible for an issue (optional).

**Backlog** — Workflow-state category for accepted-but-unscheduled issues; default landing spot for new issues unless Triage is on.

**Bot actor** — The non-human entity shown in history when a change was made by an integration, agent, or automation.

**Command menu** — The `Cmd/Ctrl-K` action palette; the hub of keyboard-first operation.

**Customer Request** — Customer feedback linked to an issue/project, carrying the customer's words, account context, and original conversation.

**Cycle** — An automated, repeating sprint (start date + duration, recurs every N weeks); does not end in a release; incomplete issues roll over.

**Due date** — Optional target date on an issue.

**Duplicate** — Fixed workflow state applied when merging duplicates; the duplicate is Canceled and its attachments merge into the canonical issue (`MM`).

**Estimate** — Optional numeric sizing; honest use is forecasting via the project graph, not scoring people.

**GraphQL API** — Linear's public API (the same one its clients use); mutations are seen in real time by all clients.

**Identifier** — An issue's `TEAM-number` handle (e.g. `ENG-123`), usable in API calls instead of the UUID.

**Initiative** — A company goal grouping the projects that contribute to it; can nest into sub-initiatives.

**Insights** — Built-in analytics/reporting and custom dashboards over workspace data.

**Issue** — The atomic unit of work; belongs to one team; requires only title + status.

**Keyboard-first** — Design principle that nearly every action has a shortcut.

**Label** — Optional tag; the basis of a filterable taxonomy that views depend on.

**Local-first** — Active issue DB kept in the browser, synced in the background, giving sub-50ms actions.

**MCP server (Linear)** — Official Model Context Protocol server at `https://mcp.linear.app/mcp`; OAuth 2.1 + dynamic client registration over Streamable HTTP; lets AI clients find/create/update issues, projects, and comments.

**Milestone** — A stage of completion inside a project; issues are assigned to milestones for tracking.

**My Issues** — Built-in views of issues assigned to, created by, or subscribed to by you.

**Priority** — Fixed scale: 0 none, 1 urgent, 2 high, 3 medium, 4 low.

**Project** — Time-bound work with a clear outcome, with a lead, brief, progress graph, and updates; an issue belongs to at most one; can span teams.

**Project status** — A project's lifecycle stage: backlog, planned, started, paused, completed, canceled (distinct from issue workflow states).

**Project update** — A posted status carrying health (on-track/at-risk/off-track) plus a note; keeps stakeholders aligned asynchronously.

**Relation** — Typed link between issues: blocked/blocking, related, duplicate.

**Roadmap** — Time-oriented view of projects/initiatives connecting strategy to timelines.

**Rollover** — Automatic movement of unfinished issues from a completed cycle into the next.

**SDK (TypeScript)** — Official typed client wrapping the GraphQL schema; the recommended way to integrate.

**SLA (issue SLA)** — Time-bound service-level commitment on issues (higher plans).

**Sub-issue** — Child issue decomposing a larger task; also the workaround for multi-project association.

**Sub-team** — Team nested under a parent, inheriting settings like workflow, cycles, or labels.

**Status (workflow state)** — The stage an issue is in; ordered per team, grouped into categories (Triage, Backlog, Unstarted, Started, Completed, Canceled + Duplicate); required.

**Team** — The unit of configuration; owns its issues, workflow, cycles, labels, and archive; every issue belongs to exactly one.

**Triage** — Optional per-team review inbox for incoming work before it enters the backlog (`G` then `T`).

**Triage Automations** — Instruction-based actions run by Linear Agent on the triage queue (higher plans).

**Triage Intelligence** — LLM suggestions of assignee/label/team and duplicate detection on new triage issues (higher plans).

**Triage responsibility** — Rotating ownership of the triage queue (the "goalie"), optionally driven by a paging schedule.

**Triage rules** — Condition-based auto-routing of incoming issues.

**View** — A dynamic saved filter over issues; scoped to you, a team, or the workspace.

**Webhook** — Signed HTTP push (HMAC-SHA256 in `Linear-Signature`) on create/update; admin-only; the alternative to polling.

**Workflow** — The ordered statuses a team's issues move through; best kept to ~5–7 with clear entry/exit criteria.

**Workspace** — The company-level container (own URL); called "Organization" in the API; users can belong to several.
