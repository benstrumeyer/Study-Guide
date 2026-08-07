# Customer-Facing Integrations: Debugging at Staff Level
> Diagnosing a public API when the reporter is a stranger you can't call back, the bug is in code you don't control, and every fix is a promise you can't take back.

Debugging a public API is unlike debugging your own product in one decisive way: **you are missing half the system.** The integrator's code is a black box, they describe symptoms in their own vocabulary, they've often already worked around the problem in a way that hides it, and you can never sit down at their keyboard. So staff-level debugging here is less about stepping through a stack trace and more about *reconstructing the other half of the wire from the shadow it casts on your telemetry* — and knowing which shadows lie. This doc assumes you've built the panel in [Tools](./tools.md); here we drive it.

---

## How this layer fails

The characteristic failures of a public-API surface are not the generic bugs of any web service. They cluster into a handful of shapes specific to *having invisible customers on a contract you published*:

- **Contract-drift breaks.** The server started returning a subtly different shape — a field went nullable, a number became a string, an enum gained a value, an error moved from 400 to 422 — and every integration that hard-coded the old assumption broke at once, silently, on your deploy. Nobody chose to make a breaking change; the change was breaking and nobody noticed (dictionary: *breaking change*).
- **Auth and scope failures.** A key is revoked, expired, or rotated on the integrator's side but still cached on yours (or vice versa); a token is missing a scope after you renamed or split one; a client secret leaked and got auto-revoked out from under a live integration. These present as sudden 401/403 walls on previously-working calls.
- **Rate-limit and quota surprises.** An integrator's traffic grew, or their retry loop went pathological, and they hit a 429 they don't understand — often because *they* have no visibility into their own consumption. Or worse: one integrator's for-loop degrades *everyone* because your per-key fairness has a hole.
- **Webhook delivery failures.** Events that never arrive, arrive twice, arrive out of order, arrive at a stale URL, or fail signature verification because the integrator computed the HMAC over the wrong bytes. The outbound half fails in ways the inbound half never does, because *you* are now the flaky client.
- **Version-skew bugs.** Two integrators on two pinned versions experience the same endpoint differently; a bug fix on the current version is a "regression" to someone who depended on the old behavior. The bug report is version-relative and the reporter never mentions their version.
- **Environment-confusion failures.** Test keys hitting live endpoints or live keys hitting the sandbox; a call that "works in the sandbox but 404s in prod" because the integrator's data only exists in one. The prefix (`sk_test_` vs `sk_live_`) exists precisely because this failure is so common.
- **Idempotency and retry damage.** A non-idempotent operation retried after a timeout, or an at-least-once webhook processed twice, producing duplicate charges/orders/records — a data-integrity bug that surfaces days later as "why are there two of everything."

Notice how many of these are *not bugs in your code at all* — they're mismatches between what you promised, what you changed, and what a stranger assumed. That's the domain's signature.

---

## The triage sequence — the first fifteen minutes

Order matters because each step is cheaper than the next and disqualifies whole branches of the search. Work it top to bottom:

1. **Attribute the report to one integrator, one credential, one version.** Before anything else, turn "the API is broken" into "`app_id` X, `key_id` Y, `api_version` v1, endpoint `/orders`." Everything downstream depends on this. If your telemetry can't do this, you have a tooling gap, not a debugging problem — stop and fix the panel. *Why first:* an unattributed report is unfalsifiable; a scoped one is halfway solved.
2. **Read the 4xx-vs-5xx split for that integrator.** This single cut decides which half of the system you're debugging. A spike in **5xx is yours** — a deploy, a dependency, your logic. A wall of **4xx is usually theirs** — malformed requests, missing scope, wrong version, expired key — and your job shifts from "fix the bug" to "why did their correct-yesterday requests become wrong today, and is that our contract's fault?" *Why second:* it's the cheapest possible test and it picks the direction you walk for the next ten minutes.
3. **Check "what changed on our side" against the report's start time.** Cross-reference the onset against your deploy log, config changes, and — critically — any change to the public spec, scopes, or limits. Most integration breaks are *your* change meeting *their* assumption. *Why third:* if a deploy lines up with the onset, you've likely found it, and rollback becomes the fastest fix (see below).
4. **Reproduce in the sandbox with a test credential.** Run the reported call yourself on neutral ground. If it reproduces, it's in your logic/contract; if it *doesn't*, the fault is environment- or data-specific to them, which redirects the whole investigation. *Why fourth:* reproduction converts a secondhand symptom into a firsthand fact — and a surprising fraction of reports don't reproduce, which is itself the answer.
5. **Only now, pull individual request traces.** With the integrator, version, error class, timing, and reproducibility known, read the actual request/response pairs. *Why last:* traces are high-detail and low-context; reading them before the cheap cuts means drowning in specifics without a hypothesis.

