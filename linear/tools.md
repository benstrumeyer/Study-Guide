---
title: "Linear — Product & Issue Management: Tools"
tags: [linear, project-management, issue-tracking, tools, views, graphql, mcp, webhooks, study-guide]
---

# Linear: Tools

> The staff engineer's instrument panel for running Linear as a system — the views, graphs, APIs, and hooks you read to know what your product operation is actually doing, and the ones you reach for when it isn't doing it.

Linear is not a CLI and it is not a database you query with `psql`. Its "tools" are the instruments the model exposes for *seeing* and *acting on* work: saved views, cycle and project graphs, the triage inbox, the command menu, and — the part that matters most once you stop clicking around — the GraphQL API, the TypeScript SDK, webhooks, and the MCP server. A junior operator treats these as places to file tickets. A staff engineer treats them as an instrument panel: each one answers a specific question about the health of the operation, and knowing which dial to read first is the whole skill. This is the companion to [the concepts ladder](./concepts.md); read that for *what* the objects are. This doc is about *which instrument tells you what*, and how someone senior actually uses it.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Views (saved filters)** | "What is the live state of *this* slice of work, right now?" | Any time you need a dynamic, always-current answer instead of a snapshot — standing dashboards, "my team's urgent unstarted bugs," triage triage. |
| **The command menu (`Cmd/Ctrl-K`)** | "How do I do X to this issue/these issues without hunting through UI?" | Every action. It is the keyboard-first spine; if you're mousing, you're slow. |
| **Cycle graph (workload + completion)** | "Did we over-commit, and is the team actually converging on Done?" | Mid-cycle health checks and end-of-cycle retros; capacity planning for the next one. |
| **Project update + health + progress graph** | "Will this deliverable land on its target date, and what do stakeholders need to know?" | Weekly async status; any time the honest answer to 'are we on track' is non-obvious. |
| **Triage inbox** | "What just arrived that hasn't been vetted, and where should it go?" | Continuously, by whoever holds triage responsibility; the front door of the operation. |
| **Initiatives / roadmap view** | "Do the things we're building actually ladder up to the goals we said mattered?" | Leadership reviews; when execution feels busy but directionless. |
| **GraphQL API / TypeScript SDK** | "What is true across the *whole* workspace, and can I change it in bulk or on a schedule?" | Reporting the UI won't give you, migrations, scripted automation, anything programmatic. |
| **Webhooks** | "Something changed — what do I do *in response*, in real time?" | Closing loops to external systems without polling; event-driven automation. |
| **MCP server** | "Can an agent (or I, through an agent) drive Linear conversationally and safely?" | Agent-operated workflows; letting Claude/Cursor create, move, and comment on real work. |

---

## Core tools, deeply

### Views — the saved filter is your oscilloscope

**What it is.** A view is a *dynamic* set of filters over the shared pool of issues. It is not a folder and nothing lives "in" it; an issue appears the instant it matches and vanishes the instant it stops. That live quality is the entire point.

**How a staff engineer actually uses it.** The tutorial teaches you to make "My Issues" and move on. The senior move is to build a small set of *standing diagnostic views* that encode the questions you'll ask over and over, and to scope each one deliberately — personal for your own working set, team-scoped for shared dashboards the whole team trusts, workspace-scoped sparingly because a bad workspace view becomes everyone's bad habit. The views you keep are the ones that surface *anomalies*: "started but no update in 5 days," "urgent and unassigned," "in this cycle but no estimate," "blocked and still marked In Progress." You are not building views to see work; you are building them to see work that has gone *wrong*, because the healthy work takes care of itself.

**One power move.** Build the "should not exist" view — a filter that returns issues violating an invariant you care about (urgent priority with no assignee, or Started with no cycle). A well-designed workspace keeps that view *empty*. When it isn't empty, you've found drift before it compounds. It's a live assertion over your data model.

**Blind spot.** A view can only show you what's *encoded as structured fields*. It cannot see the truth living in a comment thread, the estimate that's technically present but wildly wrong, or the issue that's marked Done but shipped broken. Views reward disciplined labeling and punish sloppy filing by returning confidently-wrong slices. Garbage in, confident garbage out.

### The command menu (`Cmd/Ctrl-K`) — and bulk actions

**What it is.** The contextual action palette. Combined with single-key shortcuts (`C` to create) and select-all (`Cmd/Ctrl-A`), it's how every mutation happens without a mouse.

**How a staff engineer actually uses it.** The leverage is in *bulk*. Because Linear's model is clean, you can select hundreds of issues in a view and relabel, reassign, re-status, or move them to a project in one action. When a label taxonomy changes, when a team reorgs, when a mis-scoped project needs splitting — you don't edit issues one at a time, you build a view that isolates exactly the set, select all, and act once. The command menu turns a data-model change from an afternoon into a minute.

