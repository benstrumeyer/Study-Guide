# Building a Custody Culture

> Nine lessons taught you how to hold data well. This one asks whether anyone still holds it well after you leave the room.

**Tier:** Master
**Lesson handle:** L10-building-a-custody-culture

## TL;DR

A principle that lives only in one senior engineer's head is a single point of failure with a headcount of one. This lesson is about converting the nine principles you've now learned — [never destroy the source](./L02-never-destroy-the-source.md), [every operation is reversible](./L03-every-operation-is-reversible.md), [manage blast radius](./L04-manage-blast-radius.md), [the full list](./L05-completing-the-list.md), [chain of custody](./L06-chain-of-custody-in-motion.md), [secret custody](./L07-secret-custody.md), [non-production data](./L08-non-production-data.md), [when it goes wrong](./L09-when-it-goes-wrong.md) — from things you remember to do into things a pipeline enforces, a checklist verifies, and a junior can learn by watching you refuse a shortcut under real pressure. Culture is what happens when the person who taught the rule isn't in the room and the rule still holds.

## Intuition

Think about the last team you worked on. If the one engineer who "just knows" not to run an unmasked prod dump against staging goes on vacation, gets promoted into management, or leaves for another job — does the practice survive? If the honest answer is "probably not, someone will eventually do the obvious-looking wrong thing because nobody told them," then what you have is a **habit**, not a **culture**. A habit is one person's discipline. A culture is a set of commitments that outlives any single person holding them, because the commitments have been written down in a form other people — and machines — can check.

This is the same move software engineering made decades ago with code review and CI. Nobody would accept "we trust Dave to remember to run the tests" as a testing strategy. Data custody is at the exact same maturity inflection point most teams haven't crossed yet: the tacit expert-judgment phase, where the person with the best instincts is a bottleneck and a liability, versus the checkable-discipline phase, where the instinct has been turned into an artifact anyone can inspect.

## What's actually happening

Every principle in this guide started as somebody's scar tissue. "Never destroy the source" exists because someone, somewhere, ran a migration that deleted before it verified, and it went badly enough that the org now teaches the lesson. The failure mode this lesson addresses is what happens to that lesson over time inside an organization:

1. **It's tribal.** The rule exists as something a senior engineer says in a Slack thread or mentions in a 1:1. It gets transmitted person-to-person, imperfectly, to whoever happens to be mentored by that person.
2. **It decays with scale.** Every new hire who wasn't personally mentored is one hire further from the source. By the time the team is 30 people, most of them learned "be careful with prod" as a vibe, not a procedure.
3. **It disappears under pressure.** The people who remember the rule best are exactly the people who get pulled into the incident, the deadline, the outage — the moments when the rule matters most and is most likely to get skipped, because nobody is watching, and vigilance is the only thing enforcing it.
4. **It has no artifact.** When something goes wrong, there's no evidence anyone thought about custody at all — no rollback file, no row-count log, no signed-off pre-flight review — so the org can't even learn from the incident cleanly, and [when it goes wrong](./L09-when-it-goes-wrong.md), the reconstruction is guesswork.

The fix is not "hire more careful people" or "tell people to be careful more often." It's converting each principle from a **belief you hold** into either (a) a **mechanism that enforces it without a human remembering**, or (b) an **artifact that proves a human checked it**, filed in the design docs, tickets, and review templates where it can be audited later. See [design-docs-adrs](../../design-docs-adrs/_index.md) for how to make that durable in your team's actual documentation practice.

## The principle, stated precisely

**Every custody commitment must be either automated so it can't be skipped, or turned into an artifact so it can be checked — a principle that is neither is decoration, not discipline.**

What this rules out:
- "We trust our engineers to be careful" as the entire control for a class of risk that has already caused incidents elsewhere.
- Onboarding docs that describe custody norms in prose with no linked checklist, review gate, or CI check that actually enforces any of it.
- A senior engineer's personal habits (LIMIT before a broad query, counting rows before a delete) that live only in their fingers and have never been written down for anyone else to inherit.
- Reviewing "was this migration safe?" as a vague sign-off instead of walking a named checklist and recording the answer.
- Treating the pre-flight custody review as a formality to get through, rather than a real decision point where "not yet" is an acceptable, expected outcome.

## The workflow (copy this)

For every custody principle your team holds, run it through this conversion pass:

