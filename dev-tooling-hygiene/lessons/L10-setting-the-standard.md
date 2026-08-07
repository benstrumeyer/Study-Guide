# Setting the Standard

> A control other engineers route around is worse than no control at all — it manufactures false confidence in a check that isn't actually happening, while the real behavior drifts underground where nobody can see it drift.

**Tier:** Master
**Lesson handle:** `dev-tooling-hygiene/L10-setting-the-standard`

## TL;DR

L01-L09 were about your own fingers. This one is about designing what *other people's* fingers memorize — repo templates, bootstrap scripts, allowlists, break-glass docs. The only design goal that matters: make the safe path faster to reach for than the unsafe one, for the specific commands people actually run at 4pm on a deadline. If the safe path requires more typing, more waiting, or more asking than the workaround, you haven't set a standard — you've set a suggestion, and suggestions lose to deadlines every time. Rank your battles by irreversibility, not by how much a habit annoys you personally. Tell people plainly which rules are load-bearing (will actually stop a bad outcome) versus preference (you just like it that way) — mixing those two into one undifferentiated wall of rules is how both get ignored. And build a documented, logged break-glass path for every hard rule, because the alternative to "documented exception" is not "no exception," it's "silent exception."

## Intuition

Picture the two ways a rule dies. One: nobody follows it and everyone knows nobody follows it — annoying, visible, gets fixed or formally dropped eventually. Two: nobody follows it, but the dashboard says compliance is at 94%, because the enforcement only checks the paved road and everyone left the paved road months ago. The second one is far more dangerous, because it produces confident wrong beliefs in an incident review — "we require the sandboxed CI runner for deploys" said with a straight face, while the actual last three deploys went out via someone's laptop and a personal token, because the sandboxed runner takes eleven minutes and the laptop takes forty seconds.

You cannot out-lecture that gap. You can only close it by making the paved road the faster road, and by admitting out loud which rules you'd actually block a deploy over versus which ones are just the house style. Everything below is mechanics for doing that.

## What's actually happening

Three failure modes recur when an engineer who has good personal hygiene (L01-L09) tries to make it a team's hygiene:

**1. The control is correct but slower, so it gets routed around invisibly.** A standing production database credential is a real risk (L04) — but if the on-demand alternative means filing a ticket and waiting twenty minutes, the standing credential will still be sitting in someone's `.env` by next sprint, because it was never actually removed, just discouraged. The rule didn't fail because people are lazy. It failed because you asked them to trade a keystroke for a form.

**2. Every rule is presented with equal weight, so none of them are.** A settings.json with forty `permissions.deny` entries where three prevent an unrecoverable prod incident and thirty-seven are "please don't reformat files you didn't touch" reads, to a new hire, as thirty-seven `mv` requests to memorize. They'll learn to `--no-verify` past the whole file the first time it blocks something urgent, because nothing in the file told them which three lines were the ones that actually mattered.

**3. The enforcer becomes the process police, and the team learns to hide from the police instead of from the risk.** If your presence in a PR review or a pairing session reads as "here comes the guy who's going to make me undo my afternoon," people stop showing you drafts, stop mentioning the workaround they used, stop asking before they route around something. You lose the thing hygiene actually buys you — visibility — and keep only the friction.

The fix for all three is the same shape: rank by irreversibility, subsidize the safe path until it's the fast path, and be explicit about which lines are load-bearing.

```mermaid
flowchart TD
    A["New engineer joins,<br/>needs to deploy fast"] --> B{"Is the safe path<br/>faster than the workaround?"}
    B -- "No, safe path is slower" --> C["Workaround becomes the habit.<br/>Dashboard still says 'compliant.'"]
    B -- "Yes, safe path is faster" --> D["Safe path becomes the habit.<br/>No enforcement needed."]
    C --> E["Gap surfaces during an incident,<br/>at the worst possible time"]
    D --> F["Gap never forms"]
```
*Compliance you have to enforce is compliance you've already half-lost — the fork happens at setup time, not at review time.*

## The workflow (copy this)

