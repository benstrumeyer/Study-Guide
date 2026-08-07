# Admin Panels & Internal Tools: Tools

> The staff engineer's instrument panel for a privileged window into production — the audit ledger, the impersonation console, the access review, and the override reconciler that let you wield master-key power and still sleep.

An internal tool is a loaded gun pointed at production ([concepts, rung 1](./concepts.md)). The "tools" in this guide are not a build stack — they are the instruments you read and operate to keep that gun pointed away from your own foot: the ledger that tells you what happened, the console that shows you who is inside whose account right now, the report that lists who can do what, and the reconciler that surfaces every quiet exception you've accumulated. A staff engineer's edge here is not knowing these exist. It is having wired them up *before* an incident, and knowing which one to open first when the pager goes off.

Every instrument below answers a question in the same grammar the domain runs on: **actor** (who did it), **subject** (who it was done to), **action**, **when**, and **why** ([L04](./lessons/L04-acting-on-the-customers-behalf.md), [L05](./lessons/L05-the-audit-trail.md)). If a tool can't answer in that grammar, it isn't an internal-tools instrument — it's a debug log wearing a badge.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Audit trail (action log)** | Who changed what, to whom, when, and why? | Any incident, breach scoping, compliance review, "who refunded this?" |
| **Access log (read log)** | Who *looked at* whose data? | PII exposure questions, insider-abuse suspicion, "who viewed this record?" |
| **Impersonation session viewer** | Who is (or was) acting *as* a customer right now / then? | Live abuse checks, "why did the customer's account change on its own?" |
| **Access review / entitlement report** | Who *can* do each thing, and do they still need it? | Quarterly certification, post-departure sweep, blast-radius audit |
| **Override / entitlement reconciler** | What special-casing is active on which accounts, and why? | Drift hunts, "why does account X behave differently?", expiry sweeps |
| **SSO / IdP logs** | Which authenticated human logged in, from where, with what factor? | Account-takeover triage, "was this really them?", session forensics |
| **Admin action metrics & alerts** | Is the *rate or shape* of privileged actions abnormal? | Bulk-abuse detection, break-glass firing, "10k refunds in 2 minutes" |
| **Break-glass / JIT elevation console** | Who is holding emergency god-mode, granted by whom, expiring when? | Live incidents, elevation audits, "who has standing power they shouldn't?" |

## Core tools, deeply

### The audit trail (action log)

**What it is.** The append-only, tamper-evident ledger of every privileged *mutation* — refunds, resets, cancellations, overrides, impersonated actions ([L05](./lessons/L05-the-audit-trail.md)). Each entry names the actor, the subject, the action, the target resource, a timestamp, the outcome, and the reason captured at the point of action.

**How a staff engineer actually uses it.** Not as a log to `tail` — as a *reconstruction engine*. In the tutorial you look up "did this refund happen." In practice you pivot: given one suspicious entry, you query *all* actions by that actor across a window to see the pattern, then *all* actions against that subject to see who else touched the account. You read it as a story with two axes — the actor's timeline and the subject's timeline — and the truth of an incident lives where they cross. You also read the reason field as signal: a cluster of high-value refunds all justified "per manager" from an agent who normally writes detailed reasons is a behavioral tell long before any single entry looks illegal.

**Power move.** Reconstruct the *before/after* even when the ledger only stored the action. Because privileged actions route through the domain, not raw SQL ([L04](./lessons/L04-acting-on-the-customers-behalf.md)), you can replay the actor's action sequence against a known-good snapshot to derive intended state, then diff it against actual production state. Where they disagree is either a bug in the tool or a mutation that *bypassed* the front door — and the second is the more important finding.

**Blind spot.** The audit trail cannot tell you about the read that leaked. It records changes; a staff member who browsed 4,000 customer records and exfiltrated them by hand *changed nothing*, so the action log is silent. That is the access log's job, and the two are constantly confused. The audit trail also cannot vouch for anything that skipped it: a raw database `UPDATE` leaves no entry, so an empty ledger is not proof of innocence — it may be proof the attacker went around it.

### The access log (read log)

**What it is.** The record of who *viewed* what — the sensitive-read counterpart to the action log ([L03](./lessons/L03-reading-production-safely.md)). Every PII read, every "reveal full SSN," every scoped search that returned a customer's record.

**How a staff engineer actually uses it.** As the exposure map after a suspected insider incident. When someone asks "what did the compromised account see," the action log answers what they broke; only the read log answers what they *learned*. You use it to scope disclosure obligations — which customers' data was actually viewed determines who you must notify. And you watch its *volume*: a support agent whose read count is 50x the team median is either drowning or fishing, and either way you want to know.

**Power move.** Wire the "reveal" of masked fields as a distinct, first-class access event with its own reason ([L03](./lessons/L03-reading-production-safely.md)), then alert on reveals that aren't attached to an open support case. Masking-by-default turns every un-mask into a deliberate, rare, explainable act — which means the *un-masks with no matching ticket* are a short, high-signal list instead of noise buried in a firehose of ordinary page views.

