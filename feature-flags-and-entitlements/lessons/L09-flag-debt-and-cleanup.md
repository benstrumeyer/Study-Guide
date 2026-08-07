# Flag Debt & Cleanup
> Stale flags are dead branches and false safety; every short-lived flag needs an owner, an expiry, and disciplined removal.

**Tier:** 9/10 - Flag Debt & Cleanup | **Lesson handle:** `flag-debt-and-cleanup`

## Intuition

A flag is a promise with two halves. The first half is "let me turn this off safely if something goes wrong." Everyone remembers that half — it's the whole reason you reached for a flag instead of just shipping the code. The second half is "and once I'm confident, I will remove the flag and the code path it disables." That half gets forgotten constantly, because nothing forces it. No error, no page, no test failure. The flag just sits there, fully rolled out to 100%, quietly doing nothing except making the codebase harder to read and the next engineer's mental model wrong.

This is flag debt, and it behaves exactly like technical debt with interest: it doesn't crash anything today, but it compounds. A codebase with forty stale flags has forty places where "if you're reading this code, you don't actually know which branch runs in production" — you have to go check the flag service to find out. Multiply that by every engineer who touches that file, every time, forever, until someone cleans it up.

The fix isn't a smarter flag system. It's treating a short-lived flag the way you'd treat a loan: it needs a term, a bill you look at, and someone whose name is on it.

## What's actually happening

Think back to the taxonomy from rung 4. Release, ops, permission, and experiment flags differ on two axes: how long-lived and how dynamic. Flag debt is specifically a hazard for the flags on the *short-lived* end of that axis — release flags and experiment flags. Those are the ones created with an explicit end state in mind: "this flag exists until the feature is fully rolled out and proven stable, then it goes away." Ops flags (kill switches) and permission flags (entitlements) are supposed to live forever — leaving *those* in place isn't debt, it's the design working correctly. Flag debt is a release flag from eight months ago sitting at 100% rollout that nobody has deleted, or an experiment flag whose experiment concluded in Q1 and it's now three quarters later.

Three things make a stale flag actively worse than "harmless clutter":

**It's a dead branch, and dead branches lie.** Once a release flag is at 100% for every segment, the `if (flag) { new_behavior() } else { old_behavior() }` branch is dead — the `else` never executes. But it still *reads* like a live decision. Someone six months from now, unfamiliar with the rollout history, will read that conditional and reasonably conclude both paths matter. They'll spend time reasoning about the old path, maybe even "fix a bug" in code that never runs. Every stale flag is a small, permanent tax on code comprehension for everyone who reads that file after you.

**It's false safety.** The entire pitch for a flag was "we can turn this off instantly if needed." That's only true if the old code path still *works*. Old code paths rot: the schema underneath it drifts, a dependency it calls gets refactored out from under it, a downstream service stops supporting the old request shape. Nobody tests the `else` branch of a flag that's been at 100% for six months — why would they, it doesn't run. So the safety net you built has silently developed holes, and you won't discover that until the one day you actually need it, mid-incident, when you flip the flag back and it breaks *worse* than what you were trying to escape.

**It multiplies combinatorially.** Two live flags means four possible code states. Ten live flags — a completely normal number for a mid-sized service after a year or two — means 1,024 theoretical states, though of course you never test anywhere near all of them. Nobody explicitly decided to accept that risk; it accumulated one "just ship it behind a flag, we'll clean it up later" at a time.

The root cause is almost always the same: creating a flag has a clear trigger (someone wants to ship safely) and removing a flag has no trigger at all. Nothing breaks when you don't clean up. So cleanup competes against every other task with a deadline, and it loses, every time, unless something manufactures urgency for it.

> **Common misconception:** "We'll clean up the flags later, once things settle down." Later never comes on its own — there's always a more urgent task competing for the same time slot, and an un-owned flag has no deadline forcing the comparison. The fix isn't willpower, it's giving every short-lived flag a mandatory expiry date at creation time, the same way a TODO comment with no owner never gets done but a ticket with an assignee and a due date usually does.

## The workflow (copy this)

This is the discipline that prevents debt from accumulating in the first place, plus the process for paying down what already exists.

**1. At creation time, every short-lived flag gets three fields, not two.**
Most flag tools let you set a name and a description. That's not enough. Require:
- **Owner** — a person or team, not "the platform team" as an abstraction nobody's accountable to.
- **Expiry** — a real date, set by asking "when will I know this rollout succeeded or failed?" not "whenever I get around to it."
- **Type** — release or experiment (i.e., "this is short-lived by design"), so tooling can distinguish it from permanent ops/permission flags that should be exempt from expiry nagging.

If your flag tool doesn't support these as first-class fields, put them in the flag's description as a convention and enforce it in code review. The fields matter more than where they're stored.

**2. When the expiry date arrives, someone gets nagged, not silently ignored.**
This is the mechanism that actually creates urgency. A Slack bot, a dashboard, a weekly report, a CI check that fails a build if flags past expiry exist — the exact tool doesn't matter, but *something automated* has to surface "this flag is overdue" to the owner on a cadence. Manual audits ("let's go find our stale flags") happen roughly never, because they're not anyone's job description. An automated nag makes it a small recurring cost instead of a large deferred one.