This is a repeatable loop for introducing or updating a standard, not a one-time document:

1. **Name the risk in one sentence, and name the specific irreversible outcome it prevents.** Not "we require code review" — "we require review on anything that touches the payments webhook because a bad deploy there charges real cards and there's no undo." If you can't state the irreversible outcome, this is a preference, not a standard — label it that way (see step 4).
2. **Find or build the version of the safe path that's actually faster.** Test it yourself, timed, against the workaround. If the on-demand credential flow is slower than pasting a token from 1Password, fix the flow before you write the policy — a policy that loses a speed test is a policy that loses, full stop.
3. **Ship the default in the artifact people copy, not in a doc they're supposed to read.** A repo template with the allowlist already in `.claude/settings.json`, a bootstrap script that provisions the scoped credential automatically, a devcontainer that already has the sandbox on. Nobody reads the wiki page before their first commit; everybody inherits what's already in the file they cloned.
4. **Tag every rule load-bearing or preference, out loud, in the same place people see the rule.** A short comment is enough: `# load-bearing: prevents prod DB writes from dev branches` versus `# preference: keep commits small, not enforced`. This single move does more for compliance than any enforcement mechanism, because it tells people exactly where they're allowed to use judgment.
5. **Write the break-glass path before someone needs it at 2am.** Every hard rule needs a documented, logged exception procedure — who can invoke it, what it costs (a Slack post, a follow-up ticket, an auto-expiring grant), and that it's logged automatically rather than trusted to memory. An unwritten exception path doesn't mean the rule never gets broken. It means it gets broken silently, with no record, by whoever is most stressed and least equipped to make that call carefully.
6. **Review the gap between dashboard and reality on a schedule, not just after an incident.** Ask "when did someone last actually need the break-glass path, and did they use it or route around the rule entirely?" If break-glass usage is near zero and the rule is old, that's not proof of compliance — check whether it's proof nobody needed the rule's protection, or proof everyone quietly stopped touching the paved road.

## The cheap substitute

For every affordance you're tempted to just forbid, there's a version that costs the team almost nothing and beats the workaround on convenience:

| Risky affordance you'd otherwise forbid | Cheap substitute that wins on speed |
|---|---|
| Standing prod DB credential in a `.env` someone can grep | Short-lived, on-demand credential issued by a script that's *faster* to run than finding the old one in a password manager — `./scripts/get-prod-creds.sh --ttl 15m` beats "ask in Slack and wait." |
| `--dangerously-skip-permissions` / bypass as the daily driver | Auto mode or a pre-populated allowlist covering the 20 commands the team actually runs (`npm run *`, `pnpm test`, `git status`), shipped in the repo's `.claude/settings.json` template so day one already has zero-friction coverage of the common case. |
| Everyone's personal `git push --force` reflex on shared branches | `--force-with-lease` as the muscle memory, taught once in onboarding alongside the fetch caveat (L06) — same keystroke count, same speed, protects the one case that actually bites. |
| Direct SSH into the prod box because it's one command | A `just deploy` / `make deploy` script that wraps the sanctioned path (CI pipeline, or a scoped jump host) and is genuinely one command too — so the sanctioned path isn't slower, it's the same speed with a paper trail. |
| A giant unread security policy doc | A `SECURITY.md` or repo-root comment block with five load-bearing rules, each one sentence, each naming the irreversible outcome it prevents. Five rules people can hold in their head beat fifty they'll skim past. |
| "Please don't do X" said in a PR comment, repeatedly, to different people | A CI check or lint rule that catches X automatically, so the standard is enforced by tooling instead of by your continued presence and patience. |

The pattern in every row: don't make the safe thing available, make it the *default* — pre-provisioned, pre-scripted, pre-committed to the template — so choosing it takes no extra thought.

## Produce the artifact

Something concrete you actually ship, sized for a small team or a solo project that's about to gain a second contributor:

