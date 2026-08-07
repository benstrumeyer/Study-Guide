# Web Auth & Identity: Tools

> The staff engineer's instrument panel for auth — what to inspect a cookie with, how to read a token without leaking it, and what to wire up *before* the 2am login outage so the answer is already on the dashboard.

Auth has a cruel property, established back on rung one of the [concepts ladder](./concepts.md): a broken auth flow and a working one look identical from the happy path. Both let the right user in. The difference only shows up at the edges — the cross-domain redirect, the token that expired mid-request, the cookie that silently wasn't sent. So the tools that matter here are the ones that make the *invisible* parts of the exchange visible: the exact bytes of a `Set-Cookie` header, the claims inside a JWT, the redirect chain of an authorization-code grant, the keys behind a signature. You are almost never debugging your business logic. You are debugging what the browser, the authorization server, and your verifier each *believed* about a request.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Browser DevTools — Network tab** | What headers actually went over the wire? Where did the redirect chain break? | Any login/callback/logout that "just doesn't work" in a browser — start here |
| **Browser DevTools — Application/Storage** | What cookies exist, with which attributes? Is a token sitting in `localStorage`? | Cookie-not-sent bugs, `SameSite`/`Secure`/`HttpOnly` audits, session-fixation checks |
| **A JWT decoder (used offline)** | What does this token actually claim — `iss`, `aud`, `exp`, `alg`? | Any "token rejected"/"wrong user"/"expired too soon" report |
| **`curl` (or an HTTP client)** | What happens without the browser's magic — no auto-cookies, no auto-redirects? | Isolating whether a bug is browser behavior or server behavior; replaying a token |
| **The OIDC discovery document** (`/.well-known/openid-configuration`) | What are this provider's real endpoints, `jwks_uri`, and supported algorithms? | First contact with any OIDC provider; verification failures; endpoint drift |
| **The JWKS endpoint** (`jwks_uri`) | Which public keys will verify a signature, and by which `kid`? | Signature-verification failures, especially right after a provider key rotation |
| **Structured auth logs** | Who logged in, what was issued/refreshed/revoked, and did reuse detection fire? | Incident triage, "I got logged out," refresh-token-theft investigation |
| **Session store client** (e.g. Redis CLI) | Does the server-side session actually exist, and what's in it? | Stateful-session bugs, "logged in on server A but not B," fixation checks |
| **`openssl` / cert tooling** | Is this the right signing key/cert, and is TLS actually terminating where I think? | RS256/mTLS key mismatches, `Secure`-cookie-over-HTTP surprises behind proxies |

## Core tools, deeply

### Browser DevTools — the Network and Application tabs

**What it is.** The browser's own record of every request, response header, cookie, and redirect. For auth this is not a convenience — it is the source of truth, because the browser is a *participant* in every flow (it stores cookies, it follows redirects, it decides whether `SameSite` lets a cookie ride along).

**How a staff engineer actually uses it.** Not by glancing at status codes. You enable **Preserve log** first — because auth flows are a *chain* of redirects (login → authorization server → callback → app), and without preserve-log the interesting requests scroll away the instant the page navigates. Then you read the flow as a story: does the `Set-Cookie` on the login response carry the attributes you intended? On the *next* request, does the `Cookie` header actually come back — and if not, which attribute suppressed it? In the Application tab you confirm the cookie's real `HttpOnly`/`Secure`/`SameSite`/`Domain`/`Path` as the browser parsed them, which is frequently *not* what you thought you sent. This is how you catch the classic from [L03](./lessons/L03-threat-model-xss-csrf.md): a token quietly living in `localStorage` where any XSS can read it.

**One power move.** When a cookie mysteriously "isn't sent," compare the `Domain`/`Path`/`SameSite` the browser recorded against the exact scheme+host+path of the request that should have carried it. Nine times out of ten the answer is right there — a `SameSite=Strict` cookie on a cross-site callback, or a `Secure` cookie on a plain-HTTP hop behind a proxy that terminated TLS upstream.

**Its blind spot.** DevTools shows you *your* browser's view. It cannot tell you what the server *did* with the token — whether verification passed, which key was used, why the claim was rejected. It also cannot see an `HttpOnly` cookie's value (by design), so it will show you that the cookie exists and rides along, but not what the server decoded from it.

