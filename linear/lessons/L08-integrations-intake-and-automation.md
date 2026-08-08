---
title: "L08 — Integrations, Intake, and Automation"
tier: Advanced
lesson_handle: "Wire the GitHub or GitLab integration to one team so branch/PR activity drives issue status with no manual moves. Connect one intake path (a support integration, or Linear Asks). Then document the full close-the-loop flow for a real report — from where it enters, through triage and build, to the automated Done and the customer notification — and name the one place a human decision is actually required."
tags: [linear, project-management, advanced, integrations, github, intake, customer-requests, automation]
series: linear-product-issue-management
rung: 8
---

# Integrations, Intake, and Automation

> **Status should maintain itself**: the hidden cost of software is updating tasks. Integrations move issues for you; intake funnels the real world in; automation closes the loop.

**Tier:** Advanced · **Lesson handle:** Wire the GitHub or GitLab integration to one team so branch/PR activity drives issue status with no manual moves. Connect one intake path (a support integration, or Linear Asks). Then document the full close-the-loop flow for a real report — from where it enters, through triage and build, to the automated Done and the customer notification — and name the one place a human decision is actually required.

---

## Intuition

Imagine a factory where every time a part moved down the line, a worker had to stop, walk to a whiteboard, and manually update where that part was. Multiply by thousands of parts and you've spent more labor *tracking* the work than *doing* it. The fix isn't a better whiteboard — it's sensors on the line that update the board automatically as parts pass, so the board is always right and nobody thinks about it.

Linear's strong opinion is that ticket status is that whiteboard, and **you should not be updating it by hand.** Integrations are the sensors: a PR opening, a review finishing, a merge landing — each automatically moves the issue. And **intake** integrations are the loading dock, funneling work in from where it's actually reported (support tools, Slack, forms) instead of expecting reporters to come find your tracker. Wire both and status becomes something that maintains itself.

---

## What's Actually Happening

### GitHub/GitLab: status that moves itself

The canonical automation is the **GitHub / GitLab** integration. Each issue has an auto-generated git branch name; copy it, start your branch, and from then on the issue moves itself: opening the branch/PR flips it to In Progress, review moves it to In Review, and merging the PR marks it Done. Nobody drags a card. This is the single highest-leverage integration because it eliminates the most frequent manual status change on an engineering team, and it keeps the whole coherent model (cycles, projects, initiatives) accurate for free — because the leaf issues update themselves.

Other dev integrations feed the same model: **Sentry** creates issues from errors; **Slack**/Microsoft Teams create issues from conversations (and with Linear Agent, `@`-mentioning Linear drafts a context-aware issue from the thread); **Figma** links designs to issues.

### Intake: getting work in from where it's reported

The other half is **intake**. **Support integrations** — Intercom, Zendesk, Front, Salesforce — let a support agent create or link a Linear issue directly from their support tool, without leaving it. **Customer Requests** go further: they attach the customer's *exact words*, their company/account context, and a record of the original conversation to a Linear issue or project — so product can weigh *how much real demand* sits behind a request, not merely that it exists. This is how you avoid building the loudest request instead of the most-wanted one.

```json
{
  "issue": "ENG-733",
  "customerRequest": {
    "customer": "Acme Corp",
    "quote": "We can't export reports over 10k rows without a timeout",
    "conversationUrl": "https://app.intercom.com/a/inbox/conv/48213",
    "accountTier": "enterprise"
  }
}
```

*The exact quote and account tier are the demand signal — without them, this is just one more line in a feature-request tally.*

For internal work, **Linear Asks** turns Slack messages, emails, and web forms into routed issues with standardized templates and minimal required fields — a bug report, IT ticket, or feature idea becomes a well-formed, routed issue in one step. Keep required fields minimal so people actually file, while still capturing enough for the team to act.

### Automation and SLAs

On top of intake sit the scaling tools from L03 — **triage rules** (condition-based routing), **triage responsibility** (the goalie) — plus **issue SLAs**, which put a clock on time-sensitive work so urgency is enforced rather than hoped for. Templates in the support tool can pre-apply the right issue type, take a first pass at duplicate detection, and route bugs to the engineering triage queue and feature requests to the product triage queue automatically.

### The close-the-loop system

The artifact to aim for is a **closed loop**, and the insight is that the value isn't any single integration — it's wiring the handoffs so information funnels in consistently and status propagates out automatically. A representative loop, drawn from how Linear's own CX team works:

1. A customer writes in via Intercom (or a comment surfaces in Slack).
2. A support template files it, routing bugs to engineering triage and feature requests to product triage, with a first duplicate-detection pass — and a **Customer Request** links the original words and context.
3. The triage **goalie** for the week reviews it: takes it, assigns it, or attaches it to the right project.
4. An engineer builds the fix and merges the PR; the **GitHub integration marks the issue Done**.
5. That status change signals support to **close the loop** with the original customer.