**Blind spot.** The access log cannot distinguish looking-because-you-had-to from looking-because-you-were-curious. Both render as a lawful read by an authorized agent. It gives you the *what was seen*; the *why it was seen* only exists if you forced a reason at read time, and even then the reason is self-reported. It also can't see reads that never hit your instrumented path — a bought admin platform querying the DB directly (see build-vs-buy) may read PII your own read log never witnesses.

### The impersonation session viewer

**What it is.** The console that shows impersonation sessions — who is acting as whom, view-only or act-as, when it started, when it auto-expires, and every action taken inside the session attributed as "Alice acting as Bob" ([L07](./lessons/L07-safe-impersonation.md)).

**How a staff engineer actually uses it.** Live, during "the customer swears they didn't do this." The first question is not "was there a bug" — it's "was someone *in* their account." You open the viewer filtered to that subject and read the impersonation timeline against the customer's complaint. Half the time the "ghost in the machine" is a support agent who entered act-as, made a well-meaning change, and forgot to mention it. You also use it as the enforcement surface for the invariant that matters most: the real actor is *always* recoverable. If any session shows subject-as-subject with no staff actor behind it, your impersonation is broken and you have a back door, not a feature.

**Power move.** Join impersonation sessions against the action log so that every mutation inside a session inherits both identities, then alert on act-as sessions that touch money or credentials. View-only impersonation reproduces bugs safely; the moment a session escalates to act-as against a billing or auth surface, you want a human-visible flag, because that specific combination — someone else's session, taking a costly action — is the exact shape of the worst insider abuse.

**Blind spot.** The viewer shows sessions that went through your impersonation system. It is blind to the shortcut that skips it — a raw "become this user" that swaps the session cookie and forgets the real actor leaves *nothing* here, because the whole point of that shortcut is that it doesn't create a tracked session. So a clean impersonation viewer is only as trustworthy as your confidence that no other path into a customer's session exists.

### The access review / entitlement report

**What it is.** The point-in-time answer to "who can do what" — every person, the roles they hold, and the capabilities those roles grant ([L06](./lessons/L06-least-privilege-for-staff.md)). The instrument of least privilege made legible.

**How a staff engineer actually uses it.** As a *diff over time*, not a snapshot. The single report is a compliance checkbox; the value is comparing this quarter's grants to last quarter's and to the org chart. You hunt for three shapes: the leaver who still has access, the role-drifted veteran who accumulated permissions across three team changes and can now do everything, and the standing sensitive grant that should have been just-in-time. You run it against the HR feed of departures — anyone with active access and a termination date is an emergency, not a review item.

**Power move.** Invert the report: instead of "what can this person do," generate "who can do *this*" for your most dangerous capabilities — act-as impersonation, large refunds, account deletion, override-any-limit. The list of humans who can invoke each catastrophic action should be short enough to read aloud, and printing it is often the fastest way to discover it isn't.

**Blind spot.** It shows the grant, not the use. Someone may hold a powerful role they've never exercised (dormant risk) or exercise a modest role constantly against sensitive subjects (active risk the report rates as low). Entitlement is capability, not behavior — pair it with the audit trail to see which grants are actually load-bearing, and which are just blast radius sitting idle waiting to be phished.

### The override / entitlement reconciler

**What it is.** The living list of every active per-account override — beta flags flipped on, raised rate limits, extended trials, out-of-band entitlements, waived restrictions — each with its reason, who set it, and its expiry ([L08](./lessons/L08-feature-and-entitlement-overrides.md)).

**How a staff engineer actually uses it.** As the debt ledger for the system's quiet divergence from its own defaults. You reconcile: walk every active override and ask "is this still intended." The three-year "temporary" unlimited plan, the beta flag surviving the beta, the incident-day limit bump never lowered — these surface here or they surface nowhere. You also read it when a customer's behavior confuses you: before you debug why account X ignores a limit account Y respects, you check whether someone *told* it to, because a forgotten override is not a bug and no amount of code reading will find it.

**Power move.** Make every override carry an expiry by construction, so the default outcome of forgetting is *reversion*, not *permanence*. Then the reconciler's job shrinks to reviewing the deliberate exceptions to that rule — the genuinely-permanent grants someone consciously marked as such — instead of archaeology across years of accreted special-casing nobody remembers making.

**Blind spot.** The reconciler only sees overrides that went through the override *layer*. The hazard it can't catch is the exception hardcoded into data or branched into code — the `if customer_id == 4471` buried in a pricing path. Those are drift too, but they're invisible to any tool that lists the override table, which is exactly why overrides must be a deliberate reversible layer and never a hand-edited row.

### SSO / IdP logs and admin action metrics

**What they are.** Two supporting instruments. The identity provider's logs answer "was this authentication really this human" — source, time, second factor, anomalous location ([L02](./lessons/L02-every-actor-has-a-name.md)). Admin action metrics answer "is the *rate and shape* of privileged activity normal" — refund volume, impersonation frequency, bulk-action size.

