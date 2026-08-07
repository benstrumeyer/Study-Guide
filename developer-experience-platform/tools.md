---
title: "Tools — the instrument panel"
type: tools
tags:
  - type/tools
  - skill/dx
---

# Developer Experience & Platform Engineering: Tools

> The staff engineer's instrument panel for the golden path — the concrete instruments you build the road with, and the ones you use to tell whether anyone is driving on it.

Platform engineering is a discipline, not a CLI, so its "tools" are not commands you memorize — they are the instruments of the practice: the catalog that tells you what exists, the scaffolder that puts new services on the road, the metrics that tell you whether the road has traffic, and the survey that tells you whether the drivers hate it. A tutorial teaches you to click through each one. This page is about what a staff engineer actually reaches for, in what order, and — just as important — what each instrument *cannot* tell you, because the most expensive platform mistakes come from trusting an instrument past its blind spot.

The through-line from [concepts](./concepts.md): you are building a product whose users are engineers, and the whole test is voluntary adoption. Every tool below either *builds* the paved road or *measures whether people chose it*. If a tool does neither, it is infrastructure vanity, not platform work.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Service catalog** (Backstage-shaped IDP) | "What services exist, who owns each, and are they healthy?" | The moment "who owns this?" takes more than one Slack message to answer. |
| **Software templates / scaffolder** | "How does a new service start already on the paved road?" | When you catch engineers copy-pasting a neighbor's repo to bootstrap. |
| **DORA dashboard** (the four keys) | "Is delivery getting faster and safer, or not?" | Continuously — it is your platform's flow gauge, not a quarterly report. |
| **Developer-satisfaction survey** (SPACE-flavored) | "Do the humans on the road actually like driving it?" | On a cadence, and after every major platform change. |
| **Golden-path adoption telemetry** | "Are people *choosing* the road, or routing around it?" | Whenever you ship a paved-road option and claim victory. |
| **TechDocs / docs-as-product** | "Where is the copy-paste-correct right way to do this?" | Alongside every template and module you ship — docs are road signs. |
| **IaC modules** (self-serve provisioning) | "Can an engineer get infrastructure without a ticket?" | When provisioning requests queue on a human (ticket-ops smell). |
| **CI/CD pipeline** (as a product) | "Can engineers ship and roll back without fighting the outer loop?" | The outer loop is a first-class DX surface — treat its reliability as a feature. |

## Core tools, deeply

### The service catalog (the internal developer portal)

**What it is.** The catalog is the platform's UI and its source of truth about itself: every service, its owner, its lifecycle stage, its docs, its dependencies, and its health, behind one front door (rung 8). Backstage is the archetype, but the shape matters more than the vendor.

**How a staff engineer actually uses it.** Not as a pretty directory to show executives. You use it as the *ownership ledger during an incident* — when something is on fire at 2am, the catalog is the difference between paging the right team in ten seconds and a thirty-minute game of "who touched this last." And you use it as a **coverage map**: a service that isn't in the catalog is a service you can't measure, can't page for, and can't put on the road. Catalog completeness is a leading indicator of platform reach.

**One power move.** Wire the catalog's ownership data into your paging and your CI so that being *out* of the catalog costs something — a service with no registered owner fails a check, or can't self-serve a production deploy. The catalog stops being documentation nobody updates and becomes load-bearing, which is the only state in which it stays accurate.

**Blind spot.** The catalog tells you what *exists and who owns it* — it says nothing about whether any of it is any *good* or whether engineers *enjoy* using the golden path. A pristine, fully-populated catalog can sit on top of a platform everyone quietly hates. Never read catalog health as platform health.

### Software templates and the scaffolder

**What it is.** The instrument that turns "spin up a new service" from a day of copy-paste into minutes of guided generation — a new service that starts production-ready and batteries-included: logging, health checks, CI wiring, observability, and ownership already registered (rung 4).

**How a staff engineer actually uses it.** The tutorial framing is "save engineers boilerplate time." The real leverage is **consistency-by-default**: every service that comes off the scaffolder starts on the paved road, which means every later platform improvement can assume that baseline. The template is how you make the golden path the *path of least resistance* for greenfield work — you're not persuading people onto the road, you're making the road the only thing that's already paved when they start.

**One power move.** Version your templates and treat drift as signal. When you can see how far each service has drifted from the template it was born from, you have a live map of where the paved road has crumbled — and a natural, low-drama upgrade campaign ("here are the 12 services three versions behind on the security default").

**Blind spot.** Templates capture the *starting* state, not the running state. A service scaffolded perfectly a year ago may have rotted completely. The scaffolder tells you nothing about the long tail of drift — that's what template-drift telemetry and the catalog are for.

### The DORA dashboard

**What it is.** The four keys — deployment frequency, lead time for changes, change failure rate, and time to restore service — the industry-standard flow gauge for software delivery (rung 9).

**How a staff engineer actually uses it.** You read them as a *pair of pairs*, never as four vanity numbers. Deployment frequency and lead time are your **throughput** (how fast the road moves); change failure rate and time-to-restore are your **stability** (how safe it is). The whole point of DORA's research is that these move *together* in high performers — so you watch the *relationship*. Throughput climbing while stability craters is not a win, it's a warning that you paved a road straight off a cliff. You use DORA to find the constraint, fix one thing, and watch the numbers confirm or refute your theory.

**One power move.** Segment DORA by team and by service, never just org-wide. The org-wide average is almost always a lie of aggregation — a few elite teams hiding a long tail of teams drowning in a manual, ticket-driven outer loop. The segmented view is where you find *who* to help, which is the actual platform job.