```mermaid
sequenceDiagram
    participant Customer
    participant Support as Support Tool
    participant Goalie
    participant Engineer
    participant GitHub as GitHub Integration

    Customer->>Support: reports a bug via Intercom
    Support->>Goalie: files templated issue, routes to eng triage
    Goalie->>Engineer: accepts into backlog, assigns
    Engineer->>GitHub: opens branch and PR
    GitHub->>GitHub: merges PR, marks issue Done
    GitHub->>Support: Done status signals close-the-loop
    Support->>Customer: notifies the fix is live
```

*Only one hop requires human judgment — the goalie's routing decision. Everything before and after it is automated propagation.*

Notice how few human decisions there are: essentially one — the goalie's judgment about where the work goes and how it's prioritized. Everything else is funneling and propagation. That's the target: automate the mechanical handoffs so humans spend their attention only where judgment is actually required.

---

## The Workflow (Copy This)

Making status self-maintaining and intake scalable:

**1. Wire version control first.** Connect GitHub/GitLab to the team; adopt the branch-name convention so PR lifecycle drives status. This kills the most common manual move.

**2. Pick one intake path and connect it.** A support integration (if you have customers writing in) or Linear Asks (for internal requests). Keep required fields minimal.

**3. Use Customer Requests for demand signal.** Link customer words/context so prioritization reflects real demand, not volume.

**4. Route with templates and rules.** Pre-apply type, deduplicate, and route bugs vs. feature requests to the right triage queue.

**5. Put a clock on urgent work.** Use issue SLAs where response/resolution time genuinely matters.

**6. Close the loop.** Ensure the Done signal flows back to notify the original reporter — that last hop is what builds trust.

---

## Produce the Artifact

Wire it and document the loop.

```
# Self-Maintaining Pipeline: [team]

## Version control automation
Integration: [GitHub/GitLab]. Branch → In Progress → In Review → Done confirmed on
issue [ENG-__]. Manual status moves eliminated: [which].

## Intake path
Connected: [Intercom / Zendesk / Front / Salesforce / Linear Asks].
Routing: bugs → [queue], feature requests → [queue]. Customer Requests linked? [y/n]

## Close-the-loop trace (real report)
Enters at: ______  → filed/routed by: ______  → triage goalie decision: ______
→ built + PR merged → issue auto-Done → customer notified via: ______
The ONE human decision required: ______ (why it can't/shouldn't be automated: ____)
```

---

## Pitfalls

**Pitfall 1: Manually managing status.** Dragging cards when an integration could do it wastes the exact labor Linear designed away — and lets the coherent model drift.

*Fix*: Wire GitHub/GitLab so PR lifecycle drives status automatically.

**Pitfall 2: Expecting reporters to come to Linear.** Feedback that lives only in support tools or Slack never becomes tracked work.

*Fix*: Connect intake at the source (support integrations, Asks) so filing is one step where people already are.

**Pitfall 3: Prioritizing by volume, not demand.** Treating every request as equal, or building the loudest one, without demand context.

*Fix*: Use Customer Requests to attach real customer/account context and weigh demand.

**Pitfall 4: Over-required intake forms.** Demanding many fields at intake means support files fewer, lower-quality issues (or none).

*Fix*: Minimal required fields; capture enough to act, enrich in triage.

**Pitfall 5: A loop that never closes.** Fixing the issue but never telling the customer wastes the relationship payoff.

*Fix*: Wire the Done status to trigger the customer notification; make closing the loop part of the flow.

**Pitfall 6: Automating routing you haven't validated.** Triage rules encoding logic you never checked by hand mis-route silently.

*Fix*: Run manual triage first; automate only the patterns you've confirmed.

---

## Terms Used

**GitHub/GitLab integration**: Connects a git branch/PR lifecycle to an issue so status advances (In Progress → In Review → Done) automatically.

**Support integration**: Intercom, Zendesk, Front, or Salesforce connection that creates/links Linear issues from a support tool.

**Customer Request**: Customer feedback linked to an issue/project, carrying the customer's words, account context, and original conversation — a demand signal.

**Linear Asks**: Intake that turns Slack messages, emails, and web forms into routed, templated issues for internal requests.

**Issue SLA**: A time-bound service-level commitment on issues, enforcing urgency (higher plans).

**Close the loop**: Wiring the pipeline so a fix's Done status flows back to notify the original reporter.

**Triage rule / responsibility**: Condition-based routing and rotating queue ownership that scale intake (from L03).

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's docs for the GitHub/GitLab integration and for Customer Requests / Linear Asks.
- Read Linear's "How our CX team works in Linear" for a full real-world close-the-loop system.

**What you're not ready for yet:**
- Building custom integrations via the API/webhooks (L09) — this lesson uses the pre-built ones.
- Agent-driven intake automation (L10) — the manual + rule-based foundation comes first.

**Bridge to L09:** You've used Linear's *pre-built* integrations. Next you'll build your own: the **GraphQL API**, the **TypeScript SDK**, and **webhooks** — the same API Linear's own clients use — so you can query and mutate the model programmatically and react to changes in real time. This is the layer that turns Linear from an app you click into a system you can drive.
