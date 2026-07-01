# Severity: A Declaration That Summons the Response

> Severity is an action that pulls in a commander and starts the clock — sized by blast radius × impact × trend, with any PII exposure floored to the top, biased toward declare-high-and-downgrade.

**Tier:** Novice · **Lesson handle:** A filled-out severity declaration for a realistic integration incident (a webhook stopped firing, a sync job ran but wrote nothing, a payment-incentive API returned 403 for every participant in a wave) that names the blast radius, impact, trend, PII flag, declared severity, IC assigned, and comms channel opened.

---

## Intuition

Think about the last time you pulled a fire alarm in a building. You did not wait to confirm that the flames were definitely on your floor and definitely spreading and definitely about to reach the lobby. You pulled it because the cost of pulling it incorrectly — some people stand outside for ten minutes — is almost nothing compared to the cost of not pulling it when you should have. Severity declaration works exactly the same way. It is a physical act that summons a coordinated response: an Incident Commander appears, a comms channel opens, a clock starts, stakeholders get notified. The declaration does not mean "I have proven this is bad." It means "I have enough signal that coordinated response is cheaper than solo investigation."

In a glue estate like Interpret's — where five or six SaaS tools are wired together with REST calls, webhooks, scheduled sync jobs, and AI-generated glue code — the pressure to stay quiet and "just look into it first" is enormous. Nobody wants to be the person who summoned the VP of Operations for a transient 503 that cleared itself. But that pressure is the source of your worst incidents. The one that quietly corrupted a week of survey data did not announce itself as a severity-1. It announced itself as "hm, the row counts look a little off." Someone stayed quiet. Then someone else stayed quiet. Then the research team delivered a client report built on bad data, and *that* is when it became a severity-1 — except now you are three days into the blast radius and you have no clean rollback point.

The antidote is a habit: declare first, calibrate after.

---

## What's actually happening

### Severity as a three-dimensional measurement

Severity is not a gut feeling and it is not a label you apply once you understand the full scope. It is a real-time estimate across three orthogonal dimensions, made under uncertainty, revised openly as you learn more.

**Blast radius** is the population of data or users already affected. In Interpret's GEG context, that population is human research participants — real people whose PII, consent state, survey responses, behavioral profiles, and (in some studies) biometric video recordings live across your CRM hub and its satellites. A blast radius of "the webhook for one respondent's completion event didn't fire" is tiny. A blast radius of "the sync job that marks completion status ran for the last four hours and wrote nothing, so an unknown number of completions are unrecorded" is large and bounded only by your job's window. You often cannot know the blast radius precisely at declaration time. That is fine — you estimate, you state your confidence, and you update.

**Impact** is the severity of the consequence per affected record or user. A missing row in an analytics aggregate is low impact. A missing row in a payment-incentive ledger means a participant was not paid. A corrupted consent flag means you may have used data from a participant who withdrew, which is a compliance exposure, not just a data quality issue. A misfire in a COPPA-relevant pathway — anything touching minors' data — carries regulatory and reputational impact that dwarfs the raw count of affected rows.

**Trend** is the direction the blast radius and impact are moving right now. This is the dimension people most often ignore, and it is the one that most determines urgency. A static corruption — something broke at 9 AM and has not gotten worse since — is a different emergency than a spreading one. If your ETL job runs every fifteen minutes and each run is writing bad data to two hundred participant records, then every fifteen minutes you are adding two hundred records to the blast radius and, worse, potentially overwriting the clean historical records that would let you reconstruct the truth. The job is not just broken; it is actively destroying your rollback options. Trend flips a mid-severity situation into a top-severity situation because time is now directly costing you recovery ability.

### The PII floor

In Interpret's estate, one override supersedes the three-dimension math entirely: **any suspected PII or COPPA-relevant minor-data exposure floors the incident at the highest severity, regardless of count.** One participant's biometric video file in the wrong access scope is a top-severity incident. One minor's profile record exported through an integration that lacks a COPPA-aware filter is a top-severity incident. Not because the blast radius is large — it may be one row — but because the consequence of being wrong in the "this is fine" direction is regulatory, legal, and reputational, and those consequences do not scale down gracefully with record count.

This floor exists because the people best positioned to judge PII exposure risk are usually not engineers. They are the legal, compliance, and operations leaders who own the consent architecture and the vendor agreements. Declaring top severity immediately routes the incident to those people. Under-declaring routes it to an engineer who may not know what data is sensitive, may not know which fields are COPPA-scoped, and almost certainly does not have the authority to make a determination that carries legal weight.

### The declaration is the act, not the conclusion

Here is the reframe that makes severity work in practice: **severity is a speech act that summons a response, not a judgment rendered at the end of triage.** When you declare Sev-1, the consequences are immediate and real: an Incident Commander is named, a dedicated comms channel is opened (a Slack channel named something like `#inc-2024-11-14-geg-sync`, not a thread buried in `#general`), stakeholders are notified according to a pre-agreed escalation list, and a clock starts. Those are operational facts, not characterizations. The severity label does not mean "we have confirmed this is catastrophic." It means "the response we are activating is appropriate for an incident of this potential scale."