**One power move.** Pair a precise view with select-all as a poor-man's migration tool: filter to exactly the affected set, verify the count matches your expectation *before* acting (the count is your safety check), then bulk-mutate. The view *is* your `WHERE` clause.

**Blind spot.** Bulk actions are fast and mostly not cleanly undoable at scale — there's no transaction to roll back a 400-issue relabel. The command menu will happily let you apply a wrong action to a wrong set at full speed. Its blind spot is *you*: it assumes your view was correct.

### Cycle graph — workload and completion

**What it is.** The per-cycle visualization of estimated workload against actual completion over the cycle's span, plus what rolled over.

**How a staff engineer actually uses it.** Not as a scoreboard — as a *calibration instrument*. The shape of the burn-down tells you whether the team plans honestly. A cycle that's flat until the last two days and then collapses to Done is a team batching status updates, not a team that surged. Persistent rollover at the same volume every cycle means capacity is set wrong, not that people are lazy. You read the graph to tune the *next* cycle's commitment, and you read completion percentage as a signal about estimation discipline, never as individual performance.

**One power move.** Track rollover *volume* cycle-over-cycle as your real velocity signal. Stable rollover means you're systematically over-committing by that amount — subtract it from next cycle's plan and watch completion percentage climb without anyone working harder.

**Blind spot.** The graph trusts estimates completely. A team that estimates everything as the same size produces a smooth, meaningless curve. It also can't distinguish "finished" from "marked Done" — it counts state transitions, not shipped value.

### Project update + health + progress graph

**What it is.** The project's progress graph forecasts a completion date from the aggregate of issue estimates; the project update is a written note carrying an explicit health signal — on-track, at-risk, or off-track.

**How a staff engineer actually uses it.** The progress graph is the *honest* use of estimates: forecasting a date, not scoring a person. When the forecast date and the target date diverge, that gap is the single most important number about the project, and a staff engineer surfaces it early rather than letting it emerge as a surprise. The health signal is a communication tool — "at-risk" written three weeks out with a specific reason and a specific ask is worth more than "off-track" written the day of. You use updates to make the meeting unnecessary: state the health, name what changed, name the decision you need.

**One power move.** Let the progress graph's forecast *set* the health status, not your optimism. If the graph says the estimate-weighted forecast blows past target, the status is at-risk even if it "feels" fine — and you say so with the graph as evidence, which turns a subjective argument into a data one.

**Blind spot.** The forecast is only as good as the estimates feeding it *and* assumes scope is fixed. Silent scope creep — new issues added to the project — moves the forecast without anyone deciding to slip the date. The graph shows the *what*, never the *why*; it can't tell you the team is blocked on one external dependency.

### The GraphQL API and TypeScript SDK

**What it is.** The public GraphQL API is the *same* API Linear's own clients use — the entry point is the `viewer` query, most objects are team-scoped, and the mutations you reach for most are `issueCreate` and `issueUpdate` (setting status via `stateId`). The TypeScript SDK is the typed, recommended wrapper over it.

**How a staff engineer actually uses it.** For the two things the UI can't do: *truth across the whole workspace*, and *action on a schedule or in bulk with logic*. Reports the UI won't render, migrations too large or too conditional for select-all, nightly hygiene scripts, cross-workspace rollups — these live in the API. The senior discipline is to **filter and paginate server-side** (order by recently-updated, page through) and never fetch-everything-then-filter-in-code, and never poll per-issue; you'll hit rate limits and you'll be slow. Know the quiet rules: an issue created without a `stateId` defaults to the team's first Backlog state (or Triage if the team has triage enabled), and property changes in roughly the first three minutes after creation are folded into "creation" and won't clutter the activity log — which matters when you script multi-step setup and don't want a wall of noise.

**One power move.** Do multi-field programmatic setup *inside* that first-few-minutes creation window so a scripted issue reads in the activity log as if it were born complete, instead of as a machine-gun of edits. It's the difference between automation that looks intentional and automation that looks like a bot flailing.

**Blind spot.** The API sees the model, not the meaning, and it will faithfully let you create structurally-valid nonsense at machine speed — a thousand issues with no estimates, orphaned from any cycle. It won't warn you your labels are inconsistent. It has no opinion; the opinion was in the UI defaults you just bypassed.

### Webhooks

**What it is.** Instead of polling, you register an endpoint and Linear POSTs to it on create/update events, signing each request with HMAC-SHA256 in the `Linear-Signature` header. Managing webhooks requires admin permissions.

**How a staff engineer actually uses it.** As the nervous system for closing loops to the outside world — a merged PR flipping an issue to Done should *push* a signal onward (notify the customer who reported it), not wait for something to poll and notice. The non-negotiable senior habit: **verify the signature with a timing-safe comparison** on every request, treat the endpoint as internet-facing and hostile, and make the handler idempotent because you *will* receive the same event more than once and you must never double-act on it.

**One power move.** Make the receiver idempotent by keying on the event's identity so a duplicate delivery is a no-op — then redelivery becomes a feature (you can safely replay) instead of a bug (you double-notify the customer).

