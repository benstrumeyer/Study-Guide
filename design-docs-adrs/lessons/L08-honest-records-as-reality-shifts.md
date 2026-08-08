# L08 — Honest Records as Reality Shifts

> **The twelve-month test:** A doc that looked prescient at month one but quietly diverged from reality by month twelve has not served you — it has misled you.

**Tier:** Advanced  ·  **Lesson handle:** An existing record extended with two specific revisit triggers, plus a superseding record for a decision the team actually changed — referencing the original, stating what changed, without rewriting history.

---

## Intuition

Think of a design doc as a photograph.

When you take a photograph, you capture one instant of light hitting one scene from one angle. The image is an honest record of that moment. Nobody accuses a 1987 photo of a city skyline of being wrong just because the skyline looks different today. The photo is right — for then. The skyline moved on. The photo did not.

Design docs work the same way. When you write "we chose Postgres because our read-to-write ratio is roughly 80/20 and we have one engineer who knows it well," you are capturing the light as it fell on a particular scene in a particular month. That sentence was true. The reasoning was sound. The decision was correct given those conditions.

Then time passes. The read-to-write ratio flips because you added a high-write event pipeline. The engineer who knew Postgres left. A second region went live and cross-region Postgres replication turns out to be painful in ways nobody anticipated. The photo has not changed. The skyline has moved enormously.

Here is where the metaphor gets sharp: you have two failure modes, and they feel opposite but land in the same place.

**Failure mode A** is pretending the photo is still accurate. You leave the original doc untouched, stop referring to it because everyone knows it's stale, but never officially retire it. New engineers read it as ground truth. They make decisions based on it. They are confused when reality doesn't match. They start to distrust all the docs.

**Failure mode B** is editing the original photo to match the new skyline — quietly updating the old doc to remove the embarrassing parts, making it look like you always knew the engineer would leave and the write volume would spike. You erase the historical record. Future engineers cannot see what was understood at the time and why. The doc looks current, but the reasoning is now a lie. When someone eventually asks "why did we think Postgres was right for this?" there is no honest answer in the record.

The craft of rung 8 is a third path: name the conditions that would make the photo obsolete before you take it, so readers know when to stop trusting it. And when those conditions arrive, take a new photo — one that references the old, explains how the light changed, and lets both images coexist as an honest timeline of understanding.

---

## What's actually happening

### The lifecycle of a record

Every design decision exists on a timeline that has at least three phases, and most docs only acknowledge the first.

**Phase 1 — The moment of writing.** The team has a specific problem, specific constraints, specific knowledge. They deliberate. They choose. They write it down. The record is maximally accurate here. It reflects the real tradeoffs as understood by real people with real information.

**Phase 2 — The drift.** The world moves. Load patterns shift. Vendors change pricing. The team gains or loses expertise. External dependencies evolve. A regulatory requirement appears. A second team starts depending on the system. Each of these events pushes the reality of the system further from the reasoning captured in the doc. This drift is invisible — no alarm sounds, no file changes. The doc sits there looking unchanged while the gap between it and reality widens.

**Phase 3 — The reckoning.** Someone reads the doc and acts on it. Or a new engineer asks "why did we do this?" and receives an outdated answer. Or a twelve-month review surfaces how far things have drifted. The reckoning is when the invisible gap becomes visible — usually at the worst possible time, when you need the record most.

Most teams manage only phase 1. Rung 8 is about managing all three.

```mermaid
stateDiagram-v2
    [*] --> Writing
    Writing --> Drift: time passes
    Drift --> Reckoning: someone reads the doc and acts on it
    Reckoning --> [*]

    note right of Writing
        Record is maximally accurate
    end note
    note right of Drift
        Invisible — no alarm sounds,
        no file changes
    end note
    note right of Reckoning
        The gap becomes visible,
        usually at the worst time
    end note
```
*Most teams manage only phase 1 — drift and reckoning happen unwatched.*

### The forward half: revisit triggers