This reframe matters because it removes the paralysis. You do not need to know the blast radius precisely. You do not need to understand root cause. You need enough signal that the response scale is justified — and given the PII floor and the cost of under-response in a human-research estate, the bar for that signal is low.

### Calibration in both directions

Over-declaring is real and has real costs. If every transient API timeout becomes a Sev-1 and summons the operations director, two things happen: the operations director stops treating escalations as urgent, and the engineering team learns that severity labels are noise. This is "alert fatigue" applied to incident response, and it is genuinely dangerous because it means the real Sev-1 arrives in an environment where everyone has learned to shrug.

The calibration tool is **declare-high-and-downgrade**. You open at the severity suggested by your worst-case read of the three dimensions. As investigation proceeds and you learn that the blast radius is smaller than feared, or the trend is static, or the PII flag was a false alarm, you explicitly re-grade downward and announce it. "We opened this as Sev-1 because the sync job appeared to have written nothing for four hours and we couldn't rule out participant-data corruption. We've confirmed the affected window is limited to one survey wave, no PII fields were touched, and the job is now paused. Re-grading to Sev-2." That sequence is not embarrassing. It is exactly how a trustworthy incident response system behaves.

Re-grading upward is equally important and equally non-embarrassing. If you opened at Sev-2 and investigation reveals that the corrupted field is a consent flag, you re-grade to Sev-1 and announce it. "Upgrading to Sev-1 — found that the affected field is consent status. Routing to compliance lead." Attentiveness, not error.

---

## The workflow (copy this)

When you first surface a suspected incident and need to set severity, work through these steps in order. They should take under three minutes.

**Step 1 — Estimate blast radius.** How many records, participants, or integration events are in scope? Be explicit about uncertainty: "approximately 400 completions over the last six hours, exact count TBD."

**Step 2 — Assess impact per record.** What is the consequence if each affected record is wrong or missing? Payment? Consent? Survey response? Behavioral profile? Biometric asset? Name the worst-case field.

**Step 3 — Read the trend.** Is the blast radius growing right now? Is there a job running that is adding to it? Is the integration still firing and writing bad data? If yes, how fast?

**Step 4 — Apply the PII floor.** Does the worst-case field include PII? Does any pathway touch data from minors? If yes, declare top severity now, regardless of steps 1–3.

**Step 5 — Combine and declare.** Large blast radius + high impact + spreading trend = Sev-1. Small blast radius + low impact + static = Sev-3. Everywhere in between, bias toward the higher number.

**Step 6 — Summon the response.** Open the comms channel, name an IC, notify stakeholders. Do not wait to finish investigation first.

**Step 7 — Re-grade openly as you learn.** Every time your estimate of blast radius, impact, or trend changes materially, announce the re-grade and the reason.

---

```mermaid
flowchart TD
    BR["Blast radius\n(how many records/users?)"] --> SIZE["Severity sizing\n(combine all three)"]
    IMP["Impact\n(consequence per record)"] --> SIZE
    TR["Trend\n(spreading or static?)"] --> SIZE

    PII{"Suspected PII or\nminor-data exposure?"}
    BR --> PII
    IMP --> PII
    TR --> PII

    PII -- "Yes" --> TOP["TOP SEVERITY\n(declare immediately)"]
    PII -- "No" --> SIZE

    SIZE --> LOW["Low severity\n(monitor, small team)"]
    SIZE --> MID["Mid severity\n(IC, comms channel)"]
    SIZE --> HIGH["High severity\n(IC, stakeholders, clock)"]

    HIGH --> DHD["declare-high-and-downgrade\n(open high, revise as you learn)"]
    DHD --> REGRADE["Re-grade up or down\nas evidence arrives"]
    REGRADE --> SIZE
```

*Severity sizing as a decision flow: three inputs feed the sizing node; a PII gate short-circuits to top severity; declare-high-and-downgrade and re-grade feedback keep the label honest as investigation proceeds.*

---

## Produce the artifact

Write a severity declaration for this scenario:

> It is Tuesday morning. A research coordinator messages you: "The completion counts in the survey dashboard look weird — lower than what we expected for yesterday's wave." You check the webhook delivery log for your survey tool and find that the completion webhook stopped firing at 6:47 PM on Monday. It is now 9:15 AM Tuesday. The wave included participants from the GEG panel. You cannot yet confirm whether any of the affected records include data from minors.

Your declaration must include:

1. **Blast radius estimate** — how many records, over what window, with stated uncertainty
2. **Impact assessment** — what is the worst-case consequence per affected record
3. **Trend reading** — is the blast radius growing right now
4. **PII flag** — yes/no, and why
5. **Declared severity** — and the reasoning
6. **IC named** — who is the Incident Commander (can be a role, not a name)
7. **Comms channel opened** — what it is called
8. **Re-grade trigger** — what piece of information would cause you to re-grade, and in which direction

