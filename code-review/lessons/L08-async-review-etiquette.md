# Async Review Etiquette and Keeping Work Moving

> **Review is a relay race, not a monologue**: the baton is a blocked change, and every dropped handoff costs the whole team time it cannot get back.

**Tier:** Advanced  ·  **Lesson handle:** A documented async loop on a real PR — a single full-pass review with an explicit verdict and stated response-time expectation, batched author responses with resolved threads and an explicit re-request, and one stalled-thread escalation with the outcome written back.

---

## Intuition

Picture a four-by-one-hundred relay race. Four runners, four legs, one baton. The team wins or loses together, not runner by runner. What kills a relay team is not a slow third leg — it is a fumbled exchange. The baton hits the ground for half a second and the whole race is over. Everyone else ran perfectly and it does not matter.

Async code review is that race. Your PR is the baton. The moment you open it for review, you hand it off. Now it is in someone else's lane. The instant the reviewer finishes and posts their feedback, they hand it back. Your lane again. Then you respond and hand it back. Every exchange is a handoff, and every handoff is a potential fumble.

The fumbles are not dramatic. They look like small, unremarkable delays: a reviewer who glances at the first three files and leaves a comment but does not finish the review today, then tomorrow, then maybe Friday. An author who sees a comment come in and fires off a reply in real time rather than reading the full review first, then sends three more individual replies over the next hour, so the reviewer never sees a clean state to re-review. A thread that goes four rounds of text and is still unresolved because the underlying disagreement is a design judgment that text cannot settle. A reviewer who finishes the full review and types "some thoughts here" without an explicit approve or request-changes, so the author stares at the PR wondering whether they can merge.

None of these are malicious. They are the natural entropy of asynchronous work. Left unmanaged they turn a two-day feature into a two-week one, not because the code was hard but because the loop was slow.

This lesson is about making the loop fast. Not reckless — fast. There is a difference. A sloppy review that misses a bug makes the loop fast once and slow forever after (rework, incidents, postmortems). A well-run async loop with clear norms means good code ships in hours and bad code gets caught before it lands.

The relay baton lands in clean hands, gets carried, and lands clean again. That is the whole game.

---

## What's actually happening

### The fundamental problem: async has latency by design

When you are both in the same room, review is nearly instant. You look over someone's shoulder, you point, you talk, the change happens. Latency is zero. Async review introduces latency at every handoff by definition — the reviewer is not sitting there watching your PR open, and you are not watching their feedback arrive. This is not a bug. Async is what makes distributed teams possible. But it means you have to manage the loop deliberately, because no one is going to do it for you.

The invisible cost of a slow loop is context switching. An author who opens a PR and then waits two days before seeing feedback has spent those two days partly in a fog. They have started something else, they have mentally filed away the details of the change, and when the review comes back they have to reconstruct the mental model they had on the day they wrote it. Every additional round-trip multiplies this cost. By the fourth round-trip on the same PR, both parties are spending more cognitive energy on the loop itself than on the actual question being discussed.

The visible cost is simpler: unshipped value. A finished feature sitting behind a stalled review queue is not delivering anything to anyone. Two days of blocked change is two days of value the business did not receive. On a team of ten engineers, if every PR sits for two days before first review, the team is permanently running behind by the aggregate of all that wait time.

### Reviewer duties

**Respond within a predictable, agreed window.** The single most important thing a reviewer can do is be predictable. Not fast — predictable. If your team has agreed that reviews get a first response within one business day, then authors can plan around that. They know when to expect feedback, they can context-switch cleanly, and they can set their own pace. If response time is random — sometimes two hours, sometimes five days — authors cannot plan, and every PR opens with an anxious unknown.

The window your team agrees on should be realistic. One business day is a common standard on teams that care about throughput. Two days is survivable. "Whenever I get to it" is not a norm, it is an absence of one. The window should account for time zones: if your team spans San Francisco and Berlin, a Monday-morning PR from Berlin might reasonably wait until Tuesday morning Berlin time, not because anyone is being slow, but because the overlap window is short and sleep happens.