A revisit trigger is a specific, observable condition you name in the doc at writing time that should prompt the team to reopen the decision.

The word "specific" is doing heavy lifting in that sentence. A trigger like "if circumstances change" is not a trigger — it is a platitude. It fires for everything and therefore for nothing. A trigger like "if our p95 write latency sustained over 30 days exceeds 50ms" is a trigger. It is observable. It is unambiguous. It fires only when the named condition actually occurs.

Good revisit triggers have three properties:

**Observable.** You can check whether the condition has occurred without interpretation. "If we add a second region" is observable — either you have a second region or you don't. "If the system feels slow" is not observable. Different people will give different answers on whether the system "feels slow," and the trigger will silently misfire in both directions.

**Causal.** The trigger should name a condition that actually breaks the reasoning of the decision. If you chose your message queue because it handles up to roughly ten thousand events per second and your workload stays well under that, the trigger is "if sustained throughput approaches that ceiling." The trigger is causal because exceeding the capacity assumption is exactly the condition under which the choice needs revisiting.

**Finite in number.** A doc with twelve revisit triggers is a doc that nobody will maintain. Two or three is the right number. Force yourself to name only the conditions that would genuinely collapse the reasoning — not every possible future that might be vaguely relevant.

Here is what a concrete revisit trigger block looks like in practice:

```
## Revisit Triggers

Reopen this decision if ANY of the following occur before the next planned review:

1. **Write volume threshold:** If sustained daily write volume exceeds [threshold] for more than 30 consecutive days, the read-optimized justification no longer holds.
2. **Second region:** If we deploy to a second geographic region, the cross-region replication tradeoffs must be re-evaluated against this choice.
```

Notice the structure: a named condition, a causal explanation of why that condition breaks the reasoning. A reader encountering the doc six months later can scan this block and immediately know whether the doc is still valid or whether one of the triggers has fired.

Revisit triggers serve another function beyond maintenance: they make your reasoning legible. They force you, at writing time, to articulate which assumptions your decision rests on. "If write volume grows" reveals that your decision assumed a predominantly read workload. Making that assumption explicit is valuable even if the trigger never fires — it tells readers what the decision is actually betting on.

### The backward half: honest supersession

When a revisit trigger fires — or when you revisit a decision for any reason and conclude it needs to change — you do not edit the old record. You write a new one.

The new record is called a superseding record. It references the original by number or identifier, states what changed in the world since the original was written, explains why the prior reasoning no longer holds given those changes, and documents the new decision.

The original record's status is updated to "Superseded by ADR-042" (or whatever identifier). The text of the original record does not change. Both records now coexist in the archive.

```mermaid
flowchart TD
    A[Revisit trigger fires] --> B[Write new superseding record]
    B --> C["Update original record's status field only<br/>(Superseded by ADR-042)"]
    B --> D["New record references original,<br/>states what changed in the world"]
    C --> E["Original text stays unmodified"]
    D --> F[Both records coexist in the archive]
    E --> F
```
*The old photo is never retouched — only its status label changes.*

This feels counterintuitive to people who have been trained to keep documentation "up to date." The instinct is to go fix the old doc so readers don't get confused by outdated information. Resist this instinct. The instinct is wrong for several reasons that compound.

**Reason 1: You cannot fix the old doc without rewriting history.** The old doc was accurate at the time it was written. If you edit it to reflect current reality, you are changing a statement that was true into a statement that is currently true, while erasing the evidence that it was ever different. Future readers cannot tell whether the doc was always this way or whether it evolved. The historical record is destroyed.

**Reason 2: The reasoning in the old doc is often still instructive.** Understanding why you chose Postgres three years ago — and what conditions made that choice reasonable — is genuinely valuable when you are deciding whether to migrate away from it. If you silently update the doc to say you always intended to use CockroachDB, you have erased the context that makes the current decision legible.

**Reason 3: Silent edits destroy trust.** When engineers discover that accepted records have been edited after the fact, they stop trusting all records. If this doc was quietly changed, which other ones were? The whole archive becomes suspect. Immutability of accepted records is the foundation that makes the archive trustworthy.

