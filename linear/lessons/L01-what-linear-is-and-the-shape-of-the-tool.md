---
title: "L01 — What Linear Is and the Shape of the Tool"
tier: Beginner
lesson_handle: "Write a one-paragraph explanation of why Linear is opinionated rather than configurable, name the workspace → team → issue hierarchy, describe local-first and keyboard-first in your own words, and list two kinds of team for which Linear would be the wrong choice and why."
tags: [linear, project-management, beginner, opinionated-software, local-first, workspace]
series: linear-product-issue-management
rung: 1
---

# What Linear Is and the Shape of the Tool

> **The map before the territory**: before you file a single issue, understand the bet Linear is making — one good way of working, encoded as defaults, over infinite configurability.

**Tier:** Beginner · **Lesson handle:** Write a one-paragraph explanation of why Linear is opinionated rather than configurable, name the workspace → team → issue hierarchy, describe local-first and keyboard-first in your own words, and list two kinds of team for which Linear would be the wrong choice and why.

---

## Intuition

Imagine two woodworking shops. The first hands you an empty room and a budget: buy whatever tools you want, arrange them however you like, invent your own way of working. Freeing, at first. But hire ten more people and now there are ten opinions about where the chisels go and what "done" means, and half your day is spent negotiating process instead of building. The second shop has a bench already laid out by someone who has built ten thousand chairs. The tools are where a chair-builder's hands expect them. You lose the freedom to reinvent the layout — and in exchange you start building good chairs on day one, and so does everyone you hire.

Most project-management tools are the first shop. Jira, in particular, is a nearly infinite canvas: custom fields, custom workflows, custom everything. That flexibility is genuinely necessary for some organizations, and it is also how teams end up with unmanaged process debt — boards nobody understands, workflows that ossified around a person who left two years ago.

Linear is the second shop. Its founders came from Airbnb, Coinbase, and Uber and watched flexible tools decay into chaos as teams scaled, so they built a tool with a firm opinion: *there should be one really good way to do things.* When Linear won't let you do something the way your old tool did, that is almost always deliberate. The correct instinct — and this is the single most useful thing to internalize about the whole product — is to adopt the default rather than fight it.

---

## What's Actually Happening

### The container hierarchy: workspace → team → issue

Linear nests everything inside three containers, and holding this map means you are never lost.

A **workspace** is the company-level root. It has its own URL in the form `linear.app/yourcompany`, and it holds every team, issue, project, and setting. When you log into Linear you are logging into a specific workspace, and one person can belong to several (switching between them from the top-left dropdown). In the GraphQL API the workspace is confusingly called an *Organization* — worth knowing so the API docs don't trip you up later.

Inside the workspace live **teams**. A team is the real unit of organization and configuration — it owns its own issues, its own workflow states, its own cycles, its own labels, and its own archive. Two teams in one workspace can work completely differently. (Teams get their own full lesson at L03; for now, just hold that they sit between the workspace and the issues.)

Inside teams live **issues** — the atomic unit of work, the thing you'll spend most of your time creating and moving. Everything else in Linear that you'll learn (cycles, projects, initiatives, views, labels) exists for exactly one of two reasons: to *group* issues, or to *program* them. If you keep that sentence in your head — *workspace holds teams, teams hold issues, everything else groups or acts on issues* — the entire product organizes itself around you.

### Local-first: why it feels instant

Most web apps ask a server for everything. You click, a request flies to a datacenter, a response flies back, the UI updates — hundreds of milliseconds to low seconds, every action. Linear is built **local-first**: your active issue database lives in the browser, and changes sync to the cloud in the background. The result is that the overwhelming majority of actions resolve in tens of milliseconds — often cited around sub-50ms — versus the ~800ms to 3s a large Jira workspace can take.

