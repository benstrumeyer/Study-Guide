# Pre-Mortems, Change Windows, and the Two-Person Rule

> **The most dangerous entity in operations is a single confident human**: confidence silences the internal check, and the internal check is the last line of defense before Enter.

**Tier:** Expert  ·  **Lesson handle:** For one dangerous operation: a pre-mortem (three concrete catastrophic-failure modes, each with the safeguard that catches it), the chosen change window and why, whether it warrants the two-person rule and what exactly the second person checks, plus a one-paragraph change plan (blast radius, rollback path, verification step, abort criteria, who's watching).

---

## Intuition

Picture the cockpit of a commercial aircraft five minutes before pushback. The captain has flown this route four hundred times. The first officer is sharp and experienced. Between them they know every system on that plane. And yet — they are reading from a laminated card. Not because they have forgotten the steps. Because the card is a deliberate architectural decision: two humans, a shared sequence, an explicit verbal acknowledgment at each item. Neither one is allowed to skip items because they feel confident. The confidence is exactly what the ritual guards against.

Now picture a different room, deep underground, where a two-key system controls a nuclear weapon. The mechanism is not complicated. Two officers, two locks, two keys, a minimum separation distance that means one person cannot reach both locks at once. The system does not exist because the officers are untrustworthy. It exists because "trustworthy" is not the same as "incapable of error." The two-key design makes a certain class of mistake physically impossible, independent of any individual's intentions or state of mind.

Both of these are the same idea applied to different stakes. You reach a point in engineering operations where individual skill and individual care are necessary but not sufficient. You have done the dry-run (Rung 4). You have verified the backup (Rung 5). You have run the migration in small backward-compatible steps (Rung 7). You have written a guarded idempotent script (Rung 8). All of that reduces the probability of disaster. But it does not close it. The remaining gap is filled not by more individual skill — it is filled by process controls that operate at the level of the operation itself, before the first command runs.

This lesson is about three of those controls: the pre-mortem, the change window, and the two-person rule. Used well, they catch what technical controls miss. Used poorly — applied indiscriminately, treated as rubber stamps, converted into ceremony for its own sake — they become waste that trains the team to route around them. The expert move is knowing which operations earn these controls, and applying them with enough weight that they actually do the job.

---

## What's actually happening

### The failure mode that kills experienced engineers

Novices cause disasters through ignorance. Experienced engineers cause disasters through confidence. This sounds counterintuitive but it follows directly from how human judgment works under uncertainty.

When you have done a type of operation many times and it has always worked, you build a model of it. The model compresses the operation into a familiar pattern. When the familiar pattern activates, the brain stops checking assumptions — it pattern-matches to "this is the thing I have done before" and begins executing. The checking that a nervous junior engineer does explicitly — "wait, is this the right environment? is this the right table? have I got the right scope?" — the experienced engineer has automated away. Usually that automation is an asset. Occasionally, when something subtle has changed, it is catastrophic.

This is not a failure of intelligence. It is how expert cognition works. The solution is not to become less experienced. The solution is to architect a few specific checkpoints that force explicit verification at the moments that matter most, regardless of how confident you feel.

### The pre-mortem: inversion as a tool

The pre-mortem is a technique borrowed from the cognitive sciences and adapted into engineering. The standard approach to risk assessment before an operation is prospective: "what might go wrong?" This question has a structural problem. In a room where someone senior has proposed a plan they believe in, asking "what might go wrong?" invites optimism bias. People think of small, manageable problems. Nobody wants to be the one who says the plan is doomed. The confident proposer's energy shapes the room toward endorsement.

The inversion breaks this. You do not ask "what might go wrong?" You say: "It is two weeks from now. This operation has already failed — catastrophically. Production is down, data is corrupted, customers are furious, the CEO is in a call with the board. Now: what happened?" This framing is decisive for two reasons.

First, it gives people permission to voice the dark scenario. They are not predicting a failure (which feels pessimistic, potentially insulting). They are *explaining* a failure that has already occurred in this hypothetical. It is imaginative rather than oppositional. The engineer who would have stayed quiet to avoid seeming negative now feels invited to speak.

Second, it forces imagination rather than analysis. "What might go wrong" tends to stay in the technical layer — the query might be slow, the migration might error out. "What actually happened in this disaster?" prompts people to think about the full operational context: who was on call when it went sideways, what did the runbook say to do, who had the access to roll back, was the rollback actually tested, what was the traffic pattern at 2am, who were the downstream consumers that nobody had told.

The pre-mortem routinely surfaces three categories of problem that technical controls miss:

**Missing rollback.** Someone assumed the rollback plan worked because it was written down. The pre-mortem asks: when we tried to roll back, what happened? Which then provokes: has anyone actually run that rollback in a non-production environment in the last quarter? If the answer is no, the pre-mortem has done its job before the operation begins.

**Forgotten downstream consumers.** The system you are changing has tenants. Other services read the schema column you are dropping. A batch job that runs nightly depends on the behavior you are altering. In a world of microservices, the surface area of any change is often wider than the person executing it knows. The pre-mortem scenario — "we dropped the column and three services went dark" — forces the question: which services touch this? Have they all been checked?

**Context collapse.** The operation was designed for off-peak Tuesday. It is now being run Friday afternoon before a holiday because of schedule pressure. The pre-mortem in that room will surface this immediately if someone asks "what were the conditions when it failed?" — because the answer will be "there was a sale event running and traffic was triple normal."

### Pre-mortem vs. dry-run: different instruments

The dry-run (Rung 4) and the pre-mortem address different questions. They are complementary, not substitutes.

A dry-run is a technical instrument. It answers: what will this command actually do? It checks the scope, the rows affected, the resources targeted. It operates at the level of the command itself. Run `EXPLAIN` before the `UPDATE`, run `terraform plan` before `terraform apply`, use `--dry-run` before the deployment. The output is concrete and mechanical.

A pre-mortem is a human instrument. It answers: given everything that could go wrong with the whole operation and its context, what are the most dangerous failure modes? It operates at the level of the operation embedded in its environment — the load, the dependencies, the team state, the time, the rollback chain. It cannot be automated. It requires humans who understand the system to imagine failure together.

You want both. The dry-run tells you the command is pointed at the right target. The pre-mortem tells you whether the plan around the command is sound.

### The change window: choosing WHEN deliberately

Most dangerous operations have a natural distribution of blast radius across time. A database migration that locks a table for thirty seconds has a very different impact at 3am on a Tuesday versus 2pm on a Black Friday. At 3am on a Tuesday, it affects almost nobody. At 2pm on Black Friday, it takes down the checkout flow during peak load and the blast radius is measured in revenue.

Choosing the change window means answering: when should this run? The answer is not "whenever the engineer is ready." It is the result of deliberate evaluation across several axes:

**Traffic pattern.** When is load lowest? For consumer-facing systems, this is usually the early morning hours in the region of the bulk of users. For B2B systems used in business hours, the window might be weekend mornings. The point is that off-peak narrows blast radius if something goes wrong.

**Team availability.** Someone needs to be watching. Not asleep, not in a meeting, not unavailable. The on-call engineer needs to be reachable and capable. If the change requires specialist knowledge to roll back, the specialist needs to be available — not "I'll text them if something breaks." The change window is partly a commitment from the team that the right people are present.

**Stakeholder awareness.** The people who will care if this goes wrong — the product manager, the customer success lead, the executive who owns the service — should know the change is happening, at what time, and what the contingency plan is. Not so they can approve every deployment, but so that if something does go wrong, nobody is blindsided. A degraded service at 2am is very different if your stakeholders are expecting it versus if it appears out of nowhere.

**Rollback rehearsed.** The change window is not when you figure out how to roll back. It is when you execute a rollback procedure you have already tested. If you have not done a rollback rehearsal — actually running the reverse operation against a production-like environment and verifying the system returns to the correct state — you are not ready for the change window.

**The urgency tradeoff.** Change windows have a real cost: they delay operations. For a dangerous but non-urgent migration, the cost is minimal — you wait for Tuesday 3am. For a security fix that patches a live vulnerability being actively exploited, the calculus reverses. Urgency can override the ideal window, and that is sometimes the correct decision. The expert move is making that tradeoff explicitly — naming that you are compressing the window and what risk you are accepting — rather than defaulting to urgency because it is easier than scheduling.

The rule of thumb: a heavy migration into peak Friday-afternoon traffic is rarely the right call. The blast radius is wide, the team may be tired or about to leave for the weekend, the stakeholders are not expecting an incident. This is the combination that turns manageable risk into headline risk.

### The two-person rule: defense against the single confident human

The two-person rule is simple. Before a qualified human executes a high-stakes, low-reversibility command, a second qualified human confirms: the command itself, the target environment, the scope, and the blast radius. Then the first person runs it.

This is not bureaucracy. Bureaucracy is process that exists to protect the organization from accountability rather than to actually prevent harm. The two-person rule has a specific, falsifiable mechanism: it catches errors that the executing engineer has pattern-matched past. The second person is not reading from the same mental model. They are looking fresh. And the categories of error they catch are exactly the ones that confidence makes invisible:

**Wrong environment.** The engineer has been working in staging all morning. The muscle memory is for staging. The command goes to production. The second person, asked to confirm the target, reads the connection string and catches it.

**Missing WHERE clause.** The UPDATE that was supposed to touch a hundred rows has no WHERE clause because the engineer added it to their notes but forgot to paste it into the terminal. The second person reads the command before Enter and catches the unscoped statement.

**Misread blast radius.** The plan said "this table has 50k rows." The actual table has 50 million rows. The engineer ran the dry-run but misread the output. The second person checks the dry-run output independently.

**Stale plan.** The plan was written yesterday. Since then, another team deployed a change that alters the dependency graph. The second person, who was in that deployment meeting, notices the conflict.

The key word in "second qualified human" is "qualified." The two-person rule does not work if the second person is a project manager who approves the ticket without reading the command. It does not work if the second person is a junior engineer who is intimidated into rubber-stamping. The second person needs to be capable of actually evaluating the command, the target, and the scope — and they need to feel explicitly empowered to say "stop."

### Calibrating the ceremony: the expert move

The most important skill in this rung is knowing what NOT to apply these controls to.

A pre-mortem on a feature flag flip is waste. A two-person confirmation for a 1% canary deployment is waste. A change window for a read-only configuration value is waste. Applying heavyweight process to lightweight operations trains engineers to treat all of it as overhead, which means the heavyweight process gets rubber-stamped when it actually matters. Friction on safe operations does not make operations safer — it makes the team better at ignoring friction.

The calibration principle: ceremony is proportional to the product of blast radius and irreversibility.

Operations that are either narrow in blast radius (affects only one user, one service, one record) or highly reversible (can be undone in seconds with a single command, tested rollback) do not need this layer. Operations that are both wide and irreversible — the wide-and-irreversible corner of the quadrant from Rung 2 — are exactly where these controls belong.

Concrete examples of operations that earn the full treatment:
- Dropping a production database table or column that is still in use
- Running a data migration that transforms and overwrites records at scale with no soft-delete
- Removing a service or infrastructure component that other systems depend on
- Any operation on a financial ledger, audit log, or compliance record
- Deploying a change that modifies authentication or authorization logic across a large user base
- Force-pushing or rewriting history on a shared branch that CI/CD has built from

Concrete examples that generally do not:
- Deploying a feature behind a flag that is currently off
- Updating documentation or static assets
- Adding a new table or column to a schema (additive, non-destructive)
- Scaling up resources (adding capacity, not removing it)
- A canary at low percentage with an automated kill switch

The expert judgment is drawing this line accurately, and defending it. Both directions of miscalibration cause harm. Too much ceremony and people route around it. Too little and you are flying without instruments.

### The change plan: the written artifact

For operations that earn the ceremony, a short written change plan serves several functions simultaneously. It forces the author to articulate the operation precisely enough to write it down, which often surfaces gaps. It gives the second person something to review rather than relying on verbal description. It serves as a record if something goes wrong. And it makes the abort criteria explicit before anyone is under pressure.

A change plan does not need to be long. It needs to be complete on five questions:

1. **Blast radius**: if this fails, what is the scope of impact? Which systems, which users, which data?
2. **Rollback path**: exactly how do we undo this? Has it been tested? How long does it take?
3. **Verification step**: after the operation, how do we confirm it worked? What does success look like, specifically?
4. **Abort criteria**: what conditions during execution cause us to stop and roll back immediately, without discussion?
5. **Who is watching**: who is monitoring during and immediately after? Where are they, and are they reachable?

The abort criteria deserve particular emphasis. In the middle of an operation that is going sideways, it is very difficult to make the stop/continue decision under pressure. People are reluctant to declare failure. There is sunk-cost momentum. There is hope that the next step will fix it. Writing the abort criteria in advance — "if error rate exceeds X%," "if the migration hasn't completed within Y minutes," "if service B returns 5xx on the health check" — removes the in-the-moment judgment call. The criteria are met or they are not. If they are met, you roll back. This clarity is what prevents "let me try one more thing" from turning a bad situation into an unrecoverable one.

---

## The workflow (copy this)

This workflow applies to an operation you have assessed as warranting the full treatment — wide blast radius, low reversibility, significant production impact.

**Step 1: Run the pre-mortem**

Gather the people who know this system — ideally including someone who did not design the change. Frame it explicitly: "It is two weeks from now. This operation has gone catastrophically wrong. What happened?"

Give everyone two to three minutes to write down their answers privately before the group discusses — this prevents the first voice from anchoring everyone else.

Collect the scenarios. Group them. For each distinct failure mode, identify the safeguard. If you cannot name a specific safeguard for a failure mode, that is a gap you need to close before proceeding.

Minimum three failure modes. Common categories: rollback failure (the rollback doesn't work), forgotten dependency (a consumer breaks), context collapse (conditions during execution differ from conditions during planning).

**Step 2: Confirm the backup and rollback are verified**

Do not proceed if the rollback has not been tested in a production-like environment in the last cycle. "Tested" means someone executed the rollback procedure, the system returned to the expected state, and the expected state was verified. An untested rollback is a guess.

**Step 3: Choose and justify the change window**

Pick a specific time. Write down why: traffic pattern, team availability, stakeholder awareness. Name any tradeoffs — if urgency is compressing the window, say so explicitly and name what risk you are accepting.

Confirm the on-call engineer is aware and available for the duration plus buffer time for the rollback if needed.

**Step 4: Apply the two-person rule (if warranted)**

Identify the specific commands that will be run. Identify the second qualified person. They need to:
- Confirm the target environment (connection string, endpoint, account)
- Confirm the scope (the WHERE clause, the resource IDs, the migration range)
- Confirm the blast radius matches the pre-mortem's model
- Confirm they have read the rollback procedure and know how to execute it

This is not a signature on a ticket. It is a synchronous review of the actual commands before they are run.

**Step 5: Write the change plan**

Fill in the five fields: blast radius, rollback path, verification step, abort criteria, who's watching. Share it with the second person and any relevant stakeholders before the change window opens.

**Step 6: Execute in the change window**

Run the pre-operation dry-run one final time at execution time. Conditions may have changed since you last previewed. Confirm the output matches expectations before proceeding.

Execute. Watch the verification metrics in real time.

**Step 7: Verify**

After the operation completes, execute the verification step explicitly. Do not assume success because there were no errors. Confirm the actual state of the system matches the expected state.

**Step 8: Communicate and close**

Notify stakeholders that the operation is complete and successful (or that you rolled back, and what the next step is). Write a brief note — a paragraph is fine — on what happened, any deviations from the plan, and any follow-up items.

---

## Produce the artifact

For one specific dangerous operation you are planning (or can imagine in detail), fill in this template. The goal is a document you could hand to a second engineer and they would have everything they need to understand, confirm, and execute the operation safely.

```markdown
## Operation: [Name — e.g., "Drop deprecated `legacy_user_id` column from `orders` table"]

### Pre-Mortem

**Failure mode 1:** [Describe the catastrophic scenario]
- What went wrong: [Concrete chain of events]
- Safeguard: [The specific control that catches or limits this]

**Failure mode 2:** [Describe the catastrophic scenario]
- What went wrong: [Concrete chain of events]
- Safeguard: [The specific control that catches or limits this]

**Failure mode 3:** [Describe the catastrophic scenario]
- What went wrong: [Concrete chain of events]
- Safeguard: [The specific control that catches or limits this]

### Change Window

**Scheduled time:** [Date, time, timezone]
**Rationale:** [Traffic pattern, team availability, any tradeoffs accepted]
**On-call coverage:** [Who is on call and reachable for the full window + rollback buffer]
**Stakeholders notified:** [Who has been told, when, by what channel]

### Two-Person Rule

**Warranted:** [Yes / No — and one sentence of reasoning]
**Second person:** [Name and role]
**What they will confirm:**
- [ ] Target environment (connection string / account / endpoint verified)
- [ ] Scope of operation (WHERE clause / resource IDs / range)
- [ ] Blast radius matches pre-mortem model
- [ ] Has read and can execute the rollback procedure

### Change Plan

**Blast radius:** [If this fails, exactly what is affected — systems, users, data, estimated scope]

**Rollback path:** [Exact steps to undo. Tested? When? Time to complete?]

**Verification step:** [After the operation, how do we confirm success? Specific query, health check, or metric]

**Abort criteria:** [The specific observable conditions that cause us to stop and roll back immediately, without discussion]
- Example: "If error rate on service X exceeds Y% at any point during execution"
- Example: "If the migration has not completed within Z minutes"
- Example: "If the health check on endpoint E returns anything other than 200"

**Who is watching:** [Names, where they are, how to reach them during the window]
```

---

## Pitfalls

**Pitfall 1: Pre-mortem as theater**
The tell: the facilitator asks the question, two or three people say "it could be slow" or "there might be an error," everyone nods, and the meeting moves on. No scenarios are dark enough to actually change the plan.
Fix: require written individual responses before group discussion. Specifically ask "what is the version of this that is truly catastrophic — not 'the migration is slow' but 'we lost data / the service was down for six hours / we couldn't roll back'?" Push until you have at least one scenario that makes the room uncomfortable.

**Pitfall 2: Uniform ceremony, uniform resentment**
The tell: the team is required to write a pre-mortem for every deployment, including config changes and documentation updates. Engineers start filling them out with boilerplate in two minutes. The two-person rule now means a second engineer rubber-stamps every pull request merge.
Fix: explicitly define the threshold. Write it down somewhere the team can point to: "Operations requiring the full process are those that meet [these criteria]." Train the team that saying "this doesn't need the full ceremony" is the correct and encouraged call for the right operations.

**Pitfall 3: The second person who doesn't actually check**
The tell: the second engineer is sent the commands in a message, replies "looks good" within thirty seconds, and has not opened the terminal or verified the target environment. The confirmation is social, not technical.
Fix: the two-person rule should be synchronous and explicit about what is being confirmed. The second person should state out loud (or in writing) the three things they have confirmed: environment, scope, blast radius. If they cannot state those three things, they have not completed their role.

**Pitfall 4: The change window so restrictive that urgent fixes get delayed**
The tell: the team's approved change window is Sunday 2-4am. A critical security vulnerability is discovered on a Thursday afternoon. Nobody is willing to deviate from the window. The vulnerability stays live for three days.
Fix: the change window policy should have an explicit emergency exception with clear criteria (typically: active exploitation, significant data exposure, legal/compliance trigger). The exception should require a named approver to authorize the deviation, not just individual judgment. The exception is the safety valve that prevents the policy from becoming a liability.

**Pitfall 5: No written abort criteria, so the team improvises under pressure**
The tell: during the migration, the error rate ticks up slightly. The team has a fifteen-minute debate over whether to keep going or roll back. By the time they decide to roll back, they have been running a partially-completed migration for an hour and the rollback is more complicated than it would have been twenty minutes earlier.
Fix: abort criteria go in the change plan before the window opens. They are stated as binary conditions: either the error rate is above X or it is not. Either the migration completed within Y minutes or it did not. If criteria are met, rollback begins immediately. The debate happens before the operation, not during it.

**Pitfall 6: Skipping the verification step because there were no errors**
The tell: the migration runs, no errors in the logs, the engineer closes the terminal and marks the ticket done. Two hours later, another service that reads the migrated data starts returning incorrect results.
Fix: the verification step is not "no errors during execution." It is a positive confirmation of the expected state: run the SELECT that shows the transformed data looks correct, hit the health endpoint and confirm the response matches the expected shape, run the smoke test suite. Absence of error is necessary but not sufficient.

---

## Terms used

- **Abort criteria**: The pre-written, specific observable conditions that trigger an immediate rollback during an operation — defined before the operation starts to avoid in-the-moment judgment under pressure.

- **Blast radius**: The scope of impact if an operation fails — which systems, users, or data are affected, and to what degree. One of the two axes by which any operation is evaluated for danger.

- **Calibration (of caution)**: Allocating safety controls in proportion to the actual risk of an operation — heavy on wide-and-irreversible actions, near-zero on narrow-and-reversible ones.

- **Change plan**: A short written document covering blast radius, rollback path, verification step, abort criteria, and who is watching — created before a dangerous operation and shared with all involved parties.

- **Change window**: The deliberately chosen time at which a dangerous operation runs — off-peak, with team coverage, stakeholders aware, and rollback rehearsed.

- **Dry-run**: A technical preview of what a command will do before it executes — checks scope and target at the command level, not the operational context level.

- **Irreversible action**: An action whose effects cannot be undone, or can only be undone with significant cost, time, or data loss.

- **One-way door**: An action that cannot be undone once taken — named for the asymmetry between entering and returning.

- **Pre-mortem**: A risk-identification technique that assumes an operation has already failed catastrophically, then reasons backward to find the causes — gives permission to voice doubts and surfaces gaps that prospective analysis misses.

- **Production**: The live environment serving real users — where the consequences of failure are real and often customer-visible.

- **Reversibility**: How easily and completely the effects of an operation can be undone.

- **Rollback**: The act of returning a system to a prior known-good state — whether of code, data, configuration, or infrastructure.

- **Rollback-first thinking**: Designing and verifying the rollback before taking the risk, rather than planning rollback as an afterthought.

- **Safety theater**: Process or ceremony that creates the appearance of safety without providing the substance — signatures that nobody reads, dry-runs nobody checks, confirmations that are purely social.

- **Two-person rule**: A process control requiring a second qualified human to confirm the command, target, scope, and blast radius before the first person executes a high-stakes operation.

- **Two-way door**: A reversible decision — one that can be undone cheaply and quickly if it turns out to be wrong.

- **Unscoped statement (missing WHERE)**: A write operation with no limiting condition, causing it to affect all rows or all resources rather than the intended subset.

- **Verified backup**: A backup that has been successfully restored to a test environment and confirmed to contain the expected data — as opposed to an unverified backup, which is a guess.

- **Wide-and-irreversible corner**: The quadrant of the blast-radius-by-reversibility matrix where operations are most dangerous — wide impact if they fail, and difficult or impossible to undo.

---

## Going deeper

**Read:** The original academic paper introducing the pre-mortem technique is Gary Klein's work on prospective hindsight and the "premortem" method, summarized accessibly in his book *Sources of Power* and later in the Harvard Business Review. Klein's core finding — that imagining a future failure increases identification of failure causes significantly compared to prospective analysis — is the theoretical basis for the technique.

**Read:** Jeff Bezos's framing of two-way versus one-way doors in Amazon's shareholder letters is a concise articulation of the reversibility axis. It is useful not as a prescription but as a vocabulary that translates well to technical decisions.

**Practice:** Take the last significant production incident in your organization and run a retroactive pre-mortem. Before reading the post-mortem, write down what scenarios a well-run pre-mortem before that operation would have surfaced. Then read the post-mortem and compare. What did the pre-mortem imagination miss? What would it have caught?

**Practice:** Draft a change plan — using the template from this lesson — for the next high-stakes operation in your backlog. Share it with a second engineer before the change window. Note what questions the second engineer asks that you had not considered. Those questions are the value of the process.

**Practice:** Review the last five deployments your team made and sort them by the ceremony applied. Were there any that received more ceremony than their blast radius and reversibility warranted? Any that received less? Where is the threshold line, and is it written down anywhere the whole team can reference?

**Bridge to Rung 10:** Everything in this lesson is a control you can apply individually — you can run your own pre-mortem, you can refuse to execute without a second person, you can choose your own change windows. But the controls only work reliably if they are part of how the team operates by default. If the pre-mortem is something you do because you personally believe in it, it will be skipped when you are not in the room. If the two-person rule is informal and depends on individual initiative, it will be skipped when someone is under time pressure and confident. Rung 10 is the work of wiring these controls into the tools, the workflows, and the norms — so that the safe path is the default, not the exception. That is a culture and tooling problem, not a willpower one, and it is the subject of the next and final rung.
