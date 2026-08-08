Linear. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/high-level-lesson.md)
5. [What Linear Is And The Shape Of The Tool](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L01-what-linear-is-and-the-shape-of-the-tool.md)
6. [Issues And Workflow States](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L02-issues-and-workflow-states.md)
7. [Teams Workflows And Triage](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L03-teams-workflows-and-triage.md)
8. [Cycles The Execution Rhythm](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L04-cycles-the-execution-rhythm.md)
9. [Projects And Milestones](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L05-projects-and-milestones.md)
10. [Views Filters Labels And Relations](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L06-views-filters-labels-and-relations.md)
11. [Initiatives Roadmaps And Continuous Planning](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L07-initiatives-roadmaps-and-continuous-planning.md)
12. [Integrations Intake And Automation](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L08-integrations-intake-and-automation.md)
13. [Graphql Api Sdk And Webhooks](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L09-graphql-api-sdk-and-webhooks.md)
14. [Agents Mcp And Agent Driven Product Operations](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/lessons/L10-agents-mcp-and-agent-driven-product-operations.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/linear/dictionary.md)


Part 1. Index.

Linear, Product & Issue Management for Software Teams.
From "I file tickets in Linear" to "I design a coherent, agent driven product operations system on top of Linear's model and drive it through the API and MCP."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)
High level lesson (the full ladder, self contained, read aloud)

Lessons.
L01: what linear is and the shape of the tool
L02: issues and workflow states
L03: teams, workflows, and triage
L04: cycles, the execution rhythm
L05: projects and milestones
L06: views, filters, labels, and relations
L07: initiatives, roadmaps, and continuous planning
L08: integrations, intake, and automation
L09: the graphql api, sdk, and webhooks
L10: agents, mcp, and agent driven product operations

What this covers.

Linear is an opinionated, keyboard first, local first issue tracker and product planning tool built around a single coherent data model: issues roll up into cycles, projects, and initiatives, and every one of those objects is queryable and mutable through a public GraphQL API, a TypeScript SDK, webhooks, and an official MCP server. This guide climbs from the atomic unit (an issue moving through a workflow) all the way to designing an agent driven product operations system, which is the rung that matters most when you're driving Linear through MCP rather than clicking around the UI.

The three layers.
The atomic layer, issues and the workflow states they move through. Everything else groups or programs these.
The organizing layer, teams, triage, cycles, projects, milestones, initiatives, views. How work is structured, planned, and made visible.
The programmable layer, the GraphQL API, SDK, webhooks, the MCP server, and Linear Agent. How humans and agents take actions on the model.


Part 2. Rubric.

Linear, Product & Issue Management: 1, 10 Self Assessment Rubric.

How to use this rubric.

Read each level and ask: "Can I do this reliably, without looking it up, and explain why it's designed that way?" If yes, you're at that level. Most engineers who use Linear daily sit between 3 and 6, they file good issues and run cycles, but haven't internalized projects/initiatives as a planning system or touched the API/MCP layer. Levels 8, 10 require deliberate work: wiring integrations, driving the GraphQL API, and designing agent driven operations, not just day to day ticketing.

Plan names, per seat prices, active issue caps, and which features are gated to Business/Enterprise all change. Verify current details at linear.app/pricing and linear.app/docs before relying on any specific figure.


Part 3. Concepts.

Linear, Product & Issue Management: CONCEPTS Ladder.

Linear is an opinionated, keyboard first, local first tool for tracking issues and planning product work. It is not a configurable everything board; it makes deliberate choices about how software teams should work and encodes them as defaults, on the belief that flexible tools create chaos as teams scale. Its power comes from one coherent data model, issues roll up into cycles, projects, and initiatives, where every object is also queryable and mutable through a public GraphQL API, a TypeScript SDK, webhooks, and an official MCP server. This ladder climbs from the atomic unit (an issue moving through a workflow) to designing an agent driven product operations system on top of the model.
Beginner What Linear Is and the Shape of the Tool.

Cluster: Opinionated vs. configurable software and why Linear bets on opinion; the workspace becomes teams becomes issues container hierarchy; local first architecture (active DB in the browser, background sync, sub 50ms actions) and keyboard first interaction (Cmd/Ctrl K command menu, C to create); where Linear fits versus Jira; the per seat pricing shape and free tier active issue cap at a high level.

Linear is built on a firm opinion: there should be one really good way to do things, because flexible software that lets everyone invent their own workflow eventually creates chaos as an organization grows. That opinion shows up as sensible defaults you rarely need to touch. Structurally, a workspace is the company level container (its own URL, ); it holds one or more teams; teams hold issues; and every other concept exists to group issues or to program them. Two engineering choices define the feel: it's local first (your active issue database lives in the browser and syncs to the cloud in the background, so most actions resolve in tens of milliseconds rather than hundreds) and keyboard first (the command menu and single key shortcuts like C to create mean you rarely reach for the mouse). Against Jira, Linear deliberately trades deep configurability and custom fields for speed, clarity, and a curated workflow, which is why it fits engineering led teams and is a poor fit for compliance heavy or cross functional everything orgs. Pricing is per seat with a free tier capped on active issues (verify current numbers).

Handle: Write a one paragraph explanation of why Linear is opinionated rather than configurable, name the workspace becomes team becomes issue hierarchy, and list two kinds of team for which Linear would be the wrong tool and why.
Beginner Issues and Workflow States.

Cluster: The issue as atomic unit; the identifier; title + status as the only required fields and why optional everything else is deliberate; issue properties (priority 0, 4, estimate, label, assignee, due date); workflow state categories (Triage, Backlog, Unstarted, Started, Completed, Canceled, plus automatic Duplicate); "write issues not user stories."

The issue is the most basic concept in Linear; almost everything else either groups issues or acts on them. Each issue belongs to exactly one team and gets an identifier built from the team key and a number. Only two things are required, a title and a status, and that minimalism is intentional: it makes issues fast to file and discourages ceremony. Optional properties include priority (0 = none, 1 = urgent, 2 = high, 3 = medium, 4 = low), an estimate, labels, an assignee, and a due date. As work progresses, an issue moves through ordered workflow states, each belonging to a category: Triage (optional review inbox), Backlog, Unstarted (e.g. Todo), Started (e.g. In Progress / In Review), Completed (Done), and Canceled, plus a fixed Duplicate state applied automatically when you merge duplicates. Linear's guidance, drawn from its method, is to write issues, not user stories: short, plain language descriptions of a concrete task, scoped small enough that several can be finished in a week.

Handle: Create five issues for a real project, each with a title that names a concrete task, correct priority, and an estimate; then walk one of them through Backlog becomes Started becomes Completed and explain what each state category means.
Novice Teams, Workflows, and Triage.

Cluster: Teams as the real unit of configuration (own issues, workflow, cycles, labels, archive); parent/sub teams and inherited settings; customizing a team workflow (5, 7 states, clear entry/exit); Triage as the intake inbox; triage responsibility ("goalie"), triage rules, and intake from integrations.

A team is where configuration actually lives: each team owns its issues, its workflow states, its cycles, its labels, and its own archive, and teams can be nested as parent and sub teams that inherit settings like workflow or cycles. When you customize a workflow, the practical advice is 5, 7 states with clear entry and exit criteria, enough to reflect reality, few enough to stay legible. Triage is an optional but high value feature: a dedicated review inbox where issues land when they're created by an integration (Slack, Sentry), filed directly into triage, or created by someone outside the team. It gives you a moment to review, label, prioritize, and route work before it enters the backlog, rather than letting unvetted tickets pile up in the real workflow. Triage responsibility assigns a rotating owner (Linear's teams call this the "goalie"), optionally driven by a PagerDuty/Opsgenie/Incident.io schedule, so someone is always accountable for intake, and triage rules can auto route by conditions. On higher plans, Triage Intelligence and Triage Automations layer LLM based suggestion and instruction driven actions on top.

Handle: Turn on Triage for one team, set a workflow of 5, 7 states with named entry/exit criteria, and configure triage responsibility (rotation or notification); then route three incoming issues from triage into the backlog with the right labels.
Novice Cycles, the Execution Rhythm.

Cluster: Cycles as automated, repeating sprints; start date + duration recurring every N weeks; cycles do not end in a release; automatic rollover of incomplete issues; workload and completion stats; planning to capacity; folding bugs into cycles; the momentum principle.

Cycles are Linear's take on sprints, with a deliberate twist: they're automated and repeating. You set a start date and a duration and they recur every N weeks (two weeks is the most common), rather than being hand created each time. Crucially, a cycle does not end in a release, it's a rhythm for focus, not a delivery gate. Issues you don't finish roll over automatically to the next cycle, and Linear shows estimated workload and percent completion so you can see whether you over committed. The discipline is to plan cycles to a realistic capacity and let unfinished work flow forward, rather than cramming; to include bugs and small fixes as part of the cycle rather than treating them as a separate track; and to keep issues small enough that several get marked Done each week, because visible progress is what sustains momentum. Cycles differ from projects in that they're a recurring schedule with no thematic grouping, where projects are intentionally curated around an outcome.

Handle: Configure a 2 week cycle for a team, plan it to a defensible capacity using estimates, run it for one iteration, and then write a short retro on your completion percentage and what rolled over, and why.
Intermediate Projects and Milestones.

Cluster: Projects as time bound work with a clear outcome; the project lead, brief, and spec; start/target dates at a granularity matching certainty; one project per issue; cross team projects; milestones as stages; project updates and health; the estimate driven project graph.

