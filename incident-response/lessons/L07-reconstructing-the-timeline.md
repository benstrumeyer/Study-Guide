# L07 — Reconstructing the Timeline

> **Once the fire is out, understanding begins**: and the only foundation worth building on is a factual timeline reconstructed from evidence, not from the shaken memories of exhausted engineers.

**Tier:** Advanced  ·  **Lesson handle:** A timeline for one incident sourced from named evidence types, with timestamps on the six load-bearing moments, explicit computation of time-to-detect / time-to-mitigate / time-to-resolve, and two sentences identifying the longest gap and what it points at investing in — every entry written in neutral, at-the-time language.

---

## Intuition

In the hours after a plane crash, the investigators do not sit down with the surviving crew and ask, "So, what do you think happened?" They pull the flight data recorder. They retrieve the cockpit voice recorder. They gather the air traffic control transcripts, the maintenance logs, the weather data, the radar track, and the NOTAM records. They lay all of it on a table and build a minute-by-minute reconstruction of every recorded parameter from pushback to impact. Only then — after the factual spine is established — do they begin asking why.

The reason is not that pilots lie. It is that human memory under stress is reconstructive, not reproductive. When something catastrophic happens, your brain does not play back a recording; it reassembles a plausible story from fragments, shaped by what you believed was happening at the time, what you later learned, and what your nervous system needed to be true. The captain may genuinely remember noticing an unusual vibration twenty minutes before the event. The black box may show that the vibration appeared six seconds before impact. Both reports are sincere. Only one is evidence.

Incident response runs the same risk. After a painful outage, the engineer who rolled back the deploy will remember the sequence of events in a way that justifies their decisions. The engineer who escalated late will remember the signals as more ambiguous than they were. The manager who approved the late-night deploy will remember the risk discussion as more thorough than it was. None of these people are bad actors. They are all humans with stressed, reconstructive brains.

Your job at Rung 7 is to become the flight data recorder: pull the real tapes, establish what actually happened and when, and build a timeline that will survive scrutiny from someone who was not in the room. That timeline is not a narrative. It is not an essay. It is a spine — a sequence of timestamped, evidence-tagged facts — on which every subsequent analysis depends.

---

## What's actually happening

### Why memory is not a source

The moment an incident ends, the evidence starts degrading in two different ways simultaneously.

The first is technical. Log rotation begins. Chat threads fill up with new messages. Dashboard retention windows start counting down. On-call records may only be retained for a certain period. If you wait two weeks to write the timeline, some of the primary evidence may simply be gone.

The second is psychological. Every person who was in the incident is unconsciously revising their mental model of it. This is not deception — it is consolidation. Overnight, the brain sorts recent events into long-term memory, and the sorting is lossy. Events that felt significant get amplified; events that didn't register at the time get dropped. By the next morning, the on-call engineer's recollection of "when things started feeling wrong" may have shifted by thirty or forty minutes, and they have no way of knowing it shifted because the revised version feels just as vivid as the original.

The practical implication is straightforward: gather evidence immediately after the incident is resolved, before the logs age out and before memories consolidate. The timeline can be written the next day. The evidence must be captured today.

### What counts as evidence

Not all sources are equally reliable, but all of them are more reliable than memory. The standard evidence types for a software incident timeline are:

**Deployment and change records.** Your CI/CD system logged exactly when a deploy started, when it finished, and what commit hash it contained. Your feature flag service logged when a flag was toggled, by whom, and at what value. Your configuration management system logged when a change was pushed. These records are almost always timestamped to the second and are not subject to human revision.

**Alerting and paging records.** Your monitoring system logged when an alert fired, what its threshold was, and what its severity was. Your paging system logged when the page was sent, when it was acknowledged, and by whom. These records tell you exactly when detection happened, which is one of the most important measurements in the whole postmortem.

**Observability data.** Dashboard screenshots with timestamps, exported metric series, distributed trace spans, log search results with time ranges — these tell you when the system's behavior actually changed, which is often earlier than detection. They are your best tool for finding the began moment.