**3. At the expiry date, the flag is at one of three end states — resolve to that state.**
- **Fully shipped:** the flag has been at 100% for every relevant segment for a while and nothing bad happened. Delete the flag, delete the dead branch, keep the new behavior as the only behavior.
- **Killed:** the rollout revealed a problem and the decision was made not to ship. Delete the flag, delete the *new* code path, keep the old behavior as the only behavior. (This direction gets skipped more often than the first — teams are happy to clean up a win, less happy to admit and clean up a loss. Do it anyway; a permanently-off flag is exactly as much dead-branch risk as a permanently-on one.)
- **Still deciding:** genuinely still rolling out, still watching data. Fine — but this should extend the expiry date explicitly, with a reason, not let it silently lapse. An extended deadline that someone chose is different from a deadline nobody noticed passed.

**4. Removing a flag is a real code change, reviewed like one.**
Delete the flag definition from the flag service. Delete the conditional in code. Delete the branch that lost — inline the branch that won so it's no longer conditional at all. Delete any tests that existed solely to cover the dead branch (rung 10 area, testing with flags, covers this in more depth). This is a normal PR; it should get normal review, specifically checking that nothing else still reads that flag key.

**5. Periodically, audit for flags with no owner or no expiry at all** — the ones created before this discipline existed, or that slipped through. This is cleanup of the backlog, distinct from the ongoing discipline in steps 1-4 that prevents new debt.

```mermaid
stateDiagram-v2
    [*] --> Created: owner + expiry + type set
    Created --> RollingOut
    RollingOut --> Overdue: expiry date passes
    Overdue --> ExtendedDeliberately: owner extends with reason
    Overdue --> Removed_Shipped: flag deleted, new path kept
    Overdue --> Removed_Killed: flag deleted, old path kept
    ExtendedDeliberately --> RollingOut
    Removed_Shipped --> [*]
    Removed_Killed --> [*]
```
**A flag either resolves to removal or gets a deliberately-chosen new deadline — "silently overdue forever" is the state the workflow exists to eliminate.**

## Produce the artifact

Write a **flag inventory audit** for a hypothetical (or real, if you have flag access) codebase. This is the artifact a tech lead would actually produce before a cleanup sprint.

Create a table with these columns: `Flag key | Type | Owner | Created | Expiry | Current state | Verdict`. Populate it with at least eight flags, mixing:
- Two ops flags / kill switches (correctly exempt from expiry — note that in the Verdict column).
- One permission/entitlement flag (should not even be in this flag service — flag this as a "wrong home" finding, tying back to rung 7).
- Three release flags: one clearly fully-shipped and just needs deletion, one clearly killed and needs its new-code-path deleted, one genuinely still rolling out with a legitimate reason to extend.
- Two flags with no owner and no expiry set at all — the backlog-audit case from step 5. For each, write one sentence on how you'd track down an owner (git blame on the flag-check line, who created the flag in the tool's audit log, which team owns the surrounding service).

For every row where the Verdict is "remove," write one additional sentence: what code change does removal actually require (which branch survives, what gets deleted). This is the part people skip — "remove the flag" is not the same task as "remove the flag *and* the dead branch it was guarding," and conflating them is how flags get archived in the flag tool while the dead conditional rots in the codebase forever.

## Pitfalls

- **Deleting the flag but not the dead branch.** The flag service shows "removed," but the code still has `if (flags.isEnabled('old-checkout-flow'))` referencing a key that no longer exists — most SDKs quietly default to `false` or `false`-like behavior on a missing key, which means you've silently reverted to the old path in production, possibly the opposite of what you intended. Always grep for the flag key in code as part of removal, not just delete it from the dashboard.
- **Treating "100% rollout" as "done."** 100% is not an end state, it's a milestone. The flag still exists, the conditional still exists, the dead branch still exists. "Done" is when the code is deleted.
- **No expiry on experiment flags because "the experiment will naturally end."** Experiments conclude when someone looks at the data and makes a call (rung 8) — that doesn't happen automatically either. An experiment flag with no expiry rots exactly like a release flag with no expiry.
- **One overworked owner for every flag.** If "the platform team" owns 200 flags, nobody owns any of them individually — diffuse ownership is functionally no ownership. Assign to a person or a small team that's actually accountable, and rotate deliberately if that person leaves.
- **Cleanup as a "someday" sprint instead of ongoing hygiene.** Waiting to batch-clean 100 stale flags in one heroic sprint is worse than removing each flag within a week of its expiry as routine work. The batch approach means the debt sits at maximum risk for the longest possible time, and the eventual cleanup sprint is big enough to get deprioritized when something more urgent shows up — which it always does.
- **Confusing "flag debt" with "having flags."** Having active flags mid-rollout is normal and healthy — that's flags doing their job. Debt specifically means flags that outlived their purpose and nobody closed the loop. Don't let "we have 40 flags" alone trigger alarm; ask how many are *overdue*.
- **No test coverage for the removal itself.** When you delete a dead branch, you should also delete the tests that exercised the branch that's gone — but you should *keep* (or re-verify) the tests exercising the branch that survived. It's easy to accidentally delete a test that was actually still meaningful because it happened to live near flag-related test setup.

