# The Triage Loop: Acknowledge, Assess, Act

> Run a tiny loop on autopilot before anything clever — and say the state out loud to convert private panic into shared, actionable state.

**Tier:** Beginner · **Lesson handle:** A written channel sentence you would post right now if the GEG incentives webhook went silent — covering acknowledgment, four-question assessment, and your one safe action or escalation target.

---

## Intuition

Imagine a survey incentive batch fires at 11 PM. By 9 AM the next morning, two hundred panelists have not received their payment notification. Nobody on the research team flagged it because the dashboard still shows "Synced" — the sync job logged success, it just synced zero rows without complaint. A researcher notices because one panelist emailed. She forwards it to Slack. Three people read it. Nobody replies. Nobody knows who owns the payments integration. One engineer quietly opens the vendor portal. Another starts reading webhook logs. A third starts drafting a "we're looking into it" email to the panelist. Twenty minutes pass. Still no shared state. Still no declared owner. Everyone is investigating in parallel, silently, with no coordination.

This is the failure mode the triage loop prevents. The loop is not a clever debugging technique. It is a forcing function for the three things that must happen in the first sixty seconds: a human claims the incident, that human answers four fast questions out loud, and that human takes one safe step or hands off to the person who should. Everything else — the root cause, the fix, the postmortem — comes later. The loop comes first because coordination debt compounds faster than technical debt.

---

## What's actually happening

### Why the first sixty seconds matter disproportionately

In a glue estate like Interpret's — REST connectors, webhooks, OAuth tokens, sync jobs, AI-generated glue code wiring the CRM hub to incentives, survey tools, and the video-rescreening platform — the default state of any alert is ambiguous. Connectors throw transient errors constantly. A webhook endpoint returns a 502 because the receiving server was mid-deploy. A job times out because a third-party API was slow. These are noise. If you treat every noise event as an incident, you burn trust in the alert system and people start ignoring pages. If you treat every incident as noise, you get the 11 PM payment batch scenario above.

The triage loop's job in those first sixty seconds is not to determine root cause. It is to answer: does a human own this right now, and what do we know so far? Those two answers, stated out loud, end the "who's handling this?" ambiguity that turns a twenty-minute incident into a two-hour one.

### The three phases and what each does

**Acknowledge** has one job: silence auto-escalation and tell the team a human has their eyes on it. In PagerDuty, Opsgenie, or whatever on-call tool Interpret uses, this is the "ack" action. It stops the escalation timer from firing a page to the next person on the rotation. In Slack, it is a reply to the alert or the forwarded researcher email: "I've got this. Investigating." Five words. That sentence is not a status update — it is a signal that stops three other people from also starting to investigate independently. It also implicitly communicates: if you do not hear from me in fifteen minutes, something is wrong and you should escalate.

**Assess** is where you answer four questions, roughly in order of how fast you can answer them:

1. **Is it real or flaky noise?** In a glue estate, this question is genuinely hard. Check whether the alert has fired before and self-resolved. Check the error rate: is it 100% of requests failing, or 3%? A 3% webhook failure rate on a high-volume endpoint is almost certainly transient retries. A 100% failure rate sustained for five minutes on the incentives connector is almost certainly real. Glue code written by AI tools often lacks retry logic, so a transient error that a well-engineered integration would absorb silently becomes an alert. Learn your connectors' baseline noise before you are on-call.

2. **What is the participant impact?** This is the question the operations leader cares about most, and it is the one engineers most often skip. "The webhook is down" is a technical fact. "Two hundred panelists are waiting for a payment notification that will not arrive until this is fixed, and three of them are minors whose parents opted in under COPPA terms" is the impact. These are different sentences. The second one determines who needs to know and how fast.

3. **How widespread is it?** Is this one panelist, one cohort, one survey campaign, or the entire GEG panel? Is it affecting one integration or has the CRM hub lost its OAuth token and everything downstream is broken? Scope determines severity, which is the topic of Lesson 3, but you need a rough scope estimate before you can pick your action.

4. **Is it worsening, holding, or recovering?** Pull the last ten minutes of error rate. Flat is different from climbing. Climbing means the window for mitigation is shrinking. Recovering on its own means you may be watching the tail of a transient event. Trend is the signal that tells you how much time you have before you must act.

