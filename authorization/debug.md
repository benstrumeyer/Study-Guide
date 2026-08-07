# Authorization: Debugging at Staff Level

> How to diagnose authorization failures — the ones that throw no error, pass the demo, and surface as a customer seeing data that isn't theirs. The triage order, the bisection moves, the nightmare bugs, the false trails, and when to stop root-causing and stabilize.

Debugging authorization is unlike debugging almost anything else, because the system under investigation is *working perfectly* by every ordinary signal. No exception, no 500, no slow query, no alarm. The logged-in user sees sensible data; the code reads as complete. The bug is defined entirely by the paths *nobody exercised* — the missing check, the absent filter, the field the client was allowed to set. Your whole job is to make an invisible negative space visible: to prove that a "no" is enforced everywhere it must be, when the only evidence of failure is a "yes" that should have been a "no."

---

## How this layer fails

Authorization failures cluster into a small number of characteristic shapes. Naming them is half the debugging, because each has a signature and a home.

- **The forgotten check.** An endpoint, job, resolver, or admin script that never asks the authorization question at all. It's not a wrong answer — it's the *absence* of the question. Overwhelmingly the newest entry point, added after the pattern was established, by someone who didn't know the check was load-bearing.

- **The missing object-level check (IDOR).** The action-type permission passes (`order:read` is granted) but nothing verifies the caller owns *this* order. The code looks complete because a check *is* present — it's just checking the wrong granularity. See [the IDOR lesson](./lessons/L05-resource-level-idor.md).

- **The missing scope filter (cross-tenant leak).** A query returns rows from another tenant because a `WHERE tenant_id = ?` was omitted. The most catastrophic shape, because one careless query is a breach of *everyone's* isolation at once. See [multi-tenant isolation](./lessons/L08-multi-tenant-isolation.md).

- **The trusted client value.** The server believed a `role`, `tenantId`, or `userId` the client supplied about itself — mass-assignment, or deriving authority from an attacker-controlled field. The check ran; it just consulted a poisoned input. See [privilege escalation](./lessons/L07-privilege-escalation.md).

- **The stale grant.** The decision was correct against the data it had, but the data was old — a token snapshot carrying roles that were revoked an hour ago, or a cache serving a permission that changed. Correct logic, expired truth. See [claims and scopes](./lessons/L04-claims-scopes-tokens.md).

- **The over-broad rule.** A policy condition grants far more than intended — a wildcard, an attribute comparison that's too loose, an `OR` that should have been `AND`. No endpoint looks suspicious; the breadth hides inside a rule that *appears* to be doing real work.

- **The enforcement/design gap.** Policy as written is correct; policy as enforced has a hole — a path that bypasses the PEP, a service acting as a confused deputy on unprivileged input, a TOCTOU window where state changed between check and use.

---

## The triage sequence

The first fifteen minutes have an order, and the order is chosen to *contain the bleeding and preserve the evidence* before you satisfy your curiosity about root cause.

**First: scope the blast radius, not the cause.** Before you understand *why*, establish *how bad*. Is this one user seeing one foreign record, or one query leaking every tenant? Pull the audit/decision log and ask what else this actor — or this code path — touched on the same basis. You look here first because the blast radius, not the elegance of the root cause, decides everything downstream: whether you page people, whether you disclose, whether you roll back now. A leak that's still ongoing outranks understanding it.

**Second: reproduce with the exact identity.** Get the precise token/session that produced the wrong outcome and reproduce the failing request deterministically — raw, out of the UI. You do this second because a bug you can't reproduce on demand you can't confirm you've fixed, and because reproducing with the *real* credential separates "the user did something unusual" from "the system is broken for a normal request." Decode that token: half of "impossible" allows are a stale or wrong claim the token was carrying all along.

