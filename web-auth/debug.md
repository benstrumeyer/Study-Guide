# Web Auth & Identity: Debugging at Staff Level

> How auth actually fails — the taxonomy, the first-15-minutes triage order, how to bisect a redirect chain, the nightmare bugs (clock skew, key rotation, `SameSite`, refresh races), the false trails that eat afternoons, and when a staff engineer stops root-causing and just stabilizes the login.

Auth is the layer where "it works" and "it's exploitable" look the same from the happy path, and where "it's broken" and "it's *correctly* rejecting you" also look the same. That double ambiguity is what makes auth debugging its own discipline. A failing login is not like a failing API call — the request often *succeeded*, and something downstream *chose* not to trust it. Your job is almost never to find a crash. It's to find the exact place where two parties — browser, authorization server, your verifier — disagreed about what a request *meant*: whose token it was, whether it was still valid, whether the cookie should have come along for the ride.

## How this layer fails

The characteristic failure modes of web auth are specific, and naming them is half the battle:

- **The cookie that wasn't sent.** The server set it; the browser stored it; the next request didn't carry it. Cause is almost always a scope/attribute mismatch — `SameSite` suppressing it on a cross-site hop, `Secure` dropping it on a plain-HTTP leg behind a TLS-terminating proxy, or a `Domain`/`Path` that doesn't cover the request. The symptom is "randomly logged out" or "login loops forever."
- **The token that's valid but not for *you*.** It verifies, `exp` is fine, signature checks — but `aud` names a *different* resource server, or `iss` is an issuer you shouldn't trust. The audience-confusion class from [L04](./lessons/L04-jwt-anatomy-and-verification.md): a real token, wrong door.
- **The verification that trusts the attacker's header.** `alg: none` and RS256-verified-as-HS256 algorithm confusion (L04) — the verifier believed the token's *own* claim about how to verify it. This one doesn't look like a bug; it looks like everything working, including for the attacker.
- **The key the verifier can't find.** A `kid` in the token header that isn't in the cached JWKS, because the provider rotated keys ([L08](./lessons/L08-token-lifecycle-and-logout.md)) and your cache is stale. Symptom: *all* logins break at once, no deploy.
- **The clock disagreement.** `exp`/`nbf` are absolute timestamps; if your server's clock and the issuer's drift, tokens expire "too soon" or are "not yet valid." Intermittent, environment-specific, maddening.
- **The redirect that derailed.** In the authorization-code grant ([L06](./lessons/L06-oauth2-roles-and-grants.md)), a `redirect_uri` that doesn't exactly match what's registered, a missing/echoed-wrong `state`, or a `code` that's never exchanged. The flow visibly stops mid-chain.
- **The refresh race.** Two tabs redeem the same refresh token near-simultaneously; with rotation + reuse detection (L08) the second redemption looks like *theft* and nukes the whole family — logging out a legitimate user. A correct security control firing on a benign race.
- **The session that isn't shared.** Stateful sessions ([L05](./lessons/L05-sessions-vs-jwt-strategy.md)) where server B can't see the session server A created — a store-coordination failure that presents as "logged in, then not, then back."
- **The logout that didn't.** A "logged out" user whose short-lived access token still works until it expires (L08), or an SSO session still live at the identity provider ([L09](./lessons/L09-sso-federation-bff.md)) that silently re-logs-them-in.

## The triage sequence — the first 15 minutes

Order matters because each step *cheaply* eliminates a whole category, so you never do expensive work to rule out something a ten-second check could have.

1. **Read the actual failure, not the user's summary.** "I can't log in" spans ten of the failures above. Get the *exact* symptom: rejected at login, or logged out *after*? A loop, or a hard error? One user or everyone? One environment or all? This single distinction — *scope* — routes everything that follows.
2. **Is it everyone, or one user?** Everyone-at-once with no deploy screams the *other party*: key rotation (JWKS), cert expiry, clock, a provider outage. One user points at that user's state: their cookie, their token, their session, their session-store row. You are cutting the universe in half before touching code.
3. **Is it new, or newly-noticed?** "Started at 3:14am, no deploy" is a time-triggered failure — an expiry, a rotation, a threshold crossing. "Started when we shipped" is a code/config change. Different investigations entirely; don't mix them.
4. **Decode the token / inspect the cookie — the cheap read.** If tokens are involved, decode one offline (see [tools](./tools.md)) and read `alg`/`kid`/`exp`/`iss`/`aud` as a checklist — that alone usually names the failing check. If it's cookie/session, open DevTools and confirm the cookie's real attributes and whether it's being sent. This is the highest-information, lowest-cost move; do it before forming theories.
5. **Isolate browser vs server.** Replay the failing request with curl (no auto-cookies, no auto-redirects). If it fails identically outside the browser, the server is rejecting it — go to verification. If it *works* outside the browser, the bug lives in the browser's cookie/`SameSite`/CORS machinery — go to DevTools and the redirect chain.

