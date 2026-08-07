# Authorization: Tools

> The staff engineer's instrument panel for authorization — the tools that answer "is this actually enforced?", "who can touch this object?", and "why did this request get in?" — and the instrumentation you wire up *before* the breach, not during it.

Authorization has almost no visible surface. A broken authz system runs at full speed, throws no errors, and passes every demo where the logged-in user looks at their own data. The whole discipline of tooling here is about making the invisible visible: forcing the server to reveal which check it ran, proving a "no" is actually enforced, and being able to reconstruct *why* a decision went the way it did months later. The tools below are how you turn "it looks correct" into "I can prove it."

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Raw HTTP client (curl) | "What does the server do when I bypass the UI entirely?" | Any time you suspect enforcement lives only in the front end; verifying a fix actually blocks the raw request |
| Intercepting proxy (Burp Suite / OWASP ZAP) | "What happens if I replay this request as a *different* user, or with one ID changed?" | Hunting IDOR, horizontal/vertical escalation; the two-account diff test |
| Token decoder (jwt.io-style / your own decode) | "What identity and grants is this request actually carrying, and are they stale?" | Debugging why a caller was allowed/denied; auditing what a token asserts |
| Policy test runner (OPA `opa test`, Cedar's test tooling) | "Does this policy grant and deny exactly what I think — at the boundary?" | Every policy-as-code change; wiring authz into CI |
| Policy eval / REPL (`opa eval`, policy playground) | "Given *these* inputs, what does the decider return, and why?" | Reproducing a single confusing decision in isolation |
| Structured audit log + decision log | "Who was allowed to do what, when, and on what basis?" | Post-incident forensics; access reviews; proving explainability to an auditor |
| Database query log / `EXPLAIN` | "Did this query actually carry its tenant/owner filter?" | Chasing cross-tenant leaks and IDOR at the data layer |
| Row-level security (RLS) / scoped data-access layer | "Can a query author *forget* the scope and still be safe?" | Making the default path safe by construction, not by discipline |
| Static analysis / grep sweeps over routes | "Is there an entry point with no enforcement on the path?" | The privilege-escalation sweep; catching the endpoint nobody wired the check into |

---

## Core tools, deeply

### The raw HTTP client (curl)

**What it is.** A way to send exactly the bytes you choose to an endpoint, with no browser, no JavaScript, and no UI in the way. It is the physical embodiment of rung 2 of the concepts ladder — [the server decides, always](./lessons/L02-server-decides.md).

**How a staff engineer actually uses it.** Not to "test the happy path." You use it to *disprove* the comfortable lie that a hidden button means a protected action. When a teammate says "users can't delete that, the control is disabled for them," you don't argue — you craft the `DELETE` request by hand, send it with that user's real token, and watch what comes back. A `200` is a finding. You also use it as the acceptance test for every authz fix: the fix isn't done until the raw request that *should* be blocked comes back `403`, reproduced from the command line, pasted into the PR.

**One power move.** Keep two saved requests that differ only in the credential — same URL, same body, same resource ID, different user's token. The moment the response bodies are identical, you've found a missing object-level check. This is the cheapest IDOR detector in existence and it fits in a shell alias.

**Blind spot.** curl tells you what the server *did*, never *why*. A `403` might be the correct object-level check, or a wildly over-broad rule that happens to deny this one case while allowing a hundred it shouldn't. It sees the door, not the logic behind it.

### The intercepting proxy (Burp Suite / OWASP ZAP)

**What it is.** A proxy that sits between a client and the server, capturing every request so you can inspect, modify, and replay it. Burp's Repeater lets you hand-edit and resend one request; Intruder automates sweeping a value (like an object ID) across a range.

**How a staff engineer actually uses it.** For the *two-account diff test*, which is the single highest-yield authorization audit technique. You log in as user A, exercise the whole app while the proxy records it, then replay A's requests with B's session token (and vice versa). Every request that succeeds cross-account is a horizontal escalation. Then you take one "get by ID" request and let Intruder walk the ID space — if you can read objects you don't own, you've confirmed IDOR at scale, not as a hunch. This directly operationalizes the [IDOR lesson](./lessons/L05-resource-level-idor.md) and the [privilege-escalation sweep](./lessons/L07-privilege-escalation.md).

**One power move.** After capturing A's traffic, strip the `role`/`isAdmin`/`tenantId`-shaped fields *out* of a request body and resend — then add them *in* with escalated values. The first probes whether the server depends on the client to tell it the truth; the second probes mass-assignment. Two edits, two of the nastiest escalation classes covered.

**Blind spot.** It only exercises the entry points *you drove through the UI*. The background job, the message-queue handler, the admin script, the GraphQL resolver nobody clicked — the proxy never saw them, and those are exactly where the forgotten check lives. Proxy work must be paired with a code-level entry-point enumeration.

### The token decoder

**What it is.** Anything that turns an opaque-looking access token back into its claims — the subject ID, roles, scopes, issuer, and expiry. For a JWT this is a base64 decode of the payload; treat browser paste-in decoders as untrusted for real secrets and decode locally when the token is live.

**How a staff engineer actually uses it.** As the first move when a request was allowed or denied "impossibly." You pull the exact token off the failing request and read what it actually asserts, because the gap between what you *think* the user has and what the token *carries* is where the bug usually is. You are specifically looking for staleness: the user was demoted an hour ago but their token still says `admin`, because a token is a snapshot, not a live lookup — the core tension from the [claims and scopes lesson](./lessons/L04-claims-scopes-tokens.md). You also confirm scope vs. permission: a token scoped `read:orders` can never justify a write, no matter what the user's role allows.

**One power move.** When chasing "why is this stale user still getting in," diff the token's `iat`/expiry against the timestamp of the permission change in your audit log. If the token predates the revoke, you don't have an authz bug — you have a revocation-latency design choice surfacing, and the fix is about token lifetime or fresh lookup, not about the check.

**Blind spot.** The decoder shows what the token *claims*, and validating the signature proves it wasn't forged — but neither tells you whether those claims were *true* at issue time or *still true now*. A perfectly valid, perfectly signed token can carry a grant that should have been revoked. Decoding is necessary, never sufficient.

### The policy test runner (OPA `opa test`, Cedar test tooling)

**What it is.** A framework that runs your externalized policy against declared input fixtures and asserts the allow/deny outcome — turning authorization rules into unit-testable artifacts. In Open Policy Agent, `opa test` runs Rego rules whose names begin with `test_`; Cedar ships its own validation and test harness.

**How a staff engineer actually uses it.** To make policy changes *gateable* rather than hopeful. Every rule gets at least three tests from the [policy-as-code handle](./lessons/L09-policy-as-code.md): the clear allow, the clear deny, and the boundary case where over-broad conditions hide. The staff move is testing the *deny* side as rigorously as the allow side — most authz regressions are silent widenings, where a rule change quietly starts granting more, and only a deny test that flips red catches it. You wire this into CI so a policy diff can't merge without its tests, exactly the "policy tests running in CI" discipline from [rung 10](./lessons/L10-authz-architecture-auditability.md).

**One power move.** For every rule you write, add the test that proves it *stops granting* when a single attribute crosses the boundary — the manager whose approval limit is one dollar too low, the request one minute outside business hours. Boundary-deny tests are where over-broad conditions come to die. *(Confirm current Rego/Cedar test syntax against the official docs before writing — the language details evolve.)*

**Blind spot.** Passing policy tests prove the *decider* is correct in isolation. They say nothing about whether every enforcement point actually *calls* the decider, or feeds it honest inputs. A flawless policy that one endpoint forgets to consult is still a breach. Test coverage of the PDP is not coverage of the PEPs.

### The structured audit / decision log

**What it is.** A durable, queryable record of authorization decisions and grant/revoke events — ideally each entry carrying the subject, action, resource, the outcome, *and the basis* ("allowed because the caller owns the resource and holds `edit`").

**How a staff engineer actually uses it.** As the forensic backbone. When someone asks "did anyone else see this record?" the audit log is the only honest answer; memory and code-reading are not evidence. During an incident you reconstruct the blast radius from it — which subjects touched which resources on what basis — and the *basis* field is what turns a scary log into an explainable one. This is the "designed-in auditability" of the [architecture rung](./lessons/L10-authz-architecture-auditability.md): decisions that are explainable, grants that are logged, access that is reviewable.

**One power move.** Log the *reason*, not just the verdict. A log that says `allow` is nearly useless six months later; a log that says `allow: owner + edit permission, tenant=acme` lets you answer an auditor's "why" without re-deriving it from a codebase that has since changed. The reason string is the single most valuable field and the one teams most often omit.

**Blind spot.** The audit log only contains decisions that *reached* the decision point. The catastrophic failures — the query with no tenant filter, the endpoint with no check — never produced an authz decision at all, so they leave no trace here. Absence of a denial in the log is not proof the path was guarded; it may mean the path never asked.

### The database query log / RLS / scoped data layer

**What it is.** The layer that proves data access carried its scope. Query logs and `EXPLAIN` reveal the actual SQL that ran; row-level security (Postgres `CREATE POLICY` on a table with row level security enabled) and scoped data-access layers *inject* the tenant/owner filter so a query author physically cannot emit an unscoped query.

**How a staff engineer actually uses it.** Two modes. Reactively, when chasing a cross-tenant leak, you pull the exact query that returned the foreign rows and look for the missing `WHERE tenant_id = ?` — the query log doesn't lie the way code review does. Proactively — the real staff move — you stop relying on every engineer remembering the filter and push scoping *beneath* them into RLS or the data layer, so the [multi-tenant isolation invariant](./lessons/L08-multi-tenant-isolation.md) holds by construction for the new hire who's never heard of your tenancy model.

**One power move.** Once RLS or a scoped layer is in place, prove it adversarially: write a query that *deliberately omits* the tenant filter and confirm the layer beneath still returns only in-tenant rows. If your safety net works, the careless query is harmless; if it doesn't, you found out on your terms instead of in a breach report.

**Blind spot.** RLS enforces on the paths that go *through* the guarded data layer. A raw connection, a migration script, an analytics replica, a service account that bypasses the policy — none are covered. Scoping-by-construction is only as good as your ability to guarantee *nothing* reaches the data another way.

---

## Choosing under pressure

**"A customer says they can see another customer's data."** Reach for the database query log first, not the code. Find the exact query that returned the foreign rows and read its `WHERE` clause. A cross-tenant leak is almost always a missing scope filter, and the query log tells you in seconds what a code review would take an hour to infer. Only after you've seen the query do you go to code to find *why* the filter was absent.

**"I need to know if this endpoint is actually protected."** Reach for curl (or Repeater). Send the raw request as a user who should be denied. Do not read the code first — code review tells you what the author intended; the raw request tells you what the server does. If it comes back `200`, you have a finding no amount of code-reading would have let you dismiss.

**"Why was this specific user allowed/denied?"** Reach for the token decoder plus the policy eval REPL. Decode the exact token off the request to see the identity and grants it carried, then feed those inputs to the decider in isolation (`opa eval`-style) to reproduce the verdict deterministically. This separates "the token was stale/wrong" from "the policy is wrong" — two very different fixes.

**"We're about to ship a policy change and I'm nervous."** Reach for the policy test runner. Write the boundary-deny test that proves the change doesn't silently widen access, run the full policy suite, and make the diff un-mergeable without it. Nervousness about an authz change is a signal you lack a deny test, not a signal to ship carefully by hand.

---

## Setup that pays rent

The incident is not the time to add logging. Everything below is wired up *before* you need it, because authorization failures are silent — you don't get a stack trace inviting you to investigate; you get a customer email months later, and by then the only question is whether you instrumented enough to reconstruct what happened.

- **Decision logging with a reason field, from day one.** Every allow/deny at your enforcement points writes subject, action, resource, outcome, *and basis*. Retrofitting the basis after a breach is impossible — the code that made the decision has already changed. This is the difference between "we think only the owner saw it" and "here is the log proving who saw it and why."

- **Grant/revoke events as first-class audit records.** Not just decisions, but the lifecycle: who granted what to whom, when, and who revoked it. Access reviews and "was this person ever an admin?" questions are unanswerable without it.

- **Two throwaway test accounts in every environment, in different tenants.** The two-account diff test is your highest-yield audit, and it's only cheap if the accounts already exist. Provisioning them mid-investigation wastes the hour when speed matters most.

- **Scoping pushed beneath the query author before the second engineer joins.** RLS or a scoped data-access layer installed while the schema is small is a refactor; installed after a hundred hand-written queries exist, it's an archaeology project. Make the default path safe while "the default path" is still short.

- **Policy tests gating deploys before the first real policy exists.** Stand up the `opa test`/Cedar-test harness in CI with a trivial rule, so the *machinery* is proven and the very first real policy lands already gated. Teams that add the CI gate "later" ship the widening regression in the meantime.

- **A saved, adversarial request collection.** The raw requests that *should* be denied — the escalation attempt, the cross-tenant read, the mass-assignment body — kept as a runnable set. Then a suspicious deploy is a five-minute replay, not a from-scratch investigation.

The through-line: authorization has no natural alarm. Static systems fail loud; authz fails silent and correct-looking. The instrumentation is the alarm you build yourself, and you only get to build it before the fire.

---

## See also

- [Concepts ladder](./concepts.md) — the model this instrument panel serves
- [Debugging at staff level](./debug.md) — using these tools when authz is actively broken
- [Dictionary](./dictionary.md) — every term, defined
- Sibling guides: [multi-tenancy](../multi-tenancy/_index.md) · [permissions-in-practice](../permissions-in-practice/_index.md) · [owasp-top-10](../owasp-top-10/_index.md)