**Third: locate the decision — or its absence.** Now, and only now, go to the code path. The critical fork: did an authorization decision *happen* and return the wrong answer, or did no decision happen at all? These are opposite bugs with opposite fixes. A wrong answer means the logic or its inputs are flawed — you debug the rule. No answer means a forgotten check — you debug the *routing*, the entry-point coverage, and you should immediately suspect siblings of the same shape. The decision log is your tell: if the failing request left no authz entry, the check was never reached.

The order is blast-radius → reproduction → localization because reversing it burns you. Dive into the code first and a live leak keeps bleeding while you read. Chase the cause before reproducing and you "fix" something you were never sure was the bug.

---

## Localizing the fault

Authorization bugs live somewhere on a short chain: **identity → grants → decision → enforcement point → data access**. Bisection means cutting that chain in half and asking which side holds the fault.

**Cut at the token.** Decode the credential from the failing request and evaluate: are the identity and grants it carries *correct and current*? If the token itself is wrong or stale, the bug is upstream of your policy entirely — it's an issuance, revocation, or lifetime problem, and no amount of staring at the rule will help. If the token is right, the fault is downstream: decision or enforcement.

**Cut at the decider.** Take the exact inputs (subject, action, resource, context) and run them through the decision logic *in isolation* — a policy eval REPL, or the check function called directly with fixtures. If the decider returns the wrong verdict on honest inputs, the bug is the *rule*. If it returns the *right* verdict in isolation but the real request still went wrong, the bug is between the decider and reality: either the enforcement point never called it, or it fed the decider different (poisoned or stale) inputs than you just tested with.

**Cut at the data layer.** For any "wrong rows came back" symptom, capture the actual query that ran and read its filters. If the scope filter is present and the rows are still wrong, the fault is above the query (wrong tenant context passed in). If the filter is absent, you've localized it precisely — and you should immediately grep for sibling queries against the same table, because a filter forgotten once is usually forgotten in a cluster.

**Cut the entry points.** When you suspect a forgotten check, don't inspect the one endpoint — *enumerate every path to the sensitive operation* (routes, jobs, message handlers, resolvers, scripts) and check them as a set. Bisection here is over the *surface*: the failing path is rarely alone, and enumerating proves the negative that inspecting one path never can.

---

## The hard bugs

**The prod-only leak that won't reproduce in staging.** It works in staging because staging has one tenant, or two accounts owned by the same team, so the cross-tenant path is never exercised. Corner it by *reconstructing the multi-tenant condition explicitly*: two accounts in genuinely different tenants, then replay the exact production request shape against them. If it still won't reproduce, the differentiator is data-shaped — some production record has a relationship (shared, nested, transferred) your test data lacks. Chase the *data relationship*, not the code.

**The TOCTOU race.** The check passed, then state changed before the use — a permission revoked, a resource transferred, a role dropped in the window between "is this allowed?" and "do it." It's a heisenbug: it vanishes under a debugger because stepping through widens or eliminates the window. Corner it not by reproducing the timing but by *reading the code for the gap* — find every place where a decision and its dependent action aren't atomic, and ask what happens if the world changes between them. The fix is usually to re-check at the point of use or make the check-and-act atomic, not to make the window smaller.

**The stale-cache / stale-token grant.** A user was demoted, but a cached permission or an unexpired token still grants the old access. It's intermittent by construction — it works right after a refresh and wrong until the next one — which makes it feel random. Corner it by *correlating the failing decision's timestamp against the grant-change timestamp* in the audit log. If the decision consumed data issued before the change, it's not a logic bug at all; it's your revocation-latency design choice becoming visible, and the fix lives in token lifetime or fresh-lookup policy, not in the check.

**The confused deputy.** A privileged service performs an action on behalf of unprivileged input without re-checking the *original* caller's authority. The service's own credentials are impeccable, so every log looks clean — the privilege was laundered through a trusted intermediary. Corner it by tracing authority *provenance*: for the sensitive action, ask "whose permission justified this?" and follow it back. If the answer is "the service's," not "the original caller's," you've found it. These are brutal precisely because nothing in the logs looks wrong.

