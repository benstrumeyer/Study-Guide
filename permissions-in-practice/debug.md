# Permissions in Practice: Debugging at Staff Level

> Diagnosing the authorization seam when it's already broken — where a leak really lives, how to halve the search space, and when to stop root-causing and stabilize.

Authorization bugs are cruel in a specific way: **the happy path always passes.** The logged-in user sees their own data, the demo works, the code reads as complete — and every real bug lives in a path nobody exercised. So debugging this layer is not like debugging a feature, where you reproduce the failure and follow the stack. Here the failure is often *silent success*: a request that should have been refused and quietly wasn't. This playbook is about finding that silent success fast, cornering the classic nightmares, and knowing when to close the hole before you understand it.

Grounding in [the route up](./concepts.md): the *seam*, *deny by default*, *fail closed vs. fail open*, the one `can()`, query-layer scoping, IDOR/BOLA and BFLA, *policy drift*, the *authorization matrix*, and the *403-vs-404* decision.

---

## How this layer fails

The seam has a characteristic taxonomy. Learn to name the failure and you've half-located it:

- **The missing check (silent open).** An endpoint — usually one added later — never asks `can()` at all. There's no wrong verdict to find because there's no verdict. This is the most common and most dangerous class, because it produces a *successful response* that looks identical to a legitimate one. Deny-by-default (rung 2) exists precisely to make this fail closed instead.
- **Object-level leak (IDOR / BOLA).** The check exists and passes, but it's the *wrong* check: an action-type role check where an ownership check was needed. The role gate says "yes, you're an editor," and the unscoped fetch hands back a stranger's row. Consistently the #1 real-world authorization bug.
- **Function-level gap (BFLA).** The mirror image: the object check is fine but a privileged *action* (an admin route, a bulk operation) is exposed with no action-level gate.
- **Policy drift.** The enforcement path and the capability path disagree — the button promises what the endpoint refuses, or hides what the endpoint allows — because someone forked the policy logic "for convenience."
- **Fail-open guard.** The check runs but collapses under stress: it *allows* when the permission lookup returns nothing, throws, or times out. One flaky dependency and everyone is an admin.
- **Trusted-client-input breach.** The server derives a scope from something the client sent about *itself* — a `tenantId` in the body, an `ownerId` in the payload, a role claim the client can set — turning a one-line request into cross-tenant access.
- **Mass-assignment escalation.** A write endpoint blindly binds request fields to the model, and the client slips in `role: "admin"` or `orgId: <someone else's>`. The authorization was fine; the *input* rewrote the subject.
- **Stale-decision leak.** A permission was correct when cached and wrong when used — a revoked grant still live in a cached capability map or a viewer-blind cache.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out a whole class, cheapest and most-decisive first.

1. **Confirm the direction of the failure.** Is the server doing something it shouldn't (a leak — urgent, possibly a live breach), or refusing something it should allow (an over-restriction — annoying, not bleeding)? This forks everything. A leak means you may skip straight to mitigation (see the last section) before you finish diagnosing. An over-restriction you can debug calmly. Never confuse the two — treating a live leak as a "bug to investigate" costs you the window where you should have been closing it.

2. **Attack it raw, as the wrong user.** Reproduce outside the UI with a raw HTTP client and the *wrong* subject's token — because the UI lies about what's reachable. If `DELETE /things/42` with a peer's token succeeds, you now know it's a server-side wall failure, not a frontend rendering quirk, and you've cut the entire client layer out of the search. This single move separates "the button is theater" from "the button is right but ugly."

3. **Ask whether the check ran at all.** Look at the decision log (or add a breakpoint in `can()`) and check whether this request produced *any* verdict. No verdict means the missing-check class — an un-wired endpoint — and you're done localizing; the fix is wiring the guard. A verdict that came back *allow* means the check ran and was wrong, which is a different hunt.

4. **If the check ran, inspect its inputs, not just its output.** The verdict is usually right *for the inputs it got* — the bug is the inputs. Was the resource the *loaded row* or an ID off the URL? Was the org the *session's* org or one the client supplied? Was the subject the trusted token identity or a client-asserted claim? Most "the policy is wrong" bugs are really "the policy was fed a lie."