### A JWT decoder — used offline, deliberately

**What it is.** A JWT is three base64url segments (header, claims, signature) per [L04](./lessons/L04-jwt-anatomy-and-verification.md). A decoder splits and base64url-decodes them so you can read the header's `alg`/`kid` and the payload's `sub`/`iss`/`aud`/`exp`/`nbf`.

**How a staff engineer actually uses it.** The tutorial move is "paste it into jwt.io." The staff move is to *never paste a production or user token into a website you don't control* — a JWT is signed, not encrypted, so its payload is readable, and pasting a live token into a third-party page is an exfiltration you performed on yourself. You decode locally (a base64url split, or your language's JWT library in decode-without-verify mode) and you read the claims as a checklist: is `exp` in the past (expired-too-soon bug)? Is `aud` your service or *someone else's* (audience-confusion — the token was minted for a different resource server)? Is `iss` the issuer you actually trust? Is `alg` what you pinned, or did something hand you `none`?

**One power move.** When a token is "rejected for no reason," decode the header alone and look at `alg` and `kid` *before* touching the signature. An `alg` you didn't expect is the algorithm-confusion/`alg:none` family from L04; a `kid` your verifier can't find in the JWKS is a key-rotation problem, not a code problem. You've split the search space in two in ten seconds.

**Its blind spot.** Decoding proves *nothing* about validity — the whole point of a JWT is that the signature is what matters, and a decoder deliberately ignores it. A token that decodes to beautiful, correct-looking claims can still be forged, expired, or for the wrong audience. Decoding tells you what the token *says*; only verification tells you whether to believe it.

### `curl` (or any scriptable HTTP client)

**What it is.** An HTTP client with no cookie jar, no automatic redirect-following, and no JavaScript — unless you explicitly ask for them. That absence is exactly what makes it a diagnostic instrument: it strips away all the browser's helpful magic so you can see the raw server behavior underneath.

**How a staff engineer actually uses it.** To answer one question: *is this bug the browser or the server?* You replay the failing request by hand — verbose mode (`-v`) to see the real request and response headers, redirect-following (`-L`) to walk an authorization-code chain step by step, and an explicit cookie jar (`-c` to save, `-b` to send) to control precisely which cookie goes where instead of trusting the browser's `SameSite` decisions. When a bearer token "works in Postman but not in the app," you send the exact same `Authorization: Bearer` header with curl and watch whether the resource server accepts it — isolating token-validity from everything the front end wraps around it.

**One power move.** Turn *off* auto-redirect and inspect one hop at a time. Auth bugs hide *between* redirects — a missing `state` on the callback, a `code` that never gets exchanged, a `Location` pointing at the wrong registered redirect URI. Following the chain one 302 at a time is how you find the exact hop where the flow derails.

**Its blind spot.** curl is not a browser: it won't run the SPA's JS, won't honor `SameSite` the way a real navigation does, and won't reproduce a bug that only manifests through the browser's cookie or CORS machinery. It proves what the *server* does; it can mislead you about what a *user's browser* will do.

### The OIDC discovery document and the JWKS endpoint

**What it is.** OIDC providers publish a discovery document at a well-known path (`/.well-known/openid-configuration`) listing the real authorization, token, and userinfo endpoints, the supported algorithms, and the `jwks_uri` — which in turn serves the provider's public signing keys, each tagged with a `kid`.

**How a staff engineer actually uses it.** As the antidote to hardcoded assumptions. Before debugging a verification failure you fetch the discovery document to confirm you're even calling the endpoints the provider currently advertises (they drift, especially across environments). Then you fetch the JWKS and match the `kid` from your failing token's header against the keys on offer. This is the concrete machinery behind [L08](./lessons/L08-token-lifecycle-and-logout.md)'s key-rotation story: when a provider rolls keys, tokens signed by the new key carry a new `kid`, and a verifier caching the *old* JWKS will reject every fresh token until it refetches.

**One power move.** When "all logins suddenly break" at a specific time with no deploy, suspect provider key rotation: pull the current JWKS, compare its `kid`s to what your verifier cached, and check your cache's refresh behavior. A stale JWKS cache is the single most common "it broke and we changed nothing" auth incident.