**Act** has two legal moves: take one obvious safe step, or escalate to the integration owner. Both are correct. The mistake is taking multiple simultaneous steps — thrashing — especially when the integration touches participant records.

### The two cardinal sins

**Silent investigating** is when you start debugging without posting your state. You go quiet for fifteen minutes while three colleagues sit in uncertainty. The cost is not just wasted attention: if your investigation goes nowhere, you have also burned fifteen minutes before anyone else knew to start helping. Silent investigating feels like diligence. It is actually a coordination failure.

**Thrashing** is when you take multiple concurrent actions — restart the sync job, revoke and reissue the OAuth token, and roll back the last deployment, all in the first five minutes. In a stateless API integration, thrashing is annoying but recoverable. In an integration that writes to participant records — incentive payment status, survey completion flags, consent records — thrashing can create duplicate writes, orphaned records, or audit log gaps that are genuinely hard to unwind. The rule is: one action at a time, observe the result, then decide the next action. Thrashing is the enemy of the "observe → decide" loop.

### Saying the state out loud is itself progress

There is a temptation to treat the channel update as overhead — something you do after you have something useful to say. Invert this. The channel sentence is the first deliverable of the triage loop, and it has a precise structure:

> **[TIME] [WHO] — [WHAT IS AFFECTED] — [PARTICIPANT IMPACT] — [SCOPE] — [TREND] — [NEXT ACTION]**

Example: "09:14 — Ben — GEG incentives webhook silent since ~23:00 last night — est. 200 panelists missing payment notification, no PII exfiltration indicator — scope: incentives connector only, CRM hub appears healthy — error rate flat at 100% for 9h — next: checking vendor portal for outage before touching our side."

That sentence ends the ambiguity. It is a shared mental model the whole team can reason from. It also forces you to actually answer the four questions, because you cannot write that sentence without having answered them. Writing the sentence is the assessment.

---

## The workflow (copy this)

```
ALERT FIRES (or human flags anomaly)
         |
         v
+-------------------+
|   ACKNOWLEDGE     |
|  Ack the alert    |
|  Post in Slack:   |
|  "I've got this"  |
+-------------------+
         |
         v
+-------------------+
|     ASSESS        |
|  4 questions:     |
|  1. Real or noise?|
|  2. Impact?       |
|  3. Scope?        |
|  4. Trend?        |
+-------------------+
         |
    [Not real / flaky noise]
         |
         v
+-------------------+
|  STAND DOWN       |
|  Tune alert       |
|  Document why     |
+-------------------+

    [Real]
         |
    "Say state out loud — post the channel sentence first"
         |
         v
+-------------------+
|      ACT          |
+--------+----------+
         |
   +-----+------+
   |            |
   v            v
[One safe   [Escalate to
 step]       integration
             owner]
```

```mermaid
flowchart TD
    A([Alert fires or anomaly flagged]) --> B["ACKNOWLEDGE\nAck alert · post 'I've got this'\nsilence auto-escalation"]
    B --> C{"ASSESS\n1. Real or flaky noise?\n2. Participant impact?\n3. Scope — how widespread?\n4. Trend — worsening / holding / recovering?"}
    C -- "Not real · transient noise" --> D["Stand down\nTune alert · document reasoning"]
    C -- "Real" --> E["Say state out loud\nPost channel sentence before acting"]
    E --> F{ACT}
    F -- "Clear safe step exists" --> G["Take ONE safe step\nObserve · do not thrash"]
    F -- "No clear safe step\nor touches participant records" --> H["Escalate to\nintegration owner"]
```

*The triage loop: Acknowledge silences escalation, Assess answers the four questions, and Act branches to a single safe step or a named escalation — with the channel sentence posted before either branch executes.*

---

## Produce the artifact

Write the channel sentence you would post right now if you received this alert at 09:00:

> "Automated alert: GEG incentives webhook — 0 events received in last 8 hours. Last successful delivery: 23:02 last night. Survey campaign IC-2241 closed at 22:45 with 200 completions."

Your sentence must:
1. Include the timestamp of your acknowledgment.
2. Name the affected integration and estimated participant impact.
3. State the scope (is it just this connector or broader?).
4. State the trend (what does "0 events for 8 hours" tell you about whether it is worsening?).
5. Name your next action OR name the person/role you are escalating to.

