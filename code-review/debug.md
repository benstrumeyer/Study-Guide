---
tags: [code-review, collaboration, engineering-practice, debugging]
---

# Code Review: Debugging at Staff Level

> When the *review practice itself* is broken — stalled queues, rubber stamps, defensive authors, reviewers who've become bottlenecks — this is the playbook for diagnosing the failure, localizing its cause, and stabilizing before you root-cause.

Most guides teach you to review code. This one teaches you to debug *the review process* when it stops working — because a review culture fails the same way a system does, and a staff engineer diagnoses it the same way: by symptom, in order, resisting the obvious wrong cause. The failures here are social and structural, not syntactic, but they are just as real and just as diagnosable. A review loop that has quietly stopped catching bugs while everyone keeps clicking approve is exactly like a monitoring system that's been silently dropping alerts: green on the surface, rotten underneath. This page assumes the vocabulary of [the concepts ladder](./concepts.md) and the instruments of [tools.md](./tools.md).

---

## How this layer fails

The review practice has characteristic failure modes, and naming them precisely is half the diagnosis:

- **The rubber stamp.** Approvals arrive without reading. The tell is velocity without findings: large diffs approved in two minutes, "LGTM" with zero comments on a 600-line change. This is the most dangerous failure because it *looks like health* — high throughput, fast merges — while review has silently stopped happening. The unreviewed code is now laundered with a name next to it.
- **The stalled queue.** PRs sit for days. Authors context-switch away, branches rot, merge conflicts pile up, and the cost compounds: every day a change waits is a day of value not shipped and a day of the author's context evaporating.
- **The bottleneck reviewer.** One person's approval is required on everything, and the whole team's velocity is gated on their attention. Often the most senior person, often unaware they've become a single point of failure.
- **The nitpick spiral.** Reviews are dominated by style and preference comments while correctness and design go unexamined. High comment count, low signal — the reviewer is busy being *present* rather than being *useful*, and often style comments that a linter should have made.
- **The defensive author.** Every comment triggers a rebuttal; a thirty-second change becomes a three-day standoff over who's right. Reviewers learn to stop leaving real feedback because it isn't worth the fight — so review degrades toward rubber-stamping to keep the peace.
- **The preference-as-blocker.** A reviewer's stylistic taste is raised with the urgency of a bug, so authors can't tell what actually stands between them and merge. Trust erodes; the author starts discounting *all* the reviewer's comments, including the real ones.
- **The premise rejection after the fact.** A correct, well-tested, beautifully-described PR gets its whole *direction* rejected — after days of work — because no one agreed the approach up front.
- **The scope monster.** A 2,000-line mixed diff — feature plus refactor plus formatting — that cannot be reviewed thoroughly by anyone, so it is skimmed and stamped. The unreviewable PR is the root cause of half the other failures on this list.

---

## The triage sequence

When someone says "our review process is broken," resist the urge to propose a fix. Look, in this order, and understand *why* the order:

1. **First, look at merge velocity versus finding density together.** Not either alone — both, side by side. High velocity with near-zero findings is the rubber stamp; low velocity is the stalled queue; high findings with low velocity may be healthy rigor *or* the nitpick spiral. You look here first because these two numbers, read as a pair, tell you *which failure family* you're in before you spend any time on causes. A single number lies; the ratio talks.

2. **Second, look at where time actually goes — time-to-first-review versus time-in-back-and-forth.** A queue can stall because reviews never *start* (a capacity or ownership problem) or because they start fast but never *finish* (a round-trip or defensiveness problem). These have opposite fixes, so you separate them before touching anything. If first-review is fast but merge is slow, your problem is in the conversation, not the queue.

3. **Third, look at the distribution across people.** Is the pain uniform, or concentrated? One reviewer holding every approval is a bottleneck; one author generating every standoff is a defensiveness problem; one team-area where everything rots is an ownership gap. The *shape* of the concentration names the cause.

4. **Fourth, and only now, read actual review threads.** Once the metrics have pointed you at a failure family and a location, read the raw conversations there — because the numbers tell you *where* to read but never *why*. The why is always in the human texture: the curt comment that started a fight, the blocker with no reason attached, the nit that a linter should have caught.

The discipline is the same as any incident: symptom and blast radius first, raw logs last. Reading threads first is like tailing production logs before you know which service is down — you drown in detail with no frame.

---

## Localizing the fault

The search space is "everything about how the team reviews." You halve it with targeted cuts:

- **Cut by side of the table.** Is the failure on the *author* side (unreviewable PRs, defensiveness, no description) or the *reviewer* side (rubber stamps, nitpicks, slow response)? A ten-minute read of three recent PRs usually settles it. This is the highest-value first cut because the two halves have almost disjoint fixes.
- **Cut by whether a machine should own it.** If the review threads are full of style and formatting comments, the fault isn't the reviewers — it's a missing linter/formatter. You've just moved the whole problem from "retrain humans" to "configure a tool." Always test this cut early; it's cheap and it eliminates an entire category.
- **Cut by PR size.** Pull the size distribution. If the painful reviews are all the huge ones, the root cause is upstream in how work is *carved* ([Rung 9](./lessons/L09-shaping-reviewable-work.md)), not in the reviewing itself. Fixing the review behavior on unreviewable diffs is treating the symptom.
- **Cut by change type.** Is the failure uniform, or concentrated in a risk class — auth, payments, migrations? Concentrated failure in high-blast-radius changes points at a missing *targeting* discipline or a missing ownership rule, not a general review problem.
- **Cut one PR into "would a linter/CI have caught this?"** For a specific bug that escaped review, ask whether automation *could* have caught it. If yes, the fix is a gate, not a lecture. If no, you're in genuinely human territory and the question becomes which checklist lens missed it.