Where cycles are when, projects are what and why toward a deliverable. A project groups issues toward a specific, time bound outcome, a feature launch, and has its own page, description, progress graph, and update feed. Each project should have a named lead responsible for writing the brief/spec and driving delivery; other members collaborate on the brief and then write their own issues. Choose start and target dates at a granularity that matches your actual certainty (a quarter or half year early on, a precise day once it's imminent) rather than faking precision. An issue belongs to at most one project at a time (a workaround for shared work is sub issues assigned to different projects), and projects can be shared across multiple teams. Inside a project, milestones mark meaningful stages of completion you can filter and track against. Project updates carry a health signal (on track / at risk / off track) plus a written note, which is how you keep stakeholders aligned asynchronously instead of in a status meeting. The project graph forecasts a completion date from the aggregate of issue estimates, which is the honest use of estimates: forecasting, not individual performance scoring.

Handle: Create a real project with a lead, a one paragraph brief, start/target dates at appropriate granularity, and 2, 3 milestones; add issues, assign estimates, and post a project update with a health status justified by the progress graph.
Intermediate Views, Filters, Labels, and Relations.

Cluster: Views as dynamic saved filters; My Issues; view scope (personal/team/workspace); label taxonomy; issue relations (blocked/blocking, related, duplicate); sub issues; bulk actions and the command menu.

Most of Linear's flexibility lives not in configuration but in views, saved sets of filters over the same underlying issues. Views are dynamic: an issue shows up the moment it matches the filter and disappears when it stops matching, so a view like "my team's urgent, unstarted bugs" always reflects the live state. Standard views (Backlog, Active, All, My Issues) come built in; you create custom ones from any filter and scope their visibility to just you, a team, or the whole workspace. Good filtering depends on a disciplined label taxonomy, a consistent set (by type, area, and so on) rather than a sprawl of one off tags. Relations let you model how work connects: mark issues blocked/blocking, related, or duplicate, and use sub issues to decompose a large task into finishable pieces. Because the model is clean, bulk actions are powerful, select all, then relabel, reassign, or restatus hundreds of issues at once, and the command menu  exposes every action contextually.

Handle: Design a label taxonomy for one team, build two saved views (one personal, one team scoped) from filters, and use relations plus sub issues to model one genuinely blocked piece of work end to end.
Advanced Initiatives, Roadmaps, and Continuous Planning.

Cluster: Initiatives grouping projects under company goals; sub initiatives; the workspace roadmap/initiatives view; tracing a feature initiative becomes project becomes cycle becomes issue; connecting strategy to execution without a separately maintained deck.

Initiatives sit above projects: they express the company's high level goals and organize the projects that contribute to them, answering not just what is being shipped but why it matters and how multiple efforts connect. An initiative holds a curated list of projects and can nest into sub initiatives for larger, multi phase efforts, and the workspace level initiatives/roadmap view gives leadership a single place to see goals and their progress. The payoff of the whole hierarchy is that a single piece of work carries meaning at every altitude at once: a feature lives as an initiative (the goal), decomposes into one or more projects (the deliverables), whose issues get planned into cycles (the execution). Because it's one connected model rather than a roadmap deck that has to be manually reconciled against the tracker, "in progress" means something concrete, a team is actually moving scoped issues through a real cycle, and strategy stays honestly linked to execution.

Handle: Model one real company goal as an initiative containing 2+ projects, then trace a single feature all the way down to its issues in a cycle and write the one sentence "why" that connects the issue back up to the initiative.
Advanced Integrations, Intake, and Automation.

Cluster: GitHub/GitLab branch and PR status automation; Slack, Sentry, Figma; Customer Requests and support integrations (Intercom, Zendesk, Front, Salesforce); Linear Asks; issue SLAs; automating status to avoid "managing tickets"; the close the loop workflow.

Linear's strong opinion is that you should not be manually managing ticket status, integrations and automations should do it. The GitHub/GitLab integration is the canonical example: copy an issue's git branch name and the integration moves it to In Progress, then advances it as the PR is drafted, opened, reviewed, and merged, finally marking it Done. Feedback flows in through support integrations, Intercom, Zendesk, Front, Salesforce, which create or link Linear issues directly from a support tool, and Customer Requests attach the customer's exact words, company data, and the original conversation to an issue or project so product can weigh demand. Linear Asks turns Slack messages, emails, and web forms into routed issues for internal requests. On higher plans, issue SLAs, triage rules, and triage responsibility make intake scalable. The whole system is designed to close the loop: a customer report becomes an issue, the PR merges, the GitHub integration flips the issue to Done, and that signals support to notify the customer, no manual status chasing anywhere in the chain.

Handle: Wire the GitHub (or GitLab) integration to one team so a branch/PR drives issue status automatically, connect one intake path (a support integration or Linear Asks), and document the close the loop flow from incoming report to customer notification.
Expert The GraphQL API, SDK, and Webhooks.

Cluster: The public GraphQL API (the same one Linear's clients use); the viewer query and team scoped access; issueCreate/issueUpdate with stateId; default state behavior; the 3 minute creation window; server side filtering and pagination; rate limits; the TypeScript SDK; webhooks (HMAC SHA256, admin only).

Everything you can do in the UI, you can do through Linear's public GraphQL API, it's literally the same API Linear's own applications use, so mutations you make are observed in real time by every client. The idiomatic entry point is the viewer query (who am I), then resolving a team (most objects are team scoped), then reading or creating issues under it. The two mutations you'll use most are issueCreate and issueUpdate; when you set status you pass a stateId, and if you don't specify one on create, the issue defaults to the team's first Backlog state, or Triage if the team has triage enabled. A subtle rule worth knowing: property changes in roughly the first 3 minutes are treated as part of creation and won't clutter the activity log. For performance and to avoid rate limiting, filter and paginate server side (order by recently updated and page through) rather than fetching everything and filtering in code, and never poll per issue. The TypeScript SDK wraps all of this with strong typing and is the recommended client. For reacting to change, register a webhook instead of polling: Linear pushes an HTTP POST on create/update, signed with HMAC SHA256 in the header (verify it with a timing safe comparison), and webhook management requires admin permissions.

Handle: Using the API or SDK, authenticate, resolve a team, create an issue programmatically, then update its state via stateId; separately, stand up a webhook endpoint that verifies the and reacts to one issue event in real time.
Master Agents, MCP, and Agent Driven Product Operations.

Cluster: The official Linear MCP server (, OAuth 2.1 + dynamic client registration, Streamable HTTP) and its tool surface; Linear Agent, agent sessions, and bot actors; Triage Intelligence/Automations and Code Intelligence; delegating scoped issues to coding agents; designing a coherent model so agents can reason over it; governing agent access with allowlists and least privilege.

The top rung is running Linear as a system that humans and agents operate together. The official MCP server  is a centrally hosted, authenticated remote server using OAuth 2.1 with dynamic client registration over Streamable HTTP, connectable natively from Claude, Cursor, and other clients; its tools find, create, and update issues, projects, and comments (with more added over time). Linear Agent brings agents inside Linear, they appear as bot actors in the activity log, run in agent sessions, can be mentioned in Slack/Teams to create context aware issues, and can even take an entire issue end to end via a coding session, with Code Intelligence giving structural diffs for review. Triage Intelligence suggests assignees/labels/duplicates on incoming issues, and Triage Automations run instruction based actions on the triage queue. The deepest lesson at this level isn't a feature, it's that agents reason only as well as your data model lets them: explicit ownership, a clean label taxonomy, real cycle boundaries, and projects connected to initiatives are what make AI summaries and automations trustworthy. Fragmented execution data produces confident, useless output, "if your execution data is fragmented, AI summaries will summarize confusion." So the master level work is dual: keep the model coherent, and govern agent access with workspace allowlists and least privilege scopes so automation is powerful without being dangerous.

Handle: Connect the official Linear MCP server to a client and drive a real workflow through it (create an issue, move it, comment); then write a one page "operating model" describing the label/ownership/cycle conventions that keep your workspace legible to an agent, plus the allowlist/scope rules you'd enforce on agent access.


Part 4. High Level Lesson.

Linear, Product & Issue Management: The Full Ladder.

Linear is an opinionated, keyboard first, local first tool for tracking issues and planning product work. Three layers, always: the atomic layer (issues, and the workflow states they move through, everything else exists to group or program these), the organizing layer (teams, triage, cycles, projects, milestones, initiatives, and views, how work is structured, planned, and made visible), and the programmable layer (the GraphQL API, the TypeScript SDK, webhooks, the MCP server, and Linear Agent, how humans and agents take actions on the model). After level 10 you will be able to file issues that are a pleasure to work, configure a team's workflow and triage, run cycles and projects with honest forecasting, connect execution to strategy through initiatives, automate status so nobody manages tickets, drive the whole model through the GraphQL API, and design an agent driven product operations system on top of it. The ten levels build cumulatively: every higher rung rests on the coherence of the model built in the ones before it.

How to use this lesson: Read it top to bottom once for the whole arc, then treat each Level section as a reference you return to when you're actually doing that thing. This file is self contained, nothing here requires any other document, and is designed to be read aloud and discussed conversationally. Ask questions as you go; each level ends with a hands on "Prove it" artifact that would demonstrate real mastery of that rung. A running theme worth holding onto: Linear's power is not configurability, it's coherence, one clean data model that both people and agents can reason over.

The 10 Level Map.

Level 1, What Linear Is and the Shape of the Tool.

Capability: Explain why Linear is opinionated rather than configurable, name the container hierarchy, describe the two architectural bets that define its feel, and place it correctly against alternatives.

Cluster: opinionated vs. flexible software; workspace becomes teams becomes issues; local first architecture; keyboard first interaction; Linear vs. Jira; the pricing shape at a high level.

Teaching

Start with the philosophy, because it explains every design decision downstream. Linear is built on a firm, almost stubborn opinion: there should be one really good way to do things. The founders, who came from Airbnb, Coinbase, and Uber, watched flexible productivity tools let every team invent its own workflow, which felt empowering at ten people and became chaos at two hundred. So Linear deliberately narrows the space of choices and ships strong defaults. This is the single most important thing to internalize: when Linear won't let you do something the way your old tool did, that's usually intentional, not a missing feature. The correct move is almost always to adopt the default rather than fight it.

Structurally there are three nested containers. A workspace is the company level root, it has its own URL in the form, and it holds everything. Inside it live teams, which are the real unit of organization and configuration. Inside teams live issues, the atomic unit of work. Every other concept you'll learn, cycles, projects, initiatives, views, labels, exists either to group issues or to program them. If you keep that mental map (workspace holds teams, teams hold issues, everything else groups or acts on issues), you'll never be lost.

Two engineering choices define how Linear feels, and both are worth understanding because they shape how you should use it. First, it's local first: your active issue database is stored in the browser and synced to the cloud in the background, so the vast majority of actions resolve in tens of milliseconds rather than the hundreds to thousands you'd see in a server round trip tool. For someone touching their tracker fifty plus times a day, that latency difference compounds into a completely different working relationship with the tool, you stop dreading it. Second, it's keyboard first: nearly every action has a shortcut (C to create an issue, to open the command menu, G then a letter to navigate), so power users triage and plan without touching the mouse. These aren't cosmetic; they're the reason Linear native teams move the way they do.

Placed against Jira, Linear is the opposite trade. Jira exists because some organizations genuinely need deep configurability, custom fields, approval workflows, compliance and audit trails, per team divergent processes. Linear refuses most of that on purpose, trading configurability for speed, clarity, and a curated workflow. That makes it an excellent fit for engineering led product teams of roughly 5, 100 and a poor fit for marketing, sales, ops, or heavily regulated enterprise work. Knowing where it doesn't fit is part of understanding it. Pricing is per seat, with a genuinely usable free tier that's capped on active issues rather than on people; specific prices, caps, and which features are gated to Business/Enterprise all change, so treat any number you remember as needing verification.

Prove it: Write a one paragraph explanation of why Linear is opinionated rather than configurable, name the workspace becomes team becomes issue hierarchy, describe local first and keyboard first in your own words, and list two kinds of team for which Linear would be the wrong choice and why.

Level 2, Issues and Workflow States.

Capability: File issues the Linear way (minimal, concrete, scoped small), read every issue property, and move an issue correctly through its workflow state categories.

Cluster: the issue as atomic unit; the identifier; required vs. optional fields; priority/estimate/label/assignee/due date; workflow state categories; "write issues not user stories."

Teaching

The issue is the most basic concept in Linear, and almost everything else is scaffolding around it. Each issue belongs to exactly one team and receives an identifier assembled from the team's key and an incrementing number. That identifier is not decoration: it's how you reference the issue in commits, in conversation, and directly in API calls (you can pass to a mutation instead of the UUID).

Only two fields are required: a title and a status. Everything else is optional, and that minimalism is a deliberate design stance, the easier it is to capture a thought as an issue, the less real work slips through the cracks. The optional properties are worth knowing precisely. Priority is a fixed five point scale: 0 is no priority, 1 is urgent, 2 is high, 3 is medium, 4 is low (and in the API, unprioritized issues sort last). An estimate is an optional numeric size, hold the honest use of it in mind from the start: it exists to forecast, not to grade individuals. Labels are tags you'll use to build a filterable taxonomy. An assignee is the single person responsible. A due date is an optional target. There are also relations and sub issues, which get their own treatment at Level 6.

As work progresses, an issue moves through workflow states, which are ordered per team and grouped into a small set of fixed categories. The categories are: Triage (an optional review inbox, Level 3), Backlog (accepted but unscheduled), Unstarted (scheduled, not begun, commonly a "Todo" status), Started (in flight, commonly "In Progress" and "In Review"), Completed (done), and Canceled (abandoned, won't fix, couldn't reproduce). There's also a special fixed Duplicate state, applied automatically when you mark an issue as a duplicate of another, which moves it to a Canceled type status and merges its attachments into the canonical issue. The category is what carries the meaning; the individual status names within a category are yours to customize. This distinction matters enormously at the programmable layers, automations, the API, and agents key off the category type (backlog, started, completed.), not the display name, so "In Review" and "Ready to Merge" can both be Started states that tools treat identically.

Finally, the cultural rule that makes Linear issues good: write issues, not user stories. Linear's own method treats the "As a user, I want. so that." template as an anti pattern. Write a short, plain language description of a concrete task, and scope it small enough that several issues can be finished in a single week. Large issues are demotivating because progress is invisible; small ones produce the steady drumbeat of things marked Done that sustains a team's momentum. When a task is scoped small, its diff is small, which makes review easy too, the small issue habit pays off all the way down the pipeline.

Prove it: Create five issues for a real project, each titled as a concrete action, with correct priority and an estimate; then walk one of them through Backlog becomes Started becomes Completed, and explain in plain language what each state category signifies and why category matters more than status name.

Level 3, Teams, Workflows, and Triage.

Capability: Treat the team as the unit of configuration, customize a workflow sensibly, and run Triage with clear ownership so incoming work is reviewed before it pollutes the backlog.

Cluster: teams as configuration boundary; parent/sub teams and inheritance; workflow customization (5, 7 states, entry/exit criteria); Triage as intake inbox; triage responsibility ("goalie"); triage rules and integration intake.

Teaching

Beginners think of Linear as issues; the leap to novice is realizing that the team is where the system actually lives. A team owns its own issues, its own set of workflow states, its own cycles, its own labels, and its own archive. Two teams in the same workspace can have entirely different workflows. Teams can also nest: a parent team can have sub teams that inherit settings like workflow configuration, cycles, or labels, which lets related groups stay aligned while still operating independently where they need to. Because every issue belongs to exactly one team, "which team owns this?" is the first routing question for any piece of work.

When you customize a team's workflow, the hard won guidance is 5, 7 states with clear entry and exit criteria for each. Fewer than that and the states don't reflect reality; more and the board becomes illegible and nobody agrees what each column means. A representative setup (Linear's own product team uses something like this) is: Backlog category, Icebox, Backlog; Unstarted, Todo; Started, In Progress, In Review, Ready to Merge; Completed, Done; Canceled, Canceled, Won't Fix, Could Not Reproduce. Notice several statuses can share one category. You also set a default status for newly created issues (the first Backlog status unless you change it, or Triage if enabled).

Triage is the feature that separates teams who drown in tickets from teams who don't. It's a dedicated review inbox for a team, and issues land there in specific circumstances: when they're created by an integration (a bug from Sentry, a request from Slack), when a member of another team files them into your team, or when someone deliberately creates them in triage. The point is to give you a deliberate moment to review, label, prioritize, deduplicate, and route each incoming issue before it enters your real backlog, so unvetted noise never mixes with planned work. From the triage queue you can accept an issue into the backlog, decline it (moves it to Canceled with an optional explanatory comment), mark it a duplicate (MM), or snooze it to resurface later. You can even require that a priority be set before an issue is allowed to leave triage.

The organizational glue is triage responsibility: a rotating schedule of who's on point for monitoring the queue. Linear's teams call this person the "goalie," and engineers or PMs rotate through it weekly. You can drive the rotation off a PagerDuty, Opsgenie, Rootly, or Incident.io schedule, or run a custom one through the opened up API, and the current owner is visible to anyone creating an issue. On top of this, triage rules auto route incoming issues by conditions (customer name, source, keywords), and on higher plans Triage Intelligence uses an LLM to suggest assignee/label/team and surface likely duplicates, while Triage Automations run instruction based actions (translate, attach a relevant doc, add context) via Linear Agent. Even without the paid intelligence, plain Triage plus a named goalie is one of the highest leverage habits a team can adopt.

Prove it: Enable Triage for one team, define a 5, 7 state workflow with written entry/exit criteria, set a default status, and configure triage responsibility (a rotation or at least notifications). Then process three incoming issues from the queue, one accepted into the backlog with labels, one declined with a reason, one snoozed, and explain each decision.

Level 4, Cycles: The Execution Rhythm.

Capability: Run cycles as an automated, sustainable cadence rather than a delivery deadline, plan to real capacity, and use rollover and completion data honestly.

Cluster: cycles as automated repeating sprints; start date + duration; cycles don't end in a release; automatic rollover; workload/completion stats; capacity planning; bugs in cycles; the momentum principle.

Teaching

Cycles are Linear's answer to sprints, and the difference is philosophical as much as mechanical. A cycle is automated and repeating: you set a start day and a duration once, and cycles recur every N weeks forever, you don't hand create "Sprint 47." Two weeks is the most common length, and Linear's own guidance is that two weeks is the sweet spot: short enough to keep other priorities in view, long enough to build something substantial. Cycles belong to a team (and can be inherited by sub teams).

The most important thing to understand, and the thing that most distinguishes cycles from Scrum sprints, is that a cycle does not end in a release. It is a rhythm for focus, not a delivery gate. Nothing ships because a cycle ended; work ships when it's done. This reframing matters because it removes the pathological pressure to cram a cycle full and declare victory. Reinforcing that, incomplete issues roll over automatically to the next cycle. You never lose unfinished work and you never manually re plan it; it simply flows forward. Linear shows you estimated workload and percent completion so you can see, honestly, whether you over committed.

Given all that, cycle discipline is mostly about restraint and inclusion. Plan to a realistic capacity based on estimates and let unfinished items roll rather than overloading. Include bugs and small fixes inside the cycle rather than treating them as a separate, invisible track, all software has more bugs than you can fix, and pretending they live outside the cycle just makes the cycle's numbers lie. And keep issues small enough that several get marked Done each week, because the felt experience of steady completion is what actually sustains a team; the goal, in Linear's words, is healthy momentum, not a sprint to the finish. A cycle is when work happens on a recurring schedule with no thematic grouping, which is exactly what distinguishes it from a project, the subject of the next level, which groups work thematically around an outcome.

Prove it: Configure a 2 week cycle for a team, plan it to a capacity you can defend using estimates (including some bug work), run it for one iteration, then write a short retro: your completion percentage, what rolled over, and whether your capacity assumption held, with one concrete adjustment for next cycle.

Level 5, Projects and Milestones.

Capability: Use projects for outcome oriented, time bound work with a real owner and honest forecasting, and structure them with milestones and health updates.

Cluster: projects as outcome + deadline; the lead, brief, and spec; start/target dates at certainty appropriate granularity; one project per issue; cross team projects; milestones; project updates and health; the estimate driven project graph; project statuses.

Teaching

If a cycle is when, a project is what, and toward what outcome. A project groups issues (and optional documents) around a specific, time bound deliverable, the launch of a feature, and comes with its own overview page, description, progress graph, milestone list, and update feed. The mental model Linear pushes is that a feature should start as a project tied to a business outcome, with the problem and scope boundary defined up front, and only then get broken into issues.

Every project should have a named lead who is responsible for writing the brief/spec and for general execution; teammates collaborate on the brief, divide the areas of work, and then write their own issues. This "one owner who writes the brief and delivery" rule is a load bearing part of the method, unowned projects drift. The brief itself should be short: Linear's practice is a concise project brief plus well formed issues, not a giant spec, on the theory that if issue quality is high the team can move fast with less ceremony.

Dates are handled with a nice bit of realism. You set a start date and a target date, but you choose them at a granularity that matches your certainty: a year, half year, quarter, month, or precise day. Early on you say "Q3"; as it gets imminent you tighten to a day. This lets you plan honestly instead of inventing false precision. An issue can belong to at most one project at a time (the sanctioned workaround for genuinely shared work is to create sub issues and assign each to a different project), and a single project can be shared across multiple teams, which is how cross functional launches are modeled, when more than one team is involved the project view splits into per team tabs.

Inside a project, milestones mark meaningful stages of completion; you assign issues to milestones and can then filter and track progress against each stage. Project updates are short posted statuses that each carry a health signal, on track, at risk, or off track, plus a written note, and they're the mechanism for keeping stakeholders aligned asynchronously, replacing the weekly status meeting. The project's progress graph forecasts a completion date from the aggregate of issue estimates, which is the honest, intended use of estimates surfacing again: as a forecasting input for the project, never as a per person performance proxy. (Projects also have their own lifecycle statuses, backlog, planned, started, paused, completed, canceled, distinct from the workflow states that issues move through.)

Prove it: Create a real project with a named lead, a one paragraph brief, start/target dates at appropriate granularity, and 2, 3 milestones. Add issues with estimates, then post a project update whose health status you can justify by pointing at the progress graph, and note what the graph forecasts for completion versus your target date.

Level 6, Views, Filters, Labels, and Relations.

Capability: Bend Linear to your needs through dynamic saved views and a disciplined label taxonomy, and model dependencies and decomposition with relations and sub issues.

Cluster: views as dynamic saved filters; My Issues; view scope; label taxonomy; relations (blocked/blocking, related, duplicate); sub issues; bulk actions; the command menu.

Teaching

Here's the resolution to an apparent paradox: Linear is opinionated and low configuration, yet it flexes to fit many teams. The flexibility lives not in settings but in views, saved sets of filters over the same underlying issues. The critical property is that views are dynamic: an issue appears in a view the moment it matches the filter and vanishes the moment it stops matching. A view like "my team's urgent, unstarted bugs" is therefore always live and self maintaining; you never curate it by hand. Standard views ship built in (Backlog, Active, All, and the personal My Issues collection of assigned/created/subscribed issues), and you can save any filter as a custom view, scoping its visibility to just yourself, a team, or the whole workspace. Custom views can even be scoped down inside a single project as tabs.

Good filtering depends entirely on clean inputs, which is why labels graduate from "nice to have" to "load bearing" at this level. A disciplined taxonomy, a consistent, shared set of labels organized by dimension (type, area, and so on), is what makes a view like "all frontend bugs" possible. The failure mode is label sprawl: dozens of one off tags nobody filters on, which is both noise and a signal that the taxonomy was never designed. Fewer, well chosen, consistently applied labels beat a large ad hoc pile.

Relations let you model how work connects. You can mark an issue blocked by or blocking another (dependencies), related to another (soft connection), or duplicate of another (merges attachments and cancels the duplicate). Sub issues decompose a large task into finishable child pieces, the same mechanism that doubles as the workaround for associating one logical effort with multiple projects. Modeling blockers explicitly is what lets you later ask an agent or a view "what's blocked and why," which only works if the relations were captured in the first place.

Because the data model is clean and uniform, bulk actions are unusually powerful: select many issues ( selects all in a view), then relabel, reassign, restatus, or move them to a cycle or project in one motion. And the command menu  exposes every one of these actions contextually, which is why experienced users can reorganize hundreds of issues faster than someone else can drag three. This is also the level where the payoff of the earlier discipline becomes tangible: the small, well labeled, well related issues you were taught to write are exactly what make views, bulk edits, and (later) agent reasoning work.

Prove it: Design a label taxonomy for one team (name the dimensions and the values under each). Build two saved views from filters, one personal, one team scoped, and confirm they update as issue state changes. Then take one genuinely blocked piece of work and model it fully with a blocking relation and sub issues, and describe the view you'd use to monitor blocked work.

Level 7, Initiatives, Roadmaps, and Continuous Planning.

Capability: Connect execution to strategy by grouping projects under initiatives, and trace any feature from company goal down to a live issue in a cycle.

Cluster: initiatives as company goals grouping projects; sub initiatives; the workspace initiatives/roadmap view; the initiative becomes project becomes cycle becomes issue chain; strategy connected to execution without a separate deck.

Teaching

Initiatives are the layer above projects, and they answer a different question. Issues answer "what am I doing right now," cycles answer "what are we doing this fortnight," projects answer "what deliverable are we shipping", initiatives answer "why does this work matter, and how do multiple efforts connect toward a company goal." An initiative organizes a curated set of projects that contribute to one high level objective, and it can nest into sub initiatives so a large strategic area can be broken into smaller ones that still roll up. There's a workspace level initiatives view (and roadmap views) built for exactly this altitude, leadership can see the goals, the projects under each, their health, and their timelines in one place, group by start/target date, and spot dependencies.

The reason the whole hierarchy is worth the effort is that it makes a single piece of work carry meaning at every altitude simultaneously, in one connected model rather than four tools that have to be manually reconciled. Concretely, a feature exists as an initiative (the strategic goal), decomposes into one or more projects (the deliverables, each with a lead and a brief), whose issues get planned into cycles (the execution rhythm) and worked to Done. Because it's one model, "in progress" means something you can verify: a roadmap item is in progress not because someone mentioned it in a meeting, but because a team is demonstrably moving scoped issues through a real cycle. That's the essence of continuous planning in Linear, strategy stays honestly and mechanically linked to execution, and a PM can convert live execution data into stakeholder language without maintaining a separate slide deck that's out of date the moment it's made.

This connectedness is also the setup for everything in Levels 9 and 10. The reason a clean initiative becomes project becomes cycle becomes issue chain matters so much is that it's what lets automated reporting and AI actually be trustworthy: when the hierarchy is real, an agent asked "how's initiative X going?" can answer from live, coherent data. When it's fragmented, projects not tied to initiatives, issues not in cycles, ownership unclear, any summary layered on top just launders the confusion.

Prove it: Model one real company goal as an initiative containing at least two projects. Trace a single feature all the way down, initiative becomes project becomes the issues planned into a cycle, and write the one sentence "why" that connects a specific issue back up to the initiative. Then describe what the roadmap view tells a leader that the project view alone does not.

Level 8, Integrations, Intake, and Automation.

Capability: Wire Linear so that status maintains itself and work flows in from where it's actually reported, and design a close the loop pipeline from customer feedback to notification.

Cluster: GitHub/GitLab status automation; Slack, Sentry, Figma; Customer Requests and support integrations; Linear Asks; issue SLAs; automating away ticket management; the close the loop workflow.

Teaching

Linear's strong opinion at this level is that you should not be manually managing ticket status, the hidden cost of software development is the constant disruption of updating tasks, and integrations exist to eliminate it. The canonical example is the GitHub/GitLab integration. You copy an issue's auto generated git branch name, and from then on the issue moves itself: opening a branch/PR flips it to In Progress, review moves it to In Review, and merging the PR marks it Done. Nobody drags a card. Other integrations feed the same loop: Sentry creates issues from errors, Slack/Microsoft Teams create issues from conversations (and, with Linear Agent, mentioning Linear drafts a context aware issue), and Figma links designs.

The other half is intake, getting work in from where it's genuinely reported rather than expecting reporters to come to Linear. Support integrations (Intercom, Zendesk, Front, Salesforce) let a support agent create or link a Linear issue directly from their support tool, and Customer Requests attach the customer's exact words, their company/account context, and a record of the original conversation to a Linear issue or project, so the product team can see how much real demand sits behind a request, not just that it exists. For internal work, Linear Asks turns Slack messages, emails, and web forms into routed issues with standardized templates and minimal required fields, so a bug report or IT ticket becomes a well formed issue in one step. On higher plans, issue SLAs put a clock on time sensitive work, and triage rules plus triage responsibility (Level 3) make the whole intake funnel scalable.

Put together, these compose into a close the loop system, which is the artifact to aim for. A customer writes in through Intercom; the support agent files it, and a template routes bugs to the engineering triage queue and feature requests to the product triage queue, with a first pass at duplicate detection. The triage goalie for the week reviews it, takes it, assigns it, or attaches it to the right project. An engineer builds the fix and merges the PR; the GitHub integration marks the issue Done; and that status change signals support to close the loop with the original customer. The key insight is that the value isn't any single integration, it's wiring the handoffs so information funnels in consistently and status propagates out automatically, so no human spends their day chasing state.

Prove it: Wire the GitHub or GitLab integration to one team so branch/PR activity drives issue status with no manual moves. Connect one intake path (a support integration, or Linear Asks). Then document the full close the loop flow for a real report, from where it enters, through triage and build, to the automated Done and the customer notification, and name the one place a human decision is actually required.

Level 9, The GraphQL API, SDK, and Webhooks.

Capability: Read and mutate Linear programmatically through its GraphQL API and SDK, and react to change in real time with signed webhooks rather than polling.

Cluster: the public GraphQL API; the viewer query and team scoped access; issueCreate/issueUpdate and stateId; default state behavior; the 3 minute creation window; server side filtering and pagination; rate limits; the TypeScript SDK; webhooks and signature verification.

Teaching

Everything you can do in the Linear UI, you can do through its public GraphQL API, and crucially it is the same API Linear's own applications use, so any mutation you make is observed in real time by every connected client, exactly as if a person had done it in the app. This is what makes the programmable layer trustworthy: there's no second class "integration API" that behaves differently.

The idiomatic shape of API work is a small ladder. Start with the viewer query to establish who you're authenticated as. Because most objects are team scoped, resolve the team you want to operate on next (get its id). Then read or mutate issues under it. The two mutations you'll reach for constantly are issueCreate and issueUpdate. When you set an issue's status you pass a stateId (the id of a workflow state). Two behaviors are worth committing to memory: if you create an issue without specifying a state, it defaults to the team's first Backlog state, or the Triage state if that team has triage enabled; and property changes made in roughly the first three minutes after creation are treated as part of the creation event and won't appear as separate entries in the activity log, which keeps programmatic setup from spamming the history. You can address issues in mutations by either their UUID or their human identifier.

The discipline that separates a robust integration from one that gets rate limited is doing work server side. Filter in your GraphQL query rather than fetching everything and filtering in code; paginate properly (order by most recently updated and page forward with cursors); and never poll each issue individually, there's essentially never a good reason to, and it's the fastest way to get throttled. The recommended client is the official TypeScript SDK, which exposes the full schema with strong typing so your reads and mutations are checked at compile time; the raw schema is also explorable in Apollo Studio without logging in.

For staying current, prefer webhooks over polling. A webhook is an HTTP(S) push Linear sends the moment an issue, comment, project, or other resource is created or updated, often within milliseconds, and the payload includes the changed object and the previous values of changed properties. Two operational must knows: creating and managing webhooks requires admin permissions, and every payload is signed with HMAC SHA256, delivered in the header (lowercase hex over the raw request body). You must verify it, and you must verify it with a timing safe comparison, ordinary string equality leaks information through timing and is a real vulnerability. Webhooks are how you trigger CI, sync to another system, or (next level) wake an agent, without hammering the API.

Prove it: Using the API or the TypeScript SDK, authenticate, resolve a team, create an issue programmatically, then update its state by passing a stateId. Separately, stand up a webhook endpoint that verifies the with a timing safe comparison and reacts to one issue event in real time, and explain why you filtered/paginated server side rather than in code.

Level 10, Agents, MCP, and Agent Driven Product Operations.

Capability: Operate Linear as a system humans and agents share, drive it through the MCP server, delegate work to agents, and design the model and governance so that automation is powerful, trustworthy, and safe.

Cluster: the official Linear MCP server (URL, OAuth 2.1 + dynamic client registration, Streamable HTTP) and its tool surface; Linear Agent, agent sessions, bot actors; Triage Intelligence/Automations; Code Intelligence and coding sessions; delegating scoped issues to agents; designing a coherent model for AI; governing access with allowlists and least privilege.

Teaching

The master rung is not a feature you toggle, it's running Linear as an operating system that people and agents drive together, which is exactly the posture you're in when you work through MCP rather than clicking the UI. Two things have to be true at once: the agent needs good tools, and the underlying model has to be coherent enough for those tools to reason over. Get both right and Linear becomes genuinely self driving in places; get the tools without the coherence and you get confident nonsense.

The tooling. Linear ships an official MCP server at. It's a centrally hosted, authenticated remote server that follows the authenticated remote MCP spec: authentication is OAuth 2.1 with dynamic client registration, transport is Streamable HTTP, and you can connect to it natively from clients like Claude, Cursor, Codex, and others (or via the shim for clients that don't yet speak remote MCP). Its tools find, create, and update objects in Linear, issues, projects, comments, with the surface expanding over time. Because auth is OAuth scoped to a real Linear identity, the agent acts as a principal with real permissions, and its actions show up in history as a bot actor, so there's an audit trail distinguishing agent changes from human ones. Beyond raw MCP, Linear Agent puts agents inside the product: they run in agent sessions (whose activities, thoughts, tool calls, responses, errors, are observable), can be mentioned in Slack/Teams to create context aware issues, and can be handed an entire issue to take end to end as a coding session, with Code Intelligence producing structural diffs you review and merge inside Linear. On the intake side, Triage Intelligence analyzes each new issue against your history to suggest assignee/label/team and flag duplicates, and Triage Automations carry out instruction based actions on the triage queue. Linear Agent can itself connect to other MCP servers, pulling external context into its Linear workflows, and admins gate that with allowlists.

The coherence. This is the part people skip and shouldn't, and it's the through line of this entire ladder. Agents reason only as well as your data model lets them. Explicit ownership, a clean and consistent label taxonomy, real cycle boundaries, issues actually planned into cycles, and projects connected to initiatives, these are not tidiness for its own sake; they are the preconditions for AI being useful instead of noisy. The blunt way to say it: if your execution data is fragmented, AI summaries will summarize confusion. A "how is this initiative tracking?" question only has a real answer if the initiative becomes project becomes cycle becomes issue chain is genuinely wired up. So the highest leverage work at this level is often not prompting, it's the model design from Levels 3, 7 that makes the model legible to a machine. Everything you did to make the workspace good for humans is what makes it safe to point an agent at.

The governance. Precisely because an MCP connected agent can act with real permissions, you design its access deliberately. Use workspace level MCP permissions and allowlists to control which servers and actions are available; scope agent access to least privilege (read only where reads suffice; write access only to the teams/projects it should touch); prefer per agent, per environment credentials over shared long lived keys; and lean on the bot actor audit trail and agent session logs to review what ran, when, and on whose behalf. The goal is the same one that runs through the whole tool: a system where the fast path is also the safe path, so both people and agents can move quickly without creating chaos.

Prove it: Connect the official Linear MCP server to a client and drive a real workflow through it end to end, create an issue, move it through states, comment, associate it with a project. Then write a one page operating model for an agent legible workspace: the ownership, label, cycle, and project to initiative conventions that keep the data coherent, plus the allowlist and least privilege scope rules you'd enforce on agent access, and one concrete example of a question an agent could answer correctly because the model is coherent, and would answer wrongly if it weren't.

Glossary.

Agent (Linear Agent), An AI actor that works inside Linear: assignable, mentionable, able to run triage automations or take a coding task end to end; its actions appear as a bot actor.

Agent session, One unit of an agent's work, containing the observable activities performed during a task.

Archive, Per team store of inactive issues; deleted projects are recoverable for 30 days.

Asks (Linear Asks), Intake that turns Slack messages, emails, and web forms into routed, templated issues for internal requests.

Assignee, The single person responsible for an issue (optional).

Backlog, Workflow state category for accepted but unscheduled issues; default landing spot for new issues unless Triage is on.

Bot actor, The non human entity shown in history when a change was made by an integration, agent, or automation.

Command menu, The action palette; the hub of keyboard first operation.

Customer Request, Customer feedback linked to an issue/project, carrying the customer's words, account context, and original conversation.

Cycle, An automated, repeating sprint (start date + duration, recurs every N weeks); does not end in a release; incomplete issues roll over.

Due date, Optional target date on an issue.

Duplicate, Fixed workflow state applied when merging duplicates; the duplicate is Canceled and its attachments merge into the canonical issue (MM).

Estimate, Optional numeric sizing; honest use is forecasting via the project graph, not scoring people.

GraphQL API, Linear's public API (the same one its clients use); mutations are seen in real time by all clients.

Identifier, An issue's handle (e.g. ), usable in API calls instead of the UUID.

Initiative, A company goal grouping the projects that contribute to it; can nest into sub initiatives.

Insights, Built in analytics/reporting and custom dashboards over workspace data.

Issue, The atomic unit of work; belongs to one team; requires only title + status.

Keyboard first, Design principle that nearly every action has a shortcut.

Label, Optional tag; the basis of a filterable taxonomy that views depend on.

Local first, Active issue DB kept in the browser, synced in the background, giving sub 50ms actions.

MCP server (Linear), Official Model Context Protocol server at; OAuth 2.1 + dynamic client registration over Streamable HTTP; lets AI clients find/create/update issues, projects, and comments.

Milestone, A stage of completion inside a project; issues are assigned to milestones for tracking.

My Issues, Built in views of issues assigned to, created by, or subscribed to by you.

Priority, Fixed scale: 0 none, 1 urgent, 2 high, 3 medium, 4 low.

Project, Time bound work with a clear outcome, with a lead, brief, progress graph, and updates; an issue belongs to at most one; can span teams.

Project status, A project's lifecycle stage: backlog, planned, started, paused, completed, canceled (distinct from issue workflow states).

Project update, A posted status carrying health (on track/at risk/off track) plus a note; keeps stakeholders aligned asynchronously.

Relation, Typed link between issues: blocked/blocking, related, duplicate.

Roadmap, Time oriented view of projects/initiatives connecting strategy to timelines.

Rollover, Automatic movement of unfinished issues from a completed cycle into the next.

SDK (TypeScript), Official typed client wrapping the GraphQL schema; the recommended way to integrate.

SLA (issue SLA), Time bound service level commitment on issues (higher plans).

Sub issue, Child issue decomposing a larger task; also the workaround for multi project association.

Sub team, Team nested under a parent, inheriting settings like workflow, cycles, or labels.

Status (workflow state), The stage an issue is in; ordered per team, grouped into categories (Triage, Backlog, Unstarted, Started, Completed, Canceled + Duplicate); required.

Team, The unit of configuration; owns its issues, workflow, cycles, labels, and archive; every issue belongs to exactly one.

Triage, Optional per team review inbox for incoming work before it enters the backlog (G then T).

Triage Automations, Instruction based actions run by Linear Agent on the triage queue (higher plans).

Triage Intelligence, LLM suggestions of assignee/label/team and duplicate detection on new triage issues (higher plans).

Triage responsibility, Rotating ownership of the triage queue (the "goalie"), optionally driven by a paging schedule.

Triage rules, Condition based auto routing of incoming issues.

View, A dynamic saved filter over issues; scoped to you, a team, or the workspace.

Webhook, Signed HTTP push (HMAC SHA256 in ) on create/update; admin only; the alternative to polling.

Workflow, The ordered statuses a team's issues move through; best kept to 5, 7 with clear entry/exit criteria.

Workspace, The company level container (own URL); called "Organization" in the API; users can belong to several.


Part 5. What Linear Is And The Shape Of The Tool.

What Linear Is and the Shape of the Tool.
The map before the territory: before you file a single issue, understand the bet Linear is making, one good way of working, encoded as defaults, over infinite configurability.

Tier: Beginner Lesson handle: Write a one paragraph explanation of why Linear is opinionated rather than configurable, name the workspace becomes team becomes issue hierarchy, describe local first and keyboard first in your own words, and list two kinds of team for which Linear would be the wrong choice and why.

Intuition.

Imagine two woodworking shops. The first hands you an empty room and a budget: buy whatever tools you want, arrange them however you like, invent your own way of working. Freeing, at first. But hire ten more people and now there are ten opinions about where the chisels go and what "done" means, and half your day is spent negotiating process instead of building. The second shop has a bench already laid out by someone who has built ten thousand chairs. The tools are where a chair builder's hands expect them. You lose the freedom to reinvent the layout, and in exchange you start building good chairs on day one, and so does everyone you hire.

Most project management tools are the first shop. Jira, in particular, is a nearly infinite canvas: custom fields, custom workflows, custom everything. That flexibility is genuinely necessary for some organizations, and it is also how teams end up with unmanaged process debt, boards nobody understands, workflows that ossified around a person who left two years ago.

Linear is the second shop. Its founders came from Airbnb, Coinbase, and Uber and watched flexible tools decay into chaos as teams scaled, so they built a tool with a firm opinion: there should be one really good way to do things. When Linear won't let you do something the way your old tool did, that is almost always deliberate. The correct instinct, and this is the single most useful thing to internalize about the whole product, is to adopt the default rather than fight it.

What's Actually Happening.

The container hierarchy: workspace becomes team becomes issue.

Linear nests everything inside three containers, and holding this map means you are never lost.

A workspace is the company level root. It has its own URL in the form, and it holds every team, issue, project, and setting. When you log into Linear you are logging into a specific workspace, and one person can belong to several (switching between them from the top left dropdown). In the GraphQL API the workspace is confusingly called an Organization, worth knowing so the API docs don't trip you up later.

Inside the workspace live teams. A team is the real unit of organization and configuration, it owns its own issues, its own workflow states, its own cycles, its own labels, and its own archive. Two teams in one workspace can work completely differently. (Teams get their own full lesson at L03; for now, just hold that they sit between the workspace and the issues.)

Inside teams live issues, the atomic unit of work, the thing you'll spend most of your time creating and moving. Everything else in Linear that you'll learn (cycles, projects, initiatives, views, labels) exists for exactly one of two reasons: to group issues, or to program them. If you keep that sentence in your head, workspace holds teams, teams hold issues, everything else groups or acts on issues, the entire product organizes itself around you.

Local first: why it feels instant.

Most web apps ask a server for everything. You click, a request flies to a datacenter, a response flies back, the UI updates, hundreds of milliseconds to low seconds, every action. Linear is built local first: your active issue database lives in the browser, and changes sync to the cloud in the background. The result is that the overwhelming majority of actions resolve in tens of milliseconds, often cited around sub 50ms, versus the 800ms to 3s a large Jira workspace can take.

That sounds like a minor nicety until you count. An engineer touches their issue tracker fifty plus times a day. At that frequency, the difference between "instant" and "perceptible lag" is the difference between a tool you reach for without thinking and one you avoid until you have to. Speed here is not cosmetic; it changes your relationship to the tool, and that changed relationship is a real part of why Linear native teams keep their trackers accurate.

Keyboard first: the command menu and shortcuts.

Linear is designed so that nearly every action has a keyboard path. The two you'll learn first: C creates an issue from almost anywhere, and opens the command menu, a searchable palette that surfaces every relevant action based on your current view or selection. Navigation uses G then a letter (for example G then T jumps to Triage). Assigning, labeling, changing status, moving to a cycle, all have shortcuts.

The payoff is that experienced users triage and plan at a speed that looks unreal to someone dragging cards with a mouse: zip down a queue, assign, label, prioritize, move to a cycle, without hands leaving the keyboard. You do not have to learn all of this at once, but knowing that the shortcuts exist, and that will always show you what's possible right now, is what turns Linear from "a nicer Jira" into a genuinely faster way to work.

Where Linear fits (and where it doesn't).

Against Jira, Linear is the opposite trade. Jira exists because some organizations genuinely need deep configurability: custom fields, approval chains, compliance and regulatory audit trails, per team divergent processes. Linear refuses most of that on purpose, buying speed, clarity, and a curated workflow with the money it saves on flexibility.

That makes Linear an excellent fit for engineering led product teams of roughly 5, 100 people who value momentum and are willing to adopt an opinion. It's a poor fit for: marketing, sales, HR, and operations teams (its vocabulary, issues, cycles, triage, and its backlog becomes active becomes done shape are engineering shaped; cross functional tools like Asana or Monday suit those better); heavily regulated enterprises that need custom fields, approval workflows, and audit trails; and, at the other extreme, solo developers, who get more from GitHub Issues since Linear's value scales with team coordination. Knowing where Linear is the wrong tool is part of understanding what it is.

The pricing shape (at a high level).

Pricing is per seat, with an unusually generous free tier that caps on active issues rather than on people, you can have unlimited members before paying. Paid tiers add unlimited issues, guests, advanced features, SSO/SCIM, and analytics. The specific prices, the active issue cap, and exactly which features are gated to Business or Enterprise all change over time, so treat any number you remember as needing verification against the current pricing page rather than a fact to memorize.

The Workflow (Copy This).

A sequence of decisions for orienting yourself in a Linear workspace (not a click tutorial, that begins at L02):

1. Locate yourself in the hierarchy. Which workspace am I in (check the URL/top left)? Which team's issues am I looking at? Every question of "where does this go?" starts here.

2. Resist the urge to configure. Before changing any default, a workflow, a field, a setting, ask whether the default is actually blocking you or just unfamiliar. Nine times out of ten, adopt the default and move on.

3. Learn the two keys that unlock everything. C to create, to see what's possible. You will discover the rest of the shortcuts by watching the command menu show them to you.

4. Sanity check fit. If you're evaluating Linear for a team, ask honestly whether it's engineering shaped work. If it's marketing/ops/cross functional everything, note that now, Linear will fight you, and that's a signal, not a bug.

5. Read one real team's setup before changing yours. Open an existing team and look at its workflow states and labels. Absorb the shape of a working setup before you invent your own.

Produce the Artifact.

Write a short orientation note for your own context. Aim for 200, 350 words.

Pitfalls.

Pitfall 1: Trying to make Linear into Jira. The most common failure is importing your old tool's process wholesale, recreating fifteen custom statuses, a wall of custom fields, per person workflows. This fights the entire design and produces a slow, confusing Linear.

Fix: Start from Linear's defaults and change the minimum. If you feel the urge to add a custom field or a tenth status, first ask what problem it solves that a label or an existing state doesn't.

Pitfall 2: Ignoring the team as the unit of configuration. Beginners think everything is global. It isn't, workflow, cycles, labels, and archive are per team, so a change in one team doesn't affect another.

Fix: When something looks wrong, check whether you're looking at the right team's settings before assuming it's a workspace wide problem. (Full team lesson: L03.)

Pitfall 3: Never learning the keyboard. Using Linear entirely by mouse works, but you're driving a race car in first gear and will conclude it's "just okay."

Fix: Force yourself to use for one week. Let it teach you the shortcuts for the actions you actually do.

Pitfall 4: Adopting Linear for the wrong team. Rolling Linear out to marketing or ops because engineering loves it leads to a frustrated team blaming the tool for being "too technical."

Fix: Match the tool to the work. Engineering shaped work becomes Linear. Cross functional/ops becomes a general purpose tool. It's fine to run both.

Pitfall 5: Memorizing prices and caps. These change, and quoting a stale number in a planning discussion is worse than saying "let me check."

Fix: Know the shape (per seat, free tier capped on active issues) and look up specifics on the pricing page when they matter.

Terms Used.

Workspace: The company level container for all teams, issues, and settings; has its own URL. Called "Organization" in the API.

Team: The unit of configuration, owns its own issues, workflow, cycles, labels, and archive. Every issue belongs to exactly one team.

Issue: The atomic unit of work. Requires only a title and a status; everything else groups or acts on issues.

Opinionated software: Software that provides one strong default way of working rather than being infinitely configurable; Linear's core design philosophy.

Local first: An architecture that keeps the active data in the client (browser) and syncs to the cloud in the background, giving sub 50ms responsiveness.

Keyboard first: A design principle where nearly every action has a keyboard shortcut; anchored by C (create) and (command menu).

Command menu: The searchable action palette that surfaces available actions contextually.

Going Deeper.

To solidify this lesson:
Read Linear's own "Concepts" doc (linear.app/docs), it states the workspace/team/issue model authoritatively and in a few minutes.
Skim "The Linear Method" (linear.app/method) introduction, it's the source of the opinionated software philosophy.
Open the current pricing page once (linear.app/pricing) just to locate the free tier cap and per seat tiers; don't memorize them.

What you're not ready for yet:
Configuring a team workflow (L03), you need to file issues first.
The API/MCP layer (L09, L10), premature before the model is second nature.

Bridge to L02: The next lesson makes the atomic layer concrete. You'll file issues the Linear way, minimal, concrete, scoped small, read every issue property precisely (including the priority scale), and learn why the category of a workflow state matters more than its display name. The hierarchy from this lesson becomes real the moment you create and watch it move from Backlog to Done.


Part 6. Issues And Workflow States.

Issues and Workflow States.
The atom: an issue is a title, a status, and a team, everything else is optional on purpose, because friction free capture is the whole point.

Tier: Beginner Lesson handle: Create five issues for a real project, each titled as a concrete action, with correct priority and an estimate; then walk one of them through Backlog becomes Started becomes Completed, and explain in plain language what each state category signifies and why category matters more than status name.

Intuition.

Think about the difference between a good kitchen ticket rail and a bad one. A bad system makes the line cook fill out a form for every order, allergens, table number, seat position, a paragraph of context, before the ticket is even valid. Orders back up not in the kitchen but at the writing step. A good system lets a ticket be as simple as "2 no burger, medium" and pinned to the rail in one motion; detail gets added only where detail earns its keep. The rail itself has a few clear zones, new, cooking, plated, out, and everyone reads a ticket's zone at a glance.

Linear's issue model is the good rail. An issue needs almost nothing to exist, just a title and a status, so a thought becomes a tracked task in one keystroke, and nothing slips through because filing was too much work. And the workflow is a small set of clearly named zones (categories) so anyone can read where a piece of work stands without interpreting one team's idiosyncratic column names.

The temptation, coming from heavier tools, is to treat every issue like a legal document. Resist it. The friction you remove at capture is exactly the friction that was causing work to go untracked in the first place.

What's Actually Happening.

The issue as atomic unit.

The issue is the most basic concept in Linear; nearly everything else is scaffolding around it. Each issue belongs to exactly one team and receives an identifier built from the team's key plus an incrementing number. That identifier is not decoration, it's how you reference the issue in a git commit, in a Slack message, in conversation, and directly in API calls, where you can pass in place of the internal UUID.

Only two fields are required: a title and a status. That minimalism is a deliberate design stance. The easier it is to capture a thought as an issue, the less real work slips through the cracks, so Linear makes everything else optional and lets you enrich later.

Issue properties, precisely.

Know these exactly, because the higher levels (views, the API, agents) all key off them:
Priority, a fixed five point scale: 0 = no priority, 1 = urgent, 2 = high, 3 = medium, 4 = low. Worth memorizing the numbers because the API uses them directly, and unprioritized issues (0) sort last, not first.
Estimate, an optional numeric size on the issue. Hold the honest use of it from the very beginning: estimates exist to forecast (a project's graph aggregates them to predict completion), never to grade individuals. Misusing estimates as a personal performance proxy is one of the most common and corrosive mistakes teams make.
Labels, tags used to build a filterable taxonomy (their own treatment at L06). Optional, but the foundation of good views later.
Assignee, the single person responsible. One assignee, by design.
Due date, an optional target date; some intake flows apply automatic deadlines to signal urgency.
Relations and sub issues, links between issues (blocked/blocking, related, duplicate) and decomposition into children. Covered in depth at L06.

The shape of an issue, roughly as an API consumer would see it:

state.type is the category automations key off; state.name is the per team cosmetic label.

Workflow states and, crucially, categories.

As work progresses, an issue moves through workflow states. States are ordered per team and each state belongs to one of a small, fixed set of categories. The categories are the load bearing concept:
Triage, an optional review inbox for incoming work before it enters the real workflow (full lesson at L03).
Backlog, accepted but not yet scheduled.
Unstarted, scheduled, not begun (commonly a status named "Todo").
Started, in flight (commonly "In Progress," "In Review," "Ready to Merge").
Completed, done.
Canceled, abandoned, won't fix, couldn't reproduce.

An issue occupies exactly one category at a time; status names vary per team, but the categories above are the stable contract.

There is also a fixed, special Duplicate state, applied automatically when you mark an issue as a duplicate of another (shortcut MM): it moves the duplicate to a Canceled type status and merges its attachments and customer requests into the canonical issue. You can't create a custom duplicate status, it's a reserved category of its own.

Here's the point that separates people who use Linear from people who understand it: the category carries the meaning; the status name is cosmetic. A team can name its Started states "In Progress," "In Review," and "Ready to Merge," and every automation, every API consumer, and every agent treats all three as Started. When you set an issue's status via the API you pass a stateId, but tools reason about the state's type (backlog, started, completed.). So two teams with wildly different status names can still be reported on uniformly, because the categories underneath are the same six. This is exactly why Linear can be opinionated about the categories while letting you rename the statuses.

Write issues, not user stories.

The cultural rule that makes Linear issues good comes straight from the Linear Method: write issues, not user stories. Linear treats the "As a user, I want x so that y " template as an anti pattern for product development. Instead, write a short, plain language description of a concrete task, and, this is the part that matters most, scope it small enough that several issues can be finished in a single week.

The reasoning is motivational and practical at once. Large issues make progress invisible, which is demotivating; small issues produce a steady drumbeat of things marked Done, which sustains momentum. And small issues mean small diffs, which makes code and design review easy. The small issue habit pays off at every downstream stage, cycle planning, review, forecasting, and (later) an agent's ability to take an issue end to end.

The Workflow (Copy This).

A repeatable habit for filing and moving issues:

1. Capture first, enrich later. When a thought arrives, hit C, type a concrete title, save. Don't stall on labels or estimates at capture time, you can add them in the queue.

2. Title as an action. Write the title as the thing to be done, "Add retry to the payments webhook," not "Payments webhook." A reader should know what "done" means from the title alone.

3. Scope it to a week. If the issue can't plausibly be finished in a week, split it into sub issues now (L06), while the shape is fresh.

4. Set priority honestly. Reserve Urgent (1) for genuine urgency. If everything is urgent, nothing is.

5. Estimate for forecasting, not judgment. Add an estimate so the project graph can forecast, and never use someone's estimates to evaluate them.

6. Let category, not name, tell you where it is. As you move an issue, think in categories: is it Backlog, Started, or Completed? The status name is just the local label for that category.

Produce the Artifact.

Create five real issues and document them, then narrate one issue's journey.

Pitfalls.

Pitfall 1: Over filling issues at capture. Demanding labels, estimates, assignees, and a paragraph before an issue is "valid" reintroduces exactly the friction that causes work to go untracked.

Fix: Title + status is enough to create. Enrich in the queue or during triage.

Pitfall 2: Vague titles. "Fix the thing," "Login," "Bug", titles that don't describe the task force everyone to open the issue to learn anything.

Fix: Phrase the title as the concrete action so the queue is readable at a glance.

Pitfall 3: Giant issues. A single issue covering a week plus of work hides progress and produces an unreviewable diff.

Fix: Split into sub issues scoped to finish within a week each.

Pitfall 4: Estimate abuse. Turning estimates into a per person productivity scoreboard poisons them, people inflate to look productive or sandbag to look accurate, and the forecast breaks.

Fix: Frame estimates explicitly as forecasting inputs for the project graph, and never cite them in performance conversations.

Pitfall 5: Fixating on status names over categories. Building an automation or filter around the literal string "In Progress" breaks the moment a team renames it or adds "Ready to Merge."

Fix: Reason in categories (Started, Completed.). Names are per team cosmetics; categories are the stable contract.

Pitfall 6: Everything is Urgent. Priority inflation makes the field meaningless and defeats the point of triage and views.

Fix: Keep Urgent (1) rare and real; use High/Medium/Low for the rest.

Terms Used.

Issue: The atomic unit of work; belongs to exactly one team; requires only a title and status.

Identifier: An issue's handle (e.g. ); usable in API calls in place of the UUID.

Priority: Fixed scale, 0 none, 1 urgent, 2 high, 3 medium, 4 low; unprioritized sorts last.

Estimate: Optional numeric sizing; honest use is forecasting via the project graph, not scoring people.

Assignee: The single person responsible for an issue.

Due date: Optional target date on an issue.

Workflow state (status): The stage an issue is in; ordered per team; required on every issue.

Category: The fixed type a status belongs to, Triage, Backlog, Unstarted, Started, Completed, Canceled (plus Duplicate). Carries the meaning that tools and the API reason over.

Duplicate: A fixed state applied automatically when merging duplicates (MM); Cancels the duplicate and merges its attachments into the canonical issue.

Write issues not user stories: The Linear Method rule to write short, concrete, plain language tasks scoped small, rather than formal user story templates.

Going Deeper.

To solidify this lesson:
Read Linear's "Issue status" / configuring workflows doc to see the category list and an example real world workflow.
Read the "Write issues not user stories" section of the Linear Method for the reasoning behind small, concrete issues.

What you're not ready for yet:
Customizing the workflow itself (L03), learn to move through it before reshaping it.
Relations and sub issues in depth (L06), you'll use the basics here; the modeling comes later.

Bridge to L03: So far issues live inside "a team" as an abstraction. Next you'll make the team concrete: it's the real unit of configuration, it owns the very workflow states you just moved through, and it comes with Triage, the review inbox that keeps incoming work from polluting the backlog, run by a rotating "goalie." The categories you learned here are exactly what you'll arrange when you design a team's 5, 7 state workflow.


Part 7. Teams Workflows And Triage.

Teams, Workflows, and Triage.
The unit of configuration: issues are the atoms, but the team is the machine, it owns the workflow, the cycles, the labels, and the front door (Triage) that keeps noise out of the backlog.

Tier: Novice Lesson handle: Enable Triage for one team, define a 5, 7 state workflow with written entry/exit criteria, set a default status, and configure triage responsibility. Then process three incoming issues from the queue, one accepted into the backlog with labels, one declined with a reason, one snoozed, and explain each decision.

Intuition.

A busy restaurant kitchen doesn't let every walk in shout orders directly at the line cooks. There's an expo station at the pass: tickets land there, someone reads each one, checks it's complete, decides whether it goes on the line now or waits, and routes it to the right station. Without the expo, the line drowns in half formed, out of order, duplicate tickets and the cooks spend their energy sorting instead of cooking.

Triage is Linear's expo station, and the team is the kitchen, the thing that actually owns a workflow, a rhythm, and a front door. New engineers treat Linear as a bag of issues; the leap to novice is realizing that almost everything meaningful is configured at the team level, and that a team without a functioning intake process will slowly fill its backlog with noise nobody vetted.

What's Actually Happening.

The team is where the system lives.

A team owns its own issues, its own set of workflow states, its own cycles, its own labels, and its own archive. Two teams in the same workspace can be configured completely differently, and every issue belongs to exactly one team, which makes "which team owns this?" the first routing question for any piece of work.

Teams can also nest. A parent team can have sub teams that inherit certain settings, workflow configuration, cycles, or labels, depending on how the structure is set up. This lets related groups (say, a platform group with frontend and backend sub teams) stay aligned on the essentials while still operating independently where they need to. You don't need sub teams early; just know the mechanism exists so you don't over create flat teams to simulate hierarchy.

Designing a workflow: 5, 7 states with real criteria.

When you customize a team's workflow, the hard won guidance is 5, 7 states, each with clear entry and exit criteria. Fewer, and the states don't reflect how work actually moves; more, and the board becomes illegible, nobody agrees what each column means and issues stall in ambiguous middles.

A representative setup (close to what Linear's own product team runs) maps names to categories like this:
Backlog category: Icebox, Backlog
Unstarted: Todo
Started: In Progress, In Review, Ready to Merge
Completed: Done
Canceled: Canceled, Won't Fix, Could Not Reproduce

Notice that several named statuses can share one category, which is exactly why (from L02) automations and the API reason about the category, not the name.

Six status names, five categories, the category is what an automation or view filters on.

You also set a default status: the state newly created issues land in. By default it's the first Backlog status, but if Triage is enabled, integration created and cross team issues default to Triage instead. The discipline is to write down, for each status, what has to be true for an issue to enter it and what has to be true to leave it, that's what stops issues from rotting in "In Review" for two weeks.

Triage: the review inbox.

Triage is an optional but extremely high value per team feature: a dedicated review inbox where issues wait to be vetted before entering the real backlog. Turn it on in Team Settings and it appears under the team name in the sidebar (navigate with G then T). Issues land in Triage in three situations: when they're created by an integration (a bug from Sentry, a message from Slack), when they're created by a member of another team filing into yours, or when someone creates them directly in the triage view.

The purpose is to give you a deliberate moment, before work hits your backlog, to review, label, prioritize, deduplicate, and route each incoming issue. From the queue you can: accept it into the backlog (optionally you can require a priority be set before it's allowed to leave Triage); decline it (moves it to a Canceled type status, with an optional comment explaining why); mark it a duplicate (MM, merging it into the canonical issue); or snooze it to hide it and resurface later at a time you choose or when there's new activity. This is the mechanism that keeps a backlog trustworthy, everything in it was looked at by a human on purpose.

The goalie's per issue decision when clearing the queue, every branch ends in an explicit, recorded choice, not a default.

Triage responsibility: the "goalie".

An inbox with no owner is an inbox that gets ignored. Triage responsibility assigns a rotating owner for monitoring the queue, Linear's own teams call this person the "goalie," and engineers or PMs rotate through it, typically weekly. You can drive the rotation off a paging schedule (PagerDuty, Opsgenie, Rootly, Incident.io) or run a custom one via the opened up API, and whoever's currently responsible is visible to anyone creating an issue, plus recorded in issue history. Linear recommends this for any team using Triage, it's the difference between "someone will get to it" and "Priya has it this week."

Automating intake (higher plans).

On top of manual triage, three features scale it. Triage rules auto route incoming issues by conditions, route by customer name, source, or keyword to the right team or assignee (hold Shift to build "any of these" conditions). Triage Intelligence uses an LLM to analyze each new issue against your existing ones and proactively suggest assignee, label, and team, and surface likely duplicates or related issues. Triage Automations use Linear Agent to carry out flexible, instruction based actions on triage issues, automatic translation, attaching a relevant document, adding a context comment. These are Business/Enterprise features; the manual foundation (Triage + responsibility) is the part every team should adopt first.

The Workflow (Copy This).

Setting up and running a team's intake:

1. Design the workflow before the team fills up. Pick 5, 7 states across the categories and write one line of entry criteria and one line of exit criteria for each. Set the default status.

2. Turn on Triage. Team Settings becomes Triage. Decide whether to require priority before an issue can leave.

3. Assign responsibility. Set a rotation (or at least notifications) so the queue always has a named owner. Connect a paging schedule if you have one.

4. Process the queue on a cadence. The goalie clears Triage daily ish: for each issue, accept (label + prioritize + route), decline (with a reason), duplicate, or snooze.

5. Add rules once patterns emerge. When you notice yourself routing the same kind of issue the same way repeatedly, encode it as a triage rule.

Produce the Artifact.

Stand up and exercise a real team's intake.

Pitfalls.

Pitfall 1: Too many workflow states. Ten plus statuses feel expressive but make the board unreadable and stall issues in ambiguous middles.

Fix: Cap at 5, 7 with written entry/exit criteria. If you want a new status, first check whether a label captures the distinction instead.

Pitfall 2: Triage with no owner. An unassigned queue is an ignored queue; issues pile up and the backlog stops being trustworthy.

Fix: Always set triage responsibility, a rotation or at minimum notifications.

Pitfall 3: Using Triage as a second backlog. If everything gets "accepted" without real review, Triage is just a slower path to the same unvetted pile.

Fix: Genuinely decide per issue, accept, decline, duplicate, or snooze. Declining with a reason is a feature, not a failure.

Pitfall 4: Treating settings as global. Changing a workflow and expecting it everywhere, configuration is per team.

Fix: Confirm which team you're editing. Use sub teams and inheritance intentionally when several teams should share settings.

Pitfall 5: Automating intake before understanding it. Jumping straight to triage rules/intelligence encodes a routing logic you haven't validated by hand.

Fix: Run manual triage long enough to see the real patterns, then automate the ones that repeat.

Terms Used.

Team: The unit of configuration, owns its issues, workflow, cycles, labels, and archive. Every issue belongs to exactly one.

Sub team: A team nested under a parent, inheriting settings such as workflow, cycles, or labels.

Workflow: The ordered set of statuses a team's issues move through; best kept to 5, 7 with clear entry/exit criteria.

Default status: The state new issues land in (first Backlog status, or Triage if enabled).

Triage: A per team review inbox where incoming issues wait to be reviewed, labeled, prioritized, and routed before entering the backlog. Navigate with G then T.

Triage responsibility: A rotating ownership schedule for the queue (the "goalie"), optionally driven by a paging schedule.

Triage rules: Condition based auto routing of incoming issues to the right team or assignee.

Triage Intelligence: LLM suggestions of assignee/label/team plus duplicate detection on new triage issues (higher plans).

Triage Automations: Instruction based actions run by Linear Agent on the triage queue (higher plans).

Going Deeper.

To solidify this lesson:
Read Linear's "Triage" and "Configuring workflows" docs, both are short and authoritative.
Read Linear's "How our CX team works in Linear" write up for a real world goalie/close the loop intake system.

What you're not ready for yet:
Cycles (L04), the team owns them, but planning a cadence deserves its own lesson.
Triage automation via agents (L10), build the manual muscle first.

Bridge to L04: You've built the team's front door and its workflow. Next comes its heartbeat: cycles, Linear's automated, repeating sprints. You'll learn why a cycle deliberately does not end in a release, why incomplete work rolls over automatically, and how to plan to a capacity you can actually hit, turning the backlog you're now curating into a sustainable weekly rhythm.


Part 8. Cycles The Execution Rhythm.

Cycles: The Execution Rhythm.
A heartbeat, not a deadline: cycles are automated, repeating, and, crucially, they don't end in a release. Unfinished work rolls forward; momentum is the point.

Tier: Novice Lesson handle: Configure a 2 week cycle for a team, plan it to a capacity you can defend using estimates (including some bug work), run it for one iteration, then write a short retro: your completion percentage, what rolled over, and whether your capacity assumption held, with one concrete adjustment for next cycle.

Intuition.

There are two ways to run a distance. One is a series of sprints to a finish line: go all out, collapse, recover, do it again. The other is a sustainable cadence, a pace you can hold week after week, where the rhythm itself keeps you moving and a slower day just rolls into the next without drama. Sprint to the line running feels productive and burns teams out; cadence running is boring and wins.

Linear's cycles are deliberately the second kind, and the naming is almost a trap: people hear "cycle," think "sprint," and import all the Scrum baggage, the commitment ceremony, the sprint that ends in a shippable increment, the failure narrative when you don't finish. Linear strips that out. A cycle is a rhythm for focus, not a delivery gate. Nothing ships because a cycle ended. Understanding that one difference changes how you plan and how it feels to fall short.

What's Actually Happening.

Cycles are automated and repeating.

A cycle is a team's repeating planning period. You set a start day and a duration once, and cycles recur every N weeks automatically, you never hand create "Cycle 12." Two weeks is the most common and Linear's own recommended length: short enough that you don't lose sight of other priorities, long enough to build something substantial. Cycles belong to a team, and in nested structures can be inherited by sub teams.

scopeHistory climbing mid cycle is the honest signal that work got added after planning; completedIssueCountHistory is what the completion percentage is built from.

The defining difference: cycles don't end in a release.

This is the concept to actually absorb. A cycle does not end in a release. It's a container for focus and a source of rhythm, not a promise to ship on a date. Nothing is deployed because the calendar rolled over; work ships when it's done, independent of the cycle boundary. This reframing removes the pathological pressure to stuff a cycle full and declare victory, which is the exact dynamic that makes sprint based teams either pad estimates or cut corners near the boundary.

Automatic rollover.

Reinforcing that, incomplete issues roll over automatically to the next cycle. You don't lose unfinished work and you don't re plan it by hand, it flows forward. Combined with "no release at the boundary," this means an unfinished issue is a scheduling fact, not a failure to explain. Linear surfaces estimated workload and percent completion for the cycle so you can see, honestly, whether you over committed, data for next time, not a scoreboard.

Planning to real capacity.

Because estimates aggregate, you can plan a cycle to a defensible capacity rather than vibes. The discipline is restraint: plan to what the team can realistically finish and let the rest roll, instead of cramming to look ambitious. Over loaded cycles don't produce more output; they produce the same output plus a demoralizing pile of "didn't finish."

Two inclusion rules make cycles honest. First, fold bugs and small fixes into the cycle rather than treating them as an invisible separate track, all software has more bugs than you can fix, and pretending they live outside the cycle just makes the cycle's numbers lie. Second, keep issues small so several get marked Done each week; the felt experience of steady completion is what actually sustains a team. Linear's phrasing is that the goal is healthy momentum, not a rush to the end.

Cycles vs. projects.

Hold the distinction that L05 builds on: a cycle is when work happens, a recurring schedule with no thematic grouping. A project is what work delivers, a curated set of issues around an outcome, with a deadline. An issue can be in a cycle and a project at once (it's scheduled and part of a deliverable). Cycles give you rhythm; projects give you direction. You need both.

The Workflow (Copy This).

Running a healthy cycle:

1. Set the cadence once. Choose a start day and a 2 week duration; let it repeat. Don't recreate cycles manually.

2. Plan to a capacity you can defend. Use estimates to fill the cycle to a realistic number, not an aspirational one. Leave slack.

3. Include bug/maintenance work. Reserve part of capacity for bugs and small fixes so the plan reflects reality.

4. Keep issues small. Anything that can't finish in the cycle gets split, so the cycle shows steady completions.

5. Don't treat the boundary as a deadline. Let unfinished work roll. Read the completion percentage as feedback, not a grade.

6. Retro on the numbers. At cycle end, look at what completed vs. rolled over and adjust next cycle's capacity assumption by one concrete notch.

Produce the Artifact.

Run one real cycle and reflect.

Pitfalls.

Pitfall 1: Treating a cycle like a Scrum sprint that must ship. Importing the "cycle ends in a shippable increment" model recreates exactly the deadline pressure Linear removed.

Fix: Internalize that cycles don't end in a release. Ship when done; use the cycle only for rhythm.

Pitfall 2: Overloading the cycle. Filling it to 100%+ of capacity guarantees a demoralizing rollover pile and tempts corner cutting.

Fix: Plan under capacity and let unfinished work roll, rollover is automatic and blameless.

Pitfall 3: Hiding bugs outside cycles. Running feature work in cycles and bugs "on the side" makes completion numbers lie and starves maintenance.

Fix: Reserve explicit cycle capacity for bugs and small fixes.

Pitfall 4: Issues too big to finish in a cycle. Multi week issues never get marked Done inside a cycle, so the team never feels progress.

Fix: Split into sub issues sized to finish within the cycle.

Pitfall 5: Reading completion percentage as a performance grade. Weaponizing the number recreates estimate inflation and kills the honesty the metric depends on.

Fix: Treat completion percentage as planning feedback for capacity, never as individual evaluation.

Terms Used.

Cycle: A team's automated, repeating planning period (start day + duration, recurs every N weeks); does not end in a release; incomplete issues roll over.

Rollover: Automatic movement of unfinished issues from a completed cycle into the next.

Capacity: The realistic amount of work (by estimate) a team can complete in a cycle; the basis for honest planning.

Workload / completion percentage: Cycle metrics Linear surfaces, estimated load and how much got done, used as planning feedback.

Momentum: The sustaining effect of steady, visible completions; the stated goal of cycles over rushing to a finish.

Project (contrast): A curated, outcome oriented, deadlined grouping of issues, the what, versus the cycle's when (L05).

Going Deeper.

To solidify this lesson:
Read the Linear Method sections on cycles and momentum for the philosophy behind 2 week, non release cadences.
Read Linear's "Cycles" doc for the mechanics of automation, rollover, and cycle stats.

What you're not ready for yet:
Projects and milestones (L05), the thematic, outcome oriented counterpart to cycles.
Insights/velocity analysis (touched at L07/L08), meaningful only after a few cycles of real data.

Bridge to L05: Cycles gave you when. Next you'll add what and why toward a deliverable: projects, outcome oriented, deadlined groupings with a named lead, a brief, milestones, health updates, and an estimate driven forecast graph. The small, estimated issues you're now planning into cycles are exactly what a project aggregates to predict its completion date.


Part 9. Projects And Milestones.

Projects and Milestones.
The deliverable: cycles are when, projects are what, and toward what outcome, owned by one person, dated to your real certainty, and forecast from the estimates underneath.

Tier: Intermediate Lesson handle: Create a real project with a named lead, a one paragraph brief, start/target dates at appropriate granularity, and 2, 3 milestones. Add issues with estimates, then post a project update whose health status you can justify by pointing at the progress graph, and note what the graph forecasts for completion versus your target date.

Intuition.

A cycle is the week's shift schedule; a project is the actual dish you're building toward, "launch the new checkout," "ship the mobile onboarding." Two very different questions. The shift schedule keeps a steady rhythm regardless of what's cooking. The dish has an owner who wrote the recipe, a set of stages that mark real progress (mise en place becomes sauce becomes plating), and an honest guess at when it'll be ready that tightens as it nears the pass.

The mistake teams make is running everything as loose cycle work with no thematic home, so "are we going to make the launch?" has no crisp answer, you're staring at a pile of tickets trying to infer a trajectory. A project gives that pile an owner, a boundary, stages, and a forecast, so the launch question has a real answer grounded in the work itself rather than in someone's gut.

What's Actually Happening.

What a project is.

A project groups issues (and optional documents) around a specific, time bound outcome, a feature launch is the archetype. It has its own overview page, description, progress graph, milestone list, and update feed. Linear's mental model is that a feature should start as a project tied to a business outcome: define the user problem and the scope boundary first, then break it into issues, rather than starting from a giant spec or a scattering of loose tickets.

The lead, and a short brief.

Every project should have a named lead who owns the brief/spec and general execution. Others collaborate on the brief, split up the areas of work, and then write their own issues. This "one named owner responsible for the brief and delivery" rule is load bearing, unowned projects drift and stall.

The brief itself should be short. Linear's practice is a concise project brief plus well formed issues, not an exhaustive spec, on the theory that if issue quality is high the team moves fast with less ceremony. A common anti pattern is writing a giant document for work that should be explored in smaller chunks; prefer a crisp problem statement and scope boundary over an encyclopedia.

Dates at the granularity of your certainty.

Projects have a start date and a target date, and the nice bit of realism is that you choose them at a granularity matching your actual certainty: a year, half year, quarter, month, or precise day. Early on you say "Q3"; as it gets imminent you tighten to a specific day. This lets you plan honestly instead of inventing false precision, and those same timeframes work when grouping or filtering projects in roadmap/initiative views later. (You can create a project without a target date, but Linear encourages a clear start and end; open ended work is often better modeled as an initiative.)

One project per issue; projects span teams.

An issue belongs to at most one project at a time. The sanctioned workaround for genuinely shared work is to create sub issues and assign each to a different project. Conversely, a single project can be shared across multiple teams, when more than one team is involved, the project view splits into per team tabs, which is how cross functional launches are modeled without duplicating anything.

Milestones: stages of completion.

Inside a project, milestones mark meaningful stages of completion (e.g., "API complete," "internal beta," "GA"). You assign issues to milestones and can then filter and track progress against each stage, so "how close is the beta?" is answerable directly rather than by eyeballing a list.

startDate at quarter granularity, targetDate at day granularity, precision matched to actual certainty, tightening as the project nears.

Project updates and health.

Project updates are short posted statuses, each carrying a health signal, on track, at risk, or off track, plus a written note. They're the mechanism for keeping stakeholders aligned asynchronously, replacing the weekly status meeting. The discipline is that the health you post should be defensible from the data: don't say "on track" when the progress graph says otherwise.

The estimate driven progress graph.

The project's progress graph forecasts a completion date from the aggregate of issue estimates and the rate of completion. This is the honest use of estimates surfacing again (from L02): they're a forecasting input for the project, never a per person score. The graph is what turns "are we going to make the target date?" from a gut call into a read, if the forecast line lands past your target, that's your at risk signal, and it's grounded in the actual work remaining.

Projects vs. cycles vs. initiatives.

Hold the whole ladder: an issue can sit in a cycle (scheduled this fortnight) and a project (part of this deliverable) at once, and projects roll up into initiatives (the company goal, L07). Cycles give rhythm; projects give direction and a forecast; initiatives give strategic meaning. Also note projects have their own lifecycle statuses, backlog, planned, started, paused, completed, canceled, distinct from the workflow states issues move through.

The Workflow (Copy This).

Standing up a project that stays honest:

1. Frame the outcome first. Write the user problem and scope boundary before creating issues. Name the lead.

2. Write a short brief. A crisp problem statement plus scope, not a spec novel.

3. Date to your certainty. Set start/target at the coarsest granularity that's still honest; tighten as it nears.

4. Break into issues with estimates. Small, concrete issues (L02), each estimated so the graph can forecast.

5. Add 2, 3 milestones. Mark the stages that actually matter and assign issues to them.

6. Post updates with defensible health. On a cadence, post an update whose on track/at risk/off track call you can justify from the progress graph.

Produce the Artifact.

Create and instrument one real project.

Pitfalls.

Pitfall 1: No named lead. A project everyone owns is a project no one drives; it stalls quietly.

Fix: Assign one lead responsible for the brief and delivery.

Pitfall 2: A giant brief instead of good issues. Over specifying up front wastes effort and still doesn't produce workable tasks.

Fix: Short brief + well formed issues. Push the detail into the issues, where it's actionable.

Pitfall 3: False precision dates. Committing to an exact day months out invents certainty you don't have and erodes trust when it slips.

Fix: Use the coarsest honest granularity (quarter/month) early; tighten to a day as it approaches.

Pitfall 4: Trying to put one issue in two projects. Issues are single project by design; forcing it leads to duplicates.

Fix: Use sub issues assigned to different projects for genuinely shared work.

Pitfall 5: Health that ignores the graph. Posting "on track" against a forecast that says otherwise turns updates into fiction.

Fix: Let the progress graph set the health signal; write the note to explain it.

Pitfall 6: Estimates as performance scores. Same trap as L02, it corrupts the very forecast the graph depends on.

Fix: Keep estimates framed as project forecasting inputs only.

Terms Used.

Project: Time bound work with a clear outcome, comprising issues and optional documents; has a lead, brief, progress graph, and updates. An issue belongs to at most one; projects can span teams.

Lead: The single named owner of a project's brief and delivery.

Milestone: A marker of a meaningful stage of completion inside a project; issues are assigned to milestones for tracking.

Start / target date: A project's bounds, chosen at a granularity (year/half/quarter/month/day) matching your certainty.

Project update: A posted status carrying health (on track/at risk/off track) plus a note; aligns stakeholders asynchronously.

Progress graph: The project's forecast of completion, derived from aggregate issue estimates and completion rate.

Project status: A project's lifecycle stage, backlog, planned, started, paused, completed, canceled, distinct from issue workflow states.

Going Deeper.

To solidify this lesson:
Read Linear's "Projects" doc for lead/brief conventions, date granularity, and project views.
Read the Linear Method sections on scoping projects down and giving every project an owner.

What you're not ready for yet:
Initiatives and roadmaps (L07), the layer projects roll up into.
Insights across projects (L07/L08), needs several real projects to be meaningful.

Bridge to L06: You now have issues, cycles, and projects, a lot of work to look at. Next you'll learn to slice it: views (dynamic saved filters), a disciplined label taxonomy, and relations/sub issues to model dependencies and decomposition. These are what make a busy project legible, and, later, what make it legible to an agent.


Part 10. Views Filters Labels And Relations.

Views, Filters, Labels, and Relations.
Structure you can slice: Linear's flexibility isn't in settings, it's in dynamic saved views over a clean model, powered by a disciplined label taxonomy and explicit relations.

Tier: Intermediate Lesson handle: Design a label taxonomy for one team (name the dimensions and the values under each). Build two saved views from filters, one personal, one team scoped, and confirm they update as issue state changes. Then take one genuinely blocked piece of work and model it fully with a blocking relation and sub issues, and describe the view you'd use to monitor blocked work.

Intuition.

A well run warehouse doesn't reorganize its shelves every time someone needs to find something. The shelves have a consistent labeling scheme, and people find things by describing what they want, "all the fragile items in aisle 3 due to ship today", and the system pulls the matching set. Change what's fragile or what ships today, and the same query returns a different set automatically. The power isn't in moving boxes around; it's in a clean labeling scheme plus the ability to ask dynamic questions over it.

That's exactly Linear's answer to the apparent paradox from L01: how can an opinionated, low configuration tool flex to fit many teams? The flexibility lives in views, dynamic saved filters, not in reconfiguring the tool. But dynamic queries are only as good as the labels they filter on, which is why a disciplined label taxonomy graduates here from "nice to have" to "load bearing."

What's Actually Happening.

Views are dynamic saved filters.

A view is a saved set of filters over the same underlying issues. The critical property is that views are dynamic: an issue appears the moment it matches the filter and vanishes the moment it stops matching. A view like "my team's urgent, unstarted bugs" is therefore always live and self maintaining, you never curate it by hand, and it reflects the current state every time you open it.

Standard views ship built in: Backlog, Active, All, and the personal My Issues collection (issues assigned to you, created by you, and ones you're subscribed to). You can save any filter as a custom view and scope its visibility to just yourself, a team, or the whole workspace. Views can even be scoped down inside a single project as tabs, and every view has an overview sidebar  summarizing the set and offering quick filters.

A saved view is just a stored filter, this is what "dynamic" cashes out to: it's re evaluated every time you open it, not curated by hand.

Labels: the taxonomy views depend on.

Good filtering depends entirely on clean inputs, which is why labels are load bearing at this level. A useful taxonomy is a consistent, shared set of labels organized by dimension, for example a type dimension (bug / feature / chore), an area dimension (auth / billing / mobile), and maybe an effort or risk dimension. Consistency is the whole game: "all frontend bugs" is only a possible view if "frontend"/"bug" are applied the same way every time.

The failure mode is label sprawl: dozens of one off tags nobody filters on, which is both noise and a sign the taxonomy was never designed. Fewer, well chosen, consistently applied labels beat a large ad hoc pile. Design the dimensions deliberately, then apply them uniformly (Triage from L03 is where a lot of that application happens).

Relations: modeling how work connects.

Relations are typed links between issues that let you model reality:
Blocked / blocking, a dependency: issue A can't proceed until issue B is done. This is the most operationally important relation because it's what lets you later ask "what's blocked and why."
Related, a soft connection worth surfacing but not a hard dependency.
Duplicate, marks one issue as a duplicate of another; merges attachments/customer requests into the canonical issue and cancels the duplicate (MM).

The key discipline: relations only help later if you capture them now. A blocker you didn't record can't show up in a "blocked work" view or be reasoned about by an agent.

The blocking relation and the labels are what a "what's blocked and why" view actually filters on, nothing here is inferred.

Sub issues: decomposition.

Sub issues break a large task into finishable child pieces, the mechanism that makes the "scope to a week" rule from L02 practical, and the sanctioned workaround for associating one logical effort with multiple projects (each sub issue in a different project, from L05). A parent with clear sub issues shows visible progress as children complete.

Bulk actions and the command menu.

Because the data model is clean and uniform, bulk actions are unusually powerful. Select many issues ( selects all in a view), then relabel, reassign, restatus, or move them to a cycle or project in one motion. The command menu  exposes every one of these actions contextually. This is the level where the earlier discipline pays off tangibly: the small, well labeled, well related issues you were taught to write are exactly what make views, bulk edits, and (at L10) agent reasoning actually work. Messy inputs make all three unreliable.

The Workflow (Copy This).

Making a busy workspace legible:

1. Design the label dimensions first. Decide the 2, 4 dimensions (type, area.) and the allowed values under each. Write them down as the taxonomy.

2. Apply labels consistently. Enforce the taxonomy at Triage and creation time; resist inventing one off labels.

3. Build views for real questions. For each recurring question ("what's mine and started?", "what's blocked?", "urgent bugs this cycle?"), save a view; scope personal vs. team appropriately.

4. Capture relations as you go. When something is blocked, record the blocking relation immediately, not later.

5. Decompose big work into sub issues. Split anything too large to finish in a week so progress is visible.

6. Use bulk actions for reorganizations. Select all + one action instead of editing issues one by one.

Produce the Artifact.

Design a taxonomy, build views, and model a blocker.

Pitfalls.

Pitfall 1: Label sprawl. Dozens of one off tags make filtering unreliable and signal there was never a real taxonomy.

Fix: Define a small set of dimensions with fixed values; apply them consistently; prune the rest.

Pitfall 2: Manually curating lists that should be views. Hand maintaining a "current work" list that goes stale the moment anything changes.

Fix: Express it as a filter and save it as a view, it updates itself.

Pitfall 3: Not capturing blockers. A dependency that lives only in someone's head can't be surfaced or reasoned about.

Fix: Record blocking relations the moment you hit a dependency.

Pitfall 4: Giant issues instead of sub issues. Undecomposed work hides progress and can't be split across projects.

Fix: Break into sub issues sized to finish within a cycle.

Pitfall 5: Over scoping view visibility. Saving everything as a workspace view clutters everyone's sidebar.

Fix: Scope personal views to yourself; promote to team/workspace only what others genuinely share.

Pitfall 6: Editing issues one at a time. Reorganizing by opening each issue is slow and error prone.

Fix: Use + a bulk action; let the command menu show you what's possible.

Terms Used.

View: A dynamic saved filter over issues; scoped to you, a team, or the workspace; updates automatically as issues match or stop matching.

My Issues: Built in views of issues assigned to, created by, or subscribed to by you.

Label: An optional tag; the basis of a filterable taxonomy organized by dimension (type, area.).

Label taxonomy: A deliberately designed, consistently applied set of label dimensions and values.

Relation: A typed link between issues, blocked/blocking, related, or duplicate.

Sub issue: A child issue decomposing a larger task; also the workaround for multi project association.

Bulk action: An operation (relabel, reassign, restatus, move) applied to many selected issues at once.

Command menu: The palette exposing every contextual action.

Going Deeper.

To solidify this lesson:
Read Linear's docs on custom views, filters, and labels for the exact filter operators available.
Practice building the five most common views for your team and note which questions each answers.

What you're not ready for yet:
Initiatives/roadmaps (L07), grouping projects, not just issues.
Programmatic filtering via the API (L09), the same filter logic, server side.

Bridge to L07: You can now slice issues cleanly. Next you'll zoom out to the strategy layer: initiatives group projects under company goals, and roadmaps connect them to timelines, so a single feature carries meaning from company goal all the way down to a live issue in a cycle. The clean labels and relations you built here are what make that whole chain legible enough to report on, by humans and agents alike.


Part 11. Initiatives Roadmaps And Continuous Planning.

Initiatives, Roadmaps, and Continuous Planning.
Why the work matters: initiatives group projects under a company goal, so one feature carries meaning at every altitude at once, in a single connected model, not a deck you re sync by hand.

Tier: Advanced Lesson handle: Model one real company goal as an initiative containing at least two projects. Trace a single feature all the way down, initiative becomes project becomes the issues planned into a cycle, and write the one sentence 'why' that connects a specific issue back up to the initiative. Then describe what the roadmap view tells a leader that the project view alone does not.

Intuition.

Most companies keep strategy and execution in two different universes. Strategy lives in a slide deck: a quarterly roadmap with big colored bars and confident arrows. Execution lives in the tracker: a churning pile of tickets. The two are connected only by a human who periodically translates between them, pulling status out of the tracker, massaging it into the deck, and hoping the deck is still true by the time the meeting happens. The moment anything changes, the deck is a polite fiction.

Linear's bet is that this gap shouldn't exist. Initiatives put the strategic layer inside the same model as the work, so "the roadmap" isn't a separate artifact that drifts, it's a live view of the same issues your engineers are actually moving. The payoff: a single piece of work carries meaning at every altitude simultaneously, and "in progress" means something you can verify rather than something someone asserted in a status meeting.

What's Actually Happening.

Initiatives: goals that group projects.

An initiative expresses a high level company goal and organizes the projects that contribute to it. Where an issue answers "what am I doing now," a cycle answers "what are we doing this fortnight," and a project answers "what deliverable are we shipping," an initiative answers the different question: why does this matter, and how do multiple efforts connect toward one objective. It holds a curated list of projects and surfaces their combined progress and health.

Initiatives can nest into sub initiatives, letting a large strategic area break into smaller strategic areas that still roll up into the larger objective. Recent initiative properties also let you manage them as first class objects as the roadmap grows. Use an initiative when the question isn't just what the team is shipping but why and how the efforts connect, and note this is also the natural home for open ended work that doesn't fit a single dated project.

An initiative is a curated list of project ids (plus optional sub initiative ids), the roadmap view rolls this up automatically, nothing is hand reconciled.

The full chain: initiative becomes project becomes cycle becomes issue.

The reason the whole hierarchy earns its keep is that it makes one piece of work meaningful at every level, in one connected model rather than four tools reconciled by hand. Concretely, a feature exists as:
an initiative, the strategic goal ("increase activation"),
decomposing into one or more projects, the deliverables ("new onboarding flow"), each with a lead and brief,
whose issues get planned into cycles, the execution rhythm, and worked to Done.

Because it's one model, "in progress" is verifiable: a roadmap item is in progress not because someone mentioned it, but because a team is demonstrably moving scoped issues through a real cycle. You can trace any issue back up to the initiative it serves and state, in one sentence, why it exists.

One connected model, not four reconciled by hand, a leaf issue traces straight back to the company goal it serves.

Roadmaps and the leadership view.

The workspace level initiatives and roadmap views are built for the strategic altitude. A leader sees the goals, the projects under each, their health, and their timelines in one place; can group by start/target date (using the same date granularities from L05); and can spot dependencies and forecast completion from historical data. This is what the roadmap tells a leader that a single project view can't: the portfolio picture, which goals are on track, where efforts collide or depend on each other, and whether the sum of the projects actually adds up to the objective.

Continuous planning.

Put together, this is what Linear calls continuous planning: strategy stays honestly and mechanically linked to execution, so a PM can convert live execution data into stakeholder language without maintaining a separate deck that's stale the moment it's made. Planning becomes an ongoing read of a coherent model rather than a periodic translation exercise. Linear's own practice is monthly ish direction setting, pick a few high impact projects toward the goals, leave slack for feedback driven work, rather than planning every hour of every week.

Why this matters for L09, L10.

This connectedness is the setup for the programmable layers. A clean initiative becomes project becomes cycle becomes issue chain is precisely what lets automated reporting and AI be trustworthy: when the hierarchy is real, an agent asked "how's initiative X tracking?" can answer from live, coherent data. When it's fragmented, projects not tied to initiatives, issues not in cycles, ownership unclear, any summary layered on top just launders the confusion. The strategy layer isn't only for humans; it's what makes the model machine legible.

The Workflow (Copy This).

Connecting strategy to execution:

1. Name the goal as an initiative. State the objective in outcome terms ("increase activation"), not output terms ("ship onboarding").

2. Attach the contributing projects. Add the 2+ projects that actually move the goal; use sub initiatives if the area is large.

3. Verify the chain is real. For each project, confirm its issues are planned into cycles and owned, not floating.

4. Write the one sentence 'why' for a sample issue. Pick a leaf issue and state how it ladders up to the initiative. If you can't, the chain is broken.

5. Read the roadmap as a portfolio. Group by date, look for dependencies and collisions, and check whether the projects sum to the goal.

6. Plan continuously, not exhaustively. Revisit direction on a monthly ish cadence; leave slack for feedback driven work.

Produce the Artifact.

Model a goal and trace it end to end.

Pitfalls.

Pitfall 1: Initiatives as output labels. Naming an initiative after a feature ("Onboarding v2") instead of an outcome ("increase activation") loses the why that initiatives exist to capture.

Fix: State initiatives as outcomes; let projects be the outputs beneath them.

Pitfall 2: A roadmap deck alongside Linear. Maintaining a separate slide roadmap re creates the drift problem initiatives were meant to solve.

Fix: Make the initiatives/roadmap view the roadmap; present from it.

Pitfall 3: Broken chains. Projects not attached to initiatives, or issues not in cycles, so "in progress" can't be verified.

Fix: Enforce the chain, every project under an initiative, every active issue in a cycle, every project owned.

Pitfall 4: Planning every hour. Over planning leaves no room for feedback driven work and makes the plan brittle.

Fix: Pick a few high impact projects per period; leave deliberate slack.

Pitfall 5: Ignoring the machine legibility payoff. Treating the hierarchy as bureaucracy rather than the substrate that makes reporting and AI trustworthy.

Fix: Keep the chain coherent precisely so summaries, human or agent, have real data to stand on (L10).

Terms Used.

Initiative: A high level company goal that organizes the projects contributing to it; expresses why work matters and how efforts connect. Can nest into sub initiatives.

Sub initiative: An initiative nested under a parent initiative, for breaking a large strategic area into smaller ones that still roll up.

Roadmap: A time oriented view of projects/initiatives connecting strategy to timelines; the leadership/portfolio surface.

Continuous planning: Keeping strategy mechanically linked to live execution so planning is an ongoing read of a coherent model, not periodic deck translation.

The chain (initiative becomes project becomes cycle becomes issue): The connected hierarchy that lets one piece of work carry meaning at every altitude and be verified as truly in progress.

Going Deeper.

To solidify this lesson:
Read Linear's "Initiatives and sub initiatives" doc and its "Continuous planning in Linear" write up.
Read the Linear Method's "Set the product direction" and "Set useful goals" sections.

What you're not ready for yet:
Wiring automated reporting/integrations (L08), easier once the strategy chain is coherent.
Agent driven rollups (L10), they depend on exactly this chain being real.

Bridge to L08: You've connected strategy to execution. Next you'll make execution maintain itself: integrations and automation so status updates without anyone dragging cards, plus intake paths (support integrations, Customer Requests, Linear Asks) that funnel real world feedback into this coherent model, closing the loop from a customer's words to a shipped fix and back.


Part 12. Integrations Intake And Automation.

Integrations, Intake, and Automation.
Status should maintain itself: the hidden cost of software is updating tasks. Integrations move issues for you; intake funnels the real world in; automation closes the loop.

Tier: Advanced Lesson handle: Wire the GitHub or GitLab integration to one team so branch/PR activity drives issue status with no manual moves. Connect one intake path (a support integration, or Linear Asks). Then document the full close the loop flow for a real report, from where it enters, through triage and build, to the automated Done and the customer notification, and name the one place a human decision is actually required.

Intuition.

Imagine a factory where every time a part moved down the line, a worker had to stop, walk to a whiteboard, and manually update where that part was. Multiply by thousands of parts and you've spent more labor tracking the work than doing it. The fix isn't a better whiteboard, it's sensors on the line that update the board automatically as parts pass, so the board is always right and nobody thinks about it.

Linear's strong opinion is that ticket status is that whiteboard, and you should not be updating it by hand. Integrations are the sensors: a PR opening, a review finishing, a merge landing, each automatically moves the issue. And intake integrations are the loading dock, funneling work in from where it's actually reported (support tools, Slack, forms) instead of expecting reporters to come find your tracker. Wire both and status becomes something that maintains itself.

What's Actually Happening.

GitHub/GitLab: status that moves itself.

The canonical automation is the GitHub / GitLab integration. Each issue has an auto generated git branch name; copy it, start your branch, and from then on the issue moves itself: opening the branch/PR flips it to In Progress, review moves it to In Review, and merging the PR marks it Done. Nobody drags a card. This is the single highest leverage integration because it eliminates the most frequent manual status change on an engineering team, and it keeps the whole coherent model (cycles, projects, initiatives) accurate for free, because the leaf issues update themselves.

Other dev integrations feed the same model: Sentry creates issues from errors; Slack/Microsoft Teams create issues from conversations (and with Linear Agent, mentioning Linear drafts a context aware issue from the thread); Figma links designs to issues.

Intake: getting work in from where it's reported.

The other half is intake. Support integrations, Intercom, Zendesk, Front, Salesforce, let a support agent create or link a Linear issue directly from their support tool, without leaving it. Customer Requests go further: they attach the customer's exact words, their company/account context, and a record of the original conversation to a Linear issue or project, so product can weigh how much real demand sits behind a request, not merely that it exists. This is how you avoid building the loudest request instead of the most wanted one.

The exact quote and account tier are the demand signal, without them, this is just one more line in a feature request tally.

For internal work, Linear Asks turns Slack messages, emails, and web forms into routed issues with standardized templates and minimal required fields, a bug report, IT ticket, or feature idea becomes a well formed, routed issue in one step. Keep required fields minimal so people actually file, while still capturing enough for the team to act.

Automation and SLAs.

On top of intake sit the scaling tools from L03, triage rules (condition based routing), triage responsibility (the goalie), plus issue SLAs, which put a clock on time sensitive work so urgency is enforced rather than hoped for. Templates in the support tool can pre apply the right issue type, take a first pass at duplicate detection, and route bugs to the engineering triage queue and feature requests to the product triage queue automatically.

The close the loop system.

The artifact to aim for is a closed loop, and the insight is that the value isn't any single integration, it's wiring the handoffs so information funnels in consistently and status propagates out automatically. A representative loop, drawn from how Linear's own CX team works:
A customer writes in via Intercom (or a comment surfaces in Slack).
A support template files it, routing bugs to engineering triage and feature requests to product triage, with a first duplicate detection pass, and a Customer Request links the original words and context.
The triage goalie for the week reviews it: takes it, assigns it, or attaches it to the right project.
An engineer builds the fix and merges the PR; the GitHub integration marks the issue Done.
That status change signals support to close the loop with the original customer.

Only one hop requires human judgment, the goalie's routing decision. Everything before and after it is automated propagation.

Notice how few human decisions there are: essentially one, the goalie's judgment about where the work goes and how it's prioritized. Everything else is funneling and propagation. That's the target: automate the mechanical handoffs so humans spend their attention only where judgment is actually required.

The Workflow (Copy This).

Making status self maintaining and intake scalable:

1. Wire version control first. Connect GitHub/GitLab to the team; adopt the branch name convention so PR lifecycle drives status. This kills the most common manual move.

2. Pick one intake path and connect it. A support integration (if you have customers writing in) or Linear Asks (for internal requests). Keep required fields minimal.

3. Use Customer Requests for demand signal. Link customer words/context so prioritization reflects real demand, not volume.

4. Route with templates and rules. Pre apply type, deduplicate, and route bugs vs. feature requests to the right triage queue.

5. Put a clock on urgent work. Use issue SLAs where response/resolution time genuinely matters.

6. Close the loop. Ensure the Done signal flows back to notify the original reporter, that last hop is what builds trust.

Produce the Artifact.

Wire it and document the loop.

Pitfalls.

Pitfall 1: Manually managing status. Dragging cards when an integration could do it wastes the exact labor Linear designed away, and lets the coherent model drift.

Fix: Wire GitHub/GitLab so PR lifecycle drives status automatically.

Pitfall 2: Expecting reporters to come to Linear. Feedback that lives only in support tools or Slack never becomes tracked work.

Fix: Connect intake at the source (support integrations, Asks) so filing is one step where people already are.

Pitfall 3: Prioritizing by volume, not demand. Treating every request as equal, or building the loudest one, without demand context.

Fix: Use Customer Requests to attach real customer/account context and weigh demand.

Pitfall 4: Over required intake forms. Demanding many fields at intake means support files fewer, lower quality issues (or none).

Fix: Minimal required fields; capture enough to act, enrich in triage.

Pitfall 5: A loop that never closes. Fixing the issue but never telling the customer wastes the relationship payoff.

Fix: Wire the Done status to trigger the customer notification; make closing the loop part of the flow.

Pitfall 6: Automating routing you haven't validated. Triage rules encoding logic you never checked by hand mis route silently.

Fix: Run manual triage first; automate only the patterns you've confirmed.

Terms Used.

GitHub/GitLab integration: Connects a git branch/PR lifecycle to an issue so status advances (In Progress becomes In Review becomes Done) automatically.

Support integration: Intercom, Zendesk, Front, or Salesforce connection that creates/links Linear issues from a support tool.

Customer Request: Customer feedback linked to an issue/project, carrying the customer's words, account context, and original conversation, a demand signal.

Linear Asks: Intake that turns Slack messages, emails, and web forms into routed, templated issues for internal requests.

Issue SLA: A time bound service level commitment on issues, enforcing urgency (higher plans).

Close the loop: Wiring the pipeline so a fix's Done status flows back to notify the original reporter.

Triage rule / responsibility: Condition based routing and rotating queue ownership that scale intake (from L03).

Going Deeper.

To solidify this lesson:
Read Linear's docs for the GitHub/GitLab integration and for Customer Requests / Linear Asks.
Read Linear's "How our CX team works in Linear" for a full real world close the loop system.

What you're not ready for yet:
Building custom integrations via the API/webhooks (L09), this lesson uses the pre built ones.
Agent driven intake automation (L10), the manual + rule based foundation comes first.

Bridge to L09: You've used Linear's pre built integrations. Next you'll build your own: the GraphQL API, the TypeScript SDK, and webhooks, the same API Linear's own clients use, so you can query and mutate the model programmatically and react to changes in real time. This is the layer that turns Linear from an app you click into a system you can drive.


Part 13. Graphql Api Sdk And Webhooks.

The GraphQL API, SDK, and Webhooks.
The same API Linear uses: everything the UI does, you can do programmatically, and mutations are seen in real time by every client, because there's no second class integration API.

Tier: Expert Lesson handle: Using the API or the TypeScript SDK, authenticate, resolve a team, create an issue programmatically, then update its state by passing a stateId. Separately, stand up a webhook endpoint that verifies the Linear Signature with a timing safe comparison and reacts to one issue event in real time, and explain why you filtered/paginated server side rather than in code.

Intuition.

Some products give partners a stripped down "public API" that's a pale shadow of what the real app can do, a few endpoints, missing features, different behavior, always a step behind. You build on it and constantly hit walls where the app can do something your integration can't.

Linear took the opposite stance: the public GraphQL API is the same API Linear's own clients use. There's no first class internal API and a second class public one, there's one API, and mutations you make through it are observed in real time by every connected client exactly as if a person had performed them in the app. That single fact is what makes the programmable layer trustworthy: if the app can do it, you can do it, and it'll behave identically. This lesson is where Linear stops being an app you click and becomes a system you drive.

What's Actually Happening.

GraphQL, and why it's the same API.

Linear's public API is GraphQL, you send queries (reads) and mutations (writes) to a single endpoint, asking for exactly the fields you want. It's the identical API powering Linear's applications, so there's no feature gap and no behavioral drift, and any change you make propagates to all clients live. The schema is fully explorable in Apollo Studio without logging in, which is the fastest way to learn what's available.

The idiomatic ladder: viewer becomes team becomes issues.

API work has a small, repeatable shape. Start with the viewer query to establish who you're authenticated as. Because most objects are team scoped, resolve the team you want to operate on next (get its id). Then read or create issues under it. In practice, confirm auth., find the team id/key., read its issues.

The two mutations you'll live in.

issueCreate and issueUpdate are the workhorses. When you set status you pass a stateId (the id of a workflow state). Two behaviors to commit to memory:
If you create an issue without specifying a state, it defaults to the team's first Backlog state, or the Triage state if that team has triage enabled. So "where did my API created issue go?" is answered by the team's triage setting.
Property changes in roughly the first 3 minutes after creation are treated as part of the creation event and won't clutter the activity log as separate changes, which keeps programmatic setup from spamming issue history.

You can address an issue in a mutation by either its UUID or its human identifier, which is convenient when you're scripting against issues you can see in the UI.

Omit stateId entirely and the issue lands in the team's first Backlog state, or Triage, if that team has it enabled.

Server side filtering and pagination (the discipline that avoids rate limits).

The difference between a robust integration and one that gets throttled is doing work server side. Filter in the GraphQL query rather than fetching everything and filtering in code, the API supports rich filter arguments, and pushing the predicate to the server means you transfer only what you need. Paginate properly with cursors (order by most recently updated and page forward), which is also how you implement "poll for recent changes" correctly if you must poll at all. And never poll each issue individually, there's essentially never a good reason to, and it's the fastest route to a rate limit. When you need near real time updates, the right answer is a webhook, not a polling loop.

The TypeScript SDK.

The recommended client is the official TypeScript SDK, which exposes the full GraphQL schema with strong typing so reads and mutations are checked at compile time. It handles the GraphQL plumbing, so you write instead of hand assembling query strings. Prefer it unless you have a specific reason to hit GraphQL raw (in which case Apollo Studio is your reference).

Webhooks: react, don't poll.

To stay current, register a webhook. Linear pushes an HTTP(S) POST the moment an issue, comment, project, or other resource is created or updated, often within milliseconds, and the payload includes the changed object and the previous values of changed properties, so you can diff without a second fetch. Two operational must knows:
Creating and managing webhooks requires admin permissions (Settings becomes Administration becomes API, or via the API for OAuth apps).
Every payload is signed with HMAC SHA256, delivered lowercase hex in the header, computed over the raw request body. You must verify it, and you must use a timing safe comparison, ordinary short circuits on the first differing byte and leaks signature information through timing, a real vulnerability. Verify against the secret Linear gave you at webhook creation, stored in an env var.

rawBody must be the untouched request body, parsing it to JSON and re serializing before hashing produces a mismatch.

Webhooks are how you trigger CI, sync to another system, or (next lesson) wake an agent, without hammering the API. A common robust pattern is: webhook becomes verify signature becomes enqueue to a durable work queue becomes process, so a burst of events never overwhelms you and nothing is lost on a crash.

The Workflow (Copy This).

Driving Linear programmatically:

1. Authenticate and orient. viewer to confirm identity; list teams to get the id/key you'll operate on.

2. Prefer the SDK. Reach for the TypeScript SDK for typed reads/mutations; drop to raw GraphQL only when needed, using Apollo Studio as reference.

3. Create, then set state deliberately. issueCreate; if you care where it lands, pass a stateId, remember the Backlog/Triage default otherwise.

4. Push work to the server. Filter and paginate in the query; never fetch then filter, never poll per issue.

5. React with webhooks. Register a webhook (admin), verify with a timing safe compare, enqueue, then process.

6. Respect rate limits. Order by updated at and cursor paginate for "what changed"; let webhooks handle real time so you're not polling.

Produce the Artifact.

Drive the API and stand up a verified webhook.

Pitfalls.

Pitfall 1: Assuming a stateId is always needed. Forgetting the default state behavior and being surprised where issues land.

Fix: Remember: no state becomes first Backlog state, or Triage if enabled. Pass a stateId when you care.

Pitfall 2: Fetch then filter. Pulling all issues and filtering in code wastes transfer and invites rate limits.

Fix: Filter in the GraphQL query; select only the fields you need.

Pitfall 3: Per issue polling. Looping over issues to check for changes is the classic rate limit trigger.

Fix: Cursor paginate ordered by updated at for batch "what changed," and use webhooks for real time.

Pitfall 4: Unverified or unsafely verified webhooks. Skipping signature verification, or using, is a security hole.

Fix: Verify HMAC SHA256 against with a timing safe comparison, secret in an env var.

Pitfall 5: Processing webhooks inline under load. Doing heavy work synchronously in the webhook handler drops events during bursts.

Fix: Verify becomes enqueue to a durable queue becomes process; reset in flight items on crash recovery.

Pitfall 6: Hand writing GraphQL when the SDK exists. More error prone and untyped.

Fix: Use the TypeScript SDK for typed operations; raw GraphQL only when necessary.

Terms Used.

GraphQL API: Linear's public API, the same one its clients use; single endpoint, typed queries/mutations; mutations seen live by all clients.

viewer: The GraphQL query returning the authenticated user; the standard entry point.

issueCreate / issueUpdate: The primary mutations for creating and modifying issues; status is set via stateId.

stateId: The id of a workflow state, passed to set an issue's status.

Default state behavior: An issue created without a state goes to the team's first Backlog state, or Triage if enabled.

3 minute creation window: Property changes within 3 minutes of creation count as part of creation and don't appear as separate history entries.

TypeScript SDK: Linear's official typed client wrapping the GraphQL schema; the recommended integration path.

Webhook: A signed HTTP push on create/update (HMAC SHA256 in ); admin only; the alternative to polling.

Timing safe comparison: A constant time equality check used to verify signatures without leaking information through timing.

Going Deeper.

To solidify this lesson:
Work through Linear's "Getting started" GraphQL guide and browse the schema in Apollo Studio.
Read Linear's webhooks documentation and implement signature verification end to end.

What you're not ready for yet:
The MCP server and agents (L10), which sit on top of exactly this API layer.

Bridge to L10: You can now drive Linear programmatically and react to it in real time. The final lesson puts an agent in that seat: the official MCP server (built on this same API), Linear Agent, agent sessions and bot actors, and, most importantly, how to design the model so agents reason well over it, and how to govern their access. This is the rung you actually operate at when you drive Linear through MCP.


Part 14. Agents Mcp And Agent Driven Product Operations.

Agents, MCP, and Agent Driven Product Operations.
Coherence is the moat: agents reason only as well as your data model lets them. Give them good tools and a coherent model, and govern their access, and Linear becomes partly self driving.

Tier: Master Lesson handle: Connect the official Linear MCP server to a client and drive a real workflow through it end to end, create an issue, move it through states, comment, associate it with a project. Then write a one page operating model for an agent legible workspace: the ownership, label, cycle, and project to initiative conventions that keep the data coherent, plus the allowlist and least privilege scope rules you'd enforce on agent access, and one concrete example of a question an agent could answer correctly because the model is coherent, and would answer wrongly if it weren't.

Intuition.

Give a brilliant new operations hire read/write access to your systems on day one. If your systems are clean, clear ownership, consistent labels, real deadlines, work that ladders up to goals, they're productive immediately, because the data tells a coherent story they can act on. If your systems are a mess, unowned tickets, inconsistent tags, projects floating free of any goal, that same brilliant hire produces confident, wrong summaries, because they're reasoning over noise. The hire's talent was never the bottleneck. The legibility of your data was.

An AI agent is exactly that hire, at scale and without the human's ability to sense when something's off. So the master rung has two halves that must both be true: the agent needs good tools (the MCP server, Linear Agent), and your model has to be coherent enough to reason over. Everything you did in Levels 3, 7 to make the workspace good for humans is precisely what makes it safe and useful to point an agent at, and then you add governance so power doesn't become risk.

What's Actually Happening.

The official MCP server.

Linear ships an official MCP server at. It's a centrally hosted, authenticated remote server following the authenticated remote MCP spec: authentication is OAuth 2.1 with dynamic client registration, transport is Streamable HTTP, and you connect to it natively from clients like Claude, Cursor, and Codex (or via the shim for clients that don't yet speak remote MCP). Its tools find, create, and update objects in Linear, issues, projects, comments, with the surface expanding over time.

The important consequence of OAuth scoped auth: the agent acts as a real Linear principal with real permissions, and its actions appear in history as a bot actor, giving you an audit trail that distinguishes agent changes from human ones. (For enterprise, MCP auth can be managed through your Okta/SAML identity provider with allowlists.) Because the MCP server sits on the same API from L09, everything the agent does behaves identically to a human doing it in the app.

The agent authenticates as a real Linear principal, its mutations are indistinguishable from a human's except for the bot actor attribution.

Linear Agent, sessions, and bot actors.

Beyond raw MCP, Linear Agent puts agents inside the product. They run in agent sessions whose activities, thoughts, tool calls (actions), responses, prompts, errors, elicitation requests, are observable and attributed to the user who initiated them. Agents can be mentioned in Slack/Teams to create context aware issues, and can be handed an entire issue to take end to end as a coding session, with Code Intelligence producing structural diffs you review and merge inside Linear. Linear Agent can itself connect to other MCP servers to pull external context into its Linear workflows, investigating issues, drafting specs and updates, which admins gate with allowlists.

On intake, Triage Intelligence analyzes each new issue against your history to suggest assignee/label/team and flag duplicates, and Triage Automations carry out instruction based actions on the triage queue via Linear Agent. These are the agentic extensions of the manual triage you built at L03.

Every agent action is attributed to the user who initiated the session, the trail that lets you tell agent changes from human ones.

The part everyone skips: model coherence.

Here is the through line of this entire ladder, stated plainly: agents reason only as well as your data model lets them. Explicit ownership, a clean and consistent label taxonomy (L06), real cycle boundaries with issues actually planned into them (L04), and projects connected to initiatives (L05, L07) are not tidiness for its own sake, they are the preconditions for AI being useful instead of noisy.

The blunt version: if your execution data is fragmented, AI summaries will summarize confusion. A question like "how is this initiative tracking?" only has a real answer if the initiative becomes project becomes cycle becomes issue chain is genuinely wired up. Ask it against a workspace where projects float free of initiatives and half the active work isn't in any cycle, and the agent will still produce a fluent, authoritative sounding paragraph, it will just be wrong, and you won't be able to tell. So the highest leverage work at this level is often not prompting; it's the model design from Levels 3, 7 that makes the model machine legible. Clean systems are what let AI be useful rather than noisy, messy workflows don't become intelligent just because a model sits on top of them.

Governance: power without danger.

Because an MCP connected agent acts with real permissions, you design its access deliberately. Use workspace level MCP permissions and allowlists to control which servers and actions are available. Scope agent access to least privilege: read only where reads suffice; write access only to the teams/projects it should touch; exclude destructive tools (delete) unless truly needed. Prefer per agent, per environment credentials over shared long lived keys, so access can be scoped and revoked centrally. And lean on the bot actor audit trail and agent session logs to review what ran, when, and on whose behalf. The goal is the same one that runs through the whole tool: make the fast path also the safe path, so people and agents move quickly without creating chaos.

Delegating a scoped issue.

The capstone workflow: take a well scoped issue (small, concrete, with clear acceptance, exactly the L02 habit) and delegate it end to end to a coding agent. The agent picks it up in a session, does the work, opens a PR, and Code Intelligence gives you a structural diff to review and merge, with the GitHub integration (L08) flipping the issue to Done. Notice this only works because the issue was scoped small and the surrounding model is coherent; a vague, giant issue in a messy workspace is not something you can safely hand off.

The Workflow (Copy This).

Operating Linear as a human+agent system:

1. Connect the official MCP server. via OAuth from your client; confirm the agent shows as a bot actor in history.

2. Drive a real workflow through it. Create an issue, move it through states, comment, associate it with a project, verifying it behaves exactly like a human action.

3. Audit the model for coherence. Ownership set? Labels consistent? Active issues in cycles? Projects tied to initiatives? Fix gaps before trusting agent summaries.

4. Delegate a scoped issue. Hand a small, concrete issue to a coding agent end to end; review the structural diff; let the integration close it.

5. Govern access. Set allowlists; scope least privilege (read only where possible; writes only where needed; no destructive tools by default); per agent credentials.

6. Review the audit trail. Use bot actor history and session logs to verify agent actions periodically.

Produce the Artifact.

Drive Linear via MCP, then write the operating model.

Pitfalls.

Pitfall 1: Pointing agents at a messy model. Expecting good AI output from fragmented data, unowned issues, inconsistent labels, projects not tied to initiatives.

Fix: Fix coherence first (Levels 3, 7). Clean model, then agents, not the reverse.

Pitfall 2: Trusting fluent output. Agent summaries always sound authoritative; over a broken model they're confidently wrong and hard to catch.

Fix: Validate the chain the summary depends on; treat coherence as the precondition for trust.

Pitfall 3: Over privileged agents. Granting broad write/delete access because it's convenient.

Fix: Least privilege, read only where possible, writes scoped, destructive tools excluded by default.

Pitfall 4: Shared long lived credentials. One key across agents/environments defeats scoping and revocation.

Fix: Per agent, per environment credentials with central allowlists and revocation.

Pitfall 5: Delegating vague, giant issues. Handing an agent an under scoped issue in a messy context produces unreviewable, wrong work.

Fix: Delegate only small, concrete, well scoped issues (the L02 habit) with clear acceptance.

Pitfall 6: Ignoring the audit trail. Not reviewing what agents did because it "just works."

Fix: Periodically review bot actor history and session logs; the trail exists to be used.

Terms Used.

MCP server (Linear): Official Model Context Protocol server at; OAuth 2.1 + dynamic client registration over Streamable HTTP; lets AI clients find/create/update issues, projects, comments.

Linear Agent: An AI actor working inside Linear, assignable, mentionable, able to run triage automations or take a coding task end to end.

Agent session: One unit of an agent's work, containing observable activities (thoughts, actions, responses, errors) attributed to the initiating user.

Bot actor: The non human entity shown in history when a change was made by an integration, agent, or automation, the agent audit trail.

Code Intelligence: Structural diffs of human and agent code output, reviewable and mergeable inside Linear.

Triage Intelligence / Automations: LLM suggestions/duplicate detection, and instruction based agent actions, on the triage queue.

Model coherence: The property, explicit ownership, consistent labels, real cycles, projects tied to initiatives, that makes the workspace legible enough for agents to reason correctly.

Least privilege / allowlist: Governance controls scoping agent access to only the servers, actions, and teams/projects it needs.

Going Deeper.

To solidify this lesson:
Read Linear's "MCP server" doc for the exact connection/auth steps and current tool list, and the Linear Agent / changelog entries on MCP support and Code Intelligence.
Connect the MCP server to your own client and run the drive a workflow exercise for real.

What you're not ready for yet, or rather, what's next:
This is the top rung of the ladder. From here, depth comes from practice: keep the model coherent as it grows, expand agent responsibilities cautiously, and revisit governance as the tool surface expands.

Closing the loop back to L01: The whole ladder rhymes with where it started. Linear's founding bet was that one coherent, opinionated way of working beats infinite flexibility, and at this rung you see the deepest reason why. Coherence isn't just nicer for humans; it's the substrate that lets agents be useful at all. The clean model you were taught to build for people turns out to be the exact thing that makes the system partly self driving. Everything connects.


Part 15. Debug.

Linear: Debugging at Staff Level.
When the operation stops telling you the truth, automations that silently stopped firing, a roadmap that says "on track" while nothing ships, an agent narrating confusion as fact, this is how a staff engineer localizes the fault and stabilizes before root causing.

"Debugging" in Linear is rarely a stack trace. It's diagnosing when the system you run on top of Linear, the data model, the automations, the cadence, the agent layer, has drifted away from reality, so that the instruments now lie to you. The characteristic failure of a Linear operation is not a crash; it's a slow, quiet divergence between what the tool says is happening and what's actually happening, until one day a stakeholder asks a question and every dashboard gives a confident wrong answer. This playbook is about catching that divergence fast, cutting the search space, and knowing when to stop investigating and stabilize. It assumes you know the concepts and the instrument panel.

How this layer fails.

The failure modes here are specific to an opinionated, model driven, automation heavy tracker. Learn to recognize each by its signature:
Data model drift. The slow one. Label sprawl (forty one off tags where five would do), estimates missing or fictional, issues orphaned from any cycle or project, projects not connected to any initiative, Started issues that stopped moving weeks ago. Nothing breaks; the model just stops corresponding to reality, and every view built on it silently returns confidently wrong slices. This is the root cause under most other symptoms.
Silent automation death. The GitHub/GitLab integration stops advancing issue status, a webhook stops arriving, a triage rule stops routing. Because these are supposed to be invisible, their absence is invisible too. Work quietly reverts to being managed by hand and nobody notices until status is wildly stale.
Cadence dysfunction. Cycles that always roll over the same volume (chronic over commitment mis read as a people problem), status batched into the last day (a burn down that's flat then cliff edges), estimates sandbagged or uniform so the completion graph is smooth and meaningless. The rhythm exists on paper but has stopped producing honest signal.
The "on track" lie. A project update says on track while the estimate weighted progress graph forecasts a date past target, usually because scope crept in silently (issues added without anyone deciding to slip) or because health is being set by optimism instead of by the graph. The most dangerous failure because it's reassuring.
Local first sync surprises. Linear's active DB lives in the browser and syncs in the background. Almost always this is invisible and fast, but a stale tab, a flaky connection, or two people editing the same field can produce a "why did my change revert / why do we see different states" moment that looks like a data bug and is really a sync timing artifact.
Programmatic surface surprises. Scripts hitting the API get bitten by the quiet rules: an issue created without a stateId lands in Backlog (or Triage, if enabled) and someone reads that as a bug; a burst of post create edits floods the activity log because they fell outside the 3 minute creation window; a fetch everything then filter job trips rate limits and half completes.
Agent/MCP amplification. An agent connected over MCP produces a confident summary that's subtly wrong, not because the agent is broken, but because it faithfully summarized a fragmented model. Or an over broad token lets an automation mutate more than intended. The agent didn't fail; it magnified a data model failure you already had.

The triage sequence, the first 15 minutes.

When something looks wrong, resist the urge to open the failing issue and stare. Work outside in, cheapest and broadest first, because the fault is usually upstream of the symptom.
First: is this a reality problem or a representation problem? Ask "is the work actually wrong, or is only Linear's picture of it wrong?" A stuck issue that's genuinely blocked is a different investigation than a done but still shows Started issue (a representation/automation fault). This fork decides everything downstream, don't debug the automation if the work itself is stuck, and don't chase the team if the work shipped and only the tracker lied. It's the fastest, highest leverage cut you make.
Second: check whether an automation silently died. If the picture is stale, the prime suspect is a broken loop, not a hundred humans forgetting to update status simultaneously. Look at whether integration driven state transitions and webhooks are still happening at all, a whole class of issues going stale in the same way at the same time screams "the thing that used to move them stopped," not "everyone got lazy." Correlated staleness is an automation signature.
Third: inspect the data model where the symptom lives. Now go narrow. Are the affected issues properly labeled, estimated, assigned, in a cycle, in a project connected to an initiative? Most "the dashboard is wrong" reports resolve here: the view was correct and the data feeding it was drifted. You're checking whether the model still corresponds to reality in this slice.

The order is reality then automation then data because it moves from the cut that reframes the whole problem (is the work or the picture broken), to the cheap systemic check (did a loop die), to the narrow expensive one (is the data drifted), and each step, if it hits, saves you from the more expensive next one.

Localizing the fault, cutting the search space.

The core question in every Linear investigation is how do I halve the set of things this could be? Your bisection tool is the same one that runs the whole product: the view.
Bisect by build a "should not exist" view. Encode the invariant you think is violated as a filter, Done but no linked PR, urgent and unassigned, In this cycle with no estimate, and read the count. Zero means your hypothesis is wrong; move on. Non zero, and you've isolated the exact set to inspect, and its size tells you whether you're chasing one anomaly or a systemic breakage. This is the fastest cut in the whole toolkit: turn "something's wrong somewhere" into "these 14 issues, specifically."
Bisect representation vs. reality by picking one issue and grounding it. Take a single suspect issue and check its real state (is the PR actually merged? is the work actually blocked?) against Linear's state. One grounded example tells you which side of the reality/representation fork you're on, and generalizes: if this issue's automation didn't fire, the others in its cohort probably didn't either.
Bisect automation by cohort. If issues are going stale, split them by what should have moved them: issues that depend on the git integration vs. issues that depend on a triage rule vs. issues moved by hand. If exactly one cohort is stale and the others are fine, you've localized to that one integration without touching the others.
Bisect timing for programmatic/sync issues by the clock. For "my change reverted" or "the script did something weird," reach for the activity log and when things happened. Sync artifacts and the 3 minute creation window behavior both reveal themselves as timing patterns, two edits within seconds, or a cluster of changes right at creation, that are invisible if you only look at final state.
Bisect scope creep by diffing the project over time. When a forecast slipped, the question is "did we get slower or did the project get bigger?" Look at whether issue count / total estimate in the project grew. Growing scope with steady velocity is a decision problem, not an execution one, and that reframes who you talk to.

The hard bugs.

The nightmares of this domain, the ones that eat days if you approach them naively:
The zombie automation (silent, correlated staleness). An integration or webhook stopped firing and everything downstream quietly reverted to manual, so status rots uniformly. It's a nightmare because nothing errors, success and "the thing never ran" look identical from the issue's point of view. Corner it by watching for the pattern: a cohort going stale in lockstep is an automation death, never a coincidence of human forgetfulness. Confirm by grounding one issue (was the PR actually merged while Linear still says In Review?), then check the automation's own delivery/activity signals rather than the issues.
The confident wrong dashboard (drift heisenbug). A view or an agent summary is subtly wrong and you can't reproduce why because the view logic is correct, the fault is in data that keeps changing under you as people file more sloppy issues. It behaves like a heisenberg bug: every time you look, the specific offending issues are different. Corner it by attacking the invariant instead of the instance: build the should not exist view, watch whether it stays empty over time, and treat any recurring non emptiness as a filing discipline fix (labels, required fields at triage), not a one off cleanup. You're fixing the source of drift, not the symptom.
The scope creep slip (the on track lie). The project reads on track for weeks, then "suddenly" misses, but it was never sudden; scope grew a little at a time and the health signal followed vibes instead of the graph. It's a nightmare because it's reassuring right up until it isn't. Corner it by making the estimate weighted forecast, not human optimism, set the health status, and by diffing project scope over time so silent additions are visible as additions. The bug is social (nobody decided to slip) but the evidence is in the graph.
The sync phantom (local first heisenbug). "My change reverted" or "we see different states", a genuine one off caused by background sync timing or a conflicting concurrent edit, impossible to reproduce because it depended on the exact interleaving. It's a nightmare because you'll burn hours hunting a data corruption bug that isn't there. Corner it by first ruling it in or out cheaply: reload to force a fresh sync, check the activity log for two near simultaneous edits, and only escalate as a real bug if a clean reload still shows the wrong state. Most of the time the log shows the interleaving and the mystery evaporates.
The agent that summarized confusion. An MCP connected agent gives a fluent, wrong answer and everyone assumes the agent is broken. The trap is debugging the agent when the fault is the model it read. Corner it by asking the same question of the raw data yourself: if you can't cleanly answer "what's blocking the launch" from the issues, relations, and ownership, the agent had no chance either. The fix is upstream, encode the missing relations and ownership, not in the prompt.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"The team got lazy about updating status." Almost always a dead automation, not a discipline problem. Humans don't collectively stop updating in a correlated pattern; integrations do. Check the loop before you blame the people.
"The estimates are wrong, that's why the forecast is off." Sometimes. But just as often the estimates are fine and scope silently grew, the forecast moved because the project got bigger, not because the work got slower. Diff the scope before you re estimate everything.
"The agent/MCP integration is buggy." Usually the agent is faithfully reflecting a fragmented data model. A confident wrong summary points at your ownership/label/relation hygiene far more often than at the model or the server.
"There's a data corruption bug, my change disappeared." Usually a local first sync artifact or a concurrent edit, not corruption. A forced reload plus a glance at the activity log resolves the overwhelming majority of these before they deserve a bug report.
"The API is returning the wrong default state." The API did exactly what it's documented to do, no stateId means Backlog, or Triage if the team enabled it. The bug is in the script's assumption, not the API.
"Triage is overflowing because we get too many requests." Often it's not volume, it's an unassigned or broken triage responsibility, so nobody owns the goalie role and a manageable inflow simply never gets cleared. Check ownership before you blame demand.

When to stop debugging.

Root causing is a luxury the situation sometimes doesn't afford. A staff engineer knows when to stop investigating and stabilize, and crucially, how to stabilize without destroying the evidence they'll need to root cause later.

Mitigate first when the operation is actively misleading decisions. If a broken dashboard or a false "on track" is about to drive a real decision, a launch commitment, a staffing call, a customer promise, you stop investigating the why and correct the picture first. Manually set the honest project health, post a plain language update stating "this instrument is currently unreliable, here's the real status," and only then go find the cause. A wrong number that people are acting on is more urgent than the reason it's wrong.

Rollback first on a bad bulk action or migration. Bulk actions and API migrations aren't cleanly transactional. If a bulk relabel or a script did the wrong thing to a large set, your first move is containment, stop the script, quarantine the affected set with a view, and reverse what's cleanly reversible, before you diagnose how it happened. Speed of containment beats completeness of understanding when the blast radius is still growing.

Stabilize a dead automation by going manual, loudly. If an integration died mid cycle, don't let work silently rot while you debug the webhook. Announce that status is being managed by hand for now, update the critical issues manually, then fix the loop. The interim manual state is the mitigation; the fix is the follow up.

How you preserve evidence while stabilizing: don't delete, don't hard overwrite, don't clear the drifted state before you've captured it. Snapshot the offending set into a saved view (it freezes which issues were affected even as you fix them), screenshot or export the misleading graph before you correct the health status, and note the timestamp window from the activity log before edits pile on top of it. The goal is to make the operation trustworthy again now while keeping enough of the wreckage that you can still write the honest post mortem later. Stabilize the present, but never at the cost of being unable to explain the past.

The judgment line: you keep root causing while the cost of being wrong is bounded and the instruments are still honest. You switch to mitigate or rollback the moment either a real decision is riding on a lying instrument, or the blast radius of the fault is still expanding. Understanding is the goal; a stable, honest operation is the constraint, and the constraint wins.

See also.
Tools, the instrument panel these failures show up on.
Concepts ladder, the model whose drift is the root cause under most of these bugs.
L03: teams, workflows, and triage, triage ownership and the goalie role.
L08: integrations, intake, and automation, the automations that fail silently.
L10: agents, MCP, and agent driven product operations, why a fragmented model makes agents lie.


Part 16. Tools.

Linear: Tools.
The staff engineer's instrument panel for running Linear as a system, the views, graphs, APIs, and hooks you read to know what your product operation is actually doing, and the ones you reach for when it isn't doing it.

Linear is not a CLI and it is not a database you query with psql. Its "tools" are the instruments the model exposes for seeing and acting on work: saved views, cycle and project graphs, the triage inbox, the command menu, and, the part that matters most once you stop clicking around, the GraphQL API, the TypeScript SDK, webhooks, and the MCP server. A junior operator treats these as places to file tickets. A staff engineer treats them as an instrument panel: each one answers a specific question about the health of the operation, and knowing which dial to read first is the whole skill. This is the companion to the concepts ladder; read that for what the objects are. This doc is about which instrument tells you what, and how someone senior actually uses it.

The toolbox at a glance.

Core tools, deeply.

Views, the saved filter is your oscilloscope.

What it is. A view is a dynamic set of filters over the shared pool of issues. It is not a folder and nothing lives "in" it; an issue appears the instant it matches and vanishes the instant it stops. That live quality is the entire point.

How a staff engineer actually uses it. The tutorial teaches you to make "My Issues" and move on. The senior move is to build a small set of standing diagnostic views that encode the questions you'll ask over and over, and to scope each one deliberately, personal for your own working set, team scoped for shared dashboards the whole team trusts, workspace scoped sparingly because a bad workspace view becomes everyone's bad habit. The views you keep are the ones that surface anomalies: "started but no update in 5 days," "urgent and unassigned," "in this cycle but no estimate," "blocked and still marked In Progress." You are not building views to see work; you are building them to see work that has gone wrong, because the healthy work takes care of itself.

One power move. Build the "should not exist" view, a filter that returns issues violating an invariant you care about (urgent priority with no assignee, or Started with no cycle). A well designed workspace keeps that view empty. When it isn't empty, you've found drift before it compounds. It's a live assertion over your data model.

Blind spot. A view can only show you what's encoded as structured fields. It cannot see the truth living in a comment thread, the estimate that's technically present but wildly wrong, or the issue that's marked Done but shipped broken. Views reward disciplined labeling and punish sloppy filing by returning confidently wrong slices. Garbage in, confident garbage out.

The command menu, and bulk actions.

What it is. The contextual action palette. Combined with single key shortcuts (C to create) and select all, it's how every mutation happens without a mouse.

How a staff engineer actually uses it. The leverage is in bulk. Because Linear's model is clean, you can select hundreds of issues in a view and relabel, reassign, re status, or move them to a project in one action. When a label taxonomy changes, when a team reorgs, when a mis scoped project needs splitting, you don't edit issues one at a time, you build a view that isolates exactly the set, select all, and act once. The command menu turns a data model change from an afternoon into a minute.

One power move. Pair a precise view with select all as a poor man's migration tool: filter to exactly the affected set, verify the count matches your expectation before acting (the count is your safety check), then bulk mutate. The view is your WHERE clause.

Blind spot. Bulk actions are fast and mostly not cleanly undoable at scale, there's no transaction to roll back a 400 issue relabel. The command menu will happily let you apply a wrong action to a wrong set at full speed. Its blind spot is you: it assumes your view was correct.

Cycle graph, workload and completion.

What it is. The per cycle visualization of estimated workload against actual completion over the cycle's span, plus what rolled over.

How a staff engineer actually uses it. Not as a scoreboard, as a calibration instrument. The shape of the burn down tells you whether the team plans honestly. A cycle that's flat until the last two days and then collapses to Done is a team batching status updates, not a team that surged. Persistent rollover at the same volume every cycle means capacity is set wrong, not that people are lazy. You read the graph to tune the next cycle's commitment, and you read completion percentage as a signal about estimation discipline, never as individual performance.

One power move. Track rollover volume cycle over cycle as your real velocity signal. Stable rollover means you're systematically over committing by that amount, subtract it from next cycle's plan and watch completion percentage climb without anyone working harder.

Blind spot. The graph trusts estimates completely. A team that estimates everything as the same size produces a smooth, meaningless curve. It also can't distinguish "finished" from "marked Done", it counts state transitions, not shipped value.

Project update + health + progress graph.

What it is. The project's progress graph forecasts a completion date from the aggregate of issue estimates; the project update is a written note carrying an explicit health signal, on track, at risk, or off track.

How a staff engineer actually uses it. The progress graph is the honest use of estimates: forecasting a date, not scoring a person. When the forecast date and the target date diverge, that gap is the single most important number about the project, and a staff engineer surfaces it early rather than letting it emerge as a surprise. The health signal is a communication tool, "at risk" written three weeks out with a specific reason and a specific ask is worth more than "off track" written the day of. You use updates to make the meeting unnecessary: state the health, name what changed, name the decision you need.

One power move. Let the progress graph's forecast set the health status, not your optimism. If the graph says the estimate weighted forecast blows past target, the status is at risk even if it "feels" fine, and you say so with the graph as evidence, which turns a subjective argument into a data one.

Blind spot. The forecast is only as good as the estimates feeding it and assumes scope is fixed. Silent scope creep, new issues added to the project, moves the forecast without anyone deciding to slip the date. The graph shows the what, never the why; it can't tell you the team is blocked on one external dependency.

The GraphQL API and TypeScript SDK.

What it is. The public GraphQL API is the same API Linear's own clients use, the entry point is the viewer query, most objects are team scoped, and the mutations you reach for most are issueCreate and issueUpdate (setting status via stateId). The TypeScript SDK is the typed, recommended wrapper over it.

How a staff engineer actually uses it. For the two things the UI can't do: truth across the whole workspace, and action on a schedule or in bulk with logic. Reports the UI won't render, migrations too large or too conditional for select all, nightly hygiene scripts, cross workspace rollups, these live in the API. The senior discipline is to filter and paginate server side (order by recently updated, page through) and never fetch everything then filter in code, and never poll per issue; you'll hit rate limits and you'll be slow. Know the quiet rules: an issue created without a stateId defaults to the team's first Backlog state (or Triage if the team has triage enabled), and property changes in roughly the first three minutes after creation are folded into "creation" and won't clutter the activity log, which matters when you script multi step setup and don't want a wall of noise.

One power move. Do multi field programmatic setup inside that first few minutes creation window so a scripted issue reads in the activity log as if it were born complete, instead of as a machine gun of edits. It's the difference between automation that looks intentional and automation that looks like a bot flailing.

Blind spot. The API sees the model, not the meaning, and it will faithfully let you create structurally valid nonsense at machine speed, a thousand issues with no estimates, orphaned from any cycle. It won't warn you your labels are inconsistent. It has no opinion; the opinion was in the UI defaults you just bypassed.

Webhooks.

What it is. Instead of polling, you register an endpoint and Linear POSTs to it on create/update events, signing each request with HMAC SHA256 in the header. Managing webhooks requires admin permissions.

How a staff engineer actually uses it. As the nervous system for closing loops to the outside world, a merged PR flipping an issue to Done should push a signal onward (notify the customer who reported it), not wait for something to poll and notice. The non negotiable senior habit: verify the signature with a timing safe comparison on every request, treat the endpoint as internet facing and hostile, and make the handler idempotent because you will receive the same event more than once and you must never double act on it.

One power move. Make the receiver idempotent by keying on the event's identity so a duplicate delivery is a no op, then redelivery becomes a feature (you can safely replay) instead of a bug (you double notify the customer).

Blind spot. A webhook tells you an event happened; it is not a reliable ordered log of all events. Deliveries can retry, arrive out of order, or drop. If you need guaranteed complete state, webhooks trigger a reconcile against the API, they don't replace it. Treat them as "something changed, go look," not as the source of truth.

The MCP server.

What it is. The official server at, centrally hosted and authenticated with OAuth 2.1 and dynamic client registration over Streamable HTTP, connectable natively from Claude, Cursor, and similar clients. Its tools find, create, and update issues, projects, and comments.

How a staff engineer actually uses it. As the interface that lets an agent operate the workspace conversationally, and therefore as the thing you govern. The senior framing is that the MCP surface is only as safe as the scopes and allowlists behind it, so you connect it with least privilege and you keep the data model clean enough that an agent's reads are trustworthy. The value isn't "the agent can file tickets"; it's that a coherent model makes the agent's reasoning over that model reliable.

One power move. Treat "is my workspace legible to an agent through MCP?" as a design test of the model itself: if an agent connected through MCP can't correctly answer "what's blocking the launch," the fix is rarely the agent, it's the missing relations, ownership, and estimates in your data.

Blind spot. MCP inherits every weakness of your data model and amplifies it. As the concepts guide puts it, if your execution data is fragmented, AI summaries will summarize confusion, confidently. The server can't see the truth you never encoded, and it will narrate the gaps as if they were facts.

Choosing under pressure.

"Is this project going to land on time?" becomes Project progress graph first (the estimate weighted forecast versus target is the number), then the project update history to see when health last shifted and why. Don't start by reading issues; start by reading the forecast, then drill only if the gap is real.

"Why is work piling up / where's the bottleneck?" becomes A view first, filter to Started issues sorted by time in state; the ones stuck longest are your bottleneck. Then the cycle graph to see if it's a one cycle blip or a chronic capacity mismatch. Reach for relations to confirm whether "stuck" is actually "blocked."

"Something outside Linear needs to react to work changing." becomes Webhook if it's event driven and real time (a merge should notify support). API/SDK on a schedule if it's a periodic rollup or a report. Don't poll the API to fake a webhook, and don't webhook then trust the payload as complete state, webhook triggers a reconcile.

"An agent should take this over." becomes MCP server, but only after you've checked the slice of model it'll touch is clean, ownership, labels, estimates present. The order is inspect the data, then connect the agent, never the reverse.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. You wire these before you need them:
Standing "invariant violation" views, built early and kept empty. Urgent and unassigned, Started with no update, In this cycle with no estimate, blocked but still In Progress. These are your smoke detectors. Building them the day of a fire is too late, you want them already green so the day they go red you notice.
A disciplined label taxonomy, agreed before the team scales. Every diagnostic view, every bulk action, and every agent read depends on labels meaning something consistent. Labels are cheap to establish early and brutally expensive to retrofit across thousands of issues. Decide type/area conventions up front and enforce them in triage.
Triage responsibility assigned, with a real rotation. A "goalie" (optionally driven by a PagerDuty/Opsgenie/Incident.io schedule) means intake never silently rots. Set it before the backlog fills with unvetted tickets, not after.
Signature verification and idempotency baked into your webhook receiver from the first line. Not "we'll add auth later." The receiver is internet facing; it verifies with a timing safe compare and dedupes on event identity from day one, or it doesn't ship.
Least privilege scopes and allowlists for any API token or agent, provisioned before the automation runs. A scoped token you set up calmly is governance; a broad token you scramble to rotate mid incident is a breach. Decide what each automation is allowed to touch before you give it the keys.
Project updates as a standing weekly cadence, not a crisis behavior. A health signal that only appears when things are on fire is useless for prediction. The rhythm of honest weekly updates is what makes "at risk" mean something when you finally write it.

The pattern under all of these: the instruments that save you are the ones already running when the trouble starts. Configure the panel while things are calm, so that when a dial swings you're reading it, not installing it.

See also.
Debugging at staff level, what to do when these instruments show you something is wrong.
Concepts ladder, the objects these tools act on, rung by rung.
L06: views, filters, labels, and relations, the deep lesson on the view engine.
L09: the GraphQL API, SDK, and webhooks, the programmable layer in full.
L10: agents, MCP, and agent driven product operations, governing the MCP surface.


Part 17. Dictionary.

Linear, Product & Issue Management, Dictionary.

Alphabetically sorted glossary of Linear's terms of art. Each entry is a plain language definition of 1, 3 sentences with a brief example where it clarifies the concept. Plan gating and exact figures (prices, active issue caps, rate limits) change with releases, check linear.app/docs and linear.app/pricing for current values.

A.

Agent (Linear Agent)
An AI actor that works inside Linear alongside people, it can be assigned issues, mentioned in Slack/Teams to create context aware issues, run instruction based triage automations, or take a coding task end to end. Agent actions appear in the activity log as a bot actor.

Agent session
A unit of an agent's work in Linear, containing the observable activities (thoughts, tool calls, responses, prompts, errors) performed during one task. Sessions are how agent behavior is surfaced and reviewed.

Archive
A per team store of issues no longer kept in the active backlog. Archive rules can be defined in team settings; deleted projects sit in a "recently deleted" area for 30 days before permanent deletion.

Asks (Linear Asks)
An intake feature that turns Slack messages, emails, and web forms into routed Linear issues, standardized with templates and required fields. Used for internal requests like bug reports, IT tickets, and feature ideas.

Assignee
The single person responsible for an issue. Optional, like most issue properties.

B.

Backlog
A workflow state category for issues that are accepted but not yet scheduled. Each team has its own backlog and can add multiple backlog statuses; by default the first backlog status is where new issues land (unless Triage is on).

Bot actor
The non human entity shown in activity feeds when a change was made by an integration, an AI agent, or an automation rather than a person.

C.

Command menu
The searchable action palette opened with. It surfaces actions contextually based on your current view or selection and is central to Linear's keyboard first design.

Customer Request
A piece of customer feedback linked to a Linear issue or project, carrying the customer's exact words, company/account context, and a record of the original conversation. Lets product teams weigh real demand behind work.

Cycle
Linear's version of a sprint: an automated, repeating planning period (set a start date and duration; it recurs every N weeks). Cycles do not end in a release, and incomplete issues roll over automatically to the next one.

D.

Due date
An optional target date on an issue. Some intake flows apply automatic deadlines to communicate urgency.

Duplicate
A fixed workflow state applied automatically when you mark an issue as a duplicate of another; the duplicate is moved to a Canceled type status and its attachments/customer requests merge into the canonical issue. Triggerable with MM.

E.

Estimate
An optional numeric sizing on an issue. Its honest use is forecasting: the project graph aggregates estimates to predict a completion date, not to score individual performance.

G.

GraphQL API
Linear's public API, the same one Linear's own clients use, for querying and mutating every entity. Mutations are observed in real time by all connected clients. Explorable via Apollo Studio; wrapped by the TypeScript SDK.

I.

Identifier
An issue's short handle, built from the team key plus a number, e.g. Usable directly in API mutations in place of the UUID.

Initiative
A high level company goal that organizes the projects contributing to it, expressing why the work matters and how efforts connect. Can nest into sub initiatives; presented in a workspace level initiatives view for leadership.

Insights
Linear's built in analytics/reporting: aggregate, segment, and visualize workspace data, and build custom dashboards to monitor metrics like cycle completion and bottlenecks.

Issue
The atomic unit of work in Linear. Belongs to exactly one team, requires only a title and status, and optionally carries priority, estimate, labels, assignee, due date, relations, and sub issues.

K.

Keyboard first
The design principle that nearly every action is reachable by keyboard, C to create, for the command menu, G then a key to navigate, to build muscle memory and speed.

L.

Label
An optional tag on issues, used to build a consistent taxonomy (by type, area, etc.) that filtering and views depend on. Over proliferation of one off labels undermines their value.

Local first
Linear's architecture choice of keeping the active issue database in the browser and syncing to the cloud in the background, yielding sub 50ms responsiveness for most actions.

M.

MCP server (Linear)
The official Model Context Protocol server at, a centrally hosted, authenticated remote server using OAuth 2.1 with dynamic client registration over Streamable HTTP, that lets AI clients find, create, and update issues, projects, and comments.

Milestone
A marker of a meaningful stage of completion inside a project. Issues are assigned to milestones so you can filter by them and see how close a stage is to done.

My Issues
A built in curated set of views showing issues assigned to you (most relevant first), issues you created, and issues you're subscribed to.

P.

Priority
An optional issue property on a fixed scale: 0 = none, 1 = urgent, 2 = high, 3 = medium, 4 = low. In the API, unprioritized issues sort last.

Project
A unit of work with a clear, time bound outcome (e.g. a feature launch), comprising issues and optional documents, with its own page, progress graph, health updates, and a named lead. An issue belongs to at most one project; projects can span teams.

Project status
The lifecycle stage of a project (distinct from issue workflow states), grouped by type: backlog, planned, started, paused, completed, canceled. Names and colors are customizable per workspace.

Project update
A posted status on a project capturing its health (on track / at risk / off track) plus a written note, used to keep stakeholders aligned asynchronously.

R.

Relation
A typed link between issues, blocked/blocking, related, or duplicate, used to model dependencies and connections.

Roadmap
A time oriented view of projects and initiatives that connects strategy to timelines; leadership uses it to spot dependencies and forecast completion from historical data.

Rollover
The automatic movement of incomplete issues from a finished cycle into the next one, so unfinished work is never lost or manually re planned.

S.

SDK (TypeScript)
Linear's official client library exposing the GraphQL schema with full typing; the recommended way to read and mutate data programmatically.

SLA (issue SLA)
A time bound service level commitment on issues (e.g. respond/resolve within X), used to enforce urgency on intake. Available on higher plans.

Sub issue
A child issue used to decompose a larger task into finishable pieces; also the workaround for associating work with more than one project.

Sub team
A team nested under a parent team that can inherit settings such as workflow, cycles, or labels, keeping related groups aligned while working independently.

Status (workflow state)
The stage an issue is in. Statuses are ordered per team and grouped into categories: Triage, Backlog, Unstarted, Started, Completed, Canceled (plus the automatic Duplicate). Required on every issue.

T.

Team
The real unit of configuration: a group that owns its issues, workflow states, cycles, labels, and archive. Teams can nest as parent/sub teams. Issues always belong to exactly one team.

Triage
An optional per team review inbox where incoming issues (from integrations, from other teams, or filed into triage) wait to be reviewed, labeled, prioritized, and routed before entering the backlog. Navigate with G then T.

Triage Automations
Instruction based actions carried out by Linear Agent on issues in the triage queue (e.g. translate, attach relevant docs, add context). Higher plan feature.

Triage Intelligence
LLM analysis of each new triage issue against existing ones to suggest assignee/label/team and surface likely duplicates or related issues. Higher plan feature.

Triage responsibility
A rotating ownership schedule for monitoring incoming triage issues (the "goalie"), optionally driven by a PagerDuty/Opsgenie/Incident.io schedule.

Triage rules
Condition based routing that automatically directs incoming issues to the right team or assignee.

V.

View
A saved set of filters over issues. Views are dynamic, issues appear when they match and leave when they don't, and can be scoped to you, a team, or the whole workspace.

W.

Webhook
An HTTP(S) push notification Linear sends when data is created or updated, signed with HMAC SHA256 in the header (verify with a timing safe comparison). Admin permissions required; the preferred alternative to polling.

Workflow
The ordered set of statuses an issue moves through, defined per team. Best kept to 5, 7 states with clear entry/exit criteria.

Workspace
The company level container for all teams, issues, and settings, with its own URL. Called "Organization" in the API. A user can belong to multiple workspaces.