**War room and chat history.** Slack, Teams, or whatever coordination tool you used keeps a verbatim transcript with per-message timestamps. This is where you will find the moment the IC was declared, the decisions that were made, the rollback command that was run, the "it looks better" message that marked mitigation. It is also a primary source for contributor attribution — who said what when — which matters for understanding why certain decisions happened when they did.

**Runbook and ticket records.** If your team uses a ticket or incident management tool, it may have automatic timestamps for status changes, severity changes, and action items opened during the incident. These are secondary corroboration.

**Commit history.** Git logs tell you when code was merged and what it changed. If a deploy was rolled back, git tells you exactly what the delta was.

The discipline is simple: for every entry in your timeline, write down which evidence type it came from. Not just "14:02 — deploy completed" but "14:02 — deploy completed (CI/CD deploy log, job #4421)." That citation is what distinguishes a timeline from a story.

A single entry, once you strip it to its load-bearing fields, looks like this:

```json
{
  "timestamp": "2026-08-07T14:02:00Z",
  "event": "Deploy #4421 completed",
  "evidence_source": "CI/CD deploy log, job #4421",
  "contributing_factors": ["CF-1: alert threshold"]
}
```

### The six load-bearing moments

A complete incident timeline must mark six specific moments. These are not the only entries — you will have many more — but these six are the ones the postmortem will compute from and reason against.

**Began.** When did the system first diverge from normal behavior, as evidenced by observability data? This is often before anyone noticed anything. It may be the moment a bad deploy finished. It may be the moment a slow memory leak crossed a threshold. It may be the moment an upstream dependency started returning elevated error rates. The began moment is almost never when the alert fired — it is earlier, sometimes much earlier. You find it by looking backward from the first alert into your metric history.

**Detected.** When did something — a monitor, a synthetic test, a customer report, an engineer noticing — first register that something was wrong? This is when the incident entered the visible world. The gap between began and detected is your time-to-detect, and it is one of the most actionable numbers the postmortem will produce.

**Declared.** When was the incident formally opened — a severity assigned, an IC named, a war room created? This may be seconds after detection if your team has tight reflexes, or it may be minutes or tens of minutes later if the first responder spent time investigating alone before pulling others in. The declared moment is when the coordinated response clock started.

**Key decisions and actions.** These are the significant moves during the response: the rollback command was issued, the feature flag was disabled, the database replica was failed over, the IC decided to escalate severity, the change freeze was lifted. You may have a dozen of these. Each should carry a timestamp and a citation.

**Mitigated.** When did user-visible harm stop, even if the system was not yet fully healthy? This might be the moment a rollback completed and error rates returned to baseline. The gap between detection and mitigation is your time-to-mitigate.

**Resolved.** When was the system genuinely healthy again — all signals green, the incident closed, the team stood down? The full span from began to resolved is your time-to-resolve.

### The began-versus-detected gap: a concrete illustration

Consider a common scenario. A deploy goes out at 14:02 on a Tuesday afternoon. The service handles moderate traffic until about 14:40, when the afternoon traffic peak begins to build. At that point, a subtle memory issue introduced in the deploy starts manifesting under load: error rates climb from 0.1% to 2%, latency spikes. An alert fires at 14:52 — ten minutes after the issue became visible, fifty minutes after the deploy that caused it.

A careless timeline writer might record: "14:52 — alert fired for elevated error rate." That is not wrong, but it is incomplete. A careful timeline writer notes:

- 14:02 — Deploy #4421 completed. (CI/CD log)
- 14:40 — Error rate began climbing from 0.1% baseline. (Metric export, error_rate_5xx dashboard)
- 14:52 — P2 alert fired: error_rate_5xx > 1% for 5 minutes. (Alerting system log)
- 14:53 — Page acknowledged by on-call engineer. (Paging system log)

Now the postmortem can compute: time-to-detect from began (14:40) to detected (14:52) is twelve minutes. And it can immediately ask: why did it take twelve minutes for the alert to fire when the metric was clearly elevated? The answer is buried in the alert configuration: the alert threshold required the metric to be above 1% for five consecutive minutes before paging. That five-minute confirmation window — probably added to reduce flaky alerts — is costing twelve minutes of detection time every time this class of issue occurs.