A superseding record has a simple structure:

```
# ADR-042: Migrate primary datastore from X to Y

Status: Accepted — 2025-09-15
Supersedes: ADR-018 (adopted 2024-06-01)

## What changed in the world

[Specific conditions that fired since ADR-018 was written]

## Why the prior reasoning no longer holds

[Explicit connection between the changed conditions and the assumptions that grounded ADR-018]

## The new decision

[What the team decided and why, given current conditions]

## Consequences

[What this change costs and what it gains]
```

The key discipline is in the "What changed in the world" section. This is where teams most often slip into vagueness or revisionist framing. The honest version says: "Write volume crossed our stated threshold in July. The engineer with deep Postgres knowledge left in August. Cross-region replication has required three on-call incidents since we opened the EU region." The revisionist version says: "We have grown and our requirements have evolved." The revisionist version could have been written before anything happened. It tells readers nothing. The honest version gives readers the actual history.

### Why preserving wrong-then-corrected history matters

There is a temptation to view superseded decisions as embarrassments — evidence that the team was wrong. This gets the epistemology exactly backwards.

A superseded decision is evidence that the team was paying attention. The decision was right when it was made. The world changed. The team noticed, revisited, and updated. This is not a failure of judgment. This is the system working correctly.

The alternative — never superseding anything, or silently editing instead of superseding — produces one of two artifacts. Either a team that never changed its mind regardless of what the world did (brittle), or a team whose records show a suspiciously clean record of always being right from the beginning (dishonest). Neither is a team you want to work with.

The true record — including the wrong bets, the assumptions that didn't hold, the decisions that were reasonable and then obsolete — is an enormous asset for any team doing retrospectives, onboarding new engineers, or preparing to make the next major architectural change. "We went down this road before, here is why it made sense then, here is what broke the reasoning, here is what we did instead" is exactly the kind of institutional memory that prevents teams from making the same mistake twice under different labels.

### The failure mode: silent divergence

Silent divergence is the accumulation of small, unacknowledged gaps between what the records say and what the system actually does. It happens slowly, without any individual decision that is obviously wrong, and it ends somewhere very bad.

The mechanism looks like this. A team writes solid records for two years. Then one record gets stale — a trigger fires but nobody writes the superseding record because the sprint is full and the decision seemed obvious and everyone on the current team knows what the real situation is. That's one stale doc. No immediate harm.

Six months later, a second record diverges. Then a third. Each one individually seems minor. The team knows the real state of things. The docs are just a bit behind.

Then a new engineer joins. Or the team turns over. Or a senior engineer who "just knows" how the system actually works leaves. Now the records are the only artifact of reasoning, and several of them are wrong. The new engineer makes a decision based on a stale record. Something breaks. Someone investigates and discovers the record was wrong. Now the new engineer — and everyone watching — has learned that the records cannot be trusted.

This is the critical contagion point. One discovered stale record contaminates trust in all records. The rational response, from any individual engineer's perspective, is to stop relying on the records as authoritative. They start asking around instead. They maintain their own informal notes. The records get fewer readers, which means fewer people notice when they diverge further, which means more stale records accumulate, which means trust continues to erode.

The team has, by this road, arrived back at rung 2 — the document-nothing failure mode — but by a longer and more demoralizing path. They did the work of writing the records. They just didn't do the maintenance. The cost was the same as never writing them, but they burned more time and more trust getting there.

The antidote is not perfect maintenance. Perfect maintenance is a fantasy. The antidote is honest maintenance: a culture where superseding a decision is as normal and unstigmatized as making one, where stale records are acknowledged and classified rather than silently tolerated, and where the explicit goal is "honest enough to be worth reading" rather than "perfectly current."

### Auditing stale records: three classifications

A periodic record audit — quarterly, semi-annually, whatever frequency fits your team — produces a classification of every record in the archive into one of three states.