**Do a full pass, then post.** A reviewer who reads the first three files, posts three comments, then comes back tomorrow for the next two files, then posts two more, then comes back Friday for the rest — that reviewer has turned one review into three serial handoffs. The author has no idea whether they can respond yet. Every partial comment batch is a false signal. The author either ignores it and waits (losing momentum) or responds in real time and starts a comment thread while the reviewer is still reading (chaos). Neither is good.

The discipline is: read the whole change, hold your notes, then post everything at once. This is not always achievable. If you find a fundamental blocker in the first ten minutes — something that makes the rest of the review irrelevant — it is reasonable to post that immediately and stop. But that is the exception, not the rhythm. In the normal case, full pass first, then post.

This matters doubly when a change is large. The reviewer who skips to the end of a four-hundred-line diff and starts commenting on implementation details before seeing the architectural shape of the whole thing is working against themselves. The shape of the whole determines which details are noise and which are signal.

**State the verdict unambiguously.** Most review tools offer three states: approve, request changes, and comment. These are not stylistic choices. They are protocol. An author needs to know, at a glance, what they are supposed to do next.

Approve means: I have reviewed this and it is ready to merge pending whatever nits I mentioned. Request changes means: I have reviewed this and there is something you must address before I will approve. Comment means: I am leaving notes but I am not formally blocking and I am not formally approving.

The ambiguous review — the one that posts six substantive comments and then submits without choosing a state, or clicks "comment" when they mean "block" — is a silent disaster. The author reads the comments, addresses them, and clicks merge, assuming no explicit block means approval. The reviewer intended to block. Now there is a conversation about what just happened instead of a working feature in production.

If you are not sure whether you are approving or blocking, that uncertainty is itself information. Say it out loud: "I am leaving this as a comment rather than approving because I want to see how you resolve the caching question before I formally sign off." That is honest and actionable. "Some thoughts" is neither.

**Unblock before extending.** There is a prioritization principle that experienced engineers learn the hard way: a teammate's finished work waiting for your review is worth more than your half-finished work. When you have a PR queued for review and you also have a new feature to start, the review is the higher-value task. The change in the queue is done. It is ready. It is waiting. Starting new work instead of clearing the queue is choosing to leave shippable value on the table in order to add to the pile of unshipped work. On a deadline, this is a bad trade. On any day, it is a bad habit.

The practice is: at the start of your day, check your review queue before opening a new branch. If there are reviews waiting, do them first. This takes discipline because new work feels productive and reviewing feels like overhead. It is not overhead. It is the last step of your teammate's work. Treat it accordingly.

### Author duties

**Batch your responses.** When a review comes in, the natural impulse is to respond comment by comment in real time, the way you would in a chat conversation. Resist this. The reviewer is not watching your PR. They posted the review and moved on. Each individual response you fire off does not notify them in a meaningful way — or if it does, it notifies them ten times for ten separate comments, pulling them back ten times when they could have been pulled back once for a complete response.

Read the whole review first. Sit with it. Some comments will cancel each other out when you read them together. Some will reveal a pattern — the reviewer is concerned about your error handling everywhere, not just in one place — that you would miss if you read them one at a time. Batch your responses once you have that full picture, push the changes, then re-request review. One clean handoff back, not a stream of pings.

**Resolve threads when addressed.** Review tools have a mechanism for marking a thread as resolved. Use it. When you have addressed a comment — fixed the code, answered the question, or explained why you are not making the change and why — mark that thread resolved. What the reviewer should see when they return is: open threads with things still needing discussion, and resolved threads showing what was handled. They should not have to read twenty-five threads to figure out which five are still live.

An unresolved thread on a change you already made is noise that costs the reviewer time and creates confusion about whether you actually addressed the comment. An unresolved thread on a change you are declining to make, with your reasoning written in the thread, is a record. Both outcomes need the thread to stay open or be resolved appropriately. Resolved means handled. Not-resolved means still under discussion.