That is actionable. You cannot find it without the began moment, which you cannot find without going back to the observability data rather than trusting your memory of "when things started going wrong."

### The three intervals and what each indicts

The three computed intervals are not just interesting numbers. Each one points at a specific part of your system and asks whether it is fit for purpose.

**Time-to-detect (began to detected).** A long time-to-detect says: our monitoring did not see this quickly enough. The contributing factors might be a missing alert, an alert with too-high a threshold, a confirmation window that's too long, a metric that is the wrong proxy for user impact, or a category of issue that produces no metrics at all (silent failures, data corruption). When time-to-detect is long, the investment goes into observability and alerting.

**Time-to-mitigate (detected to mitigated).** A long time-to-mitigate says: once we knew something was wrong, it took us a long time to stop the bleeding. The contributing factors might be unclear runbooks, slow deployment pipelines (rollback takes twenty minutes because the pipeline is slow), missing tooling (no way to disable a feature without a full deploy), unclear ownership (responder spent fifteen minutes finding the right person to call), or insufficient IC training (no one took the wheel and the response was chaotic). When time-to-mitigate is long, the investment goes into runbooks, tooling, and process.

**Time-to-resolve (began to resolved).** This is the full span of user harm and engineering disruption. It is the number that a CTO or VP will ask about, and it is the product of both of the above intervals plus whatever cleanup happened between mitigation and genuine resolution. By itself it is less actionable than the sub-intervals, but it is the headline and the first question to answer when reporting upward.

The key insight is that a long total time-to-resolve can mean two completely different things depending on where the time was spent. An incident where detection took two hours but mitigation took ten minutes has a very different fix than an incident where detection took five minutes but mitigation took three hours. Collapsing to the single headline number loses that distinction.

```mermaid
flowchart LR
    Began["Began<br/>14:02"] --> Detected["Detected<br/>14:52"]
    Detected --> Mitigated["Mitigated<br/>15:10"]
    Mitigated --> Resolved["Resolved<br/>16:00"]
    Began -.->|"time-to-detect: 50m"| Detected
    Detected -.->|"time-to-mitigate: 18m"| Mitigated
    Began -.->|"time-to-resolve: 118m"| Resolved
```
*Which interval is longest — not the total — tells you where to invest: a long time-to-detect indicts monitoring, a long time-to-mitigate indicts tooling and process.*

### Contributing factors as distinct threads

The phrase "root cause" is deeply embedded in engineering culture, and it is deeply misleading. It implies that there is a single causal thread that, if you pull hard enough, you will find at the bottom of the incident, and cutting that thread will prevent recurrence. Real incidents almost never work that way.

What actually happens is that several independent conditions — each of which might be benign on its own — line up in a way that produces harm. The deploy had a memory issue, yes. But also: the alert threshold was calibrated for a different traffic level. And also: the runbook for memory issues had not been updated after the architecture changed. And also: the on-call engineer was new and had never handled this service before. And also: the escalation path was unclear because a team had reorganized two weeks earlier. Remove any one of these conditions and the incident might have been minor or self-corrected. All of them together produced an hour-long P1.

In the timeline, you represent this by tagging each entry with one or more contributing factor labels. An entry might be tagged [CF-1: alert threshold] because that is the factor it illuminates. Another entry might be tagged [CF-2: runbook gap]. At the end of the timeline, you list the contributing factors explicitly, one per line, each described in a sentence. This prevents the natural human tendency to collapse the story into a single triumphant root cause — usually whichever factor was most dramatic or whichever person involved in it is least popular.

The contributing-factor list is not the place for action items. It is a factual claim: these are the conditions that combined to produce this incident. Action items come later, in the postmortem proper (Rung 8).

### Neutral language: what was known at the time

This is the single hardest discipline in timeline writing, and it is the one most often violated.

