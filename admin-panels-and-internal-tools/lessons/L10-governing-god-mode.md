# Governing God-Mode
> The internal surface is one threat model, not nine separate features — size it so no single click and no single person can take everything.

**Tier:** 10/10 - Governing God-Mode | **Lesson handle:** `governing-god-mode`

## Intuition

Every lesson before this one made one corner of the admin panel safer. Identity is real (Lesson 2). Reads are masked and scoped (Lesson 3). Writes are attributed and idempotent (Lesson 4). Everything is logged (Lesson 5). Roles are scoped to jobs (Lesson 6). Impersonation is time-boxed (Lesson 7). Overrides expire and reconcile (Lesson 8). The vendor you bought is wired into your controls (Lesson 9).

Now step back and look at the whole panel at once, the way an attacker or an auditor would. A support engineer with the right combination of individually-reasonable permissions can read a customer's data, impersonate them, issue a refund, and grant themselves a permanent entitlement override — alone, in one sitting, with no one else in the loop. Each capability passed its own review. The composition didn't get reviewed at all, because no single lesson owns "what can one person do end to end."

That composition is the real risk surface. Individually-safe controls compose into unsafe power the same way individually-safe chemicals compose into an explosion — the danger lives in the combination, not the ingredients. Governing god-mode means treating the admin panel as one system with one blast radius, not a folder of independently-approved features, and deliberately breaking up any path that lets one actor, one credential, or one click reach too far.

## What's actually happening

Four mechanisms do the actual work of shrinking the blast radius. They're not alternatives — a mature internal tool runs all four together, layered.

**Separation of duties** means the steps of a sensitive operation are structurally split across people so no individual holds the whole capability. Not "please have someone review this" — the system itself refuses to let one identity both propose and approve. The classic split: the person who *requests* a large refund, entitlement grant, or data export is never the person whose approval *executes* it. This is the same principle as check-signing requiring two signatures, or nuclear launch requiring two keys turned simultaneously by different officers. It doesn't stop a determined insider from ever causing harm — it stops one compromised or careless account from causing harm alone, and it stops the "I was rushed and skipped the checklist" failure mode, because the checklist is enforced by a second human, not by the first human's discipline.

**Break-glass access** is a deliberately loud, deliberately logged emergency override for when the normal approval path is itself the obstacle — the approver is asleep, the outage is active, someone needs elevated access *right now*. The design goal is not to prevent break-glass use; it's to make every use maximally visible and self-terminating. Good break-glass: requires a reason typed in before access is granted, pages a second person the moment it's invoked, expires automatically in a short window, and generates a mandatory post-incident review. Bad break-glass: a permanent "just in case" admin account that nobody watches, which is not break-glass at all — it's an undocumented standing god-mode credential wearing a break-glass costume.

**Just-in-time (JIT) elevation** replaces standing high privilege with privilege that's requested, granted, used, and automatically revoked, scoped to a task and a time window. Instead of a senior support lead permanently holding "can modify billing on any account," they request billing-modify for a specific ticket, get it for the length of that ticket (or a fixed window), and lose it automatically afterward — no one has to remember to revoke it. This is Lesson 6's least-privilege applied in time, not just in scope: the *default* state of every identity is minimal, and elevation is the exception that gets logged, not the baseline that gets forgotten.

**Blast-radius limits** are the hard ceilings that hold even if every other control fails — rate limits on bulk operations, dollar caps on refunds issued without a second approver, a maximum number of accounts one action can touch, mandatory delays on destructive operations. These are the seatbelt-and-airbag layer: they assume the first three controls will occasionally be bypassed, misconfigured, or defeated by a compromised credential, and they cap the damage anyway. A single stolen support-agent session should never be able to export the entire customer table or refund every account in one call, regardless of what that agent's role nominally permits — the ceiling exists independently of the role.

The thing tying all four together is that they're aimed at *composition*, not individual actions. A role review (Lesson 6) asks "does this person need this permission." Governing god-mode asks "what is the worst thing this person, or this compromised credential, or this single mistaken click, can do *right now, combining everything they currently hold* — and is that number small enough to live with."

```mermaid
flowchart TD
    A[Staff member requests sensitive action] --> B{Within standing\nrole scope?}
    B -- yes, low-risk --> C[Execute, audit-logged]
    B -- yes, high-risk --> D{Second approver\nrequired?}
    D -- approved by different identity --> C
    D -- no second approver available --> E[Blocked]
    B -- no, needs elevation --> F{JIT elevation\nrequest}
    F -- granted, time-boxed --> D
    F -- emergency, no time to wait --> G[Break-glass:\nreason logged,\nsecond party paged,\nauto-expires]
    G --> H[Mandatory post-incident review]
    C --> I{Blast-radius cap\nexceeded?}
    I -- yes --> E
    I -- no --> J[Action completes]
```
**No single path from "staff member" to "action completes" skips both a scope check and a ceiling check.**

