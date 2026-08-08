# One-Way Doors, Blast Radius, and the Decision Record
> **Calibrate rigor to reversibility**: the depth of analysis a decision deserves is proportional to how expensive it is to undo — and every decision worth making is worth writing down.

**Tier:** Intermediate  ·  **Lesson handle:** Author a complete Architecture Decision Record for a decision from the previous rungs, explicitly classifying it as a one-way or two-way door, stating the blast radius, and listing the trigger conditions that would reopen it.

---

## Intuition

Imagine two doors in a hallway. The first is a standard door — push it open, walk through, change your mind, walk back. The second is an airlock: once you step through and the outer door seals, the pressure equalizes, and returning requires a full repressurization cycle that takes 20 minutes and disrupts everyone in the building.

You would treat those two doors differently before stepping through them. For the regular door, a quick glance is enough — the cost of being wrong is trivial. For the airlock, you stop. You double-check the room number. You ask someone who has been in there before. You mentally rehearse what you will do if the room is wrong.

Architecture decisions are the same. Most are regular doors. A few are airlocks. The single biggest source of wasted analysis in software teams is applying airlock-level rigor to regular doors — and the single biggest source of catastrophic architectural mistakes is treating an airlock like a regular door.

The mental move this lesson teaches is: **before you analyze a decision, classify its door type.** That classification sets your analysis budget, your confidence threshold, and the format of whatever you write down.

The thing you write down is called an Architecture Decision Record, or ADR. An ADR is not a design document (those describe systems), not a ticket (those track work), and not a postmortem (those explain failures after the fact). An ADR is a durable record of *why* a specific choice was made at a specific moment under specific constraints. It is the team's defensible memory.

---

## What's Actually Happening

### Two-Way Doors and One-Way Doors

Jeff Bezos popularized this framing in Amazon's 2015 shareholder letter, but the underlying idea is older — it is just the economics of reversibility.

A **two-way door** is a decision where, if it turns out to be wrong:
- The rollback cost is low (hours to days of engineering, not months).
- The blast radius is contained (one service, one team, one data store).
- No external contracts depend on it (no clients, SLAs, or third parties are coupled to the choice).

Examples: which logging library to use, whether to add a Redis cache in front of a hot read path, how to structure the internal modules of a new service, which HTTP router to use in a Go binary.