**Still valid.** The record reflects current reality. The assumptions it rests on are still intact. The triggers have not fired. A reader encountering this record today would be correctly informed. No action needed except possibly confirming the triggers are still the right ones.

**Needs superseding.** The decision or its reasoning has changed in ways that matter. Someone should write a superseding record this sprint. The old record gets its status updated to reflect that supersession is in progress. This is not a crisis — it is the normal cycle working.

**Safe to deprecate.** The record covers a decision that is no longer relevant — the system it governed has been decommissioned, the feature was removed, the context no longer exists. Deprecating a record is different from superseding it: deprecation signals "this is no longer applicable" rather than "this has been replaced with a better decision." The record should be marked deprecated and archived rather than deleted — the history of why the system existed and what governed it during its lifetime is still part of the record of the organization.

The audit is most valuable when it is lightweight. A spreadsheet or a simple table works. File name, decision summary, date written, status (still valid / needs superseding / deprecate). Run through the list in a meeting, update statuses, assign superseding records to owners. This does not need to take more than an hour for a corpus of twenty or thirty records.

```mermaid
flowchart TD
    A[Record in archive] --> B{"Trigger fired, or<br/>review date passed?"}
    B -->|No| C[Still valid]
    B -->|Yes — decision or reasoning changed| D[Needs superseding]
    B -->|Yes — context no longer exists| E[Safe to deprecate]
```
*The audit's only job is to sort each record into one of these three bins.*

### Sustainable maintenance

The maintenance burden is where most good intentions die. Teams agree in principle that records should be kept honest. They design elaborate review processes — monthly audits, quarterly retrospectives, annual deep dives. They execute once with great enthusiasm. Then the sprint fills up, the audit slips a month, then another, and the whole maintenance rhythm quietly collapses. The records drift. The failure mode proceeds as described above.

The sustainable version of record maintenance is deliberately light. It needs to be light enough to actually happen, repeatedly, under normal sprint pressure.

The single most important maintenance act is writing the superseding record promptly when a trigger fires. Not eventually. Not after the sprint clears. When the trigger fires. The superseding record does not need to be long — it needs to be honest. A page that says "ADR-018 is superseded. Here is what changed. Here is why the old reasoning fails. Here is the new decision." That is enough. The effort is low. The value is high. Doing it promptly means the context is fresh — the people who made the new decision are available, the reasons are clear, the history is easy to reconstruct.

Revisit triggers are the mechanism that makes "promptly" possible. Without triggers, you have to rely on someone noticing that a record has drifted — which requires comparing the record to reality, which requires someone to read the record, which happens rarely. With triggers, the condition itself is the alarm. When write volume crosses the threshold, the trigger fires. Someone on the team notices. The superseding record gets written. The maintenance happens because the system surfaced the need, not because someone remembered to check.

The goal is not a perfectly current archive. No living system has one. The goal is an archive that is honest enough to be worth reading — where readers can trust that records marked "still valid" have actually been checked recently, where superseded records exist for decisions that changed, and where the status on each record means something real.

---

## The workflow (copy this)

**Step 1: At writing time, draft the revisit trigger block.**

Before you finalize any design doc or ADR, add a "Revisit Triggers" section. Force yourself to name two or three specific, observable, causal conditions that would collapse the reasoning of this decision. Write them as complete sentences. Include both the condition and the causal link — why does this condition break the decision?

Resist triggers that are too broad ("if the team grows significantly") or too vague ("if performance degrades"). Rewrite until each trigger could be evaluated as true or false by any engineer on the team without interpretation.

**Step 2: At writing time, set a review date.**

Even if no trigger fires, decide when this record should be checked regardless. Six months is a reasonable default for fast-moving systems. Twelve months for more stable ones. Add it as a field in the record header. This is the backstop — the trigger-based maintenance handles known risks, but the review date catches the unknown-unknowns.

**Step 3: When a trigger fires, act promptly.**

