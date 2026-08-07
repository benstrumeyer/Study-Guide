# When It Goes Wrong — Exceeding Your Custody

> The defining moment isn't the careful migration; it's the twenty minutes after you realise you ran the update against the wrong environment.

**Tier:** Expert
**Lesson handle:** Write your disclosure trigger list before you need it, and rehearse the first sentence.

## TL;DR

- You have **exceeded your custody** the instant you touch data you weren't authorised to touch, in a way or a volume you didn't intend. This includes the quiet versions: a query that returns more rows than the predicate implied, an export that lands in the wrong bucket, a credential pasted into the wrong terminal window.
- The first move is **containment, not fixing**. Stop the process, preserve state, and do not start quietly undoing things — uncoordinated remediation destroys the evidence (including access logs) that would tell anyone, including you, what actually happened.
- **Containment is not cover-up.** The line between "I stopped, preserved evidence, and told someone" and "I quietly restored it and said nothing" is the line between a mistake and misconduct — because your organisation may have legal notification obligations that depend entirely on facts only you currently hold.
- Multiple regulatory clocks can start the moment you become aware of an incident, and they run in parallel, not in sequence. The practical rule is to **work to the shortest applicable deadline** — which is impossible if the one person who knows is still deciding whether to say anything.
- This is engineering guidance, not legal advice. It exists so you recognise the moment and act inside the first twenty minutes; your organisation's incident-response process and counsel own everything from declaration onward.

## Intuition

Every other lesson in this guide describes how to hold data well: copy before you delete, write the rollback before you run the operation, scope the blast radius, keep the chain of custody intact in motion. This lesson is about the moment all of that discipline still wasn't enough — because a wrong environment variable, a stale connection profile, a script that resolved `%ENV%` to `prod` instead of `staging`, or a moment of simple fatigue put you somewhere you didn't mean to be.

The instinct in that moment is almost universal and almost always wrong: **fix it quietly, fast, before anyone notices.** It feels responsible — you caused the problem, you're taking ownership, you're sparing everyone the disruption. It is actually the single most dangerous thing you can do, for a reason that has nothing to do with courage or honesty in the abstract: **fixing destroys the evidence needed to know how bad it was.** If you restore the row before anyone has captured the audit log showing who else read it, you've made it permanently impossible to answer "who saw this and when" — a question you do not get to answer unilaterally, because the answer may determine whether your company owes disclosure to a regulator, a client, or the people whose data it is.

The senior-engineer version of "I take ownership" is not "I quietly fixed it." It's "I stopped everything, wrote down exactly what I did and when, and told the person whose job it is to decide what happens next — within minutes, not after I'd tried to make it go away."

## What's actually happening

Three separate things are colliding in the twenty minutes after a custody-exceeding event, and conflating them is what causes people to freeze or hide:

1. **The technical incident** — data was read, written, deleted, or exported outside its intended scope. This is the part engineers are trained to think about: what's broken, how do I fix it.
2. **The evidentiary window** — for a short period, the system holds a true, un-tampered record of exactly what happened: which rows, which queries, which credential, which timestamp, which downstream reads. Every remediation action you take before that record is captured (a rollback, a re-run, a delete-and-reload) risks overwriting or obscuring it.
3. **The disclosure clock** — separate from both of the above, certain facts (a suspected breach of personal data, PHI, or financial records) may trigger legal notification obligations that start ticking from the moment someone in the organisation "becomes aware," not from the moment it's confirmed, not from the moment it's fixed, and not from the moment leadership is comfortable talking about it.

The failure mode is treating this as one problem — "the bug" — and solving only layer 1, alone, quietly, because that's the part that feels like your job. It isn't only your job anymore the moment it involves data you were trusted with. Layers 2 and 3 belong to the organisation, and the organisation cannot act on them if you haven't told anyone.

## The principle, stated precisely

**The commitment:** the moment I recognise I have exceeded my custody, my first action is to stop and preserve, my second action is to tell someone with the authority to decide what happens next, and I do not attempt unsupervised remediation in between.

What this rules out:
- Quietly running a corrective `UPDATE` or restore before anyone else knows an incident occurred.
- Deciding on your own that "it's fine, nobody will have seen it" — you cannot know that without the access logs, and reasoning your way to that conclusion privately is exactly the failure mode this principle exists to prevent.
- Treating "I already fixed it" as an acceptable substitute for "I told someone it happened." Fixing without disclosing removes the organisation's ability to meet obligations it may not even know it has.
- Waiting until you're certain how bad it is before saying anything. Certainty is not the bar for telling someone; recognition is.
- Clearing your own terminal history, closing the tab, or otherwise reducing the trace of what you did — even with good intentions ("tidying up"), this reads identically to concealment after the fact.

## The workflow (copy this)

The moment you recognise you've exceeded custody — ran against the wrong environment, an export went somewhere it shouldn't, a query returned data outside your scope, a credential ended up in the wrong place:

1. **Stop.** Kill the running process, close the connection, do not issue another statement against the same target. Do not "just quickly" undo it.
2. **Do not touch it further.** No corrective queries, no manual restores, no deletes of what you created. Every additional action is another thing that has to be reconstructed later and another opportunity to make the picture worse.
3. **Capture what you know, immediately, in writing, timestamped.** What command or script ran, against what connection string/environment, at what time, what you believe it touched (table, rows, file, bucket), and what you have *not* yet verified. Do this in a place that survives you closing your laptop — a ticket, an incident channel, an email — not a scratch note only you can see.
4. **Tell someone with the authority to act — immediately**, not after you've assessed severity. That's your lead, your manager, whoever your organisation's incident-response process names as the first contact. State it plainly: what happened, what you've stopped, what you have not touched.
5. **Preserve the evidence that scopes the incident.** Access logs, query logs, the exact rows or objects affected, any export destination — these establish who could have read what, and they are exactly what uncoordinated "fixing" tends to overwrite.
6. **Hand off to the incident-response process.** From here, containment scope, notification decisions, and remediation sequencing are a coordinated decision, not a solo one. This lesson stops at the handoff — see [../../incident-response/_index.md](../../incident-response/_index.md) for what happens from declaration onward.

```mermaid
flowchart TD
    A[Realize you exceeded custody] --> B[STOP — kill the process, close the connection]
    B --> C[Do NOT self-remediate]
    C --> D[Write down: what, where, when, what's unverified]
    D --> E[Tell someone with authority — immediately]
    E --> F[Preserve logs and affected state]
    F --> G[Hand off to incident-response process]
    C -.->|"tempting but wrong"| X[Quietly restore and say nothing]
    X -.-> Y[Mistake becomes misconduct]
```
*The twenty-minute path: stop and disclose before you touch anything further. The dotted branch is the one that turns a mistake into misconduct.*

## How you prove you held it

A principle nobody can check is decoration — here's what the check looks like for this one:

- **The timestamp gap.** Compare the timestamp of the triggering event (the bad query, the misdirected export) against the timestamp of your first disclosure message. A short, honest gap is the artifact that demonstrates the principle was followed. A long gap, or a disclosure that only appears after someone else noticed, is the artifact that shows it wasn't.
- **The access log, untouched.** Can someone pull the read/query log for the affected table or object covering the incident window, with no gaps and no signs it was queried-then-cleared by the person who caused the incident? That log is the actual evidence the "manage blast radius" and "attributable action" principles from earlier lessons were built to produce — this is the moment they get used.
- **A written incident note that predates the fix.** If the remediation ticket exists but there's no note, message, or ticket describing the problem *before* the fix was applied, that's the check failing in the specific way this lesson warns about.
- **The affected-scope statement, revisable.** "I believe it touched X" written early and updated as more is learned, versus a single after-the-fact summary written once everything was already resolved — the former is checkable disclosure, the latter is retrospective narrative.

## Produce the artifact

Write the first disclosure message you would actually send, right now, before you need it — this is your **disclosure trigger list and first-sentence rehearsal**:

```text
INCIDENT NOTE — [timestamp]

What I did: [exact command/script, connection target, environment]
What I believe it affected: [table/rows/object/bucket — best current estimate]
What I have NOT verified yet: [be explicit about the unknowns]
What I've stopped: [process killed / connection closed / no further action taken]
What I have NOT done: [no corrective queries run, no restores attempted]

Reporting to: [name/role]
Time of event: [as best known]
Time of this report: [now]
```

Draft your own **disclosure trigger list** — the short list of conditions under which you commit, in advance, to sending a note like this without waiting to assess severity first. A reasonable starting list:

- A write, delete, or export ran against an environment or scope you did not intend.
- A query returned rows or a volume you did not expect, and you cannot immediately rule out that it was read or exported further.
- A credential was entered, pasted, or transmitted somewhere other than its intended destination.
- You are not sure whether something counts — uncertainty itself is on the list, because "I wasn't sure so I didn't say anything" is the exact failure mode this lesson targets.

Then **rehearse the first sentence** — literally say it out loud once. "I need to report that I just ran a migration script against production instead of staging." The rehearsal matters because the sentence is hardest to say the first time, under real pressure, and having said it once in the abstract makes it far more likely you say it immediately instead of after you've talked yourself into a delay.

## Pitfalls

- **Treating "I already fixed it" as equivalent to disclosure.** It isn't. Fixing without telling anyone removes the organisation's ability to assess and meet obligations it may have — obligations that depend on facts only you hold in that moment.
- **Waiting for certainty before reporting.** You will rarely be certain in the first twenty minutes. Recognition, not certainty, is the trigger.
- **Assuming "nobody will have seen it" without evidence.** This is a private judgment call about something the access log — not your intuition — is built to answer. Preserve the log; don't reason around it.
- **Cleaning up your own trace "to reduce noise."** Clearing history, closing tabs, deleting your own export before anyone reviews it — regardless of intent, this is indistinguishable from concealment once someone else is reconstructing the timeline.
- **Conflating the technical fix with the disclosure decision.** They are handled by different people on different timelines. Fixing fast is good; fixing *instead of* disclosing is the failure.
- **Assuming one clock.** If the incident touches EU personal data and US health data and a state resident's financial data simultaneously, three notification regimes may all be running at once, on different deadlines, from the same moment of awareness.
- **Treating this as a legal question you're unqualified to answer, and therefore not raising it at all.** You're not being asked to determine notification obligations — that's for legal/compliance. You're being asked to surface the facts fast enough that the people who *do* determine that have time to.