5. **Only then read the policy itself.** By now you've ruled out missing checks, client-layer noise, and bad inputs, so if you're still here the predicate in `can()` genuinely has the logic wrong — a scope ANDed where it should be ORed, a missing state condition. This is the *last* place to look because it's the least often the actual fault, despite being where instinct sends you first.

---

## Localizing the fault — cutting the search space

The seam has three consumers — query, enforcement, capability — and the fastest bisections cut along their boundaries.

- **Bisect by layer with one raw request.** A single raw call as the wrong user splits the entire problem: does the *server* leak (query/enforcement bug — keep going server-side) or does only the *UI* show the wrong thing while the server correctly 403s (a capability/rendering bug — the wall is fine, the hint is wrong)? Two minutes eliminates half the stack.
- **Bisect the decision by scope.** A real verdict is `role ∧ org ∧ resource ∧ state` (rung 6). When a leak gets through, evaluate each term independently for the offending request: which one returned true that should have been false? Ownership passing for a non-owner points at the query scope; org passing across tenants points at a client-supplied tenant ID; role passing for an action it shouldn't points at the policy. You don't debug "the decision" — you debug the one false term.
- **Bisect by call path for the missing check.** If the leak is a missing guard, don't read every route. Run the route inventory: the endpoints *without* a policy binding are your suspect set, usually a handful. The bug is almost always the newest or the most-copied handler.
- **Bisect drift by action identifier.** When the button and endpoint disagree, line up the action string each side uses. Drift almost always lives where the identifiers diverged (`invoice:approve` on the server, a hand-rolled `canApprove` on the client) or where one side forked `can()`. Same identifier + same function = no drift, mechanically.
- **Bisect stale decisions by cache boundary.** If a revoked permission still works, the fault is between the grant store and the point of use. Bypass the cache and re-test: if the leak vanishes, it's staleness, and the question becomes invalidation, not policy.

---

## The hard bugs

The classics that eat days. Each has a signature and a way a staff engineer corners it.

- **The IDOR that looks correct.** The nightmare property is that it *reads as finished* — authenticate, check role, fetch by ID, return — and the demo works because the developer only ever views their own data. Corner it by ignoring the code's appearance and running the empirical test: seed two users in two orgs, request user B's object as user A by ID. If it returns anything but 404/403, the role check lied and ownership was never enforced. Then fix it *structurally* at the query (scope the fetch) rather than bolting on a post-fetch `if`, because the `if` you add today is the one someone drops tomorrow.
- **Drift that only appears after a policy change.** Everything's consistent, someone tightens enforcement to add a condition, and the capability path — hand-forked for one screen months ago — doesn't move with it. Now the button says yes and the endpoint says no, but *only* for the newly-conditioned case, so it passes every old test. Corner it with the consistency test over generated fixtures; if you don't have one, this bug is a recurring tax until you write it.
- **The fail-open guard under load.** Invisible until the permission store is slow or flaky, then it flips *open* — denies become allows precisely when the system is degraded and least observed. It's a heisenbug: it vanishes when you retest calmly because the dependency is healthy again. Corner it by fault injection, not by staring: make the permission lookup throw or time out in a test and assert the verdict is *deny*. If it isn't, you've found a guard that fails open, and the fix is to deny on absence/error/ambiguity everywhere.
- **The stale capability / viewer-blind cache.** A grant is revoked but a cached `/me/capabilities` or an object cache keyed only by ID (not by viewer) keeps serving the old answer, so a de-authorized user still acts — or worse, one user is served another's cached, permission-bearing view. Prod-only, because caches are cold in dev. Corner it by keying every permission-sensitive cache on the *viewer* as well as the object, and by treating grant/revoke as cache-invalidation events, not just DB writes.
- **Mass-assignment privilege escalation.** The endpoint binds request JSON straight to the model; a crafted `role: "admin"` or foreign `orgId` rewrites the subject or moves the object across a tenant boundary. The authorization logic is spotless — the *input handling* defeated it. Corner it by allow-listing writable fields per role and asserting, in a test, that a request carrying a privileged field it shouldn't own is rejected or ignored, never silently persisted.