```mermaid
flowchart TD
    P["Principle\n(e.g. 'no unmasked prod data outside prod')"] --> Q{"Can a machine\nenforce this?"}
    Q -- yes --> A["Automate it\n(CI check, pipeline gate,\nexpiring credential)"]
    Q -- no --> R{"Can a human check\nit was done?"}
    R -- yes --> C["Make it a checkable artifact\n(review template, ticket field,\nsigned-off checklist)"]
    R -- no --> S["It's not a real principle yet —\nrewrite it until it's checkable"]
    A --> D["It survives turnover\nand scales past personal mentorship"]
    C --> D
```
*Every principle either becomes a pipeline gate or a reviewed artifact — anything that stays purely tacit doesn't survive the person who holds it.*

Concretely, for each of the nine prior principles, ask: automate, or artifact?

| Principle | Automate (pipeline) | Artifact (checklist/review) |
|---|---|---|
| Never destroy the source | Migration tooling refuses `DELETE`/`DROP` on source without a passed verification flag | Verification report attached to the migration ticket |
| Every operation is reversible | Migration runner refuses to execute without a rollback file present in the same PR | Rollback script reviewed alongside the forward script |
| Manage blast radius | Credentials expire on a TTL; role grants are schema/tenant-scoped by default | Pre-flight review records which role, which scope, which expiry |
| Least data / no `SELECT *` on PHI | Lint rule or query-proxy rejects `SELECT *` against tagged sensitive tables | Code review checklist item, checked per PR |
| Secret custody | Gitleaks/TruffleHog in CI blocks merge on detected secrets; secrets manager issues short-lived tokens | Rotation calendar entry with a recorded completion date |
| Non-production data is masked | A non-prod sensitivity scan fails the staging-refresh build if it finds unmasked PII patterns | Documented masking/subsetting justification attached to the refresh job |
| Attributable action | Individual DB accounts only; shared/service logins disabled at the IAM layer | Query log retained and reviewable per person |
| Incident disclosure | — (this one resists automation; it depends on human judgment about risk and timing) | Disclosure trigger list, written before an incident, rehearsed |

Notice the honest asymmetry in the last row: not everything automates. Some principles will only ever be artifacts — a written checklist, a recorded decision, a rehearsed sentence. That's fine. The failure is leaving a principle as neither.

## How you prove you held it

A principle nobody can check is decoration. For this lesson specifically, the artifact is the **pre-flight custody review** — a real, filed checklist walked through before anyone is handed production credentials or runs a migration against real customer data. It should look something like this, and it should end in a **recorded decision**, not just a set of ticked boxes:

```markdown
## Pre-flight custody review — <ticket link>

Requested by: <name>          Reviewed by: <name>          Date: <date>

- [ ] Scope of access requested is the narrowest that accomplishes the task
      (schema/tenant/table, not org-wide)
- [ ] Credential expires automatically (TTL/expiry set to: _____)
- [ ] Rollback script exists and is attached to the ticket
- [ ] Row counts (or equivalent baseline) will be recorded before and after
- [ ] If PHI/PII moves anywhere, destination is masked/subsetted, or an explicit,
      dated justification for using real data is attached
- [ ] No shared login is being used
- [ ] Migration author is not the sole approver (segregation of duties)

Decision: [ ] Approved as-is   [ ] Approved with conditions: _____   [ ] Not yet — blocked on: _____
```

The last line matters most. A pre-flight review where "not yet" is never a real answer isn't a review, it's a rubber stamp. If your team's reviews have a 100% approval rate, that's evidence the review isn't doing anything.

The second artifact this lesson asks for is simpler and lower-stakes but just as real: a **query that proves a claimed control actually fired**, filed alongside the incident or the release. "We rotated the credential" should be checkable — a rotation-log entry with a timestamp — not a claim taken on faith.

## Produce the artifact

Pick one custody principle your team currently holds only as a shared belief — something someone would say out loud in onboarding but that has no pipeline check and no reviewed artifact behind it. Write:

1. **The principle**, stated in one checkable sentence (not "be careful with prod" — something with a pass/fail condition, like "no migration runs without a rollback script committed in the same PR").
2. **Automate or artifact?** — decide which lane it belongs in, honestly. If it resists automation, say why.
3. **The concrete mechanism** — the actual CI rule, pipeline gate, or checklist template, written out well enough that someone could implement or start using it this week. If it's a checklist, use the pre-flight review format above as your starting point and adapt it to your team's actual tools (Postgres vs. Mongo, SQL Server vs. Postgres migrations, a telehealth PHI system vs. a wealth-management ledger).
4. **Who checks it** — name a role, not a person. "The migration reviewer" survives someone quitting; "ask Priya" does not.

That's the artifact this lesson produces: one principle, converted, with a named checker — not a redesign of your whole team's process in one pass.

