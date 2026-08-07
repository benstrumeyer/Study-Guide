# L06 — Choosing the Safe Default: Fail-Closed vs Fail-Open

One-line: When the error handler itself doesn't know what happened, the choice of default determines whether you leak or lock — pick deliberately.

## Intuition

Picture two elevators. One loses power and the doors stay shut until someone forces them open — you're stuck, but you can't fall down the shaft. The other loses power and the doors pop open — you can get out, but so can anyone who wasn't supposed to be in the shaft. Neither behavior is "correct" in the abstract. The building code picks one deliberately for each mechanism, because the two failures are not symmetric: a stuck elevator is an inconvenience, an open shaft is a death. Fire doors are the mirror image — they *unlock* on power loss, because trapping people behind a locked door during a fire is worse than letting an unauthorized person walk through. Same power failure, opposite defaults, because the asymmetry of harm is opposite.

Every error handler in your system that guards a decision — "is this request allowed," "is this input valid," "did this payment clear," "is this feature safe to show" — eventually hits a case where the *guard itself* fails: the auth service times out, the config fetch 500s, the schema validator throws instead of returning `false`. At that moment you are not choosing between "correct" and "incorrect." You are choosing a default under total uncertainty. Fail-closed means the default is "deny, block, reject." Fail-open means the default is "allow, pass, proceed." Most fail-open bugs are not written on purpose — they're the accidental shape of a `try/catch` that was written to keep the app from crashing, without anyone asking what the catch block *implies* about trust.

This lesson is about making that implication visible and choosing it on purpose, every time, instead of letting whichever branch was easier to write become the security posture of your system.

## What's actually happening

Fail-open and fail-closed are not properties of an error — they're properties of a *decision site* that has an error-uncertain path. Three things have to be true for this lesson to apply:

1. There is a gate: a boolean-ish decision that lets something through or stops it (authz, validation, a feature check, a payment capture, a rate limiter).
2. There is a failure mode where the gate cannot determine the correct answer — the dependency it needs (a token, a DB row, a downstream service, a signature) is unavailable or malformed.
3. Someone — a developer, a framework default, a library — has to pick what happens *in that gap*.

That third point is the crux: the gap is filled whether or not anyone decided it on purpose. Uninitialized booleans in most languages default to `false`, which quietly makes many hand-rolled auth checks fail-closed by accident (lucky) — but a `catch (e) { return true; }` written to "not block the user during an outage" makes the same class of check fail-open by accident (usually unlucky). The danger isn't fail-open or fail-closed in isolation. It's *unexamined* defaults, because they get exercised precisely during incidents — the moment your system is already stressed, degraded, and least equipped to absorb a bad guess.

There's a useful vocabulary split borrowed from physical security engineering that maps directly onto software:

- **Fail-safe** — on failure, prioritize safety of people/data over restriction. A fire door unlocking. A crash handler that lets a request through rather than corrupt a queue.
- **Fail-secure** (a.k.a. fail-closed) — on failure, prioritize restriction over availability. A bank vault door that stays locked on power loss.

These sound like synonyms for fail-open/fail-closed but they are not always aligned — "safe" depends on what you're protecting. For a fire exit, safe = open. For a vault, safe = closed. This is why "always fail-closed" as a blanket rule is itself a bug waiting to happen (see Pitfalls): the right answer is domain-specific, and the domain is defined by which failure mode does more damage.

### The asymmetry test

The entire decision reduces to comparing two costs:

- **Cost of a false allow** (fail-open was wrong): unauthorized access, data leak, fraudulent transaction, corrupted state, compliance violation.
- **Cost of a false deny** (fail-closed was wrong): a legitimate user blocked, a request retried and delayed, a feature hidden, revenue not captured for a few minutes.

When the false-allow cost is unbounded or irreversible (data exfiltration, money transferred, an admin action taken) — fail closed. When the false-deny cost is unbounded or irreversible (a person can't call 911, a life-safety system won't arm) — fail open. When both costs are bounded and recoverable, you're in a genuine tradeoff and the decision should be made explicitly, written down, and revisited as traffic/threat model changes — not left as an implementation accident.