---

## False trails

Symptoms that reliably send people at the wrong cause. Recognizing them saves the day you'd have lost.

- **"It works in the UI, so it's secure."** The single most expensive false trail in the domain. The UI hiding a button proves nothing about the endpoint; an attacker never touches your interface. Always confirm at the wall with a raw request before believing any UI-based evidence.
- **"The IDs are unguessable UUIDs, so IDOR is impossible."** Unguessability raises the guessing cost and enforces nothing — IDs leak through logs, referrers, shared links, and the client itself. A leaked-but-random ID is just as reachable as a sequential one. "Hard to guess" is never "authorized."
- **"The role check passes, so authorization is done."** The role check answers *action-type*, never *this object*. A passing role gate is exactly the disguise IDOR wears. A green role check should raise the ownership question, not close it.
- **"The 403 proves the resource is protected."** A 403 on a resource the caller may not even know exists *leaks its existence*. The consistent-behavior question (403 vs. 404) is itself a bug surface; a "correct" 403 can be an information disclosure, and inconsistent choice between 403 and 404 lets an attacker distinguish "exists but not yours" from "doesn't exist."
- **"The capability endpoint said deny, so we're covered."** Capabilities are a rendering hint for a cooperating client, never enforcement. If your reason for skipping a server check is what the capability map returned, you've inverted the model and the mutation is wide open to a direct call.
- **"It only repro's sometimes — must be flaky, not a real bug."** Intermittent authorization failures are often fail-open guards under dependency stress or stale-cache races — the two classes *defined* by intermittency. "Flaky" here frequently means "leaks exactly when you're not watching," which is the opposite of ignorable.

---

## When to stop debugging

Authorization has an asymmetry the rest of debugging doesn't: **a live leak is exfiltrating real data while you investigate.** So the stop-condition is different — you don't root-cause a bleeding wound first.

**Mitigate-first when it's a confirmed leak.** If step 1 of triage established the server is *doing* something it shouldn't — serving cross-tenant data, allowing an unauthorized mutation — stop root-causing and stabilize. The rung-2 posture gives you the fastest safe lever: **fail the endpoint closed.** Disable the route, force the guard to deny-all, or revoke the offending grant — deny-by-default means an over-broad "no" is safe where an over-broad "yes" is a breach. You can always relax a too-strict wall calmly later; you cannot un-leak data. The judgment call: the cost of the endpoint being *down* is almost always less than the cost of it being *open*, so when in doubt, close it.

**Preserve evidence while you stabilize.** Mitigating must not blind the post-mortem. Before you flip the guard: snapshot the decision log for the offending requests, capture the exact raw request that reproduced the leak (subject, token, resource, response), and note which scope term was the one that wrongly passed. Prefer a *narrow* mitigation that keeps the system observable — force-denying one action or one route — over a blunt one (yank a whole service) that destroys your ability to see whether the fix worked. The goal is: bleeding stopped, breach reproducible, forensic trail intact.

**Root-cause *after* the wall is closed.** Once the endpoint fails closed and evidence is captured, you're back to the calm triage sequence — and now you can afford step 5, reading the policy itself, because nothing is leaking while you think. The staff signature is the sequencing: stabilize the breach, preserve the evidence, *then* find the truth. An over-restriction bug you can debug live; a leak you close first and understand second.

---

## See also

- [Tools](./tools.md) — the instruments this playbook reaches for (`can()`, scoped repos, matrices, consistency tests, the decision log).
- [The route up (concepts)](./concepts.md) — the ten-rung ladder whose failures this playbook diagnoses.
- [IDOR & Broken Object-Level Authorization](./lessons/L05-idor-broken-object-authorization.md) — the deep rung behind the #1 nightmare bug.
- [Killing Policy Drift](./lessons/L08-killing-policy-drift.md) — the consistency invariant behind the drift bugs.
- [Testing Authorization](./lessons/L09-testing-authorization.md) — turning these failures into permanent adversarial regressions.
- [Web Auth & Identity](../web-auth/_index.md) — the trusted-subject layer beneath every check here.