Hindsight bias is the illusion that the correct action was obvious all along. Once you know the outcome, all of the signals that led to it seem clear and unambiguous in retrospect. The memory leak that caused the incident was "obviously" a performance regression that "should have been" caught in load testing. The engineer who acknowledged the page and then spent twenty minutes investigating before escalating "should have seen" that the error rate was climbing fast enough to warrant immediate escalation.

The moment you write the word "should" in a timeline, you have imported hindsight. You are describing what a person with full knowledge of the outcome would have done, and measuring the actual person against that impossible standard. That is not analysis. It is prosecution.

Neutral language describes what happened and what was known at the time. The difference looks like this:

Hindsight language: "14:58 — On-call engineer should have escalated immediately given the error rate trajectory."

Neutral language: "14:58 — On-call engineer began investigating error rate spike. Metric showed 2% error rate, trending upward. Escalation threshold in runbook: 5%. (War room log, runbook v4)"

The neutral version records what happened, what data was available, and what the process said to do. It does not editorialize. It invites the postmortem to ask: was the escalation threshold appropriate? Was the runbook accessible? Was the metric the right one to watch? Those are questions that lead to fixes. "Should have escalated" leads nowhere except to someone feeling bad.

The test for neutral language is simple: could this entry have been written at that moment, by someone who did not yet know how the incident would end? If yes, it is neutral. If it contains information that was only available after the fact, it is not.

---

## The workflow (copy this)

Follow these steps in order. Do not skip to step 3 before completing step 1 — you will find that you start writing from memory and then cannot remember where you got each fact.

**Step 1: Gather evidence immediately.**
Before the war room is archived and while the logs are fresh, pull and save: CI/CD deploy logs for the relevant deploy(s), alerting system logs for the relevant time window, paging records, war room / chat export, dashboard screenshots or metric exports spanning T-2h to T+1h from the incident window, commit history for any rolled-back changes, and any runbook or ticket status-change history. Store all of this somewhere stable — a shared document, an incident folder — before writing a single word of the timeline.

**Step 2: Locate the began moment.**
Go to your metric history. Start from the moment the first alert fired and look backward. Find the earliest point at which any metric diverged from its normal range. Mark that timestamp and cite the metric and dashboard. This is your began timestamp, and it is almost always earlier than your team's instinct.

**Step 3: Lay out all evidence entries chronologically.**
Take every piece of gathered evidence and create one row per discrete event: a deploy finishing, an alert firing, a page acknowledgment, a message in the war room, a command executed, a flag toggled. Give each row a timestamp and a citation. Do not filter yet. Do not decide what is important yet. Just get every timestamped event into the table.

**Step 4: Mark the six load-bearing moments.**
In your table, mark each of the six moments explicitly: began, detected, declared, each key decision/action, mitigated, resolved. If you cannot find a timestamp for any of these from evidence — only from someone's memory — note that explicitly: "Approx. 15:22 (memory — no log found)." Gaps in the evidence record are themselves findings.

**Step 5: Compute the three intervals.**
Calculate time-to-detect (began to detected), time-to-mitigate (detected to mitigated), and time-to-resolve (began to resolved). Express each in minutes. Write them out explicitly at the top or bottom of the timeline.

**Step 6: Tag contributing factors.**
Go through the entries and tag each one that illuminates a contributing factor with a label (CF-1, CF-2, etc.). At the end of the table, list the contributing factors one per line in plain language: "CF-1: Alert confirmation window of 5 minutes delayed detection of fast-moving error rate spike."

**Step 7: Scrub the language.**
Read every entry in the table and challenge any word that implies judgment: "should have," "failed to," "missed," "obvious," "clear." Replace each with a neutral description of what happened and what was knowable. Read it again. If a stranger who was not in the incident could read it and feel no assignment of blame, you are done.

**Step 8: Write the two-sentence gap analysis.**
Identify the longest of the three intervals. Write two sentences: one naming the interval and its duration, and one identifying what that length points at investing in. This is the analytical output of the timeline — not the full postmortem, just the headline finding.

---

## Produce the artifact