**Re-request review explicitly.** This is the most commonly omitted step in async review, and it is the single biggest cause of "we were waiting on each other without knowing it." You push your changes after a review round. You assume the reviewer will see the new commits and come back. The reviewer sees a notification about new commits, interprets it as "the author is still working," and does not come back. The PR sits.

Most review tools have an explicit re-request button. Use it. Every time. After you have addressed a round of feedback and pushed, hit re-request. This signals unambiguously: I am done, the baton is in your hands, your turn. Without it, there is no handoff. The baton is on the ground between you.

**Point at the delta, not the whole change.** When responding to a reviewer after making changes, do not make them re-read the entire diff to find what moved. Write a brief note in your response or in the PR description update: "I restructured the retry logic in the service layer (commits abc and def) and added the missing null check in the handler (commit ghi). The tests are the same shape but now cover the empty-collection case." That is thirty seconds of writing that saves the reviewer five minutes of archaeology. They are already doing you a favor by reviewing. Make the re-review as easy as possible.

```mermaid
sequenceDiagram
    participant Author
    participant Reviewer
    Author->>Reviewer: Request review, PR ready
    Reviewer-->>Author: Acknowledge, full review by tomorrow
    Reviewer->>Author: Full-pass review with explicit verdict
    Author->>Author: Read entire review before responding
    Author->>Reviewer: Batched response, threads resolved
    Author->>Reviewer: Re-request review
    Note over Author,Reviewer: If one thread hits 3+ rounds, switch to a call and write the outcome back
    Reviewer->>Author: Approve
```
*The clean handoff loop — each arrow is a baton pass, and the note marks where text gives way to a call.*

### The meta-skill: recognizing when async has failed

Async is a tool, not a law. For most code changes — straightforward features, bug fixes, iterative improvements — async works fine. The back-and-forth is manageable and the resolution is obvious. But some conversations cannot be resolved by text alone, and the discipline of knowing when you have hit that ceiling is what separates engineers who move fast from engineers who thrash.

The signal is round-trip count. If a single thread has gone three back-and-forth exchanges and the two parties are still not aligned — not converging, not making progress, genuinely talking past each other — that thread has hit the ceiling of what text can do. It is not that either party is wrong or being difficult. It is that the question requires interactive reasoning, the kind where you can ask a clarifying question and get an answer in two seconds rather than two hours, and build on that answer in real time.

The correct response to this signal is to switch to a call. Not a long meeting. A fifteen-minute video call where both parties pull up the code and talk through it. Most of these calls end with one party saying "oh, I see what you mean" about five minutes in. The misunderstanding that took four rounds of text to entrench takes thirty seconds to dissolve when you can actually talk.

The crucial next step — and the one that most people skip — is to write the outcome back into the PR. After the call, whoever owns the change posts a comment: "We talked through the caching approach. The decision: keep the current approach because the data volume does not justify the complexity of a separate cache layer. Will follow up with a ticket if that changes as scale increases." That comment does three things. It resolves the thread so the reviewer knows it is handled. It records the reasoning so the next person who reads this code in six months does not wonder why this approach was chosen. And it closes the loop on the async thread with a definitive answer rather than a trailing-off silence.

If you do not write it back, the decision exists only in the memories of the two people on the call. Those memories will diverge over time and may conflict when the question comes up again. Write it back every time, without exception.

### The dependency on small, self-reviewed PRs

Everything in this lesson assumes a reasonably sized, reasonably self-contained change. A PR that is eight hundred lines across forty files, with no description explaining the approach, and touching four different concerns, breaks every etiquette rule by its existence. The reviewer cannot do a full pass in under an hour. The author cannot batch responses because they do not even know what the reviewer is confused about. Escalating to a call takes an hour because there is too much ground to cover.