## Pitfalls

- **Automating the easy 80% and declaring victory.** CI secret scanning is easy to add and genuinely valuable — but it doesn't touch "was the migration author also the approver" or "did someone actually restore the backup to verify it." The hard-to-automate principles are usually the ones that matter most in an incident, and they're exactly the ones teams skip because a pipeline gate feels like "real" progress and a checklist feels like paperwork.
- **Writing the checklist and never revisiting whether people actually fill it out.** A pre-flight review template sitting unused in a wiki page is the same failure mode as the tribal knowledge it was meant to replace — check that it's attached to real tickets, not just that it exists.
- **Teaching juniors the words instead of the reflex.** Saying "count before you delete" in an onboarding doc teaches vocabulary. A junior only actually installs the reflex by watching a senior engineer visibly run the count, actually pause, actually read the ten rows from `LIMIT 10` before touching anything wider — especially when there's a deadline breathing on them and skipping the pause would be faster. Juniors calibrate their sense of "what's actually required here" from what they see seniors do under pressure, not from what the doc says is required.
- **Confusing "we have a policy" with "we have a control."** A policy that says "production dumps must never leave the production boundary" and a CI job that actually fails the build when it finds an unmasked PII pattern in a staging refresh are not the same thing. Only one of them is checkable during a code review at 2am.
- **Holding the line inconsistently.** If a senior engineer insists on the rollback script for a small migration but hand-waves it away during an outage "because this one's urgent," juniors learn that the real rule is "the rule doesn't apply under pressure" — which is precisely backwards, since pressure is when the rule is protecting you most.
- **Treating the credential-request-to-approval time as pure overhead.** Segregation of duties (the migration author isn't the approver) and TTL-scoped credentials cost real minutes. If those minutes get quietly cut whenever a deadline is close, the control was never real — it was a control that only existed when it was convenient, which is another word for decoration.

## Common misconception

> "We're a small team / we all trust each other, so we don't need to formalize this — everyone here already has good instincts."

Good instincts in the people you have today are not a system. They don't transfer to the next hire, they don't survive the founder-engineer moving into management, and they give you no way to demonstrate, to an auditor or a new stakeholder in a regulated-finance engagement, that custody was actually held rather than assumed. Trust between people on a team today is real and valuable — it just isn't the same thing as a checkable control, and regulated environments in particular will ask you to produce the artifact, not the vibe.

> "Automating the easy stuff (secret scanning, CI checks) is basically the same as having a custody culture."

Automation catches the mechanical failures — a committed API key, an unmasked column pattern. It does nothing for the judgment calls: whether the fastest fix under outage pressure is worth the risk to the data, whether this particular pre-flight review should really say "not yet." Those live in the pre-flight review artifact and in what the senior engineers visibly do when it's inconvenient — no pipeline replaces that.

## Holding the line

Here is where the discipline gets tested, and where this lesson stops being about templates and starts being about what you actually do. Two concrete situations, both realistic, both ones you will face:

**The staging refresh that costs two days.** A release is close. Someone proposes refreshing staging from a recent production snapshot, unmasked, "just this once, we'll clean it up after," to unblock testing against realistic data. The masked, subsetted version would take two engineering days to build out properly. The honest move is not a flat refusal — "no" without an alternative reads as obstruction, and it will get overridden by someone with more authority and less patience. The honest move is to **name the concrete safer alternative and its real cost, out loud, in writing**: "Masked refresh is two days. Here's what we can do today instead: subset to the 50 accounts your test plan actually needs, mask just those, ship a smaller but real dataset by end of day — full masked refresh lands day after tomorrow." That's arguable, costed, and credible. It also puts the actual tradeoff on the record, which is the artifact — not a private grumble, a documented alternative with a documented cost, attached to the ticket, that whoever makes the final call is accountable for.

**The outage where the fastest fix is a hand-typed `UPDATE` on production.** Everything in you wants to just run it — the outage is costing money, people are watching, and the properly-reviewed migration path takes twenty more minutes you don't feel like you have. This is exactly the moment [manage blast radius](./L04-manage-blast-radius.md) was built for: run the `COUNT(*)` with your exact predicate first, even now, especially now — it costs seconds, not minutes, and it is the difference between a hand-typed statement that touches the three rows you meant and one that touches three hundred thousand because of a missing `WHERE` clause under stress. State the honest cost of the extra thirty seconds ("running the count first, then the transaction, then reading it back before commit") against the honest cost of skipping it — because the person whose account balance or medical record is in that table did not agree to have it touched by an uninspected statement typed under pressure, and "we were in a hurry" has never once made that acceptable to the person on the other end of the row.

In both cases the discipline is the same: **argue with a concrete safer alternative and an honest cost, never with a bare refusal, and never by silently complying either.** A refusal with no alternative gets overridden and teaches nobody anything. Silent compliance teaches juniors that the rule was theater. The credible middle path — cost it, propose the safer route, put it in writing — is what actually gets followed next time, by you and by whoever was watching.

## Check yourself

<details>
<summary>1. Your team has a wiki page describing five data-custody principles, and everyone agrees with them. Is that a custody culture? Why or why not?</summary>

Not yet. Agreement and a wiki page are the tribal-knowledge stage. It becomes a culture once each principle has either a pipeline mechanism that enforces it or an artifact (checklist, review record) that gets produced and checked for real work, with a named role responsible for checking it — not just a page people nod at during onboarding.
</details>

<details>
<summary>2. A migration ran, an incident happened, and when you go looking for evidence anyone thought about custody beforehand, there's nothing — no rollback file, no pre-flight review, no row counts. What does that tell you, independent of whether the migration itself was risky?</summary>

It tells you the custody discipline had no checkable artifact at all for that operation — which is itself the finding, regardless of how the incident turned out. Even if the migration had gone fine, "we got lucky and left no trace of due diligence" is not a controlled process; it's an uncontrolled one that happened not to fail this time.
</details>

<details>
<summary>3. Why is "the fastest fix is a hand-typed UPDATE on production during an outage" the hardest case for holding the line, rather than the easiest to excuse?</summary>

Because outage pressure is precisely when blast-radius controls (count first, scope the predicate, inspect before commit) matter most — a missing WHERE clause under stress can turn a three-row fix into a few-hundred-thousand-row incident — and it's also precisely when the temptation to skip them, for a plausible-sounding reason, is strongest. The controls exist for this moment specifically, not despite it.
</details>

<details>
<summary>4. A senior engineer skips the rollback-script requirement "just this once" during a deadline crunch, then goes back to enforcing it normally afterward. What message did the juniors on the team actually receive?</summary>

That the rule is optional under pressure — which is the opposite of what was intended, since pressure is exactly when the rule protects the org most. Juniors calibrate on what seniors do when it's inconvenient, not on what the doc says; one visible exception under stress teaches more than a hundred compliant instances under no stress.
</details>

<details>
<summary>5. Why does "argue for a concrete safer alternative with an honest cost" beat both a flat refusal and silent compliance when someone proposes an unmasked staging refresh to save time?</summary>

A flat refusal with no alternative gets overridden by someone with more authority and less patience, and teaches nobody anything about the tradeoff. Silent compliance completes the risky request and teaches juniors the rule was theater. Naming a costed, concrete alternative ("full masked refresh in two days, or a smaller masked subset today") puts the real tradeoff on the record and gives the decision-maker an actual choice — and a paper trail — instead of a binary between "no" and "yes, unsafely."
</details>

<details>
<summary>6. Your team automates secret scanning in CI and expiring credentials, and calls the custody discipline "done." What's still missing?</summary>

The judgment-heavy principles that resist automation: segregation of duties on migration approval, the honest cost-argument for holding the line under deadline or outage pressure, and the pre-flight review's recorded "not yet" decisions. Automation catches mechanical failures; it does not replace the pre-flight review artifact or the visible discipline seniors model under pressure — those still have to be built and checked deliberately.
</details>

## Terms used

See the [dictionary](../dictionary.md) for: custody, blast radius, pre-flight review, TTL/time-bounded credential, segregation of duties, non-production data.

## Going deeper

- [engineering-safely](../../engineering-safely/_index.md) — the broader discipline of building guardrails that don't depend on vigilance, of which custody is one instance.
- [risk-management](../../risk-management/_index.md) — how to weigh the cost of a control (like the two-day masked refresh) against the risk it prevents, formally.
- [engineering-communication](../../engineering-communication/_index.md) — how to write the costed-alternative argument so it lands, rather than reading as obstruction.
- [code-review](../../code-review/_index.md) — where several of these checks (rollback file present, no `SELECT *` on sensitive tables) actually get enforced day to day.
- [design-docs-adrs](../../design-docs-adrs/_index.md) — where a converted principle gets written down durably enough to survive the person who converted it.
- Within this guide: [L09-when-it-goes-wrong.md](./L09-when-it-goes-wrong.md) for what happens when the culture wasn't there and an incident occurs anyway; [L01-custody-is-earned-not-granted.md](./L01-custody-is-earned-not-granted.md) to close the loop back to where this guide started.