The trigger firing is the signal to start a superseding record, not to finish the sprint first. Capture the context while it is fresh. Note exactly which condition occurred, when, and who noticed. This becomes the "what changed in the world" section of the superseding record.

**Step 4: Write the superseding record honestly.**

Open a new file. Give it the next sequential identifier. Populate: status (Accepted, with date), supersedes (reference to old record), what changed in the world (specific, honest), why the old reasoning fails (causal, not vague), the new decision, and its consequences.

Do not write the superseding record as a vindication of the new decision. Write it as a report: these were the conditions, this is what the team decided, these are the tradeoffs accepted. Future readers will evaluate it on its own terms.

**Step 5: Update the original record's status — only.**

Go to the original record and change only the status field: "Superseded by ADR-042, 2025-09-15." Do not touch anything else. The reasoning, the options considered, the context, the decision — all of it stays exactly as written. If the original decision now looks embarrassing or wrong, good. That is what honest history looks like.

**Step 6: Run a periodic audit.**

On whatever cadence fits your team — quarterly is usually achievable — walk through the archive and classify each record: still valid, needs superseding, or safe to deprecate. The audit is a triage, not a deep review. For each record: have any triggers fired? Is the review date past? Does the summary still match what the system actually does? Assign owners to any records that need superseding.

**Step 7: Deprecate, don't delete.**

When a system is decommissioned or a decision is no longer applicable, mark the record deprecated and move it to an archive section or folder. The record stays readable. Its history is preserved. Future engineers doing "why did we ever build X?" archaeology will thank you.

---

## Produce the artifact

### Part A — Revisit trigger block (add to existing record)

```markdown
## Revisit Triggers

Reopen this decision if ANY of the following occur before the next scheduled review:

1. **[Condition name]:** If [specific, observable condition], the [assumption this decision rests on]
   no longer holds. Expected signal: [where or how this condition becomes visible].

2. **[Condition name]:** If [specific, observable condition], the [tradeoff accepted here]
   changes materially. Expected signal: [where or how this condition becomes visible].

**Scheduled review date:** [DATE — typically 6 or 12 months from adoption]

*If neither trigger fires and the review date passes, run a 15-minute check:
 confirm assumptions still hold, update status to "Reviewed [date]", adjust review date.*
```

### Part B — Superseding record template

```markdown
# ADR-[NNN]: [Short title describing the new decision]

**Status:** Accepted — [DATE]
**Supersedes:** ADR-[OLD-NNN] ([one-line summary of superseded decision], adopted [DATE])
**Authors:** [names]

---

## What changed in the world

[Describe the specific conditions that have changed since the original record was written.
Be concrete. Name dates, numbers, events where possible. Avoid vague summaries like
"requirements evolved" — state what actually changed.]

- [Condition 1: specific, dated if possible]
- [Condition 2: specific, dated if possible]
- [Condition 3: specific, dated if possible]

## Why the prior reasoning no longer holds

[Connect each changed condition to the specific assumption in ADR-[OLD-NNN] that it breaks.
Do not disparage the original decision — it was right given the conditions that held then.
Explain why those conditions no longer hold now.]

The original decision rested on [assumption]. [Condition 1] means [how that assumption fails].
[Continue for each relevant changed condition.]

## The new decision

[State the new decision clearly. If this is an ADR, follow the canonical form: context,
decision, status. If this is a design doc, state the chosen approach and why.]

## Consequences

**Gains:** [what this decision improves or enables]
**Costs:** [what this decision requires, forecloses, or accepts as a known risk]
**Open questions:** [what remains to be resolved — name an owner and a date if possible]

---

*ADR-[OLD-NNN] status has been updated to: Superseded by ADR-[NNN], [DATE].
The text of ADR-[OLD-NNN] has not been modified.*
```

### Part C — Audit triage table (use in periodic audit)