### A default-picking table

These are common gate categories and the default that most production systems land on, with the reasoning made explicit so you can argue with it for your own domain instead of copying it blind:

| Gate | Usual default | Why |
| --- | --- | --- |
| Authentication (is this a real, verified identity?) | **Closed** | An unverified identity treated as verified is the root of almost every other access-control failure downstream. |
| Authorization (is this identity allowed to do X?) | **Closed** | Same asymmetry as the sample app above — a false allow is an unaudited privileged action. |
| Input validation / schema check | **Closed** | Unvalidated input flowing into business logic or storage is how injection and corruption bugs happen; reject on doubt. |
| TLS/certificate verification | **Closed** | A connection that "succeeds" despite an unverifiable certificate defeats the entire point of TLS. |
| Payment capture / financial mutation | **Closed** | Irreversible movement of money; better to fail the charge and let the user retry than double-charge or charge without verification. |
| Feature flag lookup | **Open (to a safe default variant)** | The flag service being down shouldn't take the whole product down; fall back to the last-known or baseline experience, not a deny. |
| Rate limiter / throttle | **Usually open** | If the limiter itself is unavailable, blocking all traffic because you can't count it is often worse than briefly allowing unthrottled traffic — but this flips to closed for limiters that exist specifically to stop abuse of an expensive or dangerous action (e.g., password-reset spam, LLM token spend). |
| Circuit breaker on a non-critical dependency | **Open (skip the call, degrade)** | The breaker exists to protect availability, not to add a new way to be unavailable. |
| DNS/service-discovery resolution failure | **Closed** (don't route to an unresolved or ambiguous target) | Sending traffic to an unknown or stale endpoint is worse than a visible error. |
| Content moderation / abuse filter | **Depends on stakes** — closed (block) for generative/publishing actions with legal exposure, open (allow + flag for review) for low-stakes internal tooling. | The asymmetry is between "user momentarily can't post" and "harmful content momentarily reaches an audience." |
| Audit logging / telemetry emission failing | **Open** for the *user-facing* action, but the failure to log must itself be loud (see L07) | Blocking a legitimate action because you couldn't write a log line trades a real cost for a monitoring nicety — but silently proceeding with no record at all is its own failure mode if it happens routinely. |

The table is a starting point, not a policy. The point of doing the asymmetry test per-gate is that two rows can look similar on the surface (both are "some external service is unreachable") and land on opposite defaults because what's being protected is different.

### Named failure modes worth knowing

- **"goto fail" (Apple, 2014).** A duplicated `goto fail;` line in Apple's SSL/TLS stack caused a signature-verification function to jump to its "success" exit even when a check had failed, because an unreachable line below the duplicate goto never ran. The practical effect: for a specific class of malformed certificate chains, verification silently *passed* — fail-open by accident, in code whose entire job was to fail closed. The lesson isn't "don't use goto" (though that didn't help); it's that a validation function's *only* acceptable default is deny, and that default needs to be structurally impossible to bypass by a control-flow mistake — not just correct in the intended path. This is why security-critical validators are often written with an explicit `result = DENY` at the top, mutated only on explicit success, rather than accumulating "looks fine so far" and returning it at the end.
- **Misconfigured WAF/proxy "fail open" mode.** Several major web-application-firewall and reverse-proxy products ship a configuration flag, often named literally `fail_open`, that lets traffic through unfiltered if the security engine can't evaluate a rule in time (engine crash, rule-compile error, timeout). It exists for a legitimate reason — a WAF that takes down all traffic every time its rule engine hiccups is its own outage — but teams that flip it on without reading the tradeoff have, more than once, discovered mid-incident that "the WAF was up" did not mean "the WAF was filtering."
- **DNS-resolution-failure treated as "no restriction."** Some egress-filtering setups only block traffic to hostnames matched against a blocklist; if DNS resolution fails or returns an unexpected answer, the filter has nothing to match against and defaults to permitting the connection. This turns a DNS outage or a crafted DNS response into a way to route around an otherwise-solid network policy — a fail-open bug one layer removed from the code that "looks like" the security control.

These aren't exotic — they're the same shape as the sample-app bug above, at different layers of the stack. The pattern to notice: the bug is rarely "we chose fail-open on purpose and regretted it." It's "the default fell out of how the code happened to be structured, and nobody looked."

## The workflow

1. **Inventory the gates.** Grep your codebase for the decision points that return a boolean-shaped answer used to allow or block something: `isAuthorized`, `canAccess`, `validate*`, `checkPermission`, feature-flag lookups, rate-limit checks, circuit breakers, signature verification. These are candidates.

2. **For each gate, find the uncertain path.** Read the function to the bottom. Where does it call something that can fail independently of the answer being "yes" or "no" — a network call, a cache lookup, a JWT parse, a DB query? What happens in the `catch`, the `except`, the timeout branch, the `null`/`undefined` case?

3. **Classify the domain using the asymmetry test.** Is a false allow catastrophic (authz, payment capture, admin actions, PII access) or a false deny catastrophic (emergency overrides, safety interlocks, health-critical alerts)? Most business-app gates land on "false allow is worse" — default fail-closed. A minority (mostly safety/availability systems) land the other way.

4. **Make the default explicit in code, not implicit in control flow.** Don't let "falls through the catch block" be the mechanism. Write the default as a named, visible line: `return DENY` or `return ALLOW`, with a comment stating *why*.

5. **Instrument the default path.** A triggered fail-closed default should page or alert — it means your system is degraded and users are being blocked; someone needs to know now, not discover it in next week's metrics review. A triggered fail-open default should be logged at minimum, ideally counted and alerted on a threshold, because it means your system briefly had no security guarantee at all.

6. **Test the failure path on purpose.** Kill the dependency in staging (or with a fault-injection flag) and confirm the gate actually does what you decided — not what you assumed. This is the only way to catch the case where the "obvious" catch block silently does the opposite of the documented policy.

7. **Write the decision down** (see artifact below) so the next engineer who touches this code doesn't "fix" a deliberate fail-closed default back into a convenient fail-open one during an unrelated refactor.

## Produce the artifact

The artifact for this lesson is a short **decision memo** plus a **code diff** that converts a fail-open gate into a fail-closed one in a sample app, with the tradeoff written down next to the change.

### Sample app: the bug

A small internal admin API has middleware that checks a feature-scoped permission by calling out to a permissions service. The permissions service is occasionally slow or briefly unavailable during deploys. The original author, trying to avoid taking down the whole admin panel during a blip, wrote this:

```ts
// middleware/requirePermission.ts  (BEFORE — fail-open bug)
export function requirePermission(scope: string) {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      const allowed = await permissionsService.check(req.user.id, scope);
      if (!allowed) {
        return res.status(403).json({ error: 'forbidden' });
      }
      return next();
    } catch (err) {
      // permissions service is flaky during deploys — don't block admins
      logger.warn('permission check failed, allowing request', { err });
      return next(); // <-- fail-open: unreachable service = full access
    }
  };
}
```

This reads as reasonable engineering ("don't let a dependency blip lock everyone out") but it silently converts *every* transient network hiccup into an authorization bypass for *every* scope, including `delete:users` and `export:billing`. An attacker who can induce latency or errors in the permissions service (a slowloris against it, a dependency they can also reach, or just waiting for its next deploy window) gets unauthenticated-equivalent access to admin routes for the duration of the outage. This is a textbook fail-open authorization bug, and it is invisible in the happy-path test suite because the `catch` branch is never exercised by normal tests.

### The diff (fail-closed fix)

```diff
 export function requirePermission(scope: string) {
   return async (req: Request, res: Response, next: NextFunction) => {
     try {
       const allowed = await permissionsService.check(req.user.id, scope);
       if (!allowed) {
         return res.status(403).json({ error: 'forbidden' });
       }
       return next();
     } catch (err) {
-      // permissions service is flaky during deploys — don't block admins
-      logger.warn('permission check failed, allowing request', { err });
-      return next(); // <-- fail-open: unreachable service = full access
+      // Permissions service unreachable/erroring: default DENY.
+      // A false deny costs an admin a retry; a false allow costs us
+      // an unauthenticated admin action. Asymmetric — fail closed.
+      metrics.increment('permission_check.fail_closed', { scope });
+      logger.error('permission check failed, denying request', { err, scope });
+      return res.status(503).json({
+        error: 'permission check unavailable, try again',
+      });
     }
   };
 }
```

Two details matter beyond the flipped branch: the response is `503` (service unavailable), not `403` (forbidden) — the caller should know this was an infrastructure failure, not a real denial, so their retry logic and error messaging can be honest instead of telling a legitimate admin "you don't have permission." And the `metrics.increment` on the fail-closed path is not optional — see step 5 of the workflow. A fail-closed default that fires silently just becomes an availability incident nobody notices until support tickets pile up.

### The decision memo

```markdown
# Decision: Fail-closed for `requirePermission` middleware

**Gate:** Admin API authorization check (permissions-service lookup)
**Uncertain path:** permissions-service timeout, 5xx, or connection error
**Decision:** Fail CLOSED (deny by default) on any error from the check.

## Asymmetry
- False ALLOW (fail-open): an unauthenticated-equivalent user performs an
  admin action (delete user, export billing data) during a permissions-
  service outage. Irreversible, high blast radius, no audit trail of
  intent since the "allow" was never a real authorization decision.
- False DENY (fail-closed): a legitimate admin's request is rejected with
  503 during an outage and must be retried. Recoverable, low cost,
  visible to the user as "try again."

The false-allow cost dominates. This is a security-critical gate, not an
availability-critical one — fail closed.

## What we're giving up
During a permissions-service outage, the admin panel becomes fully
unusable, not degraded. This is a deliberate tradeoff: we are choosing
"admin panel down" over "admin panel silently unauthenticated." If
permissions-service uptime becomes a recurring pain point, the fix is to
raise its reliability (redundancy, caching last-known-good decision with
a short TTL) — not to relax this gate back to fail-open.

## Monitoring
- `permission_check.fail_closed` counter, alert if > 5/min (indicates a
  permissions-service incident, page on-call).
- 503 rate on admin routes surfaced on the on-call dashboard.

## Explicitly not covered by this decision
Feature-flag checks and non-admin UI toggles elsewhere in this app stay
fail-open by design — a flag lookup failure should degrade to "default
experience," not lock users out of the product. See scope note in
`middleware/featureFlag.ts`.
```

Notice the memo does three things a diff alone can't: it names the asymmetry explicitly, states what's being sacrificed (availability) rather than pretending the fix is free, and draws the boundary of the decision so nobody generalizes "fail closed" into places where it's wrong (the feature-flag counterexample).

## Pitfalls

- **"Always fail-closed" as a blanket policy.** This is the most common overcorrection after someone gets burned by a fail-open bug. Applied to a feature flag, a personalization lookup, or a non-critical cache, it turns every transient blip into a full outage. Fail-closed is for gates where a false allow is the worse outcome — not a universal law. Apply the asymmetry test per-gate.

- **The silent catch-all default.** `catch (e) { return defaultValue; }` where `defaultValue` was chosen to make a type checker happy, not to encode a security decision. Language defaults (`false`, `null`, empty array) are not policy — they're accidents. Every catch block on a gate needs its default justified in a comment or it's a bug waiting to be found by an attacker before a teammate.

- **Fail-closed with no alerting.** A fail-closed default that fires and nobody notices is just a slow-motion outage disguised as "working as designed." If the dependency stays down for six hours, you want to know in minutes, not from a support ticket backlog. Pair every fail-closed branch with a counter and an alert threshold.

- **Confusing "caught the exception" with "handled the failure."** Wrapping the risky call in try/catch stops the process from crashing, which feels like progress, but crashing was never the risk — the risk was what the catch block *decides* on behalf of the user. Catching without deciding the default on purpose is L04's "handle vs propagate" question dodged, not answered.

- **Different gates in the same request path disagreeing.** Authn fails open, authz fails closed, rate-limiting fails open — inconsistency across the same request pipeline creates a Swiss-cheese model where an attacker only needs to find the one gate that leaks. Audit the whole chain, not gate by gate in isolation.

- **Retrying into a fail-open path.** A caller that retries an idempotent-looking check with an exponential backoff might, on the N-th attempt, hit a *different* code path that defaults open, effectively laundering a denial into an allow through persistence. If retries exist, make sure every attempt hits the same default logic.

- **Cached "last known good" used as a silent fail-open.** Caching a permission decision to survive short outages is often the right resiliency move — but if the cache is unbounded in age, a revoked permission from three days ago can be served as valid during an outage that started after the revocation. Cache TTLs on security-relevant decisions need to be short enough that "serve stale" doesn't become "serve wrong."

- **Testing only the happy path.** If your test suite never kills the dependency behind a gate, the fail-open/fail-closed behavior is unverified in practice regardless of what the code appears to say. Chaos/fault-injection coverage for gates is not optional polish — it's the only way to know the decision you wrote down is the decision that executes.

## Terms used

- **Fail-closed (fail-secure):** on failure, default to denying/blocking — restriction wins over availability.
- **Fail-open (fail-safe, in the life-safety sense):** on failure, default to allowing/passing — availability or human safety wins over restriction.
- **Gate:** any decision point that lets something through or stops it based on a check (authz, validation, rate limit, circuit breaker, feature flag).
- **Asymmetry test:** comparing the cost of a false allow against the cost of a false deny to pick the safe default for a given gate.
- **Default deny:** a security posture where access is denied unless explicitly granted — the general-purpose ancestor of "fail-closed," applied not just to error handling but to the entire authorization model.
- **Blast radius:** how much damage a wrong decision (here, a wrong default) can cause before it's caught — see L08.
- **Stale-serve / cache TTL risk:** using a cached "last known good" answer as an implicit fail-open path, where the risk scales with how old the cache is allowed to get.

## Going deeper

This lesson sits downstream of L02 (the decision at the failure site) and L04 (propagate or handle) — fail-open/fail-closed is the specific *content* of the default you choose once you've decided a failure will be handled locally rather than propagated. It feeds directly into L07 (a fail-open default that isn't instrumented is a silent failure by another name) and L08 (blast radius containment — a fail-closed gate is itself a bulkhead).

- **Sibling lessons in this guide:**
  - [L01 — Naming the Beast: A Taxonomy of Errors](./L01-taxonomy-of-errors.md)
  - [L02 — The Decision at the Failure Site](./L02-decision-at-failure-site.md)
  - [L03 — Designing the Error Envelope](./L03-error-envelope-design.md)
  - [L04 — Propagate or Handle: The Rule for Every Catch Block](./L04-propagate-or-handle.md)
  - [L05 — Boundaries Are Where Errors Change Shape](./L05-boundary-translation.md)
  - [L07 — No Error Dies Silently](./L07-no-error-dies-silently.md)
  - [L08 — Containing the Blast Radius](./L08-containing-blast-radius.md)
  - [L09 — Partial Failure in a Distributed World](./L09-partial-failure-distributed.md)
  - [L10 — The Architect: An Error Handling Standard for the Org](./L10-architect-org-standard.md)

- **Existing corpus guides worth reading alongside this one:**
  - `../owasp-top-10/_index.md` — broken access control is consistently the top real-world finding, and fail-open authorization is one of its most common root causes.
  - `../threat-modeling/_index.md` — the asymmetry test in this lesson is a lightweight, per-gate version of the same "what's the worst thing that happens" reasoning threat modeling formalizes at the system level.
  - `../engineering-safely/_index.md` — fail-safe vs fail-secure language originates in safety engineering; the physical-world elevator/fire-door analogy is not just a metaphor, it's the same discipline.
  - `../incident-response/_index.md` — a fail-closed default triggering under load is exactly the kind of signal that should be a paging alert, not a log line discovered post-incident.
  - `../sre-reliability-engineering/_index.md` — fail-closed is a deliberate availability sacrifice for a security gain; SRE error-budget thinking is the right lens for deciding how much of that sacrifice a given service can afford.
  - `../design-docs-adrs/_index.md` — the decision memo in this lesson is a miniature ADR; for gates with org-wide blast radius, promote it to a full ADR so the decision survives personnel turnover.