## Terms used

- **Flag debt** — the accumulated cost of short-lived flags (release or experiment type) that have passed their useful life but haven't been removed from the codebase.
- **Dead branch** — a conditional code path that no longer executes in practice (e.g., the `else` of a flag stuck at 100%) but still exists in source, misleading readers about what's live.
- **Stale flag** — a flag whose rollout has resolved (fully shipped or fully killed) but which is still present in the flag service and/or code.
- **Owner** — the person or team accountable for a flag's lifecycle, specifically for deciding and executing its removal.
- **Expiry** — a set date by which a short-lived flag's owner must resolve it (ship, kill, or deliberately extend).
- **Flag audit** — a periodic review of all active flags against their owner/expiry/type metadata, used to surface overdue and orphaned flags.
- **Combinatorial state explosion** — the exponential growth in possible code-behavior combinations as the number of simultaneously-live flags increases (2^n for n independent boolean flags).

## Going deeper

- Read your team's actual flag service dashboard right now and sort by "created date." Anything older than a few months that isn't clearly a permanent ops/permission flag is a candidate audit target — this lesson's artifact exercise, but with real stakes.
- Look at how your flag tool (LaunchDarkly, Unleash, Flagsmith, a homegrown table, whatever you use) does or doesn't support owner/expiry metadata natively. If it doesn't, that's a process gap worth raising, not just a code gap — conventions unenforced by tooling decay.
- Consider a linter or CI check that greps for flag keys in code and cross-references them against the flag service's list of active keys — flagging code that references a flag key which no longer exists (orphaned reference) or a flag that exists in the service but is never referenced in code (dead in the tool, not just dead in code).
- Rung 10 (System Architecture) covers where governance for this kind of hygiene should live organizationally — worth reading next since debt discipline is as much a process/ownership problem as a technical one.

## Check yourself

<details>
<summary>Q1. Why is a flag stuck at 100% rollout for six months worse than just "unnecessary" — why is it actively risky?</summary>

Because the `else` branch (the old code path) is dead but still present, and dead code rots silently — schemas drift, dependencies change, nobody tests it because it never runs. The flag's whole promise was "I can flip this back safely," but that promise quietly stops being true. You only discover it's broken when you actually need it, usually mid-incident, which is the worst possible time to learn your safety net has holes.
</details>

<details>
<summary>Q2. What are the three required fields for a short-lived flag at creation time, and why does "expiry" specifically matter?</summary>

Owner, expiry, and type. Expiry matters because removing a flag has no natural trigger — nothing breaks if you don't do it — so without an explicit date nobody ever gets around to it. The date is what turns cleanup from a "someday" wish into a schedulable, trackable piece of work.
</details>

<details>
<summary>Q3. A release flag hits its expiry date but the team is still genuinely gathering rollout data. What's the correct action?</summary>

Not silence, and not forced removal — the owner deliberately extends the expiry with a stated reason. The point isn't that every flag must die on schedule; it's that every flag's continued existence past its deadline must be a conscious choice someone made, not something that slipped past unnoticed.
</details>

<details>
<summary>Q4. Why is deleting a flag from the flag-service dashboard not the same as "removing the flag"?</summary>

Because the code still contains the conditional referencing that flag key. If the SDK defaults to `false` for missing keys, deleting the flag from the dashboard silently flips production to the old-code-path behavior — possibly the exact opposite of what was intended. Real removal means deleting the flag definition, deleting the losing branch in code, and inlining the winning branch so no conditional remains.
</details>

<details>
<summary>Q5. Why doesn't flag debt apply the same way to ops flags (kill switches) and permission flags (entitlements)?</summary>

Because those are designed to be permanent — an ops flag should always exist as a lever, and an entitlement always exists as long as the business rule does. Flag debt is specifically about flags created with an end state in mind (release, experiment) that never reached closure. Leaving a kill switch in place isn't debt; leaving a release flag at 100% for a year with the old branch still in the code is.
</details>

## TL;DR

- A flag's promise has two halves: turn it off safely, *and* eventually remove it. The second half is the one that gets forgotten because nothing forces it.
- Flag debt specifically hits short-lived flags — release and experiment types. Ops and permission flags are supposed to live forever; that's not debt.
- A stale flag is a dead branch that lies to readers, false safety because the untested `else` path rots silently, and a multiplier on combinatorial state explosion.
- Give every short-lived flag three fields at creation: owner, expiry, type. No expiry means no forcing function for cleanup.
- At expiry, resolve to one of three states: shipped (delete flag + dead old branch), killed (delete flag + dead new branch), or deliberately extended with a reason.
- Removing a flag is a real code change — delete the flag definition, delete the losing branch, delete branch-only tests — and it deserves normal code review.
- Batch "someday" cleanup sprints are worse than routine, ongoing removal within days of each expiry — the batch approach maximizes how long debt sits at risk.
- Periodically audit for flags with no owner/expiry at all — that's the backlog that predates the discipline, separate from preventing new debt going forward.