The discipline is to **never skip the cheap steps for the exciting one.** Junior instinct jumps to reading raw traces; the staff move is to spend the first two minutes narrowing so the traces you eventually read are the *right* three.

---

## Localizing the fault — cutting the search space in half

Every good bisection here exploits a boundary the public-API domain hands you for free:

- **The 4xx/5xx line** is your first and best bisection: it splits "our fault" from "their fault" in one read. Half the system gone in ten seconds.
- **The your-side / their-side line via the webhook delivery log.** For any outbound problem, a logged 2xx puts the fault on their side of the wire, a logged 5xx/timeout on the delivery path, and no-attempt on the subscription. Three-way split from one record.
- **The reproduces-in-sandbox line.** Reproducible ⇒ logic or contract; not reproducible ⇒ environment, data, or their client. This cleaves the "is it even our code" question cleanly.
- **The version line.** If one pinned version misbehaves and another doesn't, the fault is in the delta between them — go straight to the spec diff and changelog for those two versions rather than the whole codebase.
- **The one-integrator / all-integrators line.** Query whether the symptom is isolated to one `app_id` or spread across many. One app points at *their* config, their data, their traffic shape; many apps at the same moment points at *your* change. This is the fastest way to tell "their bug" from "our incident."
- **The credential-age line.** For auth failures, bisect on *when the credential was issued or rotated*. A 401 wall that starts exactly at a rotation grace-window expiry is a rotation-propagation bug, not a logic bug — the timing localizes it before you read a line of auth code.

The unifying idea: you rarely need to bisect *your code*. You bisect *the space of explanations* — us vs them, this version vs that, one caller vs all — and the domain gives you a clean cut for each.

---

## The hard bugs

These are the ones that eat afternoons. Each has a signature and a way a staff engineer corners it.

**1. The silent contract-drift break.** A deploy loosened a field to nullable or an ORM change reordered a serialization, and integrations that assumed the old shape break — but *your* tests pass because your tests use your own assumptions. The nightmare is that it's invisible on your side: your 200s look healthy, the breakage lives entirely in their parsers. **Corner it:** diff the OpenAPI spec across the suspect deploy and look for any field that changed type, nullability, or presence. Contract tests (dictionary: *API contract*) that encode a real consumer's expectations are the permanent fix — they fail *your* build when you'd have broken *theirs*.

**2. The rotation-propagation heisenbug.** A key is revoked or rotated and *mostly* stops working — but some requests still succeed because a node has the old validity cached, or some still fail because a node hasn't seen the new key yet. It's intermittent, correlated with which server handled the request, and impossible to reproduce on demand. **Corner it:** stop trying to reproduce and instead instrument the *validation path* — log which key state each node saw and when. The bug is almost always a cache without a fast invalidation story. The tell is that failures cluster by server or by a TTL boundary, not by request content.

**3. The duplicate-processing timebomb.** An at-least-once webhook or a retried non-idempotent write ran twice, and the damage — a double charge, a duplicate order — surfaces *days later* as a data-integrity complaint with no obvious trigger. By then the logs may have rolled. **Corner it:** work backward from the duplicated records to their creation timestamps and correlate with your delivery/retry log for a redelivery or a client retry in that window. The permanent fix is upstream: idempotency keys (dictionary) so the second execution is a no-op. If you're debugging this reactively, you already lost — this is a design bug wearing a debugging costume.

**4. The prod-only, one-integrator ghost.** Reproduces for exactly one integrator, only in production, never in your sandbox. Maddening because your instinct says "our code is deterministic, this is impossible." It isn't impossible — it's *their data* or *their environment*: a Unicode name that breaks your serializer, a request volume that trips a limit, a legacy record only they still have. **Corner it:** get the exact failing request from your logs (not their retelling), then replay *that byte-for-byte* against the sandbox. The difference between "works" and the real failure is the entire bug, and it's almost always a specific data value you didn't imagine.