## The workflow (copy this)

This is how to audit an *existing* admin panel's god-mode risk, or design guardrails into a new one. It's a composition review, not a per-feature review — you already did those in Lessons 2-9.

1. **Enumerate the "one identity, one sitting" paths.** For every sensitive category (money movement, data export, entitlement grants, account deletion, impersonation), ask: which roles today hold every step of that action alone? List them by name, not by role label — "Priya, Jae, and the on-call rotation" — because that's who actually holds the risk.
2. **Rank by blast radius, not by frequency.** A rarely-used "delete all data for an account" action outranks a frequently-used "view customer email" action, even though the second happens ten thousand times more often. Blast radius is (number of records reachable) × (reversibility) × (visibility if abused). Irreversible + hard to notice + wide reach goes first.
3. **Split the top-ranked paths with separation of duties.** For each one, decide: does this need a second approver, and if so, does the approver need to be a *different person* (not just a different click by the same person) and ideally a different role with a different incentive (a finance lead approving a refund a support agent requested, not another support agent).
4. **Convert standing high-privilege roles to JIT where the usage pattern allows it.** If a permission is used by most holders less than, say, a few times a month, it's a JIT candidate — the cost of requesting it each time is low relative to the risk of it sitting active and unused (and un-monitored) the rest of the time.
5. **Design break-glass for the paths that can't tolerate JIT's latency.** Anything where a delay causes real harm (locked-out customer during an outage, active fraud in progress) needs a break-glass lane — loud, time-boxed, automatically reviewed — instead of either "no emergency path" (staff route around your controls with a shared password) or "standing access" (defeats the point).
6. **Set hard ceilings independent of role.** For each sensitive category, pick a number that would make any single incident survivable even if steps 3-5 all failed: max refund dollars per hour without a second signer, max records per export, max accounts touched per bulk action, mandatory cool-down on destructive bulk operations.
7. **Review the whole map quarterly, not per-feature at ship time.** New features get added to a mature panel constantly, each individually reviewed and individually fine. The composition drifts anyway. Put "re-walk the god-mode map" on a calendar, not on a PR checklist — because it's precisely the thing no single PR is positioned to catch.

## Produce the artifact

