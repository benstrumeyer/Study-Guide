# Why Deploys Are the Outage

> In a SaaS-glued estate, integrations rarely break on their own — they break the moment someone changes them, so deploys are the riskiest event you run.

**Tier:** Beginner · **Lesson handle:** A one-page "change incident post-mortem" for a fictional (but plausible) silent PII-flow break at Interpret, written in plain language for a non-technical operations owner — naming the change that caused it, the blast radius, what went undetected, and what a safer process would have looked like.

---

## Intuition

Picture the GEG panel as a living thing: thousands of verified, consented research participants whose profiles, payment records, and survey responses flow through half a dozen connected SaaS tools every single day. When that flow is working, nobody thinks about it. Research teams get their data. Participants get their incentives. The machine hums.

Now imagine someone on the team makes a "quick fix" — a one-line change to the webhook handler that forwards participant profile updates from the survey platform into the CRM hub. The fix takes ten minutes. It ships without ceremony. And then, silently, for the next four days, every participant update that comes through that webhook gets written to the wrong record. No error. No alert. No one notices until a researcher queries a cohort and finds ages that don't add up.

That is the outage this lesson is about. Not a server going dark. Not a dashboard showing red. A silent corruption of the data a research business is built on — caused not by a traffic spike or a vendor going offline, but by a change that someone made.

The throughline of this entire guide is this: **A change is only safe when the exact thing you tested is the exact thing you ship, the place you tested it looks like the place it lands, and undoing it is a button you've already pressed before.** This first lesson is about understanding *why* that principle exists — what makes deploys dangerous in a SaaS-glued, AI-generated-code estate like Interpret's.

---

## What's actually happening

### "Uptime" means something different here

When a software engineer at a high-traffic consumer startup talks about uptime, they mean servers staying responsive under load. They worry about database connection pools, auto-scaling groups, CDN cache misses. That world is real, but it is not Interpret's world.

Interpret's SaaS estate is not serving millions of anonymous users. It is processing PII for a managed panel of verified humans — data that has legal obligations attached (COPPA exposure for minors, consent records, biometric video in some studies). The research teams are not refreshing a feed; they are running analytical queries on cohorts they trust to be accurate. The "uptime" that matters here is data integrity and flow continuity: the right data moving to the right place, transforming correctly, and not leaking sideways.

A server going offline for five minutes is annoying. A PII sync that silently routes participant records to the wrong account for five days is a potential compliance incident. These two failure modes feel similar — both disrupt the business — but they have completely different causes, different detection timelines, and completely different remedies. Conflating them leads to investing in the wrong defenses.

### Most outages in this estate are self-inflicted

Traffic-driven outages — the kind caused by too many simultaneous users hammering a system — require scale that most research-operations software stacks never approach. The GEG panel has a known, bounded population. Webhook payloads arrive at human-research pace, not e-commerce Black Friday pace.

What does arrive constantly is change. The SaaS vendors release updates. Integrations need to be adjusted when a vendor changes an API response field. AI-generated glue code — the webhook handlers, the ETL scripts, the sync jobs assembled with tools like Lovable, Base44, Claude Code, or Cursor — ships fast, changes fast, and often lacks the test coverage that would catch a subtle regression. Every one of those changes is a potential outage trigger.

Incident post-mortems across the software industry consistently show the same pattern: the majority of production incidents trace back to a recent change, not to an unprovoked environmental failure. The change might be a code deploy, a configuration edit, a database migration, a vendor API version bump, or even a manual update to a lookup table someone edits directly in the SaaS admin panel. The form varies; the root cause is the same. Something changed, and the change was not safe.

### Change-driven failure vs. load-driven failure

These two failure modes deserve explicit names because they require different interventions.

**Load-driven failure** happens when demand exceeds capacity: too many requests, not enough database connections, memory exhausted. The remedy is scaling: more instances, caching, rate limiting, load shedding. Early warning comes from metrics: response times climbing, error rates rising, queue depth growing.

**Change-driven failure** happens when a modification to the system — code, config, data schema, or wiring — introduces a defect. The defect might be immediate and loud (the service crashes on startup) or delayed and quiet (a field mapping is wrong, so records accumulate errors that only surface when someone runs a report). The remedy is change discipline: testing before promoting, reviewing before merging, staging environments that look like production, and rollback procedures that are rehearsed before they are needed.