```markdown
| Record | Summary | Adopted | Triggers fired? | Review date passed? | Status | Action |
|--------|---------|---------|-----------------|---------------------|--------|--------|
| ADR-018 | Chose Postgres for primary store | 2024-06 | Yes (write vol) | Yes | Needs superseding | Assign to @owner |
| ADR-022 | Event queue: Kafka over RabbitMQ | 2024-09 | No | No | Still valid | Confirm triggers, extend review date |
| ADR-011 | Auth via internal service (decommissioned) | 2023-11 | N/A | N/A | Deprecate | Move to /archive |
```

---

## Pitfalls

**Pitfall 1: No triggers written — the doc rots silently.**
The tell: the record has no "Revisit Triggers" section, or has one that says only "if the system grows." No one knows when to reopen it. The record stays marked "Accepted" indefinitely regardless of what the world does. Engineers either over-trust it (acting on stale reasoning) or give up on it (maintaining informal knowledge instead).
Fix: Add the triggers at the moment of writing, not after. Make it part of the template. If you are retrofitting triggers to an existing record, think hard about what conditions the decision rests on — those are your triggers.

**Pitfall 2: Editing accepted records to hide being wrong.**
The tell: an accepted record has been edited after adoption with no note in the status line, or the edit timestamp is months after the adoption date, or the record now reads as prescient in ways that seem too clean. The original reasoning has been quietly revised to match current reality. The immutability contract has been broken.
Fix: Establish a team norm: accepted records are never edited for substance. Status updates and minor typo corrections are acceptable; content changes are not. If the record needs to change, write a superseding record. The discomfort of having the wrong reasoning visible in the archive is the cost of honest history. Pay it.

**Pitfall 3: Triggers too vague to fire.**
The tell: triggers like "if our scale changes," "if the team grows," or "if the performance isn't meeting needs." These trigger for everything and therefore for nothing. Any engineer can rationalize that the condition has or hasn't been met depending on what they want to conclude. The trigger provides false comfort — it exists in the doc but cannot actually be evaluated.
Fix: Every trigger should pass this test: could two engineers on the team, independently, evaluate this trigger and agree on whether it has fired? If not, rewrite it until it can. Quantify where possible. Name the observable signal explicitly.

**Pitfall 4: Hoarding stale docs nobody trusts.**
The tell: the archive has dozens of records, many of them obviously outdated (they reference systems that no longer exist, teams that have changed names, decisions that everyone knows were reversed). Nobody cites the archive anymore. New engineers are told to "ask around" rather than read the docs. The archive exists but is not used.
Fix: Run an audit. Classify records into still valid, needs superseding, safe to deprecate. Deprecate the ones that are no longer applicable. Write superseding records for the ones that need them. Visibly cleaning the archive signals to the team that the remaining records can be trusted — that when a record says "Accepted" it means something.

**Pitfall 5: Maintenance so heavy it gets abandoned.**
The tell: the team built an elaborate review process — monthly in-depth record reviews, formal sign-off cycles, required re-approvals. It ran for two sprints. Then it got skipped once, then again, and now nobody touches it. The process was designed for a team that had record maintenance as a primary job, not a side responsibility.
Fix: Design maintenance to be as light as possible while still being honest. The minimum viable process: write the superseding record promptly when a trigger fires; run a lightweight audit once or twice a year. That is enough. The review date and the triggers do the work of surfacing what needs attention — the human effort is just responding to what they surface.