Only after these five do you start reading verification code. The point of the order is that steps 1–3 cost seconds and eliminate most of the taxonomy; steps 4–5 localize what remains to *server-side verification* or *browser-side transport* — two very different afternoons.

## Localizing the fault — how to cut the search space in half

Auth flows are chains, and chains bisect beautifully.

- **Bisect the redirect chain.** The authorization-code grant is a sequence of hops: app → authorization server → consent → callback → token exchange → API. Turn off auto-redirect and walk it one 302 at a time. At each hop ask: did the expected parameters (`state`, `code`, `redirect_uri`, `scope`) arrive intact? The *first* hop where something is missing or wrong is your fault site. You've gone from "login is broken" to "the callback dropped `state`" in a handful of requests.
- **Bisect the verification checklist.** A token rejection is a specific *step* failing: signature, `alg`, `exp`, `nbf`, `iss`, `aud`, or `kid`-lookup. Instrument or decode to find *which* — don't debug "the token is bad," debug "the audience check rejected it." Each answer points somewhere completely different (wrong key vs wrong clock vs wrong provider vs stale JWKS).
- **Bisect the trust boundary.** Everyone-vs-one-user (triage step 2) is itself a bisection: it cleaves *shared infrastructure* faults (keys, certs, clock, provider, store) from *per-principal* faults (this cookie, this token, this session). Never investigate both at once.
- **Bisect by environment.** Works in staging, fails in prod = something environmental, and auth's environmental surface is small and well-known: the TLS-termination topology (`Secure` cookies), the domain layout (`SameSite`, cookie `Domain`), the registered redirect URIs, and the provider/tenant. Diff those four between environments and the bug usually falls out.
- **Bisect time.** For "expired too soon"/"not yet valid," compare your server's clock, the issuer's clock, and the token's `iat`/`exp`/`nbf`. If the gap explains the rejection, you've found it without reading a line of auth logic.

## The hard bugs