Rung 2 of this ladder — writing a PR someone can actually review — is the precondition for everything at rung 8. Async etiquette is a force multiplier on good PRs. On bad PRs, it is damage control at best. If your PRs are routinely triggering every pitfall in this lesson, the intervention is upstream: make the changes smaller, write better descriptions, do your self-review pass before requesting anyone else's time. The etiquette rules exist to keep the loop fast on a reasonable change. They cannot rescue an unreasonable one.

---

## The workflow (copy this)

### Reviewer workflow

**Step 1 — Acknowledge receipt within your team's window.**
If you cannot do the full review today, send a brief note: "I will have a full review by tomorrow morning." This single message prevents the author from wondering whether you saw it and prevents the PR from silently aging.

**Step 2 — Read the description first, completely.**
Before looking at a single line of code, understand what the change is trying to do and why. The description is your orientation. If the description is absent or insufficient, that is the first comment you should leave — and it is a blocker, because you cannot review a change you do not understand.

**Step 3 — Read the full diff in one sitting.**
Resist posting as you go. Take notes in a scratch file if you need to, but read to the end before posting anything. You are looking for the shape of the whole: what changed, how the pieces relate, where the risk concentrates.

**Step 4 — Review against correctness, then design, then style — in that order.**
Correctness first: does it do what the description claims? Does it handle the edges that matter? Design second: is the structure sensible given the codebase it lives in? Style/nits last and labeled as nits.

**Step 5 — Post your full review with an explicit verdict.**
Approve if it is ready. Request changes if something must be addressed before merge. Comment if you are leaving notes without formally blocking. Never leave the verdict field blank. State your response-time expectation if this is round one: "I will re-review within one business day of your response."

**Step 6 — Clear the queue before starting new work.**
Before you open a new branch, check your review queue. If there are re-reviews waiting — the author has responded and re-requested — do them first.

### Author workflow

**Step 1 — Read the complete review before responding to anything.**
Sit with the whole picture. Resist the urge to fire off replies immediately.

**Step 2 — Sort comments into three buckets.**
Bucket A: will fix. Bucket B: will not fix, will explain why. Bucket C: need clarification before deciding.

**Step 3 — Address Bucket A in code, then Bucket B in thread replies, then ask Bucket C questions.**
Push all your changes in one commit or a small set of clearly labeled commits. Do not push incrementally while responding — post everything together.

**Step 4 — Write a summary response.**
In the PR (either a top-level comment or the PR description update), write a brief summary: what you changed and where, what you declined and why, and what you are still asking about.

**Step 5 — Resolve threads you have addressed.**
Mark resolved every thread where you made the change or posted your decline-with-reason. Leave open threads where discussion is ongoing.

**Step 6 — Re-request review explicitly.**
Hit the button. Do not assume the reviewer is watching. The handoff is not complete until you re-request.

**Step 7 — If a thread has gone three rounds without resolution, escalate to a call.**
Send a one-line message: "I think this needs a quick call — do you have fifteen minutes?" After the call, write the outcome back into the thread.

---

## Produce the artifact