Do not include a root cause. You do not have one yet. The sentence is not a diagnosis; it is a shared mental model.

---

## Pitfalls

**Skipping acknowledge to "save time."** You plan to post something meaningful in five minutes once you know more. Ten minutes later you still do not know more, and now two colleagues have also started investigating. The ack takes five seconds and unblocks everyone else.

**Treating "is it real?" as binary.** In a glue estate, the answer is often "it looks real but could be a transient burst." Say that. "Appears real — sustained 100% failure for 8h, not consistent with transient pattern" is an honest assessment. "Unknown" is also honest and is better than silence.

**Writing the channel sentence after you act.** The sentence is a forcing function. If you act first, you may act on an incomplete picture of scope or impact, and then the sentence you write is a rationalization rather than an assessment. Write the sentence, then act.

**Escalating without context.** "Hey, something's broken with incentives" is not an escalation. It re-creates the ambiguity you just eliminated. Escalation means handing off your channel sentence — the four-question assessment — so the integration owner can pick up where you left off without starting from scratch.

**Confusing "one safe step" with "the smallest possible step."** One safe step means one action that is observable and reversible if possible. Restarting a sync job is one step. Restarting the job AND revoking the OAuth token AND updating a config value is three steps that interact in ways you cannot predict. Run them separately with observation windows between them.

**Assuming the AI-generated glue behaves like well-engineered code.** A connector built in Lovable or Base44 may not have idempotency guarantees. Before you retry a failed job that writes incentive records, ask: if this job ran twice, would panelists get double payments? If the answer is "I don't know," that is an escalation signal, not a retry signal.

---

## Terms used

**Acknowledge (ack):** The action of claiming ownership of an alert, stopping auto-escalation, and posting public notice that a human is handling it.

**Auto-escalation:** The behavior of an on-call tool to page the next person in the rotation if the current recipient does not ack within a set window.

**Cardinal sins (triage):** Silent investigating (going dark while debugging) and thrashing (taking multiple concurrent actions without observation windows).

**Channel sentence:** A single structured Slack (or equivalent) message containing acknowledgment, four-question assessment, and next action. The first deliverable of the triage loop.

**Four questions:** Is it real or flaky noise? What is the participant impact? How widespread? Is it worsening, holding, or recovering?

**Glue estate:** A software environment composed primarily of third-party SaaS tools wired together with REST connectors, webhooks, sync jobs, and AI-generated integration code — as opposed to a monolithic application. Transient errors are common and must be distinguished from real incidents.

**Thrashing:** Taking multiple concurrent actions during an incident without waiting to observe the effect of each. Particularly dangerous when actions touch participant records.

**Triage loop:** The three-phase sequence (Acknowledge, Assess, Act) executed in the first sixty seconds of a detected incident. Its output is a shared mental model and a declared next action, not a root cause.

**Transient error:** An error that resolves on its own, typically caused by momentary network issues, a third-party API blip, or a mid-deploy hiccup on the receiving end of a webhook. Transient errors are noise; sustained, reproducible errors are incidents.

---

## Going deeper

The triage loop is deliberately simple because cognitive load is high under incident conditions. Once you have run it enough times that it is automatic, you can layer on top of it:

- **Severity declaration** (Lesson 3): After Assess, you will learn to translate your four-question answers into a formal severity level that determines who gets paged, how fast communications go out, and whether PII-handling protocols activate.

- **Mitigation before diagnosis** (Lesson 4): The "one safe step" in Act is almost always a mitigation step — rolling back the last change — rather than a diagnostic step. Lesson 4 covers why "what changed?" is the most powerful first diagnostic question and why you answer it by reverting, not by reading logs.

- **Incident command** (Lesson 5): When an incident outlasts the first sixty seconds and involves more than one person, the triage loop hands off to a more formal structure with a named incident commander and a dedicated status channel. The channel sentence from triage becomes the opening entry in that channel.

The operations leader's fear is not server downtime — it is a silent failure that nobody caught, or a well-intentioned fix that scrambled participant records. The triage loop addresses both: it makes the failure loud (Acknowledge, channel sentence) and it prevents the scrambled-records scenario (one step, no thrashing, escalate when uncertain). Run the loop before you do anything clever.