```
## Incident Timeline: [Incident ID / Name]
**Date:** YYYY-MM-DD
**Severity:** [S1 / S2 / S3]
**Service(s) affected:** [list]

---

### Computed Intervals
| Interval          | Start             | End               | Duration   |
|-------------------|-------------------|-------------------|------------|
| Time-to-detect    | [began timestamp] | [detected timestamp] | __ min  |
| Time-to-mitigate  | [detected timestamp] | [mitigated timestamp] | __ min |
| Time-to-resolve   | [began timestamp] | [resolved timestamp] | __ min  |

---

### Chronological Events
| Timestamp (UTC) | Event | Evidence Source | Marker | CF Tag |
|-----------------|-------|-----------------|--------|--------|
| YYYY-MM-DD HH:MM | [Deploy #XXXX completed / flag toggled / alert fired / page sent / ...] | [CI/CD log job #_ / alerting system / paging system / war room log / metric export] | [BEGAN / DETECTED / DECLARED / ACTION / MITIGATED / RESOLVED] | [CF-N or blank] |
| ... | ... | ... | ... | ... |

---

### Contributing Factors
- **CF-1:** [One sentence describing the condition, in neutral at-the-time language.]
- **CF-2:** [One sentence describing the condition, in neutral at-the-time language.]
- **CF-3:** [Add as many as the evidence supports. Typical incidents have 3–6.]

---

### Gap Analysis (two sentences)
The longest interval was [time-to-detect / time-to-mitigate / time-to-resolve] at __ minutes.
This points at investing in [monitoring coverage / alert thresholds / rollback tooling / runbook clarity / escalation training / ownership documentation / ...] before the next similar incident.

---

### Evidence Inventory
- Deploy logs: [location / job IDs]
- Alerting records: [location / time window]
- Paging records: [location]
- War room export: [location]
- Metric exports: [location / dashboards]
- Commit / rollback history: [location]
- Other: [anything else consulted]
```

Fill in every row from evidence, not memory. Leave no Marker blank. If a load-bearing moment has no evidence timestamp, record the best available estimate and flag it with "(est. — memory, no log found)" so the postmortem knows where the factual spine has a soft spot.

---

## Pitfalls

**Pitfall 1: Timeline from memory.**
The tell: you write the timeline in a document without opening a single log, chat export, or dashboard. Everything reads smoothly, the sequence makes sense, and no entry has a citation. Fix: treat each entry as inadmissible until it has a named evidence source. If you cannot cite it, you do not include it as fact — you include it as "reported by [person], unverified" and note the gap.

**Pitfall 2: Missing the began moment.**
The tell: the earliest entry in your timeline is the alert firing, and time-to-detect computes to under two minutes. Fix: go back to your metric history. The alert fired when a threshold was crossed, not when the system started diverging. The system almost always started diverging earlier — sometimes by a few minutes, sometimes by much more. The began moment is what the postmortem's monitoring investment recommendations will hinge on.

**Pitfall 3: Single root-cause tunnel vision.**
The tell: the timeline has a clean narrative arc — one bad deploy, one missed alert, one stressed engineer — and every entry points at the same thread. Real incidents are messier. Fix: actively look for the second and third contributing factors. Ask: what else had to be true for this to happen? If your contributing factor list has only one item, keep looking.

**Pitfall 4: Hindsight language.**
The tell: your entries contain "should," "failed to," "missed the signal," or describe a person's actions as inadequate given what the outcome turned out to be. Fix: apply the test — could this sentence have been written at that moment by someone who did not yet know the outcome? If not, rewrite it to describe what was done and what was knowable, without editorial. Watch especially for passive-voice constructions that smuggle in blame: "the escalation was delayed" is neutral; "the engineer delayed escalation" starts to assign blame; "the engineer should have escalated sooner" is prosecution.

**Pitfall 5: No timestamps, so intervals cannot be computed.**
The tell: entries in the timeline say things like "around mid-afternoon" or "after the first rollback." Fix: if you do not have an exact timestamp from evidence, write the best approximate with the qualifier "(approx., est. from [source])." Approximate timestamps are better than no timestamps, as long as you label them. Without computable intervals, the postmortem cannot make precise investment arguments, and the timeline becomes a narrative essay rather than an evidence base.

