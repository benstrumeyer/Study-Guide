# Mitigate First, Diagnose Later

> Stop the bleeding before you study the wound — and because most incidents trace to a recent change, undoing the last change is usually the fastest mitigation.

**Tier:** Novice · **Lesson handle:** A written mitigation decision log for a simulated sync-corruption incident: what lever you pulled, why, and when — before you knew the root cause.

---

## Intuition

Imagine a surgeon who walks into the operating room, sees a patient bleeding, and decides to spend thirty minutes reading the chart before touching the wound. Nobody in medicine would tolerate that. You stop the bleeding first. You read the chart after.

Integration incidents work the same way, but engineers violate this rule constantly. The system starts emitting bad data — wrong incentive amounts landing in Supabase, survey responses routing to the wrong participant profiles, a webhook stream replaying stale events into your CRM hub. The instinct is to *understand it*: open the logs, trace the request, map the data flow, reproduce the bug. That instinct is professionally admirable and tactically dangerous, because every minute you spend diagnosing is another minute the bad data spreads.

Mitigation is the act of reducing ongoing harm right now, before you understand the cause. Root-cause analysis is the separate, slower, careful work that happens once harm has stopped. They are different jobs that require different mental postures. Confusing them is how a thirty-minute incident becomes a three-hour one.

There is a corollary that makes this tractable in practice: **most integration incidents trace to a recent change**. A deploy went out. A feature flag flipped. A config value changed. A vendor bumped their API without announcement. An AI-generated connector was regenerated and silently rewired a field mapping. In a glue estate — the kind of fragmented SaaS constellation Interpret runs across its research panel — the question "what changed in the last hour?" almost always has an answer, and that answer is almost always the cause. So your default first move is not to understand what broke; it is to undo what changed and watch whether the harm stops.

---

## What's actually happening

When an integration corrupts data, it is doing one of two things: writing bad values into a store, or failing to write correct values (a silent omission). Both can compound with time. A sync job that runs every fifteen minutes and has been writing wrong participant segments for two hours has already made forty corrupted writes. Every additional run makes the repair harder. Pausing the sync does not fix the corruption that already happened, but it caps the blast radius at whatever it is right now. That boundary is enormously valuable.

The levers available to you in an integration incident are different from the levers in a pure application outage. You are not restarting pods or scaling up capacity. You are managing *flows of data between systems*. That means your mitigation vocabulary is:

**Roll back the deploy.** If a code change shipped in the last window and symptoms appeared afterward, rolling back to the prior artifact is usually your fastest move. You do not need to know which line of code broke; you need to know the prior state was good. Roll back first, verify harm stopped, then diagnose what the new code did.

**Flip the feature flag off.** If the change was gated behind a flag, turning the flag off is even faster than a rollback — it takes seconds and requires no deploy pipeline. Flags exist precisely for this scenario. The cost is the same: you lose the new behavior. The benefit is that you lose the blast radius too.

**Pause the sync job.** This is often the single highest-value move in a glue estate. If a scheduled ETL or sync process is the vector for bad data, pausing it caps the damage immediately. The data already corrupted stays corrupted (you will deal with it), but it stops spreading. In Interpret's context — where a sync might be writing participant profile updates, payment eligibility flags, or survey routing rules — pausing buys you time to understand scope without the scope growing under you.

**Rotate or re-issue the token.** If a credential was compromised, misconfigured, or is being used by a rogue integration, rotating the token kills the connection at the authentication layer. This is a blunt instrument — it breaks legitimate connections too — but blunt instruments are appropriate when you do not yet know which connections are legitimate. You re-issue correct credentials once you understand the problem.

**Fail over.** If a system has a standby replica or a prior-known-good snapshot, switching to it can restore correct state faster than patching the running system. For Supabase-backed stores, this might mean pointing reads at a replica while you assess the primary.

**Stop consuming a bad webhook stream.** If a vendor is emitting malformed events and your system is faithfully processing them into bad state, the fix is to stop processing, not to process more carefully. Pause the consumer, let events queue in the broker or the vendor's retry buffer, and restart consumption once you understand what "correct" looks like.

The common shape across all these levers: *they are cheap, reversible, and fast relative to the cost of continued harm*. Rolling back a deploy and re-deploying takes minutes. Repairing three hours of corrupted participant records in a live research panel — records tied to PII, to payment eligibility, to consent logs — can take days and may require manual review.

### The glue wrinkle: vendor-side changes