**Pitfall 6: Deprecating instead of superseding when the reasoning is still instructive.**
The tell: a decision was reversed, so the team marks the old record deprecated rather than superseded. The new decision exists somewhere (maybe as a ticket comment, maybe in someone's memory, maybe as an unlinked doc), but there is no record that references the old reasoning and explains what changed. Engineers who later ask "why did we change this?" have no path back to the original context.
Fix: If a decision was genuinely superseded — the reasoning changed because the world changed — write a superseding record even if the original system is being decommissioned. Deprecation is for records where the context has entirely ceased to exist. Supersession is for records where the reasoning evolved. When in doubt, supersede. The extra page is cheap. The lost context is expensive.

---

## Terms used

- **Revisit trigger:** A specific, observable condition named in a record at writing time that should prompt the team to reopen and evaluate the decision. A good trigger is causal (connected to the assumptions of the decision), observable (evaluable without interpretation), and finite in number.

- **Supersession:** The act of replacing an accepted record with a new record that references the original, states what changed in the world, explains why the prior reasoning no longer holds, and documents the new decision. The original record's text is not modified; only its status field is updated.

- **Stale record:** A record whose stated reasoning or decision no longer reflects the actual state of the system, but which has not been formally superseded or deprecated. Stale records are the primary vector for doc-reality divergence.

- **Doc-reality divergence:** The accumulated gap between what the records say about a system and what the system actually does or why it does it. Divergence is gradual, invisible, and self-reinforcing — each stale record makes the archive less trustworthy, which reduces readership, which allows more records to go stale unnoticed.

- **Audit (of records):** A periodic review of the record archive that classifies each record as still valid, needs superseding, or safe to deprecate. The output is a triage table and a set of assigned actions, not a deep re-evaluation of every decision.

- **Deprecation:** Marking a record as no longer applicable — typically because the system or context it governed has ceased to exist. A deprecated record is archived, not deleted. Deprecation is distinct from supersession: deprecation ends relevance, supersession transfers reasoning.

- **Living document:** A document that is expected to be updated continuously as circumstances change. Design docs and ADRs are deliberately not living documents — they are immutable records that are superseded rather than edited. Calling a design doc a "living document" usually signals an intention to avoid the discipline of formal supersession.

- **Immutability:** The property of accepted records that their content does not change after adoption. Immutability is what makes the archive trustworthy — a reader can rely on the record reflecting what was actually decided at the time it was written.

- **Twelve-month review:** A point-in-time check of whether a record's reasoning still holds approximately one year after adoption. The review either confirms the record as still valid (updating the review date) or initiates a supersession process.

- **Proposed / accepted / superseded status:** The status lifecycle of a record. "Proposed" means under review. "Accepted" means the decision was ratified and the record is the canonical statement of that decision. "Superseded" means a new record has replaced this one; the superseded record includes a reference to its successor.

---

## Going deeper

**Read:**
- Michael Nygard's original ADR essay (available as a GitHub gist under "documenting architecture decisions") establishes the core principle of supersession over editing and the single-responsibility constraint. It is short and worth reading verbatim.
- The Architecture Decision Records GitHub organization (adr.github.io) maintains templates — the Nygard template, the MADR template, and others — each with slightly different conventions around triggers and status. Reading them side by side clarifies what each convention optimizes for.
- Any retrospective writing on large-scale system migrations will surface the cost of doc-reality divergence, often described as "we didn't have a clear record of why we made the original choice, which made the migration much harder to scope and explain to stakeholders." Look for migration post-mortems from organizations that publish engineering blogs.

**Practice:**
- Take one existing accepted record from your team's archive (or an ADR you have written personally). Read it cold. Without checking any other source, write down: what assumptions does this decision rest on? What conditions would falsify those assumptions? Now compare what you wrote to any triggers the record contains. If the record has no triggers, you have just written them — add them. If the record already has triggers, evaluate whether yours and the record's align.
- Find a decision in your system that was reversed or modified in the past year. Locate any record that governed the original decision. Write the superseding record for it, even retroactively. Practice the "what changed in the world" section — making it concrete and honest rather than vague.

**Bridge to rung 9:** Rung 8 treats honest record-keeping as a personal discipline — something one engineer does on one decision. But at any non-trivial scale, the discipline breaks down unless it is embedded in a practice the whole team shares. Who decides when a trigger has fired? Who writes the superseding record — the original authors, or the team making the new decision? Where do records live so that triggers are actually visible when the condition occurs? How do you onboard new engineers into the norm of immutability? Rung 9 is about designing the practice itself: the lightweight process, the norms, the tooling, and the cultural diagnosis that makes honest records survivable at team scale rather than dependent on one careful engineer.