```
ASYNC REVIEW ETIQUETTE CHECKLIST
=================================

REVIEWER SIDE
-------------
[ ] Read description before touching the diff
[ ] Did a full pass in one sitting before posting
[ ] All comments posted in a single review submission (not dribbled over days)
[ ] Every comment labeled: nit / question / suggestion / blocker
[ ] Verdict stated explicitly: Approve / Request Changes / Comment
    - If "Comment": wrote a note explaining what would change it to Approve
[ ] Stated response-time window for re-review: "I will re-review by ___"
[ ] If re-review received: cleared it before starting new work

AUTHOR SIDE
-----------
[ ] Read the full review before responding to any comment
[ ] Sorted comments: fix / decline-with-reason / need-clarification
[ ] All changes pushed in a coherent set (not a stream of incremental commits)
[ ] Wrote a top-level summary: what changed, what was declined and why, what is still open
[ ] Resolved threads where the comment has been addressed
[ ] Left open threads where discussion is ongoing or a decision was not reached
[ ] Re-requested review explicitly (did not assume reviewer is watching)
[ ] Pointed at the delta: told the reviewer what changed and where

ESCALATION TRIGGER (when to move to a call)
--------------------------------------------
Trigger when ANY of these are true:
  - A single thread has gone 3+ back-and-forth exchanges without convergence
  - The disagreement is a design judgment that requires interactive reasoning
  - The accumulated async delay on a thread exceeds half the PR's total age
  - The author and reviewer are clearly using the same words to mean different things

ESCALATION TO CALL — SCRIPT
-----------------------------
Message to send: "I think this thread needs a quick sync — do you have 15 minutes?"
During the call: screen-share the code, talk through the disagreement, reach a decision.
Time-box: 15–20 minutes. If not resolved in that window, you are debating the wrong thing.

OUTCOME WRITEBACK TEMPLATE
---------------------------
After the call, post this comment on the thread (fill in the blanks):

---
Talked through this with [reviewer name] on [date].

Decision: [one or two sentences — what was decided and the reasoning]

Action: [what changes, if anything — or "no change, current approach stands"]

Follow-up: [any ticket opened, or "none needed"]
---

This closes the thread. Mark it resolved after posting.
```

---

## Pitfalls

**Pitfall 1: The dribbled review**
The tell: a reviewer posts two comments Monday, three more Tuesday, one more Wednesday. The author does not know whether the review is complete. They either respond to each batch in real time (creating chaos) or wait indefinitely (losing time). The final "LGTM" arrives Friday, one week after the PR opened.
Fix: full pass first, post everything at once. If you genuinely cannot finish in one sitting, acknowledge receipt and give the author a time when the full review will arrive. Do not post partial batches.

**Pitfall 2: The verdict-free review**
The tell: the reviewer posts six substantive comments and submits as "comment" — or submits with no state at all — and the author merges thinking approval was implicit. Later the reviewer says "I was not done."
Fix: choose a state every time. If you are commenting without blocking, say so explicitly. If you are blocking, request changes. The author should never have to guess whether they have permission to merge.

**Pitfall 3: The silent re-request assumption**
The tell: the author pushes changes after a review round, does not re-request, and assumes the reviewer will notice. The reviewer does not notice. The PR sits for three days. Both parties are waiting on the other.
Fix: always re-request explicitly after responding to a review round. The re-request is the handoff. Without it, the baton is on the ground.

**Pitfall 4: Making the reviewer re-read everything**
The tell: the author pushes ten new commits spread across three days of incremental tweaks, with no summary of what changed or why, and re-requests review. The reviewer now has to diff the new state against the old state in their head.
Fix: write a summary response with every re-request. Point at the delta. Tell the reviewer specifically what moved and where. Thirty seconds of writing saves them five minutes of archaeology and signals that you respect their time.

**Pitfall 5: Thrashing text on a call-shaped problem**
The tell: a thread on a design decision has six replies from each party. Both parties are restating their original positions in increasingly elaborate ways. The conversation is going in circles. The PR has aged two weeks and this one thread is the last unresolved thing.
Fix: recognize the three-round-trip signal. Send a meeting invite. Talk through it in fifteen minutes. Write the outcome back. The text thread had useful information in it — it surfaced that the two parties had a real disagreement — but it was never going to resolve a judgment call. Calls are not a failure mode. They are a tool.

**Pitfall 6: Hoarding the review queue**
The tell: an engineer has two PRs from teammates sitting in their queue. They also have a new feature they want to start. They start the feature. The PRs sit. Two teammates are blocked. The team's unshipped-work pile grows by three (the two waiting plus the new one).
Fix: review queue before new work, every day. Your teammates' finished changes are closer to shipping than anything you are about to start. Clearing the queue is not generosity — it is the highest-leverage thing you can do for team throughput.