**Pitfall 6: Mixing analysis into the factual record.**
The tell: a row in your timeline says "14:58 — On-call engineer made the wrong call by investigating locally instead of escalating." Fix: the timeline is facts. Analysis goes in the postmortem sections that follow (contributing factors, where we got lucky, action items). A timeline entry describes what happened. It does not evaluate whether it was the right action. Keep the two layers strictly separate. The factual record must be stable and agreeable-to by everyone who was there; mixing in analysis makes it contested and degrades its utility as a shared foundation.

---

## Terms used

- **Timeline** — A precise, chronological, evidence-based reconstruction of an incident marking when it began, was detected, declared, acted on, mitigated, and resolved. The factual spine on which all postmortem analysis rests.

- **Began** — The moment the system first diverged from normal behavior, as established by observability data; almost always earlier than detection.

- **Detection** — The moment something or someone first noticed the incident — a monitor firing, a customer report, an engineer observing an anomaly.

- **Declaration** — The act of formally opening an incident at a given severity, which starts the coordinated response clock and pulls in the IC and war room.

- **Mitigation** — Any action that reduces or stops user-visible harm now, whether or not the underlying cause is understood (rollback, failover, flag-off, draining a node, scaling up).

- **Resolution** — The point at which the system is genuinely healthy again, distinct from mitigation, which only stopped the harm.

- **Time-to-detect** — The interval from when an incident began to when it was detected; a long gap indicts monitoring coverage and alert configuration.

- **Time-to-mitigate** — The interval from detection to mitigation; a long gap usually indicts tooling, runbook clarity, or process.

- **Time-to-resolve** — The full interval from an incident's beginning to genuine recovery; the headline duration.

- **Contributing factor** — One of several conditions that combined to cause an incident, recorded as a distinct thread rather than collapsed into a single root cause.

- **Root-cause analysis** — The slower work of determining why an incident happened; the phrase is often misleadingly singular, since incidents typically have several contributing factors, not one root.

- **Hindsight bias** — The illusion that the correct action was obvious all along, ignoring what was actually knowable at the time; the primary distorting force in timeline writing.

- **Postmortem** — The document and review that analyze an incident after resolution to extract durable learning; it takes the timeline as its factual foundation.

- **War room** — The dedicated channel or call that serves as single source of truth during an incident; its chat export is one of the primary evidence sources for the timeline.

- **Scribe** — The role that keeps the running factual timeline of decisions and timestamps during the incident; a well-kept scribe log dramatically reduces the evidence-gathering effort afterward.

- **Observability data** — Metrics, logs, and traces that reveal the internal behavior of a system; the primary source for locating the began moment and tracing the progression of an incident.

---

## Going deeper

**Read:** The original Google SRE Book chapters on postmortem culture are freely available online and describe the philosophy of blameless analysis; they are worth reading for the reasoning, not the specific tooling. John Allspaw's writing on "the infinite hows" (a reaction against "5 Whys" tunnel vision) is a useful complement for understanding why contributing-factor thinking matters.

**Practice:** Pick a past incident from your team — even a small one — and attempt to reconstruct the timeline entirely from evidence without asking anyone what happened. Note every place you reach for memory instead of a source. Note every place the evidence is simply missing. That experience will teach you more about where your evidence infrastructure is weak than any postmortem you have read.

**Practice:** After your next incident response, export the war room chat before you close the channel. Time yourself: how long does it take to extract every timestamped event from the export? If it takes more than thirty minutes, consider whether your scribing practice during incidents needs improvement. A good scribe log turns a two-hour evidence-gathering session into a fifteen-minute cleanup.

**Bridge to Rung 8:** The timeline you have built here is the factual spine of the blameless postmortem. Rung 8 takes this spine and asks the deeper questions: not just what happened and when, but what conditions allowed a reasonable action by a reasonable person to produce harm — and how to change those conditions. The quality of the postmortem is bounded by the quality of the timeline. Weak evidence, hindsight language, and single-root-cause thinking in the timeline will degrade every subsequent section of the postmortem. Rung 7 is not a warm-up for Rung 8. It is its prerequisite.