## Common misconception

> "If I fix it quietly and nobody notices, no harm was done."

Harm isn't measured by whether anyone notices — it's measured by what was actually read, copied, or exposed, which only the preserved log can establish. Fixing it quietly doesn't undo that; it just removes the evidence anyone would need to find out, and removes the organisation's chance to meet obligations that may already exist independent of whether the mistake is visible.

> "Disclosure is a legal/compliance decision, so an engineer reporting up isn't really 'disclosure' yet — I can wait until I'm sure."

Internal disclosure — telling the person whose job it is to decide — is the trigger event for everything downstream, including any external notification clock. Waiting to be "sure" before you say anything internally is functionally the same as sitting on a clock that may already be running.

> "The rollback script is ready, so acting immediately to restore is the responsible thing to do."

Having a rollback ready (Lesson 3) is exactly right — for a coordinated remediation *after* disclosure and evidence preservation. Running it solo, before anyone else knows, converts a documented, reversible operation into an unsupervised action that can overwrite the very log needed to scope the incident.

## Check yourself

<details>
<summary>You run a script against what you believe is staging and a downstream Slack alert fires that only exists in production. What is your very first action?</summary>

Stop — don't run another statement, don't try to "confirm" by querying further against the same target. Then capture what you know in writing and tell someone with authority to act. Confirming or fixing comes after disclosure, not before.
</details>

<details>
<summary>Why is "I already restored the correct data, so I don't need to report it" specifically dangerous, even if the restore was technically successful?</summary>

Because the restore may have overwritten the access-log evidence needed to determine who read the data before it was corrected, and because the organisation may have a notification obligation that depends on facts about the exposure window — facts that no longer exist to be assessed once the restore has happened silently.
</details>

<details>
<summary>Name two distinct regulatory notification clocks that could start from the same incident, and what triggers each.</summary>

GDPR: notification to the supervisory authority without undue delay, and where feasible not later than 72 hours from the controller becoming aware of a qualifying breach. HIPAA: a 60-day window from discovery for notifying affected individuals, subject to law-enforcement delay requests and any stricter state law. Both can start from the same event if it involves EU personal data and PHI simultaneously.
</details>

<details>
<summary>Why is "work to the shortest applicable deadline" the practical rule when multiple regimes could apply, and what does that rule assume must already have happened?</summary>

Because different regimes' clocks run independently and the organisation must not miss any of them; meeting the tightest one satisfies the others' timing even if scope differs. The rule assumes disclosure has already happened early enough that anyone is even tracking the clocks — it fails immediately if the person who knows the facts hasn't told anyone yet.
</details>

<details>
<summary>What's the difference between "containment" as taught in this lesson and "cover-up," given that both can look like "I stopped and I'm not talking about it publicly"?</summary>

Containment means you stopped, preserved the evidence, and told the people internally who need to know and can act — silence is directional (not broadcasting externally before the organisation decides how) but full disclosure has happened where it needs to. Cover-up means the people who need to know don't know — the mistake was hidden rather than contained, and the organisation loses the ability to assess or meet any obligations it may have.
</details>

<details>
<summary>Your organisation has no formal incident-response process and you're not sure who "someone with authority" even is. Does that change your first action?</summary>

No — it changes who you tell, not whether or how fast. Escalate to whoever is the most senior person reachable (your manager, a team lead, whoever owns the affected system) immediately, and say so explicitly in your note if the reporting path is unclear. The absence of a clean process is itself something worth naming in the disclosure, not a reason to delay it.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: custody, blast radius, chain of custody, notification obligation, breach, PHI, personal data, controller (GDPR), disclosure clock.

## Going deeper

- [../../incident-response/_index.md](../../incident-response/_index.md) — everything from the moment an incident is declared onward: triage, coordinated remediation, external communication, postmortems. This lesson stops at the handoff; that guide owns the process.
- [L04-manage-blast-radius.md](./L04-manage-blast-radius.md) — the access logs and scoped credentials this lesson leans on for evidence exist because of the containment structures taught there.
- [L02-never-destroy-the-source.md](./L02-never-destroy-the-source.md) and [L03-every-operation-is-reversible.md](./L03-every-operation-is-reversible.md) — the rollback discipline that makes coordinated remediation possible *after* disclosure, as opposed to solo remediation before it.
- [../../privacy-compliance-law/_index.md](../../privacy-compliance-law/_index.md) — the legal regimes themselves (GDPR, HIPAA, state breach-notification statutes) in full; this lesson only teaches the engineer's behaviour in the moment, not the law.
- [L10-building-a-custody-culture.md](./L10-building-a-custody-culture.md) — why honest early reporting only happens where reporting a mistake is survivable, and how to build that culture before you need it.