**5. The version-relative "regression."** You fix a bug; an integrator who depended on the buggy behavior reports the fix as a break. Both of you are right, which is why it's hard — there's no clean "correct" to converge on. **Corner it:** confirm the reporter's pinned version, then decide it as a *policy* question, not a code one: was the old behavior part of the contract or an accident they leaned on? The answer routes to your deprecation lifecycle ([Versioning & the Long Game](./lessons/L10-versioning-and-the-long-game.md)), not to a hotfix.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"They're getting 401s, so our auth is broken."** Usually it's a rotated/expired credential on *their* side, or a scope you renamed — not a bug in your auth code. Check credential state and recent scope changes before you touch the auth path.
- **"The 429s mean we're under-provisioned."** A 429 is a *contract*, not a capacity signal (dictionary: *rate limit*, *429*). The integrator hitting it is being correctly told to slow down. The real question is whether *their* traffic grew or *their retry loop* went pathological — often the 429s are a symptom of their broken backoff, and raising the limit just moves the wall.
- **"They never got the webhook, so our delivery is broken."** The delivery log frequently shows a logged 2xx — you delivered, they ACKed and lost it. Chasing your event pipeline here is chasing a phantom; the fault is past your boundary.
- **"It's intermittent, so it's a race in our code."** In this domain "intermittent" more often means *cache-propagation* (rotation, revocation) or *which pinned version / which node* handled it — an attribution gap, not a concurrency bug. Attribute before you assume a race.
- **"It works in the sandbox, so our code is fine — must be their infra."** Sometimes true, but "works in sandbox, fails in prod" is just as often a *data* difference (a value only prod has) or an *environment* mismatch (test key on live endpoint). Don't exonerate your logic until you've replayed the real prod request.
- **"Many integrators broke at once — must be an outage."** Sometimes it's a deploy that shipped a breaking contract change. An "outage" you can't find in your infra metrics but that lines up perfectly with a release is a contract break, not a downtime event.

---

## When to stop debugging

A public API raises the stakes on the mitigate-vs-root-cause decision, because every minute of breakage is breakage across *many* integrators you can't warn individually, and because the reporters can't be looped into your investigation. Stop root-causing and stabilize when:

- **Many integrators are affected and the onset lines up with a recent deploy.** Roll back *first*, understand later. The blast radius of a public contract break is your whole ecosystem; the cost of a rollback is one revert. This is the clearest rollback-first case in the domain — don't finish the investigation on a live wound.
- **A credential has leaked.** Revoke first, forensics second (see [Tools](./tools.md)). The leaked key compounds damage every minute it stays valid; root-causing *how* it leaked is a calmer conversation once it's dead.
- **One integrator is degrading the others.** Contain them at the gateway (tighten their bucket, or temporarily throttle the offending app) to protect the many, *then* work out why your fairness enforcement let them through.

**How to stabilize without destroying the evidence** — because a public-API incident will get a postmortem and possibly an integrator-facing writeup:

- **Before you roll back, capture the fingerprint of "bad":** the spec diff, a sample of failing requests with their `app_id`/version, the error-code distribution, and the deploy SHA. A rollback erases the live symptom; if you didn't snapshot it, you can't prove root cause afterward.
- **Prefer additive mitigations to destructive ones.** Re-widening a limit, re-adding a removed field, or flipping a feature flag off preserves the broken state's history better than a hard rollback and is often reversible in seconds.
- **Log the mitigation itself as a deliberate event**, so the postmortem timeline distinguishes "the bug" from "our response to the bug." Confusing the two is how postmortems reach wrong conclusions.

The staff judgment: **your job in the moment is the integrator ecosystem's stability, not your curiosity.** Root cause is owed to the postmortem, not to the incident. Stabilize the many, preserve the evidence, and do the real diagnosis when nothing is on fire.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these failures map onto
- [Secret Rotation](./lessons/L04-secret-rotation.md) — the credential-lifecycle detail behind the rotation heisenbug
- [Versioning & the Long Game](./lessons/L10-versioning-and-the-long-game.md) — how version-relative "regressions" get resolved as policy
- [Rate Limiting & Quotas](../rate-limiting-and-quotas/_index.md) — the fairness model behind the 429 false trail
- [Webhooks](../webhooks/_index.md) — delivery, retry, and signing depth for the outbound failures
- [Incident Response](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline in general