**Its blind spot.** Discovery tells you what the provider *offers*, not what your app *chose* to trust. If your verifier is pinned to the wrong `aud`, the wrong issuer, or a stale key cache, the discovery document looks perfectly healthy while your verification keeps failing. It describes the provider, not your integration.

### Structured auth logs and the session store

**What it is.** Your own record of auth events — logins, token issuance, refreshes, revocations, reuse-detection triggers — plus the ability to inspect the server-side session store directly (the Redis/DB rows behind opaque session IDs from [L02](./lessons/L02-sessions-and-cookies.md)).

**How a staff engineer actually uses it.** Logs turn "a user says they got logged out" into a timeline: was a refresh token reused (the theft signature from L08, which *should* have revoked the whole family)? Did the session get regenerated at login (fixation defense) or not? Inspecting the session store directly answers "logged in on server A but not server B" — the shared-store coordination problem from [L05](./lessons/L05-sessions-vs-jwt-strategy.md) — by showing whether the session row actually exists where the second server looks.

**One power move.** Log the *decision*, not just the event: on every auth failure, record *which check failed* (bad signature vs expired vs wrong audience vs unknown `kid`). That one discipline collapses most future investigations from an hour to a minute — the log already says which branch of the verification checklist rejected the request.

**Its blind spot.** Logs only contain what you thought to record, and they must never contain the secrets themselves — a token, session ID, or password in a log line is a breach waiting to be grepped. So the log can tell you *that* verification failed and *why* in the abstract, but if you logged the raw token to "make debugging easier," you've created a worse problem than the one you were solving.

## Choosing under pressure

- **"Login works locally but fails in production."** Browser DevTools first, on the failing environment, with Preserve log on. Almost always a cookie attribute (`Secure` behind a TLS-terminating proxy, `SameSite` on a cross-domain callback) or a redirect URI that doesn't match what's registered. You are looking for the hop where a header changed.
- **"This token is being rejected."** Offline JWT decode first — read `alg`, `kid`, `exp`, `iss`, `aud` before anything else. That single decode routes you to the right cause: expiry (clock/TTL), audience (wrong resource server), or `kid` (key rotation → go to the JWKS). Don't touch code until the decode tells you which check is failing.
- **"It broke at 3:14am and we didn't deploy."** Suspect the *other* side: provider key rotation (fetch JWKS, compare `kid`s and your cache), a certificate expiry, or a clock-skew threshold crossing. Auth is a two-party protocol; "we changed nothing" often means *they* did.
- **"Works in Postman/curl, fails in the browser."** The delta is the browser's cookie/CORS/`SameSite` machinery. Reproduce in DevTools and compare the request the browser *actually* sent against the one curl sent — the missing header is your bug.

## Setup that pays rent

The staff move is that **the incident is not the time to add logging** — by then the evidence you needed has already scrolled past. Wire these up while things are calm:

- **Log every auth decision with its failure reason** — issued, refreshed, revoked, and *which verification check rejected* a request — while scrubbing the secrets themselves. This is the single highest-leverage instrument; it makes future triage a lookup instead of an investigation.
- **Emit a distinct, alertable event when refresh-token reuse detection fires.** That event *is* a probable token theft (L08). If it's buried in a log nobody watches, your best security signal is invisible exactly when it matters.
- **Monitor your JWKS cache freshness and your signing-cert/key expiries** as first-class metrics. Both are silent, time-triggered failures that take down *all* logins at once with no deploy to blame.
- **Instrument clock skew** between your services and the authorization server. A surprising share of "expired too soon" / "not yet valid" (`nbf`) bugs are just drifting clocks crossing a threshold.
- **Keep a safe, non-production JWT decode path and a discovery/JWKS fetch runbook** ready, so triage doesn't start with someone improvising and pasting a live token into a random website.
- **Make sure your session store and structured logs are queryable by user and by time** before you need to reconstruct one user's session timeline under incident pressure.

## See also
- [Debugging at Staff Level](./debug.md) — the playbook that uses these instruments
- [Concepts ladder (the route up)](./concepts.md) — the terminology every tool here assumes
- [Threat modeling](../threat-modeling/_index.md) — deciding *what* to instrument against before you build
- [Security headers](../security-headers/_index.md) — the cookie/CSP/`SameSite` machinery these tools inspect
- [Authorization](../authorization/_index.md) — the "what may you do" half, once "who are you" is settled