**Blind spot.** A webhook tells you *an* event happened; it is not a reliable ordered log of *all* events. Deliveries can retry, arrive out of order, or drop. If you need guaranteed-complete state, webhooks trigger a *reconcile against the API* — they don't replace it. Treat them as "something changed, go look," not as the source of truth.

### The MCP server

**What it is.** The official server at `https://mcp.linear.app/mcp` — centrally hosted and authenticated with OAuth 2.1 and dynamic client registration over Streamable HTTP — connectable natively from Claude, Cursor, and similar clients. Its tools find, create, and update issues, projects, and comments.

**How a staff engineer actually uses it.** As the interface that lets an agent operate the workspace conversationally — and therefore as the thing you *govern*. The senior framing is that the MCP surface is only as safe as the scopes and allowlists behind it, so you connect it with least privilege and you keep the data model clean enough that an agent's reads are trustworthy. The value isn't "the agent can file tickets"; it's that a coherent model makes the agent's *reasoning* over that model reliable.

**One power move.** Treat "is my workspace legible to an agent through MCP?" as a design test of the model itself: if an agent connected through MCP can't correctly answer "what's blocking the launch," the fix is rarely the agent — it's the missing relations, ownership, and estimates in your data.

**Blind spot.** MCP inherits every weakness of your data model and amplifies it. As the concepts guide puts it, if your execution data is fragmented, AI summaries will summarize confusion — confidently. The server can't see the truth you never encoded, and it will narrate the gaps as if they were facts.

---

## Choosing under pressure

**"Is this project going to land on time?"** → Project **progress graph** first (the estimate-weighted forecast versus target is the number), then the **project update** history to see when health last shifted and why. Don't start by reading issues; start by reading the forecast, then drill only if the gap is real.

**"Why is work piling up / where's the bottleneck?"** → A **view** first — filter to Started issues sorted by time-in-state; the ones stuck longest are your bottleneck. Then the **cycle graph** to see if it's a one-cycle blip or a chronic capacity mismatch. Reach for relations to confirm whether "stuck" is actually "blocked."

**"Something outside Linear needs to react to work changing."** → **Webhook** if it's event-driven and real-time (a merge should notify support). **API/SDK on a schedule** if it's a periodic rollup or a report. Don't poll the API to fake a webhook, and don't webhook-then-trust the payload as complete state — webhook *triggers* a reconcile.

**"An agent should take this over."** → **MCP server**, but only after you've checked the slice of model it'll touch is clean — ownership, labels, estimates present. The order is *inspect the data, then connect the agent*, never the reverse.

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. You wire these *before* you need them:

- **Standing "invariant-violation" views, built early and kept empty.** Urgent-and-unassigned, Started-with-no-update, In-this-cycle-with-no-estimate, blocked-but-still-In-Progress. These are your smoke detectors. Building them the day of a fire is too late — you want them already green so the day they go red you *notice*.
- **A disciplined label taxonomy, agreed before the team scales.** Every diagnostic view, every bulk action, and every agent read depends on labels meaning something consistent. Labels are cheap to establish early and brutally expensive to retrofit across thousands of issues. Decide type/area conventions up front and enforce them in triage.
- **Triage responsibility assigned, with a real rotation.** A "goalie" (optionally driven by a PagerDuty/Opsgenie/Incident.io schedule) means intake never silently rots. Set it before the backlog fills with unvetted tickets, not after.
- **Signature verification and idempotency baked into your webhook receiver from the first line.** Not "we'll add auth later." The receiver is internet-facing; it verifies `Linear-Signature` with a timing-safe compare and dedupes on event identity from day one, or it doesn't ship.
- **Least-privilege scopes and allowlists for any API token or agent, provisioned before the automation runs.** A scoped token you set up calmly is governance; a broad token you scramble to rotate mid-incident is a breach. Decide what each automation is allowed to touch before you give it the keys.
- **Project updates as a standing weekly cadence, not a crisis behavior.** A health signal that only appears when things are on fire is useless for prediction. The rhythm of honest weekly updates is what makes "at-risk" mean something when you finally write it.

The pattern under all of these: the instruments that save you are the ones already running when the trouble starts. Configure the panel while things are calm, so that when a dial swings you're *reading* it, not *installing* it.

---

## See also

- [Debugging at staff level](./debug.md) — what to do when these instruments show you something is wrong.
- [Concepts ladder](./concepts.md) — the objects these tools act on, rung by rung.
- [L06: views, filters, labels, and relations](./lessons/L06-views-filters-labels-and-relations.md) — the deep lesson on the view engine.
- [L09: the GraphQL API, SDK, and webhooks](./lessons/L09-graphql-api-sdk-and-webhooks.md) — the programmable layer in full.
- [L10: agents, MCP, and agent-driven product operations](./lessons/L10-agents-mcp-and-agent-driven-product-operations.md) — governing the MCP surface.