The meta-move: at every cut, prefer the hypothesis that converts a human-behavior problem into a tooling or structural one, because those fixes stick and behavior fixes drift.

---

## The hard bugs

**The silent rubber stamp.** The nightmare because it's invisible — throughput looks great right up until the incident. You corner it by *inverting the metric*: instead of measuring approval speed (which it optimizes), sample recently-merged diffs and ask "was this actually reviewed?" Look for approvals with zero comments on non-trivial changes, and for review durations too short to have read the diff. The staff engineer treats "fast approvals, no findings, then a production bug that a careful read would've caught" as a near-certain fingerprint, and confirms by re-reviewing a stamped PR to see what was missed.

**The defensiveness deadlock (a social heisenbug).** It changes when observed: the author is reasonable one-on-one and combative in the thread, so the moment you investigate directly it evaporates. You corner it not by confronting the author but by reading the *reviewers'* behavior — when good reviewers go quiet on one author's PRs, the deadlock is real even though every individual thread looks defensible. The fix lives in [Rung 6](./lessons/L06-receiving-without-defensiveness.md), and the staff lever is modeling graceful receiving on your *own* PRs, because juniors calibrate defensiveness off the most senior person in the room.

**The bottleneck that everyone has normalized.** Like a slow query nobody profiled — the team has routed around it so long they've stopped seeing it. You corner it by asking "if this one person were out for two weeks, what stops?" The honest answer exposes the single point of failure. The fix is redistributing review load and ownership rules, but the *diagnosis* is the hard part because the pain has been absorbed as "just how it is."

**The premise-rejection blowup.** Days of good work killed at review because no one agreed the direction. It's a nightmare because the PR is *individually excellent* — you can't fault the code, only the sequencing. You corner it by looking upstream of the PR entirely: was there a design PR, an RFC, a sketch, any cheap agreement before the expensive build? Its absence is the bug. The fix is a process change ([Rung 9](./lessons/L09-shaping-reviewable-work.md)), not a code change, which is why it's easy to misdiagnose as "the reviewer was too harsh."

**The metric that got gamed.** You started measuring the team on comment count or approval speed, and — predictably — got more comments and faster approvals and *worse* review. A classic prod-only bug: it only appears once real incentives touch the metric. You corner it by watching what the number *displaced*: comment count breeds nitpicks, approval speed breeds rubber stamps. The only durable measure is whether *good code merges fast and bad code gets caught* — hard to game because it's the actual goal, not a proxy.

---

## False trails

- **"Reviews are slow, so reviewers are lazy."** Usually wrong. The dominant cause of slow review is *unreviewable PRs* — the diffs are too big to review fast without rubber-stamping. Blaming the reviewers treats the symptom and leaves the scope monster alive upstream.
- **"Lots of comments means rigorous review."** Often the opposite. A wall of style nits is *low*-signal review masquerading as diligence, and it frequently means a missing linter, not a thorough reviewer. High comment count with escaped correctness bugs is the tell.
- **"Fast approvals mean an efficient team."** The single most dangerous false trail, because it points *away* from the rubber stamp — the failure it's actually a symptom of. Velocity feels like health, so this misread is emotionally sticky.
- **"The author is difficult."** Sometimes true, but frequently the author is reacting to unlabeled preferences-as-blockers or curt comments that read as contempt. Check the *reviewer's* wording before concluding the author is defensive — the fault often crosses the table.
- **"We need more process / another required approver."** The reflex that makes bottlenecks and stalls *worse*. Adding a required reviewer to a slow queue lengthens it; the real fix is usually smaller PRs and automation removing friction, not more human gates.
- **"A senior disagreed, so the direction was wrong."** Not necessarily — it may be a preference the senior raised with a blocker's weight, or a premise that was never surfaced early enough to agree on. Separate "genuinely wrong direction" from "reviewed too late to change cheaply."

---

## When to stop debugging

The review-process equivalent of mitigate-first is real: sometimes you stop root-causing the culture and *stabilize the loop* first, because the bleeding is worse than the wound.

When a critical, time-sensitive, correct, and reversible change is stuck in a review standoff, the staff move is to *unblock the merge and root-cause the process separately*. You don't hold shippable value hostage to a debate about how the team should review — you get the change out (with the design concern filed as a follow-up ticket, not lost), then fix the process on your own time. Rollback-first thinking applies too: if a bad change merged because review broke, revert it before you diagnose why review broke. Stabilize, then investigate.

The judgment call is *reversibility and blast radius* — the same lens you'd use on production. A reversible change stuck in a stalled review should usually merge now and be re-examined later; an irreversible one (a data migration, a public API) earns the wait even under deadline pressure, because the cost of getting it wrong doesn't roll back.

And you *preserve evidence while stabilizing*, exactly as you would in an incident. Before you unblock a contested PR, write the disagreement into the thread — what was contested, what you decided, why, and what follow-up it generated. Before you revert a bad merge, capture what review missed and how. The temptation under pressure is to just make the pain stop and move on, but a review-process failure you stabilized without recording is a review-process failure you will relive. The write-up *is* the root-cause investigation's raw material — the near-miss log for [building a review culture that scales](./lessons/L10-building-review-culture.md).

---

## See also

- [Tools](./tools.md) — the instruments you diagnose *with*
- [Concepts ladder](./concepts.md) — the ten rungs whose absence these failures expose
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline this borrows its order from
- [../incident-response/_index.md](../incident-response/_index.md) — mitigate-first, preserve-evidence, blast-radius thinking applied to outages
- [../software-quality-metrics/_index.md](../software-quality-metrics/_index.md) — measuring quality without the metric getting gamed
- [../mentoring-coaching/_index.md](../mentoring-coaching/_index.md) — the human levers for defensiveness and reviewer growth