1. **A repo bootstrap that sets the defaults, not just documents them.** In your project template (or a `setup.sh` new contributors run once), commit:
   - `.claude/settings.json` with a starter `permissions.allow` list covering read-only and common build/test commands, so a fresh clone doesn't start everyone in a fully-manual or fully-bypassed mode by accident.
   - A `.env.example` with obviously-fake values and a one-line comment pointing at where real (non-prod) credentials come from — making the "boring accident" (L04) the path of least resistance from the very first clone.
   - A `scripts/` entry for whatever your on-demand credential or deploy flow is, even if today it's a two-line wrapper around a droplet SSH call — the point is it exists and it's one command.

2. **A `SECURITY.md` (or top comment in your main README) with exactly this shape:**

   ```markdown
   ## Load-bearing rules (will block a merge/deploy)
   - No standing prod credentials in .env or shell profile — use scripts/get-prod-creds.sh
   - No --force (bare) on shared branches — use --force-with-lease
   - No direct SSH deploys to the droplet — use scripts/deploy.sh (wraps the same SSH call, same speed)

   ## Preferences (use judgment, not enforced)
   - Prefer small commits
   - Prefer worktrees for experiments over stashing

   ## Break-glass
   If a load-bearing rule is blocking something urgent: post in #incidents with what
   you're bypassing and why, run it, then file a follow-up ticket within 24h. This is
   logged, not forbidden — the goal is a trail, not a lecture.
   ```

3. **One review-checklist line, not a full audit.** Add "did this PR route around a load-bearing rule without using break-glass?" as one line in your existing review checklist — not a new process, just a question that has to be answered rather than assumed.

That's the whole artifact. It's small on purpose — a standard that fits on one screen gets read; a standard that requires a wiki gets skimmed once and then ignored.

## What this costs you

Being honest about the tradeoff, not selling it as free:

- **Writing the load-bearing/preference split costs you an afternoon and some discomfort**, because it forces you to admit some of your rules are taste, not safety — and taste-rules you can't defend as load-bearing will get challenged, correctly, by someone who wants to move faster your way instead.
- **Subsidizing the safe path (building the on-demand credential script, the deploy wrapper) costs real engineering time up front** — sometimes more time than the workaround would ever have cost in aggregate, especially on a two-person team where the "incident" this prevents may never happen. On a solo prototype or a two-week hackathon project, skip this lesson entirely; there's no second person's fingers to design for yet, and the ROI on infrastructure like this needs an actual team to pay off.
- **Break-glass paths cost you some of your absolutism.** If you build a documented exception process, people will use it — sometimes for things you'd have preferred they just... didn't do. That's the price of the alternative being silent violation instead. A locked door people jump the fence for is not more secure than a gate with a logged key.
- **Becoming the person who tags rules load-bearing vs. preference costs you the easy authority of "because I said so."** You'll be asked to justify the load-bearing ones with the actual irreversible outcome, out loud, and sometimes you won't have a good enough answer — which means the rule was preference all along and you should relabel it, not defend it harder.

The tradeoff is not worth paying at all until there's a second engineer, a scaling team, or an org boundary in view. Before that, this entire lesson is premature — L01 through L09 are the ones that pay off solo; this one pays off exactly when other people's fingers start mattering.

## Pitfalls

- **Writing the standard and never testing the safe path against a stopwatch.** If you haven't timed it against the workaround, you don't actually know it wins, you're hoping it does.
- **Treating "we have a policy doc" as equivalent to "we have a habit."** A doc nobody's bootstrap script enforces is a doc nobody's fingers learned.
- **Forbidding without a break-glass path**, which doesn't prevent the exception — it just makes the exception unlogged and unowned.
- **Enforcing everything with equal intensity**, which trains the team to resent the whole system rather than respect the three rules that actually matter.
- **Reviewing the dashboard instead of the actual last five deploys.** A compliance percentage measures who's still on the paved road, not whether the paved road still goes anywhere anyone needs to go.
- **Becoming the single point of enforcement.** If every check runs through your personal review, the standard dies the week you're on vacation — push it into CI, templates, and scripts instead of into your continued vigilance.

## Common misconception

> "If I write the rule down clearly enough, people will follow it."