In Interpret's estate, load-driven failure is the rare case. Change-driven failure is the dominant risk. Designing for the wrong enemy wastes effort and leaves the real threat undefended.

### The scariest case: the silent break

The worst failure mode is not the loud one. A crashing service is visible. Someone opens a ticket. Someone investigates. The blast radius is bounded by time-to-detection, and detection is fast because something is obviously wrong.

The worst failure mode is the silent break in a participant PII flow. Consider a sync job that exports panel member records nightly to an analytics database. The job continues to run. It continues to log "success." But a change introduced a field-name mismatch — the source system renamed `participant_age_group` to `age_bracket`, and the export script is now writing nulls into the age field of every record. The job has been "succeeding" for two weeks. The data is quietly degraded. No alert fires, because the job did not fail — it just wrote the wrong thing.

This failure has a detection timeline measured in weeks, not minutes. Its remediation requires auditing what data is corrupted, tracing back to when the mismatch was introduced, and potentially re-running clean exports from backup. If the corrupted data touched a COPPA-regulated cohort — participants under 13 — the scope of the problem expands beyond an operational headache into a compliance conversation.

For an operations owner whose responsibility includes PII safety, vendor relationships, and the integrity of the research the business sells, this is the nightmare scenario. And it is caused by a deploy — a change that went out without the right checks.

### A deploy is not a casual save

A common mental model, especially in teams that use AI coding assistants to ship quickly, is that deploying a change is like hitting "save" in a document editor: fast, low-stakes, instantly reversible if you don't like the result. This model is wrong, and it is dangerous in proportion to how fragile the downstream integrations are.

A deploy is a controlled event with a known, named blast radius. Before it goes out, you should be able to answer: What does this change touch? Which integrations pass data through the modified code? Who are the downstream consumers of that data? If this change introduces a defect, what is the worst-case data impact — and how long before someone notices?

If you cannot answer those questions, the deploy is not ready. Not because bureaucracy demands paperwork, but because the answers tell you where to look if something breaks, how urgently to roll back if it does, and whether the change is even safe to promote out of a staging environment yet.

AI-generated glue code makes this discipline more important, not less. Tools like Lovable, Base44, and Cursor are genuinely useful — they compress development time and let small teams build and iterate fast. But they also produce code that ships before it is fully understood, and they make it easy to iterate so quickly that changes outpace the ability to test them. The faster you can ship, the more consequential change-discipline becomes. Speed without discipline in a PII-handling integration estate is how you get a silent break that runs for two weeks.

---

## The workflow (copy this)

Before any change goes into production in a glue-code estate, ask these five questions out loud — or write them down if the change touches anything participant-facing:

1. **What exactly is changing?** Name the specific code, config, or data structure being modified. If you cannot name it, you are not ready to ship it.

2. **What integrations does this touch?** Trace the data flow: what feeds into the changed component, what flows out of it, and what downstream systems consume its output.

3. **What is the worst-case silent failure?** If this change introduces a subtle defect that does not crash anything, what data would be wrong, and how long before anyone would notice? Name the affected PII type if applicable.

4. **Have I tested this in a place that looks like production?** If you tested it on your laptop with a stub API, that is not sufficient. If you tested it in a staging environment wired to real (or realistic) vendor sandboxes, that is closer.

5. **Can I undo this in under five minutes?** If the answer is no, you need a rollback plan before you deploy, not after something breaks.

These are not gatekeeping questions. They are the minimum situational awareness for a deploy in an estate where the scariest outage is the one nobody detects.

---

## Produce the artifact

Write a one-page fictional post-mortem for an incident at Interpret. The incident must be:

- Caused by a deploy or configuration change (not a traffic spike or vendor outage)
- A **silent** failure — something that continued running and logging success while producing wrong results
- Touching participant PII or a participant-facing flow (incentive payment, profile update, survey routing, etc.)
- Undetected for at least several days

Your post-mortem must cover, in plain language a non-technical operations owner can read:

1. **What changed** — the specific deploy or config edit
2. **What broke** — the exact failure mode (what was wrong, not just "it broke")
3. **Why it was silent** — why no alert fired, why no one noticed immediately
4. **Blast radius** — which data, which participants, which downstream consumers were affected
5. **Time to detection** — how it was eventually discovered
6. **What a safer process would have looked like** — naming at least two concrete steps from the workflow above that would have caught or contained this

Do not use jargon. Write it as if you are handing it to the operations owner who has to present it to a client.

---

## Pitfalls

**"We'll notice if something breaks."** You will not, if the thing that breaks continues to appear to work. The silent failure mode is specifically defined by the absence of obvious signals. Detection requires deliberate instrumentation — record counts, field-level validation, cross-system reconciliation — not passive observation.

**"It was just a small change."** Most production incidents are caused by small changes. Large, high-visibility changes attract scrutiny. Small changes ship with low ceremony and often skip the checks that would catch a regression. The risk is inversely proportional to how much attention the change gets.

**"AI tools write cleaner code than we do."** AI coding assistants produce code with high syntactic correctness and low semantic understanding of your specific data contracts. A tool like Cursor does not know that `participant_age_group` was renamed to `age_bracket` in your CRM last quarter. It will produce code that compiles and runs — and silently produces wrong data.

**"Rollback is always an option."** Rollback of code is straightforward. Rollback of data mutations is not. If a defective deploy has been writing corrupted records for five days, reverting the code stops the bleeding but does not heal the wound. Data remediation is a separate, expensive operation. This is why catching defects before they touch production data matters so much more than having a fast rollback button.

**"Staging is just a box where we test."** Staging is only useful if it looks like production. If your staging environment uses a different version of the CRM API, a different data schema, or stub responses instead of real vendor sandboxes, you can pass staging and still fail in production. Parity is the entire point of staging. A staging environment that does not mirror production gives you false confidence, which is worse than no confidence.

---

## Terms used

**Deploy** — The act of moving a change (code, configuration, or data schema) from a lower environment into a higher one, culminating in production. In this guide, "deploy" is treated as a controlled event with defined blast radius and rollback plans, not a casual file save.

**Blast radius** — The bounded set of systems, data flows, and downstream consumers that could be affected if a given change introduces a defect. Naming the blast radius before deploying is what makes a deploy controlled rather than chaotic.

**Silent failure** — A defect that does not crash a system or trigger an alert, but causes incorrect behavior — wrong data written, records skipped, fields mapped incorrectly — that accumulates undetected until manual inspection or a downstream consumer catches it.

**Glue code** — Integration logic that connects two SaaS systems: webhook handlers, ETL scripts, field-mapping transforms, sync jobs. In Interpret's estate, much of this is AI-generated and changes frequently.

**Change-driven failure** — A production incident whose root cause is a modification to the system — code, config, schema, or wiring — rather than a load or infrastructure event.

**PII flow** — Any data path that carries personally identifiable information about panel participants: names, ages, payment details, behavioral profiles, biometric data. A defect in a PII flow has operational, legal, and compliance dimensions beyond the technical.

**Post-mortem** — A structured retrospective written after an incident, naming root cause, blast radius, detection timeline, and remediation steps. A good post-mortem is a learning artifact, not a blame document.

**Rollback** — Reverting a deploy to the prior state of the code or configuration. Distinct from data remediation, which addresses records already written by a defective deploy.

---

## Going deeper

The ideas in this lesson are foundational to everything that follows in this guide. Rung 2 (The Environment Ladder) introduces the four-stage environment structure that makes "test in a place that looks like production" a concrete, repeatable practice rather than a vague aspiration. Rung 5 (Build Once, Promote Many) formalizes the principle that what you tested must be exactly what you ship, not a rebuilt copy of it. Rung 9 (Rollback as a Button) addresses the limitation named in the pitfalls above — that rolling back code does not undo data damage — and how forward-only migration discipline reduces that risk.

For the operations owner reading this: the mental shift this lesson asks for is from "deploys are how we improve things" to "deploys are the riskiest events we run, and we manage them accordingly." That shift does not slow teams down. Paradoxically, teams that treat deploys seriously ship faster, because they spend less time in the emergency remediation that follows a careless change. The discipline is not overhead — it is the difference between time spent building and time spent explaining to a client why their cohort data is wrong.
