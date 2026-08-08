# Credibility Deposits
> Influence runs on a trust account you fund with kept commitments — and you can't withdraw what you never deposited.

**Tier:** 2/10 - Credibility Banker | **Lesson handle:** `credibility-deposits`

## Intuition

Rung 1 established that being right isn't enough: decisions get made through people, and people follow those they trust. This rung is about where that trust comes from, mechanically — not as a vibe, but as something you build on purpose, deposit by deposit.

The banking metaphor is old and it survives because it's accurate. Every interaction with a colleague either deposits into or withdraws from an account they keep on you — mostly unconsciously. You deposit when you say you'll do a thing and the thing appears, on time, at the quality promised. You withdraw when you ask them to take a risk on your word: adopt your proposal, spend their sprint on your migration, back you in a meeting where their own credibility is now attached to yours. Withdrawals against a funded account clear. Withdrawals against an empty one bounce — and the bounce fee is steep, because a bounced withdrawal is itself a giant withdrawal ("this person asks big and can't back it up").

Here's the part engineers get wrong: they think the account is funded by competence. It isn't. It's funded by *demonstrated, witnessed* competence attached to *kept commitments*. You can be the strongest engineer in the building and have a zero balance with the platform team, because they've never seen you deliver anything — all they've seen is your opinions in Slack. The account is per-relationship and per-audience. Your balance with your own team does not transfer to the org next door. This is why brilliant engineers who transfer teams are often shocked to discover they're starting from nothing: the account didn't move with them, only the resume did.

Will Larson makes a version of this point throughout *Staff Engineer*: staff-level influence rests on a track record of getting things done, and "getting things done" is judged by others, on results they can see, not on effort or intelligence they have to take on faith. Cohen and Bradford's *Influence Without Authority* frames the same thing as a precondition for exchange: nobody trades with a counterparty they don't trust to deliver their side.

So rung 2 is deliberately boring. Before stakeholder maps, before persuasive design docs, before any of the clever stuff: fund the account. Say small things, do them visibly, flag slips before they land, own mistakes fast, finish what you start. Then, and only then, do the later rungs work.

## What's actually happening

### The account model, precisely

Think of credibility as a ledger each colleague keeps on you with three properties:

1. **It's asymmetric.** Deposits are small and slow; withdrawals are large and fast. A dozen kept small commitments might fund one medium ask. One blown deadline that you never acknowledged can wipe out months. This asymmetry isn't unfair — it's rational. A kept commitment is weak evidence (maybe it was easy); a broken one that you hid is strong evidence (you'll hide the next one too).
2. **It's per-observer.** There is no global "credibility score." The staff engineer trusted deeply by the infra org may be an unknown quantity to product engineering. When you plan an influence campaign (later rungs), you're really asking: *what's my balance with each specific person I need?*
3. **It compounds through witnesses.** A deposit made in public — a commitment kept where five people saw both the promise and the delivery — funds five accounts at once. This is why *visible* matters as much as *kept*, and it's the honest version of self-promotion: not claiming credit loudly, but making the promise and the delivery legible to the people whose accounts you need funded.

### The say-do ratio

The single number the account tracks is your **say-do ratio**: of the things you said you'd do, what fraction happened as stated? The phrase circulates widely in leadership writing (it's a staple of management literature rather than one author's coinage), and the operational insight is this: **you control both the numerator and the denominator.**

Most engineers try to raise the ratio by heroically doing more. The leverage is actually in the denominator — *say less, and say it more precisely*. "I'll look into the flaky tests" is a commitment you will half-remember and they will fully remember. "By Thursday I'll have a list of the top five flakiest tests with a suspected cause for each" is a commitment sized to be kept and shaped to be verified. Vague promises are the silent killer of say-do ratios, because the listener resolves the ambiguity in their favor and grades you against a promise you didn't think you made.

Corollary: the fastest credibility-builder available to anyone joining a new team is a string of **small, precise, short-horizon, publicly-observable commitments**. Not one heroic project — twelve small kept promises in six weeks. The account funds faster on frequency than on magnitude, because each kept promise is a fresh data point and trust is built on data points.

### Why slips must be flagged early

Every real commitment carries schedule risk. The account doesn't actually punish slipping — it punishes *surprise*. Compare:

- "Heads-up: the migration script hit an edge case with the legacy tenants. I'm now looking at Wednesday instead of Monday. If Monday is load-bearing for you, tell me and I'll cut scope to make it." — This is, weirdly, a **deposit**. You demonstrated that you track your own commitments, that you tell the truth when it's uncomfortable, and that you protect the other person's planning. Their model of you improves: *when this person is silent, things are on track.*
- Saying nothing, then delivering Wednesday. — Withdrawal. Not because of the two days, but because they now know your silence means nothing. Every future commitment from you must be actively monitored, which makes you expensive to depend on.

That last sentence is the deep mechanic. **Credibility is what lets people depend on you cheaply.** A high-credibility engineer can be handed a problem and forgotten about; a low-credibility one requires follow-up, status-chasing, and contingency plans. Organizations route work — and influence — toward the people who are cheap to depend on.

### Owning mistakes: the counterintuitive deposit

Engineers instinctively treat a visible mistake as a withdrawal to be minimized: soften it, spread the blame, hope nobody notices. The account math says the opposite. The mistake already happened; the withdrawal is booked. The only live question is what your *handling* of it deposits or withdraws.

Fast, specific, unprompted ownership — "I broke the deploy; the migration I merged Friday didn't handle null org IDs; it's reverted; here's what I'm changing so I don't repeat it" — is one of the largest single deposits available to you, precisely because it's expensive to fake and everyone knows it. It proves the thing the account exists to predict: *what will this person do when the truth is inconvenient?* Blameless-postmortem culture (popularized by the SRE world) institutionalizes exactly this insight: organizations that make ownership cheap get told the truth sooner.

The failure modes on either side: over-apologizing (grovel is noise, not signal — one clean ownership statement, then move to remediation) and the non-apology ("mistakes were made," "the deploy had issues"). Passive voice in an incident summary is a withdrawal that fools no one.

### Finishing things

Larson is blunt about this in *Staff Engineer*: partial credit is mostly not a thing. An 80%-done project that quietly stalls doesn't bank 80% of a deposit — it banks a withdrawal, because what witnesses saw was a commitment that didn't complete. Starting things is cheap and fun and visible; finishing is expensive and dull and *more* visible than you think. The engineers with fat credibility accounts are disproportionately the ones known for landing things: the migration actually completed to 100%, the doc actually shipped, the flag actually got cleaned up. If you have three things at 80%, the highest-yield credibility move available to you today is to finish one of them and say so.

### Competence must be seen to count

This is the clause that makes modest engineers uncomfortable, so state it carefully. The account is funded by *witnessed* evidence. Work nobody can see funds nobody's account — not because colleagues are shallow, but because they literally have no data. The honest fix is not bragging; it's **making the promise-delivery pair legible**:

- Commit in a channel, deliver in the same channel, with a link to the artifact.
- Write the two-paragraph "what shipped and what it means for you" note.
- Demo the small thing at the team demo instead of deciding it's too small.