In a SaaS estate, "what changed?" has to include changes you did not make. Vendors bump API versions. They deprecate fields. They silently change the shape of webhook payloads. They enforce rate limits they did not enforce before. They update OAuth scopes. Your connector may be operating exactly as written and still be breaking because the surface it connects to shifted underneath it.

This is especially treacherous with AI-generated glue code. A connector built with Lovable or Base44 or generated by Claude Code may have been written to an API spec that has since drifted. The code has not changed; the integration has broken anyway. So "what changed?" must always include a check of the vendor's status page and changelog for the relevant system. If a CRM vendor quietly updated their webhook signature algorithm overnight, your HMAC verification starts rejecting every event — and the symptom looks like a code bug when it is actually a vendor change.

This does not change the mitigation posture. It changes only the rollback target: if the change was vendor-side, you cannot roll back their code, but you can pause your consumption of their feed, open a support ticket, and restore from your last known-good data snapshot while you wait for clarity.

---

## The workflow (copy this)

```
HARM DETECTED
  |
  v
[1] Announce to the group: "I am applying a mitigation. I will not wait to understand the cause."
  |
  v
[2] Ask: "What changed in the last window?"
      - Recent deploy? -> Roll it back.
      - Feature flag flipped? -> Flip it back.
      - Config changed? -> Revert the config.
      - Vendor API / changelog activity? -> Pause consumption, check status page.
      - AI-regenerated connector? -> Revert to prior artifact.
      - No obvious change? -> Apply a containing lever anyway (pause the sync).
  |
  v
[3] Pull the lever. Log the timestamp and what you did.
  |
  v
[4] Observe: did the harm rate change?
      - Yes, stopped or slowing -> Harm is contained. Begin diagnosis from safety.
      - No change -> Try the next lever. Re-ask "what else changed?"
  |
  v
[5] Declare: "Blast radius is contained as of [time]. Diagnosing root cause."
```

The log in step 3 is not optional. During a fast-moving incident it feels like overhead. It is not. The timestamps of your mitigation actions become the evidence base for the postmortem timeline. "We paused the sync at 14:23" is the kind of fact that lets you reconstruct exactly how many records were affected, because you can count the sync runs between first symptom and pause.

---

```mermaid
flowchart TD
    A([Harm detected]) --> B{What changed?\ndeploy / config / flag /\ndependency / vendor API bump}
    B -- recent change identified --> C[Undo the last change]
    C --> D[Roll back deploy]
    C --> E[Flip feature flag off]
    C --> F[Pause sync job]
    C --> G[Rotate / re-issue token]
    C --> H[Fail over to replica]
    C --> I[Stop consuming bad webhook stream]
    B -- no obvious change --> J[Apply containing lever anyway\npause sync to cap blast radius]
    D & E & F & G & H & I & J --> K{Harm stopped?}
    K -- yes --> L([Harm contained — diagnose from safety])
    K -- no --> B
```

*Mitigation-first decision flow: every path leads to a lever, and every lever is evaluated before diagnosis begins.*

---

## Produce the artifact

Simulate this scenario: Interpret's participant-sync job has been running every fifteen minutes. A research ops coordinator notices that fifty panel members in a current study show incorrect incentive eligibility flags in the CRM hub. You do not yet know why.

Write a mitigation decision log — a short document, not a postmortem — that contains:

1. **Time of detection** (use a plausible timestamp).
2. **Initial harm statement**: what is wrong, how many records, what is the blast radius trend (growing, stable, unknown).
3. **"What changed?" check**: list what you examined (last deploy, flag state, config changes, vendor status pages for your incentive/payments tool and your CRM hub), and what you found.
4. **Lever chosen and why**: which mitigation lever you pulled first, in plain language, before you knew the cause.
5. **Timestamp of mitigation action**.
6. **Observation**: did the harm rate change after the lever was pulled?
7. **Containment declaration**: one sentence saying the blast radius is contained and diagnosis can begin.

The artifact should be written as if you are handing it to the operations leader mid-incident so she knows exactly what you did and why, without needing to understand the technical details of the sync job. No jargon that she would not recognize. No "I think" or "probably" — state what you know and what you assumed separately.

---

## Pitfalls

**Diagnosing instead of mitigating.** The logs are right there. The query is easy to run. You know what you are looking for. This is the most common trap. Every minute in the logs is a minute the sync job runs again. Pull the lever first; read the logs after.

**Waiting until you are certain the change is the cause.** Correlation is enough. If a deploy went out at 13:45 and symptoms appeared at 13:47, roll the deploy back at 13:50. You do not need proof. If the rollback fixes it, you have your cause. If it does not, you have eliminated a hypothesis and you can move to the next lever.