**Clock skew (the intermittent that isn't).** `exp` and `nbf` are absolute instants, so a verifier whose clock drifts ahead sees valid tokens as expired and one that drifts behind sees future-dated tokens as `nbf`-invalid. It's intermittent (only near the threshold), environment-specific (only the drifting host), and invisible to the token itself. **How you corner it:** stop treating it as a token bug and treat it as an infrastructure bug — check NTP/clock sync across every verifying host and the issuer, and compare the token's timestamps against *each host's* wall clock, not "the clock." A small, deliberate leeway is the standard mitigation, but the root fix is clock discipline.

**JWKS key rotation (the "we changed nothing" outage).** The provider rolls its signing key; new tokens carry a new `kid`; your verifier's cached JWKS still has only the old key, so it rejects *every fresh token* — a total login outage triggered by someone else's routine maintenance (L08). **How you corner it:** it announces itself as all-users-at-once with no deploy (triage steps 2–3). Confirm by pulling the current JWKS and comparing its `kid`s to your token's `kid` and your cache's contents. The real fix is a JWKS cache that refetches on an unknown `kid` rather than only on a timer.

**`SameSite` and the cross-site cookie (the browser-only ghost).** A `SameSite=Strict`/`Lax` cookie is correctly *not* sent on a cross-site request — including some OAuth callbacks and embedded/cross-domain contexts — so the session vanishes on exactly the hop that needs it, and *only in a real browser navigation*, never in curl. Third-party-cookie deprecation makes this worse over time (L09). **How you corner it:** reproduce in DevTools (it won't reproduce in curl — that mismatch *is* the fingerprint), then read the cookie's `SameSite` against the cross-site nature of the failing hop. The fix is architectural (often the BFF pattern from L09), not a bigger cookie.

**The refresh-token race (the security control that fires on the innocent).** Two tabs, one expiring access token, both trigger a refresh; with rotation + reuse detection the second redemption presents an already-used refresh token — the exact signature of theft — so the server revokes the whole family and logs out a legitimate user (L08). **How you corner it:** the tell is a reuse-detection/family-revocation event *without* other theft indicators, correlated with concurrent requests from the same user. You don't want to weaken the control; you fix the *client* to serialize refreshes (single-flight, so concurrent callers await one in-flight refresh) so benign concurrency stops looking like an attack.

**Algorithm confusion / `alg: none` (the bug that looks like success).** The verifier trusts the token's own header about how to verify it, so an attacker downgrades to `none` or gets an RS256 verifier to treat the public key as an HS256 secret — and forged tokens sail through (L04). This is a nightmare precisely because *nothing looks broken*; the system happily authenticates the attacker. **How you corner it:** you don't find this by watching failures — you find it by *auditing*. Confirm the verifier **pins** the expected algorithm and never derives it from the token header, and that it uses a vetted library configured strictly. Treat any accepted token with an unexpected `alg` as a live incident, not a curiosity.

## False trails

- **"The token decodes fine, so it's valid."** Decoding ignores the signature *by design* (L04). A perfectly readable, sensible-looking payload can be forged, expired, or for the wrong `aud`. Decoding tells you what the token *claims*, never whether to trust it — chasing "the claims look right" is chasing nothing.
- **"We didn't deploy, so it's not us."** Auth is a two-party protocol. Key rotation, cert expiry, clock drift, and provider changes break your system with zero changes on your side. "Nothing changed" is a *clue pointing outward*, not an alibi.
- **"It's a permissions problem."** A 403 sends people down the authorization rabbit hole when the real fault is *authentication* — the identity never got established (cookie not sent, token rejected), so there's no principal to authorize. Confirm *who the server thinks you are* before debugging *what you're allowed to do*; the authn/authz split from [L01](./lessons/L01-authn-vs-authz.md) is a debugging tool, not just a concept.
- **"Add a longer expiry / disable `SameSite` / relax the check and it works."** These "fixes" work because they *remove the security control that was doing its job*. The cookie wasn't sent for a reason; the token expired for a reason. Loosening the constraint hides the real transport or clock or architecture bug and ships a vulnerability. Treat "it works when I weaken it" as *confirmation you found the right control*, then fix the actual cause.
- **"It's flaky, must be the network."** Intermittent auth failures are more often clock skew near a threshold, a load-balanced session-store miss (L05), or a refresh race than genuine network flakiness. "Flaky" is a symptom to explain, not a diagnosis to accept.

## When to stop debugging

Auth outages have an unusual property: the *mitigation* is often cleaner than the *fix*, because the failure is frequently a stale cache, a rotated key, or a drifting clock — state, not code. A staff engineer reads the room and stabilizes first when:

- **It's all-users-down** (total login outage). This is a revenue-and-trust emergency; you restore login *now* and root-cause after. For a stale JWKS, forcing a cache refetch restores service in seconds. For a bad deploy to the verifier, **roll back** — a rollback is a hypothesis test *and* a mitigation at once, and it's almost always the right first move for a login regression that started with a ship.
- **A security control is misfiring on real users** (e.g. refresh reuse detection logging people out). You stabilize the *user impact* without disabling the *control* — a targeted client-side serialization or a scoped rollback of the change that introduced the concurrency, never "turn off reuse detection," which would blind you to actual theft.
- **You suspect active exploitation** (unexpected `alg`, forged tokens, anomalous reuse). Here "stabilize" means *contain*: rotate the affected keys/secrets, revoke the suspect token families, and tighten verification — you stop the bleeding before you fully understand it.

**Preserving evidence while you stabilize** is the part juniors skip and staff never do. Before you rotate a key, refresh a cache, or roll back: capture the failing token(s) (into a secure store, never a log or a chat), snapshot the current JWKS and your cache state, record the exact timestamps and affected user/tenant scope, and pull the relevant auth logs *before* they roll off retention. Rotation and rollback *destroy the state that caused the bug* — if you don't snapshot it first, you fix the outage and permanently lose the ability to explain it, which guarantees a repeat. Mitigate fast; capture first.

## See also
- [Tools](./tools.md) — the instruments this playbook reaches for at each step
- [Concepts ladder (the route up)](./concepts.md) — the terminology and rungs every failure mode here builds on
- [Threat modeling](../threat-modeling/_index.md) — reasoning about attackers before they're the bug you're chasing
- [OWASP Top 10](../owasp-top-10/_index.md) — the injection/XSS/misconfiguration context behind these auth failures
- [Incident response](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline generalized