That sounds like a minor nicety until you count. An engineer touches their issue tracker fifty-plus times a day. At that frequency, the difference between "instant" and "perceptible lag" is the difference between a tool you reach for without thinking and one you avoid until you have to. Speed here is not cosmetic; it changes your *relationship* to the tool, and that changed relationship is a real part of why Linear-native teams keep their trackers accurate.

### Keyboard-first: the command menu and shortcuts

Linear is designed so that nearly every action has a keyboard path. The two you'll learn first: `C` creates an issue from almost anywhere, and `Cmd/Ctrl-K` opens the **command menu** — a searchable palette that surfaces every relevant action based on your current view or selection. Navigation uses `G` then a letter (for example `G` then `T` jumps to Triage). Assigning, labeling, changing status, moving to a cycle — all have shortcuts.

The payoff is that experienced users triage and plan at a speed that looks unreal to someone dragging cards with a mouse: zip down a queue, assign, label, prioritize, move to a cycle, without hands leaving the keyboard. You do not have to learn all of this at once, but knowing that the shortcuts *exist* — and that `Cmd/Ctrl-K` will always show you what's possible right now — is what turns Linear from "a nicer Jira" into a genuinely faster way to work.

### Where Linear fits (and where it doesn't)

Against Jira, Linear is the opposite trade. Jira exists because some organizations genuinely need deep configurability: custom fields, approval chains, compliance and regulatory audit trails, per-team divergent processes. Linear refuses most of that on purpose, buying speed, clarity, and a curated workflow with the money it saves on flexibility.

That makes Linear an excellent fit for engineering-led product teams of roughly 5–100 people who value momentum and are willing to adopt an opinion. It's a *poor* fit for: marketing, sales, HR, and operations teams (its vocabulary — issues, cycles, triage — and its backlog→active→done shape are engineering-shaped; cross-functional tools like Asana or Monday suit those better); heavily regulated enterprises that need custom fields, approval workflows, and audit trails; and, at the other extreme, solo developers, who get more from GitHub Issues since Linear's value scales with team coordination. Knowing where Linear is the *wrong* tool is part of understanding what it is.

### The pricing shape (at a high level)

Pricing is per-seat, with an unusually generous free tier that caps on *active issues* rather than on people — you can have unlimited members before paying. Paid tiers add unlimited issues, guests, advanced features, SSO/SCIM, and analytics. The specific prices, the active-issue cap, and exactly which features are gated to Business or Enterprise all change over time, so treat any number you remember as needing verification against the current pricing page rather than a fact to memorize.

---

## The Workflow (Copy This)

A sequence of decisions for orienting yourself in a Linear workspace (not a click tutorial — that begins at L02):

**1. Locate yourself in the hierarchy.** Which workspace am I in (check the URL/top-left)? Which team's issues am I looking at? Every question of "where does this go?" starts here.

**2. Resist the urge to configure.** Before changing any default — a workflow, a field, a setting — ask whether the default is actually blocking you or just unfamiliar. Nine times out of ten, adopt the default and move on.

**3. Learn the two keys that unlock everything.** `C` to create, `Cmd/Ctrl-K` to see what's possible. You will discover the rest of the shortcuts by watching the command menu show them to you.

**4. Sanity-check fit.** If you're evaluating Linear for a team, ask honestly whether it's engineering-shaped work. If it's marketing/ops/cross-functional-everything, note that now — Linear will fight you, and that's a signal, not a bug.

**5. Read one real team's setup before changing yours.** Open an existing team and look at its workflow states and labels. Absorb the shape of a working setup before you invent your own.

---

## Produce the Artifact

Write a short orientation note for your own context. Aim for 200–350 words.