Clarity was never the bottleneck. Most routed-around rules were perfectly clear — everyone knew not to SSH straight into prod, they did it anyway because the sanctioned path was slower and nobody had built the fast alternative yet. The lesson isn't "write clearer rules." It's "make the rule-following path win on speed, and be honest about which rules are worth spending that engineering effort on."

> "A break-glass path is an admission that the rule doesn't really matter."

It's the opposite — it's what makes the rule survivable under real pressure. A rule with no exception path gets broken exactly as often, just without the log entry, the follow-up ticket, or the chance to notice the rule was miscalibrated.

## Check yourself

<details>
<summary>You've just written a settings.json allowlist for a new repo template. What's the one question that tells you whether it'll actually get used?</summary>

Whether it's faster than what people currently do without it. If a developer's existing habit (bypass, or asking you directly) is still quicker than working within the allowlist, the allowlist will be dead within a sprint no matter how complete it is.
</details>

<details>
<summary>Someone on your team used the break-glass path three times this month for the same rule. What does that tell you, and what do you do?</summary>

It tells you the rule and the safe path are miscalibrated for a real, recurring need — not that the person is undisciplined. Investigate what they actually needed each time and either fix the safe path to cover it or reconsider whether the rule should be load-bearing at all.
</details>

<details>
<summary>A rule in your SECURITY.md hasn't triggered a single break-glass request in six months. Is that good news?</summary>

Not necessarily — check whether it's because the rule is well-designed and rarely conflicts with real work, or because everyone quietly stopped touching that part of the system, or worse, quietly routes around it without logging anything. Silence is ambiguous; look at actual recent activity, not just the absence of exception requests.
</details>

<details>
<summary>Why label rules "load-bearing" vs. "preference" instead of just listing every rule with equal weight?</summary>

Because an undifferentiated list forces every reader to guess which rules are safe to bend under deadline pressure — and they'll guess wrong in both directions, sometimes bending a real safety rule, sometimes over-complying with something that was only ever your taste. Explicit labeling lets people use judgment exactly where judgment is safe to use.
</details>

<details>
<summary>You're reviewing a junior engineer's PR and notice they routed around a load-bearing rule without using break-glass. What's the productive first move?</summary>

Ask what made the sanctioned path harder to reach for in that moment, before addressing the violation itself — the answer usually points at a real gap in the safe path (too slow, undocumented, missing from the template) rather than a discipline problem, and fixing that gap prevents the next ten instances instead of just this one.
</details>

<details>
<summary>What's the actual cost/benefit line for building this kind of team-facing hygiene on a solo two-week prototype?</summary>

Almost always not worth it — there's no second person's fingers to protect yet, and the engineering time spent on bootstrap scripts and break-glass docs has no one to pay it back. This lesson earns its keep once a second contributor, a scaling team, or an org handoff is actually on the horizon (see L09), not before.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: load-bearing rule, break-glass path, paved road, allowlist, on-demand credential, sandbox.

## Going deeper

- [L09-working-inside-someone-elses-rules.md](./L09-working-inside-someone-elses-rules.md) — the cutover this lesson is designing for on the other side.
- [L05-agentic-workflow-hygiene.md](./L05-agentic-workflow-hygiene.md) — the allowlist mechanics (allow/deny/ask, protected paths) this lesson assumes and builds templates around.
- [L04-credential-hygiene-at-the-keyboard.md](./L04-credential-hygiene-at-the-keyboard.md) — the on-demand-credential substitute in more depth.
- [L06-reversibility-at-the-keyboard.md](./L06-reversibility-at-the-keyboard.md) — `--force-with-lease` and the other cheap substitutes referenced in the table above.
- [../../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the human-approval path to prod this lesson's break-glass process should route through at org scale.
- [../../staff-level-thinking/_index.md](../../staff-level-thinking/_index.md) — the broader discipline of ranking battles and choosing what to formalize versus let ride.
- [../../habit-formation/_index.md](../../habit-formation/_index.md) — the mechanics of why a default beats a documented preference for changing what fingers actually do.