**Pulling the lever silently.** Mitigation that nobody knows about is a coordination hazard. If another engineer starts the sync job back up because they do not know you paused it, your containment breaks. Announce every lever pull in the incident channel, with timestamp.

**Forgetting vendor-side as a change source.** In a glue estate, your code is only half the surface. Every SaaS tool in the stack can change underneath you. Make checking vendor status pages a first-class step in your "what changed?" checklist, not an afterthought.

**Conflating mitigation with fix.** Pausing the sync does not repair the records already corrupted. Rolling back the deploy does not explain what the deploy did wrong. After the blast radius is contained, the work of understanding and repairing is still ahead. Do not declare victory because harm stopped. Declare containment — and then keep going.

**Over-mitigating and breaking downstream systems.** Rotating a credential pauses the bad flow, but it also pauses the good flows that use the same credential. Stopping a webhook consumer pauses corruption but also pauses legitimate event processing. Know what else depends on the lever before you pull it, and communicate the side effects immediately to whoever owns those downstream dependencies.

---

## Terms used

**Blast radius** — The scope of harm: how many records, which systems, which participants are affected. The radius grows with time until a lever stops it.

**Mitigation** — Any action that reduces ongoing harm right now, regardless of whether the cause is understood. Distinct from a fix, which addresses the cause.

**Root-cause analysis (RCA)** — The slower, careful work of establishing why the incident happened. Happens after mitigation, not during.

**Sync job** — A scheduled process that writes data from one system to another on a timed interval (e.g., every fifteen minutes). A corrupted sync job is a recurring harm engine until paused.

**Feature flag** — A runtime switch that enables or disables a code path without a deploy. Flipping a flag is often the fastest mitigation available when a recent flag change is suspected.

**Rollback** — Deploying the previously-known-good artifact in place of the current one. Does not require understanding what the new artifact did wrong.

**Token rotation** — Invalidating a credential (API key, OAuth token, service account secret) and issuing a new one. Breaks all connections using the old credential, good and bad alike.

**Fail over** — Switching to a standby replica or backup system. Used when the primary system's state is suspect.

**Webhook consumer** — A process that listens to and processes inbound event streams from a vendor or upstream system. Stopping the consumer stops the processing of whatever the stream contains, good or bad.

**Vendor API bump** — A change to a third-party API's behavior, field names, payload shape, or authentication requirements, made by the vendor without your involvement. Common and underappreciated source of integration incidents in a SaaS estate.

**Containment declaration** — A formal statement during an incident that the blast radius has stopped growing. Not a resolution — diagnosis and repair follow.

---

## Going deeper

The principle behind mitigation-first has a name in resilience engineering: **stop the propagation before you understand the fault**. In complex distributed systems, understanding the fault can take hours. Propagation does not wait. The fastest path to a bounded incident is a lever that breaks the propagation path, even if you do not yet know which propagation path is the one at fault.

For AI-generated connectors specifically — the Lovable, Base44, and Cursor-generated glue that increasingly wires SaaS estates together — the "what changed?" question has an extra dimension. AI-generated code is often regenerated rather than incrementally modified. A connector that was working yesterday may have been fully regenerated today in response to an unrelated change request, and the regeneration may have silently altered a field mapping or removed a null-check. Traditional version control diffs help here only if the generated artifact was committed before regeneration. This is an argument for treating AI-generated connectors with the same change-management discipline as hand-written code: commit before you regenerate, so you always have a known-good artifact to roll back to.

The deeper lesson is about the economics of reversibility. Mitigation actions — pausing, rolling back, flipping flags — are designed to be undone. They have a cost (disruption to the flow that was running), but that cost is bounded and temporary. Prolonged corruption has an unbounded cost: record repair, participant trust, compliance exposure, manual audit hours. In that economic frame, the question is never "do I understand enough to pull the lever?" The question is "what is the cost of waiting one more minute?" Almost always, the answer is: higher than the cost of the lever.

In Rung 7 of this guide, you will reconstruct the factual timeline of an incident — time-to-detect, time-to-mitigate, time-to-resolve. The mitigation timestamp you log in step 3 of the workflow above is one of the three most important data points in that reconstruction. The gap between "harm started" and "lever pulled" is the window of compounding damage. Every improvement to your mitigation practice narrows that window. That narrowing is one of the most concrete ways to demonstrate to an operations leader that the program is working.