```
# My Linear Orientation

## Why opinionated, not configurable
Linear bets that [one good default way] beats [infinite configurability] because
[flexible tools create chaos as teams scale — restate in your own words]. The
practical consequence for me: when it won't let me do X the old way, my default
response is [adopt the default / find the opinionated path], not [rebuild my old
process].

## The hierarchy in my workspace
- Workspace: [name / URL]
- Teams I care about: [team A], [team B] — because [reason each exists]
- Issues live inside: [which team(s)]

## The two feel-defining bets
- Local-first means: [my own words] — why it matters to me: [I touch the tracker N
  times/day, so instant vs. laggy = ...]
- Keyboard-first means: [my own words] — the two keys I'll start with: C and Cmd/Ctrl-K

## Fit check
Linear is a good fit here because: [engineering-led, values momentum, ...].
It would be the WRONG tool for: [team type 1] because [reason], and [team type 2]
because [reason].
```

---

## Pitfalls

**Pitfall 1: Trying to make Linear into Jira.** The most common failure is importing your old tool's process wholesale — recreating fifteen custom statuses, a wall of custom fields, per-person workflows. This fights the entire design and produces a slow, confusing Linear.

*Fix*: Start from Linear's defaults and change the minimum. If you feel the urge to add a custom field or a tenth status, first ask what problem it solves that a label or an existing state doesn't.

**Pitfall 2: Ignoring the team as the unit of configuration.** Beginners think everything is global. It isn't — workflow, cycles, labels, and archive are per-team, so a change in one team doesn't affect another.

*Fix*: When something looks wrong, check whether you're looking at the right team's settings before assuming it's a workspace-wide problem. (Full team lesson: L03.)

**Pitfall 3: Never learning the keyboard.** Using Linear entirely by mouse works, but you're driving a race car in first gear and will conclude it's "just okay."

*Fix*: Force yourself to use `Cmd/Ctrl-K` for one week. Let it teach you the shortcuts for the actions you actually do.

**Pitfall 4: Adopting Linear for the wrong team.** Rolling Linear out to marketing or ops because engineering loves it leads to a frustrated team blaming the tool for being "too technical."

*Fix*: Match the tool to the work. Engineering-shaped work → Linear. Cross-functional/ops → a general-purpose tool. It's fine to run both.

**Pitfall 5: Memorizing prices and caps.** These change, and quoting a stale number in a planning discussion is worse than saying "let me check."

*Fix*: Know the *shape* (per-seat, free tier capped on active issues) and look up specifics on the pricing page when they matter.

---

## Terms Used

**Workspace**: The company-level container for all teams, issues, and settings; has its own URL. Called "Organization" in the API.

**Team**: The unit of configuration — owns its own issues, workflow, cycles, labels, and archive. Every issue belongs to exactly one team.

**Issue**: The atomic unit of work. Requires only a title and a status; everything else groups or acts on issues.

**Opinionated software**: Software that provides one strong default way of working rather than being infinitely configurable; Linear's core design philosophy.

**Local-first**: An architecture that keeps the active data in the client (browser) and syncs to the cloud in the background, giving sub-50ms responsiveness.

**Keyboard-first**: A design principle where nearly every action has a keyboard shortcut; anchored by `C` (create) and `Cmd/Ctrl-K` (command menu).

**Command menu**: The `Cmd/Ctrl-K` searchable action palette that surfaces available actions contextually.

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's own "Concepts" doc (linear.app/docs) — it states the workspace/team/issue model authoritatively and in a few minutes.
- Skim "The Linear Method" (linear.app/method) introduction — it's the source of the opinionated-software philosophy.
- Open the current pricing page once (linear.app/pricing) just to locate the free-tier cap and per-seat tiers; don't memorize them.

**What you're not ready for yet:**
- Configuring a team workflow (L03) — you need to file issues first.
- The API/MCP layer (L09–L10) — premature before the model is second nature.

**Bridge to L02:** The next lesson makes the atomic layer concrete. You'll file issues the Linear way — minimal, concrete, scoped small — read every issue property precisely (including the priority scale), and learn why the *category* of a workflow state matters more than its display name. The hierarchy from this lesson becomes real the moment you create `TEAM-1` and watch it move from Backlog to Done.