A **one-way door** is a decision where reversal is expensive enough that it materially affects the team's trajectory:
- The rollback cost is high (requires a migration, a protocol change, or coordinated cutover across many systems).
- The blast radius is wide (other teams' services, customer data, a public API contract, or a billing model depend on it).
- External parties have coupled themselves to the outcome (a client SDK, a documented API, a data warehouse ETL, a contractual SLA).

Examples: the wire protocol between your service and its clients (once SDKs ship, changing it breaks them), the primary data model for your most-read entity, whether you run multi-tenant or single-tenant infrastructure, the event schema published to a Kafka topic consumed by six downstream teams.

The distinction is not binary — it is a spectrum — but polarizing it into two buckets is a useful forcing function. When you classify, you are really asking: **if I am wrong, what does fixing it cost?**

### Blast Radius

Blast radius borrows military language deliberately: it means "how much gets damaged if this choice detonates." You measure blast radius along three dimensions:

1. **Scope** — How many systems, teams, or customers are affected by a bad call? A choice scoped to a single internal microservice has a small scope. A choice about how authentication tokens are structured affects every service that issues or validates tokens.

2. **Depth** — How deeply embedded does the choice become? A feature flag is shallow — you can flip it. A denormalized data model baked into 40 SQL queries across 8 services is deep — you cannot flip it without touching all 40 queries.

3. **Speed of propagation** — How fast does a wrong call become load-bearing? A schema change that ships in one migration and is immediately depended on by production traffic is propagating fast. A database index change that only affects query plans propagates slowly because query plans are re-evaluated automatically on rollback.

Blast radius drives your confidence threshold: the wider the blast radius, the more certain you need to be before committing.

### Second-Order Effects and Foreclosed Options

The most underestimated dimension of one-way doors is not the cost of reversal — it is what the choice **forecloses**.

When you choose a relational database for your primary data store, you are not just choosing PostgreSQL. You are foreclosing the ability to horizontally shard writes trivially, because relational transactions assume a single source of truth. That second-order effect may not matter for years — and then you hit 50,000 writes per second and suddenly you are living in the consequence.

When you choose to build a monorepo with a shared internal library that all services import, you are not just choosing a code organization pattern. You are foreclosing the ability to deploy services at different cadences without coordinating library versions — a second-order coupling that becomes painful when Team A wants to ship weekly and Team B ships quarterly.

The discipline is to ask, for every one-way door: **what can we no longer do easily once we walk through this?** Write that list down. It belongs in the ADR under "Consequences."

### Cost of Delay vs. Cost of Being Wrong

Every decision also has a temporal pressure. Waiting to decide is not free — markets move, competitors ship, team momentum stalls. The calculus is:

- **Cost of delay**: What value or advantage do we lose for every week we do not decide?
- **Cost of being wrong**: What does it cost — in engineering, in customer trust, in money — if we decide now and the decision turns out to be wrong?

For two-way doors, cost of delay is usually high relative to cost of being wrong (low). Decide fast, move on.

For one-way doors, cost of being wrong can be catastrophic relative to cost of delay (often low, at least in the short term). Invest in the analysis, run the spike, consult the stakeholders.

This is why senior engineers seem "slow" on certain decisions: they have learned to feel the asymmetry. A junior engineer sees a slow decision and thinks "analysis paralysis." A staff engineer sees the same decision and thinks "appropriate rigor for a one-way door."

### The Architecture Decision Record

An ADR is a short, structured document that captures the reasoning behind a significant architectural choice. The most widely used format (Michael Nygard's original, from 2011) has five sections:

1. **Title** — Short, imperative. "Use PostgreSQL as the primary store for user records." Not "Database decision."
2. **Context** — The forces at play. What is the current situation? What constraints are non-negotiable? What are we optimizing for?
3. **Decision** — The choice itself, stated plainly.
4. **Consequences** — Both positive and negative. What gets better? What gets harder? What is now foreclosed?
5. **Status** — Proposed, Accepted, Deprecated, Superseded.

This lesson adds three fields that the original format omits but that are essential for staff-level practice:

6. **Door type** — One-way or two-way, with a brief rationale.
7. **Blast radius** — Scope, depth, speed of propagation.
8. **Trigger conditions** — The specific, observable events that would force this decision to be reopened. Not "if things change" — that is useless. Specific thresholds: "if write throughput exceeds 20,000/sec on the primary," "if a second tenant requires data isolation below the application layer," "if the API is consumed by more than three external clients."

The trigger conditions field is what separates a good ADR from a bad one. Without it, the ADR is a tombstone — it records a choice but gives no guidance on when to revisit. With it, the ADR is a live document: it tells the team exactly when the reasoning expires.

---

## The Workflow (copy this)

Run this workflow every time you are about to make a significant architectural decision. "Significant" means: it will be hard to undo, it affects more than one team or system, or it constrains future choices in ways that are not obvious.

**Step 1: Name the decision precisely.**

Write one sentence in the form: "We are deciding whether to [specific action] in order to [goal]."

Bad: "We need to think about our database."
Good: "We are deciding whether to adopt PostgreSQL or DynamoDB as the primary store for the Orders entity, in order to support 10,000 writes/sec at P99 < 50ms."

The precision matters because vague decisions produce vague ADRs that no one consults.

**Step 2: Classify the door.**

Ask: if we choose this and it is wrong, what does reversal cost? Be specific — estimate in engineering-weeks, not adjectives.

- Under 2 weeks of engineering, scoped to one team: two-way door.
- 2–8 weeks, touches multiple systems or requires a migration: borderline, lean toward one-way.
- Over 8 weeks, requires coordinated cutover, affects external parties or customer data: one-way door.

Write down your classification and the reasoning. If two people on the team disagree on the classification, that is itself valuable information — surface the disagreement, do not paper over it.

```mermaid
flowchart TD
    A["Estimate reversal cost if this choice is wrong"] --> B{"How expensive is reversal?"}
    B -->|"Under 2 weeks, scoped to one team"| C["Two-way door"]
    B -->|"2 to 8 weeks, touches multiple systems or needs a migration"| D["Borderline, lean one-way"]
    B -->|"Over 8 weeks, coordinated cutover, external parties or customer data"| E["One-way door"]
```
*Classifying a decision's door type sets the analysis budget for everything that follows.*

**Step 3: Set your analysis budget.**

Two-way door: time-box analysis to half a day. Make a decision by end of day. Document in one paragraph.

One-way door: justify investing days to a week. Run a spike if there is a factual unknown (load test, prototype, cost estimate). Consult stakeholders who will be downstream of the choice. Schedule a decision review.

**Step 4: Map the blast radius.**

For the top two or three options, answer:
- Which systems would need to change if this option turns out to be wrong?
- Which teams would be affected?
- How fast does the choice become load-bearing (hours, days, months)?
- What does this option foreclose?

You are not trying to be exhaustive — you are trying to catch the non-obvious second-order effects.

**Step 5: Check the cost-of-delay vs. cost-of-being-wrong asymmetry.**

Ask: is there meaningful value in waiting two more weeks to gather information? If yes, and the cost of being wrong is high, wait and gather it. If cost of delay is high (team is blocked, a launch depends on this, a competitor is moving), accept the uncertainty and document it explicitly in the ADR.

**Step 6: Draft the ADR.**

Use the template in the next section. Fill every field. Leave no section blank — if you cannot fill a section, that is a signal the decision is not ready to make.

**Step 7: Review the trigger conditions.**

Before finalizing, ask: "What would have to be true, six months from now, for us to regret this?" Turn each answer into a specific, observable trigger condition. Write them down.

**Step 8: Circulate and accept.**

For one-way doors: share with affected teams, give 48 hours for comment, update based on feedback. Change status from Proposed to Accepted only after review.

For two-way doors: share for awareness, not approval. No blocking review needed.

**Step 9: File it where future engineers will find it.**

An ADR that lives only in someone's head or in a Slack thread is worthless. It belongs in version control, co-located with the code it governs, or in a dedicated `docs/decisions/` directory.

---

## Produce the Artifact

Below is a filled-in ADR template using a concrete decision from the prior rungs of this guide: **whether to adopt an event-driven architecture (Kafka) or synchronous REST calls for inter-service communication in a nascent e-commerce platform**.

---

### ADR-007: Inter-Service Communication Protocol

**Date:** 2024-03-15
**Author:** Platform Team
**Status:** Accepted
**Supersedes:** ADR-002 (initial service mesh decision, now obsolete)

---

#### Context

We are building out a three-service backend: Orders, Inventory, and Notifications. Currently all three communicate via synchronous REST calls. We are seeing two pain points:

1. When Inventory is slow (P99 ~800ms), Orders' P99 degrades because it calls Inventory synchronously during checkout.
2. Notifications are triggered from four places in Orders and two in Inventory. Every new notification type requires changes in both services.

We considered two options during the criteria and comparison rungs (see L03 criteria sheet, L04 comparison matrix):

- **Option A**: Keep synchronous REST, add circuit breakers and bulkheads.
- **Option B**: Introduce Kafka; Orders and Inventory emit events; Notifications subscribes.

Current scale: ~500 orders/day. Projected 12-month scale: ~20,000 orders/day. Team size: 4 engineers, no dedicated ops.

---

#### Door Type

**One-way door.**

Rationale: Adopting Kafka changes the communication contract between all three services. Once Notifications subscribes to `order.created` and `inventory.adjusted` events, rolling back means re-adding synchronous call sites in Orders and Inventory, rewriting Notifications' ingestion logic, and doing a coordinated cutover — estimated at 3–5 weeks of engineering across two teams. Additionally, once we publish an event schema, downstream consumers (including future services) will couple to it, making schema changes expensive.

If this were purely internal to one service with no external contract, it would be a two-way door. The external contract (the event schema consumed by Notifications and future services) is what crosses it into one-way territory.

---

#### Decision

We will **keep synchronous REST for Order → Inventory calls** (circuit breaker added) and **introduce Kafka only for the Notifications fan-out**.

This is a hybrid: we take the event-driven benefit where it buys the most (decoupling Notifications from six call sites) without committing the entire communication layer to Kafka before we have operational experience running it.

---

#### Blast Radius

**Scope:** Orders, Inventory, Notifications services. No external clients (API is internal-only at this stage). One downstream team (Growth) has expressed intent to consume notification events in Q3 — their coupling is prospective, not yet live.

**Depth:** Notifications' entire ingestion layer will be rebuilt around Kafka consumption. This is moderately deep — rolling back requires rewriting that layer. Orders and Inventory gain a new Kafka producer dependency, but their existing REST API is unchanged, making their blast radius shallower.

**Speed of propagation:** The event schema becomes load-bearing on deploy day. A bad schema choice will be in production traffic immediately. We will mitigate by using Avro with a schema registry, which allows additive evolution.

**Foreclosed options:**
- We cannot trivially move Notifications back to polling without a significant rewrite.
- We are implicitly adopting an at-least-once delivery model for notification events. Exactly-once semantics would require idempotency keys in Notifications' consumer, which we are not building now. This means duplicate notifications are possible during Kafka redelivery — acceptable for "your order shipped" emails, unacceptable for "your payment was charged." We will document which notification types are not safe to duplicate and route those through the synchronous path.

---

#### Consequences

**Positive:**
- Notifications team can add new notification types without touching Orders or Inventory.
- Orders P99 is no longer coupled to Notifications latency.
- Natural audit log of all order and inventory events, usable for future analytics.

**Negative:**
- We now operate a Kafka cluster. Estimated ongoing ops burden: ~2 hours/week at this scale. We are using Confluent Cloud managed to cap this.
- Debugging notification failures requires tracing through Kafka consumer lag, not just reading a synchronous call stack. Team needs to learn new observability patterns.
- Eventual consistency: a notification may fire 200ms after the order is confirmed, not synchronously with the API response. Acceptable for our use case.
- The Growth team's prospective consumption of our event stream means we need to treat the schema as a public contract sooner than we would like.

---

#### Trigger Conditions

The following observable events would force us to reopen this decision:

1. **Kafka consumer lag exceeds 60 seconds for any notification type in production.** This would indicate our managed cluster sizing is wrong or our consumer throughput is insufficient — a signal we need to revisit the deployment model.

2. **A notification type requires exactly-once delivery semantics** (e.g., financial confirmations, identity verification emails). The current at-least-once model is insufficient for these; we would need to add idempotency infrastructure or route them via the synchronous path explicitly.

3. **A second downstream consumer (beyond Growth) wants to subscribe to our events before we have formalized schema governance.** Two consumers means breaking schema changes have compounding blast radius — we would need to adopt schema versioning or a compatibility policy before proceeding.

4. **Orders → Inventory latency SLA is breached despite circuit breakers** (P99 > 200ms for more than 3 days). This would signal that decoupling Orders from Inventory via events (Option B in full) is worth the migration cost.

5. **Team grows beyond 8 engineers** and a dedicated platform/ops function exists. At that point, running Kafka in-house becomes viable and the Confluent Cloud cost (~$400/month at current volume) may justify migration to self-hosted.

---

#### Options Considered

| Option | Pros | Cons | Why Rejected |
|---|---|---|---|
| Keep pure synchronous REST with circuit breakers | No new infra, simple mental model | Notifications remain tightly coupled to six call sites; any new notification type requires multi-service deploy | Does not solve the fan-out coupling problem |
| Full Kafka for all inter-service communication | Maximum decoupling; natural event log | High ops burden for team of 4; all three services need rearchitecting simultaneously | Too wide a blast radius for current team size; two-way-door benefits do not justify one-way-door cost at this scale |
| **Hybrid (chosen)** | Solves the acute problem (Notifications coupling) without full commitment | Operational complexity of mixed paradigm; two mental models for inter-service comms | N/A — chosen |

---

*This ADR was written against the criteria sheet in L03 and the comparison matrix in L04. The decision to use a hybrid approach maps to the "dial position" framework introduced in L06.*

---

### Blank Template (copy for your own decisions)

```markdown
## ADR-NNN: <Short imperative title>

**Date:**
**Author:**
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-NNN
**Supersedes:** (if applicable)

---

### Context

<!-- What is the current situation? What forces are at play? What constraints are non-negotiable?
     What scale, team size, and operational context apply? -->

---

### Door Type

<!-- One-way or two-way? State the classification and the reasoning.
     Estimate the reversal cost in engineering-weeks. Name what makes it one-way if applicable
     (external contract, deep data migration, multi-team coordination). -->

---

### Decision

<!-- The choice, stated in one to three sentences. Imperative voice. -->

---

### Blast Radius

**Scope:** <!-- Which systems, teams, customers are affected? -->
**Depth:** <!-- How embedded does the choice become? What would reversal touch? -->
**Speed of propagation:** <!-- How fast does the choice become load-bearing? -->
**Foreclosed options:** <!-- What can we no longer do easily once this is in place? -->

---

### Consequences

**Positive:**
-

**Negative:**
-

---

### Trigger Conditions

<!-- Specific, observable events that would force this decision to be reopened.
     NOT "if things change." Concrete thresholds, metrics, or events. -->

1.
2.
3.

---

### Options Considered

| Option | Pros | Cons | Why Rejected or Chosen |
|---|---|---|---|
| | | | |

---
```

---

## Pitfalls

### Pitfall 1: Classifying everything as a one-way door

The symptom: every decision gets a full ADR, weeks of review, multiple stakeholders. The team ships slowly, not because they are careful but because they are paralyzed.

The fix: force yourself to estimate reversal cost in engineering-weeks before starting any analysis. If the honest answer is "under two weeks, scoped to one team," it is a two-way door. Make a quick call and document it in a paragraph, not a full ADR. Reserve full ADR treatment for decisions that genuinely score above 8 weeks or that touch external parties.

### Pitfall 2: Classifying a one-way door as two-way because reversal feels tractable in isolation

The symptom: "We can always migrate later" — said about a database schema, an API wire format, a multi-tenant data model. In isolation, migration seems possible. In production, with live customer data and six teams depending on the schema, it is not.

The fix: blast radius analysis. Do not ask "can we undo this?" in isolation. Ask "can we undo this while serving live traffic, with the current team size, without breaking the six downstream consumers?" The answer is almost always different. If the blast radius analysis surfaces a second-order dependency that makes reversal genuinely expensive, reclassify.

### Pitfall 3: Writing ADRs no one reads

The symptom: ADRs exist in a `docs/decisions/` folder, dated 2021, never updated, never linked from anything.

The fix: two practices. First, co-locate ADRs with the code they govern — an ADR about the Orders service's data model lives in the Orders service repo. Second, write trigger conditions into the ADR and actually monitor them. When a trigger condition fires — when write throughput crosses the threshold, when the second tenant arrives — the team should be pulled back to the ADR, not discover two years later that the conditions changed years ago.

### Pitfall 4: ADRs with no negative consequences listed

The symptom: the Consequences section lists three positives and nothing negative. This is not an ADR — it is a sales pitch.

The fix: if you cannot name at least two genuine negative consequences of your chosen option, you have not thought hard enough. Every architectural choice trades something. The negatives are the most important part of the ADR because they are what future engineers need to understand when those costs start materializing. A consequences section with only positives is a sign the author was advocating, not analyzing.

### Pitfall 5: Trigger conditions written in adjective form

The symptom: "If scale increases significantly," "if the team grows," "if performance degrades." These are useless. No one will ever look at an ADR and say "scale has increased significantly — time to revisit."

The fix: every trigger condition must be a sentence a monitoring system could theoretically evaluate. Numbers, not adjectives. "Write throughput exceeds 20,000/sec on the primary for more than 72 hours" is a trigger condition. "If write throughput gets too high" is not.

### Pitfall 6: Treating the ADR as a vote-seeking exercise

The symptom: the ADR is circulated, receives comments requesting changes to the decision itself, and the author modifies the decision to satisfy the loudest commenters.

The fix: distinguish between stakeholder input and stakeholder veto. Circulating an ADR for review is about catching blind spots (second-order effects the author missed, downstream dependencies they were unaware of), not about reaching consensus by dilution. The author is accountable for the decision. Incorporate factual corrections and missing context; resist pressure to pick a weaker option just because it is less controversial.

### Pitfall 7: Skipping the ADR because "everyone knows why we did this"

The symptom: the team makes a major architecture choice verbally in a meeting, ships it, and the reasoning lives only in the heads of the three people who were in the room.

The fix: the ADR is written for the engineer who joins 18 months from now, or for the team six months from now when the original authors have moved on. The question is not "does the current team know why?" It is "will the next team?" Write it down.

---

## Terms Used

- **Two-way door**: A decision that is cheap to reverse — low rollback cost, contained blast radius, no external contracts coupled to the outcome.

- **One-way door**: A decision whose reversal is expensive enough to materially affect the team's trajectory — high rollback cost, wide blast radius, or external parties coupled to the choice.

- **Blast radius**: The scope, depth, and propagation speed of damage if a decision turns out to be wrong. Measured across: how many systems/teams/customers are affected, how embedded the choice becomes, and how fast it becomes load-bearing.

- **Foreclosed options**: The things you can no longer do easily once a decision is in place — the second-order effects of making a choice.

- **Cost of delay**: The value or advantage lost for every unit of time spent not deciding.

- **Cost of being wrong**: The engineering, operational, and business cost of making a decision now that turns out to be incorrect.

- **Architecture Decision Record (ADR)**: A short, structured document capturing the context, decision, consequences, and status of a significant architectural choice. The team's durable memory of *why*, not just *what*.

- **Trigger conditions**: Specific, observable events written into an ADR that, when they occur, signal that the decision's original reasoning may no longer hold and the choice should be reconsidered.

- **At-least-once delivery**: A messaging guarantee where a message is delivered one or more times — duplicates are possible, but no messages are dropped. Contrast with exactly-once (no duplicates, no drops), which is harder and more expensive to guarantee.

- **Schema registry**: A service (e.g., Confluent Schema Registry) that stores and enforces versioned schemas for messages exchanged over a message bus, enabling compatibility checks and controlled evolution.

- **Rigor budget**: The time and analysis effort a decision merits, set proportionally to its reversibility and blast radius.

---

## Going Deeper

**To practice**: Take the last three significant decisions your team made. Classify each as a one-way or two-way door. For any classified as one-way, write the blast radius and trigger conditions. How many were documented at all? How many had explicit trigger conditions? The gap between what you find and what this lesson prescribes is your team's institutional-memory debt.

**To read**:
- Michael Nygard's original ADR proposal (2011): [cognitect.com/blog/2011/11/15/documenting-architecture-decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — the origin of the format, still the best introduction.
- The adr-tools project on GitHub (npryce/adr-tools): a command-line tool for managing ADRs in a repository; useful for teams that want lightweight tooling without a wiki.
- "Thinking in Bets" by Annie Duke: not an architecture book, but the best treatment of decision quality vs. outcome quality — directly applicable to how you evaluate architectural choices after the fact.
- Amazon's 2015 letter to shareholders (Bezos): two-way vs. one-way door framing in its original context, plus the organizational reasoning for why the distinction matters at scale.

**Bridge to the next rung**: You now have a method for *calibrating analysis to reversibility* and *recording decisions durably*. The next question is: once you have made a defensible choice, how do you decide *how fully to implement it right now*? Every recurring decision has a fast, minimal version and a fully hardened version. L06 — "The Dial: Cut to Ship vs. Harden With Time" — teaches you to choose consciously between them, defer hardening on purpose, and write the technical debt down as a tracked loan rather than a hidden liability.