Build a **god-mode map** for your own admin panel (real or the one from this guide's running example). One page. For each of the 4-6 most sensitive action categories, a table row with:

| Action category | Who can do it alone today | Blast radius (reach × reversibility × visibility) | Control applied | Residual risk if control fails |
|---|---|---|---|---|
| Issue refund | Any support agent, any amount | High $ reach, irreversible once paid out, low visibility if under a customer's own threshold | Second-approver required over $X; JIT elevation for agents who rarely refund | Ceiling: max $Y/hour without second signer |
| Impersonate customer | Support lead role | Medium reach (one account), reversible (session ends), high visibility (banner + log) | Time-boxed session, banner-visible, logged (Lesson 7) | Ceiling: max N impersonation sessions/agent/day |
| Export customer data | Data/analytics role | Very high reach (bulk), irreversible (data leaves system), low visibility if exfiltrated slowly | JIT elevation per export request, reason required | Ceiling: max records/export, rate-limited per identity |
| Grant entitlement override | Support lead | Medium reach, reversible but often forgotten (Lesson 8) | Expiry mandatory, reconciliation job, audit | Ceiling: max concurrent overrides/account |
| Delete account/data | Admin/ops | Maximum reach, irreversible, low visibility if done off-hours | Second-approver required, no exceptions | Ceiling: none acceptable — always dual-control |

Then write two or three sentences naming the single scariest "one identity, one sitting" path you found and what closes it. That sentence is the actual deliverable — the table is just how you got there.

## Pitfalls

- **Reviewing features instead of compositions.** Each PR that adds a permission passes review. Nobody ever asks what one person's *total* current permission set adds up to. Schedule the composition review separately from feature review — it will never happen as a side effect of feature review.
- **Break-glass that never gets exercised or reviewed.** If break-glass access has been granted twenty times this year and reviewed zero times, it's a standing backdoor with extra steps. The post-incident review is not optional paperwork; it's the control.
- **JIT elevation with no expiry enforcement.** "Just-in-time" that silently becomes "just-in-time, and then forever" because the revocation job is flaky is worse than standing access, because it *looks* governed while functioning exactly like ungoverned access — false confidence is its own risk.
- **Separation of duties satisfied by a rubber stamp.** If the "second approver" is the requester's manager who approves 100% of requests in under ten seconds without reading them, the control exists on paper and not in practice. Duty separation only works if the second party has a real reason and real ability to say no.
- **Ceilings set so high they never bind.** A blast-radius cap sized to "whatever the busiest legitimate day looks like, plus 10x margin for safety" isn't a cap — verify it would actually have stopped your worst historical incident, or the near-miss you know about informally.
- **Treating this as a one-time project.** God-mode governance is a map that goes stale the moment a new feature ships. Without a recurring re-walk, this lesson's artifact becomes a document nobody trusts within two quarters.

> **Common misconception:** "We have RBAC and an audit log, so we're covered." Least privilege (Lesson 6) and the audit trail (Lesson 5) are necessary but answer different questions. RBAC asks "should this person have this permission." The audit log asks "what happened, after the fact." Neither one asks "what is the worst thing this person can do *right now*, combining every permission they currently hold, before anything goes wrong." That question needs a deliberate composition review — it doesn't fall out of good per-permission hygiene or good logging, no matter how thorough either one is.

## Terms used

- **Separation of duties** — structurally requiring two different identities to complete a sensitive action, so no single account can both propose and execute it.
- **Break-glass access** — a deliberately visible, time-boxed emergency override for when the normal approval path is itself unavailable or too slow; paired with mandatory post-use review.
- **Just-in-time (JIT) elevation** — privilege granted on request for a scoped task and time window, then automatically revoked, rather than held standing.
- **Blast radius** — the scope of harm one action, one credential, or one person can cause, measured as reach × reversibility × visibility.
- **Composition risk** — danger that emerges from combining individually-approved capabilities, invisible to any review that only looks at one capability at a time.
- **God-mode map** — an inventory of the most sensitive action categories in an internal tool, who can perform each alone, and what control caps the damage if that access is misused or compromised.

## Going deeper

- Look into how regulated industries (banking, healthcare) formalize separation of duties — the "maker-checker" pattern in financial systems is the same idea this lesson describes, just older and more codified.
- Read about the principle of "no lone zone" from nuclear command-and-control — an extreme version of separation of duties where the stakes make the two-person rule non-negotiable, useful for calibrating how seriously to take it at lower stakes.
- Study a postmortem (yours or a public one) for an internal-tool incident and re-run this lesson's workflow against it retroactively: which of the four mechanisms, if it had existed, would have capped the damage?

## Check yourself

<details><summary>Q1. Why isn't a role review (Lesson 6) sufficient to catch god-mode risk?</summary>

Role review asks whether each individual permission is justified for a given job. God-mode risk lives in the *combination* of permissions one identity holds simultaneously — a person can pass every individual permission check and still be able to single-handedly cause maximum damage. Only a composition review, done separately from per-permission review, catches that.

</details>

<details><summary>Q2. What's the difference between break-glass access and just-in-time elevation?</summary>

JIT elevation is the normal path for planned, scoped, time-boxed privilege — requested ahead of the task, granted for its duration, auto-revoked after. Break-glass is the emergency path for when the normal approval process itself is unavailable or too slow (approver unreachable, active incident) — it trades a stricter approval step for louder logging, a mandatory page to a second party, and mandatory post-use review.

</details>

<details><summary>Q3. Why must break-glass access always trigger a post-incident review, not just a log entry?</summary>

A log entry records that break-glass was used but doesn't force anyone to ask whether it *should* have been used, whether it was used appropriately, or whether the normal path should be fixed so break-glass isn't needed next time. Without a mandatory review, break-glass silently becomes a permanent, unmonitored backdoor — the log makes it feel governed while nothing about its usage is actually being checked.

</details>

<details><summary>Q4. Give an example of a hard blast-radius ceiling that would still protect you even if separation of duties failed.</summary>

A dollar cap on refunds issued per hour without a second signer, or a maximum number of records any single export action can pull, or a maximum number of accounts one bulk action can touch. These caps hold regardless of who approved what — they're the last line, sized to make even a fully-compromised credential's damage survivable.

</details>

<details><summary>Q5. Why does a god-mode map need to be re-walked quarterly instead of reviewed once at launch?</summary>

New features and new roles get added continuously, each individually reviewed and each individually fine. But the *composition* of what any one identity can now do drifts with every addition, and no single feature review is positioned to notice that drift. Only a recurring, dedicated composition review catches it before it becomes a live risk.

</details>

## TL;DR

- The internal surface is one threat model, not nine independently-reviewed features — the real risk lives in what one identity can do by *combining* capabilities, not in any single capability.
- **Separation of duties**: split sensitive actions across two different identities so no one account can propose and execute alone.
- **Break-glass**: a loud, time-boxed, auto-expiring emergency override, always paired with mandatory post-use review — otherwise it's just an unmonitored backdoor.
- **JIT elevation**: privilege requested per-task and auto-revoked, replacing standing high-privilege roles wherever usage patterns allow it.
- **Blast-radius ceilings**: hard caps (dollars, records, accounts) that hold even if every other control fails — the seatbelt behind the seatbelt.
- Build a god-mode map: for each sensitive category, who can do it alone, what's the blast radius, what control applies, what's the ceiling if that control fails.
- Review the map on a recurring schedule, separate from per-feature review — composition risk doesn't show up in any single PR.
- RBAC and audit logs are necessary but don't answer "what's the worst thing this person can do right now" — only a deliberate composition review does.