**Blind spot.** DORA measures *flow and stability of delivery* — it is silent on developer *sentiment*, cognitive load, and whether the gains came at the cost of burnout. A team can post elite DORA numbers while hating their lives and planning to quit. DORA is necessary and radically insufficient; it must be paired with the satisfaction survey.

### The developer-satisfaction survey (SPACE-flavored)

**What it is.** The qualitative counterpart to DORA — periodic structured questions capturing how engineers *experience* the platform: friction points, satisfaction, perceived productivity, and where the road hurts. SPACE is the framework that reminds you productivity is more than one dimension.

**How a staff engineer actually uses it.** As the instrument that catches what DORA can't see and as the *voice of the customer* for a product whose customers can't file support tickets easily. You read free-text answers before summary scores — the number tells you *that* something is wrong, the free text tells you *what*. And you treat a drop in satisfaction as a leading indicator: sentiment sours before people route around the road, and routing-around shows up in the metrics only much later.

**One power move.** Close the loop visibly. Publish "you said X, we shipped Y" after each survey. The single fastest way to kill your response rate — and your only qualitative instrument — is to collect feedback into a void. A survey engineers believe is read is a survey they answer honestly.

**Blind spot.** Surveys measure *perception*, which lags reality and is skewed by recency and by who bothers to respond. A survey run the week after a painful migration will libel a platform that is actually improving. Never make a big call on a single survey wave; watch the trend.

### Golden-path adoption telemetry

**What it is.** The instrumentation that answers the one question the whole discipline turns on: are engineers *choosing* the paved road, or building around it? Percentage of services on the current template, share of deploys through the standard pipeline, portal usage, self-serve provisioning vs. manual tickets.

**How a staff engineer actually uses it.** This is the instrument that tells a road from a cage (rung 2). High *mandated* usage with low *voluntary* usage means you built a gate people obey and resent. You watch for the tell-tale of a cage: shadow tooling, teams quietly maintaining their own parallel path. Adoption you didn't have to enforce is the only adoption that proves the product is good.

**One power move.** Instrument the *escape hatches*, not just the happy path. Knowing how many teams opted *out* — and interviewing them — is worth more than knowing how many opted in, because the opt-outs are telling you exactly where the road is worse than the wilderness.

**Blind spot.** Adoption counts *usage*, not *value*. Mandated adoption inflates the number while hiding resentment; and a tool can be widely adopted because it's compulsory and still be actively harmful. Cross-read adoption with satisfaction before you celebrate.

## Choosing under pressure

Which instrument first, for the situations that actually recur:

- **"Leadership says developers are slow — prove or fix it."** DORA first, *segmented by team*, to locate the constraint — then the satisfaction survey to understand *why* the slow teams are slow. Resist the urge to start building; you don't yet know if the bottleneck is your pipeline, their architecture, or ticket-ops in provisioning. The instruments tell you where to aim before you spend a quarter.

- **"We built a great new platform capability and nobody's using it."** Adoption telemetry first, then interview the opt-outs. Do not reach for more docs or more evangelism until you know whether it's a discoverability problem (people can't find it — a portal/docs gap) or a value problem (they found it and chose the wilderness anyway — a product gap). These have opposite fixes.

- **"Production incident, and we can't find the owner."** Service catalog, immediately — it's the ownership ledger. If the catalog *can't* answer, that gap is your top post-incident action item, because you just proved the coverage map has a hole exactly where it hurt.

- **"Every new service starts subtly different and we can't ship platform-wide improvements."** Templates and scaffolding, plus template-drift telemetry. The fragmentation is the symptom; consistency-by-default from a versioned template is the cure, and drift data tells you how big the cleanup is.

## Setup that pays rent

The staff move is that the incident is never the time to add the instrument. You wire these *before* you need them, when nobody's on fire and you can do it right:

- **Ownership metadata, captured at birth.** Register the owning team in the catalog *at scaffold time*, not by a heroic annual audit. Ownership you have to reconstruct later is ownership you'll get wrong during the incident that needed it.

- **DORA baselined before you change anything.** You cannot claim a platform improvement moved a number you never measured. Instrument the four keys and let them run for a few cycles *before* your big migration, or your win is unfalsifiable and your regression is invisible.

- **Adoption telemetry built into the road, not bolted on.** Instrument who's on the current template and who deploys through the standard pipeline from day one. Retrofitting adoption measurement onto a road that's been live for a year means guessing at the exact number that decides whether you built a road or a cage.

- **A satisfaction cadence people trust.** Stand up the survey and the "you said, we shipped" loop *before* the crisis, so that when sentiment cracks you have a trend line and a channel, not a panic survey that arrives looking like blame.

- **Docs that live beside the thing.** Ship TechDocs-style docs *next to* every template and module as you build them (rung 7). Docs written after the fact, in a separate wiki, are docs that are already wrong — the road signs go up with the road, not on a later maintenance pass.

The pattern under all five: instrumentation and ownership are cheap to add when calm and impossibly expensive to add mid-incident. A staff platform engineer is recognizable by how much of the instrument panel was already lit before the alarm went off.

## See also

- [Debugging at staff level](./debug.md) — when these instruments say the platform-as-product is going wrong, and how to diagnose it.
- [Concepts — the route up](./concepts.md) — the ten-rung ladder these tools serve.
- [Dictionary](./dictionary.md) — the terms used above.
- Deep-dive siblings: [cicd-pipelines](../cicd-pipelines/_index.md) for the pipeline as a product, [sre-reliability-engineering](../sre-reliability-engineering/_index.md) for the operability instruments, and [staff-level-thinking](../staff-level-thinking/_index.md) for the org judgment behind choosing what to measure.