**How a staff engineer actually uses them.** The IdP log is where account-takeover triage starts: before you trust any audit entry, you confirm the actor's login itself wasn't the breach. The metrics are your early-warning line — a graph of admin actions per minute catches the compromised account issuing 10,000 refunds long before anyone reads the ledger entry by entry. The power move is threshold alerting on the *aggregate* (bulk-action rate caps that page a human), because insider and external abuse both show up as an abnormal *volume* of individually-legal actions, and volume is visible in aggregate before any single action looks wrong.

**Blind spot.** Metrics smooth away the single catastrophic action — one carefully-crafted "delete this enterprise customer" doesn't move a rate graph. And the IdP log proves *authentication*, not *intent*: a legitimately-logged-in, correctly-2FA'd employee acting maliciously looks perfect here. These instruments catch anomalous *scale*; they are blind to the precise, authorized, single act of betrayal.

## Choosing under pressure

**"A customer says their account changed and they didn't do it."** Impersonation session viewer *first* — was someone acting as them. Then the action log filtered to that subject — what changed and who did it. Only if both are clean do you treat it as an application bug and hand off to [debugging](../debugging/_index.md). Checking impersonation first saves you from debugging a "bug" that was a support agent inside the account.

**"We think an employee account is compromised or going rogue."** Admin action metrics *first* to see the blast radius and whether it's still ongoing (mitigate before you investigate — see setup below). Then the access log to scope what was *seen*, the action log to scope what was *broken*, and the IdP log to confirm whether the login itself was the breach. Reads before writes here, because exfiltration leaves no mutation and the access log is the only witness.

**"Why does this one account behave differently from every other?"** Override reconciler *first*, filtered to that account — someone probably told it to. Only after you've ruled out an active override do you go code-reading, because chasing an entitlement mystery through the codebase when the answer is a forgotten override in a table is the single most common wasted afternoon in this domain.

**"Compliance/audit wants proof our access is controlled."** Access review / entitlement report *first* for "who can do what," cross-checked against departures, then the audit trail as evidence that the powerful grants are actually used lawfully. The report is the claim; the ledger is the proof.

## Setup that pays rent

The incident is not the time to add logging. Every instrument above is only as good as what you wired up while things were calm — and the failure mode is discovering mid-breach that the one axis you need was never recorded.

- **Make the audit trail append-only and out of the staff's reach *before* you trust it.** A ledger the engineers being audited can edit proves nothing ([L05](./lessons/L05-the-audit-trail.md)). Separate store, restricted write path, ideally cryptographic chaining. Retrofitting tamper-evidence after an insider incident is retrofitting a lock after the burglary.
- **Instrument reads, not just writes.** The access log is the one everyone skips because reads feel harmless, and it's the one you'll desperately want when scoping a data-exposure incident. Log sensitive reads and every un-mask, with a reason, from day one ([L03](./lessons/L03-reading-production-safely.md)).
- **Carry actor *and* subject through every request.** Impersonation, on-behalf-of actions, and audit all depend on both identities being present at the point of action ([L04](./lessons/L04-acting-on-the-customers-behalf.md), [L07](./lessons/L07-safe-impersonation.md)). If your request context only has the actor, you'll be reverse-engineering the subject from URLs at 2am. Thread both through as a first-class part of the call, so every log line gets them for free.
- **Give overrides an expiry field before you have a drift problem.** Adding expiry after three years of accumulated overrides means auditing every one by hand. Adding it up front means forgetting *reverts* instead of *persists* ([L08](./lessons/L08-feature-and-entitlement-overrides.md)).
- **Stand up rate caps and aggregate alerts on privileged actions early.** The bulk-abuse alert that catches a compromised admin is worthless if you build it *after* the compromised admin. Cap bulk actions and page on abnormal volume as part of shipping the capability, not as a follow-up ([L10](./lessons/L10-governing-god-mode.md)).
- **Wire break-glass and just-in-time elevation so power is requested, loud, and expiring — never standing.** The emergency-access path must exist and be *rehearsed* before the emergency, or people will improvise standing god-mode under pressure and never take it back ([L10](./lessons/L10-governing-god-mode.md)).
- **If you bought your admin platform, verify it inherits these instruments — don't assume it does.** A low-code tool that queries production directly may bypass your access log, your action log, and your actor/subject grammar entirely ([L09](./lessons/L09-build-vs-buy.md)). Confirm it logs who-did-what through *your* controls before it holds a production credential, not after.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show you something is wrong
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these instruments serve
- [Permissions in Practice](../permissions-in-practice/_index.md) — the RBAC and least-privilege machinery behind the access review
- [Data Privacy & PII Lifecycle](../data-privacy-pii-lifecycle/_index.md) — what the access log is protecting and why reads are exposure
- [Incident Response](../incident-response/_index.md) — how the audit trail and metrics feed breach scoping and mitigation