Write this as a short Slack message you would post to open the incident channel. It should be readable in thirty seconds by someone who was not watching.

---

## Pitfalls

**Declaring severity after triage is complete.** If you spend forty minutes diagnosing before you declare, you have already made the mistake. Severity declaration is what enables coordinated response during triage, not after it. By the time you fully understand the incident, you may not need the IC — but you needed one forty minutes ago.

**Using severity to communicate confidence rather than response scale.** "I'm not sure enough to call this a Sev-1" is the wrong frame. Severity is not a confidence level. It is a response activation. If the worst-case scenario justifies a Sev-1 response, declare Sev-1 and let investigation update the picture.

**Treating downgrade as failure.** In a healthy incident culture, downgrading a severity is a positive signal: you gathered evidence, you updated your estimate, and the situation is less severe than feared. Treating downgrade as an embarrassment trains people to declare conservatively to protect themselves, which is exactly backward.

**Anchoring on record count for PII exposure.** "It's only one participant's record" is not a valid reason to avoid top-severity declaration when the exposure involves PII or minor data. The severity floor exists precisely because the legal and compliance weight of one record's PII exposure is not proportional to its count.

**Confusing severity with priority.** Severity describes the incident's scope and impact. Priority describes which incident the team works on first if multiple are open simultaneously. They are related but not identical. A Sev-2 infrastructure issue might be lower priority than a Sev-3 payment integration failure if the payment failure is actively blocking participant disbursements.

**Skipping the trend assessment when the system is still running.** Static corruptions are bad. Running corruptions are worse and deteriorate over time. If a job is still running and writing bad data, every minute of delay costs you more rollback ability. Trend is the input most likely to move your severity estimate upward.

---

## Terms used

**Blast radius** — the population of records, users, or integration events already affected by the incident at the current moment. Estimated at declaration; refined during investigation.

**Comms channel** — a dedicated, named incident channel (Slack, Teams, or equivalent) opened at declaration time. Contains the running log of findings, decisions, and status updates. Separate from general team channels so the signal is not drowned in noise.

**Declare-high-and-downgrade** — the operating principle that the safe default is to open an incident at the severity suggested by the worst-case reading of the evidence, then revise downward as investigation narrows the scope. Cheaper to summon unneeded help than to discover an hour in that you needed it.

**Impact** — the consequence per affected record or user if the worst-case interpretation of the incident is true. Payment, consent, PII exposure, and regulatory consequence are high-impact categories; missing analytics rows are low-impact.

**Incident Commander (IC)** — the single person who owns the response during the incident. Makes decisions, manages the comms cadence, delegates investigation tasks. Not necessarily the most technical person — the most decisive and communicative one.

**PII floor** — the rule that any suspected exposure of personally identifiable information, or any pathway involving data from minors (COPPA-relevant), automatically floors the declared severity at the maximum level, regardless of record count or blast radius size.

**Re-grade** — an explicit, announced change to the severity level during an active incident, either upward (as scope expands or PII is confirmed) or downward (as scope is contained or PII is ruled out). Not an error — a sign of attentiveness.

**Severity** — a declared response-activation level, estimated from blast radius, impact, and trend. Not a label applied after the fact; a speech act that summons an IC, opens comms, and starts the clock.

**Trend** — the direction and rate at which blast radius or impact is changing right now. A spreading corruption (active job writing bad data) trends upward and typically raises severity relative to a static one.

---

## Going deeper

The three-dimension model (blast radius × impact × trend) is a simplification, but it is a useful one because it forces you to be explicit about each axis separately. Real incidents often have high scores on one dimension and low scores on another. A webhook failure that silently drops completions for a single low-count survey wave has large potential impact (payment, completion records) but a small and static blast radius. The tendency is to under-declare because the count looks small. The three-dimension model forces you to name the impact axis explicitly before you let count dominate your thinking.

The PII floor is non-negotiable in a GEG context specifically because the panel's value proposition is consent, verification, and trust. An exposure that undermines participant trust — even one that never surfaces publicly — corrodes the thing Interpret is actually selling. The floor is not bureaucratic caution; it is protecting the asset.

On the calibration problem: the most durable way to avoid alert fatigue from over-declaration is not to declare lower. It is to downgrade faster and more visibly. When stakeholders see that high declarations frequently and quickly resolve to lower ones with clear explanation, they stop treating every high declaration as a crisis and start treating them as what they are: a system working as designed. The credibility of your incident response culture lives in how you handle the downgrades, not just the declarations.

Finally, the feedback loop. Every severity you declare and re-grade is data about your estimation quality. After a few months, you should be able to look at your incident log and ask: how often did we open at Sev-1 and close at Sev-3? That gap represents calibration error. You either need better initial signal (detection), a better estimation model, or both. That analysis is the material for rung 7's timeline reconstruction — you cannot improve what you do not track.