The test for whether visibility work is honest: are you making *claims* louder, or making *evidence* easier to find? The first is self-promotion; the second is just good bookkeeping for accounts other people are keeping anyway. (Rung 10 returns to this for glue work, via Tanya Reilly's "Being Glue.")

### Patience: don't ask big on a low balance

The last mechanic is timing. Every ask you make is sized against your balance with that audience. Ask for a two-quarter architectural bet when your balance is three weeks of small kept promises, and the answer is no — and the *no is itself expensive*, because now there's a precedent of declining you. The disciplined move when the balance is low is to shrink the ask ("let me spike this for three days and show you") rather than to argue harder. Rungs 4-6 are all techniques for shrinking asks; they only work on top of this rung's funding.

```mermaid
flowchart TD
    A[Make a commitment] --> B{Sized and stated precisely?}
    B -- No --> B2[Rewrite it: scope, date, deliverable, witness] --> A
    B -- Yes --> C[Work it]
    C --> D{Still on track?}
    D -- Yes --> E[Deliver where the promise was made]
    D -- No --> F[Flag the slip EARLY: new date + option to cut scope]
    F --> C
    E --> G[Deposit banked with every witness]
    C --> H{Made a mistake?}
    H -- Yes --> I[Own it fast, specifically, unprompted + remediation]
    I --> G
    G --> J{Balance high enough for the ask you want?}
    J -- Yes --> K[Make the withdrawal - the bigger ask]
    J -- No --> L[Shrink the ask, keep depositing]
    L --> A
```

**The whole rung in one loop: precise promise, early slip-flag, visible delivery, fast ownership — and never ask bigger than the balance.**

## The workflow (copy this)

A concrete regimen. It assumes you're either new to a team or repairing/building standing with a specific audience (a partner team, a skeptical principal, a director).

1. **Inventory your open loops.** List everything you've said you'd do — in standups, Slack threads, code review comments, hallway conversations — that hasn't visibly completed. Each open loop is a slow leak. Verify: the list exists and every item has a disposition (finish, renegotiate, or explicitly close: "I said I'd look at X; I'm not going to get to it — flagging so no one's waiting on me"). That closing message feels like an admission; it's actually a deposit.
2. **Rewrite your standing commitments precisely.** For each live commitment, make sure it has: a deliverable a stranger could verify, a date, and a witness (said somewhere the audience can see). Verify: you could paste each one into a channel and nobody would ask "what does done mean?"
3. **Run a six-week small-deposits campaign.** Pick 1-2 small, useful, *finishable* items per week aimed at the audience whose account you're funding: the flaky test they curse, the missing runbook, the review they've been waiting on. Commit publicly, deliver publicly, same venue. Verify: at week six you can point at 8-12 promise-delivery pairs with links.
4. **Install the slip rule.** Personal policy: the moment your confidence in a date drops below roughly 80%, you flag it — new date, plus an offer to cut scope. Never let the deadline arrive carrying news. Verify: zero commitments in the campaign slipped *silently*.
5. **Pre-write your ownership template.** So you don't fumble under adrenaline: *what happened, impact, what I did, what changes*. Four sentences, active voice, no hedging, sent before anyone asks. Verify: it exists in your notes before you need it.
6. **Finish one stalled thing.** Pick your most visible 80%-done item and drive it to actually-done, then announce completion where the original commitment lives. Verify: the word "done" is posted with a link.
7. **Only then, size an ask against the balance.** When the bigger ask comes (your proposal, your migration, your process change), check: has *this specific audience* seen me deposit? If not, shrink the ask to spike-size and keep funding.

### A worked dialogue: the slip flag

**Priya (staff engineer)** committed the auth-service rate-limiting rollout for Friday. Wednesday, she finds the config system doesn't support per-tenant overrides.

> **Priya (Slack, #platform, Wednesday 10am):** Heads-up on the rate-limiting rollout I committed for Friday: the config layer can't do per-tenant overrides, which enterprise tenants need. Two options: (a) ship Friday with a global limit only, per-tenant follows next week; (b) slip the whole thing to Wednesday and ship complete. @Marcus — your team's launch depends on this; which hurts you less?
>
> **Marcus (EM, partner team):** Global-only Friday works for our launch, per-tenant next week is fine. Thanks for the early flag.
>
> **Priya:** Done — global limit Friday, per-tenant EOD next Wednesday. I'll post here when each lands.

Count the deposits: she surfaced the slip two days early, converted it into a choice for the affected party, re-committed precisely, and named where delivery will be announced. Marcus's account on Priya just went *up* — off the back of bad news. Now the anti-pattern:

> **Devon (Friday 4:55pm, after Marcus asks for status):** Yeah, rate limiting hit some issues, config stuff is being weird. Probably next week sometime?

Same slip. But it arrived late, extracted rather than offered, vague on cause, vague on the new date. Marcus now knows Devon's commitments require monitoring. Devon is more expensive to depend on than he was Monday — and Devon may well be the stronger engineer of the two. The account doesn't care.

### A worked dialogue: owning the mistake

> **Sam (staff engineer, #eng-incidents, unprompted, 25 minutes after detection):** The 502s from 2:10-2:35 were mine. My connection-pool change assumed the sidecar reuses connections; in prod it doesn't, and we exhausted the pool. I've reverted, error rates are back to baseline, and I'm adding a load test that would have caught this to CI before I re-attempt. Postmortem doc by tomorrow noon.

Four sentences: what, why, done, changed. No groveling, no passive voice, sent before anyone traced it to him. In most orgs this message *raises* Sam's standing — the incident cost something, but the handling bought more.

## Produce the artifact

Build a **Commitment Ledger** — a single markdown file you keep privately and update in five minutes on Fridays.

```markdown
# Commitment Ledger — [your name]

## Live commitments
| Committed | To whom / where (witness) | Deliverable (verifiable) | Due | Confidence | Slip flagged? |
|---|---|---|---|---|---|
| Jul 8 | #platform, Marcus | Per-tenant rate limits live in prod | Jul 16 | 85% | n/a |

## Closed this month
| Committed | Delivered | On time? | Where announced |
|---|---|---|---|

## Slips and how they were flagged
| Commitment | Flagged how early? | Renegotiated to |
|---|---|---|

## Balance check (per key audience)
| Audience | Recent deposits they witnessed | Biggest ask I could make today |
|---|---|---|
| Platform team | 3 (links) | A one-sprint spike, not yet the full migration |
```

Rules for the ledger:

- Anything you *said* out loud goes in, even hallway remarks — if they might remember it, it's a commitment.
- Confidence below ~80% triggers the slip rule *this week*, not at the deadline.
- The "Balance check" section is the point: it forces the rung's core discipline — sizing asks against per-audience balances instead of against how right you are.

Do this for one month. The immediate effect is fewer forgotten promises; the durable effect is that you start *making* commitments differently, because you know each one is going on the ledger.

## Pitfalls

- **Funding the ratio by saying nothing.** A perfect say-do ratio on zero commitments builds zero credibility. The account needs data points; hiding from commitments is a different way of being unknown. Commit small and often, not never.
- **Confusing effort with deposits.** Sixty-hour weeks that produce no witnessed promise-delivery pairs fund nothing. Brutal, but the ledger doesn't have an effort column.
- **The heroic overcommit.** Promising big to impress, then scrambling. One spectacular delivery funds less than five boring ones, and one spectacular miss can zero the account. Bank frequency.
- **Silent scope-shrinking.** Delivering "done" on a quietly narrowed version of the promise. When the gap surfaces — it surfaces — it reads as a hidden slip, the most expensive kind. Renegotiate scope out loud instead; that's a deposit.
- **Treating your home-team balance as portable.** Walking into a cross-team forum spending credibility those people never saw you earn. Check the balance *with that audience* before asking (this pitfall matures into rung 8's material).
- **Relitigating instead of owning.** Responding to your own miss with context, mitigation, and "well, actually" before the ownership sentence. Ownership first, context second — reversed order converts a potential deposit into a withdrawal.
- **Hoarding a fat balance forever.** The opposite failure: never spending. The account exists to be drawn on for the decisions that matter (rung 10 covers spending it deliberately). Deposits without eventual withdrawals is just... doing tickets.

> **Common misconception:** "Credibility comes from being right — if my technical calls keep proving out, trust follows automatically." No. Being right funds the account only when the *prediction was witnessed before the outcome* and attached to something you delivered. Quiet correctness reads as hindsight; competence must be seen, and commitments must be kept in public, for the account to move. This is Larson's "being right isn't enough" from rung 1, cashed out mechanically: right + unwitnessed = balance unchanged.

## Terms used

- **Credibility account** — the running, per-observer ledger of trust a colleague keeps on you, funded by kept commitments and drained by asks and misses.
- **Deposit / withdrawal** — an interaction that raises / draws on that trust: kept promises, early flags, and owned mistakes deposit; asks, silent slips, and hidden misses withdraw.
- **Say-do ratio** — fraction of stated commitments that happened as stated; improved fastest by controlling the denominator (fewer, more precise promises). A management-literature staple, not one author's invention.
- **Slip flag** — proactively announcing a likely miss early, with a new date and a scope-cut option; converts a slip from surprise (withdrawal) into demonstrated reliability (deposit).
- **Open loop** — anything you said you'd do that hasn't visibly completed or been explicitly closed; each one leaks credibility.
- **Witness** — the person or channel that saw both the promise and the delivery; deposits only register with witnesses.
- **Blameless postmortem** — SRE-popularized practice of analyzing failures without punishing the reporter, which makes fast ownership cheap.
- **Exchange model (Cohen & Bradford)** — influence as trade between colleagues; credibility is the precondition, since nobody trades with someone who might not deliver their side (rung 3 develops the trade itself).

## Going deeper

- **Cohen & Bradford, *Influence Without Authority*** — chapters on building trust as the foundation of exchange; rung 3 picks up their currencies model directly.
- **Will Larson, *Staff Engineer: Leadership Beyond the Management Track*** — especially the "Getting things done" and "Being visible" threads; Larson's collected guides at staffeng.com include practitioner stories that are essentially credibility-account case studies.
- **Tanya Reilly, "Being Glue"** (talk + essay) — what happens when real work goes unwitnessed; previewed here, developed at rung 10.
- **Google SRE Book, "Postmortem Culture: Learning from Failure"** — the institutional version of owning mistakes fast.
- Look ahead in this ladder: rung 3 (what to trade once you're trusted), rung 5 (spending small amounts of credibility to harvest objections early), rung 10 (spending the account deliberately).

## Check yourself

1. Why does improving your say-do ratio via the denominator beat improving it via the numerator, and what does a "denominator-improved" commitment look like concretely?
2. A teammate is going to miss a date by three days. Explain, in account terms, why flagging it on day one can be a net deposit while delivering silently three days late is a withdrawal — even though the delivered artifact is identical.
3. You just joined a new org with a strong track record elsewhere. What does the per-observer property of the credibility account predict about your first big proposal, and what's the disciplined alternative?
4. What distinguishes honest visibility work from self-promotion, and why is visibility a *requirement* of the account model rather than optional polish?
5. Your last project sits at 80% and has stalled. Why does the account likely read this as a withdrawal rather than 80% of a deposit?

<details><summary>Answers</summary>

1. The numerator strategy (do more) hits effort limits and encourages overcommitment; the denominator strategy (promise less, more precisely) is fully under your control and removes the ambiguity that lets listeners grade you against promises you didn't intend. Concretely: replace "I'll look into the flaky tests" with "By Thursday I'll post the five flakiest tests with a suspected cause for each" — verifiable deliverable, date, and implicit witness.
2. The account tracks predictability, not just outcomes. An early flag proves your silence is meaningful and your commitments are self-monitored, making you cheap to depend on — that's the deposit. A silent slip proves your commitments require external monitoring, raising the cost of depending on you — that's the withdrawal. The artifact is the same; the information about *you* is opposite.
3. The account is per-observer, so your balance here is near zero regardless of your history: a big first ask will likely bounce, and the bounce itself costs standing. The disciplined alternative is a small-deposits campaign (small, precise, short-horizon, public commitments) and shrinking the big ask to spike-size until this audience has witnessed deposits.
4. Honest visibility makes *evidence* easier to find (commit and deliver in the same public venue, link the artifact, write the short "what shipped" note); self-promotion makes *claims* louder. Visibility is required because deposits only register with witnesses — unwitnessed competence gives observers no data, so the account literally cannot move.
5. Witnesses saw a public commitment that never visibly completed; partial credit mostly isn't a thing (Larson). The open loop reads as a broken promise, not a fractional kept one. Finishing and announcing one stalled item is therefore one of the highest-yield deposits available.

</details>

## TL;DR

- Credibility is a per-observer account: deposits are slow and small, withdrawals fast and large, and none of it transfers automatically between audiences.
- The tracked number is your say-do ratio — and the leverage is the denominator: fewer, smaller, *precise* commitments (deliverable + date + witness).
- Frequency beats magnitude: twelve small kept promises fund the account faster than one heroic delivery.
- Slips aren't punished; surprises are. Flag at ~80% confidence lost, with a new date and a scope-cut option — an early flag is a deposit.
- Own mistakes fast, specifically, unprompted: what happened, impact, what I did, what changes. Handling the miss well can bank more than the miss cost.
- Finishing is the deposit; 80%-done is an open loop that reads as a broken promise. Close or renegotiate every open loop explicitly.
- Competence must be witnessed: put the promise and the delivery in the same public venue. Make evidence findable, not claims louder.
- Never ask bigger than your balance with *that* audience — shrink the ask (spike, prototype) and keep depositing instead of arguing harder.
- Keep a Commitment Ledger: live commitments, closed pairs, slip flags, and a per-audience balance check, reviewed weekly.
- Canon: Cohen & Bradford (trust as precondition for exchange), Larson's *Staff Engineer* (getting things done, being right isn't enough), SRE blameless postmortems (cheap ownership).