**Pitfall 7: The call that never gets written back**
The tell: author and reviewer have a call, reach a decision, feel good about it, and move on. The PR merges. Six months later, a new engineer reads the code and wonders why this approach was chosen. No comment. No record. No trail. They re-litigate the decision.
Fix: after every call that resolves a review thread, post the outcome writeback template before you do anything else. The decision is not made until it is written down.

---

## Terms used

- **Asynchronous review**: a review loop where the reviewer and author are not working simultaneously; feedback is left and picked up at different times, introducing latency at each handoff.

- **Approve**: a formal review verdict stating the change is ready to merge; a commitment from the reviewer that they have read the whole diff and consider it sound.

- **Request changes**: a formal review verdict that blocks merge until the author addresses the reviewer's concerns; equivalent to saying "I cannot sign off yet."

- **Comment-only review**: a review submission that leaves notes without issuing a formal approve or request-changes verdict; appropriate when the reviewer is providing input but not holding gate authority; ambiguous and potentially harmful if used instead of a clear verdict.

- **Resolve thread**: the act of marking a comment thread as handled; signals to the reviewer that the author addressed this point and it no longer needs attention.

- **Re-request**: the explicit act of asking a reviewer to return to a PR after the author has responded to a review round; the handoff signal that tells the reviewer the baton is back in their lane.

- **Round-trip**: one complete exchange cycle in a review loop — reviewer posts, author responds, reviewer comes back; each round-trip adds latency proportional to response time.

- **Delta**: the specific changes made in response to a review round, as distinct from the full diff; pointing the reviewer at the delta means saying "here is what moved since your last look."

- **Blocked / unblock**: a change is blocked when it cannot progress without action from someone else; unblocking means taking that action — completing a review, merging a dependency, resolving a thread — before moving on to other work.

- **Time zone**: the geographic offset between a reviewer and an author that introduces natural latency into async loops; relevant when agreeing on response-time windows.

- **Escalation**: the deliberate decision to upgrade a stalled text conversation to a richer medium (voice or video call) when text has demonstrated it cannot resolve the disagreement.

- **Verdict**: the formal outcome of a review submission — approve, request changes, or comment; the signal the author uses to determine what to do next.

---

## Going deeper

**Agree a response-time norm with your team.**
The single highest-leverage change most teams can make is writing down their response-time expectation. Not as a rule, but as an agreement: "We try to give first review within one business day. We flag when we cannot." Document it in your contributing guide, your team's working-norms doc, or your PR template. Once it is written, it is a shared commitment rather than an individual courtesy. When it slips, you can name it without blaming anyone.

**Practice the explicit re-request.**
If you have been skipping re-requests, start doing them on every PR this week. Notice how much faster the loop closes when the handoff is unambiguous. This is one of the easiest etiquette changes to make and one of the fastest to show results.

**Practice the outcome writeback after calls.**
After your next call-to-resolve, post the outcome before you do anything else. Make it a reflex. The comment takes two minutes to write. The context it preserves is worth hours over the lifetime of the codebase.

**Read:** Camille Fournier's writing on engineering management and throughput addresses how slow review queues compound into delivery problems at the team level. Gergely Orosz's writing on engineering effectiveness includes extensive treatment of how cycle time — the time from a change being ready to it being in production — is often dominated by review latency, not implementation time.

**Practice:** On your next PR, run the full reviewer workflow and the full author workflow from this lesson, checking off each step. Note where the friction is. The friction points are the etiquette norms your team is missing.

**Bridge to Rung 9 — Shaping Reviewable Work Before the First Line.**
Everything in this lesson is about managing the async loop on a change that already exists. Rung 9 moves the leverage point upstream: how do you decompose features before you write a line of code so that each individual PR is small, focused, and independently reviewable? A stacked set of four small PRs is not four times slower than one large one — it is often four times faster, because each leg of the relay is short and the handoffs are clean. The fastest async loop is the one where there is almost nothing to disagree about because the change is so focused that every question has an obvious answer. That is not an accident. That is a skill.

---