**The over-broad rule hiding in plain sight.** Access is too wide, but no endpoint is missing a check and no query is missing a filter — the *rule itself* grants too much. It resists discovery because everything *looks* enforced. Corner it with the deny side: enumerate cases that *should* be refused and test them against the policy. The over-broad condition is exposed the moment a should-be-denied case comes back allowed — which is why boundary-deny tests are worth more than any number of allow tests.

---

## False trails

Authorization has a set of symptoms that reliably send people toward the wrong cause. Knowing them saves hours.

- **"The button is hidden, so the action is protected."** The most seductive false trail in the domain. UI enforcement is a usability feature and proves *nothing* about the server. Never accept a hidden control as evidence of a check; send the raw request.

- **"The IDs are UUIDs, so IDOR is impossible."** Unguessable IDs are obfuscation, not authorization. IDs leak through logs, referrers, shared links, and API responses. A UUID raises the cost of *guessing*; it enforces nothing. The missing ownership check is still a hole.

- **"The role check passes, so authorization is fine."** This is the exact shape of IDOR. A passing action-type permission is precisely what makes the bug invisible — the code looks complete *because* a check succeeded. A green role check is the beginning of the audit, not the end.

- **"It works for me, so it works."** You are probably the owner of your test data, in your own tenant, with your own elevated account. The whole failure class lives in the paths where the caller *isn't* the owner. Testing as yourself exercises the one case that's guaranteed to pass.

- **"It's intermittent, so it's a flaky test / network blip."** Intermittent authorization behavior is far more often a *stale grant* or a *race*, not infrastructure noise. Correlate against grant-change timestamps before you write it off as flake.

- **"The 403 means the check is correct."** A denial proves *a* check fired, not that it's the *right* check or that it's consistent. An over-broad rule can deny your one probe while allowing a hundred cases it shouldn't. A single correct-looking deny is not coverage.

---

## When to stop debugging

There is a moment in an authorization incident where continuing to root-cause is the wrong call, and a staff engineer recognizes it: **when data is actively leaking, you mitigate first and understand later.** The instinct to fully diagnose before acting is correct for most bugs and dangerous here, because every minute of investigation is another minute of exposure. If the blast radius is real and ongoing — foreign data reachable right now — you stabilize before you explain.

Stabilizing means the fastest safe reduction of exposure: disable the leaking endpoint, revoke the sessions or tokens in question, flip the feature flag off, or roll back to the last version known to enforce correctly. Rollback-first is especially right when the failure appeared with a recent deploy — the regression is almost certainly in the diff, and reverting buys you a calm, offline investigation instead of a live one. You are trading a temporary loss of function for an immediate stop to the bleeding, and that trade is almost always correct when the alternative is continued unauthorized access.

But mitigation must not destroy the evidence, and this is where judgment separates staff from senior. Before you roll back or disable, *preserve the forensic trail*: capture the audit/decision logs, the offending query, the exact request and token, and the blast-radius query results — because once you revert, reproducing what happened may become impossible, and you will still owe an answer to "who saw what?" The disciplined sequence is: snapshot the evidence, mitigate to stop exposure, *then* root-cause offline against the snapshot. Never root-cause on the live system while it leaks, and never mitigate in a way that erases how you'll later prove the scope. The deliverable of an authz incident is not just a fix — it's a defensible account of exactly who was affected, and you can only produce that if you preserved it before you stabilized.

---

## See also

- [Tools](./tools.md) — the instrument panel these techniques run on
- [Concepts ladder](./concepts.md) — the models and failure modes, grounded
- [Dictionary](./dictionary.md) — every term, defined
- Sibling guides: [multi-tenancy](../multi-tenancy/_index.md) · [owasp-top-10](../owasp-top-10/_index.md) · [debugging](../debugging/_index.md)
